# Keywords Index: data_block_impl.cpp

**Source:** `src/storage/data_block_impl.cpp`
**Total Keywords:** 239

---


## A

### `ANY`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](data_block_impl_cpp_docs.md)

### `All`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](data_block_impl_cpp_docs.md)

### `Already`

```
//     if (!initialized) {
//         // Already in un-initialized state
//         return;
```

[↑ Back to docs](data_block_impl_cpp_docs.md)

### `Apache`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](data_block_impl_cpp_docs.md)

### `AppendByPtr`

```
    }
    column_vectors[column_index]->AppendByPtr(value_ptr);
    finalized = false;
```

[↑ Back to docs](data_block_impl_cpp_docs.md)

### `AppendColumns`

```

bool DataBlock::AppendColumns(const DataBlock &other, const std::vector<size_t> &column_idxes) {
    if (!initialized || !other.initialized) {
```

[↑ Back to docs](data_block_impl_cpp_docs.md)

### `AppendValue`

```

void DataBlock::AppendValue(size_t column_index, const Value &value) {
    if (column_index >= column_count_) {
```

[↑ Back to docs](data_block_impl_cpp_docs.md)

### `AppendValueByPtr`

```

void DataBlock::AppendValueByPtr(size_t column_index, const char *value_ptr) {
    if (column_index >= column_count_) {
```

[↑ Back to docs](data_block_impl_cpp_docs.md)

### `AppendWith`

```

void DataBlock::AppendWith(const std::shared_ptr<DataBlock> &other) { AppendWith(other.get()); }

```

[↑ Back to docs](data_block_impl_cpp_docs.md)

### `Attempt`

```
    if (column_index >= column_count_) {
        UnrecoverableError(fmt::format("Attempt to access invalid column index: {} in column count: {}", colu...
```

[↑ Back to docs](data_block_impl_cpp_docs.md)

### `access`

```
    if (column_index >= column_count_) {
        UnrecoverableError(fmt::format("Attempt to access invalid column index: {} in column count: {}", colu...
```

[↑ Back to docs](data_block_impl_cpp_docs.md)

### `agreed`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](data_block_impl_cpp_docs.md)

### `allocated`

```

// TODO: May cause error when capacity is larger than the originally allocated size
// TODO: Initialize() parameter may not be ColumnVectorType::kFla...
```

[↑ Back to docs](data_block_impl_cpp_docs.md)

### `and`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](data_block_impl_cpp_docs.md)

### `any`

```
    // Reset each column into just initialized status.
    // No data is appended into any column.

```

[↑ Back to docs](data_block_impl_cpp_docs.md)

### `apache`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](data_block_impl_cpp_docs.md)

### `append`

```
    // Reset each column into just initialized status.
    // No data is appended into any column.

```

[↑ Back to docs](data_block_impl_cpp_docs.md)

### `appended`

```
    // Reset each column into just initialized status.
    // No data is appended into any column.

```

[↑ Back to docs](data_block_impl_cpp_docs.md)

### `applicable`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](data_block_impl_cpp_docs.md)

### `auto`

```
    }
    auto data_block = std::make_unique<DataBlock>();
    data_block->Init(column_vectors);
```

[↑ Back to docs](data_block_impl_cpp_docs.md)


## B

### `BASIS`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](data_block_impl_cpp_docs.md)

### `back`

```
    for (size_t idx : column_idxes) {
        column_vectors.push_back(other.column_vectors[idx]);
    }
```

[↑ Back to docs](data_block_impl_cpp_docs.md)

### `before`

```
    if (initialized) {
        UnrecoverableError("Data block was initialized before.");
    }
```

[↑ Back to docs](data_block_impl_cpp_docs.md)

### `begin`

```
    column_vectors.reserve(column_count_);
    column_vectors.insert(column_vectors.end(), other->column_vectors.begin(), other->column_vectors.end())...
```

[↑ Back to docs](data_block_impl_cpp_docs.md)

### `behavior`

```

    // Reset behavior:
    // Reset each column into just initialized status.
```

[↑ Back to docs](data_block_impl_cpp_docs.md)

### `block`

```

module infinity_core:data_block.impl;

```

[↑ Back to docs](data_block_impl_cpp_docs.md)

### `block_id`

```

void DataBlock::FillRowIDVector(std::shared_ptr<std::vector<RowID>> &row_ids, u32 block_id) const {
    if (!finalized) {
```

[↑ Back to docs](data_block_impl_cpp_docs.md)

### `bool`

```

bool DataBlock::AppendColumns(const DataBlock &other, const std::vector<size_t> &column_idxes) {
    if (!initialized || !other.initialized) {
```

[↑ Back to docs](data_block_impl_cpp_docs.md)


## C

### `CONDITIONS`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](data_block_impl_cpp_docs.md)

### `Clone`

```

std::unique_ptr<DataBlock> DataBlock::Clone() const {
    if (!finalized) {
```

[↑ Back to docs](data_block_impl_cpp_docs.md)

### `Column`

```

bool DataBlock::AppendColumns(const DataBlock &other, const std::vector<size_t> &column_idxes) {
    if (!initialized || !other.initialized) {
```

