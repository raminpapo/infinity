# Keywords Index: null_value.cppm

**Source:** `src/storage/column_vector/null_value.cppm`
**Total Keywords:** 150

---


## A

### `ANY`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](null_value_cppm_docs.md)

### `All`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](null_value_cppm_docs.md)

### `Apache`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](null_value_cppm_docs.md)

### `agreed`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](null_value_cppm_docs.md)

### `and`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](null_value_cppm_docs.md)

### `apache`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](null_value_cppm_docs.md)

### `applicable`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](null_value_cppm_docs.md)

### `auto`

```
inline MixedT NullValue() {
    auto null_value = MixedT::MakeNull();
    return null_value;
```

[↑ Back to docs](null_value_cppm_docs.md)


## B

### `BASIS`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](null_value_cppm_docs.md)

### `BFloat16T`

```
template <>
inline BFloat16T NullValue() {
    return std::numeric_limits<BFloat16T>::infinity();
```

[↑ Back to docs](null_value_cppm_docs.md)

### `BigIntT`

```
template <>
inline BigIntT NullValue() {
    return std::numeric_limits<i64>::infinity();
```

[↑ Back to docs](null_value_cppm_docs.md)

### `BitmapT`

```
// template <>
// inline BitmapT NullValue() {
//     BitmapT bitmap;
```

[↑ Back to docs](null_value_cppm_docs.md)

### `BlobT`

```
// template <>
// inline BlobT NullValue() {
//     BlobT blob;
```

[↑ Back to docs](null_value_cppm_docs.md)

### `BooleanT`

```
template <>
inline BooleanT NullValue() {
    return false;
```

[↑ Back to docs](null_value_cppm_docs.md)

### `BoxT`

```
template <>
inline BoxT NullValue() {
    PointT p1(std::numeric_limits<f64>::infinity(), std::numeric_limits<f64>::infinity());
```

[↑ Back to docs](null_value_cppm_docs.md)

### `bitmap`

```
// inline BitmapT NullValue() {
//     BitmapT bitmap;
//     bitmap.ptr = u64_ptr_inf;
```

[↑ Back to docs](null_value_cppm_docs.md)

### `blob`

```
// inline BlobT NullValue() {
//     BlobT blob;
//     blob.size = u64_inf;
```

[↑ Back to docs](null_value_cppm_docs.md)

### `bounding_box`

```
//     PointT null_point = PointT(std::numeric_limits<f64>::infinity(), std::numeric_limits<f64>::infinity());
//     polygon.bounding_box.upper_left....
```

[↑ Back to docs](null_value_cppm_docs.md)


## C

### `CONDITIONS`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](null_value_cppm_docs.md)

### `CircleT`

```
template <>
inline CircleT NullValue() {
    return CircleT(PointT(std::numeric_limits<f64>::infinity(), std::numeric_limits<f64>::infinity()), std::n...
```

[↑ Back to docs](null_value_cppm_docs.md)

### `Copyright`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](null_value_cppm_docs.md)

### `char`

```
template <>
inline VarcharT NullValue() {
    return VarcharT();
```

[↑ Back to docs](null_value_cppm_docs.md)

### `compliance`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](null_value_cppm_docs.md)

### `copy`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](null_value_cppm_docs.md)

### `count`

```
//     polygon.ptr = std::numeric_limits<char *>::infinity();
//     polygon.point_count = u64_inf;
//     PointT null_point = PointT(std::numeric_lim...
```

[↑ Back to docs](null_value_cppm_docs.md)


## D

### `DataType`

```
inline ValueType NullValue() {
    UnrecoverableError(DataType::TypeToString<ValueType>() + " doesn't have null value.");
    return ValueType();
```

[↑ Back to docs](null_value_cppm_docs.md)

### `DateT`

```
template <>
inline DateT NullValue() {
    return DateT(std::numeric_limits<i32>::infinity());
```

[↑ Back to docs](null_value_cppm_docs.md)

### `DateTimeT`

```
template <>
inline DateTimeT NullValue() {
    return DateTimeT(std::numeric_limits<i32>::infinity(), std::numeric_limits<i32>::infinity());
```

[↑ Back to docs](null_value_cppm_docs.md)

### `DecimalT`

```
template <>
inline DecimalT NullValue() {
    return DecimalT(std::numeric_limits<i64>::infinity(), std::numeric_limits<i64>::infinity());
```

[↑ Back to docs](null_value_cppm_docs.md)

### `DoubleT`

