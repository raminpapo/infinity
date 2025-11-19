# Keywords Index: physical_insert_impl.cpp

**Source:** `src/executor/operator/physical_insert_impl.cpp`
**Total Keywords:** 312

---


## A

### `ANY`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](physical_insert_impl_cpp_docs.md)

### `All`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](physical_insert_impl_cpp_docs.md)

### `Apache`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](physical_insert_impl_cpp_docs.md)

### `Append`

```
        // Same dimensions, copy directly
        target_column->AppendWith(*source_column, 0, row_count);
        return;
```

[↑ Back to docs](physical_insert_impl_cpp_docs.md)

### `AppendValue`

```
            Value target_value = Value::MakeEmbedding(reinterpret_cast<const char *>(target_vector.data()), target_embedding_info);
            target...
```

[↑ Back to docs](physical_insert_impl_cpp_docs.md)

### `AppendWith`

```
        // Same dimensions, copy directly
        target_column->AppendWith(*source_column, 0, row_count);
        return;
```

[↑ Back to docs](physical_insert_impl_cpp_docs.md)

### `Apply`

```
        if (needs_casting) {
            // Apply type casting for each block
            for (size_t block_idx = 0; block_idx < data_block_count; ++b...
```

[↑ Back to docs](physical_insert_impl_cpp_docs.md)

### `Attempt`

```
    if (storage_mode != StorageMode::kWritable) {
        operator_state->status_ = Status::InvalidNodeRole("Attempt to write on non-writable node");
...
```

[↑ Back to docs](physical_insert_impl_cpp_docs.md)

### `agreed`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](physical_insert_impl_cpp_docs.md)

### `all`

```
            } else {
                // Truncate if target dimension is smaller
                std::copy(source_ptr, source_ptr + target_dim, target_...
```

[↑ Back to docs](physical_insert_impl_cpp_docs.md)

### `and`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](physical_insert_impl_cpp_docs.md)

### `apache`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](physical_insert_impl_cpp_docs.md)

### `append`

```
        } else {
            // No casting needed, append directly
            for (size_t block_idx = 0; block_idx < data_block_count; ++block_idx) {
```

[↑ Back to docs](physical_insert_impl_cpp_docs.md)

### `applicable`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](physical_insert_impl_cpp_docs.md)

### `apply`

```

        // Check if we need to apply type casting for INSERT SELECT
        DataBlock *first_block = prev_op_state->data_block_array_[0].get();
```

[↑ Back to docs](physical_insert_impl_cpp_docs.md)

### `auto`

```
            // Create target embedding value
            auto target_embedding_info = EmbeddingInfo::Make(EmbeddingDataType::kElemFloat, target_dim);
...
```

[↑ Back to docs](physical_insert_impl_cpp_docs.md)


## B

### `BASIS`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](physical_insert_impl_cpp_docs.md)

### `BaseExpression`

```
            for (size_t expr_idx = 0; expr_idx < column_count; ++expr_idx) {
                const std::shared_ptr<BaseExpression> &expr = value_list_...
```

[↑ Back to docs](physical_insert_impl_cpp_docs.md)

### `BigInt`

```
                    } else {
                        // Apply standard casting (this will handle BigInt->Integer, etc.)
                        auto c...
```

[↑ Back to docs](physical_insert_impl_cpp_docs.md)

### `base_expression`

```
import :expression_evaluator;
import :base_expression;
import :default_values;
```

[↑ Back to docs](physical_insert_impl_cpp_docs.md)

### `begin`

```
                // Pad with zeros if target dimension is larger
                std::copy(source_ptr, source_ptr + source_dim, target_vector.begin());...
```

[↑ Back to docs](physical_insert_impl_cpp_docs.md)

### `block`

```
import :expression_state;
import :data_block;
import :expression_evaluator;
```

[↑ Back to docs](physical_insert_impl_cpp_docs.md)

### `block_idx`

```
            // Apply type casting for each block
            for (size_t block_idx = 0; block_idx < data_block_count; ++block_idx) {
                D...
```

[↑ Back to docs](physical_insert_impl_cpp_docs.md)

### `blocks`

```

        // Merge all data blocks from child operator
        output_block = DataBlock::Make();
```

[↑ Back to docs](physical_insert_impl_cpp_docs.md)

### `bool`

```

bool PhysicalInsert::Execute(QueryContext *query_context, OperatorState *operator_state) {
    StorageMode storage_mode = InfinityContext::instance()...
```

[↑ Back to docs](physical_insert_impl_cpp_docs.md)

### `bound_cast_func`

```
import :cast_function;
import :bound_cast_func;
import :column_vector;
```

[↑ Back to docs](physical_insert_impl_cpp_docs.md)

### `break`

```
                needs_casting = true;
                break;
            }
```

[↑ Back to docs](physical_insert_impl_cpp_docs.md)


## C

### `CONDITIONS`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](physical_insert_impl_cpp_docs.md)

### `Cast`

```

                // Cast each column if needed
                for (size_t col_idx = 0; col_idx < input_data_block_ptr->column_count() && col_idx < ta...
```

[↑ Back to docs](physical_insert_impl_cpp_docs.md)

### `CastFunction`

```
                            // Different data types, use standard casting
                            auto cast_func = CastFunction::GetBoundFunc(*sou...
```

[↑ Back to docs](physical_insert_impl_cpp_docs.md)

### `CastParameters`

```
                            auto cast_func = CastFunction::GetBoundFunc(*source_column->data_type(), *target_type);
                            CastPa...
```

[↑ Back to docs](physical_insert_impl_cpp_docs.md)

### `Check`

```

    // Check if we have a child operator (INSERT SELECT) or direct values (INSERT VALUES)
    if (operator_state->prev_op_state_ != nullptr) {
```

[↑ Back to docs](physical_insert_impl_cpp_docs.md)

### `ColumnDef`

```
            if (operator_state == nullptr) {
                std::vector<std::shared_ptr<ColumnDef>> column_defs;
                std::shared_ptr<Tabl...
```

[↑ Back to docs](physical_insert_impl_cpp_docs.md)

### `ColumnVector`

```
// Helper function to handle embedding dimension conversion
void HandleEmbeddingDimensionConversion(std::shared_ptr<ColumnVector> source_column,
     ...
```

[↑ Back to docs](physical_insert_impl_cpp_docs.md)

### `Copyright`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](physical_insert_impl_cpp_docs.md)

### `Create`

```

            // Create target embedding value
            auto target_embedding_info = EmbeddingInfo::Make(EmbeddingDataType::kElemFloat, target_dim);
```

[↑ Back to docs](physical_insert_impl_cpp_docs.md)

### `CreateState`

```
                const std::shared_ptr<BaseExpression> &expr = value_list_[row_idx][expr_idx];
                std::shared_ptr<ExpressionState> expr_st...
```

[↑ Back to docs](physical_insert_impl_cpp_docs.md)

### `case`

```
    if (operator_state->prev_op_state_ != nullptr) {
        // INSERT SELECT case: get data from child operator
        OperatorState *prev_op_state ...
```

[↑ Back to docs](physical_insert_impl_cpp_docs.md)

### `cast_func`

```
import :new_txn;
import :cast_function;
import :bound_cast_func;
```

[↑ Back to docs](physical_insert_impl_cpp_docs.md)

### `cast_function`

```
import :new_txn;
import :cast_function;
import :bound_cast_func;
```

