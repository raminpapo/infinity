# Keywords Index: column_vector_mixed_ut_nimpl.cpp

**Source:** `src/unit_test/storage/column_vector/column_vector_mixed_ut_nimpl.cpp`
**Total Keywords:** 306

---


## A

### `ANY`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](column_vector_mixed_ut_nimpl_cpp_docs.md)

### `All`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](column_vector_mixed_ut_nimpl_cpp_docs.md)

### `Apache`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](column_vector_mixed_ut_nimpl_cpp_docs.md)

### `Append`

```

        column_vector.AppendValue(v);
        Value vx = column_vector.GetValueByIndex(i);
```

[↑ Back to docs](column_vector_mixed_ut_nimpl_cpp_docs.md)

### `AppendByPtr`

```
        MixedT mixed_integer1 = MixedType::MakeInteger(i);
        column_vector.AppendByPtr((ptr_t)(&mixed_integer1));
        Value vx = column_vect...
```

[↑ Back to docs](column_vector_mixed_ut_nimpl_cpp_docs.md)

### `AppendValue`

```

        column_vector.AppendValue(v);
        Value vx = column_vector.GetValueByIndex(i);
```

[↑ Back to docs](column_vector_mixed_ut_nimpl_cpp_docs.md)

### `Array`

```
        {
            MixedType mixed_array7 = MixedType::MakeArray(5);
            // Integer
```

[↑ Back to docs](column_vector_mixed_ut_nimpl_cpp_docs.md)

### `ArrayMixedType`

```
            EXPECT_EQ(value1_ptr->type, MixedValueType::kArray);
            auto *array_value_ptr = (ArrayMixedType *)(value1_ptr);
            EXPEC...
```

[↑ Back to docs](column_vector_mixed_ut_nimpl_cpp_docs.md)

### `agreed`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](column_vector_mixed_ut_nimpl_cpp_docs.md)

### `and`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](column_vector_mixed_ut_nimpl_cpp_docs.md)

### `apache`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](column_vector_mixed_ut_nimpl_cpp_docs.md)

### `applicable`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](column_vector_mixed_ut_nimpl_cpp_docs.md)

### `array`

```

        // Key7: array with 5 trivial type inside
        {
```

[↑ Back to docs](column_vector_mixed_ut_nimpl_cpp_docs.md)

### `array_mixed_ptr`

```
        const MixedT &array_ref = vx.value_.mixed_value;
        auto *array_mixed_ptr = (ArrayMixedType *)(&vx.value_.mixed_value);
        EXPECT_EQ...
```

[↑ Back to docs](column_vector_mixed_ut_nimpl_cpp_docs.md)

### `array_ref`

```

        const MixedT &array_ref = vx.value_.mixed_value;
        auto *array_mixed_ptr = (ArrayMixedType *)(&vx.value_.mixed_value);
```

[↑ Back to docs](column_vector_mixed_ut_nimpl_cpp_docs.md)

### `array_value1_ptr`

```
            {
                auto *array_value1_ptr = value1_ptr->GetByIndex(0);
                EXPECT_EQ(array_value1_ptr->type, MixedValueType::kI...
```

[↑ Back to docs](column_vector_mixed_ut_nimpl_cpp_docs.md)

### `array_value2_ptr`

```
            {
                auto *array_value2_ptr = value1_ptr->GetByIndex(1);
                EXPECT_EQ(array_value2_ptr->type, MixedValueType::kF...
```

[↑ Back to docs](column_vector_mixed_ut_nimpl_cpp_docs.md)

### `array_value3_ptr`

```
            {
                auto *array_value3_ptr = value1_ptr->GetByIndex(2);
                EXPECT_EQ(array_value3_ptr->type, MixedValueType::kS...
```

[↑ Back to docs](column_vector_mixed_ut_nimpl_cpp_docs.md)

### `array_value4_ptr`

```
            {
                auto *array_value4_ptr = value1_ptr->GetByIndex(3);
                EXPECT_EQ(array_value4_ptr->type, MixedValueType::kL...
```

[↑ Back to docs](column_vector_mixed_ut_nimpl_cpp_docs.md)

### `array_value5_ptr`

```
            {
                auto *array_value5_ptr = value1_ptr->GetByIndex(4);
                EXPECT_EQ(array_value5_ptr->type, MixedValueType::kN...
```

[↑ Back to docs](column_vector_mixed_ut_nimpl_cpp_docs.md)

### `array_value_ptr`

```
            EXPECT_EQ(value1_ptr->type, MixedValueType::kArray);
            auto *array_value_ptr = (ArrayMixedType *)(value1_ptr);
            EXPEC...
```

[↑ Back to docs](column_vector_mixed_ut_nimpl_cpp_docs.md)

### `auto`

```
        EXPECT_EQ(vx.value_.mixed_value.type, MixedValueType::kInteger);
        auto *integer_mixed_ptr = (IntegerMixedType *)(&vx.value_.mixed_value...
```

[↑ Back to docs](column_vector_mixed_ut_nimpl_cpp_docs.md)


## B

### `BASIS`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](column_vector_mixed_ut_nimpl_cpp_docs.md)

### `BaseMixedType`

```

        String value_header(long_str_mixed_ptr->header, BaseMixedType::LONG_STR_HEADER);
        EXPECT_STREQ(value_header.c_str(), header.c_str());
```

[↑ Back to docs](column_vector_mixed_ut_nimpl_cpp_docs.md)

### `BaseTest`

```
using namespace infinity;
class ColumnVectorMixedTest : public BaseTest {};

```

[↑ Back to docs](column_vector_mixed_ut_nimpl_cpp_docs.md)

### `base_test`

```

import :ut.base_test;
import :infinity_exception;
```

[↑ Back to docs](column_vector_mixed_ut_nimpl_cpp_docs.md)

### `buffer_`

```
    EXPECT_EQ(column_vector.data_type(), data_type);
    EXPECT_EQ(column_vector.buffer_->buffer_type_, VectorBufferType::kStandard);

```

[↑ Back to docs](column_vector_mixed_ut_nimpl_cpp_docs.md)

### `buffer_type_`

```
    EXPECT_EQ(column_vector.data_type(), data_type);
    EXPECT_EQ(column_vector.buffer_->buffer_type_, VectorBufferType::kStandard);

```

[↑ Back to docs](column_vector_mixed_ut_nimpl_cpp_docs.md)


## C

### `CONDITIONS`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](column_vector_mixed_ut_nimpl_cpp_docs.md)

### `ColumnVector`

```
using namespace infinity;
class ColumnVectorMixedTest : public BaseTest {};

```

[↑ Back to docs](column_vector_mixed_ut_nimpl_cpp_docs.md)

### `ColumnVectorMixedTest`

```
using namespace infinity;
class ColumnVectorMixedTest : public BaseTest {};

```

[↑ Back to docs](column_vector_mixed_ut_nimpl_cpp_docs.md)

### `ColumnVectorType`

```
    
    EXPECT_THROW_WITHOUT_STACKTRACE(column_vector.SetVectorType(ColumnVectorType::kFlat), UnrecoverableException);

```

[↑ Back to docs](column_vector_mixed_ut_nimpl_cpp_docs.md)

### `CopyIntoArray`

```

            mixed_array1.CopyIntoArray(mixed_tuple5, 5);
        }
```

[↑ Back to docs](column_vector_mixed_ut_nimpl_cpp_docs.md)

### `CopyIntoTuple`

```

            mixed_tuple1.CopyIntoTuple("key6", mixed_tuple_key6);
        }
```

[↑ Back to docs](column_vector_mixed_ut_nimpl_cpp_docs.md)

### `Copyright`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](column_vector_mixed_ut_nimpl_cpp_docs.md)

### `c_str`

```
        EXPECT_EQ(short_str_mixed_ptr->length, str.size());
        EXPECT_STREQ(short_str_mixed_ptr->ptr, str.c_str());
        EXPECT_THROW_WITHOUT_...
```

[↑ Back to docs](column_vector_mixed_ut_nimpl_cpp_docs.md)

### `capacity`

```

    EXPECT_EQ(column_vector.capacity(), (u64)DEFAULT_VECTOR_SIZE);
    EXPECT_EQ(column_vector.Size(), 0u);
```

[↑ Back to docs](column_vector_mixed_ut_nimpl_cpp_docs.md)

### `class`

```
using namespace infinity;
class ColumnVectorMixedTest : public BaseTest {};

```

[↑ Back to docs](column_vector_mixed_ut_nimpl_cpp_docs.md)

### `clone_column_vector`

```

    ColumnVector clone_column_vector(data_type);
    clone_column_vector.ShallowCopy(column_vector);
```

[↑ Back to docs](column_vector_mixed_ut_nimpl_cpp_docs.md)

### `column_constant`

```

    ColumnVector column_constant(data_type);
    for (i64 i = 0; i < DEFAULT_VECTOR_SIZE; ++i) {
```

