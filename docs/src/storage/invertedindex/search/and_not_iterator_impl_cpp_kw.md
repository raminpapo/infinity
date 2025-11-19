# Keywords Index: and_not_iterator_impl.cpp

**Source:** `src/storage/invertedindex/search/and_not_iterator_impl.cpp`
**Total Keywords:** 110

---


## A

### `ANY`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](and_not_iterator_impl_cpp_docs.md)

### `All`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](and_not_iterator_impl_cpp_docs.md)

### `AndNotIterator`

```

AndNotIterator::AndNotIterator(std::vector<std::unique_ptr<DocIterator>> iterators) : MultiDocIterator(std::move(iterators)) {
    std::sort(children...
```

[↑ Back to docs](and_not_iterator_impl_cpp_docs.md)

### `Apache`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](and_not_iterator_impl_cpp_docs.md)

### `agreed`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](and_not_iterator_impl_cpp_docs.md)

### `and`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](and_not_iterator_impl_cpp_docs.md)

### `and_not_iterator`

```

module infinity_core:and_not_iterator.impl;

```

[↑ Back to docs](and_not_iterator_impl_cpp_docs.md)

### `apache`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](and_not_iterator_impl_cpp_docs.md)

### `applicable`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](and_not_iterator_impl_cpp_docs.md)

### `auto`

```
AndNotIterator::AndNotIterator(std::vector<std::unique_ptr<DocIterator>> iterators) : MultiDocIterator(std::move(iterators)) {
    std::sort(children_...
```

[↑ Back to docs](and_not_iterator_impl_cpp_docs.md)


## B

### `BASIS`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](and_not_iterator_impl_cpp_docs.md)

### `BM25ScoreUpperBound`

```
    });
    bm25_score_upper_bound_ = children_[0]->BM25ScoreUpperBound();
    estimate_iterate_cost_ = children_[0]->GetEstimateIterateCost();
```

[↑ Back to docs](and_not_iterator_impl_cpp_docs.md)

### `begin`

```
AndNotIterator::AndNotIterator(std::vector<std::unique_ptr<DocIterator>> iterators) : MultiDocIterator(std::move(iterators)) {
    std::sort(children_...
```

[↑ Back to docs](and_not_iterator_impl_cpp_docs.md)

### `bm25_score_upper_bound_`

```
    });
    bm25_score_upper_bound_ = children_[0]->BM25ScoreUpperBound();
    estimate_iterate_cost_ = children_[0]->GetEstimateIterateCost();
```

[↑ Back to docs](and_not_iterator_impl_cpp_docs.md)

### `bool`

```

bool AndNotIterator::Next(RowID doc_id) {
    bool next_loop = false;
```

[↑ Back to docs](and_not_iterator_impl_cpp_docs.md)

### `break`

```
        if (doc_id == INVALID_ROWID) [[unlikely]] {
            break;
        }
```

[↑ Back to docs](and_not_iterator_impl_cpp_docs.md)


## C

### `CONDITIONS`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](and_not_iterator_impl_cpp_docs.md)

### `Copyright`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](and_not_iterator_impl_cpp_docs.md)

### `children_`

```
AndNotIterator::AndNotIterator(std::vector<std::unique_ptr<DocIterator>> iterators) : MultiDocIterator(std::move(iterators)) {
    std::sort(children_...
```

[↑ Back to docs](and_not_iterator_impl_cpp_docs.md)

### `compliance`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](and_not_iterator_impl_cpp_docs.md)

### `const`

```
AndNotIterator::AndNotIterator(std::vector<std::unique_ptr<DocIterator>> iterators) : MultiDocIterator(std::move(iterators)) {
    std::sort(children_...
```

[↑ Back to docs](and_not_iterator_impl_cpp_docs.md)

### `copy`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](and_not_iterator_impl_cpp_docs.md)


## D

### `DocID`

```
        children_[0]->Next(doc_id);
        doc_id = children_[0]->DocID();
        if (doc_id == INVALID_ROWID) [[unlikely]] {
```

[↑ Back to docs](and_not_iterator_impl_cpp_docs.md)

### `DocIterator`

```

AndNotIterator::AndNotIterator(std::vector<std::unique_ptr<DocIterator>> iterators) : MultiDocIterator(std::move(iterators)) {
    std::sort(children...
```

