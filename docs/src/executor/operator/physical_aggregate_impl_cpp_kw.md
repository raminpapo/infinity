# Keywords Index: physical_aggregate_impl.cpp

**Source:** `src/executor/operator/physical_aggregate_impl.cpp`
**Total Keywords:** 321

---


## A

### `ANY`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](physical_aggregate_impl_cpp_docs.md)

### `Abc`

```
    if (aggregates_count > 0) {
        LOG_INFO("Abc PhysicalAggregate::Execute aggregates_count > 0");
        // Input table after group by, each b...
```

[↑ Back to docs](physical_aggregate_impl_cpp_docs.md)

### `Aggregate`

```

void PhysicalAggregate::Init(QueryContext *query_context) {}

```

[↑ Back to docs](physical_aggregate_impl_cpp_docs.md)

### `AggregateExpression`

```
            // expression state
            expr_states.emplace_back(ExpressionState::CreateState(std::static_pointer_cast<AggregateExpression>(expr),...
```

[↑ Back to docs](physical_aggregate_impl_cpp_docs.md)

### `AggregateFlag`

```
                                                                  agg_states[idx].get(),
                                                             ...
```

[↑ Back to docs](physical_aggregate_impl_cpp_docs.md)

### `AggregateOperatorState`

```
    OperatorState *prev_op_state = operator_state->prev_op_state_;
    auto *aggregate_operator_state = static_cast<AggregateOperatorState *>(operator...
```

[↑ Back to docs](physical_aggregate_impl_cpp_docs.md)

### `All`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](physical_aggregate_impl_cpp_docs.md)

### `Apache`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](physical_aggregate_impl_cpp_docs.md)

### `Append`

```
        const std::shared_ptr<DataBlock> &block_ptr = groupby_table->GetDataBlockById(block_id);
        hash_table.Append(block_ptr->column_vectors, ...
```

[↑ Back to docs](physical_aggregate_impl_cpp_docs.md)

### `AppendWith`

```

                    output_datablock->column_vectors[column_id]->AppendWith(*input_datablocks[input_block_id]->column_vectors[column_id],
           ...
```

[↑ Back to docs](physical_aggregate_impl_cpp_docs.md)

### `according`

```

    // 3. forlop each aggregates function on each group by bucket, to calculate the result according to the row list
    std::shared_ptr<DataTable> o...
```

[↑ Back to docs](physical_aggregate_impl_cpp_docs.md)

### `after`

```
        LOG_INFO("Abc PhysicalAggregate::Execute aggregates_count > 0");
        // Input table after group by, each block belong to one group. This i...
```

[↑ Back to docs](physical_aggregate_impl_cpp_docs.md)

### `agg_states`

```
        output_types.reserve(aggregates_count);
        auto &agg_states = aggregate_operator_state->states_;

```

[↑ Back to docs](physical_aggregate_impl_cpp_docs.md)

### `aggregate`

```

module infinity_core:physical_aggregate.impl;

```

[↑ Back to docs](physical_aggregate_impl_cpp_docs.md)

### `aggregate_columns`

```
        // Prepare the output table columns
        std::vector<std::shared_ptr<ColumnDef>> aggregate_columns;
        aggregate_columns.reserve(aggre...
```

[↑ Back to docs](physical_aggregate_impl_cpp_docs.md)

### `aggregate_expression`

```
import :expression_evaluator;
import :aggregate_expression;
import :status;
```

[↑ Back to docs](physical_aggregate_impl_cpp_docs.md)

### `aggregate_operator_state`

```
    OperatorState *prev_op_state = operator_state->prev_op_state_;
    auto *aggregate_operator_state = static_cast<AggregateOperatorState *>(operator...
```

[↑ Back to docs](physical_aggregate_impl_cpp_docs.md)

### `aggregate_tabledef`

```
        // output aggregate table definition
        std::shared_ptr<TableDef> aggregate_tabledef = TableDef::Make(std::make_shared<std::string>("defa...
```

[↑ Back to docs](physical_aggregate_impl_cpp_docs.md)

### `aggregates`

```

    // 3. forlop each aggregates function on each group by bucket, to calculate the result according to the row list
    std::shared_ptr<DataTable> o...
```

[↑ Back to docs](physical_aggregate_impl_cpp_docs.md)

### `aggregates_`

```
    // generate output aggregate table
    size_t aggregates_count = aggregates_.size();
    if (aggregates_count > 0) {
```

[↑ Back to docs](physical_aggregate_impl_cpp_docs.md)

### `aggregates_count`

```
    // generate output aggregate table
    size_t aggregates_count = aggregates_.size();
    if (aggregates_count > 0) {
```

[↑ Back to docs](physical_aggregate_impl_cpp_docs.md)

### `agreed`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](physical_aggregate_impl_cpp_docs.md)

### `and`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](physical_aggregate_impl_cpp_docs.md)

### `apache`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](physical_aggregate_impl_cpp_docs.md)

### `append`

```

    // 2. Generate data blocks and append it into output table according to the group by hash table.
    // const std::vector<std::shared_ptr<DataBlo...
```

[↑ Back to docs](physical_aggregate_impl_cpp_docs.md)

### `applicable`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](physical_aggregate_impl_cpp_docs.md)

### `are`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](physical_aggregate_impl_cpp_docs.md)

### `assign`

```
                    // column vector in blocks column might be changed to the column vector from column reference.
                    // This check a...
```

[↑ Back to docs](physical_aggregate_impl_cpp_docs.md)

### `assignment`

```
                    // column vector in blocks column might be changed to the column vector from column reference.
                    // This check a...
```

[↑ Back to docs](physical_aggregate_impl_cpp_docs.md)

### `auto`

```
    OperatorState *prev_op_state = operator_state->prev_op_state_;
    auto *aggregate_operator_state = static_cast<AggregateOperatorState *>(operator...
```

[↑ Back to docs](physical_aggregate_impl_cpp_docs.md)

### `average`

```
        if (task_completed) {
            // Finalize the output block (e.g. calculate the average value
            output_data_block->Finalize();
```

[↑ Back to docs](physical_aggregate_impl_cpp_docs.md)


## B

### `BASIS`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](physical_aggregate_impl_cpp_docs.md)

### `back`

```
            std::make_shared<ColumnDef>(idx, std::make_shared<DataType>(expr->Type()), expr->Name(), std::set<ConstraintType>());
        groupby_colu...
```

[↑ Back to docs](physical_aggregate_impl_cpp_docs.md)

### `begin`

```
        // Only get the first row(block id and row offset of the block) of the bucket
        size_t input_block_id = item.second.begin()->first;
    ...
```

[↑ Back to docs](physical_aggregate_impl_cpp_docs.md)

### `belong`

```
        LOG_INFO("Abc PhysicalAggregate::Execute aggregates_count > 0");
        // Input table after group by, each block belong to one group. This i...
```

[↑ Back to docs](physical_aggregate_impl_cpp_docs.md)

### `block`

```
import :operator_state;
import :data_block;
import :utility;
```

[↑ Back to docs](physical_aggregate_impl_cpp_docs.md)

### `block_count`

```

    size_t input_block_count = prev_op_state->data_block_array_.size();
    for (size_t block_idx = 0; block_idx < input_block_count; ++block_idx) {
```

[↑ Back to docs](physical_aggregate_impl_cpp_docs.md)

### `block_id`

```
    size_t input_block_count = prev_op_state->data_block_array_.size();
    for (size_t block_idx = 0; block_idx < input_block_count; ++block_idx) {
 ...
```

[↑ Back to docs](physical_aggregate_impl_cpp_docs.md)

### `block_idx`

```
    size_t input_block_count = prev_op_state->data_block_array_.size();
    for (size_t block_idx = 0; block_idx < input_block_count; ++block_idx) {
 ...
```

[↑ Back to docs](physical_aggregate_impl_cpp_docs.md)

### `block_ptr`

