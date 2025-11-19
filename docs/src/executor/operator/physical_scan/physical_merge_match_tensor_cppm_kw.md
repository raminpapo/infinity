# Keywords Index: physical_merge_match_tensor.cppm

**Source:** `src/executor/operator/physical_scan/physical_merge_match_tensor.cppm`
**Total Keywords:** 142

---


## A

### `ANY`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](physical_merge_match_tensor_cppm_docs.md)

### `AddCache`

```
    void
    AddCache(QueryContext *query_context, ResultCacheManager *cache_mgr, const std::vector<std::unique_ptr<DataBlock>> &output_data_blocks) c...
```

[↑ Back to docs](physical_merge_match_tensor_cppm_docs.md)

### `All`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](physical_merge_match_tensor_cppm_docs.md)

### `Apache`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](physical_merge_match_tensor_cppm_docs.md)

### `agreed`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](physical_merge_match_tensor_cppm_docs.md)

### `alias_`

```

    [[nodiscard]] inline std::string TableAlias() const { return base_table_ref_->alias_; }

```

[↑ Back to docs](physical_merge_match_tensor_cppm_docs.md)

### `and`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](physical_merge_match_tensor_cppm_docs.md)

### `apache`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](physical_merge_match_tensor_cppm_docs.md)

### `applicable`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](physical_merge_match_tensor_cppm_docs.md)


## B

### `BASIS`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](physical_merge_match_tensor_cppm_docs.md)

### `BaseExpression`

```
                             std::shared_ptr<MatchTensorExpression> match_tensor_expr,
                             std::shared_ptr<BaseExpression> fi...
```

[↑ Back to docs](physical_merge_match_tensor_cppm_docs.md)

### `BaseTableRef`

```
                             u64 table_index,
                             std::shared_ptr<BaseTableRef> base_table_ref,
                             ...
```

[↑ Back to docs](physical_merge_match_tensor_cppm_docs.md)

### `base_expression`

```
import :base_table_ref;
import :base_expression;
import :logical_match_tensor_scan;
```

[↑ Back to docs](physical_merge_match_tensor_cppm_docs.md)

### `base_table_ref`

```
import :match_tensor_expression;
import :base_table_ref;
import :base_expression;
```

[↑ Back to docs](physical_merge_match_tensor_cppm_docs.md)

### `base_table_ref_`

```
    void FillingTableRefs(std::unordered_map<size_t, std::shared_ptr<BaseTableRef>> &table_refs) override {
        table_refs.insert({base_table_ref_...
```

[↑ Back to docs](physical_merge_match_tensor_cppm_docs.md)

### `bool`

```
                             std::shared_ptr<std::vector<LoadMeta>> load_metas,
                             bool cache_result);

```

[↑ Back to docs](physical_merge_match_tensor_cppm_docs.md)


## C

### `CONDITIONS`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](physical_merge_match_tensor_cppm_docs.md)

### `Copyright`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](physical_merge_match_tensor_cppm_docs.md)

### `cache_mgr`

```
    void
    AddCache(QueryContext *query_context, ResultCacheManager *cache_mgr, const std::vector<std::unique_ptr<DataBlock>> &output_data_blocks) c...
```

[↑ Back to docs](physical_merge_match_tensor_cppm_docs.md)

### `cache_result`

```
                             std::shared_ptr<std::vector<LoadMeta>> load_metas,
                             bool cache_result);

```

[↑ Back to docs](physical_merge_match_tensor_cppm_docs.md)

### `class`

```
struct LoadMeta;
class ResultCacheManager;
struct DataBlock;
```

[↑ Back to docs](physical_merge_match_tensor_cppm_docs.md)

### `compliance`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](physical_merge_match_tensor_cppm_docs.md)

### `const`

```
                             u32 topn,
                             const std::shared_ptr<MatchTensorScanIndexOptions> &index_options,
               ...
```

[↑ Back to docs](physical_merge_match_tensor_cppm_docs.md)

### `copy`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](physical_merge_match_tensor_cppm_docs.md)


## D

### `DataBlock`

```
class ResultCacheManager;
struct DataBlock;

```

[↑ Back to docs](physical_merge_match_tensor_cppm_docs.md)

### `DataType`

```

    std::shared_ptr<std::vector<std::shared_ptr<DataType>>> GetOutputTypes() const override {
        return PhysicalCommonFunctionUsingLoadMeta::Get...
```

[↑ Back to docs](physical_merge_match_tensor_cppm_docs.md)

### `data_type`

```

import data_type;

```

[↑ Back to docs](physical_merge_match_tensor_cppm_docs.md)

