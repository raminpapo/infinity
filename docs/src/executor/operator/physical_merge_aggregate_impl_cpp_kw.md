# Keywords Index: physical_merge_aggregate_impl.cpp

**Source:** `src/executor/operator/physical_merge_aggregate_impl.cpp`
**Total Keywords:** 229

---


## A

### `ANY`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](physical_merge_aggregate_impl_cpp_docs.md)

### `AggregateExpression`

```
        for (size_t col_idx = group_count; col_idx < group_count + agg_count; ++col_idx) {
            auto *agg_expression = static_cast<AggregateExp...
```

[↑ Back to docs](physical_merge_aggregate_impl_cpp_docs.md)

### `All`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](physical_merge_aggregate_impl_cpp_docs.md)

### `Apache`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](physical_merge_aggregate_impl_cpp_docs.md)

### `Append`

```
    if (op_state->data_block_array_.empty()) {
        hash_table.Append(input_groupby_columns, 0, input_block->row_count());
        op_state->data_b...
```

[↑ Back to docs](physical_merge_aggregate_impl_cpp_docs.md)

### `AppendWith`

```
        if (!found) {
            last_data_block->AppendWith(input_block.get(), row_id, 1);
            continue;
```

[↑ Back to docs](physical_merge_aggregate_impl_cpp_docs.md)

### `action`

```
    } else if (function_name == "COUNT_STAR") {
        // no action for "COUNT_STAR"
    } else {
```

[↑ Back to docs](physical_merge_aggregate_impl_cpp_docs.md)

### `agg_count`

```
        }
        size_t agg_count = agg_op->aggregates_.size();
        std::pair<size_t, size_t> input_block_row_id = {0, row_id};
```

[↑ Back to docs](physical_merge_aggregate_impl_cpp_docs.md)

### `agg_expression`

```
        for (size_t col_idx = group_count; col_idx < group_count + agg_count; ++col_idx) {
            auto *agg_expression = static_cast<AggregateExp...
```

[↑ Back to docs](physical_merge_aggregate_impl_cpp_docs.md)

### `agg_op`

```
    auto merge_aggregate_op_state = static_cast<MergeAggregateOperatorState *>(operator_state);
    auto agg_op = dynamic_cast<PhysicalAggregate *>(th...
```

[↑ Back to docs](physical_merge_aggregate_impl_cpp_docs.md)

### `aggregate_expression`

```
import :physical_aggregate;
import :aggregate_expression;
import :infinity_exception;
```

[↑ Back to docs](physical_merge_aggregate_impl_cpp_docs.md)

### `aggregate_function_`

```

            auto function_name = agg_expression->aggregate_function_.GetFuncName();

```

[↑ Back to docs](physical_merge_aggregate_impl_cpp_docs.md)

### `aggregates_`

```
        }
        size_t agg_count = agg_op->aggregates_.size();
        std::pair<size_t, size_t> input_block_row_id = {0, row_id};
```

[↑ Back to docs](physical_merge_aggregate_impl_cpp_docs.md)

### `aggs_size`

```
        auto agg_op = dynamic_cast<PhysicalAggregate *>(this->left());
        auto aggs_size = agg_op->aggregates_.size();
        for (size_t col_id...
```

[↑ Back to docs](physical_merge_aggregate_impl_cpp_docs.md)

### `agreed`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](physical_merge_aggregate_impl_cpp_docs.md)

### `and`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](physical_merge_aggregate_impl_cpp_docs.md)

### `apache`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](physical_merge_aggregate_impl_cpp_docs.md)

### `applicable`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](physical_merge_aggregate_impl_cpp_docs.md)

### `auto`

```

    auto merge_aggregate_op_state = static_cast<MergeAggregateOperatorState *>(operator_state);
    auto agg_op = dynamic_cast<PhysicalAggregate *>(t...
```

[↑ Back to docs](physical_merge_aggregate_impl_cpp_docs.md)

### `available_capacity`

```
    for (size_t row_id = 0; row_id < input_block->row_count(); ++row_id) {
        if (last_data_block->available_capacity() == 0) {
            std::...
```

[↑ Back to docs](physical_merge_aggregate_impl_cpp_docs.md)


## B

### `BASIS`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](physical_merge_aggregate_impl_cpp_docs.md)

### `BigIntT`

```
                case LogicalType::kBigInt: {
                    HandleAggregateFunction<BigIntT>(function_name, op_state, col_idx, input_block_row_id...
```

[↑ Back to docs](physical_merge_aggregate_impl_cpp_docs.md)

### `back`

```
                std::make_shared<ColumnDef>(idx, std::make_shared<DataType>(expr->Type()), expr->Name(), std::set<ConstraintType>());
            grou...
```

[↑ Back to docs](physical_merge_aggregate_impl_cpp_docs.md)

### `begin`

```

    std::vector<std::shared_ptr<ColumnVector>> input_groupby_columns(input_block->column_vectors.begin(),
                                           ...
```

[↑ Back to docs](physical_merge_aggregate_impl_cpp_docs.md)

### `block`

```
import :value;
import :data_block;
import :physical_aggregate;
```

[↑ Back to docs](physical_merge_aggregate_impl_cpp_docs.md)

### `block_index`

```
template <typename T>
T PhysicalMergeAggregate::GetInputData(MergeAggregateOperatorState *op_state, size_t block_index, size_t col_idx, size_t row_idx...
```

[↑ Back to docs](physical_merge_aggregate_impl_cpp_docs.md)

### `block_row_id`

```
        }
        std::pair<size_t, size_t> block_row_id = {op_state->data_block_array_.size() - 1, last_data_block->row_count()};
        bool found ...
```

