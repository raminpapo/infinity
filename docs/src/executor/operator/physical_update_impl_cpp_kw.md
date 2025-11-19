# Keywords Index: physical_update_impl.cpp

**Source:** `src/executor/operator/physical_update_impl.cpp`
**Total Keywords:** 182

---


## A

### `ANY`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](physical_update_impl_cpp_docs.md)

### `All`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](physical_update_impl_cpp_docs.md)

### `Apache`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](physical_update_impl_cpp_docs.md)

### `AppendValue`

```
                        for (size_t row_idx = 0; row_idx < row_count; ++row_idx) {
                            output_column_vector->AppendValue(value...
```

[↑ Back to docs](physical_update_impl_cpp_docs.md)

### `Attempt`

```
    if (storage_mode != StorageMode::kWritable) {
        operator_state->status_ = Status::InvalidNodeRole("Attempt to write on non-writable node");
...
```

[↑ Back to docs](physical_update_impl_cpp_docs.md)

### `agreed`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](physical_update_impl_cpp_docs.md)

### `and`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](physical_update_impl_cpp_docs.md)

### `apache`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](physical_update_impl_cpp_docs.md)

### `applicable`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](physical_update_impl_cpp_docs.md)

### `auto`

```
        for (size_t i = 0; i < input_data_block_ptr->column_count(); i++) {
            if (auto &column_vector = input_data_block_ptr->column_vectors...
```

[↑ Back to docs](physical_update_impl_cpp_docs.md)


## B

### `BASIS`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](physical_update_impl_cpp_docs.md)

### `base_expression`

```
import :expression_type;
import :base_expression;
import :value;
```

[↑ Back to docs](physical_update_impl_cpp_docs.md)

### `block_idx`

```

    for (size_t block_idx = 0; block_idx < input_data_block_count; ++block_idx) {
        DataBlock *input_data_block_ptr = prev_op_state->data_block...
```

[↑ Back to docs](physical_update_impl_cpp_docs.md)

### `bool`

```

bool PhysicalUpdate::Execute(QueryContext *query_context, OperatorState *operator_state) {
    StorageMode storage_mode = InfinityContext::instance()...
```

[↑ Back to docs](physical_update_impl_cpp_docs.md)

### `break`

```
                std::memcpy(row_ids.data(), column_vector->data(), column_vector->Size() * sizeof(RowID));
                break;
            }
```

[↑ Back to docs](physical_update_impl_cpp_docs.md)


## C

### `CONDITIONS`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](physical_update_impl_cpp_docs.md)

### `ColumnVector`

```
        if (!row_ids.empty()) {
            std::vector<std::shared_ptr<ColumnVector>> output_column_vectors(final_result_columns_.size());
          ...
```

[↑ Back to docs](physical_update_impl_cpp_docs.md)

### `Complete`

```
        operator_state->status_ = Status::InvalidNodeRole("Attempt to write on non-writable node");
        operator_state->SetComplete();
        ret...
```

[↑ Back to docs](physical_update_impl_cpp_docs.md)

### `Copyright`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](physical_update_impl_cpp_docs.md)

### `CreateState`

```
                const auto &expr = final_result_columns_[i];
                std::shared_ptr<ExpressionState> expr_state = ExpressionState::CreateStat...
```

[↑ Back to docs](physical_update_impl_cpp_docs.md)

### `clear`

```

    prev_op_state->data_block_array_.clear();
    if (prev_op_state->Complete()) {
```

[↑ Back to docs](physical_update_impl_cpp_docs.md)

### `column`

```
import :data_block;
import :column_vector;
import :expression_evaluator;
```

[↑ Back to docs](physical_update_impl_cpp_docs.md)

### `column_count`

```
        std::vector<RowID> row_ids;
        for (size_t i = 0; i < input_data_block_ptr->column_count(); i++) {
            if (auto &column_vector = ...
```

[↑ Back to docs](physical_update_impl_cpp_docs.md)

### `column_vector`

```
import :data_block;
import :column_vector;
import :expression_evaluator;
```

[↑ Back to docs](physical_update_impl_cpp_docs.md)

### `column_vectors`

```
        for (size_t i = 0; i < input_data_block_ptr->column_count(); i++) {
            if (auto &column_vector = input_data_block_ptr->column_vectors...
```

[↑ Back to docs](physical_update_impl_cpp_docs.md)

### `compliance`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](physical_update_impl_cpp_docs.md)