[↑ Back to docs](column_vector_mixed_ut_nimpl_cpp_docs.md)

### `column_vector`

```

module infinity_core:ut.column_vector_mixed;

```

[↑ Back to docs](column_vector_mixed_ut_nimpl_cpp_docs.md)

### `column_vector_mixed`

```

module infinity_core:ut.column_vector_mixed;

```

[↑ Back to docs](column_vector_mixed_ut_nimpl_cpp_docs.md)

### `compliance`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](column_vector_mixed_ut_nimpl_cpp_docs.md)

### `const`

```

    ColumnVector column_constant(data_type);
    for (i64 i = 0; i < DEFAULT_VECTOR_SIZE; ++i) {
```

[↑ Back to docs](column_vector_mixed_ut_nimpl_cpp_docs.md)

### `copy`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](column_vector_mixed_ut_nimpl_cpp_docs.md)

### `count`

```
    i64 end_idx = 3 * DEFAULT_VECTOR_SIZE / 4;
    i64 count = end_idx - start_idx;
    target_column_vector.Initialize(column_vector, start_idx, end_...
```

[↑ Back to docs](column_vector_mixed_ut_nimpl_cpp_docs.md)


## D

### `DEFAULT_VECTOR_SIZE`

```

    EXPECT_EQ(column_vector.capacity(), (u64)DEFAULT_VECTOR_SIZE);
    EXPECT_EQ(column_vector.Size(), 0u);
```

[↑ Back to docs](column_vector_mixed_ut_nimpl_cpp_docs.md)

### `DataType`

```

    std::shared_ptr<DataType> data_type = std::make_shared<DataType>(LogicalType::kMixed);
    ColumnVector column_vector(data_type);
```

[↑ Back to docs](column_vector_mixed_ut_nimpl_cpp_docs.md)

### `data`

```

    std::shared_ptr<DataType> data_type = std::make_shared<DataType>(LogicalType::kMixed);
    ColumnVector column_vector(data_type);
```

[↑ Back to docs](column_vector_mixed_ut_nimpl_cpp_docs.md)

### `data_type`

```

    std::shared_ptr<DataType> data_type = std::make_shared<DataType>(LogicalType::kMixed);
    ColumnVector column_vector(data_type);
```

[↑ Back to docs](column_vector_mixed_ut_nimpl_cpp_docs.md)

### `data_type_size_`

```
    EXPECT_THROW_WITHOUT_STACKTRACE(column_vector.GetValueByIndex(0), UnrecoverableException);
    EXPECT_EQ(column_vector.data_type_size_, 16u);
    ...
```

[↑ Back to docs](column_vector_mixed_ut_nimpl_cpp_docs.md)

### `default_values`

```
import :value;
import :default_values;
import third_party;
```

[↑ Back to docs](column_vector_mixed_ut_nimpl_cpp_docs.md)

### `distributed`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](column_vector_mixed_ut_nimpl_cpp_docs.md)


## E

### `EXPECT_EQ`

```

    EXPECT_EQ(column_vector.capacity(), (u64)DEFAULT_VECTOR_SIZE);
    EXPECT_EQ(column_vector.Size(), 0u);
```

[↑ Back to docs](column_vector_mixed_ut_nimpl_cpp_docs.md)

### `EXPECT_FLOAT_EQ`

```
        auto *float_mixed_ptr = (FloatMixedType *)(&vx.value_.mixed_value);
        EXPECT_FLOAT_EQ(float_mixed_ptr->value, static_cast<f64>(i));
    ...
```

[↑ Back to docs](column_vector_mixed_ut_nimpl_cpp_docs.md)

### `EXPECT_NE`

```
    EXPECT_EQ(column_vector.data_type_size_, 16u);
    EXPECT_NE(column_vector.data(), nullptr);
    EXPECT_EQ(column_vector.vector_type(), ColumnVect...
```

[↑ Back to docs](column_vector_mixed_ut_nimpl_cpp_docs.md)

### `EXPECT_STREQ`

```
        EXPECT_EQ(short_str_mixed_ptr->length, str.size());
        EXPECT_STREQ(short_str_mixed_ptr->ptr, str.c_str());
        EXPECT_THROW_WITHOUT_...
```

[↑ Back to docs](column_vector_mixed_ut_nimpl_cpp_docs.md)

### `EXPECT_THROW_WITHOUT_STACKTRACE`

```
    
    EXPECT_THROW_WITHOUT_STACKTRACE(column_vector.SetVectorType(ColumnVectorType::kFlat), UnrecoverableException);

```

[↑ Back to docs](column_vector_mixed_ut_nimpl_cpp_docs.md)

### `EXPECT_TRUE`

```
    EXPECT_NE(column_vector.nulls_ptr_, nullptr);
    EXPECT_TRUE(column_vector.initialized);

```

[↑ Back to docs](column_vector_mixed_ut_nimpl_cpp_docs.md)

### `either`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](column_vector_mixed_ut_nimpl_cpp_docs.md)

### `end_idx`

```
    i64 start_idx = DEFAULT_VECTOR_SIZE / 4;
    i64 end_idx = 3 * DEFAULT_VECTOR_SIZE / 4;
    i64 count = end_idx - start_idx;
```

[↑ Back to docs](column_vector_mixed_ut_nimpl_cpp_docs.md)

### `endif`

```

#endif

```

[↑ Back to docs](column_vector_mixed_ut_nimpl_cpp_docs.md)

### `except`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](column_vector_mixed_ut_nimpl_cpp_docs.md)

### `express`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](column_vector_mixed_ut_nimpl_cpp_docs.md)


## F

### `Finalize`

```
        column_constant.SetValueByIndex(0, column_vector.GetValueByIndex(i));
        column_constant.Finalize(1);

```

[↑ Back to docs](column_vector_mixed_ut_nimpl_cpp_docs.md)

### `Float`

```
    for (i64 i = 0; i < DEFAULT_VECTOR_SIZE; ++i) {
        MixedT mixed_float1 = MixedType::MakeFloat(static_cast<f64>(i));
        Value v = Value::...
```

[↑ Back to docs](column_vector_mixed_ut_nimpl_cpp_docs.md)

### `FloatMixedType`

```
        EXPECT_EQ(vx.value_.mixed_value.type, MixedValueType::kFloat);
        auto *float_mixed_ptr = (FloatMixedType *)(&vx.value_.mixed_value);
   ...
```

[↑ Back to docs](column_vector_mixed_ut_nimpl_cpp_docs.md)

### `f64`

```
    for (i64 i = 0; i < DEFAULT_VECTOR_SIZE; ++i) {
        MixedT mixed_float1 = MixedType::MakeFloat(static_cast<f64>(i));
        Value v = Value::...
```

[↑ Back to docs](column_vector_mixed_ut_nimpl_cpp_docs.md)

### `false`

```
    EXPECT_NE(column_vector.data(), nullptr);
    EXPECT_EQ(column_vector.initialized, false);

```

[↑ Back to docs](column_vector_mixed_ut_nimpl_cpp_docs.md)

### `file`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](column_vector_mixed_ut_nimpl_cpp_docs.md)

### `float`

```

TEST_F(ColumnVectorMixedTest, mixed_float_a) {
    using namespace infinity;
```

[↑ Back to docs](column_vector_mixed_ut_nimpl_cpp_docs.md)

### `float_mixed_ptr`

```
        EXPECT_EQ(vx.value_.mixed_value.type, MixedValueType::kFloat);
        auto *float_mixed_ptr = (FloatMixedType *)(&vx.value_.mixed_value);
   ...
```

[↑ Back to docs](column_vector_mixed_ut_nimpl_cpp_docs.md)

### `float_value_ptr`

```
            EXPECT_EQ(value1_ptr->type, MixedValueType::kFloat);
            auto *float_value_ptr = (FloatMixedType *)(value1_ptr);
            EXPEC...
```

[↑ Back to docs](column_vector_mixed_ut_nimpl_cpp_docs.md)

### `for`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](column_vector_mixed_ut_nimpl_cpp_docs.md)

### `fvalue`

```
        mixed_tuple1.InsertIntegerIntoTuple("key1", i);
        f64 fvalue = static_cast<f64>(i) + static_cast<f64>(i) / 10.0f;
        mixed_tuple1.I...
```

[↑ Back to docs](column_vector_mixed_ut_nimpl_cpp_docs.md)


## G

### `GetByIndex`

```
            {
                auto *array_value1_ptr = value1_ptr->GetByIndex(0);
                EXPECT_EQ(array_value1_ptr->type, MixedValueType::kI...
```

[↑ Back to docs](column_vector_mixed_ut_nimpl_cpp_docs.md)

### `GetFromTuple`

```
        {
            auto *value1_ptr = tuple_ref.GetFromTuple("key1");
            EXPECT_EQ(value1_ptr->type, MixedValueType::kInteger);
```

