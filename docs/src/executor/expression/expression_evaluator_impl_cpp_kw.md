# Keywords Index: expression_evaluator_impl.cpp

**Source:** `src/executor/expression/expression_evaluator_impl.cpp`
**Total Keywords:** 259

---


## A

### `ANY`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](expression_evaluator_impl_cpp_docs.md)

### `AggregateExpression`

```
        case ExpressionType::kAggregate:
            return Execute(std::static_pointer_cast<AggregateExpression>(expr), state, output_column);
      ...
```

[↑ Back to docs](expression_evaluator_impl_cpp_docs.md)

### `AggregateFlag`

```
    switch (state->agg_flag_) {
        case AggregateFlag::kUninitialized: {
            expr->aggregate_function_.init_func_(data_state);
```

[↑ Back to docs](expression_evaluator_impl_cpp_docs.md)

### `All`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](expression_evaluator_impl_cpp_docs.md)

### `Apache`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](expression_evaluator_impl_cpp_docs.md)

### `AppendByPtr`

```
            const char *result_ptr = expr->aggregate_function_.finalize_func_(data_state);
            output_column_vector->AppendByPtr(result_ptr);
...
```

[↑ Back to docs](expression_evaluator_impl_cpp_docs.md)

### `agg_flag_`

```

    switch (state->agg_flag_) {
        case AggregateFlag::kUninitialized: {
```

[↑ Back to docs](expression_evaluator_impl_cpp_docs.md)

### `agg_state_`

```

    auto data_state = state->agg_state_;

```

[↑ Back to docs](expression_evaluator_impl_cpp_docs.md)

### `aggregate_expression`

```
import :base_expression;
import :aggregate_expression;
import :case_expression;
```

[↑ Back to docs](expression_evaluator_impl_cpp_docs.md)

### `aggregate_function_`

```

    if (expr->aggregate_function_.return_type_ != *output_column_vector->data_type()) {
        Status status = Status::DataTypeMismatch(expr->aggreg...
```

[↑ Back to docs](expression_evaluator_impl_cpp_docs.md)

### `agreed`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](expression_evaluator_impl_cpp_docs.md)

### `allocate`

```
    // Create output chunk.
    // TODO: Now output chunk is pre-allocate memory in expression state
    // TODO: In the future, it can be implemented...
```

[↑ Back to docs](expression_evaluator_impl_cpp_docs.md)

### `allocation`

```
    // TODO: Now output chunk is pre-allocate memory in expression state
    // TODO: In the future, it can be implemented as on-demand allocation.
  ...
```

[↑ Back to docs](expression_evaluator_impl_cpp_docs.md)

### `and`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](expression_evaluator_impl_cpp_docs.md)

### `apache`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](expression_evaluator_impl_cpp_docs.md)

### `applicable`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](expression_evaluator_impl_cpp_docs.md)

### `argument_count`

```

    size_t argument_count = expr->arguments().size();
    std::vector<std::shared_ptr<ColumnVector>> arguments;
```

[↑ Back to docs](expression_evaluator_impl_cpp_docs.md)

### `argument_expr`

```
        std::shared_ptr<ExpressionState> &argument_state = state->Children()[i];
        std::shared_ptr<BaseExpression> &argument_expr = expr->argume...
```

[↑ Back to docs](expression_evaluator_impl_cpp_docs.md)

### `argument_output`

```
        std::shared_ptr<BaseExpression> &argument_expr = expr->arguments()[i];
        std::shared_ptr<ColumnVector> &argument_output = argument_state...
```

[↑ Back to docs](expression_evaluator_impl_cpp_docs.md)

### `argument_state`

```
    for (size_t i = 0; i < argument_count; ++i) {
        std::shared_ptr<ExpressionState> &argument_state = state->Children()[i];
        std::shared...
```

[↑ Back to docs](expression_evaluator_impl_cpp_docs.md)

### `arguments`

```
    std::shared_ptr<ExpressionState> &child_state = state->Children()[0];
    std::shared_ptr<BaseExpression> &child_expr = expr->arguments()[0];
    ...
```

[↑ Back to docs](expression_evaluator_impl_cpp_docs.md)

### `auto`

```

    auto data_state = state->agg_state_;

```

[↑ Back to docs](expression_evaluator_impl_cpp_docs.md)


## B

### `BASIS`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](expression_evaluator_impl_cpp_docs.md)

### `BaseExpression`

```

void ExpressionEvaluator::Execute(const std::shared_ptr<BaseExpression> &expr,
                                  std::shared_ptr<ExpressionState> &st...
```

[↑ Back to docs](expression_evaluator_impl_cpp_docs.md)

### `Bitmask`

```
        segment_row_count = expr->block_index_->new_segment_block_index_.at(segment_id).segment_offset();
        const Bitmask *segment_filter_result...
```

[↑ Back to docs](expression_evaluator_impl_cpp_docs.md)

### `BlockOffset`

```
    const auto *rowid_ptr = reinterpret_cast<const RowID *>(expect_rowid_col->data());
    for (BlockOffset idx = 0; idx < input_data_block_->row_coun...
```

[↑ Back to docs](expression_evaluator_impl_cpp_docs.md)

### `back`

```
        Execute(argument_expr, argument_state, argument_output);
        arguments.emplace_back(argument_output);
    }
```

[↑ Back to docs](expression_evaluator_impl_cpp_docs.md)

### `base_expression`

```
import :expression_evaluator;
import :base_expression;
import :aggregate_expression;
```

[↑ Back to docs](expression_evaluator_impl_cpp_docs.md)

### `bitmap_ref`

```
            } else {
                auto &bitmap_ref = expr->segment_results_[segment_id];
                bitmap_ref = expr->filter_fulltext_evaluat...
```

[↑ Back to docs](expression_evaluator_impl_cpp_docs.md)

### `block`

```
import :filter_fulltext_expression;
import :data_block;
import :column_vector;
```

[↑ Back to docs](expression_evaluator_impl_cpp_docs.md)

### `block_index`

```
import :roaring_bitmap;
import :block_index;
import :infinity_exception;
```

[↑ Back to docs](expression_evaluator_impl_cpp_docs.md)

### `block_index_`