### `const`

```
                auto &output_column_vector = output_column_vectors[i];
                const auto &expr = final_result_columns_[i];
                st...
```

[↑ Back to docs](physical_update_impl_cpp_docs.md)

### `copy`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](physical_update_impl_cpp_docs.md)

### `count_`

```
            UpdateOperatorState *update_operator_state = static_cast<UpdateOperatorState *>(operator_state);
            ++update_operator_state->coun...
```

[↑ Back to docs](physical_update_impl_cpp_docs.md)


## D

### `DataBlock`

```
    for (size_t block_idx = 0; block_idx < input_data_block_count; ++block_idx) {
        DataBlock *input_data_block_ptr = prev_op_state->data_block_...
```

[↑ Back to docs](physical_update_impl_cpp_docs.md)

### `DataType`

```
                } else {
                    output_column_vector = ColumnVector::Make(std::make_shared<DataType>(expr->Type()));
                    ...
```

[↑ Back to docs](physical_update_impl_cpp_docs.md)

### `data`

```
import :operator_state;
import :data_block;
import :column_vector;
```

[↑ Back to docs](physical_update_impl_cpp_docs.md)

### `data_block`

```
import :operator_state;
import :data_block;
import :column_vector;
```

[↑ Back to docs](physical_update_impl_cpp_docs.md)

### `data_block_array_`

```
    OperatorState *prev_op_state = operator_state->prev_op_state_;
    size_t input_data_block_count = prev_op_state->data_block_array_.size();

```

[↑ Back to docs](physical_update_impl_cpp_docs.md)

### `data_type`

```
import internal_types;
import data_type;

```

[↑ Back to docs](physical_update_impl_cpp_docs.md)

### `db_name_`

```

            Status status = new_txn->Update(*table_info_->db_name_, *table_info_->table_name_, output_data_block, row_ids);
            if (!status.o...
```

[↑ Back to docs](physical_update_impl_cpp_docs.md)

### `distributed`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](physical_update_impl_cpp_docs.md)


## E

### `Execute`

```

bool PhysicalUpdate::Execute(QueryContext *query_context, OperatorState *operator_state) {
    StorageMode storage_mode = InfinityContext::instance()...
```

[↑ Back to docs](physical_update_impl_cpp_docs.md)

### `Expect`

```
                        if (output_column_vector->Size() != 1) {
                            UnrecoverableError("Expect the column vector has only one...
```

[↑ Back to docs](physical_update_impl_cpp_docs.md)

### `ExpressionEvaluator`

```
            std::vector<std::shared_ptr<ColumnVector>> output_column_vectors(final_result_columns_.size());
            ExpressionEvaluator evaluator;...
```

[↑ Back to docs](physical_update_impl_cpp_docs.md)

### `ExpressionState`

```
                const auto &expr = final_result_columns_[i];
                std::shared_ptr<ExpressionState> expr_state = ExpressionState::CreateStat...
```

[↑ Back to docs](physical_update_impl_cpp_docs.md)

### `ExpressionType`

```
                std::shared_ptr<ExpressionState> expr_state = ExpressionState::CreateState(expr);
                if (expr->type() == ExpressionType::...
```

[↑ Back to docs](physical_update_impl_cpp_docs.md)

### `either`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](physical_update_impl_cpp_docs.md)

### `else`

```
                    evaluator.Execute(expr, expr_state, output_column_vector);
                } else {
                    output_column_vector = Col...
```

[↑ Back to docs](physical_update_impl_cpp_docs.md)

### `empty`

```
        }
        if (!row_ids.empty()) {
            std::vector<std::shared_ptr<ColumnVector>> output_column_vectors(final_result_columns_.size());
```

[↑ Back to docs](physical_update_impl_cpp_docs.md)

### `evaluator`

```
import :column_vector;
import :expression_evaluator;
import :expression_state;
```

[↑ Back to docs](physical_update_impl_cpp_docs.md)

### `except`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](physical_update_impl_cpp_docs.md)

### `expr`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](physical_update_impl_cpp_docs.md)

### `expr_state`

```
                const auto &expr = final_result_columns_[i];
                std::shared_ptr<ExpressionState> expr_state = ExpressionState::CreateStat...
```

[↑ Back to docs](physical_update_impl_cpp_docs.md)

### `express`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](physical_update_impl_cpp_docs.md)

### `expression_evaluator`

