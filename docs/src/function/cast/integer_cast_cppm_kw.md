# Keywords Index: integer_cast.cppm

**Source:** `src/function/cast/integer_cast.cppm`
**Total Keywords:** 175

---


## A

### `ANY`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](integer_cast_cppm_docs.md)

### `All`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](integer_cast_cppm_docs.md)

### `Apache`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](integer_cast_cppm_docs.md)

### `AppendVarcharInner`

```
    std::string tmp_str = std::to_string(source);
    vector_ptr->AppendVarcharInner({tmp_str.data(), tmp_str.size()}, target);

```

[↑ Back to docs](integer_cast_cppm_docs.md)

### `Attempt`

```
        default: {
            RecoverableError(Status::NotSupport(fmt::format("Attempt to cast from {} to {}", source.ToString(), target.ToString()))...
```

[↑ Back to docs](integer_cast_cppm_docs.md)

### `agreed`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](integer_cast_cppm_docs.md)

### `and`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](integer_cast_cppm_docs.md)

### `apache`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](integer_cast_cppm_docs.md)

### `applicable`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](integer_cast_cppm_docs.md)


## B

### `BASIS`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](integer_cast_cppm_docs.md)

### `BFloat16T`

```
        case LogicalType::kBFloat16: {
            return BoundCastFunc(&ColumnVectorCast::TryCastColumnVector<SourceType, BFloat16T, IntegerTryCastTo...
```

[↑ Back to docs](integer_cast_cppm_docs.md)

### `BigInt`

```
        }
        case LogicalType::kBigInt: {
            return BoundCastFunc(&ColumnVectorCast::TryCastColumnVector<SourceType, BigIntT, IntegerTry...
```

[↑ Back to docs](integer_cast_cppm_docs.md)

### `BigIntT`

```
        case LogicalType::kBigInt: {
            return BoundCastFunc(&ColumnVectorCast::TryCastColumnVector<SourceType, BigIntT, IntegerTryCastToFixl...
```

[↑ Back to docs](integer_cast_cppm_docs.md)

### `BindIntegerCast`

```
export template <class SourceType>
inline BoundCastFunc BindIntegerCast(const DataType &source, const DataType &target) {
    if (source.type() == tar...
```

[↑ Back to docs](integer_cast_cppm_docs.md)

### `BoundCastFunc`

```
export template <class SourceType>
inline BoundCastFunc BindIntegerCast(const DataType &source, const DataType &target) {
    if (source.type() == tar...
```

[↑ Back to docs](integer_cast_cppm_docs.md)

### `bool`

```
    template <typename SourceType, typename TargetType>
    static inline bool Run(SourceType, TargetType &) {
        UnrecoverableError(
```

[↑ Back to docs](integer_cast_cppm_docs.md)

### `bound_cast_func`

```

import :bound_cast_func;
import :column_vector_cast;
```

[↑ Back to docs](integer_cast_cppm_docs.md)


## C

### `CONDITIONS`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](integer_cast_cppm_docs.md)

### `Can`

```
    if (source.type() == target.type()) {
        UnrecoverableError("Can't cast from the same type");
    }
```

[↑ Back to docs](integer_cast_cppm_docs.md)

### `Cast`

```

export struct IntegerTryCastToFixlen;
export struct IntegerTryCastToVarlen;
```

[↑ Back to docs](integer_cast_cppm_docs.md)

### `ColumnVector`

```
        case LogicalType::kTinyInt: {
            return BoundCastFunc(&ColumnVectorCast::TryCastColumnVector<SourceType, TinyIntT, IntegerTryCastToFi...
```

[↑ Back to docs](integer_cast_cppm_docs.md)

### `ColumnVectorCast`

```
        case LogicalType::kTinyInt: {
            return BoundCastFunc(&ColumnVectorCast::TryCastColumnVector<SourceType, TinyIntT, IntegerTryCastToFi...
```

[↑ Back to docs](integer_cast_cppm_docs.md)

### `Copyright`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](integer_cast_cppm_docs.md)

### `c_str`

```
    }
    std::memcpy(target.short_.data_, tmp_str.c_str(), target.length_);
    return true;
```

[↑ Back to docs](integer_cast_cppm_docs.md)