[↑ Back to docs](data_block_impl_cpp_docs.md)

### `ColumnVector`

```
    for (size_t idx = 0; idx < column_count_; ++idx) {
        column_vectors.emplace_back(std::make_shared<ColumnVector>(input->column_vectors[idx]->...
```

[↑ Back to docs](data_block_impl_cpp_docs.md)

### `ColumnVectorType`

```
        column_vectors.emplace_back(std::make_shared<ColumnVector>(types[idx]));
        auto column_vector_type = (types[idx]->type() == LogicalType:...
```

[↑ Back to docs](data_block_impl_cpp_docs.md)

### `Copyright`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](data_block_impl_cpp_docs.md)

### `capacity`

```
    }
    if (capacity_ != other.capacity_) {
        return false;
```

[↑ Back to docs](data_block_impl_cpp_docs.md)

### `capacity_`

```
    }
    if (capacity_ != other.capacity_) {
        return false;
```

[↑ Back to docs](data_block_impl_cpp_docs.md)

### `cause`

```

// TODO: May cause error when capacity is larger than the originally allocated size
// TODO: Initialize() parameter may not be ColumnVectorType::kFla...
```

[↑ Back to docs](data_block_impl_cpp_docs.md)

### `char`

```

void DataBlock::AppendValueByPtr(size_t column_index, const char *value_ptr) {
    if (column_index >= column_count_) {
```

[↑ Back to docs](data_block_impl_cpp_docs.md)

### `clear`

```
//
//     column_vectors.clear();
//
```

[↑ Back to docs](data_block_impl_cpp_docs.md)

### `collection`

```
    if (types.empty()) {
        UnrecoverableError("Empty data types collection.");
    }
```

[↑ Back to docs](data_block_impl_cpp_docs.md)

### `column`

```
import :infinity_exception;
import :column_vector;
import :value;
```

[↑ Back to docs](data_block_impl_cpp_docs.md)

### `column1`

```
    for (size_t i = 0; i < this->column_count_; i++) {
        const std::shared_ptr<ColumnVector> &column1 = this->column_vectors[i];
        const s...
```

[↑ Back to docs](data_block_impl_cpp_docs.md)

### `column2`

```
        const std::shared_ptr<ColumnVector> &column1 = this->column_vectors[i];
        const std::shared_ptr<ColumnVector> &column2 = other.column_ve...
```

[↑ Back to docs](data_block_impl_cpp_docs.md)

### `column_count`

```
    }
    column_count_ = input->column_count();
    if (column_count_ == 0) {
```

[↑ Back to docs](data_block_impl_cpp_docs.md)

### `column_count_`

```
    }
    column_count_ = input->column_count();
    if (column_count_ == 0) {
```

[↑ Back to docs](data_block_impl_cpp_docs.md)

### `column_idxes`

```

bool DataBlock::AppendColumns(const DataBlock &other, const std::vector<size_t> &column_idxes) {
    if (!initialized || !other.initialized) {
```

[↑ Back to docs](data_block_impl_cpp_docs.md)

### `column_index`

```

Value DataBlock::GetValue(size_t column_index, size_t row_index) const { return column_vectors[column_index]->GetValueByIndex(row_index); }

```

[↑ Back to docs](data_block_impl_cpp_docs.md)

### `column_vector`

```
import :infinity_exception;
import :column_vector;
import :value;
```

[↑ Back to docs](data_block_impl_cpp_docs.md)

### `column_vector_type`

```
        column_vectors.emplace_back(std::make_shared<ColumnVector>(types[idx]));
        auto column_vector_type = (types[idx]->type() == LogicalType:...
```

[↑ Back to docs](data_block_impl_cpp_docs.md)

### `column_vectors`

```
    for (size_t idx : column_idxes) {
        column_vectors.push_back(other.column_vectors[idx]);
    }
```

[↑ Back to docs](data_block_impl_cpp_docs.md)

### `compliance`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](data_block_impl_cpp_docs.md)

### `const`

```

bool DataBlock::AppendColumns(const DataBlock &other, const std::vector<size_t> &column_idxes) {
    if (!initialized || !other.initialized) {
```

[↑ Back to docs](data_block_impl_cpp_docs.md)

### `copy`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](data_block_impl_cpp_docs.md)

### `count`

```
    }
    if (row_count_ != other.row_count_) {
        return false;
```

[↑ Back to docs](data_block_impl_cpp_docs.md)

### `current_row_count`

```
        if (column_vectors[idx]->vector_type() != ColumnVectorType::kConstant) {
            const size_t current_row_count = column_vectors[idx]->Siz...
```

[↑ Back to docs](data_block_impl_cpp_docs.md)


## D

### `DEFAULT_BLOCK_CAPACITY`

```
    }
    u32 segment_offset_start = block_id * DEFAULT_BLOCK_CAPACITY;
    for (u32 offset = 0; offset < row_count_; ++offset) {
```

[↑ Back to docs](data_block_impl_cpp_docs.md)

### `Data`

```

bool DataBlock::AppendColumns(const DataBlock &other, const std::vector<size_t> &column_idxes) {
    if (!initialized || !other.initialized) {
```

