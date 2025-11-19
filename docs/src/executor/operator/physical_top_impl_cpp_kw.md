# Keywords Index: physical_top_impl.cpp

**Source:** `src/executor/operator/physical_top_impl.cpp`
**Total Keywords:** 317

---


## A

### `ANY`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](physical_top_impl_cpp_docs.md)

### `All`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](physical_top_impl_cpp_docs.md)

### `Apache`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](physical_top_impl_cpp_docs.md)

### `AppendWith`

```
            }
            output_block_ptr->AppendWith(input_block_ptr, row_id, 1);
            ++output_block_row_id;
```

[↑ Back to docs](physical_top_impl_cpp_docs.md)

### `accumulate`

```
    std::swap(input_data_block_array, output_data_block_array);
    size_t total_hits_row_count = std::accumulate(input_data_block_array.begin(), inpu...
```

[↑ Back to docs](physical_top_impl_cpp_docs.md)

### `agreed`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](physical_top_impl_cpp_docs.md)

### `always`

```

// Behavior now: always sort the output results, and `PhysicalTop::Execute()` may run multiple times.
bool PhysicalTop::Execute(QueryContext *, Opera...
```

[↑ Back to docs](physical_top_impl_cpp_docs.md)

### `and`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](physical_top_impl_cpp_docs.md)

### `apache`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](physical_top_impl_cpp_docs.md)

### `applicable`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](physical_top_impl_cpp_docs.md)

### `assume`

```
            // u32 need_capacity = Min(DEFAULT_BLOCK_CAPACITY, row_cnt);
            u32 need_capacity = DEFAULT_BLOCK_CAPACITY; // need to assume ful...
```

[↑ Back to docs](physical_top_impl_cpp_docs.md)

### `auto`

```
    const u32 sort_expr_count = expressions.size();
    for (auto &data_block_ptr : data_block_array) {
        std::vector<std::shared_ptr<ColumnVect...
```

[↑ Back to docs](physical_top_impl_cpp_docs.md)


## B

### `BASIS`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](physical_top_impl_cpp_docs.md)

### `BFloat16T`

```
        case LogicalType::kBFloat16: {
            return PhysicalTopCompareSingleValue<compare_order, BFloat16T>::Compare;
        }
```

[↑ Back to docs](physical_top_impl_cpp_docs.md)

### `BaseExpression`

```

std::vector<std::vector<std::shared_ptr<ColumnVector>>> TopSolver::GetEvalColumns(const std::vector<std::shared_ptr<BaseExpression>> &expressions,
  ...
```

[↑ Back to docs](physical_top_impl_cpp_docs.md)

### `Behavior`

```

// Behavior now: always sort the output results, and `PhysicalTop::Execute()` may run multiple times.
bool PhysicalTop::Execute(QueryContext *, Opera...
```

[↑ Back to docs](physical_top_impl_cpp_docs.md)

### `BigIntT`

```
        case LogicalType::kBigInt: {
            return PhysicalTopCompareSingleValue<compare_order, BigIntT>::Compare;
        }
```

[↑ Back to docs](physical_top_impl_cpp_docs.md)

### `BinaryGenerateBoolean`

```
// general template for POD types without three-way comparison but with operator< and operator==
template <OrderType compare_order, BinaryGenerateBool...
```

[↑ Back to docs](physical_top_impl_cpp_docs.md)

### `BooleanT`

```

// template for VarcharT and BooleanT types with three-way comparison method
template <OrderType compare_order, BinaryGenerateBoolean T>
```

[↑ Back to docs](physical_top_impl_cpp_docs.md)

### `BuildTop`

```
    });
    // PhysicalPlanner::BuildTop() initialized `limit_` as `offset + limit`
    TopSolver top_solver(limit_, prefer_left_function_, sort_expre...
```

[↑ Back to docs](physical_top_impl_cpp_docs.md)

### `base_expression`

```
import :operator_state;
import :base_expression;
import :expression_state;
```

[↑ Back to docs](physical_top_impl_cpp_docs.md)

### `begin`

```
    std::vector<std::pair<u32, u32>> block_row_ids; //(block_idx, row_idx)
    std::priority_queue pq(block_row_ids.begin(), block_row_ids.begin(), cu...
```

[↑ Back to docs](physical_top_impl_cpp_docs.md)

### `block`

```
import :expression_state;
import :data_block;
import :value_expression;
```

[↑ Back to docs](physical_top_impl_cpp_docs.md)

### `block_id`

```
    };
    std::vector<std::pair<u32, u32>> block_row_ids; //(block_idx, row_idx)
    std::priority_queue pq(block_row_ids.begin(), block_row_ids.begi...
```

[↑ Back to docs](physical_top_impl_cpp_docs.md)

### `block_idx`

```
    };
    std::vector<std::pair<u32, u32>> block_row_ids; //(block_idx, row_idx)
    std::priority_queue pq(block_row_ids.begin(), block_row_ids.begi...
```

[↑ Back to docs](physical_top_impl_cpp_docs.md)

### `block_row_cnt`

```
        for (; block_idx < input_data_block_array.size(); block_idx++) {
            u32 block_row_cnt = input_data_block_array[block_idx]->row_count(...
```

[↑ Back to docs](physical_top_impl_cpp_docs.md)

### `block_row_id`

```
    };
    std::vector<std::pair<u32, u32>> block_row_ids; //(block_idx, row_idx)
    std::priority_queue pq(block_row_ids.begin(), block_row_ids.begi...
```

[↑ Back to docs](physical_top_impl_cpp_docs.md)

### `block_row_ids`

```
    };
    std::vector<std::pair<u32, u32>> block_row_ids; //(block_idx, row_idx)
    std::priority_queue pq(block_row_ids.begin(), block_row_ids.begi...
```

[↑ Back to docs](physical_top_impl_cpp_docs.md)

### `blocks`

```
    {
        // prepare output blocks
        i64 row_cnt = selected_row_ids.size();
```

[↑ Back to docs](physical_top_impl_cpp_docs.md)

### `bool`

```
    // Using a lambda to compare elements with proper capture
    auto custom_less = [this, &eval_columns](const std::pair<u32, u32> &x, const std::pa...
```

[↑ Back to docs](physical_top_impl_cpp_docs.md)

### `break`

```
            if (skipped + block_row_cnt > offset)
                break;
            skipped += block_row_cnt;
```

[↑ Back to docs](physical_top_impl_cpp_docs.md)

### `but`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](physical_top_impl_cpp_docs.md)


## C

### `CONDITIONS`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](physical_top_impl_cpp_docs.md)

### `ColumnValueReader`

```
    Compare(const std::shared_ptr<ColumnVector> &left_col, u32 left_id, const std::shared_ptr<ColumnVector> &right_col, u32 right_id) {
        Column...
```

[↑ Back to docs](physical_top_impl_cpp_docs.md)

### `ColumnVector`

```

std::vector<std::vector<std::shared_ptr<ColumnVector>>> TopSolver::GetEvalColumns(const std::vector<std::shared_ptr<BaseExpression>> &expressions,
  ...
```

[↑ Back to docs](physical_top_impl_cpp_docs.md)

### `Compare`

```
    auto custom_less = [this, &eval_columns](const std::pair<u32, u32> &x, const std::pair<u32, u32> &y) -> bool {
        return prefer_left_function...
```

[↑ Back to docs](physical_top_impl_cpp_docs.md)

### `CompareTwoRowAndPreferLeft`

```
    }
    prefer_left_function_ = CompareTwoRowAndPreferLeft(std::move(sort_functions));
}
```

[↑ Back to docs](physical_top_impl_cpp_docs.md)

### `Complete`

```
    }
    if (prev_op_state->Complete()) {
        top_solver.Finalize(output_data_block_array, execution_count, offset_);
```

[↑ Back to docs](physical_top_impl_cpp_docs.md)

### `Copyright`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](physical_top_impl_cpp_docs.md)

### `CreateState`

```
    for (size_t i = 0; i < expressions_.size(); i++) {
        auto expr_state = ExpressionState::CreateState(expressions_[i]);
        expr_states_.p...
```

