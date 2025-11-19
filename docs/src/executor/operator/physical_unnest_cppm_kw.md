# Keywords Index: physical_unnest.cppm

**Source:** `src/executor/operator/physical_unnest.cppm`
**Total Keywords:** 113

---


## A

### `ANY`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](physical_unnest_cppm_docs.md)

### `All`

```
// Copyright(C) 2024 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](physical_unnest_cppm_docs.md)

### `Apache`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](physical_unnest_cppm_docs.md)

### `agreed`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](physical_unnest_cppm_docs.md)

### `and`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](physical_unnest_cppm_docs.md)

### `apache`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](physical_unnest_cppm_docs.md)

### `applicable`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](physical_unnest_cppm_docs.md)


## B

### `BASIS`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](physical_unnest_cppm_docs.md)

### `BaseExpression`

```
                            std::unique_ptr<PhysicalOperator> left,
                            std::vector<std::shared_ptr<BaseExpression>> expressio...
```

[↑ Back to docs](physical_unnest_cppm_docs.md)

### `base_expression`

```
import :physical_operator_type;
import :base_expression;
import :data_table;
```

[↑ Back to docs](physical_unnest_cppm_docs.md)

### `bool`

```

    bool Execute(QueryContext *query_context, OperatorState *operator_state) final;

```

[↑ Back to docs](physical_unnest_cppm_docs.md)


## C

### `CONDITIONS`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](physical_unnest_cppm_docs.md)

### `Copyright`

```
// Copyright(C) 2024 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](physical_unnest_cppm_docs.md)

### `class`

```

export class PhysicalUnnest : public PhysicalOperator {
public:
```

[↑ Back to docs](physical_unnest_cppm_docs.md)

### `compliance`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](physical_unnest_cppm_docs.md)

### `const`

```

    std::shared_ptr<std::vector<std::string>> GetOutputNames() const final;

```

[↑ Back to docs](physical_unnest_cppm_docs.md)

### `copy`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](physical_unnest_cppm_docs.md)


## D

### `DataTable`

```

    std::shared_ptr<DataTable> input_table_{};
};
```

[↑ Back to docs](physical_unnest_cppm_docs.md)

### `DataType`

```

    std::shared_ptr<std::vector<std::shared_ptr<DataType>>> GetOutputTypes() const final;

```

[↑ Back to docs](physical_unnest_cppm_docs.md)

### `data_table`

```
import :base_expression;
import :data_table;
import :load_meta;
```

[↑ Back to docs](physical_unnest_cppm_docs.md)

### `data_type`

```
import internal_types;
import data_type;

```

[↑ Back to docs](physical_unnest_cppm_docs.md)

### `default`

```

    ~PhysicalUnnest() override = default;

```

[↑ Back to docs](physical_unnest_cppm_docs.md)

### `distributed`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](physical_unnest_cppm_docs.md)


## E

### `Execute`

```

    bool Execute(QueryContext *query_context, OperatorState *operator_state) final;

```

[↑ Back to docs](physical_unnest_cppm_docs.md)

### `either`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](physical_unnest_cppm_docs.md)

### `except`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](physical_unnest_cppm_docs.md)

### `explicit`

```
public:
    explicit PhysicalUnnest(u64 id,
                            std::unique_ptr<PhysicalOperator> left,
```

[↑ Back to docs](physical_unnest_cppm_docs.md)

### `export`

```

export module infinity_core:physical_unnest;

```

[↑ Back to docs](physical_unnest_cppm_docs.md)

### `express`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](physical_unnest_cppm_docs.md)

### `expression_list`

```
                            std::unique_ptr<PhysicalOperator> left,
                            std::vector<std::shared_ptr<BaseExpression>> expressio...
```

[↑ Back to docs](physical_unnest_cppm_docs.md)

### `expression_list_`

```
                            std::shared_ptr<std::vector<LoadMeta>> load_metas)
        : PhysicalOperator(PhysicalOperatorType::kUnnest, std::move(lef...
```

[↑ Back to docs](physical_unnest_cppm_docs.md)


## F

### `file`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](physical_unnest_cppm_docs.md)

### `final`

```

    bool Execute(QueryContext *query_context, OperatorState *operator_state) final;

```

[↑ Back to docs](physical_unnest_cppm_docs.md)

### `for`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](physical_unnest_cppm_docs.md)


## G

### `GetOutputNames`

```

    std::shared_ptr<std::vector<std::string>> GetOutputNames() const final;

```

[↑ Back to docs](physical_unnest_cppm_docs.md)

### `GetOutputTypes`

```

    std::shared_ptr<std::vector<std::shared_ptr<DataType>>> GetOutputTypes() const final;

```

[↑ Back to docs](physical_unnest_cppm_docs.md)

### `GetUnnestIdx`

