# Keywords Index: data_table_impl.cpp

**Source:** `src/storage/data_table_impl.cpp`
**Total Keywords:** 184

---


## A

### `ANY`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](data_table_impl_cpp_docs.md)

### `Aggregate`

```
//             return "GroupBy";
//         case TableType::kAggregate:
//             return "Aggregate";
```

[↑ Back to docs](data_table_impl_cpp_docs.md)

### `All`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](data_table_impl_cpp_docs.md)

### `Apache`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](data_table_impl_cpp_docs.md)

### `Append`

```

void DataTable::Append(const std::shared_ptr<DataBlock> &data_block) {
    data_blocks_.emplace_back(data_block);
```

[↑ Back to docs](data_table_impl_cpp_docs.md)

### `AppendValue`

```
    data_block->Init(column_types);
    data_block->AppendValue(0, Value::MakeBigInt(count));
    data_block->AppendValue(1, Value::MakeBigInt(sum));
```

[↑ Back to docs](data_table_impl_cpp_docs.md)

### `AppendWith`

```
            if (append_count) {
                data_block->AppendWith(input_block, block_offset, append_count);
            }
```

[↑ Back to docs](data_table_impl_cpp_docs.md)

### `agreed`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](data_table_impl_cpp_docs.md)

### `and`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](data_table_impl_cpp_docs.md)

### `apache`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](data_table_impl_cpp_docs.md)

### `append_count`

```
        while (block_offset < input_block->row_count()) {
            size_t append_count = std::min(data_block->available_capacity(), input_block->ro...
```

[↑ Back to docs](data_table_impl_cpp_docs.md)

### `applicable`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](data_table_impl_cpp_docs.md)

### `auto`

```
    }
    auto types = data_blocks_[0]->types();
    std::vector<std::shared_ptr<DataBlock>> data_blocks = std::move(data_blocks_);
```

[↑ Back to docs](data_table_impl_cpp_docs.md)

### `available_capacity`

```
        while (block_offset < input_block->row_count()) {
            size_t append_count = std::min(data_block->available_capacity(), input_block->ro...
```

[↑ Back to docs](data_table_impl_cpp_docs.md)


## B

### `BASIS`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](data_table_impl_cpp_docs.md)

### `BaseTable`

```
DataTable::DataTable(std::shared_ptr<TableDef> table_def_ptr, TableType type)
    : BaseTable(table_def_ptr->schema_name(), table_def_ptr->table_name(...
```

[↑ Back to docs](data_table_impl_cpp_docs.md)

### `Block`

```
//     for (size_t idx = 0; idx < block_count; ++idx) {
//         ss << "Block " << idx << std::endl;
//         ss << data_blocks_[idx]->ToString();
```

[↑ Back to docs](data_table_impl_cpp_docs.md)

### `back`

```
void DataTable::Append(const std::shared_ptr<DataBlock> &data_block) {
    data_blocks_.emplace_back(data_block);
    UpdateRowCount(data_block->row_c...
```

[↑ Back to docs](data_table_impl_cpp_docs.md)

### `block`

```
import :infinity_exception;
import :data_block;
import :table_def;
```

[↑ Back to docs](data_table_impl_cpp_docs.md)

### `block_capacity`

```

void DataTable::ShrinkBlocks(size_t block_capacity) {
    if (data_blocks_.empty()) {
```

[↑ Back to docs](data_table_impl_cpp_docs.md)

### `block_count`

```
//
//     size_t block_count = data_blocks_.size();
//     for (size_t idx = 0; idx < block_count; ++idx) {
```

[↑ Back to docs](data_table_impl_cpp_docs.md)

### `block_i`

```
    data_block->Init(types, block_capacity);
    for (size_t block_i = 0; block_i < data_blocks.size(); ++block_i) {
        size_t block_offset = 0;
```

[↑ Back to docs](data_table_impl_cpp_docs.md)

### `block_offset`

