# Keywords Index: keyword_iterator.cppm

**Source:** `src/storage/invertedindex/search/keyword_iterator.cppm`
**Total Keywords:** 125

---


## A

### `ANY`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](keyword_iterator_cppm_docs.md)

### `AddEntry`

```
                DocIteratorEntry entry = {children_[i]->DocID(), i};
                heap_.AddEntry(entry);
            }
```

[↑ Back to docs](keyword_iterator_cppm_docs.md)

### `AdjustDown`

```
            heap_.TopEntry().doc_id_ = top->DocID();
            heap_.AdjustDown(1);
        }
```

[↑ Back to docs](keyword_iterator_cppm_docs.md)

### `All`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](keyword_iterator_cppm_docs.md)

### `Apache`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](keyword_iterator_cppm_docs.md)

### `agreed`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](keyword_iterator_cppm_docs.md)

### `and`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](keyword_iterator_cppm_docs.md)

### `apache`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](keyword_iterator_cppm_docs.md)

### `applicable`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](keyword_iterator_cppm_docs.md)


## B

### `BASIS`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](keyword_iterator_cppm_docs.md)

### `BuildHeap`

```
            }
            heap_.BuildHeap();
            doc_id_ = heap_.TopEntry().doc_id_;
```

[↑ Back to docs](keyword_iterator_cppm_docs.md)

### `bm25_score_upper_bound_`

```
        : MultiDocIterator(std::move(iterators)), weight_(weight) {
        bm25_score_upper_bound_ = weight;
        estimate_iterate_cost_ = {};
```

[↑ Back to docs](keyword_iterator_cppm_docs.md)

### `bool`

```
    /* pure virtual methods implementation */
    bool Next(const RowID doc_id) override {
        if (doc_id_ == INVALID_ROWID) {
```

[↑ Back to docs](keyword_iterator_cppm_docs.md)


## C

### `CONDITIONS`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](keyword_iterator_cppm_docs.md)

### `Copyright`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](keyword_iterator_cppm_docs.md)

### `children_`

```
        estimate_iterate_cost_ = {};
        for (u32 i = 0; i < children_.size(); ++i) {
            estimate_iterate_cost_ += children_[i]->GetEstim...
```

[↑ Back to docs](keyword_iterator_cppm_docs.md)

### `class`

```

export class KeywordIterator final : public MultiDocIterator {
public:
```

[↑ Back to docs](keyword_iterator_cppm_docs.md)

### `compliance`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](keyword_iterator_cppm_docs.md)

### `const`

```
public:
    KeywordIterator(std::vector<std::unique_ptr<DocIterator>> iterators, const float weight)
        : MultiDocIterator(std::move(iterators)),...
```

[↑ Back to docs](keyword_iterator_cppm_docs.md)

### `copy`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](keyword_iterator_cppm_docs.md)


## D

### `DocID`

```
                children_[i]->Next();
                DocIteratorEntry entry = {children_[i]->DocID(), i};
                heap_.AddEntry(entry);
```

[↑ Back to docs](keyword_iterator_cppm_docs.md)

### `DocIterator`

```

export class KeywordIterator final : public MultiDocIterator {
public:
```

[↑ Back to docs](keyword_iterator_cppm_docs.md)

### `DocIteratorEntry`

```
                children_[i]->Next();
                DocIteratorEntry entry = {children_[i]->DocID(), i};
                heap_.AddEntry(entry);
```

[↑ Back to docs](keyword_iterator_cppm_docs.md)

### `DocIteratorHeap`

```
    const float weight_ = 1.0f;
    DocIteratorHeap heap_{};
};
```

[↑ Back to docs](keyword_iterator_cppm_docs.md)

### `DocIteratorType`

```

    DocIteratorType GetType() const override { return DocIteratorType::kKeywordIterator; }

```

[↑ Back to docs](keyword_iterator_cppm_docs.md)

### `distributed`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](keyword_iterator_cppm_docs.md)

### `doc_id`

```
    /* pure virtual methods implementation */
    bool Next(const RowID doc_id) override {
        if (doc_id_ == INVALID_ROWID) {
```

[↑ Back to docs](keyword_iterator_cppm_docs.md)

### `doc_id_`

```
    bool Next(const RowID doc_id) override {
        if (doc_id_ == INVALID_ROWID) {
            for (u32 i = 0; i < children_.size(); ++i) {
```

[↑ Back to docs](keyword_iterator_cppm_docs.md)

### `doc_iterator`

```
import :index_defines;
import :doc_iterator;
import :multi_doc_iterator;
```