```
import :column_vector;
import :expression_evaluator;
import :expression_state;
```

[↑ Back to docs](physical_update_impl_cpp_docs.md)

### `expression_state`

```
import :expression_evaluator;
import :expression_state;
import :expression_type;
```

[↑ Back to docs](physical_update_impl_cpp_docs.md)

### `expression_type`

```
import :expression_state;
import :expression_type;
import :base_expression;
```

[↑ Back to docs](physical_update_impl_cpp_docs.md)


## F

### `Finalize`

```
                        }
                        output_column_vector->Finalize(row_count);
                    }
```

[↑ Back to docs](physical_update_impl_cpp_docs.md)

### `false`

```
                            UnrecoverableError("Expect the column vector has only one row");
                            return false;
               ...
```

[↑ Back to docs](physical_update_impl_cpp_docs.md)

### `file`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](physical_update_impl_cpp_docs.md)

### `final_result_columns_`

```
        if (!row_ids.empty()) {
            std::vector<std::shared_ptr<ColumnVector>> output_column_vectors(final_result_columns_.size());
          ...
```

[↑ Back to docs](physical_update_impl_cpp_docs.md)

### `for`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](physical_update_impl_cpp_docs.md)


## G

### `GetNewTxn`

```

    NewTxn *new_txn = query_context->GetNewTxn();

```

[↑ Back to docs](physical_update_impl_cpp_docs.md)

### `GetStorageMode`

```
bool PhysicalUpdate::Execute(QueryContext *query_context, OperatorState *operator_state) {
    StorageMode storage_mode = InfinityContext::instance()....
```

[↑ Back to docs](physical_update_impl_cpp_docs.md)

### `GetValueByIndex`

```
                        }
                        Value value = output_column_vector->GetValueByIndex(0);
                        size_t row_count = i...
```

[↑ Back to docs](physical_update_impl_cpp_docs.md)

### `get`

```
    for (size_t block_idx = 0; block_idx < input_data_block_count; ++block_idx) {
        DataBlock *input_data_block_ptr = prev_op_state->data_block_...
```

[↑ Back to docs](physical_update_impl_cpp_docs.md)

### `governing`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](physical_update_impl_cpp_docs.md)


## H

### `has`

```
                        if (output_column_vector->Size() != 1) {
                            UnrecoverableError("Expect the column vector has only one...
```

[↑ Back to docs](physical_update_impl_cpp_docs.md)

### `have`

```
                    if (output_column_vector->Size() != input_data_block_ptr->row_count()) {
                        // output_column_vector only have...
```

[↑ Back to docs](physical_update_impl_cpp_docs.md)

### `https`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](physical_update_impl_cpp_docs.md)


## I

### `Inc`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](physical_update_impl_cpp_docs.md)

### `InfiniFlow`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](physical_update_impl_cpp_docs.md)

### `InfinityContext`

```
bool PhysicalUpdate::Execute(QueryContext *query_context, OperatorState *operator_state) {
    StorageMode storage_mode = InfinityContext::instance()....
```

[↑ Back to docs](physical_update_impl_cpp_docs.md)

### `Init`

```

void PhysicalUpdate::Init(QueryContext *query_context) {}

```

[↑ Back to docs](physical_update_impl_cpp_docs.md)

### `Initialize`

```
    StorageMode storage_mode = InfinityContext::instance().storage()->GetStorageMode();
    if (storage_mode == StorageMode::kUnInitialized) {
       ...
```

[↑ Back to docs](physical_update_impl_cpp_docs.md)

### `InvalidNodeRole`

```
    if (storage_mode != StorageMode::kWritable) {
        operator_state->status_ = Status::InvalidNodeRole("Attempt to write on non-writable node");
...
```

[↑ Back to docs](physical_update_impl_cpp_docs.md)

### `impl`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](physical_update_impl_cpp_docs.md)

### `implied`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](physical_update_impl_cpp_docs.md)

### `import`

```

import :physical_update;
import :query_context;
```

[↑ Back to docs](physical_update_impl_cpp_docs.md)

### `infinity`

```

module infinity_core:physical_update.impl;

```

[↑ Back to docs](physical_update_impl_cpp_docs.md)

### `infinity_context`

```
import :wal_manager;
import :infinity_context;
import :status;
```

[↑ Back to docs](physical_update_impl_cpp_docs.md)

### `infinity_core`

```

module infinity_core:physical_update.impl;

```

