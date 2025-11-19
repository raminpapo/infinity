# Keywords Index: physical_cross_product_impl.cpp

**Source:** `src/executor/operator/physical_cross_product_impl.cpp`
**Total Keywords:** 178

---


## A

### `ANY`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](physical_cross_product_impl_cpp_docs.md)

### `All`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](physical_cross_product_impl_cpp_docs.md)

### `Apache`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](physical_cross_product_impl_cpp_docs.md)

### `Append`

```
                output_block->Finalize();
                cross_product_table->Append(output_block);
            }
```

[↑ Back to docs](physical_cross_product_impl_cpp_docs.md)

### `agreed`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](physical_cross_product_impl_cpp_docs.md)

### `and`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](physical_cross_product_impl_cpp_docs.md)

### `apache`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](physical_cross_product_impl_cpp_docs.md)

### `applicable`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](physical_cross_product_impl_cpp_docs.md)

### `auto`

```
    result->reserve(left_output_names->size() + right_output_names->size());
    for (auto &name_str : *left_output_names) {
        result->emplace_b...
```

[↑ Back to docs](physical_cross_product_impl_cpp_docs.md)


## B

### `BASIS`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](physical_cross_product_impl_cpp_docs.md)

### `block`

```
import :infinity_exception;
import :data_block;
import :column_vector;
```

[↑ Back to docs](physical_cross_product_impl_cpp_docs.md)

### `bool`

```

bool PhysicalCrossProduct::Execute(QueryContext *, OperatorState *) {
#if 0
```

[↑ Back to docs](physical_cross_product_impl_cpp_docs.md)


## C

### `CONDITIONS`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](physical_cross_product_impl_cpp_docs.md)

### `ColumnCount`

```
    std::vector<std::shared_ptr<ColumnDef>> columns_def;
    size_t left_column_count = left_table_->ColumnCount();
    size_t right_column_count = ri...
```

[↑ Back to docs](physical_cross_product_impl_cpp_docs.md)

### `ColumnDef`

```

    std::vector<std::shared_ptr<ColumnDef>> columns_def;
    size_t left_column_count = left_table_->ColumnCount();
```

[↑ Back to docs](physical_cross_product_impl_cpp_docs.md)

### `ColumnVector`

```
                // left block column vectors
                std::vector<std::shared_ptr<ColumnVector>> output_columns;
                output_columns...
```

[↑ Back to docs](physical_cross_product_impl_cpp_docs.md)

### `ColumnVectorType`

```
                    // From left block, it will be constant column vector, with right block capacity(DEFAULT_VECTOR_SIZE)
                    column_v...
```

[↑ Back to docs](physical_cross_product_impl_cpp_docs.md)

### `CopyRow`

```
                    // Fill the value.
                    column_vector->CopyRow(*left_column_vector, 0, row_idx);

```

[↑ Back to docs](physical_cross_product_impl_cpp_docs.md)

### `Copyright`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](physical_cross_product_impl_cpp_docs.md)

### `capacity`

```

                    // From left block, it will be constant column vector, with right block capacity(DEFAULT_VECTOR_SIZE)
                    column_...
```

[↑ Back to docs](physical_cross_product_impl_cpp_docs.md)

### `column`

```
import :data_block;
import :column_vector;

```

[↑ Back to docs](physical_cross_product_impl_cpp_docs.md)

### `column_idx`

```
    {
        i64 column_idx{0};
        const std::vector<std::shared_ptr<ColumnDef>> &left_column_defs = left_table_->definition_ptr_->columns();
```

[↑ Back to docs](physical_cross_product_impl_cpp_docs.md)

### `column_vector`

```
import :data_block;
import :column_vector;

```

[↑ Back to docs](physical_cross_product_impl_cpp_docs.md)

### `column_vectors`

```
                for (size_t column_idx = 0; column_idx < left_column_count; ++column_idx) {
                    const std::shared_ptr<ColumnVector> &l...
```