```
template <>
inline DoubleT NullValue() {
    return std::numeric_limits<f64>::infinity();
```

[↑ Back to docs](null_value_cppm_docs.md)

### `data_type`

```
import internal_types;
import data_type;

```

[↑ Back to docs](null_value_cppm_docs.md)

### `dim`

```
template <typename ElemType>
inline void SetEmbeddingNullValue(ElemType *ptr, size_t dim) {
    for (size_t i = 0; i < dim; ++i) {
```

[↑ Back to docs](null_value_cppm_docs.md)

### `distributed`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](null_value_cppm_docs.md)

### `doesn`

```
inline ValueType NullValue() {
    UnrecoverableError(DataType::TypeToString<ValueType>() + " doesn't have null value.");
    return ValueType();
```

[↑ Back to docs](null_value_cppm_docs.md)


## E

### `ElemType`

```

template <typename ElemType>
inline void SetEmbeddingNullValue(ElemType *ptr, size_t dim) {
```

[↑ Back to docs](null_value_cppm_docs.md)

### `EmbeddingT`

```
template <>
inline EmbeddingT NullValue() {
    char *ptr = std::numeric_limits<char *>::infinity();
```

[↑ Back to docs](null_value_cppm_docs.md)

### `either`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](null_value_cppm_docs.md)

### `embedding`

```
    char *ptr = std::numeric_limits<char *>::infinity();
    EmbeddingT embedding(std::move(ptr), false);
    return embedding;
```

[↑ Back to docs](null_value_cppm_docs.md)

### `except`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](null_value_cppm_docs.md)

### `export`

```

export module infinity_core:null_value;

```

[↑ Back to docs](null_value_cppm_docs.md)

### `express`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](null_value_cppm_docs.md)


## F

### `Float16T`

```
template <>
inline Float16T NullValue() {
    return std::numeric_limits<Float16T>::infinity();
```

[↑ Back to docs](null_value_cppm_docs.md)

### `FloatT`

```
template <>
inline FloatT NullValue() {
    return std::numeric_limits<f32>::infinity();
```

[↑ Back to docs](null_value_cppm_docs.md)

### `f32`

```
inline FloatT NullValue() {
    return std::numeric_limits<f32>::infinity();
}
```

[↑ Back to docs](null_value_cppm_docs.md)

### `f64`

```
inline DoubleT NullValue() {
    return std::numeric_limits<f64>::infinity();
}
```

[↑ Back to docs](null_value_cppm_docs.md)

### `false`

```
inline BooleanT NullValue() {
    return false;
}
```

[↑ Back to docs](null_value_cppm_docs.md)

### `file`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](null_value_cppm_docs.md)

### `for`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](null_value_cppm_docs.md)


## G

### `governing`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](null_value_cppm_docs.md)


## H

### `HugeIntT`

```
template <>
inline HugeIntT NullValue() {
    HugeIntT value;
```

[↑ Back to docs](null_value_cppm_docs.md)

### `have`

```
inline ValueType NullValue() {
    UnrecoverableError(DataType::TypeToString<ValueType>() + " doesn't have null value.");
    return ValueType();
```

[↑ Back to docs](null_value_cppm_docs.md)

### `https`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](null_value_cppm_docs.md)


## I

### `Inc`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](null_value_cppm_docs.md)

### `InfiniFlow`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](null_value_cppm_docs.md)

### `IntegerT`

```
template <>
inline IntegerT NullValue() {
    return std::numeric_limits<i32>::infinity();
```

[↑ Back to docs](null_value_cppm_docs.md)

### `IntervalT`

```
template <>
inline IntervalT NullValue() {
    IntervalT interval;
```

[↑ Back to docs](null_value_cppm_docs.md)

### `i16`

```
inline SmallIntT NullValue() {
    return std::numeric_limits<i16>::infinity();
}
```

[↑ Back to docs](null_value_cppm_docs.md)

### `i32`

```
inline IntegerT NullValue() {
    return std::numeric_limits<i32>::infinity();
}
```

[↑ Back to docs](null_value_cppm_docs.md)

### `i64`

```
inline BigIntT NullValue() {
    return std::numeric_limits<i64>::infinity();
}
```

[↑ Back to docs](null_value_cppm_docs.md)

### `implied`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](null_value_cppm_docs.md)

### `import`

```

import :infinity_exception;

```

[↑ Back to docs](null_value_cppm_docs.md)

### `infinity`

```

export module infinity_core:null_value;

```

