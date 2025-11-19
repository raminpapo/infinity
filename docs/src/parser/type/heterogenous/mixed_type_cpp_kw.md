# Keywords Index: mixed_type.cpp

**Source:** `src/parser/type/heterogenous/mixed_type.cpp`
**Total Keywords:** 286

---


## A

### `ANY`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](mixed_type_cpp_docs.md)

### `All`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](mixed_type_cpp_docs.md)

### `Apache`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](mixed_type_cpp_docs.md)

### `Array`

```

MixedType MixedType::MakeArray(uint16_t count) {
    ParserAssert(count != 0, "Can't create array with 0 capacity.");
```

[↑ Back to docs](mixed_type_cpp_docs.md)

### `ArrayMixedType`

```

    auto *mixed_array_ptr = (ArrayMixedType *)(&value);
    mixed_array_ptr->count = count;
```

[↑ Back to docs](mixed_type_cpp_docs.md)

### `Assign`

```
        if (key_ref.type == MixedValueType::kInvalid) {
            // Assign the input to the tuple slot
            key_ref = MakeString(key);
```

[↑ Back to docs](mixed_type_cpp_docs.md)

### `accordingly`

```

            // FIXME: current only loop to check the each entry are equivalent accordingly.
            for (uint16_t i = 0; i < this_tuple->count; +...
```

[↑ Back to docs](mixed_type_cpp_docs.md)

### `agreed`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](mixed_type_cpp_docs.md)

### `already`

```
            if (key_ptr->Equal(key_str)) {
                ParserError("Key: " + key_str + " was already used before.");
            }
```

[↑ Back to docs](mixed_type_cpp_docs.md)

### `and`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](mixed_type_cpp_docs.md)

### `apache`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](mixed_type_cpp_docs.md)

### `applicable`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](mixed_type_cpp_docs.md)

### `are`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](mixed_type_cpp_docs.md)

### `array`

```
#include "mixed_type.h"
#include "mixed_array_value.h"
#include "mixed_tuple_value.h"
```

[↑ Back to docs](mixed_type_cpp_docs.md)

### `array_memory_size`

```

            const uint32_t array_memory_size = from_ptr->count * BaseMixedType::ELEMENT_SIZE;

```

[↑ Back to docs](mixed_type_cpp_docs.md)

### `array_mixed_ptr`

```
    // FIXME: need nested type
    auto *array_mixed_ptr = (ArrayMixedType *)this;
    ParserAssert(index < array_mixed_ptr->count, "Index is invalid"...
```

[↑ Back to docs](mixed_type_cpp_docs.md)

### `array_value_ptr`

```

    auto *array_value_ptr = (MixedArrayValue *)(array_mixed_ptr->ptr);
    array_value_ptr->array[index] = value;
```

[↑ Back to docs](mixed_type_cpp_docs.md)

### `auto`

```
        // ShortStrMixedType* short_mixed_ptr
        auto *short_mixed_ptr = (ShortStrMixedType *)(&value);
        memcpy(short_mixed_ptr->ptr, str....
```

[↑ Back to docs](mixed_type_cpp_docs.md)


## B

### `BASIS`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](mixed_type_cpp_docs.md)

### `BaseMixedType`

```
    size_t str_len = str.size();
    if (str_len <= BaseMixedType::SHORT_STR_LIMIT) {
        // Short str
```

[↑ Back to docs](mixed_type_cpp_docs.md)

### `before`

```
            if (key_ptr->Equal(key_str)) {
                ParserError("Key: " + key_str + " was already used before.");
            }
```

[↑ Back to docs](mixed_type_cpp_docs.md)

### `bool`

```

bool MixedType::operator==(const MixedType &other) const {
    if (this == &other)
```

[↑ Back to docs](mixed_type_cpp_docs.md)

### `break`

```
            value_ref = value;
            break;
        }
```

[↑ Back to docs](mixed_type_cpp_docs.md)


## C

### `CONDITIONS`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](mixed_type_cpp_docs.md)

### `Can`

```
MixedType MixedType::MakeTuple(uint16_t count) {
    ParserAssert(count != 0, "Can't create tuple with 0 capacity.");

```

[↑ Back to docs](mixed_type_cpp_docs.md)

### `CheckKeyConflict`

```

void MixedType::CheckKeyConflict(MixedType &key_ref, const std::string &key_str) {
    switch (key_ref.type) {
```

[↑ Back to docs](mixed_type_cpp_docs.md)

### `Copy`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](mixed_type_cpp_docs.md)

### `CopyIntoArray`

```

void MixedType::CopyIntoArray(const MixedType &value, uint16_t index) {

```

[↑ Back to docs](mixed_type_cpp_docs.md)

### `CopyIntoTuple`

```

void MixedType::CopyIntoTuple(const std::string &key, const MixedType &value) {
    ParserAssert(this->type == MixedValueType::kTuple, "Not tuple typ...
```

[↑ Back to docs](mixed_type_cpp_docs.md)

### `Copyright`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](mixed_type_cpp_docs.md)

### `c_str`

```
        auto *short_mixed_ptr = (ShortStrMixedType *)(&value);
        memcpy(short_mixed_ptr->ptr, str.c_str(), str_len);
        if (str_len < BaseM...
```

[↑ Back to docs](mixed_type_cpp_docs.md)

### `can`

```
void MixedType::CopyIntoTuple(const std::string &key, const MixedType &value) {
    ParserAssert(this->type == MixedValueType::kTuple, "Not tuple type...
```

[↑ Back to docs](mixed_type_cpp_docs.md)

### `capacity`

```
MixedType MixedType::MakeTuple(uint16_t count) {
    ParserAssert(count != 0, "Can't create tuple with 0 capacity.");

```

[↑ Back to docs](mixed_type_cpp_docs.md)

### `case`

```
        switch (key_ref.type) {
            case MixedValueType::kInvalid: {
                return nullptr;
```

[↑ Back to docs](mixed_type_cpp_docs.md)

### `char`

```

        long_mixed_str_ptr->ptr = new char[str_len]{0};

```

[↑ Back to docs](mixed_type_cpp_docs.md)

### `check`

```

            // FIXME: current only loop to check the each entry are equivalent accordingly.
            for (uint16_t i = 0; i < this_tuple->count; +...
```

[↑ Back to docs](mixed_type_cpp_docs.md)

### `compat`

```
#define PARESER_USE_STD_MODULE 1
import std.compat;
#endif
```

[↑ Back to docs](mixed_type_cpp_docs.md)

### `compliance`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](mixed_type_cpp_docs.md)

### `const`

```

MixedType MixedType::MakeString(const std::string &str) {
    size_t str_len = str.size();
```

[↑ Back to docs](mixed_type_cpp_docs.md)

### `copy`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](mixed_type_cpp_docs.md)

### `count`

```

MixedType MixedType::MakeTuple(uint16_t count) {
    ParserAssert(count != 0, "Can't create tuple with 0 capacity.");
```