### `distributed`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](physical_merge_match_tensor_cppm_docs.md)


## E

### `Execute`

```

    bool Execute(QueryContext *query_context, OperatorState *operator_state) override;

```

[↑ Back to docs](physical_merge_match_tensor_cppm_docs.md)

### `ExecuteInner`

```

    void ExecuteInner(QueryContext *query_context, MergeMatchTensorOperatorState *operator_state) const;
};
```

[↑ Back to docs](physical_merge_match_tensor_cppm_docs.md)

### `either`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](physical_merge_match_tensor_cppm_docs.md)

### `except`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](physical_merge_match_tensor_cppm_docs.md)

### `export`

```

export module infinity_core:physical_merge_match_tensor;

```

[↑ Back to docs](physical_merge_match_tensor_cppm_docs.md)

### `express`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](physical_merge_match_tensor_cppm_docs.md)

### `extra`

```
    std::shared_ptr<BaseExpression> filter_expression_{};
    // extra options
    // inited by Init()
```

[↑ Back to docs](physical_merge_match_tensor_cppm_docs.md)


## F

### `FillingTableRefs`

```

    void FillingTableRefs(std::unordered_map<size_t, std::shared_ptr<BaseTableRef>> &table_refs) override {
        table_refs.insert({base_table_ref...
```

[↑ Back to docs](physical_merge_match_tensor_cppm_docs.md)

### `file`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](physical_merge_match_tensor_cppm_docs.md)

### `filter_expression`

```
                             std::shared_ptr<MatchTensorExpression> match_tensor_expr,
                             std::shared_ptr<BaseExpression> fi...
```

[↑ Back to docs](physical_merge_match_tensor_cppm_docs.md)

### `filter_expression_`

```

    [[nodiscard]] inline const std::shared_ptr<BaseExpression> &filter_expression() const { return filter_expression_; }

```

[↑ Back to docs](physical_merge_match_tensor_cppm_docs.md)

### `final`

```

export class PhysicalMergeMatchTensor final : public PhysicalOperator {
public:
```

[↑ Back to docs](physical_merge_match_tensor_cppm_docs.md)

### `for`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](physical_merge_match_tensor_cppm_docs.md)


## G

### `GetOutputNames`

```

    std::shared_ptr<std::vector<std::string>> GetOutputNames() const override { return PhysicalCommonFunctionUsingLoadMeta::GetOutputNames(*this); }

```

[↑ Back to docs](physical_merge_match_tensor_cppm_docs.md)

### `GetOutputTypes`

```

    std::shared_ptr<std::vector<std::shared_ptr<DataType>>> GetOutputTypes() const override {
        return PhysicalCommonFunctionUsingLoadMeta::Get...
```

[↑ Back to docs](physical_merge_match_tensor_cppm_docs.md)

### `GetTopN`

```

    [[nodiscard]] inline u32 GetTopN() const { return topn_; }

```

[↑ Back to docs](physical_merge_match_tensor_cppm_docs.md)

### `get`

```

    [[nodiscard]] inline TableInfo *table_info() const { return base_table_ref_->table_info_.get(); }

```

[↑ Back to docs](physical_merge_match_tensor_cppm_docs.md)

### `governing`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](physical_merge_match_tensor_cppm_docs.md)


## H

### `https`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](physical_merge_match_tensor_cppm_docs.md)


## I

### `Inc`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](physical_merge_match_tensor_cppm_docs.md)

### `InfiniFlow`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](physical_merge_match_tensor_cppm_docs.md)

### `Init`

```

    void Init(QueryContext *query_context) override;

```

[↑ Back to docs](physical_merge_match_tensor_cppm_docs.md)

### `implied`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](physical_merge_match_tensor_cppm_docs.md)

### `import`

```

import :query_context;
import :operator_state;
```

[↑ Back to docs](physical_merge_match_tensor_cppm_docs.md)

### `index_options`

```
                             u32 topn,
                             const std::shared_ptr<MatchTensorScanIndexOptions> &index_options,
               ...
```

[↑ Back to docs](physical_merge_match_tensor_cppm_docs.md)

### `index_options_`

```

    const std::shared_ptr<MatchTensorScanIndexOptions> &index_options() const { return index_options_; }

```

[↑ Back to docs](physical_merge_match_tensor_cppm_docs.md)

### `infinity`

```

export module infinity_core:physical_merge_match_tensor;

```

[↑ Back to docs](physical_merge_match_tensor_cppm_docs.md)

### `infinity_core`

```

export module infinity_core:physical_merge_match_tensor;

```

[↑ Back to docs](physical_merge_match_tensor_cppm_docs.md)

### `inited`

