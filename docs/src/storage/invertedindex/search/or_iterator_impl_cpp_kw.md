# Keywords Index: or_iterator_impl.cpp

**Source:** `src/storage/invertedindex/search/or_iterator_impl.cpp`
**Total Keywords:** 131

---


## A

### `ANY`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](or_iterator_impl_cpp_docs.md)

### `AddEntry`

```
            DocIteratorEntry entry = {children_[i]->DocID(), i};
            heap_.AddEntry(entry);
        }
```

[↑ Back to docs](or_iterator_impl_cpp_docs.md)

### `AdjustDown`

```
    for (size_t i = (1 + iterator_heap_.size()) / 2; i > 0; --i) {
        AdjustDown(i);
    }
```

[↑ Back to docs](or_iterator_impl_cpp_docs.md)

### `All`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](or_iterator_impl_cpp_docs.md)

### `Apache`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](or_iterator_impl_cpp_docs.md)

### `agreed`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](or_iterator_impl_cpp_docs.md)

### `and`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](or_iterator_impl_cpp_docs.md)

### `apache`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](or_iterator_impl_cpp_docs.md)

### `applicable`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](or_iterator_impl_cpp_docs.md)

### `assert`

```

#include <cassert>

```

[↑ Back to docs](or_iterator_impl_cpp_docs.md)

### `auto`

```
    estimate_iterate_cost_ = {};
    for (const auto &child : children_) {
        bm25_score_upper_bound_ += child->BM25ScoreUpperBound();
```

[↑ Back to docs](or_iterator_impl_cpp_docs.md)


## B

### `BASIS`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](or_iterator_impl_cpp_docs.md)

### `BM25ScoreUpperBound`

```
    for (const auto &child : children_) {
        bm25_score_upper_bound_ += child->BM25ScoreUpperBound();
        estimate_iterate_cost_ += child->Ge...
```

[↑ Back to docs](or_iterator_impl_cpp_docs.md)

### `BuildHeap`

```

void DocIteratorHeap::BuildHeap() {
    for (size_t i = (1 + iterator_heap_.size()) / 2; i > 0; --i) {
```

[↑ Back to docs](or_iterator_impl_cpp_docs.md)

### `base_threshold`

```
    threshold_ = threshold;
    const float base_threshold = threshold - BM25ScoreUpperBound();
    for (const auto &child : children_) {
```

[↑ Back to docs](or_iterator_impl_cpp_docs.md)

### `bm25_score_upper_bound_`

```
OrIterator::OrIterator(std::vector<std::unique_ptr<DocIterator>> iterators) : MultiDocIterator(std::move(iterators)) {
    bm25_score_upper_bound_ = 0...
```

[↑ Back to docs](or_iterator_impl_cpp_docs.md)

### `bool`

```

bool OrIterator::Next(const RowID doc_id) {
    assert(doc_id != INVALID_ROWID);
```

[↑ Back to docs](or_iterator_impl_cpp_docs.md)


## C

### `CONDITIONS`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](or_iterator_impl_cpp_docs.md)

### `Copyright`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](or_iterator_impl_cpp_docs.md)

### `cassert`

```

#include <cassert>

```

[↑ Back to docs](or_iterator_impl_cpp_docs.md)

### `child`

```
    estimate_iterate_cost_ = {};
    for (const auto &child : children_) {
        bm25_score_upper_bound_ += child->BM25ScoreUpperBound();
```

[↑ Back to docs](or_iterator_impl_cpp_docs.md)

### `children_`

```
    estimate_iterate_cost_ = {};
    for (const auto &child : children_) {
        bm25_score_upper_bound_ += child->BM25ScoreUpperBound();
```

[↑ Back to docs](or_iterator_impl_cpp_docs.md)

### `compliance`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](or_iterator_impl_cpp_docs.md)

### `const`

```
    estimate_iterate_cost_ = {};
    for (const auto &child : children_) {
        bm25_score_upper_bound_ += child->BM25ScoreUpperBound();
```

[↑ Back to docs](or_iterator_impl_cpp_docs.md)

### `copy`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](or_iterator_impl_cpp_docs.md)

### `count`

