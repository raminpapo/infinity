# Keywords Index: physical_merge_top.cppm

**Source:** `src/executor/operator/physical_merge_top.cppm`
**Total Keywords:** 154

---


## A

### `ANY`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](physical_merge_top_cppm_docs.md)

### `ASC`

```
    u32 sort_expr_count_{};                                         // number of expressions to sort
    std::vector<OrderType> order_by_types_;      ...
```

[↑ Back to docs](physical_merge_top_cppm_docs.md)

### `All`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](physical_merge_top_cppm_docs.md)

### `Apache`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](physical_merge_top_cppm_docs.md)

### `agreed`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](physical_merge_top_cppm_docs.md)

### `and`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](physical_merge_top_cppm_docs.md)

### `apache`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](physical_merge_top_cppm_docs.md)

### `applicable`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](physical_merge_top_cppm_docs.md)

### `auto`

```
    // for OperatorState and Explain
    inline auto const &GetSortExpressions() const { return sort_expressions_; }

```

[↑ Back to docs](physical_merge_top_cppm_docs.md)


## B

### `BASIS`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](physical_merge_top_cppm_docs.md)

### `BaseExpression`

```
                              u32 offset,
                              std::vector<std::shared_ptr<BaseExpression>> sort_expressions,
               ...
```

[↑ Back to docs](physical_merge_top_cppm_docs.md)

### `BaseTableRef`

```
    explicit PhysicalMergeTop(u64 id,
                              std::shared_ptr<BaseTableRef> base_table_ref,
                              std::u...
```

[↑ Back to docs](physical_merge_top_cppm_docs.md)

### `base_expression`

```
import :physical_operator_type;
import :base_expression;
import :load_meta;
```

[↑ Back to docs](physical_merge_top_cppm_docs.md)

### `base_table_ref`

```
import :infinity_exception;
import :base_table_ref;
import :physical_top;
```

[↑ Back to docs](physical_merge_top_cppm_docs.md)

### `base_table_ref_`

```
                              std::shared_ptr<std::vector<LoadMeta>> load_metas)
        : PhysicalOperator(PhysicalOperatorType::kMergeTop, std::move...
```

[↑ Back to docs](physical_merge_top_cppm_docs.md)

### `because`

```
    // for InputLoad
    // necessary because MergeTop may be the first operator in a pipeline
    void FillingTableRefs(std::unordered_map<size_t, st...
```

[↑ Back to docs](physical_merge_top_cppm_docs.md)

### `bool`

```

    bool Execute(QueryContext *query_context, OperatorState *operator_state) final;

```

[↑ Back to docs](physical_merge_top_cppm_docs.md)


## C

### `CONDITIONS`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](physical_merge_top_cppm_docs.md)

### `CompareTwoRowAndPreferLeft`

```
    std::vector<std::shared_ptr<BaseExpression>> sort_expressions_; // expressions to sort
    CompareTwoRowAndPreferLeft prefer_left_function_;      ...
```

[↑ Back to docs](physical_merge_top_cppm_docs.md)

### `Copyright`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](physical_merge_top_cppm_docs.md)

### `class`

```

export class PhysicalMergeTop final : public PhysicalOperator {
public:
```

[↑ Back to docs](physical_merge_top_cppm_docs.md)

### `compare`

```
    std::vector<std::shared_ptr<BaseExpression>> sort_expressions_; // expressions to sort
    CompareTwoRowAndPreferLeft prefer_left_function_;      ...
```

[↑ Back to docs](physical_merge_top_cppm_docs.md)

### `compliance`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](physical_merge_top_cppm_docs.md)

### `const`

```

    inline std::shared_ptr<std::vector<std::string>> GetOutputNames() const final {
        return PhysicalCommonFunctionUsingLoadMeta::GetOutputName...
```

[↑ Back to docs](physical_merge_top_cppm_docs.md)

### `copy`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](physical_merge_top_cppm_docs.md)


## D

### `DESC`

```
    u32 sort_expr_count_{};                                         // number of expressions to sort
    std::vector<OrderType> order_by_types_;      ...
```