[↑ Back to docs](physical_insert_impl_cpp_docs.md)

### `cast_parameters`

```
                            auto cast_func = CastFunction::GetBoundFunc(*source_column->data_type(), *target_type);
                            CastPa...
```

[↑ Back to docs](physical_insert_impl_cpp_docs.md)

### `casting`

```

        // Check if we need to apply type casting for INSERT SELECT
        DataBlock *first_block = prev_op_state->data_block_array_[0].get();
```

[↑ Back to docs](physical_insert_impl_cpp_docs.md)

### `cell`

```
        evaluator.Init(nullptr);
        // Each cell's expression of a column may differ. So we have to evaluate each cell instead of column here.
  ...
```

[↑ Back to docs](physical_insert_impl_cpp_docs.md)

### `char`

```
        Value source_value = source_column->GetValueByIndex(row_idx);
        std::span<char> source_data = source_value.GetEmbedding();

```

[↑ Back to docs](physical_insert_impl_cpp_docs.md)

### `child`

```

    // Check if we have a child operator (INSERT SELECT) or direct values (INSERT VALUES)
    if (operator_state->prev_op_state_ != nullptr) {
```

[↑ Back to docs](physical_insert_impl_cpp_docs.md)

### `col_idx`

```
                // Cast each column if needed
                for (size_t col_idx = 0; col_idx < input_data_block_ptr->column_count() && col_idx < tar...
```

[↑ Back to docs](physical_insert_impl_cpp_docs.md)

### `column`

```
import :bound_cast_func;
import :column_vector;
import :value;
```

[↑ Back to docs](physical_insert_impl_cpp_docs.md)

### `column_count`

```
        std::vector<std::shared_ptr<DataType>> target_types;
        for (size_t i = 0; i < static_cast<size_t>(table_info_->column_count_); ++i) {
  ...
```

[↑ Back to docs](physical_insert_impl_cpp_docs.md)

### `column_count_`

```
        std::vector<std::shared_ptr<DataType>> target_types;
        for (size_t i = 0; i < static_cast<size_t>(table_info_->column_count_); ++i) {
  ...
```

[↑ Back to docs](physical_insert_impl_cpp_docs.md)

### `column_def`

```
import data_type;
import column_def;

```

[↑ Back to docs](physical_insert_impl_cpp_docs.md)

### `column_defs`

```
            if (operator_state == nullptr) {
                std::vector<std::shared_ptr<ColumnDef>> column_defs;
                std::shared_ptr<Tabl...
```

[↑ Back to docs](physical_insert_impl_cpp_docs.md)

### `column_defs_`

```
        for (size_t i = 0; i < static_cast<size_t>(table_info_->column_count_); ++i) {
            target_types.emplace_back(table_info_->column_defs_...
```

[↑ Back to docs](physical_insert_impl_cpp_docs.md)

### `column_vector`

```
import :bound_cast_func;
import :column_vector;
import :value;
```

[↑ Back to docs](physical_insert_impl_cpp_docs.md)

### `column_vectors`

```
        for (size_t i = 0; i < first_block->column_count() && i < target_types.size(); ++i) {
            if (*target_types[i] != *first_block->column...
```

[↑ Back to docs](physical_insert_impl_cpp_docs.md)

### `compliance`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](physical_insert_impl_cpp_docs.md)

### `const`

```
                                        std::shared_ptr<ColumnVector> target_column,
                                        const EmbeddingInfo *sour...
```

[↑ Back to docs](physical_insert_impl_cpp_docs.md)

### `conversion`

```

// Helper function to handle embedding dimension conversion
void HandleEmbeddingDimensionConversion(std::shared_ptr<ColumnVector> source_column,
```

[↑ Back to docs](physical_insert_impl_cpp_docs.md)

### `copy`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](physical_insert_impl_cpp_docs.md)

### `count`

```
                                        const EmbeddingInfo *target_info) {
    size_t row_count = source_column->Size();
    i32 source_dim = source_...
```

[↑ Back to docs](physical_insert_impl_cpp_docs.md)

### `create`

```
    } else {
        // INSERT VALUES case: evaluate expressions to create data block
        size_t row_count = value_list_.size();
```

[↑ Back to docs](physical_insert_impl_cpp_docs.md)


## D

### `DataBlock`

```

    std::shared_ptr<DataBlock> output_block;

```

[↑ Back to docs](physical_insert_impl_cpp_docs.md)

### `DataTable`

```
                    TableDef::Make(std::make_shared<std::string>("default_db"), std::make_shared<std::string>("Tables"), nullptr, column_defs);
      ...
```

[↑ Back to docs](physical_insert_impl_cpp_docs.md)

### `DataType`

```

        if (source_info->Type() == EmbeddingDataType::kElemFloat) {
            const float *source_ptr = reinterpret_cast<const float *>(source_data...
```

[↑ Back to docs](physical_insert_impl_cpp_docs.md)

### `Different`

```
                        } else {
                            // Different data types, use standard casting
                            auto cast_func ...
```

[↑ Back to docs](physical_insert_impl_cpp_docs.md)

### `Dimension`

```
// Helper function to handle embedding dimension conversion
void HandleEmbeddingDimensionConversion(std::shared_ptr<ColumnVector> source_column,
     ...
```

[↑ Back to docs](physical_insert_impl_cpp_docs.md)

### `data`

```
import :table_def;
import :data_table;
import :physical_operator_type;
```

[↑ Back to docs](physical_insert_impl_cpp_docs.md)

### `data_block`

```
import :expression_state;
import :data_block;
import :expression_evaluator;
```

[↑ Back to docs](physical_insert_impl_cpp_docs.md)

### `data_block_array_`

```
        OperatorState *prev_op_state = operator_state->prev_op_state_;
        size_t data_block_count = prev_op_state->data_block_array_.size();

```

[↑ Back to docs](physical_insert_impl_cpp_docs.md)

### `data_block_count`

```
        OperatorState *prev_op_state = operator_state->prev_op_state_;
        size_t data_block_count = prev_op_state->data_block_array_.size();

```

[↑ Back to docs](physical_insert_impl_cpp_docs.md)

### `data_table`

```
import :table_def;
import :data_table;
import :physical_operator_type;
```

[↑ Back to docs](physical_insert_impl_cpp_docs.md)

### `data_type`

```
import logical_type;
import data_type;
import column_def;
```

[↑ Back to docs](physical_insert_impl_cpp_docs.md)

### `default_db`

```
                std::shared_ptr<TableDef> result_table_def_ptr =
                    TableDef::Make(std::make_shared<std::string>("default_db"), std::...
```

[↑ Back to docs](physical_insert_impl_cpp_docs.md)

### `default_values`

```
import :base_expression;
import :default_values;
import :status;
```

[↑ Back to docs](physical_insert_impl_cpp_docs.md)

### `differ`

```
        evaluator.Init(nullptr);
        // Each cell's expression of a column may differ. So we have to evaluate each cell instead of column here.
  ...
```

[↑ Back to docs](physical_insert_impl_cpp_docs.md)

### `dimension`

```

// Helper function to handle embedding dimension conversion
void HandleEmbeddingDimensionConversion(std::shared_ptr<ColumnVector> source_column,
```

[↑ Back to docs](physical_insert_impl_cpp_docs.md)

### `dimensions`

```
    if (source_dim == target_dim) {
        // Same dimensions, copy directly
        target_column->AppendWith(*source_column, 0, row_count);
```