[↑ Back to docs](mixed_type_cpp_docs.md)

### `create`

```
MixedType MixedType::MakeTuple(uint16_t count) {
    ParserAssert(count != 0, "Can't create tuple with 0 capacity.");

```

[↑ Back to docs](mixed_type_cpp_docs.md)

### `current`

```

    // TODO: currently, we use for loop to store the tuple. In the future, we will use hash table
    const uint32_t entry_count = 2 * tuple_ptr->cou...
```

[↑ Back to docs](mixed_type_cpp_docs.md)

### `currently`

```

    // TODO: currently, we use for loop to store the tuple. In the future, we will use hash table
    const uint32_t entry_count = 2 * tuple_ptr->cou...
```

[↑ Back to docs](mixed_type_cpp_docs.md)


## D

### `Dummy`

```
            return true;
        case MixedValueType::kDummy: {
            ParserError("Dummy heterogeneous type");
```

[↑ Back to docs](mixed_type_cpp_docs.md)

### `data`

```

// static member method for non-nested data
MixedType MixedType::MakeInteger(int64_t input) {
```

[↑ Back to docs](mixed_type_cpp_docs.md)

### `deep`

```

            // For loop to deep copy every element into new tuple space. Using memcpy will lead to shallow copy.
            // memcpy(to_ptr->ptr, f...
```

[↑ Back to docs](mixed_type_cpp_docs.md)

### `default`

```
            }
            default: {
                ParserError("Unexpected heterogeneous type");
```

[↑ Back to docs](mixed_type_cpp_docs.md)

### `define`

```
#ifndef PARESER_USE_STD_MODULE
#define PARESER_USE_STD_MODULE 1
import std.compat;
```

[↑ Back to docs](mixed_type_cpp_docs.md)

### `distributed`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](mixed_type_cpp_docs.md)

### `double`

```

MixedType MixedType::MakeFloat(double input) {
    MixedType value(MixedValueType::kFloat);
```

[↑ Back to docs](mixed_type_cpp_docs.md)


## E

### `ELEMENT_SIZE`

```
    // Parent ptr and count * sizeof(mixed array value)
    mixed_array_ptr->ptr = new char[count * BaseMixedType::ELEMENT_SIZE]{0};

```

[↑ Back to docs](mixed_type_cpp_docs.md)

### `Equal`

```
                auto *key_ptr = (ShortStrMixedType *)(&key_ref);
                if (key_ptr->Equal(key)) {
                    return &value_ref;
```

[↑ Back to docs](mixed_type_cpp_docs.md)

### `each`

```

            // FIXME: current only loop to check the each entry are equivalent accordingly.
            for (uint16_t i = 0; i < this_tuple->count; +...
```

[↑ Back to docs](mixed_type_cpp_docs.md)

### `either`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](mixed_type_cpp_docs.md)

### `element`

```

            // For loop to deep copy every element into new tuple space. Using memcpy will lead to shallow copy.
            // memcpy(to_ptr->ptr, f...
```

[↑ Back to docs](mixed_type_cpp_docs.md)

### `else`

```
        return value;
    } else {
        // Long str
```

[↑ Back to docs](mixed_type_cpp_docs.md)

### `empty`

```
        if (long_mixed_str_ptr->type == MixedValueType::kLongStr) {
            // Not empty, reset exist value
            long_mixed_str_ptr->Reset(...
```

[↑ Back to docs](mixed_type_cpp_docs.md)

### `endif`

```
import std.compat;
#endif

```

[↑ Back to docs](mixed_type_cpp_docs.md)

### `entry`

```
    // TODO: currently, we use for loop to store the tuple. In the future, we will use hash table
    const uint32_t entry_count = 2 * tuple_ptr->coun...
```

[↑ Back to docs](mixed_type_cpp_docs.md)

### `entry_count`

```
    // TODO: currently, we use for loop to store the tuple. In the future, we will use hash table
    const uint32_t entry_count = 2 * tuple_ptr->coun...
```

[↑ Back to docs](mixed_type_cpp_docs.md)

### `epsilon`

```
            auto *other_float = (FloatMixedType *)(&other);
            return fabs(this_float->value - other_float->value) < std::numeric_limits<doub...
```

[↑ Back to docs](mixed_type_cpp_docs.md)

### `equivalent`

```

            // FIXME: current only loop to check the each entry are equivalent accordingly.
            for (uint16_t i = 0; i < this_tuple->count; +...
```

[↑ Back to docs](mixed_type_cpp_docs.md)

### `every`

```

            // For loop to deep copy every element into new tuple space. Using memcpy will lead to shallow copy.
            // memcpy(to_ptr->ptr, f...
```

[↑ Back to docs](mixed_type_cpp_docs.md)

### `exceeds`

```

        ParserAssert(str.size() <= 65535, "std::string length exceeds 65535.");
        long_mixed_str_ptr->length = static_cast<uint16_t>(str_len);
```

[↑ Back to docs](mixed_type_cpp_docs.md)

### `except`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](mixed_type_cpp_docs.md)

### `exist`

```
        if (long_mixed_str_ptr->type == MixedValueType::kLongStr) {
            // Not empty, reset exist value
            long_mixed_str_ptr->Reset(...
```

[↑ Back to docs](mixed_type_cpp_docs.md)

### `express`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](mixed_type_cpp_docs.md)


## F

### `FIXME`

```

    // FIXME: need nested type
    auto *array_mixed_ptr = (ArrayMixedType *)this;
```

[↑ Back to docs](mixed_type_cpp_docs.md)

### `Fill`

```
        memcpy(long_mixed_str_ptr->ptr, str.c_str(), str_len);
        // Fill long string prefix
        memcpy(long_mixed_str_ptr->header, str.c_str...
```

[↑ Back to docs](mixed_type_cpp_docs.md)

### `FloatMixedType`

```
    MixedType value(MixedValueType::kFloat);
    FloatMixedType *float_mixed_ptr = (FloatMixedType *)(&value);
    float_mixed_ptr->value = input;
```

[↑ Back to docs](mixed_type_cpp_docs.md)

### `For`

```

            // For loop to deep copy every element into new tuple space. Using memcpy will lead to shallow copy.
            // memcpy(to_ptr->ptr, f...
```

[↑ Back to docs](mixed_type_cpp_docs.md)

### `fabs`

```
            auto *other_float = (FloatMixedType *)(&other);
            return fabs(this_float->value - other_float->value) < std::numeric_limits<doub...
```

[↑ Back to docs](mixed_type_cpp_docs.md)

### `false`

```
    if (this->type != other.type)
        return false;
    switch (this->type) {
```

[↑ Back to docs](mixed_type_cpp_docs.md)

### `file`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](mixed_type_cpp_docs.md)

### `float_mixed_ptr`

```
    MixedType value(MixedValueType::kFloat);
    FloatMixedType *float_mixed_ptr = (FloatMixedType *)(&value);
    float_mixed_ptr->value = input;
```

[↑ Back to docs](mixed_type_cpp_docs.md)

