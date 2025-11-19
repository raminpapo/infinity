# Keywords Index: and_iterator_impl.cpp

**Source:** `src/storage/invertedindex/search/and_iterator_impl.cpp`
**Total Keywords:** 131

---


## A

### `ANY`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](and_iterator_impl_cpp_docs.md)

### `All`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](and_iterator_impl_cpp_docs.md)

### `AndIterator`

```

AndIterator::AndIterator(std::vector<std::unique_ptr<DocIterator>> iterators) : MultiDocIterator(std::move(iterators)) {
    std::sort(children_.begi...
```

[↑ Back to docs](and_iterator_impl_cpp_docs.md)

### `Apache`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](and_iterator_impl_cpp_docs.md)

### `accumulate`

```
    }
    return std::accumulate(dyn_match_ids_.begin(), dyn_match_ids_.end(), fixed_match_count_, [&](const u32 cnt, const u32 id) {
        return c...
```

[↑ Back to docs](and_iterator_impl_cpp_docs.md)

### `agreed`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](and_iterator_impl_cpp_docs.md)

### `and`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](and_iterator_impl_cpp_docs.md)

### `and_iterator`

```

module infinity_core:and_iterator.impl;

```

[↑ Back to docs](and_iterator_impl_cpp_docs.md)

### `apache`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](and_iterator_impl_cpp_docs.md)

### `applicable`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](and_iterator_impl_cpp_docs.md)

### `assert`

```

#include <cassert>

```

[↑ Back to docs](and_iterator_impl_cpp_docs.md)

### `auto`

```
AndIterator::AndIterator(std::vector<std::unique_ptr<DocIterator>> iterators) : MultiDocIterator(std::move(iterators)) {
    std::sort(children_.begin...
```

[↑ Back to docs](and_iterator_impl_cpp_docs.md)


## B

### `BASIS`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](and_iterator_impl_cpp_docs.md)

### `BM25ScoreUpperBound`

```
        const auto &it = children_[i];
        bm25_score_upper_bound_ += children_[i]->BM25ScoreUpperBound();
        estimate_iterate_cost_ = std::m...
```

[↑ Back to docs](and_iterator_impl_cpp_docs.md)

### `base_threshold`

```
    threshold_ = threshold;
    const float base_threshold = threshold - BM25ScoreUpperBound();
    for (size_t i = 0; i < children_.size(); i++) {
```

[↑ Back to docs](and_iterator_impl_cpp_docs.md)

### `begin`

```
AndIterator::AndIterator(std::vector<std::unique_ptr<DocIterator>> iterators) : MultiDocIterator(std::move(iterators)) {
    std::sort(children_.begin...
```

[↑ Back to docs](and_iterator_impl_cpp_docs.md)

### `bm25_score_upper_bound_`

```
    });
    bm25_score_upper_bound_ = 0.0f;
    estimate_iterate_cost_ = {};
```

[↑ Back to docs](and_iterator_impl_cpp_docs.md)

### `bool`

```

bool AndIterator::Next(const RowID doc_id) {
    assert(doc_id != INVALID_ROWID);
```

[↑ Back to docs](and_iterator_impl_cpp_docs.md)

### `break`

```
                ++fixed_match_count_;
                break;
            }
```

[↑ Back to docs](and_iterator_impl_cpp_docs.md)


## C

### `CONDITIONS`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](and_iterator_impl_cpp_docs.md)

### `Copyright`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](and_iterator_impl_cpp_docs.md)

### `case`

```
        switch (it->GetType()) {
            case DocIteratorType::kTermDocIterator:
            case DocIteratorType::kPhraseIterator: {
```

[↑ Back to docs](and_iterator_impl_cpp_docs.md)

### `cassert`

```

#include <cassert>

```

[↑ Back to docs](and_iterator_impl_cpp_docs.md)

### `children_`

```
AndIterator::AndIterator(std::vector<std::unique_ptr<DocIterator>> iterators) : MultiDocIterator(std::move(iterators)) {
    std::sort(children_.begin...
```

[↑ Back to docs](and_iterator_impl_cpp_docs.md)

### `cnt`

