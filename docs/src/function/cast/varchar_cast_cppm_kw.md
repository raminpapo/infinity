# Keywords Index: varchar_cast.cppm

**Source:** `src/function/cast/varchar_cast.cppm`
**Total Keywords:** 199

---


## A

### `ANY`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](varchar_cast_cppm_docs.md)

### `All`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](varchar_cast_cppm_docs.md)

### `Apache`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](varchar_cast_cppm_docs.md)

### `Attempt`

```
        case LogicalType::kVarchar: {
            UnrecoverableError("Attempt to cast from varchar to varchar");
        }
```

[↑ Back to docs](varchar_cast_cppm_docs.md)

### `agreed`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](varchar_cast_cppm_docs.md)

### `and`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](varchar_cast_cppm_docs.md)

### `apache`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](varchar_cast_cppm_docs.md)

### `applicable`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](varchar_cast_cppm_docs.md)

### `array`

```
        case LogicalType::kArray: {
            UnrecoverableError("Cast from varchar to array");
        }
```

[↑ Back to docs](varchar_cast_cppm_docs.md)

### `auto`

```
    if (source.IsInlined()) {
        auto [ptr, ec] = std::from_chars(source.short_.data_, source.short_.data_ + source.length_, target);
        if ...
```

[↑ Back to docs](varchar_cast_cppm_docs.md)


## B

### `BASIS`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](varchar_cast_cppm_docs.md)

### `BFloat16T`

```
        case LogicalType::kBFloat16: {
            return BoundCastFunc(&ColumnVectorCast::TryCastVarlenColumnVector<VarcharT, BFloat16T, TryCastVarch...
```

[↑ Back to docs](varchar_cast_cppm_docs.md)

### `BigIntT`

```
        case LogicalType::kBigInt: {
            return BoundCastFunc(&ColumnVectorCast::TryCastVarlenColumnVector<VarcharT, BigIntT, TryCastVarcharVe...
```

[↑ Back to docs](varchar_cast_cppm_docs.md)

### `BindVarcharCast`

```

export inline BoundCastFunc BindVarcharCast(const DataType &source, const DataType &target) {
    if (source.type() != LogicalType::kVarchar) {
```

[↑ Back to docs](varchar_cast_cppm_docs.md)

### `Boolean`

```
    switch (target.type()) {
        case LogicalType::kBoolean: {
            return BoundCastFunc(&ColumnVectorCast::TryCastColumnVector<VarcharT, B...
```

[↑ Back to docs](varchar_cast_cppm_docs.md)

### `BooleanT`

```
        case LogicalType::kBoolean: {
            return BoundCastFunc(&ColumnVectorCast::TryCastColumnVector<VarcharT, BooleanT, TryCastVarchar>);
  ...
```

[↑ Back to docs](varchar_cast_cppm_docs.md)

### `BoundCastFunc`

```

export inline BoundCastFunc BindVarcharCast(const DataType &source, const DataType &target) {
    if (source.type() != LogicalType::kVarchar) {
```

[↑ Back to docs](varchar_cast_cppm_docs.md)

### `bitmap`

```
            //        case kBitmap: {
            //            UnrecoverableError("Cast from varchar to bitmap");
            //        }
```

[↑ Back to docs](varchar_cast_cppm_docs.md)

### `blob`

```
            //        case kBlob: {
            //            UnrecoverableError("Cast from varchar to blob");
            //        }
```

[↑ Back to docs](varchar_cast_cppm_docs.md)

### `bool`

```
    template <typename SourceType, typename TargetType>
    static inline bool Run(const SourceType &, TargetType &) {
        UnrecoverableError(
```

[↑ Back to docs](varchar_cast_cppm_docs.md)

### `bound_cast_func`

```

import :bound_cast_func;
import :column_vector_cast;
```

[↑ Back to docs](varchar_cast_cppm_docs.md)

### `box`

```
        case LogicalType::kBox: {
            UnrecoverableError("Cast from varchar to box");
        }
```

[↑ Back to docs](varchar_cast_cppm_docs.md)

### `but`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](varchar_cast_cppm_docs.md)


## C

### `CONDITIONS`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](varchar_cast_cppm_docs.md)

### `Can`

```
        default: {
            UnrecoverableError("Can't convert varchar");
        }
```

[↑ Back to docs](varchar_cast_cppm_docs.md)

