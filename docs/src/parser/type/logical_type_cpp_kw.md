# Keywords Index: logical_type.cpp

**Source:** `src/parser/type/logical_type.cpp`
**Total Keywords:** 213

---


## A

### `ANY`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](logical_type_cpp_docs.md)

### `All`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](logical_type_cpp_docs.md)

### `Apache`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](logical_type_cpp_docs.md)

### `Array`

```
    // Nested types
    "Array",
    "Tuple",
```

[↑ Back to docs](logical_type_cpp_docs.md)

### `ArrayType`

```
    // Nested types
    sizeof(ArrayType), // Array
    4,                 // Tuple
```

[↑ Back to docs](logical_type_cpp_docs.md)

### `agreed`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](logical_type_cpp_docs.md)

### `and`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](logical_type_cpp_docs.md)

### `apache`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](logical_type_cpp_docs.md)

### `applicable`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](logical_type_cpp_docs.md)

### `array`

```
#include "type/logical_type.h"
#include "complex/array_type.h"
#include "complex/sparse_type.h"
```

[↑ Back to docs](logical_type_cpp_docs.md)

### `array_type`

```
#include "type/logical_type.h"
#include "complex/array_type.h"
#include "complex/sparse_type.h"
```

[↑ Back to docs](logical_type_cpp_docs.md)

### `auto`

```
LogicalType Str2LogicalType(const std::string &str) {
    auto iter = name2type.find(str);
    if (iter != name2type.end()) {
```

[↑ Back to docs](logical_type_cpp_docs.md)


## B

### `BASIS`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](logical_type_cpp_docs.md)

### `BF16`

```
    "Float16",
    // BF16
    "BFloat16",
```

[↑ Back to docs](logical_type_cpp_docs.md)

### `BFloat16`

```
    // BF16
    "BFloat16",

```

[↑ Back to docs](logical_type_cpp_docs.md)

### `BigInt`

```
    "Integer",
    "BigInt",
    "HugeInt",
```

[↑ Back to docs](logical_type_cpp_docs.md)

### `Bitmap`

```
    // Other
    //    "Bitmap",
    "UUID",
```

[↑ Back to docs](logical_type_cpp_docs.md)

### `Blob`

```
    "UUID",
    //    "Blob",
    "Embedding",
```

[↑ Back to docs](logical_type_cpp_docs.md)

### `Bool`

```
static const char *type2name[] = {
    // Bool
    "Boolean",
```

[↑ Back to docs](logical_type_cpp_docs.md)

### `Boolean`

```
    // Bool
    "Boolean",

```

[↑ Back to docs](logical_type_cpp_docs.md)

### `Box`

```
    "LineSegment",
    "Box",
    //    "Path",
```

[↑ Back to docs](logical_type_cpp_docs.md)

### `bfloat16`

```
    // BF16
    {"bfloat16", LogicalType::kBFloat16},

```

[↑ Back to docs](logical_type_cpp_docs.md)

### `bigint`

```
    {"int32", LogicalType::kInteger},
    {"bigint", LogicalType::kBigInt},
    {"int64", LogicalType::kBigInt},
```

[↑ Back to docs](logical_type_cpp_docs.md)

### `bool`

```
    // Bool
    {"boolean", LogicalType::kBoolean},
    {"bool", LogicalType::kBoolean},
```

[↑ Back to docs](logical_type_cpp_docs.md)

### `boolean`

```
    // Bool
    {"boolean", LogicalType::kBoolean},
    {"bool", LogicalType::kBoolean},
```

[↑ Back to docs](logical_type_cpp_docs.md)

### `box`

```
    {"linesegment", LogicalType::kLineSeg},
    {"box", LogicalType::kBox},

```

[↑ Back to docs](logical_type_cpp_docs.md)


## C

### `CONDITIONS`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](logical_type_cpp_docs.md)

### `Circle`

