# Keywords Index: table_ut.cpp

**Source:** `src/unit_test/storage/definition/table_ut.cpp`
**Total Keywords:** 155

---


## A

### `ANY`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](table_ut_cpp_docs.md)

### `All`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](table_ut_cpp_docs.md)

### `Apache`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](table_ut_cpp_docs.md)

### `Append`

```
            Value v1 = Value::MakeBool(row_id % 2 == 0);
            data_block->column_vectors[0]->AppendValue(v1);
            Value v2 = Value::Mak...
```

[↑ Back to docs](table_ut_cpp_docs.md)

### `AppendValue`

```
            Value v1 = Value::MakeBool(row_id % 2 == 0);
            data_block->column_vectors[0]->AppendValue(v1);
            Value v2 = Value::Mak...
```

[↑ Back to docs](table_ut_cpp_docs.md)

### `agreed`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](table_ut_cpp_docs.md)

### `and`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](table_ut_cpp_docs.md)

### `apache`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](table_ut_cpp_docs.md)

### `applicable`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](table_ut_cpp_docs.md)

### `auto`

```
    std::string col_name = "col1";
    auto col_def = std::make_shared<ColumnDef>(0, col_type, col_name, std::set<ConstraintType>());

```

[↑ Back to docs](table_ut_cpp_docs.md)


## B

### `BASIS`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](table_ut_cpp_docs.md)

### `BaseTest`

```
using namespace infinity;
class TableTest : public BaseTest {};

```

[↑ Back to docs](table_ut_cpp_docs.md)

### `BigIntT`

```
        for (i64 row_id = 0; row_id < row_count; ++row_id) {
            EXPECT_EQ(((BigIntT *)column2->data())[row_id], row_id);
        }
```

[↑ Back to docs](table_ut_cpp_docs.md)

### `base_test`

```

import :ut.base_test;
import :infinity_exception;
```

[↑ Back to docs](table_ut_cpp_docs.md)

### `block_count`

```
    size_t column_count = 2;
    size_t block_count = 3;
    i64 row_count = DEFAULT_VECTOR_SIZE;
```

[↑ Back to docs](table_ut_cpp_docs.md)

### `block_id`

```

    for (size_t block_id = 0; block_id < block_count; ++block_id) {
        std::shared_ptr<DataBlock> data_block = DataBlock::Make();
```

[↑ Back to docs](table_ut_cpp_docs.md)

### `buffer_`

```
        for (i64 row_id = 0; row_id < row_count; ++row_id) {
            EXPECT_EQ(column1->buffer_->GetCompactBit(row_id), row_id % 2 == 0);
        ...
```

[↑ Back to docs](table_ut_cpp_docs.md)


## C

### `CONDITIONS`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](table_ut_cpp_docs.md)

### `Check`

```
    for (size_t block_id = 0; block_id < block_count; ++block_id) {
        // Check Column1 data
        std::shared_ptr<ColumnVector> column1 = orde...
```

[↑ Back to docs](table_ut_cpp_docs.md)

### `Column`

```
    i64 row_count = DEFAULT_VECTOR_SIZE;
    std::vector<std::shared_ptr<ColumnDef>> columns;
    std::vector<std::shared_ptr<DataType>> column_types;
```

[↑ Back to docs](table_ut_cpp_docs.md)

### `Column1`

```
    for (size_t block_id = 0; block_id < block_count; ++block_id) {
        // Check Column1 data
        std::shared_ptr<ColumnVector> column1 = orde...
```

[↑ Back to docs](table_ut_cpp_docs.md)

### `Column2`

```

        // Check Column2 data
        std::shared_ptr<ColumnVector> column2 = order_by_table->GetDataBlockById(block_id)->column_vectors[1];
```

[↑ Back to docs](table_ut_cpp_docs.md)

### `ColumnDef`

```
    i64 row_count = DEFAULT_VECTOR_SIZE;
    std::vector<std::shared_ptr<ColumnDef>> columns;
    std::vector<std::shared_ptr<DataType>> column_types;
```

[↑ Back to docs](table_ut_cpp_docs.md)