### `float_value_ptr`

```
    slot_ref.type = MixedValueType::kFloat;
    auto *float_value_ptr = (FloatMixedType *)(&slot_ref);
    float_value_ptr->value = value;
```

[↑ Back to docs](mixed_type_cpp_docs.md)

### `for`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](mixed_type_cpp_docs.md)

### `forward`

```
            key_ref = MakeString(key);
            value_ref = std::forward<MixedType>(value);
            break;
```

[↑ Back to docs](mixed_type_cpp_docs.md)

### `from`

```

void MixedType::Move(MixedType &&from, MixedType &to) {
    to.Reset();
```

[↑ Back to docs](mixed_type_cpp_docs.md)

### `from_ptr`

```
        case MixedValueType::kLongStr: {
            auto *from_ptr = (LongStrMixedType *)(&from);
            auto *to_ptr = (LongStrMixedType *)(&to...
```

[↑ Back to docs](mixed_type_cpp_docs.md)

### `full`

```
    }
    ParserError("Tuple is full");
}
```

[↑ Back to docs](mixed_type_cpp_docs.md)

### `future`

```

    // TODO: currently, we use for loop to store the tuple. In the future, we will use hash table
    const uint32_t entry_count = 2 * tuple_ptr->cou...
```

[↑ Back to docs](mixed_type_cpp_docs.md)


## G

### `GetByIndex`

```

MixedType *MixedType::GetByIndex(uint16_t index) const {
    auto *array_mixed_ptr = (ArrayMixedType *)this;
```

[↑ Back to docs](mixed_type_cpp_docs.md)

### `GetFromTuple`

```

MixedType *MixedType::GetFromTuple(const std::string &key) const {
    ParserAssert(this->type == MixedValueType::kTuple, "Not tuple type, can't get ...
```

[↑ Back to docs](mixed_type_cpp_docs.md)

### `GetTypeName`

```
    memset((void *)&from, 0, BaseMixedType::ELEMENT_SIZE);
    //    LOG_TRACE("MixedType::Move, {}", BaseMixedType::GetTypeName(to.type));
}
```

[↑ Back to docs](mixed_type_cpp_docs.md)

### `get`

```
MixedType *MixedType::GetFromTuple(const std::string &key) const {
    ParserAssert(this->type == MixedValueType::kTuple, "Not tuple type, can't get v...
```

[↑ Back to docs](mixed_type_cpp_docs.md)

### `governing`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](mixed_type_cpp_docs.md)


## H

### `hash`

```

    // TODO: currently, we use for loop to store the tuple. In the future, we will use hash table
    const uint32_t entry_count = 2 * tuple_ptr->cou...
```

[↑ Back to docs](mixed_type_cpp_docs.md)

### `header`

```
        // Fill long string prefix
        memcpy(long_mixed_str_ptr->header, str.c_str(), BaseMixedType::LONG_STR_HEADER);

```

[↑ Back to docs](mixed_type_cpp_docs.md)

### `heterogeneous`

```
            default: {
                ParserError("Unexpected heterogeneous type");
            }
```

[↑ Back to docs](mixed_type_cpp_docs.md)

### `hold`

```
    // TODO: currently, we use for loop to store the tuple. In the future, we will use hash table
    const uint32_t entry_count = 2 * tuple_ptr->coun...
```

[↑ Back to docs](mixed_type_cpp_docs.md)

### `https`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](mixed_type_cpp_docs.md)


## I

### `Inc`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](mixed_type_cpp_docs.md)

### `Index`

```
    auto *array_mixed_ptr = (ArrayMixedType *)this;
    ParserAssert(index < array_mixed_ptr->count, "Index is invalid");

```

[↑ Back to docs](mixed_type_cpp_docs.md)

### `InfiniFlow`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](mixed_type_cpp_docs.md)

### `InsertFloatIntoArray`

```

void MixedType::InsertFloatIntoArray(double value, uint16_t index) {
    auto *array_mixed_ptr = (ArrayMixedType *)this;
```

[↑ Back to docs](mixed_type_cpp_docs.md)

### `InsertFloatIntoTuple`

```

void MixedType::InsertFloatIntoTuple(const std::string &key, double value) {
    ParserAssert(this->type == MixedValueType::kTuple, "Not tuple type, ...
```

[↑ Back to docs](mixed_type_cpp_docs.md)

### `InsertIntegerIntoArray`

```

void MixedType::InsertIntegerIntoArray(int64_t value, uint16_t index) {
    auto *array_mixed_ptr = (ArrayMixedType *)this;
```

[↑ Back to docs](mixed_type_cpp_docs.md)

### `InsertIntegerIntoTuple`

```

void MixedType::InsertIntegerIntoTuple(const std::string &key, int64_t value) {
    ParserAssert(this->type == MixedValueType::kTuple, "Not tuple typ...
```

[↑ Back to docs](mixed_type_cpp_docs.md)

### `InsertNullIntoArray`

```

void MixedType::InsertNullIntoArray(uint16_t index) {
    auto *array_mixed_ptr = (ArrayMixedType *)this;
```

[↑ Back to docs](mixed_type_cpp_docs.md)

### `InsertNullIntoTuple`

```

void MixedType::InsertNullIntoTuple(const std::string &key) {
    ParserAssert(this->type == MixedValueType::kTuple, "Not tuple type, can't set value...
```

[↑ Back to docs](mixed_type_cpp_docs.md)

### `InsertStringIntoArray`

```

void MixedType::InsertStringIntoArray(const std::string &value, uint16_t index) {
    auto *array_mixed_ptr = (ArrayMixedType *)this;
```

[↑ Back to docs](mixed_type_cpp_docs.md)

### `InsertStringIntoTuple`

```

void MixedType::InsertStringIntoTuple(const std::string &key, const std::string &value) {
    ParserAssert(this->type == MixedValueType::kTuple, "Not...
```

[↑ Back to docs](mixed_type_cpp_docs.md)

### `IntegerMixedType`

```
    MixedType value(MixedValueType::kInteger);
    IntegerMixedType *integer_mixed_ptr = (IntegerMixedType *)(&value);
    integer_mixed_ptr->value = ...
```

[↑ Back to docs](mixed_type_cpp_docs.md)

### `Invalid`

```
        MixedType &value_ref = tuple_value_ptr->array[i + 1];
        if (key_ref.type == MixedValueType::kInvalid) {
            // Assign the input ...
```

[↑ Back to docs](mixed_type_cpp_docs.md)

### `ifndef`

```

#ifndef PARESER_USE_STD_MODULE
#define PARESER_USE_STD_MODULE 1
```

[↑ Back to docs](mixed_type_cpp_docs.md)

### `implied`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](mixed_type_cpp_docs.md)

### `import`

```
#define PARESER_USE_STD_MODULE 1
import std.compat;
#endif
```

[↑ Back to docs](mixed_type_cpp_docs.md)

### `in_constructor`

```

void MixedType::Reset(bool in_constructor) {
    switch (this->type) {
```

