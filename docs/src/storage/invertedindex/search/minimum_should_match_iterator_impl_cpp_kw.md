# Keywords Index: minimum_should_match_iterator_impl.cpp

**Source:** `src/storage/invertedindex/search/minimum_should_match_iterator_impl.cpp`
**Total Keywords:** 172

---


## A

### `ANY`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](minimum_should_match_iterator_impl_cpp_docs.md)

### `All`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](minimum_should_match_iterator_impl_cpp_docs.md)

### `Apache`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](minimum_should_match_iterator_impl_cpp_docs.md)

### `accept`

```
            case DocIteratorType::kPhraseIterator: {
                // acceptable
                break;
```

[↑ Back to docs](minimum_should_match_iterator_impl_cpp_docs.md)

### `acceptable`

```
            case DocIteratorType::kPhraseIterator: {
                // acceptable
                break;
```

[↑ Back to docs](minimum_should_match_iterator_impl_cpp_docs.md)

### `advance`

```
        while (lead_.size() + tail_size_ >= minimum_should_match_) {
            // advance tail
            if (const auto tail_idx = PopFromTailHeap...
```

[↑ Back to docs](minimum_should_match_iterator_impl_cpp_docs.md)

### `agreed`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](minimum_should_match_iterator_impl_cpp_docs.md)

### `and`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](minimum_should_match_iterator_impl_cpp_docs.md)

### `apache`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](minimum_should_match_iterator_impl_cpp_docs.md)

### `applicable`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](minimum_should_match_iterator_impl_cpp_docs.md)

### `assert`

```

#include <cassert>

```

[↑ Back to docs](minimum_should_match_iterator_impl_cpp_docs.md)

### `auto`

```
    // validate children
    for (const auto &child : children_) {
        switch (child->GetType()) {
```

[↑ Back to docs](minimum_should_match_iterator_impl_cpp_docs.md)


## B

### `BASIS`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](minimum_should_match_iterator_impl_cpp_docs.md)

### `BM25ScoreUpperBound`

```
    for (const auto &child : children_) {
        bm25_score_upper_bound_ += child->BM25ScoreUpperBound();
        estimate_iterate_cost_ += child->Ge...
```

[↑ Back to docs](minimum_should_match_iterator_impl_cpp_docs.md)

### `back`

```
        while (HeadHeapTop() == doc_id) {
            lead_.push_back(PopFromHeadHeap());
        }
```

[↑ Back to docs](minimum_should_match_iterator_impl_cpp_docs.md)

### `base_threshold`

```
    threshold_ = threshold;
    const float base_threshold = threshold - BM25ScoreUpperBound();
    for (const auto &it : children_) {
```

[↑ Back to docs](minimum_should_match_iterator_impl_cpp_docs.md)

### `begin`

```
        lead_.resize(children_.size());
        std::iota(lead_.begin(), lead_.end(), 0u);
    } else if (doc_id_ >= doc_id) {
```

[↑ Back to docs](minimum_should_match_iterator_impl_cpp_docs.md)

### `bm25_score_upper_bound_`

```
    score_cache_docid_ = INVALID_ROWID;
    bm25_score_upper_bound_ = 0.0f;
    estimate_iterate_cost_ = {};
```

[↑ Back to docs](minimum_should_match_iterator_impl_cpp_docs.md)

### `bool`

```

bool MinimumShouldMatchIterator::Next(RowID doc_id) {
    if (doc_id_ == INVALID_ROWID) {
```

[↑ Back to docs](minimum_should_match_iterator_impl_cpp_docs.md)

### `break`

```
                // acceptable
                break;
            }
```

[↑ Back to docs](minimum_should_match_iterator_impl_cpp_docs.md)


## C

### `CONDITIONS`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](minimum_should_match_iterator_impl_cpp_docs.md)

### `Copyright`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](minimum_should_match_iterator_impl_cpp_docs.md)

### `can`

```
            default: {
                UnrecoverableError("MinimumShouldMatchIterator can only accept TermDocIterator or PhraseIterator as children");...
```