### `case`

```
    switch (target.type()) {
        case LogicalType::kTinyInt: {
            return BoundCastFunc(&ColumnVectorCast::TryCastColumnVector<SourceType,...
```

[↑ Back to docs](integer_cast_cppm_docs.md)

### `cast`

```

export module infinity_core:integer_cast;

```

[↑ Back to docs](integer_cast_cppm_docs.md)

### `class`

```

export template <class SourceType>
inline BoundCastFunc BindIntegerCast(const DataType &source, const DataType &target) {
```

[↑ Back to docs](integer_cast_cppm_docs.md)

### `column_vector`

```
import :bound_cast_func;
import :column_vector_cast;
import :infinity_exception;
```

[↑ Back to docs](integer_cast_cppm_docs.md)

### `column_vector_cast`

```
import :bound_cast_func;
import :column_vector_cast;
import :infinity_exception;
```

[↑ Back to docs](integer_cast_cppm_docs.md)

### `compliance`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](integer_cast_cppm_docs.md)

### `const`

```
export template <class SourceType>
inline BoundCastFunc BindIntegerCast(const DataType &source, const DataType &target) {
    if (source.type() == tar...
```

[↑ Back to docs](integer_cast_cppm_docs.md)

### `copy`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](integer_cast_cppm_docs.md)


## D

### `DataType`

```
export template <class SourceType>
inline BoundCastFunc BindIntegerCast(const DataType &source, const DataType &target) {
    if (source.type() == tar...
```

[↑ Back to docs](integer_cast_cppm_docs.md)

### `DecimalT`

```
        case LogicalType::kDecimal: {
            return BoundCastFunc(&ColumnVectorCast::TryCastColumnVector<SourceType, DecimalT, IntegerTryCastToFi...
```

[↑ Back to docs](integer_cast_cppm_docs.md)

### `DoubleT`

```
        case LogicalType::kDouble: {
            return BoundCastFunc(&ColumnVectorCast::TryCastColumnVector<SourceType, DoubleT, IntegerTryCastToFixl...
```

[↑ Back to docs](integer_cast_cppm_docs.md)

### `data`

```
import internal_types;
import data_type;
import logical_type;
```

[↑ Back to docs](integer_cast_cppm_docs.md)

### `data_`

```
import internal_types;
import data_type;
import logical_type;
```

[↑ Back to docs](integer_cast_cppm_docs.md)

### `data_type`

```
import internal_types;
import data_type;
import logical_type;
```

[↑ Back to docs](integer_cast_cppm_docs.md)

### `default`

```
        }
        default: {
            RecoverableError(Status::NotSupport(fmt::format("Attempt to cast from {} to {}", source.ToString(), target.To...
```

[↑ Back to docs](integer_cast_cppm_docs.md)

### `digits`

```
    if (target.length_ > VARCHAR_INLINE_LEN) {
        UnrecoverableError("Integer digits number should less than 14.");
    }
```

[↑ Back to docs](integer_cast_cppm_docs.md)

### `distributed`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](integer_cast_cppm_docs.md)


## E

### `either`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](integer_cast_cppm_docs.md)

### `except`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](integer_cast_cppm_docs.md)

### `export`

```

export module infinity_core:integer_cast;

```

[↑ Back to docs](integer_cast_cppm_docs.md)

### `express`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](integer_cast_cppm_docs.md)


## F

### `Float16T`

```
        case LogicalType::kFloat16: {
            return BoundCastFunc(&ColumnVectorCast::TryCastColumnVector<SourceType, Float16T, IntegerTryCastToFi...
```

[↑ Back to docs](integer_cast_cppm_docs.md)

### `FloatT`

```
        case LogicalType::kFloat: {
            return BoundCastFunc(&ColumnVectorCast::TryCastColumnVector<SourceType, FloatT, IntegerTryCastToFixlen...
```

[↑ Back to docs](integer_cast_cppm_docs.md)

### `false`

```
            fmt::format("Not support to cast from {} to {}", DataType::TypeToString<SourceType>(), DataType::TypeToString<TargetType>()));
        ret...
```

[↑ Back to docs](integer_cast_cppm_docs.md)

### `file`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](integer_cast_cppm_docs.md)

