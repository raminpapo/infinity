# Keywords Index: rank_features_doc_iterator_impl.cpp

**Source:** `src/storage/invertedindex/search/rank_features_doc_iterator_impl.cpp`
**Total Keywords:** 156

---


## A

### `ANY`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](rank_features_doc_iterator_impl_cpp_docs.md)

### `All`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](rank_features_doc_iterator_impl_cpp_docs.md)

### `Apache`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](rank_features_doc_iterator_impl_cpp_docs.md)

### `agreed`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](rank_features_doc_iterator_impl_cpp_docs.md)

### `aligned_alloc`

```
    const auto alloc_bytes = sizeof(u32) * BATCH_OR_LEN * (2u + 2u * num_iterators);
    aligned_buffer_ = std::aligned_alloc(64, alloc_bytes);
    if...
```

[↑ Back to docs](rank_features_doc_iterator_impl_cpp_docs.md)

### `aligned_buffer_`

```
    const auto alloc_bytes = sizeof(u32) * BATCH_OR_LEN * (2u + 2u * num_iterators);
    aligned_buffer_ = std::aligned_alloc(64, alloc_bytes);
    if...
```

[↑ Back to docs](rank_features_doc_iterator_impl_cpp_docs.md)

### `alloc_bytes`

```
    memset_bytes_ = sizeof(u32) * BATCH_OR_LEN * 2u * num_iterators;
    const auto alloc_bytes = sizeof(u32) * BATCH_OR_LEN * (2u + 2u * num_iterator...
```

[↑ Back to docs](rank_features_doc_iterator_impl_cpp_docs.md)

### `and`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](rank_features_doc_iterator_impl_cpp_docs.md)

### `apache`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](rank_features_doc_iterator_impl_cpp_docs.md)

### `applicable`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](rank_features_doc_iterator_impl_cpp_docs.md)

### `assert`

```

#include <cassert>

```

[↑ Back to docs](rank_features_doc_iterator_impl_cpp_docs.md)

### `auto`

```
    for (size_t i = 0; i < num_iterators; i++) {
        auto it = dynamic_cast<const RankFeatureDocIterator *>(children_[i].get());
        if (it ==...
```

[↑ Back to docs](rank_features_doc_iterator_impl_cpp_docs.md)


## B

### `BASIS`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](rank_features_doc_iterator_impl_cpp_docs.md)

### `BATCH_OR_LEN`

```
    static_assert(sizeof(f32) == sizeof(u32));
    memset_bytes_ = sizeof(u32) * BATCH_OR_LEN * 2u * num_iterators;
    const auto alloc_bytes = sizeo...
```

[↑ Back to docs](rank_features_doc_iterator_impl_cpp_docs.md)

### `BatchDecodeTo`

```
            const auto it = dynamic_cast<RankFeatureDocIterator *>(child);
            it->BatchDecodeTo(buffer_start_doc_id, buffer_end_doc_id, paylo...
```

[↑ Back to docs](rank_features_doc_iterator_impl_cpp_docs.md)

### `bool`

```

bool RankFeaturesDocIterator::Next(RowID doc_id) {
    if (doc_id_ != INVALID_ROWID) [[likely]] {
```

[↑ Back to docs](rank_features_doc_iterator_impl_cpp_docs.md)

### `buffer_end_doc_id`

```
    std::memset(aligned_buffer_, 0, memset_bytes_);
    const auto buffer_end_doc_id = buffer_start_doc_id + BATCH_OR_LEN;
    for (u32 i = 0; i < chi...
```

[↑ Back to docs](rank_features_doc_iterator_impl_cpp_docs.md)

### `buffer_start_doc_id`

```
        }
        // now buffer_start_doc_id_ <= doc_id_ < doc_id
        if (u32 pos = doc_id - buffer_start_doc_id_; pos < BATCH_OR_LEN) {
```

[↑ Back to docs](rank_features_doc_iterator_impl_cpp_docs.md)

