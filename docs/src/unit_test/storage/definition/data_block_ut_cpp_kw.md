# Keywords Index: data_block_ut.cpp

**Source:** `src/unit_test/storage/definition/data_block_ut.cpp`
**Total Keywords:** 203

---


## A

### `ANY`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](data_block_ut_cpp_docs.md)

### `All`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](data_block_ut_cpp_docs.md)

### `Apache`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](data_block_ut_cpp_docs.md)

### `Append`

```

    // Boolean: Test DataBlock::AppendValue
    constexpr size_t BoolColumnIndex = 0;
```

[↑ Back to docs](data_block_ut_cpp_docs.md)

### `AppendValue`

```

    // Boolean: Test DataBlock::AppendValue
    constexpr size_t BoolColumnIndex = 0;
```

[↑ Back to docs](data_block_ut_cpp_docs.md)

### `ArrayInfo`

```
    // Nested types * 2
    column_types.emplace_back(std::make_shared<DataType>(LogicalType::kArray, ArrayInfo::Make(DataType(LogicalType::kBigInt)))...
```

[↑ Back to docs](data_block_ut_cpp_docs.md)

### `agreed`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](data_block_ut_cpp_docs.md)

### `and`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](data_block_ut_cpp_docs.md)

### `apache`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](data_block_ut_cpp_docs.md)

### `applicable`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](data_block_ut_cpp_docs.md)

### `array_info`

```
import embedding_info;
import array_info;
import knn_expr;
```

[↑ Back to docs](data_block_ut_cpp_docs.md)

### `auto`

```
    for (size_t i = 0; i < row_count; ++i) {
        auto v = Value::MakeTinyInt(static_cast<i8>(i));
        auto vx = data_block.GetValue(0, i);
```

[↑ Back to docs](data_block_ut_cpp_docs.md)


## B

### `BASIS`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](data_block_ut_cpp_docs.md)

### `BaseProfiler`

```

    infinity::BaseProfiler profiler;

```

[↑ Back to docs](data_block_ut_cpp_docs.md)

### `BaseTestParamStr`

```

class DataBlockTest : public BaseTestParamStr {};

```

[↑ Back to docs](data_block_ut_cpp_docs.md)

### `Begin`

```

    profiler.Begin();

```

[↑ Back to docs](data_block_ut_cpp_docs.md)

### `Bool`

```
    std::vector<std::shared_ptr<DataType>> column_types;
    // Bool * 1
    column_types.emplace_back(std::make_shared<DataType>(LogicalType::kBoolea...
```

[↑ Back to docs](data_block_ut_cpp_docs.md)

### `BoolColumnIndex`

```
    // Boolean: Test DataBlock::AppendValue
    constexpr size_t BoolColumnIndex = 0;
    for (size_t i = 0; i < row_count; ++i) {
```

[↑ Back to docs](data_block_ut_cpp_docs.md)

### `Boolean`

```
    // Bool * 1
    column_types.emplace_back(std::make_shared<DataType>(LogicalType::kBoolean));

```

[↑ Back to docs](data_block_ut_cpp_docs.md)

### `base_test`

```

import :ut.base_test;
import :infinity_exception;
```

[↑ Back to docs](data_block_ut_cpp_docs.md)

### `block`

```

module infinity_core:ut.data_block;

```

[↑ Back to docs](data_block_ut_cpp_docs.md)

### `boolean`

```
        EXPECT_EQ(value.type().type(), LogicalType::kBoolean);
        EXPECT_EQ(value.value_.boolean, (i % 2 == 0));
    }
```

[↑ Back to docs](data_block_ut_cpp_docs.md)

### `buf`

```
    int32_t exp_size = data_block.GetSizeInBytes();
    std::vector<char> buf(exp_size);
    char *ptr = buf.data();
```

[↑ Back to docs](data_block_ut_cpp_docs.md)

### `but`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](data_block_ut_cpp_docs.md)


## C

### `CONDITIONS`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](data_block_ut_cpp_docs.md)

### `Copyright`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](data_block_ut_cpp_docs.md)

### `char`

```

    // Varchar * 1
    column_types.emplace_back(std::make_shared<DataType>(LogicalType::kVarchar));
```

[↑ Back to docs](data_block_ut_cpp_docs.md)

### `class`

```

class DataBlockTest : public BaseTestParamStr {};

```

[↑ Back to docs](data_block_ut_cpp_docs.md)