### `ColumnVector`

```
        // Check Column1 data
        std::shared_ptr<ColumnVector> column1 = order_by_table->GetDataBlockById(block_id)->column_vectors[0];
        E...
```

[↑ Back to docs](table_ut_cpp_docs.md)

### `ConstraintType`

```
    std::string col_name = "col1";
    auto col_def = std::make_shared<ColumnDef>(0, col_type, col_name, std::set<ConstraintType>());

```

[↑ Back to docs](table_ut_cpp_docs.md)

### `Copyright`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](table_ut_cpp_docs.md)

### `class`

```
using namespace infinity;
class TableTest : public BaseTest {};

```

[↑ Back to docs](table_ut_cpp_docs.md)

### `col1`

```
    column_types.emplace_back(col_type);
    std::string col_name = "col1";
    auto col_def = std::make_shared<ColumnDef>(0, col_type, col_name, std:...
```

[↑ Back to docs](table_ut_cpp_docs.md)

### `col2`

```
    column_types.emplace_back(col_type);
    col_name = "col2";
    col_def = std::make_shared<ColumnDef>(1, col_type, col_name, std::set<ConstraintTy...
```

[↑ Back to docs](table_ut_cpp_docs.md)

### `col_def`

```
    std::string col_name = "col1";
    auto col_def = std::make_shared<ColumnDef>(0, col_type, col_name, std::set<ConstraintType>());

```

[↑ Back to docs](table_ut_cpp_docs.md)

### `col_name`

```
    column_types.emplace_back(col_type);
    std::string col_name = "col1";
    auto col_def = std::make_shared<ColumnDef>(0, col_type, col_name, std:...
```

[↑ Back to docs](table_ut_cpp_docs.md)

### `col_type`

```

    std::shared_ptr<DataType> col_type = std::make_shared<DataType>(LogicalType::kBoolean);
    column_types.emplace_back(col_type);
```

[↑ Back to docs](table_ut_cpp_docs.md)

### `column1`

```
        // Check Column1 data
        std::shared_ptr<ColumnVector> column1 = order_by_table->GetDataBlockById(block_id)->column_vectors[0];
        E...
```

[↑ Back to docs](table_ut_cpp_docs.md)

### `column2`

```
        // Check Column2 data
        std::shared_ptr<ColumnVector> column2 = order_by_table->GetDataBlockById(block_id)->column_vectors[1];
        E...
```

[↑ Back to docs](table_ut_cpp_docs.md)

### `column_count`

```

    size_t column_count = 2;
    size_t block_count = 3;
```

[↑ Back to docs](table_ut_cpp_docs.md)

### `column_def`

```
import logical_type;
import column_def;
import data_type;
```

[↑ Back to docs](table_ut_cpp_docs.md)

### `column_types`

```
    std::vector<std::shared_ptr<ColumnDef>> columns;
    std::vector<std::shared_ptr<DataType>> column_types;
    columns.reserve(column_count);
```

[↑ Back to docs](table_ut_cpp_docs.md)

### `column_vector`

```
import :default_values;
import :column_vector;
import :infinity_context;
```

[↑ Back to docs](table_ut_cpp_docs.md)

### `column_vectors`

```
            Value v1 = Value::MakeBool(row_id % 2 == 0);
            data_block->column_vectors[0]->AppendValue(v1);
            Value v2 = Value::Mak...
```

[↑ Back to docs](table_ut_cpp_docs.md)

### `columns`

```
    i64 row_count = DEFAULT_VECTOR_SIZE;
    std::vector<std::shared_ptr<ColumnDef>> columns;
    std::vector<std::shared_ptr<DataType>> column_types;
```

[↑ Back to docs](table_ut_cpp_docs.md)

### `comment`

```
                                                         std::make_shared<std::string>("order_by_table"),
                                            ...
```

[↑ Back to docs](table_ut_cpp_docs.md)

### `compliance`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](table_ut_cpp_docs.md)

### `const`

```
        for (i64 row_id = 0; row_id < row_count; ++row_id) {
            const RowID &row = (*offset_column_vector)[block_id * DEFAULT_VECTOR_SIZE + r...
```

