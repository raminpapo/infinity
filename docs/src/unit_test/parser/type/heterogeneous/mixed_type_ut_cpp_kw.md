# Keywords Index: mixed_type_ut.cpp

**Source:** `src/unit_test/parser/type/heterogeneous/mixed_type_ut.cpp`
**Total Keywords:** 323

---


## A

### `ABC`

```
    // Key2: short string
    mixed_tuple3.InsertStringIntoTuple("key1key1key1key1key1key2", "ABC");
    {
```

[↑ Back to docs](mixed_type_ut_cpp_docs.md)

### `ABCABCABCABCABCABCABCABCABC`

```
    // Key3: long string
    mixed_tuple3.InsertStringIntoTuple("key1key1key1key1key1key3", "ABCABCABCABCABCABCABCABCABC");
    {
```

[↑ Back to docs](mixed_type_ut_cpp_docs.md)

### `ABCDEFGHIJKLMN`

```
        // Key53: short string
        mixed_tuple5.InsertStringIntoTuple("key53", "ABCDEFGHIJKLMN");
        {
```

[↑ Back to docs](mixed_type_ut_cpp_docs.md)

### `ABCDEFGHIJKLMNO`

```
        // Key54: long string
        mixed_tuple5.InsertStringIntoTuple("key54", "ABCDEFGHIJKLMNO");
        {
```

[↑ Back to docs](mixed_type_ut_cpp_docs.md)

### `ANY`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](mixed_type_ut_cpp_docs.md)

### `Aello`

```

    std::string another = "Aello the world";
    EXPECT_FALSE(long_string_mixed_ptr->Equal(another));
```

[↑ Back to docs](mixed_type_ut_cpp_docs.md)

### `All`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](mixed_type_ut_cpp_docs.md)

### `Apache`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](mixed_type_ut_cpp_docs.md)

### `Array`

```
    // Exception
    EXPECT_THROW_WITHOUT_STACKTRACE(mixed_tuple1.InsertIntegerIntoArray(100, 10), ParserException);

```

[↑ Back to docs](mixed_type_ut_cpp_docs.md)

### `ArrayMixedType`

```
        {
            auto *array_ptr1 = (ArrayMixedType *)(&mixed_array7);
            EXPECT_EQ(array_ptr1->count, 5);
```

[↑ Back to docs](mixed_type_ut_cpp_docs.md)

### `after`

```
            //
            // Check the value of mixed_tuple_key6 after copy
            //
```

[↑ Back to docs](mixed_type_ut_cpp_docs.md)

### `agreed`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](mixed_type_ut_cpp_docs.md)

### `all`

```
        // Short str
        mixed_array7.InsertStringIntoArray("FunnyHalloween", 2);
        {
```

[↑ Back to docs](mixed_type_ut_cpp_docs.md)

### `and`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](mixed_type_ut_cpp_docs.md)

### `another`

```
        EXPECT_EQ(short_string_mixed_ptr->length, 5);
        std::string another = "Hell";
        EXPECT_TRUE(short_string_mixed_ptr->Equal(result))...
```

[↑ Back to docs](mixed_type_ut_cpp_docs.md)

### `apache`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](mixed_type_ut_cpp_docs.md)

### `applicable`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](mixed_type_ut_cpp_docs.md)

### `array`

```

    // Key7: array with 5 trivial type inside
    {
```

[↑ Back to docs](mixed_type_ut_cpp_docs.md)

### `array_ptr1`

```
        {
            auto *array_ptr1 = (ArrayMixedType *)(&mixed_array7);
            EXPECT_EQ(array_ptr1->count, 5);
```

[↑ Back to docs](mixed_type_ut_cpp_docs.md)

### `assignment`

```

    // Copy assignment
    MixedType mixed_integer4;
```

[↑ Back to docs](mixed_type_ut_cpp_docs.md)

### `auto`

```

    auto *integer_mixed_ptr = (IntegerMixedType *)(&mixed_integer1);
    EXPECT_EQ(integer_mixed_ptr->value, 10);
```

[↑ Back to docs](mixed_type_ut_cpp_docs.md)


## B

### `BASIS`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](mixed_type_ut_cpp_docs.md)

### `BaseMixedType`

```
    EXPECT_EQ(long_string_mixed_ptr->length, 15);
    std::string header = std::string(long_string_mixed_ptr->ptr, BaseMixedType::LONG_STR_HEADER);
  ...
```

[↑ Back to docs](mixed_type_ut_cpp_docs.md)

### `BaseTest`

```
using namespace infinity;
class MixedTypeTest : public BaseTest {};

```

[↑ Back to docs](mixed_type_ut_cpp_docs.md)

### `base_test`

```

import :ut.base_test;
import :infinity_exception;
```

[↑ Back to docs](mixed_type_ut_cpp_docs.md)


## C

### `CONDITIONS`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](mixed_type_ut_cpp_docs.md)

### `Check`

```
            //
            // Check the value of mixed_tuple_key6 after copy
            //
```

[↑ Back to docs](mixed_type_ut_cpp_docs.md)

### `Copy`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](mixed_type_ut_cpp_docs.md)

### `CopyIntoArray`

```

        mixed_array1.CopyIntoArray(mixed_tuple5, 5);
        {
```

[↑ Back to docs](mixed_type_ut_cpp_docs.md)

### `CopyIntoTuple`

```

        mixed_tuple1.CopyIntoTuple("key6", mixed_tuple_key6);

```

[↑ Back to docs](mixed_type_ut_cpp_docs.md)

### `Copyright`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](mixed_type_ut_cpp_docs.md)

### `c_str`

```
        std::string result = std::string(short_string_mixed_ptr->ptr, short_string_mixed_ptr->length);
        EXPECT_STREQ(result.c_str(), "Hello");
...
```

[↑ Back to docs](mixed_type_ut_cpp_docs.md)

### `capacity`

```

    // Validate to throw type exception, when create 0 capacity tuple.
    EXPECT_THROW_WITHOUT_STACKTRACE(MixedType::MakeTuple(0), ParserException);
```

[↑ Back to docs](mixed_type_ut_cpp_docs.md)

### `class`

```
using namespace infinity;
class MixedTypeTest : public BaseTest {};

```

[↑ Back to docs](mixed_type_ut_cpp_docs.md)

### `clear`

```
        EXPECT_EQ(short_string_mixed_ptr->length, 14);
        result.clear();

```

[↑ Back to docs](mixed_type_ut_cpp_docs.md)

### `compliance`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](mixed_type_ut_cpp_docs.md)

### `constructor`

```

    // Copy constructor
    MixedType mixed_integer2 = mixed_integer1;
```

[↑ Back to docs](mixed_type_ut_cpp_docs.md)

### `copy`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](mixed_type_ut_cpp_docs.md)

### `count`

```
        auto *tuple_ptr1 = (TupleMixedType *)(&mixed_tuple1);
        EXPECT_EQ(tuple_ptr1->count, 7);
    }
```

[↑ Back to docs](mixed_type_ut_cpp_docs.md)

### `create`

```

    // Validate to throw type exception, when create 0 capacity tuple.
    EXPECT_THROW_WITHOUT_STACKTRACE(MixedType::MakeTuple(0), ParserException);
```

[↑ Back to docs](mixed_type_ut_cpp_docs.md)


## D

### `distributed`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](mixed_type_ut_cpp_docs.md)


## E

### `EXPECT_EQ`

```
    MixedType mixed_integer1 = MixedType::MakeInteger(10);
    EXPECT_EQ(mixed_integer1.type, MixedValueType::kInteger);

```

[↑ Back to docs](mixed_type_ut_cpp_docs.md)

### `EXPECT_FALSE`

```
        EXPECT_TRUE(short_string_mixed_ptr->Equal(result));
        EXPECT_FALSE(short_string_mixed_ptr->Equal(another));

```

[↑ Back to docs](mixed_type_ut_cpp_docs.md)

### `EXPECT_FLOAT_EQ`

```
    auto *float_mixed_ptr = (FloatMixedType *)(&mixed_float1);
    EXPECT_FLOAT_EQ(float_mixed_ptr->value, 1.005);

```

[↑ Back to docs](mixed_type_ut_cpp_docs.md)

### `EXPECT_STREQ`

```
        std::string result = std::string(short_string_mixed_ptr->ptr, short_string_mixed_ptr->length);
        EXPECT_STREQ(result.c_str(), "Hello");
...
```

