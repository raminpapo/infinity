# Keywords Index: physical_filter_impl.cpp

**Source:** `src/executor/operator/physical_filter_impl.cpp`
**Total Keywords:** 166

---


## A

### `ANY`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](physical_filter_impl_cpp_docs.md)

### `All`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](physical_filter_impl_cpp_docs.md)

### `Apache`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](physical_filter_impl_cpp_docs.md)

### `after`

```

        LOG_TRACE(fmt::format("{} rows after filter", selected_count));
    }
```

[↑ Back to docs](physical_filter_impl_cpp_docs.md)

### `agreed`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](physical_filter_impl_cpp_docs.md)

### `and`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](physical_filter_impl_cpp_docs.md)

### `apache`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](physical_filter_impl_cpp_docs.md)

### `applicable`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](physical_filter_impl_cpp_docs.md)

### `array`

```

    if (prev_op_state->data_block_array_.empty()) {
        UnrecoverableError("No input data array from input");
```

[↑ Back to docs](physical_filter_impl_cpp_docs.md)

### `auto`

```
bool PhysicalFilter::Execute(QueryContext *, OperatorState *operator_state) {
    auto *prev_op_state = operator_state->prev_op_state_;
    auto *filt...
```

[↑ Back to docs](physical_filter_impl_cpp_docs.md)


## B

### `BASIS`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](physical_filter_impl_cpp_docs.md)

### `block`

```
import :expression_selector;
import :data_block;
import :logger;
```

[↑ Back to docs](physical_filter_impl_cpp_docs.md)

### `block_idx`

```

    for (size_t block_idx = 0; block_idx < input_block_count; ++block_idx) {

```

[↑ Back to docs](physical_filter_impl_cpp_docs.md)

### `bool`

```

bool PhysicalFilter::Execute(QueryContext *, OperatorState *operator_state) {
    auto *prev_op_state = operator_state->prev_op_state_;
```

[↑ Back to docs](physical_filter_impl_cpp_docs.md)


## C

### `CONDITIONS`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](physical_filter_impl_cpp_docs.md)

### `Clean`

```

    // Clean input data block array;
    prev_op_state->data_block_array_.clear();
```

[↑ Back to docs](physical_filter_impl_cpp_docs.md)

### `ColumnCount`

```
    //
    //    size_t column_count = input_table_->ColumnCount();
    //    std::vector<std::shared_ptr<ColumnDef>> columns;
```

[↑ Back to docs](physical_filter_impl_cpp_docs.md)

### `ColumnDef`

```
    //    size_t column_count = input_table_->ColumnCount();
    //    std::vector<std::shared_ptr<ColumnDef>> columns;
    //    columns.reserve(colu...
```

[↑ Back to docs](physical_filter_impl_cpp_docs.md)

### `Complete`

```
    prev_op_state->data_block_array_.clear();
    if (prev_op_state->Complete()) {
        filter_operator_state->SetComplete();
```

[↑ Back to docs](physical_filter_impl_cpp_docs.md)

### `ConstrainType`

```
    //
    //        std::shared_ptr<ColumnDef> col_def = ColumnDef::Make(col_name, idx, col_type, Set<ConstrainType>());
    //        columns.emplac...
```

[↑ Back to docs](physical_filter_impl_cpp_docs.md)

### `Copyright`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](physical_filter_impl_cpp_docs.md)

### `CreateState`

```

        std::shared_ptr<ExpressionState> condition_state = ExpressionState::CreateState(condition_);
        DataBlock *input_data_block = prev_op_st...
```

[↑ Back to docs](physical_filter_impl_cpp_docs.md)

### `clear`

```
    // Clean input data block array;
    prev_op_state->data_block_array_.clear();
    if (prev_op_state->Complete()) {
```

[↑ Back to docs](physical_filter_impl_cpp_docs.md)

### `col_def`

```
    //
    //        std::shared_ptr<ColumnDef> col_def = ColumnDef::Make(col_name, idx, col_type, Set<ConstrainType>());
    //        columns.emplac...
```