```
        SegmentOffset segment_row_count = 0;
        segment_row_count = expr->block_index_->new_segment_block_index_.at(segment_id).segment_offset();...
```

[↑ Back to docs](expression_evaluator_impl_cpp_docs.md)

### `bool`

```
    if (left_state->OutputColumnVector()->vector_type() == ColumnVectorType::kConstant) {
        bool in_result = (expr->in_type() == InType::kIn) ? ...
```

[↑ Back to docs](expression_evaluator_impl_cpp_docs.md)

### `bound_cast_func`

```
import :expression_type;
import :bound_cast_func;
import :logger;
```

[↑ Back to docs](expression_evaluator_impl_cpp_docs.md)

### `break`

```
            expr->aggregate_function_.update_func_(data_state, child_output_col);
            break;
        }
```

[↑ Back to docs](expression_evaluator_impl_cpp_docs.md)

### `buffer_`

```
        for (size_t idx = 0; idx < input_data_block_->row_count(); idx++) {
            output_column_vector->buffer_->SetCompactBit(idx, in_result);
...
```

[↑ Back to docs](expression_evaluator_impl_cpp_docs.md)


## C

### `CONDITIONS`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](expression_evaluator_impl_cpp_docs.md)

### `Case`

```
            return Execute(std::static_pointer_cast<CastExpression>(expr), state, output_column);
        case ExpressionType::kCase:
            retu...
```

[↑ Back to docs](expression_evaluator_impl_cpp_docs.md)

### `CaseExpression`

```
        case ExpressionType::kCase:
            return Execute(std::static_pointer_cast<CaseExpression>(expr), state, output_column);
        case Exp...
```

[↑ Back to docs](expression_evaluator_impl_cpp_docs.md)

### `CastExpression`

```
        case ExpressionType::kCast:
            return Execute(std::static_pointer_cast<CastExpression>(expr), state, output_column);
        case Exp...
```

[↑ Back to docs](expression_evaluator_impl_cpp_docs.md)

### `CastParameters`

```

    CastParameters cast_parameters;

```

[↑ Back to docs](expression_evaluator_impl_cpp_docs.md)

### `Children`

```
    in_aggregate_ = true;
    std::shared_ptr<ExpressionState> &child_state = state->Children()[0];
    std::shared_ptr<BaseExpression> &child_expr = ...
```

[↑ Back to docs](expression_evaluator_impl_cpp_docs.md)

### `Column`

```
                                  std::shared_ptr<ExpressionState> &state,
                                  std::shared_ptr<ColumnVector> &output_col...
```

[↑ Back to docs](expression_evaluator_impl_cpp_docs.md)

### `ColumnExpression`

```
        case ExpressionType::kColumn:
            return Execute(std::static_pointer_cast<ColumnExpression>(expr), state, output_column);
        case...
```

[↑ Back to docs](expression_evaluator_impl_cpp_docs.md)

### `ColumnVector`

```
                                  std::shared_ptr<ExpressionState> &state,
                                  std::shared_ptr<ColumnVector> &output_col...
```

[↑ Back to docs](expression_evaluator_impl_cpp_docs.md)

### `ColumnVectorType`

```
    // in expression evaluates to a constant
    if (left_state->OutputColumnVector()->vector_type() == ColumnVectorType::kConstant) {
        bool in...
```

[↑ Back to docs](expression_evaluator_impl_cpp_docs.md)

### `Copyright`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](expression_evaluator_impl_cpp_docs.md)

### `Create`

```
    std::shared_ptr<BaseExpression> &child_expr = expr->arguments()[0];
    // Create output chunk.
    // TODO: Now output chunk is pre-allocate memo...
```

[↑ Back to docs](expression_evaluator_impl_cpp_docs.md)

### `can`

```
    // TODO: Now output chunk is pre-allocate memory in expression state
    // TODO: In the future, it can be implemented as on-demand allocation.
  ...
```

[↑ Back to docs](expression_evaluator_impl_cpp_docs.md)

### `case`

```
import :aggregate_expression;
import :case_expression;
import :cast_expression;
```

[↑ Back to docs](expression_evaluator_impl_cpp_docs.md)

### `case_expression`

```
import :aggregate_expression;
import :case_expression;
import :cast_expression;
```

[↑ Back to docs](expression_evaluator_impl_cpp_docs.md)

### `cast_expression`

```
import :case_expression;
import :cast_expression;
import :column_expression;
```

[↑ Back to docs](expression_evaluator_impl_cpp_docs.md)

### `cast_parameters`

```

    CastParameters cast_parameters;

```

[↑ Back to docs](expression_evaluator_impl_cpp_docs.md)

### `char`

```
            expr->aggregate_function_.update_func_(data_state, child_output_col);
            const char *result_ptr = expr->aggregate_function_.final...
```

[↑ Back to docs](expression_evaluator_impl_cpp_docs.md)

### `child_expr`

```
    std::shared_ptr<ExpressionState> &child_state = state->Children()[0];
    std::shared_ptr<BaseExpression> &child_expr = expr->arguments()[0];
    ...
```

[↑ Back to docs](expression_evaluator_impl_cpp_docs.md)

### `child_output`

```
    // TODO: In the future, it can be implemented as on-demand allocation.
    std::shared_ptr<ColumnVector> &child_output_col = child_state->OutputCo...
```

[↑ Back to docs](expression_evaluator_impl_cpp_docs.md)

### `child_output_col`

```
    // TODO: In the future, it can be implemented as on-demand allocation.
    std::shared_ptr<ColumnVector> &child_output_col = child_state->OutputCo...
```

[↑ Back to docs](expression_evaluator_impl_cpp_docs.md)

### `child_state`

```
    in_aggregate_ = true;
    std::shared_ptr<ExpressionState> &child_state = state->Children()[0];
    std::shared_ptr<BaseExpression> &child_expr = ...
```

[↑ Back to docs](expression_evaluator_impl_cpp_docs.md)

### `chunk`

```
    std::shared_ptr<BaseExpression> &child_expr = expr->arguments()[0];
    // Create output chunk.
    // TODO: Now output chunk is pre-allocate memo...
```

[↑ Back to docs](expression_evaluator_impl_cpp_docs.md)

### `column`

```
import :cast_expression;
import :column_expression;
import :function_expression;
```