[↑ Back to docs](data_block_impl_cpp_docs.md)

### `DataBlock`

```

bool DataBlock::AppendColumns(const DataBlock &other, const std::vector<size_t> &column_idxes) {
    if (!initialized || !other.initialized) {
```

[↑ Back to docs](data_block_impl_cpp_docs.md)

### `DataType`

```

void DataBlock::Init(const std::vector<std::shared_ptr<DataType>> &types, size_t capacity) {
    if (initialized) {
```

[↑ Back to docs](data_block_impl_cpp_docs.md)

### `data`

```

module infinity_core:data_block.impl;

```

[↑ Back to docs](data_block_impl_cpp_docs.md)

### `data_block`

```

module infinity_core:data_block.impl;

```

[↑ Back to docs](data_block_impl_cpp_docs.md)

### `data_type`

```

import data_type;
import row_id;
```

[↑ Back to docs](data_block_impl_cpp_docs.md)

### `default_values`

```
import :value;
import :default_values;

```

[↑ Back to docs](data_block_impl_cpp_docs.md)

### `different`

```
            if (have_flat_column_vector && row_count != current_row_count) {
                UnrecoverableError("Column vectors in same data block hav...
```

[↑ Back to docs](data_block_impl_cpp_docs.md)

### `distributed`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](data_block_impl_cpp_docs.md)


## E

### `Empty`

```
    if (column_count_ == 0) {
        UnrecoverableError("Empty column vectors.");
    }
```

[↑ Back to docs](data_block_impl_cpp_docs.md)

### `each`

```
    // Reset behavior:
    // Reset each column into just initialized status.
    // No data is appended into any column.
```

[↑ Back to docs](data_block_impl_cpp_docs.md)

### `either`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](data_block_impl_cpp_docs.md)

### `else`

```
            row_count = current_row_count;
        } else if (!have_flat_column_vector) {
            row_count = 1;
```

[↑ Back to docs](data_block_impl_cpp_docs.md)

### `emplace_back`

```
    for (size_t idx = 0; idx < column_count_; ++idx) {
        column_vectors.emplace_back(std::make_shared<ColumnVector>(input->column_vectors[idx]->...
```

[↑ Back to docs](data_block_impl_cpp_docs.md)

### `empty`

```
    }
    if (types.empty()) {
        UnrecoverableError("Empty data types collection.");
```

[↑ Back to docs](data_block_impl_cpp_docs.md)

### `end`

```

bool DataBlock::AppendColumns(const DataBlock &other, const std::vector<size_t> &column_idxes) {
    if (!initialized || !other.initialized) {
```

[↑ Back to docs](data_block_impl_cpp_docs.md)

### `endl`

```
    for (size_t idx = 0; idx < column_count_; ++idx) {
        ss << "column " << idx << std::endl;
        ss << column_vectors[idx]->ToString() << s...
```

[↑ Back to docs](data_block_impl_cpp_docs.md)

### `error`

```

// TODO: May cause error when capacity is larger than the originally allocated size
// TODO: Initialize() parameter may not be ColumnVectorType::kFla...
```

[↑ Back to docs](data_block_impl_cpp_docs.md)

### `exceeds`

```
        UnrecoverableError(fmt::format("Attempt append block with row count {} into block with row count {}, "
                                       ...
```

[↑ Back to docs](data_block_impl_cpp_docs.md)

### `except`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](data_block_impl_cpp_docs.md)

### `express`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](data_block_impl_cpp_docs.md)


## F

### `FillRowIDVector`

```

void DataBlock::FillRowIDVector(std::shared_ptr<std::vector<RowID>> &row_ids, u32 block_id) const {
    if (!finalized) {
```

[↑ Back to docs](data_block_impl_cpp_docs.md)

### `Finalize`

```
    initialized = true;
    this->Finalize();
}
```

[↑ Back to docs](data_block_impl_cpp_docs.md)

### `false`

```
    if (!initialized || !other.initialized) {
        return false;
    }
```

[↑ Back to docs](data_block_impl_cpp_docs.md)

### `file`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](data_block_impl_cpp_docs.md)

### `finalized`

```
    }
    if (!finalized || !other.finalized) {
        return false;
```

[↑ Back to docs](data_block_impl_cpp_docs.md)

### `fmt`

```
    if (column_index >= column_count_) {
        UnrecoverableError(fmt::format("Attempt to access invalid column index: {} in column count: {}", colu...
```

[↑ Back to docs](data_block_impl_cpp_docs.md)

### `for`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](data_block_impl_cpp_docs.md)

### `format`

```
    if (column_index >= column_count_) {
        UnrecoverableError(fmt::format("Attempt to access invalid column index: {} in column count: {}", colu...
```

[↑ Back to docs](data_block_impl_cpp_docs.md)

### `from`

```

void DataBlock::AppendWith(const DataBlock *other, size_t from, size_t count) {
    if (other->column_count() != this->column_count()) {
```

[↑ Back to docs](data_block_impl_cpp_docs.md)


## G

### `GetSizeInBytes`

