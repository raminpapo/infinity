# Keywords Index: must_first_iterator.cppm

**Source:** `src/storage/invertedindex/search/must_first_iterator.cppm`
**Total Keywords:** 122

---


## A

### `ANY`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](must_first_iterator_cppm_docs.md)

### `All`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](must_first_iterator_cppm_docs.md)

### `Apache`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](must_first_iterator_cppm_docs.md)

### `agreed`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](must_first_iterator_cppm_docs.md)

### `and`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](must_first_iterator_cppm_docs.md)

### `apache`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](must_first_iterator_cppm_docs.md)

### `applicable`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](must_first_iterator_cppm_docs.md)

### `auto`

```
        children_[0]->Next(doc_id);
        const auto current_doc_id = children_[0]->DocID();
        if (current_doc_id == INVALID_ROWID) [[unlikely...
```

[↑ Back to docs](must_first_iterator_cppm_docs.md)


## B

### `BASIS`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](must_first_iterator_cppm_docs.md)

### `BM25ScoreUpperBound`

```
        for (u32 i = 0; i < children_.size(); ++i) {
            bm25_score_upper_bound_ += children_[i]->BM25ScoreUpperBound();
        }
```

[↑ Back to docs](must_first_iterator_cppm_docs.md)

### `base_threshold`

```
        threshold_ = threshold;
        const float base_threshold = threshold - BM25ScoreUpperBound();
        for (u32 i = 0; i < children_.size(); ...
```

[↑ Back to docs](must_first_iterator_cppm_docs.md)

### `bm25_score_upper_bound_`

```
    MustFirstIterator(std::vector<std::unique_ptr<DocIterator>> iterators) : MultiDocIterator(std::move(iterators)) {
        bm25_score_upper_bound_ ...
```

[↑ Back to docs](must_first_iterator_cppm_docs.md)

### `bool`

```

    bool Next(const RowID doc_id) override {
        children_[0]->Next(doc_id);
```

[↑ Back to docs](must_first_iterator_cppm_docs.md)


## C

### `CONDITIONS`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](must_first_iterator_cppm_docs.md)

### `Copyright`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](must_first_iterator_cppm_docs.md)

### `cache`

```
    float Score() override {
        if (score_cache_docid_ == doc_id_) {
            return score_cache_;
```

[↑ Back to docs](must_first_iterator_cppm_docs.md)

### `child`

```
        bm25_score_upper_bound_ = {};
        estimate_iterate_cost_ = children_[0]->GetEstimateIterateCost();
        for (u32 i = 0; i < children_.s...
```

[↑ Back to docs](must_first_iterator_cppm_docs.md)

### `children_`

```
        bm25_score_upper_bound_ = {};
        estimate_iterate_cost_ = children_[0]->GetEstimateIterateCost();
        for (u32 i = 0; i < children_.s...
```

[↑ Back to docs](must_first_iterator_cppm_docs.md)

### `class`

```

export class MustFirstIterator final : public MultiDocIterator {
public:
```

[↑ Back to docs](must_first_iterator_cppm_docs.md)

### `compliance`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](must_first_iterator_cppm_docs.md)

### `const`

```

    DocIteratorType GetType() const override { return DocIteratorType::kMustFirstIterator; }

```

[↑ Back to docs](must_first_iterator_cppm_docs.md)

### `copy`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](must_first_iterator_cppm_docs.md)

### `count`

```
    u32 MatchCount() const override {
        u32 count = 0;
        if (const auto current_doc_id = DocID(); current_doc_id != INVALID_ROWID) {
```

[↑ Back to docs](must_first_iterator_cppm_docs.md)

### `current_doc_id`

```
        children_[0]->Next(doc_id);
        const auto current_doc_id = children_[0]->DocID();
        if (current_doc_id == INVALID_ROWID) [[unlikely...
```

[↑ Back to docs](must_first_iterator_cppm_docs.md)


## D

### `DocID`

```
        children_[0]->Next(doc_id);
        const auto current_doc_id = children_[0]->DocID();
        if (current_doc_id == INVALID_ROWID) [[unlikely...
```

[↑ Back to docs](must_first_iterator_cppm_docs.md)

### `DocIterator`

```

export class MustFirstIterator final : public MultiDocIterator {
public:
```

[↑ Back to docs](must_first_iterator_cppm_docs.md)

### `DocIteratorType`

```

    DocIteratorType GetType() const override { return DocIteratorType::kMustFirstIterator; }

```

