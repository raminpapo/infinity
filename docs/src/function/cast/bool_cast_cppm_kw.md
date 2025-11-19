# Keywords Index: bool_cast.cppm

**Source:** `src/function/cast/bool_cast.cppm`
**Total Keywords:** 130

---


## A

### `ANY`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](bool_cast_cppm_docs.md)

### `All`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](bool_cast_cppm_docs.md)

### `Apache`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](bool_cast_cppm_docs.md)

### `agreed`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](bool_cast_cppm_docs.md)

### `and`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](bool_cast_cppm_docs.md)

### `apache`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](bool_cast_cppm_docs.md)

### `applicable`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](bool_cast_cppm_docs.md)


## B

### `BASIS`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](bool_cast_cppm_docs.md)

### `BindBoolCast`

```

export inline BoundCastFunc BindBoolCast(const DataType &source, const DataType &target) {
    if (source.type() != LogicalType::kBoolean) {
```

[↑ Back to docs](bool_cast_cppm_docs.md)

### `Boolean`

```

export struct TryCastBoolean {
    template <typename SourceType, typename TargetType>
```

[↑ Back to docs](bool_cast_cppm_docs.md)

### `BooleanT`

```

// Cast BooleanT to other VarcharT type
// template <>
```

[↑ Back to docs](bool_cast_cppm_docs.md)

### `BoundCastFunc`

```

export inline BoundCastFunc BindBoolCast(const DataType &source, const DataType &target) {
    if (source.type() != LogicalType::kBoolean) {
```

[↑ Back to docs](bool_cast_cppm_docs.md)

### `bool`

```

export module infinity_core:bool_cast;

```

[↑ Back to docs](bool_cast_cppm_docs.md)

### `bool_cast`

```

export module infinity_core:bool_cast;

```

[↑ Back to docs](bool_cast_cppm_docs.md)

### `boolean`

```
    if (source.type() != LogicalType::kBoolean) {
        UnrecoverableError(fmt::format("Expect boolean type, but it is {}", source.ToString()));
   ...
```

[↑ Back to docs](bool_cast_cppm_docs.md)

### `bound_cast_func`

```

import :bound_cast_func;
import :column_vector_cast;
```

[↑ Back to docs](bool_cast_cppm_docs.md)

### `but`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](bool_cast_cppm_docs.md)


## C

### `CONDITIONS`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](bool_cast_cppm_docs.md)

### `Can`

```
        default: {
            std::string error_msg = fmt::format("Can't cast from Boolean to {}", target.ToString());
            RecoverableError(S...
```

[↑ Back to docs](bool_cast_cppm_docs.md)

### `Cast`

```

export struct TryCastBoolean {
    template <typename SourceType, typename TargetType>
```

[↑ Back to docs](bool_cast_cppm_docs.md)

### `ColumnVectorCast`

```
        case LogicalType::kVarchar: {
            return BoundCastFunc(&ColumnVectorCast::TryCastColumnVector<BooleanT, VarcharT, TryCastBoolean>);
  ...
```

[↑ Back to docs](bool_cast_cppm_docs.md)

### `Copyright`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](bool_cast_cppm_docs.md)

### `case`

```
    switch (target.type()) {
        case LogicalType::kVarchar: {
            return BoundCastFunc(&ColumnVectorCast::TryCastColumnVector<BooleanT, V...
```

[↑ Back to docs](bool_cast_cppm_docs.md)

### `cast`

```

export module infinity_core:bool_cast;

```

[↑ Back to docs](bool_cast_cppm_docs.md)

### `column_vector`

```
import :bound_cast_func;
import :column_vector_cast;
import :infinity_exception;
```

[↑ Back to docs](bool_cast_cppm_docs.md)

### `column_vector_cast`

```
import :bound_cast_func;
import :column_vector_cast;
import :infinity_exception;
```

[↑ Back to docs](bool_cast_cppm_docs.md)

### `compliance`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](bool_cast_cppm_docs.md)

### `const`

```
//    if (source) {
//        constexpr u16 TRUE_LEN = 4;
//        std::memcpy(target.prefix, "true", TRUE_LEN);
```

[↑ Back to docs](bool_cast_cppm_docs.md)

### `constexpr`

```
//    if (source) {
//        constexpr u16 TRUE_LEN = 4;
//        std::memcpy(target.prefix, "true", TRUE_LEN);
```

[↑ Back to docs](bool_cast_cppm_docs.md)

### `copy`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](bool_cast_cppm_docs.md)


## D

### `DataType`

```
        std::string error_msg =
            fmt::format("No implementation to cast from {} to {}", DataType::TypeToString<SourceType>(), DataType::Typ...
```

[↑ Back to docs](bool_cast_cppm_docs.md)

### `data_type`

```
import internal_types;
import data_type;

```