[↑ Back to docs](null_value_cppm_docs.md)

### `infinity_core`

```

export module infinity_core:null_value;

```

[↑ Back to docs](null_value_cppm_docs.md)

### `infinity_exception`

```

import :infinity_exception;

```

[↑ Back to docs](null_value_cppm_docs.md)

### `inline`

```
template <typename ValueType>
inline ValueType NullValue() {
    UnrecoverableError(DataType::TypeToString<ValueType>() + " doesn't have null value.")...
```

[↑ Back to docs](null_value_cppm_docs.md)

### `internal_types`

```

import internal_types;
import data_type;
```

[↑ Back to docs](null_value_cppm_docs.md)

### `interval`

```
inline IntervalT NullValue() {
    IntervalT interval;
    interval.value = std::numeric_limits<i32>::infinity();
```

[↑ Back to docs](null_value_cppm_docs.md)


## K

### `KIND`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](null_value_cppm_docs.md)


## L

### `LICENSE`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](null_value_cppm_docs.md)

### `License`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](null_value_cppm_docs.md)

### `Licensed`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](null_value_cppm_docs.md)

### `LineSegT`

```
template <>
inline LineSegT NullValue() {
    PointT p1(std::numeric_limits<f64>::infinity(), std::numeric_limits<f64>::infinity());
```

[↑ Back to docs](null_value_cppm_docs.md)

### `LineT`

```
template <>
inline LineT NullValue() {
    return LineT(std::numeric_limits<f64>::infinity(), std::numeric_limits<f64>::infinity(), std::numeric_limit...
```

[↑ Back to docs](null_value_cppm_docs.md)

### `language`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](null_value_cppm_docs.md)

### `law`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](null_value_cppm_docs.md)

### `licenses`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](null_value_cppm_docs.md)

### `limitations`

```
// See the License for the specific language governing permissions and
// limitations under the License.

```

[↑ Back to docs](null_value_cppm_docs.md)

### `lower`

```
    HugeIntT value;
    value.lower = std::numeric_limits<i64>::infinity();
    value.upper = std::numeric_limits<i64>::infinity();
```

[↑ Back to docs](null_value_cppm_docs.md)

### `lower_right`

```
//     polygon.bounding_box.upper_left.y = std::numeric_limits<f64>::infinity();
//     polygon.bounding_box.lower_right.x = std::numeric_limits<f64>:...
```

[↑ Back to docs](null_value_cppm_docs.md)


## M

### `MakeNull`

```
inline MixedT NullValue() {
    auto null_value = MixedT::MakeNull();
    return null_value;
```

[↑ Back to docs](null_value_cppm_docs.md)

### `MixedT`

```
template <>
inline MixedT NullValue() {
    auto null_value = MixedT::MakeNull();
```

[↑ Back to docs](null_value_cppm_docs.md)

### `may`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](null_value_cppm_docs.md)

### `module`

```

export module infinity_core:null_value;

```

[↑ Back to docs](null_value_cppm_docs.md)

### `move`

```
    char *ptr = std::numeric_limits<char *>::infinity();
    EmbeddingT embedding(std::move(ptr), false);
    return embedding;
```

[↑ Back to docs](null_value_cppm_docs.md)


## N

### `NullValue`

```
template <typename ValueType>
inline ValueType NullValue() {
    UnrecoverableError(DataType::TypeToString<ValueType>() + " doesn't have null value.")...
```

[↑ Back to docs](null_value_cppm_docs.md)

### `namespace`

```

export namespace infinity {

```

[↑ Back to docs](null_value_cppm_docs.md)

### `not`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](null_value_cppm_docs.md)

### `null`

```

export module infinity_core:null_value;

```

[↑ Back to docs](null_value_cppm_docs.md)

### `null_point`

```
//     polygon.point_count = u64_inf;
//     PointT null_point = PointT(std::numeric_limits<f64>::infinity(), std::numeric_limits<f64>::infinity());
/...
```

[↑ Back to docs](null_value_cppm_docs.md)

### `null_value`

```

export module infinity_core:null_value;

```

[↑ Back to docs](null_value_cppm_docs.md)

### `numeric_limits`

```
inline u8 NullValue() {
    return std::numeric_limits<u8>::infinity();
}
```

[↑ Back to docs](null_value_cppm_docs.md)


## O

### `obtain`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](null_value_cppm_docs.md)

### `org`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](null_value_cppm_docs.md)


## P

### `PathT`

