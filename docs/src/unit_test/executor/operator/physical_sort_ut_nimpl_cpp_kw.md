# Keywords Index: physical_sort_ut_nimpl.cpp

**Source:** `src/unit_test/executor/operator/physical_sort_ut_nimpl.cpp`
**Total Keywords:** 136

---


## A

### `ANY`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](physical_sort_ut_nimpl_cpp_docs.md)

### `All`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](physical_sort_ut_nimpl_cpp_docs.md)

### `Apache`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](physical_sort_ut_nimpl_cpp_docs.md)

### `Append`

```
            Value v1 = Value::MakeBool(row_id % 2 == 0);
            data_block->column_vectors[0]->AppendValue(v1);
            Value v2 = Value::Mak...
```

[↑ Back to docs](physical_sort_ut_nimpl_cpp_docs.md)

### `AppendValue`

```
            Value v1 = Value::MakeBool(row_id % 2 == 0);
            data_block->column_vectors[0]->AppendValue(v1);
            Value v2 = Value::Mak...
```

[↑ Back to docs](physical_sort_ut_nimpl_cpp_docs.md)

### `agreed`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](physical_sort_ut_nimpl_cpp_docs.md)

### `and`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](physical_sort_ut_nimpl_cpp_docs.md)

### `apache`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](physical_sort_ut_nimpl_cpp_docs.md)

### `applicable`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](physical_sort_ut_nimpl_cpp_docs.md)


## B

### `BASIS`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](physical_sort_ut_nimpl_cpp_docs.md)

### `BaseTest`

```
using namespace infinity;
class PhysicalSortTest : public BaseTest {};

```

[↑ Back to docs](physical_sort_ut_nimpl_cpp_docs.md)

### `base_test`

```

import :ut.base_test;
import :ut.sql_runner;
```

[↑ Back to docs](physical_sort_ut_nimpl_cpp_docs.md)

### `block_count`

```
    size_t column_count = 2;
    size_t block_count = 3;
    size_t row_count = DEFAULT_VECTOR_SIZE;
```

[↑ Back to docs](physical_sort_ut_nimpl_cpp_docs.md)

### `block_id`

```

    for(size_t block_id = 0; block_id < block_count; ++block_id) {
        std::shared_ptr<DataBlock> data_block = DataBlock::Make();
```

[↑ Back to docs](physical_sort_ut_nimpl_cpp_docs.md)


## C

### `CONDITIONS`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](physical_sort_ut_nimpl_cpp_docs.md)

### `Column`

```
    size_t row_count = DEFAULT_VECTOR_SIZE;
    Vector<std::shared_ptr<ColumnDef>> columns;
    Vector<std::shared_ptr<DataType>> column_types;
```

[↑ Back to docs](physical_sort_ut_nimpl_cpp_docs.md)

### `ColumnDef`

```
    size_t row_count = DEFAULT_VECTOR_SIZE;
    Vector<std::shared_ptr<ColumnDef>> columns;
    Vector<std::shared_ptr<DataType>> column_types;
```

[↑ Back to docs](physical_sort_ut_nimpl_cpp_docs.md)

### `ConstraintType`

```
                                                         col_name,
                                                         std::set<ConstraintType>()...
```

[↑ Back to docs](physical_sort_ut_nimpl_cpp_docs.md)

### `Copyright`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](physical_sort_ut_nimpl_cpp_docs.md)

### `class`

```
using namespace infinity;
class PhysicalSortTest : public BaseTest {};

```

[↑ Back to docs](physical_sort_ut_nimpl_cpp_docs.md)

### `col1`

```
    column_types.emplace_back(col_type);
    String col_name = "col1";
    std::shared_ptr<ColumnDef> col_def = std::make_shared<ColumnDef>(0,
```

[↑ Back to docs](physical_sort_ut_nimpl_cpp_docs.md)

### `col2`