```
    for (size_t block_id = 0; block_id < block_count; ++block_id) {
        const std::shared_ptr<DataBlock> &block_ptr = groupby_table->GetDataBlockB...
```

[↑ Back to docs](physical_aggregate_impl_cpp_docs.md)

### `blocks`

```

        groupby_table->data_blocks_.emplace_back(DataBlock::MakeUniquePtr());
        DataBlock *output_data_block = groupby_table->data_blocks_.back...
```

[↑ Back to docs](physical_aggregate_impl_cpp_docs.md)

### `blocks_column`

```
            for (size_t expr_idx = 0; expr_idx < aggregates_count; ++expr_idx) {
                std::shared_ptr<ColumnVector> blocks_column = output_...
```

[↑ Back to docs](physical_aggregate_impl_cpp_docs.md)

### `bool`

```

bool PhysicalAggregate::Execute(QueryContext *query_context, OperatorState *operator_state) {
    OperatorState *prev_op_state = operator_state->prev...
```

[↑ Back to docs](physical_aggregate_impl_cpp_docs.md)

### `break`

```
            UnrecoverableError(fmt::format("Expected block size: {}, but only copied data size: {}", datablock_size * column_count, output_data_num));...
```

[↑ Back to docs](physical_aggregate_impl_cpp_docs.md)

### `bucket`

```

    // 3. forlop each aggregates function on each group by bucket, to calculate the result according to the row list
    std::shared_ptr<DataTable> o...
```

[↑ Back to docs](physical_aggregate_impl_cpp_docs.md)

### `but`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](physical_aggregate_impl_cpp_docs.md)


## C

### `CONDITIONS`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](physical_aggregate_impl_cpp_docs.md)

### `Clear`

```
    } else {
        hash_table.Clear();
    }
```

[↑ Back to docs](physical_aggregate_impl_cpp_docs.md)

### `ColumnCount`

```

    size_t column_count = input_table->ColumnCount();
    std::vector<std::shared_ptr<DataType>> types;
```

[↑ Back to docs](physical_aggregate_impl_cpp_docs.md)

### `ColumnDef`

```
    // 1. Execute group-by expressions to generate unique key.
    std::vector<std::shared_ptr<ColumnDef>> groupby_columns;
    groupby_columns.reserv...
```

[↑ Back to docs](physical_aggregate_impl_cpp_docs.md)

### `ColumnVector`

```
            for (size_t expr_idx = 0; expr_idx < aggregates_count; ++expr_idx) {
                std::shared_ptr<ColumnVector> blocks_column = output_...
```

[↑ Back to docs](physical_aggregate_impl_cpp_docs.md)

### `Complete`

```
    size_t group_count = groups_.size();
    bool task_completed = prev_op_state->Complete();

```

[↑ Back to docs](physical_aggregate_impl_cpp_docs.md)

### `ConstraintType`

```
        std::shared_ptr<ColumnDef> col_def =
            std::make_shared<ColumnDef>(idx, std::make_shared<DataType>(expr->Type()), expr->Name(), std:...
```

[↑ Back to docs](physical_aggregate_impl_cpp_docs.md)

### `Copyright`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](physical_aggregate_impl_cpp_docs.md)

### `CreateState`

```
        // expression state
        expr_states.emplace_back(ExpressionState::CreateState(expr));
    }
```

[↑ Back to docs](physical_aggregate_impl_cpp_docs.md)

### `calculate`

```

    // 3. forlop each aggregates function on each group by bucket, to calculate the result according to the row list
    std::shared_ptr<DataTable> o...
```

[↑ Back to docs](physical_aggregate_impl_cpp_docs.md)

### `changed`

```
                if (blocks_column.get() != output_data_block->column_vectors[expr_idx].get()) {
                    // column vector in blocks column ...
```

[↑ Back to docs](physical_aggregate_impl_cpp_docs.md)

### `char`

```
                                               std::vector<std::unique_ptr<DataBlock>> &output_blocks,
                                               ...
```

[↑ Back to docs](physical_aggregate_impl_cpp_docs.md)

### `check`

```
                    // column vector in blocks column might be changed to the column vector from column reference.
                    // This check a...
```

[↑ Back to docs](physical_aggregate_impl_cpp_docs.md)

### `clear`

```
                                             task_completed);
        prev_op_state->data_block_array_.clear();
        if (prev_op_state->Complete())...
```

[↑ Back to docs](physical_aggregate_impl_cpp_docs.md)

### `col_def`

```
    for (i64 idx = 0; auto &expr : groups_) {
        std::shared_ptr<ColumnDef> col_def =
            std::make_shared<ColumnDef>(idx, std::make_shar...
```

[↑ Back to docs](physical_aggregate_impl_cpp_docs.md)

### `column`

```
import :logger;
import :column_vector;
import :infinity_exception;
```

[↑ Back to docs](physical_aggregate_impl_cpp_docs.md)

### `column_count`

```
    std::vector<std::shared_ptr<DataType>> types = input_datablocks.front()->types();
    size_t column_count = input_datablocks.front()->column_count...
```

[↑ Back to docs](physical_aggregate_impl_cpp_docs.md)

### `column_def`

```
import internal_types;
import column_def;
import data_type;
```

[↑ Back to docs](physical_aggregate_impl_cpp_docs.md)

### `column_id`

```
            // Forloop each column
            for (size_t column_id = 0; column_id < column_count; ++column_id) {
                // Loop each row of...
```

[↑ Back to docs](physical_aggregate_impl_cpp_docs.md)

### `column_vector`

```
import :logger;
import :column_vector;
import :infinity_exception;
```

[↑ Back to docs](physical_aggregate_impl_cpp_docs.md)

### `column_vectors`

```
        for (size_t expr_idx = 0; expr_idx < group_count; ++expr_idx) {
            groupby_executor.Execute(groups_[expr_idx], expr_states[expr_idx],...
```

[↑ Back to docs](physical_aggregate_impl_cpp_docs.md)

### `columns`

```
    // 1. Execute group-by expressions to generate unique key.
    std::vector<std::shared_ptr<ColumnDef>> groupby_columns;
    groupby_columns.reserv...
```

[↑ Back to docs](physical_aggregate_impl_cpp_docs.md)

### `compliance`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](physical_aggregate_impl_cpp_docs.md)

### `const`

```
    expr_states.reserve(group_count);
    for (const auto &expr : groups_) {
        // expression state
```

[↑ Back to docs](physical_aggregate_impl_cpp_docs.md)

### `copied`

```
        if (output_data_num != datablock_size * column_count) {
            UnrecoverableError(fmt::format("Expected block size: {}, but only copied d...
```

[↑ Back to docs](physical_aggregate_impl_cpp_docs.md)

### `copy`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](physical_aggregate_impl_cpp_docs.md)

### `count`

```

    size_t group_count = groups_.size();
    bool task_completed = prev_op_state->Complete();
```

[↑ Back to docs](physical_aggregate_impl_cpp_docs.md)


## D

### `DataBlock`

```
    for (size_t block_idx = 0; block_idx < input_block_count; ++block_idx) {
        DataBlock *input_data_block = prev_op_state->data_block_array_[bl...
```

[↑ Back to docs](physical_aggregate_impl_cpp_docs.md)

### `DataBlockCount`

```

    size_t block_count = groupby_table->DataBlockCount();
    for (size_t block_id = 0; block_id < block_count; ++block_id) {
```

[↑ Back to docs](physical_aggregate_impl_cpp_docs.md)

### `DataTable`

```
                                                                groupby_columns);
    std::shared_ptr<DataTable> groupby_table = DataTable::Make(group...
```

[↑ Back to docs](physical_aggregate_impl_cpp_docs.md)

### `DataType`

```

    std::vector<std::shared_ptr<DataType>> groupby_types;
    groupby_types.reserve(group_count);
```

[↑ Back to docs](physical_aggregate_impl_cpp_docs.md)

### `DataTypeMismatch`