### `column`

```
    DataBlock data_block;
    std::vector<std::shared_ptr<DataType>> column_types;
    // Bool * 1
```

[↑ Back to docs](data_block_ut_cpp_docs.md)

### `column_types`

```
    DataBlock data_block;
    std::vector<std::shared_ptr<DataType>> column_types;
    // Bool * 1
```

[↑ Back to docs](data_block_ut_cpp_docs.md)

### `compliance`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](data_block_ut_cpp_docs.md)

### `const`

```
    // Boolean: Test DataBlock::AppendValue
    constexpr size_t BoolColumnIndex = 0;
    for (size_t i = 0; i < row_count; ++i) {
```

[↑ Back to docs](data_block_ut_cpp_docs.md)

### `constexpr`

```
    // Boolean: Test DataBlock::AppendValue
    constexpr size_t BoolColumnIndex = 0;
    for (size_t i = 0; i < row_count; ++i) {
```

[↑ Back to docs](data_block_ut_cpp_docs.md)

### `copy`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](data_block_ut_cpp_docs.md)

### `cost`

```
    profiler.End();
    std::cout << "Initialize data block cost: " << profiler.ElapsedToString() << std::endl;

```

[↑ Back to docs](data_block_ut_cpp_docs.md)

### `cout`

```
    profiler.End();
    std::cout << "Initialize data block cost: " << profiler.ElapsedToString() << std::endl;

```

[↑ Back to docs](data_block_ut_cpp_docs.md)


## D

### `DEFAULT_BLOCK_CAPACITY`

```
    for (u16 row_id = 0; row_id < row_count; ++row_id) {
        EXPECT_EQ((*row_ids)[row_id].segment_offset_, row_id + DEFAULT_BLOCK_CAPACITY);
     ...
```

[↑ Back to docs](data_block_ut_cpp_docs.md)

### `DEFAULT_VECTOR_SIZE`

```

    size_t row_count = DEFAULT_VECTOR_SIZE;

```

[↑ Back to docs](data_block_ut_cpp_docs.md)

### `DataBlock`

```

class DataBlockTest : public BaseTestParamStr {};

```

[↑ Back to docs](data_block_ut_cpp_docs.md)

### `DataBlockTest`

```

class DataBlockTest : public BaseTestParamStr {};

```

[↑ Back to docs](data_block_ut_cpp_docs.md)

### `DataType`

```
    DataBlock data_block;
    std::vector<std::shared_ptr<DataType>> column_types;
    // Bool * 1
```

[↑ Back to docs](data_block_ut_cpp_docs.md)

### `Date`

```

    // Date and Time * 6
    column_types.emplace_back(std::make_shared<DataType>(LogicalType::kDate));
```

[↑ Back to docs](data_block_ut_cpp_docs.md)

### `Decimal`

```

    // Decimal * 1
    column_types.emplace_back(std::make_shared<DataType>(LogicalType::kDecimal, DecimalInfo::Make(38, 2)));
```

[↑ Back to docs](data_block_ut_cpp_docs.md)

### `DecimalInfo`

```
    // Decimal * 1
    column_types.emplace_back(std::make_shared<DataType>(LogicalType::kDecimal, DecimalInfo::Make(38, 2)));

```

[↑ Back to docs](data_block_ut_cpp_docs.md)

### `data`

```

module infinity_core:ut.data_block;

```

[↑ Back to docs](data_block_ut_cpp_docs.md)

### `data_block`

```

module infinity_core:ut.data_block;

```

[↑ Back to docs](data_block_ut_cpp_docs.md)

### `data_block2`

```
    const char *ptr_r = buf.data();
    std::shared_ptr<DataBlock> data_block2 = DataBlock::ReadAdv(ptr_r, exp_size);
    EXPECT_EQ(ptr_r - buf.data()...
```

[↑ Back to docs](data_block_ut_cpp_docs.md)

### `data_type`

```
import knn_expr;
import data_type;

```

[↑ Back to docs](data_block_ut_cpp_docs.md)

### `decimal_info`

```
import logical_type;
import decimal_info;
import embedding_info;
```

[↑ Back to docs](data_block_ut_cpp_docs.md)

### `default_values`

```
import :data_block;
import :default_values;
import :profiler;
```

[↑ Back to docs](data_block_ut_cpp_docs.md)

### `dimension`