```
u32 OrIterator::MatchCount() const {
    u32 count = 0;
    if (const auto current_doc_id = DocID(); current_doc_id != INVALID_ROWID) {
```

[↑ Back to docs](or_iterator_impl_cpp_docs.md)

### `current_doc_id`

```
    u32 count = 0;
    if (const auto current_doc_id = DocID(); current_doc_id != INVALID_ROWID) {
        for (const auto &child : children_) {
```

[↑ Back to docs](or_iterator_impl_cpp_docs.md)


## D

### `DocID`

```
            children_[i]->Next();
            DocIteratorEntry entry = {children_[i]->DocID(), i};
            heap_.AddEntry(entry);
```

[↑ Back to docs](or_iterator_impl_cpp_docs.md)

### `DocIterator`

```

void DocIteratorHeap::BuildHeap() {
    for (size_t i = (1 + iterator_heap_.size()) / 2; i > 0; --i) {
```

[↑ Back to docs](or_iterator_impl_cpp_docs.md)

### `DocIteratorEntry`

```
            children_[i]->Next();
            DocIteratorEntry entry = {children_[i]->DocID(), i};
            heap_.AddEntry(entry);
```

[↑ Back to docs](or_iterator_impl_cpp_docs.md)

### `DocIteratorHeap`

```

void DocIteratorHeap::BuildHeap() {
    for (size_t i = (1 + iterator_heap_.size()) / 2; i > 0; --i) {
```

[↑ Back to docs](or_iterator_impl_cpp_docs.md)

### `distributed`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](or_iterator_impl_cpp_docs.md)

### `doc_id`

```
        size_t right = left + 1;
        if (left < end && iterator_heap_[left].doc_id_ < iterator_heap_[min].doc_id_) {
            min = left;
```

[↑ Back to docs](or_iterator_impl_cpp_docs.md)

### `doc_id_`

```
        size_t right = left + 1;
        if (left < end && iterator_heap_[left].doc_id_ < iterator_heap_[min].doc_id_) {
            min = left;
```

[↑ Back to docs](or_iterator_impl_cpp_docs.md)

### `doc_iterator`

```
import :index_defines;
import :multi_doc_iterator;
import :doc_iterator;
```

[↑ Back to docs](or_iterator_impl_cpp_docs.md)


## E

### `either`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](or_iterator_impl_cpp_docs.md)

### `end`

```
    size_t min = idx;
    size_t end = iterator_heap_.size();
    do {
```

[↑ Back to docs](or_iterator_impl_cpp_docs.md)

### `entry`

```
            children_[i]->Next();
            DocIteratorEntry entry = {children_[i]->DocID(), i};
            heap_.AddEntry(entry);
```

[↑ Back to docs](or_iterator_impl_cpp_docs.md)

### `entry_id_`

```
    while (doc_id > heap_.TopEntry().doc_id_) {
        DocIterator *top = GetDocIterator(heap_.TopEntry().entry_id_);
        top->Next(doc_id);
```

[↑ Back to docs](or_iterator_impl_cpp_docs.md)

### `estimate_iterate_cost_`

```
    bm25_score_upper_bound_ = 0.0f;
    estimate_iterate_cost_ = {};
    for (const auto &child : children_) {
```

[↑ Back to docs](or_iterator_impl_cpp_docs.md)

### `except`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](or_iterator_impl_cpp_docs.md)

### `express`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](or_iterator_impl_cpp_docs.md)


## F

### `file`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](or_iterator_impl_cpp_docs.md)

### `float`

```

float OrIterator::Score() {
    if (score_cache_docid_ == doc_id_) {
```

[↑ Back to docs](or_iterator_impl_cpp_docs.md)

### `for`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](or_iterator_impl_cpp_docs.md)


## G

### `GetDocIterator`

```
    while (doc_id > heap_.TopEntry().doc_id_) {
        DocIterator *top = GetDocIterator(heap_.TopEntry().entry_id_);
        top->Next(doc_id);
```

[↑ Back to docs](or_iterator_impl_cpp_docs.md)

### `GetEstimateIterateCost`

```
        bm25_score_upper_bound_ += child->BM25ScoreUpperBound();
        estimate_iterate_cost_ += child->GetEstimateIterateCost();
    }
```