[↑ Back to docs](physical_cross_product_impl_cpp_docs.md)

### `columns`

```

    std::vector<std::shared_ptr<ColumnDef>> columns_def;
    size_t left_column_count = left_table_->ColumnCount();
```

[↑ Back to docs](physical_cross_product_impl_cpp_docs.md)

### `columns_def`

```

    std::vector<std::shared_ptr<ColumnDef>> columns_def;
    size_t left_column_count = left_table_->ColumnCount();
```

[↑ Back to docs](physical_cross_product_impl_cpp_docs.md)

### `compliance`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](physical_cross_product_impl_cpp_docs.md)

### `const`

```
        i64 column_idx{0};
        const std::vector<std::shared_ptr<ColumnDef>> &left_column_defs = left_table_->definition_ptr_->columns();
        ...
```

[↑ Back to docs](physical_cross_product_impl_cpp_docs.md)

### `constant`

```
        for (const std::shared_ptr<DataBlock> &right_block : right_table_->data_blocks_) {
            // each row of left block will generate the con...
```

[↑ Back to docs](physical_cross_product_impl_cpp_docs.md)

### `constraints_`

```
            std::shared_ptr<ColumnDef> output_col_def =
                std::make_shared<ColumnDef>(column_idx, input_col_def->type(), input_col_def->...
```

[↑ Back to docs](physical_cross_product_impl_cpp_docs.md)

### `copy`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](physical_cross_product_impl_cpp_docs.md)

### `corresponding`

```
        for (const std::shared_ptr<DataBlock> &right_block : right_table_->data_blocks_) {
            // each row of left block will generate the con...
```

[↑ Back to docs](physical_cross_product_impl_cpp_docs.md)

### `cross_product`

```

module infinity_core:physical_cross_product.impl;

```

[↑ Back to docs](physical_cross_product_impl_cpp_docs.md)

### `cross_product_table`

```

    std::shared_ptr<TableDef> cross_product_table_def = TableDef::Make(std::make_shared<std::string>("default_db"), std::make_shared<std::string>("cr...
```

[↑ Back to docs](physical_cross_product_impl_cpp_docs.md)

### `cross_product_table_def`

```

    std::shared_ptr<TableDef> cross_product_table_def = TableDef::Make(std::make_shared<std::string>("default_db"), std::make_shared<std::string>("cr...
```

[↑ Back to docs](physical_cross_product_impl_cpp_docs.md)


## D

### `DEFAULT_VECTOR_SIZE`

```

                    // From left block, it will be constant column vector, with right block capacity(DEFAULT_VECTOR_SIZE)
                    column_...
```

[↑ Back to docs](physical_cross_product_impl_cpp_docs.md)

### `DataBlock`

```
    // Loop left table and scan right table
    size_t left_block_count = left_table_->DataBlockCount();
    size_t right_block_count = right_table_->...
```

[↑ Back to docs](physical_cross_product_impl_cpp_docs.md)

### `DataBlockCount`

```
    // Loop left table and scan right table
    size_t left_block_count = left_table_->DataBlockCount();
    size_t right_block_count = right_table_->...
```

[↑ Back to docs](physical_cross_product_impl_cpp_docs.md)

### `DataTable`

```
    std::shared_ptr<TableDef> cross_product_table_def = TableDef::Make(std::make_shared<std::string>("default_db"), std::make_shared<std::string>("cro...
```

[↑ Back to docs](physical_cross_product_impl_cpp_docs.md)

### `DataType`

```

std::shared_ptr<std::vector<std::shared_ptr<DataType>>> PhysicalCrossProduct::GetOutputTypes() const {
    std::shared_ptr<std::vector<std::shared_pt...
```

[↑ Back to docs](physical_cross_product_impl_cpp_docs.md)

### `data_block`

```
import :infinity_exception;
import :data_block;
import :column_vector;
```