[↑ Back to docs](column_vector_mixed_ut_nimpl_cpp_docs.md)

### `GetValueByIndex`

```

    EXPECT_THROW_WITHOUT_STACKTRACE(column_vector.GetValueByIndex(0), UnrecoverableException);
    EXPECT_EQ(column_vector.data_type_size_, 16u);
```

[↑ Back to docs](column_vector_mixed_ut_nimpl_cpp_docs.md)

### `global_resource_usage`

```

import global_resource_usage;
import internal_types;
```

[↑ Back to docs](column_vector_mixed_ut_nimpl_cpp_docs.md)

### `governing`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](column_vector_mixed_ut_nimpl_cpp_docs.md)

### `gtest_expand`

```

#include "unit_test/gtest_expand.h"

```

[↑ Back to docs](column_vector_mixed_ut_nimpl_cpp_docs.md)


## H

### `header`

```
        String str(20, 'a' + i % 26);
        String header(5, 'a' + i % 26);
        MixedT mixed_str1 = MixedType::MakeString(str);
```

[↑ Back to docs](column_vector_mixed_ut_nimpl_cpp_docs.md)

### `https`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](column_vector_mixed_ut_nimpl_cpp_docs.md)


## I

### `Inc`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](column_vector_mixed_ut_nimpl_cpp_docs.md)

### `InfiniFlow`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](column_vector_mixed_ut_nimpl_cpp_docs.md)

### `Initialize`

```
    ColumnVector column_vector(data_type);
    column_vector.Initialize();

```

[↑ Back to docs](column_vector_mixed_ut_nimpl_cpp_docs.md)

### `InsertFloatIntoArray`

```
            // Float
            mixed_array7.InsertFloatIntoArray(fvalue, 1);
            // Short str
```

[↑ Back to docs](column_vector_mixed_ut_nimpl_cpp_docs.md)

### `InsertFloatIntoTuple`

```
        f64 fvalue = static_cast<f64>(i) + static_cast<f64>(i) / 10.0f;
        mixed_tuple1.InsertFloatIntoTuple("key2", fvalue);

```

[↑ Back to docs](column_vector_mixed_ut_nimpl_cpp_docs.md)

### `InsertIntegerIntoArray`

```
            // Integer
            mixed_array7.InsertIntegerIntoArray(i, 0);
            // Float
```

[↑ Back to docs](column_vector_mixed_ut_nimpl_cpp_docs.md)

### `InsertIntegerIntoTuple`

```
        MixedType mixed_tuple1 = MixedType::MakeTuple(7);
        mixed_tuple1.InsertIntegerIntoTuple("key1", i);
        f64 fvalue = static_cast<f64...
```

[↑ Back to docs](column_vector_mixed_ut_nimpl_cpp_docs.md)

### `InsertNullIntoArray`

```
            // Null
            mixed_array7.InsertNullIntoArray(4);
            mixed_tuple1.CopyIntoTuple("key7", mixed_array7);
```

[↑ Back to docs](column_vector_mixed_ut_nimpl_cpp_docs.md)

### `InsertNullIntoTuple`

```
        mixed_tuple1.InsertStringIntoTuple("key4", long_str);
        mixed_tuple1.InsertNullIntoTuple("key5");

```

[↑ Back to docs](column_vector_mixed_ut_nimpl_cpp_docs.md)

### `InsertStringIntoArray`

```
            // Short str
            mixed_array7.InsertStringIntoArray(short_str, 2);
            // Long str
```

[↑ Back to docs](column_vector_mixed_ut_nimpl_cpp_docs.md)

### `InsertStringIntoTuple`

```
        String short_str(10, 'a' + i % 26);
        mixed_tuple1.InsertStringIntoTuple("key3", short_str);

```

[↑ Back to docs](column_vector_mixed_ut_nimpl_cpp_docs.md)

### `Integer`

```
    for (i64 i = 0; i < DEFAULT_VECTOR_SIZE; ++i) {
        MixedT mixed_integer1 = MixedType::MakeInteger(i);
        Value v = Value::MakeMixedData(...
```

[↑ Back to docs](column_vector_mixed_ut_nimpl_cpp_docs.md)

### `IntegerMixedType`

```
        EXPECT_EQ(vx.value_.mixed_value.type, MixedValueType::kInteger);
        auto *integer_mixed_ptr = (IntegerMixedType *)(&vx.value_.mixed_value...
```

[↑ Back to docs](column_vector_mixed_ut_nimpl_cpp_docs.md)

### `i64`

```

    for (i64 i = 0; i < DEFAULT_VECTOR_SIZE; ++i) {
        MixedT mixed_integer1 = MixedType::MakeInteger(i);
```

[↑ Back to docs](column_vector_mixed_ut_nimpl_cpp_docs.md)

### `idx`

```
    input_select.Initialize(DEFAULT_VECTOR_SIZE / 2);
    for (size_t idx = 0; idx < DEFAULT_VECTOR_SIZE / 2; ++idx) {
        input_select.Append(idx...
```

[↑ Back to docs](column_vector_mixed_ut_nimpl_cpp_docs.md)

### `implemented`

```

// TODO: Mixed type is not implemented
#if 0
```

[↑ Back to docs](column_vector_mixed_ut_nimpl_cpp_docs.md)

### `implied`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](column_vector_mixed_ut_nimpl_cpp_docs.md)

### `import`

```

import :ut.base_test;
import :infinity_exception;
```

[↑ Back to docs](column_vector_mixed_ut_nimpl_cpp_docs.md)

### `include`

```

#include "unit_test/gtest_expand.h"

```

[↑ Back to docs](column_vector_mixed_ut_nimpl_cpp_docs.md)

### `infinity`

```

module infinity_core:ut.column_vector_mixed;

```

[↑ Back to docs](column_vector_mixed_ut_nimpl_cpp_docs.md)

### `infinity_context`

```

import :infinity_context;
import :selection;
```

[↑ Back to docs](column_vector_mixed_ut_nimpl_cpp_docs.md)

### `infinity_core`

```

module infinity_core:ut.column_vector_mixed;

```

[↑ Back to docs](column_vector_mixed_ut_nimpl_cpp_docs.md)

### `infinity_exception`

```
import :ut.base_test;
import :infinity_exception;
import :logger;
```

[↑ Back to docs](column_vector_mixed_ut_nimpl_cpp_docs.md)

### `initialized`

```
    EXPECT_NE(column_vector.nulls_ptr_, nullptr);
    EXPECT_TRUE(column_vector.initialized);

```

[↑ Back to docs](column_vector_mixed_ut_nimpl_cpp_docs.md)

### `input_select`

```

    Selection input_select;
    input_select.Initialize(DEFAULT_VECTOR_SIZE / 2);
```

[↑ Back to docs](column_vector_mixed_ut_nimpl_cpp_docs.md)

### `inside`

```

        // Key6: tuple with 5 trivial type inside
        {
```

[↑ Back to docs](column_vector_mixed_ut_nimpl_cpp_docs.md)

### `integer`

```

TEST_F(ColumnVectorMixedTest, mixed_integer_a) {
    using namespace infinity;
```

[↑ Back to docs](column_vector_mixed_ut_nimpl_cpp_docs.md)

### `integer_mixed_ptr`

```
        EXPECT_EQ(vx.value_.mixed_value.type, MixedValueType::kInteger);
        auto *integer_mixed_ptr = (IntegerMixedType *)(&vx.value_.mixed_value...
```

[↑ Back to docs](column_vector_mixed_ut_nimpl_cpp_docs.md)

### `integer_value_ptr`

```
            EXPECT_EQ(value1_ptr->type, MixedValueType::kInteger);
            auto *integer_value_ptr = (IntegerMixedType *)(value1_ptr);
           ...
```

[↑ Back to docs](column_vector_mixed_ut_nimpl_cpp_docs.md)

### `internal_types`

```
import global_resource_usage;
import internal_types;
import logical_type;
```

[↑ Back to docs](column_vector_mixed_ut_nimpl_cpp_docs.md)


## K

### `KIND`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](column_vector_mixed_ut_nimpl_cpp_docs.md)

### `Key51`

```
            EXPECT_EQ(mixed_tuple5.type, MixedValueType::kTuple);
            // Key51: integer
            mixed_tuple5.InsertIntegerIntoTuple("key51...
```

[↑ Back to docs](column_vector_mixed_ut_nimpl_cpp_docs.md)

### `Key52`

```
            mixed_tuple5.InsertIntegerIntoTuple("key51", i);
            // Key52: float
            mixed_tuple5.InsertFloatIntoTuple("key52", fvalue...
```

[↑ Back to docs](column_vector_mixed_ut_nimpl_cpp_docs.md)

### `Key53`

```
            mixed_tuple5.InsertFloatIntoTuple("key52", fvalue);
            // Key53: short string
            mixed_tuple5.InsertStringIntoTuple("key...
```

[↑ Back to docs](column_vector_mixed_ut_nimpl_cpp_docs.md)