[↑ Back to docs](physical_merge_top_cppm_docs.md)

### `DataType`

```

    inline std::shared_ptr<std::vector<std::shared_ptr<DataType>>> GetOutputTypes() const final {
        return PhysicalCommonFunctionUsingLoadMeta:...
```

[↑ Back to docs](physical_merge_top_cppm_docs.md)

### `data_type`

```
import select_statement;
import data_type;

```

[↑ Back to docs](physical_merge_top_cppm_docs.md)

### `default`

```

    ~PhysicalMergeTop() override = default;

```

[↑ Back to docs](physical_merge_top_cppm_docs.md)

### `distributed`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](physical_merge_top_cppm_docs.md)


## E

### `Execute`

```

    bool Execute(QueryContext *query_context, OperatorState *operator_state) final;

```

[↑ Back to docs](physical_merge_top_cppm_docs.md)

### `Explain`

```

    // for OperatorState and Explain
    inline auto const &GetSortExpressions() const { return sort_expressions_; }
```

[↑ Back to docs](physical_merge_top_cppm_docs.md)

### `either`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](physical_merge_top_cppm_docs.md)

### `except`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](physical_merge_top_cppm_docs.md)

### `explicit`

```
public:
    explicit PhysicalMergeTop(u64 id,
                              std::shared_ptr<BaseTableRef> base_table_ref,
```

[↑ Back to docs](physical_merge_top_cppm_docs.md)

### `export`

```

export module infinity_core:physical_merge_top;

```

[↑ Back to docs](physical_merge_top_cppm_docs.md)

### `express`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](physical_merge_top_cppm_docs.md)

### `expression_state`

```
import :operator_state;
import :expression_state;
import :physical_operator;
```

[↑ Back to docs](physical_merge_top_cppm_docs.md)

### `expressions`

```
                              u32 offset,
                              std::vector<std::shared_ptr<BaseExpression>> sort_expressions,
               ...
```

[↑ Back to docs](physical_merge_top_cppm_docs.md)


## F

### `FillingTableRefs`

```
    // necessary because MergeTop may be the first operator in a pipeline
    void FillingTableRefs(std::unordered_map<size_t, std::shared_ptr<BaseTab...
```

[↑ Back to docs](physical_merge_top_cppm_docs.md)

### `file`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](physical_merge_top_cppm_docs.md)

### `final`

```

export class PhysicalMergeTop final : public PhysicalOperator {
public:
```

[↑ Back to docs](physical_merge_top_cppm_docs.md)

### `first`

```
    // for InputLoad
    // necessary because MergeTop may be the first operator in a pipeline
    void FillingTableRefs(std::unordered_map<size_t, st...
```

[↑ Back to docs](physical_merge_top_cppm_docs.md)

### `for`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](physical_merge_top_cppm_docs.md)

### `function`

```
    std::vector<std::shared_ptr<BaseExpression>> sort_expressions_; // expressions to sort
    CompareTwoRowAndPreferLeft prefer_left_function_;      ...
```

[↑ Back to docs](physical_merge_top_cppm_docs.md)


## G

### `GetLimit`

```
    // for Explain
    inline auto GetLimit() const { return limit_; }

```

[↑ Back to docs](physical_merge_top_cppm_docs.md)

### `GetOffset`

```
    // for Explain
    inline auto GetOffset() const { return offset_; }

```

[↑ Back to docs](physical_merge_top_cppm_docs.md)

### `GetOrderbyTypes`

```
    // for Explain
    inline auto const &GetOrderbyTypes() const { return order_by_types_; }

```

[↑ Back to docs](physical_merge_top_cppm_docs.md)

### `GetOutputNames`

```

    inline std::shared_ptr<std::vector<std::string>> GetOutputNames() const final {
        return PhysicalCommonFunctionUsingLoadMeta::GetOutputName...
```

[↑ Back to docs](physical_merge_top_cppm_docs.md)

### `GetOutputTypes`

```

    inline std::shared_ptr<std::vector<std::shared_ptr<DataType>>> GetOutputTypes() const final {
        return PhysicalCommonFunctionUsingLoadMeta:...
```

