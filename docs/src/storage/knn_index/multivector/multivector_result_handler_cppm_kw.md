# Keywords Index: multivector_result_handler.cppm

**Source:** `src/storage/knn_index/multivector/multivector_result_handler.cppm`
**Total Keywords:** 165

---


## A

### `ANY`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](multivector_result_handler_cppm_docs.md)

### `AddResult`

```

    void AddResult(DistanceType d, LabelType l) {
        if (const auto it = label_index_map_.find(l); it != label_index_map_.end()) {
```

[↑ Back to docs](multivector_result_handler_cppm_docs.md)

### `All`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](multivector_result_handler_cppm_docs.md)

### `Apache`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](multivector_result_handler_cppm_docs.md)

### `after`

```

// true: 1 sort after 2
inline bool CompareDistanceIdPair(const auto d1, const auto d2, const auto id1, const auto id2) { return (d1 > d2) || ((d1 ==...
```

[↑ Back to docs](multivector_result_handler_cppm_docs.md)

### `agreed`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](multivector_result_handler_cppm_docs.md)

### `already`

```
        if (const auto it = label_index_map_.find(l); it != label_index_map_.end()) {
            // already in result set
            const auto inne...
```

[↑ Back to docs](multivector_result_handler_cppm_docs.md)

### `and`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](multivector_result_handler_cppm_docs.md)

### `apache`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](multivector_result_handler_cppm_docs.md)

### `append`

```
            } else {
                // append, may need build
                label_index_map_.emplace(l, current_size);
```

[↑ Back to docs](multivector_result_handler_cppm_docs.md)

### `applicable`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](multivector_result_handler_cppm_docs.md)

### `auto`

```
// true: 1 sort after 2
inline bool CompareDistanceIdPair(const auto d1, const auto d2, const auto id1, const auto id2) { return (d1 > d2) || ((d1 == ...
```

[↑ Back to docs](multivector_result_handler_cppm_docs.md)


## B

### `BASIS`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](multivector_result_handler_cppm_docs.md)

### `Begin`

```
    // do nothing
    void Begin() const {}

```

[↑ Back to docs](multivector_result_handler_cppm_docs.md)

### `Build`

```

    void Build() {
        // init inner_index_ for leaf nodes
```

[↑ Back to docs](multivector_result_handler_cppm_docs.md)

### `bool`

```
// true: 1 sort after 2
inline bool CompareDistanceIdPair(const auto d1, const auto d2, const auto id1, const auto id2) { return (d1 > d2) || ((d1 == ...
```

[↑ Back to docs](multivector_result_handler_cppm_docs.md)

### `build`

```
            } else {
                // append, may need build
                label_index_map_.emplace(l, current_size);
```

[↑ Back to docs](multivector_result_handler_cppm_docs.md)


## C

### `CONDITIONS`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](multivector_result_handler_cppm_docs.md)

### `CompareDistanceIdPair`

```
// true: 1 sort after 2
inline bool CompareDistanceIdPair(const auto d1, const auto d2, const auto id1, const auto id2) { return (d1 > d2) || ((d1 == ...
```

[↑ Back to docs](multivector_result_handler_cppm_docs.md)

### `Copyright`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](multivector_result_handler_cppm_docs.md)

### `class`

```
export template <typename DistanceType, typename LabelType, typename InnerTopnIndexType>
class MultiVectorResultHandler {
    const size_t top_k_ = 0;
```

[↑ Back to docs](multivector_result_handler_cppm_docs.md)

### `compliance`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](multivector_result_handler_cppm_docs.md)

### `const`

```
// true: 1 sort after 2
inline bool CompareDistanceIdPair(const auto d1, const auto d2, const auto id1, const auto id2) { return (d1 > d2) || ((d1 == ...
```

[↑ Back to docs](multivector_result_handler_cppm_docs.md)

### `copy`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](multivector_result_handler_cppm_docs.md)

### `current_size`

```
        } else {
            const auto current_size = label_index_map_.size();
            if (current_size == top_k_) {
```

[↑ Back to docs](multivector_result_handler_cppm_docs.md)


## D

### `DistanceType`

```
// now only support one query
export template <typename DistanceType, typename LabelType, typename InnerTopnIndexType>
class MultiVectorResultHandler ...
```

[↑ Back to docs](multivector_result_handler_cppm_docs.md)

### `distance_ptr`