```

    // 32 dimension * float vector
    column_types.emplace_back(std::make_shared<DataType>(LogicalType::kEmbedding, EmbeddingInfo::Make(EmbeddingDat...
```

[↑ Back to docs](data_block_ut_cpp_docs.md)

### `distributed`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](data_block_ut_cpp_docs.md)


## E

### `EXPECT_EQ`

```
        Value value = data_block.GetValue(BoolColumnIndex, i);
        EXPECT_EQ(value.type().type(), LogicalType::kBoolean);
        EXPECT_EQ(value....
```

[↑ Back to docs](data_block_ut_cpp_docs.md)

### `EXPECT_FALSE`

```

    EXPECT_FALSE(data_block.Finalized());
    data_block.Finalize();
```

[↑ Back to docs](data_block_ut_cpp_docs.md)

### `EXPECT_NE`

```
    EXPECT_EQ(ptr_r - buf.data(), exp_size);
    EXPECT_NE(data_block2, nullptr);
    EXPECT_EQ(data_block == *data_block2, true);
```

[↑ Back to docs](data_block_ut_cpp_docs.md)

### `EXPECT_THROW_WITHOUT_STACKTRACE`

```
    }
    EXPECT_THROW_WITHOUT_STACKTRACE(data_block.AppendValue(1, Value::MakeBool(true)), UnrecoverableException);
    EXPECT_THROW_WITHOUT_STACKTRA...
```

[↑ Back to docs](data_block_ut_cpp_docs.md)

### `EXPECT_TRUE`

```
    data_block.Finalize();
    EXPECT_TRUE(data_block.Finalized());

```

[↑ Back to docs](data_block_ut_cpp_docs.md)

### `ElapsedToString`

```
    profiler.End();
    std::cout << "Initialize data block cost: " << profiler.ElapsedToString() << std::endl;

```

[↑ Back to docs](data_block_ut_cpp_docs.md)

### `EmbeddingDataType`

```
    // 32 dimension * float vector
    column_types.emplace_back(std::make_shared<DataType>(LogicalType::kEmbedding, EmbeddingInfo::Make(EmbeddingData...
```

[↑ Back to docs](data_block_ut_cpp_docs.md)

### `EmbeddingInfo`

```
    // 32 dimension * float vector
    column_types.emplace_back(std::make_shared<DataType>(LogicalType::kEmbedding, EmbeddingInfo::Make(EmbeddingData...
```

[↑ Back to docs](data_block_ut_cpp_docs.md)

### `End`

```

    profiler.End();
    std::cout << "Initialize data block cost: " << profiler.ElapsedToString() << std::endl;
```

[↑ Back to docs](data_block_ut_cpp_docs.md)

### `either`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](data_block_ut_cpp_docs.md)

### `embedding_info`

```
import decimal_info;
import embedding_info;
import array_info;
```

[↑ Back to docs](data_block_ut_cpp_docs.md)

### `emplace_back`

```
    // Bool * 1
    column_types.emplace_back(std::make_shared<DataType>(LogicalType::kBoolean));

```

[↑ Back to docs](data_block_ut_cpp_docs.md)

### `endl`

```
    profiler.End();
    std::cout << "Initialize data block cost: " << profiler.ElapsedToString() << std::endl;

```

[↑ Back to docs](data_block_ut_cpp_docs.md)

### `except`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](data_block_ut_cpp_docs.md)

### `exp_size`

```

    int32_t exp_size = data_block.GetSizeInBytes();
    std::vector<char> buf(exp_size);
```

[↑ Back to docs](data_block_ut_cpp_docs.md)

### `express`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](data_block_ut_cpp_docs.md)


## F

### `FillRowIDVector`

```
    row_ids->reserve(row_count);
    data_block.FillRowIDVector(row_ids, 1);
    for (u16 row_id = 0; row_id < row_count; ++row_id) {
```

[↑ Back to docs](data_block_ut_cpp_docs.md)

### `Finalize`

```

    EXPECT_FALSE(data_block.Finalized());
    data_block.Finalize();
```

[↑ Back to docs](data_block_ut_cpp_docs.md)

### `Finalized`

```

    EXPECT_FALSE(data_block.Finalized());
    data_block.Finalize();
```

[↑ Back to docs](data_block_ut_cpp_docs.md)

### `Float`

```

    // Float * 2
    column_types.emplace_back(std::make_shared<DataType>(LogicalType::kFloat));
```

