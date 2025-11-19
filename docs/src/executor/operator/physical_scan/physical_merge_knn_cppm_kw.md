# Keywords Index: physical_merge_knn.cppm

**Source:** `src/executor/operator/physical_scan/physical_merge_knn.cppm`
**Total Keywords:** 129

---


## A

### `ANY`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](physical_merge_knn_cppm_docs.md)

### `All`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](physical_merge_knn_cppm_docs.md)

### `Apache`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](physical_merge_knn_cppm_docs.md)

### `agreed`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](physical_merge_knn_cppm_docs.md)

### `and`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](physical_merge_knn_cppm_docs.md)

### `apache`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](physical_merge_knn_cppm_docs.md)

### `applicable`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](physical_merge_knn_cppm_docs.md)


## B

### `BASIS`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](physical_merge_knn_cppm_docs.md)

### `BaseExpression`

```
                              std::shared_ptr<KnnExpression> knn_expr,
                              std::shared_ptr<BaseExpression> filter_expression...
```

[↑ Back to docs](physical_merge_knn_cppm_docs.md)

### `BaseTableRef`

```
    explicit PhysicalMergeKnn(u64 id,
                              std::shared_ptr<BaseTableRef> table_ref,
                              std::unique...
```

[↑ Back to docs](physical_merge_knn_cppm_docs.md)

### `base_expression`

```
import :physical_operator_type;
import :base_expression;
import :data_table;
```

[↑ Back to docs](physical_merge_knn_cppm_docs.md)

### `base_table_ref`

```
import :data_table;
import :base_table_ref;
import :load_meta;
```

[↑ Back to docs](physical_merge_knn_cppm_docs.md)

### `bool`

```
                              std::shared_ptr<std::vector<LoadMeta>> load_metas,
                              bool cache_result)
        : PhysicalSc...
```

[↑ Back to docs](physical_merge_knn_cppm_docs.md)


## C

### `CONDITIONS`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](physical_merge_knn_cppm_docs.md)

### `Copyright`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](physical_merge_knn_cppm_docs.md)

### `cache_result`

```
                              std::shared_ptr<std::vector<LoadMeta>> load_metas,
                              bool cache_result)
        : PhysicalSc...
```

[↑ Back to docs](physical_merge_knn_cppm_docs.md)

### `class`

```

export class PhysicalMergeKnn final : public PhysicalScanBase {
public:
```

[↑ Back to docs](physical_merge_knn_cppm_docs.md)

### `compliance`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](physical_merge_knn_cppm_docs.md)

### `const`

```

    inline std::shared_ptr<std::vector<std::string>> GetOutputNames() const final { return output_names_; }

```

[↑ Back to docs](physical_merge_knn_cppm_docs.md)

### `copy`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](physical_merge_knn_cppm_docs.md)


## D

### `DataType`

```
                              std::shared_ptr<std::vector<std::string>> output_names,
                              std::shared_ptr<std::vector<std::s...
```

[↑ Back to docs](physical_merge_knn_cppm_docs.md)

### `data_table`

```
import :base_expression;
import :data_table;
import :base_table_ref;
```

[↑ Back to docs](physical_merge_knn_cppm_docs.md)

### `data_type`

```
import internal_types;
import data_type;

```

[↑ Back to docs](physical_merge_knn_cppm_docs.md)

### `default`

```

    ~PhysicalMergeKnn() override = default;

```

[↑ Back to docs](physical_merge_knn_cppm_docs.md)

### `distributed`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](physical_merge_knn_cppm_docs.md)


## E

### `Execute`

```

    bool Execute(QueryContext *query_context, OperatorState *operator_state) final;

```

[↑ Back to docs](physical_merge_knn_cppm_docs.md)

### `ExecuteInner`

```
    template <typename T, template <typename, typename> typename C>
    void ExecuteInner(QueryContext *query_context, MergeKnnOperatorState *operator...
```

[↑ Back to docs](physical_merge_knn_cppm_docs.md)

### `either`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](physical_merge_knn_cppm_docs.md)

### `except`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](physical_merge_knn_cppm_docs.md)

### `explicit`

```
public:
    explicit PhysicalMergeKnn(u64 id,
                              std::shared_ptr<BaseTableRef> table_ref,
```

[↑ Back to docs](physical_merge_knn_cppm_docs.md)

### `export`

```

export module infinity_core:physical_merge_knn;

```

[↑ Back to docs](physical_merge_knn_cppm_docs.md)

### `express`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](physical_merge_knn_cppm_docs.md)


## F

### `file`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](physical_merge_knn_cppm_docs.md)

### `filter_expression`

```
                              std::shared_ptr<KnnExpression> knn_expr,
                              std::shared_ptr<BaseExpression> filter_expression...
```