[↑ Back to docs](minimum_should_match_iterator_impl_cpp_docs.md)

### `case`

```
        switch (child->GetType()) {
            case DocIteratorType::kTermDocIterator:
            case DocIteratorType::kPhraseIterator: {
```

[↑ Back to docs](minimum_should_match_iterator_impl_cpp_docs.md)

### `cassert`

```

#include <cassert>

```

[↑ Back to docs](minimum_should_match_iterator_impl_cpp_docs.md)

### `child`

```
#ifndef NDEBUG
    // validate children
    for (const auto &child : children_) {
```

[↑ Back to docs](minimum_should_match_iterator_impl_cpp_docs.md)

### `children`

```
#ifndef NDEBUG
    // validate children
    for (const auto &child : children_) {
```

[↑ Back to docs](minimum_should_match_iterator_impl_cpp_docs.md)

### `children_`

```
    // validate children
    for (const auto &child : children_) {
        switch (child->GetType()) {
```

[↑ Back to docs](minimum_should_match_iterator_impl_cpp_docs.md)

### `clear`

```
        }
        lead_.clear();
        while (HeadHeapTop() < doc_id) {
```

[↑ Back to docs](minimum_should_match_iterator_impl_cpp_docs.md)

### `code`

```
u32 MinimumShouldMatchIterator::MatchCount() const {
    UnrecoverableError("Unreachable code");
    return {};
```

[↑ Back to docs](minimum_should_match_iterator_impl_cpp_docs.md)

### `comp`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](minimum_should_match_iterator_impl_cpp_docs.md)

### `compliance`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](minimum_should_match_iterator_impl_cpp_docs.md)

### `const`

```

MinimumShouldMatchIterator::MinimumShouldMatchIterator(std::vector<std::unique_ptr<DocIterator>> &&iterators, const u32 minimum_should_match)
    : M...
```

[↑ Back to docs](minimum_should_match_iterator_impl_cpp_docs.md)

### `copy`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](minimum_should_match_iterator_impl_cpp_docs.md)


## D

### `DocID`

```
            if (const auto tail_idx = PopFromTailHeap(); children_[tail_idx]->Next(doc_id)) {
                if (children_[tail_idx]->DocID() > doc_i...
```

[↑ Back to docs](minimum_should_match_iterator_impl_cpp_docs.md)

### `DocIterator`

```

MinimumShouldMatchIterator::MinimumShouldMatchIterator(std::vector<std::unique_ptr<DocIterator>> &&iterators, const u32 minimum_should_match)
    : M...
```

[↑ Back to docs](minimum_should_match_iterator_impl_cpp_docs.md)

### `DocIteratorType`

```
        switch (child->GetType()) {
            case DocIteratorType::kTermDocIterator:
            case DocIteratorType::kPhraseIterator: {
```

[↑ Back to docs](minimum_should_match_iterator_impl_cpp_docs.md)

### `default`

```
            }
            default: {
                UnrecoverableError("MinimumShouldMatchIterator can only accept TermDocIterator or PhraseIterator ...
```

[↑ Back to docs](minimum_should_match_iterator_impl_cpp_docs.md)

### `distributed`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](minimum_should_match_iterator_impl_cpp_docs.md)

### `doc_id`

```

bool MinimumShouldMatchIterator::Next(RowID doc_id) {
    if (doc_id_ == INVALID_ROWID) {
```

[↑ Back to docs](minimum_should_match_iterator_impl_cpp_docs.md)

### `doc_id_`

```
bool MinimumShouldMatchIterator::Next(RowID doc_id) {
    if (doc_id_ == INVALID_ROWID) {
        // Initialize once.
```

[↑ Back to docs](minimum_should_match_iterator_impl_cpp_docs.md)


## E

### `either`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](minimum_should_match_iterator_impl_cpp_docs.md)

### `else`

```
        std::iota(lead_.begin(), lead_.end(), 0u);
    } else if (doc_id_ >= doc_id) {
        return true;
```

[↑ Back to docs](minimum_should_match_iterator_impl_cpp_docs.md)

### `empty`