```
    // extra options
    // inited by Init()
    u32 topn_ = 0;
```

[↑ Back to docs](physical_merge_match_tensor_cppm_docs.md)

### `inline`

```

    [[nodiscard]] inline std::string TableAlias() const { return base_table_ref_->alias_; }

```

[↑ Back to docs](physical_merge_match_tensor_cppm_docs.md)

### `insert`

```
    void FillingTableRefs(std::unordered_map<size_t, std::shared_ptr<BaseTableRef>> &table_refs) override {
        table_refs.insert({base_table_ref_...
```

[↑ Back to docs](physical_merge_match_tensor_cppm_docs.md)


## K

### `KIND`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](physical_merge_match_tensor_cppm_docs.md)


## L

### `LICENSE`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](physical_merge_match_tensor_cppm_docs.md)

### `License`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](physical_merge_match_tensor_cppm_docs.md)

### `Licensed`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](physical_merge_match_tensor_cppm_docs.md)

### `LoadMeta`

```

struct LoadMeta;
class ResultCacheManager;
```

[↑ Back to docs](physical_merge_match_tensor_cppm_docs.md)

### `language`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](physical_merge_match_tensor_cppm_docs.md)

### `law`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](physical_merge_match_tensor_cppm_docs.md)

### `left`

```
    PhysicalMergeMatchTensor(u64 id,
                             std::unique_ptr<PhysicalOperator> left,
                             u64 table_index...
```

[↑ Back to docs](physical_merge_match_tensor_cppm_docs.md)

### `licenses`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](physical_merge_match_tensor_cppm_docs.md)

### `limitations`

```
// See the License for the specific language governing permissions and
// limitations under the License.

```

[↑ Back to docs](physical_merge_match_tensor_cppm_docs.md)

### `load_metas`

```
                             const std::shared_ptr<MatchTensorScanIndexOptions> &index_options,
                             std::shared_ptr<std::vect...
```

[↑ Back to docs](physical_merge_match_tensor_cppm_docs.md)

### `logical_match_tensor_scan`

```
import :base_expression;
import :logical_match_tensor_scan;

```

[↑ Back to docs](physical_merge_match_tensor_cppm_docs.md)


## M

### `MatchTensorExpression`

```
                             std::shared_ptr<BaseTableRef> base_table_ref,
                             std::shared_ptr<MatchTensorExpression> match_t...
```

[↑ Back to docs](physical_merge_match_tensor_cppm_docs.md)

### `MatchTensorScanIndexOptions`

```
                             u32 topn,
                             const std::shared_ptr<MatchTensorScanIndexOptions> &index_options,
               ...
```

[↑ Back to docs](physical_merge_match_tensor_cppm_docs.md)

### `MergeMatchTensorOperatorState`

```

    void ExecuteInner(QueryContext *query_context, MergeMatchTensorOperatorState *operator_state) const;
};
```

[↑ Back to docs](physical_merge_match_tensor_cppm_docs.md)

### `match_tensor_expr`

```
import :meta_info;
import :match_tensor_expression;
import :base_table_ref;
```

[↑ Back to docs](physical_merge_match_tensor_cppm_docs.md)

### `match_tensor_expr_`

```

    [[nodiscard]] inline const std::shared_ptr<MatchTensorExpression> &match_tensor_expr() const { return match_tensor_expr_; }

```

[↑ Back to docs](physical_merge_match_tensor_cppm_docs.md)

### `match_tensor_expression`

```
import :meta_info;
import :match_tensor_expression;
import :base_table_ref;
```

[↑ Back to docs](physical_merge_match_tensor_cppm_docs.md)

### `may`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](physical_merge_match_tensor_cppm_docs.md)

### `meta_info`

```
import :physical_operator;
import :meta_info;
import :match_tensor_expression;
```

[↑ Back to docs](physical_merge_match_tensor_cppm_docs.md)

### `module`

```

export module infinity_core:physical_merge_match_tensor;

```

[↑ Back to docs](physical_merge_match_tensor_cppm_docs.md)


## N

### `namespace`

```

namespace infinity {

```

[↑ Back to docs](physical_merge_match_tensor_cppm_docs.md)

### `nodiscard`

```

    [[nodiscard]] inline std::string TableAlias() const { return base_table_ref_->alias_; }

```

[↑ Back to docs](physical_merge_match_tensor_cppm_docs.md)

### `not`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](physical_merge_match_tensor_cppm_docs.md)


## O

### `OperatorState`

```

    bool Execute(QueryContext *query_context, OperatorState *operator_state) override;

```

[↑ Back to docs](physical_merge_match_tensor_cppm_docs.md)