### `buffer_start_doc_id_`

```
        }
        // now buffer_start_doc_id_ <= doc_id_ < doc_id
        if (u32 pos = doc_id - buffer_start_doc_id_; pos < BATCH_OR_LEN) {
```

[↑ Back to docs](rank_features_doc_iterator_impl_cpp_docs.md)


## C

### `CONDITIONS`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](rank_features_doc_iterator_impl_cpp_docs.md)

### `Copyright`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](rank_features_doc_iterator_impl_cpp_docs.md)

### `cassert`

```

#include <cassert>

```

[↑ Back to docs](rank_features_doc_iterator_impl_cpp_docs.md)

### `child`

```
    estimate_iterate_cost_ = {};
    const size_t num_iterators = children_.size();
    for (size_t i = 0; i < num_iterators; i++) {
```

[↑ Back to docs](rank_features_doc_iterator_impl_cpp_docs.md)

### `child_doc_id`

```
            child->Next(doc_id);
            const RowID child_doc_id = child->DocID();
            next_buffer_start_doc_id = std::min(next_buffer_st...
```

[↑ Back to docs](rank_features_doc_iterator_impl_cpp_docs.md)

### `children_`

```
    estimate_iterate_cost_ = {};
    const size_t num_iterators = children_.size();
    for (size_t i = 0; i < num_iterators; i++) {
```

[↑ Back to docs](rank_features_doc_iterator_impl_cpp_docs.md)

### `compat`

```

import std.compat;
import third_party;
```

[↑ Back to docs](rank_features_doc_iterator_impl_cpp_docs.md)

### `compliance`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](rank_features_doc_iterator_impl_cpp_docs.md)

### `const`

```
    estimate_iterate_cost_ = {};
    const size_t num_iterators = children_.size();
    for (size_t i = 0; i < num_iterators; i++) {
```

[↑ Back to docs](rank_features_doc_iterator_impl_cpp_docs.md)

### `continue`

```
                // no need to decode
                continue;
            }
```

[↑ Back to docs](rank_features_doc_iterator_impl_cpp_docs.md)

### `copy`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](rank_features_doc_iterator_impl_cpp_docs.md)


## D

### `DecodeFrom`

```
    if (next_buffer_start_doc_id != INVALID_ROWID) [[likely]] {
        DecodeFrom(next_buffer_start_doc_id);
    }
```

[↑ Back to docs](rank_features_doc_iterator_impl_cpp_docs.md)

### `DocID`

```
    for (const auto &child : children_) {
        if (child->DocID() != INVALID_ROWID) {
            child->Next(doc_id);
```

[↑ Back to docs](rank_features_doc_iterator_impl_cpp_docs.md)

### `DocIterator`

```

RankFeaturesDocIterator::RankFeaturesDocIterator(std::vector<std::unique_ptr<DocIterator>> &&iterators) : MultiDocIterator(std::move(iterators)) {
  ...
```

[↑ Back to docs](rank_features_doc_iterator_impl_cpp_docs.md)

### `decode`

```
            if (child_doc_id >= buffer_end_doc_id) {
                // no need to decode
                continue;
```

[↑ Back to docs](rank_features_doc_iterator_impl_cpp_docs.md)

### `default_values`

```
import :smallfloat;
import :default_values;

```

[↑ Back to docs](rank_features_doc_iterator_impl_cpp_docs.md)

### `distributed`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](rank_features_doc_iterator_impl_cpp_docs.md)

### `doc_id`

```

bool RankFeaturesDocIterator::Next(RowID doc_id) {
    if (doc_id_ != INVALID_ROWID) [[likely]] {
```

[↑ Back to docs](rank_features_doc_iterator_impl_cpp_docs.md)

### `doc_id_`

```
bool RankFeaturesDocIterator::Next(RowID doc_id) {
    if (doc_id_ != INVALID_ROWID) [[likely]] {
        if (doc_id_ >= doc_id) {
```