```
    column_types.emplace_back(col_type);
    col_name = "col2";
    col_def = std::make_shared<ColumnDef>(1,
```

[↑ Back to docs](physical_sort_ut_nimpl_cpp_docs.md)

### `col_def`

```
    String col_name = "col1";
    std::shared_ptr<ColumnDef> col_def = std::make_shared<ColumnDef>(0,
                                                ...
```

[↑ Back to docs](physical_sort_ut_nimpl_cpp_docs.md)

### `col_name`

```
    column_types.emplace_back(col_type);
    String col_name = "col1";
    std::shared_ptr<ColumnDef> col_def = std::make_shared<ColumnDef>(0,
```

[↑ Back to docs](physical_sort_ut_nimpl_cpp_docs.md)

### `col_type`

```

    std::shared_ptr<DataType> col_type = std::make_shared<DataType>(LogicalType::kBoolean);
    column_types.emplace_back(col_type);
```

[↑ Back to docs](physical_sort_ut_nimpl_cpp_docs.md)

### `column_count`

```

    size_t column_count = 2;
    size_t block_count = 3;
```

[↑ Back to docs](physical_sort_ut_nimpl_cpp_docs.md)

### `column_types`

```
    Vector<std::shared_ptr<ColumnDef>> columns;
    Vector<std::shared_ptr<DataType>> column_types;
    columns.reserve(column_count);
```

[↑ Back to docs](physical_sort_ut_nimpl_cpp_docs.md)

### `column_vectors`

```
            Value v1 = Value::MakeBool(row_id % 2 == 0);
            data_block->column_vectors[0]->AppendValue(v1);
            Value v2 = Value::Mak...
```

[↑ Back to docs](physical_sort_ut_nimpl_cpp_docs.md)

### `columns`

```
    size_t row_count = DEFAULT_VECTOR_SIZE;
    Vector<std::shared_ptr<ColumnDef>> columns;
    Vector<std::shared_ptr<DataType>> column_types;
```

[↑ Back to docs](physical_sort_ut_nimpl_cpp_docs.md)

### `compliance`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](physical_sort_ut_nimpl_cpp_docs.md)

### `copy`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](physical_sort_ut_nimpl_cpp_docs.md)

### `cout`

```
    std::shared_ptr<DataTable> output_table = PhysicalSort::GenerateOutput(input_table, rowid_vector);
    std::cout << output_table->ToString() << st...
```

[↑ Back to docs](physical_sort_ut_nimpl_cpp_docs.md)


## D

### `DEFAULT_VECTOR_SIZE`

```
    size_t block_count = 3;
    size_t row_count = DEFAULT_VECTOR_SIZE;
    Vector<std::shared_ptr<ColumnDef>> columns;
```

[↑ Back to docs](physical_sort_ut_nimpl_cpp_docs.md)

### `DataBlock`

```
    for(size_t block_id = 0; block_id < block_count; ++block_id) {
        std::shared_ptr<DataBlock> data_block = DataBlock::Make();
        data_blo...
```

[↑ Back to docs](physical_sort_ut_nimpl_cpp_docs.md)

### `DataTable`

```

    std::shared_ptr<DataTable> input_table = DataTable::Make(table_def, TableType::kIntermediate);

```

[↑ Back to docs](physical_sort_ut_nimpl_cpp_docs.md)

### `DataType`

```
    Vector<std::shared_ptr<ColumnDef>> columns;
    Vector<std::shared_ptr<DataType>> column_types;
    columns.reserve(column_count);
```

[↑ Back to docs](physical_sort_ut_nimpl_cpp_docs.md)

### `data_block`

```
import :value;
import :data_block;
import :physical_sort;
```

[↑ Back to docs](physical_sort_ut_nimpl_cpp_docs.md)

### `data_table`

```
import :default_values;
import :data_table;
import :table_def;
```

[↑ Back to docs](physical_sort_ut_nimpl_cpp_docs.md)

### `default_db`

