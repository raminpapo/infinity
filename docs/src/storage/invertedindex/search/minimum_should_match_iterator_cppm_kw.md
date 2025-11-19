# Keywords Index: minimum_should_match_iterator.cppm

**Source:** `src/storage/invertedindex/search/minimum_should_match_iterator.cppm`
**Total Keywords:** 119

---


## A

### `ANY`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](minimum_should_match_iterator_cppm_docs.md)

### `All`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](minimum_should_match_iterator_cppm_docs.md)

### `Apache`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](minimum_should_match_iterator_cppm_docs.md)

### `agreed`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](minimum_should_match_iterator_cppm_docs.md)

### `and`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](minimum_should_match_iterator_cppm_docs.md)

### `apache`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](minimum_should_match_iterator_cppm_docs.md)

### `applicable`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](minimum_should_match_iterator_cppm_docs.md)


## B

### `BASIS`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](minimum_should_match_iterator_cppm_docs.md)

### `bool`

```

    bool Next(RowID doc_id) override;

```

[↑ Back to docs](minimum_should_match_iterator_cppm_docs.md)


## C

### `CONDITIONS`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](minimum_should_match_iterator_cppm_docs.md)

### `Copyright`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](minimum_should_match_iterator_cppm_docs.md)

### `cache`

```

    // score cache
    RowID score_cache_docid_ = {};
```

[↑ Back to docs](minimum_should_match_iterator_cppm_docs.md)

### `class`

```

export class MinimumShouldMatchIterator final : public MultiDocIterator {
public:
```

[↑ Back to docs](minimum_should_match_iterator_cppm_docs.md)

### `compliance`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](minimum_should_match_iterator_cppm_docs.md)

### `const`

```

    DocIteratorType GetType() const override { return DocIteratorType::kMinimumShouldMatchIterator; }

```

[↑ Back to docs](minimum_should_match_iterator_cppm_docs.md)

### `copy`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](minimum_should_match_iterator_cppm_docs.md)


## D

### `DocIterator`

```

export class MinimumShouldMatchIterator final : public MultiDocIterator {
public:
```

[↑ Back to docs](minimum_should_match_iterator_cppm_docs.md)

### `DocIteratorType`

```

    DocIteratorType GetType() const override { return DocIteratorType::kMinimumShouldMatchIterator; }

```

[↑ Back to docs](minimum_should_match_iterator_cppm_docs.md)

### `default`

```
        : T(std::move(iterators)), minimum_should_match_(minimum_should_match) {}
    ~MinimumShouldMatchWrapper() override = default;
    bool Next(R...
```

[↑ Back to docs](minimum_should_match_iterator_cppm_docs.md)

### `derived_from`

```

export template <std::derived_from<MultiDocIterator> T>
class MinimumShouldMatchWrapper final : public T {
```

[↑ Back to docs](minimum_should_match_iterator_cppm_docs.md)

### `distributed`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](minimum_should_match_iterator_cppm_docs.md)

### `doc_id`

```

    bool Next(RowID doc_id) override;

```

[↑ Back to docs](minimum_should_match_iterator_cppm_docs.md)

### `doc_id_`

```
    bool Next(RowID doc_id) override {
        for (; T::Next(doc_id); doc_id = this->doc_id_ + 1) {
            if (this->MatchCount() >= minimum_sho...
```

[↑ Back to docs](minimum_should_match_iterator_cppm_docs.md)

### `doc_iterator`

```

import :doc_iterator;
import :multi_doc_iterator;
```

[↑ Back to docs](minimum_should_match_iterator_cppm_docs.md)


## E

### `either`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](minimum_should_match_iterator_cppm_docs.md)

### `except`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](minimum_should_match_iterator_cppm_docs.md)

### `export`

```

export module infinity_core:minimum_should_match_iterator;

```

[↑ Back to docs](minimum_should_match_iterator_cppm_docs.md)

### `express`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](minimum_should_match_iterator_cppm_docs.md)


## F

### `false`

```
        }
        return false;
    }
```

[↑ Back to docs](minimum_should_match_iterator_cppm_docs.md)

### `file`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](minimum_should_match_iterator_cppm_docs.md)

### `final`

```

export class MinimumShouldMatchIterator final : public MultiDocIterator {
public:
```

[↑ Back to docs](minimum_should_match_iterator_cppm_docs.md)