```
public:
    explicit MultiVectorResultHandler(const size_t top_k, DistanceType *distance_ptr, LabelType *label_ptr)
        : top_k_(top_k), segment_t...
```

[↑ Back to docs](multivector_result_handler_cppm_docs.md)

### `distributed`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](multivector_result_handler_cppm_docs.md)


## E

### `EndWithoutSort`

```
    // do nothing
    void EndWithoutSort() const {}

```

[↑ Back to docs](multivector_result_handler_cppm_docs.md)

### `either`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](multivector_result_handler_cppm_docs.md)

### `else`

```
            }
        } else {
            const auto current_size = label_index_map_.size();
```

[↑ Back to docs](multivector_result_handler_cppm_docs.md)

### `emplace`

```
                    const auto inner_index = segment_tree_for_top_n_distance_.inner_index_[1];
                    label_index_map_.emplace(l, inner_i...
```

[↑ Back to docs](multivector_result_handler_cppm_docs.md)

### `end`

```
    void AddResult(DistanceType d, LabelType l) {
        if (const auto it = label_index_map_.find(l); it != label_index_map_.end()) {
            //...
```

[↑ Back to docs](multivector_result_handler_cppm_docs.md)

### `erase`

```
                    // replace
                    label_index_map_.erase(segment_tree_for_top_n_distance_.max_raw_label_);
                    const ...
```

[↑ Back to docs](multivector_result_handler_cppm_docs.md)

### `except`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](multivector_result_handler_cppm_docs.md)

### `explicit`

```

    explicit SegmentTreeForTopnDistance(RawDataT *raw_data, RawLabelT *raw_label, const u32 topn)
        : raw_data_(raw_data), raw_label_(raw_label...
```

[↑ Back to docs](multivector_result_handler_cppm_docs.md)

### `export`

```

export module infinity_core:multivector_result_handler;

```

[↑ Back to docs](multivector_result_handler_cppm_docs.md)

### `express`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](multivector_result_handler_cppm_docs.md)


## F

### `FlatHashMap`

```
    const size_t top_k_ = 0;
    FlatHashMap<LabelType, InnerTopnIndexType> label_index_map_;
    SegmentTreeForTopnDistance<DistanceType, LabelType, ...
```

[↑ Back to docs](multivector_result_handler_cppm_docs.md)

### `file`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](multivector_result_handler_cppm_docs.md)

### `find`

```
    void AddResult(DistanceType d, LabelType l) {
        if (const auto it = label_index_map_.find(l); it != label_index_map_.end()) {
            //...
```

[↑ Back to docs](multivector_result_handler_cppm_docs.md)

### `for`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](multivector_result_handler_cppm_docs.md)


## G

### `GetDistance0`

```

    auto GetDistance0(int) const { return segment_tree_for_top_n_distance_.GetDistanceBar(); }

```

[↑ Back to docs](multivector_result_handler_cppm_docs.md)

### `GetDistanceBar`

```

    [[nodiscard]] auto GetDistanceBar() const { return max_raw_data_; }
};
```

[↑ Back to docs](multivector_result_handler_cppm_docs.md)

### `GetSize`

```

    auto GetSize(int) const { return label_index_map_.size(); }

```

[↑ Back to docs](multivector_result_handler_cppm_docs.md)

### `get`

```
        // init inner_index_ for leaf nodes
        std::iota(inner_index_.get() + topn_, inner_index_.get() + (topn_ << 1), InnerIndexT{});
        /...
```

[↑ Back to docs](multivector_result_handler_cppm_docs.md)

### `governing`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](multivector_result_handler_cppm_docs.md)


## H

### `https`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](multivector_result_handler_cppm_docs.md)


## I

### `Inc`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](multivector_result_handler_cppm_docs.md)

### `InfiniFlow`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](multivector_result_handler_cppm_docs.md)

### `InnerIndexT`

```

template <typename RawDataT, typename RawLabelT, std::unsigned_integral InnerIndexT>
    requires(sizeof(InnerIndexT) <= sizeof(u32))
```

[↑ Back to docs](multivector_result_handler_cppm_docs.md)

### `InnerTopnIndexType`

```
// now only support one query
export template <typename DistanceType, typename LabelType, typename InnerTopnIndexType>
class MultiVectorResultHandler ...
```

[↑ Back to docs](multivector_result_handler_cppm_docs.md)

### `id1`