```

    std::shared_ptr<TableDef> table_def = TableDef::Make(std::make_shared<String>("default_db"),
                                                   s...
```

[↑ Back to docs](physical_sort_ut_nimpl_cpp_docs.md)

### `default_values`

```
import :infinity_context;
import :default_values;
import :data_table;
```

[↑ Back to docs](physical_sort_ut_nimpl_cpp_docs.md)

### `distributed`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](physical_sort_ut_nimpl_cpp_docs.md)


## E

### `either`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](physical_sort_ut_nimpl_cpp_docs.md)

### `emplace_back`

```
    std::shared_ptr<DataType> col_type = std::make_shared<DataType>(LogicalType::kBoolean);
    column_types.emplace_back(col_type);
    String col_na...
```

[↑ Back to docs](physical_sort_ut_nimpl_cpp_docs.md)

### `endif`

```
}
#endif

```

[↑ Back to docs](physical_sort_ut_nimpl_cpp_docs.md)

### `endl`

```
    std::shared_ptr<DataTable> output_table = PhysicalSort::GenerateOutput(input_table, rowid_vector);
    std::cout << output_table->ToString() << st...
```

[↑ Back to docs](physical_sort_ut_nimpl_cpp_docs.md)

### `except`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](physical_sort_ut_nimpl_cpp_docs.md)

### `express`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](physical_sort_ut_nimpl_cpp_docs.md)


## F

### `Finalize`

```
        }
        data_block->Finalize();
        input_table->Append(data_block);
```

[↑ Back to docs](physical_sort_ut_nimpl_cpp_docs.md)

### `file`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](physical_sort_ut_nimpl_cpp_docs.md)

### `for`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](physical_sort_ut_nimpl_cpp_docs.md)


## G

### `GenerateOutput`

```

    std::shared_ptr<DataTable> output_table = PhysicalSort::GenerateOutput(input_table, rowid_vector);
    std::cout << output_table->ToString() << s...
```

[↑ Back to docs](physical_sort_ut_nimpl_cpp_docs.md)

### `global_resource_usage`

```

import global_resource_usage;

```

[↑ Back to docs](physical_sort_ut_nimpl_cpp_docs.md)

### `governing`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](physical_sort_ut_nimpl_cpp_docs.md)

### `gtest_expand`

```

#include "unit_test/gtest_expand.h"

```

[↑ Back to docs](physical_sort_ut_nimpl_cpp_docs.md)


## H

### `https`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](physical_sort_ut_nimpl_cpp_docs.md)


## I

### `INVALID_SEGMENT_ID`

```
        for(i64 row_id = DEFAULT_VECTOR_SIZE - 1; row_id >= 0; --row_id) {
            rowid_vector->emplace_back(RowID(INVALID_SEGMENT_ID, block_id, ...
```

[↑ Back to docs](physical_sort_ut_nimpl_cpp_docs.md)

### `Inc`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](physical_sort_ut_nimpl_cpp_docs.md)

### `InfiniFlow`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](physical_sort_ut_nimpl_cpp_docs.md)

### `Init`

```
        std::shared_ptr<DataBlock> data_block = DataBlock::Make();
        data_block->Init(column_types);

```

[↑ Back to docs](physical_sort_ut_nimpl_cpp_docs.md)

### `i64`

```
    rowid_vector->reserve(block_count * DEFAULT_VECTOR_SIZE);
    for(i64 block_id = block_count - 1; block_id >= 0; --block_id) {
        for(i64 row...
```

[↑ Back to docs](physical_sort_ut_nimpl_cpp_docs.md)

### `implied`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](physical_sort_ut_nimpl_cpp_docs.md)

### `import`

```
// limitations under the License.
// import :ut.sql_runner;

```

[↑ Back to docs](physical_sort_ut_nimpl_cpp_docs.md)

### `include`

```

#include "unit_test/gtest_expand.h"

```

[↑ Back to docs](physical_sort_ut_nimpl_cpp_docs.md)

