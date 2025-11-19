# Keywords Index: score_result_heap.cppm

**Source:** `src/storage/invertedindex/search/score_result_heap.cppm`
**Total Keywords:** 117

---


## A

### `ANY`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](score_result_heap_cppm_docs.md)

### `AddResult`

```
    // return true if the threshold is updated
    bool AddResult(ScoreType d, ID i) {
        if (size_ < top_k_) {
```

[↑ Back to docs](score_result_heap_cppm_docs.md)

### `All`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](score_result_heap_cppm_docs.md)

### `Apache`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](score_result_heap_cppm_docs.md)

### `agreed`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](score_result_heap_cppm_docs.md)

### `and`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](score_result_heap_cppm_docs.md)

### `apache`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](score_result_heap_cppm_docs.md)

### `applicable`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](score_result_heap_cppm_docs.md)

### `auto`

```
        }
        auto tmp_d = score_[index];
        auto tmp_i = id_[index];
```

[↑ Back to docs](score_result_heap_cppm_docs.md)


## B

### `BASIS`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](score_result_heap_cppm_docs.md)

### `bool`

```
struct HeapCompare {
    static bool Less(ScoreType a, ScoreType b, ID i, ID j) { return (a < b) or ((a == b) and (i > j)); }
    static constexpr Sco...
```

[↑ Back to docs](score_result_heap_cppm_docs.md)

### `break`

```
            if (!Compare::Less(score_[sub], tmp_d, id_[sub], tmp_i)) {
                break;
            }
```

[↑ Back to docs](score_result_heap_cppm_docs.md)


## C

### `CONDITIONS`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](score_result_heap_cppm_docs.md)

### `Compare`

```
template <typename ScoreType, typename ID>
struct HeapCompare {
    static bool Less(ScoreType a, ScoreType b, ID i, ID j) { return (a < b) or ((a == ...
```

[↑ Back to docs](score_result_heap_cppm_docs.md)

### `Copyright`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](score_result_heap_cppm_docs.md)

### `class`

```

export class FullTextScoreResultHeap {
    using ScoreType = float;
```

[↑ Back to docs](score_result_heap_cppm_docs.md)

### `compliance`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](score_result_heap_cppm_docs.md)

### `const`

```
    static bool Less(ScoreType a, ScoreType b, ID i, ID j) { return (a < b) or ((a == b) and (i > j)); }
    static constexpr ScoreType MinValue() { r...
```

[↑ Back to docs](score_result_heap_cppm_docs.md)

### `constexpr`

```
    static bool Less(ScoreType a, ScoreType b, ID i, ID j) { return (a < b) or ((a == b) and (i > j)); }
    static constexpr ScoreType MinValue() { r...
```

[↑ Back to docs](score_result_heap_cppm_docs.md)

### `copy`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](score_result_heap_cppm_docs.md)


## D

### `distributed`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](score_result_heap_cppm_docs.md)


## E

### `either`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](score_result_heap_cppm_docs.md)

### `else`

```
            }
        } else if (Compare::Less(score_[1], d, id_[1], i)) {
            score_[1] = d;
```

[↑ Back to docs](score_result_heap_cppm_docs.md)

### `except`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](score_result_heap_cppm_docs.md)

### `export`

```

export module infinity_core:fulltext_score_result_heap;

```

[↑ Back to docs](score_result_heap_cppm_docs.md)

### `express`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](score_result_heap_cppm_docs.md)


## F

### `FullTextScoreResultHeap`

```

export class FullTextScoreResultHeap {
    using ScoreType = float;
```

[↑ Back to docs](score_result_heap_cppm_docs.md)

### `false`

```
        }
        return false;
    }
```

[↑ Back to docs](score_result_heap_cppm_docs.md)

### `file`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](score_result_heap_cppm_docs.md)

### `fill_n`

```
        if (size < top_k_) {
            std::fill_n(score_ + size + 1, top_k_ - size, Compare::MinValue());
            for (u32 index = size / 2; in...
```

[↑ Back to docs](score_result_heap_cppm_docs.md)

### `float`