[↑ Back to docs](or_iterator_impl_cpp_docs.md)

### `governing`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](or_iterator_impl_cpp_docs.md)


## H

### `heap_`

```
void DocIteratorHeap::BuildHeap() {
    for (size_t i = (1 + iterator_heap_.size()) / 2; i > 0; --i) {
        AdjustDown(i);
```

[↑ Back to docs](or_iterator_impl_cpp_docs.md)

### `https`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](or_iterator_impl_cpp_docs.md)


## I

### `INVALID_ROWID`

```
bool OrIterator::Next(const RowID doc_id) {
    assert(doc_id != INVALID_ROWID);
    if (doc_id_ == INVALID_ROWID) {
```

[↑ Back to docs](or_iterator_impl_cpp_docs.md)

### `Inc`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](or_iterator_impl_cpp_docs.md)

### `InfiniFlow`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](or_iterator_impl_cpp_docs.md)

### `idx`

```

void DocIteratorHeap::AdjustDown(size_t idx) {
    assert(idx >= 1 && idx < iterator_heap_.size());
```

[↑ Back to docs](or_iterator_impl_cpp_docs.md)

### `impl`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](or_iterator_impl_cpp_docs.md)

### `implied`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](or_iterator_impl_cpp_docs.md)

### `import`

```

import :or_iterator;
import :index_defines;
```

[↑ Back to docs](or_iterator_impl_cpp_docs.md)

### `include`

```

#include <cassert>

```

[↑ Back to docs](or_iterator_impl_cpp_docs.md)

### `index_defines`

```
import :or_iterator;
import :index_defines;
import :multi_doc_iterator;
```

[↑ Back to docs](or_iterator_impl_cpp_docs.md)

### `infinity`

```

module infinity_core:or_iterator.impl;

```

[↑ Back to docs](or_iterator_impl_cpp_docs.md)

### `infinity_core`

```

module infinity_core:or_iterator.impl;

```

[↑ Back to docs](or_iterator_impl_cpp_docs.md)

### `internal_types`

```

import internal_types;

```

[↑ Back to docs](or_iterator_impl_cpp_docs.md)

### `iterator_heap_`

```
void DocIteratorHeap::BuildHeap() {
    for (size_t i = (1 + iterator_heap_.size()) / 2; i > 0; --i) {
        AdjustDown(i);
```

[↑ Back to docs](or_iterator_impl_cpp_docs.md)

### `iterators`

```

OrIterator::OrIterator(std::vector<std::unique_ptr<DocIterator>> iterators) : MultiDocIterator(std::move(iterators)) {
    bm25_score_upper_bound_ = ...
```

[↑ Back to docs](or_iterator_impl_cpp_docs.md)


## K

### `KIND`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](or_iterator_impl_cpp_docs.md)


## L

### `LICENSE`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](or_iterator_impl_cpp_docs.md)

### `License`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](or_iterator_impl_cpp_docs.md)

### `Licensed`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](or_iterator_impl_cpp_docs.md)

### `language`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](or_iterator_impl_cpp_docs.md)

### `law`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](or_iterator_impl_cpp_docs.md)

### `left`

```
        idx = min;
        size_t left = idx << 1;
        size_t right = left + 1;
```

[↑ Back to docs](or_iterator_impl_cpp_docs.md)

### `licenses`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](or_iterator_impl_cpp_docs.md)

### `limitations`

```
// See the License for the specific language governing permissions and
// limitations under the License.

```

[↑ Back to docs](or_iterator_impl_cpp_docs.md)


## M

### `MatchCount`

```

u32 OrIterator::MatchCount() const {
    u32 count = 0;
```

[↑ Back to docs](or_iterator_impl_cpp_docs.md)

### `MultiDocIterator`

```

OrIterator::OrIterator(std::vector<std::unique_ptr<DocIterator>> iterators) : MultiDocIterator(std::move(iterators)) {
    bm25_score_upper_bound_ = ...
```

[↑ Back to docs](or_iterator_impl_cpp_docs.md)

### `max`

```
    for (const auto &child : children_) {
        const float new_threshold = std::max(0.0f, base_threshold + child->BM25ScoreUpperBound());
        c...
```

