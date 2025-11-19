# Keywords Index: mixed_type.h

**Source:** `src/parser/type/heterogenous/mixed_type.h`
**Total Keywords:** 176

---


## A

### `ANY`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](mixed_type_h_docs.md)

### `ARRAY`

```
            case MixedValueType::kArray:
                return "[ARRAY]";
            case MixedValueType::kTuple:
```

[↑ Back to docs](mixed_type_h_docs.md)

### `All`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](mixed_type_h_docs.md)

### `Apache`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](mixed_type_h_docs.md)

### `Array`

```

    static MixedType MakeArray(uint16_t count);

```

[↑ Back to docs](mixed_type_h_docs.md)

### `agreed`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](mixed_type_h_docs.md)

### `all`

```
        // This is a simplified implementation for MixedType
        // A full implementation would need to handle all the different value types
     ...
```

[↑ Back to docs](mixed_type_h_docs.md)

### `and`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](mixed_type_h_docs.md)

### `apache`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](mixed_type_h_docs.md)

### `applicable`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](mixed_type_h_docs.md)

### `array_mixed_type`

```

#include "array_mixed_type.h"
#include "base_mixed_type.h"
```

[↑ Back to docs](mixed_type_h_docs.md)

### `auto`

```
            case MixedValueType::kInteger: {
                const auto *int_type = reinterpret_cast<const IntegerMixedType *>(this);
                ...
```

[↑ Back to docs](mixed_type_h_docs.md)


## B

### `BASIS`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](mixed_type_h_docs.md)

### `BaseMixedType`

```
// Not nested data type
struct __attribute__((packed)) MixedType : public BaseMixedType {

```

[↑ Back to docs](mixed_type_h_docs.md)

### `base_mixed_type`

```
#include "array_mixed_type.h"
#include "base_mixed_type.h"
#include "float_mixed_type.h"
```

[↑ Back to docs](mixed_type_h_docs.md)

### `bool`

```

    bool operator==(const MixedType &other) const;

```

[↑ Back to docs](mixed_type_h_docs.md)


## C

### `CONDITIONS`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](mixed_type_h_docs.md)

### `CheckKeyConflict`

```
private:
    static void CheckKeyConflict(MixedType &key_ref, const std::string &key_str);

```

[↑ Back to docs](mixed_type_h_docs.md)

### `Copy`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](mixed_type_h_docs.md)

### `CopyIntoArray`

```
public:
    void CopyIntoArray(const MixedType &value, uint16_t index);

```

[↑ Back to docs](mixed_type_h_docs.md)

### `CopyIntoTuple`

```
public:
    void CopyIntoTuple(const std::string &key, const MixedType &value);

```

[↑ Back to docs](mixed_type_h_docs.md)

### `Copyright`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](mixed_type_h_docs.md)

### `case`

```
        switch (type) {
            case MixedValueType::kInteger: {
                const auto *int_type = reinterpret_cast<const IntegerMixedType *>...
```

[↑ Back to docs](mixed_type_h_docs.md)

### `char`

```
public:
    char ptr[ELEMENT_SIZE - 1]{};

```

[↑ Back to docs](mixed_type_h_docs.md)

### `compliance`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](mixed_type_h_docs.md)

### `const`

```

    static MixedType MakeString(const std::string &str);

```

[↑ Back to docs](mixed_type_h_docs.md)

### `copy`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](mixed_type_h_docs.md)

### `count`

```

    static MixedType MakeTuple(uint16_t count);

```

[↑ Back to docs](mixed_type_h_docs.md)

### `cstdint`

```
#include "tuple_mixed_type.h"
#include <cstdint>

```

[↑ Back to docs](mixed_type_h_docs.md)


## D

### `data`

```

// Not nested data type
struct __attribute__((packed)) MixedType : public BaseMixedType {
```

[↑ Back to docs](mixed_type_h_docs.md)

### `data_type`

```

    explicit inline MixedType(MixedValueType data_type) : BaseMixedType(data_type) {}

```

