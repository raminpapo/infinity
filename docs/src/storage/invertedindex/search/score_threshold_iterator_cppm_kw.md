# Keywords Index: score_threshold_iterator.cppm

**Source:** `src/storage/invertedindex/search/score_threshold_iterator.cppm`
**Total Keywords:** 100

---


## A

### `ANY`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](score_threshold_iterator_cppm_docs.md)

### `All`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](score_threshold_iterator_cppm_docs.md)

### `Apache`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](score_threshold_iterator_cppm_docs.md)

### `agreed`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](score_threshold_iterator_cppm_docs.md)

### `and`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](score_threshold_iterator_cppm_docs.md)

### `apache`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](score_threshold_iterator_cppm_docs.md)

### `applicable`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](score_threshold_iterator_cppm_docs.md)


## B

### `BASIS`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](score_threshold_iterator_cppm_docs.md)

### `bool`

```
    std::string Name() const override { return "ScoreThresholdIterator"; };
    bool Next(RowID doc_id) override;
    float Score() override { return ...
```

[↑ Back to docs](score_threshold_iterator_cppm_docs.md)


## C

### `CONDITIONS`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](score_threshold_iterator_cppm_docs.md)

### `Copyright`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](score_threshold_iterator_cppm_docs.md)

### `class`

```

export class ScoreThresholdIterator final : public DocIterator {
    std::unique_ptr<DocIterator> query_iterator_{};
```

[↑ Back to docs](score_threshold_iterator_cppm_docs.md)

### `compliance`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](score_threshold_iterator_cppm_docs.md)

### `const`

```
public:
    ScoreThresholdIterator(std::unique_ptr<DocIterator> &&iter, const f32 score_threshold)
        : query_iterator_(std::move(iter)), score_t...
```

[↑ Back to docs](score_threshold_iterator_cppm_docs.md)

### `copy`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](score_threshold_iterator_cppm_docs.md)


## D

### `DocIterator`

```

export class ScoreThresholdIterator final : public DocIterator {
    std::unique_ptr<DocIterator> query_iterator_{};
```

[↑ Back to docs](score_threshold_iterator_cppm_docs.md)

### `DocIteratorType`

```
    ~ScoreThresholdIterator() override = default;
    DocIteratorType GetType() const override { return DocIteratorType::kScoreThresholdIterator; }
  ...
```

[↑ Back to docs](score_threshold_iterator_cppm_docs.md)

### `default`

```
        : query_iterator_(std::move(iter)), score_threshold_(score_threshold) {}
    ~ScoreThresholdIterator() override = default;
    DocIteratorType...
```

[↑ Back to docs](score_threshold_iterator_cppm_docs.md)

### `distributed`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](score_threshold_iterator_cppm_docs.md)

### `doc_id`

```
    std::string Name() const override { return "ScoreThresholdIterator"; };
    bool Next(RowID doc_id) override;
    float Score() override { return ...
```

[↑ Back to docs](score_threshold_iterator_cppm_docs.md)

### `doc_iterator`

```

import :doc_iterator;

```

[↑ Back to docs](score_threshold_iterator_cppm_docs.md)


## E

### `either`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](score_threshold_iterator_cppm_docs.md)

### `except`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](score_threshold_iterator_cppm_docs.md)

### `export`

```

export module infinity_core:score_threshold_iterator;

```

[↑ Back to docs](score_threshold_iterator_cppm_docs.md)

### `express`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](score_threshold_iterator_cppm_docs.md)


## F

### `f32`

```
    std::unique_ptr<DocIterator> query_iterator_{};
    f32 score_threshold_ = {};

```

[↑ Back to docs](score_threshold_iterator_cppm_docs.md)

### `file`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](score_threshold_iterator_cppm_docs.md)

### `final`

```

export class ScoreThresholdIterator final : public DocIterator {
    std::unique_ptr<DocIterator> query_iterator_{};
```

[↑ Back to docs](score_threshold_iterator_cppm_docs.md)

### `float`

```
    bool Next(RowID doc_id) override;
    float Score() override { return query_iterator_->Score(); }
    void UpdateScoreThreshold(const float thresh...
```

[↑ Back to docs](score_threshold_iterator_cppm_docs.md)

### `for`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](score_threshold_iterator_cppm_docs.md)


## G

### `GetType`

```
    ~ScoreThresholdIterator() override = default;
    DocIteratorType GetType() const override { return DocIteratorType::kScoreThresholdIterator; }
  ...
```

[↑ Back to docs](score_threshold_iterator_cppm_docs.md)

### `governing`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](score_threshold_iterator_cppm_docs.md)


## H

### `https`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](score_threshold_iterator_cppm_docs.md)


## I

### `Inc`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](score_threshold_iterator_cppm_docs.md)