```
RowID MinimumShouldMatchIterator::HeadHeapTop() const {
    if (head_heap_.empty()) {
        return INVALID_ROWID;
```

[↑ Back to docs](minimum_should_match_iterator_impl_cpp_docs.md)

### `end`

```
    }
#endif
    if (minimum_should_match_ <= 1u) {
```

[↑ Back to docs](minimum_should_match_iterator_impl_cpp_docs.md)

### `endif`

```
    }
#endif
    if (minimum_should_match_ <= 1u) {
```

[↑ Back to docs](minimum_should_match_iterator_impl_cpp_docs.md)

### `estimate_iterate_cost_`

```
    bm25_score_upper_bound_ = 0.0f;
    estimate_iterate_cost_ = {};
    for (const auto &child : children_) {
```

[↑ Back to docs](minimum_should_match_iterator_impl_cpp_docs.md)

### `except`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](minimum_should_match_iterator_impl_cpp_docs.md)

### `express`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](minimum_should_match_iterator_impl_cpp_docs.md)


## F

### `false`

```
            doc_id_ = INVALID_ROWID;
            return false;
        }
```

[↑ Back to docs](minimum_should_match_iterator_impl_cpp_docs.md)

### `file`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](minimum_should_match_iterator_impl_cpp_docs.md)

### `float`

```

void MinimumShouldMatchIterator::UpdateScoreThreshold(const float threshold) {
    if (threshold <= threshold_) {
```

[↑ Back to docs](minimum_should_match_iterator_impl_cpp_docs.md)

### `for`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](minimum_should_match_iterator_impl_cpp_docs.md)

### `front`

```
    }
    return children_[head_heap_.front()]->DocID();
}
```

[↑ Back to docs](minimum_should_match_iterator_impl_cpp_docs.md)


## G

### `GetEstimateIterateCost`

```
        bm25_score_upper_bound_ += child->BM25ScoreUpperBound();
        estimate_iterate_cost_ += child->GetEstimateIterateCost();
    }
```

[↑ Back to docs](minimum_should_match_iterator_impl_cpp_docs.md)

### `GetType`

```
    for (const auto &child : children_) {
        switch (child->GetType()) {
            case DocIteratorType::kTermDocIterator:
```

[↑ Back to docs](minimum_should_match_iterator_impl_cpp_docs.md)

### `governing`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](minimum_should_match_iterator_impl_cpp_docs.md)


## H

### `HeadHeapTop`

```
        lead_.clear();
        while (HeadHeapTop() < doc_id) {
            const auto idx = PopFromHeadHeap();
```

[↑ Back to docs](minimum_should_match_iterator_impl_cpp_docs.md)

### `have`

```
    if (minimum_should_match_ <= 1u) {
        UnrecoverableError("MinimumShouldMatchIterator should have minimum_should_match > 1");
    }
```

[↑ Back to docs](minimum_should_match_iterator_impl_cpp_docs.md)

### `have_pop`

```
        for (const auto idx : lead_) {
            if (const auto [have_pop, pop_idx] = PushToTailHeap(idx); have_pop) {
                if (children_...
```

[↑ Back to docs](minimum_should_match_iterator_impl_cpp_docs.md)

### `head_heap_`

```
        }
        if (tail_size_ + head_heap_.size() < minimum_should_match_) {
            doc_id_ = INVALID_ROWID;
```

[↑ Back to docs](minimum_should_match_iterator_impl_cpp_docs.md)

### `https`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](minimum_should_match_iterator_impl_cpp_docs.md)


## I

### `INVALID_ROWID`

```
    tail_heap_.resize(minimum_should_match_ - 1u);
    score_cache_docid_ = INVALID_ROWID;
    bm25_score_upper_bound_ = 0.0f;
```

[↑ Back to docs](minimum_should_match_iterator_impl_cpp_docs.md)

### `Inc`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](minimum_should_match_iterator_impl_cpp_docs.md)

### `InfiniFlow`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](minimum_should_match_iterator_impl_cpp_docs.md)

### `Initialize`

```
    if (doc_id_ == INVALID_ROWID) {
        // Initialize once.
        lead_.resize(children_.size());
```