[↑ Back to docs](rank_features_doc_iterator_impl_cpp_docs.md)

### `dynamic_cast`

```
    for (size_t i = 0; i < num_iterators; i++) {
        auto it = dynamic_cast<const RankFeatureDocIterator *>(children_[i].get());
        if (it ==...
```

[↑ Back to docs](rank_features_doc_iterator_impl_cpp_docs.md)


## E

### `either`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](rank_features_doc_iterator_impl_cpp_docs.md)

### `else`

```
        }
    } else {
        for (const auto &child : children_) {
```

[↑ Back to docs](rank_features_doc_iterator_impl_cpp_docs.md)

### `estimate_iterate_cost_`

```
RankFeaturesDocIterator::RankFeaturesDocIterator(std::vector<std::unique_ptr<DocIterator>> &&iterators) : MultiDocIterator(std::move(iterators)) {
   ...
```

[↑ Back to docs](rank_features_doc_iterator_impl_cpp_docs.md)

### `except`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](rank_features_doc_iterator_impl_cpp_docs.md)

### `express`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](rank_features_doc_iterator_impl_cpp_docs.md)


## F

### `f32`

```
    }
    static_assert(sizeof(f32) == sizeof(u32));
    memset_bytes_ = sizeof(u32) * BATCH_OR_LEN * 2u * num_iterators;
```

[↑ Back to docs](rank_features_doc_iterator_impl_cpp_docs.md)

### `file`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](rank_features_doc_iterator_impl_cpp_docs.md)

### `float`

```
import :simd_functions;
import :smallfloat;
import :default_values;
```

[↑ Back to docs](rank_features_doc_iterator_impl_cpp_docs.md)

### `fmt`

```
    if (!aligned_buffer_) {
        UnrecoverableError(fmt::format("{}: Out of memory!", __func__));
    }
```

[↑ Back to docs](rank_features_doc_iterator_impl_cpp_docs.md)

### `for`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](rank_features_doc_iterator_impl_cpp_docs.md)

### `format`

```
    if (!aligned_buffer_) {
        UnrecoverableError(fmt::format("{}: Out of memory!", __func__));
    }
```

[↑ Back to docs](rank_features_doc_iterator_impl_cpp_docs.md)

### `free`

```

RankFeaturesDocIterator::~RankFeaturesDocIterator() { std::free(aligned_buffer_); }

```

[↑ Back to docs](rank_features_doc_iterator_impl_cpp_docs.md)

### `from`

```
            }
            // now need to search from buffer_start_doc_id_ + BATCH_OR_LEN
            doc_id = buffer_start_doc_id_ + BATCH_OR_LEN;
```

[↑ Back to docs](rank_features_doc_iterator_impl_cpp_docs.md)


## G

### `GetWeight`

```
            float w = SmallFloat::UInt16ToFloat122(payload);
            score_sum += w * reinterpret_cast<RankFeatureDocIterator *>(children_[j].get(...
```

[↑ Back to docs](rank_features_doc_iterator_impl_cpp_docs.md)

### `get`

```
    for (size_t i = 0; i < num_iterators; i++) {
        auto it = dynamic_cast<const RankFeatureDocIterator *>(children_[i].get());
        if (it ==...
```

[↑ Back to docs](rank_features_doc_iterator_impl_cpp_docs.md)

### `governing`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](rank_features_doc_iterator_impl_cpp_docs.md)


## H

### `https`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](rank_features_doc_iterator_impl_cpp_docs.md)


## I

### `INVALID_ROWID`

```
bool RankFeaturesDocIterator::Next(RowID doc_id) {
    if (doc_id_ != INVALID_ROWID) [[likely]] {
        if (doc_id_ >= doc_id) {
```

[↑ Back to docs](rank_features_doc_iterator_impl_cpp_docs.md)

### `Inc`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](rank_features_doc_iterator_impl_cpp_docs.md)