[↑ Back to docs](physical_cross_product_impl_cpp_docs.md)

### `data_blocks_`

```
    size_t right_block_count = right_table_->DataBlockCount();
    for (const std::shared_ptr<DataBlock> &left_block : left_table_->data_blocks_) {
  ...
```

[↑ Back to docs](physical_cross_product_impl_cpp_docs.md)

### `data_table`

```
import :table_def;
import :data_table;
import :physical_operator_type;
```

[↑ Back to docs](physical_cross_product_impl_cpp_docs.md)

### `data_type`

```
import std;
import data_type;

```

[↑ Back to docs](physical_cross_product_impl_cpp_docs.md)

### `default_db`

```

    std::shared_ptr<TableDef> cross_product_table_def = TableDef::Make(std::make_shared<std::string>("default_db"), std::make_shared<std::string>("cr...
```

[↑ Back to docs](physical_cross_product_impl_cpp_docs.md)

### `definition_ptr_`

```
        i64 column_idx{0};
        const std::vector<std::shared_ptr<ColumnDef>> &left_column_defs = left_table_->definition_ptr_->columns();
        ...
```

[↑ Back to docs](physical_cross_product_impl_cpp_docs.md)

### `distributed`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](physical_cross_product_impl_cpp_docs.md)


## E

### `Execute`

```

bool PhysicalCrossProduct::Execute(QueryContext *, OperatorState *) {
#if 0
```

[↑ Back to docs](physical_cross_product_impl_cpp_docs.md)

### `each`

```
        for (const std::shared_ptr<DataBlock> &right_block : right_table_->data_blocks_) {
            // each row of left block will generate the con...
```

[↑ Back to docs](physical_cross_product_impl_cpp_docs.md)

### `either`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](physical_cross_product_impl_cpp_docs.md)

### `emplace_back`

```

            columns_def.emplace_back(output_col_def);
            ++column_idx;
```

[↑ Back to docs](physical_cross_product_impl_cpp_docs.md)

### `endif`

```

#endif
    return true;
```

[↑ Back to docs](physical_cross_product_impl_cpp_docs.md)

### `except`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](physical_cross_product_impl_cpp_docs.md)

### `express`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](physical_cross_product_impl_cpp_docs.md)


## F

### `Fill`

```

                    // Fill the value.
                    column_vector->CopyRow(*left_column_vector, 0, row_idx);
```

[↑ Back to docs](physical_cross_product_impl_cpp_docs.md)

### `Finalize`

```
                output_block->Init(output_columns);
                output_block->Finalize();
                cross_product_table->Append(output_block...
```

[↑ Back to docs](physical_cross_product_impl_cpp_docs.md)

### `From`

```

                    // From left block, it will be constant column vector, with right block capacity(DEFAULT_VECTOR_SIZE)
                    column_...
```

[↑ Back to docs](physical_cross_product_impl_cpp_docs.md)

### `file`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](physical_cross_product_impl_cpp_docs.md)

### `for`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](physical_cross_product_impl_cpp_docs.md)


## G

### `Generate`

```

                    // Generate output column vector
                    std::shared_ptr<ColumnVector> column_vector = ColumnVector::Make(left_column...
```

[↑ Back to docs](physical_cross_product_impl_cpp_docs.md)

### `GetOutputNames`

```

std::shared_ptr<std::vector<std::string>> PhysicalCrossProduct::GetOutputNames() const {
    std::shared_ptr<std::vector<std::string>> result = std::...
```

[↑ Back to docs](physical_cross_product_impl_cpp_docs.md)

### `GetOutputTypes`

```

std::shared_ptr<std::vector<std::shared_ptr<DataType>>> PhysicalCrossProduct::GetOutputTypes() const {
    std::shared_ptr<std::vector<std::shared_pt...
```

[↑ Back to docs](physical_cross_product_impl_cpp_docs.md)

### `generate`

