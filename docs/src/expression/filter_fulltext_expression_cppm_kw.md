# Keywords Index: filter_fulltext_expression.cppm

**Source:** `src/expression/filter_fulltext_expression.cppm`
**Total Keywords:** 107

---


## A

### `ANY`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](filter_fulltext_expression_cppm_docs.md)

### `All`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](filter_fulltext_expression_cppm_docs.md)

### `Apache`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](filter_fulltext_expression_cppm_docs.md)

### `agreed`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](filter_fulltext_expression_cppm_docs.md)

### `and`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](filter_fulltext_expression_cppm_docs.md)

### `apache`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](filter_fulltext_expression_cppm_docs.md)

### `applicable`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](filter_fulltext_expression_cppm_docs.md)


## B

### `BASIS`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](filter_fulltext_expression_cppm_docs.md)

### `BaseExpression`

```

export class FilterFulltextExpression final : public BaseExpression {
public:
```

[↑ Back to docs](filter_fulltext_expression_cppm_docs.md)

### `Bitmask`

```
    std::unique_ptr<IndexFilterEvaluator> filter_fulltext_evaluator_;
    std::map<SegmentID, Bitmask> segment_results_;
    std::shared_mutex rw_mute...
```

[↑ Back to docs](filter_fulltext_expression_cppm_docs.md)

### `BlockIndex`

```

struct BlockIndex;

```

[↑ Back to docs](filter_fulltext_expression_cppm_docs.md)

### `BuildFilterFulltextExpression`

```

    static std::shared_ptr<FilterFulltextExpression> BuildFilterFulltextExpression(const FunctionExpr &expr);

```

[↑ Back to docs](filter_fulltext_expression_cppm_docs.md)

### `base_expression`

```

import :base_expression;

```

[↑ Back to docs](filter_fulltext_expression_cppm_docs.md)

### `block_index_`

```
    // for expression_evaluator
    std::shared_ptr<BlockIndex> block_index_;
    std::unique_ptr<IndexFilterEvaluator> filter_fulltext_evaluator_;
```

[↑ Back to docs](filter_fulltext_expression_cppm_docs.md)

### `bool`

```

    bool Eq(const BaseExpression &other_base) const override;

```

[↑ Back to docs](filter_fulltext_expression_cppm_docs.md)


## C

### `CONDITIONS`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](filter_fulltext_expression_cppm_docs.md)

### `Copyright`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](filter_fulltext_expression_cppm_docs.md)

### `class`

```

export class FilterFulltextExpression final : public BaseExpression {
public:
```

[↑ Back to docs](filter_fulltext_expression_cppm_docs.md)

### `compliance`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](filter_fulltext_expression_cppm_docs.md)

### `const`

```

    static std::shared_ptr<FilterFulltextExpression> BuildFilterFulltextExpression(const FunctionExpr &expr);

```

[↑ Back to docs](filter_fulltext_expression_cppm_docs.md)

### `copy`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](filter_fulltext_expression_cppm_docs.md)


## D

### `DataType`

```

    DataType Type() const override;

```

[↑ Back to docs](filter_fulltext_expression_cppm_docs.md)

### `data_type`

```
import function_expr;
import data_type;

```

[↑ Back to docs](filter_fulltext_expression_cppm_docs.md)

### `distributed`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](filter_fulltext_expression_cppm_docs.md)


## E

### `either`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](filter_fulltext_expression_cppm_docs.md)

### `except`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](filter_fulltext_expression_cppm_docs.md)

### `export`

```

export module infinity_core:filter_fulltext_expression;

```

[↑ Back to docs](filter_fulltext_expression_cppm_docs.md)

### `expr`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](filter_fulltext_expression_cppm_docs.md)

### `express`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](filter_fulltext_expression_cppm_docs.md)

### `expression_evaluator`

```

    // for expression_evaluator
    std::shared_ptr<BlockIndex> block_index_;
```

[↑ Back to docs](filter_fulltext_expression_cppm_docs.md)


## F

### `FilterFulltextExpression`

```

export class FilterFulltextExpression final : public BaseExpression {
public:
```

[↑ Back to docs](filter_fulltext_expression_cppm_docs.md)

### `FunctionExpr`

```

    static std::shared_ptr<FilterFulltextExpression> BuildFilterFulltextExpression(const FunctionExpr &expr);

```

[↑ Back to docs](filter_fulltext_expression_cppm_docs.md)

### `fields`

```
public:
    FilterFulltextExpression(std::string fields, std::string matching_text, std::string options_text);

```

[↑ Back to docs](filter_fulltext_expression_cppm_docs.md)

### `fields_`

```

    std::string fields_;
    std::string matching_text_;
```

[↑ Back to docs](filter_fulltext_expression_cppm_docs.md)