[↑ Back to docs](must_first_iterator_cppm_docs.md)

### `distributed`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](must_first_iterator_cppm_docs.md)

### `doc_id`

```

    bool Next(const RowID doc_id) override {
        children_[0]->Next(doc_id);
```

[↑ Back to docs](must_first_iterator_cppm_docs.md)

### `doc_id_`

```
        if (current_doc_id == INVALID_ROWID) [[unlikely]] {
            doc_id_ = current_doc_id;
            return false;
```

[↑ Back to docs](must_first_iterator_cppm_docs.md)

### `doc_iterator`

```
import :index_defines;
import :doc_iterator;
import :multi_doc_iterator;
```

[↑ Back to docs](must_first_iterator_cppm_docs.md)


## E

### `either`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](must_first_iterator_cppm_docs.md)

### `estimate_iterate_cost_`

```
        bm25_score_upper_bound_ = {};
        estimate_iterate_cost_ = children_[0]->GetEstimateIterateCost();
        for (u32 i = 0; i < children_.s...
```

[↑ Back to docs](must_first_iterator_cppm_docs.md)

### `except`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](must_first_iterator_cppm_docs.md)

### `export`

```

export module infinity_core:must_first_iterator;

```

[↑ Back to docs](must_first_iterator_cppm_docs.md)

### `express`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](must_first_iterator_cppm_docs.md)


## F

### `false`

```
            doc_id_ = current_doc_id;
            return false;
        }
```

[↑ Back to docs](must_first_iterator_cppm_docs.md)

### `file`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](must_first_iterator_cppm_docs.md)

### `final`

```

export class MustFirstIterator final : public MultiDocIterator {
public:
```

[↑ Back to docs](must_first_iterator_cppm_docs.md)

### `float`

```

    float Score() override {
        if (score_cache_docid_ == doc_id_) {
```

[↑ Back to docs](must_first_iterator_cppm_docs.md)

### `for`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](must_first_iterator_cppm_docs.md)


## G

### `GetEstimateIterateCost`

```
        bm25_score_upper_bound_ = {};
        estimate_iterate_cost_ = children_[0]->GetEstimateIterateCost();
        for (u32 i = 0; i < children_.s...
```

[↑ Back to docs](must_first_iterator_cppm_docs.md)

### `GetType`

```

    DocIteratorType GetType() const override { return DocIteratorType::kMustFirstIterator; }

```

[↑ Back to docs](must_first_iterator_cppm_docs.md)

### `governing`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](must_first_iterator_cppm_docs.md)


## H

### `https`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](must_first_iterator_cppm_docs.md)


## I

### `INVALID_ROWID`

```
        const auto current_doc_id = children_[0]->DocID();
        if (current_doc_id == INVALID_ROWID) [[unlikely]] {
            doc_id_ = current_d...
```

[↑ Back to docs](must_first_iterator_cppm_docs.md)

### `Inc`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](must_first_iterator_cppm_docs.md)

### `InfiniFlow`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](must_first_iterator_cppm_docs.md)

### `implied`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](must_first_iterator_cppm_docs.md)

### `import`

```

import :index_defines;
import :doc_iterator;
```

[↑ Back to docs](must_first_iterator_cppm_docs.md)

### `index_defines`

```

import :index_defines;
import :doc_iterator;
```

[↑ Back to docs](must_first_iterator_cppm_docs.md)

### `infinity`

```

export module infinity_core:must_first_iterator;

```

[↑ Back to docs](must_first_iterator_cppm_docs.md)

### `infinity_core`

```

export module infinity_core:must_first_iterator;

```

[↑ Back to docs](must_first_iterator_cppm_docs.md)

### `internal_types`

```

import internal_types;

```

[↑ Back to docs](must_first_iterator_cppm_docs.md)

### `iterators`

```
public:
    MustFirstIterator(std::vector<std::unique_ptr<DocIterator>> iterators) : MultiDocIterator(std::move(iterators)) {
        bm25_score_upper...
```

[↑ Back to docs](must_first_iterator_cppm_docs.md)


## K

### `KIND`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](must_first_iterator_cppm_docs.md)


## L

### `LICENSE`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](must_first_iterator_cppm_docs.md)

### `License`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](must_first_iterator_cppm_docs.md)

### `Licensed`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](must_first_iterator_cppm_docs.md)

### `language`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](must_first_iterator_cppm_docs.md)

### `law`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](must_first_iterator_cppm_docs.md)

