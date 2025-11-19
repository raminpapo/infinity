# Keywords Index: float_cast.cppm

**Source:** `src/function/cast/float_cast.cppm`
**Total Keywords:** 171

---


## A

### `ANY`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](float_cast_cppm_docs.md)

### `All`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](float_cast_cppm_docs.md)

### `Apache`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](float_cast_cppm_docs.md)

### `AppendVarcharInner`

```
    std::string tmp_str = std::to_string(source);
    vector_ptr->AppendVarcharInner({tmp_str.data(), tmp_str.size()}, target);
    return true;
```

[↑ Back to docs](float_cast_cppm_docs.md)

### `Attempt`

```
        case LogicalType::kEmbedding: {
            Status status = Status::NotSupport(fmt::format("Attempt to cast from {} to {}", source.ToString(),...
```

[↑ Back to docs](float_cast_cppm_docs.md)

### `agreed`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](float_cast_cppm_docs.md)

### `and`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](float_cast_cppm_docs.md)

### `apache`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](float_cast_cppm_docs.md)

### `applicable`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](float_cast_cppm_docs.md)

### `apply`

```

// apply
FOR_EACH(FLOAT16_TRY_CAST_TO_FIXLEN_REUSE, u8, TinyIntT, SmallIntT, IntegerT, BigIntT, HugeIntT, DoubleT, BFloat16T, DecimalT)
```

[↑ Back to docs](float_cast_cppm_docs.md)


## B

### `BASIS`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](float_cast_cppm_docs.md)

### `BFLOAT16_TRY_CAST_TO_FIXLEN_REUSE`

```
#define FLOAT16_TRY_CAST_TO_FIXLEN_REUSE(TARGET_TYPE) FLOAT_TRY_CAST_TO_FIXLEN_REUSE(Float16T, TARGET_TYPE)
#define BFLOAT16_TRY_CAST_TO_FIXLEN_REUSE(...
```

[↑ Back to docs](float_cast_cppm_docs.md)

### `BFloat16T`

```
        case LogicalType::kBFloat16: {
            return BoundCastFunc(&ColumnVectorCast::TryCastColumnVector<SourceType, BFloat16T, FloatTryCastToFi...
```

[↑ Back to docs](float_cast_cppm_docs.md)

### `BigIntT`

```
        case LogicalType::kBigInt: {
            return BoundCastFunc(&ColumnVectorCast::TryCastColumnVector<SourceType, BigIntT, FloatTryCastToFixlen...
```

[↑ Back to docs](float_cast_cppm_docs.md)

### `BindFloatCast`

```
export template <class SourceType>
inline BoundCastFunc BindFloatCast(const DataType &source, const DataType &target) {
    if (source.type() == targe...
```

[↑ Back to docs](float_cast_cppm_docs.md)

### `BoundCastFunc`

```
export template <class SourceType>
inline BoundCastFunc BindFloatCast(const DataType &source, const DataType &target) {
    if (source.type() == targe...
```

[↑ Back to docs](float_cast_cppm_docs.md)

### `bool`

```
    template <typename SourceType, typename TargetType>
    static inline bool Run(SourceType, TargetType &) {
        UnrecoverableError(
```

[↑ Back to docs](float_cast_cppm_docs.md)

### `bound_cast_func`

```

import :bound_cast_func;
import :vector_buffer;
```

[↑ Back to docs](float_cast_cppm_docs.md)


## C

### `CONDITIONS`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](float_cast_cppm_docs.md)

### `Can`

```
    if (source.type() == target.type()) {
        UnrecoverableError("Can't cast from the same type");
    }
```

[↑ Back to docs](float_cast_cppm_docs.md)

### `Cast`

```

export struct FloatTryCastToFixlen;
export struct FloatTryCastToVarlen;
```

[↑ Back to docs](float_cast_cppm_docs.md)

### `ColumnVector`

```
        case LogicalType::kTinyInt: {
            return BoundCastFunc(&ColumnVectorCast::TryCastColumnVector<SourceType, TinyIntT, FloatTryCastToFixl...
```

[↑ Back to docs](float_cast_cppm_docs.md)

### `ColumnVectorCast`

```
        case LogicalType::kTinyInt: {
            return BoundCastFunc(&ColumnVectorCast::TryCastColumnVector<SourceType, TinyIntT, FloatTryCastToFixl...
```