```
    for (size_t block_i = 0; block_i < data_blocks.size(); ++block_i) {
        size_t block_offset = 0;
        auto *input_block = data_blocks[block...
```

[↑ Back to docs](data_table_impl_cpp_docs.md)

### `break`

```
//             UnrecoverableError("Unexpected table type: Invalid");
//             break;
//         }
```

[↑ Back to docs](data_table_impl_cpp_docs.md)


## C

### `CONDITIONS`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](data_table_impl_cpp_docs.md)

### `Can`

```
    if (this->row_count_ != other->row_count_) {
        UnrecoverableError(fmt::format("Can't union two table with different row count {}:{}.", this-...
```

[↑ Back to docs](data_table_impl_cpp_docs.md)

### `ColumnCount`

```

size_t DataTable::ColumnCount() const { return definition_ptr_->column_count(); }

```

[↑ Back to docs](data_table_impl_cpp_docs.md)

### `ColumnDef`

```

std::shared_ptr<DataTable> DataTable::MakeResultTable(const std::vector<std::shared_ptr<ColumnDef>> &column_defs) {
    std::shared_ptr<TableDef> res...
```

[↑ Back to docs](data_table_impl_cpp_docs.md)

### `ConstraintType`

```
    column_defs.emplace_back(
        std::make_shared<ColumnDef>(0, std::make_shared<DataType>(LogicalType::kBigInt, nullptr), "count", std::set<Cons...
```

[↑ Back to docs](data_table_impl_cpp_docs.md)

### `Copyright`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](data_table_impl_cpp_docs.md)

### `CrossProduct`

```
//             return "Aggregate";
//         case TableType::kCrossProduct:
//             return "CrossProduct";
```

[↑ Back to docs](data_table_impl_cpp_docs.md)

### `case`

```
//     switch (type) {
//         case TableType::kInvalid: {
//             UnrecoverableError("Unexpected table type: Invalid");
```

[↑ Back to docs](data_table_impl_cpp_docs.md)

### `column_count`

```

size_t DataTable::ColumnCount() const { return definition_ptr_->column_count(); }

```

[↑ Back to docs](data_table_impl_cpp_docs.md)

### `column_def`

```
import logical_type;
import column_def;
import row_id;
```

[↑ Back to docs](data_table_impl_cpp_docs.md)

### `column_defs`

```

std::shared_ptr<DataTable> DataTable::MakeResultTable(const std::vector<std::shared_ptr<ColumnDef>> &column_defs) {
    std::shared_ptr<TableDef> res...
```

[↑ Back to docs](data_table_impl_cpp_docs.md)

### `column_types`

```
    std::shared_ptr<DataBlock> data_block = DataBlock::Make();
    std::vector<std::shared_ptr<DataType>> column_types;
    column_types.emplace_back(...
```

[↑ Back to docs](data_table_impl_cpp_docs.md)

### `columns`

```

const std::string &DataTable::GetColumnNameById(size_t idx) const { return definition_ptr_->columns()[idx]->name(); }

```

[↑ Back to docs](data_table_impl_cpp_docs.md)

### `compliance`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](data_table_impl_cpp_docs.md)

### `const`

```

// std::string DataTable::ToString() const {
//     std::stringstream ss;
```

[↑ Back to docs](data_table_impl_cpp_docs.md)

### `copy`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](data_table_impl_cpp_docs.md)

### `count`

```
//     ss << definition_ptr_->ToString();
//     ss << "Table type: " << TableTypeToString(type_) << " Row count: " << row_count_ << std::endl;
//
```

[↑ Back to docs](data_table_impl_cpp_docs.md)


## D

### `DataBlock`

```

void DataTable::Append(const std::shared_ptr<DataBlock> &data_block) {
    data_blocks_.emplace_back(data_block);
```

[↑ Back to docs](data_table_impl_cpp_docs.md)

### `DataTable`

```
//         }
//         case TableType::kDataTable:
//             return "DataTable";
```

[↑ Back to docs](data_table_impl_cpp_docs.md)