### `InfiniFlow`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](rank_features_doc_iterator_impl_cpp_docs.md)

### `impl`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](rank_features_doc_iterator_impl_cpp_docs.md)

### `implied`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](rank_features_doc_iterator_impl_cpp_docs.md)

### `import`

```

import :rank_features_doc_iterator;
import :index_defines;
```

[↑ Back to docs](rank_features_doc_iterator_impl_cpp_docs.md)

### `include`

```

#include <cassert>

```

[↑ Back to docs](rank_features_doc_iterator_impl_cpp_docs.md)

### `index_defines`

```
import :rank_features_doc_iterator;
import :index_defines;
import :rank_feature_doc_iterator;
```

[↑ Back to docs](rank_features_doc_iterator_impl_cpp_docs.md)

### `infinity`

```

module infinity_core:rank_features_doc_iterator.impl;

```

[↑ Back to docs](rank_features_doc_iterator_impl_cpp_docs.md)

### `infinity_core`

```

module infinity_core:rank_features_doc_iterator.impl;

```

[↑ Back to docs](rank_features_doc_iterator_impl_cpp_docs.md)

### `infinity_exception`

```
import :logger;
import :infinity_exception;
import :simd_functions;
```

[↑ Back to docs](rank_features_doc_iterator_impl_cpp_docs.md)

### `internal_types`

```

import internal_types;

```

[↑ Back to docs](rank_features_doc_iterator_impl_cpp_docs.md)

### `iterators`

```

RankFeaturesDocIterator::RankFeaturesDocIterator(std::vector<std::unique_ptr<DocIterator>> &&iterators) : MultiDocIterator(std::move(iterators)) {
  ...
```

[↑ Back to docs](rank_features_doc_iterator_impl_cpp_docs.md)


## K

### `KIND`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](rank_features_doc_iterator_impl_cpp_docs.md)


## L

### `LICENSE`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](rank_features_doc_iterator_impl_cpp_docs.md)

### `License`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](rank_features_doc_iterator_impl_cpp_docs.md)

### `Licensed`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](rank_features_doc_iterator_impl_cpp_docs.md)

### `language`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](rank_features_doc_iterator_impl_cpp_docs.md)

### `law`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](rank_features_doc_iterator_impl_cpp_docs.md)

### `licenses`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](rank_features_doc_iterator_impl_cpp_docs.md)

### `likely`

```
bool RankFeaturesDocIterator::Next(RowID doc_id) {
    if (doc_id_ != INVALID_ROWID) [[likely]] {
        if (doc_id_ >= doc_id) {
```

[↑ Back to docs](rank_features_doc_iterator_impl_cpp_docs.md)

### `limitations`

```
// See the License for the specific language governing permissions and
// limitations under the License.

```

[↑ Back to docs](rank_features_doc_iterator_impl_cpp_docs.md)

### `logger`

```
import :multi_doc_iterator;
import :logger;
import :infinity_exception;
```

[↑ Back to docs](rank_features_doc_iterator_impl_cpp_docs.md)


## M

### `MatchCount`

```

u32 RankFeaturesDocIterator::MatchCount() const { return match_cnt_ptr_[doc_id_ - buffer_start_doc_id_]; }

```

[↑ Back to docs](rank_features_doc_iterator_impl_cpp_docs.md)

### `MultiDocIterator`

```

RankFeaturesDocIterator::RankFeaturesDocIterator(std::vector<std::unique_ptr<DocIterator>> &&iterators) : MultiDocIterator(std::move(iterators)) {
  ...
```

[↑ Back to docs](rank_features_doc_iterator_impl_cpp_docs.md)

### `match_cnt`

```
    }
    match_cnt_ptr_ = static_cast<u32 *>(aligned_buffer_);
    payload_ptr_ = reinterpret_cast<u16 *>(match_cnt_ptr_ + BATCH_OR_LEN * num_iterato...
```