[↑ Back to docs](float_cast_cppm_docs.md)

### `Copyright`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](float_cast_cppm_docs.md)

### `case`

```
    switch (target.type()) {
        case LogicalType::kTinyInt: {
            return BoundCastFunc(&ColumnVectorCast::TryCastColumnVector<SourceType,...
```

[↑ Back to docs](float_cast_cppm_docs.md)

### `cast`

```

export module infinity_core:float_cast;

```

[↑ Back to docs](float_cast_cppm_docs.md)

### `class`

```

export template <class SourceType>
inline BoundCastFunc BindFloatCast(const DataType &source, const DataType &target) {
```

[↑ Back to docs](float_cast_cppm_docs.md)

### `column_vector`

```
import :vector_buffer;
import :column_vector_cast;
import :infinity_exception;
```

[↑ Back to docs](float_cast_cppm_docs.md)

### `column_vector_cast`

```
import :vector_buffer;
import :column_vector_cast;
import :infinity_exception;
```

[↑ Back to docs](float_cast_cppm_docs.md)

### `compliance`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](float_cast_cppm_docs.md)

### `const`

```
export template <class SourceType>
inline BoundCastFunc BindFloatCast(const DataType &source, const DataType &target) {
    if (source.type() == targe...
```

[↑ Back to docs](float_cast_cppm_docs.md)

### `copy`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](float_cast_cppm_docs.md)


## D

### `DataType`

```
export template <class SourceType>
inline BoundCastFunc BindFloatCast(const DataType &source, const DataType &target) {
    if (source.type() == targe...
```

[↑ Back to docs](float_cast_cppm_docs.md)

### `DecimalT`

```
template <>
inline bool FloatTryCastToFixlen::Run(FloatT, DecimalT &) {
    UnrecoverableError("Not implement: FloatTryCastToFixlen::Run");
```

[↑ Back to docs](float_cast_cppm_docs.md)

### `DoubleT`

```
        case LogicalType::kDouble: {
            return BoundCastFunc(&ColumnVectorCast::TryCastColumnVector<SourceType, DoubleT, FloatTryCastToFixlen...
```

[↑ Back to docs](float_cast_cppm_docs.md)

### `data`

```
import internal_types;
import data_type;
import logical_type;
```

[↑ Back to docs](float_cast_cppm_docs.md)

### `data_type`

```
import internal_types;
import data_type;
import logical_type;
```

[↑ Back to docs](float_cast_cppm_docs.md)

### `decimal128`

```
        case LogicalType::kDecimal: {
            UnrecoverableError(fmt::format("Not implement cast from numeric to decimal128 type.", source.ToStrin...
```

[↑ Back to docs](float_cast_cppm_docs.md)

### `default`

```
        }
        default: {
            UnrecoverableError(fmt::format("Attempt to cast from {} to {}", source.ToString(), target.ToString()));
```

[↑ Back to docs](float_cast_cppm_docs.md)

### `define`

```
// FOR_EACH
#define PARENS ()
#define EXPAND(...) EXPAND4(EXPAND4(EXPAND4(EXPAND4(__VA_ARGS__))))
```

[↑ Back to docs](float_cast_cppm_docs.md)

### `distributed`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](float_cast_cppm_docs.md)

### `double`

```

// TODO: Cast from double to hugeint
template <>
```

[↑ Back to docs](float_cast_cppm_docs.md)


## E

### `EXPAND`

```
#define PARENS ()
#define EXPAND(...) EXPAND4(EXPAND4(EXPAND4(EXPAND4(__VA_ARGS__))))
#define EXPAND4(...) EXPAND3(EXPAND3(EXPAND3(EXPAND3(__VA_ARGS__...
```

[↑ Back to docs](float_cast_cppm_docs.md)

### `EXPAND1`

```
#define EXPAND3(...) EXPAND2(EXPAND2(EXPAND2(EXPAND2(__VA_ARGS__))))
#define EXPAND2(...) EXPAND1(EXPAND1(EXPAND1(EXPAND1(__VA_ARGS__))))
#define EXPA...
```

[↑ Back to docs](float_cast_cppm_docs.md)

### `EXPAND2`