[↑ Back to docs](physical_insert_impl_cpp_docs.md)

### `direct`

```
    if (source_dim == target_dim) {
        // Same dimensions, copy directly
        target_column->AppendWith(*source_column, 0, row_count);
```

[↑ Back to docs](physical_insert_impl_cpp_docs.md)

### `directly`

```
    if (source_dim == target_dim) {
        // Same dimensions, copy directly
        target_column->AppendWith(*source_column, 0, row_count);
```

[↑ Back to docs](physical_insert_impl_cpp_docs.md)

### `distributed`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](physical_insert_impl_cpp_docs.md)

### `double`

```
        } else if (source_info->Type() == EmbeddingDataType::kElemDouble) {
            const double *source_ptr = reinterpret_cast<const double *>(so...
```

[↑ Back to docs](physical_insert_impl_cpp_docs.md)


## E

### `Each`

```
        evaluator.Init(nullptr);
        // Each cell's expression of a column may differ. So we have to evaluate each cell instead of column here.
  ...
```

[↑ Back to docs](physical_insert_impl_cpp_docs.md)

### `EmbeddingDataType`

```

        if (source_info->Type() == EmbeddingDataType::kElemFloat) {
            const float *source_ptr = reinterpret_cast<const float *>(source_data...
```

[↑ Back to docs](physical_insert_impl_cpp_docs.md)

### `EmbeddingInfo`

```
                                        std::shared_ptr<ColumnVector> target_column,
                                        const EmbeddingInfo *sour...
```

[↑ Back to docs](physical_insert_impl_cpp_docs.md)

### `Execute`

```

bool PhysicalInsert::Execute(QueryContext *query_context, OperatorState *operator_state) {
    StorageMode storage_mode = InfinityContext::instance()...
```

[↑ Back to docs](physical_insert_impl_cpp_docs.md)

### `ExpressionEvaluator`

```

        ExpressionEvaluator evaluator;
        evaluator.Init(nullptr);
```

[↑ Back to docs](physical_insert_impl_cpp_docs.md)

### `ExpressionState`

```
                const std::shared_ptr<BaseExpression> &expr = value_list_[row_idx][expr_idx];
                std::shared_ptr<ExpressionState> expr_st...
```

[↑ Back to docs](physical_insert_impl_cpp_docs.md)

### `each`

```
        if (needs_casting) {
            // Apply type casting for each block
            for (size_t block_idx = 0; block_idx < data_block_count; ++b...
```

[↑ Back to docs](physical_insert_impl_cpp_docs.md)

### `either`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](physical_insert_impl_cpp_docs.md)

### `else`

```
                std::fill(target_vector.begin() + source_dim, target_vector.end(), 0.0f);
            } else {
                // Truncate if target d...
```

[↑ Back to docs](physical_insert_impl_cpp_docs.md)

### `embedding`

```

import embedding_info;
import logical_type;
```

[↑ Back to docs](physical_insert_impl_cpp_docs.md)

### `embedding_info`

```

import embedding_info;
import logical_type;
```

[↑ Back to docs](physical_insert_impl_cpp_docs.md)

### `emplace_back`

```
        for (size_t i = 0; i < static_cast<size_t>(table_info_->column_count_); ++i) {
            target_types.emplace_back(table_info_->column_defs_...
```

[↑ Back to docs](physical_insert_impl_cpp_docs.md)

### `end`

```
        // Same dimensions, copy directly
        target_column->AppendWith(*source_column, 0, row_count);
        return;
```

[↑ Back to docs](physical_insert_impl_cpp_docs.md)

### `etc`

```
                    } else {
                        // Apply standard casting (this will handle BigInt->Integer, etc.)
                        auto c...
```

[↑ Back to docs](physical_insert_impl_cpp_docs.md)

### `evaluate`

```
    } else {
        // INSERT VALUES case: evaluate expressions to create data block
        size_t row_count = value_list_.size();
```

[↑ Back to docs](physical_insert_impl_cpp_docs.md)

### `evaluator`

```
import :data_block;
import :expression_evaluator;
import :base_expression;
```

[↑ Back to docs](physical_insert_impl_cpp_docs.md)

### `except`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](physical_insert_impl_cpp_docs.md)

### `expr`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](physical_insert_impl_cpp_docs.md)

### `expr_idx`

```

            for (size_t expr_idx = 0; expr_idx < column_count; ++expr_idx) {
                const std::shared_ptr<BaseExpression> &expr = value_list...
```

[↑ Back to docs](physical_insert_impl_cpp_docs.md)

### `expr_state`

```
                const std::shared_ptr<BaseExpression> &expr = value_list_[row_idx][expr_idx];
                std::shared_ptr<ExpressionState> expr_st...
```

[↑ Back to docs](physical_insert_impl_cpp_docs.md)

### `express`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](physical_insert_impl_cpp_docs.md)

### `expression`

```
import :operator_state;
import :expression_state;
import :data_block;
```

[↑ Back to docs](physical_insert_impl_cpp_docs.md)

### `expression_evaluator`

```
import :data_block;
import :expression_evaluator;
import :base_expression;
```

[↑ Back to docs](physical_insert_impl_cpp_docs.md)

### `expression_state`

```
import :operator_state;
import :expression_state;
import :data_block;
```

[↑ Back to docs](physical_insert_impl_cpp_docs.md)

### `expressions`

```
    } else {
        // INSERT VALUES case: evaluate expressions to create data block
        size_t row_count = value_list_.size();
```

[↑ Back to docs](physical_insert_impl_cpp_docs.md)


## F

### `Finalize`

```
        }
        output_block->Finalize();

```

[↑ Back to docs](physical_insert_impl_cpp_docs.md)

### `false`

```
        DataBlock *first_block = prev_op_state->data_block_array_[0].get();
        bool needs_casting = false;
        for (size_t i = 0; i < first_b...
```

[↑ Back to docs](physical_insert_impl_cpp_docs.md)

### `field_count`

```
        auto field_list = value_list_[0];
        size_t field_count = field_list.size();
        for (size_t i = 0; i < field_count; ++i) {
```

[↑ Back to docs](physical_insert_impl_cpp_docs.md)

### `field_list`

```
        output_types.reserve(column_count);
        auto field_list = value_list_[0];
        size_t field_count = field_list.size();
```

[↑ Back to docs](physical_insert_impl_cpp_docs.md)

### `file`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](physical_insert_impl_cpp_docs.md)

### `fill`

```
                std::copy(source_ptr, source_ptr + source_dim, target_vector.begin());
                std::fill(target_vector.begin() + source_dim, t...
```

[↑ Back to docs](physical_insert_impl_cpp_docs.md)

### `first_block`

```
        // Check if we need to apply type casting for INSERT SELECT
        DataBlock *first_block = prev_op_state->data_block_array_[0].get();
      ...
```

[↑ Back to docs](physical_insert_impl_cpp_docs.md)

### `float`

```
        if (source_info->Type() == EmbeddingDataType::kElemFloat) {
            const float *source_ptr = reinterpret_cast<const float *>(source_data....
```

[↑ Back to docs](physical_insert_impl_cpp_docs.md)

### `fmt`

```
        } else {
            UnrecoverableError(fmt::format("Unsupported embedding data type for dimension conversion"));
        }
```

[↑ Back to docs](physical_insert_impl_cpp_docs.md)

### `for`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](physical_insert_impl_cpp_docs.md)

