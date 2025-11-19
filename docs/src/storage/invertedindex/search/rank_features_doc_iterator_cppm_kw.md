# Keywords Index: rank_features_doc_iterator.cppm

**Source:** `src/storage/invertedindex/search/rank_features_doc_iterator.cppm`
**Total Keywords:** 107

---


## A

### `ANY`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](rank_features_doc_iterator_cppm_docs.md)

### `All`

```
// Copyright(C) 2025 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](rank_features_doc_iterator_cppm_docs.md)

### `Apache`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](rank_features_doc_iterator_cppm_docs.md)

### `agreed`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](rank_features_doc_iterator_cppm_docs.md)

### `aligned_buffer_`

```
    u32 memset_bytes_ = 0;
    void *aligned_buffer_ = nullptr;
    u32 *match_cnt_ptr_ = nullptr;
```

[↑ Back to docs](rank_features_doc_iterator_cppm_docs.md)

### `and`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](rank_features_doc_iterator_cppm_docs.md)

### `apache`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](rank_features_doc_iterator_cppm_docs.md)

### `applicable`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](rank_features_doc_iterator_cppm_docs.md)


## B

### `BASIS`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](rank_features_doc_iterator_cppm_docs.md)

### `bool`

```

    bool Next(RowID doc_id) override;

```

[↑ Back to docs](rank_features_doc_iterator_cppm_docs.md)

### `buffer_start_doc_id`

```

    void DecodeFrom(RowID buffer_start_doc_id);

```

[↑ Back to docs](rank_features_doc_iterator_cppm_docs.md)

### `buffer_start_doc_id_`

```
private:
    RowID buffer_start_doc_id_ = INVALID_ROWID;
    u32 memset_bytes_ = 0;
```

[↑ Back to docs](rank_features_doc_iterator_cppm_docs.md)


## C

### `CONDITIONS`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](rank_features_doc_iterator_cppm_docs.md)

### `Copyright`

```
// Copyright(C) 2025 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](rank_features_doc_iterator_cppm_docs.md)

### `class`

```

export class RankFeaturesDocIterator : public MultiDocIterator {
public:
```

[↑ Back to docs](rank_features_doc_iterator_cppm_docs.md)

### `compliance`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](rank_features_doc_iterator_cppm_docs.md)

### `const`

```

    DocIteratorType GetType() const override { return DocIteratorType::kRankFeaturesDocIterator; }

```

[↑ Back to docs](rank_features_doc_iterator_cppm_docs.md)

### `copy`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](rank_features_doc_iterator_cppm_docs.md)


## D

### `DecodeFrom`

```

    void DecodeFrom(RowID buffer_start_doc_id);

```

[↑ Back to docs](rank_features_doc_iterator_cppm_docs.md)

### `DocIterator`

```

export class RankFeaturesDocIterator : public MultiDocIterator {
public:
```

[↑ Back to docs](rank_features_doc_iterator_cppm_docs.md)

### `DocIteratorType`

```

    DocIteratorType GetType() const override { return DocIteratorType::kRankFeaturesDocIterator; }

```

[↑ Back to docs](rank_features_doc_iterator_cppm_docs.md)

### `distributed`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](rank_features_doc_iterator_cppm_docs.md)

### `doc_id`

```

    bool Next(RowID doc_id) override;

```

[↑ Back to docs](rank_features_doc_iterator_cppm_docs.md)

### `doc_iterator`

```

export module infinity_core:rank_features_doc_iterator;

```

[↑ Back to docs](rank_features_doc_iterator_cppm_docs.md)


## E

### `either`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](rank_features_doc_iterator_cppm_docs.md)

### `except`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](rank_features_doc_iterator_cppm_docs.md)

### `explicit`

```
public:
    explicit RankFeaturesDocIterator(std::vector<std::unique_ptr<DocIterator>> &&iterators);

```

[↑ Back to docs](rank_features_doc_iterator_cppm_docs.md)

### `export`

```

export module infinity_core:rank_features_doc_iterator;

```

[↑ Back to docs](rank_features_doc_iterator_cppm_docs.md)

### `express`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](rank_features_doc_iterator_cppm_docs.md)


## F

### `f32`

```
    u16 *payload_ptr_ = nullptr;
    f32 *score_sum_ptr_ = nullptr;
};
```

[↑ Back to docs](rank_features_doc_iterator_cppm_docs.md)

### `file`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](rank_features_doc_iterator_cppm_docs.md)

### `float`

```

    void UpdateScoreThreshold(float threshold) override {}

```

[↑ Back to docs](rank_features_doc_iterator_cppm_docs.md)

### `for`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](rank_features_doc_iterator_cppm_docs.md)


## G

### `GetType`

```

    DocIteratorType GetType() const override { return DocIteratorType::kRankFeaturesDocIterator; }

```

[↑ Back to docs](rank_features_doc_iterator_cppm_docs.md)

### `governing`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](rank_features_doc_iterator_cppm_docs.md)