### `Cast`

```

export struct TryCastVarchar;
export struct TryCastVarcharVector;
```

[↑ Back to docs](varchar_cast_cppm_docs.md)

### `ColumnVector`

```
        case LogicalType::kBoolean: {
            return BoundCastFunc(&ColumnVectorCast::TryCastColumnVector<VarcharT, BooleanT, TryCastVarchar>);
  ...
```

[↑ Back to docs](varchar_cast_cppm_docs.md)

### `ColumnVectorCast`

```
        case LogicalType::kBoolean: {
            return BoundCastFunc(&ColumnVectorCast::TryCastColumnVector<VarcharT, BooleanT, TryCastVarchar>);
  ...
```

[↑ Back to docs](varchar_cast_cppm_docs.md)

### `Copyright`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](varchar_cast_cppm_docs.md)

### `case`

```
    switch (target.type()) {
        case LogicalType::kBoolean: {
            return BoundCastFunc(&ColumnVectorCast::TryCastColumnVector<VarcharT, B...
```

[↑ Back to docs](varchar_cast_cppm_docs.md)

### `cast`

```

export module infinity_core:varchar_cast;

```

[↑ Back to docs](varchar_cast_cppm_docs.md)

### `catch`

```
        target = std::stof(substr);
    } catch (const std::exception &e) {
        return false;
```

[↑ Back to docs](varchar_cast_cppm_docs.md)

### `char`

```

export module infinity_core:varchar_cast;

```

[↑ Back to docs](varchar_cast_cppm_docs.md)

### `circle`

```
        case LogicalType::kCircle: {
            UnrecoverableError("Cast from varchar to circle");
        }
```

[↑ Back to docs](varchar_cast_cppm_docs.md)

### `column_vector`

```
import :bound_cast_func;
import :column_vector_cast;
import :infinity_exception;
```

[↑ Back to docs](varchar_cast_cppm_docs.md)

### `column_vector_cast`

```
import :bound_cast_func;
import :column_vector_cast;
import :infinity_exception;
```

[↑ Back to docs](varchar_cast_cppm_docs.md)

### `compliance`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](varchar_cast_cppm_docs.md)

### `const`

```

export inline BoundCastFunc BindVarcharCast(const DataType &source, const DataType &target) {
    if (source.type() != LogicalType::kVarchar) {
```

[↑ Back to docs](varchar_cast_cppm_docs.md)

### `convert`

```
        default: {
            UnrecoverableError("Can't convert varchar");
        }
```

[↑ Back to docs](varchar_cast_cppm_docs.md)

### `copy`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](varchar_cast_cppm_docs.md)


## D

### `DataType`

```

export inline BoundCastFunc BindVarcharCast(const DataType &source, const DataType &target) {
    if (source.type() != LogicalType::kVarchar) {
```

[↑ Back to docs](varchar_cast_cppm_docs.md)

### `DateT`

```
        case LogicalType::kDate: {
            return BoundCastFunc(&ColumnVectorCast::TryCastVarlenColumnVector<VarcharT, DateT, TryCastVarcharVector...
```

[↑ Back to docs](varchar_cast_cppm_docs.md)

### `DateTimeT`

```
        case LogicalType::kDateTime: {
            return BoundCastFunc(&ColumnVectorCast::TryCastVarlenColumnVector<VarcharT, DateTimeT, TryCastVarch...
```

[↑ Back to docs](varchar_cast_cppm_docs.md)

### `DoubleT`

```
        case LogicalType::kDouble: {
            return BoundCastFunc(&ColumnVectorCast::TryCastVarlenColumnVector<VarcharT, DoubleT, TryCastVarcharVe...
```

[↑ Back to docs](varchar_cast_cppm_docs.md)

### `data`

```

import data_type;
import internal_types;
```

[↑ Back to docs](varchar_cast_cppm_docs.md)

### `data_`

```

import data_type;
import internal_types;
```

[↑ Back to docs](varchar_cast_cppm_docs.md)

### `data_type`

```

import data_type;
import internal_types;
```

[↑ Back to docs](varchar_cast_cppm_docs.md)

### `date`

```
inline bool TryCastVarchar::Run(const VarcharT &, DateT &) {
    UnrecoverableError("Cast from varchar to date");
    //    if (source.IsInlined()) {
```

[↑ Back to docs](varchar_cast_cppm_docs.md)