### `format`

```
        } else {
            UnrecoverableError(fmt::format("Unsupported embedding data type for dimension conversion"));
        }
```

[↑ Back to docs](physical_insert_impl_cpp_docs.md)

### `from`

```
    if (operator_state->prev_op_state_ != nullptr) {
        // INSERT SELECT case: get data from child operator
        OperatorState *prev_op_state ...
```

[↑ Back to docs](physical_insert_impl_cpp_docs.md)

### `function`

```
import :new_txn;
import :cast_function;
import :bound_cast_func;
```

[↑ Back to docs](physical_insert_impl_cpp_docs.md)


## G

### `Generate`

```
    if (operator_state == nullptr) {
        // Generate the result table
        std::vector<std::shared_ptr<ColumnDef>> column_defs;
```

[↑ Back to docs](physical_insert_impl_cpp_docs.md)

### `GetBoundFunc`

```
                            // Different data types, use standard casting
                            auto cast_func = CastFunction::GetBoundFunc(*sou...
```

[↑ Back to docs](physical_insert_impl_cpp_docs.md)

### `GetEmbedding`

```
        Value source_value = source_column->GetValueByIndex(row_idx);
        std::span<char> source_data = source_value.GetEmbedding();

```

[↑ Back to docs](physical_insert_impl_cpp_docs.md)

### `GetNewTxn`

```

    NewTxn *new_txn = query_context->GetNewTxn();
    Status status = new_txn->Append(*table_info_, output_block);
```

[↑ Back to docs](physical_insert_impl_cpp_docs.md)

### `GetStorageMode`

```
bool PhysicalInsert::Execute(QueryContext *query_context, OperatorState *operator_state) {
    StorageMode storage_mode = InfinityContext::instance()....
```

[↑ Back to docs](physical_insert_impl_cpp_docs.md)

### `GetValueByIndex`

```
    for (size_t row_idx = 0; row_idx < row_count; ++row_idx) {
        Value source_value = source_column->GetValueByIndex(row_idx);
        std::span...
```

[↑ Back to docs](physical_insert_impl_cpp_docs.md)

### `get`

```
void HandleEmbeddingDimensionConversion(std::shared_ptr<ColumnVector> source_column,
                                        std::shared_ptr<ColumnVec...
```

[↑ Back to docs](physical_insert_impl_cpp_docs.md)

### `governing`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](physical_insert_impl_cpp_docs.md)


## H

### `Handle`

```
// Helper function to handle embedding dimension conversion
void HandleEmbeddingDimensionConversion(std::shared_ptr<ColumnVector> source_column,
     ...
```

[↑ Back to docs](physical_insert_impl_cpp_docs.md)

### `HandleEmbeddingDimensionConversion`

```
// Helper function to handle embedding dimension conversion
void HandleEmbeddingDimensionConversion(std::shared_ptr<ColumnVector> source_column,
     ...
```

[↑ Back to docs](physical_insert_impl_cpp_docs.md)

### `Helper`

```

// Helper function to handle embedding dimension conversion
void HandleEmbeddingDimensionConversion(std::shared_ptr<ColumnVector> source_column,
```

[↑ Back to docs](physical_insert_impl_cpp_docs.md)

### `handle`

```

// Helper function to handle embedding dimension conversion
void HandleEmbeddingDimensionConversion(std::shared_ptr<ColumnVector> source_column,
```

[↑ Back to docs](physical_insert_impl_cpp_docs.md)

### `handling`

```
                    } else if (source_column->data_type()->type() == LogicalType::kEmbedding && target_type->type() == LogicalType::kEmbedding) {
    ...
```

[↑ Back to docs](physical_insert_impl_cpp_docs.md)

### `have`

```

    // Check if we have a child operator (INSERT SELECT) or direct values (INSERT VALUES)
    if (operator_state->prev_op_state_ != nullptr) {
```

[↑ Back to docs](physical_insert_impl_cpp_docs.md)

### `here`

```
        evaluator.Init(nullptr);
        // Each cell's expression of a column may differ. So we have to evaluate each cell instead of column here.
  ...
```

[↑ Back to docs](physical_insert_impl_cpp_docs.md)

### `https`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](physical_insert_impl_cpp_docs.md)


## I

### `INSERT`

```

    // Check if we have a child operator (INSERT SELECT) or direct values (INSERT VALUES)
    if (operator_state->prev_op_state_ != nullptr) {
```

[↑ Back to docs](physical_insert_impl_cpp_docs.md)

### `INSERTED`

```
            // No data to insert
            std::unique_ptr<std::string> result_msg = std::make_unique<std::string>("INSERTED 0 Rows");
            i...
```

[↑ Back to docs](physical_insert_impl_cpp_docs.md)

### `Inc`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](physical_insert_impl_cpp_docs.md)

### `InfiniFlow`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](physical_insert_impl_cpp_docs.md)

### `InfinityContext`

```
bool PhysicalInsert::Execute(QueryContext *query_context, OperatorState *operator_state) {
    StorageMode storage_mode = InfinityContext::instance()....
```

[↑ Back to docs](physical_insert_impl_cpp_docs.md)

### `Init`

```

void PhysicalInsert::Init(QueryContext *query_context) {}

```

[↑ Back to docs](physical_insert_impl_cpp_docs.md)

### `Insert`

```

void PhysicalInsert::Init(QueryContext *query_context) {}

```

[↑ Back to docs](physical_insert_impl_cpp_docs.md)

### `InsertOperatorState`

```
            } else {
                InsertOperatorState *insert_operator_state = static_cast<InsertOperatorState *>(operator_state);
                ...
```

[↑ Back to docs](physical_insert_impl_cpp_docs.md)

### `Integer`

```
                    } else {
                        // Apply standard casting (this will handle BigInt->Integer, etc.)
                        auto c...
```

[↑ Back to docs](physical_insert_impl_cpp_docs.md)

### `InvalidNodeRole`

```
    if (storage_mode != StorageMode::kWritable) {
        operator_state->status_ = Status::InvalidNodeRole("Attempt to write on non-writable node");
...
```

[↑ Back to docs](physical_insert_impl_cpp_docs.md)

### `i32`

```
    size_t row_count = source_column->Size();
    i32 source_dim = source_info->Dimension();
    i32 target_dim = target_info->Dimension();
```

[↑ Back to docs](physical_insert_impl_cpp_docs.md)

### `impl`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](physical_insert_impl_cpp_docs.md)

### `implied`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](physical_insert_impl_cpp_docs.md)

### `import`

```

import :physical_insert;
import :query_context;
```

[↑ Back to docs](physical_insert_impl_cpp_docs.md)

### `infinity`

```

module infinity_core:physical_insert.impl;

```

[↑ Back to docs](physical_insert_impl_cpp_docs.md)

### `infinity_context`

```
import :wal_manager;
import :infinity_context;
import :new_txn;
```

[↑ Back to docs](physical_insert_impl_cpp_docs.md)

### `infinity_core`

```

module infinity_core:physical_insert.impl;

```

[↑ Back to docs](physical_insert_impl_cpp_docs.md)

### `infinity_exception`

```
import :status;
import :infinity_exception;
import :logger;
```

[↑ Back to docs](physical_insert_impl_cpp_docs.md)

### `input_data_block_ptr`

```
            for (size_t block_idx = 0; block_idx < data_block_count; ++block_idx) {
                DataBlock *input_data_block_ptr = prev_op_state->d...
```