### `infinity`

```

module infinity_core:ut.physical_sort;

```

[↑ Back to docs](physical_sort_ut_nimpl_cpp_docs.md)

### `infinity_context`

```
import :logger;
import :infinity_context;
import :default_values;
```

[↑ Back to docs](physical_sort_ut_nimpl_cpp_docs.md)

### `infinity_core`

```

module infinity_core:ut.physical_sort;

```

[↑ Back to docs](physical_sort_ut_nimpl_cpp_docs.md)

### `infinity_exception`

```
import :ut.sql_runner;
import :infinity_exception;
import third_party;
```

[↑ Back to docs](physical_sort_ut_nimpl_cpp_docs.md)

### `input_table`

```
    std::shared_ptr<TableDef> table_def = TableDef::Make(std::make_shared<String>("default_db"),
                                                   st...
```

[↑ Back to docs](physical_sort_ut_nimpl_cpp_docs.md)


## K

### `KIND`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](physical_sort_ut_nimpl_cpp_docs.md)


## L

### `LICENSE`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](physical_sort_ut_nimpl_cpp_docs.md)

### `License`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](physical_sort_ut_nimpl_cpp_docs.md)

### `Licensed`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](physical_sort_ut_nimpl_cpp_docs.md)

### `LogicalType`

```

    std::shared_ptr<DataType> col_type = std::make_shared<DataType>(LogicalType::kBoolean);
    column_types.emplace_back(col_type);
```

[↑ Back to docs](physical_sort_ut_nimpl_cpp_docs.md)

### `language`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](physical_sort_ut_nimpl_cpp_docs.md)

### `law`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](physical_sort_ut_nimpl_cpp_docs.md)

### `licenses`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](physical_sort_ut_nimpl_cpp_docs.md)

### `limitations`

```
// See the License for the specific language governing permissions and
// limitations under the License.
// import :ut.sql_runner;
```

[↑ Back to docs](physical_sort_ut_nimpl_cpp_docs.md)

### `logger`

```
import third_party;
import :logger;
import :infinity_context;
```

[↑ Back to docs](physical_sort_ut_nimpl_cpp_docs.md)


## M

### `Make`

```

    std::shared_ptr<TableDef> table_def = TableDef::Make(std::make_shared<String>("default_db"),
                                                   s...
```

[↑ Back to docs](physical_sort_ut_nimpl_cpp_docs.md)

### `MakeBigInt`

```
            data_block->column_vectors[0]->AppendValue(v1);
            Value v2 = Value::MakeBigInt(row_id + block_id * 10000);
            data_bloc...
```

[↑ Back to docs](physical_sort_ut_nimpl_cpp_docs.md)

### `MakeBool`

```
        for(size_t row_id = 0; row_id < row_count; ++row_id) {
            Value v1 = Value::MakeBool(row_id % 2 == 0);
            data_block->column...
```

[↑ Back to docs](physical_sort_ut_nimpl_cpp_docs.md)

### `make_shared`

```

    std::shared_ptr<DataType> col_type = std::make_shared<DataType>(LogicalType::kBoolean);
    column_types.emplace_back(col_type);
```

[↑ Back to docs](physical_sort_ut_nimpl_cpp_docs.md)

### `may`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](physical_sort_ut_nimpl_cpp_docs.md)

### `module`

```

module;

```

[↑ Back to docs](physical_sort_ut_nimpl_cpp_docs.md)


## N

### `namespace`

```
#if 0
using namespace infinity;
class PhysicalSortTest : public BaseTest {};
```

[↑ Back to docs](physical_sort_ut_nimpl_cpp_docs.md)

### `not`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](physical_sort_ut_nimpl_cpp_docs.md)


## O

### `obtain`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](physical_sort_ut_nimpl_cpp_docs.md)

### `org`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](physical_sort_ut_nimpl_cpp_docs.md)

### `output_table`