[↑ Back to docs](mixed_type_h_docs.md)

### `default`

```
public:
    MixedType() = default;

```

[↑ Back to docs](mixed_type_h_docs.md)

### `different`

```
        // This is a simplified implementation for MixedType
        // A full implementation would need to handle all the different value types
     ...
```

[↑ Back to docs](mixed_type_h_docs.md)

### `distributed`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](mixed_type_h_docs.md)

### `double`

```

    static MixedType MakeFloat(double value);

```

[↑ Back to docs](mixed_type_h_docs.md)


## E

### `ELEMENT_SIZE`

```
public:
    char ptr[ELEMENT_SIZE - 1]{};

```

[↑ Back to docs](mixed_type_h_docs.md)

### `either`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](mixed_type_h_docs.md)

### `except`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](mixed_type_h_docs.md)

### `explicit`

```

    explicit inline MixedType(MixedValueType data_type) : BaseMixedType(data_type) {}

```

[↑ Back to docs](mixed_type_h_docs.md)

### `express`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](mixed_type_h_docs.md)


## F

### `FloatMixedType`

```
            case MixedValueType::kFloat: {
                const auto *float_type = reinterpret_cast<const FloatMixedType *>(this);
                re...
```

[↑ Back to docs](mixed_type_h_docs.md)

### `false`

```

    void Reset(bool in_constructor = false);

```

[↑ Back to docs](mixed_type_h_docs.md)

### `file`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](mixed_type_h_docs.md)

### `float_mixed_type`

```
#include "base_mixed_type.h"
#include "float_mixed_type.h"
#include "integer_mixed_type.h"
```

[↑ Back to docs](mixed_type_h_docs.md)

### `float_type`

```
            case MixedValueType::kFloat: {
                const auto *float_type = reinterpret_cast<const FloatMixedType *>(this);
                re...
```

[↑ Back to docs](mixed_type_h_docs.md)

### `for`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](mixed_type_h_docs.md)

### `from`

```
private:
    static void Copy(const MixedType &from, MixedType &to);

```

[↑ Back to docs](mixed_type_h_docs.md)

### `full`

```
        // This is a simplified implementation for MixedType
        // A full implementation would need to handle all the different value types
     ...
```

[↑ Back to docs](mixed_type_h_docs.md)


## G

### `GetByIndex`

```

    MixedType *GetByIndex(uint16_t) const;

```

[↑ Back to docs](mixed_type_h_docs.md)

### `GetFromTuple`

```

    MixedType *GetFromTuple(const std::string &key) const;

```

[↑ Back to docs](mixed_type_h_docs.md)

### `governing`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](mixed_type_h_docs.md)


## H

### `handle`

```
        // This is a simplified implementation for MixedType
        // A full implementation would need to handle all the different value types
     ...
```

[↑ Back to docs](mixed_type_h_docs.md)

### `https`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](mixed_type_h_docs.md)


## I

### `Inc`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](mixed_type_h_docs.md)

### `InfiniFlow`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](mixed_type_h_docs.md)

### `InsertFloatIntoArray`

```

    void InsertFloatIntoArray(double value, uint16_t index);

```

[↑ Back to docs](mixed_type_h_docs.md)

### `InsertFloatIntoTuple`

```

    void InsertFloatIntoTuple(const std::string &key, double value);

```

[↑ Back to docs](mixed_type_h_docs.md)

### `InsertIntegerIntoArray`

```

    void InsertIntegerIntoArray(int64_t value, uint16_t index);

```

[↑ Back to docs](mixed_type_h_docs.md)

### `InsertIntegerIntoTuple`

```

    void InsertIntegerIntoTuple(const std::string &key, int64_t value);

```

[↑ Back to docs](mixed_type_h_docs.md)

### `InsertNullIntoArray`

```

    void InsertNullIntoArray(uint16_t index);

```

[↑ Back to docs](mixed_type_h_docs.md)

### `InsertNullIntoTuple`