### `DataType`

```
    column_defs.emplace_back(
        std::make_shared<ColumnDef>(0, std::make_shared<DataType>(LogicalType::kBigInt, nullptr), "count", std::set<Cons...
```

[↑ Back to docs](data_table_impl_cpp_docs.md)

### `data_block`

```
import :infinity_exception;
import :data_block;
import :table_def;
```

[↑ Back to docs](data_table_impl_cpp_docs.md)

### `data_blocks`

```
//
//     size_t block_count = data_blocks_.size();
//     for (size_t idx = 0; idx < block_count; ++idx) {
```

[↑ Back to docs](data_table_impl_cpp_docs.md)

### `data_blocks_`

```
//
//     size_t block_count = data_blocks_.size();
//     for (size_t idx = 0; idx < block_count; ++idx) {
```

[↑ Back to docs](data_table_impl_cpp_docs.md)

### `data_table`

```

module infinity_core:data_table.impl;

```

[↑ Back to docs](data_table_impl_cpp_docs.md)

### `data_type`

```
import row_id;
import data_type;

```

[↑ Back to docs](data_table_impl_cpp_docs.md)

### `definition_ptr_`

```
//     std::stringstream ss;
//     ss << definition_ptr_->ToString();
//     ss << "Table type: " << TableTypeToString(type_) << " Row count: " << ro...
```

[↑ Back to docs](data_table_impl_cpp_docs.md)

### `different`

```
    if (this->row_count_ != other->row_count_) {
        UnrecoverableError(fmt::format("Can't union two table with different row count {}:{}.", this-...
```

[↑ Back to docs](data_table_impl_cpp_docs.md)

### `distributed`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](data_table_impl_cpp_docs.md)


## E

### `either`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](data_table_impl_cpp_docs.md)

### `emplace_back`

```
void DataTable::Append(const std::shared_ptr<DataBlock> &data_block) {
    data_blocks_.emplace_back(data_block);
    UpdateRowCount(data_block->row_c...
```

[↑ Back to docs](data_table_impl_cpp_docs.md)

### `empty`

```
void DataTable::ShrinkBlocks(size_t block_capacity) {
    if (data_blocks_.empty()) {
        return;
```

[↑ Back to docs](data_table_impl_cpp_docs.md)

### `endl`

```
//     ss << definition_ptr_->ToString();
//     ss << "Table type: " << TableTypeToString(type_) << " Row count: " << row_count_ << std::endl;
//
```

[↑ Back to docs](data_table_impl_cpp_docs.md)

### `error`

```
//     }
//     UnrecoverableError("Unexpected error.");
//
```

[↑ Back to docs](data_table_impl_cpp_docs.md)

### `except`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](data_table_impl_cpp_docs.md)

### `express`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](data_table_impl_cpp_docs.md)


## F

### `FillRowIDVector`

```
    for (size_t idx = 0; idx < block_count; ++idx) {
        data_blocks_[idx]->FillRowIDVector(result, idx);
    }
```

[↑ Back to docs](data_table_impl_cpp_docs.md)

### `Finalize`

```
    data_block->AppendValue(1, Value::MakeBigInt(sum));
    data_block->Finalize();
    result_table->Append(data_block);
```

[↑ Back to docs](data_table_impl_cpp_docs.md)

### `file`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](data_table_impl_cpp_docs.md)

### `fmt`

```
    if (this->row_count_ != other->row_count_) {
        UnrecoverableError(fmt::format("Can't union two table with different row count {}:{}.", this-...
```

[↑ Back to docs](data_table_impl_cpp_docs.md)

### `for`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](data_table_impl_cpp_docs.md)

### `format`

```
    if (this->row_count_ != other->row_count_) {
        UnrecoverableError(fmt::format("Can't union two table with different row count {}:{}.", this-...
```

[↑ Back to docs](data_table_impl_cpp_docs.md)


## G

### `GetColumnNameById`