[↑ Back to docs](physical_insert_impl_cpp_docs.md)

### `insert`

```

module infinity_core:physical_insert.impl;

```

[↑ Back to docs](physical_insert_impl_cpp_docs.md)

### `insert_operator_state`

```
            } else {
                InsertOperatorState *insert_operator_state = static_cast<InsertOperatorState *>(operator_state);
                ...
```

[↑ Back to docs](physical_insert_impl_cpp_docs.md)

### `instance`

```
bool PhysicalInsert::Execute(QueryContext *query_context, OperatorState *operator_state) {
    StorageMode storage_mode = InfinityContext::instance()....
```

[↑ Back to docs](physical_insert_impl_cpp_docs.md)

### `instead`

```
        evaluator.Init(nullptr);
        // Each cell's expression of a column may differ. So we have to evaluate each cell instead of column here.
  ...
```

[↑ Back to docs](physical_insert_impl_cpp_docs.md)

### `isn`

```
            UnrecoverableError(
                fmt::format("Insert values count{} isn't matched with table column count{}.", column_count, table_coll...
```

[↑ Back to docs](physical_insert_impl_cpp_docs.md)


## K

### `KIND`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](physical_insert_impl_cpp_docs.md)


## L

### `LICENSE`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](physical_insert_impl_cpp_docs.md)

### `License`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](physical_insert_impl_cpp_docs.md)

### `Licensed`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](physical_insert_impl_cpp_docs.md)

### `LogicalType`

```
                        target_column->AppendWith(*source_column, 0, source_column->Size());
                    } else if (source_column->data_type()...
```

[↑ Back to docs](physical_insert_impl_cpp_docs.md)

### `language`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](physical_insert_impl_cpp_docs.md)

### `larger`

```
            if (source_dim <= target_dim) {
                // Pad with zeros if target dimension is larger
                std::copy(source_ptr, sour...
```

[↑ Back to docs](physical_insert_impl_cpp_docs.md)

### `law`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](physical_insert_impl_cpp_docs.md)

### `licenses`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](physical_insert_impl_cpp_docs.md)

### `limitations`

```
// See the License for the specific language governing permissions and
// limitations under the License.

```

[↑ Back to docs](physical_insert_impl_cpp_docs.md)

### `logger`

```
import :infinity_exception;
import :logger;
import :meta_info;
```

[↑ Back to docs](physical_insert_impl_cpp_docs.md)

### `logical_type`

```
import embedding_info;
import logical_type;
import data_type;
```

[↑ Back to docs](physical_insert_impl_cpp_docs.md)


## M

### `Make`

```
            // Create target embedding value
            auto target_embedding_info = EmbeddingInfo::Make(EmbeddingDataType::kElemFloat, target_dim);
...
```

[↑ Back to docs](physical_insert_impl_cpp_docs.md)

### `MakeEmbedding`

```
            auto target_embedding_info = EmbeddingInfo::Make(EmbeddingDataType::kElemFloat, target_dim);
            Value target_value = Value::MakeE...
```

[↑ Back to docs](physical_insert_impl_cpp_docs.md)

### `Merge`

```

        // Merge all data blocks from child operator
        output_block = DataBlock::Make();
```

[↑ Back to docs](physical_insert_impl_cpp_docs.md)

### `make_shared`

```
                std::shared_ptr<TableDef> result_table_def_ptr =
                    TableDef::Make(std::make_shared<std::string>("default_db"), std::...
```

[↑ Back to docs](physical_insert_impl_cpp_docs.md)

### `make_unique`

```
            // No data to insert
            std::unique_ptr<std::string> result_msg = std::make_unique<std::string>("INSERTED 0 Rows");
            i...
```

[↑ Back to docs](physical_insert_impl_cpp_docs.md)

### `matched`

```
            UnrecoverableError(
                fmt::format("Insert values count{} isn't matched with table column count{}.", column_count, table_coll...
```

[↑ Back to docs](physical_insert_impl_cpp_docs.md)

### `may`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](physical_insert_impl_cpp_docs.md)

### `meta_info`

```
import :logger;
import :meta_info;
import :txn_state;
```

[↑ Back to docs](physical_insert_impl_cpp_docs.md)

### `mode`

```
bool PhysicalInsert::Execute(QueryContext *query_context, OperatorState *operator_state) {
    StorageMode storage_mode = InfinityContext::instance()....
```

[↑ Back to docs](physical_insert_impl_cpp_docs.md)

### `module`

```

module infinity_core:physical_insert.impl;

```

[↑ Back to docs](physical_insert_impl_cpp_docs.md)

### `move`

```
                output_ = std::make_shared<DataTable>(result_table_def_ptr, TableType::kDataTable);
                output_->SetResultMsg(std::move(re...
```

[↑ Back to docs](physical_insert_impl_cpp_docs.md)


## N

### `NewTxn`

```

    NewTxn *new_txn = query_context->GetNewTxn();
    Status status = new_txn->Append(*table_info_, output_block);
```

[↑ Back to docs](physical_insert_impl_cpp_docs.md)

### `namespace`

```

namespace infinity {

```

[↑ Back to docs](physical_insert_impl_cpp_docs.md)

### `need`

```

        // Check if we need to apply type casting for INSERT SELECT
        DataBlock *first_block = prev_op_state->data_block_array_[0].get();
```

[↑ Back to docs](physical_insert_impl_cpp_docs.md)

### `needed`

```

                // Cast each column if needed
                for (size_t col_idx = 0; col_idx < input_data_block_ptr->column_count() && col_idx < ta...
```

[↑ Back to docs](physical_insert_impl_cpp_docs.md)

### `needs_casting`

```
        DataBlock *first_block = prev_op_state->data_block_array_[0].get();
        bool needs_casting = false;
        for (size_t i = 0; i < first_b...
```

[↑ Back to docs](physical_insert_impl_cpp_docs.md)

### `new_txn`

```
import :infinity_context;
import :new_txn;
import :cast_function;
```

[↑ Back to docs](physical_insert_impl_cpp_docs.md)

### `node`

```
    if (storage_mode != StorageMode::kWritable) {
        operator_state->status_ = Status::InvalidNodeRole("Attempt to write on non-writable node");
...
```

[↑ Back to docs](physical_insert_impl_cpp_docs.md)

### `non`

```
    if (storage_mode != StorageMode::kWritable) {
        operator_state->status_ = Status::InvalidNodeRole("Attempt to write on non-writable node");
...
```

[↑ Back to docs](physical_insert_impl_cpp_docs.md)

### `not`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](physical_insert_impl_cpp_docs.md)

### `nullptr`

```
    // Check if we have a child operator (INSERT SELECT) or direct values (INSERT VALUES)
    if (operator_state->prev_op_state_ != nullptr) {
       ...
```

[↑ Back to docs](physical_insert_impl_cpp_docs.md)


## O

### `OperatorState`

```

bool PhysicalInsert::Execute(QueryContext *query_context, OperatorState *operator_state) {
    StorageMode storage_mode = InfinityContext::instance()...
```

[↑ Back to docs](physical_insert_impl_cpp_docs.md)

### `obtain`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](physical_insert_impl_cpp_docs.md)

### `operator`

```
import :data_table;
import :physical_operator_type;
import :operator_state;
```

[↑ Back to docs](physical_insert_impl_cpp_docs.md)

### `operator_state`

