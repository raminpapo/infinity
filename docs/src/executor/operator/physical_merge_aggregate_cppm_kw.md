# Keywords Index: physical_merge_aggregate.cppm

**Source:** `src/executor/operator/physical_merge_aggregate.cppm`
**Total Keywords:** 159

---


## A

### `ANY`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](physical_merge_aggregate_cppm_docs.md)

### `All`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](physical_merge_aggregate_cppm_docs.md)

### `Apache`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](physical_merge_aggregate_cppm_docs.md)

### `agreed`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](physical_merge_aggregate_cppm_docs.md)

### `and`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](physical_merge_aggregate_cppm_docs.md)

### `apache`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](physical_merge_aggregate_cppm_docs.md)

### `applicable`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](physical_merge_aggregate_cppm_docs.md)


## B

### `BASIS`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](physical_merge_aggregate_cppm_docs.md)

### `BaseTableRef`

```
    explicit PhysicalMergeAggregate(u64 id,
                                    std::shared_ptr<BaseTableRef> table_ref,
                             ...
```

[↑ Back to docs](physical_merge_aggregate_cppm_docs.md)

### `BigIntT`

```
    template <>
    Value CreateValue<BigIntT>(BigIntT value) {
        return Value::MakeBigInt(value);
```

[↑ Back to docs](physical_merge_aggregate_cppm_docs.md)

### `base_table_ref`

```

import :base_table_ref;
import :load_meta;
```

[↑ Back to docs](physical_merge_aggregate_cppm_docs.md)

### `block_index`

```
    template <typename T>
    T GetInputData(MergeAggregateOperatorState *op_state, size_t block_index, size_t col_idx, size_t row_idx);

```

[↑ Back to docs](physical_merge_aggregate_cppm_docs.md)

### `bool`

```

    bool Execute(QueryContext *query_context, OperatorState *operator_state) final;

```

[↑ Back to docs](physical_merge_aggregate_cppm_docs.md)


## C

### `CONDITIONS`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](physical_merge_aggregate_cppm_docs.md)

### `Copyright`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](physical_merge_aggregate_cppm_docs.md)

### `CreateValue`

```
    template <typename T>
    Value CreateValue(T value) {
        UnrecoverableError("Unhandled type for makeValue");
```

[↑ Back to docs](physical_merge_aggregate_cppm_docs.md)

### `class`

```

export class PhysicalMergeAggregate final : public PhysicalOperator {
public:
```

[↑ Back to docs](physical_merge_aggregate_cppm_docs.md)

### `col_idx`

```
    template <typename T>
    T GetInputData(MergeAggregateOperatorState *op_state, size_t block_index, size_t col_idx, size_t row_idx);

```

[↑ Back to docs](physical_merge_aggregate_cppm_docs.md)

### `compliance`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](physical_merge_aggregate_cppm_docs.md)

### `const`

```

    inline std::shared_ptr<std::vector<std::string>> GetOutputNames() const final { return output_names_; }

```

[↑ Back to docs](physical_merge_aggregate_cppm_docs.md)

### `copy`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](physical_merge_aggregate_cppm_docs.md)


## D

### `DataType`

```
                                    std::shared_ptr<std::vector<std::string>> output_names,
                                    std::shared_ptr<std::v...
```

[↑ Back to docs](physical_merge_aggregate_cppm_docs.md)

### `DoubleT`

```
    template <>
    Value CreateValue<DoubleT>(DoubleT value) {
        return Value::MakeDouble(value);
```

[↑ Back to docs](physical_merge_aggregate_cppm_docs.md)

### `data_block`

```
import :value;
import :data_block;
import :logger;
```

[↑ Back to docs](physical_merge_aggregate_cppm_docs.md)

### `data_type`

```
import internal_types;
import data_type;

```

[↑ Back to docs](physical_merge_aggregate_cppm_docs.md)

### `default`

```

    ~PhysicalMergeAggregate() override = default;

```

[↑ Back to docs](physical_merge_aggregate_cppm_docs.md)

### `distributed`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](physical_merge_aggregate_cppm_docs.md)


## E

### `Execute`

```

    bool Execute(QueryContext *query_context, OperatorState *operator_state) final;

```

[↑ Back to docs](physical_merge_aggregate_cppm_docs.md)

### `either`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](physical_merge_aggregate_cppm_docs.md)

### `except`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](physical_merge_aggregate_cppm_docs.md)