[↑ Back to docs](rank_features_doc_iterator_impl_cpp_docs.md)

### `match_cnt_ptr_`

```
    }
    match_cnt_ptr_ = static_cast<u32 *>(aligned_buffer_);
    payload_ptr_ = reinterpret_cast<u16 *>(match_cnt_ptr_ + BATCH_OR_LEN * num_iterato...
```

[↑ Back to docs](rank_features_doc_iterator_impl_cpp_docs.md)

### `may`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](rank_features_doc_iterator_impl_cpp_docs.md)

### `memory`

```
    if (!aligned_buffer_) {
        UnrecoverableError(fmt::format("{}: Out of memory!", __func__));
    }
```

[↑ Back to docs](rank_features_doc_iterator_impl_cpp_docs.md)

### `memset`

```
    static_assert(sizeof(f32) == sizeof(u32));
    memset_bytes_ = sizeof(u32) * BATCH_OR_LEN * 2u * num_iterators;
    const auto alloc_bytes = sizeo...
```

[↑ Back to docs](rank_features_doc_iterator_impl_cpp_docs.md)

### `memset_bytes_`

```
    static_assert(sizeof(f32) == sizeof(u32));
    memset_bytes_ = sizeof(u32) * BATCH_OR_LEN * 2u * num_iterators;
    const auto alloc_bytes = sizeo...
```

[↑ Back to docs](rank_features_doc_iterator_impl_cpp_docs.md)

### `min`

```
            const RowID child_doc_id = child->DocID();
            next_buffer_start_doc_id = std::min(next_buffer_start_doc_id, child_doc_id);
      ...
```

[↑ Back to docs](rank_features_doc_iterator_impl_cpp_docs.md)

### `module`

```

module;

```

[↑ Back to docs](rank_features_doc_iterator_impl_cpp_docs.md)

### `move`

```

RankFeaturesDocIterator::RankFeaturesDocIterator(std::vector<std::unique_ptr<DocIterator>> &&iterators) : MultiDocIterator(std::move(iterators)) {
  ...
```

[↑ Back to docs](rank_features_doc_iterator_impl_cpp_docs.md)

### `multi_doc_iterator`

```
import :rank_feature_doc_iterator;
import :multi_doc_iterator;
import :logger;
```

[↑ Back to docs](rank_features_doc_iterator_impl_cpp_docs.md)


## N

### `Next`

```

bool RankFeaturesDocIterator::Next(RowID doc_id) {
    if (doc_id_ != INVALID_ROWID) [[likely]] {
```

[↑ Back to docs](rank_features_doc_iterator_impl_cpp_docs.md)

### `namespace`

```

namespace infinity {

```

[↑ Back to docs](rank_features_doc_iterator_impl_cpp_docs.md)

### `need`

```
            }
            // now need to search from buffer_start_doc_id_ + BATCH_OR_LEN
            doc_id = buffer_start_doc_id_ + BATCH_OR_LEN;
```

[↑ Back to docs](rank_features_doc_iterator_impl_cpp_docs.md)

### `next_buffer_start_doc_id`

```
    }
    RowID next_buffer_start_doc_id = INVALID_ROWID;
    for (const auto &child : children_) {
```

[↑ Back to docs](rank_features_doc_iterator_impl_cpp_docs.md)

### `not`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](rank_features_doc_iterator_impl_cpp_docs.md)

### `now`

```
        }
        // now buffer_start_doc_id_ <= doc_id_ < doc_id
        if (u32 pos = doc_id - buffer_start_doc_id_; pos < BATCH_OR_LEN) {
```

[↑ Back to docs](rank_features_doc_iterator_impl_cpp_docs.md)

### `nullptr`

```
        auto it = dynamic_cast<const RankFeatureDocIterator *>(children_[i].get());
        if (it == nullptr) {
            UnrecoverableError("RankF...
```

[↑ Back to docs](rank_features_doc_iterator_impl_cpp_docs.md)