```
// template <>
// inline PathT NullValue() {
//     PathT path(std::numeric_limits<u32>::infinity(), std::numeric_limits<i32>::infinity());
```

[↑ Back to docs](null_value_cppm_docs.md)

### `PointT`

```
template <>
inline PointT NullValue() {
    return PointT(std::numeric_limits<f64>::infinity(), std::numeric_limits<f64>::infinity());
```

[↑ Back to docs](null_value_cppm_docs.md)

### `PolygonT`

```
// template <>
// inline PolygonT NullValue() {
//     PolygonT polygon;
```

[↑ Back to docs](null_value_cppm_docs.md)

### `path`

```
// inline PathT NullValue() {
//     PathT path(std::numeric_limits<u32>::infinity(), std::numeric_limits<i32>::infinity());
//     path.ptr = std::nu...
```

[↑ Back to docs](null_value_cppm_docs.md)

### `permissions`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](null_value_cppm_docs.md)

### `point_count`

```
//     polygon.ptr = std::numeric_limits<char *>::infinity();
//     polygon.point_count = u64_inf;
//     PointT null_point = PointT(std::numeric_lim...
```

[↑ Back to docs](null_value_cppm_docs.md)

### `polygon`

```
// inline PolygonT NullValue() {
//     PolygonT polygon;
//     polygon.ptr = std::numeric_limits<char *>::infinity();
```

[↑ Back to docs](null_value_cppm_docs.md)

### `ptr`

```
//     PathT path(std::numeric_limits<u32>::infinity(), std::numeric_limits<i32>::infinity());
//     path.ptr = std::numeric_limits<char *>::infinity...
```

[↑ Back to docs](null_value_cppm_docs.md)


## R

### `RowID`

```
template <>
inline RowID NullValue() {
    RowID row_id;
```

[↑ Back to docs](null_value_cppm_docs.md)

### `required`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](null_value_cppm_docs.md)

### `reserved`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](null_value_cppm_docs.md)

### `return`

```
    UnrecoverableError(DataType::TypeToString<ValueType>() + " doesn't have null value.");
    return ValueType();
}
```

[↑ Back to docs](null_value_cppm_docs.md)

### `rights`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](null_value_cppm_docs.md)

### `row_id`

```
inline RowID NullValue() {
    RowID row_id;
    row_id.segment_id_ = std::numeric_limits<u32>::infinity();
```

[↑ Back to docs](null_value_cppm_docs.md)


## S

### `See`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](null_value_cppm_docs.md)

### `SetEmbeddingNullValue`

```
template <typename ElemType>
inline void SetEmbeddingNullValue(ElemType *ptr, size_t dim) {
    for (size_t i = 0; i < dim; ++i) {
```

[↑ Back to docs](null_value_cppm_docs.md)

### `SmallIntT`

```
template <>
inline SmallIntT NullValue() {
    return std::numeric_limits<i16>::infinity();
```

[↑ Back to docs](null_value_cppm_docs.md)

### `segment_id_`

```
    RowID row_id;
    row_id.segment_id_ = std::numeric_limits<u32>::infinity();
    row_id.segment_offset_ = std::numeric_limits<u32>::infinity();
```

[↑ Back to docs](null_value_cppm_docs.md)

### `segment_offset_`

```
    row_id.segment_id_ = std::numeric_limits<u32>::infinity();
    row_id.segment_offset_ = std::numeric_limits<u32>::infinity();
    return row_id;
```

[↑ Back to docs](null_value_cppm_docs.md)

### `size`

```
//     BlobT blob;
//     blob.size = u64_inf;
//     blob.ptr = std::numeric_limits<char *>::infinity();
```

[↑ Back to docs](null_value_cppm_docs.md)

### `size_t`

```
template <typename ElemType>
inline void SetEmbeddingNullValue(ElemType *ptr, size_t dim) {
    for (size_t i = 0; i < dim; ++i) {
```

[↑ Back to docs](null_value_cppm_docs.md)

### `software`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](null_value_cppm_docs.md)

### `specific`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](null_value_cppm_docs.md)

### `std`

```

import std;

```

[↑ Back to docs](null_value_cppm_docs.md)


## T

### `TimeT`

```
template <>
inline TimeT NullValue() {
    return TimeT(std::numeric_limits<i32>::infinity());
```

[↑ Back to docs](null_value_cppm_docs.md)

### `TimeUnit`

```
    interval.value = std::numeric_limits<i32>::infinity();
    interval.unit = TimeUnit::kInvalidUnit;
    return interval;
```