### `float`

```
inline bool IntegerTryCastToFixlen::Run(u8 source, Float16T &target) {
    target = static_cast<float>(source);
    return true;
```

[↑ Back to docs](integer_cast_cppm_docs.md)

### `fmt`

```
        default: {
            RecoverableError(Status::NotSupport(fmt::format("Attempt to cast from {} to {}", source.ToString(), target.ToString()))...
```

[↑ Back to docs](integer_cast_cppm_docs.md)

### `for`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](integer_cast_cppm_docs.md)

### `format`

```
        default: {
            RecoverableError(Status::NotSupport(fmt::format("Attempt to cast from {} to {}", source.ToString(), target.ToString()))...
```

[↑ Back to docs](integer_cast_cppm_docs.md)

### `from`

```
    if (source.type() == target.type()) {
        UnrecoverableError("Can't cast from the same type");
    }
```

[↑ Back to docs](integer_cast_cppm_docs.md)


## G

### `governing`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](integer_cast_cppm_docs.md)


## H

### `High`

```
    }
    // TODO: High performance itoa needed here.
    std::string tmp_str = std::to_string(source);
```

[↑ Back to docs](integer_cast_cppm_docs.md)

### `HugeInt`

```
        }
        case LogicalType::kHugeInt: {
            return BoundCastFunc(&ColumnVectorCast::TryCastColumnVector<SourceType, HugeIntT, IntegerT...
```

[↑ Back to docs](integer_cast_cppm_docs.md)

### `HugeIntT`

```
        case LogicalType::kHugeInt: {
            return BoundCastFunc(&ColumnVectorCast::TryCastColumnVector<SourceType, HugeIntT, IntegerTryCastToFi...
```

[↑ Back to docs](integer_cast_cppm_docs.md)

### `here`

```
    }
    // TODO: High performance itoa needed here.
    std::string tmp_str = std::to_string(source);
```

[↑ Back to docs](integer_cast_cppm_docs.md)

### `https`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](integer_cast_cppm_docs.md)


## I

### `Inc`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](integer_cast_cppm_docs.md)

### `InfiniFlow`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](integer_cast_cppm_docs.md)

### `Integer`

```

export struct IntegerTryCastToFixlen;
export struct IntegerTryCastToVarlen;
```

[↑ Back to docs](integer_cast_cppm_docs.md)

### `IntegerT`

```

export struct IntegerTryCastToFixlen;
export struct IntegerTryCastToVarlen;
```

[↑ Back to docs](integer_cast_cppm_docs.md)

### `IntegerTryCastToFixlen`

```

export struct IntegerTryCastToFixlen;
export struct IntegerTryCastToVarlen;
```

[↑ Back to docs](integer_cast_cppm_docs.md)

### `IntegerTryCastToVarlen`

```
export struct IntegerTryCastToFixlen;
export struct IntegerTryCastToVarlen;

```

[↑ Back to docs](integer_cast_cppm_docs.md)

### `i16`

```
inline bool IntegerTryCastToFixlen::Run(IntegerT source, SmallIntT &target) {
    if (source < std::numeric_limits<i16>::min() || source > std::numeri...
```

[↑ Back to docs](integer_cast_cppm_docs.md)

### `i32`

```
inline bool IntegerTryCastToFixlen::Run(BigIntT source, IntegerT &target) {
    if (source < std::numeric_limits<i32>::min() || source > std::numeric_...
```

[↑ Back to docs](integer_cast_cppm_docs.md)

### `implement`

```
inline bool IntegerTryCastToFixlen::Run(u8, DecimalT &) {
    UnrecoverableError("Not implemented");
    return false;
```

[↑ Back to docs](integer_cast_cppm_docs.md)

### `implemented`

```
inline bool IntegerTryCastToFixlen::Run(u8, DecimalT &) {
    UnrecoverableError("Not implemented");
    return false;
```

[↑ Back to docs](integer_cast_cppm_docs.md)

### `implied`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](integer_cast_cppm_docs.md)

### `import`

```

import :bound_cast_func;
import :column_vector_cast;
```

[↑ Back to docs](integer_cast_cppm_docs.md)

### `infinity`

```

export module infinity_core:integer_cast;

```