### `Key54`

```
            mixed_tuple5.InsertStringIntoTuple("key53", short_str);
            // Key54: long string
            mixed_tuple5.InsertStringIntoTuple("...
```

[↑ Back to docs](column_vector_mixed_ut_nimpl_cpp_docs.md)

### `Key55`

```
            mixed_tuple5.InsertStringIntoTuple("key54", long_str);
            // Key55: null
            mixed_tuple5.InsertNullIntoTuple("key55");
```

[↑ Back to docs](column_vector_mixed_ut_nimpl_cpp_docs.md)

### `Key6`

```

        // Key6: tuple with 5 trivial type inside
        {
```

[↑ Back to docs](column_vector_mixed_ut_nimpl_cpp_docs.md)

### `Key61`

```
            MixedType mixed_tuple_key6 = MixedType::MakeTuple(5);
            // Key61: integer
            mixed_tuple_key6.InsertIntegerIntoTuple("k...
```

[↑ Back to docs](column_vector_mixed_ut_nimpl_cpp_docs.md)

### `Key62`

```
            mixed_tuple_key6.InsertIntegerIntoTuple("key61", i);
            // Key62: float
            mixed_tuple_key6.InsertFloatIntoTuple("key62"...
```

[↑ Back to docs](column_vector_mixed_ut_nimpl_cpp_docs.md)

### `Key63`

```
            mixed_tuple_key6.InsertFloatIntoTuple("key62", fvalue);
            // Key63: short string
            mixed_tuple_key6.InsertStringIntoTu...
```

[↑ Back to docs](column_vector_mixed_ut_nimpl_cpp_docs.md)

### `Key64`

```
            mixed_tuple_key6.InsertStringIntoTuple("key63", short_str);
            // Key64: long string
            mixed_tuple_key6.InsertStringInt...
```

[↑ Back to docs](column_vector_mixed_ut_nimpl_cpp_docs.md)

### `Key65`

```
            mixed_tuple_key6.InsertStringIntoTuple("key64", long_str);
            // Key65: null
            mixed_tuple_key6.InsertNullIntoTuple("ke...
```

[↑ Back to docs](column_vector_mixed_ut_nimpl_cpp_docs.md)

### `Key7`

```

        // Key7: array with 5 trivial type inside
        {
```

[↑ Back to docs](column_vector_mixed_ut_nimpl_cpp_docs.md)

### `key1`

```
        MixedType mixed_tuple1 = MixedType::MakeTuple(7);
        mixed_tuple1.InsertIntegerIntoTuple("key1", i);
        f64 fvalue = static_cast<f64...
```

[↑ Back to docs](column_vector_mixed_ut_nimpl_cpp_docs.md)

### `key2`

```
        f64 fvalue = static_cast<f64>(i) + static_cast<f64>(i) / 10.0f;
        mixed_tuple1.InsertFloatIntoTuple("key2", fvalue);

```

[↑ Back to docs](column_vector_mixed_ut_nimpl_cpp_docs.md)

### `key3`

```
        String short_str(10, 'a' + i % 26);
        mixed_tuple1.InsertStringIntoTuple("key3", short_str);

```

[↑ Back to docs](column_vector_mixed_ut_nimpl_cpp_docs.md)

### `key4`

```
        String long_str(20, 'a' + i % 26);
        mixed_tuple1.InsertStringIntoTuple("key4", long_str);
        mixed_tuple1.InsertNullIntoTuple("key...
```

[↑ Back to docs](column_vector_mixed_ut_nimpl_cpp_docs.md)

### `key5`

```
        mixed_tuple1.InsertStringIntoTuple("key4", long_str);
        mixed_tuple1.InsertNullIntoTuple("key5");

```

[↑ Back to docs](column_vector_mixed_ut_nimpl_cpp_docs.md)

### `key51`

```
            // Key51: integer
            mixed_tuple5.InsertIntegerIntoTuple("key51", i);
            // Key52: float
```

[↑ Back to docs](column_vector_mixed_ut_nimpl_cpp_docs.md)

### `key52`

```
            // Key52: float
            mixed_tuple5.InsertFloatIntoTuple("key52", fvalue);
            // Key53: short string
```

[↑ Back to docs](column_vector_mixed_ut_nimpl_cpp_docs.md)

### `key53`

```
            // Key53: short string
            mixed_tuple5.InsertStringIntoTuple("key53", short_str);
            // Key54: long string
```

[↑ Back to docs](column_vector_mixed_ut_nimpl_cpp_docs.md)

### `key54`

```
            // Key54: long string
            mixed_tuple5.InsertStringIntoTuple("key54", long_str);
            // Key55: null
```

[↑ Back to docs](column_vector_mixed_ut_nimpl_cpp_docs.md)

### `key55`

```
            // Key55: null
            mixed_tuple5.InsertNullIntoTuple("key55");

```

[↑ Back to docs](column_vector_mixed_ut_nimpl_cpp_docs.md)

### `key6`

```
        {
            MixedType mixed_tuple_key6 = MixedType::MakeTuple(5);
            // Key61: integer
```

[↑ Back to docs](column_vector_mixed_ut_nimpl_cpp_docs.md)

### `key61`

```
            // Key61: integer
            mixed_tuple_key6.InsertIntegerIntoTuple("key61", i);
            // Key62: float
```

[↑ Back to docs](column_vector_mixed_ut_nimpl_cpp_docs.md)

### `key62`

```
            // Key62: float
            mixed_tuple_key6.InsertFloatIntoTuple("key62", fvalue);
            // Key63: short string
```

[↑ Back to docs](column_vector_mixed_ut_nimpl_cpp_docs.md)

### `key63`

```
            // Key63: short string
            mixed_tuple_key6.InsertStringIntoTuple("key63", short_str);
            // Key64: long string
```

[↑ Back to docs](column_vector_mixed_ut_nimpl_cpp_docs.md)

### `key64`

```
            // Key64: long string
            mixed_tuple_key6.InsertStringIntoTuple("key64", long_str);
            // Key65: null
```

[↑ Back to docs](column_vector_mixed_ut_nimpl_cpp_docs.md)

### `key65`

```
            // Key65: null
            mixed_tuple_key6.InsertNullIntoTuple("key65");

```

[↑ Back to docs](column_vector_mixed_ut_nimpl_cpp_docs.md)

### `key7`

```
            mixed_array7.InsertNullIntoArray(4);
            mixed_tuple1.CopyIntoTuple("key7", mixed_array7);
        }
```

[↑ Back to docs](column_vector_mixed_ut_nimpl_cpp_docs.md)


## L

### `LICENSE`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](column_vector_mixed_ut_nimpl_cpp_docs.md)

### `LONG_STR_HEADER`

```

        String value_header(long_str_mixed_ptr->header, BaseMixedType::LONG_STR_HEADER);
        EXPECT_STREQ(value_header.c_str(), header.c_str());
```

[↑ Back to docs](column_vector_mixed_ut_nimpl_cpp_docs.md)

### `License`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](column_vector_mixed_ut_nimpl_cpp_docs.md)

### `Licensed`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](column_vector_mixed_ut_nimpl_cpp_docs.md)

### `LogicalType`

```

    std::shared_ptr<DataType> data_type = std::make_shared<DataType>(LogicalType::kMixed);
    ColumnVector column_vector(data_type);
```

[↑ Back to docs](column_vector_mixed_ut_nimpl_cpp_docs.md)

### `Long`

```
        EXPECT_EQ(vx.type().type(), LogicalType::kMixed);
        EXPECT_EQ(vx.value_.mixed_value.type, MixedValueType::kLongStr);
        auto *long_...
```

[↑ Back to docs](column_vector_mixed_ut_nimpl_cpp_docs.md)

### `LongStrMixedType`

```
        EXPECT_EQ(vx.value_.mixed_value.type, MixedValueType::kLongStr);
        auto *long_str_mixed_ptr = (LongStrMixedType *)(&vx.value_.mixed_valu...
```

[↑ Back to docs](column_vector_mixed_ut_nimpl_cpp_docs.md)

### `language`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](column_vector_mixed_ut_nimpl_cpp_docs.md)

### `law`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](column_vector_mixed_ut_nimpl_cpp_docs.md)

### `length`

```
        auto *short_str_mixed_ptr = (ShortStrMixedType *)(&vx.value_.mixed_value);
        EXPECT_EQ(short_str_mixed_ptr->length, str.size());
       ...
```

[↑ Back to docs](column_vector_mixed_ut_nimpl_cpp_docs.md)

### `licenses`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](column_vector_mixed_ut_nimpl_cpp_docs.md)

### `limitations`

```
// See the License for the specific language governing permissions and
// limitations under the License.

```

[↑ Back to docs](column_vector_mixed_ut_nimpl_cpp_docs.md)

### `logger`

```
import :infinity_exception;
import :logger;
import :column_vector;
```