[↑ Back to docs](minimum_should_match_iterator_impl_cpp_docs.md)

### `idx`

```
    for (;; ++doc_id) {
        for (const auto idx : lead_) {
            if (const auto [have_pop, pop_idx] = PushToTailHeap(idx); have_pop) {
```

[↑ Back to docs](minimum_should_match_iterator_impl_cpp_docs.md)

### `ifndef`

```
    : MultiDocIterator(std::move(iterators)), minimum_should_match_(minimum_should_match) {
#ifndef NDEBUG
    // validate children
```

[↑ Back to docs](minimum_should_match_iterator_impl_cpp_docs.md)

### `impl`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](minimum_should_match_iterator_impl_cpp_docs.md)

### `implied`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](minimum_should_match_iterator_impl_cpp_docs.md)

### `import`

```

import :minimum_should_match_iterator;
import :index_defines;
```

[↑ Back to docs](minimum_should_match_iterator_impl_cpp_docs.md)

### `include`

```

#include <cassert>

```

[↑ Back to docs](minimum_should_match_iterator_impl_cpp_docs.md)

### `index_defines`

```
import :minimum_should_match_iterator;
import :index_defines;
import :multi_doc_iterator;
```

[↑ Back to docs](minimum_should_match_iterator_impl_cpp_docs.md)

### `infinity`

```

module infinity_core:minimum_should_match_iterator.impl;

```

[↑ Back to docs](minimum_should_match_iterator_impl_cpp_docs.md)

### `infinity_core`

```

module infinity_core:minimum_should_match_iterator.impl;

```

[↑ Back to docs](minimum_should_match_iterator_impl_cpp_docs.md)

### `infinity_exception`

```
import :logger;
import :infinity_exception;

```

[↑ Back to docs](minimum_should_match_iterator_impl_cpp_docs.md)

### `internal_types`

```

import internal_types;

```

[↑ Back to docs](minimum_should_match_iterator_impl_cpp_docs.md)

### `iota`

```
        lead_.resize(children_.size());
        std::iota(lead_.begin(), lead_.end(), 0u);
    } else if (doc_id_ >= doc_id) {
```

[↑ Back to docs](minimum_should_match_iterator_impl_cpp_docs.md)

### `iterators`

```

MinimumShouldMatchIterator::MinimumShouldMatchIterator(std::vector<std::unique_ptr<DocIterator>> &&iterators, const u32 minimum_should_match)
    : M...
```

[↑ Back to docs](minimum_should_match_iterator_impl_cpp_docs.md)


## K

### `KIND`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](minimum_should_match_iterator_impl_cpp_docs.md)


## L

### `LICENSE`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](minimum_should_match_iterator_impl_cpp_docs.md)

### `License`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](minimum_should_match_iterator_impl_cpp_docs.md)

### `Licensed`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](minimum_should_match_iterator_impl_cpp_docs.md)

### `language`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](minimum_should_match_iterator_impl_cpp_docs.md)

### `law`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](minimum_should_match_iterator_impl_cpp_docs.md)

### `lead_`

```
        // Initialize once.
        lead_.resize(children_.size());
        std::iota(lead_.begin(), lead_.end(), 0u);
```

[↑ Back to docs](minimum_should_match_iterator_impl_cpp_docs.md)

### `lhs`

```
    head_heap_.push_back(idx);
    std::push_heap(head_heap_.begin(), head_heap_.end(), [&](const u32 lhs, const u32 rhs) {
        return children_[l...
```

[↑ Back to docs](minimum_should_match_iterator_impl_cpp_docs.md)

### `licenses`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](minimum_should_match_iterator_impl_cpp_docs.md)

### `limitations`

```
// See the License for the specific language governing permissions and
// limitations under the License.

```

[↑ Back to docs](minimum_should_match_iterator_impl_cpp_docs.md)

### `logger`

```
import :multi_doc_iterator;
import :logger;
import :infinity_exception;
```

[↑ Back to docs](minimum_should_match_iterator_impl_cpp_docs.md)


## M