[↑ Back to docs](data_block_ut_cpp_docs.md)

### `file`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](data_block_ut_cpp_docs.md)

### `float`

```

    // 32 dimension * float vector
    column_types.emplace_back(std::make_shared<DataType>(LogicalType::kEmbedding, EmbeddingInfo::Make(EmbeddingDat...
```

[↑ Back to docs](data_block_ut_cpp_docs.md)

### `for`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](data_block_ut_cpp_docs.md)


## G

### `Geography`

```

    // Geography * 7
    column_types.emplace_back(std::make_shared<DataType>(LogicalType::kPoint));
```

[↑ Back to docs](data_block_ut_cpp_docs.md)

### `GetSizeInBytes`

```

    int32_t exp_size = data_block.GetSizeInBytes();
    std::vector<char> buf(exp_size);
```

[↑ Back to docs](data_block_ut_cpp_docs.md)

### `GetValue`

```

    // Boolean: Test DataBlock::GetValue
    for (size_t i = 0; i < row_count; ++i) {
```

[↑ Back to docs](data_block_ut_cpp_docs.md)

### `global_resource_usage`

```

import global_resource_usage;
import internal_types;
```

[↑ Back to docs](data_block_ut_cpp_docs.md)

### `governing`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](data_block_ut_cpp_docs.md)

### `gtest_expand`

```

#include "unit_test/gtest_expand.h"

```

[↑ Back to docs](data_block_ut_cpp_docs.md)


## H

### `Heterogeneous`

```

    // Heterogeneous type * 1
    column_types.emplace_back(std::make_shared<DataType>(LogicalType::kMixed));
```

[↑ Back to docs](data_block_ut_cpp_docs.md)

### `handle`

```

    // TODO: how to handle Tuple type?
    // column_types.emplace_back(LogicalType::kTuple);
```

[↑ Back to docs](data_block_ut_cpp_docs.md)

### `how`

```

    // TODO: how to handle Tuple type?
    // column_types.emplace_back(LogicalType::kTuple);
```

[↑ Back to docs](data_block_ut_cpp_docs.md)

### `https`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](data_block_ut_cpp_docs.md)


## I

### `INSTANTIATE_TEST_SUITE_P`

```

INSTANTIATE_TEST_SUITE_P(TestWithDifferentParams,
                         DataBlockTest,
```

[↑ Back to docs](data_block_ut_cpp_docs.md)

### `INVALID_SEGMENT_ID`

```
        EXPECT_EQ((*row_ids)[row_id].segment_offset_, row_id + DEFAULT_BLOCK_CAPACITY);
        EXPECT_EQ((*row_ids)[row_id].segment_id_, INVALID_SEGM...
```

[↑ Back to docs](data_block_ut_cpp_docs.md)

### `Inc`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](data_block_ut_cpp_docs.md)

### `InfiniFlow`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](data_block_ut_cpp_docs.md)

### `Init`

```

    data_block.Init(column_types);

```

[↑ Back to docs](data_block_ut_cpp_docs.md)

### `Initialize`

```
    profiler.End();
    std::cout << "Initialize data block cost: " << profiler.ElapsedToString() << std::endl;

```

[↑ Back to docs](data_block_ut_cpp_docs.md)

### `Integer`

```

    // Integer * 5
    column_types.emplace_back(std::make_shared<DataType>(LogicalType::kTinyInt));
```

[↑ Back to docs](data_block_ut_cpp_docs.md)

### `implied`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](data_block_ut_cpp_docs.md)

### `import`

```

import :ut.base_test;
import :infinity_exception;
```

[↑ Back to docs](data_block_ut_cpp_docs.md)

### `include`

```

#include "unit_test/gtest_expand.h"

```

[↑ Back to docs](data_block_ut_cpp_docs.md)

### `infinity`

```

module infinity_core:ut.data_block;

```

[↑ Back to docs](data_block_ut_cpp_docs.md)

### `infinity_context`

```
import :value;
import :infinity_context;

```

[↑ Back to docs](data_block_ut_cpp_docs.md)

### `infinity_core`

```

module infinity_core:ut.data_block;

```

[↑ Back to docs](data_block_ut_cpp_docs.md)

### `infinity_exception`

```
import :ut.base_test;
import :infinity_exception;
import third_party;
```

[↑ Back to docs](data_block_ut_cpp_docs.md)

### `inserted`

```

    // Validate the inserted data.
    for (size_t i = 0; i < row_count; ++i) {
```