### `obtain`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](physical_merge_match_tensor_cppm_docs.md)

### `operator_state`

```
import :query_context;
import :operator_state;
import :physical_operator;
```

[↑ Back to docs](physical_merge_match_tensor_cppm_docs.md)

### `options`

```
                             u32 topn,
                             const std::shared_ptr<MatchTensorScanIndexOptions> &index_options,
               ...
```

[↑ Back to docs](physical_merge_match_tensor_cppm_docs.md)

### `org`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](physical_merge_match_tensor_cppm_docs.md)

### `output_data_blocks`

```
    void
    AddCache(QueryContext *query_context, ResultCacheManager *cache_mgr, const std::vector<std::unique_ptr<DataBlock>> &output_data_blocks) c...
```

[↑ Back to docs](physical_merge_match_tensor_cppm_docs.md)

### `override`

```

    void Init(QueryContext *query_context) override;

```

[↑ Back to docs](physical_merge_match_tensor_cppm_docs.md)


## P

### `PhysicalCommonFunctionUsingLoadMeta`

```

    std::shared_ptr<std::vector<std::string>> GetOutputNames() const override { return PhysicalCommonFunctionUsingLoadMeta::GetOutputNames(*this); }

```

[↑ Back to docs](physical_merge_match_tensor_cppm_docs.md)

### `PhysicalMergeMatchTensor`

```

export class PhysicalMergeMatchTensor final : public PhysicalOperator {
public:
```

[↑ Back to docs](physical_merge_match_tensor_cppm_docs.md)

### `PhysicalOperator`

```

export class PhysicalMergeMatchTensor final : public PhysicalOperator {
public:
```

[↑ Back to docs](physical_merge_match_tensor_cppm_docs.md)

### `permissions`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](physical_merge_match_tensor_cppm_docs.md)

### `physical_merge_match_tensor`

```

export module infinity_core:physical_merge_match_tensor;

```

[↑ Back to docs](physical_merge_match_tensor_cppm_docs.md)

### `physical_operator`

```
import :operator_state;
import :physical_operator;
import :meta_info;
```

[↑ Back to docs](physical_merge_match_tensor_cppm_docs.md)

### `private`

```

private:
    u64 table_index_ = 0;
```

[↑ Back to docs](physical_merge_match_tensor_cppm_docs.md)

### `public`

```

export class PhysicalMergeMatchTensor final : public PhysicalOperator {
public:
```

[↑ Back to docs](physical_merge_match_tensor_cppm_docs.md)


## Q

### `QueryContext`

```

    void Init(QueryContext *query_context) override;

```

[↑ Back to docs](physical_merge_match_tensor_cppm_docs.md)

### `query_context`

```

import :query_context;
import :operator_state;
```

[↑ Back to docs](physical_merge_match_tensor_cppm_docs.md)


## R

### `ResultCacheManager`

```
struct LoadMeta;
class ResultCacheManager;
struct DataBlock;
```

[↑ Back to docs](physical_merge_match_tensor_cppm_docs.md)

### `required`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](physical_merge_match_tensor_cppm_docs.md)

### `reserved`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](physical_merge_match_tensor_cppm_docs.md)

### `return`

```

    std::shared_ptr<std::vector<std::string>> GetOutputNames() const override { return PhysicalCommonFunctionUsingLoadMeta::GetOutputNames(*this); }

```

[↑ Back to docs](physical_merge_match_tensor_cppm_docs.md)

### `rights`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](physical_merge_match_tensor_cppm_docs.md)


## S

### `See`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](physical_merge_match_tensor_cppm_docs.md)

### `shared_ptr`

```
                             u64 table_index,
                             std::shared_ptr<BaseTableRef> base_table_ref,
                             ...
```

[↑ Back to docs](physical_merge_match_tensor_cppm_docs.md)

### `size_t`

```

    size_t TaskletCount() override;

```

[↑ Back to docs](physical_merge_match_tensor_cppm_docs.md)

### `software`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](physical_merge_match_tensor_cppm_docs.md)

### `specific`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](physical_merge_match_tensor_cppm_docs.md)

### `std`

```
    PhysicalMergeMatchTensor(u64 id,
                             std::unique_ptr<PhysicalOperator> left,
                             u64 table_index...
```

[↑ Back to docs](physical_merge_match_tensor_cppm_docs.md)

### `string`

```

    std::shared_ptr<std::vector<std::string>> GetOutputNames() const override { return PhysicalCommonFunctionUsingLoadMeta::GetOutputNames(*this); }

```

[↑ Back to docs](physical_merge_match_tensor_cppm_docs.md)

### `struct`