[↑ Back to docs](bool_cast_cppm_docs.md)

### `default`

```
        }
        default: {
            std::string error_msg = fmt::format("Can't cast from Boolean to {}", target.ToString());
```

[↑ Back to docs](bool_cast_cppm_docs.md)

### `distributed`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](bool_cast_cppm_docs.md)


## E

### `Expect`

```
    if (source.type() != LogicalType::kBoolean) {
        UnrecoverableError(fmt::format("Expect boolean type, but it is {}", source.ToString()));
   ...
```

[↑ Back to docs](bool_cast_cppm_docs.md)

### `either`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](bool_cast_cppm_docs.md)

### `else`

```
//        target.length = TRUE_LEN;
//    } else {
//        constexpr u16 FALSE_LEN = 5;
```

[↑ Back to docs](bool_cast_cppm_docs.md)

### `error_msg`

```
    static inline bool Run(SourceType, TargetType &) {
        std::string error_msg =
            fmt::format("No implementation to cast from {} to {...
```

[↑ Back to docs](bool_cast_cppm_docs.md)

### `except`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](bool_cast_cppm_docs.md)

### `export`

```

export module infinity_core:bool_cast;

```

[↑ Back to docs](bool_cast_cppm_docs.md)

### `express`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](bool_cast_cppm_docs.md)


## F

### `FALSE_LEN`

```
//    } else {
//        constexpr u16 FALSE_LEN = 5;
//        std::memcpy(target.prefix, "false", FALSE_LEN);
```

[↑ Back to docs](bool_cast_cppm_docs.md)

### `false`

```
        RecoverableError(Status::NotSupport(error_msg));
        return false;
    }
```

[↑ Back to docs](bool_cast_cppm_docs.md)

### `file`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](bool_cast_cppm_docs.md)

### `fmt`

```
        std::string error_msg =
            fmt::format("No implementation to cast from {} to {}", DataType::TypeToString<SourceType>(), DataType::Typ...
```

[↑ Back to docs](bool_cast_cppm_docs.md)

### `for`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](bool_cast_cppm_docs.md)

### `format`

```
        std::string error_msg =
            fmt::format("No implementation to cast from {} to {}", DataType::TypeToString<SourceType>(), DataType::Typ...
```

[↑ Back to docs](bool_cast_cppm_docs.md)

### `from`

```
        std::string error_msg =
            fmt::format("No implementation to cast from {} to {}", DataType::TypeToString<SourceType>(), DataType::Typ...
```

[↑ Back to docs](bool_cast_cppm_docs.md)


## G

### `governing`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](bool_cast_cppm_docs.md)


## H

### `https`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](bool_cast_cppm_docs.md)


## I

### `INLINE_LENGTH`

```
//        std::memcpy(target.prefix, "true", TRUE_LEN);
//        std::memset(target.prefix + TRUE_LEN, 0, VarcharT::INLINE_LENGTH - TRUE_LEN);
//    ...
```

[↑ Back to docs](bool_cast_cppm_docs.md)

### `Inc`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](bool_cast_cppm_docs.md)

### `InfiniFlow`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](bool_cast_cppm_docs.md)

### `implementation`

```
        std::string error_msg =
            fmt::format("No implementation to cast from {} to {}", DataType::TypeToString<SourceType>(), DataType::Typ...
```

[↑ Back to docs](bool_cast_cppm_docs.md)

### `implied`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](bool_cast_cppm_docs.md)

### `import`

```

import :bound_cast_func;
import :column_vector_cast;
```

[↑ Back to docs](bool_cast_cppm_docs.md)

### `infinity`

```

export module infinity_core:bool_cast;

```

[↑ Back to docs](bool_cast_cppm_docs.md)

### `infinity_core`

```

export module infinity_core:bool_cast;

```

[↑ Back to docs](bool_cast_cppm_docs.md)

### `infinity_exception`

```
import :column_vector_cast;
import :infinity_exception;
import :status;
```

[↑ Back to docs](bool_cast_cppm_docs.md)

### `inline`

```
    template <typename SourceType, typename TargetType>
    static inline bool Run(SourceType, TargetType &) {
        std::string error_msg =
```

[↑ Back to docs](bool_cast_cppm_docs.md)

### `internal_types`

```
import logical_type;
import internal_types;
import data_type;
```

[↑ Back to docs](bool_cast_cppm_docs.md)


## K

### `KIND`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](bool_cast_cppm_docs.md)


## L

### `LICENSE`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](bool_cast_cppm_docs.md)

### `License`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](bool_cast_cppm_docs.md)

### `Licensed`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](bool_cast_cppm_docs.md)

### `LogicalType`

```
export inline BoundCastFunc BindBoolCast(const DataType &source, const DataType &target) {
    if (source.type() != LogicalType::kBoolean) {
        U...
```