[↑ Back to docs](integer_cast_cppm_docs.md)

### `infinity_core`

```

export module infinity_core:integer_cast;

```

[↑ Back to docs](integer_cast_cppm_docs.md)

### `infinity_exception`

```
import :column_vector_cast;
import :infinity_exception;
import :column_vector;
```

[↑ Back to docs](integer_cast_cppm_docs.md)

### `inline`

```
export template <class SourceType>
inline BoundCastFunc BindIntegerCast(const DataType &source, const DataType &target) {
    if (source.type() == tar...
```

[↑ Back to docs](integer_cast_cppm_docs.md)

### `integer`

```

export module infinity_core:integer_cast;

```

[↑ Back to docs](integer_cast_cppm_docs.md)

### `integer_cast`

```

export module infinity_core:integer_cast;

```

[↑ Back to docs](integer_cast_cppm_docs.md)

### `internal_types`

```

import internal_types;
import data_type;
```

[↑ Back to docs](integer_cast_cppm_docs.md)

### `itoa`

```
    }
    // TODO: High performance itoa needed here.
    std::string tmp_str = std::to_string(source);
```

[↑ Back to docs](integer_cast_cppm_docs.md)


## K

### `KIND`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](integer_cast_cppm_docs.md)


## L

### `LICENSE`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](integer_cast_cppm_docs.md)

### `License`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](integer_cast_cppm_docs.md)

### `Licensed`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](integer_cast_cppm_docs.md)

### `LogicalType`

```
    switch (target.type()) {
        case LogicalType::kTinyInt: {
            return BoundCastFunc(&ColumnVectorCast::TryCastColumnVector<SourceType,...
```

[↑ Back to docs](integer_cast_cppm_docs.md)

### `language`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](integer_cast_cppm_docs.md)

### `law`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](integer_cast_cppm_docs.md)

### `length_`

```
        target.short_.data_[0] = '0';
        target.length_ = 1;
        return true;
```

[↑ Back to docs](integer_cast_cppm_docs.md)

### `less`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](integer_cast_cppm_docs.md)

### `licenses`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](integer_cast_cppm_docs.md)

### `limitations`

```
// See the License for the specific language governing permissions and
// limitations under the License.

```

[↑ Back to docs](integer_cast_cppm_docs.md)

### `logical_type`

```
import data_type;
import logical_type;

```

[↑ Back to docs](integer_cast_cppm_docs.md)

### `lower`

```
inline bool IntegerTryCastToFixlen::Run(u8 source, HugeIntT &target) {
    target.lower = source;
    target.upper = (source < 0) * -1;
```

[↑ Back to docs](integer_cast_cppm_docs.md)


## M

### `max`

```
inline bool IntegerTryCastToFixlen::Run(SmallIntT source, u8 &target) {
    if (source < 0 || source > std::numeric_limits<u8>::max()) {
        retur...
```

[↑ Back to docs](integer_cast_cppm_docs.md)

### `may`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](integer_cast_cppm_docs.md)

### `memcpy`

```
    }
    std::memcpy(target.short_.data_, tmp_str.c_str(), target.length_);
    return true;
```

[↑ Back to docs](integer_cast_cppm_docs.md)

### `min`

```
inline bool IntegerTryCastToFixlen::Run(SmallIntT source, TinyIntT &target) {
    if (source < std::numeric_limits<i8>::min() || source > std::numeric...
```

[↑ Back to docs](integer_cast_cppm_docs.md)

### `module`

```

export module infinity_core:integer_cast;

```

[↑ Back to docs](integer_cast_cppm_docs.md)


## N

### `Not`

```
        default: {
            RecoverableError(Status::NotSupport(fmt::format("Attempt to cast from {} to {}", source.ToString(), target.ToString()))...
```

[↑ Back to docs](integer_cast_cppm_docs.md)

### `NotSupport`

```
        default: {
            RecoverableError(Status::NotSupport(fmt::format("Attempt to cast from {} to {}", source.ToString(), target.ToString()))...
```

[↑ Back to docs](integer_cast_cppm_docs.md)

### `namespace`

```

namespace infinity {

```

[↑ Back to docs](integer_cast_cppm_docs.md)

### `needed`