## H

### `https`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](rank_features_doc_iterator_cppm_docs.md)


## I

### `INVALID_ROWID`

```
private:
    RowID buffer_start_doc_id_ = INVALID_ROWID;
    u32 memset_bytes_ = 0;
```

[↑ Back to docs](rank_features_doc_iterator_cppm_docs.md)

### `Inc`

```
// Copyright(C) 2025 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](rank_features_doc_iterator_cppm_docs.md)

### `InfiniFlow`

```
// Copyright(C) 2025 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](rank_features_doc_iterator_cppm_docs.md)

### `implied`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](rank_features_doc_iterator_cppm_docs.md)

### `import`

```

import :index_defines;
import :doc_iterator;
```

[↑ Back to docs](rank_features_doc_iterator_cppm_docs.md)

### `index_defines`

```

import :index_defines;
import :doc_iterator;
```

[↑ Back to docs](rank_features_doc_iterator_cppm_docs.md)

### `infinity`

```

export module infinity_core:rank_features_doc_iterator;

```

[↑ Back to docs](rank_features_doc_iterator_cppm_docs.md)

### `infinity_core`

```

export module infinity_core:rank_features_doc_iterator;

```

[↑ Back to docs](rank_features_doc_iterator_cppm_docs.md)

### `internal_types`

```

import internal_types;

```

[↑ Back to docs](rank_features_doc_iterator_cppm_docs.md)

### `iterators`

```
public:
    explicit RankFeaturesDocIterator(std::vector<std::unique_ptr<DocIterator>> &&iterators);

```

[↑ Back to docs](rank_features_doc_iterator_cppm_docs.md)


## K

### `KIND`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](rank_features_doc_iterator_cppm_docs.md)


## L

### `LICENSE`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](rank_features_doc_iterator_cppm_docs.md)

### `License`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](rank_features_doc_iterator_cppm_docs.md)

### `Licensed`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](rank_features_doc_iterator_cppm_docs.md)

### `language`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](rank_features_doc_iterator_cppm_docs.md)

### `law`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](rank_features_doc_iterator_cppm_docs.md)

### `licenses`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](rank_features_doc_iterator_cppm_docs.md)

### `limitations`

```
// See the License for the specific language governing permissions and
// limitations under the License.

```

[↑ Back to docs](rank_features_doc_iterator_cppm_docs.md)


## M

### `MatchCount`

```

    u32 MatchCount() const override;

```

[↑ Back to docs](rank_features_doc_iterator_cppm_docs.md)

### `MultiDocIterator`

```

export class RankFeaturesDocIterator : public MultiDocIterator {
public:
```

[↑ Back to docs](rank_features_doc_iterator_cppm_docs.md)

### `match_cnt_ptr_`

```
    void *aligned_buffer_ = nullptr;
    u32 *match_cnt_ptr_ = nullptr;
    u16 *payload_ptr_ = nullptr;
```

[↑ Back to docs](rank_features_doc_iterator_cppm_docs.md)

### `may`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](rank_features_doc_iterator_cppm_docs.md)

### `memset_bytes_`

```
    RowID buffer_start_doc_id_ = INVALID_ROWID;
    u32 memset_bytes_ = 0;
    void *aligned_buffer_ = nullptr;
```

[↑ Back to docs](rank_features_doc_iterator_cppm_docs.md)

### `module`

```

export module infinity_core:rank_features_doc_iterator;

```

[↑ Back to docs](rank_features_doc_iterator_cppm_docs.md)

### `multi_doc_iterator`

```
import :doc_iterator;
import :multi_doc_iterator;

```

[↑ Back to docs](rank_features_doc_iterator_cppm_docs.md)


## N

### `Name`

```

    std::string Name() const override { return "RankFeaturesDocIterator"; }

```

[↑ Back to docs](rank_features_doc_iterator_cppm_docs.md)

### `Next`

```

    bool Next(RowID doc_id) override;

```

[↑ Back to docs](rank_features_doc_iterator_cppm_docs.md)

### `namespace`

```

namespace infinity {

```

[↑ Back to docs](rank_features_doc_iterator_cppm_docs.md)

### `not`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](rank_features_doc_iterator_cppm_docs.md)

### `nullptr`

```
    u32 memset_bytes_ = 0;
    void *aligned_buffer_ = nullptr;
    u32 *match_cnt_ptr_ = nullptr;
```

[↑ Back to docs](rank_features_doc_iterator_cppm_docs.md)


## O

### `obtain`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](rank_features_doc_iterator_cppm_docs.md)

### `org`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](rank_features_doc_iterator_cppm_docs.md)

### `override`

```

    ~RankFeaturesDocIterator() override;

```

[↑ Back to docs](rank_features_doc_iterator_cppm_docs.md)


## P

### `payload_ptr_`

```
    u32 *match_cnt_ptr_ = nullptr;
    u16 *payload_ptr_ = nullptr;
    f32 *score_sum_ptr_ = nullptr;
```