[↑ Back to docs](mixed_type_cpp_docs.md)

### `include`

```

#include "mixed_type.h"
#include "mixed_array_value.h"
```

[↑ Back to docs](mixed_type_cpp_docs.md)

### `index`

```

void MixedType::CopyIntoArray(const MixedType &value, uint16_t index) {

```

[↑ Back to docs](mixed_type_cpp_docs.md)

### `infinity`

```

namespace infinity {

```

[↑ Back to docs](mixed_type_cpp_docs.md)

### `initialized`

```
    auto *tuple_ptr = (TupleMixedType *)(this);
    ParserAssert(tuple_ptr->count > 0, "The tuple isn't initialized");

```

[↑ Back to docs](mixed_type_cpp_docs.md)

### `input`

```
// static member method for non-nested data
MixedType MixedType::MakeInteger(int64_t input) {
    MixedType value(MixedValueType::kInteger);
```

[↑ Back to docs](mixed_type_cpp_docs.md)

### `int64_t`

```
// static member method for non-nested data
MixedType MixedType::MakeInteger(int64_t input) {
    MixedType value(MixedValueType::kInteger);
```

[↑ Back to docs](mixed_type_cpp_docs.md)

### `int8_t`

```
        }
        short_mixed_ptr->length = static_cast<int8_t>(str_len);
        return value;
```

[↑ Back to docs](mixed_type_cpp_docs.md)

### `integer_mixed_ptr`

```
    MixedType value(MixedValueType::kInteger);
    IntegerMixedType *integer_mixed_ptr = (IntegerMixedType *)(&value);
    integer_mixed_ptr->value = ...
```

[↑ Back to docs](mixed_type_cpp_docs.md)

### `integer_value_ptr`

```
    slot_ref.Reset();
    auto *integer_value_ptr = (IntegerMixedType *)(&slot_ref);
    integer_value_ptr->type = MixedValueType::kInteger;
```

[↑ Back to docs](mixed_type_cpp_docs.md)

### `into`

```

            // For loop to deep copy every element into new tuple space. Using memcpy will lead to shallow copy.
            // memcpy(to_ptr->ptr, f...
```

[↑ Back to docs](mixed_type_cpp_docs.md)

### `invalid`

```
    auto *array_mixed_ptr = (ArrayMixedType *)this;
    ParserAssert(index < array_mixed_ptr->count, "Index is invalid");

```

[↑ Back to docs](mixed_type_cpp_docs.md)

### `isn`

```
    auto *tuple_ptr = (TupleMixedType *)(this);
    ParserAssert(tuple_ptr->count > 0, "The tuple isn't initialized");

```

[↑ Back to docs](mixed_type_cpp_docs.md)


## K

### `KIND`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](mixed_type_cpp_docs.md)

### `Key`

```
    // TODO: currently, we use for loop to store the tuple. In the future, we will use hash table
    const uint32_t entry_count = 2 * tuple_ptr->coun...
```

[↑ Back to docs](mixed_type_cpp_docs.md)

### `key`

```

    // Parent ptr and count * sizeof(mixed tuple value: key + value)
    mixed_tuple_ptr->ptr = new char[count * BaseMixedType::TUPLE_SIZE * 2]{0};
```

[↑ Back to docs](mixed_type_cpp_docs.md)

### `key_ptr`

```
            case MixedValueType::kShortStr: {
                auto *key_ptr = (ShortStrMixedType *)(&key_ref);
                if (key_ptr->Equal(key)...
```

[↑ Back to docs](mixed_type_cpp_docs.md)

### `key_ref`

```
    for (uint32_t i = 0; i < entry_count; i += 2) {
        MixedType &key_ref = tuple_value_ptr->array[i];
        MixedType &value_ref = tuple_value...
```

[↑ Back to docs](mixed_type_cpp_docs.md)

### `key_str`

```

void MixedType::CheckKeyConflict(MixedType &key_ref, const std::string &key_str) {
    switch (key_ref.type) {
```

[↑ Back to docs](mixed_type_cpp_docs.md)


## L

### `LICENSE`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](mixed_type_cpp_docs.md)

### `LOG_TRACE`

```
    memset((void *)&from, 0, BaseMixedType::ELEMENT_SIZE);
    //    LOG_TRACE("MixedType::Move, {}", BaseMixedType::GetTypeName(to.type));
}
```

[↑ Back to docs](mixed_type_cpp_docs.md)

### `LONG_STR_HEADER`

```
        // Fill long string prefix
        memcpy(long_mixed_str_ptr->header, str.c_str(), BaseMixedType::LONG_STR_HEADER);

```

[↑ Back to docs](mixed_type_cpp_docs.md)

### `License`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](mixed_type_cpp_docs.md)

### `Licensed`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](mixed_type_cpp_docs.md)

### `Long`

```
    } else {
        // Long str
        MixedType value(MixedValueType::kLongStr);
```

[↑ Back to docs](mixed_type_cpp_docs.md)

### `LongStrMixedType`

```

        // LongStrMixedType* long_mixed_str
        auto *long_mixed_str_ptr = (LongStrMixedType *)(&value);
```

[↑ Back to docs](mixed_type_cpp_docs.md)

### `language`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](mixed_type_cpp_docs.md)

### `law`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](mixed_type_cpp_docs.md)

### `lead`

```

            // For loop to deep copy every element into new tuple space. Using memcpy will lead to shallow copy.
            // memcpy(to_ptr->ptr, f...
```

[↑ Back to docs](mixed_type_cpp_docs.md)

### `length`

```
        }
        short_mixed_ptr->length = static_cast<int8_t>(str_len);
        return value;
```

[↑ Back to docs](mixed_type_cpp_docs.md)

### `licenses`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](mixed_type_cpp_docs.md)

### `limitations`

```
// See the License for the specific language governing permissions and
// limitations under the License.

```

[↑ Back to docs](mixed_type_cpp_docs.md)

### `long`

```

        // LongStrMixedType* long_mixed_str
        auto *long_mixed_str_ptr = (LongStrMixedType *)(&value);
```

[↑ Back to docs](mixed_type_cpp_docs.md)

### `long_mixed_str`

```

        // LongStrMixedType* long_mixed_str
        auto *long_mixed_str_ptr = (LongStrMixedType *)(&value);
```

[↑ Back to docs](mixed_type_cpp_docs.md)

### `long_mixed_str_ptr`

```
        // LongStrMixedType* long_mixed_str
        auto *long_mixed_str_ptr = (LongStrMixedType *)(&value);

```

[↑ Back to docs](mixed_type_cpp_docs.md)

### `long_str_mixed_ptr`

```
        case MixedValueType::kLongStr: {
            // LongStrMixedType *long_str_mixed_ptr;
            auto *long_str_mixed_ptr = (LongStrMixedType...
```

[↑ Back to docs](mixed_type_cpp_docs.md)

### `loop`