### `licenses`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](must_first_iterator_cppm_docs.md)

### `limitations`

```
// See the License for the specific language governing permissions and
// limitations under the License.

```

[↑ Back to docs](must_first_iterator_cppm_docs.md)


## M

### `MatchCount`

```

    u32 MatchCount() const override {
        u32 count = 0;
```

[↑ Back to docs](must_first_iterator_cppm_docs.md)

### `MultiDocIterator`

```

export class MustFirstIterator final : public MultiDocIterator {
public:
```

[↑ Back to docs](must_first_iterator_cppm_docs.md)

### `MustFirstIterator`

```

export class MustFirstIterator final : public MultiDocIterator {
public:
```

[↑ Back to docs](must_first_iterator_cppm_docs.md)

### `max`

```
            const auto &child = children_[i];
            const float new_threshold = std::max(0.0f, base_threshold + child->BM25ScoreUpperBound());
 ...
```

[↑ Back to docs](must_first_iterator_cppm_docs.md)

### `may`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](must_first_iterator_cppm_docs.md)

### `module`

```

export module infinity_core:must_first_iterator;

```

[↑ Back to docs](must_first_iterator_cppm_docs.md)

### `move`

```
public:
    MustFirstIterator(std::vector<std::unique_ptr<DocIterator>> iterators) : MultiDocIterator(std::move(iterators)) {
        bm25_score_upper...
```

[↑ Back to docs](must_first_iterator_cppm_docs.md)

### `multi_doc_iterator`

```
import :doc_iterator;
import :multi_doc_iterator;

```

[↑ Back to docs](must_first_iterator_cppm_docs.md)

### `must_first_iterator`

```

export module infinity_core:must_first_iterator;

```

[↑ Back to docs](must_first_iterator_cppm_docs.md)


## N

### `Name`

```

    std::string Name() const override { return "MustFirstIterator"; }

```

[↑ Back to docs](must_first_iterator_cppm_docs.md)

### `Next`

```

    bool Next(const RowID doc_id) override {
        children_[0]->Next(doc_id);
```

[↑ Back to docs](must_first_iterator_cppm_docs.md)

### `namespace`

```

namespace infinity {

```

[↑ Back to docs](must_first_iterator_cppm_docs.md)

### `new_threshold`

```
            const auto &child = children_[i];
            const float new_threshold = std::max(0.0f, base_threshold + child->BM25ScoreUpperBound());
 ...
```

[↑ Back to docs](must_first_iterator_cppm_docs.md)

### `not`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](must_first_iterator_cppm_docs.md)

### `now`

```
        }
        // now current_doc_id < INVALID_ROWID
        for (u32 i = 1; i < children_.size(); ++i) {
```

[↑ Back to docs](must_first_iterator_cppm_docs.md)


## O

### `obtain`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](must_first_iterator_cppm_docs.md)

### `org`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](must_first_iterator_cppm_docs.md)

### `override`

```

    DocIteratorType GetType() const override { return DocIteratorType::kMustFirstIterator; }

```

[↑ Back to docs](must_first_iterator_cppm_docs.md)


## P

### `permissions`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](must_first_iterator_cppm_docs.md)

### `private`

```

private:
    // score cache
```

[↑ Back to docs](must_first_iterator_cppm_docs.md)

### `public`

```

export class MustFirstIterator final : public MultiDocIterator {
public:
```

[↑ Back to docs](must_first_iterator_cppm_docs.md)


## R

### `RowID`

```

    bool Next(const RowID doc_id) override {
        children_[0]->Next(doc_id);
```

[↑ Back to docs](must_first_iterator_cppm_docs.md)

### `required`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](must_first_iterator_cppm_docs.md)

### `reserved`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](must_first_iterator_cppm_docs.md)

### `return`

```

    DocIteratorType GetType() const override { return DocIteratorType::kMustFirstIterator; }

```

[↑ Back to docs](must_first_iterator_cppm_docs.md)

### `rights`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](must_first_iterator_cppm_docs.md)


## S

### `Score`

```
        for (u32 i = 0; i < children_.size(); ++i) {
            bm25_score_upper_bound_ += children_[i]->BM25ScoreUpperBound();
        }
```

[↑ Back to docs](must_first_iterator_cppm_docs.md)

### `See`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](must_first_iterator_cppm_docs.md)

### `score`

```
    MustFirstIterator(std::vector<std::unique_ptr<DocIterator>> iterators) : MultiDocIterator(std::move(iterators)) {
        bm25_score_upper_bound_ ...
```