```
    //    "Polygon",
    "Circle",

```

[↑ Back to docs](logical_type_cpp_docs.md)

### `CommonType`

```
LogicalType GetCommonLogicalType() {
    using CommonType = std::common_type_t<T, U>;
    if constexpr (std::is_same_v<CommonType, int8_t>) {
```

[↑ Back to docs](logical_type_cpp_docs.md)

### `Copyright`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](logical_type_cpp_docs.md)

### `case`

```
    switch (column_type) {
        case EmbeddingDataType::kElemInt8: {
            return GetCommonLogicalType<T, int8_t>();
```

[↑ Back to docs](logical_type_cpp_docs.md)

### `char`

```

static const char *type2name[] = {
    // Bool
```

[↑ Back to docs](logical_type_cpp_docs.md)

### `circle`

```
    //    "Polygon",
    {"circle", LogicalType::kCircle},

```

[↑ Back to docs](logical_type_cpp_docs.md)

### `column_type`

```
template <typename T>
LogicalType GetCommonLogicalType(const EmbeddingDataType column_type) {
    switch (column_type) {
```

[↑ Back to docs](logical_type_cpp_docs.md)

### `common_type_t`

```
LogicalType GetCommonLogicalType() {
    using CommonType = std::common_type_t<T, U>;
    if constexpr (std::is_same_v<CommonType, int8_t>) {
```

[↑ Back to docs](logical_type_cpp_docs.md)

### `compat`

```
#define PARESER_USE_STD_MODULE 1
import std.compat;
#endif
```

[↑ Back to docs](logical_type_cpp_docs.md)

### `complex`

```
#include "type/logical_type.h"
#include "complex/array_type.h"
#include "complex/sparse_type.h"
```

[↑ Back to docs](logical_type_cpp_docs.md)

### `compliance`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](logical_type_cpp_docs.md)

### `const`

```

static const char *type2name[] = {
    // Bool
```

[↑ Back to docs](logical_type_cpp_docs.md)

### `constexpr`

```
    using CommonType = std::common_type_t<T, U>;
    if constexpr (std::is_same_v<CommonType, int8_t>) {
        return LogicalType::kTinyInt;
```

[↑ Back to docs](logical_type_cpp_docs.md)

### `copy`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](logical_type_cpp_docs.md)


## D

### `Date`

```

    // Date and Time
    "Date",
```

[↑ Back to docs](logical_type_cpp_docs.md)

### `DateTime`

```
    "Time",
    "DateTime",
    "Timestamp",
```

[↑ Back to docs](logical_type_cpp_docs.md)

### `Decimal`

```
    "HugeInt",
    "Decimal",
    "Float",
```

[↑ Back to docs](logical_type_cpp_docs.md)

### `Double`

```
    "Float",
    "Double",

```

[↑ Back to docs](logical_type_cpp_docs.md)

### `date`

```
    // Date and Time
    {"date", LogicalType::kDate},
    {"time", LogicalType::kTime},
```

[↑ Back to docs](logical_type_cpp_docs.md)

### `datetime`

```
    {"time", LogicalType::kTime},
    {"datetime", LogicalType::kDateTime},
    {"timestamp", LogicalType::kTimestamp},
```

[↑ Back to docs](logical_type_cpp_docs.md)

### `decimal`

```
    {"hugeint", LogicalType::kHugeInt},
    {"decimal", LogicalType::kDecimal},
    {"float", LogicalType::kFloat},
```

[↑ Back to docs](logical_type_cpp_docs.md)

### `define`

```
#ifndef PARESER_USE_STD_MODULE
#define PARESER_USE_STD_MODULE 1
import std.compat;
```

[↑ Back to docs](logical_type_cpp_docs.md)

### `distributed`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](logical_type_cpp_docs.md)

### `double`

```
    {"float32", LogicalType::kFloat},
    {"double", LogicalType::kDouble},
    {"float64", LogicalType::kDouble},
```

