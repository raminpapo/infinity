# Keywords Index: physical_merge_match_sparse.cppm

**Source:** `src/executor/operator/physical_scan/physical_merge_match_sparse.cppm`
**Total Keywords:** 119

---


## A

### `ANY`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](physical_merge_match_sparse_cppm_docs.md)

### `All`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](physical_merge_match_sparse_cppm_docs.md)

### `Apache`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](physical_merge_match_sparse_cppm_docs.md)

### `agreed`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](physical_merge_match_sparse_cppm_docs.md)

### `and`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](physical_merge_match_sparse_cppm_docs.md)

### `apache`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](physical_merge_match_sparse_cppm_docs.md)

### `applicable`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](physical_merge_match_sparse_cppm_docs.md)


## B

### `BASIS`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](physical_merge_match_sparse_cppm_docs.md)

### `BaseExpression`

```
                             std::shared_ptr<MatchSparseExpression> match_sparse_expr,
                             std::shared_ptr<BaseExpression> fi...
```

[↑ Back to docs](physical_merge_match_sparse_cppm_docs.md)

### `BaseTableRef`

```
                             u64 table_index,
                             std::shared_ptr<BaseTableRef> base_table_ref,
                             ...
```

[↑ Back to docs](physical_merge_match_sparse_cppm_docs.md)

### `base_expression`

```
import :physical_scan_base;
import :base_expression;

```

[↑ Back to docs](physical_merge_match_sparse_cppm_docs.md)

### `base_table_ref`

```
import :match_sparse_expression;
import :base_table_ref;
import :physical_scan_base;
```

[↑ Back to docs](physical_merge_match_sparse_cppm_docs.md)

### `bool`

```
                             std::shared_ptr<std::vector<LoadMeta>> load_metas,
                             bool cache_result);

```

[↑ Back to docs](physical_merge_match_sparse_cppm_docs.md)


## C

### `CONDITIONS`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](physical_merge_match_sparse_cppm_docs.md)

### `Copyright`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](physical_merge_match_sparse_cppm_docs.md)

### `cache_result`

```
                             std::shared_ptr<std::vector<LoadMeta>> load_metas,
                             bool cache_result);

```

[↑ Back to docs](physical_merge_match_sparse_cppm_docs.md)

### `class`

```

export class PhysicalMergeMatchSparse final : public PhysicalScanBase {
public:
```

[↑ Back to docs](physical_merge_match_sparse_cppm_docs.md)

### `compliance`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](physical_merge_match_sparse_cppm_docs.md)

### `const`

```

    std::shared_ptr<std::vector<std::string>> GetOutputNames() const override { return PhysicalCommonFunctionUsingLoadMeta::GetOutputNames(*this); }

```

[↑ Back to docs](physical_merge_match_sparse_cppm_docs.md)

### `copy`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](physical_merge_match_sparse_cppm_docs.md)


## D

### `DataType`

```

    std::shared_ptr<std::vector<std::shared_ptr<DataType>>> GetOutputTypes() const override {
        return PhysicalCommonFunctionUsingLoadMeta::Get...
```

[↑ Back to docs](physical_merge_match_sparse_cppm_docs.md)

### `data_type`

```

import data_type;
import match_sparse_expr;
```

[↑ Back to docs](physical_merge_match_sparse_cppm_docs.md)

### `distributed`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](physical_merge_match_sparse_cppm_docs.md)


## E

### `Execute`

```

    bool Execute(QueryContext *query_context, OperatorState *operator_state) override;

```

[↑ Back to docs](physical_merge_match_sparse_cppm_docs.md)

### `ExecuteInner`

```
    template <template <typename, typename> typename C>
    void ExecuteInner(QueryContext *query_context, MergeMatchSparseOperatorState *operator_sta...
```

[↑ Back to docs](physical_merge_match_sparse_cppm_docs.md)

### `either`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](physical_merge_match_sparse_cppm_docs.md)

### `except`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](physical_merge_match_sparse_cppm_docs.md)

### `export`

```

export module infinity_core:physical_merge_match_sparse;

```

[↑ Back to docs](physical_merge_match_sparse_cppm_docs.md)

### `express`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](physical_merge_match_sparse_cppm_docs.md)


## F

### `file`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](physical_merge_match_sparse_cppm_docs.md)

### `filter_expression`

```
                             std::shared_ptr<MatchSparseExpression> match_sparse_expr,
                             std::shared_ptr<BaseExpression> fi...
```