```

    // TODO: currently, we use for loop to store the tuple. In the future, we will use hash table
    const uint32_t entry_count = 2 * tuple_ptr->cou...
```

[↑ Back to docs](mixed_type_cpp_docs.md)


## M

### `MakeArray`

```

MixedType MixedType::MakeArray(uint16_t count) {
    ParserAssert(count != 0, "Can't create array with 0 capacity.");
```

[↑ Back to docs](mixed_type_cpp_docs.md)

### `MakeFloat`

```

MixedType MixedType::MakeFloat(double input) {
    MixedType value(MixedValueType::kFloat);
```

[↑ Back to docs](mixed_type_cpp_docs.md)

### `MakeInteger`

```
// static member method for non-nested data
MixedType MixedType::MakeInteger(int64_t input) {
    MixedType value(MixedValueType::kInteger);
```

[↑ Back to docs](mixed_type_cpp_docs.md)

### `MakeMissing`

```

MixedType MixedType::MakeMissing() {
    MixedType value(MixedValueType::kMissing);
```

[↑ Back to docs](mixed_type_cpp_docs.md)

### `MakeNull`

```

MixedType MixedType::MakeNull() {
    MixedType value(MixedValueType::kNull);
```

[↑ Back to docs](mixed_type_cpp_docs.md)

### `MakeString`

```

MixedType MixedType::MakeString(const std::string &str) {
    size_t str_len = str.size();
```

[↑ Back to docs](mixed_type_cpp_docs.md)

### `MakeTuple`

```

MixedType MixedType::MakeTuple(uint16_t count) {
    ParserAssert(count != 0, "Can't create tuple with 0 capacity.");
```

[↑ Back to docs](mixed_type_cpp_docs.md)

### `MixedArrayValue`

```

    auto *array_value_ptr = (MixedArrayValue *)(array_mixed_ptr->ptr);
    array_value_ptr->array[index] = value;
```

[↑ Back to docs](mixed_type_cpp_docs.md)

### `MixedTupleValue`

```

    auto *tuple_value_ptr = (MixedTupleValue *)(tuple_ptr->ptr);

```

[↑ Back to docs](mixed_type_cpp_docs.md)

### `MixedType`

```
// static member method for non-nested data
MixedType MixedType::MakeInteger(int64_t input) {
    MixedType value(MixedValueType::kInteger);
```

[↑ Back to docs](mixed_type_cpp_docs.md)

### `MixedValueType`

```
MixedType MixedType::MakeInteger(int64_t input) {
    MixedType value(MixedValueType::kInteger);
    IntegerMixedType *integer_mixed_ptr = (IntegerMix...
```

[↑ Back to docs](mixed_type_cpp_docs.md)

### `Move`

```

void MixedType::MoveIntoTuple(const std::string &key, MixedType &&value) {
    ParserAssert(this->type == MixedValueType::kTuple, "Not tuple type, ca...
```

[↑ Back to docs](mixed_type_cpp_docs.md)

### `MoveIntoArray`

```

void MixedType::MoveIntoArray(MixedType &&value, uint16_t index) {

```

[↑ Back to docs](mixed_type_cpp_docs.md)

### `MoveIntoTuple`

```

void MixedType::MoveIntoTuple(const std::string &key, MixedType &&value) {
    ParserAssert(this->type == MixedValueType::kTuple, "Not tuple type, ca...
```

[↑ Back to docs](mixed_type_cpp_docs.md)

### `may`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](mixed_type_cpp_docs.md)

### `member`

```

// static member method for non-nested data
MixedType MixedType::MakeInteger(int64_t input) {
```

[↑ Back to docs](mixed_type_cpp_docs.md)

### `memcmp`

```
                return false;
            return (memcmp(this_long_str->ptr, other_long_str->ptr, this_long_str->length) == 0);
        }
```

[↑ Back to docs](mixed_type_cpp_docs.md)

### `memcpy`

```
        auto *short_mixed_ptr = (ShortStrMixedType *)(&value);
        memcpy(short_mixed_ptr->ptr, str.c_str(), str_len);
        if (str_len < BaseM...
```

[↑ Back to docs](mixed_type_cpp_docs.md)

### `memset`

```
        if (str_len < BaseMixedType::SHORT_STR_LIMIT) {
            memset(short_mixed_ptr->ptr + str_len, 0, BaseMixedType::SHORT_STR_LIMIT - str_len...
```

[↑ Back to docs](mixed_type_cpp_docs.md)

### `method`

```

// static member method for non-nested data
MixedType MixedType::MakeInteger(int64_t input) {
```

[↑ Back to docs](mixed_type_cpp_docs.md)

### `mixed`

```

#include "mixed_type.h"
#include "mixed_array_value.h"
```

[↑ Back to docs](mixed_type_cpp_docs.md)

### `mixed_array_ptr`

```

    auto *mixed_array_ptr = (ArrayMixedType *)(&value);
    mixed_array_ptr->count = count;
```

[↑ Back to docs](mixed_type_cpp_docs.md)

### `mixed_array_value`

```
#include "mixed_type.h"
#include "mixed_array_value.h"
#include "mixed_tuple_value.h"
```

[↑ Back to docs](mixed_type_cpp_docs.md)

### `mixed_tuple_ptr`

```
    MixedType value(MixedValueType::kTuple);
    auto *mixed_tuple_ptr = (TupleMixedType *)(&value);
    mixed_tuple_ptr->count = count;
```

[↑ Back to docs](mixed_type_cpp_docs.md)

### `mixed_tuple_value`

```
#include "mixed_array_value.h"
#include "mixed_tuple_value.h"
#include "parser_assert.h"
```

[↑ Back to docs](mixed_type_cpp_docs.md)

### `mixed_type`

```

#include "mixed_type.h"
#include "mixed_array_value.h"
```

[↑ Back to docs](mixed_type_cpp_docs.md)


## N

### `Non`

```

// Non-static member method
MixedType::MixedType(const MixedType &other) { Copy(other, *this); }
```

[↑ Back to docs](mixed_type_cpp_docs.md)

### `Not`

```
void MixedType::CopyIntoTuple(const std::string &key, const MixedType &value) {
    ParserAssert(this->type == MixedValueType::kTuple, "Not tuple type...
```

[↑ Back to docs](mixed_type_cpp_docs.md)

### `namespace`

```

namespace infinity {

```

[↑ Back to docs](mixed_type_cpp_docs.md)

### `need`

```

    // FIXME: need nested type
    auto *array_mixed_ptr = (ArrayMixedType *)this;
```

[↑ Back to docs](mixed_type_cpp_docs.md)

### `nested`

```

// static member method for non-nested data
MixedType MixedType::MakeInteger(int64_t input) {
```

[↑ Back to docs](mixed_type_cpp_docs.md)

### `new`

```

        long_mixed_str_ptr->ptr = new char[str_len]{0};

```

[↑ Back to docs](mixed_type_cpp_docs.md)

### `noexcept`

```

MixedType::MixedType(MixedType &&other) noexcept { Move(std::forward<MixedType>(other), *this); }

```