[↑ Back to docs](physical_top_impl_cpp_docs.md)

### `capacity`

```
            auto data_block = DataBlock::MakeUniquePtr();
            // u32 need_capacity = Min(DEFAULT_BLOCK_CAPACITY, row_cnt);
            u32 nee...
```

[↑ Back to docs](physical_top_impl_cpp_docs.md)

### `capture`

```
    std::vector<std::vector<std::shared_ptr<ColumnVector>>> eval_columns = GetEvalColumns(expressions_, expr_states_, input_data_block_array);
    // ...
```

[↑ Back to docs](physical_top_impl_cpp_docs.md)

### `case`

```
    switch (auto switch_type = sort_expression->Type().type(); switch_type) {
        case LogicalType::kBoolean: {
            return PhysicalTopComp...
```

[↑ Back to docs](physical_top_impl_cpp_docs.md)

### `clear`

```
            u32 limit = std::min(limit_, (u32)input_data_block_array[block_idx]->row_count());
            block_row_ids.clear();
            for (siz...
```

[↑ Back to docs](physical_top_impl_cpp_docs.md)

### `column_vector`

```
import :value_expression;
import :column_vector;
import :infinity_exception;
```

[↑ Back to docs](physical_top_impl_cpp_docs.md)

### `compare`

```
    std::vector<std::vector<std::shared_ptr<ColumnVector>>> eval_columns = GetEvalColumns(expressions_, expr_states_, input_data_block_array);
    // ...
```

[↑ Back to docs](physical_top_impl_cpp_docs.md)

### `compare_order`

```
// general template for POD types without three-way comparison but with operator< and operator==
template <OrderType compare_order, BinaryGenerateBool...
```

[↑ Back to docs](physical_top_impl_cpp_docs.md)

### `compare_prefer_left`

```
    Compare(const std::shared_ptr<ColumnVector> &left_col, u32 left_id, const std::shared_ptr<ColumnVector> &right_col, u32 right_id) {
        auto c...
```

[↑ Back to docs](physical_top_impl_cpp_docs.md)

### `comparison`

```
            // Using a lambda to compare elements with proper capture
            // Need to get eval_columns first for Finalize comparison
          ...
```

[↑ Back to docs](physical_top_impl_cpp_docs.md)

### `compliance`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](physical_top_impl_cpp_docs.md)

### `concept`

```
template <typename T>
concept ThreeWayComparePOD = PODValueType<T> and requires(T a, T b) {
    { a <=> b } -> std::convertible_to<std::strong_orderin...
```

[↑ Back to docs](physical_top_impl_cpp_docs.md)

### `const`

```

std::vector<std::vector<std::shared_ptr<ColumnVector>>> TopSolver::GetEvalColumns(const std::vector<std::shared_ptr<BaseExpression>> &expressions,
  ...
```

[↑ Back to docs](physical_top_impl_cpp_docs.md)

### `constexpr`

```
        auto compare_prefer_left = [](const T &x, const T &y) -> bool {
            if constexpr (compare_order == OrderType::kAsc) {
                ...
```

[↑ Back to docs](physical_top_impl_cpp_docs.md)

### `convertible_to`

```
concept ThreeWayComparePOD = PODValueType<T> and requires(T a, T b) {
    { a <=> b } -> std::convertible_to<std::strong_ordering>;
};
```

[↑ Back to docs](physical_top_impl_cpp_docs.md)

### `copy`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](physical_top_impl_cpp_docs.md)

### `current_block_row_id`

```
        for (size_t j = 0; j < input_data_block_array[i]->row_count(); j++) {
            std::pair<u32, u32> current_block_row_id = std::make_pair<u3...
```

[↑ Back to docs](physical_top_impl_cpp_docs.md)

### `custom_less`

```
    // Using a lambda to compare elements with proper capture
    auto custom_less = [this, &eval_columns](const std::pair<u32, u32> &x, const std::pa...
```

[↑ Back to docs](physical_top_impl_cpp_docs.md)


## D

### `DEFAULT_BLOCK_CAPACITY`

```
            auto data_block = DataBlock::MakeUniquePtr();
            // u32 need_capacity = Min(DEFAULT_BLOCK_CAPACITY, row_cnt);
            u32 nee...
```

[↑ Back to docs](physical_top_impl_cpp_docs.md)

### `DataBlock`

```
                                                                                  std::vector<std::shared_ptr<ExpressionState>> &expr_states,
        ...
```

[↑ Back to docs](physical_top_impl_cpp_docs.md)

### `DataType`

```
                // need to initialize the result vector
                result_vector = std::make_shared<ColumnVector>(std::make_shared<DataType>(expr...
```

[↑ Back to docs](physical_top_impl_cpp_docs.md)

### `DateT`

```
        case LogicalType::kDate: {
            return PhysicalTopCompareSingleValue<compare_order, DateT>::Compare;
        }
```

[↑ Back to docs](physical_top_impl_cpp_docs.md)

### `DateTimeT`

```
        case LogicalType::kDateTime: {
            return PhysicalTopCompareSingleValue<compare_order, DateTimeT>::Compare;
        }
```

[↑ Back to docs](physical_top_impl_cpp_docs.md)

### `DoubleT`

```
        case LogicalType::kDouble: {
            return PhysicalTopCompareSingleValue<compare_order, DoubleT>::Compare;
        }
```

[↑ Back to docs](physical_top_impl_cpp_docs.md)

### `data`

```
import :expression_state;
import :data_block;
import :value_expression;
```

[↑ Back to docs](physical_top_impl_cpp_docs.md)

### `data_block`

```
import :expression_state;
import :data_block;
import :value_expression;
```

[↑ Back to docs](physical_top_impl_cpp_docs.md)

### `data_block_array`

```
                                                                                  std::vector<std::shared_ptr<ExpressionState>> &expr_states,
        ...
```

[↑ Back to docs](physical_top_impl_cpp_docs.md)

### `data_block_array_`

```
    auto prev_op_state = top_operator_state->prev_op_state_;
    auto &input_data_block_array = prev_op_state->data_block_array_;
    auto &output_dat...
```

[↑ Back to docs](physical_top_impl_cpp_docs.md)

### `data_block_ptr`

```
    const u32 sort_expr_count = expressions.size();
    for (auto &data_block_ptr : data_block_array) {
        std::vector<std::shared_ptr<ColumnVect...
```

[↑ Back to docs](physical_top_impl_cpp_docs.md)

### `data_type`

```
import select_statement;
import data_type;

```

[↑ Back to docs](physical_top_impl_cpp_docs.md)

### `db_types`

```
                              std::vector<std::unique_ptr<DataBlock>> &output_data_block_array) {
    auto const &db_types = input_data_block_array[0]...
```

[↑ Back to docs](physical_top_impl_cpp_docs.md)

### `default`

```
import :expression_evaluator;
import :default_values;
import :expression_type;
```

[↑ Back to docs](physical_top_impl_cpp_docs.md)

### `default_values`

```
import :expression_evaluator;
import :default_values;
import :expression_type;
```

[↑ Back to docs](physical_top_impl_cpp_docs.md)

### `distributed`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](physical_top_impl_cpp_docs.md)


## E

### `Execute`

```
            }
            expr_evaluator.Execute(expr, expr_states[expr_id], result_vector);
            results.emplace_back(std::move(result_vector)...
```

[↑ Back to docs](physical_top_impl_cpp_docs.md)

### `ExpressionEvaluator`

```
        std::vector<std::shared_ptr<ColumnVector>> results;
        ExpressionEvaluator expr_evaluator;
        expr_evaluator.Init(data_block_ptr.get...
```

[↑ Back to docs](physical_top_impl_cpp_docs.md)

### `ExpressionState`

```
std::vector<std::vector<std::shared_ptr<ColumnVector>>> TopSolver::GetEvalColumns(const std::vector<std::shared_ptr<BaseExpression>> &expressions,
   ...
```

[↑ Back to docs](physical_top_impl_cpp_docs.md)

### `ExpressionType`