[↑ Back to docs](logical_type_cpp_docs.md)


## E

### `Embedding`

```
    //    "Blob",
    "Embedding",
    "RowID",
```

[↑ Back to docs](logical_type_cpp_docs.md)

### `EmbeddingDataType`

```
template <typename T>
LogicalType GetCommonLogicalType(const EmbeddingDataType column_type) {
    switch (column_type) {
```

[↑ Back to docs](logical_type_cpp_docs.md)

### `EmptyArray`

```

    "EmptyArray",

```

[↑ Back to docs](logical_type_cpp_docs.md)

### `either`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](logical_type_cpp_docs.md)

### `else`

```
        return iter->second;
    } else {
        return LogicalType::kInvalid;
```

[↑ Back to docs](logical_type_cpp_docs.md)

### `embedding`

```
    //    "Blob",
    {"embedding", LogicalType::kEmbedding},
    {"rowid", LogicalType::kRowID},
```

[↑ Back to docs](logical_type_cpp_docs.md)

### `empty`

```
    {"sparse", LogicalType::kSparse},
    {"emptyarray", LogicalType::kEmptyArray},

```

[↑ Back to docs](logical_type_cpp_docs.md)

### `emptyarray`

```
    {"sparse", LogicalType::kSparse},
    {"emptyarray", LogicalType::kEmptyArray},

```

[↑ Back to docs](logical_type_cpp_docs.md)

### `end`

```
import std.compat;
#endif

```

[↑ Back to docs](logical_type_cpp_docs.md)

### `endif`

```
import std.compat;
#endif

```

[↑ Back to docs](logical_type_cpp_docs.md)

### `except`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](logical_type_cpp_docs.md)

### `express`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](logical_type_cpp_docs.md)


## F

### `FP16`

```

    // FP16
    "Float16",
```

[↑ Back to docs](logical_type_cpp_docs.md)

### `Float`

```
    "Decimal",
    "Float",
    "Double",
```

[↑ Back to docs](logical_type_cpp_docs.md)

### `Float16`

```
    // FP16
    "Float16",
    // BF16
```

[↑ Back to docs](logical_type_cpp_docs.md)

### `file`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](logical_type_cpp_docs.md)

### `find`

```
LogicalType Str2LogicalType(const std::string &str) {
    auto iter = name2type.find(str);
    if (iter != name2type.end()) {
```

[↑ Back to docs](logical_type_cpp_docs.md)

### `float`

```
    {"decimal", LogicalType::kDecimal},
    {"float", LogicalType::kFloat},
    {"float32", LogicalType::kFloat},
```

[↑ Back to docs](logical_type_cpp_docs.md)

### `float16`

```
    // FP16
    {"float16", LogicalType::kFloat16},
    // BF16
```

[↑ Back to docs](logical_type_cpp_docs.md)

### `float32`

```
    {"float", LogicalType::kFloat},
    {"float32", LogicalType::kFloat},
    {"double", LogicalType::kDouble},
```

[↑ Back to docs](logical_type_cpp_docs.md)

### `float64`

```
    {"double", LogicalType::kDouble},
    {"float64", LogicalType::kDouble},

```

[↑ Back to docs](logical_type_cpp_docs.md)

### `for`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](logical_type_cpp_docs.md)


## G

### `Geography`

```

    // Geography
    "Point",
```

[↑ Back to docs](logical_type_cpp_docs.md)

### `GetCommonLogicalType`

```
template <typename T, typename U>
LogicalType GetCommonLogicalType() {
    using CommonType = std::common_type_t<T, U>;
```

[↑ Back to docs](logical_type_cpp_docs.md)

### `governing`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](logical_type_cpp_docs.md)


## H

### `Heterogeneous`

```

    // Heterogeneous/Mix type
    "Heterogeneous",
```

[↑ Back to docs](logical_type_cpp_docs.md)