[↑ Back to docs](expression_evaluator_impl_cpp_docs.md)

### `column_count`

```
    }
    if (column_index >= input_data_block_->column_count()) {
        UnrecoverableError("Invalid column index");
```

[↑ Back to docs](expression_evaluator_impl_cpp_docs.md)

### `column_expression`

```
import :cast_expression;
import :column_expression;
import :function_expression;
```

[↑ Back to docs](expression_evaluator_impl_cpp_docs.md)

### `column_index`

```
                                  std::shared_ptr<ColumnVector> &output_column_vector) {
    size_t column_index = expr->column_index();

```

[↑ Back to docs](expression_evaluator_impl_cpp_docs.md)

### `column_vector`

```
import :data_block;
import :column_vector;
import :expression_state;
```

[↑ Back to docs](expression_evaluator_impl_cpp_docs.md)

### `column_vectors`

```

    output_column_vector = input_data_block_->column_vectors[column_index];
}
```

[↑ Back to docs](expression_evaluator_impl_cpp_docs.md)

### `compliance`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](expression_evaluator_impl_cpp_docs.md)

### `const`

```

void ExpressionEvaluator::Init(const DataBlock *input_data_block) { input_data_block_ = input_data_block; }

```

[↑ Back to docs](expression_evaluator_impl_cpp_docs.md)

### `constant`

```

    // in expression evaluates to a constant
    if (left_state->OutputColumnVector()->vector_type() == ColumnVectorType::kConstant) {
```

[↑ Back to docs](expression_evaluator_impl_cpp_docs.md)

### `copy`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](expression_evaluator_impl_cpp_docs.md)


## D

### `DataBlock`

```

void ExpressionEvaluator::Init(const DataBlock *input_data_block) { input_data_block_ = input_data_block; }

```

[↑ Back to docs](expression_evaluator_impl_cpp_docs.md)

### `DataTypeMismatch`

```
    if (expr->aggregate_function_.return_type_ != *output_column_vector->data_type()) {
        Status status = Status::DataTypeMismatch(expr->aggrega...
```

[↑ Back to docs](expression_evaluator_impl_cpp_docs.md)

### `data`

```
import :filter_fulltext_expression;
import :data_block;
import :column_vector;
```

[↑ Back to docs](expression_evaluator_impl_cpp_docs.md)

### `data_block`

```
import :filter_fulltext_expression;
import :data_block;
import :column_vector;
```

[↑ Back to docs](expression_evaluator_impl_cpp_docs.md)

### `data_state`

```

    auto data_state = state->agg_state_;

```

[↑ Back to docs](expression_evaluator_impl_cpp_docs.md)

### `data_type`

```

    if (expr->aggregate_function_.return_type_ != *output_column_vector->data_type()) {
        Status status = Status::DataTypeMismatch(expr->aggreg...
```

[↑ Back to docs](expression_evaluator_impl_cpp_docs.md)

### `default`

```
            return Execute(std::static_pointer_cast<FilterFulltextExpression>(expr), state, output_column);
        default: {
            Unrecoverab...
```

[↑ Back to docs](expression_evaluator_impl_cpp_docs.md)

### `demand`

```
    // TODO: Now output chunk is pre-allocate memory in expression state
    // TODO: In the future, it can be implemented as on-demand allocation.
  ...
```

[↑ Back to docs](expression_evaluator_impl_cpp_docs.md)

### `distributed`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](expression_evaluator_impl_cpp_docs.md)


## E

### `Evaluate`

```
                auto &bitmap_ref = expr->segment_results_[segment_id];
                bitmap_ref = expr->filter_fulltext_evaluator_->Evaluate(segment...
```

[↑ Back to docs](expression_evaluator_impl_cpp_docs.md)

### `Execute`

```

void ExpressionEvaluator::Execute(const std::shared_ptr<BaseExpression> &expr,
                                  std::shared_ptr<ExpressionState> &st...
```

[↑ Back to docs](expression_evaluator_impl_cpp_docs.md)

### `Exists`

```
    if (left_state->OutputColumnVector()->vector_type() == ColumnVectorType::kConstant) {
        bool in_result = (expr->in_type() == InType::kIn) ? ...
```

[↑ Back to docs](expression_evaluator_impl_cpp_docs.md)

### `ExpressionEvaluator`

```

void ExpressionEvaluator::Init(const DataBlock *input_data_block) { input_data_block_ = input_data_block; }

```

[↑ Back to docs](expression_evaluator_impl_cpp_docs.md)

### `ExpressionState`

```
void ExpressionEvaluator::Execute(const std::shared_ptr<BaseExpression> &expr,
                                  std::shared_ptr<ExpressionState> &sta...
```

[↑ Back to docs](expression_evaluator_impl_cpp_docs.md)

### `ExpressionType`

```
    switch (expr->type()) {
        case ExpressionType::kAggregate:
            return Execute(std::static_pointer_cast<AggregateExpression>(expr), s...
```

[↑ Back to docs](expression_evaluator_impl_cpp_docs.md)

### `either`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](expression_evaluator_impl_cpp_docs.md)

### `else`

```
                segment_filter_result_ptr = &(it->second);
            } else {
                auto &bitmap_ref = expr->segment_results_[segment_id];
```

[↑ Back to docs](expression_evaluator_impl_cpp_docs.md)

### `emplace_back`

```
        Execute(argument_expr, argument_state, argument_output);
        arguments.emplace_back(argument_output);
    }
```

[↑ Back to docs](expression_evaluator_impl_cpp_docs.md)

### `empty`

```
                                  std::shared_ptr<ColumnVector> &output_column_vector) {
    if (input_data_block_->column_vectors.empty()) {
        ...
```

[↑ Back to docs](expression_evaluator_impl_cpp_docs.md)

### `end`

```
            const char *result_ptr = expr->aggregate_function_.finalize_func_(data_state);
            output_column_vector->AppendByPtr(result_ptr);
...
```

[↑ Back to docs](expression_evaluator_impl_cpp_docs.md)

### `evaluates`

```

    // in expression evaluates to a constant
    if (left_state->OutputColumnVector()->vector_type() == ColumnVectorType::kConstant) {
```

[↑ Back to docs](expression_evaluator_impl_cpp_docs.md)