[↑ Back to docs](keyword_iterator_cppm_docs.md)


## E

### `either`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](keyword_iterator_cppm_docs.md)

### `entry`

```
                children_[i]->Next();
                DocIteratorEntry entry = {children_[i]->DocID(), i};
                heap_.AddEntry(entry);
```

[↑ Back to docs](keyword_iterator_cppm_docs.md)

### `entry_id_`

```
        while (doc_id > heap_.TopEntry().doc_id_) {
            DocIterator *top = children_[heap_.TopEntry().entry_id_].get();
            top->Next(...
```

[↑ Back to docs](keyword_iterator_cppm_docs.md)

### `estimate_iterate_cost_`

```
        bm25_score_upper_bound_ = weight;
        estimate_iterate_cost_ = {};
        for (u32 i = 0; i < children_.size(); ++i) {
```

[↑ Back to docs](keyword_iterator_cppm_docs.md)

### `except`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](keyword_iterator_cppm_docs.md)

### `export`

```

export module infinity_core:keyword_iterator;

```

[↑ Back to docs](keyword_iterator_cppm_docs.md)

### `express`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](keyword_iterator_cppm_docs.md)


## F

### `file`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](keyword_iterator_cppm_docs.md)

### `final`

```

export class KeywordIterator final : public MultiDocIterator {
public:
```

[↑ Back to docs](keyword_iterator_cppm_docs.md)

### `float`

```
public:
    KeywordIterator(std::vector<std::unique_ptr<DocIterator>> iterators, const float weight)
        : MultiDocIterator(std::move(iterators)),...
```

[↑ Back to docs](keyword_iterator_cppm_docs.md)

### `for`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](keyword_iterator_cppm_docs.md)


## G

### `GetEstimateIterateCost`

```
        for (u32 i = 0; i < children_.size(); ++i) {
            estimate_iterate_cost_ += children_[i]->GetEstimateIterateCost();
        }
```

[↑ Back to docs](keyword_iterator_cppm_docs.md)

### `GetType`

```

    DocIteratorType GetType() const override { return DocIteratorType::kKeywordIterator; }

```

[↑ Back to docs](keyword_iterator_cppm_docs.md)

### `get`

```
        while (doc_id > heap_.TopEntry().doc_id_) {
            DocIterator *top = children_[heap_.TopEntry().entry_id_].get();
            top->Next(...
```

[↑ Back to docs](keyword_iterator_cppm_docs.md)

### `governing`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](keyword_iterator_cppm_docs.md)


## H

### `heap_`

```
                DocIteratorEntry entry = {children_[i]->DocID(), i};
                heap_.AddEntry(entry);
            }
```

[↑ Back to docs](keyword_iterator_cppm_docs.md)

### `https`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](keyword_iterator_cppm_docs.md)


## I

### `INVALID_ROWID`

```
    bool Next(const RowID doc_id) override {
        if (doc_id_ == INVALID_ROWID) {
            for (u32 i = 0; i < children_.size(); ++i) {
```

[↑ Back to docs](keyword_iterator_cppm_docs.md)

### `Inc`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](keyword_iterator_cppm_docs.md)

### `InfiniFlow`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](keyword_iterator_cppm_docs.md)

### `implementation`

```

    /* pure virtual methods implementation */
    bool Next(const RowID doc_id) override {
```

[↑ Back to docs](keyword_iterator_cppm_docs.md)

### `implied`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](keyword_iterator_cppm_docs.md)

### `import`

```

import :index_defines;
import :doc_iterator;
```

[↑ Back to docs](keyword_iterator_cppm_docs.md)

### `index_defines`

```

import :index_defines;
import :doc_iterator;
```

[↑ Back to docs](keyword_iterator_cppm_docs.md)

### `infinity`

```

export module infinity_core:keyword_iterator;

```

[↑ Back to docs](keyword_iterator_cppm_docs.md)

### `infinity_core`

```

export module infinity_core:keyword_iterator;

```

[↑ Back to docs](keyword_iterator_cppm_docs.md)

### `internal_types`

```

import internal_types;

```

[↑ Back to docs](keyword_iterator_cppm_docs.md)

### `iterators`

```
public:
    KeywordIterator(std::vector<std::unique_ptr<DocIterator>> iterators, const float weight)
        : MultiDocIterator(std::move(iterators)),...
```

[↑ Back to docs](keyword_iterator_cppm_docs.md)


## K

### `KIND`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](keyword_iterator_cppm_docs.md)

### `KeywordIterator`

```

export class KeywordIterator final : public MultiDocIterator {
public:
```