[↑ Back to docs](physical_merge_top_cppm_docs.md)

### `GetSortExpressions`

```
    // for OperatorState and Explain
    inline auto const &GetSortExpressions() const { return sort_expressions_; }

```

[↑ Back to docs](physical_merge_top_cppm_docs.md)

### `governing`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](physical_merge_top_cppm_docs.md)


## H

### `https`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](physical_merge_top_cppm_docs.md)


## I

### `Inc`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](physical_merge_top_cppm_docs.md)

### `InfiniFlow`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](physical_merge_top_cppm_docs.md)

### `Init`

```

    void Init(QueryContext *query_context) override;

```

[↑ Back to docs](physical_merge_top_cppm_docs.md)

### `InputLoad`

```

    // for InputLoad
    // necessary because MergeTop may be the first operator in a pipeline
```

[↑ Back to docs](physical_merge_top_cppm_docs.md)

### `implied`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](physical_merge_top_cppm_docs.md)

### `import`

```

import :query_context;
import :operator_state;
```

[↑ Back to docs](physical_merge_top_cppm_docs.md)

### `infinity`

```

export module infinity_core:physical_merge_top;

```

[↑ Back to docs](physical_merge_top_cppm_docs.md)

### `infinity_core`

```

export module infinity_core:physical_merge_top;

```

[↑ Back to docs](physical_merge_top_cppm_docs.md)

### `infinity_exception`

```
import :load_meta;
import :infinity_exception;
import :base_table_ref;
```

[↑ Back to docs](physical_merge_top_cppm_docs.md)

### `inline`

```

    inline std::shared_ptr<std::vector<std::string>> GetOutputNames() const final {
        return PhysicalCommonFunctionUsingLoadMeta::GetOutputName...
```

[↑ Back to docs](physical_merge_top_cppm_docs.md)

### `insert`

```
    void FillingTableRefs(std::unordered_map<size_t, std::shared_ptr<BaseTableRef>> &table_refs) override {
        table_refs.insert({base_table_ref_...
```

[↑ Back to docs](physical_merge_top_cppm_docs.md)

### `internal_types`

```

import internal_types;
import select_statement;
```

[↑ Back to docs](physical_merge_top_cppm_docs.md)


## K

### `KIND`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](physical_merge_top_cppm_docs.md)


## L

### `LICENSE`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](physical_merge_top_cppm_docs.md)

### `License`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](physical_merge_top_cppm_docs.md)

### `Licensed`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](physical_merge_top_cppm_docs.md)

### `LoadMeta`

```
                              std::vector<OrderType> order_by_types,
                              std::shared_ptr<std::vector<LoadMeta>> load_metas)
...
```

[↑ Back to docs](physical_merge_top_cppm_docs.md)

### `language`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](physical_merge_top_cppm_docs.md)

### `law`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](physical_merge_top_cppm_docs.md)

### `left`

```
                              std::shared_ptr<BaseTableRef> base_table_ref,
                              std::unique_ptr<PhysicalOperator> left,
    ...
```

[↑ Back to docs](physical_merge_top_cppm_docs.md)

### `left_`

```

    size_t TaskletCount() override { return left_->TaskletCount(); }

```

[↑ Back to docs](physical_merge_top_cppm_docs.md)

### `licenses`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](physical_merge_top_cppm_docs.md)

### `limit`

```
// See the License for the specific language governing permissions and
// limitations under the License.

```

[↑ Back to docs](physical_merge_top_cppm_docs.md)

### `limit_`

```
        : PhysicalOperator(PhysicalOperatorType::kMergeTop, std::move(left), nullptr, id, load_metas), base_table_ref_(std::move(base_table_ref)),
   ...
```

[↑ Back to docs](physical_merge_top_cppm_docs.md)

### `limitations`

```
// See the License for the specific language governing permissions and
// limitations under the License.

```

[↑ Back to docs](physical_merge_top_cppm_docs.md)

### `load_meta`

```
import :base_expression;
import :load_meta;
import :infinity_exception;
```

[↑ Back to docs](physical_merge_top_cppm_docs.md)

### `load_metas`