### `float`

```

    void UpdateScoreThreshold(float threshold) override;

```

[↑ Back to docs](minimum_should_match_iterator_cppm_docs.md)

### `for`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](minimum_should_match_iterator_cppm_docs.md)


## G

### `GetType`

```

    DocIteratorType GetType() const override { return DocIteratorType::kMinimumShouldMatchIterator; }

```

[↑ Back to docs](minimum_should_match_iterator_cppm_docs.md)

### `governing`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](minimum_should_match_iterator_cppm_docs.md)


## H

### `HeadHeapTop`

```
private:
    RowID HeadHeapTop() const;
    void PushToHeadHeap(u32 idx);
```

[↑ Back to docs](minimum_should_match_iterator_cppm_docs.md)

### `head_heap_`

```
    std::vector<u32> lead_{};
    std::vector<u32> head_heap_{};
    std::vector<u32> tail_heap_{};
```

[↑ Back to docs](minimum_should_match_iterator_cppm_docs.md)

### `https`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](minimum_should_match_iterator_cppm_docs.md)


## I

### `Inc`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](minimum_should_match_iterator_cppm_docs.md)

### `InfiniFlow`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](minimum_should_match_iterator_cppm_docs.md)

### `idx`

```
    RowID HeadHeapTop() const;
    void PushToHeadHeap(u32 idx);
    u32 PopFromHeadHeap();
```

[↑ Back to docs](minimum_should_match_iterator_cppm_docs.md)

### `implied`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](minimum_should_match_iterator_cppm_docs.md)

### `import`

```

import :doc_iterator;
import :multi_doc_iterator;
```

[↑ Back to docs](minimum_should_match_iterator_cppm_docs.md)

### `infinity`

```

export module infinity_core:minimum_should_match_iterator;

```

[↑ Back to docs](minimum_should_match_iterator_cppm_docs.md)

### `infinity_core`

```

export module infinity_core:minimum_should_match_iterator;

```

[↑ Back to docs](minimum_should_match_iterator_cppm_docs.md)

### `internal_types`

```

import internal_types;

```

[↑ Back to docs](minimum_should_match_iterator_cppm_docs.md)

### `iterators`

```
public:
    MinimumShouldMatchIterator(std::vector<std::unique_ptr<DocIterator>> &&iterators, u32 minimum_should_match);

```

[↑ Back to docs](minimum_should_match_iterator_cppm_docs.md)


## K

### `KIND`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](minimum_should_match_iterator_cppm_docs.md)


## L

### `LICENSE`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](minimum_should_match_iterator_cppm_docs.md)

### `License`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](minimum_should_match_iterator_cppm_docs.md)

### `Licensed`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](minimum_should_match_iterator_cppm_docs.md)

### `language`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](minimum_should_match_iterator_cppm_docs.md)

### `law`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](minimum_should_match_iterator_cppm_docs.md)

### `lead_`

```
    const u32 minimum_should_match_ = 0;
    std::vector<u32> lead_{};
    std::vector<u32> head_heap_{};
```

[↑ Back to docs](minimum_should_match_iterator_cppm_docs.md)

### `licenses`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](minimum_should_match_iterator_cppm_docs.md)

### `limitations`

```
// See the License for the specific language governing permissions and
// limitations under the License.

```

[↑ Back to docs](minimum_should_match_iterator_cppm_docs.md)


## M

### `MatchCount`

```

    u32 MatchCount() const override;

```

[↑ Back to docs](minimum_should_match_iterator_cppm_docs.md)

### `MinimumShouldMatchIterator`

```

export class MinimumShouldMatchIterator final : public MultiDocIterator {
public:
```

[↑ Back to docs](minimum_should_match_iterator_cppm_docs.md)

### `MinimumShouldMatchWrapper`

```
export template <std::derived_from<MultiDocIterator> T>
class MinimumShouldMatchWrapper final : public T {
    u32 minimum_should_match_ = 0;
```

[↑ Back to docs](minimum_should_match_iterator_cppm_docs.md)

### `MultiDocIterator`

```

export class MinimumShouldMatchIterator final : public MultiDocIterator {
public:
```

[↑ Back to docs](minimum_should_match_iterator_cppm_docs.md)

### `may`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](minimum_should_match_iterator_cppm_docs.md)

### `minimum_should_match`

```

export module infinity_core:minimum_should_match_iterator;

```