[↑ Back to docs](physical_update_impl_cpp_docs.md)

### `input_data_block_count`

```
    OperatorState *prev_op_state = operator_state->prev_op_state_;
    size_t input_data_block_count = prev_op_state->data_block_array_.size();

```

[↑ Back to docs](physical_update_impl_cpp_docs.md)

### `input_data_block_ptr`

```
    for (size_t block_idx = 0; block_idx < input_data_block_count; ++block_idx) {
        DataBlock *input_data_block_ptr = prev_op_state->data_block_...
```

[↑ Back to docs](physical_update_impl_cpp_docs.md)

### `instance`

```
bool PhysicalUpdate::Execute(QueryContext *query_context, OperatorState *operator_state) {
    StorageMode storage_mode = InfinityContext::instance()....
```

[↑ Back to docs](physical_update_impl_cpp_docs.md)

### `internal_types`

```
import logical_type;
import internal_types;
import data_type;
```

[↑ Back to docs](physical_update_impl_cpp_docs.md)


## K

### `KIND`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](physical_update_impl_cpp_docs.md)


## L

### `LICENSE`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](physical_update_impl_cpp_docs.md)

### `License`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](physical_update_impl_cpp_docs.md)

### `Licensed`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](physical_update_impl_cpp_docs.md)

### `LogicalType`

```
        for (size_t i = 0; i < input_data_block_ptr->column_count(); i++) {
            if (auto &column_vector = input_data_block_ptr->column_vectors...
```

[↑ Back to docs](physical_update_impl_cpp_docs.md)

### `language`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](physical_update_impl_cpp_docs.md)

### `law`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](physical_update_impl_cpp_docs.md)

### `licenses`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](physical_update_impl_cpp_docs.md)

### `limitations`

```
// See the License for the specific language governing permissions and
// limitations under the License.

```

[↑ Back to docs](physical_update_impl_cpp_docs.md)

### `logical_type`

```

import logical_type;
import internal_types;
```

[↑ Back to docs](physical_update_impl_cpp_docs.md)


## M

### `Make`

```
                } else {
                    output_column_vector = ColumnVector::Make(std::make_shared<DataType>(expr->Type()));
                    ...
```

[↑ Back to docs](physical_update_impl_cpp_docs.md)

### `make_shared`

```
                } else {
                    output_column_vector = ColumnVector::Make(std::make_shared<DataType>(expr->Type()));
                    ...
```

[↑ Back to docs](physical_update_impl_cpp_docs.md)

### `may`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](physical_update_impl_cpp_docs.md)

### `memcpy`

```
                row_ids.resize(column_vector->Size());
                std::memcpy(row_ids.data(), column_vector->data(), column_vector->Size() * size...
```

[↑ Back to docs](physical_update_impl_cpp_docs.md)

### `mode`

```
bool PhysicalUpdate::Execute(QueryContext *query_context, OperatorState *operator_state) {
    StorageMode storage_mode = InfinityContext::instance()....
```

[↑ Back to docs](physical_update_impl_cpp_docs.md)

### `module`

```

module infinity_core:physical_update.impl;

```

[↑ Back to docs](physical_update_impl_cpp_docs.md)


## N

### `NewTxn`

```

    NewTxn *new_txn = query_context->GetNewTxn();

```

[↑ Back to docs](physical_update_impl_cpp_docs.md)

### `namespace`

```

namespace infinity {

```

[↑ Back to docs](physical_update_impl_cpp_docs.md)

### `new_txn`

```
import :status;
import :new_txn;
import :txn_state;
```

[↑ Back to docs](physical_update_impl_cpp_docs.md)

### `node`

```
    if (storage_mode != StorageMode::kWritable) {
        operator_state->status_ = Status::InvalidNodeRole("Attempt to write on non-writable node");
...
```

[↑ Back to docs](physical_update_impl_cpp_docs.md)

### `non`

```
    if (storage_mode != StorageMode::kWritable) {
        operator_state->status_ = Status::InvalidNodeRole("Attempt to write on non-writable node");
...
```

[↑ Back to docs](physical_update_impl_cpp_docs.md)

### `not`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](physical_update_impl_cpp_docs.md)


## O

### `OperatorState`

```

bool PhysicalUpdate::Execute(QueryContext *query_context, OperatorState *operator_state) {
    StorageMode storage_mode = InfinityContext::instance()...
```

[↑ Back to docs](physical_update_impl_cpp_docs.md)