```
    }
    // TODO: High performance itoa needed here.
    std::string tmp_str = std::to_string(source);
```

[↑ Back to docs](integer_cast_cppm_docs.md)

### `not`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](integer_cast_cppm_docs.md)

### `nullptr`

```
    }
    return BoundCastFunc(nullptr);
}
```

[↑ Back to docs](integer_cast_cppm_docs.md)

### `number`

```
    if (target.length_ > VARCHAR_INLINE_LEN) {
        UnrecoverableError("Integer digits number should less than 14.");
    }
```

[↑ Back to docs](integer_cast_cppm_docs.md)

### `numeric`

```

// Cast u8 to other numeric type
template <>
```

[↑ Back to docs](integer_cast_cppm_docs.md)

### `numeric_limits`

```
inline bool IntegerTryCastToFixlen::Run(SmallIntT source, u8 &target) {
    if (source < 0 || source > std::numeric_limits<u8>::max()) {
        retur...
```

[↑ Back to docs](integer_cast_cppm_docs.md)


## O

### `obtain`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](integer_cast_cppm_docs.md)

### `org`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](integer_cast_cppm_docs.md)

### `other`

```

// Cast u8 to other numeric type
template <>
```

[↑ Back to docs](integer_cast_cppm_docs.md)


## P

### `performance`

```
    }
    // TODO: High performance itoa needed here.
    std::string tmp_str = std::to_string(source);
```

[↑ Back to docs](integer_cast_cppm_docs.md)

### `permissions`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](integer_cast_cppm_docs.md)


## R

### `RecoverableError`

```
        default: {
            RecoverableError(Status::NotSupport(fmt::format("Attempt to cast from {} to {}", source.ToString(), target.ToString()))...
```

[↑ Back to docs](integer_cast_cppm_docs.md)

### `Run`

```
    template <typename SourceType, typename TargetType>
    static inline bool Run(SourceType, TargetType &) {
        UnrecoverableError(
```

[↑ Back to docs](integer_cast_cppm_docs.md)

### `required`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](integer_cast_cppm_docs.md)

### `reserved`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](integer_cast_cppm_docs.md)

### `return`

```
        case LogicalType::kTinyInt: {
            return BoundCastFunc(&ColumnVectorCast::TryCastColumnVector<SourceType, TinyIntT, IntegerTryCastToFi...
```

[↑ Back to docs](integer_cast_cppm_docs.md)

### `rights`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](integer_cast_cppm_docs.md)


## S

### `See`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](integer_cast_cppm_docs.md)

### `SmallInt`

```
        }
        case LogicalType::kSmallInt: {
            return BoundCastFunc(&ColumnVectorCast::TryCastColumnVector<SourceType, SmallIntT, Intege...
```

[↑ Back to docs](integer_cast_cppm_docs.md)

### `SmallIntT`

```
        case LogicalType::kSmallInt: {
            return BoundCastFunc(&ColumnVectorCast::TryCastColumnVector<SourceType, SmallIntT, IntegerTryCastTo...
```

[↑ Back to docs](integer_cast_cppm_docs.md)

### `SourceType`

```

export template <class SourceType>
inline BoundCastFunc BindIntegerCast(const DataType &source, const DataType &target) {
```

[↑ Back to docs](integer_cast_cppm_docs.md)

### `Status`

```
        default: {
            RecoverableError(Status::NotSupport(fmt::format("Attempt to cast from {} to {}", source.ToString(), target.ToString()))...
```

[↑ Back to docs](integer_cast_cppm_docs.md)

### `same`

```
    if (source.type() == target.type()) {
        UnrecoverableError("Can't cast from the same type");
    }
```

[↑ Back to docs](integer_cast_cppm_docs.md)

### `short_`

```
    if (source == 0) {
        target.short_.data_[0] = '0';
        target.length_ = 1;
```

[↑ Back to docs](integer_cast_cppm_docs.md)

### `should`

```
    if (target.length_ > VARCHAR_INLINE_LEN) {
        UnrecoverableError("Integer digits number should less than 14.");
    }
```

[↑ Back to docs](integer_cast_cppm_docs.md)

### `size`