[↑ Back to docs](physical_merge_aggregate_impl_cpp_docs.md)

### `bool`

```

bool PhysicalMergeAggregate::Execute(QueryContext *query_context, OperatorState *operator_state) {

```

[↑ Back to docs](physical_merge_aggregate_impl_cpp_docs.md)

### `break`

```
                    HandleAggregateFunction<TinyIntT>(function_name, op_state, col_idx, input_block_row_id, block_row_id);
                    break;
...
```

[↑ Back to docs](physical_merge_aggregate_impl_cpp_docs.md)


## C

### `CONDITIONS`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](physical_merge_aggregate_impl_cpp_docs.md)

### `COUNT`

```
    LOG_TRACE(function_name);
    if (function_name == "COUNT") {
        LOG_TRACE("COUNT");
```

[↑ Back to docs](physical_merge_aggregate_impl_cpp_docs.md)

### `COUNT_STAR`

```
        HandleSum<T>(op_state, col_idx, input_block_row_id, output_block_row_id);
    } else if (function_name == "COUNT_STAR") {
        // no action...
```

[↑ Back to docs](physical_merge_aggregate_impl_cpp_docs.md)

### `ColumnDef`

```
        for (i64 idx = 0; auto &expr : agg_op->groups_) {
            std::shared_ptr<ColumnDef> col_def =
                std::make_shared<ColumnDef>...
```

[↑ Back to docs](physical_merge_aggregate_impl_cpp_docs.md)

### `ColumnVector`

```

    std::vector<std::shared_ptr<ColumnVector>> input_groupby_columns(input_block->column_vectors.begin(),
                                           ...
```

[↑ Back to docs](physical_merge_aggregate_impl_cpp_docs.md)

### `ConstraintType`

```
            std::shared_ptr<ColumnDef> col_def =
                std::make_shared<ColumnDef>(idx, std::make_shared<DataType>(expr->Type()), expr->Name...
```

[↑ Back to docs](physical_merge_aggregate_impl_cpp_docs.md)

### `Copyright`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](physical_merge_aggregate_impl_cpp_docs.md)

### `CreateValue`

```
                                                  T value) {
    op_state->data_block_array_[block_index]->SetValue(col_idx, row_idx, CreateValue(valu...
```

[↑ Back to docs](physical_merge_aggregate_impl_cpp_docs.md)

### `capacity`

```
    for (size_t row_id = 0; row_id < input_block->row_count(); ++row_id) {
        if (last_data_block->available_capacity() == 0) {
            std::...
```

[↑ Back to docs](physical_merge_aggregate_impl_cpp_docs.md)

### `case`

```
                LOG_TRACE("Physical MergeAggregate execute remain block");
                case LogicalType::kTinyInt: {
                    HandleAgg...
```

[↑ Back to docs](physical_merge_aggregate_impl_cpp_docs.md)

### `col_def`

```
        for (i64 idx = 0; auto &expr : agg_op->groups_) {
            std::shared_ptr<ColumnDef> col_def =
                std::make_shared<ColumnDef>...
```

[↑ Back to docs](physical_merge_aggregate_impl_cpp_docs.md)

### `col_idx`

```
        std::pair<size_t, size_t> input_block_row_id = {0, row_id};
        for (size_t col_idx = group_count; col_idx < group_count + agg_count; ++co...
```

[↑ Back to docs](physical_merge_aggregate_impl_cpp_docs.md)

### `column_def`

```
import data_type;
import column_def;
import logical_type;
```

[↑ Back to docs](physical_merge_aggregate_impl_cpp_docs.md)

### `column_vector`

```
import :hash_table;
import :column_vector;

```

[↑ Back to docs](physical_merge_aggregate_impl_cpp_docs.md)

### `column_vectors`

```

    std::vector<std::shared_ptr<ColumnVector>> input_groupby_columns(input_block->column_vectors.begin(),
                                           ...
```

[↑ Back to docs](physical_merge_aggregate_impl_cpp_docs.md)

### `complete`

```

    if (merge_aggregate_op_state->input_complete_) {

```

[↑ Back to docs](physical_merge_aggregate_impl_cpp_docs.md)

### `compliance`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](physical_merge_aggregate_impl_cpp_docs.md)

### `const`

```
template <typename T>
void PhysicalMergeAggregate::HandleAggregateFunction(const std::string &function_name,
                                         ...
```

[↑ Back to docs](physical_merge_aggregate_impl_cpp_docs.md)

### `continue`

```
            last_data_block->AppendWith(input_block.get(), row_id, 1);
            continue;
        }
```

[↑ Back to docs](physical_merge_aggregate_impl_cpp_docs.md)

### `copy`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](physical_merge_aggregate_impl_cpp_docs.md)


## D

### `DataBlock`

```

    DataBlock *last_data_block = op_state->data_block_array_.back().get();
    for (size_t row_id = 0; row_id < input_block->row_count(); ++row_id) {
```

[↑ Back to docs](physical_merge_aggregate_impl_cpp_docs.md)

### `DataType`

```
    if (!hash_table.Initialized()) {
        std::vector<std::shared_ptr<DataType>> groupby_types;
        groupby_types.reserve(group_count);
```

[↑ Back to docs](physical_merge_aggregate_impl_cpp_docs.md)

### `DoubleT`

```
                case LogicalType::kDouble: {
                    HandleAggregateFunction<DoubleT>(function_name, op_state, col_idx, input_block_row_id...
```

[↑ Back to docs](physical_merge_aggregate_impl_cpp_docs.md)

### `data_block`

```
import :value;
import :data_block;
import :physical_aggregate;
```

[↑ Back to docs](physical_merge_aggregate_impl_cpp_docs.md)