### `obtain`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](physical_update_impl_cpp_docs.md)

### `one`

```
                    if (output_column_vector->Size() != input_data_block_ptr->row_count()) {
                        // output_column_vector only have...
```

[↑ Back to docs](physical_update_impl_cpp_docs.md)

### `only`

```
                    if (output_column_vector->Size() != input_data_block_ptr->row_count()) {
                        // output_column_vector only have...
```

[↑ Back to docs](physical_update_impl_cpp_docs.md)

### `operator_state`

```
import :query_context;
import :operator_state;
import :physical_operator;
```

[↑ Back to docs](physical_update_impl_cpp_docs.md)

### `org`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](physical_update_impl_cpp_docs.md)

### `output_column_vector`

```
        if (!row_ids.empty()) {
            std::vector<std::shared_ptr<ColumnVector>> output_column_vectors(final_result_columns_.size());
          ...
```

[↑ Back to docs](physical_update_impl_cpp_docs.md)

### `output_column_vectors`

```
        if (!row_ids.empty()) {
            std::vector<std::shared_ptr<ColumnVector>> output_column_vectors(final_result_columns_.size());
          ...
```

[↑ Back to docs](physical_update_impl_cpp_docs.md)

### `output_data_block`

```
            }
            std::shared_ptr<DataBlock> output_data_block = DataBlock::Make();
            output_data_block->Init(output_column_vectors)...
```

[↑ Back to docs](physical_update_impl_cpp_docs.md)


## P

### `PhysicalUpdate`

```

void PhysicalUpdate::Init(QueryContext *query_context) {}

```

[↑ Back to docs](physical_update_impl_cpp_docs.md)

### `permissions`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](physical_update_impl_cpp_docs.md)

### `physical_operator`

```
import :operator_state;
import :physical_operator;
import :physical_operator_type;
```

[↑ Back to docs](physical_update_impl_cpp_docs.md)

### `physical_operator_type`

```
import :physical_operator;
import :physical_operator_type;
import :query_context;
```

[↑ Back to docs](physical_update_impl_cpp_docs.md)

### `physical_update`

```

module infinity_core:physical_update.impl;

```

[↑ Back to docs](physical_update_impl_cpp_docs.md)

### `prev_op_state`

```

    OperatorState *prev_op_state = operator_state->prev_op_state_;
    size_t input_data_block_count = prev_op_state->data_block_array_.size();
```

[↑ Back to docs](physical_update_impl_cpp_docs.md)

### `prev_op_state_`

```

    OperatorState *prev_op_state = operator_state->prev_op_state_;
    size_t input_data_block_count = prev_op_state->data_block_array_.size();
```

[↑ Back to docs](physical_update_impl_cpp_docs.md)


## Q

### `QueryContext`

```

void PhysicalUpdate::Init(QueryContext *query_context) {}

```

[↑ Back to docs](physical_update_impl_cpp_docs.md)

### `query_context`

```
import :physical_update;
import :query_context;
import :operator_state;
```

[↑ Back to docs](physical_update_impl_cpp_docs.md)


## R

### `RecoverableError`

```
                operator_state->status_ = status;
                RecoverableError(status);
                return false;
```

[↑ Back to docs](physical_update_impl_cpp_docs.md)

### `RowID`

```
        DataBlock *input_data_block_ptr = prev_op_state->data_block_array_[block_idx].get();
        std::vector<RowID> row_ids;
        for (size_t i...
```

[↑ Back to docs](physical_update_impl_cpp_docs.md)

### `required`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](physical_update_impl_cpp_docs.md)

### `reserved`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](physical_update_impl_cpp_docs.md)

### `resize`

```
            if (auto &column_vector = input_data_block_ptr->column_vectors[i]; column_vector->data_type()->type() == LogicalType::kRowID) {
          ...
```

[↑ Back to docs](physical_update_impl_cpp_docs.md)

### `return`

```
        operator_state->SetComplete();
        return true;
    }
```

[↑ Back to docs](physical_update_impl_cpp_docs.md)

### `rights`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](physical_update_impl_cpp_docs.md)

### `row`

```
        DataBlock *input_data_block_ptr = prev_op_state->data_block_array_[block_idx].get();
        std::vector<RowID> row_ids;
        for (size_t i...
```

[↑ Back to docs](physical_update_impl_cpp_docs.md)

### `row_count`