```

    void InsertNullIntoTuple(const std::string &key);

```

[↑ Back to docs](mixed_type_h_docs.md)

### `InsertStringIntoArray`

```

    void InsertStringIntoArray(const std::string &value, uint16_t index);

```

[↑ Back to docs](mixed_type_h_docs.md)

### `InsertStringIntoTuple`

```

    void InsertStringIntoTuple(const std::string &key, const std::string &value);

```

[↑ Back to docs](mixed_type_h_docs.md)

### `IntegerMixedType`

```
            case MixedValueType::kInteger: {
                const auto *int_type = reinterpret_cast<const IntegerMixedType *>(this);
                ...
```

[↑ Back to docs](mixed_type_h_docs.md)

### `implementation`

```
    [[nodiscard]] inline std::string ToString() const {
        // This is a simplified implementation for MixedType
        // A full implementation ...
```

[↑ Back to docs](mixed_type_h_docs.md)

### `implied`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](mixed_type_h_docs.md)

### `in_constructor`

```

    void Reset(bool in_constructor = false);

```

[↑ Back to docs](mixed_type_h_docs.md)

### `include`

```

#include "array_mixed_type.h"
#include "base_mixed_type.h"
```

[↑ Back to docs](mixed_type_h_docs.md)

### `index`

```
public:
    void CopyIntoArray(const MixedType &value, uint16_t index);

```

[↑ Back to docs](mixed_type_h_docs.md)

### `infinity`

```

namespace infinity {

```

[↑ Back to docs](mixed_type_h_docs.md)

### `inline`

```

    explicit inline MixedType(MixedValueType data_type) : BaseMixedType(data_type) {}

```

[↑ Back to docs](mixed_type_h_docs.md)

### `int64_t`

```
public:
    static MixedType MakeInteger(int64_t value);

```

[↑ Back to docs](mixed_type_h_docs.md)

### `int_type`

```
            case MixedValueType::kInteger: {
                const auto *int_type = reinterpret_cast<const IntegerMixedType *>(this);
                ...
```

[↑ Back to docs](mixed_type_h_docs.md)

### `integer_mixed_type`

```
#include "float_mixed_type.h"
#include "integer_mixed_type.h"
#include "long_string_mixed_type.h"
```

[↑ Back to docs](mixed_type_h_docs.md)


## K

### `KIND`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](mixed_type_h_docs.md)

### `key`

```
public:
    void CopyIntoTuple(const std::string &key, const MixedType &value);

```

[↑ Back to docs](mixed_type_h_docs.md)

### `key_ref`

```
private:
    static void CheckKeyConflict(MixedType &key_ref, const std::string &key_str);

```

[↑ Back to docs](mixed_type_h_docs.md)

### `key_str`

```
private:
    static void CheckKeyConflict(MixedType &key_ref, const std::string &key_str);

```

[↑ Back to docs](mixed_type_h_docs.md)


## L

### `LICENSE`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](mixed_type_h_docs.md)

### `License`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](mixed_type_h_docs.md)

### `Licensed`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](mixed_type_h_docs.md)

### `LongStrMixedType`

```
            case MixedValueType::kLongStr: {
                const auto *str_type = reinterpret_cast<const LongStrMixedType *>(this);
                ...
```

[↑ Back to docs](mixed_type_h_docs.md)

### `language`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](mixed_type_h_docs.md)

### `law`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](mixed_type_h_docs.md)

### `length`

```
                const auto *str_type = reinterpret_cast<const ShortStrMixedType *>(this);
                return std::string(str_type->ptr, str_type->...
```

[↑ Back to docs](mixed_type_h_docs.md)

### `licenses`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](mixed_type_h_docs.md)

### `limitations`

```
// See the License for the specific language governing permissions and
// limitations under the License.

```

[↑ Back to docs](mixed_type_h_docs.md)

### `long_string_mixed_type`

```
#include "integer_mixed_type.h"
#include "long_string_mixed_type.h"
#include "missing_mixed_type.h"
```