```
#define EXPAND4(...) EXPAND3(EXPAND3(EXPAND3(EXPAND3(__VA_ARGS__))))
#define EXPAND3(...) EXPAND2(EXPAND2(EXPAND2(EXPAND2(__VA_ARGS__))))
#define EXPA...
```

[↑ Back to docs](float_cast_cppm_docs.md)

### `EXPAND3`

```
#define EXPAND(...) EXPAND4(EXPAND4(EXPAND4(EXPAND4(__VA_ARGS__))))
#define EXPAND4(...) EXPAND3(EXPAND3(EXPAND3(EXPAND3(__VA_ARGS__))))
#define EXPAN...
```

[↑ Back to docs](float_cast_cppm_docs.md)

### `EXPAND4`

```
#define PARENS ()
#define EXPAND(...) EXPAND4(EXPAND4(EXPAND4(EXPAND4(__VA_ARGS__))))
#define EXPAND4(...) EXPAND3(EXPAND3(EXPAND3(EXPAND3(__VA_ARGS__...
```

[↑ Back to docs](float_cast_cppm_docs.md)

### `either`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](float_cast_cppm_docs.md)

### `except`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](float_cast_cppm_docs.md)

### `export`

```

export module infinity_core:float_cast;

```

[↑ Back to docs](float_cast_cppm_docs.md)

### `express`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](float_cast_cppm_docs.md)


## F

### `FLOAT16_TRY_CAST_TO_FIXLEN_REUSE`

```
    }
#define FLOAT16_TRY_CAST_TO_FIXLEN_REUSE(TARGET_TYPE) FLOAT_TRY_CAST_TO_FIXLEN_REUSE(Float16T, TARGET_TYPE)
#define BFLOAT16_TRY_CAST_TO_FIXLEN_...
```

[↑ Back to docs](float_cast_cppm_docs.md)

### `FLOAT_TRY_CAST_TO_FIXLEN_REUSE`

```
// reuse
#define FLOAT_TRY_CAST_TO_FIXLEN_REUSE(SOURCE_TYPE, TARGET_TYPE)                                                                             ...
```

[↑ Back to docs](float_cast_cppm_docs.md)

### `FOR_EACH`

```

// FOR_EACH
#define PARENS ()
```

[↑ Back to docs](float_cast_cppm_docs.md)

### `FOR_EACH_AGAIN`

```
#define FOR_EACH(macro, ...) __VA_OPT__(EXPAND(FOR_EACH_HELPER(macro, __VA_ARGS__)))
#define FOR_EACH_HELPER(macro, a1, ...) macro(a1) __VA_OPT__(FOR_...
```

[↑ Back to docs](float_cast_cppm_docs.md)

### `FOR_EACH_HELPER`

```
#define EXPAND1(...) __VA_ARGS__
#define FOR_EACH(macro, ...) __VA_OPT__(EXPAND(FOR_EACH_HELPER(macro, __VA_ARGS__)))
#define FOR_EACH_HELPER(macro, a...
```

[↑ Back to docs](float_cast_cppm_docs.md)

### `Float16T`

```
        case LogicalType::kFloat16: {
            return BoundCastFunc(&ColumnVectorCast::TryCastColumnVector<SourceType, Float16T, FloatTryCastToFixl...
```

[↑ Back to docs](float_cast_cppm_docs.md)

### `FloatT`

```

export struct FloatTryCastToFixlen;
export struct FloatTryCastToVarlen;
```

[↑ Back to docs](float_cast_cppm_docs.md)

### `FloatTryCastToFixlen`

```

export struct FloatTryCastToFixlen;
export struct FloatTryCastToVarlen;
```

[↑ Back to docs](float_cast_cppm_docs.md)

### `FloatTryCastToVarlen`

```
export struct FloatTryCastToFixlen;
export struct FloatTryCastToVarlen;

```

[↑ Back to docs](float_cast_cppm_docs.md)

### `false`

```
            fmt::format("Not implemented to cast from {} to {}", DataType::TypeToString<SourceType>(), DataType::TypeToString<TargetType>()));
       ...
```

[↑ Back to docs](float_cast_cppm_docs.md)

### `file`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](float_cast_cppm_docs.md)

### `float`

```

export module infinity_core:float_cast;

```

[↑ Back to docs](float_cast_cppm_docs.md)

### `float_cast`

```

export module infinity_core:float_cast;

```

[↑ Back to docs](float_cast_cppm_docs.md)

### `fmt`