[↑ Back to docs](table_ut_cpp_docs.md)

### `copy`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](table_ut_cpp_docs.md)


## D

### `DEFAULT_VECTOR_SIZE`

```
    size_t block_count = 3;
    i64 row_count = DEFAULT_VECTOR_SIZE;
    std::vector<std::shared_ptr<ColumnDef>> columns;
```

[↑ Back to docs](table_ut_cpp_docs.md)

### `DataBlock`

```
    for (size_t block_id = 0; block_id < block_count; ++block_id) {
        std::shared_ptr<DataBlock> data_block = DataBlock::Make();
        data_bl...
```

[↑ Back to docs](table_ut_cpp_docs.md)

### `DataTable`

```

    std::shared_ptr<DataTable> order_by_table = DataTable::Make(table_def, TableType::kOrderBy);

```

[↑ Back to docs](table_ut_cpp_docs.md)

### `DataType`

```
    std::vector<std::shared_ptr<ColumnDef>> columns;
    std::vector<std::shared_ptr<DataType>> column_types;
    columns.reserve(column_count);
```

[↑ Back to docs](table_ut_cpp_docs.md)

### `data`

```
import :logger;
import :data_table;
import :table_def;
```

[↑ Back to docs](table_ut_cpp_docs.md)

### `data_block`

```
import :value;
import :data_block;
import :default_values;
```

[↑ Back to docs](table_ut_cpp_docs.md)

### `data_table`

```
import :logger;
import :data_table;
import :table_def;
```

[↑ Back to docs](table_ut_cpp_docs.md)

### `data_type`

```
import column_def;
import data_type;

```

[↑ Back to docs](table_ut_cpp_docs.md)

### `default_db`

```

    std::shared_ptr<TableDef> table_def = TableDef::Make(std::make_shared<std::string>("default_db"),
                                               ...
```

[↑ Back to docs](table_ut_cpp_docs.md)

### `default_values`

```
import :data_block;
import :default_values;
import :column_vector;
```

[↑ Back to docs](table_ut_cpp_docs.md)

### `definition_table`

```

module infinity_core:ut.definition_table;

```

[↑ Back to docs](table_ut_cpp_docs.md)

### `distributed`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](table_ut_cpp_docs.md)


## E

### `EXPECT_EQ`

```
    std::shared_ptr<std::vector<RowID>> offset_column_vector = order_by_table->GetRowIDVector();
    EXPECT_EQ(offset_column_vector->size(), block_cou...
```

[↑ Back to docs](table_ut_cpp_docs.md)

### `either`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](table_ut_cpp_docs.md)

### `emplace_back`

```
    std::shared_ptr<DataType> col_type = std::make_shared<DataType>(LogicalType::kBoolean);
    column_types.emplace_back(col_type);
    std::string c...
```

[↑ Back to docs](table_ut_cpp_docs.md)

### `except`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](table_ut_cpp_docs.md)

### `express`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](table_ut_cpp_docs.md)


## F

### `Finalize`

```
        }
        data_block->Finalize();
        order_by_table->Append(data_block);
```

[↑ Back to docs](table_ut_cpp_docs.md)

### `file`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](table_ut_cpp_docs.md)

### `for`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](table_ut_cpp_docs.md)


## G

### `GetCompactBit`

```
        for (i64 row_id = 0; row_id < row_count; ++row_id) {
            EXPECT_EQ(column1->buffer_->GetCompactBit(row_id), row_id % 2 == 0);
        ...
```

[↑ Back to docs](table_ut_cpp_docs.md)

### `GetDataBlockById`

```
        // Check Column1 data
        std::shared_ptr<ColumnVector> column1 = order_by_table->GetDataBlockById(block_id)->column_vectors[0];
        E...
```

[↑ Back to docs](table_ut_cpp_docs.md)

### `GetRowIDVector`

```

    std::shared_ptr<std::vector<RowID>> offset_column_vector = order_by_table->GetRowIDVector();
    EXPECT_EQ(offset_column_vector->size(), block_co...
```

