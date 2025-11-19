# Keywords Index: physical_fusion.cppm

**Source:** `src/executor/operator/physical_fusion.cppm`
**Total Keywords:** 155

---


## A

### `ANY`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](physical_fusion_cppm_docs.md)

### `All`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](physical_fusion_cppm_docs.md)

### `Apache`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](physical_fusion_cppm_docs.md)

### `agreed`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](physical_fusion_cppm_docs.md)

### `and`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](physical_fusion_cppm_docs.md)

### `apache`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](physical_fusion_cppm_docs.md)

### `applicable`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](physical_fusion_cppm_docs.md)


## B

### `BASIS`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](physical_fusion_cppm_docs.md)

### `BaseTableRef`

```
    explicit PhysicalFusion(u64 id,
                            std::shared_ptr<BaseTableRef> base_table_ref,
                            std::unique_...
```

[↑ Back to docs](physical_fusion_cppm_docs.md)

### `base_table_ref`

```
import :physical_operator;
import :base_table_ref;
import :fusion_expression;
```

[↑ Back to docs](physical_fusion_cppm_docs.md)

### `base_table_ref_`

```
    void FillingTableRefs(std::unordered_map<size_t, std::shared_ptr<BaseTableRef>> &table_refs) override {
        table_refs.insert({base_table_ref_...
```

[↑ Back to docs](physical_fusion_cppm_docs.md)

### `bool`

```

    bool Execute(QueryContext *query_context, OperatorState *operator_state) override;

```

[↑ Back to docs](physical_fusion_cppm_docs.md)


## C

### `CONDITIONS`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](physical_fusion_cppm_docs.md)

### `Copyright`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](physical_fusion_cppm_docs.md)

### `can`

```
                            std::vector<std::unique_ptr<DataBlock>> &output_data_block_array) const;
    // MatchTensor may have multiple or single in...
```

[↑ Back to docs](physical_fusion_cppm_docs.md)

### `class`

```
// struct FusionOperatorState;
// class FusionExpression;
// struct DataBlock;
```

[↑ Back to docs](physical_fusion_cppm_docs.md)

### `compliance`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](physical_fusion_cppm_docs.md)

### `const`

```

    std::shared_ptr<std::vector<std::string>> GetOutputNames() const override { return output_names_; }

```

[↑ Back to docs](physical_fusion_cppm_docs.md)

### `copy`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](physical_fusion_cppm_docs.md)


## D

### `DataBlock`

```
// class FusionExpression;
// struct DataBlock;

```

[↑ Back to docs](physical_fusion_cppm_docs.md)

### `DataType`

```

    std::shared_ptr<std::vector<std::shared_ptr<DataType>>> GetOutputTypes() const override { return output_types_; }

```

[↑ Back to docs](physical_fusion_cppm_docs.md)

### `distributed`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](physical_fusion_cppm_docs.md)


## E

### `Execute`

```

    bool Execute(QueryContext *query_context, OperatorState *operator_state) override;

```

[↑ Back to docs](physical_fusion_cppm_docs.md)

### `ExecuteFirstOp`

```
private:
    bool ExecuteFirstOp(QueryContext *query_context, FusionOperatorState *fusion_operator_state) const;
    bool ExecuteNotFirstOp(QueryConte...
```

[↑ Back to docs](physical_fusion_cppm_docs.md)

### `ExecuteMatchTensor`

```
    // MatchTensor may have multiple or single input source, can be first or not first fusion op
    void ExecuteMatchTensor(QueryContext *query_conte...
```

[↑ Back to docs](physical_fusion_cppm_docs.md)

### `ExecuteNotFirstOp`

```
    bool ExecuteFirstOp(QueryContext *query_context, FusionOperatorState *fusion_operator_state) const;
    bool ExecuteNotFirstOp(QueryContext *query...
```

[↑ Back to docs](physical_fusion_cppm_docs.md)

### `ExecuteRRFWeighted`

```
    // RRF and WeightedSum have multiple input sources, must be first fusion op
    void ExecuteRRFWeighted(const std::map<u64, std::vector<std::uniqu...
```