### `explicit`

```
public:
    explicit PhysicalMergeAggregate(u64 id,
                                    std::shared_ptr<BaseTableRef> table_ref,
```

[↑ Back to docs](physical_merge_aggregate_cppm_docs.md)

### `export`

```

export module infinity_core:physical_merge_aggregate;

```

[↑ Back to docs](physical_merge_aggregate_cppm_docs.md)

### `express`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](physical_merge_aggregate_cppm_docs.md)


## F

### `FloatT`

```
    template <>
    Value CreateValue<FloatT>(FloatT value) {
        return Value::MakeFloat(value);
```

[↑ Back to docs](physical_merge_aggregate_cppm_docs.md)

### `file`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](physical_merge_aggregate_cppm_docs.md)

### `final`

```

export class PhysicalMergeAggregate final : public PhysicalOperator {
public:
```

[↑ Back to docs](physical_merge_aggregate_cppm_docs.md)

### `for`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](physical_merge_aggregate_cppm_docs.md)

### `function`

```
    template <typename T>
    using MathOperation = std::function<T(T, T)>;

```

[↑ Back to docs](physical_merge_aggregate_cppm_docs.md)

### `function_name`

```
    template <typename T>
    void HandleAggregateFunction(const std::string &function_name,
                                 MergeAggregateOperatorSt...
```

[↑ Back to docs](physical_merge_aggregate_cppm_docs.md)


## G

### `GetInputData`

```
    template <typename T>
    T GetInputData(MergeAggregateOperatorState *op_state, size_t block_index, size_t col_idx, size_t row_idx);

```

[↑ Back to docs](physical_merge_aggregate_cppm_docs.md)

### `GetOutputData`

```
    template <typename T>
    T GetOutputData(MergeAggregateOperatorState *op_state, size_t block_index, size_t col_idx, size_t row_idx);

```

[↑ Back to docs](physical_merge_aggregate_cppm_docs.md)

### `GetOutputNames`

```

    inline std::shared_ptr<std::vector<std::string>> GetOutputNames() const final { return output_names_; }

```

[↑ Back to docs](physical_merge_aggregate_cppm_docs.md)

### `GetOutputTypes`

```

    inline std::shared_ptr<std::vector<std::shared_ptr<DataType>>> GetOutputTypes() const final { return output_types_; }

```

[↑ Back to docs](physical_merge_aggregate_cppm_docs.md)

### `GroupByMergeAggregateExecute`

```

    void GroupByMergeAggregateExecute(MergeAggregateOperatorState *merge_aggregate_op_state);

```

[↑ Back to docs](physical_merge_aggregate_cppm_docs.md)

### `governing`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](physical_merge_aggregate_cppm_docs.md)


## H

### `HandleAggregateFunction`

```
    template <typename T>
    void HandleAggregateFunction(const std::string &function_name,
                                 MergeAggregateOperatorSt...
```

[↑ Back to docs](physical_merge_aggregate_cppm_docs.md)

### `HandleCount`

```
    template <typename T>
    void HandleCount(MergeAggregateOperatorState *op_state,
                     size_t col_idx,
```

[↑ Back to docs](physical_merge_aggregate_cppm_docs.md)

### `HandleMax`

```
    template <typename T>
    void HandleMax(MergeAggregateOperatorState *op_state,
                   size_t col_idx,
```

[↑ Back to docs](physical_merge_aggregate_cppm_docs.md)

### `HandleMin`

```
    template <typename T>
    void HandleMin(MergeAggregateOperatorState *op_state,
                   size_t col_idx,
```

[↑ Back to docs](physical_merge_aggregate_cppm_docs.md)

### `HandleSum`

```
    template <typename T>
    void HandleSum(MergeAggregateOperatorState *op_state,
                   size_t col_idx,
```

[↑ Back to docs](physical_merge_aggregate_cppm_docs.md)

### `https`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](physical_merge_aggregate_cppm_docs.md)


## I

### `Inc`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](physical_merge_aggregate_cppm_docs.md)

### `InfiniFlow`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](physical_merge_aggregate_cppm_docs.md)

### `Init`

```

    void Init(QueryContext *query_context) override;

```

[↑ Back to docs](physical_merge_aggregate_cppm_docs.md)

### `IntegerT`

```
    template <>
    Value CreateValue<IntegerT>(IntegerT value) {
        return Value::MakeInt(value);
```