[↑ Back to docs](physical_filter_impl_cpp_docs.md)

### `col_name`

```
    //        DataType col_type = input_table_->GetColumnTypeById(idx);
    //        std::string col_name = input_table_->GetColumnNameById(idx);
   ...
```

[↑ Back to docs](physical_filter_impl_cpp_docs.md)

### `col_type`

```
    //    for(size_t idx = 0; idx < column_count; ++ idx) {
    //        DataType col_type = input_table_->GetColumnTypeById(idx);
    //        std:...
```

[↑ Back to docs](physical_filter_impl_cpp_docs.md)

### `column_count`

```
    //
    //    size_t column_count = input_table_->ColumnCount();
    //    std::vector<std::shared_ptr<ColumnDef>> columns;
```

[↑ Back to docs](physical_filter_impl_cpp_docs.md)

### `columns`

```
    //    size_t column_count = input_table_->ColumnCount();
    //    std::vector<std::shared_ptr<ColumnDef>> columns;
    //    columns.reserve(colu...
```

[↑ Back to docs](physical_filter_impl_cpp_docs.md)

### `compliance`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](physical_filter_impl_cpp_docs.md)

### `condition_`

```
void PhysicalFilter::Init(QueryContext *query_context) {
    //    executor.Init({condition_});
    //    input_table_ = left_->output();
```

[↑ Back to docs](physical_filter_impl_cpp_docs.md)

### `condition_state`

```

        std::shared_ptr<ExpressionState> condition_state = ExpressionState::CreateState(condition_);
        DataBlock *input_data_block = prev_op_st...
```

[↑ Back to docs](physical_filter_impl_cpp_docs.md)

### `contains`

```

        // selector contains a pointer to input data, which should not be shared by multiple tasks
        ExpressionSelector selector;
```

[↑ Back to docs](physical_filter_impl_cpp_docs.md)

### `copy`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](physical_filter_impl_cpp_docs.md)

### `create`

```

        // create uninitialized data block for output
        std::unique_ptr<DataBlock> data_block = DataBlock::MakeUniquePtr();
```

[↑ Back to docs](physical_filter_impl_cpp_docs.md)


## D

### `DataBlock`

```
        // create uninitialized data block for output
        std::unique_ptr<DataBlock> data_block = DataBlock::MakeUniquePtr();
        DataBlock *o...
```

[↑ Back to docs](physical_filter_impl_cpp_docs.md)

### `DataTable`

```
    //
    //    output_ = DataTable::Make(table_def, TableType::kIntermediate);
}
```

[↑ Back to docs](physical_filter_impl_cpp_docs.md)

### `DataType`

```
    //    for(size_t idx = 0; idx < column_count; ++ idx) {
    //        DataType col_type = input_table_->GetColumnTypeById(idx);
    //        std:...
```

[↑ Back to docs](physical_filter_impl_cpp_docs.md)

### `data`

```
import :table_def;
import :data_table;
import :physical_operator_type;
```

[↑ Back to docs](physical_filter_impl_cpp_docs.md)

### `data_block`

```
import :expression_selector;
import :data_block;
import :logger;
```

[↑ Back to docs](physical_filter_impl_cpp_docs.md)

### `data_block_array_`

```

    if (prev_op_state->data_block_array_.empty()) {
        UnrecoverableError("No input data array from input");
```

[↑ Back to docs](physical_filter_impl_cpp_docs.md)

### `data_table`

```
import :table_def;
import :data_table;
import :physical_operator_type;
```

[↑ Back to docs](physical_filter_impl_cpp_docs.md)

### `distributed`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](physical_filter_impl_cpp_docs.md)


## E

### `Execute`

```

bool PhysicalFilter::Execute(QueryContext *, OperatorState *operator_state) {
    auto *prev_op_state = operator_state->prev_op_state_;
```

[↑ Back to docs](physical_filter_impl_cpp_docs.md)

### `ExecutorAssert`