```
                              std::vector<OrderType> order_by_types,
                              std::shared_ptr<std::vector<LoadMeta>> load_metas)
...
```

[↑ Back to docs](physical_merge_top_cppm_docs.md)


## M

### `MergeTop`

```

export class PhysicalMergeTop final : public PhysicalOperator {
public:
```

[↑ Back to docs](physical_merge_top_cppm_docs.md)

### `may`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](physical_merge_top_cppm_docs.md)

### `module`

```

export module infinity_core:physical_merge_top;

```

[↑ Back to docs](physical_merge_top_cppm_docs.md)

### `move`

```
                              std::shared_ptr<std::vector<LoadMeta>> load_metas)
        : PhysicalOperator(PhysicalOperatorType::kMergeTop, std::move...
```

[↑ Back to docs](physical_merge_top_cppm_docs.md)


## N

### `namespace`

```

namespace infinity {

```

[↑ Back to docs](physical_merge_top_cppm_docs.md)

### `necessary`

```
    // for InputLoad
    // necessary because MergeTop may be the first operator in a pipeline
    void FillingTableRefs(std::unordered_map<size_t, st...
```

[↑ Back to docs](physical_merge_top_cppm_docs.md)

### `not`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](physical_merge_top_cppm_docs.md)

### `nullptr`

```
                              std::shared_ptr<std::vector<LoadMeta>> load_metas)
        : PhysicalOperator(PhysicalOperatorType::kMergeTop, std::move...
```

[↑ Back to docs](physical_merge_top_cppm_docs.md)

### `number`

```
    u32 offset_{};                                                  // offset value
    u32 sort_expr_count_{};                                       ...
```

[↑ Back to docs](physical_merge_top_cppm_docs.md)


## O

### `OperatorState`

```

    bool Execute(QueryContext *query_context, OperatorState *operator_state) final;

```

[↑ Back to docs](physical_merge_top_cppm_docs.md)

### `OrderType`

```
                              std::vector<std::shared_ptr<BaseExpression>> sort_expressions,
                              std::vector<OrderType> orde...
```

[↑ Back to docs](physical_merge_top_cppm_docs.md)

### `obtain`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](physical_merge_top_cppm_docs.md)

### `offset`

```
                              u32 limit,
                              u32 offset,
                              std::vector<std::shared_ptr<BaseExpre...
```

[↑ Back to docs](physical_merge_top_cppm_docs.md)

### `offset_`

```
        : PhysicalOperator(PhysicalOperatorType::kMergeTop, std::move(left), nullptr, id, load_metas), base_table_ref_(std::move(base_table_ref)),
   ...
```

[↑ Back to docs](physical_merge_top_cppm_docs.md)

### `operator`

```
import :query_context;
import :operator_state;
import :expression_state;
```

[↑ Back to docs](physical_merge_top_cppm_docs.md)

### `operator_state`

```
import :query_context;
import :operator_state;
import :expression_state;
```

[↑ Back to docs](physical_merge_top_cppm_docs.md)

### `order_by_types`

```
                              std::vector<std::shared_ptr<BaseExpression>> sort_expressions,
                              std::vector<OrderType> orde...
```

[↑ Back to docs](physical_merge_top_cppm_docs.md)

### `order_by_types_`

```
        : PhysicalOperator(PhysicalOperatorType::kMergeTop, std::move(left), nullptr, id, load_metas), base_table_ref_(std::move(base_table_ref)),
   ...
```

[↑ Back to docs](physical_merge_top_cppm_docs.md)

### `org`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](physical_merge_top_cppm_docs.md)

### `override`

```

    ~PhysicalMergeTop() override = default;

```

[↑ Back to docs](physical_merge_top_cppm_docs.md)


## P

### `PhysicalCommonFunctionUsingLoadMeta`

```
    inline std::shared_ptr<std::vector<std::string>> GetOutputNames() const final {
        return PhysicalCommonFunctionUsingLoadMeta::GetOutputNames...
```

[↑ Back to docs](physical_merge_top_cppm_docs.md)

### `PhysicalMergeTop`