[↑ Back to docs](bool_cast_cppm_docs.md)

### `language`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](bool_cast_cppm_docs.md)

### `law`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](bool_cast_cppm_docs.md)

### `length`

```
//        std::memset(target.prefix + TRUE_LEN, 0, VarcharT::INLINE_LENGTH - TRUE_LEN);
//        target.length = TRUE_LEN;
//    } else {
```

[↑ Back to docs](bool_cast_cppm_docs.md)

### `licenses`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](bool_cast_cppm_docs.md)

### `limitations`

```
// See the License for the specific language governing permissions and
// limitations under the License.

```

[↑ Back to docs](bool_cast_cppm_docs.md)

### `logical_type`

```

import logical_type;
import internal_types;
```

[↑ Back to docs](bool_cast_cppm_docs.md)


## M

### `may`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](bool_cast_cppm_docs.md)

### `memcpy`

```
//        constexpr u16 TRUE_LEN = 4;
//        std::memcpy(target.prefix, "true", TRUE_LEN);
//        std::memset(target.prefix + TRUE_LEN, 0, Varch...
```

[↑ Back to docs](bool_cast_cppm_docs.md)

### `memset`

```
//        std::memcpy(target.prefix, "true", TRUE_LEN);
//        std::memset(target.prefix + TRUE_LEN, 0, VarcharT::INLINE_LENGTH - TRUE_LEN);
//    ...
```

[↑ Back to docs](bool_cast_cppm_docs.md)

### `module`

```

export module infinity_core:bool_cast;

```

[↑ Back to docs](bool_cast_cppm_docs.md)


## N

### `NotSupport`

```
            fmt::format("No implementation to cast from {} to {}", DataType::TypeToString<SourceType>(), DataType::TypeToString<TargetType>());
      ...
```

[↑ Back to docs](bool_cast_cppm_docs.md)

### `namespace`

```

namespace infinity {

```

[↑ Back to docs](bool_cast_cppm_docs.md)

### `not`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](bool_cast_cppm_docs.md)

### `nullptr`

```
    }
    return BoundCastFunc(nullptr);
}
```

[↑ Back to docs](bool_cast_cppm_docs.md)


## O

### `obtain`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](bool_cast_cppm_docs.md)

### `org`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](bool_cast_cppm_docs.md)

### `other`

```

// Cast BooleanT to other VarcharT type
// template <>
```

[↑ Back to docs](bool_cast_cppm_docs.md)


## P

### `permissions`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](bool_cast_cppm_docs.md)

### `prefix`

```
//        constexpr u16 TRUE_LEN = 4;
//        std::memcpy(target.prefix, "true", TRUE_LEN);
//        std::memset(target.prefix + TRUE_LEN, 0, Varch...
```

[↑ Back to docs](bool_cast_cppm_docs.md)


## R

### `RecoverableError`

```
            fmt::format("No implementation to cast from {} to {}", DataType::TypeToString<SourceType>(), DataType::TypeToString<TargetType>());
      ...
```

[↑ Back to docs](bool_cast_cppm_docs.md)

### `Run`

```
    template <typename SourceType, typename TargetType>
    static inline bool Run(SourceType, TargetType &) {
        std::string error_msg =
```

[↑ Back to docs](bool_cast_cppm_docs.md)

### `required`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](bool_cast_cppm_docs.md)

### `reserved`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](bool_cast_cppm_docs.md)

### `return`

```
        RecoverableError(Status::NotSupport(error_msg));
        return false;
    }
```

[↑ Back to docs](bool_cast_cppm_docs.md)

### `rights`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](bool_cast_cppm_docs.md)


## S

### `See`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](bool_cast_cppm_docs.md)

### `SourceType`

```
export struct TryCastBoolean {
    template <typename SourceType, typename TargetType>
    static inline bool Run(SourceType, TargetType &) {
```

[↑ Back to docs](bool_cast_cppm_docs.md)

### `Status`

```
            fmt::format("No implementation to cast from {} to {}", DataType::TypeToString<SourceType>(), DataType::TypeToString<TargetType>());
      ...
```

[↑ Back to docs](bool_cast_cppm_docs.md)

### `software`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](bool_cast_cppm_docs.md)

### `source`

```
// template <>
// inline bool TryCastBoolean::Run(BooleanT source, VarcharT &target) {
//    if (source) {
```

[↑ Back to docs](bool_cast_cppm_docs.md)

### `specific`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](bool_cast_cppm_docs.md)

### `static`

```
    template <typename SourceType, typename TargetType>
    static inline bool Run(SourceType, TargetType &) {
        std::string error_msg =
```

[↑ Back to docs](bool_cast_cppm_docs.md)

### `status`

```
import :infinity_exception;
import :status;
import :column_vector;
```