[↑ Back to docs](data_block_ut_cpp_docs.md)

### `int32_t`

```

    int32_t exp_size = data_block.GetSizeInBytes();
    std::vector<char> buf(exp_size);
```

[↑ Back to docs](data_block_ut_cpp_docs.md)

### `internal_types`

```
import global_resource_usage;
import internal_types;
import logical_type;
```

[↑ Back to docs](data_block_ut_cpp_docs.md)

### `into`

```

    // Test to store value into invalid column
    EXPECT_THROW_WITHOUT_STACKTRACE(data_block.SetValue(1, 0, Value::MakeTinyInt(static_cast<i8>(1))),...
```

[↑ Back to docs](data_block_ut_cpp_docs.md)

### `invalid`

```

    // Test to store value into invalid column
    EXPECT_THROW_WITHOUT_STACKTRACE(data_block.SetValue(1, 0, Value::MakeTinyInt(static_cast<i8>(1))),...
```

[↑ Back to docs](data_block_ut_cpp_docs.md)


## K

### `KIND`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](data_block_ut_cpp_docs.md)

### `knn_expr`

```
import array_info;
import knn_expr;
import data_type;
```

[↑ Back to docs](data_block_ut_cpp_docs.md)


## L

### `LICENSE`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](data_block_ut_cpp_docs.md)

### `License`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](data_block_ut_cpp_docs.md)

### `Licensed`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](data_block_ut_cpp_docs.md)

### `LogicalType`

```
    // Bool * 1
    column_types.emplace_back(std::make_shared<DataType>(LogicalType::kBoolean));

```

[↑ Back to docs](data_block_ut_cpp_docs.md)

### `language`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](data_block_ut_cpp_docs.md)

### `law`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](data_block_ut_cpp_docs.md)

### `licenses`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](data_block_ut_cpp_docs.md)

### `limitations`

```
// See the License for the specific language governing permissions and
// limitations under the License.

```

[↑ Back to docs](data_block_ut_cpp_docs.md)

### `logger`

```
import third_party;
import :logger;
import :table_def;
```

[↑ Back to docs](data_block_ut_cpp_docs.md)

### `logical_type`

```
import internal_types;
import logical_type;
import decimal_info;
```

[↑ Back to docs](data_block_ut_cpp_docs.md)


## M

### `Make`

```
    // Decimal * 1
    column_types.emplace_back(std::make_shared<DataType>(LogicalType::kDecimal, DecimalInfo::Make(38, 2)));

```

[↑ Back to docs](data_block_ut_cpp_docs.md)

### `MakeBool`

```
    for (size_t i = 0; i < row_count; ++i) {
        data_block.AppendValue(BoolColumnIndex, Value::MakeBool(i % 2 == 0));
    }
```

[↑ Back to docs](data_block_ut_cpp_docs.md)

### `MakeTinyInt`

```
    for (size_t i = 0; i < row_count; ++i) {
        data_block.AppendValue(TinyIntColumnIndex, Value::MakeTinyInt(static_cast<i8>(i)));
    }
```

[↑ Back to docs](data_block_ut_cpp_docs.md)

### `make_shared`

```
    // Bool * 1
    column_types.emplace_back(std::make_shared<DataType>(LogicalType::kBoolean));

```

[↑ Back to docs](data_block_ut_cpp_docs.md)

### `may`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](data_block_ut_cpp_docs.md)

### `module`

```

module;

```

[↑ Back to docs](data_block_ut_cpp_docs.md)


## N

### `NULL_CONFIG_PATH`

```
                         DataBlockTest,
                         ::testing::Values(BaseTestParamStr::NULL_CONFIG_PATH, BaseTestParamStr::VFS_OFF_CONFI...
```

[↑ Back to docs](data_block_ut_cpp_docs.md)

### `Nested`

```

    // Nested types * 2
    column_types.emplace_back(std::make_shared<DataType>(LogicalType::kArray, ArrayInfo::Make(DataType(LogicalType::kBigInt))...
```

[↑ Back to docs](data_block_ut_cpp_docs.md)

### `namespace`

```

using namespace infinity;

```

[↑ Back to docs](data_block_ut_cpp_docs.md)

### `not`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](data_block_ut_cpp_docs.md)

### `nullptr`

```
    EXPECT_EQ(ptr_r - buf.data(), exp_size);
    EXPECT_NE(data_block2, nullptr);
    EXPECT_EQ(data_block == *data_block2, true);
```