### `data_block_array_`

```
        LOG_TRACE("PhysicalMergeAggregate::Input is complete");
        for (auto &output_block : merge_aggregate_op_state->data_block_array_) {
     ...
```

[↑ Back to docs](physical_merge_aggregate_impl_cpp_docs.md)

### `data_type`

```
import internal_types;
import data_type;
import column_def;
```

[↑ Back to docs](physical_merge_aggregate_impl_cpp_docs.md)

### `default`

```
                }
                default: {
                    UnrecoverableError("Input value type not Implement");
```

[↑ Back to docs](physical_merge_aggregate_impl_cpp_docs.md)

### `distributed`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](physical_merge_aggregate_impl_cpp_docs.md)

### `dynamic_cast`

```
    auto merge_aggregate_op_state = static_cast<MergeAggregateOperatorState *>(operator_state);
    auto agg_op = dynamic_cast<PhysicalAggregate *>(th...
```

[↑ Back to docs](physical_merge_aggregate_impl_cpp_docs.md)


## E

### `Execute`

```

bool PhysicalMergeAggregate::Execute(QueryContext *query_context, OperatorState *operator_state) {

```

[↑ Back to docs](physical_merge_aggregate_impl_cpp_docs.md)

### `either`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](physical_merge_aggregate_impl_cpp_docs.md)

### `else`

```
        SimpleMergeAggregateExecute(merge_aggregate_op_state);
    } else {
        GroupByMergeAggregateExecute(merge_aggregate_op_state);
```

[↑ Back to docs](physical_merge_aggregate_impl_cpp_docs.md)

### `emplace_back`

```
                std::make_shared<ColumnDef>(idx, std::make_shared<DataType>(expr->Type()), expr->Name(), std::set<ConstraintType>());
            grou...
```

[↑ Back to docs](physical_merge_aggregate_impl_cpp_docs.md)

### `empty`

```
                                                                     input_block->column_vectors.begin() + group_count);
    if (op_state->data_block_...
```

[↑ Back to docs](physical_merge_aggregate_impl_cpp_docs.md)

### `except`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](physical_merge_aggregate_impl_cpp_docs.md)

### `execute`

```
        op_state->data_block_array_.emplace_back(std::move(input_block));
        LOG_TRACE("Physical MergeAggregate execute first block");
        re...
```

[↑ Back to docs](physical_merge_aggregate_impl_cpp_docs.md)

### `expr`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](physical_merge_aggregate_impl_cpp_docs.md)

### `express`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](physical_merge_aggregate_impl_cpp_docs.md)


## F

### `Finalize`

```
        for (auto &output_block : merge_aggregate_op_state->data_block_array_) {
            output_block->Finalize();
        }
```

[↑ Back to docs](physical_merge_aggregate_impl_cpp_docs.md)

### `FloatT`

```
                case LogicalType::kFloat: {
                    HandleAggregateFunction<FloatT>(function_name, op_state, col_idx, input_block_row_id, ...
```

[↑ Back to docs](physical_merge_aggregate_impl_cpp_docs.md)

### `Function`

```
                case LogicalType::kTinyInt: {
                    HandleAggregateFunction<TinyIntT>(function_name, op_state, col_idx, input_block_row_...
```

[↑ Back to docs](physical_merge_aggregate_impl_cpp_docs.md)

### `false`

```

    return false;
}
```

[↑ Back to docs](physical_merge_aggregate_impl_cpp_docs.md)

### `file`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](physical_merge_aggregate_impl_cpp_docs.md)

### `first`

```
        op_state->data_block_array_.emplace_back(std::move(input_block));
        LOG_TRACE("Physical MergeAggregate execute first block");
        re...
```

[↑ Back to docs](physical_merge_aggregate_impl_cpp_docs.md)

### `fmt`

```
    } else {
        UnrecoverableError(fmt::format("Function type {} not Implement.", function_name));
    }
```

[↑ Back to docs](physical_merge_aggregate_impl_cpp_docs.md)

### `for`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](physical_merge_aggregate_impl_cpp_docs.md)

### `format`

```
    } else {
        UnrecoverableError(fmt::format("Function type {} not Implement.", function_name));
    }
```

[↑ Back to docs](physical_merge_aggregate_impl_cpp_docs.md)

### `found`

```
        std::pair<size_t, size_t> block_row_id = {op_state->data_block_array_.size() - 1, last_data_block->row_count()};
        bool found = hash_tab...
```

[↑ Back to docs](physical_merge_aggregate_impl_cpp_docs.md)

### `func_return_type`

```

            auto func_return_type = agg_expression->aggregate_function_.return_type_;

```

[↑ Back to docs](physical_merge_aggregate_impl_cpp_docs.md)

### `function`

```
template <typename T>
using MathOperation = std::function<T(T, T)>;

```

[↑ Back to docs](physical_merge_aggregate_impl_cpp_docs.md)

### `function_name`

```

            auto function_name = agg_expression->aggregate_function_.GetFuncName();

```

[↑ Back to docs](physical_merge_aggregate_impl_cpp_docs.md)


## G

### `GetFuncName`

```

            auto function_name = agg_expression->aggregate_function_.GetFuncName();

```

[↑ Back to docs](physical_merge_aggregate_impl_cpp_docs.md)

### `GetInputData`

```
template <typename T>
T PhysicalMergeAggregate::GetInputData(MergeAggregateOperatorState *op_state, size_t block_index, size_t col_idx, size_t row_idx...
```

[↑ Back to docs](physical_merge_aggregate_impl_cpp_docs.md)

### `GetOrInsert`

```
        std::pair<size_t, size_t> block_row_id = {op_state->data_block_array_.size() - 1, last_data_block->row_count()};
        bool found = hash_tab...
```