```
    //    input_table_ = left_->output();
    //    ExecutorAssert(input_table_ != nullptr, "No input.");
    //
```

[↑ Back to docs](physical_filter_impl_cpp_docs.md)

### `ExpressionSelector`

```
        // selector contains a pointer to input data, which should not be shared by multiple tasks
        ExpressionSelector selector;
        size_t...
```

[↑ Back to docs](physical_filter_impl_cpp_docs.md)

### `ExpressionState`

```

        std::shared_ptr<ExpressionState> condition_state = ExpressionState::CreateState(condition_);
        DataBlock *input_data_block = prev_op_st...
```

[↑ Back to docs](physical_filter_impl_cpp_docs.md)

### `either`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](physical_filter_impl_cpp_docs.md)

### `emplace_back`

```
    //        std::shared_ptr<ColumnDef> col_def = ColumnDef::Make(col_name, idx, col_type, Set<ConstrainType>());
    //        columns.emplace_back(...
```

[↑ Back to docs](physical_filter_impl_cpp_docs.md)

### `empty`

```

    if (prev_op_state->data_block_array_.empty()) {
        UnrecoverableError("No input data array from input");
```

[↑ Back to docs](physical_filter_impl_cpp_docs.md)

### `except`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](physical_filter_impl_cpp_docs.md)

### `executor`

```
void PhysicalFilter::Init(QueryContext *query_context) {
    //    executor.Init({condition_});
    //    input_table_ = left_->output();
```

[↑ Back to docs](physical_filter_impl_cpp_docs.md)

### `express`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](physical_filter_impl_cpp_docs.md)

### `expression_selector`

```
import :expression_state;
import :expression_selector;
import :data_block;
```

[↑ Back to docs](physical_filter_impl_cpp_docs.md)

### `expression_state`

```
import :operator_state;
import :expression_state;
import :expression_selector;
```

[↑ Back to docs](physical_filter_impl_cpp_docs.md)


## F

### `FilterOperatorState`

```
    auto *prev_op_state = operator_state->prev_op_state_;
    auto *filter_operator_state = static_cast<FilterOperatorState *>(operator_state);

```

[↑ Back to docs](physical_filter_impl_cpp_docs.md)

### `false`

```
    //
    //    std::shared_ptr<TableDef> table_def = TableDef::Make("filter", columns, false);
    //
```

[↑ Back to docs](physical_filter_impl_cpp_docs.md)

### `file`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](physical_filter_impl_cpp_docs.md)

### `filter`

```

module infinity_core:physical_filter.impl;

```

[↑ Back to docs](physical_filter_impl_cpp_docs.md)

### `filter_operator_state`

```
    auto *prev_op_state = operator_state->prev_op_state_;
    auto *filter_operator_state = static_cast<FilterOperatorState *>(operator_state);

```

[↑ Back to docs](physical_filter_impl_cpp_docs.md)

### `fmt`

```

        LOG_TRACE(fmt::format("{} rows after filter", selected_count));
    }
```

[↑ Back to docs](physical_filter_impl_cpp_docs.md)

### `for`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](physical_filter_impl_cpp_docs.md)

### `format`

```

        LOG_TRACE(fmt::format("{} rows after filter", selected_count));
    }
```

[↑ Back to docs](physical_filter_impl_cpp_docs.md)

### `from`

```
    if (prev_op_state->data_block_array_.empty()) {
        UnrecoverableError("No input data array from input");
    }
```

[↑ Back to docs](physical_filter_impl_cpp_docs.md)


## G

### `GetColumnNameById`

```
    //        DataType col_type = input_table_->GetColumnTypeById(idx);
    //        std::string col_name = input_table_->GetColumnNameById(idx);
   ...
```

[↑ Back to docs](physical_filter_impl_cpp_docs.md)

### `GetColumnTypeById`

```
    //    for(size_t idx = 0; idx < column_count; ++ idx) {
    //        DataType col_type = input_table_->GetColumnTypeById(idx);
    //        std:...
```