```

const std::string &DataTable::GetColumnNameById(size_t idx) const { return definition_ptr_->columns()[idx]->name(); }

```

[↑ Back to docs](data_table_impl_cpp_docs.md)

### `GetColumnTypeById`

```

std::shared_ptr<DataType> DataTable::GetColumnTypeById(size_t idx) const { return definition_ptr_->columns()[idx]->type(); }

```

[↑ Back to docs](data_table_impl_cpp_docs.md)

### `GetRowIDVector`

```

std::shared_ptr<std::vector<RowID>> DataTable::GetRowIDVector() const {
    size_t block_count = data_blocks_.size();
```

[↑ Back to docs](data_table_impl_cpp_docs.md)

### `GroupBy`

```
//             return "OrderBy";
//         case TableType::kGroupBy:
//             return "GroupBy";
```

[↑ Back to docs](data_table_impl_cpp_docs.md)

### `get`

```
    data_blocks_.emplace_back(DataBlock::MakeUniquePtr());
    auto *data_block = data_blocks_.back().get();
    data_block->Init(types, block_capacit...
```

[↑ Back to docs](data_table_impl_cpp_docs.md)

### `governing`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](data_table_impl_cpp_docs.md)


## H

### `https`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](data_table_impl_cpp_docs.md)


## I

### `Inc`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](data_table_impl_cpp_docs.md)

### `InfiniFlow`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](data_table_impl_cpp_docs.md)

### `Init`

```
    column_types.emplace_back(std::make_shared<DataType>(LogicalType::kBigInt));
    data_block->Init(column_types);
    data_block->AppendValue(0, Va...
```

[↑ Back to docs](data_table_impl_cpp_docs.md)

### `Intermediate`

```
//             return "DataTable";
//         case TableType::kIntermediate:
//             return "Intermediate";
```

[↑ Back to docs](data_table_impl_cpp_docs.md)

### `Invalid`

```
//     switch (type) {
//         case TableType::kInvalid: {
//             UnrecoverableError("Unexpected table type: Invalid");
```

[↑ Back to docs](data_table_impl_cpp_docs.md)

### `idx`

```
//     size_t block_count = data_blocks_.size();
//     for (size_t idx = 0; idx < block_count; ++idx) {
//         ss << "Block " << idx << std::endl...
```

[↑ Back to docs](data_table_impl_cpp_docs.md)

### `impl`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](data_table_impl_cpp_docs.md)

### `implied`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](data_table_impl_cpp_docs.md)

### `import`

```

import :data_table;
import :infinity_exception;
```

[↑ Back to docs](data_table_impl_cpp_docs.md)

### `infinity`

```

module infinity_core:data_table.impl;

```

[↑ Back to docs](data_table_impl_cpp_docs.md)

### `infinity_core`

```

module infinity_core:data_table.impl;

```

[↑ Back to docs](data_table_impl_cpp_docs.md)

### `infinity_exception`

```
import :data_table;
import :infinity_exception;
import :data_block;
```

[↑ Back to docs](data_table_impl_cpp_docs.md)

### `input_block`

```
        size_t block_offset = 0;
        auto *input_block = data_blocks[block_i].get();
        while (block_offset < input_block->row_count()) {
```

[↑ Back to docs](data_table_impl_cpp_docs.md)


## K

### `KIND`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](data_table_impl_cpp_docs.md)


## L

### `LICENSE`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](data_table_impl_cpp_docs.md)

### `License`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](data_table_impl_cpp_docs.md)

### `Licensed`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](data_table_impl_cpp_docs.md)

### `LogicalType`

```
    column_defs.emplace_back(
        std::make_shared<ColumnDef>(0, std::make_shared<DataType>(LogicalType::kBigInt, nullptr), "count", std::set<Cons...
```

[↑ Back to docs](data_table_impl_cpp_docs.md)

### `language`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](data_table_impl_cpp_docs.md)

### `law`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](data_table_impl_cpp_docs.md)