[↑ Back to docs](and_not_iterator_impl_cpp_docs.md)

### `distributed`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](and_not_iterator_impl_cpp_docs.md)

### `doc`

```
import :index_defines;
import :multi_doc_iterator;
import :doc_iterator;
```

[↑ Back to docs](and_not_iterator_impl_cpp_docs.md)

### `doc_id`

```

bool AndNotIterator::Next(RowID doc_id) {
    bool next_loop = false;
```

[↑ Back to docs](and_not_iterator_impl_cpp_docs.md)

### `doc_id_`

```
    } while (next_loop);
    doc_id_ = doc_id;
    return doc_id != INVALID_ROWID;
```

[↑ Back to docs](and_not_iterator_impl_cpp_docs.md)

### `doc_iterator`

```
import :index_defines;
import :multi_doc_iterator;
import :doc_iterator;
```

[↑ Back to docs](and_not_iterator_impl_cpp_docs.md)


## E

### `either`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](and_not_iterator_impl_cpp_docs.md)

### `end`

```
AndNotIterator::AndNotIterator(std::vector<std::unique_ptr<DocIterator>> iterators) : MultiDocIterator(std::move(iterators)) {
    std::sort(children_...
```

[↑ Back to docs](and_not_iterator_impl_cpp_docs.md)

### `estimate_iterate_cost_`

```
    bm25_score_upper_bound_ = children_[0]->BM25ScoreUpperBound();
    estimate_iterate_cost_ = children_[0]->GetEstimateIterateCost();
}
```

[↑ Back to docs](and_not_iterator_impl_cpp_docs.md)

### `except`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](and_not_iterator_impl_cpp_docs.md)

### `express`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](and_not_iterator_impl_cpp_docs.md)


## F

### `false`

```
bool AndNotIterator::Next(RowID doc_id) {
    bool next_loop = false;
    do {
```

[↑ Back to docs](and_not_iterator_impl_cpp_docs.md)

### `file`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](and_not_iterator_impl_cpp_docs.md)

### `float`

```

float AndNotIterator::Score() { return children_[0]->Score(); }

```

[↑ Back to docs](and_not_iterator_impl_cpp_docs.md)

### `for`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](and_not_iterator_impl_cpp_docs.md)


## G

### `GetEstimateIterateCost`

```
    std::sort(children_.begin() + 1, children_.end(), [](const auto &lhs, const auto &rhs) {
        return lhs->GetEstimateIterateCost() < rhs->GetEs...
```

[↑ Back to docs](and_not_iterator_impl_cpp_docs.md)

### `governing`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](and_not_iterator_impl_cpp_docs.md)


## H

### `https`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](and_not_iterator_impl_cpp_docs.md)


## I

### `INVALID_ROWID`

```
        doc_id = children_[0]->DocID();
        if (doc_id == INVALID_ROWID) [[unlikely]] {
            break;
```

[↑ Back to docs](and_not_iterator_impl_cpp_docs.md)

### `Inc`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](and_not_iterator_impl_cpp_docs.md)

### `InfiniFlow`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](and_not_iterator_impl_cpp_docs.md)

### `impl`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](and_not_iterator_impl_cpp_docs.md)

### `implied`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](and_not_iterator_impl_cpp_docs.md)

### `import`

```

import :and_not_iterator;
import :index_defines;
```

[↑ Back to docs](and_not_iterator_impl_cpp_docs.md)

### `index_defines`

```
import :and_not_iterator;
import :index_defines;
import :multi_doc_iterator;
```

[↑ Back to docs](and_not_iterator_impl_cpp_docs.md)

### `infinity`

```

module infinity_core:and_not_iterator.impl;

```

[↑ Back to docs](and_not_iterator_impl_cpp_docs.md)

### `infinity_core`

```

module infinity_core:and_not_iterator.impl;

```

[↑ Back to docs](and_not_iterator_impl_cpp_docs.md)

### `internal_types`

```

import internal_types;

```

[↑ Back to docs](and_not_iterator_impl_cpp_docs.md)

### `iterators`

```

AndNotIterator::AndNotIterator(std::vector<std::unique_ptr<DocIterator>> iterators) : MultiDocIterator(std::move(iterators)) {
    std::sort(children...
```