[↑ Back to docs](physical_fusion_cppm_docs.md)

### `either`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](physical_fusion_cppm_docs.md)

### `enum`

```

export enum class FusionMethod { kRRF, kWeightedSum, kMatchTensor };

```

[↑ Back to docs](physical_fusion_cppm_docs.md)

### `except`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](physical_fusion_cppm_docs.md)

### `explicit`

```
public:
    explicit PhysicalFusion(u64 id,
                            std::shared_ptr<BaseTableRef> base_table_ref,
```

[↑ Back to docs](physical_fusion_cppm_docs.md)

### `export`

```

export module infinity_core:physical_fusion;

```

[↑ Back to docs](physical_fusion_cppm_docs.md)

### `express`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](physical_fusion_cppm_docs.md)


## F

### `FillingTableRefs`

```

    void FillingTableRefs(std::unordered_map<size_t, std::shared_ptr<BaseTableRef>> &table_refs) override {
        table_refs.insert({base_table_ref...
```

[↑ Back to docs](physical_fusion_cppm_docs.md)

### `FusionExpression`

```
// struct FusionOperatorState;
// class FusionExpression;
// struct DataBlock;
```

[↑ Back to docs](physical_fusion_cppm_docs.md)

### `FusionMethod`

```

export enum class FusionMethod { kRRF, kWeightedSum, kMatchTensor };

```

[↑ Back to docs](physical_fusion_cppm_docs.md)

### `FusionOperatorState`

```
namespace infinity {
// struct FusionOperatorState;
// class FusionExpression;
```

[↑ Back to docs](physical_fusion_cppm_docs.md)

### `file`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](physical_fusion_cppm_docs.md)

### `final`

```

export class PhysicalFusion final : public PhysicalOperator {
public:
```

[↑ Back to docs](physical_fusion_cppm_docs.md)

### `first`

```
    bool ExecuteNotFirstOp(QueryContext *query_context, OperatorState *operator_state) const;
    // RRF and WeightedSum have multiple input sources, ...
```

[↑ Back to docs](physical_fusion_cppm_docs.md)

### `float`

```
    u32 from_row_idx_;
    float score_ = 0.0f;
    MatchTensorRerankDoc(const RowID row_id, const u64 from_input_data_block_id, const u32 from_block_...
```

[↑ Back to docs](physical_fusion_cppm_docs.md)

### `for`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](physical_fusion_cppm_docs.md)

### `from_block_idx`

```
    u64 from_input_data_block_id_;
    u32 from_block_idx_;
    u32 from_row_idx_;
```

[↑ Back to docs](physical_fusion_cppm_docs.md)

### `from_block_idx_`

```
    u64 from_input_data_block_id_;
    u32 from_block_idx_;
    u32 from_row_idx_;
```

[↑ Back to docs](physical_fusion_cppm_docs.md)

### `from_input_data_block_id`

```
    RowID row_id_;
    u64 from_input_data_block_id_;
    u32 from_block_idx_;
```

[↑ Back to docs](physical_fusion_cppm_docs.md)

### `from_input_data_block_id_`

```
    RowID row_id_;
    u64 from_input_data_block_id_;
    u32 from_block_idx_;
```

[↑ Back to docs](physical_fusion_cppm_docs.md)

### `from_row_idx`

```
    u32 from_block_idx_;
    u32 from_row_idx_;
    float score_ = 0.0f;
```

[↑ Back to docs](physical_fusion_cppm_docs.md)

### `from_row_idx_`

```
    u32 from_block_idx_;
    u32 from_row_idx_;
    float score_ = 0.0f;
```

[↑ Back to docs](physical_fusion_cppm_docs.md)

### `fusion`

```

export module infinity_core:physical_fusion;

```

[↑ Back to docs](physical_fusion_cppm_docs.md)

### `fusion_expr`

```
import :base_table_ref;
import :fusion_expression;
import :operator_state;
```

[↑ Back to docs](physical_fusion_cppm_docs.md)