### `num_iterators`

```
    estimate_iterate_cost_ = {};
    const size_t num_iterators = children_.size();
    for (size_t i = 0; i < num_iterators; i++) {
```

[↑ Back to docs](rank_features_doc_iterator_impl_cpp_docs.md)


## O

### `Out`

```
    if (!aligned_buffer_) {
        UnrecoverableError(fmt::format("{}: Out of memory!", __func__));
    }
```

[↑ Back to docs](rank_features_doc_iterator_impl_cpp_docs.md)

### `obtain`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](rank_features_doc_iterator_impl_cpp_docs.md)

### `only`

```
        if (it == nullptr) {
            UnrecoverableError("RankFeaturesDocIterator only supports RankFeatureDocIterator");
        }
```

[↑ Back to docs](rank_features_doc_iterator_impl_cpp_docs.md)

### `org`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](rank_features_doc_iterator_impl_cpp_docs.md)


## P

### `payload`

```
    match_cnt_ptr_ = static_cast<u32 *>(aligned_buffer_);
    payload_ptr_ = reinterpret_cast<u16 *>(match_cnt_ptr_ + BATCH_OR_LEN * num_iterators);
 ...
```

[↑ Back to docs](rank_features_doc_iterator_impl_cpp_docs.md)

### `payload_ptr_`

```
    match_cnt_ptr_ = static_cast<u32 *>(aligned_buffer_);
    payload_ptr_ = reinterpret_cast<u16 *>(match_cnt_ptr_ + BATCH_OR_LEN * num_iterators);
 ...
```

[↑ Back to docs](rank_features_doc_iterator_impl_cpp_docs.md)

### `permissions`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](rank_features_doc_iterator_impl_cpp_docs.md)

### `pos`

```
        // now buffer_start_doc_id_ <= doc_id_ < doc_id
        if (u32 pos = doc_id - buffer_start_doc_id_; pos < BATCH_OR_LEN) {
            for (; ...
```

[↑ Back to docs](rank_features_doc_iterator_impl_cpp_docs.md)


## R

### `RankFeatureDocIterator`

```
    for (size_t i = 0; i < num_iterators; i++) {
        auto it = dynamic_cast<const RankFeatureDocIterator *>(children_[i].get());
        if (it ==...
```

[↑ Back to docs](rank_features_doc_iterator_impl_cpp_docs.md)

### `RankFeaturesDocIterator`

```

RankFeaturesDocIterator::RankFeaturesDocIterator(std::vector<std::unique_ptr<DocIterator>> &&iterators) : MultiDocIterator(std::move(iterators)) {
  ...
```

[↑ Back to docs](rank_features_doc_iterator_impl_cpp_docs.md)

### `RowID`

```

bool RankFeaturesDocIterator::Next(RowID doc_id) {
    if (doc_id_ != INVALID_ROWID) [[likely]] {
```

[↑ Back to docs](rank_features_doc_iterator_impl_cpp_docs.md)

### `rank_feature_doc_iterator`

```
import :index_defines;
import :rank_feature_doc_iterator;
import :multi_doc_iterator;
```

[↑ Back to docs](rank_features_doc_iterator_impl_cpp_docs.md)

### `rank_features_doc_iterator`

```

module infinity_core:rank_features_doc_iterator.impl;

```

[↑ Back to docs](rank_features_doc_iterator_impl_cpp_docs.md)

### `reinterpret_cast`

```
    match_cnt_ptr_ = static_cast<u32 *>(aligned_buffer_);
    payload_ptr_ = reinterpret_cast<u16 *>(match_cnt_ptr_ + BATCH_OR_LEN * num_iterators);
 ...
```

[↑ Back to docs](rank_features_doc_iterator_impl_cpp_docs.md)

### `required`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](rank_features_doc_iterator_impl_cpp_docs.md)

### `reserved`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](rank_features_doc_iterator_impl_cpp_docs.md)