```

i32 DataBlock::GetSizeInBytes() const {
    if (!finalized) {
```

[↑ Back to docs](data_block_impl_cpp_docs.md)

### `GetValue`

```

Value DataBlock::GetValue(size_t column_index, size_t row_index) const { return column_vectors[column_index]->GetValueByIndex(row_index); }

```

[↑ Back to docs](data_block_impl_cpp_docs.md)

### `GetValueByIndex`

```

Value DataBlock::GetValue(size_t column_index, size_t row_index) const { return column_vectors[column_index]->GetValueByIndex(row_index); }

```

[↑ Back to docs](data_block_impl_cpp_docs.md)

### `get`

```
    }
    if (input == nullptr || input_select.get() == nullptr) {
        UnrecoverableError("Invalid input data block or select");
```

[↑ Back to docs](data_block_impl_cpp_docs.md)

### `goes`

```
        if (maxbytes <= 0) {
            UnrecoverableError("ptr goes out of range when reading DataBlock");
        }
```

[↑ Back to docs](data_block_impl_cpp_docs.md)

### `governing`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](data_block_impl_cpp_docs.md)


## H

### `have`

```
    }
    bool have_flat_column_vector = false;
    size_t row_count = 0;
```

[↑ Back to docs](data_block_impl_cpp_docs.md)

### `have_flat_column_vector`

```
    }
    bool have_flat_column_vector = false;
    size_t row_count = 0;
```

[↑ Back to docs](data_block_impl_cpp_docs.md)

### `https`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](data_block_impl_cpp_docs.md)


## I

### `INVALID_SEGMENT_ID`

```
    for (u32 offset = 0; offset < row_count_; ++offset) {
        row_ids->emplace_back(INVALID_SEGMENT_ID, segment_offset_start + offset);
    }
```

[↑ Back to docs](data_block_impl_cpp_docs.md)

### `Inc`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](data_block_impl_cpp_docs.md)

### `InfiniFlow`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](data_block_impl_cpp_docs.md)

### `Init`

```
    auto data_block = std::make_unique<DataBlock>();
    data_block->Init(column_vectors);
    return data_block;
```

[↑ Back to docs](data_block_impl_cpp_docs.md)

### `Initialize`

```
        column_vectors.emplace_back(std::make_shared<ColumnVector>(input->column_vectors[idx]->data_type()));
        column_vectors.back()->Initializ...
```

[↑ Back to docs](data_block_impl_cpp_docs.md)

### `InsertVector`

```

void DataBlock::InsertVector(const std::shared_ptr<ColumnVector> &vector, size_t index) {
    column_vectors.insert(column_vectors.begin() + index, v...
```

[↑ Back to docs](data_block_impl_cpp_docs.md)

### `Invalid`

```
    if (input == nullptr || input_select.get() == nullptr) {
        UnrecoverableError("Invalid input data block or select");
    }
```

[↑ Back to docs](data_block_impl_cpp_docs.md)

### `i32`

```

i32 DataBlock::GetSizeInBytes() const {
    if (!finalized) {
```

[↑ Back to docs](data_block_impl_cpp_docs.md)

### `idx`

```

bool DataBlock::AppendColumns(const DataBlock &other, const std::vector<size_t> &column_idxes) {
    if (!initialized || !other.initialized) {
```

[↑ Back to docs](data_block_impl_cpp_docs.md)

### `impl`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](data_block_impl_cpp_docs.md)

### `implied`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](data_block_impl_cpp_docs.md)

### `import`

```

import :data_block;
import :selection;
```

[↑ Back to docs](data_block_impl_cpp_docs.md)

### `index`

```

Value DataBlock::GetValue(size_t column_index, size_t row_index) const { return column_vectors[column_index]->GetValueByIndex(row_index); }

```

[↑ Back to docs](data_block_impl_cpp_docs.md)

### `infinity`

```

module infinity_core:data_block.impl;

```

[↑ Back to docs](data_block_impl_cpp_docs.md)

### `infinity_core`

```

module infinity_core:data_block.impl;

```

[↑ Back to docs](data_block_impl_cpp_docs.md)

### `infinity_exception`

```
import :status;
import :infinity_exception;
import :column_vector;
```

[↑ Back to docs](data_block_impl_cpp_docs.md)

### `initialized`

```
bool DataBlock::AppendColumns(const DataBlock &other, const std::vector<size_t> &column_idxes) {
    if (!initialized || !other.initialized) {
       ...
```

[↑ Back to docs](data_block_impl_cpp_docs.md)

### `input`

```

void DataBlock::Init(const DataBlock *input, const std::shared_ptr<Selection> &input_select) {
    if (initialized) {
```

[↑ Back to docs](data_block_impl_cpp_docs.md)

### `input_select`

```

void DataBlock::Init(const DataBlock *input, const std::shared_ptr<Selection> &input_select) {
    if (initialized) {
```

[↑ Back to docs](data_block_impl_cpp_docs.md)

### `input_vectors`

```

void DataBlock::Init(const std::vector<std::shared_ptr<ColumnVector>> &input_vectors) {
    if (input_vectors.empty()) {
```