### `except`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](expression_evaluator_impl_cpp_docs.md)

### `execution`

```
void ExpressionEvaluator::Execute(const std::shared_ptr<CaseExpression> &, std::shared_ptr<ExpressionState> &, std::shared_ptr<ColumnVector> &) {
    ...
```

[↑ Back to docs](expression_evaluator_impl_cpp_docs.md)

### `expect_rowid_col`

```
    }
    const auto *expect_rowid_col = input_data_block_->column_vectors.back().get();
    if (expect_rowid_col->data_type()->type() != LogicalType:...
```

[↑ Back to docs](expression_evaluator_impl_cpp_docs.md)

### `expr`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](expression_evaluator_impl_cpp_docs.md)

### `express`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](expression_evaluator_impl_cpp_docs.md)

### `expression`

```

module infinity_core:expression_evaluator.impl;

```

[↑ Back to docs](expression_evaluator_impl_cpp_docs.md)

### `expression_evaluator`

```

module infinity_core:expression_evaluator.impl;

```

[↑ Back to docs](expression_evaluator_impl_cpp_docs.md)

### `expression_state`

```
import :column_vector;
import :expression_state;
import :status;
```

[↑ Back to docs](expression_evaluator_impl_cpp_docs.md)

### `expression_type`

```
import :infinity_exception;
import :expression_type;
import :bound_cast_func;
```

[↑ Back to docs](expression_evaluator_impl_cpp_docs.md)


## F

### `FilterFulltextExpression`

```
        case ExpressionType::kFilterFullText:
            return Execute(std::static_pointer_cast<FilterFulltextExpression>(expr), state, output_colum...
```

[↑ Back to docs](expression_evaluator_impl_cpp_docs.md)

### `Finalize`

```
    output_column_vector->SetValueByIndex(0, value);
    output_column_vector->Finalize(1);
}
```

[↑ Back to docs](expression_evaluator_impl_cpp_docs.md)

### `FunctionExpression`

```
        case ExpressionType::kFunction:
            return Execute(std::static_pointer_cast<FunctionExpression>(expr), state, output_column);
        ...
```

[↑ Back to docs](expression_evaluator_impl_cpp_docs.md)

### `false`

```

    in_aggregate_ = false;
}
```

[↑ Back to docs](expression_evaluator_impl_cpp_docs.md)

### `file`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](expression_evaluator_impl_cpp_docs.md)

### `filter_fulltext_evaluator_`

```
                auto &bitmap_ref = expr->segment_results_[segment_id];
                bitmap_ref = expr->filter_fulltext_evaluator_->Evaluate(segment...
```

[↑ Back to docs](expression_evaluator_impl_cpp_docs.md)

### `filter_fulltext_expression`

```
import :in_expression;
import :filter_fulltext_expression;
import :data_block;
```

[↑ Back to docs](expression_evaluator_impl_cpp_docs.md)

### `finalize_func_`

```
            expr->aggregate_function_.update_func_(data_state, child_output_col);
            const char *result_ptr = expr->aggregate_function_.final...
```

[↑ Back to docs](expression_evaluator_impl_cpp_docs.md)

### `find`

```
            std::shared_lock lock(expr->rw_mutex_);
            if (const auto it = expr->segment_results_.find(segment_id); it != expr->segment_resul...
```

[↑ Back to docs](expression_evaluator_impl_cpp_docs.md)

### `fmt`

```
        default: {
            UnrecoverableError(fmt::format("Unknown expression type: {}", expr->Name()));
        }
```

[↑ Back to docs](expression_evaluator_impl_cpp_docs.md)

### `for`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](expression_evaluator_impl_cpp_docs.md)

### `format`

```
        default: {
            UnrecoverableError(fmt::format("Unknown expression type: {}", expr->Name()));
        }
```

[↑ Back to docs](expression_evaluator_impl_cpp_docs.md)

### `func_`

```
        case AggregateFlag::kUninitialized: {
            expr->aggregate_function_.init_func_(data_state);
            state->agg_flag_ = AggregateFl...
```

[↑ Back to docs](expression_evaluator_impl_cpp_docs.md)

### `func_input_data_block`

```

    DataBlock func_input_data_block;
    if (!expr->nullary_) {
```

[↑ Back to docs](expression_evaluator_impl_cpp_docs.md)

### `function`

```
import :column_expression;
import :function_expression;
import :reference_expression;
```

[↑ Back to docs](expression_evaluator_impl_cpp_docs.md)

### `function_`

```
import :column_expression;
import :function_expression;
import :reference_expression;
```

[↑ Back to docs](expression_evaluator_impl_cpp_docs.md)

### `function_expression`

```
import :column_expression;
import :function_expression;
import :reference_expression;
```

[↑ Back to docs](expression_evaluator_impl_cpp_docs.md)

### `future`

```
    // TODO: Now output chunk is pre-allocate memory in expression state
    // TODO: In the future, it can be implemented as on-demand allocation.
  ...
```

[↑ Back to docs](expression_evaluator_impl_cpp_docs.md)


## G

### `GetValue`

```
    // memory copy here.
    auto value = expr->GetValue();
    output_column_vector->SetValueByIndex(0, value);
```

[↑ Back to docs](expression_evaluator_impl_cpp_docs.md)

### `GetValueByIndex`

```
    if (left_state->OutputColumnVector()->vector_type() == ColumnVectorType::kConstant) {
        bool in_result = (expr->in_type() == InType::kIn) ? ...
```

[↑ Back to docs](expression_evaluator_impl_cpp_docs.md)

### `get`

```
    }
    const auto *expect_rowid_col = input_data_block_->column_vectors.back().get();
    if (expect_rowid_col->data_type()->type() != LogicalType:...
```

[↑ Back to docs](expression_evaluator_impl_cpp_docs.md)

### `governing`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](expression_evaluator_impl_cpp_docs.md)


## H

### `here`

```
                                  std::shared_ptr<ColumnVector> &output_column_vector) {
    // memory copy here.
    auto value = expr->GetValue();
```

[↑ Back to docs](expression_evaluator_impl_cpp_docs.md)

### `https`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](expression_evaluator_impl_cpp_docs.md)


## I

### `InExpression`

```
        case ExpressionType::kIn:
            return Execute(std::static_pointer_cast<InExpression>(expr), state, output_column);
        case Express...
```