```
// true: 1 sort after 2
inline bool CompareDistanceIdPair(const auto d1, const auto d2, const auto id1, const auto id2) { return (d1 > d2) || ((d1 == ...
```

[↑ Back to docs](multivector_result_handler_cppm_docs.md)

### `id2`

```
// true: 1 sort after 2
inline bool CompareDistanceIdPair(const auto d1, const auto d2, const auto id1, const auto id2) { return (d1 > d2) || ((d1 == ...
```

[↑ Back to docs](multivector_result_handler_cppm_docs.md)

### `implied`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](multivector_result_handler_cppm_docs.md)

### `import`

```

import :infinity_exception;

```

[↑ Back to docs](multivector_result_handler_cppm_docs.md)

### `index`

```
    const u32 topn_ = 0;
    std::unique_ptr<InnerIndexT[]> inner_index_ = std::make_unique_for_overwrite<InnerIndexT[]>(topn_ << 1);

```

[↑ Back to docs](multivector_result_handler_cppm_docs.md)

### `index_max_v`

```

    [[nodiscard]] InnerIndexT index_max_v(const InnerIndexT lhs, const InnerIndexT rhs) const {
        return CompareDistanceIdPair(raw_data_[lhs], ...
```

[↑ Back to docs](multivector_result_handler_cppm_docs.md)

### `infinity`

```

export module infinity_core:multivector_result_handler;

```

[↑ Back to docs](multivector_result_handler_cppm_docs.md)

### `infinity_core`

```

export module infinity_core:multivector_result_handler;

```

[↑ Back to docs](multivector_result_handler_cppm_docs.md)

### `infinity_exception`

```

import :infinity_exception;

```

[↑ Back to docs](multivector_result_handler_cppm_docs.md)

### `init`

```

export module infinity_core:multivector_result_handler;

```

[↑ Back to docs](multivector_result_handler_cppm_docs.md)

### `inline`

```
// true: 1 sort after 2
inline bool CompareDistanceIdPair(const auto d1, const auto d2, const auto id1, const auto id2) { return (d1 > d2) || ((d1 == ...
```

[↑ Back to docs](multivector_result_handler_cppm_docs.md)

### `inner_index`

```
    const u32 topn_ = 0;
    std::unique_ptr<InnerIndexT[]> inner_index_ = std::make_unique_for_overwrite<InnerIndexT[]>(topn_ << 1);

```

[↑ Back to docs](multivector_result_handler_cppm_docs.md)

### `inner_index_`

```
    const u32 topn_ = 0;
    std::unique_ptr<InnerIndexT[]> inner_index_ = std::make_unique_for_overwrite<InnerIndexT[]>(topn_ << 1);

```

[↑ Back to docs](multivector_result_handler_cppm_docs.md)

### `int`

```

import internal_types;

```

[↑ Back to docs](multivector_result_handler_cppm_docs.md)

### `internal_types`

```

import internal_types;

```

[↑ Back to docs](multivector_result_handler_cppm_docs.md)

### `iota`

```
        // init inner_index_ for leaf nodes
        std::iota(inner_index_.get() + topn_, inner_index_.get() + (topn_ << 1), InnerIndexT{});
        /...
```

[↑ Back to docs](multivector_result_handler_cppm_docs.md)


## K

### `KIND`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](multivector_result_handler_cppm_docs.md)


## L

### `LICENSE`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](multivector_result_handler_cppm_docs.md)

### `LabelType`

```
// now only support one query
export template <typename DistanceType, typename LabelType, typename InnerTopnIndexType>
class MultiVectorResultHandler ...
```

[↑ Back to docs](multivector_result_handler_cppm_docs.md)

### `License`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](multivector_result_handler_cppm_docs.md)

### `Licensed`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](multivector_result_handler_cppm_docs.md)

### `label_index_map_`

```
    const size_t top_k_ = 0;
    FlatHashMap<LabelType, InnerTopnIndexType> label_index_map_;
    SegmentTreeForTopnDistance<DistanceType, LabelType, ...
```

[↑ Back to docs](multivector_result_handler_cppm_docs.md)

### `label_ptr`

```
public:
    explicit MultiVectorResultHandler(const size_t top_k, DistanceType *distance_ptr, LabelType *label_ptr)
        : top_k_(top_k), segment_t...
```

[↑ Back to docs](multivector_result_handler_cppm_docs.md)