[↑ Back to docs](physical_merge_match_sparse_cppm_docs.md)

### `filter_expression_`

```

    const std::shared_ptr<BaseExpression> &filter_expression() const { return filter_expression_; }

```

[↑ Back to docs](physical_merge_match_sparse_cppm_docs.md)

### `final`

```

export class PhysicalMergeMatchSparse final : public PhysicalScanBase {
public:
```

[↑ Back to docs](physical_merge_match_sparse_cppm_docs.md)

### `for`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](physical_merge_match_sparse_cppm_docs.md)


## G

### `GetOutputNames`

```

    std::shared_ptr<std::vector<std::string>> GetOutputNames() const override { return PhysicalCommonFunctionUsingLoadMeta::GetOutputNames(*this); }

```

[↑ Back to docs](physical_merge_match_sparse_cppm_docs.md)

### `GetOutputTypes`

```

    std::shared_ptr<std::vector<std::shared_ptr<DataType>>> GetOutputTypes() const override {
        return PhysicalCommonFunctionUsingLoadMeta::Get...
```

[↑ Back to docs](physical_merge_match_sparse_cppm_docs.md)

### `GetTopN`

```

    i64 GetTopN() const { return match_sparse_expr_->topn_; }

```

[↑ Back to docs](physical_merge_match_sparse_cppm_docs.md)

### `governing`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](physical_merge_match_sparse_cppm_docs.md)


## H

### `https`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](physical_merge_match_sparse_cppm_docs.md)


## I

### `Inc`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](physical_merge_match_sparse_cppm_docs.md)

### `InfiniFlow`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](physical_merge_match_sparse_cppm_docs.md)

### `Init`

```

    void Init(QueryContext *query_context) override;

```

[↑ Back to docs](physical_merge_match_sparse_cppm_docs.md)

### `i64`

```

    i64 GetTopN() const { return match_sparse_expr_->topn_; }

```

[↑ Back to docs](physical_merge_match_sparse_cppm_docs.md)

### `implied`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](physical_merge_match_sparse_cppm_docs.md)

### `import`

```

import :query_context;
import :operator_state;
```

[↑ Back to docs](physical_merge_match_sparse_cppm_docs.md)

### `infinity`

```

export module infinity_core:physical_merge_match_sparse;

```

[↑ Back to docs](physical_merge_match_sparse_cppm_docs.md)

### `infinity_core`

```

export module infinity_core:physical_merge_match_sparse;

```

[↑ Back to docs](physical_merge_match_sparse_cppm_docs.md)


## K

### `KIND`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](physical_merge_match_sparse_cppm_docs.md)


## L

### `LICENSE`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](physical_merge_match_sparse_cppm_docs.md)

### `License`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](physical_merge_match_sparse_cppm_docs.md)

### `Licensed`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](physical_merge_match_sparse_cppm_docs.md)

### `LoadMeta`

```
namespace infinity {
struct LoadMeta;

```

[↑ Back to docs](physical_merge_match_sparse_cppm_docs.md)

### `language`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](physical_merge_match_sparse_cppm_docs.md)

### `law`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](physical_merge_match_sparse_cppm_docs.md)

### `left`

```
    PhysicalMergeMatchSparse(u64 id,
                             std::unique_ptr<PhysicalOperator> left,
                             u64 table_index...
```

[↑ Back to docs](physical_merge_match_sparse_cppm_docs.md)

### `licenses`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](physical_merge_match_sparse_cppm_docs.md)

### `limitations`

```
// See the License for the specific language governing permissions and
// limitations under the License.

```

[↑ Back to docs](physical_merge_match_sparse_cppm_docs.md)

### `load_metas`

```
                             std::shared_ptr<BaseExpression> filter_expression,
                             std::shared_ptr<std::vector<LoadMeta>> lo...
```

[↑ Back to docs](physical_merge_match_sparse_cppm_docs.md)


## M

### `MatchSparseExpression`

```
                             std::shared_ptr<BaseTableRef> base_table_ref,
                             std::shared_ptr<MatchSparseExpression> match_s...
```

[↑ Back to docs](physical_merge_match_sparse_cppm_docs.md)

### `MergeMatchSparseOperatorState`

```
    template <template <typename, typename> typename C>
    void ExecuteInner(QueryContext *query_context, MergeMatchSparseOperatorState *operator_sta...
```

[↑ Back to docs](physical_merge_match_sparse_cppm_docs.md)

### `match_sparse_expr`