[↑ Back to docs](data_block_ut_cpp_docs.md)


## O

### `Other`

```

    // Other * 4
    //    column_types.emplace_back(std::make_shared<DataType>(LogicalType::kBitmap));
```

[↑ Back to docs](data_block_ut_cpp_docs.md)

### `obtain`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](data_block_ut_cpp_docs.md)

### `org`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](data_block_ut_cpp_docs.md)


## P

### `permissions`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](data_block_ut_cpp_docs.md)

### `profiler`

```
import :default_values;
import :profiler;
import :value;
```

[↑ Back to docs](data_block_ut_cpp_docs.md)

### `ptr`

```
    DataBlock data_block;
    std::vector<std::shared_ptr<DataType>> column_types;
    // Bool * 1
```

[↑ Back to docs](data_block_ut_cpp_docs.md)

### `ptr_r`

```

    const char *ptr_r = buf.data();
    std::shared_ptr<DataBlock> data_block2 = DataBlock::ReadAdv(ptr_r, exp_size);
```

[↑ Back to docs](data_block_ut_cpp_docs.md)

### `public`

```

class DataBlockTest : public BaseTestParamStr {};

```

[↑ Back to docs](data_block_ut_cpp_docs.md)


## R

### `ReadAdv`

```
    const char *ptr_r = buf.data();
    std::shared_ptr<DataBlock> data_block2 = DataBlock::ReadAdv(ptr_r, exp_size);
    EXPECT_EQ(ptr_r - buf.data()...
```

[↑ Back to docs](data_block_ut_cpp_docs.md)

### `ReadWrite`

```

TEST_P(DataBlockTest, ReadWrite) {
    using namespace infinity;
```

[↑ Back to docs](data_block_ut_cpp_docs.md)

### `Reset`

```

    // Test DataBlock::Reset
    data_block.Reset();
```

[↑ Back to docs](data_block_ut_cpp_docs.md)

### `RowID`

```

    std::shared_ptr<std::vector<RowID>> row_ids = std::make_shared<std::vector<RowID>>();
    row_ids->reserve(row_count);
```

[↑ Back to docs](data_block_ut_cpp_docs.md)

### `required`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](data_block_ut_cpp_docs.md)

### `reserve`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](data_block_ut_cpp_docs.md)

### `reserved`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](data_block_ut_cpp_docs.md)

### `rights`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](data_block_ut_cpp_docs.md)

### `row`

```

    size_t row_count = DEFAULT_VECTOR_SIZE;

```

[↑ Back to docs](data_block_ut_cpp_docs.md)

### `row_count`

```

    size_t row_count = DEFAULT_VECTOR_SIZE;

```

[↑ Back to docs](data_block_ut_cpp_docs.md)

### `row_id`

```

    std::shared_ptr<std::vector<RowID>> row_ids = std::make_shared<std::vector<RowID>>();
    row_ids->reserve(row_count);
```

[↑ Back to docs](data_block_ut_cpp_docs.md)

### `row_ids`

```

    std::shared_ptr<std::vector<RowID>> row_ids = std::make_shared<std::vector<RowID>>();
    row_ids->reserve(row_count);
```

[↑ Back to docs](data_block_ut_cpp_docs.md)


## S

### `See`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](data_block_ut_cpp_docs.md)

### `SetValue`

```
    // Test to store value into invalid column
    EXPECT_THROW_WITHOUT_STACKTRACE(data_block.SetValue(1, 0, Value::MakeTinyInt(static_cast<i8>(1))), ...
```

[↑ Back to docs](data_block_ut_cpp_docs.md)

### `segment_id_`

```
        EXPECT_EQ((*row_ids)[row_id].segment_offset_, row_id + DEFAULT_BLOCK_CAPACITY);
        EXPECT_EQ((*row_ids)[row_id].segment_id_, INVALID_SEGM...
```

[↑ Back to docs](data_block_ut_cpp_docs.md)

### `segment_offset_`

```
    for (u16 row_id = 0; row_id < row_count; ++row_id) {
        EXPECT_EQ((*row_ids)[row_id].segment_offset_, row_id + DEFAULT_BLOCK_CAPACITY);
     ...
```

[↑ Back to docs](data_block_ut_cpp_docs.md)

### `shared_ptr`