### `licenses`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](data_table_impl_cpp_docs.md)

### `limitations`

```
// See the License for the specific language governing permissions and
// limitations under the License.

```

[↑ Back to docs](data_table_impl_cpp_docs.md)

### `logical_type`

```

import logical_type;
import column_def;
```

[↑ Back to docs](data_table_impl_cpp_docs.md)


## M

### `Make`

```

std::shared_ptr<DataTable> DataTable::Make(std::shared_ptr<TableDef> table_def_ptr, TableType type) {
    return std::make_shared<DataTable>(std::mov...
```

[↑ Back to docs](data_table_impl_cpp_docs.md)

### `MakeBigInt`

```
    data_block->Init(column_types);
    data_block->AppendValue(0, Value::MakeBigInt(count));
    data_block->AppendValue(1, Value::MakeBigInt(sum));
```

[↑ Back to docs](data_table_impl_cpp_docs.md)

### `MakeEmptyResultTable`

```

std::shared_ptr<DataTable> DataTable::MakeEmptyResultTable() {
    std::shared_ptr<TableDef> result_table_def_ptr = TableDef::Make(nullptr, nullptr, ...
```

[↑ Back to docs](data_table_impl_cpp_docs.md)

### `MakeResultTable`

```

std::shared_ptr<DataTable> DataTable::MakeResultTable(const std::vector<std::shared_ptr<ColumnDef>> &column_defs) {
    std::shared_ptr<TableDef> res...
```

[↑ Back to docs](data_table_impl_cpp_docs.md)

### `MakeSummaryResultTable`

```

std::shared_ptr<DataTable> DataTable::MakeSummaryResultTable(u64 count, u64 sum) {
    std::vector<std::shared_ptr<ColumnDef>> column_defs;
```

[↑ Back to docs](data_table_impl_cpp_docs.md)

### `MakeUniquePtr`

```

    data_blocks_.emplace_back(DataBlock::MakeUniquePtr());
    auto *data_block = data_blocks_.back().get();
```

[↑ Back to docs](data_table_impl_cpp_docs.md)

### `make_shared`

```
    size_t block_count = data_blocks_.size();
    std::shared_ptr<std::vector<RowID>> result = std::make_shared<std::vector<RowID>>();
    result->res...
```

[↑ Back to docs](data_table_impl_cpp_docs.md)

### `may`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](data_table_impl_cpp_docs.md)

### `min`

```
        while (block_offset < input_block->row_count()) {
            size_t append_count = std::min(data_block->available_capacity(), input_block->ro...
```

[↑ Back to docs](data_table_impl_cpp_docs.md)

### `module`

```

module infinity_core:data_table.impl;

```

[↑ Back to docs](data_table_impl_cpp_docs.md)

### `move`

```
std::shared_ptr<DataTable> DataTable::Make(std::shared_ptr<TableDef> table_def_ptr, TableType type) {
    return std::make_shared<DataTable>(std::move...
```

[↑ Back to docs](data_table_impl_cpp_docs.md)


## N

### `name`

```

namespace infinity {

```

[↑ Back to docs](data_table_impl_cpp_docs.md)

### `namespace`

```

namespace infinity {

```

[↑ Back to docs](data_table_impl_cpp_docs.md)

### `not`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](data_table_impl_cpp_docs.md)

### `nullptr`

```
std::shared_ptr<DataTable> DataTable::MakeResultTable(const std::vector<std::shared_ptr<ColumnDef>> &column_defs) {
    std::shared_ptr<TableDef> resu...
```

[↑ Back to docs](data_table_impl_cpp_docs.md)


## O

### `OrderBy`

```
//             return "Result";
//         case TableType::kOrderBy:
//             return "OrderBy";
```

[↑ Back to docs](data_table_impl_cpp_docs.md)

### `obtain`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](data_table_impl_cpp_docs.md)

### `org`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](data_table_impl_cpp_docs.md)

### `other`