```
import :physical_operator;
import :match_sparse_expression;
import :base_table_ref;
```

[↑ Back to docs](physical_merge_match_sparse_cppm_docs.md)

### `match_sparse_expr_`

```

    const std::shared_ptr<MatchSparseExpression> &match_sparse_expr() const { return match_sparse_expr_; }

```

[↑ Back to docs](physical_merge_match_sparse_cppm_docs.md)

### `match_sparse_expression`

```
import :physical_operator;
import :match_sparse_expression;
import :base_table_ref;
```

[↑ Back to docs](physical_merge_match_sparse_cppm_docs.md)

### `may`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](physical_merge_match_sparse_cppm_docs.md)

### `module`

```

export module infinity_core:physical_merge_match_sparse;

```

[↑ Back to docs](physical_merge_match_sparse_cppm_docs.md)


## N

### `namespace`

```

namespace infinity {
struct LoadMeta;
```

[↑ Back to docs](physical_merge_match_sparse_cppm_docs.md)

### `not`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](physical_merge_match_sparse_cppm_docs.md)


## O

### `OperatorState`

```

    bool Execute(QueryContext *query_context, OperatorState *operator_state) override;

```

[↑ Back to docs](physical_merge_match_sparse_cppm_docs.md)

### `obtain`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](physical_merge_match_sparse_cppm_docs.md)

### `operator_state`

```
import :query_context;
import :operator_state;
import :physical_operator;
```

[↑ Back to docs](physical_merge_match_sparse_cppm_docs.md)

### `org`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](physical_merge_match_sparse_cppm_docs.md)

### `override`

```

    void Init(QueryContext *query_context) override;

```

[↑ Back to docs](physical_merge_match_sparse_cppm_docs.md)


## P

### `PhysicalCommonFunctionUsingLoadMeta`

```

    std::shared_ptr<std::vector<std::string>> GetOutputNames() const override { return PhysicalCommonFunctionUsingLoadMeta::GetOutputNames(*this); }

```

[↑ Back to docs](physical_merge_match_sparse_cppm_docs.md)

### `PhysicalMergeMatchSparse`

```

export class PhysicalMergeMatchSparse final : public PhysicalScanBase {
public:
```

[↑ Back to docs](physical_merge_match_sparse_cppm_docs.md)

### `PhysicalOperator`

```
    PhysicalMergeMatchSparse(u64 id,
                             std::unique_ptr<PhysicalOperator> left,
                             u64 table_index...
```

[↑ Back to docs](physical_merge_match_sparse_cppm_docs.md)

### `PhysicalScanBase`

```

export class PhysicalMergeMatchSparse final : public PhysicalScanBase {
public:
```

[↑ Back to docs](physical_merge_match_sparse_cppm_docs.md)

### `permissions`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](physical_merge_match_sparse_cppm_docs.md)

### `physical_merge_match_sparse`

```

export module infinity_core:physical_merge_match_sparse;

```

[↑ Back to docs](physical_merge_match_sparse_cppm_docs.md)

### `physical_operator`

```
import :operator_state;
import :physical_operator;
import :match_sparse_expression;
```

[↑ Back to docs](physical_merge_match_sparse_cppm_docs.md)

### `physical_scan_base`

```
import :base_table_ref;
import :physical_scan_base;
import :base_expression;
```

[↑ Back to docs](physical_merge_match_sparse_cppm_docs.md)

### `private`

```

private:
    template <template <typename, typename> typename C>
```

[↑ Back to docs](physical_merge_match_sparse_cppm_docs.md)

### `public`

```

export class PhysicalMergeMatchSparse final : public PhysicalScanBase {
public:
```

[↑ Back to docs](physical_merge_match_sparse_cppm_docs.md)


## Q

### `QueryContext`

```

    void Init(QueryContext *query_context) override;

```

[↑ Back to docs](physical_merge_match_sparse_cppm_docs.md)

### `query_context`

```

import :query_context;
import :operator_state;
```

[↑ Back to docs](physical_merge_match_sparse_cppm_docs.md)


## R

### `ResultType`

```

    template <typename ResultType, template <typename, typename> typename C>
    void ExecuteInner(QueryContext *query_context, MergeMatchSparseOpera...
```

[↑ Back to docs](physical_merge_match_sparse_cppm_docs.md)

### `required`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](physical_merge_match_sparse_cppm_docs.md)

### `reserved`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](physical_merge_match_sparse_cppm_docs.md)

### `return`