[↑ Back to docs](physical_merge_aggregate_impl_cpp_docs.md)

### `GetOutputData`

```
template <typename T>
T PhysicalMergeAggregate::GetOutputData(MergeAggregateOperatorState *op_state, size_t block_index, size_t col_idx, size_t row_id...
```

[↑ Back to docs](physical_merge_aggregate_impl_cpp_docs.md)

### `GetValue`

```
T PhysicalMergeAggregate::GetInputData(MergeAggregateOperatorState *op_state, size_t block_index, size_t col_idx, size_t row_idx) {
    Value value = ...
```

[↑ Back to docs](physical_merge_aggregate_impl_cpp_docs.md)

### `GroupByMergeAggregateExecute`

```
    } else {
        GroupByMergeAggregateExecute(merge_aggregate_op_state);
    }
```

[↑ Back to docs](physical_merge_aggregate_impl_cpp_docs.md)

### `get`

```

    DataBlock *last_data_block = op_state->data_block_array_.back().get();
    for (size_t row_id = 0; row_id < input_block->row_count(); ++row_id) {
```

[↑ Back to docs](physical_merge_aggregate_impl_cpp_docs.md)

### `governing`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](physical_merge_aggregate_impl_cpp_docs.md)

### `group_count`

```
    auto *agg_op = static_cast<PhysicalAggregate *>(this->left());
    size_t group_count = agg_op->groups_.size();
    MergeHashTable &hash_table = o...
```

[↑ Back to docs](physical_merge_aggregate_impl_cpp_docs.md)

### `groupby_types`

```
    if (!hash_table.Initialized()) {
        std::vector<std::shared_ptr<DataType>> groupby_types;
        groupby_types.reserve(group_count);
```

[↑ Back to docs](physical_merge_aggregate_impl_cpp_docs.md)

### `groups_`

```
    auto agg_op = dynamic_cast<PhysicalAggregate *>(this->left());
    if (agg_op->groups_.size() == 0) {
        SimpleMergeAggregateExecute(merge_ag...
```

[↑ Back to docs](physical_merge_aggregate_impl_cpp_docs.md)


## H

### `HandleAggregateFunction`

```
                case LogicalType::kTinyInt: {
                    HandleAggregateFunction<TinyIntT>(function_name, op_state, col_idx, input_block_row_...
```

[↑ Back to docs](physical_merge_aggregate_impl_cpp_docs.md)

### `HandleCount`

```
        LOG_TRACE("COUNT");
        HandleCount<T>(op_state, col_idx, input_block_row_id, output_block_row_id);
    } else if (function_name == "MIN")...
```

[↑ Back to docs](physical_merge_aggregate_impl_cpp_docs.md)

### `HandleMax`

```
    } else if (function_name == "MAX") {
        HandleMax<T>(op_state, col_idx, input_block_row_id, output_block_row_id);
    } else if (function_nam...
```

[↑ Back to docs](physical_merge_aggregate_impl_cpp_docs.md)

### `HandleMin`

```
    } else if (function_name == "MIN") {
        HandleMin<T>(op_state, col_idx, input_block_row_id, output_block_row_id);
    } else if (function_nam...
```

[↑ Back to docs](physical_merge_aggregate_impl_cpp_docs.md)

### `HandleSum`

```
    } else if (function_name == "SUM") {
        HandleSum<T>(op_state, col_idx, input_block_row_id, output_block_row_id);
    } else if (function_nam...
```

[↑ Back to docs](physical_merge_aggregate_impl_cpp_docs.md)

### `hash_table`

```
import :infinity_exception;
import :hash_table;
import :column_vector;
```

[↑ Back to docs](physical_merge_aggregate_impl_cpp_docs.md)

### `hash_table_`

```
    size_t group_count = agg_op->groups_.size();
    MergeHashTable &hash_table = op_state->hash_table_;

```

[↑ Back to docs](physical_merge_aggregate_impl_cpp_docs.md)

### `https`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](physical_merge_aggregate_impl_cpp_docs.md)


## I

### `Implement`

```
                default: {
                    UnrecoverableError("Input value type not Implement");
                }
```

[↑ Back to docs](physical_merge_aggregate_impl_cpp_docs.md)

### `Inc`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](physical_merge_aggregate_impl_cpp_docs.md)

### `InfiniFlow`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](physical_merge_aggregate_impl_cpp_docs.md)

### `Init`

```

void PhysicalMergeAggregate::Init(QueryContext *query_context) {}

```

[↑ Back to docs](physical_merge_aggregate_impl_cpp_docs.md)

### `Initialized`

```
    auto &input_block = op_state->input_data_block_;
    if (!hash_table.Initialized()) {
        std::vector<std::shared_ptr<DataType>> groupby_types...
```

[↑ Back to docs](physical_merge_aggregate_impl_cpp_docs.md)

### `Input`

```

        LOG_TRACE("PhysicalMergeAggregate::Input is complete");
        for (auto &output_block : merge_aggregate_op_state->data_block_array_) {
```

[↑ Back to docs](physical_merge_aggregate_impl_cpp_docs.md)

### `IntegerT`

```
                case LogicalType::kInteger: {
                    HandleAggregateFunction<IntegerT>(function_name, op_state, col_idx, input_block_row_...
```

[↑ Back to docs](physical_merge_aggregate_impl_cpp_docs.md)

### `i64`

```
        groupby_types.reserve(group_count);
        for (i64 idx = 0; auto &expr : agg_op->groups_) {
            std::shared_ptr<ColumnDef> col_def =
```

[↑ Back to docs](physical_merge_aggregate_impl_cpp_docs.md)

### `idx`