[↑ Back to docs](table_ut_cpp_docs.md)

### `global_resource_usage`

```

import global_resource_usage;
import internal_types;
```

[↑ Back to docs](table_ut_cpp_docs.md)

### `governing`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](table_ut_cpp_docs.md)

### `gtest_expand`

```

#include "unit_test/gtest_expand.h"

```

[↑ Back to docs](table_ut_cpp_docs.md)


## H

### `https`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](table_ut_cpp_docs.md)


## I

### `INVALID_SEGMENT_ID`

```
            const RowID &row = (*offset_column_vector)[block_id * DEFAULT_VECTOR_SIZE + row_id];
            EXPECT_EQ(row.segment_id_, INVALID_SEGMEN...
```

[↑ Back to docs](table_ut_cpp_docs.md)

### `Inc`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](table_ut_cpp_docs.md)

### `InfiniFlow`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](table_ut_cpp_docs.md)

### `Init`

```
        std::shared_ptr<DataBlock> data_block = DataBlock::Make();
        data_block->Init(column_types);

```

[↑ Back to docs](table_ut_cpp_docs.md)

### `i64`

```
    size_t block_count = 3;
    i64 row_count = DEFAULT_VECTOR_SIZE;
    std::vector<std::shared_ptr<ColumnDef>> columns;
```

[↑ Back to docs](table_ut_cpp_docs.md)

### `implied`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](table_ut_cpp_docs.md)

### `import`

```

import :ut.base_test;
import :infinity_exception;
```

[↑ Back to docs](table_ut_cpp_docs.md)

### `include`

```

#include "unit_test/gtest_expand.h"

```

[↑ Back to docs](table_ut_cpp_docs.md)

### `infinity`

```

module infinity_core:ut.definition_table;

```

[↑ Back to docs](table_ut_cpp_docs.md)

### `infinity_context`

```
import :column_vector;
import :infinity_context;

```

[↑ Back to docs](table_ut_cpp_docs.md)

### `infinity_core`

```

module infinity_core:ut.definition_table;

```

[↑ Back to docs](table_ut_cpp_docs.md)

### `infinity_exception`

```
import :ut.base_test;
import :infinity_exception;
import third_party;
```

[↑ Back to docs](table_ut_cpp_docs.md)

### `internal_types`

```
import global_resource_usage;
import internal_types;
import logical_type;
```

[↑ Back to docs](table_ut_cpp_docs.md)


## K

### `KIND`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](table_ut_cpp_docs.md)


## L

### `LICENSE`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](table_ut_cpp_docs.md)

### `License`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](table_ut_cpp_docs.md)

### `Licensed`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](table_ut_cpp_docs.md)

### `LogicalType`

```

    std::shared_ptr<DataType> col_type = std::make_shared<DataType>(LogicalType::kBoolean);
    column_types.emplace_back(col_type);
```

[↑ Back to docs](table_ut_cpp_docs.md)

### `language`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](table_ut_cpp_docs.md)

### `law`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](table_ut_cpp_docs.md)

### `licenses`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](table_ut_cpp_docs.md)

### `limitations`

```
// See the License for the specific language governing permissions and
// limitations under the License.

```

[↑ Back to docs](table_ut_cpp_docs.md)

### `logger`

```
import third_party;
import :logger;
import :data_table;
```

[↑ Back to docs](table_ut_cpp_docs.md)

### `logical_type`

```
import internal_types;
import logical_type;
import column_def;
```

[↑ Back to docs](table_ut_cpp_docs.md)


## M

### `Make`

```

    std::shared_ptr<TableDef> table_def = TableDef::Make(std::make_shared<std::string>("default_db"),
                                               ...
```

[↑ Back to docs](table_ut_cpp_docs.md)

### `MakeBigInt`

```
            data_block->column_vectors[0]->AppendValue(v1);
            Value v2 = Value::MakeBigInt(row_id);
            data_block->column_vectors[1...
```

[↑ Back to docs](table_ut_cpp_docs.md)

### `MakeBool`

```
        for (i64 row_id = 0; row_id < row_count; ++row_id) {
            Value v1 = Value::MakeBool(row_id % 2 == 0);
            data_block->column_v...
```