[↑ Back to docs](physical_merge_aggregate_cppm_docs.md)

### `implied`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](physical_merge_aggregate_cppm_docs.md)

### `import`

```

import :base_table_ref;
import :load_meta;
```

[↑ Back to docs](physical_merge_aggregate_cppm_docs.md)

### `infinity`

```

export module infinity_core:physical_merge_aggregate;

```

[↑ Back to docs](physical_merge_aggregate_cppm_docs.md)

### `infinity_core`

```

export module infinity_core:physical_merge_aggregate;

```

[↑ Back to docs](physical_merge_aggregate_cppm_docs.md)

### `infinity_exception`

```
import :physical_operator_type;
import :infinity_exception;
import :value;
```

[↑ Back to docs](physical_merge_aggregate_cppm_docs.md)

### `inline`

```

    inline std::shared_ptr<std::vector<std::string>> GetOutputNames() const final { return output_names_; }

```

[↑ Back to docs](physical_merge_aggregate_cppm_docs.md)

### `input_block_row_id`

```
                    size_t col_idx,
                    const std::pair<size_t, size_t> &input_block_row_id,
                    const std::pair<size_...
```

[↑ Back to docs](physical_merge_aggregate_cppm_docs.md)

### `internal_types`

```

import internal_types;
import data_type;
```

[↑ Back to docs](physical_merge_aggregate_cppm_docs.md)


## K

### `KIND`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](physical_merge_aggregate_cppm_docs.md)


## L

### `LICENSE`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](physical_merge_aggregate_cppm_docs.md)

### `License`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](physical_merge_aggregate_cppm_docs.md)

### `Licensed`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](physical_merge_aggregate_cppm_docs.md)

### `LoadMeta`

```
                                    std::shared_ptr<std::vector<std::shared_ptr<DataType>>> output_types,
                                    std::sha...
```

[↑ Back to docs](physical_merge_aggregate_cppm_docs.md)

### `language`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](physical_merge_aggregate_cppm_docs.md)

### `law`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](physical_merge_aggregate_cppm_docs.md)

### `left`

```
                                    std::shared_ptr<BaseTableRef> table_ref,
                                    std::unique_ptr<PhysicalOperator> lef...
```

[↑ Back to docs](physical_merge_aggregate_cppm_docs.md)

### `licenses`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](physical_merge_aggregate_cppm_docs.md)

### `limitations`

```
// See the License for the specific language governing permissions and
// limitations under the License.

```

[↑ Back to docs](physical_merge_aggregate_cppm_docs.md)

### `load_meta`

```
import :base_table_ref;
import :load_meta;
import :query_context;
```

[↑ Back to docs](physical_merge_aggregate_cppm_docs.md)

### `load_metas`

```
                                    std::shared_ptr<std::vector<std::shared_ptr<DataType>>> output_types,
                                    std::sha...
```

[↑ Back to docs](physical_merge_aggregate_cppm_docs.md)

### `logger`

```
import :data_block;
import :logger;

```

[↑ Back to docs](physical_merge_aggregate_cppm_docs.md)


## M

### `MakeBigInt`

```
    Value CreateValue<BigIntT>(BigIntT value) {
        return Value::MakeBigInt(value);
    }
```

[↑ Back to docs](physical_merge_aggregate_cppm_docs.md)

### `MakeDouble`

```
    Value CreateValue<DoubleT>(DoubleT value) {
        return Value::MakeDouble(value);
    }
```

[↑ Back to docs](physical_merge_aggregate_cppm_docs.md)

### `MakeFloat`

```
    Value CreateValue<FloatT>(FloatT value) {
        return Value::MakeFloat(value);
    }
```

[↑ Back to docs](physical_merge_aggregate_cppm_docs.md)

### `MakeInt`

```
    Value CreateValue<IntegerT>(IntegerT value) {
        return Value::MakeInt(value);
    }
```

[↑ Back to docs](physical_merge_aggregate_cppm_docs.md)

### `MakeSmallInt`

```
    Value CreateValue<SmallIntT>(SmallIntT value) {
        return Value::MakeSmallInt(value);
    }
```

[↑ Back to docs](physical_merge_aggregate_cppm_docs.md)

### `MakeTinyInt`

```
    Value CreateValue<TinyIntT>(TinyIntT value) {
        return Value::MakeTinyInt(value);
    }
```

[↑ Back to docs](physical_merge_aggregate_cppm_docs.md)

### `MathOperation`