```
        for (const std::shared_ptr<DataBlock> &right_block : right_table_->data_blocks_) {
            // each row of left block will generate the con...
```

[↑ Back to docs](physical_cross_product_impl_cpp_docs.md)

### `governing`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](physical_cross_product_impl_cpp_docs.md)


## H

### `https`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](physical_cross_product_impl_cpp_docs.md)


## I

### `Inc`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](physical_cross_product_impl_cpp_docs.md)

### `InfiniFlow`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](physical_cross_product_impl_cpp_docs.md)

### `Init`

```

void PhysicalCrossProduct::Init(QueryContext *query_context) {}

```

[↑ Back to docs](physical_cross_product_impl_cpp_docs.md)

### `Initialize`

```
                    // From left block, it will be constant column vector, with right block capacity(DEFAULT_VECTOR_SIZE)
                    column_v...
```

[↑ Back to docs](physical_cross_product_impl_cpp_docs.md)

### `i64`

```
    {
        i64 column_idx{0};
        const std::vector<std::shared_ptr<ColumnDef>> &left_column_defs = left_table_->definition_ptr_->columns();
```

[↑ Back to docs](physical_cross_product_impl_cpp_docs.md)

### `impl`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](physical_cross_product_impl_cpp_docs.md)

### `implied`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](physical_cross_product_impl_cpp_docs.md)

### `import`

```

import :physical_cross_product;
import :query_context;
```

[↑ Back to docs](physical_cross_product_impl_cpp_docs.md)

### `infinity`

```

module infinity_core:physical_cross_product.impl;

```

[↑ Back to docs](physical_cross_product_impl_cpp_docs.md)

### `infinity_core`

```

module infinity_core:physical_cross_product.impl;

```

[↑ Back to docs](physical_cross_product_impl_cpp_docs.md)

### `infinity_exception`

```
import :operator_state;
import :infinity_exception;
import :data_block;
```

[↑ Back to docs](physical_cross_product_impl_cpp_docs.md)

### `input`

```

    UnrecoverableError("No left input.");
    UnrecoverableError("No right input.");
```

[↑ Back to docs](physical_cross_product_impl_cpp_docs.md)

### `input_col_def`

```
        const std::vector<std::shared_ptr<ColumnDef>> &left_column_defs = left_table_->definition_ptr_->columns();
        for (const std::shared_ptr<...
```

[↑ Back to docs](physical_cross_product_impl_cpp_docs.md)


## K

### `KIND`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](physical_cross_product_impl_cpp_docs.md)


## L

### `LICENSE`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](physical_cross_product_impl_cpp_docs.md)

### `License`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](physical_cross_product_impl_cpp_docs.md)

### `Licensed`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](physical_cross_product_impl_cpp_docs.md)

### `Loop`

```

    // Loop left table and scan right table
    size_t left_block_count = left_table_->DataBlockCount();
```

[↑ Back to docs](physical_cross_product_impl_cpp_docs.md)

### `language`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](physical_cross_product_impl_cpp_docs.md)

### `law`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](physical_cross_product_impl_cpp_docs.md)

### `left`

```

    UnrecoverableError("No left input.");
    UnrecoverableError("No right input.");
```

[↑ Back to docs](physical_cross_product_impl_cpp_docs.md)

### `left_`

```
    UnrecoverableError("No right input.");
    left_table_ = left_->output();
    right_table_ = right_->output();
```

[↑ Back to docs](physical_cross_product_impl_cpp_docs.md)

### `left_block`

```
    // Loop left table and scan right table
    size_t left_block_count = left_table_->DataBlockCount();
    size_t right_block_count = right_table_->...
```

[↑ Back to docs](physical_cross_product_impl_cpp_docs.md)

### `left_block_count`

```
    // Loop left table and scan right table
    size_t left_block_count = left_table_->DataBlockCount();
    size_t right_block_count = right_table_->...
```