[↑ Back to docs](rank_features_doc_iterator_cppm_docs.md)

### `permissions`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](rank_features_doc_iterator_cppm_docs.md)

### `private`

```

private:
    RowID buffer_start_doc_id_ = INVALID_ROWID;
```

[↑ Back to docs](rank_features_doc_iterator_cppm_docs.md)

### `public`

```

export class RankFeaturesDocIterator : public MultiDocIterator {
public:
```

[↑ Back to docs](rank_features_doc_iterator_cppm_docs.md)


## R

### `RankFeaturesDocIterator`

```

export class RankFeaturesDocIterator : public MultiDocIterator {
public:
```

[↑ Back to docs](rank_features_doc_iterator_cppm_docs.md)

### `RowID`

```

    bool Next(RowID doc_id) override;

```

[↑ Back to docs](rank_features_doc_iterator_cppm_docs.md)

### `rank_features_doc_iterator`

```

export module infinity_core:rank_features_doc_iterator;

```

[↑ Back to docs](rank_features_doc_iterator_cppm_docs.md)

### `required`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](rank_features_doc_iterator_cppm_docs.md)

### `reserved`

```
// Copyright(C) 2025 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](rank_features_doc_iterator_cppm_docs.md)

### `return`

```

    DocIteratorType GetType() const override { return DocIteratorType::kRankFeaturesDocIterator; }

```

[↑ Back to docs](rank_features_doc_iterator_cppm_docs.md)

### `rights`

```
// Copyright(C) 2025 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](rank_features_doc_iterator_cppm_docs.md)


## S

### `Score`

```

    void UpdateScoreThreshold(float threshold) override {}

```

[↑ Back to docs](rank_features_doc_iterator_cppm_docs.md)

### `See`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](rank_features_doc_iterator_cppm_docs.md)

### `score_sum_ptr_`

```
    u16 *payload_ptr_ = nullptr;
    f32 *score_sum_ptr_ = nullptr;
};
```

[↑ Back to docs](rank_features_doc_iterator_cppm_docs.md)

### `software`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](rank_features_doc_iterator_cppm_docs.md)

### `specific`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](rank_features_doc_iterator_cppm_docs.md)

### `std`

```
public:
    explicit RankFeaturesDocIterator(std::vector<std::unique_ptr<DocIterator>> &&iterators);

```

[↑ Back to docs](rank_features_doc_iterator_cppm_docs.md)

### `string`

```

    std::string Name() const override { return "RankFeaturesDocIterator"; }

```

[↑ Back to docs](rank_features_doc_iterator_cppm_docs.md)


## T

### `the`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](rank_features_doc_iterator_cppm_docs.md)

### `this`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](rank_features_doc_iterator_cppm_docs.md)

### `threshold`

```

    void UpdateScoreThreshold(float threshold) override {}

```

[↑ Back to docs](rank_features_doc_iterator_cppm_docs.md)


## U

### `Unless`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](rank_features_doc_iterator_cppm_docs.md)

### `UpdateScoreThreshold`

```

    void UpdateScoreThreshold(float threshold) override {}

```

[↑ Back to docs](rank_features_doc_iterator_cppm_docs.md)

### `u16`

```
    u32 *match_cnt_ptr_ = nullptr;
    u16 *payload_ptr_ = nullptr;
    f32 *score_sum_ptr_ = nullptr;
```

[↑ Back to docs](rank_features_doc_iterator_cppm_docs.md)

### `u32`

```

    u32 MatchCount() const override;

```

[↑ Back to docs](rank_features_doc_iterator_cppm_docs.md)

### `under`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](rank_features_doc_iterator_cppm_docs.md)

### `unique_ptr`

```
public:
    explicit RankFeaturesDocIterator(std::vector<std::unique_ptr<DocIterator>> &&iterators);

```

[↑ Back to docs](rank_features_doc_iterator_cppm_docs.md)

### `use`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](rank_features_doc_iterator_cppm_docs.md)


## V

### `Version`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](rank_features_doc_iterator_cppm_docs.md)

### `vector`

```
public:
    explicit RankFeaturesDocIterator(std::vector<std::unique_ptr<DocIterator>> &&iterators);

```

[↑ Back to docs](rank_features_doc_iterator_cppm_docs.md)

### `void`

```

    void UpdateScoreThreshold(float threshold) override {}

```

[↑ Back to docs](rank_features_doc_iterator_cppm_docs.md)


## W

### `WARRANTIES`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](rank_features_doc_iterator_cppm_docs.md)

### `WITHOUT`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](rank_features_doc_iterator_cppm_docs.md)

### `with`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](rank_features_doc_iterator_cppm_docs.md)

### `writing`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](rank_features_doc_iterator_cppm_docs.md)

### `www`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](rank_features_doc_iterator_cppm_docs.md)


## Y

### `You`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](rank_features_doc_iterator_cppm_docs.md)

### `you`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](rank_features_doc_iterator_cppm_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