[↑ Back to docs](mixed_type_h_docs.md)


## M

### `MISSING`

```
            case MixedValueType::kMissing:
                return "MISSING";
            case MixedValueType::kArray:
```

[↑ Back to docs](mixed_type_h_docs.md)

### `MakeArray`

```

    static MixedType MakeArray(uint16_t count);

```

[↑ Back to docs](mixed_type_h_docs.md)

### `MakeFloat`

```

    static MixedType MakeFloat(double value);

```

[↑ Back to docs](mixed_type_h_docs.md)

### `MakeInteger`

```
public:
    static MixedType MakeInteger(int64_t value);

```

[↑ Back to docs](mixed_type_h_docs.md)

### `MakeMissing`

```

    static MixedType MakeMissing();

```

[↑ Back to docs](mixed_type_h_docs.md)

### `MakeNull`

```

    static MixedType MakeNull();

```

[↑ Back to docs](mixed_type_h_docs.md)

### `MakeString`

```

    static MixedType MakeString(const std::string &str);

```

[↑ Back to docs](mixed_type_h_docs.md)

### `MakeTuple`

```

    static MixedType MakeTuple(uint16_t count);

```

[↑ Back to docs](mixed_type_h_docs.md)

### `MixedType`

```
// Not nested data type
struct __attribute__((packed)) MixedType : public BaseMixedType {

```

[↑ Back to docs](mixed_type_h_docs.md)

### `MixedValueType`

```

    explicit inline MixedType(MixedValueType data_type) : BaseMixedType(data_type) {}

```

[↑ Back to docs](mixed_type_h_docs.md)

### `Move`

```

    void MoveIntoTuple(const std::string &key, MixedType &&value);

```

[↑ Back to docs](mixed_type_h_docs.md)

### `MoveIntoArray`

```

    void MoveIntoArray(MixedType &&value, uint16_t index);

```

[↑ Back to docs](mixed_type_h_docs.md)

### `MoveIntoTuple`

```

    void MoveIntoTuple(const std::string &key, MixedType &&value);

```

[↑ Back to docs](mixed_type_h_docs.md)

### `may`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](mixed_type_h_docs.md)

### `member`

```

    // non-static member variable
public:
```

[↑ Back to docs](mixed_type_h_docs.md)

### `method`

```

    // Tuple related method
public:
```

[↑ Back to docs](mixed_type_h_docs.md)

### `missing_mixed_type`

```
#include "long_string_mixed_type.h"
#include "missing_mixed_type.h"
#include "mixed_value_type.h"
```

[↑ Back to docs](mixed_type_h_docs.md)

### `mixed_value_type`

```
#include "missing_mixed_type.h"
#include "mixed_value_type.h"
#include "null_mixed_type.h"
```

[↑ Back to docs](mixed_type_h_docs.md)


## N

### `NULL`

```
            case MixedValueType::kNull:
                return "NULL";
            case MixedValueType::kMissing:
```

[↑ Back to docs](mixed_type_h_docs.md)

### `Not`

```

// Not nested data type
struct __attribute__((packed)) MixedType : public BaseMixedType {
```

[↑ Back to docs](mixed_type_h_docs.md)

### `namespace`

```

namespace infinity {

```

[↑ Back to docs](mixed_type_h_docs.md)

### `need`

```
        // This is a simplified implementation for MixedType
        // A full implementation would need to handle all the different value types
     ...
```

[↑ Back to docs](mixed_type_h_docs.md)

### `nested`

```

// Not nested data type
struct __attribute__((packed)) MixedType : public BaseMixedType {
```

[↑ Back to docs](mixed_type_h_docs.md)

### `nodiscard`

```

    [[nodiscard]] inline std::string ToString() const {
        // This is a simplified implementation for MixedType
```

[↑ Back to docs](mixed_type_h_docs.md)

### `noexcept`

```

    MixedType(MixedType &&other) noexcept;

```

[↑ Back to docs](mixed_type_h_docs.md)