```
        case LogicalType::kDecimal: {
            UnrecoverableError(fmt::format("Not implement cast from numeric to decimal128 type.", source.ToStrin...
```

[↑ Back to docs](float_cast_cppm_docs.md)

### `for`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](float_cast_cppm_docs.md)

### `format`

```
        case LogicalType::kDecimal: {
            UnrecoverableError(fmt::format("Not implement cast from numeric to decimal128 type.", source.ToStrin...
```

[↑ Back to docs](float_cast_cppm_docs.md)

### `from`

```
    if (source.type() == target.type()) {
        UnrecoverableError("Can't cast from the same type");
    }
```

[↑ Back to docs](float_cast_cppm_docs.md)


## G

### `governing`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](float_cast_cppm_docs.md)


## H

### `High`

```
inline bool FloatTryCastToVarlen::Run(DoubleT source, VarcharT &target, ColumnVector *vector_ptr) {
    // TODO: High-performance to_string implementa...
```

[↑ Back to docs](float_cast_cppm_docs.md)

### `HugeIntT`

```
        case LogicalType::kHugeInt: {
            return BoundCastFunc(&ColumnVectorCast::TryCastColumnVector<SourceType, HugeIntT, FloatTryCastToFixl...
```

[↑ Back to docs](float_cast_cppm_docs.md)

### `https`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](float_cast_cppm_docs.md)

### `hugeint`

```

// TODO: Cast from float to hugeint
template <>
```

[↑ Back to docs](float_cast_cppm_docs.md)


## I

### `Inc`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](float_cast_cppm_docs.md)

### `InfiniFlow`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](float_cast_cppm_docs.md)

### `IntegerT`

```
        case LogicalType::kInteger: {
            return BoundCastFunc(&ColumnVectorCast::TryCastColumnVector<SourceType, IntegerT, FloatTryCastToFixl...
```

[↑ Back to docs](float_cast_cppm_docs.md)

### `implement`

```
        case LogicalType::kDecimal: {
            UnrecoverableError(fmt::format("Not implement cast from numeric to decimal128 type.", source.ToStrin...
```

[↑ Back to docs](float_cast_cppm_docs.md)

### `implementation`

```
inline bool FloatTryCastToVarlen::Run(DoubleT source, VarcharT &target, ColumnVector *vector_ptr) {
    // TODO: High-performance to_string implementa...
```

[↑ Back to docs](float_cast_cppm_docs.md)

### `implemented`

```
        UnrecoverableError(
            fmt::format("Not implemented to cast from {} to {}", DataType::TypeToString<SourceType>(), DataType::TypeToStr...
```

[↑ Back to docs](float_cast_cppm_docs.md)

### `implied`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](float_cast_cppm_docs.md)

### `import`

```

import :bound_cast_func;
import :vector_buffer;
```

[↑ Back to docs](float_cast_cppm_docs.md)

### `infinity`

```

export module infinity_core:float_cast;

```

[↑ Back to docs](float_cast_cppm_docs.md)

### `infinity_core`

```

export module infinity_core:float_cast;

```

[↑ Back to docs](float_cast_cppm_docs.md)

### `infinity_exception`

```
import :column_vector_cast;
import :infinity_exception;
import :column_vector;
```

[↑ Back to docs](float_cast_cppm_docs.md)

### `inline`

```
export template <class SourceType>
inline BoundCastFunc BindFloatCast(const DataType &source, const DataType &target) {
    if (source.type() == targe...
```

[↑ Back to docs](float_cast_cppm_docs.md)

### `internal_types`

```

import internal_types;
import data_type;
```

[↑ Back to docs](float_cast_cppm_docs.md)


## K

### `KIND`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](float_cast_cppm_docs.md)


## L

### `LICENSE`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](float_cast_cppm_docs.md)

### `License`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](float_cast_cppm_docs.md)

### `Licensed`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](float_cast_cppm_docs.md)

### `LogicalType`

```
    switch (target.type()) {
        case LogicalType::kTinyInt: {
            return BoundCastFunc(&ColumnVectorCast::TryCastColumnVector<SourceType,...
```

[↑ Back to docs](float_cast_cppm_docs.md)

### `language`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](float_cast_cppm_docs.md)

### `law`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](float_cast_cppm_docs.md)

### `licenses`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](float_cast_cppm_docs.md)