[↑ Back to docs](column_vector_mixed_ut_nimpl_cpp_docs.md)

### `logical_type`

```
import internal_types;
import logical_type;

```

[↑ Back to docs](column_vector_mixed_ut_nimpl_cpp_docs.md)

### `long`

```

TEST_F(ColumnVectorMixedTest, mixed_long_str_a) {
    using namespace infinity;
```

[↑ Back to docs](column_vector_mixed_ut_nimpl_cpp_docs.md)

### `long_str`

```

TEST_F(ColumnVectorMixedTest, mixed_long_str_a) {
    using namespace infinity;
```

[↑ Back to docs](column_vector_mixed_ut_nimpl_cpp_docs.md)

### `long_str_mixed_ptr`

```
        EXPECT_EQ(vx.value_.mixed_value.type, MixedValueType::kLongStr);
        auto *long_str_mixed_ptr = (LongStrMixedType *)(&vx.value_.mixed_valu...
```

[↑ Back to docs](column_vector_mixed_ut_nimpl_cpp_docs.md)

### `long_str_value_ptr`

```
            EXPECT_EQ(value1_ptr->type, MixedValueType::kLongStr);
            auto *long_str_value_ptr = (LongStrMixedType *)(value1_ptr);

```

[↑ Back to docs](column_vector_mixed_ut_nimpl_cpp_docs.md)


## M

### `MakeArray`

```
        {
            MixedType mixed_array7 = MixedType::MakeArray(5);
            // Integer
```

[↑ Back to docs](column_vector_mixed_ut_nimpl_cpp_docs.md)

### `MakeFloat`

```
    for (i64 i = 0; i < DEFAULT_VECTOR_SIZE; ++i) {
        MixedT mixed_float1 = MixedType::MakeFloat(static_cast<f64>(i));
        Value v = Value::...
```

[↑ Back to docs](column_vector_mixed_ut_nimpl_cpp_docs.md)

### `MakeInteger`

```
    for (i64 i = 0; i < DEFAULT_VECTOR_SIZE; ++i) {
        MixedT mixed_integer1 = MixedType::MakeInteger(i);
        Value v = Value::MakeMixedData(...
```

[↑ Back to docs](column_vector_mixed_ut_nimpl_cpp_docs.md)

### `MakeMissing`

```
    for (i64 i = 0; i < DEFAULT_VECTOR_SIZE; ++i) {
        MixedT mixed_missing = MixedType::MakeMissing();
        Value v = Value::MakeMixedData(mi...
```

[↑ Back to docs](column_vector_mixed_ut_nimpl_cpp_docs.md)

### `MakeMixedData`

```
        MixedT mixed_integer1 = MixedType::MakeInteger(i);
        Value v = Value::MakeMixedData(mixed_integer1);
        EXPECT_EQ(v.GetValueByIndex...
```

[↑ Back to docs](column_vector_mixed_ut_nimpl_cpp_docs.md)

### `MakeNull`

```
    for (i64 i = 0; i < DEFAULT_VECTOR_SIZE; ++i) {
        MixedT mixed_null = MixedType::MakeNull();
        Value v = Value::MakeMixedData(mixed_nu...
```

[↑ Back to docs](column_vector_mixed_ut_nimpl_cpp_docs.md)

### `MakeString`

```
        String str = std::to_string(i);
        MixedT mixed_str1 = MixedType::MakeString(str);
        Value v = Value::MakeMixedData(mixed_str1);
```

[↑ Back to docs](column_vector_mixed_ut_nimpl_cpp_docs.md)

### `MakeTuple`

```

        MixedType mixed_tuple1 = MixedType::MakeTuple(7);
        mixed_tuple1.InsertIntegerIntoTuple("key1", i);
```

[↑ Back to docs](column_vector_mixed_ut_nimpl_cpp_docs.md)

### `Mixed`

```

// TODO: Mixed type is not implemented
#if 0
```

[↑ Back to docs](column_vector_mixed_ut_nimpl_cpp_docs.md)

### `MixedT`

```
using namespace infinity;
class ColumnVectorMixedTest : public BaseTest {};

```

[↑ Back to docs](column_vector_mixed_ut_nimpl_cpp_docs.md)

### `MixedType`

```
    for (i64 i = 0; i < DEFAULT_VECTOR_SIZE; ++i) {
        MixedT mixed_integer1 = MixedType::MakeInteger(i);
        Value v = Value::MakeMixedData(...
```

[↑ Back to docs](column_vector_mixed_ut_nimpl_cpp_docs.md)

### `MixedValueType`

```
        EXPECT_EQ(vx.type().type(), LogicalType::kMixed);
        EXPECT_EQ(vx.value_.mixed_value.type, MixedValueType::kInteger);
        auto *integ...
```

[↑ Back to docs](column_vector_mixed_ut_nimpl_cpp_docs.md)

### `make_shared`

```

    std::shared_ptr<DataType> data_type = std::make_shared<DataType>(LogicalType::kMixed);
    ColumnVector column_vector(data_type);
```

[↑ Back to docs](column_vector_mixed_ut_nimpl_cpp_docs.md)

### `may`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](column_vector_mixed_ut_nimpl_cpp_docs.md)

### `mixed_array1`

```

        MixedType mixed_array1 = MixedType::MakeArray(7);
        EXPECT_EQ(mixed_array1.type, MixedValueType::kArray);
```

[↑ Back to docs](column_vector_mixed_ut_nimpl_cpp_docs.md)

### `mixed_array7`

```
        {
            MixedType mixed_array7 = MixedType::MakeArray(5);
            // Integer
```

[↑ Back to docs](column_vector_mixed_ut_nimpl_cpp_docs.md)

### `mixed_array_a`

```

TEST_F(ColumnVectorMixedTest, mixed_array_a) {
    using namespace infinity;
```

[↑ Back to docs](column_vector_mixed_ut_nimpl_cpp_docs.md)

### `mixed_array_column_slice_init`

```

TEST_F(ColumnVectorMixedTest, mixed_array_column_slice_init) {
    using namespace infinity;
```

[↑ Back to docs](column_vector_mixed_ut_nimpl_cpp_docs.md)

### `mixed_array_column_vector_select`

```

TEST_F(ColumnVectorMixedTest, mixed_array_column_vector_select) {
    using namespace infinity;
```

[↑ Back to docs](column_vector_mixed_ut_nimpl_cpp_docs.md)

### `mixed_float1`

```
    for (i64 i = 0; i < DEFAULT_VECTOR_SIZE; ++i) {
        MixedT mixed_float1 = MixedType::MakeFloat(static_cast<f64>(i));
        Value v = Value::...
```

[↑ Back to docs](column_vector_mixed_ut_nimpl_cpp_docs.md)

### `mixed_float_a`

```

TEST_F(ColumnVectorMixedTest, mixed_float_a) {
    using namespace infinity;
```

[↑ Back to docs](column_vector_mixed_ut_nimpl_cpp_docs.md)

### `mixed_float_column_slice_init`

```

TEST_F(ColumnVectorMixedTest, mixed_float_column_slice_init) {
    using namespace infinity;
```

[↑ Back to docs](column_vector_mixed_ut_nimpl_cpp_docs.md)

### `mixed_float_column_vector_select`

```

TEST_F(ColumnVectorMixedTest, mixed_float_column_vector_select) {
    using namespace infinity;
```

[↑ Back to docs](column_vector_mixed_ut_nimpl_cpp_docs.md)

### `mixed_integer1`

```
    for (i64 i = 0; i < DEFAULT_VECTOR_SIZE; ++i) {
        MixedT mixed_integer1 = MixedType::MakeInteger(i);
        Value v = Value::MakeMixedData(...
```

[↑ Back to docs](column_vector_mixed_ut_nimpl_cpp_docs.md)

### `mixed_integer_a`

```

TEST_F(ColumnVectorMixedTest, mixed_integer_a) {
    using namespace infinity;
```

[↑ Back to docs](column_vector_mixed_ut_nimpl_cpp_docs.md)

### `mixed_integer_column_slice_init`

```

TEST_F(ColumnVectorMixedTest, mixed_integer_column_slice_init) {
    using namespace infinity;
```

[↑ Back to docs](column_vector_mixed_ut_nimpl_cpp_docs.md)

### `mixed_integer_column_vector_select`

```

TEST_F(ColumnVectorMixedTest, mixed_integer_column_vector_select) {
    using namespace infinity;
```

[↑ Back to docs](column_vector_mixed_ut_nimpl_cpp_docs.md)

### `mixed_long_str_a`

```

TEST_F(ColumnVectorMixedTest, mixed_long_str_a) {
    using namespace infinity;
```

[↑ Back to docs](column_vector_mixed_ut_nimpl_cpp_docs.md)

### `mixed_long_str_column_slice_init`

```

TEST_F(ColumnVectorMixedTest, mixed_long_str_column_slice_init) {
    using namespace infinity;
```