```
    }
    return std::accumulate(dyn_match_ids_.begin(), dyn_match_ids_.end(), fixed_match_count_, [&](const u32 cnt, const u32 id) {
        return c...
```

[↑ Back to docs](and_iterator_impl_cpp_docs.md)

### `compliance`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](and_iterator_impl_cpp_docs.md)

### `const`

```
AndIterator::AndIterator(std::vector<std::unique_ptr<DocIterator>> iterators) : MultiDocIterator(std::move(iterators)) {
    std::sort(children_.begin...
```

[↑ Back to docs](and_iterator_impl_cpp_docs.md)

### `copy`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](and_iterator_impl_cpp_docs.md)


## D

### `DocID`

```
            }
            target_doc_id = it->DocID();
        }
```

[↑ Back to docs](and_iterator_impl_cpp_docs.md)

### `DocIterator`

```

AndIterator::AndIterator(std::vector<std::unique_ptr<DocIterator>> iterators) : MultiDocIterator(std::move(iterators)) {
    std::sort(children_.begi...
```

[↑ Back to docs](and_iterator_impl_cpp_docs.md)

### `DocIteratorType`

```
        switch (it->GetType()) {
            case DocIteratorType::kTermDocIterator:
            case DocIteratorType::kPhraseIterator: {
```

[↑ Back to docs](and_iterator_impl_cpp_docs.md)

### `default`

```
            }
            default: {
                dyn_match_ids_.push_back(i);
```

[↑ Back to docs](and_iterator_impl_cpp_docs.md)

### `distributed`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](and_iterator_impl_cpp_docs.md)

### `doc_id`

```

bool AndIterator::Next(const RowID doc_id) {
    assert(doc_id != INVALID_ROWID);
```

[↑ Back to docs](and_iterator_impl_cpp_docs.md)

### `doc_id_`

```
    assert(doc_id != INVALID_ROWID);
    if (doc_id_ != INVALID_ROWID && doc_id_ >= doc_id)
        return true;
```

[↑ Back to docs](and_iterator_impl_cpp_docs.md)

### `doc_iterator`

```
import :and_iterator;
import :doc_iterator;
import :multi_doc_iterator;
```

[↑ Back to docs](and_iterator_impl_cpp_docs.md)

### `dyn_match_ids_`

```
            default: {
                dyn_match_ids_.push_back(i);
                break;
```

[↑ Back to docs](and_iterator_impl_cpp_docs.md)


## E

### `either`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](and_iterator_impl_cpp_docs.md)

### `end`

```
AndIterator::AndIterator(std::vector<std::unique_ptr<DocIterator>> iterators) : MultiDocIterator(std::move(iterators)) {
    std::sort(children_.begin...
```

[↑ Back to docs](and_iterator_impl_cpp_docs.md)

### `estimate_iterate_cost_`

```
    bm25_score_upper_bound_ = 0.0f;
    estimate_iterate_cost_ = {};
    for (size_t i = 0; i < children_.size(); i++) {
```

[↑ Back to docs](and_iterator_impl_cpp_docs.md)

### `except`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](and_iterator_impl_cpp_docs.md)

### `express`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](and_iterator_impl_cpp_docs.md)


## F

### `false`

```
                doc_id_ = INVALID_ROWID;
                return false;
            }
```

[↑ Back to docs](and_iterator_impl_cpp_docs.md)

### `file`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](and_iterator_impl_cpp_docs.md)

### `fixed_match_count_`

```
            case DocIteratorType::kPhraseIterator: {
                ++fixed_match_count_;
                break;
```

[↑ Back to docs](and_iterator_impl_cpp_docs.md)

### `float`

```
            }
            float sum_score = 0.0f;
            for (size_t i = 0; i < children_.size(); i++) {
```

[↑ Back to docs](and_iterator_impl_cpp_docs.md)

### `for`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](and_iterator_impl_cpp_docs.md)


## G

### `GetEstimateIterateCost`

```
    std::sort(children_.begin(), children_.end(), [](const auto &lhs, const auto &rhs) {
        return lhs->GetEstimateIterateCost() < rhs->GetEstima...
```

[↑ Back to docs](and_iterator_impl_cpp_docs.md)

### `GetType`

