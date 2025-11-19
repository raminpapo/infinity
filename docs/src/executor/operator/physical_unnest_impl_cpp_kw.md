# Keywords Index: physical_unnest_impl.cpp

**Source:** `src/executor/operator/physical_unnest_impl.cpp`
**Total Keywords:** 204

---


## A

### `ANY`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](physical_unnest_impl_cpp_docs.md)

### `All`

```
// Copyright(C) 2024 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](physical_unnest_impl_cpp_docs.md)

### `Apache`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](physical_unnest_impl_cpp_docs.md)

### `AppendScaleToColumnVector`

```

void AppendScaleToColumnVector(const ColumnVector &input_col, size_t write_size, size_t written, ColumnVector &cur_col) {
    for (size_t i = 0; i < ...
```

[↑ Back to docs](physical_unnest_impl_cpp_docs.md)

### `AppendUnnestArray`

```
                while (true) {
                    bool complete = cur_col->AppendUnnestArray(*unnest_col, row_idx, written);
                    if (...
```

[↑ Back to docs](physical_unnest_impl_cpp_docs.md)

### `AppendWith`

```
    for (size_t i = 0; i < write_size; ++i) {
        cur_col.AppendWith(input_col, written, 1);
    }
```

[↑ Back to docs](physical_unnest_impl_cpp_docs.md)

### `ArrayInfo`

```
    size_t unnest_idx = GetUnnestIdx();
    (*result)[unnest_idx] = std::make_shared<DataType>(static_cast<ArrayInfo *>((*result)[unnest_idx]->type_in...
```

[↑ Back to docs](physical_unnest_impl_cpp_docs.md)

### `agreed`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](physical_unnest_impl_cpp_docs.md)

### `and`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](physical_unnest_impl_cpp_docs.md)

### `apache`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](physical_unnest_impl_cpp_docs.md)

### `applicable`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](physical_unnest_impl_cpp_docs.md)

### `arguments`

```
    auto *unnest_expr = static_cast<UnnestExpression *>(expression_list_[0].get());
    if (unnest_expr->arguments().size() != 1 || unnest_expr->argum...
```

[↑ Back to docs](physical_unnest_impl_cpp_docs.md)

### `array_info`

```
import logical_type;
import array_info;

```

[↑ Back to docs](physical_unnest_impl_cpp_docs.md)

### `array_length`

```
        u16 row_count = input_data_block->row_count();
        std::vector<size_t> array_lengths;
        {
```

[↑ Back to docs](physical_unnest_impl_cpp_docs.md)

### `array_lengths`

```
        u16 row_count = input_data_block->row_count();
        std::vector<size_t> array_lengths;
        {
```

[↑ Back to docs](physical_unnest_impl_cpp_docs.md)

### `auto`

```
    for (size_t col_idx = 0; col_idx < output_datas.size(); ++col_idx) {
        const auto &output_column_vector = output_datas[col_idx];
        if ...
```

[↑ Back to docs](physical_unnest_impl_cpp_docs.md)


## B

### `BASIS`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](physical_unnest_impl_cpp_docs.md)

### `back`

```
    for (size_t block_i = 0; block_i < size_t(block_count); ++block_i) {
        data_blocks.emplace_back(DataBlock::MakeUniquePtr());
        DataBlo...
```

[↑ Back to docs](physical_unnest_impl_cpp_docs.md)

### `block_count`

```
std::vector<std::unique_ptr<DataBlock>> MakeDataBlocks(const std::vector<std::vector<std::shared_ptr<ColumnVector>>> &output_datas) {
    int block_co...
```

[↑ Back to docs](physical_unnest_impl_cpp_docs.md)

### `block_i`

```
    data_blocks.reserve(block_count);
    for (size_t block_i = 0; block_i < size_t(block_count); ++block_i) {
        data_blocks.emplace_back(DataBl...
```

[↑ Back to docs](physical_unnest_impl_cpp_docs.md)

### `bool`

```

bool PhysicalUnnest::Execute(QueryContext *, OperatorState *operator_state) {
    OperatorState *prev_op_state = operator_state->prev_op_state_;
```

[↑ Back to docs](physical_unnest_impl_cpp_docs.md)

### `break`

```
                        array_lengths.push_back(written);
                        break;
                    }
```

[↑ Back to docs](physical_unnest_impl_cpp_docs.md)

### `but`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](physical_unnest_impl_cpp_docs.md)


## C

### `CONDITIONS`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](physical_unnest_impl_cpp_docs.md)

### `Column`

```

void AppendScaleToColumnVector(const ColumnVector &input_col, size_t write_size, size_t written, ColumnVector &cur_col) {
    for (size_t i = 0; i < ...
```

[↑ Back to docs](physical_unnest_impl_cpp_docs.md)

### `ColumnVector`

```

void AppendScaleToColumnVector(const ColumnVector &input_col, size_t write_size, size_t written, ColumnVector &cur_col) {
    for (size_t i = 0; i < ...
```

[↑ Back to docs](physical_unnest_impl_cpp_docs.md)

### `Complete`

```

        if (prev_op_state->Complete()) {
            prev_op_state->data_block_array_.clear();
```

[↑ Back to docs](physical_unnest_impl_cpp_docs.md)

### `Copyright`

```
// Copyright(C) 2024 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](physical_unnest_impl_cpp_docs.md)

### `capacity`

```

                    if (cur_col->capacity() == cur_col->Size()) {
                        auto new_col = ColumnVector::Make(output_types[unnest_idx])...
```

[↑ Back to docs](physical_unnest_impl_cpp_docs.md)

### `clear`

```
        if (prev_op_state->Complete()) {
            prev_op_state->data_block_array_.clear();
            operator_state->SetComplete();
```

[↑ Back to docs](physical_unnest_impl_cpp_docs.md)

### `col`

```
import :infinity_exception;
import :column_vector;
import :status;
```

[↑ Back to docs](physical_unnest_impl_cpp_docs.md)

### `col_idx`

```
    int block_count = -1;
    for (size_t col_idx = 0; col_idx < output_datas.size(); ++col_idx) {
        const auto &output_column_vector = output_d...
```

[↑ Back to docs](physical_unnest_impl_cpp_docs.md)

### `column`

```
import :infinity_exception;
import :column_vector;
import :status;
```

[↑ Back to docs](physical_unnest_impl_cpp_docs.md)

### `column_index`

```
    auto *unnest_ref_expr = static_cast<ReferenceExpression *>(unnest_expr->arguments()[0].get());
    size_t unnest_idx = unnest_ref_expr->column_ind...
```

[↑ Back to docs](physical_unnest_impl_cpp_docs.md)

### `column_vector`

```
import :infinity_exception;
import :column_vector;
import :status;
```

[↑ Back to docs](physical_unnest_impl_cpp_docs.md)

### `column_vectors`

```
        {
            const auto &unnest_col = input_data_block->column_vectors[unnest_idx];
            auto &output_cols = output_datas[unnest_idx];
```

[↑ Back to docs](physical_unnest_impl_cpp_docs.md)

### `complete`

```
                while (true) {
                    bool complete = cur_col->AppendUnnestArray(*unnest_col, row_idx, written);
                    if (...
```

[↑ Back to docs](physical_unnest_impl_cpp_docs.md)

### `compliance`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](physical_unnest_impl_cpp_docs.md)

### `const`

```

void AppendScaleToColumnVector(const ColumnVector &input_col, size_t write_size, size_t written, ColumnVector &cur_col) {
    for (size_t i = 0; i < ...
```

[↑ Back to docs](physical_unnest_impl_cpp_docs.md)

### `continue`

```
            if (col_idx == unnest_idx) {
                continue;
            }
```

[↑ Back to docs](physical_unnest_impl_cpp_docs.md)

### `copy`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](physical_unnest_impl_cpp_docs.md)

### `count`

```
std::vector<std::unique_ptr<DataBlock>> MakeDataBlocks(const std::vector<std::vector<std::shared_ptr<ColumnVector>>> &output_datas) {
    int block_co...
```

[↑ Back to docs](physical_unnest_impl_cpp_docs.md)

### `cur_col`

```

void AppendScaleToColumnVector(const ColumnVector &input_col, size_t write_size, size_t written, ColumnVector &cur_col) {
    for (size_t i = 0; i < ...
```

[↑ Back to docs](physical_unnest_impl_cpp_docs.md)


## D

### `DataBlock`

```

std::vector<std::unique_ptr<DataBlock>> MakeDataBlocks(const std::vector<std::vector<std::shared_ptr<ColumnVector>>> &output_datas) {
    int block_c...
```

[↑ Back to docs](physical_unnest_impl_cpp_docs.md)

### `DataType`

```

    std::vector<std::shared_ptr<DataType>> output_types = *this->GetOutputTypes();
    std::vector<std::shared_ptr<DataType>> input_types = input_dat...
```

[↑ Back to docs](physical_unnest_impl_cpp_docs.md)

### `data_block`

```
import :expression_selector;
import :data_block;
import :logger;
```

[↑ Back to docs](physical_unnest_impl_cpp_docs.md)

### `data_block_array_`

```
    auto *unnest_op_state = static_cast<UnnestOperatorState *>(operator_state);
    const auto &input_data_blocks = prev_op_state->data_block_array_;

```

[↑ Back to docs](physical_unnest_impl_cpp_docs.md)

### `data_blocks`

```
    }
    std::vector<std::unique_ptr<DataBlock>> data_blocks;
    data_blocks.reserve(block_count);
```

[↑ Back to docs](physical_unnest_impl_cpp_docs.md)

### `data_table`

```
import :table_def;
import :data_table;
import :physical_operator_type;
```

[↑ Back to docs](physical_unnest_impl_cpp_docs.md)

### `data_type`

```

import data_type;
import logical_type;
```

[↑ Back to docs](physical_unnest_impl_cpp_docs.md)

### `distributed`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](physical_unnest_impl_cpp_docs.md)


## E

### `ElemType`

```
    size_t unnest_idx = GetUnnestIdx();
    (*result)[unnest_idx] = std::make_shared<DataType>(static_cast<ArrayInfo *>((*result)[unnest_idx]->type_in...
```

[↑ Back to docs](physical_unnest_impl_cpp_docs.md)

### `Execute`

```

bool PhysicalUnnest::Execute(QueryContext *, OperatorState *operator_state) {
    OperatorState *prev_op_state = operator_state->prev_op_state_;
```

[↑ Back to docs](physical_unnest_impl_cpp_docs.md)

### `ExpressionType`

```
    auto *unnest_expr = static_cast<UnnestExpression *>(expression_list_[0].get());
    if (unnest_expr->arguments().size() != 1 || unnest_expr->argum...
```

[↑ Back to docs](physical_unnest_impl_cpp_docs.md)

### `either`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](physical_unnest_impl_cpp_docs.md)

### `else`

```
            block_count = output_column_vector.size();
        } else if (block_count != int(output_column_vector.size())) {
            Unrecoverable...
```

[↑ Back to docs](physical_unnest_impl_cpp_docs.md)

### `emplace_back`

```
    for (size_t block_i = 0; block_i < size_t(block_count); ++block_i) {
        data_blocks.emplace_back(DataBlock::MakeUniquePtr());
        DataBlo...
```

[↑ Back to docs](physical_unnest_impl_cpp_docs.md)

### `empty`

```

    if (input_data_blocks.empty()) {
        unnest_op_state->data_block_array_.emplace_back(DataBlock::MakeUniquePtr());
```

[↑ Back to docs](physical_unnest_impl_cpp_docs.md)

### `except`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](physical_unnest_impl_cpp_docs.md)

### `express`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](physical_unnest_impl_cpp_docs.md)

### `expression`

```
import :operator_state;
import :expression_state;
import :expression_selector;
```

[↑ Back to docs](physical_unnest_impl_cpp_docs.md)

### `expression_list_`

```
size_t PhysicalUnnest::GetUnnestIdx() const {
    if (expression_list_.size() != 1) {
        RecoverableError(Status::SyntaxError(fmt::format("UNNEST...
```

[↑ Back to docs](physical_unnest_impl_cpp_docs.md)

### `expression_selector`

```
import :expression_state;
import :expression_selector;
import :data_block;
```

[↑ Back to docs](physical_unnest_impl_cpp_docs.md)

### `expression_state`

```
import :operator_state;
import :expression_state;
import :expression_selector;
```

[↑ Back to docs](physical_unnest_impl_cpp_docs.md)

### `expression_type`

```
import :reference_expression;
import :expression_type;

```

[↑ Back to docs](physical_unnest_impl_cpp_docs.md)


## F

### `Finalize`

```
        }
        output_ptr->Finalize();
    }
```

[↑ Back to docs](physical_unnest_impl_cpp_docs.md)

### `file`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](physical_unnest_impl_cpp_docs.md)

### `fmt`

```
    if (expression_list_.size() != 1) {
        RecoverableError(Status::SyntaxError(fmt::format("UNNEST only supports one expression, but got {}", ex...
```

[↑ Back to docs](physical_unnest_impl_cpp_docs.md)

### `for`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](physical_unnest_impl_cpp_docs.md)

### `format`

```
    if (expression_list_.size() != 1) {
        RecoverableError(Status::SyntaxError(fmt::format("UNNEST only supports one expression, but got {}", ex...
```

[↑ Back to docs](physical_unnest_impl_cpp_docs.md)


## G

### `GetOutputNames`

```

std::shared_ptr<std::vector<std::string>> PhysicalUnnest::GetOutputNames() const {
    auto ret = PhysicalCommonFunctionUsingLoadMeta::GetOutputNames...
```

[↑ Back to docs](physical_unnest_impl_cpp_docs.md)

### `GetOutputTypes`

```
        DataBlock *output_ptr = unnest_op_state->data_block_array_.back().get();
        output_ptr->Init(*GetOutputTypes());

```

[↑ Back to docs](physical_unnest_impl_cpp_docs.md)

### `GetUnnestIdx`

```

    size_t unnest_idx = GetUnnestIdx();

```

[↑ Back to docs](physical_unnest_impl_cpp_docs.md)

### `get`

```
        data_blocks.emplace_back(DataBlock::MakeUniquePtr());
        DataBlock *output_ptr = data_blocks.back().get();
        for (size_t col_idx = ...
```

[↑ Back to docs](physical_unnest_impl_cpp_docs.md)

### `got`

```
    if (expression_list_.size() != 1) {
        RecoverableError(Status::SyntaxError(fmt::format("UNNEST only supports one expression, but got {}", ex...
```

[↑ Back to docs](physical_unnest_impl_cpp_docs.md)

### `governing`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](physical_unnest_impl_cpp_docs.md)


## H

### `https`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](physical_unnest_impl_cpp_docs.md)


## I

### `Inc`

```
// Copyright(C) 2024 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](physical_unnest_impl_cpp_docs.md)

### `InfiniFlow`

```
// Copyright(C) 2024 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](physical_unnest_impl_cpp_docs.md)

### `Init`

```

void PhysicalUnnest::Init(QueryContext *query_context) {}

```

[↑ Back to docs](physical_unnest_impl_cpp_docs.md)

### `Initialize`

```
                auto col = ColumnVector::Make(output_types[unnest_idx]);
                col->Initialize();
                output_cols.push_back(std:...
```

[↑ Back to docs](physical_unnest_impl_cpp_docs.md)

### `InsertVector`

```
            std::shared_ptr<ColumnVector> vec = output_datas[col_idx][block_i];
            output_ptr->InsertVector(vec, col_idx);
        }
```

[↑ Back to docs](physical_unnest_impl_cpp_docs.md)

### `impl`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](physical_unnest_impl_cpp_docs.md)

### `implied`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](physical_unnest_impl_cpp_docs.md)

### `import`

```

import :physical_unnest;
import :query_context;
```

[↑ Back to docs](physical_unnest_impl_cpp_docs.md)

### `infinity`

```

module infinity_core:physical_unnest.impl;

```

[↑ Back to docs](physical_unnest_impl_cpp_docs.md)

### `infinity_core`

```

module infinity_core:physical_unnest.impl;

```

[↑ Back to docs](physical_unnest_impl_cpp_docs.md)

### `infinity_exception`

```
import :logger;
import :infinity_exception;
import :column_vector;
```

[↑ Back to docs](physical_unnest_impl_cpp_docs.md)

### `input_col`

```

void AppendScaleToColumnVector(const ColumnVector &input_col, size_t write_size, size_t written, ColumnVector &cur_col) {
    for (size_t i = 0; i < ...
```

[↑ Back to docs](physical_unnest_impl_cpp_docs.md)

### `input_data_block`

```
    auto *unnest_op_state = static_cast<UnnestOperatorState *>(operator_state);
    const auto &input_data_blocks = prev_op_state->data_block_array_;

```

[↑ Back to docs](physical_unnest_impl_cpp_docs.md)

### `input_data_blocks`

```
    auto *unnest_op_state = static_cast<UnnestOperatorState *>(operator_state);
    const auto &input_data_blocks = prev_op_state->data_block_array_;

```

[↑ Back to docs](physical_unnest_impl_cpp_docs.md)

### `input_offset`

```
            ColumnVector *cur_col = output_cols.back().get();
            size_t input_offset = 0;
            for (size_t array_length : array_length...
```

[↑ Back to docs](physical_unnest_impl_cpp_docs.md)

### `input_types`

```
    std::vector<std::shared_ptr<DataType>> output_types = *this->GetOutputTypes();
    std::vector<std::shared_ptr<DataType>> input_types = input_data...
```

[↑ Back to docs](physical_unnest_impl_cpp_docs.md)

### `int`

```
std::vector<std::unique_ptr<DataBlock>> MakeDataBlocks(const std::vector<std::vector<std::shared_ptr<ColumnVector>>> &output_datas) {
    int block_co...
```

[↑ Back to docs](physical_unnest_impl_cpp_docs.md)


## K

### `KIND`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](physical_unnest_impl_cpp_docs.md)


## L

### `LICENSE`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](physical_unnest_impl_cpp_docs.md)

### `License`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](physical_unnest_impl_cpp_docs.md)

### `Licensed`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](physical_unnest_impl_cpp_docs.md)

### `language`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](physical_unnest_impl_cpp_docs.md)

### `last_col`

```
    for (auto &output_column_vector : output_datas) {
        if (auto &last_col = output_column_vector.back(); last_col->Size() == 0) {
            o...
```

[↑ Back to docs](physical_unnest_impl_cpp_docs.md)

### `law`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](physical_unnest_impl_cpp_docs.md)

### `licenses`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](physical_unnest_impl_cpp_docs.md)

### `limitations`

```
// See the License for the specific language governing permissions and
// limitations under the License.

```

[↑ Back to docs](physical_unnest_impl_cpp_docs.md)

### `logger`

```
import :data_block;
import :logger;
import :infinity_exception;
```

[↑ Back to docs](physical_unnest_impl_cpp_docs.md)

### `logical_type`

```
import data_type;
import logical_type;
import array_info;
```

[↑ Back to docs](physical_unnest_impl_cpp_docs.md)


## M

### `Make`

```

std::vector<std::unique_ptr<DataBlock>> MakeDataBlocks(const std::vector<std::vector<std::shared_ptr<ColumnVector>>> &output_datas) {
    int block_c...
```

[↑ Back to docs](physical_unnest_impl_cpp_docs.md)

### `MakeDataBlocks`

```

std::vector<std::unique_ptr<DataBlock>> MakeDataBlocks(const std::vector<std::vector<std::shared_ptr<ColumnVector>>> &output_datas) {
    int block_c...
```

[↑ Back to docs](physical_unnest_impl_cpp_docs.md)

### `MakeUniquePtr`

```
    for (size_t block_i = 0; block_i < size_t(block_count); ++block_i) {
        data_blocks.emplace_back(DataBlock::MakeUniquePtr());
        DataBlo...
```

[↑ Back to docs](physical_unnest_impl_cpp_docs.md)

### `make_shared`

```
    size_t unnest_idx = GetUnnestIdx();
    (*result)[unnest_idx] = std::make_shared<DataType>(static_cast<ArrayInfo *>((*result)[unnest_idx]->type_in...
```

[↑ Back to docs](physical_unnest_impl_cpp_docs.md)

### `may`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](physical_unnest_impl_cpp_docs.md)

### `min`

```
                while (written < array_length) {
                    size_t write_size = std::min(array_length - written, cur_col->capacity() - cur_co...
```

[↑ Back to docs](physical_unnest_impl_cpp_docs.md)

### `mismatch`

```
        } else if (block_count != int(output_column_vector.size())) {
            UnrecoverableError("Column count mismatch.");
        }
```

[↑ Back to docs](physical_unnest_impl_cpp_docs.md)

### `module`

```

module infinity_core:physical_unnest.impl;

```

[↑ Back to docs](physical_unnest_impl_cpp_docs.md)

### `move`

```
                col->Initialize();
                output_cols.push_back(std::move(col));
            }
```

[↑ Back to docs](physical_unnest_impl_cpp_docs.md)


## N

### `namespace`

```

namespace infinity {

```

[↑ Back to docs](physical_unnest_impl_cpp_docs.md)

### `new_col`

```
                    if (cur_col->capacity() == cur_col->Size()) {
                        auto new_col = ColumnVector::Make(output_types[unnest_idx]);...
```

[↑ Back to docs](physical_unnest_impl_cpp_docs.md)

### `not`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](physical_unnest_impl_cpp_docs.md)


## O

### `OperatorState`

```

bool PhysicalUnnest::Execute(QueryContext *, OperatorState *operator_state) {
    OperatorState *prev_op_state = operator_state->prev_op_state_;
```

[↑ Back to docs](physical_unnest_impl_cpp_docs.md)

### `obtain`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](physical_unnest_impl_cpp_docs.md)

### `one`

```
    if (expression_list_.size() != 1) {
        RecoverableError(Status::SyntaxError(fmt::format("UNNEST only supports one expression, but got {}", ex...
```

[↑ Back to docs](physical_unnest_impl_cpp_docs.md)

### `only`

```
    if (expression_list_.size() != 1) {
        RecoverableError(Status::SyntaxError(fmt::format("UNNEST only supports one expression, but got {}", ex...
```

[↑ Back to docs](physical_unnest_impl_cpp_docs.md)

### `operator_state`

```
import :physical_operator_type;
import :operator_state;
import :expression_state;
```

[↑ Back to docs](physical_unnest_impl_cpp_docs.md)

### `org`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](physical_unnest_impl_cpp_docs.md)

### `output_cols`

```
            const auto &unnest_col = input_data_block->column_vectors[unnest_idx];
            auto &output_cols = output_datas[unnest_idx];
         ...
```

[↑ Back to docs](physical_unnest_impl_cpp_docs.md)

### `output_column_vector`

```
    for (size_t col_idx = 0; col_idx < output_datas.size(); ++col_idx) {
        const auto &output_column_vector = output_datas[col_idx];
        if ...
```

[↑ Back to docs](physical_unnest_impl_cpp_docs.md)

### `output_datas`

```

std::vector<std::unique_ptr<DataBlock>> MakeDataBlocks(const std::vector<std::vector<std::shared_ptr<ColumnVector>>> &output_datas) {
    int block_c...
```

[↑ Back to docs](physical_unnest_impl_cpp_docs.md)

### `output_ptr`

```
        data_blocks.emplace_back(DataBlock::MakeUniquePtr());
        DataBlock *output_ptr = data_blocks.back().get();
        for (size_t col_idx = ...
```

[↑ Back to docs](physical_unnest_impl_cpp_docs.md)

### `output_types`

```

    std::vector<std::shared_ptr<DataType>> output_types = *this->GetOutputTypes();
    std::vector<std::shared_ptr<DataType>> input_types = input_dat...
```

[↑ Back to docs](physical_unnest_impl_cpp_docs.md)


## P

### `PhysicalCommonFunctionUsingLoadMeta`

```
std::shared_ptr<std::vector<std::string>> PhysicalUnnest::GetOutputNames() const {
    auto ret = PhysicalCommonFunctionUsingLoadMeta::GetOutputNames(...
```

[↑ Back to docs](physical_unnest_impl_cpp_docs.md)

### `PhysicalUnnest`

```

void PhysicalUnnest::Init(QueryContext *query_context) {}

```

[↑ Back to docs](physical_unnest_impl_cpp_docs.md)

### `permissions`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](physical_unnest_impl_cpp_docs.md)

### `physical_operator_type`

```
import :data_table;
import :physical_operator_type;
import :operator_state;
```

[↑ Back to docs](physical_unnest_impl_cpp_docs.md)

### `physical_unnest`

```

module infinity_core:physical_unnest.impl;

```

[↑ Back to docs](physical_unnest_impl_cpp_docs.md)

### `pop_back`

```
        if (auto &last_col = output_column_vector.back(); last_col->Size() == 0) {
            output_column_vector.pop_back();
        }
```

[↑ Back to docs](physical_unnest_impl_cpp_docs.md)

### `prev_op_state`

```
bool PhysicalUnnest::Execute(QueryContext *, OperatorState *operator_state) {
    OperatorState *prev_op_state = operator_state->prev_op_state_;
    a...
```

[↑ Back to docs](physical_unnest_impl_cpp_docs.md)

### `prev_op_state_`

```
bool PhysicalUnnest::Execute(QueryContext *, OperatorState *operator_state) {
    OperatorState *prev_op_state = operator_state->prev_op_state_;
    a...
```

[↑ Back to docs](physical_unnest_impl_cpp_docs.md)

### `push_back`

```
                col->Initialize();
                output_cols.push_back(std::move(col));
            }
```

[↑ Back to docs](physical_unnest_impl_cpp_docs.md)


## Q

### `QueryContext`

```

void PhysicalUnnest::Init(QueryContext *query_context) {}

```

[↑ Back to docs](physical_unnest_impl_cpp_docs.md)

### `query_context`

```
import :physical_unnest;
import :query_context;
import :table_def;
```

[↑ Back to docs](physical_unnest_impl_cpp_docs.md)


## R

### `RecoverableError`

```
    if (expression_list_.size() != 1) {
        RecoverableError(Status::SyntaxError(fmt::format("UNNEST only supports one expression, but got {}", ex...
```

[↑ Back to docs](physical_unnest_impl_cpp_docs.md)

### `ReferenceExpression`

```
    }
    auto *unnest_ref_expr = static_cast<ReferenceExpression *>(unnest_expr->arguments()[0].get());
    size_t unnest_idx = unnest_ref_expr->colu...
```

[↑ Back to docs](physical_unnest_impl_cpp_docs.md)

### `reference`

```
import :unnest_expression;
import :reference_expression;
import :expression_type;
```

[↑ Back to docs](physical_unnest_impl_cpp_docs.md)

### `reference_expression`

```
import :unnest_expression;
import :reference_expression;
import :expression_type;
```

[↑ Back to docs](physical_unnest_impl_cpp_docs.md)

### `required`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](physical_unnest_impl_cpp_docs.md)

### `reserve`

```
// Copyright(C) 2024 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](physical_unnest_impl_cpp_docs.md)

### `reserved`

```
// Copyright(C) 2024 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](physical_unnest_impl_cpp_docs.md)

### `result`

```
std::shared_ptr<std::vector<std::shared_ptr<DataType>>> PhysicalUnnest::GetOutputTypes() const {
    std::shared_ptr<std::vector<std::shared_ptr<DataT...
```

[↑ Back to docs](physical_unnest_impl_cpp_docs.md)

### `ret`

```
    }
    return data_blocks;
}
```

[↑ Back to docs](physical_unnest_impl_cpp_docs.md)

### `return`

```
    }
    return data_blocks;
}
```

[↑ Back to docs](physical_unnest_impl_cpp_docs.md)

### `rights`

```
// Copyright(C) 2024 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](physical_unnest_impl_cpp_docs.md)

### `row_count`

```
    for (const auto &input_data_block : input_data_blocks) {
        u16 row_count = input_data_block->row_count();
        std::vector<size_t> array_...
```

[↑ Back to docs](physical_unnest_impl_cpp_docs.md)

### `row_idx`

```

            for (u16 row_idx = 0; row_idx < row_count; ++row_idx) {
                size_t written = 0;
```

[↑ Back to docs](physical_unnest_impl_cpp_docs.md)


## S

### `See`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](physical_unnest_impl_cpp_docs.md)

### `SetComplete`

```
            prev_op_state->data_block_array_.clear();
            operator_state->SetComplete();
        }
```

[↑ Back to docs](physical_unnest_impl_cpp_docs.md)

### `Size`

```

                    if (cur_col->capacity() == cur_col->Size()) {
                        auto new_col = ColumnVector::Make(output_types[unnest_idx])...
```

[↑ Back to docs](physical_unnest_impl_cpp_docs.md)

### `Status`

```
    if (expression_list_.size() != 1) {
        RecoverableError(Status::SyntaxError(fmt::format("UNNEST only supports one expression, but got {}", ex...
```

[↑ Back to docs](physical_unnest_impl_cpp_docs.md)

### `SyntaxError`

```
    if (expression_list_.size() != 1) {
        RecoverableError(Status::SyntaxError(fmt::format("UNNEST only supports one expression, but got {}", ex...
```

[↑ Back to docs](physical_unnest_impl_cpp_docs.md)

### `shared_ptr`

```

std::vector<std::unique_ptr<DataBlock>> MakeDataBlocks(const std::vector<std::vector<std::shared_ptr<ColumnVector>>> &output_datas) {
    int block_c...
```

[↑ Back to docs](physical_unnest_impl_cpp_docs.md)

### `size`

```

void AppendScaleToColumnVector(const ColumnVector &input_col, size_t write_size, size_t written, ColumnVector &cur_col) {
    for (size_t i = 0; i < ...
```

[↑ Back to docs](physical_unnest_impl_cpp_docs.md)

### `size_t`

```

void AppendScaleToColumnVector(const ColumnVector &input_col, size_t write_size, size_t written, ColumnVector &cur_col) {
    for (size_t i = 0; i < ...
```

[↑ Back to docs](physical_unnest_impl_cpp_docs.md)

### `software`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](physical_unnest_impl_cpp_docs.md)

### `specific`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](physical_unnest_impl_cpp_docs.md)

### `static_cast`

```
    OperatorState *prev_op_state = operator_state->prev_op_state_;
    auto *unnest_op_state = static_cast<UnnestOperatorState *>(operator_state);
   ...
```

[↑ Back to docs](physical_unnest_impl_cpp_docs.md)

### `status`

```
import :column_vector;
import :status;
import :unnest_expression;
```

[↑ Back to docs](physical_unnest_impl_cpp_docs.md)

### `std`

```

import std;
import third_party;
```

[↑ Back to docs](physical_unnest_impl_cpp_docs.md)

### `string`

```

std::shared_ptr<std::vector<std::string>> PhysicalUnnest::GetOutputNames() const {
    auto ret = PhysicalCommonFunctionUsingLoadMeta::GetOutputNames...
```

[↑ Back to docs](physical_unnest_impl_cpp_docs.md)

### `supports`

```
    if (expression_list_.size() != 1) {
        RecoverableError(Status::SyntaxError(fmt::format("UNNEST only supports one expression, but got {}", ex...
```

[↑ Back to docs](physical_unnest_impl_cpp_docs.md)


## T

### `table_def`

```
import :query_context;
import :table_def;
import :data_table;
```

[↑ Back to docs](physical_unnest_impl_cpp_docs.md)

### `the`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](physical_unnest_impl_cpp_docs.md)

### `third_party`

```
import std;
import third_party;

```

[↑ Back to docs](physical_unnest_impl_cpp_docs.md)

### `this`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](physical_unnest_impl_cpp_docs.md)

### `true`

```
        }
        return true;
    }
```

[↑ Back to docs](physical_unnest_impl_cpp_docs.md)

### `type`

```
import :data_table;
import :physical_operator_type;
import :operator_state;
```

[↑ Back to docs](physical_unnest_impl_cpp_docs.md)

### `type_info`

```
    size_t unnest_idx = GetUnnestIdx();
    (*result)[unnest_idx] = std::make_shared<DataType>(static_cast<ArrayInfo *>((*result)[unnest_idx]->type_in...
```

[↑ Back to docs](physical_unnest_impl_cpp_docs.md)

### `types`

```

    std::vector<std::shared_ptr<DataType>> output_types = *this->GetOutputTypes();
    std::vector<std::shared_ptr<DataType>> input_types = input_dat...
```

[↑ Back to docs](physical_unnest_impl_cpp_docs.md)


## U

### `UNNEST`

```
    if (expression_list_.size() != 1) {
        RecoverableError(Status::SyntaxError(fmt::format("UNNEST only supports one expression, but got {}", ex...
```

[↑ Back to docs](physical_unnest_impl_cpp_docs.md)

### `Unless`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](physical_unnest_impl_cpp_docs.md)

### `UnnestExpression`

```
    }
    auto *unnest_expr = static_cast<UnnestExpression *>(expression_list_[0].get());
    if (unnest_expr->arguments().size() != 1 || unnest_expr-...
```

[↑ Back to docs](physical_unnest_impl_cpp_docs.md)

### `UnnestOperatorState`

```
    OperatorState *prev_op_state = operator_state->prev_op_state_;
    auto *unnest_op_state = static_cast<UnnestOperatorState *>(operator_state);
   ...
```

[↑ Back to docs](physical_unnest_impl_cpp_docs.md)

### `UnrecoverableError`

```
        } else if (block_count != int(output_column_vector.size())) {
            UnrecoverableError("Column count mismatch.");
        }
```

[↑ Back to docs](physical_unnest_impl_cpp_docs.md)

### `u16`

```
    for (const auto &input_data_block : input_data_blocks) {
        u16 row_count = input_data_block->row_count();
        std::vector<size_t> array_...
```

[↑ Back to docs](physical_unnest_impl_cpp_docs.md)

### `under`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](physical_unnest_impl_cpp_docs.md)

### `unique_ptr`

```

std::vector<std::unique_ptr<DataBlock>> MakeDataBlocks(const std::vector<std::vector<std::shared_ptr<ColumnVector>>> &output_datas) {
    int block_c...
```

[↑ Back to docs](physical_unnest_impl_cpp_docs.md)

### `unnest_col`

```
        {
            const auto &unnest_col = input_data_block->column_vectors[unnest_idx];
            auto &output_cols = output_datas[unnest_idx];
```

[↑ Back to docs](physical_unnest_impl_cpp_docs.md)

### `unnest_expr`

```
import :status;
import :unnest_expression;
import :reference_expression;
```

[↑ Back to docs](physical_unnest_impl_cpp_docs.md)

### `unnest_expression`

```
import :status;
import :unnest_expression;
import :reference_expression;
```

[↑ Back to docs](physical_unnest_impl_cpp_docs.md)

### `unnest_idx`

```

    size_t unnest_idx = GetUnnestIdx();

```

[↑ Back to docs](physical_unnest_impl_cpp_docs.md)

### `unnest_op_state`

```
    OperatorState *prev_op_state = operator_state->prev_op_state_;
    auto *unnest_op_state = static_cast<UnnestOperatorState *>(operator_state);
   ...
```

[↑ Back to docs](physical_unnest_impl_cpp_docs.md)

### `unnest_ref_expr`

```
    }
    auto *unnest_ref_expr = static_cast<ReferenceExpression *>(unnest_expr->arguments()[0].get());
    size_t unnest_idx = unnest_ref_expr->colu...
```

[↑ Back to docs](physical_unnest_impl_cpp_docs.md)

### `use`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](physical_unnest_impl_cpp_docs.md)


## V

### `Version`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](physical_unnest_impl_cpp_docs.md)

### `vec`

```
import :infinity_exception;
import :column_vector;
import :status;
```

[↑ Back to docs](physical_unnest_impl_cpp_docs.md)

### `vector`

```
import :infinity_exception;
import :column_vector;
import :status;
```

[↑ Back to docs](physical_unnest_impl_cpp_docs.md)

### `void`

```

void PhysicalUnnest::Init(QueryContext *query_context) {}

```

[↑ Back to docs](physical_unnest_impl_cpp_docs.md)


## W

### `WARRANTIES`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](physical_unnest_impl_cpp_docs.md)

### `WITHOUT`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](physical_unnest_impl_cpp_docs.md)

### `while`

```
                size_t written = 0;
                while (true) {
                    bool complete = cur_col->AppendUnnestArray(*unnest_col, row_idx...
```

[↑ Back to docs](physical_unnest_impl_cpp_docs.md)

### `with`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](physical_unnest_impl_cpp_docs.md)

### `write_size`

```

void AppendScaleToColumnVector(const ColumnVector &input_col, size_t write_size, size_t written, ColumnVector &cur_col) {
    for (size_t i = 0; i < ...
```

[↑ Back to docs](physical_unnest_impl_cpp_docs.md)

### `writing`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](physical_unnest_impl_cpp_docs.md)

### `written`

```

void AppendScaleToColumnVector(const ColumnVector &input_col, size_t write_size, size_t written, ColumnVector &cur_col) {
    for (size_t i = 0; i < ...
```

[↑ Back to docs](physical_unnest_impl_cpp_docs.md)

### `www`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](physical_unnest_impl_cpp_docs.md)


## Y

### `You`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](physical_unnest_impl_cpp_docs.md)

### `you`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](physical_unnest_impl_cpp_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