[↑ Back to docs](physical_cross_product_impl_cpp_docs.md)

### `left_column_count`

```
    std::vector<std::shared_ptr<ColumnDef>> columns_def;
    size_t left_column_count = left_table_->ColumnCount();
    size_t right_column_count = ri...
```

[↑ Back to docs](physical_cross_product_impl_cpp_docs.md)

### `left_column_defs`

```
        i64 column_idx{0};
        const std::vector<std::shared_ptr<ColumnDef>> &left_column_defs = left_table_->definition_ptr_->columns();
        ...
```

[↑ Back to docs](physical_cross_product_impl_cpp_docs.md)

### `left_column_vector`

```
                for (size_t column_idx = 0; column_idx < left_column_count; ++column_idx) {
                    const std::shared_ptr<ColumnVector> &l...
```

[↑ Back to docs](physical_cross_product_impl_cpp_docs.md)

### `left_output_names`

```
    std::shared_ptr<std::vector<std::string>> result = std::make_shared<std::vector<std::string>>();
    std::shared_ptr<std::vector<std::string>> lef...
```

[↑ Back to docs](physical_cross_product_impl_cpp_docs.md)

### `left_output_types`

```
    std::shared_ptr<std::vector<std::shared_ptr<DataType>>> result = std::make_shared<std::vector<std::shared_ptr<DataType>>>();
    std::shared_ptr<s...
```

[↑ Back to docs](physical_cross_product_impl_cpp_docs.md)

### `left_row_count`

```

            size_t left_row_count = left_block->row_count();
            for (size_t row_idx = 0; row_idx < left_row_count; ++row_idx) {
```

[↑ Back to docs](physical_cross_product_impl_cpp_docs.md)

### `left_table_`

```
    UnrecoverableError("No right input.");
    left_table_ = left_->output();
    right_table_ = right_->output();
```

[↑ Back to docs](physical_cross_product_impl_cpp_docs.md)

### `left_type`

```
    result->reserve(left_output_types->size() + right_output_types->size());
    for (auto &left_type : *left_output_types) {
        result->emplace_...
```

[↑ Back to docs](physical_cross_product_impl_cpp_docs.md)

### `licenses`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](physical_cross_product_impl_cpp_docs.md)

### `limitations`

```
// See the License for the specific language governing permissions and
// limitations under the License.

```

[↑ Back to docs](physical_cross_product_impl_cpp_docs.md)


## M

### `Make`

```

    std::shared_ptr<TableDef> cross_product_table_def = TableDef::Make(std::make_shared<std::string>("default_db"), std::make_shared<std::string>("cr...
```

[↑ Back to docs](physical_cross_product_impl_cpp_docs.md)

### `make_shared`

```
            std::shared_ptr<ColumnDef> output_col_def =
                std::make_shared<ColumnDef>(column_idx, input_col_def->type(), input_col_def->...
```

[↑ Back to docs](physical_cross_product_impl_cpp_docs.md)

### `may`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](physical_cross_product_impl_cpp_docs.md)

### `module`

```

module infinity_core:physical_cross_product.impl;

```

[↑ Back to docs](physical_cross_product_impl_cpp_docs.md)


## N

### `name`

```

namespace infinity {

```

[↑ Back to docs](physical_cross_product_impl_cpp_docs.md)

### `name_str`

```
    result->reserve(left_output_names->size() + right_output_names->size());
    for (auto &name_str : *left_output_names) {
        result->emplace_b...
```

[↑ Back to docs](physical_cross_product_impl_cpp_docs.md)

### `namespace`

```

namespace infinity {

```

[↑ Back to docs](physical_cross_product_impl_cpp_docs.md)

### `not`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](physical_cross_product_impl_cpp_docs.md)


## O

### `OperatorState`

```

bool PhysicalCrossProduct::Execute(QueryContext *, OperatorState *) {
#if 0
```

[↑ Back to docs](physical_cross_product_impl_cpp_docs.md)