[↑ Back to docs](mixed_type_cpp_docs.md)

### `non`

```

// static member method for non-nested data
MixedType MixedType::MakeInteger(int64_t input) {
```

[↑ Back to docs](mixed_type_cpp_docs.md)

### `not`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](mixed_type_cpp_docs.md)

### `nullptr`

```
            case MixedValueType::kInvalid: {
                return nullptr;
            }
```

[↑ Back to docs](mixed_type_cpp_docs.md)

### `numeric_limits`

```
            auto *other_float = (FloatMixedType *)(&other);
            return fabs(this_float->value - other_float->value) < std::numeric_limits<doub...
```

[↑ Back to docs](mixed_type_cpp_docs.md)


## O

### `obtain`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](mixed_type_cpp_docs.md)

### `only`

```

            // FIXME: current only loop to check the each entry are equivalent accordingly.
            for (uint16_t i = 0; i < this_tuple->count; +...
```

[↑ Back to docs](mixed_type_cpp_docs.md)

### `operator`

```

MixedType &MixedType::operator=(const MixedType &other) {
    if (this == &other)
```

[↑ Back to docs](mixed_type_cpp_docs.md)

### `org`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](mixed_type_cpp_docs.md)

### `other`

```
// Non-static member method
MixedType::MixedType(const MixedType &other) { Copy(other, *this); }

```

[↑ Back to docs](mixed_type_cpp_docs.md)

### `other_array`

```
            auto *this_array = (ArrayMixedType *)(this);
            auto *other_array = (ArrayMixedType *)(&other);
            if (this_array->count...
```

[↑ Back to docs](mixed_type_cpp_docs.md)

### `other_array_value`

```
            auto *this_array_value = (MixedArrayValue *)(this_array->ptr);
            auto *other_array_value = (MixedArrayValue *)(other_array->ptr)...
```

[↑ Back to docs](mixed_type_cpp_docs.md)

### `other_float`

```
            auto *this_float = (FloatMixedType *)(this);
            auto *other_float = (FloatMixedType *)(&other);
            return fabs(this_floa...
```

[↑ Back to docs](mixed_type_cpp_docs.md)

### `other_integer`

```
            auto *this_integer = (IntegerMixedType *)(this);
            auto *other_integer = (IntegerMixedType *)(&other);
            return this_i...
```

[↑ Back to docs](mixed_type_cpp_docs.md)

### `other_long_str`

```
            auto *this_long_str = (LongStrMixedType *)(this);
            auto *other_long_str = (LongStrMixedType *)(&other);
            if (this_lo...
```

[↑ Back to docs](mixed_type_cpp_docs.md)

### `other_short_str`

```
            auto *this_short_str = (ShortStrMixedType *)(this);
            auto *other_short_str = (ShortStrMixedType *)(&other);
            if (thi...
```

[↑ Back to docs](mixed_type_cpp_docs.md)

### `other_tuple`

```
            auto *this_tuple = (TupleMixedType *)(this);
            auto *other_tuple = (TupleMixedType *)(&other);
            if (this_tuple->count...
```

[↑ Back to docs](mixed_type_cpp_docs.md)

### `other_tuple_value`

```
            auto *this_tuple_value = (MixedTupleValue *)(this_tuple->ptr);
            auto *other_tuple_value = (MixedTupleValue *)(other_tuple->ptr)...
```

[↑ Back to docs](mixed_type_cpp_docs.md)


## P

### `PARESER_USE_STD_MODULE`

```

#ifndef PARESER_USE_STD_MODULE
#define PARESER_USE_STD_MODULE 1
```

[↑ Back to docs](mixed_type_cpp_docs.md)

### `Parent`

```

    // Parent ptr and count * sizeof(mixed tuple value: key + value)
    mixed_tuple_ptr->ptr = new char[count * BaseMixedType::TUPLE_SIZE * 2]{0};
```

[↑ Back to docs](mixed_type_cpp_docs.md)

### `ParserAssert`

```

        ParserAssert(str.size() <= 65535, "std::string length exceeds 65535.");
        long_mixed_str_ptr->length = static_cast<uint16_t>(str_len);
```

[↑ Back to docs](mixed_type_cpp_docs.md)

### `ParserError`

```
            default: {
                ParserError("Unexpected heterogeneous type");
            }
```

[↑ Back to docs](mixed_type_cpp_docs.md)

### `parser_assert`

```
#include "mixed_tuple_value.h"
#include "parser_assert.h"

```

[↑ Back to docs](mixed_type_cpp_docs.md)

### `permissions`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](mixed_type_cpp_docs.md)

### `position`

```
    // TODO: currently, we use for loop to store the tuple. In the future, we will use hash table
    const uint32_t entry_count = 2 * tuple_ptr->coun...
```

[↑ Back to docs](mixed_type_cpp_docs.md)

### `prefix`

```
        memcpy(long_mixed_str_ptr->ptr, str.c_str(), str_len);
        // Fill long string prefix
        memcpy(long_mixed_str_ptr->header, str.c_str...
```

[↑ Back to docs](mixed_type_cpp_docs.md)

### `ptr`

```
    MixedType value(MixedValueType::kInteger);
    IntegerMixedType *integer_mixed_ptr = (IntegerMixedType *)(&value);
    integer_mixed_ptr->value = ...
```

[↑ Back to docs](mixed_type_cpp_docs.md)


## R

### `Reset`

```
    MixedType &slot_ref = array_value_ptr->array[index];
    slot_ref.Reset();
    auto *integer_value_ptr = (IntegerMixedType *)(&slot_ref);
```

[↑ Back to docs](mixed_type_cpp_docs.md)

### `required`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](mixed_type_cpp_docs.md)

### `reserved`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](mixed_type_cpp_docs.md)

### `reset`

```
        if (long_mixed_str_ptr->type == MixedValueType::kLongStr) {
            // Not empty, reset exist value
            long_mixed_str_ptr->Reset(...
```

[↑ Back to docs](mixed_type_cpp_docs.md)

### `return`

```
    integer_mixed_ptr->value = input;
    return value;
}
```

[↑ Back to docs](mixed_type_cpp_docs.md)

### `rights`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](mixed_type_cpp_docs.md)


## S

### `SHORT_STR_LIMIT`

```
    size_t str_len = str.size();
    if (str_len <= BaseMixedType::SHORT_STR_LIMIT) {
        // Short str
```

[↑ Back to docs](mixed_type_cpp_docs.md)

### `See`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](mixed_type_cpp_docs.md)

### `Short`

```
    if (str_len <= BaseMixedType::SHORT_STR_LIMIT) {
        // Short str
        MixedType value(MixedValueType::kShortStr);
```

[↑ Back to docs](mixed_type_cpp_docs.md)

### `ShortStrMixedType`

```

        // ShortStrMixedType* short_mixed_ptr
        auto *short_mixed_ptr = (ShortStrMixedType *)(&value);
```