```
import :physical_operator_type;
import :operator_state;
import :expression_state;
```

[↑ Back to docs](physical_insert_impl_cpp_docs.md)

### `org`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](physical_insert_impl_cpp_docs.md)

### `output`

```

    std::shared_ptr<DataBlock> output_block;

```

[↑ Back to docs](physical_insert_impl_cpp_docs.md)

### `output_`

```

    std::shared_ptr<DataBlock> output_block;

```

[↑ Back to docs](physical_insert_impl_cpp_docs.md)

### `output_block`

```

    std::shared_ptr<DataBlock> output_block;

```

[↑ Back to docs](physical_insert_impl_cpp_docs.md)

### `output_block_tmp`

```
        output_block->Init(output_types);
        std::shared_ptr<DataBlock> output_block_tmp = DataBlock::Make();
        output_block_tmp->Init(outp...
```

[↑ Back to docs](physical_insert_impl_cpp_docs.md)

### `output_types`

```
        // Prepare the output block
        std::vector<std::shared_ptr<DataType>> output_types;
        output_types.reserve(column_count);
```

[↑ Back to docs](physical_insert_impl_cpp_docs.md)


## P

### `Pad`

```
            if (source_dim <= target_dim) {
                // Pad with zeros if target dimension is larger
                std::copy(source_ptr, sour...
```

[↑ Back to docs](physical_insert_impl_cpp_docs.md)

### `PhysicalInsert`

```

void PhysicalInsert::Init(QueryContext *query_context) {}

```

[↑ Back to docs](physical_insert_impl_cpp_docs.md)

### `Prepare`

```

        // Prepare the output block
        std::vector<std::shared_ptr<DataType>> output_types;
```

[↑ Back to docs](physical_insert_impl_cpp_docs.md)

### `permissions`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](physical_insert_impl_cpp_docs.md)

### `physical_insert`

```

module infinity_core:physical_insert.impl;

```

[↑ Back to docs](physical_insert_impl_cpp_docs.md)

### `physical_operator_type`

```
import :data_table;
import :physical_operator_type;
import :operator_state;
```

[↑ Back to docs](physical_insert_impl_cpp_docs.md)

### `prev_op_state`

```
    // Check if we have a child operator (INSERT SELECT) or direct values (INSERT VALUES)
    if (operator_state->prev_op_state_ != nullptr) {
       ...
```

[↑ Back to docs](physical_insert_impl_cpp_docs.md)

### `prev_op_state_`

```
    // Check if we have a child operator (INSERT SELECT) or direct values (INSERT VALUES)
    if (operator_state->prev_op_state_ != nullptr) {
       ...
```

[↑ Back to docs](physical_insert_impl_cpp_docs.md)


## Q

### `QueryContext`

```

void PhysicalInsert::Init(QueryContext *query_context) {}

```

[↑ Back to docs](physical_insert_impl_cpp_docs.md)

### `query_context`

```
import :physical_insert;
import :query_context;
import :table_def;
```

[↑ Back to docs](physical_insert_impl_cpp_docs.md)


## R

### `Reset`

```
        for (size_t row_idx = 0; row_idx < row_count; ++row_idx) {
            // Reset the temporary block for each row
            output_block_tmp-...
```

[↑ Back to docs](physical_insert_impl_cpp_docs.md)

### `Rows`

```
            // No data to insert
            std::unique_ptr<std::string> result_msg = std::make_unique<std::string>("INSERTED 0 Rows");
            i...
```

[↑ Back to docs](physical_insert_impl_cpp_docs.md)

### `reinterpret_cast`

```
        if (source_info->Type() == EmbeddingDataType::kElemFloat) {
            const float *source_ptr = reinterpret_cast<const float *>(source_data....
```

[↑ Back to docs](physical_insert_impl_cpp_docs.md)

### `required`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](physical_insert_impl_cpp_docs.md)

### `reserve`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](physical_insert_impl_cpp_docs.md)

### `reserved`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](physical_insert_impl_cpp_docs.md)

### `result`

```
            // No data to insert
            std::unique_ptr<std::string> result_msg = std::make_unique<std::string>("INSERTED 0 Rows");
            i...
```

[↑ Back to docs](physical_insert_impl_cpp_docs.md)

### `result_msg`

```
            // No data to insert
            std::unique_ptr<std::string> result_msg = std::make_unique<std::string>("INSERTED 0 Rows");
            i...
```

[↑ Back to docs](physical_insert_impl_cpp_docs.md)

### `result_msg_`

```
                InsertOperatorState *insert_operator_state = static_cast<InsertOperatorState *>(operator_state);
                insert_operator_state...
```

[↑ Back to docs](physical_insert_impl_cpp_docs.md)

### `result_table_def_ptr`

```
                std::vector<std::shared_ptr<ColumnDef>> column_defs;
                std::shared_ptr<TableDef> result_table_def_ptr =
                ...
```

[↑ Back to docs](physical_insert_impl_cpp_docs.md)

### `return`

```
        target_column->AppendWith(*source_column, 0, row_count);
        return;
    }
```

[↑ Back to docs](physical_insert_impl_cpp_docs.md)

### `rights`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](physical_insert_impl_cpp_docs.md)

### `row`

```
                                        const EmbeddingInfo *target_info) {
    size_t row_count = source_column->Size();
    i32 source_dim = source_...
```

[↑ Back to docs](physical_insert_impl_cpp_docs.md)

### `row_count`

```
                                        const EmbeddingInfo *target_info) {
    size_t row_count = source_column->Size();
    i32 source_dim = source_...
```

[↑ Back to docs](physical_insert_impl_cpp_docs.md)

### `row_idx`

```
    // Handle dimension conversion
    for (size_t row_idx = 0; row_idx < row_count; ++row_idx) {
        Value source_value = source_column->GetValue...
```

[↑ Back to docs](physical_insert_impl_cpp_docs.md)


## S

### `SELECT`

```

    // Check if we have a child operator (INSERT SELECT) or direct values (INSERT VALUES)
    if (operator_state->prev_op_state_ != nullptr) {
```

[↑ Back to docs](physical_insert_impl_cpp_docs.md)

### `Same`

```
    if (source_dim == target_dim) {
        // Same dimensions, copy directly
        target_column->AppendWith(*source_column, 0, row_count);
```

[↑ Back to docs](physical_insert_impl_cpp_docs.md)

### `See`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](physical_insert_impl_cpp_docs.md)

### `SetComplete`

```
        operator_state->status_ = Status::InvalidNodeRole("Attempt to write on non-writable node");
        operator_state->SetComplete();
        ret...
```

[↑ Back to docs](physical_insert_impl_cpp_docs.md)

### `SetResultMsg`

```
                output_ = std::make_shared<DataTable>(result_table_def_ptr, TableType::kDataTable);
                output_->SetResultMsg(std::move(re...
```

[↑ Back to docs](physical_insert_impl_cpp_docs.md)

### `Size`

```
                                        const EmbeddingInfo *target_info) {
    size_t row_count = source_column->Size();
    i32 source_dim = source_...
```

[↑ Back to docs](physical_insert_impl_cpp_docs.md)

### `Special`

```
                    } else if (source_column->data_type()->type() == LogicalType::kEmbedding && target_type->type() == LogicalType::kEmbedding) {
    ...
```

[↑ Back to docs](physical_insert_impl_cpp_docs.md)

### `Status`