```

export class PhysicalMergeTop final : public PhysicalOperator {
public:
```

[↑ Back to docs](physical_merge_top_cppm_docs.md)

### `PhysicalOperator`

```

export class PhysicalMergeTop final : public PhysicalOperator {
public:
```

[↑ Back to docs](physical_merge_top_cppm_docs.md)

### `PhysicalOperatorType`

```
                              std::shared_ptr<std::vector<LoadMeta>> load_metas)
        : PhysicalOperator(PhysicalOperatorType::kMergeTop, std::move...
```

[↑ Back to docs](physical_merge_top_cppm_docs.md)

### `permissions`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](physical_merge_top_cppm_docs.md)

### `physical_merge_top`

```

export module infinity_core:physical_merge_top;

```

[↑ Back to docs](physical_merge_top_cppm_docs.md)

### `physical_operator`

```
import :expression_state;
import :physical_operator;
import :physical_operator_type;
```

[↑ Back to docs](physical_merge_top_cppm_docs.md)

### `physical_operator_type`

```
import :physical_operator;
import :physical_operator_type;
import :base_expression;
```

[↑ Back to docs](physical_merge_top_cppm_docs.md)

### `physical_top`

```
import :base_table_ref;
import :physical_top;

```

[↑ Back to docs](physical_merge_top_cppm_docs.md)

### `pipeline`

```
    // for InputLoad
    // necessary because MergeTop may be the first operator in a pipeline
    void FillingTableRefs(std::unordered_map<size_t, st...
```

[↑ Back to docs](physical_merge_top_cppm_docs.md)

### `prefer_left_function_`

```
    std::vector<std::shared_ptr<BaseExpression>> sort_expressions_; // expressions to sort
    CompareTwoRowAndPreferLeft prefer_left_function_;      ...
```

[↑ Back to docs](physical_merge_top_cppm_docs.md)

### `private`

```

private:
    std::shared_ptr<BaseTableRef> base_table_ref_;                  // necessary for InputLoad
```

[↑ Back to docs](physical_merge_top_cppm_docs.md)

### `public`

```

export class PhysicalMergeTop final : public PhysicalOperator {
public:
```

[↑ Back to docs](physical_merge_top_cppm_docs.md)


## Q

### `QueryContext`

```

    void Init(QueryContext *query_context) override;

```

[↑ Back to docs](physical_merge_top_cppm_docs.md)

### `query_context`

```

import :query_context;
import :operator_state;
```

[↑ Back to docs](physical_merge_top_cppm_docs.md)


## R

### `required`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](physical_merge_top_cppm_docs.md)

### `reserved`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](physical_merge_top_cppm_docs.md)

### `return`

```
    inline std::shared_ptr<std::vector<std::string>> GetOutputNames() const final {
        return PhysicalCommonFunctionUsingLoadMeta::GetOutputNames...
```

[↑ Back to docs](physical_merge_top_cppm_docs.md)

### `rights`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](physical_merge_top_cppm_docs.md)


## S

### `See`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](physical_merge_top_cppm_docs.md)

### `select_statement`

```
import internal_types;
import select_statement;
import data_type;
```

[↑ Back to docs](physical_merge_top_cppm_docs.md)

### `shared_ptr`

```
    explicit PhysicalMergeTop(u64 id,
                              std::shared_ptr<BaseTableRef> base_table_ref,
                              std::u...
```

[↑ Back to docs](physical_merge_top_cppm_docs.md)

### `size_t`

```

    size_t TaskletCount() override { return left_->TaskletCount(); }

```

[↑ Back to docs](physical_merge_top_cppm_docs.md)

### `software`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](physical_merge_top_cppm_docs.md)

### `sort`

```
                              u32 offset,
                              std::vector<std::shared_ptr<BaseExpression>> sort_expressions,
               ...
```

[↑ Back to docs](physical_merge_top_cppm_docs.md)

### `sort_expr_count_`

```
    u32 offset_{};                                                  // offset value
    u32 sort_expr_count_{};                                       ...
```

[↑ Back to docs](physical_merge_top_cppm_docs.md)

### `sort_expressions`

