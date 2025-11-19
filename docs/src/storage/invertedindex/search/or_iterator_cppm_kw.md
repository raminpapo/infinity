# Keywords Index: or_iterator.cppm

**Source:** `src/storage/invertedindex/search/or_iterator.cppm`
**Total Keywords:** 124

---


## A

### `ANY`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](or_iterator_cppm_docs.md)

### `AddEntry`

```

    void AddEntry(const DocIteratorEntry &entry) { iterator_heap_.push_back(entry); }

```

[↑ Back to docs](or_iterator_cppm_docs.md)

### `AdjustDown`

```

    void AdjustDown(size_t idx);

```

[↑ Back to docs](or_iterator_cppm_docs.md)

### `All`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](or_iterator_cppm_docs.md)

### `Apache`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](or_iterator_cppm_docs.md)

### `agreed`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](or_iterator_cppm_docs.md)

### `and`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](or_iterator_cppm_docs.md)

### `apache`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](or_iterator_cppm_docs.md)

### `applicable`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](or_iterator_cppm_docs.md)


## B

### `BASIS`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](or_iterator_cppm_docs.md)

### `BuildHeap`

```

    void BuildHeap();

```

[↑ Back to docs](or_iterator_cppm_docs.md)

### `begin`

```
public:
    std::vector<DocIteratorEntry> iterator_heap_; // children begin with 1
};
```

[↑ Back to docs](or_iterator_cppm_docs.md)

### `bool`

```
    /* pure virtual methods implementation */
    bool Next(RowID doc_id) override;

```

[↑ Back to docs](or_iterator_cppm_docs.md)


## C

### `CONDITIONS`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](or_iterator_cppm_docs.md)

### `Copyright`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](or_iterator_cppm_docs.md)

### `cache`

```
    DocIteratorHeap heap_;
    // score cache
    RowID score_cache_docid_ = INVALID_ROWID;
```

[↑ Back to docs](or_iterator_cppm_docs.md)

### `children`

```
public:
    std::vector<DocIteratorEntry> iterator_heap_; // children begin with 1
};
```

[↑ Back to docs](or_iterator_cppm_docs.md)

### `children_`

```
private:
    DocIterator *GetDocIterator(u32 i) { return children_[i].get(); }

```

[↑ Back to docs](or_iterator_cppm_docs.md)

### `class`

```

export class OrIterator : public MultiDocIterator {
public:
```

[↑ Back to docs](or_iterator_cppm_docs.md)

### `compliance`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](or_iterator_cppm_docs.md)

### `const`

```

    void AddEntry(const DocIteratorEntry &entry) { iterator_heap_.push_back(entry); }

```

[↑ Back to docs](or_iterator_cppm_docs.md)

### `copy`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](or_iterator_cppm_docs.md)


## D

### `DocIterator`

```

export struct DocIteratorEntry {
    RowID doc_id_{INVALID_ROWID};
```

[↑ Back to docs](or_iterator_cppm_docs.md)

### `DocIteratorEntry`

```

export struct DocIteratorEntry {
    RowID doc_id_{INVALID_ROWID};
```

[↑ Back to docs](or_iterator_cppm_docs.md)

### `DocIteratorHeap`

```

export struct DocIteratorHeap {
public:
```

[↑ Back to docs](or_iterator_cppm_docs.md)

### `DocIteratorType`

```

    DocIteratorType GetType() const override { return DocIteratorType::kOrIterator; }

```

[↑ Back to docs](or_iterator_cppm_docs.md)

### `distributed`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](or_iterator_cppm_docs.md)

### `doc_id`

```
export struct DocIteratorEntry {
    RowID doc_id_{INVALID_ROWID};
    u32 entry_id_{0};
```

[↑ Back to docs](or_iterator_cppm_docs.md)

### `doc_id_`

```
export struct DocIteratorEntry {
    RowID doc_id_{INVALID_ROWID};
    u32 entry_id_{0};
```

[↑ Back to docs](or_iterator_cppm_docs.md)

### `doc_iterator`

```
import :index_defines;
import :doc_iterator;
import :multi_doc_iterator;
```

[↑ Back to docs](or_iterator_cppm_docs.md)


## E

### `either`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](or_iterator_cppm_docs.md)

### `entry`

```
    RowID doc_id_{INVALID_ROWID};
    u32 entry_id_{0};
};
```

[↑ Back to docs](or_iterator_cppm_docs.md)

### `entry_id_`

```
    RowID doc_id_{INVALID_ROWID};
    u32 entry_id_{0};
};
```

[↑ Back to docs](or_iterator_cppm_docs.md)

### `except`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](or_iterator_cppm_docs.md)

### `export`

```

export module infinity_core:or_iterator;

```

[↑ Back to docs](or_iterator_cppm_docs.md)

### `express`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](or_iterator_cppm_docs.md)


## F

### `file`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](or_iterator_cppm_docs.md)

### `float`

```

    float Score() override;

```

[↑ Back to docs](or_iterator_cppm_docs.md)

### `for`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](or_iterator_cppm_docs.md)


## G

### `GetDocIterator`

```
private:
    DocIterator *GetDocIterator(u32 i) { return children_[i].get(); }

```