### `datetime`

```
inline bool TryCastVarchar::Run(const VarcharT &, DateTimeT &) {
    UnrecoverableError("Cast from varchar to datetime");
    return true;
```

[↑ Back to docs](varchar_cast_cppm_docs.md)

### `decimal128`

```
        case LogicalType::kDecimal: {
            UnrecoverableError(fmt::format("Not implement cast from varchar to decimal128 type.", source.ToStrin...
```

[↑ Back to docs](varchar_cast_cppm_docs.md)

### `default`

```
        }
        default: {
            UnrecoverableError("Can't convert varchar");
```

[↑ Back to docs](varchar_cast_cppm_docs.md)

### `distributed`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](varchar_cast_cppm_docs.md)


## E

### `Expect`

```
    if (source.type() != LogicalType::kVarchar) {
        UnrecoverableError(fmt::format("Expect Varchar type, but it is {}", source.ToString()));
   ...
```

[↑ Back to docs](varchar_cast_cppm_docs.md)

### `either`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](varchar_cast_cppm_docs.md)

### `else`

```
            return true;
        } else {
            return false;
```

[↑ Back to docs](varchar_cast_cppm_docs.md)

### `errc`

```
        auto [ptr, ec] = std::from_chars(source.short_.data_, source.short_.data_ + source.length_, target);
        if (ec != std::errc()) {
        ...
```

[↑ Back to docs](varchar_cast_cppm_docs.md)

### `except`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](varchar_cast_cppm_docs.md)

### `exception`

```
import :column_vector_cast;
import :infinity_exception;
import :column_vector;
```

[↑ Back to docs](varchar_cast_cppm_docs.md)

### `export`

```

export module infinity_core:varchar_cast;

```

[↑ Back to docs](varchar_cast_cppm_docs.md)

### `express`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](varchar_cast_cppm_docs.md)


## F

### `Float16T`

```
        case LogicalType::kFloat16: {
            return BoundCastFunc(&ColumnVectorCast::TryCastVarlenColumnVector<VarcharT, Float16T, TryCastVarchar...
```

[↑ Back to docs](varchar_cast_cppm_docs.md)

### `FloatT`

```
        case LogicalType::kFloat: {
            return BoundCastFunc(&ColumnVectorCast::TryCastVarlenColumnVector<VarcharT, FloatT, TryCastVarcharVect...
```

[↑ Back to docs](varchar_cast_cppm_docs.md)

### `FromString`

```
    //    if (source.IsInlined()) {
    //        target.FromString(source.prefix, source.length);
    //    } else {
```

[↑ Back to docs](varchar_cast_cppm_docs.md)

### `false`

```
            fmt::format("No implementation to cast from {} to {}", DataType::TypeToString<SourceType>(), DataType::TypeToString<TargetType>()));
     ...
```

[↑ Back to docs](varchar_cast_cppm_docs.md)

### `file`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](varchar_cast_cppm_docs.md)

### `fmt`

```
    if (source.type() != LogicalType::kVarchar) {
        UnrecoverableError(fmt::format("Expect Varchar type, but it is {}", source.ToString()));
   ...
```

[↑ Back to docs](varchar_cast_cppm_docs.md)

### `for`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](varchar_cast_cppm_docs.md)

### `format`

```
    if (source.type() != LogicalType::kVarchar) {
        UnrecoverableError(fmt::format("Expect Varchar type, but it is {}", source.ToString()));
   ...
```

[↑ Back to docs](varchar_cast_cppm_docs.md)

### `from`

```
        case LogicalType::kDecimal: {
            UnrecoverableError(fmt::format("Not implement cast from varchar to decimal128 type.", source.ToStrin...
```

[↑ Back to docs](varchar_cast_cppm_docs.md)

### `from_chars`

```
    if (source.IsInlined()) {
        auto [ptr, ec] = std::from_chars(source.short_.data_, source.short_.data_ + source.length_, target);
        if ...
```

[↑ Back to docs](varchar_cast_cppm_docs.md)


## G

### `GetVarcharInner`

```
inline bool TryCastVarcharVector::Run(const VarcharT &source, ColumnVector *source_vector, DateT &target) {
    std::span<const char> data = source_ve...
```

[↑ Back to docs](varchar_cast_cppm_docs.md)

### `governing`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](varchar_cast_cppm_docs.md)