[↑ Back to docs](minimum_should_match_iterator_cppm_docs.md)

### `minimum_should_match_`

```

export module infinity_core:minimum_should_match_iterator;

```

[↑ Back to docs](minimum_should_match_iterator_cppm_docs.md)

### `minimum_should_match_iterator`

```

export module infinity_core:minimum_should_match_iterator;

```

[↑ Back to docs](minimum_should_match_iterator_cppm_docs.md)

### `module`

```

export module infinity_core:minimum_should_match_iterator;

```

[↑ Back to docs](minimum_should_match_iterator_cppm_docs.md)

### `move`

```
    MinimumShouldMatchWrapper(std::vector<std::unique_ptr<DocIterator>> &&iterators, const u32 minimum_should_match)
        : T(std::move(iterators))...
```

[↑ Back to docs](minimum_should_match_iterator_cppm_docs.md)

### `multi_doc_iterator`

```
import :doc_iterator;
import :multi_doc_iterator;

```

[↑ Back to docs](minimum_should_match_iterator_cppm_docs.md)


## N

### `Name`

```

    std::string Name() const override { return "MinimumShouldMatchIterator"; }

```

[↑ Back to docs](minimum_should_match_iterator_cppm_docs.md)

### `Next`

```

    bool Next(RowID doc_id) override;

```

[↑ Back to docs](minimum_should_match_iterator_cppm_docs.md)

### `namespace`

```

namespace infinity {

```

[↑ Back to docs](minimum_should_match_iterator_cppm_docs.md)

### `not`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](minimum_should_match_iterator_cppm_docs.md)


## O

### `obtain`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](minimum_should_match_iterator_cppm_docs.md)

### `org`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](minimum_should_match_iterator_cppm_docs.md)

### `override`

```

    ~MinimumShouldMatchIterator() override;

```

[↑ Back to docs](minimum_should_match_iterator_cppm_docs.md)


## P

### `PopFromHeadHeap`

```
    void PushToHeadHeap(u32 idx);
    u32 PopFromHeadHeap();
    std::pair<bool, u32> PushToTailHeap(u32 idx);
```

[↑ Back to docs](minimum_should_match_iterator_cppm_docs.md)

### `PopFromTailHeap`

```
    std::pair<bool, u32> PushToTailHeap(u32 idx);
    u32 PopFromTailHeap();

```

[↑ Back to docs](minimum_should_match_iterator_cppm_docs.md)

### `PushToHeadHeap`

```
    RowID HeadHeapTop() const;
    void PushToHeadHeap(u32 idx);
    u32 PopFromHeadHeap();
```

[↑ Back to docs](minimum_should_match_iterator_cppm_docs.md)

### `PushToTailHeap`

```
    u32 PopFromHeadHeap();
    std::pair<bool, u32> PushToTailHeap(u32 idx);
    u32 PopFromTailHeap();
```

[↑ Back to docs](minimum_should_match_iterator_cppm_docs.md)

### `pair`

```
    u32 PopFromHeadHeap();
    std::pair<bool, u32> PushToTailHeap(u32 idx);
    u32 PopFromTailHeap();
```

[↑ Back to docs](minimum_should_match_iterator_cppm_docs.md)

### `permissions`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](minimum_should_match_iterator_cppm_docs.md)

### `private`

```

private:
    RowID HeadHeapTop() const;
```

[↑ Back to docs](minimum_should_match_iterator_cppm_docs.md)

### `public`

```

export class MinimumShouldMatchIterator final : public MultiDocIterator {
public:
```

[↑ Back to docs](minimum_should_match_iterator_cppm_docs.md)


## R

### `RowID`

```

    bool Next(RowID doc_id) override;

```

[↑ Back to docs](minimum_should_match_iterator_cppm_docs.md)

### `required`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](minimum_should_match_iterator_cppm_docs.md)

### `reserved`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](minimum_should_match_iterator_cppm_docs.md)

### `return`

```

    DocIteratorType GetType() const override { return DocIteratorType::kMinimumShouldMatchIterator; }

```

[↑ Back to docs](minimum_should_match_iterator_cppm_docs.md)

### `rights`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](minimum_should_match_iterator_cppm_docs.md)


## S

### `Score`

```

    void UpdateScoreThreshold(float threshold) override;

```