### `limitations`

```
// See the License for the specific language governing permissions and
// limitations under the License.

```

[↑ Back to docs](float_cast_cppm_docs.md)

### `logical_type`

```
import data_type;
import logical_type;

```

[↑ Back to docs](float_cast_cppm_docs.md)


## M

### `macro`

```
#define EXPAND1(...) __VA_ARGS__
#define FOR_EACH(macro, ...) __VA_OPT__(EXPAND(FOR_EACH_HELPER(macro, __VA_ARGS__)))
#define FOR_EACH_HELPER(macro, a...
```

[↑ Back to docs](float_cast_cppm_docs.md)

### `may`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](float_cast_cppm_docs.md)

### `module`

```

export module infinity_core:float_cast;

```

[↑ Back to docs](float_cast_cppm_docs.md)


## N

### `Not`

```
        case LogicalType::kDecimal: {
            UnrecoverableError(fmt::format("Not implement cast from numeric to decimal128 type.", source.ToStrin...
```

[↑ Back to docs](float_cast_cppm_docs.md)

### `NotSupport`

```
        case LogicalType::kEmbedding: {
            Status status = Status::NotSupport(fmt::format("Attempt to cast from {} to {}", source.ToString(),...
```

[↑ Back to docs](float_cast_cppm_docs.md)

### `namespace`

```

namespace infinity {

```

[↑ Back to docs](float_cast_cppm_docs.md)

### `nearbyint`

```
    }
    target = std::nearbyint(source);
    if (source > 0 && target < 0) {
```

[↑ Back to docs](float_cast_cppm_docs.md)

### `needed`

```
inline bool FloatTryCastToVarlen::Run(DoubleT source, VarcharT &target, ColumnVector *vector_ptr) {
    // TODO: High-performance to_string implementa...
```

[↑ Back to docs](float_cast_cppm_docs.md)

### `not`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](float_cast_cppm_docs.md)

### `nullptr`

```
    }
    return BoundCastFunc(nullptr);
}
```

[↑ Back to docs](float_cast_cppm_docs.md)

### `numeric`

```
        case LogicalType::kDecimal: {
            UnrecoverableError(fmt::format("Not implement cast from numeric to decimal128 type.", source.ToStrin...
```

[↑ Back to docs](float_cast_cppm_docs.md)


## O

### `obtain`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](float_cast_cppm_docs.md)

### `org`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](float_cast_cppm_docs.md)

### `other`

```

// Cast FloatT to other numeric type
template <>
```

[↑ Back to docs](float_cast_cppm_docs.md)


## P

### `PARENS`

```
// FOR_EACH
#define PARENS ()
#define EXPAND(...) EXPAND4(EXPAND4(EXPAND4(EXPAND4(__VA_ARGS__))))
```

[↑ Back to docs](float_cast_cppm_docs.md)

### `performance`

```
inline bool FloatTryCastToVarlen::Run(DoubleT source, VarcharT &target, ColumnVector *vector_ptr) {
    // TODO: High-performance to_string implementa...
```

[↑ Back to docs](float_cast_cppm_docs.md)

### `permissions`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](float_cast_cppm_docs.md)


## R

### `RecoverableError`

```
            Status status = Status::NotSupport(fmt::format("Attempt to cast from {} to {}", source.ToString(), target.ToString()));
            Recove...
```

[↑ Back to docs](float_cast_cppm_docs.md)

### `Run`

```
    template <typename SourceType, typename TargetType>
    static inline bool Run(SourceType, TargetType &) {
        UnrecoverableError(
```

[↑ Back to docs](float_cast_cppm_docs.md)

### `required`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](float_cast_cppm_docs.md)

### `reserved`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](float_cast_cppm_docs.md)

### `return`

```
        case LogicalType::kTinyInt: {
            return BoundCastFunc(&ColumnVectorCast::TryCastColumnVector<SourceType, TinyIntT, FloatTryCastToFixl...
```

[↑ Back to docs](float_cast_cppm_docs.md)

### `reuse`

```

// reuse
#define FLOAT_TRY_CAST_TO_FIXLEN_REUSE(SOURCE_TYPE, TARGET_TYPE)                                                                            ...
```

[↑ Back to docs](float_cast_cppm_docs.md)

### `rights`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](float_cast_cppm_docs.md)


## S