### `language`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](multivector_result_handler_cppm_docs.md)

### `law`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](multivector_result_handler_cppm_docs.md)

### `leaf`

```
    void Build() {
        // init inner_index_ for leaf nodes
        std::iota(inner_index_.get() + topn_, inner_index_.get() + (topn_ << 1), InnerI...
```

[↑ Back to docs](multivector_result_handler_cppm_docs.md)

### `lhs`

```

    [[nodiscard]] InnerIndexT index_max_v(const InnerIndexT lhs, const InnerIndexT rhs) const {
        return CompareDistanceIdPair(raw_data_[lhs], ...
```

[↑ Back to docs](multivector_result_handler_cppm_docs.md)

### `licenses`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](multivector_result_handler_cppm_docs.md)

### `limitations`

```
// See the License for the specific language governing permissions and
// limitations under the License.

```

[↑ Back to docs](multivector_result_handler_cppm_docs.md)


## M

### `MultiVectorResultHandler`

```
export template <typename DistanceType, typename LabelType, typename InnerTopnIndexType>
class MultiVectorResultHandler {
    const size_t top_k_ = 0;
```

[↑ Back to docs](multivector_result_handler_cppm_docs.md)

### `make_unique_for_overwrite`

```
    const u32 topn_ = 0;
    std::unique_ptr<InnerIndexT[]> inner_index_ = std::make_unique_for_overwrite<InnerIndexT[]>(topn_ << 1);

```

[↑ Back to docs](multivector_result_handler_cppm_docs.md)

### `max`

```
    RawLabelT *raw_label_ = nullptr;
    RawDataT max_raw_data_ = std::numeric_limits<RawDataT>::max();
    RawLabelT max_raw_label_ = {};
```

[↑ Back to docs](multivector_result_handler_cppm_docs.md)

### `max_raw_data_`

```
    RawLabelT *raw_label_ = nullptr;
    RawDataT max_raw_data_ = std::numeric_limits<RawDataT>::max();
    RawLabelT max_raw_label_ = {};
```

[↑ Back to docs](multivector_result_handler_cppm_docs.md)

### `max_raw_label_`

```
    RawDataT max_raw_data_ = std::numeric_limits<RawDataT>::max();
    RawLabelT max_raw_label_ = {};
    const u32 topn_ = 0;
```

[↑ Back to docs](multivector_result_handler_cppm_docs.md)

### `may`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](multivector_result_handler_cppm_docs.md)

### `module`

```

export module infinity_core:multivector_result_handler;

```

[↑ Back to docs](multivector_result_handler_cppm_docs.md)

### `multivector_result_handler`

```

export module infinity_core:multivector_result_handler;

```

[↑ Back to docs](multivector_result_handler_cppm_docs.md)


## N

### `namespace`

```

namespace infinity {

```

[↑ Back to docs](multivector_result_handler_cppm_docs.md)

### `need`

```
            if (current_size == top_k_) {
                // need replace?
                if (CompareDistanceIdPair(segment_tree_for_top_n_distance_....
```

[↑ Back to docs](multivector_result_handler_cppm_docs.md)

### `nodes`

```
    void Build() {
        // init inner_index_ for leaf nodes
        std::iota(inner_index_.get() + topn_, inner_index_.get() + (topn_ << 1), InnerI...
```

[↑ Back to docs](multivector_result_handler_cppm_docs.md)

### `nodiscard`

```

    [[nodiscard]] InnerIndexT index_max_v(const InnerIndexT lhs, const InnerIndexT rhs) const {
        return CompareDistanceIdPair(raw_data_[lhs], ...
```

[↑ Back to docs](multivector_result_handler_cppm_docs.md)

### `non`

```
        std::iota(inner_index_.get() + topn_, inner_index_.get() + (topn_ << 1), InnerIndexT{});
        // init inner_index_ for non-leaf nodes
     ...
```

[↑ Back to docs](multivector_result_handler_cppm_docs.md)

### `not`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](multivector_result_handler_cppm_docs.md)

### `nothing`

```

    // do nothing
    void Begin() const {}
```

[↑ Back to docs](multivector_result_handler_cppm_docs.md)

### `now`

```

// now only support one query
export template <typename DistanceType, typename LabelType, typename InnerTopnIndexType>
```

[↑ Back to docs](multivector_result_handler_cppm_docs.md)

### `nullptr`