[↑ Back to docs](minimum_should_match_iterator_cppm_docs.md)

### `See`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](minimum_should_match_iterator_cppm_docs.md)

### `score`

```

    // score cache
    RowID score_cache_docid_ = {};
```

[↑ Back to docs](minimum_should_match_iterator_cppm_docs.md)

### `score_cache_`

```
    // score cache
    RowID score_cache_docid_ = {};
    float score_cache_ = {};
```

[↑ Back to docs](minimum_should_match_iterator_cppm_docs.md)

### `score_cache_docid_`

```
    // score cache
    RowID score_cache_docid_ = {};
    float score_cache_ = {};
```

[↑ Back to docs](minimum_should_match_iterator_cppm_docs.md)

### `software`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](minimum_should_match_iterator_cppm_docs.md)

### `specific`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](minimum_should_match_iterator_cppm_docs.md)

### `std`

```
public:
    MinimumShouldMatchIterator(std::vector<std::unique_ptr<DocIterator>> &&iterators, u32 minimum_should_match);

```

[↑ Back to docs](minimum_should_match_iterator_cppm_docs.md)

### `string`

```

    std::string Name() const override { return "MinimumShouldMatchIterator"; }

```

[↑ Back to docs](minimum_should_match_iterator_cppm_docs.md)


## T

### `tail_heap_`

```
    std::vector<u32> head_heap_{};
    std::vector<u32> tail_heap_{};
    u32 tail_size_ = 0;
```

[↑ Back to docs](minimum_should_match_iterator_cppm_docs.md)

### `tail_size_`

```
    std::vector<u32> tail_heap_{};
    u32 tail_size_ = 0;

```

[↑ Back to docs](minimum_should_match_iterator_cppm_docs.md)

### `template`

```

export template <std::derived_from<MultiDocIterator> T>
class MinimumShouldMatchWrapper final : public T {
```

[↑ Back to docs](minimum_should_match_iterator_cppm_docs.md)

### `the`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](minimum_should_match_iterator_cppm_docs.md)

### `this`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](minimum_should_match_iterator_cppm_docs.md)

### `threshold`

```

    void UpdateScoreThreshold(float threshold) override;

```

[↑ Back to docs](minimum_should_match_iterator_cppm_docs.md)

### `true`

```
            if (this->MatchCount() >= minimum_should_match_) {
                return true;
            }
```

[↑ Back to docs](minimum_should_match_iterator_cppm_docs.md)


## U

### `Unless`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](minimum_should_match_iterator_cppm_docs.md)

### `UpdateScoreThreshold`

```

    void UpdateScoreThreshold(float threshold) override;

```

[↑ Back to docs](minimum_should_match_iterator_cppm_docs.md)

### `u32`

```
public:
    MinimumShouldMatchIterator(std::vector<std::unique_ptr<DocIterator>> &&iterators, u32 minimum_should_match);

```

[↑ Back to docs](minimum_should_match_iterator_cppm_docs.md)

### `under`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](minimum_should_match_iterator_cppm_docs.md)

### `unique_ptr`

```
public:
    MinimumShouldMatchIterator(std::vector<std::unique_ptr<DocIterator>> &&iterators, u32 minimum_should_match);

```

[↑ Back to docs](minimum_should_match_iterator_cppm_docs.md)

### `use`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](minimum_should_match_iterator_cppm_docs.md)


## V

### `Version`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](minimum_should_match_iterator_cppm_docs.md)

### `vector`

```
public:
    MinimumShouldMatchIterator(std::vector<std::unique_ptr<DocIterator>> &&iterators, u32 minimum_should_match);

```

[↑ Back to docs](minimum_should_match_iterator_cppm_docs.md)

### `void`

```

    void UpdateScoreThreshold(float threshold) override;

```

[↑ Back to docs](minimum_should_match_iterator_cppm_docs.md)


## W

### `WARRANTIES`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](minimum_should_match_iterator_cppm_docs.md)

### `WITHOUT`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](minimum_should_match_iterator_cppm_docs.md)

### `with`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](minimum_should_match_iterator_cppm_docs.md)

### `writing`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](minimum_should_match_iterator_cppm_docs.md)

### `www`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](minimum_should_match_iterator_cppm_docs.md)


## Y

### `You`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](minimum_should_match_iterator_cppm_docs.md)

### `you`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](minimum_should_match_iterator_cppm_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