[↑ Back to docs](bool_cast_cppm_docs.md)

### `std`

```
    static inline bool Run(SourceType, TargetType &) {
        std::string error_msg =
            fmt::format("No implementation to cast from {} to {...
```

[↑ Back to docs](bool_cast_cppm_docs.md)

### `string`

```
    static inline bool Run(SourceType, TargetType &) {
        std::string error_msg =
            fmt::format("No implementation to cast from {} to {...
```

[↑ Back to docs](bool_cast_cppm_docs.md)

### `struct`

```

export struct TryCastBoolean {
    template <typename SourceType, typename TargetType>
```

[↑ Back to docs](bool_cast_cppm_docs.md)

### `switch`

```

    switch (target.type()) {
        case LogicalType::kVarchar: {
```

[↑ Back to docs](bool_cast_cppm_docs.md)


## T

### `TRUE_LEN`

```
//    if (source) {
//        constexpr u16 TRUE_LEN = 4;
//        std::memcpy(target.prefix, "true", TRUE_LEN);
```

[↑ Back to docs](bool_cast_cppm_docs.md)

### `TargetType`

```
export struct TryCastBoolean {
    template <typename SourceType, typename TargetType>
    static inline bool Run(SourceType, TargetType &) {
```

[↑ Back to docs](bool_cast_cppm_docs.md)

### `ToString`

```
        std::string error_msg =
            fmt::format("No implementation to cast from {} to {}", DataType::TypeToString<SourceType>(), DataType::Typ...
```

[↑ Back to docs](bool_cast_cppm_docs.md)

### `TryCastBoolean`

```

export struct TryCastBoolean {
    template <typename SourceType, typename TargetType>
```

[↑ Back to docs](bool_cast_cppm_docs.md)

### `TryCastColumnVector`

```
        case LogicalType::kVarchar: {
            return BoundCastFunc(&ColumnVectorCast::TryCastColumnVector<BooleanT, VarcharT, TryCastBoolean>);
  ...
```

[↑ Back to docs](bool_cast_cppm_docs.md)

### `TypeToString`

```
        std::string error_msg =
            fmt::format("No implementation to cast from {} to {}", DataType::TypeToString<SourceType>(), DataType::Typ...
```

[↑ Back to docs](bool_cast_cppm_docs.md)

### `target`

```
// template <>
// inline bool TryCastBoolean::Run(BooleanT source, VarcharT &target) {
//    if (source) {
```

[↑ Back to docs](bool_cast_cppm_docs.md)

### `template`

```
export struct TryCastBoolean {
    template <typename SourceType, typename TargetType>
    static inline bool Run(SourceType, TargetType &) {
```

[↑ Back to docs](bool_cast_cppm_docs.md)

### `the`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](bool_cast_cppm_docs.md)

### `this`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](bool_cast_cppm_docs.md)

### `true`

```
//        constexpr u16 TRUE_LEN = 4;
//        std::memcpy(target.prefix, "true", TRUE_LEN);
//        std::memset(target.prefix + TRUE_LEN, 0, Varch...
```

[↑ Back to docs](bool_cast_cppm_docs.md)

### `type`

```

import logical_type;
import internal_types;
```

[↑ Back to docs](bool_cast_cppm_docs.md)

### `typename`

```
export struct TryCastBoolean {
    template <typename SourceType, typename TargetType>
    static inline bool Run(SourceType, TargetType &) {
```

[↑ Back to docs](bool_cast_cppm_docs.md)


## U

### `Unless`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](bool_cast_cppm_docs.md)

### `UnrecoverableError`

```
    if (source.type() != LogicalType::kBoolean) {
        UnrecoverableError(fmt::format("Expect boolean type, but it is {}", source.ToString()));
   ...
```

[↑ Back to docs](bool_cast_cppm_docs.md)

### `u16`

```
//    if (source) {
//        constexpr u16 TRUE_LEN = 4;
//        std::memcpy(target.prefix, "true", TRUE_LEN);
```

[↑ Back to docs](bool_cast_cppm_docs.md)

### `under`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](bool_cast_cppm_docs.md)

### `use`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](bool_cast_cppm_docs.md)


## V

### `VarcharT`

```

// Cast BooleanT to other VarcharT type
// template <>
```

[↑ Back to docs](bool_cast_cppm_docs.md)

### `Version`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](bool_cast_cppm_docs.md)


## W

### `WARRANTIES`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](bool_cast_cppm_docs.md)

### `WITHOUT`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](bool_cast_cppm_docs.md)

### `with`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](bool_cast_cppm_docs.md)

### `writing`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](bool_cast_cppm_docs.md)

### `www`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](bool_cast_cppm_docs.md)


## Y

### `You`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](bool_cast_cppm_docs.md)

### `you`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](bool_cast_cppm_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