```
            std::shared_ptr<ColumnVector> result_vector;
            if (expr->type() != ExpressionType::kReference) {
                // need to init...
```

[↑ Back to docs](physical_top_impl_cpp_docs.md)

### `either`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](physical_top_impl_cpp_docs.md)

### `elements`

```
    std::vector<std::vector<std::shared_ptr<ColumnVector>>> eval_columns = GetEvalColumns(expressions_, expr_states_, input_data_block_array);
    // ...
```

[↑ Back to docs](physical_top_impl_cpp_docs.md)

### `else`

```
                pq.push(current_block_row_id);
            } else {
                if (custom_less(current_block_row_id, pq.top())) {
```

[↑ Back to docs](physical_top_impl_cpp_docs.md)

### `emplace_back`

```
            expr_evaluator.Execute(expr, expr_states[expr_id], result_vector);
            results.emplace_back(std::move(result_vector));
        }
```

[↑ Back to docs](physical_top_impl_cpp_docs.md)

### `empty`

```

    while (!pq.empty()) {
        std::pair<u32, u32> block_row_id = pq.top();
```

[↑ Back to docs](physical_top_impl_cpp_docs.md)

### `end`

```
    }
    std::reverse(block_row_ids.begin(), block_row_ids.end());

```

[↑ Back to docs](physical_top_impl_cpp_docs.md)

### `equal`

```
        UnrecoverableError(fmt::format("OrderBy LogicalType {} not implemented.", type_name));
        return std::strong_ordering::equal;
    };
```

[↑ Back to docs](physical_top_impl_cpp_docs.md)

### `eval_columns`

```
                                                                                  const std::vector<std::unique_ptr<DataBlock>> &data_block_array) {
 ...
```

[↑ Back to docs](physical_top_impl_cpp_docs.md)

### `except`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](physical_top_impl_cpp_docs.md)

### `execution_count`

```

void TopSolver::Finalize(std::vector<std::unique_ptr<DataBlock>> &output_data_block_array, u32 execution_count, u32 offset) {
    if (execution_count...
```

[↑ Back to docs](physical_top_impl_cpp_docs.md)

### `execution_count_`

```
    auto &output_data_block_array = top_operator_state->data_block_array_;
    auto &execution_count = top_operator_state->execution_count_;

```

[↑ Back to docs](physical_top_impl_cpp_docs.md)

### `expr`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](physical_top_impl_cpp_docs.md)

### `expr_evaluator`

```
        std::vector<std::shared_ptr<ColumnVector>> results;
        ExpressionEvaluator expr_evaluator;
        expr_evaluator.Init(data_block_ptr.get...
```

[↑ Back to docs](physical_top_impl_cpp_docs.md)

### `expr_id`

```
        results.reserve(sort_expr_count);
        for (u32 expr_id = 0; expr_id < sort_expr_count; ++expr_id) {
            auto &expr = expressions[e...
```

[↑ Back to docs](physical_top_impl_cpp_docs.md)

### `expr_state`

```
std::vector<std::vector<std::shared_ptr<ColumnVector>>> TopSolver::GetEvalColumns(const std::vector<std::shared_ptr<BaseExpression>> &expressions,
   ...
```

[↑ Back to docs](physical_top_impl_cpp_docs.md)

### `expr_states`

```
std::vector<std::vector<std::shared_ptr<ColumnVector>>> TopSolver::GetEvalColumns(const std::vector<std::shared_ptr<BaseExpression>> &expressions,
   ...
```

[↑ Back to docs](physical_top_impl_cpp_docs.md)

### `expr_states_`

```
        auto expr_state = ExpressionState::CreateState(expressions_[i]);
        expr_states_.push_back(expr_state);
    }
```

[↑ Back to docs](physical_top_impl_cpp_docs.md)

### `express`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](physical_top_impl_cpp_docs.md)

### `expression_evaluator`

```
import :infinity_exception;
import :expression_evaluator;
import :default_values;
```

[↑ Back to docs](physical_top_impl_cpp_docs.md)

### `expression_state`

```
import :base_expression;
import :expression_state;
import :data_block;
```

[↑ Back to docs](physical_top_impl_cpp_docs.md)

### `expression_type`

```
import :default_values;
import :expression_type;
import :status;
```

[↑ Back to docs](physical_top_impl_cpp_docs.md)

### `expressions`

```

std::vector<std::vector<std::shared_ptr<ColumnVector>>> TopSolver::GetEvalColumns(const std::vector<std::shared_ptr<BaseExpression>> &expressions,
  ...
```

[↑ Back to docs](physical_top_impl_cpp_docs.md)

### `expressions_`

```
void TopSolver::Init() {
    for (size_t i = 0; i < expressions_.size(); i++) {
        auto expr_state = ExpressionState::CreateState(expressions_[i]...
```

[↑ Back to docs](physical_top_impl_cpp_docs.md)


## F

### `Finalize`

```

void TopSolver::Finalize(std::vector<std::unique_ptr<DataBlock>> &output_data_block_array, u32 execution_count, u32 offset) {
    if (execution_count...
```

[↑ Back to docs](physical_top_impl_cpp_docs.md)

### `Float16T`

```
        case LogicalType::kFloat16: {
            return PhysicalTopCompareSingleValue<compare_order, Float16T>::Compare;
        }
```

[↑ Back to docs](physical_top_impl_cpp_docs.md)

### `FloatT`

```
        case LogicalType::kFloat: {
            return PhysicalTopCompareSingleValue<compare_order, FloatT>::Compare;
        }
```

[↑ Back to docs](physical_top_impl_cpp_docs.md)

### `false`

```
    }
    return false;
}
```

[↑ Back to docs](physical_top_impl_cpp_docs.md)

### `file`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](physical_top_impl_cpp_docs.md)

### `first`

```
    auto custom_less = [this, &eval_columns](const std::pair<u32, u32> &x, const std::pair<u32, u32> &y) -> bool {
        return prefer_left_function...
```

[↑ Back to docs](physical_top_impl_cpp_docs.md)

### `fmt`

```
                type_.ToString()](const std::shared_ptr<ColumnVector> &, u32, const std::shared_ptr<ColumnVector> &, u32) -> std::strong_ordering {
  ...
```

[↑ Back to docs](physical_top_impl_cpp_docs.md)

### `for`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](physical_top_impl_cpp_docs.md)

### `format`

```
                type_.ToString()](const std::shared_ptr<ColumnVector> &, u32, const std::shared_ptr<ColumnVector> &, u32) -> std::strong_ordering {
  ...
```

[↑ Back to docs](physical_top_impl_cpp_docs.md)

### `full`

```
            // u32 need_capacity = Min(DEFAULT_BLOCK_CAPACITY, row_cnt);
            u32 need_capacity = DEFAULT_BLOCK_CAPACITY; // need to assume ful...
```

[↑ Back to docs](physical_top_impl_cpp_docs.md)

### `function`

```
    auto custom_less = [this, &eval_columns](const std::pair<u32, u32> &x, const std::pair<u32, u32> &y) -> bool {
        return prefer_left_function...
```

[↑ Back to docs](physical_top_impl_cpp_docs.md)


## G

### `GenerateSortFunction`

```
inline std::function<std::strong_ordering(const std::shared_ptr<ColumnVector> &, u32, const std::shared_ptr<ColumnVector> &, u32)>
GenerateSortFunctio...
```

[↑ Back to docs](physical_top_impl_cpp_docs.md)

### `GenerateSortFunctionTemplate`

```
inline std::function<std::strong_ordering(const std::shared_ptr<ColumnVector> &, u32, const std::shared_ptr<ColumnVector> &, u32)>
GenerateSortFunctio...
```

[↑ Back to docs](physical_top_impl_cpp_docs.md)

### `GetEvalColumns`

```

std::vector<std::vector<std::shared_ptr<ColumnVector>>> TopSolver::GetEvalColumns(const std::vector<std::shared_ptr<BaseExpression>> &expressions,
  ...
```

[↑ Back to docs](physical_top_impl_cpp_docs.md)

### `general`