[↑ Back to docs](and_not_iterator_impl_cpp_docs.md)


## K

### `KIND`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](and_not_iterator_impl_cpp_docs.md)


## L

### `LICENSE`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](and_not_iterator_impl_cpp_docs.md)

### `License`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](and_not_iterator_impl_cpp_docs.md)

### `Licensed`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](and_not_iterator_impl_cpp_docs.md)

### `language`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](and_not_iterator_impl_cpp_docs.md)

### `law`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](and_not_iterator_impl_cpp_docs.md)

### `lhs`

```
AndNotIterator::AndNotIterator(std::vector<std::unique_ptr<DocIterator>> iterators) : MultiDocIterator(std::move(iterators)) {
    std::sort(children_...
```

[↑ Back to docs](and_not_iterator_impl_cpp_docs.md)

### `licenses`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](and_not_iterator_impl_cpp_docs.md)

### `limitations`

```
// See the License for the specific language governing permissions and
// limitations under the License.

```

[↑ Back to docs](and_not_iterator_impl_cpp_docs.md)


## M

### `MatchCount`

```

u32 AndNotIterator::MatchCount() const { return children_[0]->MatchCount(); }

```

[↑ Back to docs](and_not_iterator_impl_cpp_docs.md)

### `MultiDocIterator`

```

AndNotIterator::AndNotIterator(std::vector<std::unique_ptr<DocIterator>> iterators) : MultiDocIterator(std::move(iterators)) {
    std::sort(children...
```

[↑ Back to docs](and_not_iterator_impl_cpp_docs.md)

### `may`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](and_not_iterator_impl_cpp_docs.md)

### `module`

```

module infinity_core:and_not_iterator.impl;

```

[↑ Back to docs](and_not_iterator_impl_cpp_docs.md)

### `move`

```

AndNotIterator::AndNotIterator(std::vector<std::unique_ptr<DocIterator>> iterators) : MultiDocIterator(std::move(iterators)) {
    std::sort(children...
```

[↑ Back to docs](and_not_iterator_impl_cpp_docs.md)

### `multi_doc_iterator`

```
import :index_defines;
import :multi_doc_iterator;
import :doc_iterator;
```

[↑ Back to docs](and_not_iterator_impl_cpp_docs.md)


## N

### `Next`

```

bool AndNotIterator::Next(RowID doc_id) {
    bool next_loop = false;
```

[↑ Back to docs](and_not_iterator_impl_cpp_docs.md)

### `namespace`

```

namespace infinity {

```

[↑ Back to docs](and_not_iterator_impl_cpp_docs.md)

### `next_loop`

```
bool AndNotIterator::Next(RowID doc_id) {
    bool next_loop = false;
    do {
```

[↑ Back to docs](and_not_iterator_impl_cpp_docs.md)

### `not`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](and_not_iterator_impl_cpp_docs.md)

### `now`

```
        }
        // now doc_id < INVALID_ROWID
        next_loop = false;
```

[↑ Back to docs](and_not_iterator_impl_cpp_docs.md)


## O

### `obtain`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](and_not_iterator_impl_cpp_docs.md)

### `org`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](and_not_iterator_impl_cpp_docs.md)


## P

### `permissions`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](and_not_iterator_impl_cpp_docs.md)


## R

### `RowID`

```

bool AndNotIterator::Next(RowID doc_id) {
    bool next_loop = false;
```

[↑ Back to docs](and_not_iterator_impl_cpp_docs.md)

### `required`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](and_not_iterator_impl_cpp_docs.md)

### `reserved`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](and_not_iterator_impl_cpp_docs.md)

### `return`

```
    std::sort(children_.begin() + 1, children_.end(), [](const auto &lhs, const auto &rhs) {
        return lhs->GetEstimateIterateCost() < rhs->GetEs...
```

[↑ Back to docs](and_not_iterator_impl_cpp_docs.md)

### `rhs`

```
AndNotIterator::AndNotIterator(std::vector<std::unique_ptr<DocIterator>> iterators) : MultiDocIterator(std::move(iterators)) {
    std::sort(children_...
```

[↑ Back to docs](and_not_iterator_impl_cpp_docs.md)

### `rights`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](and_not_iterator_impl_cpp_docs.md)


## S

### `Score`