### `fusion_expr_`

```
    std::shared_ptr<BaseTableRef> base_table_ref_{};
    std::shared_ptr<FusionExpression> fusion_expr_;

```

[↑ Back to docs](physical_fusion_cppm_docs.md)

### `fusion_expression`

```
import :base_table_ref;
import :fusion_expression;
import :operator_state;
```

[↑ Back to docs](physical_fusion_cppm_docs.md)

### `fusion_method_`

```

    FusionMethod fusion_method_;
    std::shared_ptr<std::vector<std::string>> output_names_;
```

[↑ Back to docs](physical_fusion_cppm_docs.md)

### `fusion_operator_state`

```
private:
    bool ExecuteFirstOp(QueryContext *query_context, FusionOperatorState *fusion_operator_state) const;
    bool ExecuteNotFirstOp(QueryConte...
```

[↑ Back to docs](physical_fusion_cppm_docs.md)


## G

### `GetOutputNames`

```

    std::shared_ptr<std::vector<std::string>> GetOutputNames() const override { return output_names_; }

```

[↑ Back to docs](physical_fusion_cppm_docs.md)

### `GetOutputTypes`

```

    std::shared_ptr<std::vector<std::shared_ptr<DataType>>> GetOutputTypes() const override { return output_types_; }

```

[↑ Back to docs](physical_fusion_cppm_docs.md)

### `governing`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](physical_fusion_cppm_docs.md)


## H

### `have`

```
    bool ExecuteNotFirstOp(QueryContext *query_context, OperatorState *operator_state) const;
    // RRF and WeightedSum have multiple input sources, ...
```

[↑ Back to docs](physical_fusion_cppm_docs.md)

### `https`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](physical_fusion_cppm_docs.md)


## I

### `Inc`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](physical_fusion_cppm_docs.md)

### `InfiniFlow`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](physical_fusion_cppm_docs.md)

### `Init`

```

    void Init(QueryContext *query_context) override;

```

[↑ Back to docs](physical_fusion_cppm_docs.md)

### `i64`

```

    std::string ToString(i64 &space) const;

```

[↑ Back to docs](physical_fusion_cppm_docs.md)

### `implied`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](physical_fusion_cppm_docs.md)

### `import`

```

import :physical_operator;
import :base_table_ref;
```

[↑ Back to docs](physical_fusion_cppm_docs.md)

### `infinity`

```

export module infinity_core:physical_fusion;

```

[↑ Back to docs](physical_fusion_cppm_docs.md)

### `infinity_core`

```

export module infinity_core:physical_fusion;

```

[↑ Back to docs](physical_fusion_cppm_docs.md)

### `input`

```
    bool ExecuteNotFirstOp(QueryContext *query_context, OperatorState *operator_state) const;
    // RRF and WeightedSum have multiple input sources, ...
```

[↑ Back to docs](physical_fusion_cppm_docs.md)

### `input_data_blocks`

```
    // RRF and WeightedSum have multiple input sources, must be first fusion op
    void ExecuteRRFWeighted(const std::map<u64, std::vector<std::uniqu...
```

[↑ Back to docs](physical_fusion_cppm_docs.md)

### `insert`

```
    void FillingTableRefs(std::unordered_map<size_t, std::shared_ptr<BaseTableRef>> &table_refs) override {
        table_refs.insert({base_table_ref_...
```

[↑ Back to docs](physical_fusion_cppm_docs.md)


## K

### `KIND`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](physical_fusion_cppm_docs.md)


## L

### `LICENSE`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](physical_fusion_cppm_docs.md)

### `License`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](physical_fusion_cppm_docs.md)

### `Licensed`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](physical_fusion_cppm_docs.md)

### `LoadMeta`

```
                            std::shared_ptr<FusionExpression> fusion_expr,
                            std::shared_ptr<std::vector<LoadMeta>> load_met...
```

[↑ Back to docs](physical_fusion_cppm_docs.md)

### `language`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](physical_fusion_cppm_docs.md)