[↑ Back to docs](table_ut_cpp_docs.md)

### `make_shared`

```

    std::shared_ptr<DataType> col_type = std::make_shared<DataType>(LogicalType::kBoolean);
    column_types.emplace_back(col_type);
```

[↑ Back to docs](table_ut_cpp_docs.md)

### `may`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](table_ut_cpp_docs.md)

### `module`

```

module;

```

[↑ Back to docs](table_ut_cpp_docs.md)


## N

### `namespace`

```

using namespace infinity;
class TableTest : public BaseTest {};
```

[↑ Back to docs](table_ut_cpp_docs.md)

### `not`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](table_ut_cpp_docs.md)


## O

### `obtain`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](table_ut_cpp_docs.md)

### `offset`

```

    std::shared_ptr<std::vector<RowID>> offset_column_vector = order_by_table->GetRowIDVector();
    EXPECT_EQ(offset_column_vector->size(), block_co...
```

[↑ Back to docs](table_ut_cpp_docs.md)

### `offset_column_vector`

```

    std::shared_ptr<std::vector<RowID>> offset_column_vector = order_by_table->GetRowIDVector();
    EXPECT_EQ(offset_column_vector->size(), block_co...
```

[↑ Back to docs](table_ut_cpp_docs.md)

### `order_by_table`

```
    std::shared_ptr<TableDef> table_def = TableDef::Make(std::make_shared<std::string>("default_db"),
                                                ...
```

[↑ Back to docs](table_ut_cpp_docs.md)

### `org`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](table_ut_cpp_docs.md)


## P

### `permissions`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](table_ut_cpp_docs.md)

### `public`

```
using namespace infinity;
class TableTest : public BaseTest {};

```

[↑ Back to docs](table_ut_cpp_docs.md)


## R

### `RowID`

```

    std::shared_ptr<std::vector<RowID>> offset_column_vector = order_by_table->GetRowIDVector();
    EXPECT_EQ(offset_column_vector->size(), block_co...
```

[↑ Back to docs](table_ut_cpp_docs.md)

### `required`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](table_ut_cpp_docs.md)

### `reserve`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](table_ut_cpp_docs.md)

### `reserved`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](table_ut_cpp_docs.md)

### `rights`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](table_ut_cpp_docs.md)

### `row`

```
    size_t block_count = 3;
    i64 row_count = DEFAULT_VECTOR_SIZE;
    std::vector<std::shared_ptr<ColumnDef>> columns;
```

[↑ Back to docs](table_ut_cpp_docs.md)

### `row_count`

```
    size_t block_count = 3;
    i64 row_count = DEFAULT_VECTOR_SIZE;
    std::vector<std::shared_ptr<ColumnDef>> columns;
```

[↑ Back to docs](table_ut_cpp_docs.md)

### `row_id`

```
        // Column 1 & 2
        for (i64 row_id = 0; row_id < row_count; ++row_id) {
            Value v1 = Value::MakeBool(row_id % 2 == 0);
```

[↑ Back to docs](table_ut_cpp_docs.md)


## S

### `See`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](table_ut_cpp_docs.md)

### `segment_id_`

```
            const RowID &row = (*offset_column_vector)[block_id * DEFAULT_VECTOR_SIZE + row_id];
            EXPECT_EQ(row.segment_id_, INVALID_SEGMEN...
```

[↑ Back to docs](table_ut_cpp_docs.md)

### `segment_offset_`

```
            EXPECT_EQ(row.segment_id_, INVALID_SEGMENT_ID);
            EXPECT_EQ(row.segment_offset_, block_id * DEFAULT_VECTOR_SIZE + row_id);
     ...
```

[↑ Back to docs](table_ut_cpp_docs.md)

### `set`

```
    std::string col_name = "col1";
    auto col_def = std::make_shared<ColumnDef>(0, col_type, col_name, std::set<ConstraintType>());

```

[↑ Back to docs](table_ut_cpp_docs.md)

### `shared_ptr`