```
                    evaluator.Execute(expr, expr_state, output_column_vector);
                    if (output_column_vector->Size() != input_data_bloc...
```

[↑ Back to docs](physical_update_impl_cpp_docs.md)

### `row_ids`

```
        DataBlock *input_data_block_ptr = prev_op_state->data_block_array_[block_idx].get();
        std::vector<RowID> row_ids;
        for (size_t i...
```

[↑ Back to docs](physical_update_impl_cpp_docs.md)

### `row_idx`

```
                        output_column_vector->Initialize();
                        for (size_t row_idx = 0; row_idx < row_count; ++row_idx) {
       ...
```

[↑ Back to docs](physical_update_impl_cpp_docs.md)


## S

### `See`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](physical_update_impl_cpp_docs.md)

### `SetComplete`

```
        operator_state->status_ = Status::InvalidNodeRole("Attempt to write on non-writable node");
        operator_state->SetComplete();
        ret...
```

[↑ Back to docs](physical_update_impl_cpp_docs.md)

### `Size`

```
            if (auto &column_vector = input_data_block_ptr->column_vectors[i]; column_vector->data_type()->type() == LogicalType::kRowID) {
          ...
```

[↑ Back to docs](physical_update_impl_cpp_docs.md)

### `Status`

```
    if (storage_mode != StorageMode::kWritable) {
        operator_state->status_ = Status::InvalidNodeRole("Attempt to write on non-writable node");
...
```

[↑ Back to docs](physical_update_impl_cpp_docs.md)

### `StorageMode`

```
bool PhysicalUpdate::Execute(QueryContext *query_context, OperatorState *operator_state) {
    StorageMode storage_mode = InfinityContext::instance()....
```

[↑ Back to docs](physical_update_impl_cpp_docs.md)

### `shared_ptr`

```
        if (!row_ids.empty()) {
            std::vector<std::shared_ptr<ColumnVector>> output_column_vectors(final_result_columns_.size());
          ...
```

[↑ Back to docs](physical_update_impl_cpp_docs.md)

### `size`

```
    OperatorState *prev_op_state = operator_state->prev_op_state_;
    size_t input_data_block_count = prev_op_state->data_block_array_.size();

```

[↑ Back to docs](physical_update_impl_cpp_docs.md)

### `size_t`

```
    OperatorState *prev_op_state = operator_state->prev_op_state_;
    size_t input_data_block_count = prev_op_state->data_block_array_.size();

```

[↑ Back to docs](physical_update_impl_cpp_docs.md)

### `sizeof`

```
                row_ids.resize(column_vector->Size());
                std::memcpy(row_ids.data(), column_vector->data(), column_vector->Size() * size...
```

[↑ Back to docs](physical_update_impl_cpp_docs.md)

### `software`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](physical_update_impl_cpp_docs.md)

### `specific`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](physical_update_impl_cpp_docs.md)

### `static_cast`

```

            UpdateOperatorState *update_operator_state = static_cast<UpdateOperatorState *>(operator_state);
            ++update_operator_state->cou...
```

[↑ Back to docs](physical_update_impl_cpp_docs.md)

### `status`

```
import :infinity_context;
import :status;
import :new_txn;
```

[↑ Back to docs](physical_update_impl_cpp_docs.md)

### `status_`

```
    if (storage_mode != StorageMode::kWritable) {
        operator_state->status_ = Status::InvalidNodeRole("Attempt to write on non-writable node");
...
```

[↑ Back to docs](physical_update_impl_cpp_docs.md)

### `std`

```

import std;

```

[↑ Back to docs](physical_update_impl_cpp_docs.md)

### `storage`

```
bool PhysicalUpdate::Execute(QueryContext *query_context, OperatorState *operator_state) {
    StorageMode storage_mode = InfinityContext::instance()....
```

[↑ Back to docs](physical_update_impl_cpp_docs.md)

### `storage_mode`

```
bool PhysicalUpdate::Execute(QueryContext *query_context, OperatorState *operator_state) {
    StorageMode storage_mode = InfinityContext::instance()....
```

[↑ Back to docs](physical_update_impl_cpp_docs.md)

### `sum_`

```
            ++update_operator_state->count_;
            update_operator_state->sum_ += row_ids.size();
        }
```

[↑ Back to docs](physical_update_impl_cpp_docs.md)


## T

### `Type`