### `HugeInt`

```
    "BigInt",
    "HugeInt",
    "Decimal",
```

[↑ Back to docs](logical_type_cpp_docs.md)

### `heterogeneous`

```

    // only used in heterogeneous type
    "Null",
```

[↑ Back to docs](logical_type_cpp_docs.md)

### `https`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](logical_type_cpp_docs.md)

### `hugeint`

```
    {"int64", LogicalType::kBigInt},
    {"hugeint", LogicalType::kHugeInt},
    {"decimal", LogicalType::kDecimal},
```

[↑ Back to docs](logical_type_cpp_docs.md)


## I

### `Inc`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](logical_type_cpp_docs.md)

### `InfiniFlow`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](logical_type_cpp_docs.md)

### `Integer`

```
    "SmallInt",
    "Integer",
    "BigInt",
```

[↑ Back to docs](logical_type_cpp_docs.md)

### `Interval`

```
    "Timestamp",
    "Interval",

```

[↑ Back to docs](logical_type_cpp_docs.md)

### `Invalid`

```

    "Invalid",
};
```

[↑ Back to docs](logical_type_cpp_docs.md)

### `ifndef`

```

#ifndef PARESER_USE_STD_MODULE
#define PARESER_USE_STD_MODULE 1
```

[↑ Back to docs](logical_type_cpp_docs.md)

### `implied`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](logical_type_cpp_docs.md)

### `import`

```
#define PARESER_USE_STD_MODULE 1
import std.compat;
#endif
```

[↑ Back to docs](logical_type_cpp_docs.md)

### `include`

```

#include "type/logical_type.h"
#include "complex/array_type.h"
```

[↑ Back to docs](logical_type_cpp_docs.md)

### `infinity`

```

namespace infinity {

```

[↑ Back to docs](logical_type_cpp_docs.md)

### `int`

```
    // Geography
    "Point",
    "Line",
```

[↑ Back to docs](logical_type_cpp_docs.md)

### `int16`

```
    {"smallint", LogicalType::kSmallInt},
    {"int16", LogicalType::kSmallInt},
    {"integer", LogicalType::kInteger},
```

[↑ Back to docs](logical_type_cpp_docs.md)

### `int16_t`

```
        return LogicalType::kTinyInt;
    } else if constexpr (std::is_same_v<CommonType, int16_t>) {
        return LogicalType::kSmallInt;
```

[↑ Back to docs](logical_type_cpp_docs.md)

### `int32`

```
    {"int", LogicalType::kInteger},
    {"int32", LogicalType::kInteger},
    {"bigint", LogicalType::kBigInt},
```

[↑ Back to docs](logical_type_cpp_docs.md)

### `int32_t`

```
        return LogicalType::kSmallInt;
    } else if constexpr (std::is_same_v<CommonType, int32_t>) {
        return LogicalType::kInteger;
```

[↑ Back to docs](logical_type_cpp_docs.md)

### `int64`

```
    {"bigint", LogicalType::kBigInt},
    {"int64", LogicalType::kBigInt},
    {"hugeint", LogicalType::kHugeInt},
```

[↑ Back to docs](logical_type_cpp_docs.md)

### `int64_t`

```

static int64_t type_size[] = {
    // Bool * 1
```

[↑ Back to docs](logical_type_cpp_docs.md)

### `int8`

```
    {"tinyint", LogicalType::kTinyInt},
    {"int8", LogicalType::kTinyInt},
    {"smallint", LogicalType::kSmallInt},
```

[↑ Back to docs](logical_type_cpp_docs.md)

### `int8_t`

```
    using CommonType = std::common_type_t<T, U>;
    if constexpr (std::is_same_v<CommonType, int8_t>) {
        return LogicalType::kTinyInt;
```

[↑ Back to docs](logical_type_cpp_docs.md)

### `integer`