```
        groupby_types.reserve(group_count);
        for (i64 idx = 0; auto &expr : agg_op->groups_) {
            std::shared_ptr<ColumnDef> col_def =
```

[↑ Back to docs](physical_merge_aggregate_impl_cpp_docs.md)

### `impl`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](physical_merge_aggregate_impl_cpp_docs.md)

### `implied`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](physical_merge_aggregate_impl_cpp_docs.md)

### `import`

```

import :physical_merge_aggregate;
import :query_context;
```

[↑ Back to docs](physical_merge_aggregate_impl_cpp_docs.md)

### `infinity`

```

module infinity_core:physical_merge_aggregate.impl;

```

[↑ Back to docs](physical_merge_aggregate_impl_cpp_docs.md)

### `infinity_core`

```

module infinity_core:physical_merge_aggregate.impl;

```

[↑ Back to docs](physical_merge_aggregate_impl_cpp_docs.md)

### `infinity_exception`

```
import :aggregate_expression;
import :infinity_exception;
import :hash_table;
```

[↑ Back to docs](physical_merge_aggregate_impl_cpp_docs.md)

### `input`

```

    if (merge_aggregate_op_state->input_complete_) {

```

[↑ Back to docs](physical_merge_aggregate_impl_cpp_docs.md)

### `input_block`

```

    auto &input_block = op_state->input_data_block_;
    if (!hash_table.Initialized()) {
```

[↑ Back to docs](physical_merge_aggregate_impl_cpp_docs.md)

### `input_block_id`

```
                                        const std::pair<size_t, size_t> &output_block_row_id) {
    const auto &[input_block_id, input_row_id] = input...
```

[↑ Back to docs](physical_merge_aggregate_impl_cpp_docs.md)

### `input_block_row_id`

```
        size_t agg_count = agg_op->aggregates_.size();
        std::pair<size_t, size_t> input_block_row_id = {0, row_id};
        for (size_t col_idx...
```

[↑ Back to docs](physical_merge_aggregate_impl_cpp_docs.md)

### `input_complete_`

```

    if (merge_aggregate_op_state->input_complete_) {

```

[↑ Back to docs](physical_merge_aggregate_impl_cpp_docs.md)

### `input_data_block_`

```

    auto &input_block = op_state->input_data_block_;
    if (!hash_table.Initialized()) {
```

[↑ Back to docs](physical_merge_aggregate_impl_cpp_docs.md)

### `input_groupby_columns`

```

    std::vector<std::shared_ptr<ColumnVector>> input_groupby_columns(input_block->column_vectors.begin(),
                                           ...
```

[↑ Back to docs](physical_merge_aggregate_impl_cpp_docs.md)

### `input_row_id`

```
                                        const std::pair<size_t, size_t> &output_block_row_id) {
    const auto &[input_block_id, input_row_id] = input...
```

[↑ Back to docs](physical_merge_aggregate_impl_cpp_docs.md)

### `internal_types`

```

import internal_types;
import data_type;
```

[↑ Back to docs](physical_merge_aggregate_impl_cpp_docs.md)


## K

### `KIND`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](physical_merge_aggregate_impl_cpp_docs.md)


## L

### `LICENSE`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](physical_merge_aggregate_impl_cpp_docs.md)

### `LOG_TRACE`

```

        LOG_TRACE("PhysicalMergeAggregate::Input is complete");
        for (auto &output_block : merge_aggregate_op_state->data_block_array_) {
```

[↑ Back to docs](physical_merge_aggregate_impl_cpp_docs.md)

### `License`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](physical_merge_aggregate_impl_cpp_docs.md)

### `Licensed`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](physical_merge_aggregate_impl_cpp_docs.md)

### `LogicalType`

```
                LOG_TRACE("Physical MergeAggregate execute remain block");
                case LogicalType::kTinyInt: {
                    HandleAgg...
```

[↑ Back to docs](physical_merge_aggregate_impl_cpp_docs.md)

### `language`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](physical_merge_aggregate_impl_cpp_docs.md)

### `last_data_block`

```

    DataBlock *last_data_block = op_state->data_block_array_.back().get();
    for (size_t row_id = 0; row_id < input_block->row_count(); ++row_id) {
```

[↑ Back to docs](physical_merge_aggregate_impl_cpp_docs.md)

### `law`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](physical_merge_aggregate_impl_cpp_docs.md)

### `left`

```
    auto merge_aggregate_op_state = static_cast<MergeAggregateOperatorState *>(operator_state);
    auto agg_op = dynamic_cast<PhysicalAggregate *>(th...
```

[↑ Back to docs](physical_merge_aggregate_impl_cpp_docs.md)

### `licenses`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](physical_merge_aggregate_impl_cpp_docs.md)

### `limitations`

```
// See the License for the specific language governing permissions and
// limitations under the License.

```

[↑ Back to docs](physical_merge_aggregate_impl_cpp_docs.md)

### `logger`

```
import :operator_state;
import :logger;
import :value;
```

[↑ Back to docs](physical_merge_aggregate_impl_cpp_docs.md)

### `logical_type`

```
import column_def;
import logical_type;

```

[↑ Back to docs](physical_merge_aggregate_impl_cpp_docs.md)


## M

### `MAX`

```
        HandleMin<T>(op_state, col_idx, input_block_row_id, output_block_row_id);
    } else if (function_name == "MAX") {
        HandleMax<T>(op_sta...
```

[↑ Back to docs](physical_merge_aggregate_impl_cpp_docs.md)

### `MIN`

```
        HandleCount<T>(op_state, col_idx, input_block_row_id, output_block_row_id);
    } else if (function_name == "MIN") {
        HandleMin<T>(op_s...
```