```
        if (*input_type != *output_type) {
            Status status = Status::DataTypeMismatch(input_type->ToString(), output_type->ToString());
    ...
```

[↑ Back to docs](physical_aggregate_impl_cpp_docs.md)

### `data`

```
import :table_def;
import :data_table;
import :operator_state;
```

[↑ Back to docs](physical_aggregate_impl_cpp_docs.md)

### `data_block`

```
import :operator_state;
import :data_block;
import :utility;
```

[↑ Back to docs](physical_aggregate_impl_cpp_docs.md)

### `data_block_array_`

```
        // e.g. SELECT count(a) FROM table;
        auto result = SimpleAggregateExecute(prev_op_state->data_block_array_,
                           ...
```

[↑ Back to docs](physical_aggregate_impl_cpp_docs.md)

### `data_blocks_`

```

        groupby_table->data_blocks_.emplace_back(DataBlock::MakeUniquePtr());
        DataBlock *output_data_block = groupby_table->data_blocks_.back...
```

[↑ Back to docs](physical_aggregate_impl_cpp_docs.md)

### `data_table`

```
import :table_def;
import :data_table;
import :operator_state;
```

[↑ Back to docs](physical_aggregate_impl_cpp_docs.md)

### `data_type`

```
import column_def;
import data_type;

```

[↑ Back to docs](physical_aggregate_impl_cpp_docs.md)

### `datablock_capacity`

```
        }
        size_t datablock_capacity = Utility::NextPowerOfTwo(datablock_size);
        output_datablock->Init(types, datablock_capacity);
```

[↑ Back to docs](physical_aggregate_impl_cpp_docs.md)

### `datablock_size`

```
        std::unique_ptr<DataBlock> output_datablock = DataBlock::MakeUniquePtr();
        size_t datablock_size = 0;
        for (const auto &vec_pair...
```

[↑ Back to docs](physical_aggregate_impl_cpp_docs.md)

### `default_db`

```

    std::shared_ptr<TableDef> groupby_tabledef = TableDef::Make(std::make_shared<std::string>("default_db"),
                                        ...
```

[↑ Back to docs](physical_aggregate_impl_cpp_docs.md)

### `default_values`

```
import :infinity_exception;
import :default_values;
import :expression_state;
```

[↑ Back to docs](physical_aggregate_impl_cpp_docs.md)

### `definition`

```

            // column definition
            std::shared_ptr<ColumnDef> col_def = std::make_shared<ColumnDef>(idx, data_type, expr->Name(), std::set<...
```

[↑ Back to docs](physical_aggregate_impl_cpp_docs.md)

### `distributed`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](physical_aggregate_impl_cpp_docs.md)


## E

### `Each`

```

        // 2.1 Each hash bucket will be insert in to one data block
        std::unique_ptr<DataBlock> output_datablock = DataBlock::MakeUniquePtr();
```

[↑ Back to docs](physical_aggregate_impl_cpp_docs.md)

### `Execute`

```

bool PhysicalAggregate::Execute(QueryContext *query_context, OperatorState *operator_state) {
    OperatorState *prev_op_state = operator_state->prev...
```

[↑ Back to docs](physical_aggregate_impl_cpp_docs.md)

### `Expected`

```
        if (output_data_num != datablock_size * column_count) {
            UnrecoverableError(fmt::format("Expected block size: {}, but only copied d...
```

[↑ Back to docs](physical_aggregate_impl_cpp_docs.md)

### `ExpressionEvaluator`

```

        ExpressionEvaluator groupby_executor;
        groupby_executor.Init(input_data_block);
```

[↑ Back to docs](physical_aggregate_impl_cpp_docs.md)

### `ExpressionState`

```
    // Prepare the expression states
    std::vector<std::shared_ptr<ExpressionState>> expr_states;
    expr_states.reserve(group_count);
```

[↑ Back to docs](physical_aggregate_impl_cpp_docs.md)

### `each`

```

    // 3. forlop each aggregates function on each group by bucket, to calculate the result according to the row list
    std::shared_ptr<DataTable> o...
```

[↑ Back to docs](physical_aggregate_impl_cpp_docs.md)

### `either`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](physical_aggregate_impl_cpp_docs.md)

### `else`

```
        hash_table.Init(groupby_types);
    } else {
        hash_table.Clear();
```

[↑ Back to docs](physical_aggregate_impl_cpp_docs.md)

### `emplace_back`

```
            std::make_shared<ColumnDef>(idx, std::make_shared<DataType>(expr->Type()), expr->Name(), std::set<ConstraintType>());
        groupby_colu...
```

[↑ Back to docs](physical_aggregate_impl_cpp_docs.md)

### `empty`

```

    AggregateFlag flag = output_blocks.empty() ? (!task_completed ? AggregateFlag::kUninitialized : AggregateFlag::kRunAndFinish)
                   ...
```

[↑ Back to docs](physical_aggregate_impl_cpp_docs.md)

### `evaluator`

```
import :expression_state;
import :expression_evaluator;
import :aggregate_expression;
```

[↑ Back to docs](physical_aggregate_impl_cpp_docs.md)

### `every`

```
        size_t expression_count = aggregates_count;
        // calculate every columns value
        for (size_t expr_idx = 0; expr_idx < expression_c...
```

[↑ Back to docs](physical_aggregate_impl_cpp_docs.md)

### `except`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](physical_aggregate_impl_cpp_docs.md)

### `execute`

```
        LOG_INFO("Abc PhysicalAggregate::Execute aggregates_count > 0");
        // Input table after group by, each block belong to one group. This i...
```

[↑ Back to docs](physical_aggregate_impl_cpp_docs.md)

### `expr`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](physical_aggregate_impl_cpp_docs.md)

### `expr_idx`

```

        for (size_t expr_idx = 0; expr_idx < group_count; ++expr_idx) {
            groupby_executor.Execute(groups_[expr_idx], expr_states[expr_idx]...
```

[↑ Back to docs](physical_aggregate_impl_cpp_docs.md)

### `expr_states`

```
    // Prepare the expression states
    std::vector<std::shared_ptr<ExpressionState>> expr_states;
    expr_states.reserve(group_count);
```

[↑ Back to docs](physical_aggregate_impl_cpp_docs.md)

### `express`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](physical_aggregate_impl_cpp_docs.md)

### `expression`

```
import :default_values;
import :expression_state;
import :expression_evaluator;
```

[↑ Back to docs](physical_aggregate_impl_cpp_docs.md)

### `expression_count`

```

        size_t expression_count = aggregates_count;
        // calculate every columns value
```

[↑ Back to docs](physical_aggregate_impl_cpp_docs.md)

### `expression_evaluator`

```
import :expression_state;
import :expression_evaluator;
import :aggregate_expression;
```

[↑ Back to docs](physical_aggregate_impl_cpp_docs.md)

### `expression_state`

```
import :default_values;
import :expression_state;
import :expression_evaluator;
```

[↑ Back to docs](physical_aggregate_impl_cpp_docs.md)

### `expressions`

```

    // 1. Execute group-by expressions to generate unique key.
    std::vector<std::shared_ptr<ColumnDef>> groupby_columns;
```

[↑ Back to docs](physical_aggregate_impl_cpp_docs.md)


## F

### `FROM`

```
        // Aggregate without group by expression
        // e.g. SELECT count(a) FROM table;
        auto result = SimpleAggregateExecute(prev_op_stat...
```

[↑ Back to docs](physical_aggregate_impl_cpp_docs.md)

### `Finalize`

```
        }
        output_data_block->Finalize();
    }
```

[↑ Back to docs](physical_aggregate_impl_cpp_docs.md)

### `Forloop`

```

            // Forloop each column
            for (size_t column_id = 0; column_id < column_count; ++column_id) {
```

[↑ Back to docs](physical_aggregate_impl_cpp_docs.md)

### `file`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](physical_aggregate_impl_cpp_docs.md)

### `first`