[↑ Back to docs](column_vector_mixed_ut_nimpl_cpp_docs.md)

### `mixed_long_str_column_vector_select`

```

TEST_F(ColumnVectorMixedTest, mixed_long_str_column_vector_select) {
    using namespace infinity;
```

[↑ Back to docs](column_vector_mixed_ut_nimpl_cpp_docs.md)

### `mixed_missing`

```

TEST_F(ColumnVectorMixedTest, mixed_missing_a) {
    using namespace infinity;
```

[↑ Back to docs](column_vector_mixed_ut_nimpl_cpp_docs.md)

### `mixed_missing_a`

```

TEST_F(ColumnVectorMixedTest, mixed_missing_a) {
    using namespace infinity;
```

[↑ Back to docs](column_vector_mixed_ut_nimpl_cpp_docs.md)

### `mixed_missing_column_slice_init`

```

TEST_F(ColumnVectorMixedTest, mixed_missing_column_slice_init) {
    using namespace infinity;
```

[↑ Back to docs](column_vector_mixed_ut_nimpl_cpp_docs.md)

### `mixed_missing_column_vector_select`

```

TEST_F(ColumnVectorMixedTest, mixed_missing_column_vector_select) {
    using namespace infinity;
```

[↑ Back to docs](column_vector_mixed_ut_nimpl_cpp_docs.md)

### `mixed_null`

```

TEST_F(ColumnVectorMixedTest, mixed_null_a) {
    using namespace infinity;
```

[↑ Back to docs](column_vector_mixed_ut_nimpl_cpp_docs.md)

### `mixed_null_a`

```

TEST_F(ColumnVectorMixedTest, mixed_null_a) {
    using namespace infinity;
```

[↑ Back to docs](column_vector_mixed_ut_nimpl_cpp_docs.md)

### `mixed_null_column_slice_init`

```

TEST_F(ColumnVectorMixedTest, mixed_null_column_slice_init) {
    using namespace infinity;
```

[↑ Back to docs](column_vector_mixed_ut_nimpl_cpp_docs.md)

### `mixed_null_column_vector_select`

```

TEST_F(ColumnVectorMixedTest, mixed_null_column_vector_select) {
    using namespace infinity;
```

[↑ Back to docs](column_vector_mixed_ut_nimpl_cpp_docs.md)

### `mixed_short_str_a`

```

TEST_F(ColumnVectorMixedTest, mixed_short_str_a) {
    using namespace infinity;
```

[↑ Back to docs](column_vector_mixed_ut_nimpl_cpp_docs.md)

### `mixed_short_str_column_slice_init`

```

TEST_F(ColumnVectorMixedTest, mixed_short_str_column_slice_init) {
    using namespace infinity;
```

[↑ Back to docs](column_vector_mixed_ut_nimpl_cpp_docs.md)

### `mixed_short_str_column_vector_select`

```

TEST_F(ColumnVectorMixedTest, mixed_short_str_column_vector_select) {
    using namespace infinity;
```

[↑ Back to docs](column_vector_mixed_ut_nimpl_cpp_docs.md)

### `mixed_str1`

```
        String str = std::to_string(i);
        MixedT mixed_str1 = MixedType::MakeString(str);
        Value v = Value::MakeMixedData(mixed_str1);
```

[↑ Back to docs](column_vector_mixed_ut_nimpl_cpp_docs.md)

### `mixed_tuple1`

```

        MixedType mixed_tuple1 = MixedType::MakeTuple(7);
        mixed_tuple1.InsertIntegerIntoTuple("key1", i);
```

[↑ Back to docs](column_vector_mixed_ut_nimpl_cpp_docs.md)

### `mixed_tuple5`

```
        {
            MixedType mixed_tuple5 = MixedType::MakeTuple(5);
            EXPECT_EQ(mixed_tuple5.type, MixedValueType::kTuple);
```

[↑ Back to docs](column_vector_mixed_ut_nimpl_cpp_docs.md)

### `mixed_tuple_a`

```

TEST_F(ColumnVectorMixedTest, mixed_tuple_a) {
    using namespace infinity;
```

[↑ Back to docs](column_vector_mixed_ut_nimpl_cpp_docs.md)

### `mixed_tuple_column_slice_init`

```

TEST_F(ColumnVectorMixedTest, mixed_tuple_column_slice_init) {
    using namespace infinity;
```

[↑ Back to docs](column_vector_mixed_ut_nimpl_cpp_docs.md)

### `mixed_tuple_column_vector_select`

```

TEST_F(ColumnVectorMixedTest, mixed_tuple_column_vector_select) {
    using namespace infinity;
```

[↑ Back to docs](column_vector_mixed_ut_nimpl_cpp_docs.md)

### `mixed_tuple_key6`

```
        {
            MixedType mixed_tuple_key6 = MixedType::MakeTuple(5);
            // Key61: integer
```

[↑ Back to docs](column_vector_mixed_ut_nimpl_cpp_docs.md)

### `mixed_value`

```
        EXPECT_EQ(vx.type().type(), LogicalType::kMixed);
        EXPECT_EQ(vx.value_.mixed_value.type, MixedValueType::kInteger);
        auto *integ...
```

[↑ Back to docs](column_vector_mixed_ut_nimpl_cpp_docs.md)

### `module`

```

module;

```

[↑ Back to docs](column_vector_mixed_ut_nimpl_cpp_docs.md)


## N

### `Null`

```
    for (i64 i = 0; i < DEFAULT_VECTOR_SIZE; ++i) {
        MixedT mixed_null = MixedType::MakeNull();
        Value v = Value::MakeMixedData(mixed_nu...
```

[↑ Back to docs](column_vector_mixed_ut_nimpl_cpp_docs.md)

### `namespace`

```
#if 0
using namespace infinity;
class ColumnVectorMixedTest : public BaseTest {};
```

[↑ Back to docs](column_vector_mixed_ut_nimpl_cpp_docs.md)

### `nested_array`

```
        {
            MixedType nested_array = MixedType::MakeArray(5);
            // Integer
```

[↑ Back to docs](column_vector_mixed_ut_nimpl_cpp_docs.md)

### `nested_array_ptr1`

```
                    {
                        auto *nested_array_ptr1 = (ArrayMixedType *)(value7_ptr);
                        EXPECT_EQ(nested_array...
```

[↑ Back to docs](column_vector_mixed_ut_nimpl_cpp_docs.md)

### `nested_float_value_ptr`

```
                EXPECT_EQ(nested_value_ptr->type, MixedValueType::kFloat);
                auto *nested_float_value_ptr = (FloatMixedType *)(nested_va...
```

[↑ Back to docs](column_vector_mixed_ut_nimpl_cpp_docs.md)

### `nested_integer_value_ptr`

```
                EXPECT_EQ(nested_value_ptr->type, MixedValueType::kInteger);
                auto *nested_integer_value_ptr = (IntegerMixedType *)(nes...
```

[↑ Back to docs](column_vector_mixed_ut_nimpl_cpp_docs.md)

### `nested_long_str_ptr`

```
                EXPECT_EQ(nested_value_ptr->type, MixedValueType::kLongStr);
                auto *nested_long_str_ptr = (LongStrMixedType *)(nested_v...
```

[↑ Back to docs](column_vector_mixed_ut_nimpl_cpp_docs.md)

### `nested_short_str_ptr`

```
                EXPECT_EQ(nested_value_ptr->type, MixedValueType::kShortStr);
                auto *nested_short_str_ptr = (ShortStrMixedType *)(neste...
```

[↑ Back to docs](column_vector_mixed_ut_nimpl_cpp_docs.md)

### `nested_value_ptr`

```
            {
                auto *nested_value_ptr = value1_ptr->GetFromTuple("key61");
                EXPECT_EQ(nested_value_ptr->type, MixedValue...
```

[↑ Back to docs](column_vector_mixed_ut_nimpl_cpp_docs.md)

### `not`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](column_vector_mixed_ut_nimpl_cpp_docs.md)

### `null`

```
    EXPECT_EQ(column_vector.data_type_size_, 16u);
    EXPECT_NE(column_vector.data(), nullptr);
    EXPECT_EQ(column_vector.vector_type(), ColumnVect...
```

[↑ Back to docs](column_vector_mixed_ut_nimpl_cpp_docs.md)

### `nullptr`

```
    EXPECT_EQ(column_vector.data_type_size_, 16u);
    EXPECT_NE(column_vector.data(), nullptr);
    EXPECT_EQ(column_vector.vector_type(), ColumnVect...
```

[↑ Back to docs](column_vector_mixed_ut_nimpl_cpp_docs.md)

### `nulls_ptr_`

```
    EXPECT_NE(column_vector.buffer_, nullptr);
    EXPECT_NE(column_vector.nulls_ptr_, nullptr);
    EXPECT_TRUE(column_vector.initialized);
```

[↑ Back to docs](column_vector_mixed_ut_nimpl_cpp_docs.md)