[↑ Back to docs](mixed_type_ut_cpp_docs.md)

### `EXPECT_THROW_WITHOUT_STACKTRACE`

```
    // Exception
    EXPECT_THROW_WITHOUT_STACKTRACE(mixed_tuple1.InsertIntegerIntoArray(100, 10), ParserException);

```

[↑ Back to docs](mixed_type_ut_cpp_docs.md)

### `EXPECT_TRUE`

```
        std::string another = "Hell";
        EXPECT_TRUE(short_string_mixed_ptr->Equal(result));
        EXPECT_FALSE(short_string_mixed_ptr->Equal(a...
```

[↑ Back to docs](mixed_type_ut_cpp_docs.md)

### `Equal`

```
        std::string another = "Hell";
        EXPECT_TRUE(short_string_mixed_ptr->Equal(result));
        EXPECT_FALSE(short_string_mixed_ptr->Equal(a...
```

[↑ Back to docs](mixed_type_ut_cpp_docs.md)

### `Exception`

```

    // Exception
    EXPECT_THROW_WITHOUT_STACKTRACE(mixed_tuple1.InsertIntegerIntoArray(100, 10), ParserException);
```

[↑ Back to docs](mixed_type_ut_cpp_docs.md)

### `either`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](mixed_type_ut_cpp_docs.md)

### `element`

```

    // Validate to throw the type exception, when insert element into a full tuple.
    EXPECT_THROW_WITHOUT_STACKTRACE(mixed_tuple3.InsertStringInto...
```

[↑ Back to docs](mixed_type_ut_cpp_docs.md)

### `empty`

```

        // Nested_array should be reset to empty
        EXPECT_EQ(mixed_tuple5.type, MixedValueType::kInvalid);
```

[↑ Back to docs](mixed_type_ut_cpp_docs.md)

### `except`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](mixed_type_ut_cpp_docs.md)

### `exception`

```
import :ut.base_test;
import :infinity_exception;
import third_party;
```

[↑ Back to docs](mixed_type_ut_cpp_docs.md)

### `express`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](mixed_type_ut_cpp_docs.md)


## F

### `Float`

```

    MixedType mixed_float1 = MixedType::MakeFloat(1.005);
    EXPECT_EQ(mixed_float1.type, MixedValueType::kFloat);
```

[↑ Back to docs](mixed_type_ut_cpp_docs.md)

### `FloatMixedType`

```

    auto *float_mixed_ptr = (FloatMixedType *)(&mixed_float1);
    EXPECT_FLOAT_EQ(float_mixed_ptr->value, 1.005);
```

[↑ Back to docs](mixed_type_ut_cpp_docs.md)

### `FunnyHalloween`

```
        // Short str
        mixed_array7.InsertStringIntoArray("FunnyHalloween", 2);
        {
```

[↑ Back to docs](mixed_type_ut_cpp_docs.md)

### `file`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](mixed_type_ut_cpp_docs.md)

### `float`

```

TEST_F(MixedTypeTest, mixed_float) {
    using namespace infinity;
```

[↑ Back to docs](mixed_type_ut_cpp_docs.md)

### `float_mixed_ptr`

```

    auto *float_mixed_ptr = (FloatMixedType *)(&mixed_float1);
    EXPECT_FLOAT_EQ(float_mixed_ptr->value, 1.005);
```

[↑ Back to docs](mixed_type_ut_cpp_docs.md)

### `float_mixed_ptr2`

```
    EXPECT_EQ(mixed_float2.type, MixedValueType::kFloat);
    auto *float_mixed_ptr2 = (FloatMixedType *)(&mixed_float2);

```

[↑ Back to docs](mixed_type_ut_cpp_docs.md)

### `float_mixed_ptr3`

```
    EXPECT_EQ(mixed_float2.type, MixedValueType::kInvalid);
    auto *float_mixed_ptr3 = (FloatMixedType *)(&mixed_float3);
    EXPECT_FLOAT_EQ(float_...
```

[↑ Back to docs](mixed_type_ut_cpp_docs.md)

### `float_mixed_ptr4`

```
    EXPECT_EQ(mixed_float4.type, MixedValueType::kFloat);
    auto *float_mixed_ptr4 = (FloatMixedType *)(&mixed_float4);
    EXPECT_FLOAT_EQ(float_mi...
```

[↑ Back to docs](mixed_type_ut_cpp_docs.md)

### `float_mixed_ptr5`

```
    EXPECT_EQ(mixed_float5.type, MixedValueType::kFloat);
    auto *float_mixed_ptr5 = (FloatMixedType *)(&mixed_float5);
    EXPECT_FLOAT_EQ(float_mi...
```

[↑ Back to docs](mixed_type_ut_cpp_docs.md)

### `float_value62_ptr`

```
            EXPECT_EQ(value62_ptr->type, MixedValueType::kFloat);
            auto *float_value62_ptr = (FloatMixedType *)(value62_ptr);
            E...
```

[↑ Back to docs](mixed_type_ut_cpp_docs.md)

### `float_value_ptr`

```
        EXPECT_EQ(value2_ptr->type, MixedValueType::kFloat);
        auto *float_value_ptr = (FloatMixedType *)(value2_ptr);
        EXPECT_FLOAT_EQ(f...
```

[↑ Back to docs](mixed_type_ut_cpp_docs.md)

### `for`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](mixed_type_ut_cpp_docs.md)

### `full`

```

    // Validate to throw the type exception, when insert element into a full tuple.
    EXPECT_THROW_WITHOUT_STACKTRACE(mixed_tuple3.InsertStringInto...
```

[↑ Back to docs](mixed_type_ut_cpp_docs.md)


## G

### `GetByIndex`

```
        {
            auto *value1_ptr = mixed_array7.GetByIndex(0);
            EXPECT_EQ(value1_ptr->type, MixedValueType::kInteger);
```

[↑ Back to docs](mixed_type_ut_cpp_docs.md)

### `GetFromTuple`

```
    {
        auto *value1_ptr = mixed_tuple1.GetFromTuple("key1");
        EXPECT_EQ(value1_ptr->type, MixedValueType::kInteger);
```

[↑ Back to docs](mixed_type_ut_cpp_docs.md)

### `global_resource_usage`

```

import global_resource_usage;
import internal_types;
```

[↑ Back to docs](mixed_type_ut_cpp_docs.md)

### `governing`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](mixed_type_ut_cpp_docs.md)

### `gtest_expand`

```

#include "unit_test/gtest_expand.h"

```

[↑ Back to docs](mixed_type_ut_cpp_docs.md)


## H

### `HappyHalloween`

```
    // 3. Short str
    mixed_array1.InsertStringIntoArray("HappyHalloween", 2);
    {
```

[↑ Back to docs](mixed_type_ut_cpp_docs.md)

### `Hell`

```
    {
        MixedType mixed_short_string = MixedType::MakeString("Hello");
        EXPECT_EQ(mixed_short_string.type, MixedValueType::kShortStr);
```

[↑ Back to docs](mixed_type_ut_cpp_docs.md)

### `Hello`

```
    {
        MixedType mixed_short_string = MixedType::MakeString("Hello");
        EXPECT_EQ(mixed_short_string.type, MixedValueType::kShortStr);
```

[↑ Back to docs](mixed_type_ut_cpp_docs.md)

### `Hellow`

```
    EXPECT_FALSE(long_string_mixed_ptr->Equal(another));
    another = "Hellow";
    EXPECT_FALSE(long_string_mixed_ptr->Equal(another));
```

[↑ Back to docs](mixed_type_ut_cpp_docs.md)

### `header`

```
    EXPECT_EQ(long_string_mixed_ptr->length, 15);
    std::string header = std::string(long_string_mixed_ptr->ptr, BaseMixedType::LONG_STR_HEADER);
  ...
```

[↑ Back to docs](mixed_type_ut_cpp_docs.md)

### `header1`

```
    EXPECT_EQ(long_string_mixed_ptr1->length, 15);
    std::string header1 = std::string(long_string_mixed_ptr1->ptr, BaseMixedType::LONG_STR_HEADER);...
```

[↑ Back to docs](mixed_type_ut_cpp_docs.md)

### `header2`

```
    EXPECT_EQ(long_string_mixed_ptr2->length, 15);
    std::string header2 = std::string(long_string_mixed_ptr2->ptr, BaseMixedType::LONG_STR_HEADER);...
```