```
    if (storage_mode != StorageMode::kWritable) {
        operator_state->status_ = Status::InvalidNodeRole("Attempt to write on non-writable node");
...
```

[↑ Back to docs](physical_insert_impl_cpp_docs.md)

### `StorageMode`

```
bool PhysicalInsert::Execute(QueryContext *query_context, OperatorState *operator_state) {
    StorageMode storage_mode = InfinityContext::instance()....
```

[↑ Back to docs](physical_insert_impl_cpp_docs.md)

### `shared_ptr`

```
// Helper function to handle embedding dimension conversion
void HandleEmbeddingDimensionConversion(std::shared_ptr<ColumnVector> source_column,
     ...
```

[↑ Back to docs](physical_insert_impl_cpp_docs.md)

### `size`

```
                                        const EmbeddingInfo *target_info) {
    size_t row_count = source_column->Size();
    i32 source_dim = source_...
```

[↑ Back to docs](physical_insert_impl_cpp_docs.md)

### `size_t`

```
                                        const EmbeddingInfo *target_info) {
    size_t row_count = source_column->Size();
    i32 source_dim = source_...
```

[↑ Back to docs](physical_insert_impl_cpp_docs.md)

### `smaller`

```
            } else {
                // Truncate if target dimension is smaller
                std::copy(source_ptr, source_ptr + target_dim, target_...
```

[↑ Back to docs](physical_insert_impl_cpp_docs.md)

### `software`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](physical_insert_impl_cpp_docs.md)

### `source_column`

```
// Helper function to handle embedding dimension conversion
void HandleEmbeddingDimensionConversion(std::shared_ptr<ColumnVector> source_column,
     ...
```

[↑ Back to docs](physical_insert_impl_cpp_docs.md)

### `source_data`

```
        Value source_value = source_column->GetValueByIndex(row_idx);
        std::span<char> source_data = source_value.GetEmbedding();

```

[↑ Back to docs](physical_insert_impl_cpp_docs.md)

### `source_dim`

```
    size_t row_count = source_column->Size();
    i32 source_dim = source_info->Dimension();
    i32 target_dim = target_info->Dimension();
```

[↑ Back to docs](physical_insert_impl_cpp_docs.md)

### `source_info`

```
                                        std::shared_ptr<ColumnVector> target_column,
                                        const EmbeddingInfo *sour...
```

[↑ Back to docs](physical_insert_impl_cpp_docs.md)

### `source_ptr`

```
        if (source_info->Type() == EmbeddingDataType::kElemFloat) {
            const float *source_ptr = reinterpret_cast<const float *>(source_data....
```

[↑ Back to docs](physical_insert_impl_cpp_docs.md)

### `source_value`

```
    for (size_t row_idx = 0; row_idx < row_count; ++row_idx) {
        Value source_value = source_column->GetValueByIndex(row_idx);
        std::span...
```

[↑ Back to docs](physical_insert_impl_cpp_docs.md)

### `span`

```
        Value source_value = source_column->GetValueByIndex(row_idx);
        std::span<char> source_data = source_value.GetEmbedding();

```

[↑ Back to docs](physical_insert_impl_cpp_docs.md)

### `specific`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](physical_insert_impl_cpp_docs.md)

### `standard`

```
                        } else {
                            // Different data types, use standard casting
                            auto cast_func ...
```

[↑ Back to docs](physical_insert_impl_cpp_docs.md)

### `static_cast`

```
            } else {
                InsertOperatorState *insert_operator_state = static_cast<InsertOperatorState *>(operator_state);
                ...
```

[↑ Back to docs](physical_insert_impl_cpp_docs.md)

### `status`

```
import :default_values;
import :status;
import :infinity_exception;
```

[↑ Back to docs](physical_insert_impl_cpp_docs.md)

### `status_`

```
    if (storage_mode != StorageMode::kWritable) {
        operator_state->status_ = Status::InvalidNodeRole("Attempt to write on non-writable node");
...
```

[↑ Back to docs](physical_insert_impl_cpp_docs.md)

### `std`

```

import std;
import third_party;
```

[↑ Back to docs](physical_insert_impl_cpp_docs.md)

### `storage`

```
bool PhysicalInsert::Execute(QueryContext *query_context, OperatorState *operator_state) {
    StorageMode storage_mode = InfinityContext::instance()....
```

[↑ Back to docs](physical_insert_impl_cpp_docs.md)

### `storage_mode`

```
bool PhysicalInsert::Execute(QueryContext *query_context, OperatorState *operator_state) {
    StorageMode storage_mode = InfinityContext::instance()....
```

[↑ Back to docs](physical_insert_impl_cpp_docs.md)

### `string`

```
            // No data to insert
            std::unique_ptr<std::string> result_msg = std::make_unique<std::string>("INSERTED 0 Rows");
            i...
```

[↑ Back to docs](physical_insert_impl_cpp_docs.md)


## T

### `TableDef`

```
                std::vector<std::shared_ptr<ColumnDef>> column_defs;
                std::shared_ptr<TableDef> result_table_def_ptr =
                ...
```

[↑ Back to docs](physical_insert_impl_cpp_docs.md)

### `TableType`

```
                    TableDef::Make(std::make_shared<std::string>("default_db"), std::make_shared<std::string>("Tables"), nullptr, column_defs);
      ...
```

[↑ Back to docs](physical_insert_impl_cpp_docs.md)

### `Tables`

```
                std::shared_ptr<TableDef> result_table_def_ptr =
                    TableDef::Make(std::make_shared<std::string>("default_db"), std::...
```

[↑ Back to docs](physical_insert_impl_cpp_docs.md)

### `Truncate`

```
            } else {
                // Truncate if target dimension is smaller
                std::copy(source_ptr, source_ptr + target_dim, target_...
```

[↑ Back to docs](physical_insert_impl_cpp_docs.md)

### `Type`

```

        if (source_info->Type() == EmbeddingDataType::kElemFloat) {
            const float *source_ptr = reinterpret_cast<const float *>(source_data...
```

[↑ Back to docs](physical_insert_impl_cpp_docs.md)

### `table`

```
import :query_context;
import :table_def;
import :data_table;
```

[↑ Back to docs](physical_insert_impl_cpp_docs.md)

### `table_collection_column_count`

```
        size_t column_count = value_list_[0].size();
        size_t table_collection_column_count = table_info_->column_count_;
        if (column_cou...
```

[↑ Back to docs](physical_insert_impl_cpp_docs.md)

### `table_def`

```
import :query_context;
import :table_def;
import :data_table;
```

[↑ Back to docs](physical_insert_impl_cpp_docs.md)

### `table_info_`

```
        std::vector<std::shared_ptr<DataType>> target_types;
        for (size_t i = 0; i < static_cast<size_t>(table_info_->column_count_); ++i) {
  ...
```

[↑ Back to docs](physical_insert_impl_cpp_docs.md)

### `target`

```
void HandleEmbeddingDimensionConversion(std::shared_ptr<ColumnVector> source_column,
                                        std::shared_ptr<ColumnVec...
```

[↑ Back to docs](physical_insert_impl_cpp_docs.md)

### `target_column`

```
void HandleEmbeddingDimensionConversion(std::shared_ptr<ColumnVector> source_column,
                                        std::shared_ptr<ColumnVec...
```

[↑ Back to docs](physical_insert_impl_cpp_docs.md)

### `target_dim`