```

void DataTable::UnionWith(const std::shared_ptr<DataTable> &other) {
    if (this->row_count_ != other->row_count_) {
```

[↑ Back to docs](data_table_impl_cpp_docs.md)


## P

### `permissions`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](data_table_impl_cpp_docs.md)


## R

### `Result`

```
//             return "Intermediate";
//         case TableType::kResult:
//             return "Result";
```

[↑ Back to docs](data_table_impl_cpp_docs.md)

### `Row`

```
//     ss << definition_ptr_->ToString();
//     ss << "Table type: " << TableTypeToString(type_) << " Row count: " << row_count_ << std::endl;
//
```

[↑ Back to docs](data_table_impl_cpp_docs.md)

### `RowID`

```

std::shared_ptr<std::vector<RowID>> DataTable::GetRowIDVector() const {
    size_t block_count = data_blocks_.size();
```

[↑ Back to docs](data_table_impl_cpp_docs.md)

### `required`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](data_table_impl_cpp_docs.md)

### `reserve`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](data_table_impl_cpp_docs.md)

### `reserved`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](data_table_impl_cpp_docs.md)

### `result`

```
    size_t block_count = data_blocks_.size();
    std::shared_ptr<std::vector<RowID>> result = std::make_shared<std::vector<RowID>>();
    result->res...
```

[↑ Back to docs](data_table_impl_cpp_docs.md)

### `result_table`

```
std::shared_ptr<DataTable> DataTable::MakeResultTable(const std::vector<std::shared_ptr<ColumnDef>> &column_defs) {
    std::shared_ptr<TableDef> resu...
```

[↑ Back to docs](data_table_impl_cpp_docs.md)

### `result_table_def_ptr`

```
std::shared_ptr<DataTable> DataTable::MakeResultTable(const std::vector<std::shared_ptr<ColumnDef>> &column_defs) {
    std::shared_ptr<TableDef> resu...
```

[↑ Back to docs](data_table_impl_cpp_docs.md)

### `return`

```
//         case TableType::kDataTable:
//             return "DataTable";
//         case TableType::kIntermediate:
```

[↑ Back to docs](data_table_impl_cpp_docs.md)

### `rights`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](data_table_impl_cpp_docs.md)

### `row`

```
import column_def;
import row_id;
import data_type;
```

[↑ Back to docs](data_table_impl_cpp_docs.md)

### `row_count`

```
//     ss << definition_ptr_->ToString();
//     ss << "Table type: " << TableTypeToString(type_) << " Row count: " << row_count_ << std::endl;
//
```

[↑ Back to docs](data_table_impl_cpp_docs.md)

### `row_count_`

```
//     ss << definition_ptr_->ToString();
//     ss << "Table type: " << TableTypeToString(type_) << " Row count: " << row_count_ << std::endl;
//
```

[↑ Back to docs](data_table_impl_cpp_docs.md)

### `row_id`

```
import column_def;
import row_id;
import data_type;
```

[↑ Back to docs](data_table_impl_cpp_docs.md)


## S

### `See`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](data_table_impl_cpp_docs.md)

### `ShrinkBlocks`

```

void DataTable::ShrinkBlocks(size_t block_capacity) {
    if (data_blocks_.empty()) {
```

[↑ Back to docs](data_table_impl_cpp_docs.md)

### `schema_name`

```
DataTable::DataTable(std::shared_ptr<TableDef> table_def_ptr, TableType type)
    : BaseTable(table_def_ptr->schema_name(), table_def_ptr->table_name(...
```

[↑ Back to docs](data_table_impl_cpp_docs.md)

### `set`

```
    column_defs.emplace_back(
        std::make_shared<ColumnDef>(0, std::make_shared<DataType>(LogicalType::kBigInt, nullptr), "count", std::set<Cons...
```

[↑ Back to docs](data_table_impl_cpp_docs.md)

### `shared_ptr`

```

std::shared_ptr<std::vector<RowID>> DataTable::GetRowIDVector() const {
    size_t block_count = data_blocks_.size();
```