```

// general template for POD types without three-way comparison but with operator< and operator==
template <OrderType compare_order, BinaryGenerateBoo...
```

[↑ Back to docs](physical_top_impl_cpp_docs.md)

### `get`

```
        ExpressionEvaluator expr_evaluator;
        expr_evaluator.Init(data_block_ptr.get());
        results.reserve(sort_expr_count);
```

[↑ Back to docs](physical_top_impl_cpp_docs.md)

### `governing`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](physical_top_impl_cpp_docs.md)

### `greater`

```
        } else {
            return std::strong_ordering::greater;
        }
```

[↑ Back to docs](physical_top_impl_cpp_docs.md)


## H

### `HugeIntT`

```
        case LogicalType::kHugeInt: {
            return PhysicalTopCompareSingleValue<compare_order, HugeIntT>::Compare;
        }
```

[↑ Back to docs](physical_top_impl_cpp_docs.md)

### `handle`

```
    u32 next_candidate_id = 0;
    // handle one input block in one loop
    while (next_candidate_id < selected_row_ids.size()) {
```

[↑ Back to docs](physical_top_impl_cpp_docs.md)

### `https`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](physical_top_impl_cpp_docs.md)


## I

### `Inc`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](physical_top_impl_cpp_docs.md)

### `InfiniFlow`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](physical_top_impl_cpp_docs.md)

### `Init`

```
        ExpressionEvaluator expr_evaluator;
        expr_evaluator.Init(data_block_ptr.get());
        results.reserve(sort_expr_count);
```

[↑ Back to docs](physical_top_impl_cpp_docs.md)

### `Initialize`

```
                result_vector = std::make_shared<ColumnVector>(std::make_shared<DataType>(expr->Type()));
                result_vector->Initialize();...
```

[↑ Back to docs](physical_top_impl_cpp_docs.md)

### `IntegerT`

```
        case LogicalType::kInteger: {
            return PhysicalTopCompareSingleValue<compare_order, IntegerT>::Compare;
        }
```

[↑ Back to docs](physical_top_impl_cpp_docs.md)

### `InvalidPhysicalTopCompareType`

```
std::function<std::strong_ordering(const std::shared_ptr<ColumnVector> &, u32, const std::shared_ptr<ColumnVector> &, u32)>
InvalidPhysicalTopCompareT...
```

[↑ Back to docs](physical_top_impl_cpp_docs.md)

### `IsAnyOf`

```
template <OrderType compare_order, BinaryGenerateBoolean T>
    requires IsAnyOf<T, VarcharT, BooleanT>
struct PhysicalTopCompareSingleValue<compare_o...
```

[↑ Back to docs](physical_top_impl_cpp_docs.md)

### `i64`

```
        // prepare output blocks
        i64 row_cnt = selected_row_ids.size();
        do {
```

[↑ Back to docs](physical_top_impl_cpp_docs.md)

### `impl`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](physical_top_impl_cpp_docs.md)

### `implemented`

```
                type_.ToString()](const std::shared_ptr<ColumnVector> &, u32, const std::shared_ptr<ColumnVector> &, u32) -> std::strong_ordering {
  ...
```

[↑ Back to docs](physical_top_impl_cpp_docs.md)

### `implied`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](physical_top_impl_cpp_docs.md)

### `import`

```

import :physical_top;
import :logger;
```

[↑ Back to docs](physical_top_impl_cpp_docs.md)

### `infinity`

```

module infinity_core:physical_top.impl;

```

[↑ Back to docs](physical_top_impl_cpp_docs.md)

### `infinity_core`

```

module infinity_core:physical_top.impl;

```

[↑ Back to docs](physical_top_impl_cpp_docs.md)

### `infinity_exception`

```
import :column_vector;
import :infinity_exception;
import :expression_evaluator;
```

[↑ Back to docs](physical_top_impl_cpp_docs.md)

### `initialize`

```
            if (expr->type() != ExpressionType::kReference) {
                // need to initialize the result vector
                result_vector = ...
```

[↑ Back to docs](physical_top_impl_cpp_docs.md)

### `initialized`

```
    });
    // PhysicalPlanner::BuildTop() initialized `limit_` as `offset + limit`
    TopSolver top_solver(limit_, prefer_left_function_, sort_expre...
```

[↑ Back to docs](physical_top_impl_cpp_docs.md)

### `inline`

```
template <OrderType compare_order>
inline std::function<std::strong_ordering(const std::shared_ptr<ColumnVector> &, u32, const std::shared_ptr<ColumnV...
```

[↑ Back to docs](physical_top_impl_cpp_docs.md)

### `input`

```

void TopSolver::Solve(const std::vector<std::unique_ptr<DataBlock>> &input_data_block_array,
                      std::vector<std::unique_ptr<DataBl...
```

[↑ Back to docs](physical_top_impl_cpp_docs.md)

### `input_block_id`

```
    while (next_candidate_id < selected_row_ids.size()) {
        u32 input_block_id = selected_row_ids[next_candidate_id].first;
        auto input_b...
```

[↑ Back to docs](physical_top_impl_cpp_docs.md)

### `input_block_ptr`

```
        u32 input_block_id = selected_row_ids[next_candidate_id].first;
        auto input_block_ptr = input_data_block_array[input_block_id].get();
 ...
```

[↑ Back to docs](physical_top_impl_cpp_docs.md)

### `input_data_block_array`

```

void TopSolver::Solve(const std::vector<std::unique_ptr<DataBlock>> &input_data_block_array,
                      std::vector<std::unique_ptr<DataBl...
```

[↑ Back to docs](physical_top_impl_cpp_docs.md)

### `internal_types`

```
import logical_type;
import internal_types;
import select_statement;
```

[↑ Back to docs](physical_top_impl_cpp_docs.md)


## K

### `KIND`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](physical_top_impl_cpp_docs.md)


## L

### `LICENSE`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](physical_top_impl_cpp_docs.md)

### `License`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](physical_top_impl_cpp_docs.md)

### `Licensed`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](physical_top_impl_cpp_docs.md)

### `LogicalType`

```
                type_.ToString()](const std::shared_ptr<ColumnVector> &, u32, const std::shared_ptr<ColumnVector> &, u32) -> std::strong_ordering {
  ...
```

[↑ Back to docs](physical_top_impl_cpp_docs.md)

### `lambda`

```
    std::vector<std::vector<std::shared_ptr<ColumnVector>>> eval_columns = GetEvalColumns(expressions_, expr_states_, input_data_block_array);
    // ...
```

[↑ Back to docs](physical_top_impl_cpp_docs.md)

### `language`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](physical_top_impl_cpp_docs.md)

### `law`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](physical_top_impl_cpp_docs.md)

### `left`

```
    auto custom_less = [this, &eval_columns](const std::pair<u32, u32> &x, const std::pair<u32, u32> &y) -> bool {
        return prefer_left_function...
```

[↑ Back to docs](physical_top_impl_cpp_docs.md)

### `left_col`

```
    static std::strong_ordering
    Compare(const std::shared_ptr<ColumnVector> &left_col, u32 left_id, const std::shared_ptr<ColumnVector> &right_col...
```

[↑ Back to docs](physical_top_impl_cpp_docs.md)

### `left_id`

```
    static std::strong_ordering
    Compare(const std::shared_ptr<ColumnVector> &left_col, u32 left_id, const std::shared_ptr<ColumnVector> &right_col...
```

[↑ Back to docs](physical_top_impl_cpp_docs.md)

### `less`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](physical_top_impl_cpp_docs.md)

### `licenses`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](physical_top_impl_cpp_docs.md)

### `limit`

```
// See the License for the specific language governing permissions and
// limitations under the License.

```

[↑ Back to docs](physical_top_impl_cpp_docs.md)

### `limit_`

```
            std::pair<u32, u32> current_block_row_id = std::make_pair<u32, u32>(i, j);
            if (pq.size() < limit_) {
                pq.push(c...
```

[↑ Back to docs](physical_top_impl_cpp_docs.md)

### `limitations`

```
// See the License for the specific language governing permissions and
// limitations under the License.

```