```
        // for minimum_should_match parameter
        switch (it->GetType()) {
            case DocIteratorType::kTermDocIterator:
```

[↑ Back to docs](and_iterator_impl_cpp_docs.md)

### `governing`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](and_iterator_impl_cpp_docs.md)


## H

### `https`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](and_iterator_impl_cpp_docs.md)


## I

### `INVALID_ROWID`

```
bool AndIterator::Next(const RowID doc_id) {
    assert(doc_id != INVALID_ROWID);
    if (doc_id_ != INVALID_ROWID && doc_id_ >= doc_id)
```

[↑ Back to docs](and_iterator_impl_cpp_docs.md)

### `Inc`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](and_iterator_impl_cpp_docs.md)

### `InfiniFlow`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](and_iterator_impl_cpp_docs.md)

### `impl`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](and_iterator_impl_cpp_docs.md)

### `implied`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](and_iterator_impl_cpp_docs.md)

### `import`

```

import :and_iterator;
import :doc_iterator;
```

[↑ Back to docs](and_iterator_impl_cpp_docs.md)

### `include`

```

#include <cassert>

```

[↑ Back to docs](and_iterator_impl_cpp_docs.md)

### `infinity`

```

module infinity_core:and_iterator.impl;

```

[↑ Back to docs](and_iterator_impl_cpp_docs.md)

### `infinity_core`

```

module infinity_core:and_iterator.impl;

```

[↑ Back to docs](and_iterator_impl_cpp_docs.md)

### `infinity_exception`

```
import :multi_doc_iterator;
import :infinity_exception;

```

[↑ Back to docs](and_iterator_impl_cpp_docs.md)

### `internal_types`

```

import internal_types;

```

[↑ Back to docs](and_iterator_impl_cpp_docs.md)

### `iterators`

```

AndIterator::AndIterator(std::vector<std::unique_ptr<DocIterator>> iterators) : MultiDocIterator(std::move(iterators)) {
    std::sort(children_.begi...
```

[↑ Back to docs](and_iterator_impl_cpp_docs.md)


## K

### `KIND`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](and_iterator_impl_cpp_docs.md)


## L

### `LICENSE`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](and_iterator_impl_cpp_docs.md)

### `License`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](and_iterator_impl_cpp_docs.md)

### `Licensed`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](and_iterator_impl_cpp_docs.md)

### `language`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](and_iterator_impl_cpp_docs.md)

### `law`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](and_iterator_impl_cpp_docs.md)

### `lhs`

```
AndIterator::AndIterator(std::vector<std::unique_ptr<DocIterator>> iterators) : MultiDocIterator(std::move(iterators)) {
    std::sort(children_.begin...
```

[↑ Back to docs](and_iterator_impl_cpp_docs.md)

### `licenses`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](and_iterator_impl_cpp_docs.md)

### `limitations`

```
// See the License for the specific language governing permissions and
// limitations under the License.

```

[↑ Back to docs](and_iterator_impl_cpp_docs.md)


## M

### `MatchCount`

```

u32 AndIterator::MatchCount() const {
    if (DocID() == INVALID_ROWID) {
```

[↑ Back to docs](and_iterator_impl_cpp_docs.md)

### `MultiDocIterator`

```

AndIterator::AndIterator(std::vector<std::unique_ptr<DocIterator>> iterators) : MultiDocIterator(std::move(iterators)) {
    std::sort(children_.begi...
```

[↑ Back to docs](and_iterator_impl_cpp_docs.md)

### `max`

```
        const auto &it = children_[i];
        float new_threshold = std::max(0.0f, base_threshold + it->BM25ScoreUpperBound());
        it->UpdateSco...
```

[↑ Back to docs](and_iterator_impl_cpp_docs.md)

### `may`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](and_iterator_impl_cpp_docs.md)

### `min`

```
        bm25_score_upper_bound_ += children_[i]->BM25ScoreUpperBound();
        estimate_iterate_cost_ = std::min(estimate_iterate_cost_, it->GetEstim...
```

[↑ Back to docs](and_iterator_impl_cpp_docs.md)

### `minimum_should_match`

```
        estimate_iterate_cost_ = std::min(estimate_iterate_cost_, it->GetEstimateIterateCost());
        // for minimum_should_match parameter
       ...
```