```
    DataBlock data_block;
    std::vector<std::shared_ptr<DataType>> column_types;
    // Bool * 1
```

[↑ Back to docs](data_block_ut_cpp_docs.md)

### `size_t`

```

    size_t row_count = DEFAULT_VECTOR_SIZE;

```

[↑ Back to docs](data_block_ut_cpp_docs.md)

### `software`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](data_block_ut_cpp_docs.md)

### `specific`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](data_block_ut_cpp_docs.md)

### `static_cast`

```
    for (size_t i = 0; i < row_count; ++i) {
        data_block.AppendValue(TinyIntColumnIndex, Value::MakeTinyInt(static_cast<i8>(i)));
    }
```

[↑ Back to docs](data_block_ut_cpp_docs.md)

### `std`

```
    DataBlock data_block;
    std::vector<std::shared_ptr<DataType>> column_types;
    // Bool * 1
```

[↑ Back to docs](data_block_ut_cpp_docs.md)

### `store`

```

    // Test to store value into invalid column
    EXPECT_THROW_WITHOUT_STACKTRACE(data_block.SetValue(1, 0, Value::MakeTinyInt(static_cast<i8>(1))),...
```

[↑ Back to docs](data_block_ut_cpp_docs.md)


## T

### `TEST_P`

```

TEST_P(DataBlockTest, test1) {
    using namespace infinity;
```

[↑ Back to docs](data_block_ut_cpp_docs.md)

### `TODO`

```

    // TODO: how to handle Tuple type?
    // column_types.emplace_back(LogicalType::kTuple);
```

[↑ Back to docs](data_block_ut_cpp_docs.md)

### `Test`

```

class DataBlockTest : public BaseTestParamStr {};

```

[↑ Back to docs](data_block_ut_cpp_docs.md)

### `TestWithDifferentParams`

```

INSTANTIATE_TEST_SUITE_P(TestWithDifferentParams,
                         DataBlockTest,
```

[↑ Back to docs](data_block_ut_cpp_docs.md)

### `Time`

```

    // Date and Time * 6
    column_types.emplace_back(std::make_shared<DataType>(LogicalType::kDate));
```

[↑ Back to docs](data_block_ut_cpp_docs.md)

### `TinyInt`

```
    // Integer * 5
    column_types.emplace_back(std::make_shared<DataType>(LogicalType::kTinyInt));
    column_types.emplace_back(std::make_shared<Da...
```

[↑ Back to docs](data_block_ut_cpp_docs.md)

### `TinyIntColumnIndex`

```
    // TinyInt: Test DataBlock::AppendValue
    constexpr size_t TinyIntColumnIndex = 1;
    for (size_t i = 0; i < row_count; ++i) {
```

[↑ Back to docs](data_block_ut_cpp_docs.md)

### `Tuple`

```

    // TODO: how to handle Tuple type?
    // column_types.emplace_back(LogicalType::kTuple);
```

[↑ Back to docs](data_block_ut_cpp_docs.md)

### `table_def`

```
import :logger;
import :table_def;
import :data_block;
```

[↑ Back to docs](data_block_ut_cpp_docs.md)

### `test1`

```

TEST_P(DataBlockTest, test1) {
    using namespace infinity;
```

[↑ Back to docs](data_block_ut_cpp_docs.md)

### `test2`

```

TEST_P(DataBlockTest, test2) {
    using namespace infinity;
```

[↑ Back to docs](data_block_ut_cpp_docs.md)

### `test3`

```

TEST_P(DataBlockTest, test3) {
    using namespace infinity;
```

[↑ Back to docs](data_block_ut_cpp_docs.md)

### `testing`

```
                         DataBlockTest,
                         ::testing::Values(BaseTestParamStr::NULL_CONFIG_PATH, BaseTestParamStr::VFS_OFF_CONFI...
```

[↑ Back to docs](data_block_ut_cpp_docs.md)

### `the`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](data_block_ut_cpp_docs.md)

### `third_party`

```
import :infinity_exception;
import third_party;
import :logger;
```

[↑ Back to docs](data_block_ut_cpp_docs.md)

### `this`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](data_block_ut_cpp_docs.md)

### `tiny_int`

```
        EXPECT_EQ(value.type().type(), LogicalType::kTinyInt);
        EXPECT_EQ(value.value_.tiny_int, i8(i));
    }
```

[↑ Back to docs](data_block_ut_cpp_docs.md)

### `true`