[↑ Back to docs](mixed_type_cpp_docs.md)

### `set`

```
        if (str_len < BaseMixedType::SHORT_STR_LIMIT) {
            memset(short_mixed_ptr->ptr + str_len, 0, BaseMixedType::SHORT_STR_LIMIT - str_len...
```

[↑ Back to docs](mixed_type_cpp_docs.md)

### `shallow`

```

            // For loop to deep copy every element into new tuple space. Using memcpy will lead to shallow copy.
            // memcpy(to_ptr->ptr, f...
```

[↑ Back to docs](mixed_type_cpp_docs.md)

### `short_mixed_ptr`

```

        // ShortStrMixedType* short_mixed_ptr
        auto *short_mixed_ptr = (ShortStrMixedType *)(&value);
```

[↑ Back to docs](mixed_type_cpp_docs.md)

### `size`

```
MixedType MixedType::MakeString(const std::string &str) {
    size_t str_len = str.size();
    if (str_len <= BaseMixedType::SHORT_STR_LIMIT) {
```

[↑ Back to docs](mixed_type_cpp_docs.md)

### `size_len`

```
            auto *to_ptr = (LongStrMixedType *)(&to);
            uint16_t size_len = from_ptr->length;

```

[↑ Back to docs](mixed_type_cpp_docs.md)

### `size_t`

```
MixedType MixedType::MakeString(const std::string &str) {
    size_t str_len = str.size();
    if (str_len <= BaseMixedType::SHORT_STR_LIMIT) {
```

[↑ Back to docs](mixed_type_cpp_docs.md)

### `sizeof`

```

    // Parent ptr and count * sizeof(mixed tuple value: key + value)
    mixed_tuple_ptr->ptr = new char[count * BaseMixedType::TUPLE_SIZE * 2]{0};
```

[↑ Back to docs](mixed_type_cpp_docs.md)

### `slot`

```
        if (key_ref.type == MixedValueType::kInvalid) {
            // Assign the input to the tuple slot
            key_ref = MakeString(key);
```

[↑ Back to docs](mixed_type_cpp_docs.md)

### `slot_ref`

```
    auto *array_value_ptr = (MixedArrayValue *)(array_mixed_ptr->ptr);
    MixedType &slot_ref = array_value_ptr->array[index];
    slot_ref.Reset();
```

[↑ Back to docs](mixed_type_cpp_docs.md)

### `software`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](mixed_type_cpp_docs.md)

### `source_array_value_ptr`

```
            MixedArrayValue *target_array_value_ptr = (MixedArrayValue *)(to_ptr->ptr);
            MixedArrayValue *source_array_value_ptr = (MixedAr...
```

[↑ Back to docs](mixed_type_cpp_docs.md)

### `source_tuple_value_ptr`

```
            MixedTupleValue *target_tuple_value_ptr = (MixedTupleValue *)(to_ptr->ptr);
            MixedTupleValue *source_tuple_value_ptr = (MixedTu...
```

[↑ Back to docs](mixed_type_cpp_docs.md)

### `space`

```

namespace infinity {

```

[↑ Back to docs](mixed_type_cpp_docs.md)

### `specific`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](mixed_type_cpp_docs.md)

### `static`

```

// static member method for non-nested data
MixedType MixedType::MakeInteger(int64_t input) {
```

[↑ Back to docs](mixed_type_cpp_docs.md)

### `static_cast`

```
        }
        short_mixed_ptr->length = static_cast<int8_t>(str_len);
        return value;
```

[↑ Back to docs](mixed_type_cpp_docs.md)

### `std`

```
#define PARESER_USE_STD_MODULE 1
import std.compat;
#endif
```

[↑ Back to docs](mixed_type_cpp_docs.md)

### `store`

```

    // TODO: currently, we use for loop to store the tuple. In the future, we will use hash table
    const uint32_t entry_count = 2 * tuple_ptr->cou...
```

[↑ Back to docs](mixed_type_cpp_docs.md)

### `str`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](mixed_type_cpp_docs.md)

### `str_len`

```
MixedType MixedType::MakeString(const std::string &str) {
    size_t str_len = str.size();
    if (str_len <= BaseMixedType::SHORT_STR_LIMIT) {
```

[↑ Back to docs](mixed_type_cpp_docs.md)

### `string`

```

MixedType MixedType::MakeString(const std::string &str) {
    size_t str_len = str.size();
```

[↑ Back to docs](mixed_type_cpp_docs.md)

### `switch`

```
        MixedType &value_ref = tuple_value_ptr->array[i + 1];
        switch (key_ref.type) {
            case MixedValueType::kInvalid: {
```

[↑ Back to docs](mixed_type_cpp_docs.md)


## T

### `TODO`

```

    // TODO: currently, we use for loop to store the tuple. In the future, we will use hash table
    const uint32_t entry_count = 2 * tuple_ptr->cou...
```

[↑ Back to docs](mixed_type_cpp_docs.md)

### `TUPLE_SIZE`

```
    // Parent ptr and count * sizeof(mixed tuple value: key + value)
    mixed_tuple_ptr->ptr = new char[count * BaseMixedType::TUPLE_SIZE * 2]{0};

```

[↑ Back to docs](mixed_type_cpp_docs.md)

### `The`

```
    auto *tuple_ptr = (TupleMixedType *)(this);
    ParserAssert(tuple_ptr->count > 0, "The tuple isn't initialized");

```

[↑ Back to docs](mixed_type_cpp_docs.md)

### `Tuple`

```

MixedType MixedType::MakeTuple(uint16_t count) {
    ParserAssert(count != 0, "Can't create tuple with 0 capacity.");
```

[↑ Back to docs](mixed_type_cpp_docs.md)

### `TupleMixedType`

```
    MixedType value(MixedValueType::kTuple);
    auto *mixed_tuple_ptr = (TupleMixedType *)(&value);
    mixed_tuple_ptr->count = count;
```

[↑ Back to docs](mixed_type_cpp_docs.md)

### `table`

```

    // TODO: currently, we use for loop to store the tuple. In the future, we will use hash table
    const uint32_t entry_count = 2 * tuple_ptr->cou...
```

[↑ Back to docs](mixed_type_cpp_docs.md)

### `target_array_value_ptr`

```
            // memcpy(to_ptr->ptr, from_ptr->ptr, from_ptr->count * BaseMixedType::ELEMENT_SIZE);
            MixedArrayValue *target_array_value_ptr ...
```

[↑ Back to docs](mixed_type_cpp_docs.md)

### `target_tuple_value_ptr`

```

            MixedTupleValue *target_tuple_value_ptr = (MixedTupleValue *)(to_ptr->ptr);
            MixedTupleValue *source_tuple_value_ptr = (MixedT...
```

[↑ Back to docs](mixed_type_cpp_docs.md)

### `the`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](mixed_type_cpp_docs.md)

### `this`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](mixed_type_cpp_docs.md)

### `this_array`