[↑ Back to docs](physical_top_impl_cpp_docs.md)

### `logger`

```
import :physical_top;
import :logger;
import :query_context;
```

[↑ Back to docs](physical_top_impl_cpp_docs.md)

### `logical_type`

```

import logical_type;
import internal_types;
```

[↑ Back to docs](physical_top_impl_cpp_docs.md)

### `loop`

```
    u32 next_candidate_id = 0;
    // handle one input block in one loop
    while (next_candidate_id < selected_row_ids.size()) {
```

[↑ Back to docs](physical_top_impl_cpp_docs.md)


## M

### `MakeUniquePtr`

```
        do {
            auto data_block = DataBlock::MakeUniquePtr();
            // u32 need_capacity = Min(DEFAULT_BLOCK_CAPACITY, row_cnt);
```

[↑ Back to docs](physical_top_impl_cpp_docs.md)

### `MergeTop`

```
            // u32 need_capacity = Min(DEFAULT_BLOCK_CAPACITY, row_cnt);
            u32 need_capacity = DEFAULT_BLOCK_CAPACITY; // need to assume ful...
```

[↑ Back to docs](physical_top_impl_cpp_docs.md)

### `Min`

```
            auto data_block = DataBlock::MakeUniquePtr();
            // u32 need_capacity = Min(DEFAULT_BLOCK_CAPACITY, row_cnt);
            u32 nee...
```

[↑ Back to docs](physical_top_impl_cpp_docs.md)

### `make_pair`

```
        for (size_t j = 0; j < input_data_block_array[i]->row_count(); j++) {
            std::pair<u32, u32> current_block_row_id = std::make_pair<u3...
```

[↑ Back to docs](physical_top_impl_cpp_docs.md)

### `make_shared`

```
                // need to initialize the result vector
                result_vector = std::make_shared<ColumnVector>(std::make_shared<DataType>(expr...
```

[↑ Back to docs](physical_top_impl_cpp_docs.md)

### `may`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](physical_top_impl_cpp_docs.md)

### `method`

```

// template for POD types with three-way comparison method
template <OrderType compare_order, BinaryGenerateBoolean T>
```

[↑ Back to docs](physical_top_impl_cpp_docs.md)

### `min`

```
            size_t block_idx = block_row_ids[0].first;
            u32 limit = std::min(limit_, (u32)input_data_block_array[block_idx]->row_count());
...
```

[↑ Back to docs](physical_top_impl_cpp_docs.md)

### `module`

```

module infinity_core:physical_top.impl;

```

[↑ Back to docs](physical_top_impl_cpp_docs.md)

### `move`

```
            expr_evaluator.Execute(expr, expr_states[expr_id], result_vector);
            results.emplace_back(std::move(result_vector));
        }
```

[↑ Back to docs](physical_top_impl_cpp_docs.md)

### `multiple`

```

// Behavior now: always sort the output results, and `PhysicalTop::Execute()` may run multiple times.
bool PhysicalTop::Execute(QueryContext *, Opera...
```

[↑ Back to docs](physical_top_impl_cpp_docs.md)


## N

### `Need`

```
            // Using a lambda to compare elements with proper capture
            // Need to get eval_columns first for Finalize comparison
          ...
```

[↑ Back to docs](physical_top_impl_cpp_docs.md)

### `namespace`

```

namespace infinity {

```

[↑ Back to docs](physical_top_impl_cpp_docs.md)

### `need`

```
            if (expr->type() != ExpressionType::kReference) {
                // need to initialize the result vector
                result_vector = ...
```

[↑ Back to docs](physical_top_impl_cpp_docs.md)

### `need_capacity`

```
            auto data_block = DataBlock::MakeUniquePtr();
            // u32 need_capacity = Min(DEFAULT_BLOCK_CAPACITY, row_cnt);
            u32 nee...
```

[↑ Back to docs](physical_top_impl_cpp_docs.md)

### `next_candidate_id`

```
    auto output_block_ptr = output_data_block_array[output_block_id].get();
    u32 next_candidate_id = 0;
    // handle one input block in one loop
```

[↑ Back to docs](physical_top_impl_cpp_docs.md)

### `not`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](physical_top_impl_cpp_docs.md)

### `now`

```

// Behavior now: always sort the output results, and `PhysicalTop::Execute()` may run multiple times.
bool PhysicalTop::Execute(QueryContext *, Opera...
```

[↑ Back to docs](physical_top_impl_cpp_docs.md)


## O

### `OperatorState`

```
// Behavior now: always sort the output results, and `PhysicalTop::Execute()` may run multiple times.
bool PhysicalTop::Execute(QueryContext *, Operat...
```

[↑ Back to docs](physical_top_impl_cpp_docs.md)

### `OrderBy`

```
                type_.ToString()](const std::shared_ptr<ColumnVector> &, u32, const std::shared_ptr<ColumnVector> &, u32) -> std::strong_ordering {
  ...
```

[↑ Back to docs](physical_top_impl_cpp_docs.md)

### `OrderType`

```
// general template for POD types without three-way comparison but with operator< and operator==
template <OrderType compare_order, BinaryGenerateBool...
```

[↑ Back to docs](physical_top_impl_cpp_docs.md)

### `obtain`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](physical_top_impl_cpp_docs.md)

### `offset`

```

void TopSolver::Finalize(std::vector<std::unique_ptr<DataBlock>> &output_data_block_array, u32 execution_count, u32 offset) {
    if (execution_count...
```

[↑ Back to docs](physical_top_impl_cpp_docs.md)

### `offset_`

```
    if (prev_op_state->Complete()) {
        top_solver.Finalize(output_data_block_array, execution_count, offset_);
        top_operator_state->SetCo...
```

[↑ Back to docs](physical_top_impl_cpp_docs.md)

### `one`

```
    u32 next_candidate_id = 0;
    // handle one input block in one loop
    while (next_candidate_id < selected_row_ids.size()) {
```

[↑ Back to docs](physical_top_impl_cpp_docs.md)

### `operator`

```
import :query_context;
import :operator_state;
import :base_expression;
```

[↑ Back to docs](physical_top_impl_cpp_docs.md)

### `operator_state`

```
import :query_context;
import :operator_state;
import :base_expression;
```

[↑ Back to docs](physical_top_impl_cpp_docs.md)

### `order_by_types_`

```
    // Initialize sort parameters
    sort_expr_count_ = order_by_types_.size();
    if (sort_expr_count_ != sort_expressions_.size()) {
```

[↑ Back to docs](physical_top_impl_cpp_docs.md)

### `org`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](physical_top_impl_cpp_docs.md)

### `output`

```
void TopSolver::Solve(const std::vector<std::unique_ptr<DataBlock>> &input_data_block_array,
                      std::vector<std::unique_ptr<DataBlo...
```

[↑ Back to docs](physical_top_impl_cpp_docs.md)

### `output_block_id`

```
    auto const &db_types = input_data_block_array[0]->types();
    u32 output_block_id = output_data_block_array.size();
    u32 output_block_row_id =...
```

[↑ Back to docs](physical_top_impl_cpp_docs.md)

### `output_block_ptr`

```
    }
    auto output_block_ptr = output_data_block_array[output_block_id].get();
    u32 next_candidate_id = 0;
```

[↑ Back to docs](physical_top_impl_cpp_docs.md)

### `output_block_row_id`

```
    u32 output_block_id = output_data_block_array.size();
    u32 output_block_row_id = 0;
    {
```

[↑ Back to docs](physical_top_impl_cpp_docs.md)

### `output_data_block_array`

```
void TopSolver::Solve(const std::vector<std::unique_ptr<DataBlock>> &input_data_block_array,
                      std::vector<std::unique_ptr<DataBlo...
```

[↑ Back to docs](physical_top_impl_cpp_docs.md)


## P

### `POD`

```

// general template for POD types without three-way comparison but with operator< and operator==
template <OrderType compare_order, BinaryGenerateBoo...
```

[↑ Back to docs](physical_top_impl_cpp_docs.md)

### `PODValueType`