[↑ Back to docs](and_iterator_impl_cpp_docs.md)

### `module`

```

module;

```

[↑ Back to docs](and_iterator_impl_cpp_docs.md)

### `move`

```

AndIterator::AndIterator(std::vector<std::unique_ptr<DocIterator>> iterators) : MultiDocIterator(std::move(iterators)) {
    std::sort(children_.begi...
```

[↑ Back to docs](and_iterator_impl_cpp_docs.md)

### `multi_doc_iterator`

```
import :doc_iterator;
import :multi_doc_iterator;
import :infinity_exception;
```

[↑ Back to docs](and_iterator_impl_cpp_docs.md)


## N

### `Next`

```

bool AndIterator::Next(const RowID doc_id) {
    assert(doc_id != INVALID_ROWID);
```

[↑ Back to docs](and_iterator_impl_cpp_docs.md)

### `namespace`

```

namespace infinity {

```

[↑ Back to docs](and_iterator_impl_cpp_docs.md)

### `new_threshold`

```
        const auto &it = children_[i];
        float new_threshold = std::max(0.0f, base_threshold + it->BM25ScoreUpperBound());
        it->UpdateSco...
```

[↑ Back to docs](and_iterator_impl_cpp_docs.md)

### `not`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](and_iterator_impl_cpp_docs.md)


## O

### `obtain`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](and_iterator_impl_cpp_docs.md)

### `org`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](and_iterator_impl_cpp_docs.md)


## P

### `parameter`

```
        estimate_iterate_cost_ = std::min(estimate_iterate_cost_, it->GetEstimateIterateCost());
        // for minimum_should_match parameter
       ...
```

[↑ Back to docs](and_iterator_impl_cpp_docs.md)

### `permissions`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](and_iterator_impl_cpp_docs.md)

### `push_back`

```
            default: {
                dyn_match_ids_.push_back(i);
                break;
```

[↑ Back to docs](and_iterator_impl_cpp_docs.md)


## R

### `RowID`

```

bool AndIterator::Next(const RowID doc_id) {
    assert(doc_id != INVALID_ROWID);
```

[↑ Back to docs](and_iterator_impl_cpp_docs.md)

### `required`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](and_iterator_impl_cpp_docs.md)

### `reserved`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](and_iterator_impl_cpp_docs.md)

### `return`

```
    std::sort(children_.begin(), children_.end(), [](const auto &lhs, const auto &rhs) {
        return lhs->GetEstimateIterateCost() < rhs->GetEstima...
```

[↑ Back to docs](and_iterator_impl_cpp_docs.md)

### `rhs`

```
AndIterator::AndIterator(std::vector<std::unique_ptr<DocIterator>> iterators) : MultiDocIterator(std::move(iterators)) {
    std::sort(children_.begin...
```

[↑ Back to docs](and_iterator_impl_cpp_docs.md)

### `rights`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](and_iterator_impl_cpp_docs.md)


## S

### `Score`

```
        const auto &it = children_[i];
        bm25_score_upper_bound_ += children_[i]->BM25ScoreUpperBound();
        estimate_iterate_cost_ = std::m...
```

[↑ Back to docs](and_iterator_impl_cpp_docs.md)

### `See`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](and_iterator_impl_cpp_docs.md)

### `score_cache_`

```
                doc_id_ = target_doc_id;
                score_cache_ = sum_score;
                score_cache_docid_ = doc_id_;
```

[↑ Back to docs](and_iterator_impl_cpp_docs.md)

### `score_cache_docid_`

```
                score_cache_ = sum_score;
                score_cache_docid_ = doc_id_;
                return true;
```

[↑ Back to docs](and_iterator_impl_cpp_docs.md)

### `size`

```
    estimate_iterate_cost_ = {};
    for (size_t i = 0; i < children_.size(); i++) {
        const auto &it = children_[i];
```

[↑ Back to docs](and_iterator_impl_cpp_docs.md)

### `size_t`

```
    estimate_iterate_cost_ = {};
    for (size_t i = 0; i < children_.size(); i++) {
        const auto &it = children_[i];
```