### `obtain`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](physical_cross_product_impl_cpp_docs.md)

### `operator_state`

```
import :physical_operator_type;
import :operator_state;
import :infinity_exception;
```

[↑ Back to docs](physical_cross_product_impl_cpp_docs.md)

### `org`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](physical_cross_product_impl_cpp_docs.md)

### `output`

```
    UnrecoverableError("No right input.");
    left_table_ = left_->output();
    right_table_ = right_->output();
```

[↑ Back to docs](physical_cross_product_impl_cpp_docs.md)

### `output_`

```
        for (const std::shared_ptr<ColumnDef> &input_col_def : left_column_defs) {
            std::shared_ptr<ColumnDef> output_col_def =
           ...
```

[↑ Back to docs](physical_cross_product_impl_cpp_docs.md)

### `output_block`

```

                std::shared_ptr<DataBlock> output_block = DataBlock::Make();
                output_block->Init(output_columns);
```

[↑ Back to docs](physical_cross_product_impl_cpp_docs.md)

### `output_col_def`

```
        for (const std::shared_ptr<ColumnDef> &input_col_def : left_column_defs) {
            std::shared_ptr<ColumnDef> output_col_def =
           ...
```

[↑ Back to docs](physical_cross_product_impl_cpp_docs.md)

### `output_columns`

```
                // left block column vectors
                std::vector<std::shared_ptr<ColumnVector>> output_columns;
                output_columns...
```

[↑ Back to docs](physical_cross_product_impl_cpp_docs.md)

### `output_row_count`

```
            // each row of left block will generate the constant column vectors and corresponding right column vectors
            size_t output_row_c...
```

[↑ Back to docs](physical_cross_product_impl_cpp_docs.md)


## P

### `PhysicalCrossProduct`

```

void PhysicalCrossProduct::Init(QueryContext *query_context) {}

```

[↑ Back to docs](physical_cross_product_impl_cpp_docs.md)

### `Prepare`

```

                // Prepare the left columns
                for (size_t column_idx = 0; column_idx < left_column_count; ++column_idx) {
```

[↑ Back to docs](physical_cross_product_impl_cpp_docs.md)

### `permissions`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](physical_cross_product_impl_cpp_docs.md)

### `physical_cross_product`

```

module infinity_core:physical_cross_product.impl;

```

[↑ Back to docs](physical_cross_product_impl_cpp_docs.md)

### `physical_operator_type`

```
import :data_table;
import :physical_operator_type;
import :operator_state;
```

[↑ Back to docs](physical_cross_product_impl_cpp_docs.md)


## Q

### `QueryContext`

```

void PhysicalCrossProduct::Init(QueryContext *query_context) {}

```

[↑ Back to docs](physical_cross_product_impl_cpp_docs.md)

### `query_context`

```
import :physical_cross_product;
import :query_context;
import :table_def;
```

[↑ Back to docs](physical_cross_product_impl_cpp_docs.md)


## R

### `required`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](physical_cross_product_impl_cpp_docs.md)

### `reserve`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](physical_cross_product_impl_cpp_docs.md)

### `reserved`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](physical_cross_product_impl_cpp_docs.md)

### `result`

```
std::shared_ptr<std::vector<std::string>> PhysicalCrossProduct::GetOutputNames() const {
    std::shared_ptr<std::vector<std::string>> result = std::m...
```

[↑ Back to docs](physical_cross_product_impl_cpp_docs.md)

### `return`

```
#endif
    return true;
}
```

[↑ Back to docs](physical_cross_product_impl_cpp_docs.md)

### `right`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](physical_cross_product_impl_cpp_docs.md)

### `right_`

```
    left_table_ = left_->output();
    right_table_ = right_->output();

```

[↑ Back to docs](physical_cross_product_impl_cpp_docs.md)

### `right_block`