### `SOURCE_TYPE`

```
// reuse
#define FLOAT_TRY_CAST_TO_FIXLEN_REUSE(SOURCE_TYPE, TARGET_TYPE)                                                                             ...
```

[↑ Back to docs](float_cast_cppm_docs.md)

### `See`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](float_cast_cppm_docs.md)

### `SmallIntT`

```
        case LogicalType::kSmallInt: {
            return BoundCastFunc(&ColumnVectorCast::TryCastColumnVector<SourceType, SmallIntT, FloatTryCastToFi...
```

[↑ Back to docs](float_cast_cppm_docs.md)

### `SourceType`

```

export template <class SourceType>
inline BoundCastFunc BindFloatCast(const DataType &source, const DataType &target) {
```

[↑ Back to docs](float_cast_cppm_docs.md)

### `Status`

```
        case LogicalType::kEmbedding: {
            Status status = Status::NotSupport(fmt::format("Attempt to cast from {} to {}", source.ToString(),...
```

[↑ Back to docs](float_cast_cppm_docs.md)

### `same`

```
    if (source.type() == target.type()) {
        UnrecoverableError("Can't cast from the same type");
    }
```

[↑ Back to docs](float_cast_cppm_docs.md)

### `size`

```
    std::string tmp_str = std::to_string(source);
    vector_ptr->AppendVarcharInner({tmp_str.data(), tmp_str.size()}, target);
    return true;
```

[↑ Back to docs](float_cast_cppm_docs.md)

### `software`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](float_cast_cppm_docs.md)

### `source`

```
export template <class SourceType>
inline BoundCastFunc BindFloatCast(const DataType &source, const DataType &target) {
    if (source.type() == targe...
```

[↑ Back to docs](float_cast_cppm_docs.md)

### `specific`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](float_cast_cppm_docs.md)

### `static`

```
    template <typename SourceType, typename TargetType>
    static inline bool Run(SourceType, TargetType &) {
        UnrecoverableError(
```

[↑ Back to docs](float_cast_cppm_docs.md)

### `static_cast`

```
    }
    target = static_cast<u8>(source);
    return true;
```

[↑ Back to docs](float_cast_cppm_docs.md)

### `status`

```
import :column_vector;
import :status;

```

[↑ Back to docs](float_cast_cppm_docs.md)

### `std`

```
    }
    target = std::nearbyint(source);
    if (source > 0 && target < 0) {
```

[↑ Back to docs](float_cast_cppm_docs.md)

### `string`

```
inline bool FloatTryCastToVarlen::Run(FloatT source, VarcharT &target, ColumnVector *vector_ptr) {
    std::string tmp_str = std::to_string(source);
 ...
```

[↑ Back to docs](float_cast_cppm_docs.md)

### `struct`

```

export struct FloatTryCastToFixlen;
export struct FloatTryCastToVarlen;
```

[↑ Back to docs](float_cast_cppm_docs.md)

### `support`

```
        UnrecoverableError(
            fmt::format("Not support to cast from {} to {}", DataType::TypeToString<SourceType>(), DataType::TypeToString<...
```

[↑ Back to docs](float_cast_cppm_docs.md)

### `switch`

```
    }
    switch (target.type()) {
        case LogicalType::kTinyInt: {
```

[↑ Back to docs](float_cast_cppm_docs.md)


## T

### `TARGET_TYPE`

```
// reuse
#define FLOAT_TRY_CAST_TO_FIXLEN_REUSE(SOURCE_TYPE, TARGET_TYPE)                                                                             ...
```

[↑ Back to docs](float_cast_cppm_docs.md)

### `TODO`

```

// TODO: Cast from float to hugeint
template <>
```

[↑ Back to docs](float_cast_cppm_docs.md)

### `TargetType`

```
struct FloatTryCastToFixlen {
    template <typename SourceType, typename TargetType>
    static inline bool Run(SourceType, TargetType &) {
```

[↑ Back to docs](float_cast_cppm_docs.md)

### `TinyIntT`

```
        case LogicalType::kTinyInt: {
            return BoundCastFunc(&ColumnVectorCast::TryCastColumnVector<SourceType, TinyIntT, FloatTryCastToFixl...
```

[↑ Back to docs](float_cast_cppm_docs.md)

### `ToString`