## H

### `HugeIntT`

```
        case LogicalType::kHugeInt: {
            return BoundCastFunc(&ColumnVectorCast::TryCastColumnVector<VarcharT, HugeIntT, TryCastVarchar>);
  ...
```

[↑ Back to docs](varchar_cast_cppm_docs.md)

### `https`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](varchar_cast_cppm_docs.md)


## I

### `Inc`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](varchar_cast_cppm_docs.md)

### `InfiniFlow`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](varchar_cast_cppm_docs.md)

### `IntegerT`

```
        case LogicalType::kInteger: {
            return BoundCastFunc(&ColumnVectorCast::TryCastColumnVector<VarcharT, IntegerT, TryCastVarchar>);
  ...
```

[↑ Back to docs](varchar_cast_cppm_docs.md)

### `IntervalT`

```
        case LogicalType::kInterval: {
            return BoundCastFunc(&ColumnVectorCast::TryCastVarlenColumnVector<VarcharT, IntervalT, TryCastVarch...
```

[↑ Back to docs](varchar_cast_cppm_docs.md)

### `IsInlined`

```
inline bool TryCastVarchar::Run(const VarcharT &source, TinyIntT &target) {
    if (source.IsInlined()) {
        auto [ptr, ec] = std::from_chars(sou...
```

[↑ Back to docs](varchar_cast_cppm_docs.md)

### `i64`

```
template <>
inline bool TryCastVarcharVector::Run(const VarcharT &source, ColumnVector *source_vector, i64 &target) {
    std::span<const char> data =...
```

[↑ Back to docs](varchar_cast_cppm_docs.md)

### `implement`

```
        case LogicalType::kDecimal: {
            UnrecoverableError(fmt::format("Not implement cast from varchar to decimal128 type.", source.ToStrin...
```

[↑ Back to docs](varchar_cast_cppm_docs.md)

### `implementation`

```
        UnrecoverableError(
            fmt::format("No implementation to cast from {} to {}", DataType::TypeToString<SourceType>(), DataType::TypeToS...
```

[↑ Back to docs](varchar_cast_cppm_docs.md)

### `implied`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](varchar_cast_cppm_docs.md)

### `import`

```

import :bound_cast_func;
import :column_vector_cast;
```

[↑ Back to docs](varchar_cast_cppm_docs.md)

### `infinity`

```

export module infinity_core:varchar_cast;

```

[↑ Back to docs](varchar_cast_cppm_docs.md)

### `infinity_core`

```

export module infinity_core:varchar_cast;

```

[↑ Back to docs](varchar_cast_cppm_docs.md)

### `infinity_exception`

```
import :column_vector_cast;
import :infinity_exception;
import :column_vector;
```

[↑ Back to docs](varchar_cast_cppm_docs.md)

### `inline`

```

export inline BoundCastFunc BindVarcharCast(const DataType &source, const DataType &target) {
    if (source.type() != LogicalType::kVarchar) {
```

[↑ Back to docs](varchar_cast_cppm_docs.md)

### `int`

```
import data_type;
import internal_types;
import logical_type;
```

[↑ Back to docs](varchar_cast_cppm_docs.md)

### `integer`

```
    } else {
        // No integer isn't inline
        return false;
```

[↑ Back to docs](varchar_cast_cppm_docs.md)

### `internal_types`

```
import data_type;
import internal_types;
import logical_type;
```

[↑ Back to docs](varchar_cast_cppm_docs.md)

### `interval`

```
inline bool TryCastVarchar::Run(const VarcharT &, IntervalT &) {
    UnrecoverableError("Cast from varchar to interval");
    return true;
```

[↑ Back to docs](varchar_cast_cppm_docs.md)

### `isn`

```
    } else {
        // No tiny int isn't inline
        return false;
```

[↑ Back to docs](varchar_cast_cppm_docs.md)


## K

### `KIND`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](varchar_cast_cppm_docs.md)


## L

### `LICENSE`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](varchar_cast_cppm_docs.md)

### `License`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](varchar_cast_cppm_docs.md)

### `Licensed`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](varchar_cast_cppm_docs.md)

### `LogicalType`

```
export inline BoundCastFunc BindVarcharCast(const DataType &source, const DataType &target) {
    if (source.type() != LogicalType::kVarchar) {
      ...
```