[↑ Back to docs](and_iterator_impl_cpp_docs.md)

### `software`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](and_iterator_impl_cpp_docs.md)

### `sort`

```
AndIterator::AndIterator(std::vector<std::unique_ptr<DocIterator>> iterators) : MultiDocIterator(std::move(iterators)) {
    std::sort(children_.begin...
```

[↑ Back to docs](and_iterator_impl_cpp_docs.md)

### `specific`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](and_iterator_impl_cpp_docs.md)

### `std`

```

import std;

```

[↑ Back to docs](and_iterator_impl_cpp_docs.md)

### `sum_score`

```
            }
            float sum_score = 0.0f;
            for (size_t i = 0; i < children_.size(); i++) {
```

[↑ Back to docs](and_iterator_impl_cpp_docs.md)

### `switch`

```
        // for minimum_should_match parameter
        switch (it->GetType()) {
            case DocIteratorType::kTermDocIterator:
```

[↑ Back to docs](and_iterator_impl_cpp_docs.md)


## T

### `target_doc_id`

```
        return true;
    RowID target_doc_id = doc_id;
    while (true) {
```

[↑ Back to docs](and_iterator_impl_cpp_docs.md)

### `the`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](and_iterator_impl_cpp_docs.md)

### `this`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](and_iterator_impl_cpp_docs.md)

### `threshold`

```
        if (target_doc_id == children_[0]->DocID()) {
            if (threshold_ <= 0.0f) {
                doc_id_ = target_doc_id;
```

[↑ Back to docs](and_iterator_impl_cpp_docs.md)

### `threshold_`

```
        if (target_doc_id == children_[0]->DocID()) {
            if (threshold_ <= 0.0f) {
                doc_id_ = target_doc_id;
```

[↑ Back to docs](and_iterator_impl_cpp_docs.md)

### `true`

```
    if (doc_id_ != INVALID_ROWID && doc_id_ >= doc_id)
        return true;
    RowID target_doc_id = doc_id;
```

[↑ Back to docs](and_iterator_impl_cpp_docs.md)


## U

### `Unless`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](and_iterator_impl_cpp_docs.md)

### `UpdateScoreThreshold`

```

void AndIterator::UpdateScoreThreshold(float threshold) {
    if (threshold <= threshold_)
```

[↑ Back to docs](and_iterator_impl_cpp_docs.md)

### `u32`

```

u32 AndIterator::MatchCount() const {
    if (DocID() == INVALID_ROWID) {
```

[↑ Back to docs](and_iterator_impl_cpp_docs.md)

### `under`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](and_iterator_impl_cpp_docs.md)

### `unique_ptr`

```

AndIterator::AndIterator(std::vector<std::unique_ptr<DocIterator>> iterators) : MultiDocIterator(std::move(iterators)) {
    std::sort(children_.begi...
```

[↑ Back to docs](and_iterator_impl_cpp_docs.md)

### `use`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](and_iterator_impl_cpp_docs.md)


## V

### `Version`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](and_iterator_impl_cpp_docs.md)

### `vector`

```

AndIterator::AndIterator(std::vector<std::unique_ptr<DocIterator>> iterators) : MultiDocIterator(std::move(iterators)) {
    std::sort(children_.begi...
```

[↑ Back to docs](and_iterator_impl_cpp_docs.md)

### `void`

```

void AndIterator::UpdateScoreThreshold(float threshold) {
    if (threshold <= threshold_)
```

[↑ Back to docs](and_iterator_impl_cpp_docs.md)


## W

### `WARRANTIES`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](and_iterator_impl_cpp_docs.md)

### `WITHOUT`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](and_iterator_impl_cpp_docs.md)

### `while`

```
    RowID target_doc_id = doc_id;
    while (true) {
        for (size_t i = 0; i < children_.size(); i++) {
```

[↑ Back to docs](and_iterator_impl_cpp_docs.md)

### `with`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](and_iterator_impl_cpp_docs.md)

### `writing`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](and_iterator_impl_cpp_docs.md)

### `www`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](and_iterator_impl_cpp_docs.md)


## Y

### `You`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](and_iterator_impl_cpp_docs.md)

### `you`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](and_iterator_impl_cpp_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