```
        case LogicalType::kDecimal: {
            UnrecoverableError(fmt::format("Not implement cast from numeric to decimal128 type.", source.ToStrin...
```

[↑ Back to docs](float_cast_cppm_docs.md)

### `TryCastColumnVector`

```
        case LogicalType::kTinyInt: {
            return BoundCastFunc(&ColumnVectorCast::TryCastColumnVector<SourceType, TinyIntT, FloatTryCastToFixl...
```

[↑ Back to docs](float_cast_cppm_docs.md)

### `TryCastColumnVectorToVarlen`

```
        case LogicalType::kVarchar: {
            return BoundCastFunc(&ColumnVectorCast::TryCastColumnVectorToVarlen<SourceType, VarcharT, FloatTryCa...
```

[↑ Back to docs](float_cast_cppm_docs.md)

### `TypeToString`

```
        UnrecoverableError(
            fmt::format("Not implemented to cast from {} to {}", DataType::TypeToString<SourceType>(), DataType::TypeToStr...
```

[↑ Back to docs](float_cast_cppm_docs.md)

### `target`

```
export template <class SourceType>
inline BoundCastFunc BindFloatCast(const DataType &source, const DataType &target) {
    if (source.type() == targe...
```

[↑ Back to docs](float_cast_cppm_docs.md)

### `template`

```

export template <class SourceType>
inline BoundCastFunc BindFloatCast(const DataType &source, const DataType &target) {
```

[↑ Back to docs](float_cast_cppm_docs.md)

### `the`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](float_cast_cppm_docs.md)

### `this`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](float_cast_cppm_docs.md)

### `tmp_str`

```
inline bool FloatTryCastToVarlen::Run(FloatT source, VarcharT &target, ColumnVector *vector_ptr) {
    std::string tmp_str = std::to_string(source);
 ...
```

[↑ Back to docs](float_cast_cppm_docs.md)

### `to_string`

```
inline bool FloatTryCastToVarlen::Run(FloatT source, VarcharT &target, ColumnVector *vector_ptr) {
    std::string tmp_str = std::to_string(source);
 ...
```

[↑ Back to docs](float_cast_cppm_docs.md)

### `true`

```
    target = static_cast<u8>(source);
    return true;
}
```

[↑ Back to docs](float_cast_cppm_docs.md)

### `type`

```

import internal_types;
import data_type;
```

[↑ Back to docs](float_cast_cppm_docs.md)

### `typename`

```
struct FloatTryCastToFixlen {
    template <typename SourceType, typename TargetType>
    static inline bool Run(SourceType, TargetType &) {
```

[↑ Back to docs](float_cast_cppm_docs.md)


## U

### `Unless`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](float_cast_cppm_docs.md)

### `UnrecoverableError`

```
    if (source.type() == target.type()) {
        UnrecoverableError("Can't cast from the same type");
    }
```

[↑ Back to docs](float_cast_cppm_docs.md)

### `under`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](float_cast_cppm_docs.md)

### `use`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](float_cast_cppm_docs.md)


## V

### `VarcharT`

```
        case LogicalType::kVarchar: {
            return BoundCastFunc(&ColumnVectorCast::TryCastColumnVectorToVarlen<SourceType, VarcharT, FloatTryCa...
```

[↑ Back to docs](float_cast_cppm_docs.md)

### `Version`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](float_cast_cppm_docs.md)

### `varlen`

```

// Cast FloatT to varlen type
template <>
```

[↑ Back to docs](float_cast_cppm_docs.md)

### `vector_buffer`

```
import :bound_cast_func;
import :vector_buffer;
import :column_vector_cast;
```

[↑ Back to docs](float_cast_cppm_docs.md)

### `vector_ptr`

```
template <>
inline bool FloatTryCastToVarlen::Run(FloatT source, VarcharT &target, ColumnVector *vector_ptr) {
    std::string tmp_str = std::to_strin...
```

[↑ Back to docs](float_cast_cppm_docs.md)


## W

### `WARRANTIES`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](float_cast_cppm_docs.md)

### `WITHOUT`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](float_cast_cppm_docs.md)

### `with`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](float_cast_cppm_docs.md)

### `writing`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](float_cast_cppm_docs.md)

### `www`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](float_cast_cppm_docs.md)


## Y

### `You`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](float_cast_cppm_docs.md)

### `you`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](float_cast_cppm_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