[↑ Back to docs](mixed_type_ut_cpp_docs.md)

### `header3`

```
    EXPECT_EQ(long_string_mixed_ptr3->length, 15);
    std::string header3 = std::string(long_string_mixed_ptr3->ptr, BaseMixedType::LONG_STR_HEADER);...
```

[↑ Back to docs](mixed_type_ut_cpp_docs.md)

### `header4`

```
    EXPECT_EQ(long_string_mixed_ptr4->length, 15);
    std::string header4 = std::string(long_string_mixed_ptr4->ptr, BaseMixedType::LONG_STR_HEADER);...
```

[↑ Back to docs](mixed_type_ut_cpp_docs.md)

### `https`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](mixed_type_ut_cpp_docs.md)


## I

### `Inc`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](mixed_type_ut_cpp_docs.md)

### `InfiniFlow`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](mixed_type_ut_cpp_docs.md)

### `InsertFloatIntoArray`

```
        // Float
        mixed_array7.InsertFloatIntoArray(5.5, 1);
        {
```

[↑ Back to docs](mixed_type_ut_cpp_docs.md)

### `InsertFloatIntoTuple`

```
    // Key2: float
    mixed_tuple1.InsertFloatIntoTuple("key2", 1.1);
    {
```

[↑ Back to docs](mixed_type_ut_cpp_docs.md)

### `InsertIntegerIntoArray`

```
    // Exception
    EXPECT_THROW_WITHOUT_STACKTRACE(mixed_tuple1.InsertIntegerIntoArray(100, 10), ParserException);

```

[↑ Back to docs](mixed_type_ut_cpp_docs.md)

### `InsertIntegerIntoTuple`

```
    // Key1: integer
    mixed_tuple1.InsertIntegerIntoTuple("key1", 100);
    {
```

[↑ Back to docs](mixed_type_ut_cpp_docs.md)

### `InsertNullIntoArray`

```
        // Null
        mixed_array7.InsertNullIntoArray(4);
        {
```

[↑ Back to docs](mixed_type_ut_cpp_docs.md)

### `InsertNullIntoTuple`

```
    // Key5: null
    mixed_tuple1.InsertNullIntoTuple("key5");
    {
```

[↑ Back to docs](mixed_type_ut_cpp_docs.md)

### `InsertStringIntoArray`

```
        // Short str
        mixed_array7.InsertStringIntoArray("FunnyHalloween", 2);
        {
```

[↑ Back to docs](mixed_type_ut_cpp_docs.md)

### `InsertStringIntoTuple`

```
    // Key3: short string
    mixed_tuple1.InsertStringIntoTuple("key3", "Hello World !!");
    {
```

[↑ Back to docs](mixed_type_ut_cpp_docs.md)

### `Integer`

```

    MixedType mixed_integer1 = MixedType::MakeInteger(10);
    EXPECT_EQ(mixed_integer1.type, MixedValueType::kInteger);
```

[↑ Back to docs](mixed_type_ut_cpp_docs.md)

### `IntegerMixedType`

```

    auto *integer_mixed_ptr = (IntegerMixedType *)(&mixed_integer1);
    EXPECT_EQ(integer_mixed_ptr->value, 10);
```

[↑ Back to docs](mixed_type_ut_cpp_docs.md)

### `implied`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](mixed_type_ut_cpp_docs.md)

### `import`

```

import :ut.base_test;
import :infinity_exception;
```

[↑ Back to docs](mixed_type_ut_cpp_docs.md)

### `include`

```

#include "unit_test/gtest_expand.h"

```

[↑ Back to docs](mixed_type_ut_cpp_docs.md)

### `index`

```

    // Set value into invalid index
    EXPECT_THROW_WITHOUT_STACKTRACE(mixed_array1.InsertFloatIntoArray(1.5, 2), ParserException);
```

[↑ Back to docs](mixed_type_ut_cpp_docs.md)

### `infinity`

```

module infinity_core:ut.mixed_type;

```

[↑ Back to docs](mixed_type_ut_cpp_docs.md)

### `infinity_context`

```
import :logger;
import :infinity_context;

```

[↑ Back to docs](mixed_type_ut_cpp_docs.md)

### `infinity_core`

```

module infinity_core:ut.mixed_type;

```

[↑ Back to docs](mixed_type_ut_cpp_docs.md)

### `infinity_exception`

```
import :ut.base_test;
import :infinity_exception;
import third_party;
```

[↑ Back to docs](mixed_type_ut_cpp_docs.md)

### `insert`

```

    // Validate to throw the type exception, when insert element into a full tuple.
    EXPECT_THROW_WITHOUT_STACKTRACE(mixed_tuple3.InsertStringInto...
```

[↑ Back to docs](mixed_type_ut_cpp_docs.md)

### `inside`

```

    // Key6: tuple with 5 trivial type inside
    {
```

[↑ Back to docs](mixed_type_ut_cpp_docs.md)

### `integer`

```

TEST_F(MixedTypeTest, mixed_integer) {
    using namespace infinity;
```

[↑ Back to docs](mixed_type_ut_cpp_docs.md)

### `integer_mixed_ptr`

```

    auto *integer_mixed_ptr = (IntegerMixedType *)(&mixed_integer1);
    EXPECT_EQ(integer_mixed_ptr->value, 10);
```

[↑ Back to docs](mixed_type_ut_cpp_docs.md)

### `integer_mixed_ptr2`

```
    EXPECT_EQ(mixed_integer2.type, MixedValueType::kInteger);
    auto *integer_mixed_ptr2 = (IntegerMixedType *)(&mixed_integer2);

```

[↑ Back to docs](mixed_type_ut_cpp_docs.md)

### `integer_mixed_ptr3`

```
    EXPECT_EQ(mixed_integer2.type, MixedValueType::kInvalid);
    auto *integer_mixed_ptr3 = (IntegerMixedType *)(&mixed_integer3);
    EXPECT_EQ(inte...
```

[↑ Back to docs](mixed_type_ut_cpp_docs.md)

### `integer_mixed_ptr4`

```
    EXPECT_EQ(mixed_integer4.type, MixedValueType::kInteger);
    auto *integer_mixed_ptr4 = (IntegerMixedType *)(&mixed_integer4);
    EXPECT_EQ(inte...
```

[↑ Back to docs](mixed_type_ut_cpp_docs.md)

### `integer_mixed_ptr5`

```
    EXPECT_EQ(mixed_integer5.type, MixedValueType::kInteger);
    auto *integer_mixed_ptr5 = (IntegerMixedType *)(&mixed_integer5);
    EXPECT_EQ(inte...
```

[↑ Back to docs](mixed_type_ut_cpp_docs.md)

### `integer_value61_ptr`

```
            EXPECT_EQ(value61_ptr->type, MixedValueType::kInteger);
            auto *integer_value61_ptr = (IntegerMixedType *)(value61_ptr);
       ...
```

[↑ Back to docs](mixed_type_ut_cpp_docs.md)

### `integer_value_ptr`

```
        EXPECT_EQ(value1_ptr->type, MixedValueType::kInteger);
        auto *integer_value_ptr = (IntegerMixedType *)(value1_ptr);
        EXPECT_EQ(i...
```

[↑ Back to docs](mixed_type_ut_cpp_docs.md)

### `internal_types`

```
import global_resource_usage;
import internal_types;
import parser_assert;
```

[↑ Back to docs](mixed_type_ut_cpp_docs.md)

### `into`

```

    // Validate to throw the type exception, when insert element into a full tuple.
    EXPECT_THROW_WITHOUT_STACKTRACE(mixed_tuple3.InsertStringInto...
```

[↑ Back to docs](mixed_type_ut_cpp_docs.md)

### `invalid`

```

    // Set value into invalid index
    EXPECT_THROW_WITHOUT_STACKTRACE(mixed_array1.InsertFloatIntoArray(1.5, 2), ParserException);
```

[↑ Back to docs](mixed_type_ut_cpp_docs.md)


## K

### `KIND`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](mixed_type_ut_cpp_docs.md)

### `Key1`

```

    // Key1: integer
    mixed_tuple1.InsertIntegerIntoTuple("key1", 100);
```

[↑ Back to docs](mixed_type_ut_cpp_docs.md)

### `Key2`

```

    // Key2: float
    mixed_tuple1.InsertFloatIntoTuple("key2", 1.1);
```

[↑ Back to docs](mixed_type_ut_cpp_docs.md)

### `Key3`