```
    template <typename T>
    using MathOperation = std::function<T(T, T)>;

```

[↑ Back to docs](physical_merge_aggregate_cppm_docs.md)

### `MergeAggregateOperatorState`

```
    template <typename T>
    T GetInputData(MergeAggregateOperatorState *op_state, size_t block_index, size_t col_idx, size_t row_idx);

```

[↑ Back to docs](physical_merge_aggregate_cppm_docs.md)

### `may`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](physical_merge_aggregate_cppm_docs.md)

### `merge_aggregate_op_state`

```

    void SimpleMergeAggregateExecute(MergeAggregateOperatorState *merge_aggregate_op_state);

```

[↑ Back to docs](physical_merge_aggregate_cppm_docs.md)

### `module`

```

export module infinity_core:physical_merge_aggregate;

```

[↑ Back to docs](physical_merge_aggregate_cppm_docs.md)

### `move`

```
                                    std::shared_ptr<std::vector<LoadMeta>> load_metas)
        : PhysicalOperator(PhysicalOperatorType::kMergeAggregat...
```

[↑ Back to docs](physical_merge_aggregate_cppm_docs.md)


## N

### `namespace`

```

namespace infinity {

```

[↑ Back to docs](physical_merge_aggregate_cppm_docs.md)

### `not`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](physical_merge_aggregate_cppm_docs.md)

### `nullptr`

```
                                    std::shared_ptr<std::vector<LoadMeta>> load_metas)
        : PhysicalOperator(PhysicalOperatorType::kMergeAggregat...
```

[↑ Back to docs](physical_merge_aggregate_cppm_docs.md)


## O

### `OperatorState`

```

    bool Execute(QueryContext *query_context, OperatorState *operator_state) final;

```

[↑ Back to docs](physical_merge_aggregate_cppm_docs.md)

### `obtain`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](physical_merge_aggregate_cppm_docs.md)

### `op_state`

```
    template <typename T>
    T GetInputData(MergeAggregateOperatorState *op_state, size_t block_index, size_t col_idx, size_t row_idx);

```

[↑ Back to docs](physical_merge_aggregate_cppm_docs.md)

### `operation`

```
    void UpdateData(MergeAggregateOperatorState *op_state,
                    MathOperation<T> operation,
                    size_t col_idx,
```

[↑ Back to docs](physical_merge_aggregate_cppm_docs.md)

### `operator_state`

```
import :query_context;
import :operator_state;
import :physical_operator;
```

[↑ Back to docs](physical_merge_aggregate_cppm_docs.md)

### `org`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](physical_merge_aggregate_cppm_docs.md)

### `output_block_row_id`

```
                    const std::pair<size_t, size_t> &input_block_row_id,
                    const std::pair<size_t, size_t> &output_block_row_id);

```

[↑ Back to docs](physical_merge_aggregate_cppm_docs.md)

### `output_names`

```
                                    std::unique_ptr<PhysicalOperator> left,
                                    std::shared_ptr<std::vector<std::strin...
```

[↑ Back to docs](physical_merge_aggregate_cppm_docs.md)

### `output_names_`

```
                                    std::shared_ptr<std::vector<LoadMeta>> load_metas)
        : PhysicalOperator(PhysicalOperatorType::kMergeAggregat...
```

[↑ Back to docs](physical_merge_aggregate_cppm_docs.md)

### `output_types`

```
                                    std::shared_ptr<std::vector<std::string>> output_names,
                                    std::shared_ptr<std::v...
```

[↑ Back to docs](physical_merge_aggregate_cppm_docs.md)

### `output_types_`

```
        : PhysicalOperator(PhysicalOperatorType::kMergeAggregate, std::move(left), nullptr, id, load_metas), output_names_(std::move(output_names)),
 ...
```

[↑ Back to docs](physical_merge_aggregate_cppm_docs.md)

### `override`

```

    ~PhysicalMergeAggregate() override = default;

```

[↑ Back to docs](physical_merge_aggregate_cppm_docs.md)


## P

### `PhysicalMergeAggregate`

```

export class PhysicalMergeAggregate final : public PhysicalOperator {
public:
```

[↑ Back to docs](physical_merge_aggregate_cppm_docs.md)

### `PhysicalOperator`

```

export class PhysicalMergeAggregate final : public PhysicalOperator {
public:
```

[↑ Back to docs](physical_merge_aggregate_cppm_docs.md)