[↑ Back to docs](physical_merge_aggregate_impl_cpp_docs.md)

### `MakeUniquePtr`

```
            std::vector<std::shared_ptr<DataType>> types = last_data_block->types();
            op_state->data_block_array_.emplace_back(DataBlock::M...
```

[↑ Back to docs](physical_merge_aggregate_impl_cpp_docs.md)

### `MathOperation`

```
template <typename T>
using MathOperation = std::function<T(T, T)>;

```

[↑ Back to docs](physical_merge_aggregate_impl_cpp_docs.md)

### `MergeAggregate`

```

void PhysicalMergeAggregate::Init(QueryContext *query_context) {}

```

[↑ Back to docs](physical_merge_aggregate_impl_cpp_docs.md)

### `MergeAggregateOperatorState`

```

    auto merge_aggregate_op_state = static_cast<MergeAggregateOperatorState *>(operator_state);
    auto agg_op = dynamic_cast<PhysicalAggregate *>(t...
```

[↑ Back to docs](physical_merge_aggregate_impl_cpp_docs.md)

### `MergeHashTable`

```
    size_t group_count = agg_op->groups_.size();
    MergeHashTable &hash_table = op_state->hash_table_;

```

[↑ Back to docs](physical_merge_aggregate_impl_cpp_docs.md)

### `make_shared`

```
            std::shared_ptr<ColumnDef> col_def =
                std::make_shared<ColumnDef>(idx, std::make_shared<DataType>(expr->Type()), expr->Name...
```

[↑ Back to docs](physical_merge_aggregate_impl_cpp_docs.md)

### `may`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](physical_merge_aggregate_impl_cpp_docs.md)

### `merge_aggregate_op_state`

```

    auto merge_aggregate_op_state = static_cast<MergeAggregateOperatorState *>(operator_state);
    auto agg_op = dynamic_cast<PhysicalAggregate *>(t...
```

[↑ Back to docs](physical_merge_aggregate_impl_cpp_docs.md)

### `module`

```

module infinity_core:physical_merge_aggregate.impl;

```

[↑ Back to docs](physical_merge_aggregate_impl_cpp_docs.md)

### `move`

```
        hash_table.Append(input_groupby_columns, 0, input_block->row_count());
        op_state->data_block_array_.emplace_back(std::move(input_block)...
```

[↑ Back to docs](physical_merge_aggregate_impl_cpp_docs.md)


## N

### `Name`

```
            std::shared_ptr<ColumnDef> col_def =
                std::make_shared<ColumnDef>(idx, std::make_shared<DataType>(expr->Type()), expr->Name...
```

[↑ Back to docs](physical_merge_aggregate_impl_cpp_docs.md)

### `namespace`

```

namespace infinity {

```

[↑ Back to docs](physical_merge_aggregate_impl_cpp_docs.md)

### `new_value`

```
    T output = GetOutputData<T>(op_state, output_block_id, col_idx, output_row_id);
    T new_value = operation(input, output);
    WriteValueAtPositi...
```

[↑ Back to docs](physical_merge_aggregate_impl_cpp_docs.md)

### `not`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](physical_merge_aggregate_impl_cpp_docs.md)

### `nullptr`

```

    if (input_block == nullptr) {
        return;
```

[↑ Back to docs](physical_merge_aggregate_impl_cpp_docs.md)


## O

### `OperatorState`

```

bool PhysicalMergeAggregate::Execute(QueryContext *query_context, OperatorState *operator_state) {

```

[↑ Back to docs](physical_merge_aggregate_impl_cpp_docs.md)

### `obtain`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](physical_merge_aggregate_impl_cpp_docs.md)

### `op_state`

```

    auto merge_aggregate_op_state = static_cast<MergeAggregateOperatorState *>(operator_state);
    auto agg_op = dynamic_cast<PhysicalAggregate *>(t...
```

[↑ Back to docs](physical_merge_aggregate_impl_cpp_docs.md)

### `operation`

```
void PhysicalMergeAggregate::UpdateData(MergeAggregateOperatorState *op_state,
                                        MathOperation<T> operation,
   ...
```

[↑ Back to docs](physical_merge_aggregate_impl_cpp_docs.md)

### `operator_state`

```
import :query_context;
import :operator_state;
import :logger;
```

[↑ Back to docs](physical_merge_aggregate_impl_cpp_docs.md)

### `org`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](physical_merge_aggregate_impl_cpp_docs.md)

### `output`

```
        LOG_TRACE("PhysicalMergeAggregate::Input is complete");
        for (auto &output_block : merge_aggregate_op_state->data_block_array_) {
     ...
```

[↑ Back to docs](physical_merge_aggregate_impl_cpp_docs.md)

### `output_block`

```
        LOG_TRACE("PhysicalMergeAggregate::Input is complete");
        for (auto &output_block : merge_aggregate_op_state->data_block_array_) {
     ...
```

[↑ Back to docs](physical_merge_aggregate_impl_cpp_docs.md)

### `output_block_id`

```
    const auto &[input_block_id, input_row_id] = input_block_row_id;
    const auto &[output_block_id, output_row_id] = output_block_row_id;
    T inp...
```

[↑ Back to docs](physical_merge_aggregate_impl_cpp_docs.md)

### `output_block_row_id`

```
                                                     const std::pair<size_t, size_t> &input_block_row_id,
                                            ...
```

[↑ Back to docs](physical_merge_aggregate_impl_cpp_docs.md)

### `output_row_id`

```
    const auto &[input_block_id, input_row_id] = input_block_row_id;
    const auto &[output_block_id, output_row_id] = output_block_row_id;
    T inp...
```