```
                              u32 offset,
                              std::vector<std::shared_ptr<BaseExpression>> sort_expressions,
               ...
```

[↑ Back to docs](physical_merge_top_cppm_docs.md)

### `sort_expressions_`

```
        : PhysicalOperator(PhysicalOperatorType::kMergeTop, std::move(left), nullptr, id, load_metas), base_table_ref_(std::move(base_table_ref)),
   ...
```

[↑ Back to docs](physical_merge_top_cppm_docs.md)

### `specific`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](physical_merge_top_cppm_docs.md)

### `std`

```
    explicit PhysicalMergeTop(u64 id,
                              std::shared_ptr<BaseTableRef> base_table_ref,
                              std::u...
```

[↑ Back to docs](physical_merge_top_cppm_docs.md)

### `string`

```

    inline std::shared_ptr<std::vector<std::string>> GetOutputNames() const final {
        return PhysicalCommonFunctionUsingLoadMeta::GetOutputName...
```

[↑ Back to docs](physical_merge_top_cppm_docs.md)


## T

### `TaskletCount`

```

    size_t TaskletCount() override { return left_->TaskletCount(); }

```

[↑ Back to docs](physical_merge_top_cppm_docs.md)

### `table_index_`

```
    void FillingTableRefs(std::unordered_map<size_t, std::shared_ptr<BaseTableRef>> &table_refs) override {
        table_refs.insert({base_table_ref_...
```

[↑ Back to docs](physical_merge_top_cppm_docs.md)

### `table_refs`

```
    // necessary because MergeTop may be the first operator in a pipeline
    void FillingTableRefs(std::unordered_map<size_t, std::shared_ptr<BaseTab...
```

[↑ Back to docs](physical_merge_top_cppm_docs.md)

### `the`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](physical_merge_top_cppm_docs.md)

### `this`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](physical_merge_top_cppm_docs.md)


## U

### `Unless`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](physical_merge_top_cppm_docs.md)

### `u32`

```
                              std::unique_ptr<PhysicalOperator> left,
                              u32 limit,
                              u32 offse...
```

[↑ Back to docs](physical_merge_top_cppm_docs.md)

### `u64`

```
public:
    explicit PhysicalMergeTop(u64 id,
                              std::shared_ptr<BaseTableRef> base_table_ref,
```

[↑ Back to docs](physical_merge_top_cppm_docs.md)

### `under`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](physical_merge_top_cppm_docs.md)

### `unique_ptr`

```
                              std::shared_ptr<BaseTableRef> base_table_ref,
                              std::unique_ptr<PhysicalOperator> left,
    ...
```

[↑ Back to docs](physical_merge_top_cppm_docs.md)

### `unordered_map`

```
    // necessary because MergeTop may be the first operator in a pipeline
    void FillingTableRefs(std::unordered_map<size_t, std::shared_ptr<BaseTab...
```

[↑ Back to docs](physical_merge_top_cppm_docs.md)

### `use`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](physical_merge_top_cppm_docs.md)


## V

### `Version`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](physical_merge_top_cppm_docs.md)

### `value`

```
    std::shared_ptr<BaseTableRef> base_table_ref_;                  // necessary for InputLoad
    u32 limit_{};                                      ...
```

[↑ Back to docs](physical_merge_top_cppm_docs.md)

### `vector`

```
                              u32 offset,
                              std::vector<std::shared_ptr<BaseExpression>> sort_expressions,
               ...
```

[↑ Back to docs](physical_merge_top_cppm_docs.md)

### `void`

```

    void Init(QueryContext *query_context) override;

```

[↑ Back to docs](physical_merge_top_cppm_docs.md)


## W

### `WARRANTIES`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](physical_merge_top_cppm_docs.md)

### `WITHOUT`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](physical_merge_top_cppm_docs.md)

### `with`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](physical_merge_top_cppm_docs.md)

### `writing`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](physical_merge_top_cppm_docs.md)

### `www`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](physical_merge_top_cppm_docs.md)


## Y

### `You`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](physical_merge_top_cppm_docs.md)

### `you`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](physical_merge_top_cppm_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