### `file`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](filter_fulltext_expression_cppm_docs.md)

### `filter_expression_push_down`

```

import :filter_expression_push_down;
import :roaring_bitmap;
```

[↑ Back to docs](filter_fulltext_expression_cppm_docs.md)

### `filter_fulltext_evaluator_`

```
    std::shared_ptr<BlockIndex> block_index_;
    std::unique_ptr<IndexFilterEvaluator> filter_fulltext_evaluator_;
    std::map<SegmentID, Bitmask> s...
```

[↑ Back to docs](filter_fulltext_expression_cppm_docs.md)

### `filter_fulltext_expression`

```

export module infinity_core:filter_fulltext_expression;

```

[↑ Back to docs](filter_fulltext_expression_cppm_docs.md)

### `final`

```

export class FilterFulltextExpression final : public BaseExpression {
public:
```

[↑ Back to docs](filter_fulltext_expression_cppm_docs.md)

### `for`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](filter_fulltext_expression_cppm_docs.md)

### `function_expr`

```

import function_expr;
import data_type;
```

[↑ Back to docs](filter_fulltext_expression_cppm_docs.md)


## G

### `governing`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](filter_fulltext_expression_cppm_docs.md)


## H

### `Hash`

```

    u64 Hash() const override;

```

[↑ Back to docs](filter_fulltext_expression_cppm_docs.md)

### `https`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](filter_fulltext_expression_cppm_docs.md)


## I

### `Inc`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](filter_fulltext_expression_cppm_docs.md)

### `IndexFilterEvaluator`

```
    std::shared_ptr<BlockIndex> block_index_;
    std::unique_ptr<IndexFilterEvaluator> filter_fulltext_evaluator_;
    std::map<SegmentID, Bitmask> s...
```

[↑ Back to docs](filter_fulltext_expression_cppm_docs.md)

### `InfiniFlow`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](filter_fulltext_expression_cppm_docs.md)

### `implied`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](filter_fulltext_expression_cppm_docs.md)

### `import`

```

import :base_expression;

```

[↑ Back to docs](filter_fulltext_expression_cppm_docs.md)

### `infinity`

```

export module infinity_core:filter_fulltext_expression;

```

[↑ Back to docs](filter_fulltext_expression_cppm_docs.md)

### `infinity_core`

```

export module infinity_core:filter_fulltext_expression;

```

[↑ Back to docs](filter_fulltext_expression_cppm_docs.md)


## K

### `KIND`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](filter_fulltext_expression_cppm_docs.md)


## L

### `LICENSE`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](filter_fulltext_expression_cppm_docs.md)

### `License`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](filter_fulltext_expression_cppm_docs.md)

### `Licensed`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](filter_fulltext_expression_cppm_docs.md)

### `language`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](filter_fulltext_expression_cppm_docs.md)

### `law`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](filter_fulltext_expression_cppm_docs.md)

### `licenses`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](filter_fulltext_expression_cppm_docs.md)

### `limitations`

```
// See the License for the specific language governing permissions and
// limitations under the License.

```

[↑ Back to docs](filter_fulltext_expression_cppm_docs.md)


## M

### `map`

```
import :filter_expression_push_down;
import :roaring_bitmap;

```

[↑ Back to docs](filter_fulltext_expression_cppm_docs.md)

### `matching_text`

```
public:
    FilterFulltextExpression(std::string fields, std::string matching_text, std::string options_text);

```

[↑ Back to docs](filter_fulltext_expression_cppm_docs.md)

### `matching_text_`

```
    std::string fields_;
    std::string matching_text_;
    std::string options_text_;
```

[↑ Back to docs](filter_fulltext_expression_cppm_docs.md)

### `may`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](filter_fulltext_expression_cppm_docs.md)

### `module`

```

module;

```

[↑ Back to docs](filter_fulltext_expression_cppm_docs.md)


## N

### `namespace`

```

namespace infinity {

```

[↑ Back to docs](filter_fulltext_expression_cppm_docs.md)

### `not`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](filter_fulltext_expression_cppm_docs.md)


## O

### `obtain`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](filter_fulltext_expression_cppm_docs.md)

### `options_text`

```
public:
    FilterFulltextExpression(std::string fields, std::string matching_text, std::string options_text);

```

[↑ Back to docs](filter_fulltext_expression_cppm_docs.md)

### `options_text_`

```
    std::string matching_text_;
    std::string options_text_;

```

[↑ Back to docs](filter_fulltext_expression_cppm_docs.md)

### `org`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](filter_fulltext_expression_cppm_docs.md)

### `other_base`

```

    bool Eq(const BaseExpression &other_base) const override;

```

[↑ Back to docs](filter_fulltext_expression_cppm_docs.md)