[↑ Back to docs](physical_filter_impl_cpp_docs.md)

### `get`

```
        std::unique_ptr<DataBlock> data_block = DataBlock::MakeUniquePtr();
        DataBlock *output_data_block = data_block.get();
        operator_...
```

[↑ Back to docs](physical_filter_impl_cpp_docs.md)

### `governing`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](physical_filter_impl_cpp_docs.md)


## H

### `https`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](physical_filter_impl_cpp_docs.md)


## I

### `Inc`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](physical_filter_impl_cpp_docs.md)

### `InfiniFlow`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](physical_filter_impl_cpp_docs.md)

### `Init`

```

void PhysicalFilter::Init(QueryContext *query_context) {
    //    executor.Init({condition_});
```

[↑ Back to docs](physical_filter_impl_cpp_docs.md)

### `idx`

```
    //    columns.reserve(column_count);
    //    for(size_t idx = 0; idx < column_count; ++ idx) {
    //        DataType col_type = input_table_->G...
```

[↑ Back to docs](physical_filter_impl_cpp_docs.md)

### `impl`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](physical_filter_impl_cpp_docs.md)

### `implied`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](physical_filter_impl_cpp_docs.md)

### `import`

```

import :physical_filter;
import :query_context;
```

[↑ Back to docs](physical_filter_impl_cpp_docs.md)

### `infinity`

```

module infinity_core:physical_filter.impl;

```

[↑ Back to docs](physical_filter_impl_cpp_docs.md)

### `infinity_core`

```

module infinity_core:physical_filter.impl;

```

[↑ Back to docs](physical_filter_impl_cpp_docs.md)

### `infinity_exception`

```

import :infinity_exception;

```

[↑ Back to docs](physical_filter_impl_cpp_docs.md)

### `input`

```
    //    executor.Init({condition_});
    //    input_table_ = left_->output();
    //    ExecutorAssert(input_table_ != nullptr, "No input.");
```

[↑ Back to docs](physical_filter_impl_cpp_docs.md)

### `input_block_count`

```

    size_t input_block_count = prev_op_state->data_block_array_.size();

```

[↑ Back to docs](physical_filter_impl_cpp_docs.md)

### `input_data_block`

```
        std::shared_ptr<ExpressionState> condition_state = ExpressionState::CreateState(condition_);
        DataBlock *input_data_block = prev_op_sta...
```

[↑ Back to docs](physical_filter_impl_cpp_docs.md)

### `input_table_`

```
    //    executor.Init({condition_});
    //    input_table_ = left_->output();
    //    ExecutorAssert(input_table_ != nullptr, "No input.");
```

[↑ Back to docs](physical_filter_impl_cpp_docs.md)


## K

### `KIND`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](physical_filter_impl_cpp_docs.md)


## L

### `LICENSE`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](physical_filter_impl_cpp_docs.md)

### `LOG_TRACE`

```

        LOG_TRACE(fmt::format("{} rows after filter", selected_count));
    }
```

[↑ Back to docs](physical_filter_impl_cpp_docs.md)

### `License`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](physical_filter_impl_cpp_docs.md)

### `Licensed`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](physical_filter_impl_cpp_docs.md)

### `language`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](physical_filter_impl_cpp_docs.md)

### `law`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](physical_filter_impl_cpp_docs.md)

### `left_`

```
    //    executor.Init({condition_});
    //    input_table_ = left_->output();
    //    ExecutorAssert(input_table_ != nullptr, "No input.");
```

[↑ Back to docs](physical_filter_impl_cpp_docs.md)

### `licenses`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](physical_filter_impl_cpp_docs.md)

### `limitations`

```
// See the License for the specific language governing permissions and
// limitations under the License.

```

[↑ Back to docs](physical_filter_impl_cpp_docs.md)

### `logger`

```
import :data_block;
import :logger;

```

[↑ Back to docs](physical_filter_impl_cpp_docs.md)


## M

### `Make`