[↑ Back to docs](or_iterator_impl_cpp_docs.md)

### `may`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](or_iterator_impl_cpp_docs.md)

### `min`

```
    assert(idx >= 1 && idx < iterator_heap_.size());
    size_t min = idx;
    size_t end = iterator_heap_.size();
```

[↑ Back to docs](or_iterator_impl_cpp_docs.md)

### `module`

```

module;

```

[↑ Back to docs](or_iterator_impl_cpp_docs.md)

### `move`

```

OrIterator::OrIterator(std::vector<std::unique_ptr<DocIterator>> iterators) : MultiDocIterator(std::move(iterators)) {
    bm25_score_upper_bound_ = ...
```

[↑ Back to docs](or_iterator_impl_cpp_docs.md)

### `multi_doc_iterator`

```
import :index_defines;
import :multi_doc_iterator;
import :doc_iterator;
```

[↑ Back to docs](or_iterator_impl_cpp_docs.md)


## N

### `Next`

```

bool OrIterator::Next(const RowID doc_id) {
    assert(doc_id != INVALID_ROWID);
```

[↑ Back to docs](or_iterator_impl_cpp_docs.md)

### `namespace`

```

namespace infinity {

```

[↑ Back to docs](or_iterator_impl_cpp_docs.md)

### `new_threshold`

```
    for (const auto &child : children_) {
        const float new_threshold = std::max(0.0f, base_threshold + child->BM25ScoreUpperBound());
        c...
```

[↑ Back to docs](or_iterator_impl_cpp_docs.md)

### `not`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](or_iterator_impl_cpp_docs.md)


## O

### `OrIterator`

```

OrIterator::OrIterator(std::vector<std::unique_ptr<DocIterator>> iterators) : MultiDocIterator(std::move(iterators)) {
    bm25_score_upper_bound_ = ...
```

[↑ Back to docs](or_iterator_impl_cpp_docs.md)

### `obtain`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](or_iterator_impl_cpp_docs.md)

### `or_iterator`

```

module infinity_core:or_iterator.impl;

```

[↑ Back to docs](or_iterator_impl_cpp_docs.md)

### `org`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](or_iterator_impl_cpp_docs.md)


## P

### `permissions`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](or_iterator_impl_cpp_docs.md)


## R

### `RowID`

```

bool OrIterator::Next(const RowID doc_id) {
    assert(doc_id != INVALID_ROWID);
```

[↑ Back to docs](or_iterator_impl_cpp_docs.md)

### `required`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](or_iterator_impl_cpp_docs.md)

### `reserved`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](or_iterator_impl_cpp_docs.md)

### `return`

```
    if (doc_id_ != INVALID_ROWID && doc_id_ >= doc_id)
        return true;
    while (doc_id > heap_.TopEntry().doc_id_) {
```

[↑ Back to docs](or_iterator_impl_cpp_docs.md)

### `right`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](or_iterator_impl_cpp_docs.md)

### `rights`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](or_iterator_impl_cpp_docs.md)


## S

### `Score`

```
    for (const auto &child : children_) {
        bm25_score_upper_bound_ += child->BM25ScoreUpperBound();
        estimate_iterate_cost_ += child->Ge...
```

[↑ Back to docs](or_iterator_impl_cpp_docs.md)

### `See`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](or_iterator_impl_cpp_docs.md)

### `score_cache_`

```
float OrIterator::Score() {
    if (score_cache_docid_ == doc_id_) {
        return score_cache_;
```

[↑ Back to docs](or_iterator_impl_cpp_docs.md)

### `score_cache_docid_`

```
float OrIterator::Score() {
    if (score_cache_docid_ == doc_id_) {
        return score_cache_;
```

[↑ Back to docs](or_iterator_impl_cpp_docs.md)

### `size`

```
void DocIteratorHeap::BuildHeap() {
    for (size_t i = (1 + iterator_heap_.size()) / 2; i > 0; --i) {
        AdjustDown(i);
```

[↑ Back to docs](or_iterator_impl_cpp_docs.md)

### `size_t`

```
void DocIteratorHeap::BuildHeap() {
    for (size_t i = (1 + iterator_heap_.size()) / 2; i > 0; --i) {
        AdjustDown(i);
```