```
        case MixedValueType::kArray: {
            auto *this_array = (ArrayMixedType *)(this);
            auto *other_array = (ArrayMixedType *)(&ot...
```

[↑ Back to docs](mixed_type_cpp_docs.md)

### `this_array_value`

```
                return false;
            auto *this_array_value = (MixedArrayValue *)(this_array->ptr);
            auto *other_array_value = (MixedA...
```

[↑ Back to docs](mixed_type_cpp_docs.md)

### `this_float`

```
        case MixedValueType::kFloat: {
            auto *this_float = (FloatMixedType *)(this);
            auto *other_float = (FloatMixedType *)(&ot...
```

[↑ Back to docs](mixed_type_cpp_docs.md)

### `this_integer`

```
        case MixedValueType::kInteger: {
            auto *this_integer = (IntegerMixedType *)(this);
            auto *other_integer = (IntegerMixedT...
```

[↑ Back to docs](mixed_type_cpp_docs.md)

### `this_long_str`

```
        case MixedValueType::kLongStr: {
            auto *this_long_str = (LongStrMixedType *)(this);
            auto *other_long_str = (LongStrMixe...
```

[↑ Back to docs](mixed_type_cpp_docs.md)

### `this_short_str`

```
        case MixedValueType::kShortStr: {
            auto *this_short_str = (ShortStrMixedType *)(this);
            auto *other_short_str = (ShortSt...
```

[↑ Back to docs](mixed_type_cpp_docs.md)

### `this_tuple`

```
        case MixedValueType::kTuple: {
            auto *this_tuple = (TupleMixedType *)(this);
            auto *other_tuple = (TupleMixedType *)(&ot...
```

[↑ Back to docs](mixed_type_cpp_docs.md)

### `this_tuple_value`

```
                return false;
            auto *this_tuple_value = (MixedTupleValue *)(this_tuple->ptr);
            auto *other_tuple_value = (MixedT...
```

[↑ Back to docs](mixed_type_cpp_docs.md)

### `to_ptr`

```
            auto *from_ptr = (LongStrMixedType *)(&from);
            auto *to_ptr = (LongStrMixedType *)(&to);
            uint16_t size_len = from_p...
```

[↑ Back to docs](mixed_type_cpp_docs.md)

### `true`

```
    if (this == &other)
        return true;
    if (this->type != other.type)
```

[↑ Back to docs](mixed_type_cpp_docs.md)

### `tuple`

```
#include "mixed_array_value.h"
#include "mixed_tuple_value.h"
#include "parser_assert.h"
```

[↑ Back to docs](mixed_type_cpp_docs.md)

### `tuple_memory_size`

```

            const uint32_t tuple_memory_size = from_ptr->count * BaseMixedType::TUPLE_SIZE;

```

[↑ Back to docs](mixed_type_cpp_docs.md)

### `tuple_mixed_ptr`

```
        case MixedValueType::kTuple: {
            // TupleMixedType *tuple_mixed_ptr;
            auto *tuple_mixed_ptr = (TupleMixedType *)this;
```

[↑ Back to docs](mixed_type_cpp_docs.md)

### `tuple_ptr`

```
    MixedType value(MixedValueType::kTuple);
    auto *mixed_tuple_ptr = (TupleMixedType *)(&value);
    mixed_tuple_ptr->count = count;
```

[↑ Back to docs](mixed_type_cpp_docs.md)

### `tuple_value_ptr`

```

    auto *tuple_value_ptr = (MixedTupleValue *)(tuple_ptr->ptr);

```

[↑ Back to docs](mixed_type_cpp_docs.md)

### `two`

```
    // TODO: currently, we use for loop to store the tuple. In the future, we will use hash table
    const uint32_t entry_count = 2 * tuple_ptr->coun...
```

[↑ Back to docs](mixed_type_cpp_docs.md)

### `type`

```

#include "mixed_type.h"
#include "mixed_array_value.h"
```

[↑ Back to docs](mixed_type_cpp_docs.md)


## U

### `Unexpected`

```
            default: {
                ParserError("Unexpected heterogeneous type");
            }
```

[↑ Back to docs](mixed_type_cpp_docs.md)

### `Unknown`

```

    ParserError("Unknown heterogeneous type.");
    return false;
```

[↑ Back to docs](mixed_type_cpp_docs.md)

### `Unless`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](mixed_type_cpp_docs.md)

### `Using`

```

            // For loop to deep copy every element into new tuple space. Using memcpy will lead to shallow copy.
            // memcpy(to_ptr->ptr, f...
```

[↑ Back to docs](mixed_type_cpp_docs.md)

### `uint16_t`

```
        ParserAssert(str.size() <= 65535, "std::string length exceeds 65535.");
        long_mixed_str_ptr->length = static_cast<uint16_t>(str_len);

```

[↑ Back to docs](mixed_type_cpp_docs.md)

### `uint32_t`

```
    // TODO: currently, we use for loop to store the tuple. In the future, we will use hash table
    const uint32_t entry_count = 2 * tuple_ptr->coun...
```

[↑ Back to docs](mixed_type_cpp_docs.md)

### `under`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](mixed_type_cpp_docs.md)

### `use`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](mixed_type_cpp_docs.md)

### `used`

```
            if (key_ptr->Equal(key_str)) {
                ParserError("Key: " + key_str + " was already used before.");
            }
```

[↑ Back to docs](mixed_type_cpp_docs.md)


## V

### `Version`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](mixed_type_cpp_docs.md)

### `value`

```
#include "mixed_type.h"
#include "mixed_array_value.h"
#include "mixed_tuple_value.h"
```

[↑ Back to docs](mixed_type_cpp_docs.md)

### `value_ref`

```
        MixedType &key_ref = tuple_value_ptr->array[i];
        MixedType &value_ref = tuple_value_ptr->array[i + 1];
        if (key_ref.type == Mixe...
```

[↑ Back to docs](mixed_type_cpp_docs.md)

### `void`

```

void MixedType::CopyIntoTuple(const std::string &key, const MixedType &value) {
    ParserAssert(this->type == MixedValueType::kTuple, "Not tuple typ...
```

[↑ Back to docs](mixed_type_cpp_docs.md)


## W

### `WARRANTIES`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](mixed_type_cpp_docs.md)

### `WITHOUT`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](mixed_type_cpp_docs.md)

### `was`

```
            if (key_ptr->Equal(key_str)) {
                ParserError("Key: " + key_str + " was already used before.");
            }
```

[↑ Back to docs](mixed_type_cpp_docs.md)

### `will`

```

    // TODO: currently, we use for loop to store the tuple. In the future, we will use hash table
    const uint32_t entry_count = 2 * tuple_ptr->cou...
```

[↑ Back to docs](mixed_type_cpp_docs.md)

### `with`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](mixed_type_cpp_docs.md)

### `writing`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](mixed_type_cpp_docs.md)

### `www`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](mixed_type_cpp_docs.md)


## Y

### `You`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](mixed_type_cpp_docs.md)

### `you`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](mixed_type_cpp_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