```
    //
    //        std::shared_ptr<ColumnDef> col_def = ColumnDef::Make(col_name, idx, col_type, Set<ConstrainType>());
    //        columns.emplac...
```

[↑ Back to docs](physical_filter_impl_cpp_docs.md)

### `MakeUniquePtr`

```
        // create uninitialized data block for output
        std::unique_ptr<DataBlock> data_block = DataBlock::MakeUniquePtr();
        DataBlock *o...
```

[↑ Back to docs](physical_filter_impl_cpp_docs.md)

### `may`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](physical_filter_impl_cpp_docs.md)

### `module`

```

module infinity_core:physical_filter.impl;

```

[↑ Back to docs](physical_filter_impl_cpp_docs.md)

### `move`

```
        DataBlock *output_data_block = data_block.get();
        operator_state->data_block_array_.emplace_back(std::move(data_block));

```

[↑ Back to docs](physical_filter_impl_cpp_docs.md)

### `multiple`

```

        // selector contains a pointer to input data, which should not be shared by multiple tasks
        ExpressionSelector selector;
```

[↑ Back to docs](physical_filter_impl_cpp_docs.md)


## N

### `namespace`

```

namespace infinity {

```

[↑ Back to docs](physical_filter_impl_cpp_docs.md)

### `not`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](physical_filter_impl_cpp_docs.md)

### `nullptr`

```
    //    input_table_ = left_->output();
    //    ExecutorAssert(input_table_ != nullptr, "No input.");
    //
```

[↑ Back to docs](physical_filter_impl_cpp_docs.md)


## O

### `OperatorState`

```

bool PhysicalFilter::Execute(QueryContext *, OperatorState *operator_state) {
    auto *prev_op_state = operator_state->prev_op_state_;
```

[↑ Back to docs](physical_filter_impl_cpp_docs.md)

### `obtain`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](physical_filter_impl_cpp_docs.md)

### `operator_state`

```
import :physical_operator_type;
import :operator_state;
import :expression_state;
```

[↑ Back to docs](physical_filter_impl_cpp_docs.md)

### `org`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](physical_filter_impl_cpp_docs.md)

### `output`

```
    //    executor.Init({condition_});
    //    input_table_ = left_->output();
    //    ExecutorAssert(input_table_ != nullptr, "No input.");
```

[↑ Back to docs](physical_filter_impl_cpp_docs.md)

### `output_`

```
    //
    //    output_ = DataTable::Make(table_def, TableType::kIntermediate);
}
```

[↑ Back to docs](physical_filter_impl_cpp_docs.md)

### `output_data_block`

```
        std::unique_ptr<DataBlock> data_block = DataBlock::MakeUniquePtr();
        DataBlock *output_data_block = data_block.get();
        operator_...
```

[↑ Back to docs](physical_filter_impl_cpp_docs.md)


## P

### `PhysicalFilter`

```

void PhysicalFilter::Init(QueryContext *query_context) {
    //    executor.Init({condition_});
```

[↑ Back to docs](physical_filter_impl_cpp_docs.md)

### `permissions`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](physical_filter_impl_cpp_docs.md)

### `physical_filter`

```

module infinity_core:physical_filter.impl;

```

[↑ Back to docs](physical_filter_impl_cpp_docs.md)

### `physical_operator_type`

```
import :data_table;
import :physical_operator_type;
import :operator_state;
```

[↑ Back to docs](physical_filter_impl_cpp_docs.md)

### `pointer`

```

        // selector contains a pointer to input data, which should not be shared by multiple tasks
        ExpressionSelector selector;
```

[↑ Back to docs](physical_filter_impl_cpp_docs.md)

### `prev_op_state`

```
bool PhysicalFilter::Execute(QueryContext *, OperatorState *operator_state) {
    auto *prev_op_state = operator_state->prev_op_state_;
    auto *filt...
```

[↑ Back to docs](physical_filter_impl_cpp_docs.md)

### `prev_op_state_`