[↑ Back to docs](physical_merge_knn_cppm_docs.md)

### `filter_expression_`

```
          output_names_(std::move(output_names)), output_types_(std::move(output_types)), knn_expression_(std::move(knn_expr)),
          filter_expre...
```

[↑ Back to docs](physical_merge_knn_cppm_docs.md)

### `final`

```

export class PhysicalMergeKnn final : public PhysicalScanBase {
public:
```

[↑ Back to docs](physical_merge_knn_cppm_docs.md)

### `for`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](physical_merge_knn_cppm_docs.md)


## G

### `GetOutputNames`

```

    inline std::shared_ptr<std::vector<std::string>> GetOutputNames() const final { return output_names_; }

```

[↑ Back to docs](physical_merge_knn_cppm_docs.md)

### `GetOutputTypes`

```

    inline std::shared_ptr<std::vector<std::shared_ptr<DataType>>> GetOutputTypes() const final { return output_types_; }

```

[↑ Back to docs](physical_merge_knn_cppm_docs.md)

### `governing`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](physical_merge_knn_cppm_docs.md)


## H

### `https`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](physical_merge_knn_cppm_docs.md)


## I

### `Inc`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](physical_merge_knn_cppm_docs.md)

### `InfiniFlow`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](physical_merge_knn_cppm_docs.md)

### `Init`

```

    void Init(QueryContext *query_context) override;

```

[↑ Back to docs](physical_merge_knn_cppm_docs.md)

### `IsKnnMinHeap`

```

    inline bool IsKnnMinHeap() const { return knn_expression_->IsKnnMinHeap(); }

```

[↑ Back to docs](physical_merge_knn_cppm_docs.md)

### `implied`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](physical_merge_knn_cppm_docs.md)

### `import`

```

import :query_context;
import :operator_state;
```

[↑ Back to docs](physical_merge_knn_cppm_docs.md)

### `infinity`

```

export module infinity_core:physical_merge_knn;

```

[↑ Back to docs](physical_merge_knn_cppm_docs.md)

### `infinity_core`

```

export module infinity_core:physical_merge_knn;

```

[↑ Back to docs](physical_merge_knn_cppm_docs.md)

### `infinity_exception`

```
import :knn_expression;
import :infinity_exception;
import :logger;
```

[↑ Back to docs](physical_merge_knn_cppm_docs.md)

### `inline`

```

    inline std::shared_ptr<std::vector<std::string>> GetOutputNames() const final { return output_names_; }

```

[↑ Back to docs](physical_merge_knn_cppm_docs.md)

### `internal_types`

```

import internal_types;
import data_type;
```

[↑ Back to docs](physical_merge_knn_cppm_docs.md)


## K

### `KIND`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](physical_merge_knn_cppm_docs.md)

### `KnnExpression`

```
                              std::shared_ptr<std::vector<std::shared_ptr<DataType>>> output_types,
                              std::shared_ptr<KnnE...
```

[↑ Back to docs](physical_merge_knn_cppm_docs.md)

### `knn_expr`

```
import :load_meta;
import :knn_expression;
import :infinity_exception;
```

[↑ Back to docs](physical_merge_knn_cppm_docs.md)

### `knn_expression`

```
import :load_meta;
import :knn_expression;
import :infinity_exception;
```

[↑ Back to docs](physical_merge_knn_cppm_docs.md)

### `knn_expression_`

```
        : PhysicalScanBase(id, PhysicalOperatorType::kMergeKnn, std::move(left), nullptr, knn_table_index, table_ref, load_metas, cache_result),
     ...
```

[↑ Back to docs](physical_merge_knn_cppm_docs.md)

### `knn_table_index`

```
                              std::shared_ptr<BaseExpression> filter_expression,
                              u64 knn_table_index,
                  ...
```

[↑ Back to docs](physical_merge_knn_cppm_docs.md)


## L

### `LICENSE`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](physical_merge_knn_cppm_docs.md)

### `License`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](physical_merge_knn_cppm_docs.md)

### `Licensed`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](physical_merge_knn_cppm_docs.md)

### `LoadMeta`

```
                              u64 knn_table_index,
                              std::shared_ptr<std::vector<LoadMeta>> load_metas,
                  ...
```

[↑ Back to docs](physical_merge_knn_cppm_docs.md)

### `language`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](physical_merge_knn_cppm_docs.md)

### `law`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](physical_merge_knn_cppm_docs.md)

### `left`

```
                              std::shared_ptr<BaseTableRef> table_ref,
                              std::unique_ptr<PhysicalOperator> left,
         ...
```

[↑ Back to docs](physical_merge_knn_cppm_docs.md)

### `licenses`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](physical_merge_knn_cppm_docs.md)

### `limitations`