```
private:
    size_t GetUnnestIdx() const;

```

[↑ Back to docs](physical_unnest_cppm_docs.md)

### `governing`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](physical_unnest_cppm_docs.md)


## H

### `https`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](physical_unnest_cppm_docs.md)


## I

### `Inc`

```
// Copyright(C) 2024 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](physical_unnest_cppm_docs.md)

### `InfiniFlow`

```
// Copyright(C) 2024 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](physical_unnest_cppm_docs.md)

### `Init`

```

    void Init(QueryContext *query_context) override;

```

[↑ Back to docs](physical_unnest_cppm_docs.md)

### `implied`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](physical_unnest_cppm_docs.md)

### `import`

```

import :query_context;
import :operator_state;
```

[↑ Back to docs](physical_unnest_cppm_docs.md)

### `infinity`

```

export module infinity_core:physical_unnest;

```

[↑ Back to docs](physical_unnest_cppm_docs.md)

### `infinity_core`

```

export module infinity_core:physical_unnest;

```

[↑ Back to docs](physical_unnest_cppm_docs.md)

### `infinity_exception`

```
import :load_meta;
import :infinity_exception;

```

[↑ Back to docs](physical_unnest_cppm_docs.md)

### `input_table_`

```

    std::shared_ptr<DataTable> input_table_{};
};
```

[↑ Back to docs](physical_unnest_cppm_docs.md)

### `internal_types`

```

import internal_types;
import data_type;
```

[↑ Back to docs](physical_unnest_cppm_docs.md)


## K

### `KIND`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](physical_unnest_cppm_docs.md)


## L

### `LICENSE`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](physical_unnest_cppm_docs.md)

### `License`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](physical_unnest_cppm_docs.md)

### `Licensed`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](physical_unnest_cppm_docs.md)

### `LoadMeta`

```
                            std::vector<std::shared_ptr<BaseExpression>> expression_list,
                            std::shared_ptr<std::vector<Load...
```

[↑ Back to docs](physical_unnest_cppm_docs.md)

### `language`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](physical_unnest_cppm_docs.md)

### `law`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](physical_unnest_cppm_docs.md)

### `left`

```
    explicit PhysicalUnnest(u64 id,
                            std::unique_ptr<PhysicalOperator> left,
                            std::vector<std::s...
```

[↑ Back to docs](physical_unnest_cppm_docs.md)

### `left_`

```

    size_t TaskletCount() override { return left_->TaskletCount(); }

```

[↑ Back to docs](physical_unnest_cppm_docs.md)

### `licenses`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](physical_unnest_cppm_docs.md)

### `limitations`

```
// See the License for the specific language governing permissions and
// limitations under the License.

```

[↑ Back to docs](physical_unnest_cppm_docs.md)

### `load_meta`

```
import :data_table;
import :load_meta;
import :infinity_exception;
```

[↑ Back to docs](physical_unnest_cppm_docs.md)

### `load_metas`

```
                            std::vector<std::shared_ptr<BaseExpression>> expression_list,
                            std::shared_ptr<std::vector<Load...
```

[↑ Back to docs](physical_unnest_cppm_docs.md)


## M

### `may`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](physical_unnest_cppm_docs.md)

### `module`

```

export module infinity_core:physical_unnest;

```

[↑ Back to docs](physical_unnest_cppm_docs.md)

### `move`

```
                            std::shared_ptr<std::vector<LoadMeta>> load_metas)
        : PhysicalOperator(PhysicalOperatorType::kUnnest, std::move(lef...
```

[↑ Back to docs](physical_unnest_cppm_docs.md)


## N

### `namespace`

```

namespace infinity {

```

[↑ Back to docs](physical_unnest_cppm_docs.md)

### `not`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](physical_unnest_cppm_docs.md)

### `nullptr`

```
                            std::shared_ptr<std::vector<LoadMeta>> load_metas)
        : PhysicalOperator(PhysicalOperatorType::kUnnest, std::move(lef...
```

[↑ Back to docs](physical_unnest_cppm_docs.md)


## O

### `OperatorState`

```

    bool Execute(QueryContext *query_context, OperatorState *operator_state) final;

```

[↑ Back to docs](physical_unnest_cppm_docs.md)

### `obtain`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](physical_unnest_cppm_docs.md)

### `operator_state`

```
import :query_context;
import :operator_state;
import :physical_operator;
```

[↑ Back to docs](physical_unnest_cppm_docs.md)

### `org`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](physical_unnest_cppm_docs.md)

### `override`

```

    ~PhysicalUnnest() override = default;

```

[↑ Back to docs](physical_unnest_cppm_docs.md)


## P

### `PhysicalOperator`

```

export class PhysicalUnnest : public PhysicalOperator {
public:
```

[↑ Back to docs](physical_unnest_cppm_docs.md)