```
    });
    bm25_score_upper_bound_ = children_[0]->BM25ScoreUpperBound();
    estimate_iterate_cost_ = children_[0]->GetEstimateIterateCost();
```

[↑ Back to docs](and_not_iterator_impl_cpp_docs.md)

### `See`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](and_not_iterator_impl_cpp_docs.md)

### `size`

```
        next_loop = false;
        for (u32 i = 1; i < children_.size(); ++i) {
            children_[i]->Next(doc_id);
```

[↑ Back to docs](and_not_iterator_impl_cpp_docs.md)

### `software`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](and_not_iterator_impl_cpp_docs.md)

### `sort`

```
AndNotIterator::AndNotIterator(std::vector<std::unique_ptr<DocIterator>> iterators) : MultiDocIterator(std::move(iterators)) {
    std::sort(children_...
```

[↑ Back to docs](and_not_iterator_impl_cpp_docs.md)

### `specific`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](and_not_iterator_impl_cpp_docs.md)

### `std`

```

AndNotIterator::AndNotIterator(std::vector<std::unique_ptr<DocIterator>> iterators) : MultiDocIterator(std::move(iterators)) {
    std::sort(children...
```

[↑ Back to docs](and_not_iterator_impl_cpp_docs.md)


## T

### `the`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](and_not_iterator_impl_cpp_docs.md)

### `this`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](and_not_iterator_impl_cpp_docs.md)

### `threshold`

```

void AndNotIterator::UpdateScoreThreshold(float threshold) { children_[0]->UpdateScoreThreshold(threshold); }

```

[↑ Back to docs](and_not_iterator_impl_cpp_docs.md)

### `true`

```
                ++doc_id;
                next_loop = true;
                break;
```

[↑ Back to docs](and_not_iterator_impl_cpp_docs.md)


## U

### `Unless`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](and_not_iterator_impl_cpp_docs.md)

### `UpdateScoreThreshold`

```

void AndNotIterator::UpdateScoreThreshold(float threshold) { children_[0]->UpdateScoreThreshold(threshold); }

```

[↑ Back to docs](and_not_iterator_impl_cpp_docs.md)

### `u32`

```
        next_loop = false;
        for (u32 i = 1; i < children_.size(); ++i) {
            children_[i]->Next(doc_id);
```

[↑ Back to docs](and_not_iterator_impl_cpp_docs.md)

### `under`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](and_not_iterator_impl_cpp_docs.md)

### `unique_ptr`

```

AndNotIterator::AndNotIterator(std::vector<std::unique_ptr<DocIterator>> iterators) : MultiDocIterator(std::move(iterators)) {
    std::sort(children...
```

[↑ Back to docs](and_not_iterator_impl_cpp_docs.md)

### `unlikely`

```
        doc_id = children_[0]->DocID();
        if (doc_id == INVALID_ROWID) [[unlikely]] {
            break;
```

[↑ Back to docs](and_not_iterator_impl_cpp_docs.md)

### `use`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](and_not_iterator_impl_cpp_docs.md)


## V

### `Version`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](and_not_iterator_impl_cpp_docs.md)

### `vector`

```

AndNotIterator::AndNotIterator(std::vector<std::unique_ptr<DocIterator>> iterators) : MultiDocIterator(std::move(iterators)) {
    std::sort(children...
```

[↑ Back to docs](and_not_iterator_impl_cpp_docs.md)

### `void`

```

void AndNotIterator::UpdateScoreThreshold(float threshold) { children_[0]->UpdateScoreThreshold(threshold); }

```

[↑ Back to docs](and_not_iterator_impl_cpp_docs.md)


## W

### `WARRANTIES`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](and_not_iterator_impl_cpp_docs.md)

### `WITHOUT`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](and_not_iterator_impl_cpp_docs.md)

### `while`

```
        }
    } while (next_loop);
    doc_id_ = doc_id;
```

[↑ Back to docs](and_not_iterator_impl_cpp_docs.md)

### `with`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](and_not_iterator_impl_cpp_docs.md)

### `writing`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](and_not_iterator_impl_cpp_docs.md)

### `www`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](and_not_iterator_impl_cpp_docs.md)


## Y

### `You`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](and_not_iterator_impl_cpp_docs.md)

### `you`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](and_not_iterator_impl_cpp_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