[↑ Back to docs](keyword_iterator_cppm_docs.md)

### `keyword_iterator`

```

export module infinity_core:keyword_iterator;

```

[↑ Back to docs](keyword_iterator_cppm_docs.md)


## L

### `LICENSE`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](keyword_iterator_cppm_docs.md)

### `License`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](keyword_iterator_cppm_docs.md)

### `Licensed`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](keyword_iterator_cppm_docs.md)

### `language`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](keyword_iterator_cppm_docs.md)

### `law`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](keyword_iterator_cppm_docs.md)

### `licenses`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](keyword_iterator_cppm_docs.md)

### `limitations`

```
// See the License for the specific language governing permissions and
// limitations under the License.

```

[↑ Back to docs](keyword_iterator_cppm_docs.md)


## M

### `MatchCount`

```

    u32 MatchCount() const override { return 0; }

```

[↑ Back to docs](keyword_iterator_cppm_docs.md)

### `MultiDocIterator`

```

export class KeywordIterator final : public MultiDocIterator {
public:
```

[↑ Back to docs](keyword_iterator_cppm_docs.md)

### `may`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](keyword_iterator_cppm_docs.md)

### `methods`

```

    /* pure virtual methods implementation */
    bool Next(const RowID doc_id) override {
```

[↑ Back to docs](keyword_iterator_cppm_docs.md)

### `module`

```

export module infinity_core:keyword_iterator;

```

[↑ Back to docs](keyword_iterator_cppm_docs.md)

### `move`

```
    KeywordIterator(std::vector<std::unique_ptr<DocIterator>> iterators, const float weight)
        : MultiDocIterator(std::move(iterators)), weight_...
```

[↑ Back to docs](keyword_iterator_cppm_docs.md)

### `multi_doc_iterator`

```
import :doc_iterator;
import :multi_doc_iterator;
import :or_iterator;
```

[↑ Back to docs](keyword_iterator_cppm_docs.md)


## N

### `Name`

```

    std::string Name() const override { return "KeywordIterator"; }

```

[↑ Back to docs](keyword_iterator_cppm_docs.md)

### `Next`

```
    /* pure virtual methods implementation */
    bool Next(const RowID doc_id) override {
        if (doc_id_ == INVALID_ROWID) {
```

[↑ Back to docs](keyword_iterator_cppm_docs.md)

### `namespace`

```

namespace infinity {

```

[↑ Back to docs](keyword_iterator_cppm_docs.md)

### `not`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](keyword_iterator_cppm_docs.md)

### `nothing`

```

    void UpdateScoreThreshold(float threshold) override { /* do nothing */ }

```

[↑ Back to docs](keyword_iterator_cppm_docs.md)


## O

### `obtain`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](keyword_iterator_cppm_docs.md)

### `or_iterator`

```
import :multi_doc_iterator;
import :or_iterator;

```

[↑ Back to docs](keyword_iterator_cppm_docs.md)

### `org`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](keyword_iterator_cppm_docs.md)

### `override`

```

    DocIteratorType GetType() const override { return DocIteratorType::kKeywordIterator; }

```

[↑ Back to docs](keyword_iterator_cppm_docs.md)


## P

### `permissions`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](keyword_iterator_cppm_docs.md)

### `private`

```

private:
    const float weight_ = 1.0f;
```

[↑ Back to docs](keyword_iterator_cppm_docs.md)

### `public`

```

export class KeywordIterator final : public MultiDocIterator {
public:
```

[↑ Back to docs](keyword_iterator_cppm_docs.md)

### `pure`

```

    /* pure virtual methods implementation */
    bool Next(const RowID doc_id) override {
```

[↑ Back to docs](keyword_iterator_cppm_docs.md)


## R

### `RowID`

```
    /* pure virtual methods implementation */
    bool Next(const RowID doc_id) override {
        if (doc_id_ == INVALID_ROWID) {
```

[↑ Back to docs](keyword_iterator_cppm_docs.md)

### `required`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](keyword_iterator_cppm_docs.md)

### `reserved`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](keyword_iterator_cppm_docs.md)

### `return`

```

    DocIteratorType GetType() const override { return DocIteratorType::kKeywordIterator; }

```

[↑ Back to docs](keyword_iterator_cppm_docs.md)

### `rights`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](keyword_iterator_cppm_docs.md)


## S

### `Score`

```

    float Score() override { return weight_; }

```

[↑ Back to docs](keyword_iterator_cppm_docs.md)

### `See`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](keyword_iterator_cppm_docs.md)

### `size`