```
export class FullTextScoreResultHeap {
    using ScoreType = float;
    using ID = RowID;
```

[↑ Back to docs](score_result_heap_cppm_docs.md)

### `for`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](score_result_heap_cppm_docs.md)

### `fulltext_score_result_heap`

```

export module infinity_core:fulltext_score_result_heap;

```

[↑ Back to docs](score_result_heap_cppm_docs.md)


## G

### `GetResultSize`

```

    [[nodiscard]] u32 GetResultSize() const { return size_; }

```

[↑ Back to docs](score_result_heap_cppm_docs.md)

### `GetScoreThreshold`

```

    [[nodiscard]] ScoreType GetScoreThreshold() const { return size_ < top_k_ ? 0 : score_[1]; }

```

[↑ Back to docs](score_result_heap_cppm_docs.md)

### `governing`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](score_result_heap_cppm_docs.md)


## H

### `HeapCompare`

```
template <typename ScoreType, typename ID>
struct HeapCompare {
    static bool Less(ScoreType a, ScoreType b, ID i, ID j) { return (a < b) or ((a == ...
```

[↑ Back to docs](score_result_heap_cppm_docs.md)

### `HeapifyDown`

```

    inline void HeapifyDown(const u32 size, u32 index) {
        if (index == 0 || (index << 1) > size) {
```

[↑ Back to docs](score_result_heap_cppm_docs.md)

### `https`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](score_result_heap_cppm_docs.md)


## I

### `Inc`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](score_result_heap_cppm_docs.md)

### `InfiniFlow`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](score_result_heap_cppm_docs.md)

### `id_`

```
    ScoreType *score_ = nullptr;
    ID *id_ = nullptr;
    const u32 top_k_ = 0;
```

[↑ Back to docs](score_result_heap_cppm_docs.md)

### `implied`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](score_result_heap_cppm_docs.md)

### `import`

```

import :infinity_type;

```

[↑ Back to docs](score_result_heap_cppm_docs.md)

### `index`

```

    inline void HeapifyDown(const u32 size, u32 index) {
        if (index == 0 || (index << 1) > size) {
```

[↑ Back to docs](score_result_heap_cppm_docs.md)

### `infinity`

```

export module infinity_core:fulltext_score_result_heap;

```

[↑ Back to docs](score_result_heap_cppm_docs.md)

### `infinity_core`

```

export module infinity_core:fulltext_score_result_heap;

```

[↑ Back to docs](score_result_heap_cppm_docs.md)

### `infinity_type`

```

import :infinity_type;

```

[↑ Back to docs](score_result_heap_cppm_docs.md)

### `inline`

```

    inline void HeapifyDown(const u32 size, u32 index) {
        if (index == 0 || (index << 1) > size) {
```

[↑ Back to docs](score_result_heap_cppm_docs.md)

### `internal_types`

```

import internal_types;

```

[↑ Back to docs](score_result_heap_cppm_docs.md)


## K

### `KIND`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](score_result_heap_cppm_docs.md)


## L

### `LICENSE`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](score_result_heap_cppm_docs.md)

### `Less`

```
struct HeapCompare {
    static bool Less(ScoreType a, ScoreType b, ID i, ID j) { return (a < b) or ((a == b) and (i > j)); }
    static constexpr Sco...
```

[↑ Back to docs](score_result_heap_cppm_docs.md)

### `License`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](score_result_heap_cppm_docs.md)

### `Licensed`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](score_result_heap_cppm_docs.md)

### `language`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](score_result_heap_cppm_docs.md)

### `law`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](score_result_heap_cppm_docs.md)

### `licenses`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](score_result_heap_cppm_docs.md)

### `limitations`

```
// See the License for the specific language governing permissions and
// limitations under the License.

```

[↑ Back to docs](score_result_heap_cppm_docs.md)

### `lowest`

```
    static bool Less(ScoreType a, ScoreType b, ID i, ID j) { return (a < b) or ((a == b) and (i > j)); }
    static constexpr ScoreType MinValue() { r...
```

[↑ Back to docs](score_result_heap_cppm_docs.md)