```
template <typename T>
concept ThreeWayComparePOD = PODValueType<T> and requires(T a, T b) {
    { a <=> b } -> std::convertible_to<std::strong_orderin...
```

[↑ Back to docs](physical_top_impl_cpp_docs.md)

### `PhysicalPlanner`

```
    });
    // PhysicalPlanner::BuildTop() initialized `limit_` as `offset + limit`
    TopSolver top_solver(limit_, prefer_left_function_, sort_expre...
```

[↑ Back to docs](physical_top_impl_cpp_docs.md)

### `PhysicalTop`

```
std::function<std::strong_ordering(const std::shared_ptr<ColumnVector> &, u32, const std::shared_ptr<ColumnVector> &, u32)>
InvalidPhysicalTopCompareT...
```

[↑ Back to docs](physical_top_impl_cpp_docs.md)

### `PhysicalTopCompareSingleValue`

```
template <OrderType compare_order, BinaryGenerateBoolean T>
struct PhysicalTopCompareSingleValue {
    static std::strong_ordering
```

[↑ Back to docs](physical_top_impl_cpp_docs.md)

### `pair`

```
    // Using a lambda to compare elements with proper capture
    auto custom_less = [this, &eval_columns](const std::pair<u32, u32> &x, const std::pa...
```

[↑ Back to docs](physical_top_impl_cpp_docs.md)

### `parameters`

```
void PhysicalTop::Init(QueryContext *query_context) {
    // Initialize sort parameters
    sort_expr_count_ = order_by_types_.size();
```

[↑ Back to docs](physical_top_impl_cpp_docs.md)

### `permissions`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](physical_top_impl_cpp_docs.md)

### `physical_top`

```

module infinity_core:physical_top.impl;

```

[↑ Back to docs](physical_top_impl_cpp_docs.md)

### `pop`

```
                if (custom_less(current_block_row_id, pq.top())) {
                    pq.pop();
                    pq.push(current_block_row_id);
```

[↑ Back to docs](physical_top_impl_cpp_docs.md)

### `prefer_left_function_`

```
    auto custom_less = [this, &eval_columns](const std::pair<u32, u32> &x, const std::pair<u32, u32> &y) -> bool {
        return prefer_left_function...
```

[↑ Back to docs](physical_top_impl_cpp_docs.md)

### `prepare`

```
    {
        // prepare output blocks
        i64 row_cnt = selected_row_ids.size();
```

[↑ Back to docs](physical_top_impl_cpp_docs.md)

### `prev_op_state`

```
    TopOperatorState *top_operator_state = (TopOperatorState *)operator_state;
    auto prev_op_state = top_operator_state->prev_op_state_;
    auto &...
```

[↑ Back to docs](physical_top_impl_cpp_docs.md)

### `prev_op_state_`

```
    TopOperatorState *top_operator_state = (TopOperatorState *)operator_state;
    auto prev_op_state = top_operator_state->prev_op_state_;
    auto &...
```

[↑ Back to docs](physical_top_impl_cpp_docs.md)

### `priority_queue`

```
    std::vector<std::pair<u32, u32>> block_row_ids; //(block_idx, row_idx)
    std::priority_queue pq(block_row_ids.begin(), block_row_ids.begin(), cu...
```

[↑ Back to docs](physical_top_impl_cpp_docs.md)

### `proper`

```
    std::vector<std::vector<std::shared_ptr<ColumnVector>>> eval_columns = GetEvalColumns(expressions_, expr_states_, input_data_block_array);
    // ...
```

[↑ Back to docs](physical_top_impl_cpp_docs.md)

### `push`

```
        auto expr_state = ExpressionState::CreateState(expressions_[i]);
        expr_states_.push_back(expr_state);
    }
```

[↑ Back to docs](physical_top_impl_cpp_docs.md)

### `push_back`

```
        auto expr_state = ExpressionState::CreateState(expressions_[i]);
        expr_states_.push_back(expr_state);
    }
```

[↑ Back to docs](physical_top_impl_cpp_docs.md)


## Q

### `QueryContext`

```

void PhysicalTop::Init(QueryContext *query_context) {
    // Initialize sort parameters
```

[↑ Back to docs](physical_top_impl_cpp_docs.md)

### `query_context`

```
import :logger;
import :query_context;
import :operator_state;
```

[↑ Back to docs](physical_top_impl_cpp_docs.md)


## R

### `RowID`

```
        }
        case LogicalType::kRowID: {
            return PhysicalTopCompareSingleValue<compare_order, RowID>::Compare;
```

[↑ Back to docs](physical_top_impl_cpp_docs.md)

### `reinterpret_cast`

```
        };
        auto left = (reinterpret_cast<T *>(left_col->data()))[left_id];
        auto right = (reinterpret_cast<T *>(right_col->data()))[rig...
```

[↑ Back to docs](physical_top_impl_cpp_docs.md)

### `required`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](physical_top_impl_cpp_docs.md)

### `requires`

```
template <typename T>
concept ThreeWayComparePOD = PODValueType<T> and requires(T a, T b) {
    { a <=> b } -> std::convertible_to<std::strong_orderin...
```

[↑ Back to docs](physical_top_impl_cpp_docs.md)

### `reserve`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](physical_top_impl_cpp_docs.md)

### `reserved`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](physical_top_impl_cpp_docs.md)

### `result`

```
    for (auto &data_block_ptr : data_block_array) {
        std::vector<std::shared_ptr<ColumnVector>> results;
        ExpressionEvaluator expr_evalu...
```

[↑ Back to docs](physical_top_impl_cpp_docs.md)

### `result_vector`

```
            auto &expr = expressions[expr_id];
            std::shared_ptr<ColumnVector> result_vector;
            if (expr->type() != ExpressionType...
```

[↑ Back to docs](physical_top_impl_cpp_docs.md)

### `results`

```
    for (auto &data_block_ptr : data_block_array) {
        std::vector<std::shared_ptr<ColumnVector>> results;
        ExpressionEvaluator expr_evalu...
```

[↑ Back to docs](physical_top_impl_cpp_docs.md)

### `return`

```
    }
    return eval_columns;
}
```

[↑ Back to docs](physical_top_impl_cpp_docs.md)

### `reverse`

```
    }
    std::reverse(block_row_ids.begin(), block_row_ids.end());

```

[↑ Back to docs](physical_top_impl_cpp_docs.md)

### `right`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](physical_top_impl_cpp_docs.md)

### `right_col`

```
    static std::strong_ordering
    Compare(const std::shared_ptr<ColumnVector> &left_col, u32 left_id, const std::shared_ptr<ColumnVector> &right_col...
```

[↑ Back to docs](physical_top_impl_cpp_docs.md)

### `right_id`

```
    static std::strong_ordering
    Compare(const std::shared_ptr<ColumnVector> &left_col, u32 left_id, const std::shared_ptr<ColumnVector> &right_col...
```

[↑ Back to docs](physical_top_impl_cpp_docs.md)

### `rights`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](physical_top_impl_cpp_docs.md)

### `row`

```
    };
    std::vector<std::pair<u32, u32>> block_row_ids; //(block_idx, row_idx)
    std::priority_queue pq(block_row_ids.begin(), block_row_ids.begi...
```

[↑ Back to docs](physical_top_impl_cpp_docs.md)

### `row_cnt`

```
        for (; block_idx < input_data_block_array.size(); block_idx++) {
            u32 block_row_cnt = input_data_block_array[block_idx]->row_count(...
```

[↑ Back to docs](physical_top_impl_cpp_docs.md)

### `row_count`

```
    for (size_t i = 0; i < input_data_block_array.size(); i++) {
        for (size_t j = 0; j < input_data_block_array[i]->row_count(); j++) {
       ...
```

[↑ Back to docs](physical_top_impl_cpp_docs.md)

### `row_id`

```
    };
    std::vector<std::pair<u32, u32>> block_row_ids; //(block_idx, row_idx)
    std::priority_queue pq(block_row_ids.begin(), block_row_ids.begi...
```

[↑ Back to docs](physical_top_impl_cpp_docs.md)