```
    {"int16", LogicalType::kSmallInt},
    {"integer", LogicalType::kInteger},
    {"int", LogicalType::kInteger},
```

[↑ Back to docs](logical_type_cpp_docs.md)

### `interval`

```
    {"timestamp", LogicalType::kTimestamp},
    {"interval", LogicalType::kInterval},

```

[↑ Back to docs](logical_type_cpp_docs.md)

### `invalid`

```

    {"invalid", LogicalType::kInvalid},
};
```

[↑ Back to docs](logical_type_cpp_docs.md)

### `is_same_v`

```
    using CommonType = std::common_type_t<T, U>;
    if constexpr (std::is_same_v<CommonType, int8_t>) {
        return LogicalType::kTinyInt;
```

[↑ Back to docs](logical_type_cpp_docs.md)

### `iter`

```
LogicalType Str2LogicalType(const std::string &str) {
    auto iter = name2type.find(str);
    if (iter != name2type.end()) {
```

[↑ Back to docs](logical_type_cpp_docs.md)


## K

### `KIND`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](logical_type_cpp_docs.md)


## L

### `LICENSE`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](logical_type_cpp_docs.md)

### `License`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](logical_type_cpp_docs.md)

### `Licensed`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](logical_type_cpp_docs.md)

### `Line`

```
    "Point",
    "Line",
    "LineSegment",
```

[↑ Back to docs](logical_type_cpp_docs.md)

### `LineSegment`

```
    "Line",
    "LineSegment",
    "Box",
```

[↑ Back to docs](logical_type_cpp_docs.md)

### `LogicalType`

```

static_assert(std::size(type2name) == to_underlying_val(LogicalType::kInvalid) + 1);

```

[↑ Back to docs](logical_type_cpp_docs.md)

### `LogicalType2Str`

```

const char *LogicalType2Str(LogicalType logical_type) { return type2name[to_underlying_val(logical_type)]; }

```

[↑ Back to docs](logical_type_cpp_docs.md)

### `LogicalTypeWidth`

```

int64_t LogicalTypeWidth(LogicalType logical_type) { return type_size[to_underlying_val(logical_type)]; }

```

[↑ Back to docs](logical_type_cpp_docs.md)

### `language`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](logical_type_cpp_docs.md)

### `law`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](logical_type_cpp_docs.md)

### `licenses`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](logical_type_cpp_docs.md)

### `limitations`

```
// See the License for the specific language governing permissions and
// limitations under the License.

```

[↑ Back to docs](logical_type_cpp_docs.md)

### `line`

```
    {"point", LogicalType::kPoint},
    {"line", LogicalType::kLine},
    {"linesegment", LogicalType::kLineSeg},
```

[↑ Back to docs](logical_type_cpp_docs.md)

### `linesegment`

```
    {"line", LogicalType::kLine},
    {"linesegment", LogicalType::kLineSeg},
    {"box", LogicalType::kBox},
```

[↑ Back to docs](logical_type_cpp_docs.md)

### `logical_type`

```

#include "type/logical_type.h"
#include "complex/array_type.h"
```

[↑ Back to docs](logical_type_cpp_docs.md)


## M

### `Missing`

```
    "Null",
    "Missing",

```

[↑ Back to docs](logical_type_cpp_docs.md)

### `Mix`

```

    // Heterogeneous/Mix type
    "Heterogeneous",
```

[↑ Back to docs](logical_type_cpp_docs.md)

### `Mixed`

```
    // Heterogeneous/Mix type
    {"heterogeneous", LogicalType::kMixed},
    {"null", LogicalType::kNull},
```

[↑ Back to docs](logical_type_cpp_docs.md)

### `MultiVector`

```
    // multi-vector
    "MultiVector",

```

[↑ Back to docs](logical_type_cpp_docs.md)

### `may`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](logical_type_cpp_docs.md)

### `missing`

```
    {"null", LogicalType::kNull},
    {"missing", LogicalType::kMissing},

```