### `InfiniFlow`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](score_threshold_iterator_cppm_docs.md)

### `implied`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](score_threshold_iterator_cppm_docs.md)

### `import`

```

import :doc_iterator;

```

[↑ Back to docs](score_threshold_iterator_cppm_docs.md)

### `infinity`

```

export module infinity_core:score_threshold_iterator;

```

[↑ Back to docs](score_threshold_iterator_cppm_docs.md)

### `infinity_core`

```

export module infinity_core:score_threshold_iterator;

```

[↑ Back to docs](score_threshold_iterator_cppm_docs.md)

### `internal_types`

```

import internal_types;

```

[↑ Back to docs](score_threshold_iterator_cppm_docs.md)

### `is_final`

```
    u32 MatchCount() const override { return query_iterator_->MatchCount(); }
    void PrintTree(std::ostream &os, const std::string &prefix, bool is_...
```

[↑ Back to docs](score_threshold_iterator_cppm_docs.md)

### `iter`

```

export module infinity_core:score_threshold_iterator;

```

[↑ Back to docs](score_threshold_iterator_cppm_docs.md)


## K

### `KIND`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](score_threshold_iterator_cppm_docs.md)


## L

### `LICENSE`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](score_threshold_iterator_cppm_docs.md)

### `License`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](score_threshold_iterator_cppm_docs.md)

### `Licensed`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](score_threshold_iterator_cppm_docs.md)

### `language`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](score_threshold_iterator_cppm_docs.md)

### `law`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](score_threshold_iterator_cppm_docs.md)

### `licenses`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](score_threshold_iterator_cppm_docs.md)

### `limitations`

```
// See the License for the specific language governing permissions and
// limitations under the License.

```

[↑ Back to docs](score_threshold_iterator_cppm_docs.md)


## M

### `MatchCount`

```
    void UpdateScoreThreshold(const float threshold) override { query_iterator_->UpdateScoreThreshold(threshold); }
    u32 MatchCount() const overrid...
```

[↑ Back to docs](score_threshold_iterator_cppm_docs.md)

### `may`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](score_threshold_iterator_cppm_docs.md)

### `module`

```

export module infinity_core:score_threshold_iterator;

```

[↑ Back to docs](score_threshold_iterator_cppm_docs.md)

### `move`

```
    ScoreThresholdIterator(std::unique_ptr<DocIterator> &&iter, const f32 score_threshold)
        : query_iterator_(std::move(iter)), score_threshold...
```

[↑ Back to docs](score_threshold_iterator_cppm_docs.md)


## N

### `Name`

```
    DocIteratorType GetType() const override { return DocIteratorType::kScoreThresholdIterator; }
    std::string Name() const override { return "Scor...
```

[↑ Back to docs](score_threshold_iterator_cppm_docs.md)

### `Next`

```
    std::string Name() const override { return "ScoreThresholdIterator"; };
    bool Next(RowID doc_id) override;
    float Score() override { return ...
```

[↑ Back to docs](score_threshold_iterator_cppm_docs.md)

### `namespace`

```

namespace infinity {

```

[↑ Back to docs](score_threshold_iterator_cppm_docs.md)

### `not`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](score_threshold_iterator_cppm_docs.md)


## O

### `obtain`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](score_threshold_iterator_cppm_docs.md)

### `org`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](score_threshold_iterator_cppm_docs.md)

### `ostream`

```
    u32 MatchCount() const override { return query_iterator_->MatchCount(); }
    void PrintTree(std::ostream &os, const std::string &prefix, bool is_...
```

[↑ Back to docs](score_threshold_iterator_cppm_docs.md)

### `override`

```
        : query_iterator_(std::move(iter)), score_threshold_(score_threshold) {}
    ~ScoreThresholdIterator() override = default;
    DocIteratorType...
```

[↑ Back to docs](score_threshold_iterator_cppm_docs.md)


## P

### `PrintTree`

```
    u32 MatchCount() const override { return query_iterator_->MatchCount(); }
    void PrintTree(std::ostream &os, const std::string &prefix, bool is_...
```

[↑ Back to docs](score_threshold_iterator_cppm_docs.md)

### `permissions`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](score_threshold_iterator_cppm_docs.md)

### `prefix`

```
    u32 MatchCount() const override { return query_iterator_->MatchCount(); }
    void PrintTree(std::ostream &os, const std::string &prefix, bool is_...
```

[↑ Back to docs](score_threshold_iterator_cppm_docs.md)

### `public`

```

export class ScoreThresholdIterator final : public DocIterator {
    std::unique_ptr<DocIterator> query_iterator_{};
```

[↑ Back to docs](score_threshold_iterator_cppm_docs.md)


## Q