## M

### `MinValue`

```
    static bool Less(ScoreType a, ScoreType b, ID i, ID j) { return (a < b) or ((a == b) and (i > j)); }
    static constexpr ScoreType MinValue() { r...
```

[↑ Back to docs](score_result_heap_cppm_docs.md)

### `may`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](score_result_heap_cppm_docs.md)

### `module`

```

export module infinity_core:fulltext_score_result_heap;

```

[↑ Back to docs](score_result_heap_cppm_docs.md)


## N

### `namespace`

```

namespace infinity {

```

[↑ Back to docs](score_result_heap_cppm_docs.md)

### `nodiscard`

```

    [[nodiscard]] u32 GetResultSize() const { return size_; }

```

[↑ Back to docs](score_result_heap_cppm_docs.md)

### `not`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](score_result_heap_cppm_docs.md)

### `nullptr`

```
    using Compare = HeapCompare<ScoreType, ID>;
    ScoreType *score_ = nullptr;
    ID *id_ = nullptr;
```

[↑ Back to docs](score_result_heap_cppm_docs.md)

### `numeric_limits`

```
    static bool Less(ScoreType a, ScoreType b, ID i, ID j) { return (a < b) or ((a == b) and (i > j)); }
    static constexpr ScoreType MinValue() { r...
```

[↑ Back to docs](score_result_heap_cppm_docs.md)


## O

### `obtain`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](score_result_heap_cppm_docs.md)

### `org`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](score_result_heap_cppm_docs.md)


## P

### `permissions`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](score_result_heap_cppm_docs.md)

### `public`

```

public:
    FullTextScoreResultHeap(u32 top_k, ScoreType *score, ID *id) : score_(score), id_(id), top_k_(top_k) {
```

[↑ Back to docs](score_result_heap_cppm_docs.md)


## R

### `RowID`

```
    using ScoreType = float;
    using ID = RowID;
    using Compare = HeapCompare<ScoreType, ID>;
```

[↑ Back to docs](score_result_heap_cppm_docs.md)

### `required`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](score_result_heap_cppm_docs.md)

### `reserved`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](score_result_heap_cppm_docs.md)

### `return`

```
struct HeapCompare {
    static bool Less(ScoreType a, ScoreType b, ID i, ID j) { return (a < b) or ((a == b) and (i > j)); }
    static constexpr Sco...
```

[↑ Back to docs](score_result_heap_cppm_docs.md)

### `rights`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](score_result_heap_cppm_docs.md)


## S

### `ScoreType`

```

template <typename ScoreType, typename ID>
struct HeapCompare {
```

[↑ Back to docs](score_result_heap_cppm_docs.md)

### `See`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](score_result_heap_cppm_docs.md)

### `Sort`

```

    void Sort() {
        u32 size = size_;
```

[↑ Back to docs](score_result_heap_cppm_docs.md)

### `score`

```

export module infinity_core:fulltext_score_result_heap;

```

[↑ Back to docs](score_result_heap_cppm_docs.md)

### `score_`

```

export module infinity_core:fulltext_score_result_heap;

```

[↑ Back to docs](score_result_heap_cppm_docs.md)

### `size`

```
    const u32 top_k_ = 0;
    u32 size_ = 0;

```

[↑ Back to docs](score_result_heap_cppm_docs.md)

### `size_`

```
    const u32 top_k_ = 0;
    u32 size_ = 0;

```

[↑ Back to docs](score_result_heap_cppm_docs.md)

### `software`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](score_result_heap_cppm_docs.md)

### `specific`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](score_result_heap_cppm_docs.md)

### `static`

```
struct HeapCompare {
    static bool Less(ScoreType a, ScoreType b, ID i, ID j) { return (a < b) or ((a == b) and (i > j)); }
    static constexpr Sco...
```

[↑ Back to docs](score_result_heap_cppm_docs.md)

### `std`

```
    static bool Less(ScoreType a, ScoreType b, ID i, ID j) { return (a < b) or ((a == b) and (i > j)); }
    static constexpr ScoreType MinValue() { r...
```