[↑ Back to docs](logical_type_cpp_docs.md)

### `multi`

```

    // multi-vector
    "MultiVector",
```

[↑ Back to docs](logical_type_cpp_docs.md)

### `multivector`

```
    // multi-vector
    {"multivector", LogicalType::kMultiVector},

```

[↑ Back to docs](logical_type_cpp_docs.md)


## N

### `Nested`

```

    // Nested types
    "Array",
```

[↑ Back to docs](logical_type_cpp_docs.md)

### `Null`

```
    // only used in heterogeneous type
    "Null",
    "Missing",
```

[↑ Back to docs](logical_type_cpp_docs.md)

### `Numeric`

```

    // Numeric
    "TinyInt",
```

[↑ Back to docs](logical_type_cpp_docs.md)

### `name2type`

```

std::unordered_map<std::string, LogicalType> name2type = {
    // Bool
```

[↑ Back to docs](logical_type_cpp_docs.md)

### `namespace`

```

namespace infinity {

```

[↑ Back to docs](logical_type_cpp_docs.md)

### `not`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](logical_type_cpp_docs.md)

### `null`

```
    {"heterogeneous", LogicalType::kMixed},
    {"null", LogicalType::kNull},
    {"missing", LogicalType::kMissing},
```

[↑ Back to docs](logical_type_cpp_docs.md)


## O

### `Other`

```

    // Other
    //    "Bitmap",
```

[↑ Back to docs](logical_type_cpp_docs.md)

### `obtain`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](logical_type_cpp_docs.md)

### `only`

```

    // only used in heterogeneous type
    "Null",
```

[↑ Back to docs](logical_type_cpp_docs.md)

### `org`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](logical_type_cpp_docs.md)


## P

### `PARESER_USE_STD_MODULE`

```

#ifndef PARESER_USE_STD_MODULE
#define PARESER_USE_STD_MODULE 1
```

[↑ Back to docs](logical_type_cpp_docs.md)

### `Path`

```
    "Box",
    //    "Path",
    //    "Polygon",
```

[↑ Back to docs](logical_type_cpp_docs.md)

### `Point`

```
    // Geography
    "Point",
    "Line",
```

[↑ Back to docs](logical_type_cpp_docs.md)

### `Polygon`

```
    //    "Path",
    //    "Polygon",
    "Circle",
```

[↑ Back to docs](logical_type_cpp_docs.md)

### `permissions`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](logical_type_cpp_docs.md)

### `point`

```
    // Geography
    {"point", LogicalType::kPoint},
    {"line", LogicalType::kLine},
```

[↑ Back to docs](logical_type_cpp_docs.md)


## R

### `RowID`

```
    "Embedding",
    "RowID",

```

[↑ Back to docs](logical_type_cpp_docs.md)

### `required`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](logical_type_cpp_docs.md)

### `reserved`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](logical_type_cpp_docs.md)

### `return`

```

const char *LogicalType2Str(LogicalType logical_type) { return type2name[to_underlying_val(logical_type)]; }

```

[↑ Back to docs](logical_type_cpp_docs.md)

### `rights`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](logical_type_cpp_docs.md)

### `rowid`

```
    {"embedding", LogicalType::kEmbedding},
    {"rowid", LogicalType::kRowID},

```

[↑ Back to docs](logical_type_cpp_docs.md)


## S

### `See`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](logical_type_cpp_docs.md)

### `SmallInt`

```
    "TinyInt",
    "SmallInt",
    "Integer",
```

[↑ Back to docs](logical_type_cpp_docs.md)

### `Sparse`

```
    // sparse
    "Sparse",

```

[↑ Back to docs](logical_type_cpp_docs.md)

### `SparseType`

```
    // sparse type
    sizeof(SparseType),

```

[↑ Back to docs](logical_type_cpp_docs.md)

### `Str2LogicalType`