### `law`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](physical_fusion_cppm_docs.md)

### `left`

```
                            std::shared_ptr<BaseTableRef> base_table_ref,
                            std::unique_ptr<PhysicalOperator> left,
        ...
```

[↑ Back to docs](physical_fusion_cppm_docs.md)

### `licenses`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](physical_fusion_cppm_docs.md)

### `limitations`

```
// See the License for the specific language governing permissions and
// limitations under the License.

```

[↑ Back to docs](physical_fusion_cppm_docs.md)

### `load_metas`

```
                            std::shared_ptr<FusionExpression> fusion_expr,
                            std::shared_ptr<std::vector<LoadMeta>> load_met...
```

[↑ Back to docs](physical_fusion_cppm_docs.md)


## M

### `MatchTensor`

```

export enum class FusionMethod { kRRF, kWeightedSum, kMatchTensor };

```

[↑ Back to docs](physical_fusion_cppm_docs.md)

### `MatchTensorRerankDoc`

```

export struct MatchTensorRerankDoc {
    RowID row_id_;
```

[↑ Back to docs](physical_fusion_cppm_docs.md)

### `map`

```

    void FillingTableRefs(std::unordered_map<size_t, std::shared_ptr<BaseTableRef>> &table_refs) override {
        table_refs.insert({base_table_ref...
```

[↑ Back to docs](physical_fusion_cppm_docs.md)

### `may`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](physical_fusion_cppm_docs.md)

### `module`

```

export module infinity_core:physical_fusion;

```

[↑ Back to docs](physical_fusion_cppm_docs.md)

### `multiple`

```
    bool ExecuteNotFirstOp(QueryContext *query_context, OperatorState *operator_state) const;
    // RRF and WeightedSum have multiple input sources, ...
```

[↑ Back to docs](physical_fusion_cppm_docs.md)

### `must`

```
    bool ExecuteNotFirstOp(QueryContext *query_context, OperatorState *operator_state) const;
    // RRF and WeightedSum have multiple input sources, ...
```

[↑ Back to docs](physical_fusion_cppm_docs.md)


## N

### `namespace`

```

namespace infinity {
// struct FusionOperatorState;
```

[↑ Back to docs](physical_fusion_cppm_docs.md)

### `not`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](physical_fusion_cppm_docs.md)


## O

### `OperatorState`

```
namespace infinity {
// struct FusionOperatorState;
// class FusionExpression;
```

[↑ Back to docs](physical_fusion_cppm_docs.md)

### `obtain`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](physical_fusion_cppm_docs.md)

### `operator_state`

```
import :fusion_expression;
import :operator_state;

```

[↑ Back to docs](physical_fusion_cppm_docs.md)

### `org`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](physical_fusion_cppm_docs.md)

### `other_children`

```
                            std::unique_ptr<PhysicalOperator> right,
                            std::vector<std::unique_ptr<PhysicalOperator>> other_...
```

[↑ Back to docs](physical_fusion_cppm_docs.md)

### `other_children_`

```

    std::vector<std::unique_ptr<PhysicalOperator>> other_children_{};
    std::shared_ptr<BaseTableRef> base_table_ref_{};
```

[↑ Back to docs](physical_fusion_cppm_docs.md)

### `output_data_block_array`

```
    void ExecuteRRFWeighted(const std::map<u64, std::vector<std::unique_ptr<DataBlock>>> &input_data_blocks,
                            std::vector<s...
```

[↑ Back to docs](physical_fusion_cppm_docs.md)

### `output_names_`

```

    std::shared_ptr<std::vector<std::string>> GetOutputNames() const override { return output_names_; }

```

[↑ Back to docs](physical_fusion_cppm_docs.md)

### `output_types_`

```

    std::shared_ptr<std::vector<std::shared_ptr<DataType>>> GetOutputTypes() const override { return output_types_; }

```

[↑ Back to docs](physical_fusion_cppm_docs.md)

### `override`

```
                            std::shared_ptr<std::vector<LoadMeta>> load_metas);
    ~PhysicalFusion() override;

```