### `MatchCount`

```

u32 MinimumShouldMatchIterator::MatchCount() const {
    UnrecoverableError("Unreachable code");
```

[↑ Back to docs](minimum_should_match_iterator_impl_cpp_docs.md)

### `MinimumShouldMatchIterator`

```

MinimumShouldMatchIterator::MinimumShouldMatchIterator(std::vector<std::unique_ptr<DocIterator>> &&iterators, const u32 minimum_should_match)
    : M...
```

[↑ Back to docs](minimum_should_match_iterator_impl_cpp_docs.md)

### `MultiDocIterator`

```
MinimumShouldMatchIterator::MinimumShouldMatchIterator(std::vector<std::unique_ptr<DocIterator>> &&iterators, const u32 minimum_should_match)
    : Mu...
```

[↑ Back to docs](minimum_should_match_iterator_impl_cpp_docs.md)

### `max`

```
    for (const auto &it : children_) {
        const float new_threshold = std::max(0.0f, base_threshold + it->BM25ScoreUpperBound());
        it->Upd...
```

[↑ Back to docs](minimum_should_match_iterator_impl_cpp_docs.md)

### `may`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](minimum_should_match_iterator_impl_cpp_docs.md)

### `minimum_should_match`

```

module infinity_core:minimum_should_match_iterator.impl;

```

[↑ Back to docs](minimum_should_match_iterator_impl_cpp_docs.md)

### `minimum_should_match_`

```

module infinity_core:minimum_should_match_iterator.impl;

```

[↑ Back to docs](minimum_should_match_iterator_impl_cpp_docs.md)

### `minimum_should_match_iterator`

```

module infinity_core:minimum_should_match_iterator.impl;

```

[↑ Back to docs](minimum_should_match_iterator_impl_cpp_docs.md)

### `module`

```

module;

```

[↑ Back to docs](minimum_should_match_iterator_impl_cpp_docs.md)

### `move`

```
MinimumShouldMatchIterator::MinimumShouldMatchIterator(std::vector<std::unique_ptr<DocIterator>> &&iterators, const u32 minimum_should_match)
    : Mu...
```

[↑ Back to docs](minimum_should_match_iterator_impl_cpp_docs.md)

### `multi_doc_iterator`

```
import :index_defines;
import :multi_doc_iterator;
import :logger;
```

[↑ Back to docs](minimum_should_match_iterator_impl_cpp_docs.md)


## N

### `NDEBUG`

```
    : MultiDocIterator(std::move(iterators)), minimum_should_match_(minimum_should_match) {
#ifndef NDEBUG
    // validate children
```

[↑ Back to docs](minimum_should_match_iterator_impl_cpp_docs.md)

### `Next`

```

bool MinimumShouldMatchIterator::Next(RowID doc_id) {
    if (doc_id_ == INVALID_ROWID) {
```

[↑ Back to docs](minimum_should_match_iterator_impl_cpp_docs.md)

### `namespace`

```

namespace infinity {

```

[↑ Back to docs](minimum_should_match_iterator_impl_cpp_docs.md)

### `new_threshold`

```
    for (const auto &it : children_) {
        const float new_threshold = std::max(0.0f, base_threshold + it->BM25ScoreUpperBound());
        it->Upd...
```

[↑ Back to docs](minimum_should_match_iterator_impl_cpp_docs.md)

### `not`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](minimum_should_match_iterator_impl_cpp_docs.md)

### `numeric_limits`

```
        std::push_heap(tail_heap_.begin(), tail_heap_.begin() + tail_size_, comp);
        return {false, std::numeric_limits<u32>::max()};
    }
```

[↑ Back to docs](minimum_should_match_iterator_impl_cpp_docs.md)


## O

### `obtain`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](minimum_should_match_iterator_impl_cpp_docs.md)

### `once`

```
    if (doc_id_ == INVALID_ROWID) {
        // Initialize once.
        lead_.resize(children_.size());
```

[↑ Back to docs](minimum_should_match_iterator_impl_cpp_docs.md)

### `only`