### `row_idx`

```
    };
    std::vector<std::pair<u32, u32>> block_row_ids; //(block_idx, row_idx)
    std::priority_queue pq(block_row_ids.begin(), block_row_ids.begi...
```

[↑ Back to docs](physical_top_impl_cpp_docs.md)

### `run`

```

// Behavior now: always sort the output results, and `PhysicalTop::Execute()` may run multiple times.
bool PhysicalTop::Execute(QueryContext *, Opera...
```

[↑ Back to docs](physical_top_impl_cpp_docs.md)


## S

### `See`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](physical_top_impl_cpp_docs.md)

### `SetComplete`

```
        top_solver.Finalize(output_data_block_array, execution_count, offset_);
        top_operator_state->SetComplete();
        return true;
```

[↑ Back to docs](physical_top_impl_cpp_docs.md)

### `SetIndex`

```
        if constexpr (compare_order == OrderType::kAsc) {
            return ThreeWayCompareReaderValue(left.SetIndex(left_id), right.SetIndex(right_i...
```

[↑ Back to docs](physical_top_impl_cpp_docs.md)

### `SmallIntT`

```
        case LogicalType::kSmallInt: {
            return PhysicalTopCompareSingleValue<compare_order, SmallIntT>::Compare;
        }
```

[↑ Back to docs](physical_top_impl_cpp_docs.md)

### `Solve`

```

std::vector<std::vector<std::shared_ptr<ColumnVector>>> TopSolver::GetEvalColumns(const std::vector<std::shared_ptr<BaseExpression>> &expressions,
  ...
```

[↑ Back to docs](physical_top_impl_cpp_docs.md)

### `second`

```
    auto custom_less = [this, &eval_columns](const std::pair<u32, u32> &x, const std::pair<u32, u32> &y) -> bool {
        return prefer_left_function...
```

[↑ Back to docs](physical_top_impl_cpp_docs.md)

### `select_statement`

```
import internal_types;
import select_statement;
import data_type;
```

[↑ Back to docs](physical_top_impl_cpp_docs.md)

### `selected_row_ids`

```
void TopSolver::WriteToOutput(const std::vector<std::unique_ptr<DataBlock>> &input_data_block_array,
                              const std::vector<s...
```

[↑ Back to docs](physical_top_impl_cpp_docs.md)

### `shared_ptr`

```

std::vector<std::vector<std::shared_ptr<ColumnVector>>> TopSolver::GetEvalColumns(const std::vector<std::shared_ptr<BaseExpression>> &expressions,
  ...
```

[↑ Back to docs](physical_top_impl_cpp_docs.md)

### `size`

```
    std::vector<std::vector<std::shared_ptr<ColumnVector>>> eval_columns;
    eval_columns.reserve(data_block_array.size());
    const u32 sort_expr_c...
```

[↑ Back to docs](physical_top_impl_cpp_docs.md)

### `size_t`

```
void TopSolver::Init() {
    for (size_t i = 0; i < expressions_.size(); i++) {
        auto expr_state = ExpressionState::CreateState(expressions_[i]...
```

[↑ Back to docs](physical_top_impl_cpp_docs.md)

### `skipped`

```
    if (execution_count <= 1) {
        u32 skipped = 0;
        size_t block_idx = 0;
```

[↑ Back to docs](physical_top_impl_cpp_docs.md)

### `software`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](physical_top_impl_cpp_docs.md)

### `sort`

```
    eval_columns.reserve(data_block_array.size());
    const u32 sort_expr_count = expressions.size();
    for (auto &data_block_ptr : data_block_arra...
```

[↑ Back to docs](physical_top_impl_cpp_docs.md)

### `sort_expr_count`

```
    eval_columns.reserve(data_block_array.size());
    const u32 sort_expr_count = expressions.size();
    for (auto &data_block_ptr : data_block_arra...
```

[↑ Back to docs](physical_top_impl_cpp_docs.md)

### `sort_expr_count_`

```
    // Initialize sort parameters
    sort_expr_count_ = order_by_types_.size();
    if (sort_expr_count_ != sort_expressions_.size()) {
```

[↑ Back to docs](physical_top_impl_cpp_docs.md)

### `sort_expression`

```
inline std::function<std::strong_ordering(const std::shared_ptr<ColumnVector> &, u32, const std::shared_ptr<ColumnVector> &, u32)>
GenerateSortFunctio...
```

[↑ Back to docs](physical_top_impl_cpp_docs.md)

### `sort_expressions_`

```
    sort_expr_count_ = order_by_types_.size();
    if (sort_expr_count_ != sort_expressions_.size()) {
        UnrecoverableError("order_by_types_.siz...
```

[↑ Back to docs](physical_top_impl_cpp_docs.md)

### `sort_functions`

```
    std::vector<std::function<std::strong_ordering(const std::shared_ptr<ColumnVector> &, u32, const std::shared_ptr<ColumnVector> &, u32)>>
        s...
```

[↑ Back to docs](physical_top_impl_cpp_docs.md)

### `specific`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](physical_top_impl_cpp_docs.md)

### `static`

```
struct PhysicalTopCompareSingleValue {
    static std::strong_ordering
    Compare(const std::shared_ptr<ColumnVector> &left_col, u32 left_id, const s...
```

[↑ Back to docs](physical_top_impl_cpp_docs.md)

### `status`

```
import :expression_type;
import :status;

```

[↑ Back to docs](physical_top_impl_cpp_docs.md)

### `std`

```

import std;
import third_party;
```

[↑ Back to docs](physical_top_impl_cpp_docs.md)

### `strong_ordering`

```

std::function<std::strong_ordering(const std::shared_ptr<ColumnVector> &, u32, const std::shared_ptr<ColumnVector> &, u32)>
InvalidPhysicalTopCompare...
```

[↑ Back to docs](physical_top_impl_cpp_docs.md)

### `struct`

```
template <OrderType compare_order, BinaryGenerateBoolean T>
struct PhysicalTopCompareSingleValue {
    static std::strong_ordering
```

[↑ Back to docs](physical_top_impl_cpp_docs.md)

### `swap`

```
    std::vector<std::unique_ptr<DataBlock>> input_data_block_array;
    std::swap(input_data_block_array, output_data_block_array);
    size_t total_h...
```

[↑ Back to docs](physical_top_impl_cpp_docs.md)

### `switch`

```
GenerateSortFunctionTemplate(std::shared_ptr<BaseExpression> &sort_expression) {
    switch (auto switch_type = sort_expression->Type().type(); switch...
```

[↑ Back to docs](physical_top_impl_cpp_docs.md)

### `switch_type`

```
GenerateSortFunctionTemplate(std::shared_ptr<BaseExpression> &sort_expression) {
    switch (auto switch_type = sort_expression->Type().type(); switch...
```

[↑ Back to docs](physical_top_impl_cpp_docs.md)


## T

### `T`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](physical_top_impl_cpp_docs.md)

### `ThreeWayComparePOD`

```
template <typename T>
concept ThreeWayComparePOD = PODValueType<T> and requires(T a, T b) {
    { a <=> b } -> std::convertible_to<std::strong_orderin...
```

[↑ Back to docs](physical_top_impl_cpp_docs.md)

### `ThreeWayCompareReaderValue`

```
        if constexpr (compare_order == OrderType::kAsc) {
            return ThreeWayCompareReaderValue(left.SetIndex(left_id), right.SetIndex(right_i...
```

[↑ Back to docs](physical_top_impl_cpp_docs.md)

### `TimeT`

```
        case LogicalType::kTime: {
            return PhysicalTopCompareSingleValue<compare_order, TimeT>::Compare;
        }
```

[↑ Back to docs](physical_top_impl_cpp_docs.md)

### `TimestampT`

```
        case LogicalType::kTimestamp: {
            return PhysicalTopCompareSingleValue<compare_order, TimestampT>::Compare;
        }
```

[↑ Back to docs](physical_top_impl_cpp_docs.md)

### `TinyIntT`