### `return`

```
        if (doc_id_ >= doc_id) {
            return true;
        }
```

[↑ Back to docs](rank_features_doc_iterator_impl_cpp_docs.md)

### `rights`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](rank_features_doc_iterator_impl_cpp_docs.md)


## S

### `Score`

```

float RankFeaturesDocIterator::Score() { return score_sum_ptr_[doc_id_ - buffer_start_doc_id_]; }

```

[↑ Back to docs](rank_features_doc_iterator_impl_cpp_docs.md)

### `See`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](rank_features_doc_iterator_impl_cpp_docs.md)

### `SmallFloat`

```
            }
            float w = SmallFloat::UInt16ToFloat122(payload);
            score_sum += w * reinterpret_cast<RankFeatureDocIterator *>(chi...
```

[↑ Back to docs](rank_features_doc_iterator_impl_cpp_docs.md)

### `score_sum`

```
    payload_ptr_ = reinterpret_cast<u16 *>(match_cnt_ptr_ + BATCH_OR_LEN * num_iterators);
    score_sum_ptr_ = reinterpret_cast<f32 *>(payload_ptr_ +...
```

[↑ Back to docs](rank_features_doc_iterator_impl_cpp_docs.md)

### `score_sum_ptr_`

```
    payload_ptr_ = reinterpret_cast<u16 *>(match_cnt_ptr_ + BATCH_OR_LEN * num_iterators);
    score_sum_ptr_ = reinterpret_cast<f32 *>(payload_ptr_ +...
```

[↑ Back to docs](rank_features_doc_iterator_impl_cpp_docs.md)

### `search`

```
            }
            // now need to search from buffer_start_doc_id_ + BATCH_OR_LEN
            doc_id = buffer_start_doc_id_ + BATCH_OR_LEN;
```

[↑ Back to docs](rank_features_doc_iterator_impl_cpp_docs.md)

### `simd_functions`

```
import :infinity_exception;
import :simd_functions;
import :smallfloat;
```

[↑ Back to docs](rank_features_doc_iterator_impl_cpp_docs.md)

### `size`

```
    estimate_iterate_cost_ = {};
    const size_t num_iterators = children_.size();
    for (size_t i = 0; i < num_iterators; i++) {
```

[↑ Back to docs](rank_features_doc_iterator_impl_cpp_docs.md)

### `size_t`

```
    estimate_iterate_cost_ = {};
    const size_t num_iterators = children_.size();
    for (size_t i = 0; i < num_iterators; i++) {
```

[↑ Back to docs](rank_features_doc_iterator_impl_cpp_docs.md)

### `sizeof`

```
    }
    static_assert(sizeof(f32) == sizeof(u32));
    memset_bytes_ = sizeof(u32) * BATCH_OR_LEN * 2u * num_iterators;
```

[↑ Back to docs](rank_features_doc_iterator_impl_cpp_docs.md)

### `smallfloat`

```
import :simd_functions;
import :smallfloat;
import :default_values;
```

[↑ Back to docs](rank_features_doc_iterator_impl_cpp_docs.md)

### `software`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](rank_features_doc_iterator_impl_cpp_docs.md)

### `specific`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](rank_features_doc_iterator_impl_cpp_docs.md)

### `static_assert`

```
    }
    static_assert(sizeof(f32) == sizeof(u32));
    memset_bytes_ = sizeof(u32) * BATCH_OR_LEN * 2u * num_iterators;
```

[↑ Back to docs](rank_features_doc_iterator_impl_cpp_docs.md)

### `static_cast`

```
    }
    match_cnt_ptr_ = static_cast<u32 *>(aligned_buffer_);
    payload_ptr_ = reinterpret_cast<u16 *>(match_cnt_ptr_ + BATCH_OR_LEN * num_iterato...
```

[↑ Back to docs](rank_features_doc_iterator_impl_cpp_docs.md)