```
        for (const auto &vec_pair : item.second) {
            size_t input_block_id = vec_pair.first;

```

[↑ Back to docs](physical_aggregate_impl_cpp_docs.md)

### `flag`

```

    AggregateFlag flag = output_blocks.empty() ? (!task_completed ? AggregateFlag::kUninitialized : AggregateFlag::kRunAndFinish)
                   ...
```

[↑ Back to docs](physical_aggregate_impl_cpp_docs.md)

### `fmt`

```
        if (output_data_num != datablock_size * column_count) {
            UnrecoverableError(fmt::format("Expected block size: {}, but only copied d...
```

[↑ Back to docs](physical_aggregate_impl_cpp_docs.md)

### `for`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](physical_aggregate_impl_cpp_docs.md)

### `forlop`

```

    // 3. forlop each aggregates function on each group by bucket, to calculate the result according to the row list
    std::shared_ptr<DataTable> o...
```

[↑ Back to docs](physical_aggregate_impl_cpp_docs.md)

### `format`

```
        if (output_data_num != datablock_size * column_count) {
            UnrecoverableError(fmt::format("Expected block size: {}, but only copied d...
```

[↑ Back to docs](physical_aggregate_impl_cpp_docs.md)

### `from`

```
                if (blocks_column.get() != output_data_block->column_vectors[expr_idx].get()) {
                    // column vector in blocks column ...
```

[↑ Back to docs](physical_aggregate_impl_cpp_docs.md)

### `front`

```
    // 1. Get output table column types.
    std::vector<std::shared_ptr<DataType>> types = input_datablocks.front()->types();
    size_t column_count...
```

[↑ Back to docs](physical_aggregate_impl_cpp_docs.md)

### `function`

```

    // 3. forlop each aggregates function on each group by bucket, to calculate the result according to the row list
    std::shared_ptr<DataTable> o...
```

[↑ Back to docs](physical_aggregate_impl_cpp_docs.md)


## G

### `Generate`

```
    std::shared_ptr<DataTable> output_groupby_table = DataTable::Make(groupby_tabledef, TableType::kIntermediate);
    GenerateGroupByResult(groupby_t...
```

[↑ Back to docs](physical_aggregate_impl_cpp_docs.md)

### `GenerateGroupByResult`

```
    std::shared_ptr<DataTable> output_groupby_table = DataTable::Make(groupby_tabledef, TableType::kIntermediate);
    GenerateGroupByResult(groupby_t...
```

[↑ Back to docs](physical_aggregate_impl_cpp_docs.md)

### `Get`

```
    for (size_t block_id = 0; block_id < block_count; ++block_id) {
        const std::shared_ptr<DataBlock> &block_ptr = groupby_table->GetDataBlockB...
```

[↑ Back to docs](physical_aggregate_impl_cpp_docs.md)

### `GetColumnTypeById`

```
    for (size_t column_id = 0; column_id < column_count; ++column_id) {
        std::shared_ptr<DataType> input_type = input_table->GetColumnTypeById(...
```

[↑ Back to docs](physical_aggregate_impl_cpp_docs.md)

### `GetDataBlockById`

```
    for (size_t block_id = 0; block_id < block_count; ++block_id) {
        const std::shared_ptr<DataBlock> &block_ptr = groupby_table->GetDataBlockB...
```

[↑ Back to docs](physical_aggregate_impl_cpp_docs.md)

### `GetHashRanges`

```

std::vector<HashRange> PhysicalAggregate::GetHashRanges(i64 parallel_count) const {
    std::vector<HashRange> result;
```

[↑ Back to docs](physical_aggregate_impl_cpp_docs.md)

### `GetOutputNames`

```

std::shared_ptr<std::vector<std::string>> PhysicalAggregate::GetOutputNames() const {
    std::shared_ptr<std::vector<std::string>> result = std::mak...
```

[↑ Back to docs](physical_aggregate_impl_cpp_docs.md)

### `GetOutputTypes`

```
            auto out_put_block = output_blocks.back().get();
            out_put_block->Init(*GetOutputTypes());
        }
```

[↑ Back to docs](physical_aggregate_impl_cpp_docs.md)

### `GroupByInputTable`

```
        std::vector<std::unique_ptr<DataBlock>> grouped_input_datablocks;
        GroupByInputTable(prev_op_state->data_block_array_, grouped_input_da...
```

[↑ Back to docs](physical_aggregate_impl_cpp_docs.md)

### `generate`

```

    // 1. Execute group-by expressions to generate unique key.
    std::vector<std::shared_ptr<ColumnDef>> groupby_columns;
```

[↑ Back to docs](physical_aggregate_impl_cpp_docs.md)

### `get`

```
    for (size_t block_idx = 0; block_idx < input_block_count; ++block_idx) {
        DataBlock *input_data_block = prev_op_state->data_block_array_[bl...
```

[↑ Back to docs](physical_aggregate_impl_cpp_docs.md)

### `governing`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](physical_aggregate_impl_cpp_docs.md)

### `group`

```

    size_t group_count = groups_.size();
    bool task_completed = prev_op_state->Complete();
```

[↑ Back to docs](physical_aggregate_impl_cpp_docs.md)

### `group_count`

```

    size_t group_count = groups_.size();
    bool task_completed = prev_op_state->Complete();
```

[↑ Back to docs](physical_aggregate_impl_cpp_docs.md)

### `groupby`

```
    // 1. Execute group-by expressions to generate unique key.
    std::vector<std::shared_ptr<ColumnDef>> groupby_columns;
    groupby_columns.reserv...
```

[↑ Back to docs](physical_aggregate_impl_cpp_docs.md)

### `groupby_columns`

```
    // 1. Execute group-by expressions to generate unique key.
    std::vector<std::shared_ptr<ColumnDef>> groupby_columns;
    groupby_columns.reserv...
```

[↑ Back to docs](physical_aggregate_impl_cpp_docs.md)

### `groupby_executor`

```

        ExpressionEvaluator groupby_executor;
        groupby_executor.Init(input_data_block);
```

[↑ Back to docs](physical_aggregate_impl_cpp_docs.md)

### `groupby_table`

```

    std::shared_ptr<TableDef> groupby_tabledef = TableDef::Make(std::make_shared<std::string>("default_db"),
                                        ...
```

[↑ Back to docs](physical_aggregate_impl_cpp_docs.md)

### `groupby_tabledef`

```

    std::shared_ptr<TableDef> groupby_tabledef = TableDef::Make(std::make_shared<std::string>("default_db"),
                                        ...
```

[↑ Back to docs](physical_aggregate_impl_cpp_docs.md)

### `groupby_types`

```

    std::vector<std::shared_ptr<DataType>> groupby_types;
    groupby_types.reserve(group_count);
```

[↑ Back to docs](physical_aggregate_impl_cpp_docs.md)

### `grouped_input_datablocks`

```
        // Input table after group by, each block belong to one group. This is the prerequisites to execute aggregate function.
        std::vector<st...
```

[↑ Back to docs](physical_aggregate_impl_cpp_docs.md)

### `groups_`

```

    size_t group_count = groups_.size();
    bool task_completed = prev_op_state->Complete();
```

[↑ Back to docs](physical_aggregate_impl_cpp_docs.md)

### `groups_count`

```
    std::shared_ptr<std::vector<std::string>> result = std::make_shared<std::vector<std::string>>();
    size_t groups_count = groups_.size();
    siz...
```

[↑ Back to docs](physical_aggregate_impl_cpp_docs.md)


## H

### `HashRange`

```

std::vector<HashRange> PhysicalAggregate::GetHashRanges(i64 parallel_count) const {
    std::vector<HashRange> result;
```

[↑ Back to docs](physical_aggregate_impl_cpp_docs.md)

### `HashTable`

```
    // 2. Use the unique key to get the row list of the same key.
    HashTable &hash_table = aggregate_operator_state->hash_table_;
    if (!hash_tab...
```