[↑ Back to docs](data_block_impl_cpp_docs.md)

### `insert`

```
    column_vectors.reserve(column_count_);
    column_vectors.insert(column_vectors.end(), other->column_vectors.begin(), other->column_vectors.end())...
```

[↑ Back to docs](data_block_impl_cpp_docs.md)

### `int`

```
    // Reset behavior:
    // Reset each column into just initialized status.
    // No data is appended into any column.
```

[↑ Back to docs](data_block_impl_cpp_docs.md)

### `into`

```
    // Reset behavior:
    // Reset each column into just initialized status.
    // No data is appended into any column.
```

[↑ Back to docs](data_block_impl_cpp_docs.md)

### `invalid`

```
    if (column_index >= column_count_) {
        UnrecoverableError(fmt::format("Attempt to access invalid column index: {} in column count: {}", colu...
```

[↑ Back to docs](data_block_impl_cpp_docs.md)

### `isn`

```
    if (!finalized) {
        UnrecoverableError("DataBlock isn't finalized.");
    }
```

[↑ Back to docs](data_block_impl_cpp_docs.md)


## J

### `just`

```
    // Reset behavior:
    // Reset each column into just initialized status.
    // No data is appended into any column.
```

[↑ Back to docs](data_block_impl_cpp_docs.md)


## K

### `KIND`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](data_block_impl_cpp_docs.md)


## L

### `LICENSE`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](data_block_impl_cpp_docs.md)

### `License`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](data_block_impl_cpp_docs.md)

### `Licensed`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](data_block_impl_cpp_docs.md)

### `LogicalType`

```
        column_vectors.emplace_back(std::make_shared<ColumnVector>(types[idx]));
        auto column_vector_type = (types[idx]->type() == LogicalType:...
```

[↑ Back to docs](data_block_impl_cpp_docs.md)

### `language`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](data_block_impl_cpp_docs.md)

### `larger`

```

// TODO: May cause error when capacity is larger than the originally allocated size
// TODO: Initialize() parameter may not be ColumnVectorType::kFla...
```

[↑ Back to docs](data_block_impl_cpp_docs.md)

### `law`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](data_block_impl_cpp_docs.md)

### `licenses`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](data_block_impl_cpp_docs.md)

### `limitations`

```
// See the License for the specific language governing permissions and
// limitations under the License.

```

[↑ Back to docs](data_block_impl_cpp_docs.md)

### `logical_type`

```
import serialize;
import logical_type;

```

[↑ Back to docs](data_block_impl_cpp_docs.md)


## M

### `Make`

```
    }
    std::shared_ptr<DataBlock> block = DataBlock::Make();
    block->Init(column_vectors);
```

[↑ Back to docs](data_block_impl_cpp_docs.md)

### `May`

```

// TODO: May cause error when capacity is larger than the originally allocated size
// TODO: Initialize() parameter may not be ColumnVectorType::kFla...
```

[↑ Back to docs](data_block_impl_cpp_docs.md)

### `make_shared`

```
    for (size_t idx = 0; idx < column_count_; ++idx) {
        column_vectors.emplace_back(std::make_shared<ColumnVector>(input->column_vectors[idx]->...
```

[↑ Back to docs](data_block_impl_cpp_docs.md)

### `make_unique`

```
    }
    auto data_block = std::make_unique<DataBlock>();
    data_block->Init(column_vectors);
```

[↑ Back to docs](data_block_impl_cpp_docs.md)

### `maxbytes`

```

std::shared_ptr<DataBlock> DataBlock::ReadAdv(const char *&ptr, i32 maxbytes) {
    const char *const ptr_end = ptr + maxbytes;
```

[↑ Back to docs](data_block_impl_cpp_docs.md)

### `may`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](data_block_impl_cpp_docs.md)

### `merge`

```
        UnrecoverableError(
            fmt::format("Attempt merge block with column count {} into block with column count {}", other->column_count(),...
```

[↑ Back to docs](data_block_impl_cpp_docs.md)

### `module`

```

module infinity_core:data_block.impl;

```

[↑ Back to docs](data_block_impl_cpp_docs.md)


## N

### `namespace`

```

namespace infinity {

```

[↑ Back to docs](data_block_impl_cpp_docs.md)

### `not`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](data_block_impl_cpp_docs.md)

### `nullptr`

```
    if (!finalized) {
        return nullptr;
    }
```

[↑ Back to docs](data_block_impl_cpp_docs.md)


## O

### `obtain`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](data_block_impl_cpp_docs.md)

### `offset`

```
    }
    u32 segment_offset_start = block_id * DEFAULT_BLOCK_CAPACITY;
    for (u32 offset = 0; offset < row_count_; ++offset) {
```

[↑ Back to docs](data_block_impl_cpp_docs.md)

### `old_vector_type`

```
    for (size_t i = 0; i < column_count_; ++i) {
        ColumnVectorType old_vector_type = column_vectors[i]->vector_type();
        column_vectors[i...
```

[↑ Back to docs](data_block_impl_cpp_docs.md)

### `operator`