[↑ Back to docs](physical_fusion_cppm_docs.md)


## P

### `PhysicalFusion`

```

export class PhysicalFusion final : public PhysicalOperator {
public:
```

[↑ Back to docs](physical_fusion_cppm_docs.md)

### `PhysicalOperator`

```

export class PhysicalFusion final : public PhysicalOperator {
public:
```

[↑ Back to docs](physical_fusion_cppm_docs.md)

### `permissions`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](physical_fusion_cppm_docs.md)

### `physical_fusion`

```

export module infinity_core:physical_fusion;

```

[↑ Back to docs](physical_fusion_cppm_docs.md)

### `physical_operator`

```

import :physical_operator;
import :base_table_ref;
```

[↑ Back to docs](physical_fusion_cppm_docs.md)

### `private`

```

private:
    bool ExecuteFirstOp(QueryContext *query_context, FusionOperatorState *fusion_operator_state) const;
```

[↑ Back to docs](physical_fusion_cppm_docs.md)

### `public`

```

export class PhysicalFusion final : public PhysicalOperator {
public:
```

[↑ Back to docs](physical_fusion_cppm_docs.md)


## Q

### `QueryContext`

```

    void Init(QueryContext *query_context) override;

```

[↑ Back to docs](physical_fusion_cppm_docs.md)

### `query_context`

```

    void Init(QueryContext *query_context) override;

```

[↑ Back to docs](physical_fusion_cppm_docs.md)


## R

### `RRF`

```

export enum class FusionMethod { kRRF, kWeightedSum, kMatchTensor };

```

[↑ Back to docs](physical_fusion_cppm_docs.md)

### `RowID`

```
export struct MatchTensorRerankDoc {
    RowID row_id_;
    u64 from_input_data_block_id_;
```

[↑ Back to docs](physical_fusion_cppm_docs.md)

### `required`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](physical_fusion_cppm_docs.md)

### `reserved`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](physical_fusion_cppm_docs.md)

### `return`

```

    std::shared_ptr<std::vector<std::string>> GetOutputNames() const override { return output_names_; }

```

[↑ Back to docs](physical_fusion_cppm_docs.md)

### `right`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](physical_fusion_cppm_docs.md)

### `rights`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](physical_fusion_cppm_docs.md)

### `row_id`

```

import row_id;

```

[↑ Back to docs](physical_fusion_cppm_docs.md)

### `row_id_`

```
export struct MatchTensorRerankDoc {
    RowID row_id_;
    u64 from_input_data_block_id_;
```

[↑ Back to docs](physical_fusion_cppm_docs.md)


## S

### `See`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](physical_fusion_cppm_docs.md)

### `score_`

```
    u32 from_row_idx_;
    float score_ = 0.0f;
    MatchTensorRerankDoc(const RowID row_id, const u64 from_input_data_block_id, const u32 from_block_...
```

[↑ Back to docs](physical_fusion_cppm_docs.md)

### `shared_ptr`

```
    explicit PhysicalFusion(u64 id,
                            std::shared_ptr<BaseTableRef> base_table_ref,
                            std::unique_...
```

[↑ Back to docs](physical_fusion_cppm_docs.md)

### `single`

```
                            std::vector<std::unique_ptr<DataBlock>> &output_data_block_array) const;
    // MatchTensor may have multiple or single in...
```

[↑ Back to docs](physical_fusion_cppm_docs.md)

### `size_t`

```

    size_t TaskletCount() override { return 1; }

```

[↑ Back to docs](physical_fusion_cppm_docs.md)

### `software`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](physical_fusion_cppm_docs.md)

### `source`

```
    bool ExecuteNotFirstOp(QueryContext *query_context, OperatorState *operator_state) const;
    // RRF and WeightedSum have multiple input sources, ...
```

[↑ Back to docs](physical_fusion_cppm_docs.md)

### `sources`

```
    bool ExecuteNotFirstOp(QueryContext *query_context, OperatorState *operator_state) const;
    // RRF and WeightedSum have multiple input sources, ...
```