[↑ Back to docs](physical_aggregate_impl_cpp_docs.md)

### `has`

```
    // 2. Use the unique key to get the row list of the same key.
    HashTable &hash_table = aggregate_operator_state->hash_table_;
    if (!hash_tab...
```

[↑ Back to docs](physical_aggregate_impl_cpp_docs.md)

### `hash`

```
    // 2. Use the unique key to get the row list of the same key.
    HashTable &hash_table = aggregate_operator_state->hash_table_;
    if (!hash_tab...
```

[↑ Back to docs](physical_aggregate_impl_cpp_docs.md)

### `hash_table`

```
    // 2. Use the unique key to get the row list of the same key.
    HashTable &hash_table = aggregate_operator_state->hash_table_;
    if (!hash_tab...
```

[↑ Back to docs](physical_aggregate_impl_cpp_docs.md)

### `hash_table_`

```
    // 2. Use the unique key to get the row list of the same key.
    HashTable &hash_table = aggregate_operator_state->hash_table_;
    if (!hash_tab...
```

[↑ Back to docs](physical_aggregate_impl_cpp_docs.md)

### `https`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](physical_aggregate_impl_cpp_docs.md)


## I

### `Inc`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](physical_aggregate_impl_cpp_docs.md)

### `InfiniFlow`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](physical_aggregate_impl_cpp_docs.md)

### `Init`

```

void PhysicalAggregate::Init(QueryContext *query_context) {}

```

[↑ Back to docs](physical_aggregate_impl_cpp_docs.md)

### `Initialized`

```
    HashTable &hash_table = aggregate_operator_state->hash_table_;
    if (!hash_table.Initialized()) {
        hash_table.Init(groupby_types);
```

[↑ Back to docs](physical_aggregate_impl_cpp_docs.md)

### `Input`

```
        LOG_INFO("Abc PhysicalAggregate::Execute aggregates_count > 0");
        // Input table after group by, each block belong to one group. This i...
```

[↑ Back to docs](physical_aggregate_impl_cpp_docs.md)

### `i64`

```

    for (i64 idx = 0; auto &expr : groups_) {
        std::shared_ptr<ColumnDef> col_def =
```

[↑ Back to docs](physical_aggregate_impl_cpp_docs.md)

### `idx`

```

    for (i64 idx = 0; auto &expr : groups_) {
        std::shared_ptr<ColumnDef> col_def =
```

[↑ Back to docs](physical_aggregate_impl_cpp_docs.md)

### `impl`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](physical_aggregate_impl_cpp_docs.md)

### `implied`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](physical_aggregate_impl_cpp_docs.md)

### `import`

```

import :physical_aggregate;
import :query_context;
```

[↑ Back to docs](physical_aggregate_impl_cpp_docs.md)

### `infinity`

```

module infinity_core:physical_aggregate.impl;

```

[↑ Back to docs](physical_aggregate_impl_cpp_docs.md)

### `infinity_core`

```

module infinity_core:physical_aggregate.impl;

```

[↑ Back to docs](physical_aggregate_impl_cpp_docs.md)

### `infinity_exception`

```
import :column_vector;
import :infinity_exception;
import :default_values;
```

[↑ Back to docs](physical_aggregate_impl_cpp_docs.md)

### `input`

```

    size_t input_block_count = prev_op_state->data_block_array_.size();
    for (size_t block_idx = 0; block_idx < input_block_count; ++block_idx) {
```

[↑ Back to docs](physical_aggregate_impl_cpp_docs.md)

### `input_block`

```

    size_t input_block_count = prev_op_state->data_block_array_.size();
    for (size_t block_idx = 0; block_idx < input_block_count; ++block_idx) {
```

[↑ Back to docs](physical_aggregate_impl_cpp_docs.md)

### `input_block_count`

```

    size_t input_block_count = prev_op_state->data_block_array_.size();
    for (size_t block_idx = 0; block_idx < input_block_count; ++block_idx) {
```

[↑ Back to docs](physical_aggregate_impl_cpp_docs.md)

### `input_block_id`

```
        for (const auto &vec_pair : item.second) {
            size_t input_block_id = vec_pair.first;

```

[↑ Back to docs](physical_aggregate_impl_cpp_docs.md)

### `input_blocks`

```

bool PhysicalAggregate::SimpleAggregateExecute(const std::vector<std::unique_ptr<DataBlock>> &input_blocks,
                                         ...
```

[↑ Back to docs](physical_aggregate_impl_cpp_docs.md)

### `input_data_block`

```
    for (size_t block_idx = 0; block_idx < input_block_count; ++block_idx) {
        DataBlock *input_data_block = prev_op_state->data_block_array_[bl...
```

[↑ Back to docs](physical_aggregate_impl_cpp_docs.md)

### `input_data_block_count`

```
        // Loop blocks
        size_t input_data_block_count = grouped_input_datablocks.size();
        for (size_t block_idx = 0; block_idx < input_d...
```

[↑ Back to docs](physical_aggregate_impl_cpp_docs.md)

### `input_datablocks`

```
        // Input table after group by, each block belong to one group. This is the prerequisites to execute aggregate function.
        std::vector<st...
```

[↑ Back to docs](physical_aggregate_impl_cpp_docs.md)

### `input_offset`

```
                // Loop each row of same block
                for (const auto input_offset : vec_pair.second) {

```

[↑ Back to docs](physical_aggregate_impl_cpp_docs.md)

### `input_table`

```
    // 2. Generate data blocks and append it into output table according to the group by hash table.
    // const std::vector<std::shared_ptr<DataBloc...
```

[↑ Back to docs](physical_aggregate_impl_cpp_docs.md)

### `input_type`

```
    for (size_t column_id = 0; column_id < column_count; ++column_id) {
        std::shared_ptr<DataType> input_type = input_table->GetColumnTypeById(...
```

[↑ Back to docs](physical_aggregate_impl_cpp_docs.md)

### `insert`

```

        // 2.1 Each hash bucket will be insert in to one data block
        std::unique_ptr<DataBlock> output_datablock = DataBlock::MakeUniquePtr();
```

[↑ Back to docs](physical_aggregate_impl_cpp_docs.md)

### `internal_types`

```
import logical_type;
import internal_types;
import column_def;
```

[↑ Back to docs](physical_aggregate_impl_cpp_docs.md)

### `into`

```

    // 2. Generate data blocks and append it into output table according to the group by hash table.
    // const std::vector<std::shared_ptr<DataBlo...
```

[↑ Back to docs](physical_aggregate_impl_cpp_docs.md)

### `item`

```
    // const std::vector<std::shared_ptr<DataBlock>> &input_datablocks = input_table->data_blocks_;
    for (const auto &item : hash_table.hash_table_...
```

[↑ Back to docs](physical_aggregate_impl_cpp_docs.md)


## K

### `KIND`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](physical_aggregate_impl_cpp_docs.md)

### `key`

```

    // 1. Execute group-by expressions to generate unique key.
    std::vector<std::shared_ptr<ColumnDef>> groupby_columns;
```

[↑ Back to docs](physical_aggregate_impl_cpp_docs.md)


## L

### `LICENSE`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](physical_aggregate_impl_cpp_docs.md)

### `LOG_INFO`

```
    if (aggregates_count > 0) {
        LOG_INFO("Abc PhysicalAggregate::Execute aggregates_count > 0");
        // Input table after group by, each b...
```

[↑ Back to docs](physical_aggregate_impl_cpp_docs.md)

### `LOG_TRACE`

```
        // No input data
        LOG_TRACE("No input, no aggregate result");
        return true;
```

[↑ Back to docs](physical_aggregate_impl_cpp_docs.md)

### `License`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](physical_aggregate_impl_cpp_docs.md)

### `Licensed`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](physical_aggregate_impl_cpp_docs.md)

### `Loop`

```

        // Loop blocks
        size_t input_data_block_count = grouped_input_datablocks.size();
```