[↑ Back to docs](expression_evaluator_impl_cpp_docs.md)

### `InType`

```
    if (left_state->OutputColumnVector()->vector_type() == ColumnVectorType::kConstant) {
        bool in_result = (expr->in_type() == InType::kIn) ? ...
```

[↑ Back to docs](expression_evaluator_impl_cpp_docs.md)

### `Inc`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](expression_evaluator_impl_cpp_docs.md)

### `InfiniFlow`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](expression_evaluator_impl_cpp_docs.md)

### `Init`

```

void ExpressionEvaluator::Init(const DataBlock *input_data_block) { input_data_block_ = input_data_block; }

```

[↑ Back to docs](expression_evaluator_impl_cpp_docs.md)

### `Input`

```
    if (input_data_block_ == nullptr) {
        UnrecoverableError("Input data block is NULL");
    }
```

[↑ Back to docs](expression_evaluator_impl_cpp_docs.md)

### `Invalid`

```
    if (column_index >= input_data_block_->column_count()) {
        UnrecoverableError("Invalid column index");
    }
```

[↑ Back to docs](expression_evaluator_impl_cpp_docs.md)

### `IsTrue`

```
        }
        const auto row_result = segment_filter_result_ptr->IsTrue(row_id.segment_offset_);
        output_column_vector->buffer_->SetCompact...
```

[↑ Back to docs](expression_evaluator_impl_cpp_docs.md)

### `idx`

```
                                                          : !expr->Exists(left_state_output->GetValueByIndex(0));
        for (size_t idx = 0; idx < i...
```

[↑ Back to docs](expression_evaluator_impl_cpp_docs.md)

### `impl`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](expression_evaluator_impl_cpp_docs.md)

### `implemented`

```
    // TODO: Now output chunk is pre-allocate memory in expression state
    // TODO: In the future, it can be implemented as on-demand allocation.
  ...
```

[↑ Back to docs](expression_evaluator_impl_cpp_docs.md)

### `implied`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](expression_evaluator_impl_cpp_docs.md)

### `import`

```

import :expression_evaluator;
import :base_expression;
```

[↑ Back to docs](expression_evaluator_impl_cpp_docs.md)

### `in_aggregate_`

```
                                  std::shared_ptr<ColumnVector> &output_column_vector) {
    if (in_aggregate_) {
        Status status = Status::Recu...
```

[↑ Back to docs](expression_evaluator_impl_cpp_docs.md)

### `in_expression`

```
import :value_expression;
import :in_expression;
import :filter_fulltext_expression;
```

[↑ Back to docs](expression_evaluator_impl_cpp_docs.md)

### `in_result`

```
    if (left_state->OutputColumnVector()->vector_type() == ColumnVectorType::kConstant) {
        bool in_result = (expr->in_type() == InType::kIn) ? ...
```

[↑ Back to docs](expression_evaluator_impl_cpp_docs.md)

### `in_type`

```
    if (left_state->OutputColumnVector()->vector_type() == ColumnVectorType::kConstant) {
        bool in_result = (expr->in_type() == InType::kIn) ? ...
```

[↑ Back to docs](expression_evaluator_impl_cpp_docs.md)

### `index`

```
import :roaring_bitmap;
import :block_index;
import :infinity_exception;
```

[↑ Back to docs](expression_evaluator_impl_cpp_docs.md)

### `infinity`

```

module infinity_core:expression_evaluator.impl;

```

[↑ Back to docs](expression_evaluator_impl_cpp_docs.md)

### `infinity_core`

```

module infinity_core:expression_evaluator.impl;

```

[↑ Back to docs](expression_evaluator_impl_cpp_docs.md)

### `infinity_exception`

```
import :block_index;
import :infinity_exception;
import :expression_type;
```

[↑ Back to docs](expression_evaluator_impl_cpp_docs.md)

### `init_func_`

```
        case AggregateFlag::kUninitialized: {
            expr->aggregate_function_.init_func_(data_state);
            state->agg_flag_ = AggregateFl...
```

[↑ Back to docs](expression_evaluator_impl_cpp_docs.md)

### `input_data_block`

```

void ExpressionEvaluator::Init(const DataBlock *input_data_block) { input_data_block_ = input_data_block; }

```

[↑ Back to docs](expression_evaluator_impl_cpp_docs.md)

### `input_data_block_`

```

void ExpressionEvaluator::Init(const DataBlock *input_data_block) { input_data_block_ = input_data_block; }

```

[↑ Back to docs](expression_evaluator_impl_cpp_docs.md)

### `internal_types`

```
import logical_type;
import internal_types;

```

[↑ Back to docs](expression_evaluator_impl_cpp_docs.md)


## K

### `KIND`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](expression_evaluator_impl_cpp_docs.md)


## L

### `LICENSE`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](expression_evaluator_impl_cpp_docs.md)

### `License`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](expression_evaluator_impl_cpp_docs.md)

### `Licensed`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](expression_evaluator_impl_cpp_docs.md)

### `LogicalType`

```
    const auto *expect_rowid_col = input_data_block_->column_vectors.back().get();
    if (expect_rowid_col->data_type()->type() != LogicalType::kRowI...
```

[↑ Back to docs](expression_evaluator_impl_cpp_docs.md)

### `language`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](expression_evaluator_impl_cpp_docs.md)

### `last`

```
    if (expect_rowid_col->data_type()->type() != LogicalType::kRowID) {
        UnrecoverableError("Input data type last column is not rowid");
    }
```

[↑ Back to docs](expression_evaluator_impl_cpp_docs.md)

### `law`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](expression_evaluator_impl_cpp_docs.md)

### `left_expression`

```
                                  std::shared_ptr<ColumnVector> &output_column_vector) {
    std::shared_ptr<BaseExpression> &left_expression = expr->...
```

[↑ Back to docs](expression_evaluator_impl_cpp_docs.md)

### `left_operand`

```
                                  std::shared_ptr<ColumnVector> &output_column_vector) {
    std::shared_ptr<BaseExpression> &left_expression = expr->...
```

[↑ Back to docs](expression_evaluator_impl_cpp_docs.md)

### `left_state`