```

    std::shared_ptr<DataTable> output_table = PhysicalSort::GenerateOutput(input_table, rowid_vector);
    std::cout << output_table->ToString() << s...
```

[↑ Back to docs](physical_sort_ut_nimpl_cpp_docs.md)


## P

### `PhysicalSort`

```
using namespace infinity;
class PhysicalSortTest : public BaseTest {};

```

[↑ Back to docs](physical_sort_ut_nimpl_cpp_docs.md)

### `PhysicalSortTest`

```
using namespace infinity;
class PhysicalSortTest : public BaseTest {};

```

[↑ Back to docs](physical_sort_ut_nimpl_cpp_docs.md)

### `permissions`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](physical_sort_ut_nimpl_cpp_docs.md)

### `physical_sort`

```

module infinity_core:ut.physical_sort;

```

[↑ Back to docs](physical_sort_ut_nimpl_cpp_docs.md)

### `public`

```
using namespace infinity;
class PhysicalSortTest : public BaseTest {};

```

[↑ Back to docs](physical_sort_ut_nimpl_cpp_docs.md)


## R

### `RowID`

```

    std::shared_ptr<Vector<RowID>> rowid_vector = std::make_shared<Vector<RowID>>();
    rowid_vector->reserve(block_count * DEFAULT_VECTOR_SIZE);
```

[↑ Back to docs](physical_sort_ut_nimpl_cpp_docs.md)

### `required`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](physical_sort_ut_nimpl_cpp_docs.md)

### `reserve`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](physical_sort_ut_nimpl_cpp_docs.md)

### `reserved`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](physical_sort_ut_nimpl_cpp_docs.md)

### `rights`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](physical_sort_ut_nimpl_cpp_docs.md)

### `row_count`

```
    size_t block_count = 3;
    size_t row_count = DEFAULT_VECTOR_SIZE;
    Vector<std::shared_ptr<ColumnDef>> columns;
```

[↑ Back to docs](physical_sort_ut_nimpl_cpp_docs.md)

### `row_id`

```
        // Column 1 & 2
        for(size_t row_id = 0; row_id < row_count; ++row_id) {
            Value v1 = Value::MakeBool(row_id % 2 == 0);
```

[↑ Back to docs](physical_sort_ut_nimpl_cpp_docs.md)

### `rowid_vector`

```

    std::shared_ptr<Vector<RowID>> rowid_vector = std::make_shared<Vector<RowID>>();
    rowid_vector->reserve(block_count * DEFAULT_VECTOR_SIZE);
```

[↑ Back to docs](physical_sort_ut_nimpl_cpp_docs.md)


## S

### `See`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](physical_sort_ut_nimpl_cpp_docs.md)

### `String`

```
    column_types.emplace_back(col_type);
    String col_name = "col1";
    std::shared_ptr<ColumnDef> col_def = std::make_shared<ColumnDef>(0,
```

[↑ Back to docs](physical_sort_ut_nimpl_cpp_docs.md)

### `set`

```
                                                         col_name,
                                                         std::set<ConstraintType>()...
```

[↑ Back to docs](physical_sort_ut_nimpl_cpp_docs.md)

### `shared_ptr`

```
    size_t row_count = DEFAULT_VECTOR_SIZE;
    Vector<std::shared_ptr<ColumnDef>> columns;
    Vector<std::shared_ptr<DataType>> column_types;
```

[↑ Back to docs](physical_sort_ut_nimpl_cpp_docs.md)

### `size_t`

```

    size_t column_count = 2;
    size_t block_count = 3;
```

[↑ Back to docs](physical_sort_ut_nimpl_cpp_docs.md)

### `software`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](physical_sort_ut_nimpl_cpp_docs.md)

### `specific`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](physical_sort_ut_nimpl_cpp_docs.md)

### `sql_runner`

```
// limitations under the License.
// import :ut.sql_runner;

```

[↑ Back to docs](physical_sort_ut_nimpl_cpp_docs.md)