```

    std::shared_ptr<std::vector<std::string>> GetOutputNames() const override { return PhysicalCommonFunctionUsingLoadMeta::GetOutputNames(*this); }

```

[↑ Back to docs](physical_merge_match_sparse_cppm_docs.md)

### `rights`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](physical_merge_match_sparse_cppm_docs.md)


## S

### `See`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](physical_merge_match_sparse_cppm_docs.md)

### `shared_ptr`

```
                             u64 table_index,
                             std::shared_ptr<BaseTableRef> base_table_ref,
                             ...
```

[↑ Back to docs](physical_merge_match_sparse_cppm_docs.md)

### `size_t`

```

    size_t TaskletCount() override;

```

[↑ Back to docs](physical_merge_match_sparse_cppm_docs.md)

### `software`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](physical_merge_match_sparse_cppm_docs.md)

### `specific`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](physical_merge_match_sparse_cppm_docs.md)

### `std`

```
    PhysicalMergeMatchSparse(u64 id,
                             std::unique_ptr<PhysicalOperator> left,
                             u64 table_index...
```

[↑ Back to docs](physical_merge_match_sparse_cppm_docs.md)

### `string`

```

    std::shared_ptr<std::vector<std::string>> GetOutputNames() const override { return PhysicalCommonFunctionUsingLoadMeta::GetOutputNames(*this); }

```

[↑ Back to docs](physical_merge_match_sparse_cppm_docs.md)

### `struct`

```
namespace infinity {
struct LoadMeta;

```

[↑ Back to docs](physical_merge_match_sparse_cppm_docs.md)


## T

### `TaskletCount`

```

    size_t TaskletCount() override;

```

[↑ Back to docs](physical_merge_match_sparse_cppm_docs.md)

### `table_index`

```
                             std::unique_ptr<PhysicalOperator> left,
                             u64 table_index,
                             std::s...
```

[↑ Back to docs](physical_merge_match_sparse_cppm_docs.md)

### `template`

```
private:
    template <template <typename, typename> typename C>
    void ExecuteInner(QueryContext *query_context, MergeMatchSparseOperatorState *ope...
```

[↑ Back to docs](physical_merge_match_sparse_cppm_docs.md)

### `the`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](physical_merge_match_sparse_cppm_docs.md)

### `this`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](physical_merge_match_sparse_cppm_docs.md)

### `topn_`

```

    i64 GetTopN() const { return match_sparse_expr_->topn_; }

```

[↑ Back to docs](physical_merge_match_sparse_cppm_docs.md)

### `typename`

```
private:
    template <template <typename, typename> typename C>
    void ExecuteInner(QueryContext *query_context, MergeMatchSparseOperatorState *ope...
```

[↑ Back to docs](physical_merge_match_sparse_cppm_docs.md)


## U

### `Unless`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](physical_merge_match_sparse_cppm_docs.md)

### `u64`

```
public:
    PhysicalMergeMatchSparse(u64 id,
                             std::unique_ptr<PhysicalOperator> left,
```

[↑ Back to docs](physical_merge_match_sparse_cppm_docs.md)

### `under`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](physical_merge_match_sparse_cppm_docs.md)

### `unique_ptr`

```
    PhysicalMergeMatchSparse(u64 id,
                             std::unique_ptr<PhysicalOperator> left,
                             u64 table_index...
```

[↑ Back to docs](physical_merge_match_sparse_cppm_docs.md)

### `use`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](physical_merge_match_sparse_cppm_docs.md)


## V

### `Version`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](physical_merge_match_sparse_cppm_docs.md)

### `vector`

```
                             std::shared_ptr<BaseExpression> filter_expression,
                             std::shared_ptr<std::vector<LoadMeta>> lo...
```

[↑ Back to docs](physical_merge_match_sparse_cppm_docs.md)

### `void`

```

    void Init(QueryContext *query_context) override;

```

[↑ Back to docs](physical_merge_match_sparse_cppm_docs.md)


## W

### `WARRANTIES`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](physical_merge_match_sparse_cppm_docs.md)

### `WITHOUT`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](physical_merge_match_sparse_cppm_docs.md)

### `with`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](physical_merge_match_sparse_cppm_docs.md)

### `writing`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](physical_merge_match_sparse_cppm_docs.md)

### `www`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](physical_merge_match_sparse_cppm_docs.md)


## Y

### `You`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](physical_merge_match_sparse_cppm_docs.md)

### `you`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](physical_merge_match_sparse_cppm_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