```
    std::shared_ptr<BaseExpression> &left_expression = expr->left_operand();
    std::shared_ptr<ExpressionState> &left_state = state->Children()[0];
...
```

[↑ Back to docs](expression_evaluator_impl_cpp_docs.md)

### `left_state_output`

```
    std::shared_ptr<ExpressionState> &left_state = state->Children()[0];
    std::shared_ptr<ColumnVector> &left_state_output = left_state->OutputColu...
```

[↑ Back to docs](expression_evaluator_impl_cpp_docs.md)

### `licenses`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](expression_evaluator_impl_cpp_docs.md)

### `limitations`

```
// See the License for the specific language governing permissions and
// limitations under the License.

```

[↑ Back to docs](expression_evaluator_impl_cpp_docs.md)

### `lock`

```
import :filter_fulltext_expression;
import :data_block;
import :column_vector;
```

[↑ Back to docs](expression_evaluator_impl_cpp_docs.md)

### `logger`

```
import :bound_cast_func;
import :logger;

```

[↑ Back to docs](expression_evaluator_impl_cpp_docs.md)

### `logical_type`

```

import logical_type;
import internal_types;
```

[↑ Back to docs](expression_evaluator_impl_cpp_docs.md)


## M

### `may`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](expression_evaluator_impl_cpp_docs.md)

### `memory`

```
    // Create output chunk.
    // TODO: Now output chunk is pre-allocate memory in expression state
    // TODO: In the future, it can be implemented...
```

[↑ Back to docs](expression_evaluator_impl_cpp_docs.md)

### `module`

```

module infinity_core:expression_evaluator.impl;

```

[↑ Back to docs](expression_evaluator_impl_cpp_docs.md)


## N

### `NULL`

```
    if (input_data_block_ == nullptr) {
        UnrecoverableError("Input data block is NULL");
    }
```

[↑ Back to docs](expression_evaluator_impl_cpp_docs.md)

### `Name`

```
        default: {
            UnrecoverableError(fmt::format("Unknown expression type: {}", expr->Name()));
        }
```

[↑ Back to docs](expression_evaluator_impl_cpp_docs.md)

### `Now`

```
    // Create output chunk.
    // TODO: Now output chunk is pre-allocate memory in expression state
    // TODO: In the future, it can be implemented...
```

[↑ Back to docs](expression_evaluator_impl_cpp_docs.md)

### `namespace`

```

namespace infinity {

```

[↑ Back to docs](expression_evaluator_impl_cpp_docs.md)

### `new_segment_block_index_`

```
        SegmentOffset segment_row_count = 0;
        segment_row_count = expr->block_index_->new_segment_block_index_.at(segment_id).segment_offset();...
```

[↑ Back to docs](expression_evaluator_impl_cpp_docs.md)

### `not`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](expression_evaluator_impl_cpp_docs.md)

### `nullary_`

```
    DataBlock func_input_data_block;
    if (!expr->nullary_) {
        func_input_data_block.Init(arguments);
```

[↑ Back to docs](expression_evaluator_impl_cpp_docs.md)

### `nullptr`

```

    if (input_data_block_ == nullptr) {
        UnrecoverableError("Input data block is NULL");
```

[↑ Back to docs](expression_evaluator_impl_cpp_docs.md)


## O

### `OutputColumnVector`

```
    // TODO: In the future, it can be implemented as on-demand allocation.
    std::shared_ptr<ColumnVector> &child_output_col = child_state->OutputCo...
```

[↑ Back to docs](expression_evaluator_impl_cpp_docs.md)

### `obtain`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](expression_evaluator_impl_cpp_docs.md)

### `org`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](expression_evaluator_impl_cpp_docs.md)

### `output`

```
                                  std::shared_ptr<ExpressionState> &state,
                                  std::shared_ptr<ColumnVector> &output_col...
```

[↑ Back to docs](expression_evaluator_impl_cpp_docs.md)

### `output_column`

```
                                  std::shared_ptr<ExpressionState> &state,
                                  std::shared_ptr<ColumnVector> &output_col...
```

[↑ Back to docs](expression_evaluator_impl_cpp_docs.md)

### `output_column_vector`

```
                                  std::shared_ptr<ExpressionState> &state,
                                  std::shared_ptr<ColumnVector> &output_col...
```

[↑ Back to docs](expression_evaluator_impl_cpp_docs.md)


## P

### `permissions`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](expression_evaluator_impl_cpp_docs.md)

### `pre`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](expression_evaluator_impl_cpp_docs.md)


## R

### `RecoverableError`

```
        Status status = Status::RecursiveAggregate(expr->ToString());
        RecoverableError(status);
    }
```

[↑ Back to docs](expression_evaluator_impl_cpp_docs.md)

### `RecursiveAggregate`

```
    if (in_aggregate_) {
        Status status = Status::RecursiveAggregate(expr->ToString());
        RecoverableError(status);
```

[↑ Back to docs](expression_evaluator_impl_cpp_docs.md)

### `ReferenceExpression`

```
        case ExpressionType::kReference:
            return Execute(std::static_pointer_cast<ReferenceExpression>(expr), state, output_column);
      ...
```

[↑ Back to docs](expression_evaluator_impl_cpp_docs.md)

### `RowID`

```
    const auto *expect_rowid_col = input_data_block_->column_vectors.back().get();
    if (expect_rowid_col->data_type()->type() != LogicalType::kRowI...
```

[↑ Back to docs](expression_evaluator_impl_cpp_docs.md)

### `reference_expression`

```
import :function_expression;
import :reference_expression;
import :value_expression;
```

[↑ Back to docs](expression_evaluator_impl_cpp_docs.md)

### `reinterpret_cast`

```
    }
    const auto *rowid_ptr = reinterpret_cast<const RowID *>(expect_rowid_col->data());
    for (BlockOffset idx = 0; idx < input_data_block_->ro...
```

[↑ Back to docs](expression_evaluator_impl_cpp_docs.md)

### `required`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](expression_evaluator_impl_cpp_docs.md)

### `reserve`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](expression_evaluator_impl_cpp_docs.md)

### `reserved`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](expression_evaluator_impl_cpp_docs.md)

### `result_ptr`

```
            expr->aggregate_function_.update_func_(data_state, child_output_col);
            const char *result_ptr = expr->aggregate_function_.final...
```