```
        case LogicalType::kTinyInt: {
            return PhysicalTopCompareSingleValue<compare_order, TinyIntT>::Compare;
        }
```

[↑ Back to docs](physical_top_impl_cpp_docs.md)

### `ToString`

```
    return [type_name =
                type_.ToString()](const std::shared_ptr<ColumnVector> &, u32, const std::shared_ptr<ColumnVector> &, u32) -> s...
```

[↑ Back to docs](physical_top_impl_cpp_docs.md)

### `TopOperatorState`

```
bool PhysicalTop::Execute(QueryContext *, OperatorState *operator_state) {
    TopOperatorState *top_operator_state = (TopOperatorState *)operator_sta...
```

[↑ Back to docs](physical_top_impl_cpp_docs.md)

### `TopSolver`

```

std::vector<std::vector<std::shared_ptr<ColumnVector>>> TopSolver::GetEvalColumns(const std::vector<std::shared_ptr<BaseExpression>> &expressions,
  ...
```

[↑ Back to docs](physical_top_impl_cpp_docs.md)

### `Type`

```
            std::shared_ptr<ColumnVector> result_vector;
            if (expr->type() != ExpressionType::kReference) {
                // need to init...
```

[↑ Back to docs](physical_top_impl_cpp_docs.md)

### `template`

```

// general template for POD types without three-way comparison but with operator< and operator==
template <OrderType compare_order, BinaryGenerateBoo...
```

[↑ Back to docs](physical_top_impl_cpp_docs.md)

### `the`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](physical_top_impl_cpp_docs.md)

### `third_party`

```
import std;
import third_party;

```

[↑ Back to docs](physical_top_impl_cpp_docs.md)

### `this`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](physical_top_impl_cpp_docs.md)

### `three`

```

// general template for POD types without three-way comparison but with operator< and operator==
template <OrderType compare_order, BinaryGenerateBoo...
```

[↑ Back to docs](physical_top_impl_cpp_docs.md)

### `times`

```

// Behavior now: always sort the output results, and `PhysicalTop::Execute()` may run multiple times.
bool PhysicalTop::Execute(QueryContext *, Opera...
```

[↑ Back to docs](physical_top_impl_cpp_docs.md)

### `top`

```

module infinity_core:physical_top.impl;

```

[↑ Back to docs](physical_top_impl_cpp_docs.md)

### `top_operator_state`

```
bool PhysicalTop::Execute(QueryContext *, OperatorState *operator_state) {
    TopOperatorState *top_operator_state = (TopOperatorState *)operator_sta...
```

[↑ Back to docs](physical_top_impl_cpp_docs.md)

### `top_solver`

```
    // PhysicalPlanner::BuildTop() initialized `limit_` as `offset + limit`
    TopSolver top_solver(limit_, prefer_left_function_, sort_expressions_,...
```

[↑ Back to docs](physical_top_impl_cpp_docs.md)

### `total_hits_count_`

```
    input_data_block_array.clear();
    if (total_hits_count_flag_) {
        top_operator_state->total_hits_count_flag_ = true;
```

[↑ Back to docs](physical_top_impl_cpp_docs.md)

### `total_hits_count_flag_`

```
    input_data_block_array.clear();
    if (total_hits_count_flag_) {
        top_operator_state->total_hits_count_flag_ = true;
```

[↑ Back to docs](physical_top_impl_cpp_docs.md)

### `total_hits_row_count`

```
    std::swap(input_data_block_array, output_data_block_array);
    size_t total_hits_row_count = std::accumulate(input_data_block_array.begin(), inpu...
```

[↑ Back to docs](physical_top_impl_cpp_docs.md)

### `true`

```
    if (total_hits_count_flag_) {
        top_operator_state->total_hits_count_flag_ = true;
        top_operator_state->total_hits_count_ += total_hi...
```

[↑ Back to docs](physical_top_impl_cpp_docs.md)

### `type`

```
import :default_values;
import :expression_type;
import :status;
```

[↑ Back to docs](physical_top_impl_cpp_docs.md)

### `type_`

```
std::function<std::strong_ordering(const std::shared_ptr<ColumnVector> &, u32, const std::shared_ptr<ColumnVector> &, u32)>
InvalidPhysicalTopCompareT...
```

[↑ Back to docs](physical_top_impl_cpp_docs.md)

### `type_name`

```
InvalidPhysicalTopCompareType(const DataType &type_) {
    return [type_name =
                type_.ToString()](const std::shared_ptr<ColumnVector> &...
```

[↑ Back to docs](physical_top_impl_cpp_docs.md)

### `typename`

```

template <typename T>
concept ThreeWayComparePOD = PODValueType<T> and requires(T a, T b) {
```

[↑ Back to docs](physical_top_impl_cpp_docs.md)

### `types`

```
import logical_type;
import internal_types;
import select_statement;
```

[↑ Back to docs](physical_top_impl_cpp_docs.md)


## U

### `Unless`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](physical_top_impl_cpp_docs.md)

### `UnrecoverableError`

```
                type_.ToString()](const std::shared_ptr<ColumnVector> &, u32, const std::shared_ptr<ColumnVector> &, u32) -> std::strong_ordering {
  ...
```

[↑ Back to docs](physical_top_impl_cpp_docs.md)

### `Using`

```
    std::vector<std::vector<std::shared_ptr<ColumnVector>>> eval_columns = GetEvalColumns(expressions_, expr_states_, input_data_block_array);
    // ...
```

[↑ Back to docs](physical_top_impl_cpp_docs.md)

### `u32`

```
    eval_columns.reserve(data_block_array.size());
    const u32 sort_expr_count = expressions.size();
    for (auto &data_block_ptr : data_block_arra...
```

[↑ Back to docs](physical_top_impl_cpp_docs.md)

### `under`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](physical_top_impl_cpp_docs.md)

### `unique_ptr`

```
                                                                                  std::vector<std::shared_ptr<ExpressionState>> &expr_states,
        ...
```

[↑ Back to docs](physical_top_impl_cpp_docs.md)

### `use`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](physical_top_impl_cpp_docs.md)


## V

### `VarcharT`

```

// template for VarcharT and BooleanT types with three-way comparison method
template <OrderType compare_order, BinaryGenerateBoolean T>
```

[↑ Back to docs](physical_top_impl_cpp_docs.md)

### `Version`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](physical_top_impl_cpp_docs.md)

### `value_expression`

```
import :data_block;
import :value_expression;
import :column_vector;
```

[↑ Back to docs](physical_top_impl_cpp_docs.md)

### `vector`

```
import :value_expression;
import :column_vector;
import :infinity_exception;
```

[↑ Back to docs](physical_top_impl_cpp_docs.md)

### `void`

```

void TopSolver::Init() {
    for (size_t i = 0; i < expressions_.size(); i++) {
```

[↑ Back to docs](physical_top_impl_cpp_docs.md)


## W

### `WARRANTIES`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](physical_top_impl_cpp_docs.md)

### `WITHOUT`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](physical_top_impl_cpp_docs.md)

### `WriteToOutput`

```

    WriteToOutput(input_data_block_array, block_row_ids, output_data_block_array);
}
```

[↑ Back to docs](physical_top_impl_cpp_docs.md)

### `way`

```

// general template for POD types without three-way comparison but with operator< and operator==
template <OrderType compare_order, BinaryGenerateBoo...
```

[↑ Back to docs](physical_top_impl_cpp_docs.md)

### `while`

```

    while (!pq.empty()) {
        std::pair<u32, u32> block_row_id = pq.top();
```

[↑ Back to docs](physical_top_impl_cpp_docs.md)

### `with`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](physical_top_impl_cpp_docs.md)

### `without`

```

// general template for POD types without three-way comparison but with operator< and operator==
template <OrderType compare_order, BinaryGenerateBoo...
```

[↑ Back to docs](physical_top_impl_cpp_docs.md)

### `writing`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](physical_top_impl_cpp_docs.md)

### `www`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](physical_top_impl_cpp_docs.md)


## Y

### `You`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](physical_top_impl_cpp_docs.md)

### `you`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](physical_top_impl_cpp_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