```
bool PhysicalFilter::Execute(QueryContext *, OperatorState *operator_state) {
    auto *prev_op_state = operator_state->prev_op_state_;
    auto *filt...
```

[↑ Back to docs](physical_filter_impl_cpp_docs.md)


## Q

### `QueryContext`

```

void PhysicalFilter::Init(QueryContext *query_context) {
    //    executor.Init({condition_});
```

[↑ Back to docs](physical_filter_impl_cpp_docs.md)

### `query_context`

```
import :physical_filter;
import :query_context;
import :table_def;
```

[↑ Back to docs](physical_filter_impl_cpp_docs.md)


## R

### `required`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](physical_filter_impl_cpp_docs.md)

### `reserve`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](physical_filter_impl_cpp_docs.md)

### `reserved`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](physical_filter_impl_cpp_docs.md)

### `return`

```
    }
    return true;
}
```

[↑ Back to docs](physical_filter_impl_cpp_docs.md)

### `rights`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](physical_filter_impl_cpp_docs.md)

### `row_count`

```
        ExpressionSelector selector;
        size_t selected_count = selector.Select(condition_, condition_state, input_data_block, output_data_block,...
```

[↑ Back to docs](physical_filter_impl_cpp_docs.md)

### `rows`

```

        LOG_TRACE(fmt::format("{} rows after filter", selected_count));
    }
```

[↑ Back to docs](physical_filter_impl_cpp_docs.md)


## S

### `See`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](physical_filter_impl_cpp_docs.md)

### `Select`

```
        // selector contains a pointer to input data, which should not be shared by multiple tasks
        ExpressionSelector selector;
        size_t...
```

[↑ Back to docs](physical_filter_impl_cpp_docs.md)

### `Set`

```
    //
    //        std::shared_ptr<ColumnDef> col_def = ColumnDef::Make(col_name, idx, col_type, Set<ConstrainType>());
    //        columns.emplac...
```

[↑ Back to docs](physical_filter_impl_cpp_docs.md)

### `SetComplete`

```
    if (prev_op_state->Complete()) {
        filter_operator_state->SetComplete();
    }
```

[↑ Back to docs](physical_filter_impl_cpp_docs.md)

### `selected_count`

```
        ExpressionSelector selector;
        size_t selected_count = selector.Select(condition_, condition_state, input_data_block, output_data_block,...
```

[↑ Back to docs](physical_filter_impl_cpp_docs.md)

### `selector`

```
import :expression_state;
import :expression_selector;
import :data_block;
```

[↑ Back to docs](physical_filter_impl_cpp_docs.md)

### `shared`

```
    //    size_t column_count = input_table_->ColumnCount();
    //    std::vector<std::shared_ptr<ColumnDef>> columns;
    //    columns.reserve(colu...
```

[↑ Back to docs](physical_filter_impl_cpp_docs.md)

### `shared_ptr`

```
    //    size_t column_count = input_table_->ColumnCount();
    //    std::vector<std::shared_ptr<ColumnDef>> columns;
    //    columns.reserve(colu...
```

[↑ Back to docs](physical_filter_impl_cpp_docs.md)

### `should`

```

        // selector contains a pointer to input data, which should not be shared by multiple tasks
        ExpressionSelector selector;
```

[↑ Back to docs](physical_filter_impl_cpp_docs.md)

### `size`

```
    //
    //    size_t column_count = input_table_->ColumnCount();
    //    std::vector<std::shared_ptr<ColumnDef>> columns;
```

[↑ Back to docs](physical_filter_impl_cpp_docs.md)

### `size_t`

```
    //
    //    size_t column_count = input_table_->ColumnCount();
    //    std::vector<std::shared_ptr<ColumnDef>> columns;
```

[↑ Back to docs](physical_filter_impl_cpp_docs.md)

### `software`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](physical_filter_impl_cpp_docs.md)

### `specific`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](physical_filter_impl_cpp_docs.md)

### `static_cast`