```
            default: {
                UnrecoverableError("MinimumShouldMatchIterator can only accept TermDocIterator or PhraseIterator as children");...
```

[↑ Back to docs](minimum_should_match_iterator_impl_cpp_docs.md)

### `org`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](minimum_should_match_iterator_impl_cpp_docs.md)


## P

### `PhraseIterator`

```
            case DocIteratorType::kTermDocIterator:
            case DocIteratorType::kPhraseIterator: {
                // acceptable
```

[↑ Back to docs](minimum_should_match_iterator_impl_cpp_docs.md)

### `PopFromHeadHeap`

```
        while (HeadHeapTop() < doc_id) {
            const auto idx = PopFromHeadHeap();
            if (const auto [have_pop, pop_idx] = PushToTailHe...
```

[↑ Back to docs](minimum_should_match_iterator_impl_cpp_docs.md)

### `PopFromTailHeap`

```
            // advance tail
            if (const auto tail_idx = PopFromTailHeap(); children_[tail_idx]->Next(doc_id)) {
                if (children...
```

[↑ Back to docs](minimum_should_match_iterator_impl_cpp_docs.md)

### `PushToHeadHeap`

```
                if (children_[pop_idx]->Next(doc_id)) {
                    PushToHeadHeap(pop_idx);
                }
```

[↑ Back to docs](minimum_should_match_iterator_impl_cpp_docs.md)

### `PushToTailHeap`

```
        for (const auto idx : lead_) {
            if (const auto [have_pop, pop_idx] = PushToTailHeap(idx); have_pop) {
                if (children_...
```

[↑ Back to docs](minimum_should_match_iterator_impl_cpp_docs.md)

### `pair`

```

std::pair<bool, u32> MinimumShouldMatchIterator::PushToTailHeap(const u32 idx) {
    auto comp = [&](const u32 lhs, const u32 rhs) { return children_...
```

[↑ Back to docs](minimum_should_match_iterator_impl_cpp_docs.md)

### `permissions`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](minimum_should_match_iterator_impl_cpp_docs.md)

### `pop_back`

```
    const u32 idx = head_heap_.back();
    head_heap_.pop_back();
    return idx;
```

[↑ Back to docs](minimum_should_match_iterator_impl_cpp_docs.md)

### `pop_heap`

```
    assert(!head_heap_.empty());
    std::pop_heap(head_heap_.begin(), head_heap_.end(), [&](const u32 lhs, const u32 rhs) {
        return children_[...
```

[↑ Back to docs](minimum_should_match_iterator_impl_cpp_docs.md)

### `pop_idx`

```
        for (const auto idx : lead_) {
            if (const auto [have_pop, pop_idx] = PushToTailHeap(idx); have_pop) {
                if (children_...
```

[↑ Back to docs](minimum_should_match_iterator_impl_cpp_docs.md)

### `push_back`

```
        while (HeadHeapTop() == doc_id) {
            lead_.push_back(PopFromHeadHeap());
        }
```

[↑ Back to docs](minimum_should_match_iterator_impl_cpp_docs.md)

### `push_heap`

```
    head_heap_.push_back(idx);
    std::push_heap(head_heap_.begin(), head_heap_.end(), [&](const u32 lhs, const u32 rhs) {
        return children_[l...
```

[↑ Back to docs](minimum_should_match_iterator_impl_cpp_docs.md)


## R

### `RowID`

```

bool MinimumShouldMatchIterator::Next(RowID doc_id) {
    if (doc_id_ == INVALID_ROWID) {
```

[↑ Back to docs](minimum_should_match_iterator_impl_cpp_docs.md)

### `required`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](minimum_should_match_iterator_impl_cpp_docs.md)

### `reserved`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](minimum_should_match_iterator_impl_cpp_docs.md)

### `resize`

```
    }
    tail_heap_.resize(minimum_should_match_ - 1u);
    score_cache_docid_ = INVALID_ROWID;
```

[↑ Back to docs](minimum_should_match_iterator_impl_cpp_docs.md)

### `result`

```
    }
    const auto result = tail_heap_.front();
    std::pop_heap(tail_heap_.begin(), tail_heap_.end(), comp);
```