```

    // Key3: short string
    mixed_tuple1.InsertStringIntoTuple("key3", "Hello World !!");
```

[↑ Back to docs](mixed_type_ut_cpp_docs.md)

### `Key4`

```

    // Key4: long string
    mixed_tuple1.InsertStringIntoTuple("key4", "Hello World Hello World");
```

[↑ Back to docs](mixed_type_ut_cpp_docs.md)

### `Key5`

```

    // Key5: null
    mixed_tuple1.InsertNullIntoTuple("key5");
```

[↑ Back to docs](mixed_type_ut_cpp_docs.md)

### `Key51`

```
        }
        // Key51: integer
        mixed_tuple5.InsertIntegerIntoTuple("key51", 1000);
```

[↑ Back to docs](mixed_type_ut_cpp_docs.md)

### `Key52`

```

        // Key52: float
        mixed_tuple5.InsertFloatIntoTuple("key52", 1.001);
```

[↑ Back to docs](mixed_type_ut_cpp_docs.md)

### `Key53`

```

        // Key53: short string
        mixed_tuple5.InsertStringIntoTuple("key53", "ABCDEFGHIJKLMN");
```

[↑ Back to docs](mixed_type_ut_cpp_docs.md)

### `Key54`

```

        // Key54: long string
        mixed_tuple5.InsertStringIntoTuple("key54", "ABCDEFGHIJKLMNO");
```

[↑ Back to docs](mixed_type_ut_cpp_docs.md)

### `Key55`

```

        // Key55: null
        mixed_tuple5.InsertNullIntoTuple("key55");
```

[↑ Back to docs](mixed_type_ut_cpp_docs.md)

### `Key6`

```

    // Key6: tuple with 5 trivial type inside
    {
```

[↑ Back to docs](mixed_type_ut_cpp_docs.md)

### `Key61`

```

        // Key61: integer
        mixed_tuple_key6.InsertIntegerIntoTuple("key61", 200);
```

[↑ Back to docs](mixed_type_ut_cpp_docs.md)

### `Key62`

```

        // Key62: float
        mixed_tuple_key6.InsertFloatIntoTuple("key62", 6.1);
```

[↑ Back to docs](mixed_type_ut_cpp_docs.md)

### `Key63`

```

        // Key63: short string
        mixed_tuple_key6.InsertStringIntoTuple("key63", "Hello World !!");
```

[↑ Back to docs](mixed_type_ut_cpp_docs.md)

### `Key64`

```

        // Key64: long string
        mixed_tuple_key6.InsertStringIntoTuple("key64", "Hello World Hello World");
```

[↑ Back to docs](mixed_type_ut_cpp_docs.md)

### `Key65`

```

        // Key65: null
        mixed_tuple_key6.InsertNullIntoTuple("key65");
```

[↑ Back to docs](mixed_type_ut_cpp_docs.md)

### `Key7`

```

    // Key7: array with 5 trivial type inside
    {
```

[↑ Back to docs](mixed_type_ut_cpp_docs.md)

### `key1`

```
    // Key1: integer
    mixed_tuple1.InsertIntegerIntoTuple("key1", 100);
    {
```

[↑ Back to docs](mixed_type_ut_cpp_docs.md)

### `key1key1`

```
    // Key1: integer
    mixed_tuple3.InsertIntegerIntoTuple("key1key1", 300);
    {
```

[↑ Back to docs](mixed_type_ut_cpp_docs.md)

### `key1key1key1key1key1key2`

```
    // Key2: short string
    mixed_tuple3.InsertStringIntoTuple("key1key1key1key1key1key2", "ABC");
    {
```

[↑ Back to docs](mixed_type_ut_cpp_docs.md)

### `key1key1key1key1key1key3`

```
    // Key3: long string
    mixed_tuple3.InsertStringIntoTuple("key1key1key1key1key1key3", "ABCABCABCABCABCABCABCABCABC");
    {
```

[↑ Back to docs](mixed_type_ut_cpp_docs.md)

### `key2`

```
    // Key2: float
    mixed_tuple1.InsertFloatIntoTuple("key2", 1.1);
    {
```

[↑ Back to docs](mixed_type_ut_cpp_docs.md)

### `key3`

```
    // Key3: short string
    mixed_tuple1.InsertStringIntoTuple("key3", "Hello World !!");
    {
```

[↑ Back to docs](mixed_type_ut_cpp_docs.md)

### `key4`

```
    // Key4: long string
    mixed_tuple1.InsertStringIntoTuple("key4", "Hello World Hello World");
    {
```

[↑ Back to docs](mixed_type_ut_cpp_docs.md)

### `key5`

```
    // Key5: null
    mixed_tuple1.InsertNullIntoTuple("key5");
    {
```

[↑ Back to docs](mixed_type_ut_cpp_docs.md)

### `key51`

```
        // Key51: integer
        mixed_tuple5.InsertIntegerIntoTuple("key51", 1000);
        {
```

[↑ Back to docs](mixed_type_ut_cpp_docs.md)

### `key52`

```
        // Key52: float
        mixed_tuple5.InsertFloatIntoTuple("key52", 1.001);
        {
```

[↑ Back to docs](mixed_type_ut_cpp_docs.md)

### `key53`

```
        // Key53: short string
        mixed_tuple5.InsertStringIntoTuple("key53", "ABCDEFGHIJKLMN");
        {
```

[↑ Back to docs](mixed_type_ut_cpp_docs.md)

### `key54`

```
        // Key54: long string
        mixed_tuple5.InsertStringIntoTuple("key54", "ABCDEFGHIJKLMNO");
        {
```

[↑ Back to docs](mixed_type_ut_cpp_docs.md)

### `key55`

```
        // Key55: null
        mixed_tuple5.InsertNullIntoTuple("key55");
        {
```

[↑ Back to docs](mixed_type_ut_cpp_docs.md)

### `key6`

```
    {
        MixedType mixed_tuple_key6 = MixedType::MakeTuple(5);
        {
```

[↑ Back to docs](mixed_type_ut_cpp_docs.md)

### `key61`

```
        // Key61: integer
        mixed_tuple_key6.InsertIntegerIntoTuple("key61", 200);
        {
```

[↑ Back to docs](mixed_type_ut_cpp_docs.md)

### `key62`

```
        // Key62: float
        mixed_tuple_key6.InsertFloatIntoTuple("key62", 6.1);
        {
```

[↑ Back to docs](mixed_type_ut_cpp_docs.md)

### `key63`

```
        // Key63: short string
        mixed_tuple_key6.InsertStringIntoTuple("key63", "Hello World !!");
        {
```

[↑ Back to docs](mixed_type_ut_cpp_docs.md)

### `key64`

```
        // Key64: long string
        mixed_tuple_key6.InsertStringIntoTuple("key64", "Hello World Hello World");
        {
```

[↑ Back to docs](mixed_type_ut_cpp_docs.md)

### `key65`

```
        // Key65: null
        mixed_tuple_key6.InsertNullIntoTuple("key65");
        {
```

[↑ Back to docs](mixed_type_ut_cpp_docs.md)

### `key7`

```

        mixed_tuple1.CopyIntoTuple("key7", mixed_array7);

```

[↑ Back to docs](mixed_type_ut_cpp_docs.md)


## L

### `LICENSE`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](mixed_type_ut_cpp_docs.md)

### `LMNOPQRSTUVWXYZ`

```
        // Long str
        nested_array.InsertStringIntoArray("LMNOPQRSTUVWXYZ", 3);
        {
```

[↑ Back to docs](mixed_type_ut_cpp_docs.md)

### `LONG_STR_HEADER`

```
    EXPECT_EQ(long_string_mixed_ptr->length, 15);
    std::string header = std::string(long_string_mixed_ptr->ptr, BaseMixedType::LONG_STR_HEADER);
  ...
```

[↑ Back to docs](mixed_type_ut_cpp_docs.md)

### `License`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](mixed_type_ut_cpp_docs.md)

### `Licensed`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](mixed_type_ut_cpp_docs.md)

### `Long`

```

    // Long string
    MixedType mixed_long_string = MixedType::MakeString("Hello the world");
```

[↑ Back to docs](mixed_type_ut_cpp_docs.md)

### `LongStrMixedType`

```
    EXPECT_EQ(mixed_long_string.type, MixedValueType::kLongStr);
    auto *long_string_mixed_ptr = (LongStrMixedType *)(&mixed_long_string);

```