```
struct SegmentTreeForTopnDistance {
    RawDataT *raw_data_ = nullptr;
    RawLabelT *raw_label_ = nullptr;
```

[↑ Back to docs](multivector_result_handler_cppm_docs.md)

### `numeric_limits`

```
    RawLabelT *raw_label_ = nullptr;
    RawDataT max_raw_data_ = std::numeric_limits<RawDataT>::max();
    RawLabelT max_raw_label_ = {};
```

[↑ Back to docs](multivector_result_handler_cppm_docs.md)


## O

### `obtain`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](multivector_result_handler_cppm_docs.md)

### `old_distance`

```
            const auto inner_index = it->second;
            if (auto &old_distance = segment_tree_for_top_n_distance_.raw_data_[inner_index]; d < old...
```

[↑ Back to docs](multivector_result_handler_cppm_docs.md)

### `one`

```

// now only support one query
export template <typename DistanceType, typename LabelType, typename InnerTopnIndexType>
```

[↑ Back to docs](multivector_result_handler_cppm_docs.md)

### `only`

```

// now only support one query
export template <typename DistanceType, typename LabelType, typename InnerTopnIndexType>
```

[↑ Back to docs](multivector_result_handler_cppm_docs.md)

### `org`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](multivector_result_handler_cppm_docs.md)


## P

### `permissions`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](multivector_result_handler_cppm_docs.md)

### `public`

```

public:
    explicit MultiVectorResultHandler(const size_t top_k, DistanceType *distance_ptr, LabelType *label_ptr)
```

[↑ Back to docs](multivector_result_handler_cppm_docs.md)


## Q

### `query`

```

// now only support one query
export template <typename DistanceType, typename LabelType, typename InnerTopnIndexType>
```

[↑ Back to docs](multivector_result_handler_cppm_docs.md)

### `query_num`

```

    MultiVectorResultHandler(const int query_num, const size_t top_k, DistanceType *distance_ptr, LabelType *label_ptr)
        : MultiVectorResultHa...
```

[↑ Back to docs](multivector_result_handler_cppm_docs.md)


## R

### `RawDataT`

```

template <typename RawDataT, typename RawLabelT, std::unsigned_integral InnerIndexT>
    requires(sizeof(InnerIndexT) <= sizeof(u32))
```

[↑ Back to docs](multivector_result_handler_cppm_docs.md)

### `RawLabelT`

```

template <typename RawDataT, typename RawLabelT, std::unsigned_integral InnerIndexT>
    requires(sizeof(InnerIndexT) <= sizeof(u32))
```

[↑ Back to docs](multivector_result_handler_cppm_docs.md)

### `raw_data`

```
struct SegmentTreeForTopnDistance {
    RawDataT *raw_data_ = nullptr;
    RawLabelT *raw_label_ = nullptr;
```

[↑ Back to docs](multivector_result_handler_cppm_docs.md)

### `raw_data_`

```
struct SegmentTreeForTopnDistance {
    RawDataT *raw_data_ = nullptr;
    RawLabelT *raw_label_ = nullptr;
```

[↑ Back to docs](multivector_result_handler_cppm_docs.md)

### `raw_label`

```
    RawDataT *raw_data_ = nullptr;
    RawLabelT *raw_label_ = nullptr;
    RawDataT max_raw_data_ = std::numeric_limits<RawDataT>::max();
```

[↑ Back to docs](multivector_result_handler_cppm_docs.md)

### `raw_label_`

```
    RawDataT *raw_data_ = nullptr;
    RawLabelT *raw_label_ = nullptr;
    RawDataT max_raw_data_ = std::numeric_limits<RawDataT>::max();
```

[↑ Back to docs](multivector_result_handler_cppm_docs.md)

### `replace`

```
            if (current_size == top_k_) {
                // need replace?
                if (CompareDistanceIdPair(segment_tree_for_top_n_distance_....
```

[↑ Back to docs](multivector_result_handler_cppm_docs.md)

### `required`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](multivector_result_handler_cppm_docs.md)

### `requires`

```
template <typename RawDataT, typename RawLabelT, std::unsigned_integral InnerIndexT>
    requires(sizeof(InnerIndexT) <= sizeof(u32))
struct SegmentTr...
```

[↑ Back to docs](multivector_result_handler_cppm_docs.md)

### `reserved`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](multivector_result_handler_cppm_docs.md)

### `result`

```

export module infinity_core:multivector_result_handler;

```