[↑ Back to docs](minimum_should_match_iterator_impl_cpp_docs.md)

### `return`

```
    if (threshold <= threshold_) {
        return;
    }
```

[↑ Back to docs](minimum_should_match_iterator_impl_cpp_docs.md)

### `rhs`

```
    head_heap_.push_back(idx);
    std::push_heap(head_heap_.begin(), head_heap_.end(), [&](const u32 lhs, const u32 rhs) {
        return children_[l...
```

[↑ Back to docs](minimum_should_match_iterator_impl_cpp_docs.md)

### `rights`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](minimum_should_match_iterator_impl_cpp_docs.md)


## S

### `Score`

```
    for (const auto &child : children_) {
        bm25_score_upper_bound_ += child->BM25ScoreUpperBound();
        estimate_iterate_cost_ += child->Ge...
```

[↑ Back to docs](minimum_should_match_iterator_impl_cpp_docs.md)

### `See`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](minimum_should_match_iterator_impl_cpp_docs.md)

### `score_cache_`

```
    tail_heap_.resize(minimum_should_match_ - 1u);
    score_cache_docid_ = INVALID_ROWID;
    bm25_score_upper_bound_ = 0.0f;
```

[↑ Back to docs](minimum_should_match_iterator_impl_cpp_docs.md)

### `score_cache_docid_`

```
    tail_heap_.resize(minimum_should_match_ - 1u);
    score_cache_docid_ = INVALID_ROWID;
    bm25_score_upper_bound_ = 0.0f;
```

[↑ Back to docs](minimum_should_match_iterator_impl_cpp_docs.md)

### `should`

```

module infinity_core:minimum_should_match_iterator.impl;

```

[↑ Back to docs](minimum_should_match_iterator_impl_cpp_docs.md)

### `size`

```
    }
    tail_heap_.resize(minimum_should_match_ - 1u);
    score_cache_docid_ = INVALID_ROWID;
```

[↑ Back to docs](minimum_should_match_iterator_impl_cpp_docs.md)

### `software`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](minimum_should_match_iterator_impl_cpp_docs.md)

### `specific`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](minimum_should_match_iterator_impl_cpp_docs.md)

### `std`

```

import std;

```

[↑ Back to docs](minimum_should_match_iterator_impl_cpp_docs.md)

### `sum_score`

```
    }
    float sum_score = 0;
    for (const auto idx : lead_) {
```

[↑ Back to docs](minimum_should_match_iterator_impl_cpp_docs.md)

### `switch`

```
    for (const auto &child : children_) {
        switch (child->GetType()) {
            case DocIteratorType::kTermDocIterator:
```

[↑ Back to docs](minimum_should_match_iterator_impl_cpp_docs.md)


## T

### `TermDocIterator`

```
        switch (child->GetType()) {
            case DocIteratorType::kTermDocIterator:
            case DocIteratorType::kPhraseIterator: {
```

[↑ Back to docs](minimum_should_match_iterator_impl_cpp_docs.md)

### `tail`

```
    }
    tail_heap_.resize(minimum_should_match_ - 1u);
    score_cache_docid_ = INVALID_ROWID;
```

[↑ Back to docs](minimum_should_match_iterator_impl_cpp_docs.md)

### `tail_heap_`

```
    }
    tail_heap_.resize(minimum_should_match_ - 1u);
    score_cache_docid_ = INVALID_ROWID;
```

[↑ Back to docs](minimum_should_match_iterator_impl_cpp_docs.md)

### `tail_idx`

```
            // advance tail
            if (const auto tail_idx = PopFromTailHeap(); children_[tail_idx]->Next(doc_id)) {
                if (children...
```

[↑ Back to docs](minimum_should_match_iterator_impl_cpp_docs.md)

### `tail_size_`

```
        }
        if (tail_size_ + head_heap_.size() < minimum_should_match_) {
            doc_id_ = INVALID_ROWID;
```

[↑ Back to docs](minimum_should_match_iterator_impl_cpp_docs.md)