```

bool DataBlock::operator==(const DataBlock &other) const {
    if (!this->initialized && !other.initialized)
```

[↑ Back to docs](data_block_impl_cpp_docs.md)

### `org`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](data_block_impl_cpp_docs.md)

### `originally`

```

// TODO: May cause error when capacity is larger than the originally allocated size
// TODO: Initialize() parameter may not be ColumnVectorType::kFla...
```

[↑ Back to docs](data_block_impl_cpp_docs.md)

### `other`

```

bool DataBlock::AppendColumns(const DataBlock &other, const std::vector<size_t> &column_idxes) {
    if (!initialized || !other.initialized) {
```

[↑ Back to docs](data_block_impl_cpp_docs.md)

### `out`

```
        if (maxbytes <= 0) {
            UnrecoverableError("ptr goes out of range when reading DataBlock");
        }
```

[↑ Back to docs](data_block_impl_cpp_docs.md)


## P

### `parameter`

```
// TODO: May cause error when capacity is larger than the originally allocated size
// TODO: Initialize() parameter may not be ColumnVectorType::kFlat...
```

[↑ Back to docs](data_block_impl_cpp_docs.md)

### `permissions`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](data_block_impl_cpp_docs.md)

### `ptr`

```

std::unique_ptr<DataBlock> DataBlock::Clone() const {
    if (!finalized) {
```

[↑ Back to docs](data_block_impl_cpp_docs.md)

### `ptr_end`

```
std::shared_ptr<DataBlock> DataBlock::ReadAdv(const char *&ptr, i32 maxbytes) {
    const char *const ptr_end = ptr + maxbytes;
    i32 column_count =...
```

[↑ Back to docs](data_block_impl_cpp_docs.md)

### `push_back`

```
    for (size_t idx : column_idxes) {
        column_vectors.push_back(other.column_vectors[idx]);
    }
```

[↑ Back to docs](data_block_impl_cpp_docs.md)


## R

### `ReadAdv`

```

std::shared_ptr<DataBlock> DataBlock::ReadAdv(const char *&ptr, i32 maxbytes) {
    const char *const ptr_end = ptr + maxbytes;
```

[↑ Back to docs](data_block_impl_cpp_docs.md)

### `ReadBufAdv`

```
    const char *const ptr_end = ptr + maxbytes;
    i32 column_count = ReadBufAdv<i32>(ptr);
    std::vector<std::shared_ptr<ColumnVector>> column_vec...
```

[↑ Back to docs](data_block_impl_cpp_docs.md)

### `Reset`

```

void DataBlock::Reset() {
    if (!initialized) {
```

[↑ Back to docs](data_block_impl_cpp_docs.md)

### `RowID`

```

void DataBlock::FillRowIDVector(std::shared_ptr<std::vector<RowID>> &row_ids, u32 block_id) const {
    if (!finalized) {
```

[↑ Back to docs](data_block_impl_cpp_docs.md)

### `range`

```
        if (maxbytes <= 0) {
            UnrecoverableError("ptr goes out of range when reading DataBlock");
        }
```

[↑ Back to docs](data_block_impl_cpp_docs.md)

### `reading`

```
        if (maxbytes <= 0) {
            UnrecoverableError("ptr goes out of range when reading DataBlock");
        }
```

[↑ Back to docs](data_block_impl_cpp_docs.md)

### `required`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](data_block_impl_cpp_docs.md)

### `reserve`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](data_block_impl_cpp_docs.md)

### `reserved`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](data_block_impl_cpp_docs.md)

### `reset`

```
    if (!initialized) {
        UnrecoverableError("Should not reset an uninitialized block.");
    }
```

[↑ Back to docs](data_block_impl_cpp_docs.md)

### `return`

```
    if (!initialized || !other.initialized) {
        return false;
    }
```

[↑ Back to docs](data_block_impl_cpp_docs.md)

### `rights`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](data_block_impl_cpp_docs.md)

### `row`

```
import data_type;
import row_id;
import serialize;
```

[↑ Back to docs](data_block_impl_cpp_docs.md)

### `row_count`

```
    }
    if (row_count_ != other.row_count_) {
        return false;
```

[↑ Back to docs](data_block_impl_cpp_docs.md)

### `row_count_`

```
    }
    if (row_count_ != other.row_count_) {
        return false;
```

[↑ Back to docs](data_block_impl_cpp_docs.md)

### `row_id`

```
import data_type;
import row_id;
import serialize;
```

[↑ Back to docs](data_block_impl_cpp_docs.md)

### `row_ids`

```

void DataBlock::FillRowIDVector(std::shared_ptr<std::vector<RowID>> &row_ids, u32 block_id) const {
    if (!finalized) {
```

[↑ Back to docs](data_block_impl_cpp_docs.md)

### `row_index`

```

Value DataBlock::GetValue(size_t column_index, size_t row_index) const { return column_vectors[column_index]->GetValueByIndex(row_index); }

```

[↑ Back to docs](data_block_impl_cpp_docs.md)


## S

### `See`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](data_block_impl_cpp_docs.md)

### `Selection`

```

void DataBlock::Init(const DataBlock *input, const std::shared_ptr<Selection> &input_select) {
    if (initialized) {
```