[↑ Back to docs](multivector_result_handler_cppm_docs.md)

### `return`

```
// true: 1 sort after 2
inline bool CompareDistanceIdPair(const auto d1, const auto d2, const auto id1, const auto id2) { return (d1 > d2) || ((d1 == ...
```

[↑ Back to docs](multivector_result_handler_cppm_docs.md)

### `rhs`

```

    [[nodiscard]] InnerIndexT index_max_v(const InnerIndexT lhs, const InnerIndexT rhs) const {
        return CompareDistanceIdPair(raw_data_[lhs], ...
```

[↑ Back to docs](multivector_result_handler_cppm_docs.md)

### `rights`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](multivector_result_handler_cppm_docs.md)


## S

### `See`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](multivector_result_handler_cppm_docs.md)

### `SegmentTreeForTopnDistance`

```
    requires(sizeof(InnerIndexT) <= sizeof(u32))
struct SegmentTreeForTopnDistance {
    RawDataT *raw_data_ = nullptr;
```

[↑ Back to docs](multivector_result_handler_cppm_docs.md)

### `second`

```
            // already in result set
            const auto inner_index = it->second;
            if (auto &old_distance = segment_tree_for_top_n_dist...
```

[↑ Back to docs](multivector_result_handler_cppm_docs.md)

### `segment_tree_for_top_n_distance_`

```
    FlatHashMap<LabelType, InnerTopnIndexType> label_index_map_;
    SegmentTreeForTopnDistance<DistanceType, LabelType, InnerTopnIndexType> segment_t...
```

[↑ Back to docs](multivector_result_handler_cppm_docs.md)

### `set`

```
        if (const auto it = label_index_map_.find(l); it != label_index_map_.end()) {
            // already in result set
            const auto inne...
```

[↑ Back to docs](multivector_result_handler_cppm_docs.md)

### `size`

```
template <typename RawDataT, typename RawLabelT, std::unsigned_integral InnerIndexT>
    requires(sizeof(InnerIndexT) <= sizeof(u32))
struct SegmentTr...
```

[↑ Back to docs](multivector_result_handler_cppm_docs.md)

### `size_t`

```
class MultiVectorResultHandler {
    const size_t top_k_ = 0;
    FlatHashMap<LabelType, InnerTopnIndexType> label_index_map_;
```

[↑ Back to docs](multivector_result_handler_cppm_docs.md)

### `sizeof`

```
template <typename RawDataT, typename RawLabelT, std::unsigned_integral InnerIndexT>
    requires(sizeof(InnerIndexT) <= sizeof(u32))
struct SegmentTr...
```

[↑ Back to docs](multivector_result_handler_cppm_docs.md)

### `software`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](multivector_result_handler_cppm_docs.md)

### `sort`

```

// true: 1 sort after 2
inline bool CompareDistanceIdPair(const auto d1, const auto d2, const auto id1, const auto id2) { return (d1 > d2) || ((d1 ==...
```

[↑ Back to docs](multivector_result_handler_cppm_docs.md)

### `specific`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](multivector_result_handler_cppm_docs.md)

### `std`

```

template <typename RawDataT, typename RawLabelT, std::unsigned_integral InnerIndexT>
    requires(sizeof(InnerIndexT) <= sizeof(u32))
```

[↑ Back to docs](multivector_result_handler_cppm_docs.md)

### `struct`

```
    requires(sizeof(InnerIndexT) <= sizeof(u32))
struct SegmentTreeForTopnDistance {
    RawDataT *raw_data_ = nullptr;
```

[↑ Back to docs](multivector_result_handler_cppm_docs.md)

### `support`

```

// now only support one query
export template <typename DistanceType, typename LabelType, typename InnerTopnIndexType>
```

[↑ Back to docs](multivector_result_handler_cppm_docs.md)


## T

### `template`

```

template <typename RawDataT, typename RawLabelT, std::unsigned_integral InnerIndexT>
    requires(sizeof(InnerIndexT) <= sizeof(u32))
```

[↑ Back to docs](multivector_result_handler_cppm_docs.md)

### `the`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](multivector_result_handler_cppm_docs.md)

### `third_party`

```

import third_party;

```

[↑ Back to docs](multivector_result_handler_cppm_docs.md)

### `this`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](multivector_result_handler_cppm_docs.md)

### `time`