[↑ Back to docs](or_iterator_cppm_docs.md)

### `GetType`

```

    DocIteratorType GetType() const override { return DocIteratorType::kOrIterator; }

```

[↑ Back to docs](or_iterator_cppm_docs.md)

### `get`

```
private:
    DocIterator *GetDocIterator(u32 i) { return children_[i].get(); }

```

[↑ Back to docs](or_iterator_cppm_docs.md)

### `governing`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](or_iterator_cppm_docs.md)


## H

### `heap_`

```
public:
    DocIteratorHeap() { iterator_heap_.resize(1); }

```

[↑ Back to docs](or_iterator_cppm_docs.md)

### `https`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](or_iterator_cppm_docs.md)


## I

### `INVALID_ROWID`

```
export struct DocIteratorEntry {
    RowID doc_id_{INVALID_ROWID};
    u32 entry_id_{0};
```

[↑ Back to docs](or_iterator_cppm_docs.md)

### `Inc`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](or_iterator_cppm_docs.md)

### `InfiniFlow`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](or_iterator_cppm_docs.md)

### `idx`

```

    void AdjustDown(size_t idx);

```

[↑ Back to docs](or_iterator_cppm_docs.md)

### `implementation`

```

    /* pure virtual methods implementation */
    bool Next(RowID doc_id) override;
```

[↑ Back to docs](or_iterator_cppm_docs.md)

### `implied`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](or_iterator_cppm_docs.md)

### `import`

```

import :index_defines;
import :doc_iterator;
```

[↑ Back to docs](or_iterator_cppm_docs.md)

### `index_defines`

```

import :index_defines;
import :doc_iterator;
```

[↑ Back to docs](or_iterator_cppm_docs.md)

### `infinity`

```

export module infinity_core:or_iterator;

```

[↑ Back to docs](or_iterator_cppm_docs.md)

### `infinity_core`

```

export module infinity_core:or_iterator;

```

[↑ Back to docs](or_iterator_cppm_docs.md)

### `internal_types`

```

import internal_types;

```

[↑ Back to docs](or_iterator_cppm_docs.md)

### `iterator_heap_`

```
public:
    DocIteratorHeap() { iterator_heap_.resize(1); }

```

[↑ Back to docs](or_iterator_cppm_docs.md)

### `iterators`

```
public:
    OrIterator(std::vector<std::unique_ptr<DocIterator>> iterators);

```

[↑ Back to docs](or_iterator_cppm_docs.md)


## K

### `KIND`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](or_iterator_cppm_docs.md)


## L

### `LICENSE`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](or_iterator_cppm_docs.md)

### `License`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](or_iterator_cppm_docs.md)

### `Licensed`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](or_iterator_cppm_docs.md)

### `language`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](or_iterator_cppm_docs.md)

### `law`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](or_iterator_cppm_docs.md)

### `licenses`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](or_iterator_cppm_docs.md)

### `limitations`

```
// See the License for the specific language governing permissions and
// limitations under the License.

```

[↑ Back to docs](or_iterator_cppm_docs.md)


## M

### `MatchCount`

```

    u32 MatchCount() const override;

```

[↑ Back to docs](or_iterator_cppm_docs.md)

### `MultiDocIterator`

```

export class OrIterator : public MultiDocIterator {
public:
```

[↑ Back to docs](or_iterator_cppm_docs.md)

### `may`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](or_iterator_cppm_docs.md)

### `methods`

```

    /* pure virtual methods implementation */
    bool Next(RowID doc_id) override;
```

[↑ Back to docs](or_iterator_cppm_docs.md)

### `module`

```

export module infinity_core:or_iterator;

```

[↑ Back to docs](or_iterator_cppm_docs.md)

### `multi_doc_iterator`

```
import :doc_iterator;
import :multi_doc_iterator;

```

[↑ Back to docs](or_iterator_cppm_docs.md)


## N

### `Name`

```

    std::string Name() const override { return "OrIterator"; }

```

[↑ Back to docs](or_iterator_cppm_docs.md)

### `Next`

```
    /* pure virtual methods implementation */
    bool Next(RowID doc_id) override;

```

[↑ Back to docs](or_iterator_cppm_docs.md)

### `namespace`

```

namespace infinity {

```

[↑ Back to docs](or_iterator_cppm_docs.md)

### `not`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](or_iterator_cppm_docs.md)


## O

### `OrIterator`

```

export class OrIterator : public MultiDocIterator {
public:
```

[↑ Back to docs](or_iterator_cppm_docs.md)

### `obtain`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](or_iterator_cppm_docs.md)

### `or_iterator`

```

export module infinity_core:or_iterator;

```

[↑ Back to docs](or_iterator_cppm_docs.md)

### `org`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](or_iterator_cppm_docs.md)

### `override`

```

    DocIteratorType GetType() const override { return DocIteratorType::kOrIterator; }

```

[↑ Back to docs](or_iterator_cppm_docs.md)


## P

### `permissions`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](or_iterator_cppm_docs.md)

### `private`

```

private:
    DocIterator *GetDocIterator(u32 i) { return children_[i].get(); }
```