[↑ Back to docs](data_table_impl_cpp_docs.md)

### `size`

```
//
//     size_t block_count = data_blocks_.size();
//     for (size_t idx = 0; idx < block_count; ++idx) {
```

[↑ Back to docs](data_table_impl_cpp_docs.md)

### `size_t`

```
//
//     size_t block_count = data_blocks_.size();
//     for (size_t idx = 0; idx < block_count; ++idx) {
```

[↑ Back to docs](data_table_impl_cpp_docs.md)

### `software`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](data_table_impl_cpp_docs.md)

### `specific`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](data_table_impl_cpp_docs.md)

### `static`

```

// static std::string TableTypeToString(TableType type) {
//     switch (type) {
```

[↑ Back to docs](data_table_impl_cpp_docs.md)

### `std`

```

import std;
import third_party;
```

[↑ Back to docs](data_table_impl_cpp_docs.md)

### `str`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](data_table_impl_cpp_docs.md)

### `string`

```

// static std::string TableTypeToString(TableType type) {
//     switch (type) {
```

[↑ Back to docs](data_table_impl_cpp_docs.md)

### `stringstream`

```
// std::string DataTable::ToString() const {
//     std::stringstream ss;
//     ss << definition_ptr_->ToString();
```

[↑ Back to docs](data_table_impl_cpp_docs.md)

### `sum`

```

std::shared_ptr<DataTable> DataTable::MakeSummaryResultTable(u64 count, u64 sum) {
    std::vector<std::shared_ptr<ColumnDef>> column_defs;
```

[↑ Back to docs](data_table_impl_cpp_docs.md)

### `switch`

```
// static std::string TableTypeToString(TableType type) {
//     switch (type) {
//         case TableType::kInvalid: {
```

[↑ Back to docs](data_table_impl_cpp_docs.md)


## T

### `Table`

```

// static std::string TableTypeToString(TableType type) {
//     switch (type) {
```

[↑ Back to docs](data_table_impl_cpp_docs.md)

### `TableDef`

```

std::shared_ptr<DataTable> DataTable::Make(std::shared_ptr<TableDef> table_def_ptr, TableType type) {
    return std::make_shared<DataTable>(std::mov...
```

[↑ Back to docs](data_table_impl_cpp_docs.md)

### `TableType`

```

// static std::string TableTypeToString(TableType type) {
//     switch (type) {
```

[↑ Back to docs](data_table_impl_cpp_docs.md)

### `TableTypeToString`

```

// static std::string TableTypeToString(TableType type) {
//     switch (type) {
```

[↑ Back to docs](data_table_impl_cpp_docs.md)

### `ToString`

```

// static std::string TableTypeToString(TableType type) {
//     switch (type) {
```

[↑ Back to docs](data_table_impl_cpp_docs.md)

### `table`

```

module infinity_core:data_table.impl;

```

[↑ Back to docs](data_table_impl_cpp_docs.md)

### `table_def`

```
import :data_block;
import :table_def;
import :value;
```

[↑ Back to docs](data_table_impl_cpp_docs.md)

### `table_def_ptr`

```

std::shared_ptr<DataTable> DataTable::Make(std::shared_ptr<TableDef> table_def_ptr, TableType type) {
    return std::make_shared<DataTable>(std::mov...
```

[↑ Back to docs](data_table_impl_cpp_docs.md)

### `table_name`

```
DataTable::DataTable(std::shared_ptr<TableDef> table_def_ptr, TableType type)
    : BaseTable(table_def_ptr->schema_name(), table_def_ptr->table_name(...
```

[↑ Back to docs](data_table_impl_cpp_docs.md)

### `the`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](data_table_impl_cpp_docs.md)

### `third_party`

```
import std;
import third_party;

```

[↑ Back to docs](data_table_impl_cpp_docs.md)

### `this`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](data_table_impl_cpp_docs.md)

### `two`