### `std`

```

import std.compat;
import third_party;
```

[↑ Back to docs](rank_features_doc_iterator_impl_cpp_docs.md)

### `supports`

```
        if (it == nullptr) {
            UnrecoverableError("RankFeaturesDocIterator only supports RankFeatureDocIterator");
        }
```

[↑ Back to docs](rank_features_doc_iterator_impl_cpp_docs.md)


## T

### `the`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](rank_features_doc_iterator_impl_cpp_docs.md)

### `third_party`

```
import std.compat;
import third_party;

```

[↑ Back to docs](rank_features_doc_iterator_impl_cpp_docs.md)

### `this`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](rank_features_doc_iterator_impl_cpp_docs.md)

### `true`

```
        if (doc_id_ >= doc_id) {
            return true;
        }
```

[↑ Back to docs](rank_features_doc_iterator_impl_cpp_docs.md)


## U

### `UInt16ToFloat122`

```
            }
            float w = SmallFloat::UInt16ToFloat122(payload);
            score_sum += w * reinterpret_cast<RankFeatureDocIterator *>(chi...
```

[↑ Back to docs](rank_features_doc_iterator_impl_cpp_docs.md)

### `Unless`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](rank_features_doc_iterator_impl_cpp_docs.md)

### `UnrecoverableError`

```
        if (it == nullptr) {
            UnrecoverableError("RankFeaturesDocIterator only supports RankFeatureDocIterator");
        }
```

[↑ Back to docs](rank_features_doc_iterator_impl_cpp_docs.md)

### `u16`

```
    match_cnt_ptr_ = static_cast<u32 *>(aligned_buffer_);
    payload_ptr_ = reinterpret_cast<u16 *>(match_cnt_ptr_ + BATCH_OR_LEN * num_iterators);
 ...
```

[↑ Back to docs](rank_features_doc_iterator_impl_cpp_docs.md)

### `u32`

```
    }
    static_assert(sizeof(f32) == sizeof(u32));
    memset_bytes_ = sizeof(u32) * BATCH_OR_LEN * 2u * num_iterators;
```

[↑ Back to docs](rank_features_doc_iterator_impl_cpp_docs.md)

### `under`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](rank_features_doc_iterator_impl_cpp_docs.md)

### `unique_ptr`

```

RankFeaturesDocIterator::RankFeaturesDocIterator(std::vector<std::unique_ptr<DocIterator>> &&iterators) : MultiDocIterator(std::move(iterators)) {
  ...
```

[↑ Back to docs](rank_features_doc_iterator_impl_cpp_docs.md)

### `use`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](rank_features_doc_iterator_impl_cpp_docs.md)


## V

### `Version`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](rank_features_doc_iterator_impl_cpp_docs.md)

### `vector`

```

RankFeaturesDocIterator::RankFeaturesDocIterator(std::vector<std::unique_ptr<DocIterator>> &&iterators) : MultiDocIterator(std::move(iterators)) {
  ...
```

[↑ Back to docs](rank_features_doc_iterator_impl_cpp_docs.md)

### `void`

```

void RankFeaturesDocIterator::DecodeFrom(const RowID buffer_start_doc_id) {
    buffer_start_doc_id_ = buffer_start_doc_id;
```

[↑ Back to docs](rank_features_doc_iterator_impl_cpp_docs.md)


## W

### `WARRANTIES`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](rank_features_doc_iterator_impl_cpp_docs.md)

### `WITHOUT`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](rank_features_doc_iterator_impl_cpp_docs.md)

### `with`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](rank_features_doc_iterator_impl_cpp_docs.md)

### `writing`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](rank_features_doc_iterator_impl_cpp_docs.md)

### `www`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](rank_features_doc_iterator_impl_cpp_docs.md)


## Y

### `You`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](rank_features_doc_iterator_impl_cpp_docs.md)

### `you`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](rank_features_doc_iterator_impl_cpp_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