```
        for (size_t i = 0; i < input_data_block_ptr->column_count(); i++) {
            if (auto &column_vector = input_data_block_ptr->column_vectors...
```

[↑ Back to docs](physical_update_impl_cpp_docs.md)

### `table_info_`

```

            Status status = new_txn->Update(*table_info_->db_name_, *table_info_->table_name_, output_data_block, row_ids);
            if (!status.o...
```

[↑ Back to docs](physical_update_impl_cpp_docs.md)

### `table_name_`

```

            Status status = new_txn->Update(*table_info_->db_name_, *table_info_->table_name_, output_data_block, row_ids);
            if (!status.o...
```

[↑ Back to docs](physical_update_impl_cpp_docs.md)

### `the`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](physical_update_impl_cpp_docs.md)

### `this`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](physical_update_impl_cpp_docs.md)

### `true`

```
        operator_state->SetComplete();
        return true;
    }
```

[↑ Back to docs](physical_update_impl_cpp_docs.md)

### `txn_state`

```
import :new_txn;
import :txn_state;

```

[↑ Back to docs](physical_update_impl_cpp_docs.md)

### `type`

```
import :physical_operator;
import :physical_operator_type;
import :query_context;
```

[↑ Back to docs](physical_update_impl_cpp_docs.md)


## U

### `Uninitialized`

```
    if (storage_mode == StorageMode::kUnInitialized) {
        UnrecoverableError("Uninitialized storage mode");
    }
```

[↑ Back to docs](physical_update_impl_cpp_docs.md)

### `Unless`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](physical_update_impl_cpp_docs.md)

### `UnrecoverableError`

```
    if (storage_mode == StorageMode::kUnInitialized) {
        UnrecoverableError("Uninitialized storage mode");
    }
```

[↑ Back to docs](physical_update_impl_cpp_docs.md)

### `Update`

```

void PhysicalUpdate::Init(QueryContext *query_context) {}

```

[↑ Back to docs](physical_update_impl_cpp_docs.md)

### `UpdateOperatorState`

```

            UpdateOperatorState *update_operator_state = static_cast<UpdateOperatorState *>(operator_state);
            ++update_operator_state->cou...
```

[↑ Back to docs](physical_update_impl_cpp_docs.md)

### `under`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](physical_update_impl_cpp_docs.md)

### `update_operator_state`

```

            UpdateOperatorState *update_operator_state = static_cast<UpdateOperatorState *>(operator_state);
            ++update_operator_state->cou...
```

[↑ Back to docs](physical_update_impl_cpp_docs.md)

### `use`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](physical_update_impl_cpp_docs.md)


## V

### `Value`

```
                        }
                        Value value = output_column_vector->GetValueByIndex(0);
                        size_t row_count = i...
```

[↑ Back to docs](physical_update_impl_cpp_docs.md)

### `Version`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](physical_update_impl_cpp_docs.md)

### `value`

```
import :base_expression;
import :value;
import :wal_manager;
```

[↑ Back to docs](physical_update_impl_cpp_docs.md)

### `vector`

```
import :data_block;
import :column_vector;
import :expression_evaluator;
```

[↑ Back to docs](physical_update_impl_cpp_docs.md)

### `void`

```

void PhysicalUpdate::Init(QueryContext *query_context) {}

```

[↑ Back to docs](physical_update_impl_cpp_docs.md)


## W

### `WARRANTIES`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](physical_update_impl_cpp_docs.md)

### `WITHOUT`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](physical_update_impl_cpp_docs.md)

### `wal_manager`

```
import :value;
import :wal_manager;
import :infinity_context;
```

[↑ Back to docs](physical_update_impl_cpp_docs.md)

### `with`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](physical_update_impl_cpp_docs.md)

### `writable`

```
    if (storage_mode != StorageMode::kWritable) {
        operator_state->status_ = Status::InvalidNodeRole("Attempt to write on non-writable node");
...
```

[↑ Back to docs](physical_update_impl_cpp_docs.md)

### `write`

```
    if (storage_mode != StorageMode::kWritable) {
        operator_state->status_ = Status::InvalidNodeRole("Attempt to write on non-writable node");
...
```

[↑ Back to docs](physical_update_impl_cpp_docs.md)

### `writing`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](physical_update_impl_cpp_docs.md)

### `www`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](physical_update_impl_cpp_docs.md)


## Y

### `You`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](physical_update_impl_cpp_docs.md)

### `you`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](physical_update_impl_cpp_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