### `PhysicalOperatorType`

```
                            std::shared_ptr<std::vector<LoadMeta>> load_metas)
        : PhysicalOperator(PhysicalOperatorType::kUnnest, std::move(lef...
```

[↑ Back to docs](physical_unnest_cppm_docs.md)

### `PhysicalUnnest`

```

export class PhysicalUnnest : public PhysicalOperator {
public:
```

[↑ Back to docs](physical_unnest_cppm_docs.md)

### `permissions`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](physical_unnest_cppm_docs.md)

### `physical_operator`

```
import :operator_state;
import :physical_operator;
import :physical_operator_type;
```

[↑ Back to docs](physical_unnest_cppm_docs.md)

### `physical_operator_type`

```
import :physical_operator;
import :physical_operator_type;
import :base_expression;
```

[↑ Back to docs](physical_unnest_cppm_docs.md)

### `physical_unnest`

```

export module infinity_core:physical_unnest;

```

[↑ Back to docs](physical_unnest_cppm_docs.md)

### `private`

```

private:
    size_t GetUnnestIdx() const;
```

[↑ Back to docs](physical_unnest_cppm_docs.md)

### `public`

```

export class PhysicalUnnest : public PhysicalOperator {
public:
```

[↑ Back to docs](physical_unnest_cppm_docs.md)


## Q

### `QueryContext`

```

    void Init(QueryContext *query_context) override;

```

[↑ Back to docs](physical_unnest_cppm_docs.md)

### `query_context`

```

import :query_context;
import :operator_state;
```

[↑ Back to docs](physical_unnest_cppm_docs.md)


## R

### `required`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](physical_unnest_cppm_docs.md)

### `reserved`

```
// Copyright(C) 2024 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](physical_unnest_cppm_docs.md)

### `return`

```

    size_t TaskletCount() override { return left_->TaskletCount(); }

```

[↑ Back to docs](physical_unnest_cppm_docs.md)

### `rights`

```
// Copyright(C) 2024 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](physical_unnest_cppm_docs.md)


## S

### `See`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](physical_unnest_cppm_docs.md)

### `shared_ptr`

```
                            std::unique_ptr<PhysicalOperator> left,
                            std::vector<std::shared_ptr<BaseExpression>> expressio...
```

[↑ Back to docs](physical_unnest_cppm_docs.md)

### `size_t`

```

    size_t TaskletCount() override { return left_->TaskletCount(); }

```

[↑ Back to docs](physical_unnest_cppm_docs.md)

### `software`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](physical_unnest_cppm_docs.md)

### `specific`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](physical_unnest_cppm_docs.md)

### `std`

```
    explicit PhysicalUnnest(u64 id,
                            std::unique_ptr<PhysicalOperator> left,
                            std::vector<std::s...
```

[↑ Back to docs](physical_unnest_cppm_docs.md)

### `string`

```

    std::shared_ptr<std::vector<std::string>> GetOutputNames() const final;

```

[↑ Back to docs](physical_unnest_cppm_docs.md)


## T

### `TaskletCount`

```

    size_t TaskletCount() override { return left_->TaskletCount(); }

```

[↑ Back to docs](physical_unnest_cppm_docs.md)

### `the`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](physical_unnest_cppm_docs.md)

### `this`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](physical_unnest_cppm_docs.md)


## U

### `Unless`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](physical_unnest_cppm_docs.md)

### `u64`

```
public:
    explicit PhysicalUnnest(u64 id,
                            std::unique_ptr<PhysicalOperator> left,
```

[↑ Back to docs](physical_unnest_cppm_docs.md)

### `under`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](physical_unnest_cppm_docs.md)

### `unique_ptr`

```
    explicit PhysicalUnnest(u64 id,
                            std::unique_ptr<PhysicalOperator> left,
                            std::vector<std::s...
```

[↑ Back to docs](physical_unnest_cppm_docs.md)

### `use`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](physical_unnest_cppm_docs.md)


## V

### `Version`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](physical_unnest_cppm_docs.md)

### `vector`

```
                            std::unique_ptr<PhysicalOperator> left,
                            std::vector<std::shared_ptr<BaseExpression>> expressio...
```

[↑ Back to docs](physical_unnest_cppm_docs.md)

### `void`

```

    void Init(QueryContext *query_context) override;

```

[↑ Back to docs](physical_unnest_cppm_docs.md)


## W

### `WARRANTIES`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](physical_unnest_cppm_docs.md)

### `WITHOUT`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](physical_unnest_cppm_docs.md)

### `with`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](physical_unnest_cppm_docs.md)

### `writing`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](physical_unnest_cppm_docs.md)

### `www`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](physical_unnest_cppm_docs.md)


## Y

### `You`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](physical_unnest_cppm_docs.md)

### `you`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](physical_unnest_cppm_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