### `the`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](minimum_should_match_iterator_impl_cpp_docs.md)

### `this`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](minimum_should_match_iterator_impl_cpp_docs.md)

### `threshold`

```

void MinimumShouldMatchIterator::UpdateScoreThreshold(const float threshold) {
    if (threshold <= threshold_) {
```

[↑ Back to docs](minimum_should_match_iterator_impl_cpp_docs.md)

### `threshold_`

```
void MinimumShouldMatchIterator::UpdateScoreThreshold(const float threshold) {
    if (threshold <= threshold_) {
        return;
```

[↑ Back to docs](minimum_should_match_iterator_impl_cpp_docs.md)

### `true`

```
    } else if (doc_id_ >= doc_id) {
        return true;
    }
```

[↑ Back to docs](minimum_should_match_iterator_impl_cpp_docs.md)


## U

### `Unless`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](minimum_should_match_iterator_impl_cpp_docs.md)

### `Unreachable`

```
u32 MinimumShouldMatchIterator::MatchCount() const {
    UnrecoverableError("Unreachable code");
    return {};
```

[↑ Back to docs](minimum_should_match_iterator_impl_cpp_docs.md)

### `UnrecoverableError`

```
            default: {
                UnrecoverableError("MinimumShouldMatchIterator can only accept TermDocIterator or PhraseIterator as children");...
```

[↑ Back to docs](minimum_should_match_iterator_impl_cpp_docs.md)

### `UpdateScoreThreshold`

```

void MinimumShouldMatchIterator::UpdateScoreThreshold(const float threshold) {
    if (threshold <= threshold_) {
```

[↑ Back to docs](minimum_should_match_iterator_impl_cpp_docs.md)

### `u32`

```

MinimumShouldMatchIterator::MinimumShouldMatchIterator(std::vector<std::unique_ptr<DocIterator>> &&iterators, const u32 minimum_should_match)
    : M...
```

[↑ Back to docs](minimum_should_match_iterator_impl_cpp_docs.md)

### `under`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](minimum_should_match_iterator_impl_cpp_docs.md)

### `unique_ptr`

```

MinimumShouldMatchIterator::MinimumShouldMatchIterator(std::vector<std::unique_ptr<DocIterator>> &&iterators, const u32 minimum_should_match)
    : M...
```

[↑ Back to docs](minimum_should_match_iterator_impl_cpp_docs.md)

### `use`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](minimum_should_match_iterator_impl_cpp_docs.md)


## V

### `Version`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](minimum_should_match_iterator_impl_cpp_docs.md)

### `validate`

```
#ifndef NDEBUG
    // validate children
    for (const auto &child : children_) {
```

[↑ Back to docs](minimum_should_match_iterator_impl_cpp_docs.md)

### `vector`

```

MinimumShouldMatchIterator::MinimumShouldMatchIterator(std::vector<std::unique_ptr<DocIterator>> &&iterators, const u32 minimum_should_match)
    : M...
```

[↑ Back to docs](minimum_should_match_iterator_impl_cpp_docs.md)

### `void`

```

void MinimumShouldMatchIterator::UpdateScoreThreshold(const float threshold) {
    if (threshold <= threshold_) {
```

[↑ Back to docs](minimum_should_match_iterator_impl_cpp_docs.md)


## W

### `WARRANTIES`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](minimum_should_match_iterator_impl_cpp_docs.md)

### `WITHOUT`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](minimum_should_match_iterator_impl_cpp_docs.md)

### `while`

```
        lead_.clear();
        while (HeadHeapTop() < doc_id) {
            const auto idx = PopFromHeadHeap();
```

[↑ Back to docs](minimum_should_match_iterator_impl_cpp_docs.md)

### `with`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](minimum_should_match_iterator_impl_cpp_docs.md)

### `writing`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](minimum_should_match_iterator_impl_cpp_docs.md)

### `www`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](minimum_should_match_iterator_impl_cpp_docs.md)


## Y

### `You`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](minimum_should_match_iterator_impl_cpp_docs.md)

### `you`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](minimum_should_match_iterator_impl_cpp_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