[↑ Back to docs](data_block_impl_cpp_docs.md)

### `SetValue`

```

void DataBlock::SetValue(size_t column_index, size_t row_index, const Value &val) {
    if (column_index >= column_count_) {
```

[↑ Back to docs](data_block_impl_cpp_docs.md)

### `SetValueByIndex`

```
    }
    column_vectors[column_index]->SetValueByIndex(row_index, val);
}
```

[↑ Back to docs](data_block_impl_cpp_docs.md)

### `Should`

```
    if (!initialized) {
        UnrecoverableError("Should not reset an uninitialized block.");
    }
```

[↑ Back to docs](data_block_impl_cpp_docs.md)

### `Size`

```
        if (column_vectors[idx]->vector_type() != ColumnVectorType::kConstant) {
            const size_t current_row_count = column_vectors[idx]->Siz...
```

[↑ Back to docs](data_block_impl_cpp_docs.md)

### `same`

```
            if (have_flat_column_vector && row_count != current_row_count) {
                UnrecoverableError("Column vectors in same data block hav...
```

[↑ Back to docs](data_block_impl_cpp_docs.md)

### `segment_offset_start`

```
    }
    u32 segment_offset_start = block_id * DEFAULT_BLOCK_CAPACITY;
    for (u32 offset = 0; offset < row_count_; ++offset) {
```

[↑ Back to docs](data_block_impl_cpp_docs.md)

### `select`

```
import :data_block;
import :selection;
import :status;
```

[↑ Back to docs](data_block_impl_cpp_docs.md)

### `selection`

```
import :data_block;
import :selection;
import :status;
```

[↑ Back to docs](data_block_impl_cpp_docs.md)

### `serialize`

```
import row_id;
import serialize;
import logical_type;
```

[↑ Back to docs](data_block_impl_cpp_docs.md)

### `shared_ptr`

```

void DataBlock::Init(const DataBlock *input, const std::shared_ptr<Selection> &input_select) {
    if (initialized) {
```

[↑ Back to docs](data_block_impl_cpp_docs.md)

### `size`

```

bool DataBlock::AppendColumns(const DataBlock &other, const std::vector<size_t> &column_idxes) {
    if (!initialized || !other.initialized) {
```

[↑ Back to docs](data_block_impl_cpp_docs.md)

### `size_t`

```

bool DataBlock::AppendColumns(const DataBlock &other, const std::vector<size_t> &column_idxes) {
    if (!initialized || !other.initialized) {
```

[↑ Back to docs](data_block_impl_cpp_docs.md)

### `sizeof`

```
    }
    i32 size = sizeof(i32);
    for (size_t i = 0; i < column_count_; i++) {
```

[↑ Back to docs](data_block_impl_cpp_docs.md)

### `software`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](data_block_impl_cpp_docs.md)

### `specific`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](data_block_impl_cpp_docs.md)

### `state`

```
//     if (!initialized) {
//         // Already in un-initialized state
//         return;
```

[↑ Back to docs](data_block_impl_cpp_docs.md)

### `status`

```
import :selection;
import :status;
import :infinity_exception;
```

[↑ Back to docs](data_block_impl_cpp_docs.md)

### `std`

```

import std;
import third_party;
```

[↑ Back to docs](data_block_impl_cpp_docs.md)

### `str`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](data_block_impl_cpp_docs.md)

### `string`

```

std::string DataBlock::ToString() const {
    std::stringstream ss;
```

[↑ Back to docs](data_block_impl_cpp_docs.md)

### `stringstream`

```
std::string DataBlock::ToString() const {
    std::stringstream ss;
    for (size_t idx = 0; idx < column_count_; ++idx) {
```

[↑ Back to docs](data_block_impl_cpp_docs.md)


## T

### `TODO`

```

// TODO: May cause error when capacity is larger than the originally allocated size
// TODO: Initialize() parameter may not be ColumnVectorType::kFla...
```

[↑ Back to docs](data_block_impl_cpp_docs.md)

### `ToBriefString`

```

std::string DataBlock::ToBriefString() const {
    std::stringstream ss;
```

[↑ Back to docs](data_block_impl_cpp_docs.md)

### `ToString`

```

std::string DataBlock::ToString() const {
    std::stringstream ss;
```

[↑ Back to docs](data_block_impl_cpp_docs.md)

### `than`

```

// TODO: May cause error when capacity is larger than the originally allocated size
// TODO: Initialize() parameter may not be ColumnVectorType::kFla...
```

[↑ Back to docs](data_block_impl_cpp_docs.md)

### `the`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](data_block_impl_cpp_docs.md)

### `third_party`

```
import std;
import third_party;

```

[↑ Back to docs](data_block_impl_cpp_docs.md)

### `this`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](data_block_impl_cpp_docs.md)

### `true`

```
    }
    return true;
}
```

[↑ Back to docs](data_block_impl_cpp_docs.md)

### `two`

```
    if (this->row_count_ != other->row_count_) {
        UnrecoverableError("Attempt to union two block with different row count");
    }
```