```
// See the License for the specific language governing permissions and
// limitations under the License.

```

[↑ Back to docs](physical_merge_knn_cppm_docs.md)

### `load_meta`

```
import :base_table_ref;
import :load_meta;
import :knn_expression;
```

[↑ Back to docs](physical_merge_knn_cppm_docs.md)

### `load_metas`

```
                              u64 knn_table_index,
                              std::shared_ptr<std::vector<LoadMeta>> load_metas,
                  ...
```

[↑ Back to docs](physical_merge_knn_cppm_docs.md)

### `logger`

```
import :infinity_exception;
import :logger;
import :physical_scan_base;
```

[↑ Back to docs](physical_merge_knn_cppm_docs.md)


## M

### `MergeKnnOperatorState`

```
    template <typename T, template <typename, typename> typename C>
    void ExecuteInner(QueryContext *query_context, MergeKnnOperatorState *operator...
```

[↑ Back to docs](physical_merge_knn_cppm_docs.md)

### `may`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](physical_merge_knn_cppm_docs.md)

### `module`

```

export module infinity_core:physical_merge_knn;

```

[↑ Back to docs](physical_merge_knn_cppm_docs.md)

### `move`

```
                              bool cache_result)
        : PhysicalScanBase(id, PhysicalOperatorType::kMergeKnn, std::move(left), nullptr, knn_table_i...
```

[↑ Back to docs](physical_merge_knn_cppm_docs.md)


## N

### `namespace`

```

namespace infinity {

```

[↑ Back to docs](physical_merge_knn_cppm_docs.md)

### `not`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](physical_merge_knn_cppm_docs.md)

### `nullptr`

```
                              bool cache_result)
        : PhysicalScanBase(id, PhysicalOperatorType::kMergeKnn, std::move(left), nullptr, knn_table_i...
```

[↑ Back to docs](physical_merge_knn_cppm_docs.md)


## O

### `OperatorState`

```

    bool Execute(QueryContext *query_context, OperatorState *operator_state) final;

```

[↑ Back to docs](physical_merge_knn_cppm_docs.md)

### `obtain`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](physical_merge_knn_cppm_docs.md)

### `operator_state`

```
import :query_context;
import :operator_state;
import :physical_operator;
```

[↑ Back to docs](physical_merge_knn_cppm_docs.md)

### `org`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](physical_merge_knn_cppm_docs.md)

### `output_names`

```
                              std::unique_ptr<PhysicalOperator> left,
                              std::shared_ptr<std::vector<std::string>> output_n...
```

[↑ Back to docs](physical_merge_knn_cppm_docs.md)

### `output_names_`

```
        : PhysicalScanBase(id, PhysicalOperatorType::kMergeKnn, std::move(left), nullptr, knn_table_index, table_ref, load_metas, cache_result),
     ...
```

[↑ Back to docs](physical_merge_knn_cppm_docs.md)

### `output_types`

```
                              std::shared_ptr<std::vector<std::string>> output_names,
                              std::shared_ptr<std::vector<std::s...
```

[↑ Back to docs](physical_merge_knn_cppm_docs.md)

### `output_types_`

```
        : PhysicalScanBase(id, PhysicalOperatorType::kMergeKnn, std::move(left), nullptr, knn_table_index, table_ref, load_metas, cache_result),
     ...
```

[↑ Back to docs](physical_merge_knn_cppm_docs.md)

### `override`

```

    ~PhysicalMergeKnn() override = default;

```

[↑ Back to docs](physical_merge_knn_cppm_docs.md)


## P

### `PhysicalMergeKnn`

```

export class PhysicalMergeKnn final : public PhysicalScanBase {
public:
```

[↑ Back to docs](physical_merge_knn_cppm_docs.md)

### `PhysicalOperator`

```
                              std::shared_ptr<BaseTableRef> table_ref,
                              std::unique_ptr<PhysicalOperator> left,
         ...
```

[↑ Back to docs](physical_merge_knn_cppm_docs.md)

### `PhysicalOperatorType`

```
                              bool cache_result)
        : PhysicalScanBase(id, PhysicalOperatorType::kMergeKnn, std::move(left), nullptr, knn_table_i...
```

[↑ Back to docs](physical_merge_knn_cppm_docs.md)

### `PhysicalScanBase`

```

export class PhysicalMergeKnn final : public PhysicalScanBase {
public:
```

[↑ Back to docs](physical_merge_knn_cppm_docs.md)

### `permissions`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](physical_merge_knn_cppm_docs.md)

### `physical_merge_knn`

```

export module infinity_core:physical_merge_knn;

```

[↑ Back to docs](physical_merge_knn_cppm_docs.md)

### `physical_operator`

```
import :operator_state;
import :physical_operator;
import :physical_operator_type;
```