```
        estimate_iterate_cost_ = {};
        for (u32 i = 0; i < children_.size(); ++i) {
            estimate_iterate_cost_ += children_[i]->GetEstim...
```

[↑ Back to docs](keyword_iterator_cppm_docs.md)

### `software`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](keyword_iterator_cppm_docs.md)

### `specific`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](keyword_iterator_cppm_docs.md)

### `std`

```
public:
    KeywordIterator(std::vector<std::unique_ptr<DocIterator>> iterators, const float weight)
        : MultiDocIterator(std::move(iterators)),...
```

[↑ Back to docs](keyword_iterator_cppm_docs.md)

### `string`

```

    std::string Name() const override { return "KeywordIterator"; }

```

[↑ Back to docs](keyword_iterator_cppm_docs.md)


## T

### `TopEntry`

```
            heap_.BuildHeap();
            doc_id_ = heap_.TopEntry().doc_id_;
        }
```

[↑ Back to docs](keyword_iterator_cppm_docs.md)

### `the`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](keyword_iterator_cppm_docs.md)

### `this`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](keyword_iterator_cppm_docs.md)

### `threshold`

```

    void UpdateScoreThreshold(float threshold) override { /* do nothing */ }

```

[↑ Back to docs](keyword_iterator_cppm_docs.md)

### `top`

```
        while (doc_id > heap_.TopEntry().doc_id_) {
            DocIterator *top = children_[heap_.TopEntry().entry_id_].get();
            top->Next(...
```

[↑ Back to docs](keyword_iterator_cppm_docs.md)

### `true`

```
        if (doc_id_ != INVALID_ROWID && doc_id_ >= doc_id) {
            return true;
        }
```

[↑ Back to docs](keyword_iterator_cppm_docs.md)


## U

### `Unless`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](keyword_iterator_cppm_docs.md)

### `UpdateScoreThreshold`

```

    void UpdateScoreThreshold(float threshold) override { /* do nothing */ }

```

[↑ Back to docs](keyword_iterator_cppm_docs.md)

### `u32`

```
        estimate_iterate_cost_ = {};
        for (u32 i = 0; i < children_.size(); ++i) {
            estimate_iterate_cost_ += children_[i]->GetEstim...
```

[↑ Back to docs](keyword_iterator_cppm_docs.md)

### `under`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](keyword_iterator_cppm_docs.md)

### `unique_ptr`

```
public:
    KeywordIterator(std::vector<std::unique_ptr<DocIterator>> iterators, const float weight)
        : MultiDocIterator(std::move(iterators)),...
```

[↑ Back to docs](keyword_iterator_cppm_docs.md)

### `use`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](keyword_iterator_cppm_docs.md)


## V

### `Version`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](keyword_iterator_cppm_docs.md)

### `vector`

```
public:
    KeywordIterator(std::vector<std::unique_ptr<DocIterator>> iterators, const float weight)
        : MultiDocIterator(std::move(iterators)),...
```

[↑ Back to docs](keyword_iterator_cppm_docs.md)

### `virtual`

```

    /* pure virtual methods implementation */
    bool Next(const RowID doc_id) override {
```

[↑ Back to docs](keyword_iterator_cppm_docs.md)

### `void`

```

    void UpdateScoreThreshold(float threshold) override { /* do nothing */ }

```

[↑ Back to docs](keyword_iterator_cppm_docs.md)


## W

### `WARRANTIES`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](keyword_iterator_cppm_docs.md)

### `WITHOUT`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](keyword_iterator_cppm_docs.md)

### `weight`

```
public:
    KeywordIterator(std::vector<std::unique_ptr<DocIterator>> iterators, const float weight)
        : MultiDocIterator(std::move(iterators)),...
```

[↑ Back to docs](keyword_iterator_cppm_docs.md)

### `weight_`

```
    KeywordIterator(std::vector<std::unique_ptr<DocIterator>> iterators, const float weight)
        : MultiDocIterator(std::move(iterators)), weight_...
```

[↑ Back to docs](keyword_iterator_cppm_docs.md)

### `while`

```
        }
        while (doc_id > heap_.TopEntry().doc_id_) {
            DocIterator *top = children_[heap_.TopEntry().entry_id_].get();
```

[↑ Back to docs](keyword_iterator_cppm_docs.md)

### `with`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](keyword_iterator_cppm_docs.md)

### `writing`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](keyword_iterator_cppm_docs.md)

### `www`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](keyword_iterator_cppm_docs.md)


## Y

### `You`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](keyword_iterator_cppm_docs.md)

### `you`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](keyword_iterator_cppm_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