```
    i32 source_dim = source_info->Dimension();
    i32 target_dim = target_info->Dimension();

```

[↑ Back to docs](physical_insert_impl_cpp_docs.md)

### `target_embedding_info`

```
            // Create target embedding value
            auto target_embedding_info = EmbeddingInfo::Make(EmbeddingDataType::kElemFloat, target_dim);
...
```

[↑ Back to docs](physical_insert_impl_cpp_docs.md)

### `target_info`

```
                                        const EmbeddingInfo *source_info,
                                        const EmbeddingInfo *target_info) {
...
```

[↑ Back to docs](physical_insert_impl_cpp_docs.md)

### `target_type`

```
        // Use target table column types for the output block
        std::vector<std::shared_ptr<DataType>> target_types;
        for (size_t i = 0; ...
```

[↑ Back to docs](physical_insert_impl_cpp_docs.md)

### `target_types`

```
        // Use target table column types for the output block
        std::vector<std::shared_ptr<DataType>> target_types;
        for (size_t i = 0; ...
```

[↑ Back to docs](physical_insert_impl_cpp_docs.md)

### `target_value`

```
            auto target_embedding_info = EmbeddingInfo::Make(EmbeddingDataType::kElemFloat, target_dim);
            Value target_value = Value::MakeE...
```

[↑ Back to docs](physical_insert_impl_cpp_docs.md)

### `target_vector`

```
            const float *source_ptr = reinterpret_cast<const float *>(source_data.data());
            std::vector<float> target_vector(target_dim);

```

[↑ Back to docs](physical_insert_impl_cpp_docs.md)

### `temporary`

```
        for (size_t row_idx = 0; row_idx < row_count; ++row_idx) {
            // Reset the temporary block for each row
            output_block_tmp-...
```

[↑ Back to docs](physical_insert_impl_cpp_docs.md)

### `the`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](physical_insert_impl_cpp_docs.md)

### `third_party`

```
import std;
import third_party;

```

[↑ Back to docs](physical_insert_impl_cpp_docs.md)

### `this`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](physical_insert_impl_cpp_docs.md)

### `to`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](physical_insert_impl_cpp_docs.md)

### `true`

```
        operator_state->SetComplete();
        return true;
    }
```

[↑ Back to docs](physical_insert_impl_cpp_docs.md)

### `txn_state`

```
import :meta_info;
import :txn_state;
import :wal_manager;
```

[↑ Back to docs](physical_insert_impl_cpp_docs.md)

### `type`

```
import :data_table;
import :physical_operator_type;
import :operator_state;
```

[↑ Back to docs](physical_insert_impl_cpp_docs.md)

### `type_info`

```
                        // Special handling for embedding dimension conversion
                        auto source_info = static_cast<const EmbeddingI...
```

[↑ Back to docs](physical_insert_impl_cpp_docs.md)

### `types`

```
        output_block = DataBlock::Make();
        // Use target table column types for the output block
        std::vector<std::shared_ptr<DataType>>...
```

[↑ Back to docs](physical_insert_impl_cpp_docs.md)


## U

### `Uninitialized`

```
    if (storage_mode == StorageMode::kUnInitialized) {
        UnrecoverableError("Uninitialized storage mode");
    }
```

[↑ Back to docs](physical_insert_impl_cpp_docs.md)

### `Unless`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](physical_insert_impl_cpp_docs.md)

### `UnrecoverableError`

```
        } else {
            UnrecoverableError(fmt::format("Unsupported embedding data type for dimension conversion"));
        }
```

[↑ Back to docs](physical_insert_impl_cpp_docs.md)

### `Unsupported`

```
        } else {
            UnrecoverableError(fmt::format("Unsupported embedding data type for dimension conversion"));
        }
```

[↑ Back to docs](physical_insert_impl_cpp_docs.md)

### `Use`

```
        output_block = DataBlock::Make();
        // Use target table column types for the output block
        std::vector<std::shared_ptr<DataType>>...
```

[↑ Back to docs](physical_insert_impl_cpp_docs.md)

### `under`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](physical_insert_impl_cpp_docs.md)

### `unique_ptr`

```
            // No data to insert
            std::unique_ptr<std::string> result_msg = std::make_unique<std::string>("INSERTED 0 Rows");
            i...
```

[↑ Back to docs](physical_insert_impl_cpp_docs.md)

### `use`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](physical_insert_impl_cpp_docs.md)


## V

### `VALUES`

```

    // Check if we have a child operator (INSERT SELECT) or direct values (INSERT VALUES)
    if (operator_state->prev_op_state_ != nullptr) {
```

[↑ Back to docs](physical_insert_impl_cpp_docs.md)

### `Value`

```
    for (size_t row_idx = 0; row_idx < row_count; ++row_idx) {
        Value source_value = source_column->GetValueByIndex(row_idx);
        std::span...
```

[↑ Back to docs](physical_insert_impl_cpp_docs.md)

### `Version`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](physical_insert_impl_cpp_docs.md)

### `value`

```
import :base_expression;
import :default_values;
import :status;
```

[↑ Back to docs](physical_insert_impl_cpp_docs.md)

### `value_list_`

```
        // INSERT VALUES case: evaluate expressions to create data block
        size_t row_count = value_list_.size();
        if (row_count == 0) {
```

[↑ Back to docs](physical_insert_impl_cpp_docs.md)

### `values`

```
import :base_expression;
import :default_values;
import :status;
```

[↑ Back to docs](physical_insert_impl_cpp_docs.md)

### `vector`

```
import :bound_cast_func;
import :column_vector;
import :value;
```

[↑ Back to docs](physical_insert_impl_cpp_docs.md)

### `void`

```
// Helper function to handle embedding dimension conversion
void HandleEmbeddingDimensionConversion(std::shared_ptr<ColumnVector> source_column,
     ...
```

[↑ Back to docs](physical_insert_impl_cpp_docs.md)


## W

### `WARRANTIES`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](physical_insert_impl_cpp_docs.md)

### `WITHOUT`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](physical_insert_impl_cpp_docs.md)

### `wal_manager`

```
import :txn_state;
import :wal_manager;
import :infinity_context;
```

[↑ Back to docs](physical_insert_impl_cpp_docs.md)

### `will`

```
                    } else {
                        // Apply standard casting (this will handle BigInt->Integer, etc.)
                        auto c...
```

[↑ Back to docs](physical_insert_impl_cpp_docs.md)

### `with`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](physical_insert_impl_cpp_docs.md)

### `writable`

```
    if (storage_mode != StorageMode::kWritable) {
        operator_state->status_ = Status::InvalidNodeRole("Attempt to write on non-writable node");
...
```

[↑ Back to docs](physical_insert_impl_cpp_docs.md)

### `write`

```
    if (storage_mode != StorageMode::kWritable) {
        operator_state->status_ = Status::InvalidNodeRole("Attempt to write on non-writable node");
...
```

[↑ Back to docs](physical_insert_impl_cpp_docs.md)

### `writing`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](physical_insert_impl_cpp_docs.md)

### `www`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](physical_insert_impl_cpp_docs.md)


## Y

### `You`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](physical_insert_impl_cpp_docs.md)

### `you`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](physical_insert_impl_cpp_docs.md)


## Z

### `zeros`

```
            if (source_dim <= target_dim) {
                // Pad with zeros if target dimension is larger
                std::copy(source_ptr, sour...
```

[↑ Back to docs](physical_insert_impl_cpp_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