[↑ Back to docs](varchar_cast_cppm_docs.md)

### `language`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](varchar_cast_cppm_docs.md)

### `law`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](varchar_cast_cppm_docs.md)

### `length`

```

    if (source.length_ == 4) {
        bool res = std::tolower(source.short_.data_[0]) == 't' && std::tolower(source.short_.data_[1]) == 'r' &&
```

[↑ Back to docs](varchar_cast_cppm_docs.md)

### `length_`

```

    if (source.length_ == 4) {
        bool res = std::tolower(source.short_.data_[0]) == 't' && std::tolower(source.short_.data_[1]) == 'r' &&
```

[↑ Back to docs](varchar_cast_cppm_docs.md)

### `libc`

```
    std::span<const char> data = source_vector->GetVarcharInner(source);
    // Used in libc++
    std::string substr(data.data(), data.size());
```

[↑ Back to docs](varchar_cast_cppm_docs.md)

### `libstdc`

```
    }
    // Used in libstdc++
    // auto [ptr, ec] = std::from_chars(data.data(), data.data() + data.size(), target);
```

[↑ Back to docs](varchar_cast_cppm_docs.md)

### `licenses`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](varchar_cast_cppm_docs.md)

### `limitations`

```
// See the License for the specific language governing permissions and
// limitations under the License.

```

[↑ Back to docs](varchar_cast_cppm_docs.md)

### `line`

```

export inline BoundCastFunc BindVarcharCast(const DataType &source, const DataType &target) {
    if (source.type() != LogicalType::kVarchar) {
```

[↑ Back to docs](varchar_cast_cppm_docs.md)

### `logical_type`

```
import internal_types;
import logical_type;

```

[↑ Back to docs](varchar_cast_cppm_docs.md)


## M

### `may`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](varchar_cast_cppm_docs.md)

### `mix`

```
        case LogicalType::kMixed: {
            UnrecoverableError("Cast from varchar to mix");
        }
```

[↑ Back to docs](varchar_cast_cppm_docs.md)

### `module`

```

export module infinity_core:varchar_cast;

```

[↑ Back to docs](varchar_cast_cppm_docs.md)


## N

### `Not`

```
        case LogicalType::kDecimal: {
            UnrecoverableError(fmt::format("Not implement cast from varchar to decimal128 type.", source.ToStrin...
```

[↑ Back to docs](varchar_cast_cppm_docs.md)

### `NotSupport`

```
        case LogicalType::kEmbedding: {
            RecoverableError(Status::NotSupport(fmt::format("Attempt to cast from {} to {}", source.ToString()...
```

[↑ Back to docs](varchar_cast_cppm_docs.md)

### `namespace`

```

namespace infinity {

```

[↑ Back to docs](varchar_cast_cppm_docs.md)

### `not`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](varchar_cast_cppm_docs.md)

### `nullptr`

```
    }
    return BoundCastFunc(nullptr);
}
```

[↑ Back to docs](varchar_cast_cppm_docs.md)


## O

### `obtain`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](varchar_cast_cppm_docs.md)

### `org`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](varchar_cast_cppm_docs.md)


## P

### `path`

```
            //        case kPath: {
            //            UnrecoverableError("Cast from varchar to path");
            //        }
```

[↑ Back to docs](varchar_cast_cppm_docs.md)

### `permissions`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](varchar_cast_cppm_docs.md)

### `point`

```
        case LogicalType::kPoint: {
            UnrecoverableError("Cast from varchar to point");
        }
```

[↑ Back to docs](varchar_cast_cppm_docs.md)

### `polygon`

```
            //        case kPolygon: {
            //            UnrecoverableError("Cast from varchar to polygon");
            //        }
```

[↑ Back to docs](varchar_cast_cppm_docs.md)

### `prefix`

```
    //    if (source.IsInlined()) {
    //        target.FromString(source.prefix, source.length);
    //    } else {
```

[↑ Back to docs](varchar_cast_cppm_docs.md)

### `ptr`

```
    }
    return BoundCastFunc(nullptr);
}
```

[↑ Back to docs](varchar_cast_cppm_docs.md)


## R

### `RecoverableError`

```
        case LogicalType::kEmbedding: {
            RecoverableError(Status::NotSupport(fmt::format("Attempt to cast from {} to {}", source.ToString()...
```

[↑ Back to docs](varchar_cast_cppm_docs.md)