[↑ Back to docs](physical_fusion_cppm_docs.md)

### `space`

```

namespace infinity {
// struct FusionOperatorState;
```

[↑ Back to docs](physical_fusion_cppm_docs.md)

### `specific`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](physical_fusion_cppm_docs.md)

### `std`

```
    explicit PhysicalFusion(u64 id,
                            std::shared_ptr<BaseTableRef> base_table_ref,
                            std::unique_...
```

[↑ Back to docs](physical_fusion_cppm_docs.md)

### `string`

```

    std::shared_ptr<std::vector<std::string>> GetOutputNames() const override { return output_names_; }

```

[↑ Back to docs](physical_fusion_cppm_docs.md)

### `struct`

```
namespace infinity {
// struct FusionOperatorState;
// class FusionExpression;
```

[↑ Back to docs](physical_fusion_cppm_docs.md)


## T

### `TaskletCount`

```

    size_t TaskletCount() override { return 1; }

```

[↑ Back to docs](physical_fusion_cppm_docs.md)

### `ToString`

```

    std::string ToString(i64 &space) const;

```

[↑ Back to docs](physical_fusion_cppm_docs.md)

### `table_index_`

```
    void FillingTableRefs(std::unordered_map<size_t, std::shared_ptr<BaseTableRef>> &table_refs) override {
        table_refs.insert({base_table_ref_...
```

[↑ Back to docs](physical_fusion_cppm_docs.md)

### `table_refs`

```

    void FillingTableRefs(std::unordered_map<size_t, std::shared_ptr<BaseTableRef>> &table_refs) override {
        table_refs.insert({base_table_ref...
```

[↑ Back to docs](physical_fusion_cppm_docs.md)

### `the`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](physical_fusion_cppm_docs.md)

### `this`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](physical_fusion_cppm_docs.md)


## U

### `Unless`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](physical_fusion_cppm_docs.md)

### `u32`

```
    u64 from_input_data_block_id_;
    u32 from_block_idx_;
    u32 from_row_idx_;
```

[↑ Back to docs](physical_fusion_cppm_docs.md)

### `u64`

```
public:
    explicit PhysicalFusion(u64 id,
                            std::shared_ptr<BaseTableRef> base_table_ref,
```

[↑ Back to docs](physical_fusion_cppm_docs.md)

### `under`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](physical_fusion_cppm_docs.md)

### `unique_ptr`

```
                            std::shared_ptr<BaseTableRef> base_table_ref,
                            std::unique_ptr<PhysicalOperator> left,
        ...
```

[↑ Back to docs](physical_fusion_cppm_docs.md)

### `unordered_map`

```

    void FillingTableRefs(std::unordered_map<size_t, std::shared_ptr<BaseTableRef>> &table_refs) override {
        table_refs.insert({base_table_ref...
```

[↑ Back to docs](physical_fusion_cppm_docs.md)

### `use`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](physical_fusion_cppm_docs.md)


## V

### `Version`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](physical_fusion_cppm_docs.md)

### `vector`

```
                            std::unique_ptr<PhysicalOperator> right,
                            std::vector<std::unique_ptr<PhysicalOperator>> other_...
```

[↑ Back to docs](physical_fusion_cppm_docs.md)

### `void`

```

    void Init(QueryContext *query_context) override;

```

[↑ Back to docs](physical_fusion_cppm_docs.md)


## W

### `WARRANTIES`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](physical_fusion_cppm_docs.md)

### `WITHOUT`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](physical_fusion_cppm_docs.md)

### `WeightedSum`

```

export enum class FusionMethod { kRRF, kWeightedSum, kMatchTensor };

```

[↑ Back to docs](physical_fusion_cppm_docs.md)

### `with`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](physical_fusion_cppm_docs.md)

### `writing`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](physical_fusion_cppm_docs.md)

### `www`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](physical_fusion_cppm_docs.md)


## Y

### `You`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](physical_fusion_cppm_docs.md)

### `you`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](physical_fusion_cppm_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