```
    std::string tmp_str = std::to_string(source);
    target.length_ = static_cast<u32>(tmp_str.size());
    if (target.length_ > VARCHAR_INLINE_LEN) ...
```

[↑ Back to docs](integer_cast_cppm_docs.md)

### `software`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](integer_cast_cppm_docs.md)

### `source`

```
export template <class SourceType>
inline BoundCastFunc BindIntegerCast(const DataType &source, const DataType &target) {
    if (source.type() == tar...
```

[↑ Back to docs](integer_cast_cppm_docs.md)

### `specific`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](integer_cast_cppm_docs.md)

### `static`

```
    template <typename SourceType, typename TargetType>
    static inline bool Run(SourceType, TargetType &) {
        UnrecoverableError(
```

[↑ Back to docs](integer_cast_cppm_docs.md)

### `static_cast`

```
inline bool IntegerTryCastToFixlen::Run(u8 source, Float16T &target) {
    target = static_cast<float>(source);
    return true;
```

[↑ Back to docs](integer_cast_cppm_docs.md)

### `status`

```
import :vector_buffer;
import :status;

```

[↑ Back to docs](integer_cast_cppm_docs.md)

### `std`

```
    // TODO: High performance itoa needed here.
    std::string tmp_str = std::to_string(source);
    target.length_ = static_cast<u32>(tmp_str.size()...
```

[↑ Back to docs](integer_cast_cppm_docs.md)

### `string`

```
    // TODO: High performance itoa needed here.
    std::string tmp_str = std::to_string(source);
    target.length_ = static_cast<u32>(tmp_str.size()...
```

[↑ Back to docs](integer_cast_cppm_docs.md)

### `struct`

```

export struct IntegerTryCastToFixlen;
export struct IntegerTryCastToVarlen;
```

[↑ Back to docs](integer_cast_cppm_docs.md)

### `support`

```
        UnrecoverableError(
            fmt::format("Not support to cast from {} to {}", DataType::TypeToString<SourceType>(), DataType::TypeToString<...
```

[↑ Back to docs](integer_cast_cppm_docs.md)

### `switch`

```
    }
    switch (target.type()) {
        case LogicalType::kTinyInt: {
```

[↑ Back to docs](integer_cast_cppm_docs.md)


## T

### `TODO`

```

// TODO
template <>
```

[↑ Back to docs](integer_cast_cppm_docs.md)

### `TargetType`

```
struct IntegerTryCastToFixlen {
    template <typename SourceType, typename TargetType>
    static inline bool Run(SourceType, TargetType &) {
```

[↑ Back to docs](integer_cast_cppm_docs.md)

### `TinyInt`

```
    switch (target.type()) {
        case LogicalType::kTinyInt: {
            return BoundCastFunc(&ColumnVectorCast::TryCastColumnVector<SourceType,...
```

[↑ Back to docs](integer_cast_cppm_docs.md)

### `TinyIntT`

```
        case LogicalType::kTinyInt: {
            return BoundCastFunc(&ColumnVectorCast::TryCastColumnVector<SourceType, TinyIntT, IntegerTryCastToFi...
```

[↑ Back to docs](integer_cast_cppm_docs.md)

### `ToString`

```
        default: {
            RecoverableError(Status::NotSupport(fmt::format("Attempt to cast from {} to {}", source.ToString(), target.ToString()))...
```

[↑ Back to docs](integer_cast_cppm_docs.md)

### `TryCastColumnVector`

```
        case LogicalType::kTinyInt: {
            return BoundCastFunc(&ColumnVectorCast::TryCastColumnVector<SourceType, TinyIntT, IntegerTryCastToFi...
```

[↑ Back to docs](integer_cast_cppm_docs.md)

### `TryCastColumnVectorToVarlen`

```
        case LogicalType::kVarchar: {
            return BoundCastFunc(&ColumnVectorCast::TryCastColumnVectorToVarlen<SourceType, VarcharT, IntegerTry...
```

[↑ Back to docs](integer_cast_cppm_docs.md)

### `TypeToString`

```
        UnrecoverableError(
            fmt::format("Not support to cast from {} to {}", DataType::TypeToString<SourceType>(), DataType::TypeToString<...
```

[↑ Back to docs](integer_cast_cppm_docs.md)

### `target`