[↑ Back to docs](must_first_iterator_cppm_docs.md)

### `score_cache_`

```
    float Score() override {
        if (score_cache_docid_ == doc_id_) {
            return score_cache_;
```

[↑ Back to docs](must_first_iterator_cppm_docs.md)

### `score_cache_docid_`

```
    float Score() override {
        if (score_cache_docid_ == doc_id_) {
            return score_cache_;
```

[↑ Back to docs](must_first_iterator_cppm_docs.md)

### `size`

```
        estimate_iterate_cost_ = children_[0]->GetEstimateIterateCost();
        for (u32 i = 0; i < children_.size(); ++i) {
            bm25_score_u...
```

[↑ Back to docs](must_first_iterator_cppm_docs.md)

### `software`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](must_first_iterator_cppm_docs.md)

### `specific`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](must_first_iterator_cppm_docs.md)

### `std`

```
public:
    MustFirstIterator(std::vector<std::unique_ptr<DocIterator>> iterators) : MultiDocIterator(std::move(iterators)) {
        bm25_score_upper...
```

[↑ Back to docs](must_first_iterator_cppm_docs.md)

### `string`

```

    std::string Name() const override { return "MustFirstIterator"; }

```

[↑ Back to docs](must_first_iterator_cppm_docs.md)

### `sum_score`

```
        }
        float sum_score = 0;
        for (u32 i = 0; i < children_.size(); ++i) {
```

[↑ Back to docs](must_first_iterator_cppm_docs.md)


## T

### `the`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](must_first_iterator_cppm_docs.md)

### `this`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](must_first_iterator_cppm_docs.md)

### `threshold`

```

    void UpdateScoreThreshold(const float threshold) override {
        if (threshold <= threshold_)
```

[↑ Back to docs](must_first_iterator_cppm_docs.md)

### `threshold_`

```
    void UpdateScoreThreshold(const float threshold) override {
        if (threshold <= threshold_)
            return;
```

[↑ Back to docs](must_first_iterator_cppm_docs.md)

### `true`

```
        doc_id_ = current_doc_id;
        return true;
    }
```

[↑ Back to docs](must_first_iterator_cppm_docs.md)


## U

### `Unless`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](must_first_iterator_cppm_docs.md)

### `UpdateScoreThreshold`

```

    void UpdateScoreThreshold(const float threshold) override {
        if (threshold <= threshold_)
```

[↑ Back to docs](must_first_iterator_cppm_docs.md)

### `u32`

```
        estimate_iterate_cost_ = children_[0]->GetEstimateIterateCost();
        for (u32 i = 0; i < children_.size(); ++i) {
            bm25_score_u...
```

[↑ Back to docs](must_first_iterator_cppm_docs.md)

### `under`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](must_first_iterator_cppm_docs.md)

### `unique_ptr`

```
public:
    MustFirstIterator(std::vector<std::unique_ptr<DocIterator>> iterators) : MultiDocIterator(std::move(iterators)) {
        bm25_score_upper...
```

[↑ Back to docs](must_first_iterator_cppm_docs.md)

### `unlikely`

```
        const auto current_doc_id = children_[0]->DocID();
        if (current_doc_id == INVALID_ROWID) [[unlikely]] {
            doc_id_ = current_d...
```

[↑ Back to docs](must_first_iterator_cppm_docs.md)

### `use`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](must_first_iterator_cppm_docs.md)


## V

### `Version`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](must_first_iterator_cppm_docs.md)

### `vector`

```
public:
    MustFirstIterator(std::vector<std::unique_ptr<DocIterator>> iterators) : MultiDocIterator(std::move(iterators)) {
        bm25_score_upper...
```

[↑ Back to docs](must_first_iterator_cppm_docs.md)

### `void`

```

    void UpdateScoreThreshold(const float threshold) override {
        if (threshold <= threshold_)
```

[↑ Back to docs](must_first_iterator_cppm_docs.md)


## W

### `WARRANTIES`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](must_first_iterator_cppm_docs.md)

### `WITHOUT`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](must_first_iterator_cppm_docs.md)

### `with`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](must_first_iterator_cppm_docs.md)

### `writing`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](must_first_iterator_cppm_docs.md)

### `www`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](must_first_iterator_cppm_docs.md)


## Y

### `You`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](must_first_iterator_cppm_docs.md)

### `you`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](must_first_iterator_cppm_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