[↑ Back to docs](physical_merge_aggregate_impl_cpp_docs.md)


## P

### `Physical`

```

void PhysicalMergeAggregate::Init(QueryContext *query_context) {}

```

[↑ Back to docs](physical_merge_aggregate_impl_cpp_docs.md)

### `PhysicalAggregate`

```
    auto merge_aggregate_op_state = static_cast<MergeAggregateOperatorState *>(operator_state);
    auto agg_op = dynamic_cast<PhysicalAggregate *>(th...
```

[↑ Back to docs](physical_merge_aggregate_impl_cpp_docs.md)

### `PhysicalMergeAggregate`

```

void PhysicalMergeAggregate::Init(QueryContext *query_context) {}

```

[↑ Back to docs](physical_merge_aggregate_impl_cpp_docs.md)

### `pair`

```
        }
        std::pair<size_t, size_t> block_row_id = {op_state->data_block_array_.size() - 1, last_data_block->row_count()};
        bool found ...
```

[↑ Back to docs](physical_merge_aggregate_impl_cpp_docs.md)

### `permissions`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](physical_merge_aggregate_impl_cpp_docs.md)

### `physical_aggregate`

```
import :data_block;
import :physical_aggregate;
import :aggregate_expression;
```

[↑ Back to docs](physical_merge_aggregate_impl_cpp_docs.md)

### `physical_merge_aggregate`

```

module infinity_core:physical_merge_aggregate.impl;

```

[↑ Back to docs](physical_merge_aggregate_impl_cpp_docs.md)


## Q

### `QueryContext`

```

void PhysicalMergeAggregate::Init(QueryContext *query_context) {}

```

[↑ Back to docs](physical_merge_aggregate_impl_cpp_docs.md)

### `query_context`

```
import :physical_merge_aggregate;
import :query_context;
import :operator_state;
```

[↑ Back to docs](physical_merge_aggregate_impl_cpp_docs.md)


## R

### `remain`

```
            switch (func_return_type.type()) {
                LOG_TRACE("Physical MergeAggregate execute remain block");
                case Logical...
```

[↑ Back to docs](physical_merge_aggregate_impl_cpp_docs.md)

### `required`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](physical_merge_aggregate_impl_cpp_docs.md)

### `reserve`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](physical_merge_aggregate_impl_cpp_docs.md)

### `reserved`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](physical_merge_aggregate_impl_cpp_docs.md)

### `return`

```
        merge_aggregate_op_state->SetComplete();
        return true;
    }
```

[↑ Back to docs](physical_merge_aggregate_impl_cpp_docs.md)

### `return_type_`

```

            auto func_return_type = agg_expression->aggregate_function_.return_type_;

```

[↑ Back to docs](physical_merge_aggregate_impl_cpp_docs.md)

### `rights`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](physical_merge_aggregate_impl_cpp_docs.md)

### `row_count`

```
    if (op_state->data_block_array_.empty()) {
        hash_table.Append(input_groupby_columns, 0, input_block->row_count());
        op_state->data_b...
```

[↑ Back to docs](physical_merge_aggregate_impl_cpp_docs.md)

### `row_id`

```
    DataBlock *last_data_block = op_state->data_block_array_.back().get();
    for (size_t row_id = 0; row_id < input_block->row_count(); ++row_id) {
...
```

[↑ Back to docs](physical_merge_aggregate_impl_cpp_docs.md)

### `row_idx`

```
template <typename T>
T PhysicalMergeAggregate::GetInputData(MergeAggregateOperatorState *op_state, size_t block_index, size_t col_idx, size_t row_idx...
```

[↑ Back to docs](physical_merge_aggregate_impl_cpp_docs.md)


## S

### `SUM`

```
        HandleMax<T>(op_state, col_idx, input_block_row_id, output_block_row_id);
    } else if (function_name == "SUM") {
        HandleSum<T>(op_sta...
```

[↑ Back to docs](physical_merge_aggregate_impl_cpp_docs.md)

### `See`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](physical_merge_aggregate_impl_cpp_docs.md)

### `SetComplete`

```

        merge_aggregate_op_state->SetComplete();
        return true;
```

[↑ Back to docs](physical_merge_aggregate_impl_cpp_docs.md)

### `SetValue`

```
                                                  T value) {
    op_state->data_block_array_[block_index]->SetValue(col_idx, row_idx, CreateValue(valu...
```

[↑ Back to docs](physical_merge_aggregate_impl_cpp_docs.md)

### `SimpleMergeAggregateExecute`

```
    if (agg_op->groups_.size() == 0) {
        SimpleMergeAggregateExecute(merge_aggregate_op_state);
    } else {
```

[↑ Back to docs](physical_merge_aggregate_impl_cpp_docs.md)

### `SmallIntT`

```
                case LogicalType::kSmallInt: {
                    HandleAggregateFunction<SmallIntT>(function_name, op_state, col_idx, input_block_ro...
```

[↑ Back to docs](physical_merge_aggregate_impl_cpp_docs.md)

### `set`

```
            std::shared_ptr<ColumnDef> col_def =
                std::make_shared<ColumnDef>(idx, std::make_shared<DataType>(expr->Type()), expr->Name...
```

[↑ Back to docs](physical_merge_aggregate_impl_cpp_docs.md)

### `shared_ptr`

```
    if (!hash_table.Initialized()) {
        std::vector<std::shared_ptr<DataType>> groupby_types;
        groupby_types.reserve(group_count);
```

[↑ Back to docs](physical_merge_aggregate_impl_cpp_docs.md)

### `size`

```
    auto agg_op = dynamic_cast<PhysicalAggregate *>(this->left());
    if (agg_op->groups_.size() == 0) {
        SimpleMergeAggregateExecute(merge_ag...
```