### `PhysicalOperatorType`

```
                                    std::shared_ptr<std::vector<LoadMeta>> load_metas)
        : PhysicalOperator(PhysicalOperatorType::kMergeAggregat...
```

[↑ Back to docs](physical_merge_aggregate_cppm_docs.md)

### `pair`

```
                    size_t col_idx,
                    const std::pair<size_t, size_t> &input_block_row_id,
                    const std::pair<size_...
```

[↑ Back to docs](physical_merge_aggregate_cppm_docs.md)

### `permissions`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](physical_merge_aggregate_cppm_docs.md)

### `physical_merge_aggregate`

```

export module infinity_core:physical_merge_aggregate;

```

[↑ Back to docs](physical_merge_aggregate_cppm_docs.md)

### `physical_operator`

```
import :operator_state;
import :physical_operator;
import :physical_operator_type;
```

[↑ Back to docs](physical_merge_aggregate_cppm_docs.md)

### `physical_operator_type`

```
import :physical_operator;
import :physical_operator_type;
import :infinity_exception;
```

[↑ Back to docs](physical_merge_aggregate_cppm_docs.md)

### `private`

```

private:
    std::shared_ptr<std::vector<std::string>> output_names_{};
```

[↑ Back to docs](physical_merge_aggregate_cppm_docs.md)

### `public`

```

export class PhysicalMergeAggregate final : public PhysicalOperator {
public:
```

[↑ Back to docs](physical_merge_aggregate_cppm_docs.md)


## Q

### `QueryContext`

```

    void Init(QueryContext *query_context) override;

```

[↑ Back to docs](physical_merge_aggregate_cppm_docs.md)

### `query_context`

```
import :load_meta;
import :query_context;
import :operator_state;
```

[↑ Back to docs](physical_merge_aggregate_cppm_docs.md)


## R

### `required`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](physical_merge_aggregate_cppm_docs.md)

### `reserved`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](physical_merge_aggregate_cppm_docs.md)

### `return`

```

    inline std::shared_ptr<std::vector<std::string>> GetOutputNames() const final { return output_names_; }

```

[↑ Back to docs](physical_merge_aggregate_cppm_docs.md)

### `rights`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](physical_merge_aggregate_cppm_docs.md)

### `row_idx`

```
    template <typename T>
    T GetInputData(MergeAggregateOperatorState *op_state, size_t block_index, size_t col_idx, size_t row_idx);

```

[↑ Back to docs](physical_merge_aggregate_cppm_docs.md)


## S

### `See`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](physical_merge_aggregate_cppm_docs.md)

### `SimpleMergeAggregateExecute`

```

    void SimpleMergeAggregateExecute(MergeAggregateOperatorState *merge_aggregate_op_state);

```

[↑ Back to docs](physical_merge_aggregate_cppm_docs.md)

### `SmallIntT`

```
    template <>
    Value CreateValue<SmallIntT>(SmallIntT value) {
        return Value::MakeSmallInt(value);
```

[↑ Back to docs](physical_merge_aggregate_cppm_docs.md)

### `shared_ptr`

```
    explicit PhysicalMergeAggregate(u64 id,
                                    std::shared_ptr<BaseTableRef> table_ref,
                             ...
```

[↑ Back to docs](physical_merge_aggregate_cppm_docs.md)

### `size_t`

```
    template <typename T>
    T GetInputData(MergeAggregateOperatorState *op_state, size_t block_index, size_t col_idx, size_t row_idx);

```

[↑ Back to docs](physical_merge_aggregate_cppm_docs.md)

### `software`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](physical_merge_aggregate_cppm_docs.md)

### `specific`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](physical_merge_aggregate_cppm_docs.md)

### `std`

```
    explicit PhysicalMergeAggregate(u64 id,
                                    std::shared_ptr<BaseTableRef> table_ref,
                             ...
```

[↑ Back to docs](physical_merge_aggregate_cppm_docs.md)

### `string`

```
                                    std::unique_ptr<PhysicalOperator> left,
                                    std::shared_ptr<std::vector<std::strin...
```

[↑ Back to docs](physical_merge_aggregate_cppm_docs.md)


## T

### `TinyIntT`

```
    template <>
    Value CreateValue<TinyIntT>(TinyIntT value) {
        return Value::MakeTinyInt(value);
```

[↑ Back to docs](physical_merge_aggregate_cppm_docs.md)

### `table_ref`