### `non`

```

    // non-static member variable
public:
```

[↑ Back to docs](mixed_type_h_docs.md)

### `not`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](mixed_type_h_docs.md)

### `null_mixed_type`

```
#include "mixed_value_type.h"
#include "null_mixed_type.h"
#include "parser_assert.h"
```

[↑ Back to docs](mixed_type_h_docs.md)


## O

### `obtain`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](mixed_type_h_docs.md)

### `once`

```

#pragma once

```

[↑ Back to docs](mixed_type_h_docs.md)

### `operator`

```

    MixedType &operator=(const MixedType &other);

```

[↑ Back to docs](mixed_type_h_docs.md)

### `org`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](mixed_type_h_docs.md)

### `other`

```

    MixedType(const MixedType &other);

```

[↑ Back to docs](mixed_type_h_docs.md)


## P

### `packed`

```
// Not nested data type
struct __attribute__((packed)) MixedType : public BaseMixedType {

```

[↑ Back to docs](mixed_type_h_docs.md)

### `parser_assert`

```
#include "null_mixed_type.h"
#include "parser_assert.h"
#include "short_string_mixed_type.h"
```

[↑ Back to docs](mixed_type_h_docs.md)

### `permissions`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](mixed_type_h_docs.md)

### `pragma`

```

#pragma once

```

[↑ Back to docs](mixed_type_h_docs.md)

### `private`

```

private:
    static void CheckKeyConflict(MixedType &key_ref, const std::string &key_str);
```

[↑ Back to docs](mixed_type_h_docs.md)

### `ptr`

```
public:
    char ptr[ELEMENT_SIZE - 1]{};

```

[↑ Back to docs](mixed_type_h_docs.md)

### `public`

```
// Not nested data type
struct __attribute__((packed)) MixedType : public BaseMixedType {

```

[↑ Back to docs](mixed_type_h_docs.md)


## R

### `Reset`

```

    inline ~MixedType() { Reset(); }

```

[↑ Back to docs](mixed_type_h_docs.md)

### `reinterpret_cast`

```
            case MixedValueType::kInteger: {
                const auto *int_type = reinterpret_cast<const IntegerMixedType *>(this);
                ...
```

[↑ Back to docs](mixed_type_h_docs.md)

### `related`

```

    // Tuple related method
public:
```

[↑ Back to docs](mixed_type_h_docs.md)

### `required`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](mixed_type_h_docs.md)

### `reserved`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](mixed_type_h_docs.md)

### `return`

```

    inline bool operator!=(const MixedType &other) const { return !operator==(other); }

```

[↑ Back to docs](mixed_type_h_docs.md)

### `rights`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](mixed_type_h_docs.md)


## S

### `See`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](mixed_type_h_docs.md)

### `ShortStrMixedType`

```
            case MixedValueType::kShortStr: {
                const auto *str_type = reinterpret_cast<const ShortStrMixedType *>(this);
              ...
```

[↑ Back to docs](mixed_type_h_docs.md)

### `short_string_mixed_type`

```
#include "parser_assert.h"
#include "short_string_mixed_type.h"
#include "tuple_mixed_type.h"
```

[↑ Back to docs](mixed_type_h_docs.md)

### `simplified`

```
    [[nodiscard]] inline std::string ToString() const {
        // This is a simplified implementation for MixedType
        // A full implementation ...
```

[↑ Back to docs](mixed_type_h_docs.md)

### `software`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](mixed_type_h_docs.md)

### `specific`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](mixed_type_h_docs.md)

### `static`

```

    // non-static member variable
public:
```

[↑ Back to docs](mixed_type_h_docs.md)

### `std`

```
#include "tuple_mixed_type.h"
#include <cstdint>

```

[↑ Back to docs](mixed_type_h_docs.md)

### `str`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](mixed_type_h_docs.md)

### `str_type`

```
            case MixedValueType::kShortStr: {
                const auto *str_type = reinterpret_cast<const ShortStrMixedType *>(this);
              ...
```