```

LogicalType Str2LogicalType(const std::string &str) {
    auto iter = name2type.find(str);
```

[↑ Back to docs](logical_type_cpp_docs.md)

### `second`

```
    if (iter != name2type.end()) {
        return iter->second;
    } else {
```

[↑ Back to docs](logical_type_cpp_docs.md)

### `size`

```

static_assert(std::size(type2name) == to_underlying_val(LogicalType::kInvalid) + 1);

```

[↑ Back to docs](logical_type_cpp_docs.md)

### `sizeof`

```
    // Nested types
    sizeof(ArrayType), // Array
    4,                 // Tuple
```

[↑ Back to docs](logical_type_cpp_docs.md)

### `smallint`

```
    {"int8", LogicalType::kTinyInt},
    {"smallint", LogicalType::kSmallInt},
    {"int16", LogicalType::kSmallInt},
```

[↑ Back to docs](logical_type_cpp_docs.md)

### `software`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](logical_type_cpp_docs.md)

### `sparse`

```
#include "complex/array_type.h"
#include "complex/sparse_type.h"

```

[↑ Back to docs](logical_type_cpp_docs.md)

### `sparse_type`

```
#include "complex/array_type.h"
#include "complex/sparse_type.h"

```

[↑ Back to docs](logical_type_cpp_docs.md)

### `specific`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](logical_type_cpp_docs.md)

### `static`

```

static const char *type2name[] = {
    // Bool
```

[↑ Back to docs](logical_type_cpp_docs.md)

### `static_assert`

```

static_assert(std::size(type2name) == to_underlying_val(LogicalType::kInvalid) + 1);

```

[↑ Back to docs](logical_type_cpp_docs.md)

### `std`

```
#define PARESER_USE_STD_MODULE 1
import std.compat;
#endif
```

[↑ Back to docs](logical_type_cpp_docs.md)

### `str`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](logical_type_cpp_docs.md)

### `string`

```

    // std::string
    "Varchar",
```

[↑ Back to docs](logical_type_cpp_docs.md)

### `switch`

```
LogicalType GetCommonLogicalType(const EmbeddingDataType column_type) {
    switch (column_type) {
        case EmbeddingDataType::kElemInt8: {
```

[↑ Back to docs](logical_type_cpp_docs.md)


## T

### `Tensor`

```
    // tensor type
    "Tensor",
    "TensorArray",
```

[↑ Back to docs](logical_type_cpp_docs.md)

### `TensorArray`

```
    "Tensor",
    "TensorArray",

```

[↑ Back to docs](logical_type_cpp_docs.md)

### `Time`

```

    // Date and Time
    "Date",
```

[↑ Back to docs](logical_type_cpp_docs.md)

### `Timestamp`

```
    "DateTime",
    "Timestamp",
    "Interval",
```

[↑ Back to docs](logical_type_cpp_docs.md)

### `TinyInt`

```
    // Numeric
    "TinyInt",
    "SmallInt",
```

[↑ Back to docs](logical_type_cpp_docs.md)

### `Tuple`

```
    "Array",
    "Tuple",

```

[↑ Back to docs](logical_type_cpp_docs.md)

### `template`

```

template <typename T, typename U>
LogicalType GetCommonLogicalType() {
```

[↑ Back to docs](logical_type_cpp_docs.md)

### `tensor`

```

    // tensor type
    "Tensor",
```

[↑ Back to docs](logical_type_cpp_docs.md)

### `tensorarray`

```
    {"tensor", LogicalType::kTensor},
    {"tensorarray", LogicalType::kTensorArray},

```

[↑ Back to docs](logical_type_cpp_docs.md)

### `the`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](logical_type_cpp_docs.md)

### `this`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](logical_type_cpp_docs.md)

### `time`

```
    {"date", LogicalType::kDate},
    {"time", LogicalType::kTime},
    {"datetime", LogicalType::kDateTime},
```