### `RowID`

```
        }
        case LogicalType::kRowID: {
            return BoundCastFunc(&ColumnVectorCast::TryCastColumnVector<VarcharT, RowID, TryCastVarchar>...
```

[↑ Back to docs](varchar_cast_cppm_docs.md)

### `Run`

```
    template <typename SourceType, typename TargetType>
    static inline bool Run(const SourceType &, TargetType &) {
        UnrecoverableError(
```

[↑ Back to docs](varchar_cast_cppm_docs.md)

### `required`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](varchar_cast_cppm_docs.md)

### `res`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](varchar_cast_cppm_docs.md)

### `reserved`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](varchar_cast_cppm_docs.md)

### `return`

```
        case LogicalType::kBoolean: {
            return BoundCastFunc(&ColumnVectorCast::TryCastColumnVector<VarcharT, BooleanT, TryCastVarchar>);
  ...
```

[↑ Back to docs](varchar_cast_cppm_docs.md)

### `rights`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](varchar_cast_cppm_docs.md)


## S

### `See`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](varchar_cast_cppm_docs.md)

### `SmallIntT`

```
        case LogicalType::kSmallInt: {
            return BoundCastFunc(&ColumnVectorCast::TryCastColumnVector<VarcharT, SmallIntT, TryCastVarchar>);
...
```

[↑ Back to docs](varchar_cast_cppm_docs.md)

### `SourceType`

```
struct TryCastVarchar {
    template <typename SourceType, typename TargetType>
    static inline bool Run(const SourceType &, TargetType &) {
```

[↑ Back to docs](varchar_cast_cppm_docs.md)

### `Status`

```
        case LogicalType::kEmbedding: {
            RecoverableError(Status::NotSupport(fmt::format("Attempt to cast from {} to {}", source.ToString()...
```

[↑ Back to docs](varchar_cast_cppm_docs.md)

### `segment`

```
        case LogicalType::kLineSeg: {
            UnrecoverableError("Cast from varchar to line segment");
        }
```

[↑ Back to docs](varchar_cast_cppm_docs.md)

### `short_`

```
    if (source.length_ == 4) {
        bool res = std::tolower(source.short_.data_[0]) == 't' && std::tolower(source.short_.data_[1]) == 'r' &&
      ...
```

[↑ Back to docs](varchar_cast_cppm_docs.md)

### `size`

```
    // Used in libc++
    std::string substr(data.data(), data.size());
    target.FromString(substr);
```

[↑ Back to docs](varchar_cast_cppm_docs.md)

### `small`

```
    } else {
        // No small int isn't inline
        return false;
```

[↑ Back to docs](varchar_cast_cppm_docs.md)

### `software`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](varchar_cast_cppm_docs.md)

### `source`

```

export inline BoundCastFunc BindVarcharCast(const DataType &source, const DataType &target) {
    if (source.type() != LogicalType::kVarchar) {
```

[↑ Back to docs](varchar_cast_cppm_docs.md)

### `source_vector`

```
    template <typename SourceType, typename TargetType>
    static inline bool Run(const SourceType &, ColumnVector *source_vector, TargetType &) {
  ...
```

[↑ Back to docs](varchar_cast_cppm_docs.md)

### `span`

```
inline bool TryCastVarcharVector::Run(const VarcharT &source, ColumnVector *source_vector, DateT &target) {
    std::span<const char> data = source_ve...
```

[↑ Back to docs](varchar_cast_cppm_docs.md)

### `specific`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](varchar_cast_cppm_docs.md)

### `static`

```
    template <typename SourceType, typename TargetType>
    static inline bool Run(const SourceType &, TargetType &) {
        UnrecoverableError(
```

[↑ Back to docs](varchar_cast_cppm_docs.md)

### `status`

```
import :vector_buffer;
import :status;

```

[↑ Back to docs](varchar_cast_cppm_docs.md)

### `std`

```
    if (source.length_ == 4) {
        bool res = std::tolower(source.short_.data_[0]) == 't' && std::tolower(source.short_.data_[1]) == 'r' &&
      ...
```

[↑ Back to docs](varchar_cast_cppm_docs.md)

### `stod`

```
    try {
        target = std::stod(substr);
    } catch (const std::exception &e) {
```

[↑ Back to docs](varchar_cast_cppm_docs.md)

### `stof`