[↑ Back to docs](expression_evaluator_impl_cpp_docs.md)

### `return`

```
        case ExpressionType::kAggregate:
            return Execute(std::static_pointer_cast<AggregateExpression>(expr), state, output_column);
      ...
```

[↑ Back to docs](expression_evaluator_impl_cpp_docs.md)

### `return_type_`

```

    if (expr->aggregate_function_.return_type_ != *output_column_vector->data_type()) {
        Status status = Status::DataTypeMismatch(expr->aggreg...
```

[↑ Back to docs](expression_evaluator_impl_cpp_docs.md)

### `rights`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](expression_evaluator_impl_cpp_docs.md)

### `roaring_bitmap`

```
import :status;
import :roaring_bitmap;
import :block_index;
```

[↑ Back to docs](expression_evaluator_impl_cpp_docs.md)

### `row_count`

```
                                                          : !expr->Exists(left_state_output->GetValueByIndex(0));
        for (size_t idx = 0; idx < i...
```

[↑ Back to docs](expression_evaluator_impl_cpp_docs.md)

### `row_id`

```
    for (BlockOffset idx = 0; idx < input_data_block_->row_count(); ++idx) {
        const RowID row_id = rowid_ptr[idx];
        const SegmentID segm...
```

[↑ Back to docs](expression_evaluator_impl_cpp_docs.md)

### `row_result`

```
        }
        const auto row_result = segment_filter_result_ptr->IsTrue(row_id.segment_offset_);
        output_column_vector->buffer_->SetCompact...
```

[↑ Back to docs](expression_evaluator_impl_cpp_docs.md)

### `rowid`

```
    }
    const auto *expect_rowid_col = input_data_block_->column_vectors.back().get();
    if (expect_rowid_col->data_type()->type() != LogicalType:...
```

[↑ Back to docs](expression_evaluator_impl_cpp_docs.md)

### `rowid_ptr`

```
    }
    const auto *rowid_ptr = reinterpret_cast<const RowID *>(expect_rowid_col->data());
    for (BlockOffset idx = 0; idx < input_data_block_->ro...
```

[↑ Back to docs](expression_evaluator_impl_cpp_docs.md)

### `rw_mutex_`

```
        {
            std::shared_lock lock(expr->rw_mutex_);
            if (const auto it = expr->segment_results_.find(segment_id); it != expr->seg...
```

[↑ Back to docs](expression_evaluator_impl_cpp_docs.md)


## S

### `See`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](expression_evaluator_impl_cpp_docs.md)

### `SegmentID`

```
        const RowID row_id = rowid_ptr[idx];
        const SegmentID segment_id = row_id.segment_id_;
        SegmentOffset segment_row_count = 0;
```

[↑ Back to docs](expression_evaluator_impl_cpp_docs.md)

### `SegmentOffset`

```
        const SegmentID segment_id = row_id.segment_id_;
        SegmentOffset segment_row_count = 0;
        segment_row_count = expr->block_index_->...
```

[↑ Back to docs](expression_evaluator_impl_cpp_docs.md)

### `SetCompactBit`

```
        for (size_t idx = 0; idx < input_data_block_->row_count(); idx++) {
            output_column_vector->buffer_->SetCompactBit(idx, in_result);
...
```

[↑ Back to docs](expression_evaluator_impl_cpp_docs.md)

### `SetValueByIndex`

```
    auto value = expr->GetValue();
    output_column_vector->SetValueByIndex(0, value);
    output_column_vector->Finalize(1);
```

[↑ Back to docs](expression_evaluator_impl_cpp_docs.md)

### `Size`

```

    expr->func_.function(child_output, output_column_vector, child_output->Size(), cast_parameters);
}
```

[↑ Back to docs](expression_evaluator_impl_cpp_docs.md)

### `Status`

```
    if (in_aggregate_) {
        Status status = Status::RecursiveAggregate(expr->ToString());
        RecoverableError(status);
```

[↑ Back to docs](expression_evaluator_impl_cpp_docs.md)

### `second`

```
            if (const auto it = expr->segment_results_.find(segment_id); it != expr->segment_results_.end()) {
                segment_filter_result_p...
```

[↑ Back to docs](expression_evaluator_impl_cpp_docs.md)

### `segment_filter_result_ptr`

```
        segment_row_count = expr->block_index_->new_segment_block_index_.at(segment_id).segment_offset();
        const Bitmask *segment_filter_result...
```

[↑ Back to docs](expression_evaluator_impl_cpp_docs.md)

### `segment_id`

```
        const RowID row_id = rowid_ptr[idx];
        const SegmentID segment_id = row_id.segment_id_;
        SegmentOffset segment_row_count = 0;
```

[↑ Back to docs](expression_evaluator_impl_cpp_docs.md)

### `segment_id_`

```
        const RowID row_id = rowid_ptr[idx];
        const SegmentID segment_id = row_id.segment_id_;
        SegmentOffset segment_row_count = 0;
```

[↑ Back to docs](expression_evaluator_impl_cpp_docs.md)

### `segment_offset`

```
        SegmentOffset segment_row_count = 0;
        segment_row_count = expr->block_index_->new_segment_block_index_.at(segment_id).segment_offset();...
```

[↑ Back to docs](expression_evaluator_impl_cpp_docs.md)

### `segment_offset_`

```
        }
        const auto row_result = segment_filter_result_ptr->IsTrue(row_id.segment_offset_);
        output_column_vector->buffer_->SetCompact...
```

[↑ Back to docs](expression_evaluator_impl_cpp_docs.md)

### `segment_results_`

```
            std::shared_lock lock(expr->rw_mutex_);
            if (const auto it = expr->segment_results_.find(segment_id); it != expr->segment_resul...
```

[↑ Back to docs](expression_evaluator_impl_cpp_docs.md)

### `segment_row_count`

```
        const SegmentID segment_id = row_id.segment_id_;
        SegmentOffset segment_row_count = 0;
        segment_row_count = expr->block_index_->...
```

[↑ Back to docs](expression_evaluator_impl_cpp_docs.md)

### `shared_lock`

```
        {
            std::shared_lock lock(expr->rw_mutex_);
            if (const auto it = expr->segment_results_.find(segment_id); it != expr->seg...
```