### `query_iterator_`

```
export class ScoreThresholdIterator final : public DocIterator {
    std::unique_ptr<DocIterator> query_iterator_{};
    f32 score_threshold_ = {};
```

[↑ Back to docs](score_threshold_iterator_cppm_docs.md)


## R

### `RowID`

```
    std::string Name() const override { return "ScoreThresholdIterator"; };
    bool Next(RowID doc_id) override;
    float Score() override { return ...
```

[↑ Back to docs](score_threshold_iterator_cppm_docs.md)

### `required`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](score_threshold_iterator_cppm_docs.md)

### `reserved`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](score_threshold_iterator_cppm_docs.md)

### `return`

```
    ~ScoreThresholdIterator() override = default;
    DocIteratorType GetType() const override { return DocIteratorType::kScoreThresholdIterator; }
  ...
```

[↑ Back to docs](score_threshold_iterator_cppm_docs.md)

### `rights`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](score_threshold_iterator_cppm_docs.md)


## S

### `Score`

```

export class ScoreThresholdIterator final : public DocIterator {
    std::unique_ptr<DocIterator> query_iterator_{};
```

[↑ Back to docs](score_threshold_iterator_cppm_docs.md)

### `ScoreThresholdIterator`

```

export class ScoreThresholdIterator final : public DocIterator {
    std::unique_ptr<DocIterator> query_iterator_{};
```

[↑ Back to docs](score_threshold_iterator_cppm_docs.md)

### `See`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](score_threshold_iterator_cppm_docs.md)

### `score_threshold`

```

export module infinity_core:score_threshold_iterator;

```

[↑ Back to docs](score_threshold_iterator_cppm_docs.md)

### `score_threshold_`

```

export module infinity_core:score_threshold_iterator;

```

[↑ Back to docs](score_threshold_iterator_cppm_docs.md)

### `score_threshold_iterator`

```

export module infinity_core:score_threshold_iterator;

```

[↑ Back to docs](score_threshold_iterator_cppm_docs.md)

### `software`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](score_threshold_iterator_cppm_docs.md)

### `specific`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](score_threshold_iterator_cppm_docs.md)

### `std`

```
export class ScoreThresholdIterator final : public DocIterator {
    std::unique_ptr<DocIterator> query_iterator_{};
    f32 score_threshold_ = {};
```

[↑ Back to docs](score_threshold_iterator_cppm_docs.md)

### `string`

```
    DocIteratorType GetType() const override { return DocIteratorType::kScoreThresholdIterator; }
    std::string Name() const override { return "Scor...
```

[↑ Back to docs](score_threshold_iterator_cppm_docs.md)


## T

### `the`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](score_threshold_iterator_cppm_docs.md)

### `this`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](score_threshold_iterator_cppm_docs.md)

### `threshold`

```

export module infinity_core:score_threshold_iterator;

```

[↑ Back to docs](score_threshold_iterator_cppm_docs.md)


## U

### `Unless`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](score_threshold_iterator_cppm_docs.md)

### `UpdateScoreThreshold`

```
    float Score() override { return query_iterator_->Score(); }
    void UpdateScoreThreshold(const float threshold) override { query_iterator_->Updat...
```

[↑ Back to docs](score_threshold_iterator_cppm_docs.md)

### `u32`

```
    void UpdateScoreThreshold(const float threshold) override { query_iterator_->UpdateScoreThreshold(threshold); }
    u32 MatchCount() const overrid...
```

[↑ Back to docs](score_threshold_iterator_cppm_docs.md)

### `under`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](score_threshold_iterator_cppm_docs.md)

### `unique_ptr`

```
export class ScoreThresholdIterator final : public DocIterator {
    std::unique_ptr<DocIterator> query_iterator_{};
    f32 score_threshold_ = {};
```

[↑ Back to docs](score_threshold_iterator_cppm_docs.md)

### `use`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](score_threshold_iterator_cppm_docs.md)


## V

### `Version`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](score_threshold_iterator_cppm_docs.md)

### `void`

```
    float Score() override { return query_iterator_->Score(); }
    void UpdateScoreThreshold(const float threshold) override { query_iterator_->Updat...
```

[↑ Back to docs](score_threshold_iterator_cppm_docs.md)


## W

### `WARRANTIES`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](score_threshold_iterator_cppm_docs.md)

### `WITHOUT`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](score_threshold_iterator_cppm_docs.md)

### `with`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](score_threshold_iterator_cppm_docs.md)

### `writing`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](score_threshold_iterator_cppm_docs.md)

### `www`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](score_threshold_iterator_cppm_docs.md)


## Y

### `You`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](score_threshold_iterator_cppm_docs.md)

### `you`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](score_threshold_iterator_cppm_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