```

import :base_table_ref;
import :load_meta;
```

[↑ Back to docs](physical_merge_aggregate_cppm_docs.md)

### `table_ref_`

```
        : PhysicalOperator(PhysicalOperatorType::kMergeAggregate, std::move(left), nullptr, id, load_metas), output_names_(std::move(output_names)),
 ...
```

[↑ Back to docs](physical_merge_aggregate_cppm_docs.md)

### `template`

```

    template <typename T>
    T GetInputData(MergeAggregateOperatorState *op_state, size_t block_index, size_t col_idx, size_t row_idx);
```

[↑ Back to docs](physical_merge_aggregate_cppm_docs.md)

### `the`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](physical_merge_aggregate_cppm_docs.md)

### `this`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](physical_merge_aggregate_cppm_docs.md)

### `type`

```
import :physical_operator;
import :physical_operator_type;
import :infinity_exception;
```

[↑ Back to docs](physical_merge_aggregate_cppm_docs.md)

### `typename`

```

    template <typename T>
    T GetInputData(MergeAggregateOperatorState *op_state, size_t block_index, size_t col_idx, size_t row_idx);
```

[↑ Back to docs](physical_merge_aggregate_cppm_docs.md)


## U

### `Unhandled`

```
    Value CreateValue(T value) {
        UnrecoverableError("Unhandled type for makeValue");
    }
```

[↑ Back to docs](physical_merge_aggregate_cppm_docs.md)

### `Unless`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](physical_merge_aggregate_cppm_docs.md)

### `UnrecoverableError`

```
    Value CreateValue(T value) {
        UnrecoverableError("Unhandled type for makeValue");
    }
```

[↑ Back to docs](physical_merge_aggregate_cppm_docs.md)

### `UpdateData`

```
    template <typename T>
    void UpdateData(MergeAggregateOperatorState *op_state,
                    MathOperation<T> operation,
```

[↑ Back to docs](physical_merge_aggregate_cppm_docs.md)

### `u64`

```
public:
    explicit PhysicalMergeAggregate(u64 id,
                                    std::shared_ptr<BaseTableRef> table_ref,
```

[↑ Back to docs](physical_merge_aggregate_cppm_docs.md)

### `under`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](physical_merge_aggregate_cppm_docs.md)

### `unique_ptr`

```
                                    std::shared_ptr<BaseTableRef> table_ref,
                                    std::unique_ptr<PhysicalOperator> lef...
```

[↑ Back to docs](physical_merge_aggregate_cppm_docs.md)

### `use`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](physical_merge_aggregate_cppm_docs.md)

### `using`

```
    template <typename T>
    using MathOperation = std::function<T(T, T)>;

```

[↑ Back to docs](physical_merge_aggregate_cppm_docs.md)


## V

### `Value`

```
    template <typename T>
    void WriteValueAtPosition(MergeAggregateOperatorState *op_state, size_t block_index, size_t col_idx, size_t row_idx, T v...
```

[↑ Back to docs](physical_merge_aggregate_cppm_docs.md)

### `Version`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](physical_merge_aggregate_cppm_docs.md)

### `value`

```
import :infinity_exception;
import :value;
import :data_block;
```

[↑ Back to docs](physical_merge_aggregate_cppm_docs.md)

### `vector`

```
                                    std::unique_ptr<PhysicalOperator> left,
                                    std::shared_ptr<std::vector<std::strin...
```

[↑ Back to docs](physical_merge_aggregate_cppm_docs.md)

### `void`

```

    void Init(QueryContext *query_context) override;

```

[↑ Back to docs](physical_merge_aggregate_cppm_docs.md)


## W

### `WARRANTIES`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](physical_merge_aggregate_cppm_docs.md)

### `WITHOUT`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](physical_merge_aggregate_cppm_docs.md)

### `WriteValueAtPosition`

```
    template <typename T>
    void WriteValueAtPosition(MergeAggregateOperatorState *op_state, size_t block_index, size_t col_idx, size_t row_idx, T v...
```

[↑ Back to docs](physical_merge_aggregate_cppm_docs.md)

### `with`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](physical_merge_aggregate_cppm_docs.md)

### `writing`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](physical_merge_aggregate_cppm_docs.md)

### `www`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](physical_merge_aggregate_cppm_docs.md)


## Y

### `You`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](physical_merge_aggregate_cppm_docs.md)

### `you`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](physical_merge_aggregate_cppm_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