```
    i64 row_count = DEFAULT_VECTOR_SIZE;
    std::vector<std::shared_ptr<ColumnDef>> columns;
    std::vector<std::shared_ptr<DataType>> column_types;
```

[↑ Back to docs](table_ut_cpp_docs.md)

### `size`

```

    size_t column_count = 2;
    size_t block_count = 3;
```

[↑ Back to docs](table_ut_cpp_docs.md)

### `size_t`

```

    size_t column_count = 2;
    size_t block_count = 3;
```

[↑ Back to docs](table_ut_cpp_docs.md)

### `software`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](table_ut_cpp_docs.md)

### `specific`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](table_ut_cpp_docs.md)

### `std`

```
    i64 row_count = DEFAULT_VECTOR_SIZE;
    std::vector<std::shared_ptr<ColumnDef>> columns;
    std::vector<std::shared_ptr<DataType>> column_types;
```

[↑ Back to docs](table_ut_cpp_docs.md)

### `string`

```
    column_types.emplace_back(col_type);
    std::string col_name = "col1";
    auto col_def = std::make_shared<ColumnDef>(0, col_type, col_name, std:...
```

[↑ Back to docs](table_ut_cpp_docs.md)


## T

### `TEST_F`

```

TEST_F(TableTest, test1) {
    using namespace infinity;
```

[↑ Back to docs](table_ut_cpp_docs.md)

### `TableDef`

```

    std::shared_ptr<TableDef> table_def = TableDef::Make(std::make_shared<std::string>("default_db"),
                                               ...
```

[↑ Back to docs](table_ut_cpp_docs.md)

### `TableTest`

```
using namespace infinity;
class TableTest : public BaseTest {};

```

[↑ Back to docs](table_ut_cpp_docs.md)

### `TableType`

```

    std::shared_ptr<DataTable> order_by_table = DataTable::Make(table_def, TableType::kOrderBy);

```

[↑ Back to docs](table_ut_cpp_docs.md)

### `table_def`

```
import :data_table;
import :table_def;
import :value;
```

[↑ Back to docs](table_ut_cpp_docs.md)

### `test1`

```

TEST_F(TableTest, test1) {
    using namespace infinity;
```

[↑ Back to docs](table_ut_cpp_docs.md)

### `the`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](table_ut_cpp_docs.md)

### `third_party`

```
import :infinity_exception;
import third_party;
import :logger;
```

[↑ Back to docs](table_ut_cpp_docs.md)

### `this`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](table_ut_cpp_docs.md)

### `type`

```
import global_resource_usage;
import internal_types;
import logical_type;
```

[↑ Back to docs](table_ut_cpp_docs.md)


## U

### `Unless`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](table_ut_cpp_docs.md)

### `under`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](table_ut_cpp_docs.md)

### `unit_test`

```

#include "unit_test/gtest_expand.h"

```

[↑ Back to docs](table_ut_cpp_docs.md)

### `use`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](table_ut_cpp_docs.md)

### `using`

```

using namespace infinity;
class TableTest : public BaseTest {};
```

[↑ Back to docs](table_ut_cpp_docs.md)


## V

### `Value`

```
        for (i64 row_id = 0; row_id < row_count; ++row_id) {
            Value v1 = Value::MakeBool(row_id % 2 == 0);
            data_block->column_v...
```

[↑ Back to docs](table_ut_cpp_docs.md)

### `Version`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](table_ut_cpp_docs.md)

### `value`

```
import :table_def;
import :value;
import :data_block;
```

[↑ Back to docs](table_ut_cpp_docs.md)

### `vector`

```
import :default_values;
import :column_vector;
import :infinity_context;
```

[↑ Back to docs](table_ut_cpp_docs.md)


## W

### `WARRANTIES`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](table_ut_cpp_docs.md)

### `WITHOUT`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](table_ut_cpp_docs.md)

### `with`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](table_ut_cpp_docs.md)

### `writing`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](table_ut_cpp_docs.md)

### `www`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](table_ut_cpp_docs.md)


## Y

### `You`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](table_ut_cpp_docs.md)

### `you`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](table_ut_cpp_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