```
export template <class SourceType>
inline BoundCastFunc BindIntegerCast(const DataType &source, const DataType &target) {
    if (source.type() == tar...
```

[↑ Back to docs](integer_cast_cppm_docs.md)

### `template`

```

export template <class SourceType>
inline BoundCastFunc BindIntegerCast(const DataType &source, const DataType &target) {
```

[↑ Back to docs](integer_cast_cppm_docs.md)

### `than`

```
    if (target.length_ > VARCHAR_INLINE_LEN) {
        UnrecoverableError("Integer digits number should less than 14.");
    }
```

[↑ Back to docs](integer_cast_cppm_docs.md)

### `the`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](integer_cast_cppm_docs.md)

### `this`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](integer_cast_cppm_docs.md)

### `tmp_str`

```
    // TODO: High performance itoa needed here.
    std::string tmp_str = std::to_string(source);
    target.length_ = static_cast<u32>(tmp_str.size()...
```

[↑ Back to docs](integer_cast_cppm_docs.md)

### `to_string`

```
    // TODO: High performance itoa needed here.
    std::string tmp_str = std::to_string(source);
    target.length_ = static_cast<u32>(tmp_str.size()...
```

[↑ Back to docs](integer_cast_cppm_docs.md)

### `true`

```
    target = source;
    return true;
}
```

[↑ Back to docs](integer_cast_cppm_docs.md)

### `type`

```

import internal_types;
import data_type;
```

[↑ Back to docs](integer_cast_cppm_docs.md)

### `typename`

```
struct IntegerTryCastToFixlen {
    template <typename SourceType, typename TargetType>
    static inline bool Run(SourceType, TargetType &) {
```

[↑ Back to docs](integer_cast_cppm_docs.md)


## U

### `Unless`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](integer_cast_cppm_docs.md)

### `UnrecoverableError`

```
    if (source.type() == target.type()) {
        UnrecoverableError("Can't cast from the same type");
    }
```

[↑ Back to docs](integer_cast_cppm_docs.md)

### `u32`

```
    std::string tmp_str = std::to_string(source);
    target.length_ = static_cast<u32>(tmp_str.size());
    if (target.length_ > VARCHAR_INLINE_LEN) ...
```

[↑ Back to docs](integer_cast_cppm_docs.md)

### `under`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](integer_cast_cppm_docs.md)

### `upper`

```
    target.lower = source;
    target.upper = (source < 0) * -1;
    return true;
```

[↑ Back to docs](integer_cast_cppm_docs.md)

### `use`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](integer_cast_cppm_docs.md)


## V

### `VARCHAR_INLINE_LEN`

```
    target.length_ = static_cast<u32>(tmp_str.size());
    if (target.length_ > VARCHAR_INLINE_LEN) {
        UnrecoverableError("Integer digits numbe...
```

[↑ Back to docs](integer_cast_cppm_docs.md)

### `VarcharT`

```
        case LogicalType::kVarchar: {
            return BoundCastFunc(&ColumnVectorCast::TryCastColumnVectorToVarlen<SourceType, VarcharT, IntegerTry...
```

[↑ Back to docs](integer_cast_cppm_docs.md)

### `Version`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](integer_cast_cppm_docs.md)

### `varlen`

```

// Cast integer to varlen type
template <>
```

[↑ Back to docs](integer_cast_cppm_docs.md)

### `vector_buffer`

```
import :column_vector;
import :vector_buffer;
import :status;
```

[↑ Back to docs](integer_cast_cppm_docs.md)

### `vector_ptr`

```
template <>
inline bool IntegerTryCastToVarlen::Run(BigIntT source, VarcharT &target, ColumnVector *vector_ptr) {
    if (source == 0) {
```

[↑ Back to docs](integer_cast_cppm_docs.md)


## W

### `WARRANTIES`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](integer_cast_cppm_docs.md)

### `WITHOUT`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](integer_cast_cppm_docs.md)

### `with`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](integer_cast_cppm_docs.md)

### `writing`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](integer_cast_cppm_docs.md)

### `www`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](integer_cast_cppm_docs.md)


## Y

### `You`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](integer_cast_cppm_docs.md)

### `you`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](integer_cast_cppm_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