[↑ Back to docs](physical_merge_knn_cppm_docs.md)

### `physical_operator_type`

```
import :physical_operator;
import :physical_operator_type;
import :base_expression;
```

[↑ Back to docs](physical_merge_knn_cppm_docs.md)

### `physical_scan_base`

```
import :logger;
import :physical_scan_base;

```

[↑ Back to docs](physical_merge_knn_cppm_docs.md)

### `private`

```

private:
    template <typename T, template <typename, typename> typename C>
```

[↑ Back to docs](physical_merge_knn_cppm_docs.md)

### `public`

```

export class PhysicalMergeKnn final : public PhysicalScanBase {
public:
```

[↑ Back to docs](physical_merge_knn_cppm_docs.md)


## Q

### `QueryContext`

```

    void Init(QueryContext *query_context) override;

```

[↑ Back to docs](physical_merge_knn_cppm_docs.md)

### `query_context`

```

import :query_context;
import :operator_state;
```

[↑ Back to docs](physical_merge_knn_cppm_docs.md)


## R

### `required`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](physical_merge_knn_cppm_docs.md)

### `reserved`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](physical_merge_knn_cppm_docs.md)

### `return`

```

    inline std::shared_ptr<std::vector<std::string>> GetOutputNames() const final { return output_names_; }

```

[↑ Back to docs](physical_merge_knn_cppm_docs.md)

### `rights`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](physical_merge_knn_cppm_docs.md)


## S

### `See`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](physical_merge_knn_cppm_docs.md)

### `shared_ptr`

```
    explicit PhysicalMergeKnn(u64 id,
                              std::shared_ptr<BaseTableRef> table_ref,
                              std::unique...
```

[↑ Back to docs](physical_merge_knn_cppm_docs.md)

### `software`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](physical_merge_knn_cppm_docs.md)

### `specific`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](physical_merge_knn_cppm_docs.md)

### `std`

```
    explicit PhysicalMergeKnn(u64 id,
                              std::shared_ptr<BaseTableRef> table_ref,
                              std::unique...
```

[↑ Back to docs](physical_merge_knn_cppm_docs.md)

### `string`

```
                              std::unique_ptr<PhysicalOperator> left,
                              std::shared_ptr<std::vector<std::string>> output_n...
```

[↑ Back to docs](physical_merge_knn_cppm_docs.md)


## T

### `table_ref`

```
import :data_table;
import :base_table_ref;
import :load_meta;
```

[↑ Back to docs](physical_merge_knn_cppm_docs.md)

### `template`

```
private:
    template <typename T, template <typename, typename> typename C>
    void ExecuteInner(QueryContext *query_context, MergeKnnOperatorState ...
```

[↑ Back to docs](physical_merge_knn_cppm_docs.md)

### `the`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](physical_merge_knn_cppm_docs.md)

### `this`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](physical_merge_knn_cppm_docs.md)

### `typename`

```
private:
    template <typename T, template <typename, typename> typename C>
    void ExecuteInner(QueryContext *query_context, MergeKnnOperatorState ...
```

[↑ Back to docs](physical_merge_knn_cppm_docs.md)


## U

### `Unless`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](physical_merge_knn_cppm_docs.md)

### `u64`

```
public:
    explicit PhysicalMergeKnn(u64 id,
                              std::shared_ptr<BaseTableRef> table_ref,
```

[↑ Back to docs](physical_merge_knn_cppm_docs.md)

### `under`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](physical_merge_knn_cppm_docs.md)

### `unique_ptr`

```
                              std::shared_ptr<BaseTableRef> table_ref,
                              std::unique_ptr<PhysicalOperator> left,
         ...
```

[↑ Back to docs](physical_merge_knn_cppm_docs.md)

### `use`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](physical_merge_knn_cppm_docs.md)


## V

### `Version`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](physical_merge_knn_cppm_docs.md)

### `vector`

```
                              std::unique_ptr<PhysicalOperator> left,
                              std::shared_ptr<std::vector<std::string>> output_n...
```

[↑ Back to docs](physical_merge_knn_cppm_docs.md)

### `void`

```

    void Init(QueryContext *query_context) override;

```

[↑ Back to docs](physical_merge_knn_cppm_docs.md)


## W

### `WARRANTIES`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](physical_merge_knn_cppm_docs.md)

### `WITHOUT`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](physical_merge_knn_cppm_docs.md)

### `with`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](physical_merge_knn_cppm_docs.md)

### `writing`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](physical_merge_knn_cppm_docs.md)

### `www`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](physical_merge_knn_cppm_docs.md)


## Y

### `You`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](physical_merge_knn_cppm_docs.md)

### `you`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](physical_merge_knn_cppm_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