[↑ Back to docs](mixed_type_h_docs.md)

### `string`

```
#include "integer_mixed_type.h"
#include "long_string_mixed_type.h"
#include "missing_mixed_type.h"
```

[↑ Back to docs](mixed_type_h_docs.md)

### `struct`

```
// Not nested data type
struct __attribute__((packed)) MixedType : public BaseMixedType {

```

[↑ Back to docs](mixed_type_h_docs.md)

### `switch`

```
        // A full implementation would need to handle all the different value types
        switch (type) {
            case MixedValueType::kInteger:...
```

[↑ Back to docs](mixed_type_h_docs.md)


## T

### `TUPLE`

```
            case MixedValueType::kTuple:
                return "(TUPLE)";
            default:
```

[↑ Back to docs](mixed_type_h_docs.md)

### `This`

```
    [[nodiscard]] inline std::string ToString() const {
        // This is a simplified implementation for MixedType
        // A full implementation ...
```

[↑ Back to docs](mixed_type_h_docs.md)

### `ToString`

```

    [[nodiscard]] inline std::string ToString() const {
        // This is a simplified implementation for MixedType
```

[↑ Back to docs](mixed_type_h_docs.md)

### `Tuple`

```

    static MixedType MakeTuple(uint16_t count);

```

[↑ Back to docs](mixed_type_h_docs.md)

### `the`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](mixed_type_h_docs.md)

### `this`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](mixed_type_h_docs.md)

### `to_string`

```
                const auto *int_type = reinterpret_cast<const IntegerMixedType *>(this);
                return std::to_string(int_type->value);
     ...
```

[↑ Back to docs](mixed_type_h_docs.md)

### `tuple_mixed_type`

```
#include "short_string_mixed_type.h"
#include "tuple_mixed_type.h"
#include <cstdint>
```

[↑ Back to docs](mixed_type_h_docs.md)

### `type`

```

#include "array_mixed_type.h"
#include "base_mixed_type.h"
```

[↑ Back to docs](mixed_type_h_docs.md)

### `types`

```
        // This is a simplified implementation for MixedType
        // A full implementation would need to handle all the different value types
     ...
```

[↑ Back to docs](mixed_type_h_docs.md)


## U

### `UNKNOWN`

```
            default:
                return "UNKNOWN";
        }
```

[↑ Back to docs](mixed_type_h_docs.md)

### `Unless`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](mixed_type_h_docs.md)

### `uint16_t`

```

    static MixedType MakeTuple(uint16_t count);

```

[↑ Back to docs](mixed_type_h_docs.md)

### `under`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](mixed_type_h_docs.md)

### `use`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](mixed_type_h_docs.md)


## V

### `Version`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](mixed_type_h_docs.md)

### `value`

```
#include "missing_mixed_type.h"
#include "mixed_value_type.h"
#include "null_mixed_type.h"
```

[↑ Back to docs](mixed_type_h_docs.md)

### `variable`

```

    // non-static member variable
public:
```

[↑ Back to docs](mixed_type_h_docs.md)

### `void`

```
public:
    void CopyIntoTuple(const std::string &key, const MixedType &value);

```

[↑ Back to docs](mixed_type_h_docs.md)


## W

### `WARRANTIES`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](mixed_type_h_docs.md)

### `WITHOUT`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](mixed_type_h_docs.md)

### `with`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](mixed_type_h_docs.md)

### `would`

```
        // This is a simplified implementation for MixedType
        // A full implementation would need to handle all the different value types
     ...
```

[↑ Back to docs](mixed_type_h_docs.md)

### `writing`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](mixed_type_h_docs.md)

### `www`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](mixed_type_h_docs.md)


## Y

### `You`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](mixed_type_h_docs.md)

### `you`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](mixed_type_h_docs.md)


## _

### `__attribute__`

```
// Not nested data type
struct __attribute__((packed)) MixedType : public BaseMixedType {

```

[↑ Back to docs](mixed_type_h_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