[↑ Back to docs](or_iterator_impl_cpp_docs.md)

### `software`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](or_iterator_impl_cpp_docs.md)

### `specific`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](or_iterator_impl_cpp_docs.md)

### `std`

```

import std;

```

[↑ Back to docs](or_iterator_impl_cpp_docs.md)

### `sum_score`

```
    }
    float sum_score = 0;
    for (const auto &child : children_) {
```

[↑ Back to docs](or_iterator_impl_cpp_docs.md)

### `swap`

```
        if (min != idx) {
            std::swap(iterator_heap_[idx], iterator_heap_[min]);
        }
```

[↑ Back to docs](or_iterator_impl_cpp_docs.md)


## T

### `TopEntry`

```
        heap_.BuildHeap();
        doc_id_ = heap_.TopEntry().doc_id_;
    }
```

[↑ Back to docs](or_iterator_impl_cpp_docs.md)

### `the`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](or_iterator_impl_cpp_docs.md)

### `this`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](or_iterator_impl_cpp_docs.md)

### `threshold`

```

void OrIterator::UpdateScoreThreshold(const float threshold) {
    if (threshold <= threshold_)
```

[↑ Back to docs](or_iterator_impl_cpp_docs.md)

### `threshold_`

```
void OrIterator::UpdateScoreThreshold(const float threshold) {
    if (threshold <= threshold_)
        return;
```

[↑ Back to docs](or_iterator_impl_cpp_docs.md)

### `top`

```
    while (doc_id > heap_.TopEntry().doc_id_) {
        DocIterator *top = GetDocIterator(heap_.TopEntry().entry_id_);
        top->Next(doc_id);
```

[↑ Back to docs](or_iterator_impl_cpp_docs.md)

### `true`

```
    if (doc_id_ != INVALID_ROWID && doc_id_ >= doc_id)
        return true;
    while (doc_id > heap_.TopEntry().doc_id_) {
```

[↑ Back to docs](or_iterator_impl_cpp_docs.md)


## U

### `Unless`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](or_iterator_impl_cpp_docs.md)

### `UpdateScoreThreshold`

```

void OrIterator::UpdateScoreThreshold(const float threshold) {
    if (threshold <= threshold_)
```

[↑ Back to docs](or_iterator_impl_cpp_docs.md)

### `u32`

```
    if (doc_id_ == INVALID_ROWID) {
        for (u32 i = 0; i < children_.size(); ++i) {
            children_[i]->Next();
```

[↑ Back to docs](or_iterator_impl_cpp_docs.md)

### `under`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](or_iterator_impl_cpp_docs.md)

### `unique_ptr`

```

OrIterator::OrIterator(std::vector<std::unique_ptr<DocIterator>> iterators) : MultiDocIterator(std::move(iterators)) {
    bm25_score_upper_bound_ = ...
```

[↑ Back to docs](or_iterator_impl_cpp_docs.md)

### `use`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](or_iterator_impl_cpp_docs.md)


## V

### `Version`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](or_iterator_impl_cpp_docs.md)

### `vector`

```

OrIterator::OrIterator(std::vector<std::unique_ptr<DocIterator>> iterators) : MultiDocIterator(std::move(iterators)) {
    bm25_score_upper_bound_ = ...
```

[↑ Back to docs](or_iterator_impl_cpp_docs.md)

### `void`

```

void DocIteratorHeap::BuildHeap() {
    for (size_t i = (1 + iterator_heap_.size()) / 2; i > 0; --i) {
```

[↑ Back to docs](or_iterator_impl_cpp_docs.md)


## W

### `WARRANTIES`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](or_iterator_impl_cpp_docs.md)

### `WITHOUT`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](or_iterator_impl_cpp_docs.md)

### `while`

```
        }
    } while (min != idx);
}
```

[↑ Back to docs](or_iterator_impl_cpp_docs.md)

### `with`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](or_iterator_impl_cpp_docs.md)

### `writing`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](or_iterator_impl_cpp_docs.md)

### `www`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](or_iterator_impl_cpp_docs.md)


## Y

### `You`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](or_iterator_impl_cpp_docs.md)

### `you`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](or_iterator_impl_cpp_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