### `std`

```
    size_t row_count = DEFAULT_VECTOR_SIZE;
    Vector<std::shared_ptr<ColumnDef>> columns;
    Vector<std::shared_ptr<DataType>> column_types;
```

[↑ Back to docs](physical_sort_ut_nimpl_cpp_docs.md)


## T

### `TEST_F`

```

TEST_F(PhysicalSortTest, test1) {
    using namespace infinity;
```

[↑ Back to docs](physical_sort_ut_nimpl_cpp_docs.md)

### `TableDef`

```

    std::shared_ptr<TableDef> table_def = TableDef::Make(std::make_shared<String>("default_db"),
                                                   s...
```

[↑ Back to docs](physical_sort_ut_nimpl_cpp_docs.md)

### `TableType`

```

    std::shared_ptr<DataTable> input_table = DataTable::Make(table_def, TableType::kIntermediate);

```

[↑ Back to docs](physical_sort_ut_nimpl_cpp_docs.md)

### `ToString`

```
    std::shared_ptr<DataTable> output_table = PhysicalSort::GenerateOutput(input_table, rowid_vector);
    std::cout << output_table->ToString() << st...
```

[↑ Back to docs](physical_sort_ut_nimpl_cpp_docs.md)

### `table_def`

```
import :data_table;
import :table_def;
import :value;
```

[↑ Back to docs](physical_sort_ut_nimpl_cpp_docs.md)

### `test1`

```

TEST_F(PhysicalSortTest, test1) {
    using namespace infinity;
```

[↑ Back to docs](physical_sort_ut_nimpl_cpp_docs.md)

### `the`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](physical_sort_ut_nimpl_cpp_docs.md)

### `third_party`

```
import :infinity_exception;
import third_party;
import :logger;
```

[↑ Back to docs](physical_sort_ut_nimpl_cpp_docs.md)

### `this`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](physical_sort_ut_nimpl_cpp_docs.md)


## U

### `Unless`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](physical_sort_ut_nimpl_cpp_docs.md)

### `under`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](physical_sort_ut_nimpl_cpp_docs.md)

### `unit_test`

```

#include "unit_test/gtest_expand.h"

```

[↑ Back to docs](physical_sort_ut_nimpl_cpp_docs.md)

### `use`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](physical_sort_ut_nimpl_cpp_docs.md)

### `using`

```
#if 0
using namespace infinity;
class PhysicalSortTest : public BaseTest {};
```

[↑ Back to docs](physical_sort_ut_nimpl_cpp_docs.md)


## V

### `Value`

```
        for(size_t row_id = 0; row_id < row_count; ++row_id) {
            Value v1 = Value::MakeBool(row_id % 2 == 0);
            data_block->column...
```

[↑ Back to docs](physical_sort_ut_nimpl_cpp_docs.md)

### `Vector`

```
    size_t row_count = DEFAULT_VECTOR_SIZE;
    Vector<std::shared_ptr<ColumnDef>> columns;
    Vector<std::shared_ptr<DataType>> column_types;
```

[↑ Back to docs](physical_sort_ut_nimpl_cpp_docs.md)

### `Version`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](physical_sort_ut_nimpl_cpp_docs.md)

### `value`

```
import :infinity_context;
import :default_values;
import :data_table;
```

[↑ Back to docs](physical_sort_ut_nimpl_cpp_docs.md)


## W

### `WARRANTIES`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](physical_sort_ut_nimpl_cpp_docs.md)

### `WITHOUT`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](physical_sort_ut_nimpl_cpp_docs.md)

### `with`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](physical_sort_ut_nimpl_cpp_docs.md)

### `writing`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](physical_sort_ut_nimpl_cpp_docs.md)

### `www`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](physical_sort_ut_nimpl_cpp_docs.md)


## Y

### `You`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](physical_sort_ut_nimpl_cpp_docs.md)

### `you`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](physical_sort_ut_nimpl_cpp_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