[↑ Back to docs](expression_evaluator_impl_cpp_docs.md)

### `shared_ptr`

```

void ExpressionEvaluator::Execute(const std::shared_ptr<BaseExpression> &expr,
                                  std::shared_ptr<ExpressionState> &st...
```

[↑ Back to docs](expression_evaluator_impl_cpp_docs.md)

### `size`

```

    size_t argument_count = expr->arguments().size();
    std::vector<std::shared_ptr<ColumnVector>> arguments;
```

[↑ Back to docs](expression_evaluator_impl_cpp_docs.md)

### `size_t`

```

    size_t argument_count = expr->arguments().size();
    std::vector<std::shared_ptr<ColumnVector>> arguments;
```

[↑ Back to docs](expression_evaluator_impl_cpp_docs.md)

### `software`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](expression_evaluator_impl_cpp_docs.md)

### `specific`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](expression_evaluator_impl_cpp_docs.md)

### `state`

```
import :column_vector;
import :expression_state;
import :status;
```

[↑ Back to docs](expression_evaluator_impl_cpp_docs.md)

### `static_pointer_cast`

```
        case ExpressionType::kAggregate:
            return Execute(std::static_pointer_cast<AggregateExpression>(expr), state, output_column);
      ...
```

[↑ Back to docs](expression_evaluator_impl_cpp_docs.md)

### `status`

```
import :expression_state;
import :status;
import :roaring_bitmap;
```

[↑ Back to docs](expression_evaluator_impl_cpp_docs.md)

### `std`

```

void ExpressionEvaluator::Execute(const std::shared_ptr<BaseExpression> &expr,
                                  std::shared_ptr<ExpressionState> &st...
```

[↑ Back to docs](expression_evaluator_impl_cpp_docs.md)

### `switch`

```

    switch (expr->type()) {
        case ExpressionType::kAggregate:
```

[↑ Back to docs](expression_evaluator_impl_cpp_docs.md)


## T

### `TODO`

```
    // Create output chunk.
    // TODO: Now output chunk is pre-allocate memory in expression state
    // TODO: In the future, it can be implemented...
```

[↑ Back to docs](expression_evaluator_impl_cpp_docs.md)

### `ToString`

```
    if (in_aggregate_) {
        Status status = Status::RecursiveAggregate(expr->ToString());
        RecoverableError(status);
```

[↑ Back to docs](expression_evaluator_impl_cpp_docs.md)

### `the`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](expression_evaluator_impl_cpp_docs.md)

### `third_party`

```

import third_party;

```

[↑ Back to docs](expression_evaluator_impl_cpp_docs.md)

### `this`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](expression_evaluator_impl_cpp_docs.md)

### `true`

```
    }
    in_aggregate_ = true;
    std::shared_ptr<ExpressionState> &child_state = state->Children()[0];
```

[↑ Back to docs](expression_evaluator_impl_cpp_docs.md)

### `type`

```
import :infinity_exception;
import :expression_type;
import :bound_cast_func;
```

[↑ Back to docs](expression_evaluator_impl_cpp_docs.md)


## U

### `Unknown`

```
        default: {
            UnrecoverableError(fmt::format("Unknown expression type: {}", expr->Name()));
        }
```

[↑ Back to docs](expression_evaluator_impl_cpp_docs.md)

### `Unless`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](expression_evaluator_impl_cpp_docs.md)

### `UnrecoverableError`

```
        default: {
            UnrecoverableError(fmt::format("Unknown expression type: {}", expr->Name()));
        }
```

[↑ Back to docs](expression_evaluator_impl_cpp_docs.md)

### `under`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](expression_evaluator_impl_cpp_docs.md)

### `unique_lock`

```
        if (!segment_filter_result_ptr) [[unlikely]] {
            std::unique_lock lock(expr->rw_mutex_);
            if (const auto it = expr->segme...
```

[↑ Back to docs](expression_evaluator_impl_cpp_docs.md)

### `unlikely`

```
        }
        if (!segment_filter_result_ptr) [[unlikely]] {
            std::unique_lock lock(expr->rw_mutex_);
```

[↑ Back to docs](expression_evaluator_impl_cpp_docs.md)

### `update_func_`

```
        case AggregateFlag::kRunning: {
            expr->aggregate_function_.update_func_(data_state, child_output_col);
            break;
```

[↑ Back to docs](expression_evaluator_impl_cpp_docs.md)

### `use`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](expression_evaluator_impl_cpp_docs.md)


## V

### `ValueExpression`

```
        case ExpressionType::kValue:
            return Execute(std::static_pointer_cast<ValueExpression>(expr), state, output_column);
        case E...
```

[↑ Back to docs](expression_evaluator_impl_cpp_docs.md)

### `Version`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](expression_evaluator_impl_cpp_docs.md)

### `value`

```
import :reference_expression;
import :value_expression;
import :in_expression;
```

[↑ Back to docs](expression_evaluator_impl_cpp_docs.md)

### `value_expression`

```
import :reference_expression;
import :value_expression;
import :in_expression;
```

[↑ Back to docs](expression_evaluator_impl_cpp_docs.md)

### `vector`

```
import :data_block;
import :column_vector;
import :expression_state;
```

[↑ Back to docs](expression_evaluator_impl_cpp_docs.md)

### `vector_type`

```
    // in expression evaluates to a constant
    if (left_state->OutputColumnVector()->vector_type() == ColumnVectorType::kConstant) {
        bool in...
```

[↑ Back to docs](expression_evaluator_impl_cpp_docs.md)

### `void`

```

void ExpressionEvaluator::Init(const DataBlock *input_data_block) { input_data_block_ = input_data_block; }

```

[↑ Back to docs](expression_evaluator_impl_cpp_docs.md)


## W

### `WARRANTIES`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](expression_evaluator_impl_cpp_docs.md)

### `WITHOUT`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](expression_evaluator_impl_cpp_docs.md)

### `with`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](expression_evaluator_impl_cpp_docs.md)

### `writing`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](expression_evaluator_impl_cpp_docs.md)

### `www`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](expression_evaluator_impl_cpp_docs.md)


## Y

### `You`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](expression_evaluator_impl_cpp_docs.md)

### `you`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](expression_evaluator_impl_cpp_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