[↑ Back to docs](logical_type_cpp_docs.md)

### `timestamp`

```
    {"datetime", LogicalType::kDateTime},
    {"timestamp", LogicalType::kTimestamp},
    {"interval", LogicalType::kInterval},
```

[↑ Back to docs](logical_type_cpp_docs.md)

### `tinyint`

```

    {"tinyint", LogicalType::kTinyInt},
    {"int8", LogicalType::kTinyInt},
```

[↑ Back to docs](logical_type_cpp_docs.md)

### `to_underlying_val`

```

static_assert(std::size(type2name) == to_underlying_val(LogicalType::kInvalid) + 1);

```

[↑ Back to docs](logical_type_cpp_docs.md)

### `tuple`

```
    {"array", LogicalType::kArray},
    {"tuple", LogicalType::kTuple},

```

[↑ Back to docs](logical_type_cpp_docs.md)

### `type`

```

#include "type/logical_type.h"
#include "complex/array_type.h"
```

[↑ Back to docs](logical_type_cpp_docs.md)

### `type1`

```

LogicalType GetCommonLogicalType(const EmbeddingDataType type1, const EmbeddingDataType type2) {
    switch (type1) {
```

[↑ Back to docs](logical_type_cpp_docs.md)

### `type2`

```

static const char *type2name[] = {
    // Bool
```

[↑ Back to docs](logical_type_cpp_docs.md)

### `type2name`

```

static const char *type2name[] = {
    // Bool
```

[↑ Back to docs](logical_type_cpp_docs.md)

### `type_size`

```

static int64_t type_size[] = {
    // Bool * 1
```

[↑ Back to docs](logical_type_cpp_docs.md)

### `typename`

```

template <typename T, typename U>
LogicalType GetCommonLogicalType() {
```

[↑ Back to docs](logical_type_cpp_docs.md)

### `types`

```

    // Nested types
    "Array",
```

[↑ Back to docs](logical_type_cpp_docs.md)


## U

### `UUID`

```
    //    "Bitmap",
    "UUID",
    //    "Blob",
```

[↑ Back to docs](logical_type_cpp_docs.md)

### `Unless`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](logical_type_cpp_docs.md)

### `under`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](logical_type_cpp_docs.md)

### `unordered_map`

```

std::unordered_map<std::string, LogicalType> name2type = {
    // Bool
```

[↑ Back to docs](logical_type_cpp_docs.md)

### `use`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](logical_type_cpp_docs.md)

### `used`

```

    // only used in heterogeneous type
    "Null",
```

[↑ Back to docs](logical_type_cpp_docs.md)

### `using`

```
LogicalType GetCommonLogicalType() {
    using CommonType = std::common_type_t<T, U>;
    if constexpr (std::is_same_v<CommonType, int8_t>) {
```

[↑ Back to docs](logical_type_cpp_docs.md)

### `uuid`

```
    //    "Bitmap",
    {"uuid", LogicalType::kUuid},

```

[↑ Back to docs](logical_type_cpp_docs.md)


## V

### `Varchar`

```
    // std::string
    "Varchar",

```

[↑ Back to docs](logical_type_cpp_docs.md)

### `Version`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](logical_type_cpp_docs.md)

### `varchar`

```
    // std::string
    {"varchar", LogicalType::kVarchar},

```

[↑ Back to docs](logical_type_cpp_docs.md)

### `vector`

```

    // multi-vector
    "MultiVector",
```

[↑ Back to docs](logical_type_cpp_docs.md)


## W

### `WARRANTIES`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](logical_type_cpp_docs.md)

### `WITHOUT`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](logical_type_cpp_docs.md)

### `with`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](logical_type_cpp_docs.md)

### `writing`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](logical_type_cpp_docs.md)

### `www`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](logical_type_cpp_docs.md)


## Y

### `You`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](logical_type_cpp_docs.md)

### `you`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](logical_type_cpp_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