```
    }
    EXPECT_THROW_WITHOUT_STACKTRACE(data_block.AppendValue(1, Value::MakeBool(true)), UnrecoverableException);
    EXPECT_THROW_WITHOUT_STACKTRA...
```

[↑ Back to docs](data_block_ut_cpp_docs.md)

### `type`

```
import global_resource_usage;
import internal_types;
import logical_type;
```

[↑ Back to docs](data_block_ut_cpp_docs.md)

### `types`

```
import global_resource_usage;
import internal_types;
import logical_type;
```

[↑ Back to docs](data_block_ut_cpp_docs.md)


## U

### `Unless`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](data_block_ut_cpp_docs.md)

### `UnrecoverableException`

```
    }
    EXPECT_THROW_WITHOUT_STACKTRACE(data_block.AppendValue(1, Value::MakeBool(true)), UnrecoverableException);
    EXPECT_THROW_WITHOUT_STACKTRA...
```

[↑ Back to docs](data_block_ut_cpp_docs.md)

### `u16`

```

    u16 row_count = DEFAULT_VECTOR_SIZE;

```

[↑ Back to docs](data_block_ut_cpp_docs.md)

### `under`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](data_block_ut_cpp_docs.md)

### `unit_test`

```

#include "unit_test/gtest_expand.h"

```

[↑ Back to docs](data_block_ut_cpp_docs.md)

### `use`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](data_block_ut_cpp_docs.md)

### `using`

```

using namespace infinity;

```

[↑ Back to docs](data_block_ut_cpp_docs.md)


## V

### `VFS_OFF_CONFIG_PATH`

```
                         DataBlockTest,
                         ::testing::Values(BaseTestParamStr::NULL_CONFIG_PATH, BaseTestParamStr::VFS_OFF_CONFI...
```

[↑ Back to docs](data_block_ut_cpp_docs.md)

### `Validate`

```

    // Validate the inserted data.
    for (size_t i = 0; i < row_count; ++i) {
```

[↑ Back to docs](data_block_ut_cpp_docs.md)

### `Value`

```
                         DataBlockTest,
                         ::testing::Values(BaseTestParamStr::NULL_CONFIG_PATH, BaseTestParamStr::VFS_OFF_CONFI...
```

[↑ Back to docs](data_block_ut_cpp_docs.md)

### `Values`

```
                         DataBlockTest,
                         ::testing::Values(BaseTestParamStr::NULL_CONFIG_PATH, BaseTestParamStr::VFS_OFF_CONFI...
```

[↑ Back to docs](data_block_ut_cpp_docs.md)

### `Varchar`

```

    // Varchar * 1
    column_types.emplace_back(std::make_shared<DataType>(LogicalType::kVarchar));
```

[↑ Back to docs](data_block_ut_cpp_docs.md)

### `Version`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](data_block_ut_cpp_docs.md)

### `valid`

```

    // Test to store value into invalid column
    EXPECT_THROW_WITHOUT_STACKTRACE(data_block.SetValue(1, 0, Value::MakeTinyInt(static_cast<i8>(1))),...
```

[↑ Back to docs](data_block_ut_cpp_docs.md)

### `value`

```
import :data_block;
import :default_values;
import :profiler;
```

[↑ Back to docs](data_block_ut_cpp_docs.md)

### `value_`

```
        EXPECT_EQ(value.type().type(), LogicalType::kBoolean);
        EXPECT_EQ(value.value_.boolean, (i % 2 == 0));
    }
```

[↑ Back to docs](data_block_ut_cpp_docs.md)

### `vector`

```
    DataBlock data_block;
    std::vector<std::shared_ptr<DataType>> column_types;
    // Bool * 1
```

[↑ Back to docs](data_block_ut_cpp_docs.md)


## W

### `WARRANTIES`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](data_block_ut_cpp_docs.md)

### `WITHOUT`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](data_block_ut_cpp_docs.md)

### `WriteAdv`

```

    data_block.WriteAdv(ptr);
    EXPECT_EQ(ptr - buf.data(), exp_size);
```

[↑ Back to docs](data_block_ut_cpp_docs.md)

### `with`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](data_block_ut_cpp_docs.md)

### `writing`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](data_block_ut_cpp_docs.md)

### `www`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](data_block_ut_cpp_docs.md)


## Y

### `You`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](data_block_ut_cpp_docs.md)

### `you`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](data_block_ut_cpp_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