[↑ Back to docs](mixed_type_ut_cpp_docs.md)

### `language`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](mixed_type_ut_cpp_docs.md)

### `law`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](mixed_type_ut_cpp_docs.md)

### `length`

```
        auto *short_string_mixed_ptr = (ShortStrMixedType *)(&mixed_short_string);
        std::string result = std::string(short_string_mixed_ptr->pt...
```

[↑ Back to docs](mixed_type_ut_cpp_docs.md)

### `licenses`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](mixed_type_ut_cpp_docs.md)

### `limitations`

```
// See the License for the specific language governing permissions and
// limitations under the License.

```

[↑ Back to docs](mixed_type_ut_cpp_docs.md)

### `logger`

```
import third_party;
import :logger;
import :infinity_context;
```

[↑ Back to docs](mixed_type_ut_cpp_docs.md)

### `long`

```

TEST_F(MixedTypeTest, mixed_long_str) {
    using namespace infinity;
```

[↑ Back to docs](mixed_type_ut_cpp_docs.md)

### `long_str`

```

TEST_F(MixedTypeTest, mixed_long_str) {
    using namespace infinity;
```

[↑ Back to docs](mixed_type_ut_cpp_docs.md)

### `long_str_value64_ptr`

```
            EXPECT_EQ(value64_ptr->type, MixedValueType::kLongStr);
            auto *long_str_value64_ptr = (LongStrMixedType *)(value64_ptr);

```

[↑ Back to docs](mixed_type_ut_cpp_docs.md)

### `long_str_value_ptr`

```
        EXPECT_EQ(value4_ptr->type, MixedValueType::kLongStr);
        auto *long_str_value_ptr = (LongStrMixedType *)(value4_ptr);

```

[↑ Back to docs](mixed_type_ut_cpp_docs.md)

### `long_string_mixed_ptr`

```
    EXPECT_EQ(mixed_long_string.type, MixedValueType::kLongStr);
    auto *long_string_mixed_ptr = (LongStrMixedType *)(&mixed_long_string);

```

[↑ Back to docs](mixed_type_ut_cpp_docs.md)

### `long_string_mixed_ptr1`

```
    EXPECT_EQ(mixed_long_string1.type, MixedValueType::kLongStr);
    auto *long_string_mixed_ptr1 = (LongStrMixedType *)(&mixed_long_string1);
    lo...
```

[↑ Back to docs](mixed_type_ut_cpp_docs.md)

### `long_string_mixed_ptr2`

```
    EXPECT_EQ(mixed_long_string2.type, MixedValueType::kLongStr);
    auto *long_string_mixed_ptr2 = (LongStrMixedType *)(&mixed_long_string2);
    lo...
```

[↑ Back to docs](mixed_type_ut_cpp_docs.md)

### `long_string_mixed_ptr3`

```
    EXPECT_EQ(mixed_long_string3.type, MixedValueType::kLongStr);
    auto *long_string_mixed_ptr3 = (LongStrMixedType *)(&mixed_long_string3);
    lo...
```

[↑ Back to docs](mixed_type_ut_cpp_docs.md)

### `long_string_mixed_ptr4`

```
    EXPECT_EQ(mixed_long_string4.type, MixedValueType::kLongStr);
    auto *long_string_mixed_ptr4 = (LongStrMixedType *)(&mixed_long_string4);
    lo...
```

[↑ Back to docs](mixed_type_ut_cpp_docs.md)


## M

### `MNOPQRSTUVWXYZ`

```
        // Short str
        nested_array.InsertStringIntoArray("MNOPQRSTUVWXYZ", 2);
        {
```

[↑ Back to docs](mixed_type_ut_cpp_docs.md)

### `MakeArray`

```
    {
        MixedType mixed_array7 = MixedType::MakeArray(5);
        EXPECT_EQ(mixed_array7.type, MixedValueType::kArray);
```

[↑ Back to docs](mixed_type_ut_cpp_docs.md)

### `MakeFloat`

```

    MixedType mixed_float1 = MixedType::MakeFloat(1.005);
    EXPECT_EQ(mixed_float1.type, MixedValueType::kFloat);
```

[↑ Back to docs](mixed_type_ut_cpp_docs.md)

### `MakeInteger`

```

    MixedType mixed_integer1 = MixedType::MakeInteger(10);
    EXPECT_EQ(mixed_integer1.type, MixedValueType::kInteger);
```

[↑ Back to docs](mixed_type_ut_cpp_docs.md)

### `MakeMissing`

```

    MixedType mixed_miss1 = MixedType::MakeMissing();
    EXPECT_EQ(mixed_miss1.type, MixedValueType::kMissing);
```

[↑ Back to docs](mixed_type_ut_cpp_docs.md)

### `MakeNull`

```

    MixedType mixed_null1 = MixedType::MakeNull();
    EXPECT_EQ(mixed_null1.type, MixedValueType::kNull);
```

[↑ Back to docs](mixed_type_ut_cpp_docs.md)

### `MakeString`

```
    {
        MixedType mixed_short_string = MixedType::MakeString("Hello");
        EXPECT_EQ(mixed_short_string.type, MixedValueType::kShortStr);
```

[↑ Back to docs](mixed_type_ut_cpp_docs.md)

### `MakeTuple`

```

    MixedType mixed_tuple1 = MixedType::MakeTuple(7);
    EXPECT_EQ(mixed_tuple1.type, MixedValueType::kTuple);
```

[↑ Back to docs](mixed_type_ut_cpp_docs.md)

### `MixedType`

```
using namespace infinity;
class MixedTypeTest : public BaseTest {};

```

[↑ Back to docs](mixed_type_ut_cpp_docs.md)

### `MixedTypeTest`

```
using namespace infinity;
class MixedTypeTest : public BaseTest {};

```

[↑ Back to docs](mixed_type_ut_cpp_docs.md)

### `MixedValueType`

```
    MixedType mixed_integer1 = MixedType::MakeInteger(10);
    EXPECT_EQ(mixed_integer1.type, MixedValueType::kInteger);

```

[↑ Back to docs](mixed_type_ut_cpp_docs.md)

### `MoveIntoArray`

```

        mixed_array1.MoveIntoArray(std::move(mixed_tuple5), 5);

```

[↑ Back to docs](mixed_type_ut_cpp_docs.md)

### `MoveIntoTuple`

```

        mixed_tuple1.MoveIntoTuple("key6", std::move(mixed_tuple_key6));
    }
```

[↑ Back to docs](mixed_type_ut_cpp_docs.md)

### `may`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](mixed_type_ut_cpp_docs.md)

### `mixed`

```

module infinity_core:ut.mixed_type;

```

[↑ Back to docs](mixed_type_ut_cpp_docs.md)

### `mixed_array1`

```

TEST_F(MixedTypeTest, mixed_array1) {
    using namespace infinity;
```

[↑ Back to docs](mixed_type_ut_cpp_docs.md)

### `mixed_array2`

```

TEST_F(MixedTypeTest, mixed_array2) {
    using namespace infinity;
```

[↑ Back to docs](mixed_type_ut_cpp_docs.md)

### `mixed_array3`

```

TEST_F(MixedTypeTest, mixed_array3) {
    using namespace infinity;
```

[↑ Back to docs](mixed_type_ut_cpp_docs.md)

### `mixed_array7`

```
    {
        MixedType mixed_array7 = MixedType::MakeArray(5);
        EXPECT_EQ(mixed_array7.type, MixedValueType::kArray);
```

[↑ Back to docs](mixed_type_ut_cpp_docs.md)

### `mixed_float`

```

TEST_F(MixedTypeTest, mixed_float) {
    using namespace infinity;
```

[↑ Back to docs](mixed_type_ut_cpp_docs.md)

### `mixed_float1`

```

    MixedType mixed_float1 = MixedType::MakeFloat(1.005);
    EXPECT_EQ(mixed_float1.type, MixedValueType::kFloat);
```

[↑ Back to docs](mixed_type_ut_cpp_docs.md)

### `mixed_float2`

```
    // Copy constructor
    MixedType mixed_float2 = mixed_float1;
    EXPECT_EQ(mixed_float2.type, MixedValueType::kFloat);
```

[↑ Back to docs](mixed_type_ut_cpp_docs.md)

### `mixed_float3`

```
    // std::move constructor
    MixedType mixed_float3 = std::move(mixed_float2);
    EXPECT_EQ(mixed_float3.type, MixedValueType::kFloat);
```