[↑ Back to docs](physical_aggregate_impl_cpp_docs.md)

### `language`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](physical_aggregate_impl_cpp_docs.md)

### `law`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](physical_aggregate_impl_cpp_docs.md)

### `licenses`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](physical_aggregate_impl_cpp_docs.md)

### `limitations`

```
// See the License for the specific language governing permissions and
// limitations under the License.

```

[↑ Back to docs](physical_aggregate_impl_cpp_docs.md)

### `list`

```

    // 2. Use the unique key to get the row list of the same key.
    HashTable &hash_table = aggregate_operator_state->hash_table_;
```

[↑ Back to docs](physical_aggregate_impl_cpp_docs.md)

### `logger`

```
import :utility;
import :logger;
import :column_vector;
```

[↑ Back to docs](physical_aggregate_impl_cpp_docs.md)

### `logical_type`

```

import logical_type;
import internal_types;
```

[↑ Back to docs](physical_aggregate_impl_cpp_docs.md)


## M

### `Make`

```

    std::shared_ptr<TableDef> groupby_tabledef = TableDef::Make(std::make_shared<std::string>("default_db"),
                                        ...
```

[↑ Back to docs](physical_aggregate_impl_cpp_docs.md)

### `MakeUniquePtr`

```

        groupby_table->data_blocks_.emplace_back(DataBlock::MakeUniquePtr());
        DataBlock *output_data_block = groupby_table->data_blocks_.back...
```

[↑ Back to docs](physical_aggregate_impl_cpp_docs.md)

### `make`

```
        std::shared_ptr<ColumnDef> col_def =
            std::make_shared<ColumnDef>(idx, std::make_shared<DataType>(expr->Type()), expr->Name(), std:...
```

[↑ Back to docs](physical_aggregate_impl_cpp_docs.md)

### `make_shared`

```
        std::shared_ptr<ColumnDef> col_def =
            std::make_shared<ColumnDef>(idx, std::make_shared<DataType>(expr->Type()), expr->Name(), std:...
```

[↑ Back to docs](physical_aggregate_impl_cpp_docs.md)

### `make_unique`

```
        std::shared_ptr<DataBlock> output_data_block = output_groupby_table->GetDataBlockById(block_idx);
        aggregate_operator_state->data_block...
```

[↑ Back to docs](physical_aggregate_impl_cpp_docs.md)

### `may`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](physical_aggregate_impl_cpp_docs.md)

### `might`

```
                if (blocks_column.get() != output_data_block->column_vectors[expr_idx].get()) {
                    // column vector in blocks column ...
```

[↑ Back to docs](physical_aggregate_impl_cpp_docs.md)

### `module`

```

module infinity_core:physical_aggregate.impl;

```

[↑ Back to docs](physical_aggregate_impl_cpp_docs.md)

### `move`

```
        std::shared_ptr<DataBlock> output_data_block = output_groupby_table->GetDataBlockById(block_idx);
        aggregate_operator_state->data_block...
```

[↑ Back to docs](physical_aggregate_impl_cpp_docs.md)


## N

### `Name`

```
        std::shared_ptr<ColumnDef> col_def =
            std::make_shared<ColumnDef>(idx, std::make_shared<DataType>(expr->Type()), expr->Name(), std:...
```

[↑ Back to docs](physical_aggregate_impl_cpp_docs.md)

### `NextPowerOfTwo`

```
        }
        size_t datablock_capacity = Utility::NextPowerOfTwo(datablock_size);
        output_datablock->Init(types, datablock_capacity);
```

[↑ Back to docs](physical_aggregate_impl_cpp_docs.md)

### `namespace`

```

namespace infinity {

```

[↑ Back to docs](physical_aggregate_impl_cpp_docs.md)

### `not`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](physical_aggregate_impl_cpp_docs.md)

### `nullptr`

```

    std::shared_ptr<DataBlock> output_datablock = nullptr;
    const std::vector<std::shared_ptr<DataBlock>> &input_datablocks = input_table->data_bl...
```

[↑ Back to docs](physical_aggregate_impl_cpp_docs.md)


## O

### `Only`

```

        // Only get the first row(block id and row offset of the block) of the bucket
        size_t input_block_id = item.second.begin()->first;
```

[↑ Back to docs](physical_aggregate_impl_cpp_docs.md)

### `OperatorState`

```

bool PhysicalAggregate::Execute(QueryContext *query_context, OperatorState *operator_state) {
    OperatorState *prev_op_state = operator_state->prev...
```

[↑ Back to docs](physical_aggregate_impl_cpp_docs.md)

### `obtain`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](physical_aggregate_impl_cpp_docs.md)

### `offset`

```
                // Loop each row of same block
                for (const auto input_offset : vec_pair.second) {

```

[↑ Back to docs](physical_aggregate_impl_cpp_docs.md)

### `on`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](physical_aggregate_impl_cpp_docs.md)

### `one`

```
        LOG_INFO("Abc PhysicalAggregate::Execute aggregates_count > 0");
        // Input table after group by, each block belong to one group. This i...
```

[↑ Back to docs](physical_aggregate_impl_cpp_docs.md)

### `only`

```
        if (output_data_num != datablock_size * column_count) {
            UnrecoverableError(fmt::format("Expected block size: {}, but only copied d...
```

[↑ Back to docs](physical_aggregate_impl_cpp_docs.md)

### `operator_state`

```
import :data_table;
import :operator_state;
import :data_block;
```

[↑ Back to docs](physical_aggregate_impl_cpp_docs.md)

### `org`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](physical_aggregate_impl_cpp_docs.md)

### `out_put_block`

```
            output_blocks.emplace_back(DataBlock::MakeUniquePtr());
            auto out_put_block = output_blocks.back().get();
            out_put_b...
```

[↑ Back to docs](physical_aggregate_impl_cpp_docs.md)

### `output`

```
        groupby_table->data_blocks_.emplace_back(DataBlock::MakeUniquePtr());
        DataBlock *output_data_block = groupby_table->data_blocks_.back(...
```

[↑ Back to docs](physical_aggregate_impl_cpp_docs.md)

### `output_aggregate_table`

```
                                                                      aggregate_columns);
        std::shared_ptr<DataTable> output_aggregate_table = ...
```

[↑ Back to docs](physical_aggregate_impl_cpp_docs.md)

### `output_blocks`

```
bool PhysicalAggregate::SimpleAggregateExecute(const std::vector<std::unique_ptr<DataBlock>> &input_blocks,
                                          ...
```

[↑ Back to docs](physical_aggregate_impl_cpp_docs.md)

### `output_data_block`

```
        groupby_table->data_blocks_.emplace_back(DataBlock::MakeUniquePtr());
        DataBlock *output_data_block = groupby_table->data_blocks_.back(...
```

[↑ Back to docs](physical_aggregate_impl_cpp_docs.md)

### `output_data_num`

```
        // Loop each block
        size_t output_data_num = 0;
        for (const auto &vec_pair : item.second) {
```

[↑ Back to docs](physical_aggregate_impl_cpp_docs.md)

### `output_datablock`

```
void PhysicalAggregate::GroupByInputTable(const std::vector<std::unique_ptr<DataBlock>> &input_datablocks,
                                          s...
```

[↑ Back to docs](physical_aggregate_impl_cpp_docs.md)

### `output_datablocks`

```
void PhysicalAggregate::GroupByInputTable(const std::vector<std::unique_ptr<DataBlock>> &input_datablocks,
                                          s...
```

[↑ Back to docs](physical_aggregate_impl_cpp_docs.md)

### `output_groupby_table`

```
    // 3. forlop each aggregates function on each group by bucket, to calculate the result according to the row list
    std::shared_ptr<DataTable> ou...
```

[↑ Back to docs](physical_aggregate_impl_cpp_docs.md)

### `output_table`

```
void PhysicalAggregate::GenerateGroupByResult(const std::shared_ptr<DataTable> &input_table,
                                              std::shared...
```