```
    auto *prev_op_state = operator_state->prev_op_state_;
    auto *filter_operator_state = static_cast<FilterOperatorState *>(operator_state);

```

[↑ Back to docs](physical_filter_impl_cpp_docs.md)

### `std`

```
    //    size_t column_count = input_table_->ColumnCount();
    //    std::vector<std::shared_ptr<ColumnDef>> columns;
    //    columns.reserve(colu...
```

[↑ Back to docs](physical_filter_impl_cpp_docs.md)

### `string`

```
    //        DataType col_type = input_table_->GetColumnTypeById(idx);
    //        std::string col_name = input_table_->GetColumnNameById(idx);
   ...
```

[↑ Back to docs](physical_filter_impl_cpp_docs.md)


## T

### `TableDef`

```
    //
    //    std::shared_ptr<TableDef> table_def = TableDef::Make("filter", columns, false);
    //
```

[↑ Back to docs](physical_filter_impl_cpp_docs.md)

### `TableType`

```
    //
    //    output_ = DataTable::Make(table_def, TableType::kIntermediate);
}
```

[↑ Back to docs](physical_filter_impl_cpp_docs.md)

### `table_def`

```
import :query_context;
import :table_def;
import :data_table;
```

[↑ Back to docs](physical_filter_impl_cpp_docs.md)

### `tasks`

```

        // selector contains a pointer to input data, which should not be shared by multiple tasks
        ExpressionSelector selector;
```

[↑ Back to docs](physical_filter_impl_cpp_docs.md)

### `the`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](physical_filter_impl_cpp_docs.md)

### `third_party`

```

import third_party;

```

[↑ Back to docs](physical_filter_impl_cpp_docs.md)

### `this`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](physical_filter_impl_cpp_docs.md)

### `true`

```
    }
    return true;
}
```

[↑ Back to docs](physical_filter_impl_cpp_docs.md)


## U

### `Unless`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](physical_filter_impl_cpp_docs.md)

### `UnrecoverableError`

```
    if (prev_op_state->data_block_array_.empty()) {
        UnrecoverableError("No input data array from input");
    }
```

[↑ Back to docs](physical_filter_impl_cpp_docs.md)

### `under`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](physical_filter_impl_cpp_docs.md)

### `uninitialized`

```

        // create uninitialized data block for output
        std::unique_ptr<DataBlock> data_block = DataBlock::MakeUniquePtr();
```

[↑ Back to docs](physical_filter_impl_cpp_docs.md)

### `unique_ptr`

```
        // create uninitialized data block for output
        std::unique_ptr<DataBlock> data_block = DataBlock::MakeUniquePtr();
        DataBlock *o...
```

[↑ Back to docs](physical_filter_impl_cpp_docs.md)

### `use`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](physical_filter_impl_cpp_docs.md)


## V

### `Version`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](physical_filter_impl_cpp_docs.md)

### `vector`

```
    //    size_t column_count = input_table_->ColumnCount();
    //    std::vector<std::shared_ptr<ColumnDef>> columns;
    //    columns.reserve(colu...
```

[↑ Back to docs](physical_filter_impl_cpp_docs.md)

### `void`

```

void PhysicalFilter::Init(QueryContext *query_context) {
    //    executor.Init({condition_});
```

[↑ Back to docs](physical_filter_impl_cpp_docs.md)


## W

### `WARRANTIES`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](physical_filter_impl_cpp_docs.md)

### `WITHOUT`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](physical_filter_impl_cpp_docs.md)

### `which`

```

        // selector contains a pointer to input data, which should not be shared by multiple tasks
        ExpressionSelector selector;
```

[↑ Back to docs](physical_filter_impl_cpp_docs.md)

### `with`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](physical_filter_impl_cpp_docs.md)

### `writing`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](physical_filter_impl_cpp_docs.md)

### `www`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](physical_filter_impl_cpp_docs.md)


## Y

### `You`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](physical_filter_impl_cpp_docs.md)

### `you`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](physical_filter_impl_cpp_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