[↑ Back to docs](mixed_type_ut_cpp_docs.md)

### `mixed_float4`

```
    // Copy assignment
    MixedType mixed_float4;
    mixed_float4 = mixed_float1;
```

[↑ Back to docs](mixed_type_ut_cpp_docs.md)

### `mixed_float5`

```
    // std::move assignment
    MixedType mixed_float5;
    mixed_float5 = std::move(mixed_float3);
```

[↑ Back to docs](mixed_type_ut_cpp_docs.md)

### `mixed_integer`

```

TEST_F(MixedTypeTest, mixed_integer) {
    using namespace infinity;
```

[↑ Back to docs](mixed_type_ut_cpp_docs.md)

### `mixed_integer1`

```

    MixedType mixed_integer1 = MixedType::MakeInteger(10);
    EXPECT_EQ(mixed_integer1.type, MixedValueType::kInteger);
```

[↑ Back to docs](mixed_type_ut_cpp_docs.md)

### `mixed_integer2`

```
    // Copy constructor
    MixedType mixed_integer2 = mixed_integer1;
    EXPECT_EQ(mixed_integer2.type, MixedValueType::kInteger);
```

[↑ Back to docs](mixed_type_ut_cpp_docs.md)

### `mixed_integer3`

```
    // std::move constructor
    MixedType mixed_integer3 = std::move(mixed_integer2);
    EXPECT_EQ(mixed_integer3.type, MixedValueType::kInteger);
```

[↑ Back to docs](mixed_type_ut_cpp_docs.md)

### `mixed_integer4`

```
    // Copy assignment
    MixedType mixed_integer4;
    mixed_integer4 = mixed_integer1;
```

[↑ Back to docs](mixed_type_ut_cpp_docs.md)

### `mixed_integer5`

```
    // std::move assignment
    MixedType mixed_integer5;
    mixed_integer5 = std::move(mixed_integer3);
```

[↑ Back to docs](mixed_type_ut_cpp_docs.md)

### `mixed_long_str`

```

TEST_F(MixedTypeTest, mixed_long_str) {
    using namespace infinity;
```

[↑ Back to docs](mixed_type_ut_cpp_docs.md)

### `mixed_long_string`

```
    // Long string
    MixedType mixed_long_string = MixedType::MakeString("Hello the world");
    EXPECT_EQ(mixed_long_string.type, MixedValueType::k...
```

[↑ Back to docs](mixed_type_ut_cpp_docs.md)

### `mixed_long_string1`

```
    // Copy constructor
    MixedType mixed_long_string1 = mixed_long_string;
    EXPECT_EQ(mixed_long_string1.type, MixedValueType::kLongStr);
```

[↑ Back to docs](mixed_type_ut_cpp_docs.md)

### `mixed_long_string2`

```
    // std::move constructor
    MixedType mixed_long_string2 = std::move(mixed_long_string1);
    EXPECT_EQ(mixed_long_string2.type, MixedValueType::...
```

[↑ Back to docs](mixed_type_ut_cpp_docs.md)

### `mixed_long_string3`

```
    // Copy assignment
    MixedType mixed_long_string3;
    mixed_long_string3 = mixed_long_string2;
```

[↑ Back to docs](mixed_type_ut_cpp_docs.md)

### `mixed_long_string4`

```
    // std::move assignment
    MixedType mixed_long_string4;
    mixed_long_string4 = std::move(mixed_long_string2);
```

[↑ Back to docs](mixed_type_ut_cpp_docs.md)

### `mixed_miss`

```

TEST_F(MixedTypeTest, mixed_miss) {
    using namespace infinity;
```

[↑ Back to docs](mixed_type_ut_cpp_docs.md)

### `mixed_miss1`

```

    MixedType mixed_miss1 = MixedType::MakeMissing();
    EXPECT_EQ(mixed_miss1.type, MixedValueType::kMissing);
```

[↑ Back to docs](mixed_type_ut_cpp_docs.md)

### `mixed_null`

```

TEST_F(MixedTypeTest, mixed_null) {
    using namespace infinity;
```

[↑ Back to docs](mixed_type_ut_cpp_docs.md)

### `mixed_null1`

```

    MixedType mixed_null1 = MixedType::MakeNull();
    EXPECT_EQ(mixed_null1.type, MixedValueType::kNull);
```

[↑ Back to docs](mixed_type_ut_cpp_docs.md)

### `mixed_short_str`

```

TEST_F(MixedTypeTest, mixed_short_str) {
    using namespace infinity;
```

[↑ Back to docs](mixed_type_ut_cpp_docs.md)

### `mixed_short_string`

```
    {
        MixedType mixed_short_string = MixedType::MakeString("Hello");
        EXPECT_EQ(mixed_short_string.type, MixedValueType::kShortStr);
```

[↑ Back to docs](mixed_type_ut_cpp_docs.md)

### `mixed_short_string2`

```
        // Copy constructor
        MixedType mixed_short_string2 = mixed_short_string;
        EXPECT_EQ(mixed_short_string2.type, MixedValueType::kS...
```

[↑ Back to docs](mixed_type_ut_cpp_docs.md)

### `mixed_short_string3`

```
        // std::move constructor
        MixedType mixed_short_string3 = std::move(mixed_short_string2);
        EXPECT_EQ(mixed_short_string3.type, M...
```

[↑ Back to docs](mixed_type_ut_cpp_docs.md)

### `mixed_short_string4`

```
        // Copy assignment
        MixedType mixed_short_string4;
        mixed_short_string4 = mixed_short_string3;
```

[↑ Back to docs](mixed_type_ut_cpp_docs.md)

### `mixed_short_string5`

```
        // std::move assignment
        MixedType mixed_short_string5;
        mixed_short_string5 = std::move(mixed_short_string3);
```

[↑ Back to docs](mixed_type_ut_cpp_docs.md)

### `mixed_tuple1`

```

TEST_F(MixedTypeTest, mixed_tuple1) {
    using namespace infinity;
```

[↑ Back to docs](mixed_type_ut_cpp_docs.md)

### `mixed_tuple2`

```

TEST_F(MixedTypeTest, mixed_tuple2) {
    using namespace infinity;
```

[↑ Back to docs](mixed_type_ut_cpp_docs.md)

### `mixed_tuple3`

```

TEST_F(MixedTypeTest, mixed_tuple3) {
    using namespace infinity;
```

[↑ Back to docs](mixed_type_ut_cpp_docs.md)

### `mixed_tuple5`

```
    {
        MixedType mixed_tuple5 = MixedType::MakeTuple(5);
        EXPECT_EQ(mixed_tuple5.type, MixedValueType::kTuple);
```

[↑ Back to docs](mixed_type_ut_cpp_docs.md)

### `mixed_tuple_key6`

```
    {
        MixedType mixed_tuple_key6 = MixedType::MakeTuple(5);
        {
```

[↑ Back to docs](mixed_type_ut_cpp_docs.md)

### `mixed_type`

```

module infinity_core:ut.mixed_type;

```

[↑ Back to docs](mixed_type_ut_cpp_docs.md)

### `modified`

```

        // validate mixed_short_string not modified
        result = std::string(short_string_mixed_ptr->ptr, short_string_mixed_ptr->length);
```

[↑ Back to docs](mixed_type_ut_cpp_docs.md)

### `module`

```

module;

```

[↑ Back to docs](mixed_type_ut_cpp_docs.md)

### `move`

```

    // std::move constructor
    MixedType mixed_integer3 = std::move(mixed_integer2);
```

[↑ Back to docs](mixed_type_ut_cpp_docs.md)


## N

### `Nested_array`

```

        // Nested_array should be reset to empty
        EXPECT_EQ(mixed_tuple5.type, MixedValueType::kInvalid);
```

[↑ Back to docs](mixed_type_ut_cpp_docs.md)

### `Null`

```

    MixedType mixed_null1 = MixedType::MakeNull();
    EXPECT_EQ(mixed_null1.type, MixedValueType::kNull);
```

[↑ Back to docs](mixed_type_ut_cpp_docs.md)

### `namespace`

```

using namespace infinity;
class MixedTypeTest : public BaseTest {};
```

[↑ Back to docs](mixed_type_ut_cpp_docs.md)

### `nested`

```

    // Recheck all value and nested value in tuple;
    {
```

[↑ Back to docs](mixed_type_ut_cpp_docs.md)

### `nested_array`