[↑ Back to docs](physical_aggregate_impl_cpp_docs.md)

### `output_type`

```
        // Prepare the output block
        std::vector<std::shared_ptr<DataType>> output_types;
        output_types.reserve(aggregates_count);
```

[↑ Back to docs](physical_aggregate_impl_cpp_docs.md)

### `output_types`

```
        // Prepare the output block
        std::vector<std::shared_ptr<DataType>> output_types;
        output_types.reserve(aggregates_count);
```

[↑ Back to docs](physical_aggregate_impl_cpp_docs.md)


## P

### `Physical`

```

void PhysicalAggregate::Init(QueryContext *query_context) {}

```

[↑ Back to docs](physical_aggregate_impl_cpp_docs.md)

### `PhysicalAggregate`

```

void PhysicalAggregate::Init(QueryContext *query_context) {}

```

[↑ Back to docs](physical_aggregate_impl_cpp_docs.md)

### `Prepare`

```

    // Prepare the expression states
    std::vector<std::shared_ptr<ExpressionState>> expr_states;
```

[↑ Back to docs](physical_aggregate_impl_cpp_docs.md)

### `parallel_count`

```

std::vector<HashRange> PhysicalAggregate::GetHashRanges(i64 parallel_count) const {
    std::vector<HashRange> result;
```

[↑ Back to docs](physical_aggregate_impl_cpp_docs.md)

### `permissions`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](physical_aggregate_impl_cpp_docs.md)

### `physical_aggregate`

```

module infinity_core:physical_aggregate.impl;

```

[↑ Back to docs](physical_aggregate_impl_cpp_docs.md)

### `position`

```

        // Only the first position of the column vector has value.
        for (size_t column_id = 0; column_id < column_count; ++column_id) {
```

[↑ Back to docs](physical_aggregate_impl_cpp_docs.md)

### `prerequisites`

```
        LOG_INFO("Abc PhysicalAggregate::Execute aggregates_count > 0");
        // Input table after group by, each block belong to one group. This i...
```

[↑ Back to docs](physical_aggregate_impl_cpp_docs.md)

### `prev_op_state`

```
bool PhysicalAggregate::Execute(QueryContext *query_context, OperatorState *operator_state) {
    OperatorState *prev_op_state = operator_state->prev_...
```

[↑ Back to docs](physical_aggregate_impl_cpp_docs.md)

### `prev_op_state_`

```
bool PhysicalAggregate::Execute(QueryContext *query_context, OperatorState *operator_state) {
    OperatorState *prev_op_state = operator_state->prev_...
```

[↑ Back to docs](physical_aggregate_impl_cpp_docs.md)

### `push_back`

```
        std::shared_ptr<DataBlock> output_data_block = output_groupby_table->GetDataBlockById(block_idx);
        aggregate_operator_state->data_block...
```

[↑ Back to docs](physical_aggregate_impl_cpp_docs.md)


## Q

### `QueryContext`

```

void PhysicalAggregate::Init(QueryContext *query_context) {}

```

[↑ Back to docs](physical_aggregate_impl_cpp_docs.md)

### `query_context`

```
import :physical_aggregate;
import :query_context;
import :table_def;
```

[↑ Back to docs](physical_aggregate_impl_cpp_docs.md)


## R

### `RecoverableError`

```
            Status status = Status::DataTypeMismatch(input_type->ToString(), output_type->ToString());
            RecoverableError(status);
        }
```

[↑ Back to docs](physical_aggregate_impl_cpp_docs.md)

### `reference`

```
                if (blocks_column.get() != output_data_block->column_vectors[expr_idx].get()) {
                    // column vector in blocks column ...
```

[↑ Back to docs](physical_aggregate_impl_cpp_docs.md)

### `required`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](physical_aggregate_impl_cpp_docs.md)

### `reserve`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](physical_aggregate_impl_cpp_docs.md)

### `reserved`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](physical_aggregate_impl_cpp_docs.md)

### `resize`

```
    std::vector<HashRange> result;
    result.resize(parallel_count);
    return result;
```

[↑ Back to docs](physical_aggregate_impl_cpp_docs.md)

### `result`

```
        // e.g. SELECT count(a) FROM table;
        auto result = SimpleAggregateExecute(prev_op_state->data_block_array_,
                           ...
```

[↑ Back to docs](physical_aggregate_impl_cpp_docs.md)

### `return`

```
        }
        return result;
    }
```

[↑ Back to docs](physical_aggregate_impl_cpp_docs.md)

### `right`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](physical_aggregate_impl_cpp_docs.md)

### `rights`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](physical_aggregate_impl_cpp_docs.md)

### `row`

```

    // 2. Use the unique key to get the row list of the same key.
    HashTable &hash_table = aggregate_operator_state->hash_table_;
```

[↑ Back to docs](physical_aggregate_impl_cpp_docs.md)

### `row_count`

```
        const std::shared_ptr<DataBlock> &block_ptr = groupby_table->GetDataBlockById(block_id);
        hash_table.Append(block_ptr->column_vectors, ...
```

[↑ Back to docs](physical_aggregate_impl_cpp_docs.md)


## S

### `SELECT`

```
        // Aggregate without group by expression
        // e.g. SELECT count(a) FROM table;
        auto result = SimpleAggregateExecute(prev_op_stat...
```

[↑ Back to docs](physical_aggregate_impl_cpp_docs.md)

### `See`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](physical_aggregate_impl_cpp_docs.md)

### `SetComplete`

```
        if (prev_op_state->Complete()) {
            aggregate_operator_state->SetComplete();
        }
```

[↑ Back to docs](physical_aggregate_impl_cpp_docs.md)

### `ShrinkBlocks`

```
    // 4. generate the result to output
    output_groupby_table->ShrinkBlocks();
    for (size_t block_idx = 0; block_idx < output_groupby_table->Dat...
```

[↑ Back to docs](physical_aggregate_impl_cpp_docs.md)

### `Simple`

```
        // e.g. SELECT count(a) FROM table;
        auto result = SimpleAggregateExecute(prev_op_state->data_block_array_,
                           ...
```

[↑ Back to docs](physical_aggregate_impl_cpp_docs.md)

### `SimpleAggregateExecute`

```
        // e.g. SELECT count(a) FROM table;
        auto result = SimpleAggregateExecute(prev_op_state->data_block_array_,
                           ...
```

[↑ Back to docs](physical_aggregate_impl_cpp_docs.md)

### `Status`

```
        if (*input_type != *output_type) {
            Status status = Status::DataTypeMismatch(input_type->ToString(), output_type->ToString());
    ...
```

[↑ Back to docs](physical_aggregate_impl_cpp_docs.md)

### `same`

```

    // 2. Use the unique key to get the row list of the same key.
    HashTable &hash_table = aggregate_operator_state->hash_table_;
```

[↑ Back to docs](physical_aggregate_impl_cpp_docs.md)

### `second`

```
        size_t datablock_size = 0;
        for (const auto &vec_pair : item.second) {
            datablock_size += vec_pair.second.size();
```

[↑ Back to docs](physical_aggregate_impl_cpp_docs.md)

### `set`

```
        std::shared_ptr<ColumnDef> col_def =
            std::make_shared<ColumnDef>(idx, std::make_shared<DataType>(expr->Type()), expr->Name(), std:...
```

[↑ Back to docs](physical_aggregate_impl_cpp_docs.md)

### `shared_ptr`

```
    // 1. Execute group-by expressions to generate unique key.
    std::vector<std::shared_ptr<ColumnDef>> groupby_columns;
    groupby_columns.reserv...
```

[↑ Back to docs](physical_aggregate_impl_cpp_docs.md)

### `size`

```

    size_t group_count = groups_.size();
    bool task_completed = prev_op_state->Complete();
```

[↑ Back to docs](physical_aggregate_impl_cpp_docs.md)

### `size_t`

```

    size_t group_count = groups_.size();
    bool task_completed = prev_op_state->Complete();
```