[↑ Back to docs](data_block_impl_cpp_docs.md)

### `type`

```

import data_type;
import row_id;
```

[↑ Back to docs](data_block_impl_cpp_docs.md)

### `types`

```

void DataBlock::Init(const std::vector<std::shared_ptr<DataType>> &types, size_t capacity) {
    if (initialized) {
```

[↑ Back to docs](data_block_impl_cpp_docs.md)


## U

### `UnInit`

```

// void DataBlock::UnInit() {
//     if (!initialized) {
```

[↑ Back to docs](data_block_impl_cpp_docs.md)

### `UnionWith`

```

void DataBlock::UnionWith(const std::shared_ptr<DataBlock> &other) {
    if (this->row_count_ != other->row_count_) {
```

[↑ Back to docs](data_block_impl_cpp_docs.md)

### `Unless`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](data_block_impl_cpp_docs.md)

### `UnrecoverableError`

```
    if (initialized) {
        UnrecoverableError("Data block was initialized before.");
    }
```

[↑ Back to docs](data_block_impl_cpp_docs.md)

### `u32`

```

void DataBlock::FillRowIDVector(std::shared_ptr<std::vector<RowID>> &row_ids, u32 block_id) const {
    if (!finalized) {
```

[↑ Back to docs](data_block_impl_cpp_docs.md)

### `under`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](data_block_impl_cpp_docs.md)

### `uninitialized`

```
    if (!initialized) {
        UnrecoverableError("Should not reset an uninitialized block.");
    }
```

[↑ Back to docs](data_block_impl_cpp_docs.md)

### `union`

```
    if (this->row_count_ != other->row_count_) {
        UnrecoverableError("Attempt to union two block with different row count");
    }
```

[↑ Back to docs](data_block_impl_cpp_docs.md)

### `unique_ptr`

```

std::unique_ptr<DataBlock> DataBlock::Clone() const {
    if (!finalized) {
```

[↑ Back to docs](data_block_impl_cpp_docs.md)

### `use`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](data_block_impl_cpp_docs.md)


## V

### `Value`

```

Value DataBlock::GetValue(size_t column_index, size_t row_index) const { return column_vectors[column_index]->GetValueByIndex(row_index); }

```

[↑ Back to docs](data_block_impl_cpp_docs.md)

### `Version`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](data_block_impl_cpp_docs.md)

### `val`

```
import :column_vector;
import :value;
import :default_values;
```

[↑ Back to docs](data_block_impl_cpp_docs.md)

### `value`

```
import :column_vector;
import :value;
import :default_values;
```

[↑ Back to docs](data_block_impl_cpp_docs.md)

### `value_ptr`

```

void DataBlock::AppendValueByPtr(size_t column_index, const char *value_ptr) {
    if (column_index >= column_count_) {
```

[↑ Back to docs](data_block_impl_cpp_docs.md)

### `vector`

```
import :infinity_exception;
import :column_vector;
import :value;
```

[↑ Back to docs](data_block_impl_cpp_docs.md)

### `vector_type`

```
        column_vectors.emplace_back(std::make_shared<ColumnVector>(types[idx]));
        auto column_vector_type = (types[idx]->type() == LogicalType:...
```

[↑ Back to docs](data_block_impl_cpp_docs.md)

### `vectors`

```
    for (size_t idx : column_idxes) {
        column_vectors.push_back(other.column_vectors[idx]);
    }
```

[↑ Back to docs](data_block_impl_cpp_docs.md)

### `void`

```

void DataBlock::Init(const DataBlock *input, const std::shared_ptr<Selection> &input_select) {
    if (initialized) {
```

[↑ Back to docs](data_block_impl_cpp_docs.md)


## W

### `WARRANTIES`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](data_block_impl_cpp_docs.md)

### `WITHOUT`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](data_block_impl_cpp_docs.md)

### `WriteAdv`

```

void DataBlock::WriteAdv(char *&ptr) const {
    if (!finalized) {
```

[↑ Back to docs](data_block_impl_cpp_docs.md)

### `WriteBufAdv`

```
    }
    WriteBufAdv<i32>(ptr, column_count_);
    for (size_t i = 0; i < column_count_; i++) {
```

[↑ Back to docs](data_block_impl_cpp_docs.md)

### `was`

```
    if (initialized) {
        UnrecoverableError("Data block was initialized before.");
    }
```

[↑ Back to docs](data_block_impl_cpp_docs.md)

### `when`

```

// TODO: May cause error when capacity is larger than the originally allocated size
// TODO: Initialize() parameter may not be ColumnVectorType::kFla...
```

[↑ Back to docs](data_block_impl_cpp_docs.md)

### `which`

```
        UnrecoverableError(fmt::format("Attempt append block with row count {} into block with row count {}, "
                                       ...
```

[↑ Back to docs](data_block_impl_cpp_docs.md)

### `with`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](data_block_impl_cpp_docs.md)

### `writing`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](data_block_impl_cpp_docs.md)

### `www`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](data_block_impl_cpp_docs.md)


## Y

### `You`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](data_block_impl_cpp_docs.md)

### `you`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](data_block_impl_cpp_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