```

struct LoadMeta;
class ResultCacheManager;
```

[↑ Back to docs](physical_merge_match_tensor_cppm_docs.md)


## T

### `TableAlias`

```

    [[nodiscard]] inline std::string TableAlias() const { return base_table_ref_->alias_; }

```

[↑ Back to docs](physical_merge_match_tensor_cppm_docs.md)

### `TableInfo`

```

    [[nodiscard]] inline TableInfo *table_info() const { return base_table_ref_->table_info_.get(); }

```

[↑ Back to docs](physical_merge_match_tensor_cppm_docs.md)

### `TaskletCount`

```

    size_t TaskletCount() override;

```

[↑ Back to docs](physical_merge_match_tensor_cppm_docs.md)

### `table_index`

```
                             std::unique_ptr<PhysicalOperator> left,
                             u64 table_index,
                             std::s...
```

[↑ Back to docs](physical_merge_match_tensor_cppm_docs.md)

### `table_index_`

```
    void FillingTableRefs(std::unordered_map<size_t, std::shared_ptr<BaseTableRef>> &table_refs) override {
        table_refs.insert({base_table_ref_...
```

[↑ Back to docs](physical_merge_match_tensor_cppm_docs.md)

### `table_info`

```

    [[nodiscard]] inline TableInfo *table_info() const { return base_table_ref_->table_info_.get(); }

```

[↑ Back to docs](physical_merge_match_tensor_cppm_docs.md)

### `table_info_`

```

    [[nodiscard]] inline TableInfo *table_info() const { return base_table_ref_->table_info_.get(); }

```

[↑ Back to docs](physical_merge_match_tensor_cppm_docs.md)

### `table_refs`

```

    void FillingTableRefs(std::unordered_map<size_t, std::shared_ptr<BaseTableRef>> &table_refs) override {
        table_refs.insert({base_table_ref...
```

[↑ Back to docs](physical_merge_match_tensor_cppm_docs.md)

### `the`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](physical_merge_match_tensor_cppm_docs.md)

### `this`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](physical_merge_match_tensor_cppm_docs.md)

### `topn`

```
                             std::shared_ptr<BaseExpression> filter_expression,
                             u32 topn,
                             co...
```

[↑ Back to docs](physical_merge_match_tensor_cppm_docs.md)

### `topn_`

```

    [[nodiscard]] inline u32 GetTopN() const { return topn_; }

```

[↑ Back to docs](physical_merge_match_tensor_cppm_docs.md)


## U

### `Unless`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](physical_merge_match_tensor_cppm_docs.md)

### `u32`

```
                             std::shared_ptr<BaseExpression> filter_expression,
                             u32 topn,
                             co...
```

[↑ Back to docs](physical_merge_match_tensor_cppm_docs.md)

### `u64`

```
public:
    PhysicalMergeMatchTensor(u64 id,
                             std::unique_ptr<PhysicalOperator> left,
```

[↑ Back to docs](physical_merge_match_tensor_cppm_docs.md)

### `under`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](physical_merge_match_tensor_cppm_docs.md)

### `unique_ptr`

```
    PhysicalMergeMatchTensor(u64 id,
                             std::unique_ptr<PhysicalOperator> left,
                             u64 table_index...
```

[↑ Back to docs](physical_merge_match_tensor_cppm_docs.md)

### `unordered_map`

```

    void FillingTableRefs(std::unordered_map<size_t, std::shared_ptr<BaseTableRef>> &table_refs) override {
        table_refs.insert({base_table_ref...
```

[↑ Back to docs](physical_merge_match_tensor_cppm_docs.md)

### `use`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](physical_merge_match_tensor_cppm_docs.md)


## V

### `Version`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](physical_merge_match_tensor_cppm_docs.md)

### `vector`

```
                             const std::shared_ptr<MatchTensorScanIndexOptions> &index_options,
                             std::shared_ptr<std::vect...
```

[↑ Back to docs](physical_merge_match_tensor_cppm_docs.md)

### `void`

```

    void Init(QueryContext *query_context) override;

```

[↑ Back to docs](physical_merge_match_tensor_cppm_docs.md)


## W

### `WARRANTIES`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](physical_merge_match_tensor_cppm_docs.md)

### `WITHOUT`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](physical_merge_match_tensor_cppm_docs.md)

### `with`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](physical_merge_match_tensor_cppm_docs.md)

### `writing`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](physical_merge_match_tensor_cppm_docs.md)

### `www`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](physical_merge_match_tensor_cppm_docs.md)


## Y

### `You`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](physical_merge_match_tensor_cppm_docs.md)

### `you`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](physical_merge_match_tensor_cppm_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