```
        if (query_num != 1) [[unlikely]] {
            UnrecoverableError("MultiVectorResultHandler only support one query at a time.");
        }
```

[↑ Back to docs](multivector_result_handler_cppm_docs.md)

### `top_k`

```
class MultiVectorResultHandler {
    const size_t top_k_ = 0;
    FlatHashMap<LabelType, InnerTopnIndexType> label_index_map_;
```

[↑ Back to docs](multivector_result_handler_cppm_docs.md)

### `top_k_`

```
class MultiVectorResultHandler {
    const size_t top_k_ = 0;
    FlatHashMap<LabelType, InnerTopnIndexType> label_index_map_;
```

[↑ Back to docs](multivector_result_handler_cppm_docs.md)

### `topn`

```
    RawLabelT max_raw_label_ = {};
    const u32 topn_ = 0;
    std::unique_ptr<InnerIndexT[]> inner_index_ = std::make_unique_for_overwrite<InnerInde...
```

[↑ Back to docs](multivector_result_handler_cppm_docs.md)

### `topn_`

```
    RawLabelT max_raw_label_ = {};
    const u32 topn_ = 0;
    std::unique_ptr<InnerIndexT[]> inner_index_ = std::make_unique_for_overwrite<InnerInde...
```

[↑ Back to docs](multivector_result_handler_cppm_docs.md)

### `true`

```

// true: 1 sort after 2
inline bool CompareDistanceIdPair(const auto d1, const auto d2, const auto id1, const auto id2) { return (d1 > d2) || ((d1 ==...
```

[↑ Back to docs](multivector_result_handler_cppm_docs.md)

### `typename`

```

template <typename RawDataT, typename RawLabelT, std::unsigned_integral InnerIndexT>
    requires(sizeof(InnerIndexT) <= sizeof(u32))
```

[↑ Back to docs](multivector_result_handler_cppm_docs.md)


## U

### `Unless`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](multivector_result_handler_cppm_docs.md)

### `UnrecoverableError`

```
        if (query_num != 1) [[unlikely]] {
            UnrecoverableError("MultiVectorResultHandler only support one query at a time.");
        }
```

[↑ Back to docs](multivector_result_handler_cppm_docs.md)

### `Update`

```

    void Update(InnerIndexT index) {
        for (u32 i = ((topn_ + index) >> 1); i > 0; i >>= 1) {
```

[↑ Back to docs](multivector_result_handler_cppm_docs.md)

### `u32`

```
template <typename RawDataT, typename RawLabelT, std::unsigned_integral InnerIndexT>
    requires(sizeof(InnerIndexT) <= sizeof(u32))
struct SegmentTr...
```

[↑ Back to docs](multivector_result_handler_cppm_docs.md)

### `under`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](multivector_result_handler_cppm_docs.md)

### `unique_ptr`

```
    const u32 topn_ = 0;
    std::unique_ptr<InnerIndexT[]> inner_index_ = std::make_unique_for_overwrite<InnerIndexT[]>(topn_ << 1);

```

[↑ Back to docs](multivector_result_handler_cppm_docs.md)

### `unlikely`

```
        : MultiVectorResultHandler(top_k, distance_ptr, label_ptr) {
        if (query_num != 1) [[unlikely]] {
            UnrecoverableError("MultiV...
```

[↑ Back to docs](multivector_result_handler_cppm_docs.md)

### `unsigned_integral`

```

template <typename RawDataT, typename RawLabelT, std::unsigned_integral InnerIndexT>
    requires(sizeof(InnerIndexT) <= sizeof(u32))
```

[↑ Back to docs](multivector_result_handler_cppm_docs.md)

### `use`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](multivector_result_handler_cppm_docs.md)


## V

### `Version`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](multivector_result_handler_cppm_docs.md)

### `void`

```

    void Build() {
        // init inner_index_ for leaf nodes
```

[↑ Back to docs](multivector_result_handler_cppm_docs.md)


## W

### `WARRANTIES`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](multivector_result_handler_cppm_docs.md)

### `WITHOUT`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](multivector_result_handler_cppm_docs.md)

### `with`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](multivector_result_handler_cppm_docs.md)

### `writing`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](multivector_result_handler_cppm_docs.md)

### `www`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](multivector_result_handler_cppm_docs.md)


## Y

### `You`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](multivector_result_handler_cppm_docs.md)

### `you`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](multivector_result_handler_cppm_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