[↑ Back to docs](physical_aggregate_impl_cpp_docs.md)

### `software`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](physical_aggregate_impl_cpp_docs.md)

### `specific`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](physical_aggregate_impl_cpp_docs.md)

### `state`

```
import :data_table;
import :operator_state;
import :data_block;
```

[↑ Back to docs](physical_aggregate_impl_cpp_docs.md)

### `states`

```
                                             aggregate_operator_state->data_block_array_,
                                             aggregate_opera...
```

[↑ Back to docs](physical_aggregate_impl_cpp_docs.md)

### `states_`

```
                                             aggregate_operator_state->data_block_array_,
                                             aggregate_opera...
```

[↑ Back to docs](physical_aggregate_impl_cpp_docs.md)

### `static_cast`

```
    OperatorState *prev_op_state = operator_state->prev_op_state_;
    auto *aggregate_operator_state = static_cast<AggregateOperatorState *>(operator...
```

[↑ Back to docs](physical_aggregate_impl_cpp_docs.md)

### `static_pointer_cast`

```
            // expression state
            expr_states.emplace_back(ExpressionState::CreateState(std::static_pointer_cast<AggregateExpression>(expr),...
```

[↑ Back to docs](physical_aggregate_impl_cpp_docs.md)

### `status`

```
import :aggregate_expression;
import :status;

```

[↑ Back to docs](physical_aggregate_impl_cpp_docs.md)

### `std`

```

import std;
import third_party;
```

[↑ Back to docs](physical_aggregate_impl_cpp_docs.md)

### `string`

```

    std::shared_ptr<TableDef> groupby_tabledef = TableDef::Make(std::make_shared<std::string>("default_db"),
                                        ...
```

[↑ Back to docs](physical_aggregate_impl_cpp_docs.md)

### `sure`

```
                    // column vector in blocks column might be changed to the column vector from column reference.
                    // This check a...
```

[↑ Back to docs](physical_aggregate_impl_cpp_docs.md)


## T

### `TableDef`

```

    std::shared_ptr<TableDef> groupby_tabledef = TableDef::Make(std::make_shared<std::string>("default_db"),
                                        ...
```

[↑ Back to docs](physical_aggregate_impl_cpp_docs.md)

### `TableType`

```
                                                                groupby_columns);
    std::shared_ptr<DataTable> groupby_table = DataTable::Make(group...
```

[↑ Back to docs](physical_aggregate_impl_cpp_docs.md)

### `This`

```
        LOG_INFO("Abc PhysicalAggregate::Execute aggregates_count > 0");
        // Input table after group by, each block belong to one group. This i...
```

[↑ Back to docs](physical_aggregate_impl_cpp_docs.md)

### `ToString`

```
        if (*input_type != *output_type) {
            Status status = Status::DataTypeMismatch(input_type->ToString(), output_type->ToString());
    ...
```

[↑ Back to docs](physical_aggregate_impl_cpp_docs.md)

### `Type`

```

    std::vector<std::shared_ptr<DataType>> groupby_types;
    groupby_types.reserve(group_count);
```

[↑ Back to docs](physical_aggregate_impl_cpp_docs.md)

### `table`

```
import :query_context;
import :table_def;
import :data_table;
```

[↑ Back to docs](physical_aggregate_impl_cpp_docs.md)

### `table_def`

```
import :query_context;
import :table_def;
import :data_table;
```

[↑ Back to docs](physical_aggregate_impl_cpp_docs.md)

### `task_completed`

```
    size_t group_count = groups_.size();
    bool task_completed = prev_op_state->Complete();

```

[↑ Back to docs](physical_aggregate_impl_cpp_docs.md)

### `the`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](physical_aggregate_impl_cpp_docs.md)

### `third_party`

```
import std;
import third_party;

```

[↑ Back to docs](physical_aggregate_impl_cpp_docs.md)

### `this`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](physical_aggregate_impl_cpp_docs.md)

### `true`

```
    }
    return true;
}
```

[↑ Back to docs](physical_aggregate_impl_cpp_docs.md)

### `types`

```
import logical_type;
import internal_types;
import column_def;
```

[↑ Back to docs](physical_aggregate_impl_cpp_docs.md)


## U

### `Union`

```

        // Union output group by table with aggregate table
        output_groupby_table->UnionWith(output_aggregate_table);
```

[↑ Back to docs](physical_aggregate_impl_cpp_docs.md)

### `UnionWith`

```
        // Union output group by table with aggregate table
        output_groupby_table->UnionWith(output_aggregate_table);
    }
```

[↑ Back to docs](physical_aggregate_impl_cpp_docs.md)

### `Unless`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](physical_aggregate_impl_cpp_docs.md)

### `UnrecoverableError`

```
        if (output_data_num != datablock_size * column_count) {
            UnrecoverableError(fmt::format("Expected block size: {}, but only copied d...
```

[↑ Back to docs](physical_aggregate_impl_cpp_docs.md)

### `Use`

```

    // 2. Use the unique key to get the row list of the same key.
    HashTable &hash_table = aggregate_operator_state->hash_table_;
```

[↑ Back to docs](physical_aggregate_impl_cpp_docs.md)

### `Utility`

```
        }
        size_t datablock_capacity = Utility::NextPowerOfTwo(datablock_size);
        output_datablock->Init(types, datablock_capacity);
```

[↑ Back to docs](physical_aggregate_impl_cpp_docs.md)

### `under`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](physical_aggregate_impl_cpp_docs.md)

### `unique`

```

    // 1. Execute group-by expressions to generate unique key.
    std::vector<std::shared_ptr<ColumnDef>> groupby_columns;
```

[↑ Back to docs](physical_aggregate_impl_cpp_docs.md)

### `unique_ptr`

```
        // Input table after group by, each block belong to one group. This is the prerequisites to execute aggregate function.
        std::vector<st...
```

[↑ Back to docs](physical_aggregate_impl_cpp_docs.md)

### `use`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](physical_aggregate_impl_cpp_docs.md)

### `utility`

```
import :data_block;
import :utility;
import :logger;
```

[↑ Back to docs](physical_aggregate_impl_cpp_docs.md)


## V

### `Version`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](physical_aggregate_impl_cpp_docs.md)

### `value`

```
import :infinity_exception;
import :default_values;
import :expression_state;
```

[↑ Back to docs](physical_aggregate_impl_cpp_docs.md)

### `vec_pair`

```
        size_t datablock_size = 0;
        for (const auto &vec_pair : item.second) {
            datablock_size += vec_pair.second.size();
```

[↑ Back to docs](physical_aggregate_impl_cpp_docs.md)

### `vector`

```
import :logger;
import :column_vector;
import :infinity_exception;
```

[↑ Back to docs](physical_aggregate_impl_cpp_docs.md)

### `void`

```

void PhysicalAggregate::Init(QueryContext *query_context) {}

```

[↑ Back to docs](physical_aggregate_impl_cpp_docs.md)


## W

### `WARRANTIES`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](physical_aggregate_impl_cpp_docs.md)

### `WITHOUT`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](physical_aggregate_impl_cpp_docs.md)

### `will`

```

        // 2.1 Each hash bucket will be insert in to one data block
        std::unique_ptr<DataBlock> output_datablock = DataBlock::MakeUniquePtr();
```

[↑ Back to docs](physical_aggregate_impl_cpp_docs.md)

### `with`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](physical_aggregate_impl_cpp_docs.md)

### `without`

```
    if (group_count == 0) {
        // Aggregate without group by expression
        // e.g. SELECT count(a) FROM table;
```

[↑ Back to docs](physical_aggregate_impl_cpp_docs.md)

### `writing`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](physical_aggregate_impl_cpp_docs.md)

### `www`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](physical_aggregate_impl_cpp_docs.md)


## Y

### `You`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](physical_aggregate_impl_cpp_docs.md)

### `you`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](physical_aggregate_impl_cpp_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