```
    size_t left_block_count = left_table_->DataBlockCount();
    size_t right_block_count = right_table_->DataBlockCount();
    for (const std::shared...
```

[↑ Back to docs](physical_cross_product_impl_cpp_docs.md)

### `right_block_count`

```
    size_t left_block_count = left_table_->DataBlockCount();
    size_t right_block_count = right_table_->DataBlockCount();
    for (const std::shared...
```

[↑ Back to docs](physical_cross_product_impl_cpp_docs.md)

### `right_column_count`

```
    size_t left_column_count = left_table_->ColumnCount();
    size_t right_column_count = right_table_->ColumnCount();
    columns_def.reserve(left_c...
```

[↑ Back to docs](physical_cross_product_impl_cpp_docs.md)

### `right_column_defs`

```

        const std::vector<std::shared_ptr<ColumnDef>> &right_column_defs = right_table_->definition_ptr_->columns();
        for (const std::shared_p...
```

[↑ Back to docs](physical_cross_product_impl_cpp_docs.md)

### `right_column_vector`

```
                for (size_t column_idx = 0; column_idx < right_column_count; ++column_idx) {
                    const std::shared_ptr<ColumnVector> &...
```

[↑ Back to docs](physical_cross_product_impl_cpp_docs.md)

### `right_output_names`

```
    std::shared_ptr<std::vector<std::string>> left_output_names = left_->GetOutputNames();
    std::shared_ptr<std::vector<std::string>> right_output_...
```

[↑ Back to docs](physical_cross_product_impl_cpp_docs.md)

### `right_output_types`

```
    std::shared_ptr<std::vector<std::shared_ptr<DataType>>> left_output_types = left_->GetOutputTypes();
    std::shared_ptr<std::vector<std::shared_p...
```

[↑ Back to docs](physical_cross_product_impl_cpp_docs.md)

### `right_table_`

```
    left_table_ = left_->output();
    right_table_ = right_->output();

```

[↑ Back to docs](physical_cross_product_impl_cpp_docs.md)

### `right_type`

```

    for (auto &right_type : *right_output_types) {
        result->emplace_back(right_type);
```

[↑ Back to docs](physical_cross_product_impl_cpp_docs.md)

### `rights`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](physical_cross_product_impl_cpp_docs.md)

### `row`

```
        for (const std::shared_ptr<DataBlock> &right_block : right_table_->data_blocks_) {
            // each row of left block will generate the con...
```

[↑ Back to docs](physical_cross_product_impl_cpp_docs.md)

### `row_count`

```
            // each row of left block will generate the constant column vectors and corresponding right column vectors
            size_t output_row_c...
```

[↑ Back to docs](physical_cross_product_impl_cpp_docs.md)

### `row_idx`

```
            size_t left_row_count = left_block->row_count();
            for (size_t row_idx = 0; row_idx < left_row_count; ++row_idx) {
             ...
```

[↑ Back to docs](physical_cross_product_impl_cpp_docs.md)


## S

### `See`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](physical_cross_product_impl_cpp_docs.md)

### `scan`

```

    // Loop left table and scan right table
    size_t left_block_count = left_table_->DataBlockCount();
```

[↑ Back to docs](physical_cross_product_impl_cpp_docs.md)

### `shared_ptr`

```

    std::vector<std::shared_ptr<ColumnDef>> columns_def;
    size_t left_column_count = left_table_->ColumnCount();
```

[↑ Back to docs](physical_cross_product_impl_cpp_docs.md)

### `size`

```
    std::vector<std::shared_ptr<ColumnDef>> columns_def;
    size_t left_column_count = left_table_->ColumnCount();
    size_t right_column_count = ri...
```

[↑ Back to docs](physical_cross_product_impl_cpp_docs.md)

### `size_t`

```
    std::vector<std::shared_ptr<ColumnDef>> columns_def;
    size_t left_column_count = left_table_->ColumnCount();
    size_t right_column_count = ri...
```