```
    if (this->row_count_ != other->row_count_) {
        UnrecoverableError(fmt::format("Can't union two table with different row count {}:{}.", this-...
```

[↑ Back to docs](data_table_impl_cpp_docs.md)

### `type`

```

import logical_type;
import column_def;
```

[↑ Back to docs](data_table_impl_cpp_docs.md)

### `type_`

```
//     ss << definition_ptr_->ToString();
//     ss << "Table type: " << TableTypeToString(type_) << " Row count: " << row_count_ << std::endl;
//
```

[↑ Back to docs](data_table_impl_cpp_docs.md)

### `types`

```
    std::shared_ptr<DataBlock> data_block = DataBlock::Make();
    std::vector<std::shared_ptr<DataType>> column_types;
    column_types.emplace_back(...
```

[↑ Back to docs](data_table_impl_cpp_docs.md)


## U

### `Unexpected`

```
//         case TableType::kInvalid: {
//             UnrecoverableError("Unexpected table type: Invalid");
//             break;
```

[↑ Back to docs](data_table_impl_cpp_docs.md)

### `UnionWith`

```

void DataTable::UnionWith(const std::shared_ptr<DataTable> &other) {
    if (this->row_count_ != other->row_count_) {
```

[↑ Back to docs](data_table_impl_cpp_docs.md)

### `Unless`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](data_table_impl_cpp_docs.md)

### `UnrecoverableError`

```
//         case TableType::kInvalid: {
//             UnrecoverableError("Unexpected table type: Invalid");
//             break;
```

[↑ Back to docs](data_table_impl_cpp_docs.md)

### `UpdateRowCount`

```
    data_blocks_.emplace_back(data_block);
    UpdateRowCount(data_block->row_count());
}
```

[↑ Back to docs](data_table_impl_cpp_docs.md)

### `u64`

```

std::shared_ptr<DataTable> DataTable::MakeSummaryResultTable(u64 count, u64 sum) {
    std::vector<std::shared_ptr<ColumnDef>> column_defs;
```

[↑ Back to docs](data_table_impl_cpp_docs.md)

### `under`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](data_table_impl_cpp_docs.md)

### `union`

```
    if (this->row_count_ != other->row_count_) {
        UnrecoverableError(fmt::format("Can't union two table with different row count {}:{}.", this-...
```

[↑ Back to docs](data_table_impl_cpp_docs.md)

### `use`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](data_table_impl_cpp_docs.md)


## V

### `Value`

```
    data_block->Init(column_types);
    data_block->AppendValue(0, Value::MakeBigInt(count));
    data_block->AppendValue(1, Value::MakeBigInt(sum));
```

[↑ Back to docs](data_table_impl_cpp_docs.md)

### `Version`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](data_table_impl_cpp_docs.md)

### `value`

```
import :table_def;
import :value;

```

[↑ Back to docs](data_table_impl_cpp_docs.md)

### `vector`

```

std::shared_ptr<std::vector<RowID>> DataTable::GetRowIDVector() const {
    size_t block_count = data_blocks_.size();
```

[↑ Back to docs](data_table_impl_cpp_docs.md)

### `void`

```

void DataTable::UnionWith(const std::shared_ptr<DataTable> &other) {
    if (this->row_count_ != other->row_count_) {
```

[↑ Back to docs](data_table_impl_cpp_docs.md)


## W

### `WARRANTIES`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](data_table_impl_cpp_docs.md)

### `WITHOUT`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](data_table_impl_cpp_docs.md)

### `while`

```
        auto *input_block = data_blocks[block_i].get();
        while (block_offset < input_block->row_count()) {
            size_t append_count = st...
```

[↑ Back to docs](data_table_impl_cpp_docs.md)

### `with`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](data_table_impl_cpp_docs.md)

### `writing`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](data_table_impl_cpp_docs.md)

### `www`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](data_table_impl_cpp_docs.md)


## Y

### `You`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](data_table_impl_cpp_docs.md)

### `you`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](data_table_impl_cpp_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