[↑ Back to docs](score_result_heap_cppm_docs.md)

### `struct`

```
template <typename ScoreType, typename ID>
struct HeapCompare {
    static bool Less(ScoreType a, ScoreType b, ID i, ID j) { return (a < b) or ((a == ...
```

[↑ Back to docs](score_result_heap_cppm_docs.md)

### `sub`

```
        auto tmp_i = id_[index];
        for (u32 sub; (sub = (index << 1)) <= size; index = sub) {
            if (sub + 1 <= size and Compare::Less(...
```

[↑ Back to docs](score_result_heap_cppm_docs.md)

### `swap`

```
        while (size > 1) {
            std::swap(score_[size], score_[1]);
            std::swap(id_[size], id_[1]);
```

[↑ Back to docs](score_result_heap_cppm_docs.md)


## T

### `template`

```

template <typename ScoreType, typename ID>
struct HeapCompare {
```

[↑ Back to docs](score_result_heap_cppm_docs.md)

### `the`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](score_result_heap_cppm_docs.md)

### `this`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](score_result_heap_cppm_docs.md)

### `threshold`

```

    // return true if the threshold is updated
    bool AddResult(ScoreType d, ID i) {
```

[↑ Back to docs](score_result_heap_cppm_docs.md)

### `tmp_d`

```
        }
        auto tmp_d = score_[index];
        auto tmp_i = id_[index];
```

[↑ Back to docs](score_result_heap_cppm_docs.md)

### `tmp_i`

```
        auto tmp_d = score_[index];
        auto tmp_i = id_[index];
        for (u32 sub; (sub = (index << 1)) <= size; index = sub) {
```

[↑ Back to docs](score_result_heap_cppm_docs.md)

### `top_k`

```
    ID *id_ = nullptr;
    const u32 top_k_ = 0;
    u32 size_ = 0;
```

[↑ Back to docs](score_result_heap_cppm_docs.md)

### `top_k_`

```
    ID *id_ = nullptr;
    const u32 top_k_ = 0;
    u32 size_ = 0;
```

[↑ Back to docs](score_result_heap_cppm_docs.md)

### `true`

```

    // return true if the threshold is updated
    bool AddResult(ScoreType d, ID i) {
```

[↑ Back to docs](score_result_heap_cppm_docs.md)

### `typename`

```

template <typename ScoreType, typename ID>
struct HeapCompare {
```

[↑ Back to docs](score_result_heap_cppm_docs.md)


## U

### `Unless`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](score_result_heap_cppm_docs.md)

### `u32`

```
    ID *id_ = nullptr;
    const u32 top_k_ = 0;
    u32 size_ = 0;
```

[↑ Back to docs](score_result_heap_cppm_docs.md)

### `under`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](score_result_heap_cppm_docs.md)

### `updated`

```

    // return true if the threshold is updated
    bool AddResult(ScoreType d, ID i) {
```

[↑ Back to docs](score_result_heap_cppm_docs.md)

### `use`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](score_result_heap_cppm_docs.md)

### `using`

```
export class FullTextScoreResultHeap {
    using ScoreType = float;
    using ID = RowID;
```

[↑ Back to docs](score_result_heap_cppm_docs.md)


## V

### `Version`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](score_result_heap_cppm_docs.md)

### `void`

```

    inline void HeapifyDown(const u32 size, u32 index) {
        if (index == 0 || (index << 1) > size) {
```

[↑ Back to docs](score_result_heap_cppm_docs.md)


## W

### `WARRANTIES`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](score_result_heap_cppm_docs.md)

### `WITHOUT`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](score_result_heap_cppm_docs.md)

### `while`

```
        }
        while (size > 1) {
            std::swap(score_[size], score_[1]);
```

[↑ Back to docs](score_result_heap_cppm_docs.md)

### `with`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](score_result_heap_cppm_docs.md)

### `writing`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](score_result_heap_cppm_docs.md)

### `www`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](score_result_heap_cppm_docs.md)


## Y

### `You`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](score_result_heap_cppm_docs.md)

### `you`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](score_result_heap_cppm_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