```
    {
        MixedType nested_array = MixedType::MakeArray(5);
        EXPECT_EQ(nested_array.type, MixedValueType::kArray);
```

[↑ Back to docs](mixed_type_ut_cpp_docs.md)

### `nested_array_ptr1`

```
        {
            auto *nested_array_ptr1 = (ArrayMixedType *)(&nested_array);
            EXPECT_EQ(nested_array_ptr1->count, 5);
```

[↑ Back to docs](mixed_type_ut_cpp_docs.md)

### `not`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](mixed_type_ut_cpp_docs.md)

### `null`

```
    long_string_mixed_ptr->Reset();
    EXPECT_EQ(long_string_mixed_ptr->ptr, nullptr);
    EXPECT_EQ(long_string_mixed_ptr->length, 0);
```

[↑ Back to docs](mixed_type_ut_cpp_docs.md)

### `nullptr`

```
    long_string_mixed_ptr->Reset();
    EXPECT_EQ(long_string_mixed_ptr->ptr, nullptr);
    EXPECT_EQ(long_string_mixed_ptr->length, 0);
```

[↑ Back to docs](mixed_type_ut_cpp_docs.md)


## O

### `Overwrite`

```

    // Overwrite it by another mixed value
    mixed_array1.InsertStringIntoArray("XXXXXXXXXXXXXXXXXXXXXXXX", 0);
```

[↑ Back to docs](mixed_type_ut_cpp_docs.md)

### `obtain`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](mixed_type_ut_cpp_docs.md)

### `org`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](mixed_type_ut_cpp_docs.md)


## P

### `ParserException`

```
    // Exception
    EXPECT_THROW_WITHOUT_STACKTRACE(mixed_tuple1.InsertIntegerIntoArray(100, 10), ParserException);

```

[↑ Back to docs](mixed_type_ut_cpp_docs.md)

### `parser_assert`

```
import internal_types;
import parser_assert;

```

[↑ Back to docs](mixed_type_ut_cpp_docs.md)

### `permissions`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](mixed_type_ut_cpp_docs.md)

### `ptr`

```

    auto *integer_mixed_ptr = (IntegerMixedType *)(&mixed_integer1);
    EXPECT_EQ(integer_mixed_ptr->value, 10);
```

[↑ Back to docs](mixed_type_ut_cpp_docs.md)

### `public`

```
using namespace infinity;
class MixedTypeTest : public BaseTest {};

```

[↑ Back to docs](mixed_type_ut_cpp_docs.md)


## R

### `Recheck`

```

    // Recheck all value and nested value in tuple;
    {
```

[↑ Back to docs](mixed_type_ut_cpp_docs.md)

### `Reset`

```

        mixed_short_string.Reset();

```

[↑ Back to docs](mixed_type_ut_cpp_docs.md)

### `required`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](mixed_type_ut_cpp_docs.md)

### `reserved`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](mixed_type_ut_cpp_docs.md)

### `reset`

```

        // validate mixed_short_string2 is reset
        EXPECT_EQ(short_string_mixed_ptr2->type, MixedValueType::kInvalid);
```

[↑ Back to docs](mixed_type_ut_cpp_docs.md)

### `result`

```
        auto *short_string_mixed_ptr = (ShortStrMixedType *)(&mixed_short_string);
        std::string result = std::string(short_string_mixed_ptr->pt...
```

[↑ Back to docs](mixed_type_ut_cpp_docs.md)

### `rights`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](mixed_type_ut_cpp_docs.md)


## S

### `See`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](mixed_type_ut_cpp_docs.md)

### `Set`

```

    // Set value into invalid index
    EXPECT_THROW_WITHOUT_STACKTRACE(mixed_array1.InsertFloatIntoArray(1.5, 2), ParserException);
```

[↑ Back to docs](mixed_type_ut_cpp_docs.md)

### `Short`

```

    // Short string
    {
```

[↑ Back to docs](mixed_type_ut_cpp_docs.md)

### `ShortStrMixedType`

```

        auto *short_string_mixed_ptr = (ShortStrMixedType *)(&mixed_short_string);
        std::string result = std::string(short_string_mixed_ptr->p...
```

[↑ Back to docs](mixed_type_ut_cpp_docs.md)

### `short`

```

TEST_F(MixedTypeTest, mixed_short_str) {
    using namespace infinity;
```

[↑ Back to docs](mixed_type_ut_cpp_docs.md)

### `short_str`

```

TEST_F(MixedTypeTest, mixed_short_str) {
    using namespace infinity;
```

[↑ Back to docs](mixed_type_ut_cpp_docs.md)

### `short_str_value63_ptr`

```
            EXPECT_EQ(value63_ptr->type, MixedValueType::kShortStr);
            auto *short_str_value63_ptr = (ShortStrMixedType *)(value63_ptr);

```

[↑ Back to docs](mixed_type_ut_cpp_docs.md)

### `short_str_value_ptr`

```
        EXPECT_EQ(value3_ptr->type, MixedValueType::kShortStr);
        auto *short_str_value_ptr = (ShortStrMixedType *)(value3_ptr);

```

[↑ Back to docs](mixed_type_ut_cpp_docs.md)

### `short_string_mixed_ptr`

```

        auto *short_string_mixed_ptr = (ShortStrMixedType *)(&mixed_short_string);
        std::string result = std::string(short_string_mixed_ptr->p...
```

[↑ Back to docs](mixed_type_ut_cpp_docs.md)

### `short_string_mixed_ptr2`

```
        EXPECT_EQ(mixed_short_string2.type, MixedValueType::kShortStr);
        auto *short_string_mixed_ptr2 = (ShortStrMixedType *)(&mixed_short_str...
```

[↑ Back to docs](mixed_type_ut_cpp_docs.md)

### `short_string_mixed_ptr3`

```
        EXPECT_EQ(mixed_short_string3.type, MixedValueType::kShortStr);
        auto *short_string_mixed_ptr3 = (ShortStrMixedType *)(&mixed_short_str...
```

[↑ Back to docs](mixed_type_ut_cpp_docs.md)

### `short_string_mixed_ptr4`

```
        EXPECT_EQ(mixed_short_string4.type, MixedValueType::kShortStr);
        auto *short_string_mixed_ptr4 = (ShortStrMixedType *)(&mixed_short_str...
```

[↑ Back to docs](mixed_type_ut_cpp_docs.md)

### `short_string_mixed_ptr5`

```
        EXPECT_EQ(mixed_short_string5.type, MixedValueType::kShortStr);
        auto *short_string_mixed_ptr5 = (ShortStrMixedType *)(&mixed_short_str...
```

[↑ Back to docs](mixed_type_ut_cpp_docs.md)

### `should`

```

        // Nested_array should be reset to empty
        EXPECT_EQ(mixed_tuple5.type, MixedValueType::kInvalid);
```

[↑ Back to docs](mixed_type_ut_cpp_docs.md)

### `software`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](mixed_type_ut_cpp_docs.md)

### `specific`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](mixed_type_ut_cpp_docs.md)

### `std`

```

    // std::move constructor
    MixedType mixed_integer3 = std::move(mixed_integer2);
```

[↑ Back to docs](mixed_type_ut_cpp_docs.md)

### `str`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](mixed_type_ut_cpp_docs.md)

### `string`

```

    // Short string
    {
```

[↑ Back to docs](mixed_type_ut_cpp_docs.md)


## T

### `TEST_F`

```

TEST_F(MixedTypeTest, mixed_integer) {
    using namespace infinity;
```

[↑ Back to docs](mixed_type_ut_cpp_docs.md)

### `Tuple`

```

    MixedType mixed_tuple1 = MixedType::MakeTuple(7);
    EXPECT_EQ(mixed_tuple1.type, MixedValueType::kTuple);
```

[↑ Back to docs](mixed_type_ut_cpp_docs.md)

### `TupleMixedType`

```
    {
        auto *tuple_ptr1 = (TupleMixedType *)(&mixed_tuple1);
        EXPECT_EQ(tuple_ptr1->count, 7);
```

[↑ Back to docs](mixed_type_ut_cpp_docs.md)

### `the`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](mixed_type_ut_cpp_docs.md)

### `third_party`

```
import :infinity_exception;
import third_party;
import :logger;
```

[↑ Back to docs](mixed_type_ut_cpp_docs.md)

### `this`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](mixed_type_ut_cpp_docs.md)

### `throw`