```
    try {
        target = std::stof(substr);
    } catch (const std::exception &e) {
```

[↑ Back to docs](varchar_cast_cppm_docs.md)

### `string`

```
    // Used in libc++
    std::string substr(data.data(), data.size());
    target.FromString(substr);
```

[↑ Back to docs](varchar_cast_cppm_docs.md)

### `struct`

```

export struct TryCastVarchar;
export struct TryCastVarcharVector;
```

[↑ Back to docs](varchar_cast_cppm_docs.md)

### `substr`

```
    // Used in libc++
    std::string substr(data.data(), data.size());
    target.FromString(substr);
```

[↑ Back to docs](varchar_cast_cppm_docs.md)

### `switch`

```
    }
    switch (target.type()) {
        case LogicalType::kBoolean: {
```

[↑ Back to docs](varchar_cast_cppm_docs.md)


## T

### `TargetType`

```
struct TryCastVarchar {
    template <typename SourceType, typename TargetType>
    static inline bool Run(const SourceType &, TargetType &) {
```

[↑ Back to docs](varchar_cast_cppm_docs.md)

### `TimeT`

```
        case LogicalType::kTime: {
            return BoundCastFunc(&ColumnVectorCast::TryCastVarlenColumnVector<VarcharT, TimeT, TryCastVarcharVector...
```

[↑ Back to docs](varchar_cast_cppm_docs.md)

### `TimestampT`

```
        case LogicalType::kTimestamp: {
            return BoundCastFunc(&ColumnVectorCast::TryCastVarlenColumnVector<VarcharT, TimestampT, TryCastVar...
```

[↑ Back to docs](varchar_cast_cppm_docs.md)

### `TinyIntT`

```
        case LogicalType::kTinyInt: {
            return BoundCastFunc(&ColumnVectorCast::TryCastColumnVector<VarcharT, TinyIntT, TryCastVarchar>);
  ...
```

[↑ Back to docs](varchar_cast_cppm_docs.md)

### `TinyT`

```

// Cast VarcharT to TinyT type
template <>
```

[↑ Back to docs](varchar_cast_cppm_docs.md)

### `ToString`

```
    if (source.type() != LogicalType::kVarchar) {
        UnrecoverableError(fmt::format("Expect Varchar type, but it is {}", source.ToString()));
   ...
```

[↑ Back to docs](varchar_cast_cppm_docs.md)

### `TryCastColumnVector`

```
        case LogicalType::kBoolean: {
            return BoundCastFunc(&ColumnVectorCast::TryCastColumnVector<VarcharT, BooleanT, TryCastVarchar>);
  ...
```

[↑ Back to docs](varchar_cast_cppm_docs.md)

### `TryCastVarchar`

```

export struct TryCastVarchar;
export struct TryCastVarcharVector;
```

[↑ Back to docs](varchar_cast_cppm_docs.md)

### `TryCastVarcharToChar`

```
export struct TryCastVarcharVector;
export struct TryCastVarcharToChar;
export struct TryCastVarcharToVarchar;
```

[↑ Back to docs](varchar_cast_cppm_docs.md)

### `TryCastVarcharToVarchar`

```
export struct TryCastVarcharToChar;
export struct TryCastVarcharToVarchar;

```

[↑ Back to docs](varchar_cast_cppm_docs.md)

### `TryCastVarcharVector`

```
export struct TryCastVarchar;
export struct TryCastVarcharVector;
export struct TryCastVarcharToChar;
```

[↑ Back to docs](varchar_cast_cppm_docs.md)

### `TryCastVarlenColumnVector`

```
        case LogicalType::kBigInt: {
            return BoundCastFunc(&ColumnVectorCast::TryCastVarlenColumnVector<VarcharT, BigIntT, TryCastVarcharVe...
```

[↑ Back to docs](varchar_cast_cppm_docs.md)

### `TypeToString`

```
        UnrecoverableError(
            fmt::format("No implementation to cast from {} to {}", DataType::TypeToString<SourceType>(), DataType::TypeToS...
```

[↑ Back to docs](varchar_cast_cppm_docs.md)

### `target`

```

export inline BoundCastFunc BindVarcharCast(const DataType &source, const DataType &target) {
    if (source.type() != LogicalType::kVarchar) {
```

[↑ Back to docs](varchar_cast_cppm_docs.md)

### `template`