[↑ Back to docs](physical_merge_aggregate_impl_cpp_docs.md)

### `size_t`

```
    auto *agg_op = static_cast<PhysicalAggregate *>(this->left());
    size_t group_count = agg_op->groups_.size();
    MergeHashTable &hash_table = o...
```

[↑ Back to docs](physical_merge_aggregate_impl_cpp_docs.md)

### `software`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](physical_merge_aggregate_impl_cpp_docs.md)

### `specific`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](physical_merge_aggregate_impl_cpp_docs.md)

### `static_cast`

```

    auto merge_aggregate_op_state = static_cast<MergeAggregateOperatorState *>(operator_state);
    auto agg_op = dynamic_cast<PhysicalAggregate *>(t...
```

[↑ Back to docs](physical_merge_aggregate_impl_cpp_docs.md)

### `std`

```

import std;
import third_party;
```

[↑ Back to docs](physical_merge_aggregate_impl_cpp_docs.md)

### `string`

```
template <typename T>
void PhysicalMergeAggregate::HandleAggregateFunction(const std::string &function_name,
                                         ...
```

[↑ Back to docs](physical_merge_aggregate_impl_cpp_docs.md)

### `switch`

```

            switch (func_return_type.type()) {
                LOG_TRACE("Physical MergeAggregate execute remain block");
```

[↑ Back to docs](physical_merge_aggregate_impl_cpp_docs.md)


## T

### `TinyIntT`

```
                case LogicalType::kTinyInt: {
                    HandleAggregateFunction<TinyIntT>(function_name, op_state, col_idx, input_block_row_...
```

[↑ Back to docs](physical_merge_aggregate_impl_cpp_docs.md)

### `Type`

```
    if (!hash_table.Initialized()) {
        std::vector<std::shared_ptr<DataType>> groupby_types;
        groupby_types.reserve(group_count);
```

[↑ Back to docs](physical_merge_aggregate_impl_cpp_docs.md)

### `template`

```

template <typename T>
using MathOperation = std::function<T(T, T)>;
```

[↑ Back to docs](physical_merge_aggregate_impl_cpp_docs.md)

### `the`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](physical_merge_aggregate_impl_cpp_docs.md)

### `third_party`

```
import std;
import third_party;

```

[↑ Back to docs](physical_merge_aggregate_impl_cpp_docs.md)

### `this`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](physical_merge_aggregate_impl_cpp_docs.md)

### `true`

```
        merge_aggregate_op_state->SetComplete();
        return true;
    }
```

[↑ Back to docs](physical_merge_aggregate_impl_cpp_docs.md)

### `type`

```

import internal_types;
import data_type;
```

[↑ Back to docs](physical_merge_aggregate_impl_cpp_docs.md)

### `typename`

```

template <typename T>
using MathOperation = std::function<T(T, T)>;
```

[↑ Back to docs](physical_merge_aggregate_impl_cpp_docs.md)

### `types`

```

import internal_types;
import data_type;
```

[↑ Back to docs](physical_merge_aggregate_impl_cpp_docs.md)


## U

### `Unless`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](physical_merge_aggregate_impl_cpp_docs.md)

### `UnrecoverableError`

```
                default: {
                    UnrecoverableError("Input value type not Implement");
                }
```

[↑ Back to docs](physical_merge_aggregate_impl_cpp_docs.md)

### `UpdateData`

```
    MathOperation<T> minOperation = [](T a, T b) -> T { return (a < b) ? a : b; };
    UpdateData<T>(op_state, minOperation, col_idx, input_block_row_...
```

[↑ Back to docs](physical_merge_aggregate_impl_cpp_docs.md)

### `under`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](physical_merge_aggregate_impl_cpp_docs.md)

### `use`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](physical_merge_aggregate_impl_cpp_docs.md)

### `using`

```
template <typename T>
using MathOperation = std::function<T(T, T)>;

```

[↑ Back to docs](physical_merge_aggregate_impl_cpp_docs.md)


## V

### `Value`

```
T PhysicalMergeAggregate::GetInputData(MergeAggregateOperatorState *op_state, size_t block_index, size_t col_idx, size_t row_idx) {
    Value value = ...
```

[↑ Back to docs](physical_merge_aggregate_impl_cpp_docs.md)

### `Version`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](physical_merge_aggregate_impl_cpp_docs.md)

### `value`

```
import :logger;
import :value;
import :data_block;
```

[↑ Back to docs](physical_merge_aggregate_impl_cpp_docs.md)

### `vector`

```
import :hash_table;
import :column_vector;

```

[↑ Back to docs](physical_merge_aggregate_impl_cpp_docs.md)

### `void`

```

void PhysicalMergeAggregate::Init(QueryContext *query_context) {}

```

[↑ Back to docs](physical_merge_aggregate_impl_cpp_docs.md)


## W

### `WARRANTIES`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](physical_merge_aggregate_impl_cpp_docs.md)

### `WITHOUT`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](physical_merge_aggregate_impl_cpp_docs.md)

### `WriteValueAtPosition`

```
template <typename T>
void PhysicalMergeAggregate::WriteValueAtPosition(MergeAggregateOperatorState *op_state,
                                       ...
```

[↑ Back to docs](physical_merge_aggregate_impl_cpp_docs.md)

### `with`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](physical_merge_aggregate_impl_cpp_docs.md)

### `writing`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](physical_merge_aggregate_impl_cpp_docs.md)

### `www`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](physical_merge_aggregate_impl_cpp_docs.md)


## Y

### `You`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](physical_merge_aggregate_impl_cpp_docs.md)

### `you`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](physical_merge_aggregate_impl_cpp_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