### `override`

```

    ~FilterFulltextExpression() override;

```

[↑ Back to docs](filter_fulltext_expression_cppm_docs.md)


## P

### `permissions`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](filter_fulltext_expression_cppm_docs.md)

### `public`

```

export class FilterFulltextExpression final : public BaseExpression {
public:
```

[↑ Back to docs](filter_fulltext_expression_cppm_docs.md)


## R

### `required`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](filter_fulltext_expression_cppm_docs.md)

### `reserved`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](filter_fulltext_expression_cppm_docs.md)

### `rights`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](filter_fulltext_expression_cppm_docs.md)

### `roaring_bitmap`

```
import :filter_expression_push_down;
import :roaring_bitmap;

```

[↑ Back to docs](filter_fulltext_expression_cppm_docs.md)

### `rw_mutex_`

```
    std::map<SegmentID, Bitmask> segment_results_;
    std::shared_mutex rw_mutex_;
};
```

[↑ Back to docs](filter_fulltext_expression_cppm_docs.md)


## S

### `See`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](filter_fulltext_expression_cppm_docs.md)

### `SegmentID`

```
    std::unique_ptr<IndexFilterEvaluator> filter_fulltext_evaluator_;
    std::map<SegmentID, Bitmask> segment_results_;
    std::shared_mutex rw_mute...
```

[↑ Back to docs](filter_fulltext_expression_cppm_docs.md)

### `segment_results_`

```
    std::unique_ptr<IndexFilterEvaluator> filter_fulltext_evaluator_;
    std::map<SegmentID, Bitmask> segment_results_;
    std::shared_mutex rw_mute...
```

[↑ Back to docs](filter_fulltext_expression_cppm_docs.md)

### `shared_mutex`

```
    std::map<SegmentID, Bitmask> segment_results_;
    std::shared_mutex rw_mutex_;
};
```

[↑ Back to docs](filter_fulltext_expression_cppm_docs.md)

### `shared_ptr`

```

    static std::shared_ptr<FilterFulltextExpression> BuildFilterFulltextExpression(const FunctionExpr &expr);

```

[↑ Back to docs](filter_fulltext_expression_cppm_docs.md)

### `software`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](filter_fulltext_expression_cppm_docs.md)

### `specific`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](filter_fulltext_expression_cppm_docs.md)

### `static`

```

    static std::shared_ptr<FilterFulltextExpression> BuildFilterFulltextExpression(const FunctionExpr &expr);

```

[↑ Back to docs](filter_fulltext_expression_cppm_docs.md)

### `std`

```
public:
    FilterFulltextExpression(std::string fields, std::string matching_text, std::string options_text);

```

[↑ Back to docs](filter_fulltext_expression_cppm_docs.md)

### `string`

```
public:
    FilterFulltextExpression(std::string fields, std::string matching_text, std::string options_text);

```

[↑ Back to docs](filter_fulltext_expression_cppm_docs.md)

### `struct`

```

struct BlockIndex;

```

[↑ Back to docs](filter_fulltext_expression_cppm_docs.md)


## T

### `ToString`

```

    std::string ToString() const override;

```

[↑ Back to docs](filter_fulltext_expression_cppm_docs.md)

### `Type`

```

    DataType Type() const override;

```

[↑ Back to docs](filter_fulltext_expression_cppm_docs.md)

### `the`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](filter_fulltext_expression_cppm_docs.md)

### `this`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](filter_fulltext_expression_cppm_docs.md)


## U

### `Unless`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](filter_fulltext_expression_cppm_docs.md)

### `u64`

```

    u64 Hash() const override;

```

[↑ Back to docs](filter_fulltext_expression_cppm_docs.md)

### `under`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](filter_fulltext_expression_cppm_docs.md)

### `unique_ptr`

```
    std::shared_ptr<BlockIndex> block_index_;
    std::unique_ptr<IndexFilterEvaluator> filter_fulltext_evaluator_;
    std::map<SegmentID, Bitmask> s...
```

[↑ Back to docs](filter_fulltext_expression_cppm_docs.md)

### `use`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](filter_fulltext_expression_cppm_docs.md)


## V

### `Version`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](filter_fulltext_expression_cppm_docs.md)


## W

### `WARRANTIES`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](filter_fulltext_expression_cppm_docs.md)

### `WITHOUT`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](filter_fulltext_expression_cppm_docs.md)

### `with`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](filter_fulltext_expression_cppm_docs.md)

### `writing`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](filter_fulltext_expression_cppm_docs.md)

### `www`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](filter_fulltext_expression_cppm_docs.md)


## Y

### `You`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](filter_fulltext_expression_cppm_docs.md)

### `you`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](filter_fulltext_expression_cppm_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