[↑ Back to docs](physical_cross_product_impl_cpp_docs.md)

### `software`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](physical_cross_product_impl_cpp_docs.md)

### `specific`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](physical_cross_product_impl_cpp_docs.md)

### `std`

```

import std;
import data_type;
```

[↑ Back to docs](physical_cross_product_impl_cpp_docs.md)

### `string`

```

    std::shared_ptr<TableDef> cross_product_table_def = TableDef::Make(std::make_shared<std::string>("default_db"), std::make_shared<std::string>("cr...
```

[↑ Back to docs](physical_cross_product_impl_cpp_docs.md)


## T

### `TableDef`

```

    std::shared_ptr<TableDef> cross_product_table_def = TableDef::Make(std::make_shared<std::string>("default_db"), std::make_shared<std::string>("cr...
```

[↑ Back to docs](physical_cross_product_impl_cpp_docs.md)

### `TableType`

```
    std::shared_ptr<TableDef> cross_product_table_def = TableDef::Make(std::make_shared<std::string>("default_db"), std::make_shared<std::string>("cro...
```

[↑ Back to docs](physical_cross_product_impl_cpp_docs.md)

### `table`

```
import :query_context;
import :table_def;
import :data_table;
```

[↑ Back to docs](physical_cross_product_impl_cpp_docs.md)

### `table_def`

```
import :query_context;
import :table_def;
import :data_table;
```

[↑ Back to docs](physical_cross_product_impl_cpp_docs.md)

### `the`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](physical_cross_product_impl_cpp_docs.md)

### `this`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](physical_cross_product_impl_cpp_docs.md)

### `true`

```
#endif
    return true;
}
```

[↑ Back to docs](physical_cross_product_impl_cpp_docs.md)

### `type`

```
import :data_table;
import :physical_operator_type;
import :operator_state;
```

[↑ Back to docs](physical_cross_product_impl_cpp_docs.md)


## U

### `Unless`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](physical_cross_product_impl_cpp_docs.md)

### `UnrecoverableError`

```

    UnrecoverableError("No left input.");
    UnrecoverableError("No right input.");
```

[↑ Back to docs](physical_cross_product_impl_cpp_docs.md)

### `under`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](physical_cross_product_impl_cpp_docs.md)

### `use`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](physical_cross_product_impl_cpp_docs.md)


## V

### `Version`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](physical_cross_product_impl_cpp_docs.md)

### `value`

```

                    // Fill the value.
                    column_vector->CopyRow(*left_column_vector, 0, row_idx);
```

[↑ Back to docs](physical_cross_product_impl_cpp_docs.md)

### `vector`

```
import :data_block;
import :column_vector;

```

[↑ Back to docs](physical_cross_product_impl_cpp_docs.md)

### `vectors`

```
        for (const std::shared_ptr<DataBlock> &right_block : right_table_->data_blocks_) {
            // each row of left block will generate the con...
```

[↑ Back to docs](physical_cross_product_impl_cpp_docs.md)

### `void`

```

void PhysicalCrossProduct::Init(QueryContext *query_context) {}

```

[↑ Back to docs](physical_cross_product_impl_cpp_docs.md)


## W

### `WARRANTIES`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](physical_cross_product_impl_cpp_docs.md)

### `WITHOUT`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](physical_cross_product_impl_cpp_docs.md)

### `will`

```
        for (const std::shared_ptr<DataBlock> &right_block : right_table_->data_blocks_) {
            // each row of left block will generate the con...
```

[↑ Back to docs](physical_cross_product_impl_cpp_docs.md)

### `with`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](physical_cross_product_impl_cpp_docs.md)

### `writing`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](physical_cross_product_impl_cpp_docs.md)

### `www`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](physical_cross_product_impl_cpp_docs.md)


## Y

### `You`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](physical_cross_product_impl_cpp_docs.md)

### `you`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](physical_cross_product_impl_cpp_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