[↑ Back to docs](or_iterator_cppm_docs.md)

### `public`

```
export struct DocIteratorHeap {
public:
    DocIteratorHeap() { iterator_heap_.resize(1); }
```

[↑ Back to docs](or_iterator_cppm_docs.md)

### `pure`

```

    /* pure virtual methods implementation */
    bool Next(RowID doc_id) override;
```

[↑ Back to docs](or_iterator_cppm_docs.md)

### `push_back`

```

    void AddEntry(const DocIteratorEntry &entry) { iterator_heap_.push_back(entry); }

```

[↑ Back to docs](or_iterator_cppm_docs.md)


## R

### `RowID`

```
export struct DocIteratorEntry {
    RowID doc_id_{INVALID_ROWID};
    u32 entry_id_{0};
```

[↑ Back to docs](or_iterator_cppm_docs.md)

### `required`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](or_iterator_cppm_docs.md)

### `reserved`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](or_iterator_cppm_docs.md)

### `resize`

```
public:
    DocIteratorHeap() { iterator_heap_.resize(1); }

```

[↑ Back to docs](or_iterator_cppm_docs.md)

### `return`

```

    DocIteratorEntry &TopEntry() { return iterator_heap_[1]; }

```

[↑ Back to docs](or_iterator_cppm_docs.md)

### `rights`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](or_iterator_cppm_docs.md)


## S

### `Score`

```

    float Score() override;

```

[↑ Back to docs](or_iterator_cppm_docs.md)

### `See`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](or_iterator_cppm_docs.md)

### `score`

```
    DocIteratorHeap heap_;
    // score cache
    RowID score_cache_docid_ = INVALID_ROWID;
```

[↑ Back to docs](or_iterator_cppm_docs.md)

### `score_cache_`

```
    // score cache
    RowID score_cache_docid_ = INVALID_ROWID;
    float score_cache_ = 0.0f;
```

[↑ Back to docs](or_iterator_cppm_docs.md)

### `score_cache_docid_`

```
    // score cache
    RowID score_cache_docid_ = INVALID_ROWID;
    float score_cache_ = 0.0f;
```

[↑ Back to docs](or_iterator_cppm_docs.md)

### `size_t`

```

    void AdjustDown(size_t idx);

```

[↑ Back to docs](or_iterator_cppm_docs.md)

### `software`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](or_iterator_cppm_docs.md)

### `specific`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](or_iterator_cppm_docs.md)

### `std`

```
public:
    std::vector<DocIteratorEntry> iterator_heap_; // children begin with 1
};
```

[↑ Back to docs](or_iterator_cppm_docs.md)

### `string`

```

    std::string Name() const override { return "OrIterator"; }

```

[↑ Back to docs](or_iterator_cppm_docs.md)

### `struct`

```

export struct DocIteratorEntry {
    RowID doc_id_{INVALID_ROWID};
```

[↑ Back to docs](or_iterator_cppm_docs.md)


## T

### `TopEntry`

```

    DocIteratorEntry &TopEntry() { return iterator_heap_[1]; }

```

[↑ Back to docs](or_iterator_cppm_docs.md)

### `the`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](or_iterator_cppm_docs.md)

### `this`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](or_iterator_cppm_docs.md)

### `threshold`

```

    void UpdateScoreThreshold(float threshold) override;

```

[↑ Back to docs](or_iterator_cppm_docs.md)


## U

### `Unless`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](or_iterator_cppm_docs.md)

### `UpdateScoreThreshold`

```

    void UpdateScoreThreshold(float threshold) override;

```

[↑ Back to docs](or_iterator_cppm_docs.md)

### `u32`

```
    RowID doc_id_{INVALID_ROWID};
    u32 entry_id_{0};
};
```

[↑ Back to docs](or_iterator_cppm_docs.md)

### `under`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](or_iterator_cppm_docs.md)

### `unique_ptr`

```
public:
    OrIterator(std::vector<std::unique_ptr<DocIterator>> iterators);

```

[↑ Back to docs](or_iterator_cppm_docs.md)

### `use`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](or_iterator_cppm_docs.md)


## V

### `Version`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](or_iterator_cppm_docs.md)

### `vector`

```
public:
    std::vector<DocIteratorEntry> iterator_heap_; // children begin with 1
};
```

[↑ Back to docs](or_iterator_cppm_docs.md)

### `virtual`

```

    /* pure virtual methods implementation */
    bool Next(RowID doc_id) override;
```

[↑ Back to docs](or_iterator_cppm_docs.md)

### `void`

```

    void AddEntry(const DocIteratorEntry &entry) { iterator_heap_.push_back(entry); }

```

[↑ Back to docs](or_iterator_cppm_docs.md)


## W

### `WARRANTIES`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](or_iterator_cppm_docs.md)

### `WITHOUT`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](or_iterator_cppm_docs.md)

### `with`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](or_iterator_cppm_docs.md)

### `writing`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](or_iterator_cppm_docs.md)

### `www`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](or_iterator_cppm_docs.md)


## Y

### `You`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](or_iterator_cppm_docs.md)

### `you`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](or_iterator_cppm_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