[↑ Back to docs](null_value_cppm_docs.md)

### `TimestampT`

```
template <>
inline TimestampT NullValue() {
    return TimestampT(std::numeric_limits<i32>::infinity(), std::numeric_limits<i32>::infinity());
```

[↑ Back to docs](null_value_cppm_docs.md)

### `TinyIntT`

```
template <>
inline TinyIntT NullValue() {
    return std::numeric_limits<i8>::infinity();
```

[↑ Back to docs](null_value_cppm_docs.md)

### `TypeToString`

```
inline ValueType NullValue() {
    UnrecoverableError(DataType::TypeToString<ValueType>() + " doesn't have null value.");
    return ValueType();
```

[↑ Back to docs](null_value_cppm_docs.md)

### `template`

```

template <typename ValueType>
inline ValueType NullValue() {
```

[↑ Back to docs](null_value_cppm_docs.md)

### `the`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](null_value_cppm_docs.md)

### `this`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](null_value_cppm_docs.md)

### `typename`

```

template <typename ValueType>
inline ValueType NullValue() {
```

[↑ Back to docs](null_value_cppm_docs.md)


## U

### `Unless`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](null_value_cppm_docs.md)

### `UnrecoverableError`

```
inline ValueType NullValue() {
    UnrecoverableError(DataType::TypeToString<ValueType>() + " doesn't have null value.");
    return ValueType();
```

[↑ Back to docs](null_value_cppm_docs.md)

### `UuidT`

```
template <>
inline UuidT NullValue() {
    UuidT uuid;
```

[↑ Back to docs](null_value_cppm_docs.md)

### `u32`

```
// inline PathT NullValue() {
//     PathT path(std::numeric_limits<u32>::infinity(), std::numeric_limits<i32>::infinity());
//     path.ptr = std::nu...
```

[↑ Back to docs](null_value_cppm_docs.md)

### `u64_inf`

```
//     polygon.ptr = std::numeric_limits<char *>::infinity();
//     polygon.point_count = u64_inf;
//     PointT null_point = PointT(std::numeric_lim...
```

[↑ Back to docs](null_value_cppm_docs.md)

### `u64_ptr_inf`

```
//     BitmapT bitmap;
//     bitmap.ptr = u64_ptr_inf;
//     bitmap.count = u64_inf;
```

[↑ Back to docs](null_value_cppm_docs.md)

### `under`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](null_value_cppm_docs.md)

### `unit`

```
    interval.value = std::numeric_limits<i32>::infinity();
    interval.unit = TimeUnit::kInvalidUnit;
    return interval;
```

[↑ Back to docs](null_value_cppm_docs.md)

### `upper`

```
    value.lower = std::numeric_limits<i64>::infinity();
    value.upper = std::numeric_limits<i64>::infinity();
    return value;
```

[↑ Back to docs](null_value_cppm_docs.md)

### `upper_left`

```
//     PointT null_point = PointT(std::numeric_limits<f64>::infinity(), std::numeric_limits<f64>::infinity());
//     polygon.bounding_box.upper_left....
```

[↑ Back to docs](null_value_cppm_docs.md)

### `use`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](null_value_cppm_docs.md)

### `uuid`

```
inline UuidT NullValue() {
    UuidT uuid;
    return uuid;
```

[↑ Back to docs](null_value_cppm_docs.md)


## V

### `ValueType`

```

template <typename ValueType>
inline ValueType NullValue() {
```

[↑ Back to docs](null_value_cppm_docs.md)

### `VarcharT`

```
template <>
inline VarcharT NullValue() {
    return VarcharT();
```

[↑ Back to docs](null_value_cppm_docs.md)

### `Version`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](null_value_cppm_docs.md)

### `value`

```

export module infinity_core:null_value;

```

[↑ Back to docs](null_value_cppm_docs.md)

### `void`

```
template <typename ElemType>
inline void SetEmbeddingNullValue(ElemType *ptr, size_t dim) {
    for (size_t i = 0; i < dim; ++i) {
```

[↑ Back to docs](null_value_cppm_docs.md)


## W

### `WARRANTIES`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](null_value_cppm_docs.md)

### `WITHOUT`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](null_value_cppm_docs.md)

### `with`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](null_value_cppm_docs.md)

### `writing`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](null_value_cppm_docs.md)

### `www`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](null_value_cppm_docs.md)


## Y

### `You`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](null_value_cppm_docs.md)

### `you`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](null_value_cppm_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