## O

### `obtain`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](column_vector_mixed_ut_nimpl_cpp_docs.md)

### `org`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](column_vector_mixed_ut_nimpl_cpp_docs.md)


## P

### `permissions`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](column_vector_mixed_ut_nimpl_cpp_docs.md)

### `ptr`

```

    std::shared_ptr<DataType> data_type = std::make_shared<DataType>(LogicalType::kMixed);
    ColumnVector column_vector(data_type);
```

[↑ Back to docs](column_vector_mixed_ut_nimpl_cpp_docs.md)

### `ptr_t`

```
        MixedT mixed_integer1 = MixedType::MakeInteger(i);
        column_vector.AppendByPtr((ptr_t)(&mixed_integer1));
        Value vx = column_vect...
```

[↑ Back to docs](column_vector_mixed_ut_nimpl_cpp_docs.md)

### `public`

```
using namespace infinity;
class ColumnVectorMixedTest : public BaseTest {};

```

[↑ Back to docs](column_vector_mixed_ut_nimpl_cpp_docs.md)


## R

### `Reset`

```

    column_vector.Reset();
    EXPECT_EQ(column_vector.capacity(), 0u);
```

[↑ Back to docs](column_vector_mixed_ut_nimpl_cpp_docs.md)

### `required`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](column_vector_mixed_ut_nimpl_cpp_docs.md)

### `reserved`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](column_vector_mixed_ut_nimpl_cpp_docs.md)

### `result`

```

            String result(short_str_value_ptr->ptr, short_str_value_ptr->length);
            EXPECT_STREQ(result.c_str(), short_str.c_str());
```

[↑ Back to docs](column_vector_mixed_ut_nimpl_cpp_docs.md)

### `rights`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](column_vector_mixed_ut_nimpl_cpp_docs.md)


## S

### `See`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](column_vector_mixed_ut_nimpl_cpp_docs.md)

### `Selection`

```

    Selection input_select;
    input_select.Initialize(DEFAULT_VECTOR_SIZE / 2);
```

[↑ Back to docs](column_vector_mixed_ut_nimpl_cpp_docs.md)

### `SetValueByIndex`

```
        column_constant.Initialize(ColumnVectorType::kConstant, DEFAULT_VECTOR_SIZE);
        column_constant.SetValueByIndex(0, column_vector.GetValu...
```

[↑ Back to docs](column_vector_mixed_ut_nimpl_cpp_docs.md)

### `SetVectorType`

```
    
    EXPECT_THROW_WITHOUT_STACKTRACE(column_vector.SetVectorType(ColumnVectorType::kFlat), UnrecoverableException);

```

[↑ Back to docs](column_vector_mixed_ut_nimpl_cpp_docs.md)

### `ShallowCopy`

```
    ColumnVector clone_column_vector(data_type);
    clone_column_vector.ShallowCopy(column_vector);
    EXPECT_EQ(column_vector.Size(), clone_column_...
```

[↑ Back to docs](column_vector_mixed_ut_nimpl_cpp_docs.md)

### `Short`

```
        EXPECT_EQ(vx.type().type(), LogicalType::kMixed);
        EXPECT_EQ(vx.value_.mixed_value.type, MixedValueType::kShortStr);
        auto *shor...
```

[↑ Back to docs](column_vector_mixed_ut_nimpl_cpp_docs.md)

### `ShortStrMixedType`

```
        EXPECT_EQ(vx.value_.mixed_value.type, MixedValueType::kShortStr);
        auto *short_str_mixed_ptr = (ShortStrMixedType *)(&vx.value_.mixed_v...
```

[↑ Back to docs](column_vector_mixed_ut_nimpl_cpp_docs.md)

### `Size`

```
    EXPECT_EQ(column_vector.capacity(), (u64)DEFAULT_VECTOR_SIZE);
    EXPECT_EQ(column_vector.Size(), 0u);

```

[↑ Back to docs](column_vector_mixed_ut_nimpl_cpp_docs.md)

### `String`

```
    for (i64 i = 0; i < DEFAULT_VECTOR_SIZE; ++i) {
        String str = std::to_string(i);
        MixedT mixed_str1 = MixedType::MakeString(str);
```

[↑ Back to docs](column_vector_mixed_ut_nimpl_cpp_docs.md)

### `selection`

```
import :infinity_context;
import :selection;
import :vector_buffer;
```

[↑ Back to docs](column_vector_mixed_ut_nimpl_cpp_docs.md)

### `shared_ptr`

```

    std::shared_ptr<DataType> data_type = std::make_shared<DataType>(LogicalType::kMixed);
    ColumnVector column_vector(data_type);
```

[↑ Back to docs](column_vector_mixed_ut_nimpl_cpp_docs.md)

### `short`

```

TEST_F(ColumnVectorMixedTest, mixed_short_str_a) {
    using namespace infinity;
```

[↑ Back to docs](column_vector_mixed_ut_nimpl_cpp_docs.md)

### `short_str`

```

TEST_F(ColumnVectorMixedTest, mixed_short_str_a) {
    using namespace infinity;
```

[↑ Back to docs](column_vector_mixed_ut_nimpl_cpp_docs.md)

### `short_str_mixed_ptr`

```
        EXPECT_EQ(vx.value_.mixed_value.type, MixedValueType::kShortStr);
        auto *short_str_mixed_ptr = (ShortStrMixedType *)(&vx.value_.mixed_v...
```

[↑ Back to docs](column_vector_mixed_ut_nimpl_cpp_docs.md)

### `short_str_value_ptr`

```
            EXPECT_EQ(value1_ptr->type, MixedValueType::kShortStr);
            auto *short_str_value_ptr = (ShortStrMixedType *)(value1_ptr);

```

[↑ Back to docs](column_vector_mixed_ut_nimpl_cpp_docs.md)

### `size`

```
    EXPECT_THROW_WITHOUT_STACKTRACE(column_vector.GetValueByIndex(0), UnrecoverableException);
    EXPECT_EQ(column_vector.data_type_size_, 16u);
    ...
```

[↑ Back to docs](column_vector_mixed_ut_nimpl_cpp_docs.md)

### `size_t`

```
    input_select.Initialize(DEFAULT_VECTOR_SIZE / 2);
    for (size_t idx = 0; idx < DEFAULT_VECTOR_SIZE / 2; ++idx) {
        input_select.Append(idx...
```

[↑ Back to docs](column_vector_mixed_ut_nimpl_cpp_docs.md)

### `software`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](column_vector_mixed_ut_nimpl_cpp_docs.md)

### `specific`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](column_vector_mixed_ut_nimpl_cpp_docs.md)

### `src_idx`

```
    for (i64 i = 0; i < count; ++i) {
        i64 src_idx = start_idx + i;
        Value vx = target_column_vector.GetValueByIndex(i);
```

[↑ Back to docs](column_vector_mixed_ut_nimpl_cpp_docs.md)

### `start_idx`

```
    ColumnVector target_column_vector(data_type);
    i64 start_idx = DEFAULT_VECTOR_SIZE / 4;
    i64 end_idx = 3 * DEFAULT_VECTOR_SIZE / 4;
```

[↑ Back to docs](column_vector_mixed_ut_nimpl_cpp_docs.md)

### `static_cast`

```
    for (i64 i = 0; i < DEFAULT_VECTOR_SIZE; ++i) {
        MixedT mixed_float1 = MixedType::MakeFloat(static_cast<f64>(i));
        Value v = Value::...
```

[↑ Back to docs](column_vector_mixed_ut_nimpl_cpp_docs.md)

### `std`

```

    std::shared_ptr<DataType> data_type = std::make_shared<DataType>(LogicalType::kMixed);
    ColumnVector column_vector(data_type);
```

[↑ Back to docs](column_vector_mixed_ut_nimpl_cpp_docs.md)

### `str`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](column_vector_mixed_ut_nimpl_cpp_docs.md)

### `string`

```
    for (i64 i = 0; i < DEFAULT_VECTOR_SIZE; ++i) {
        String str = std::to_string(i);
        MixedT mixed_str1 = MixedType::MakeString(str);
```

[↑ Back to docs](column_vector_mixed_ut_nimpl_cpp_docs.md)


## T

### `TEST_F`

```

TEST_F(ColumnVectorMixedTest, mixed_integer_a) {
    using namespace infinity;
```

[↑ Back to docs](column_vector_mixed_ut_nimpl_cpp_docs.md)

### `TODO`

```

// TODO: Mixed type is not implemented
#if 0
```

[↑ Back to docs](column_vector_mixed_ut_nimpl_cpp_docs.md)

### `Tuple`

```

        MixedType mixed_tuple1 = MixedType::MakeTuple(7);
        mixed_tuple1.InsertIntegerIntoTuple("key1", i);
```

[↑ Back to docs](column_vector_mixed_ut_nimpl_cpp_docs.md)

### `TupleMixedType`