```
struct TryCastVarchar {
    template <typename SourceType, typename TargetType>
    static inline bool Run(const SourceType &, TargetType &) {
```

[↑ Back to docs](varchar_cast_cppm_docs.md)

### `the`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](varchar_cast_cppm_docs.md)

### `this`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](varchar_cast_cppm_docs.md)

### `time`

```
inline bool TryCastVarchar::Run(const VarcharT &, TimeT &) {
    UnrecoverableError("Cast from varchar to time");
    return true;
```

[↑ Back to docs](varchar_cast_cppm_docs.md)

### `timestamp`

```
inline bool TryCastVarchar::Run(const VarcharT &source, TimestampT &target) {
    UnrecoverableError("Cast from varchar to timestamp");
    return tru...
```

[↑ Back to docs](varchar_cast_cppm_docs.md)

### `tiny`

```
    } else {
        // No tiny int isn't inline
        return false;
```

[↑ Back to docs](varchar_cast_cppm_docs.md)

### `tolower`

```
    if (source.length_ == 4) {
        bool res = std::tolower(source.short_.data_[0]) == 't' && std::tolower(source.short_.data_[1]) == 'r' &&
      ...
```

[↑ Back to docs](varchar_cast_cppm_docs.md)

### `true`

```
        if (res) {
            target = true;
            return true;
```

[↑ Back to docs](varchar_cast_cppm_docs.md)

### `try`

```
    std::string substr(data.data(), data.size());
    try {
        target = std::stof(substr);
```

[↑ Back to docs](varchar_cast_cppm_docs.md)

### `tuple`

```
        case LogicalType::kTuple: {
            UnrecoverableError("Cast from varchar to tuple");
        }
```

[↑ Back to docs](varchar_cast_cppm_docs.md)

### `type`

```

import data_type;
import internal_types;
```

[↑ Back to docs](varchar_cast_cppm_docs.md)

### `typename`

```
struct TryCastVarchar {
    template <typename SourceType, typename TargetType>
    static inline bool Run(const SourceType &, TargetType &) {
```

[↑ Back to docs](varchar_cast_cppm_docs.md)


## U

### `Unless`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](varchar_cast_cppm_docs.md)

### `UnrecoverableError`

```
    if (source.type() != LogicalType::kVarchar) {
        UnrecoverableError(fmt::format("Expect Varchar type, but it is {}", source.ToString()));
   ...
```

[↑ Back to docs](varchar_cast_cppm_docs.md)

### `Used`

```
    std::span<const char> data = source_vector->GetVarcharInner(source);
    // Used in libc++
    std::string substr(data.data(), data.size());
```

[↑ Back to docs](varchar_cast_cppm_docs.md)

### `under`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](varchar_cast_cppm_docs.md)

### `use`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](varchar_cast_cppm_docs.md)

### `uuid`

```
        case LogicalType::kUuid: {
            UnrecoverableError("Cast from varchar to uuid");
        }
```

[↑ Back to docs](varchar_cast_cppm_docs.md)


## V

### `Varchar`

```

export struct TryCastVarchar;
export struct TryCastVarcharVector;
```

[↑ Back to docs](varchar_cast_cppm_docs.md)

### `VarcharT`

```
export struct TryCastVarcharVector;
export struct TryCastVarcharToChar;
export struct TryCastVarcharToVarchar;
```

[↑ Back to docs](varchar_cast_cppm_docs.md)

### `Version`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](varchar_cast_cppm_docs.md)

### `varchar`

```

export module infinity_core:varchar_cast;

```

[↑ Back to docs](varchar_cast_cppm_docs.md)

### `varchar_cast`

```

export module infinity_core:varchar_cast;

```

[↑ Back to docs](varchar_cast_cppm_docs.md)

### `vector_buffer`

```
import :column_vector;
import :vector_buffer;
import :status;
```

[↑ Back to docs](varchar_cast_cppm_docs.md)


## W

### `WARRANTIES`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](varchar_cast_cppm_docs.md)

### `WITHOUT`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](varchar_cast_cppm_docs.md)

### `with`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](varchar_cast_cppm_docs.md)

### `writing`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](varchar_cast_cppm_docs.md)

### `www`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](varchar_cast_cppm_docs.md)


## Y

### `You`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](varchar_cast_cppm_docs.md)

### `you`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](varchar_cast_cppm_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