```

    // Validate to throw the type exception, when insert element into a full tuple.
    EXPECT_THROW_WITHOUT_STACKTRACE(mixed_tuple3.InsertStringInto...
```

[↑ Back to docs](mixed_type_ut_cpp_docs.md)

### `trivial`

```

    // Key6: tuple with 5 trivial type inside
    {
```

[↑ Back to docs](mixed_type_ut_cpp_docs.md)

### `tuple`

```

TEST_F(MixedTypeTest, mixed_tuple1) {
    using namespace infinity;
```

[↑ Back to docs](mixed_type_ut_cpp_docs.md)

### `tuple5`

```
    {
        MixedType mixed_tuple5 = MixedType::MakeTuple(5);
        EXPECT_EQ(mixed_tuple5.type, MixedValueType::kTuple);
```

[↑ Back to docs](mixed_type_ut_cpp_docs.md)

### `tuple_key6_ptr`

```
            EXPECT_EQ(mixed_tuple_key6.type, MixedValueType::kTuple);
            auto *tuple_key6_ptr = (TupleMixedType *)(&mixed_tuple_key6);
      ...
```

[↑ Back to docs](mixed_type_ut_cpp_docs.md)

### `tuple_ptr1`

```
    {
        auto *tuple_ptr1 = (TupleMixedType *)(&mixed_tuple1);
        EXPECT_EQ(tuple_ptr1->count, 7);
```

[↑ Back to docs](mixed_type_ut_cpp_docs.md)

### `tuple_ptr3`

```
    EXPECT_EQ(mixed_tuple3.type, MixedValueType::kTuple);
    auto *tuple_ptr3 = (TupleMixedType *)(&mixed_tuple3);
    EXPECT_EQ(tuple_ptr3->count, 3...
```

[↑ Back to docs](mixed_type_ut_cpp_docs.md)

### `tuple_ptr5`

```
        {
            auto *tuple_ptr5 = (TupleMixedType *)(&mixed_tuple5);
            EXPECT_EQ(tuple_ptr5->count, 5);
```

[↑ Back to docs](mixed_type_ut_cpp_docs.md)

### `type`

```

module infinity_core:ut.mixed_type;

```

[↑ Back to docs](mixed_type_ut_cpp_docs.md)


## U

### `Unless`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](mixed_type_ut_cpp_docs.md)

### `under`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](mixed_type_ut_cpp_docs.md)

### `unit_test`

```

#include "unit_test/gtest_expand.h"

```

[↑ Back to docs](mixed_type_ut_cpp_docs.md)

### `use`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](mixed_type_ut_cpp_docs.md)

### `using`

```

using namespace infinity;
class MixedTypeTest : public BaseTest {};
```

[↑ Back to docs](mixed_type_ut_cpp_docs.md)


## V

### `Validate`

```

    // Validate mixed_long_string1 is reset.
    EXPECT_EQ(long_string_mixed_ptr1->ptr, nullptr);
```

[↑ Back to docs](mixed_type_ut_cpp_docs.md)

### `Version`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](mixed_type_ut_cpp_docs.md)

### `validate`

```

        // validate mixed_short_string not modified
        result = std::string(short_string_mixed_ptr->ptr, short_string_mixed_ptr->length);
```

[↑ Back to docs](mixed_type_ut_cpp_docs.md)

### `value`

```
    auto *integer_mixed_ptr = (IntegerMixedType *)(&mixed_integer1);
    EXPECT_EQ(integer_mixed_ptr->value, 10);

```

[↑ Back to docs](mixed_type_ut_cpp_docs.md)

### `value1_ptr`

```
    {
        auto *value1_ptr = mixed_tuple1.GetFromTuple("key1");
        EXPECT_EQ(value1_ptr->type, MixedValueType::kInteger);
```

[↑ Back to docs](mixed_type_ut_cpp_docs.md)

### `value2_ptr`

```
    {
        auto *value2_ptr = mixed_tuple1.GetFromTuple("key2");
        EXPECT_EQ(value2_ptr->type, MixedValueType::kFloat);
```

[↑ Back to docs](mixed_type_ut_cpp_docs.md)

### `value3_ptr`

```
    {
        auto *value3_ptr = mixed_tuple1.GetFromTuple("key3");
        EXPECT_EQ(value3_ptr->type, MixedValueType::kShortStr);
```

[↑ Back to docs](mixed_type_ut_cpp_docs.md)

### `value4_ptr`

```
    {
        auto *value4_ptr = mixed_tuple1.GetFromTuple("key4");
        EXPECT_EQ(value4_ptr->type, MixedValueType::kLongStr);
```

[↑ Back to docs](mixed_type_ut_cpp_docs.md)

### `value5_ptr`

```
    {
        auto *value5_ptr = mixed_tuple1.GetFromTuple("key5");
        EXPECT_EQ(value5_ptr->type, MixedValueType::kNull);
```

[↑ Back to docs](mixed_type_ut_cpp_docs.md)

### `value61_ptr`

```
        {
            auto *value61_ptr = mixed_tuple_key6.GetFromTuple("key61");
            EXPECT_EQ(value61_ptr->type, MixedValueType::kInteger);
```

[↑ Back to docs](mixed_type_ut_cpp_docs.md)

### `value62_ptr`

```
        {
            auto *value62_ptr = mixed_tuple_key6.GetFromTuple("key62");
            EXPECT_EQ(value62_ptr->type, MixedValueType::kFloat);
```

[↑ Back to docs](mixed_type_ut_cpp_docs.md)

### `value63_ptr`

```
        {
            auto *value63_ptr = mixed_tuple_key6.GetFromTuple("key63");
            EXPECT_EQ(value63_ptr->type, MixedValueType::kShortStr);
```

[↑ Back to docs](mixed_type_ut_cpp_docs.md)

### `value64_ptr`

```
        {
            auto *value64_ptr = mixed_tuple_key6.GetFromTuple("key64");
            EXPECT_EQ(value64_ptr->type, MixedValueType::kLongStr);
```

[↑ Back to docs](mixed_type_ut_cpp_docs.md)

### `value65_ptr`

```
        {
            auto *value65_ptr = mixed_tuple_key6.GetFromTuple("key65");
            EXPECT_EQ(value65_ptr->type, MixedValueType::kNull);
```

[↑ Back to docs](mixed_type_ut_cpp_docs.md)

### `value6_ptr`

```
    {
        auto *value6_ptr = mixed_tuple1.GetFromTuple("key6");
        EXPECT_EQ(value6_ptr->type, MixedValueType::kTuple);
```

[↑ Back to docs](mixed_type_ut_cpp_docs.md)

### `value7_ptr`

```
    {
        auto *value7_ptr = mixed_tuple1.GetFromTuple("key7");
        EXPECT_EQ(value7_ptr->type, MixedValueType::kArray);
```

[↑ Back to docs](mixed_type_ut_cpp_docs.md)


## W

### `WARRANTIES`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](mixed_type_ut_cpp_docs.md)

### `WITHOUT`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](mixed_type_ut_cpp_docs.md)

### `World`

```

        mixed_short_string = MixedType::MakeString("Hello a World!");
        EXPECT_EQ(mixed_short_string.type, MixedValueType::kShortStr);
```

[↑ Back to docs](mixed_type_ut_cpp_docs.md)

### `when`

```

    // Validate to throw the type exception, when insert element into a full tuple.
    EXPECT_THROW_WITHOUT_STACKTRACE(mixed_tuple3.InsertStringInto...
```

[↑ Back to docs](mixed_type_ut_cpp_docs.md)

### `with`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](mixed_type_ut_cpp_docs.md)

### `world`

```
    // Long string
    MixedType mixed_long_string = MixedType::MakeString("Hello the world");
    EXPECT_EQ(mixed_long_string.type, MixedValueType::k...
```

[↑ Back to docs](mixed_type_ut_cpp_docs.md)

### `writing`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](mixed_type_ut_cpp_docs.md)

### `www`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](mixed_type_ut_cpp_docs.md)


## X

### `XXXXXXXXXXXXXXXXXXXXXXXX`

```
    // Overwrite it by another mixed value
    mixed_array1.InsertStringIntoArray("XXXXXXXXXXXXXXXXXXXXXXXX", 0);
    {
```

[↑ Back to docs](mixed_type_ut_cpp_docs.md)


## Y

### `You`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](mixed_type_ut_cpp_docs.md)

### `you`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](mixed_type_ut_cpp_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