```
        const MixedT &tuple_ref = vx.value_.mixed_value;
        auto *tuple_mixed_ptr = (TupleMixedType *)(&vx.value_.mixed_value);
        EXPECT_EQ...
```

[↑ Back to docs](column_vector_mixed_ut_nimpl_cpp_docs.md)

### `target_column_vector`

```

    ColumnVector target_column_vector(data_type);
    target_column_vector.Initialize(column_vector, input_select);
```

[↑ Back to docs](column_vector_mixed_ut_nimpl_cpp_docs.md)

### `the`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](column_vector_mixed_ut_nimpl_cpp_docs.md)

### `third_party`

```
import :default_values;
import third_party;

```

[↑ Back to docs](column_vector_mixed_ut_nimpl_cpp_docs.md)

### `this`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](column_vector_mixed_ut_nimpl_cpp_docs.md)

### `to_string`

```
    for (i64 i = 0; i < DEFAULT_VECTOR_SIZE; ++i) {
        String str = std::to_string(i);
        MixedT mixed_str1 = MixedType::MakeString(str);
```

[↑ Back to docs](column_vector_mixed_ut_nimpl_cpp_docs.md)

### `trivial`

```

        // Key6: tuple with 5 trivial type inside
        {
```

[↑ Back to docs](column_vector_mixed_ut_nimpl_cpp_docs.md)

### `tuple`

```

TEST_F(ColumnVectorMixedTest, mixed_tuple_a) {
    using namespace infinity;
```

[↑ Back to docs](column_vector_mixed_ut_nimpl_cpp_docs.md)

### `tuple_mixed_ptr`

```
        const MixedT &tuple_ref = vx.value_.mixed_value;
        auto *tuple_mixed_ptr = (TupleMixedType *)(&vx.value_.mixed_value);
        EXPECT_EQ...
```

[↑ Back to docs](column_vector_mixed_ut_nimpl_cpp_docs.md)

### `tuple_ptr5`

```
                    {
                        auto *tuple_ptr5 = (TupleMixedType *)(value6_ptr);
                        EXPECT_EQ(tuple_ptr5->count, ...
```

[↑ Back to docs](column_vector_mixed_ut_nimpl_cpp_docs.md)

### `tuple_ref`

```

        const MixedT &tuple_ref = vx.value_.mixed_value;
        auto *tuple_mixed_ptr = (TupleMixedType *)(&vx.value_.mixed_value);
```

[↑ Back to docs](column_vector_mixed_ut_nimpl_cpp_docs.md)

### `tuple_value_ptr`

```
            EXPECT_EQ(value1_ptr->type, MixedValueType::kTuple);
            auto *tuple_value_ptr = (TupleMixedType *)(value1_ptr);
            EXPEC...
```

[↑ Back to docs](column_vector_mixed_ut_nimpl_cpp_docs.md)

### `type`

```
import global_resource_usage;
import internal_types;
import logical_type;
```

[↑ Back to docs](column_vector_mixed_ut_nimpl_cpp_docs.md)


## U

### `Unless`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](column_vector_mixed_ut_nimpl_cpp_docs.md)

### `UnrecoverableException`

```
    
    EXPECT_THROW_WITHOUT_STACKTRACE(column_vector.SetVectorType(ColumnVectorType::kFlat), UnrecoverableException);

```

[↑ Back to docs](column_vector_mixed_ut_nimpl_cpp_docs.md)

### `u64`

```

    EXPECT_EQ(column_vector.capacity(), (u64)DEFAULT_VECTOR_SIZE);
    EXPECT_EQ(column_vector.Size(), 0u);
```

[↑ Back to docs](column_vector_mixed_ut_nimpl_cpp_docs.md)

### `under`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](column_vector_mixed_ut_nimpl_cpp_docs.md)

### `unit_test`

```

#include "unit_test/gtest_expand.h"

```

[↑ Back to docs](column_vector_mixed_ut_nimpl_cpp_docs.md)

### `use`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](column_vector_mixed_ut_nimpl_cpp_docs.md)

### `using`

```
#if 0
using namespace infinity;
class ColumnVectorMixedTest : public BaseTest {};
```

[↑ Back to docs](column_vector_mixed_ut_nimpl_cpp_docs.md)


## V

### `Value`

```

    EXPECT_THROW_WITHOUT_STACKTRACE(column_vector.GetValueByIndex(0), UnrecoverableException);
    EXPECT_EQ(column_vector.data_type_size_, 16u);
```

[↑ Back to docs](column_vector_mixed_ut_nimpl_cpp_docs.md)

### `VectorBufferType`

```
    EXPECT_EQ(column_vector.data_type(), data_type);
    EXPECT_EQ(column_vector.buffer_->buffer_type_, VectorBufferType::kStandard);

```

[↑ Back to docs](column_vector_mixed_ut_nimpl_cpp_docs.md)

### `Version`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](column_vector_mixed_ut_nimpl_cpp_docs.md)

### `value`

```
import :column_vector;
import :value;
import :default_values;
```

[↑ Back to docs](column_vector_mixed_ut_nimpl_cpp_docs.md)

### `value1_ptr`

```
        {
            auto *value1_ptr = tuple_ref.GetFromTuple("key1");
            EXPECT_EQ(value1_ptr->type, MixedValueType::kInteger);
```

[↑ Back to docs](column_vector_mixed_ut_nimpl_cpp_docs.md)

### `value2_ptr`

```
            {
                auto *array_value2_ptr = value1_ptr->GetByIndex(1);
                EXPECT_EQ(array_value2_ptr->type, MixedValueType::kF...
```

[↑ Back to docs](column_vector_mixed_ut_nimpl_cpp_docs.md)

### `value3_ptr`

```
            {
                auto *array_value3_ptr = value1_ptr->GetByIndex(2);
                EXPECT_EQ(array_value3_ptr->type, MixedValueType::kS...
```

[↑ Back to docs](column_vector_mixed_ut_nimpl_cpp_docs.md)

### `value4_ptr`

```
            {
                auto *array_value4_ptr = value1_ptr->GetByIndex(3);
                EXPECT_EQ(array_value4_ptr->type, MixedValueType::kL...
```

[↑ Back to docs](column_vector_mixed_ut_nimpl_cpp_docs.md)

### `value5_ptr`

```
            {
                auto *array_value5_ptr = value1_ptr->GetByIndex(4);
                EXPECT_EQ(array_value5_ptr->type, MixedValueType::kN...
```

[↑ Back to docs](column_vector_mixed_ut_nimpl_cpp_docs.md)

### `value6_ptr`

```
            {
                auto *value6_ptr = mixed_array1.GetByIndex(5);
                {
```

[↑ Back to docs](column_vector_mixed_ut_nimpl_cpp_docs.md)

### `value7_ptr`

```
            {
                auto *value7_ptr = array_ref.GetByIndex(6);
                {
```

[↑ Back to docs](column_vector_mixed_ut_nimpl_cpp_docs.md)

### `value_`

```
        EXPECT_EQ(vx.type().type(), LogicalType::kMixed);
        EXPECT_EQ(vx.value_.mixed_value.type, MixedValueType::kInteger);
        auto *integ...
```

[↑ Back to docs](column_vector_mixed_ut_nimpl_cpp_docs.md)

### `value_header`

```

        String value_header(long_str_mixed_ptr->header, BaseMixedType::LONG_STR_HEADER);
        EXPECT_STREQ(value_header.c_str(), header.c_str());
```

[↑ Back to docs](column_vector_mixed_ut_nimpl_cpp_docs.md)

### `value_long_str`

```

        String value_long_str(long_str_mixed_ptr->ptr, long_str_mixed_ptr->length);
        EXPECT_STREQ(value_long_str.c_str(), str.c_str());
```

[↑ Back to docs](column_vector_mixed_ut_nimpl_cpp_docs.md)

### `vector_buffer`

```
import :selection;
import :vector_buffer;

```

[↑ Back to docs](column_vector_mixed_ut_nimpl_cpp_docs.md)

### `vector_type`

```
    EXPECT_NE(column_vector.data(), nullptr);
    EXPECT_EQ(column_vector.vector_type(), ColumnVectorType::kFlat);
    EXPECT_EQ(column_vector.data_ty...
```

[↑ Back to docs](column_vector_mixed_ut_nimpl_cpp_docs.md)


## W

### `WARRANTIES`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](column_vector_mixed_ut_nimpl_cpp_docs.md)

### `WITHOUT`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](column_vector_mixed_ut_nimpl_cpp_docs.md)

### `with`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](column_vector_mixed_ut_nimpl_cpp_docs.md)

### `writing`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](column_vector_mixed_ut_nimpl_cpp_docs.md)

### `www`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](column_vector_mixed_ut_nimpl_cpp_docs.md)


## Y

### `You`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](column_vector_mixed_ut_nimpl_cpp_docs.md)

### `you`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](column_vector_mixed_ut_nimpl_cpp_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
