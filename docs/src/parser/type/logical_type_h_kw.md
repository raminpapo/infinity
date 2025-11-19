# Keywords Index: logical_type.h

**Source:** `src/parser/type/logical_type.h`
**Total Keywords:** 159

---


## A

### `ANY`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](logical_type_h_docs.md)

### `All`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](logical_type_h_docs.md)

### `Apache`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](logical_type_h_docs.md)

### `agreed`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](logical_type_h_docs.md)

### `and`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](logical_type_h_docs.md)

### `apache`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](logical_type_h_docs.md)

### `applicable`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](logical_type_h_docs.md)

### `array`

```

    // tensor-array type * 1
    // dynamic array of tensor with common tensor type (unit embedding dim, data type)
```

[↑ Back to docs](logical_type_h_docs.md)

### `auto`

```

constexpr auto to_underlying_val(LogicalType type) { return static_cast<std::underlying_type_t<LogicalType>>(type); }

```

[↑ Back to docs](logical_type_h_docs.md)


## B

### `BASIS`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](logical_type_h_docs.md)

### `BF16`

```
    kFloat16,
    // BF16
    // std::bfloat16_t will be supported in C++23
```

[↑ Back to docs](logical_type_h_docs.md)

### `Bool`

```
enum class LogicalType : int8_t {
    // Bool * 1
    kBoolean = 0,
```

[↑ Back to docs](logical_type_h_docs.md)

### `bfloat16`

```
#include "type/heterogenous/mixed_type.h"
#include "type/number/bfloat16.h"
#include "type/number/decimal_type.h"
```

[↑ Back to docs](logical_type_h_docs.md)

### `bfloat16_t`

```
    // BF16
    // std::bfloat16_t will be supported in C++23
    kBFloat16,
```

[↑ Back to docs](logical_type_h_docs.md)

### `bitmap_type`

```

#include "type/complex/bitmap_type.h"
#include "type/complex/blob_type.h"
```

[↑ Back to docs](logical_type_h_docs.md)

### `blob_type`

```
#include "type/complex/bitmap_type.h"
#include "type/complex/blob_type.h"
#include "type/complex/embedding_type.h"
```

[↑ Back to docs](logical_type_h_docs.md)

### `box_type`

```
#include "type/datetime/timestamp_tz_type.h"
#include "type/geo/box_type.h"
#include "type/geo/circle_type.h"
```

[↑ Back to docs](logical_type_h_docs.md)


## C

### `CONDITIONS`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](logical_type_h_docs.md)

### `Copyright`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](logical_type_h_docs.md)

### `char`

```

    // Varchar * 1
    kVarchar,
```

[↑ Back to docs](logical_type_h_docs.md)

### `circle_type`

```
#include "type/geo/box_type.h"
#include "type/geo/circle_type.h"
#include "type/geo/line_segment_type.h"
```

[↑ Back to docs](logical_type_h_docs.md)

### `class`

```
// 40 types in total now.
enum class LogicalType : int8_t {
    // Bool * 1
```

[↑ Back to docs](logical_type_h_docs.md)

### `column`

```
    // now only support 2D tensor
    // dynamic dim * fixed dim (column property) * data type
    kTensor,
```

[↑ Back to docs](logical_type_h_docs.md)

### `common`

```
    // tensor-array type * 1
    // dynamic array of tensor with common tensor type (unit embedding dim, data type)
    // dynamic dim * dynamic dim *...
```

[↑ Back to docs](logical_type_h_docs.md)

### `complex`

```

#include "type/complex/bitmap_type.h"
#include "type/complex/blob_type.h"
```

[↑ Back to docs](logical_type_h_docs.md)

### `compliance`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](logical_type_h_docs.md)

### `composed`

```
    // sparse vector
    // composed of two embedding, one for index, one for value
    kSparse,
```

[↑ Back to docs](logical_type_h_docs.md)

### `const`

```

constexpr auto to_underlying_val(LogicalType type) { return static_cast<std::underlying_type_t<LogicalType>>(type); }

```

[↑ Back to docs](logical_type_h_docs.md)

### `constexpr`

```

constexpr auto to_underlying_val(LogicalType type) { return static_cast<std::underlying_type_t<LogicalType>>(type); }

```

[↑ Back to docs](logical_type_h_docs.md)

### `copy`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](logical_type_h_docs.md)


## D

### `Date`

```

    // Date and Time * 5
    kDate,
```

[↑ Back to docs](logical_type_h_docs.md)

### `Decimal`

```

    // Decimal * 1
    kDecimal,
```

[↑ Back to docs](logical_type_h_docs.md)

### `data`

```
    // now only support 2D tensor
    // dynamic dim * fixed dim (column property) * data type
    kTensor,
```

[↑ Back to docs](logical_type_h_docs.md)

### `date_type`

```
#include "type/complex/uuid_type.h"
#include "type/datetime/date_type.h"
#include "type/datetime/datetime_type.h"
```

[↑ Back to docs](logical_type_h_docs.md)

### `datetime`

```
#include "type/complex/uuid_type.h"
#include "type/datetime/date_type.h"
#include "type/datetime/datetime_type.h"
```

[↑ Back to docs](logical_type_h_docs.md)

### `datetime_type`

```
#include "type/datetime/date_type.h"
#include "type/datetime/datetime_type.h"
#include "type/datetime/interval_type.h"
```

[↑ Back to docs](logical_type_h_docs.md)

### `decimal_type`

```
#include "type/number/bfloat16.h"
#include "type/number/decimal_type.h"
#include "type/number/float16.h"
```

[↑ Back to docs](logical_type_h_docs.md)

### `dim`

```
    // now only support 2D tensor
    // dynamic dim * fixed dim (column property) * data type
    kTensor,
```

[↑ Back to docs](logical_type_h_docs.md)

### `distributed`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](logical_type_h_docs.md)

### `dynamic`

```
    // now only support 2D tensor
    // dynamic dim * fixed dim (column property) * data type
    kTensor,
```

[↑ Back to docs](logical_type_h_docs.md)


## E

### `EmbeddingDataType`

```

extern LogicalType GetCommonLogicalType(const EmbeddingDataType type1, const EmbeddingDataType type2);

```

[↑ Back to docs](logical_type_h_docs.md)

### `either`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](logical_type_h_docs.md)

### `embedding`

```
#include "type/complex/blob_type.h"
#include "type/complex/embedding_type.h"
#include "type/complex/uuid_type.h"
```

[↑ Back to docs](logical_type_h_docs.md)

### `embedding_type`

```
#include "type/complex/blob_type.h"
#include "type/complex/embedding_type.h"
#include "type/complex/uuid_type.h"
```

[↑ Back to docs](logical_type_h_docs.md)

### `enum`

```
// 40 types in total now.
enum class LogicalType : int8_t {
    // Bool * 1
```

[↑ Back to docs](logical_type_h_docs.md)

### `except`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](logical_type_h_docs.md)

### `express`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](logical_type_h_docs.md)

### `extended`

```

    // extended floating-point types * 2
    // FP16 (IEEE 754-2008)
```

[↑ Back to docs](logical_type_h_docs.md)

### `extern`

```

extern const char *LogicalType2Str(LogicalType logical_type);
extern LogicalType Str2LogicalType(const std::string &string);
```

[↑ Back to docs](logical_type_h_docs.md)


## F

### `FP16`

```
    // extended floating-point types * 2
    // FP16 (IEEE 754-2008)
    // std::float16_t will be supported in C++23
```

[↑ Back to docs](logical_type_h_docs.md)

### `Float`

```

    // Float * 2
    kFloat,
```

[↑ Back to docs](logical_type_h_docs.md)

### `file`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](logical_type_h_docs.md)

### `fixed`

```
    // now only support 2D tensor
    // dynamic dim * fixed dim (column property) * data type
    kTensor,
```

[↑ Back to docs](logical_type_h_docs.md)

### `float16`

```
#include "type/heterogenous/mixed_type.h"
#include "type/number/bfloat16.h"
#include "type/number/decimal_type.h"
```

[↑ Back to docs](logical_type_h_docs.md)

### `float16_t`

```
    // FP16 (IEEE 754-2008)
    // std::float16_t will be supported in C++23
    kFloat16,
```

[↑ Back to docs](logical_type_h_docs.md)

### `floating`

```

    // extended floating-point types * 2
    // FP16 (IEEE 754-2008)
```

[↑ Back to docs](logical_type_h_docs.md)

### `for`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](logical_type_h_docs.md)


## G

### `Geography`

```

    // Geography * 7
    kPoint,
```

[↑ Back to docs](logical_type_h_docs.md)

### `GetCommonLogicalType`

```

extern LogicalType GetCommonLogicalType(const EmbeddingDataType type1, const EmbeddingDataType type2);

```

[↑ Back to docs](logical_type_h_docs.md)

### `geo`

```
#include "type/datetime/timestamp_tz_type.h"
#include "type/geo/box_type.h"
#include "type/geo/circle_type.h"
```

[↑ Back to docs](logical_type_h_docs.md)

### `governing`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](logical_type_h_docs.md)


## H

### `Heterogeneous`

```

    // Heterogeneous type * 1
    kMixed,
```

[↑ Back to docs](logical_type_h_docs.md)

### `heterogeneous`

```
    kNull,
    // only used in heterogeneous type
    kMissing,
```

[↑ Back to docs](logical_type_h_docs.md)

### `heterogenous`

```
#include "type/geo/polygon_type.h"
#include "type/heterogenous/mixed_type.h"
#include "type/number/bfloat16.h"
```

[↑ Back to docs](logical_type_h_docs.md)

### `https`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](logical_type_h_docs.md)

### `huge_int`

```
#include "type/number/float16.h"
#include "type/number/huge_int.h"

```

[↑ Back to docs](logical_type_h_docs.md)


## I

### `IEEE`

```
    // extended floating-point types * 2
    // FP16 (IEEE 754-2008)
    // std::float16_t will be supported in C++23
```

[↑ Back to docs](logical_type_h_docs.md)

### `Inc`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](logical_type_h_docs.md)

### `InfiniFlow`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](logical_type_h_docs.md)

### `Integer`

```

    // Integer * 5
    kTinyInt,
```

[↑ Back to docs](logical_type_h_docs.md)

### `implied`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](logical_type_h_docs.md)

### `include`

```

#include "type/complex/bitmap_type.h"
#include "type/complex/blob_type.h"
```

[↑ Back to docs](logical_type_h_docs.md)

### `index`

```
    // sparse vector
    // composed of two embedding, one for index, one for value
    kSparse,
```

[↑ Back to docs](logical_type_h_docs.md)

### `infinity`

```

namespace infinity {

```

[↑ Back to docs](logical_type_h_docs.md)

### `int64_t`

```

extern int64_t LogicalTypeWidth(LogicalType logical_type);

```

[↑ Back to docs](logical_type_h_docs.md)

### `int8_t`

```
// 40 types in total now.
enum class LogicalType : int8_t {
    // Bool * 1
```

[↑ Back to docs](logical_type_h_docs.md)

### `interval_type`

```
#include "type/datetime/datetime_type.h"
#include "type/datetime/interval_type.h"
#include "type/datetime/time_type.h"
```

[↑ Back to docs](logical_type_h_docs.md)


## K

### `KIND`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](logical_type_h_docs.md)


## L

### `LICENSE`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](logical_type_h_docs.md)

### `License`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](logical_type_h_docs.md)

### `Licensed`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](logical_type_h_docs.md)

### `LogicalType`

```
// 40 types in total now.
enum class LogicalType : int8_t {
    // Bool * 1
```

[↑ Back to docs](logical_type_h_docs.md)

### `LogicalType2Str`

```

extern const char *LogicalType2Str(LogicalType logical_type);
extern LogicalType Str2LogicalType(const std::string &string);
```

[↑ Back to docs](logical_type_h_docs.md)

### `LogicalTypeWidth`

```

extern int64_t LogicalTypeWidth(LogicalType logical_type);

```

[↑ Back to docs](logical_type_h_docs.md)

### `language`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](logical_type_h_docs.md)

### `law`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](logical_type_h_docs.md)

### `licenses`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](logical_type_h_docs.md)

### `limitations`

```
// See the License for the specific language governing permissions and
// limitations under the License.

```

[↑ Back to docs](logical_type_h_docs.md)

### `line_segment_type`

```
#include "type/geo/circle_type.h"
#include "type/geo/line_segment_type.h"
#include "type/geo/line_type.h"
```

[↑ Back to docs](logical_type_h_docs.md)

### `line_type`

```
#include "type/geo/line_segment_type.h"
#include "type/geo/line_type.h"
#include "type/geo/path_type.h"
```

[↑ Back to docs](logical_type_h_docs.md)

### `logical_type`

```

extern const char *LogicalType2Str(LogicalType logical_type);
extern LogicalType Str2LogicalType(const std::string &string);
```

[↑ Back to docs](logical_type_h_docs.md)


## M

### `may`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](logical_type_h_docs.md)

### `mixed_type`

```
#include "type/geo/polygon_type.h"
#include "type/heterogenous/mixed_type.h"
#include "type/number/bfloat16.h"
```

[↑ Back to docs](logical_type_h_docs.md)

### `multi`

```

    // multi-vector type * 1
    kMultiVector,
```

[↑ Back to docs](logical_type_h_docs.md)


## N

### `Nested`

```

    // Nested types * 2
    kArray,
```

[↑ Back to docs](logical_type_h_docs.md)

### `namespace`

```

namespace infinity {

```

[↑ Back to docs](logical_type_h_docs.md)

### `not`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](logical_type_h_docs.md)

### `now`

```

// 40 types in total now.
enum class LogicalType : int8_t {
```

[↑ Back to docs](logical_type_h_docs.md)

### `number`

```
#include "type/heterogenous/mixed_type.h"
#include "type/number/bfloat16.h"
#include "type/number/decimal_type.h"
```

[↑ Back to docs](logical_type_h_docs.md)


## O

### `Other`

```

    // Other * 4
    //    kBitmap,
```

[↑ Back to docs](logical_type_h_docs.md)

### `obtain`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](logical_type_h_docs.md)

### `once`

```

#pragma once

```

[↑ Back to docs](logical_type_h_docs.md)

### `one`

```
    // sparse vector
    // composed of two embedding, one for index, one for value
    kSparse,
```

[↑ Back to docs](logical_type_h_docs.md)

### `only`

```
    kNull,
    // only used in heterogeneous type
    kMissing,
```

[↑ Back to docs](logical_type_h_docs.md)

### `org`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](logical_type_h_docs.md)


## P

### `path_type`

```
#include "type/geo/line_type.h"
#include "type/geo/path_type.h"
#include "type/geo/point_type.h"
```

[↑ Back to docs](logical_type_h_docs.md)

### `permissions`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](logical_type_h_docs.md)

### `point`

```
#include "type/geo/path_type.h"
#include "type/geo/point_type.h"
#include "type/geo/polygon_type.h"
```

[↑ Back to docs](logical_type_h_docs.md)

### `point_type`

```
#include "type/geo/path_type.h"
#include "type/geo/point_type.h"
#include "type/geo/polygon_type.h"
```

[↑ Back to docs](logical_type_h_docs.md)

### `polygon_type`

```
#include "type/geo/point_type.h"
#include "type/geo/polygon_type.h"
#include "type/heterogenous/mixed_type.h"
```

[↑ Back to docs](logical_type_h_docs.md)

### `pragma`

```

#pragma once

```

[↑ Back to docs](logical_type_h_docs.md)

### `property`

```
    // now only support 2D tensor
    // dynamic dim * fixed dim (column property) * data type
    kTensor,
```

[↑ Back to docs](logical_type_h_docs.md)


## R

### `required`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](logical_type_h_docs.md)

### `reserved`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](logical_type_h_docs.md)

### `return`

```

constexpr auto to_underlying_val(LogicalType type) { return static_cast<std::underlying_type_t<LogicalType>>(type); }

```

[↑ Back to docs](logical_type_h_docs.md)

### `rights`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](logical_type_h_docs.md)


## S

### `See`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](logical_type_h_docs.md)

### `Str2LogicalType`

```
extern const char *LogicalType2Str(LogicalType logical_type);
extern LogicalType Str2LogicalType(const std::string &string);

```

[↑ Back to docs](logical_type_h_docs.md)

### `software`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](logical_type_h_docs.md)

### `sparse`

```

    // sparse vector
    // composed of two embedding, one for index, one for value
```

[↑ Back to docs](logical_type_h_docs.md)

### `specific`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](logical_type_h_docs.md)

### `static_cast`

```

constexpr auto to_underlying_val(LogicalType type) { return static_cast<std::underlying_type_t<LogicalType>>(type); }

```

[↑ Back to docs](logical_type_h_docs.md)

### `std`

```
    // FP16 (IEEE 754-2008)
    // std::float16_t will be supported in C++23
    kFloat16,
```

[↑ Back to docs](logical_type_h_docs.md)

### `string`

```
extern const char *LogicalType2Str(LogicalType logical_type);
extern LogicalType Str2LogicalType(const std::string &string);

```

[↑ Back to docs](logical_type_h_docs.md)

### `support`

```
    // tensor type * 1
    // now only support 2D tensor
    // dynamic dim * fixed dim (column property) * data type
```

[↑ Back to docs](logical_type_h_docs.md)

### `supported`

```
    // FP16 (IEEE 754-2008)
    // std::float16_t will be supported in C++23
    kFloat16,
```

[↑ Back to docs](logical_type_h_docs.md)


## T

### `Time`

```

    // Date and Time * 5
    kDate,
```

[↑ Back to docs](logical_type_h_docs.md)

### `tensor`

```

    // tensor type * 1
    // now only support 2D tensor
```

[↑ Back to docs](logical_type_h_docs.md)

### `the`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](logical_type_h_docs.md)

### `this`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](logical_type_h_docs.md)

### `time_type`

```
#include "type/datetime/date_type.h"
#include "type/datetime/datetime_type.h"
#include "type/datetime/interval_type.h"
```

[↑ Back to docs](logical_type_h_docs.md)

### `timestamp_type`

```
#include "type/datetime/time_type.h"
#include "type/datetime/timestamp_type.h"
#include "type/datetime/timestamp_tz_type.h"
```

[↑ Back to docs](logical_type_h_docs.md)

### `timestamp_tz_type`

```
#include "type/datetime/timestamp_type.h"
#include "type/datetime/timestamp_tz_type.h"
#include "type/geo/box_type.h"
```

[↑ Back to docs](logical_type_h_docs.md)

### `to_underlying_val`

```

constexpr auto to_underlying_val(LogicalType type) { return static_cast<std::underlying_type_t<LogicalType>>(type); }

```

[↑ Back to docs](logical_type_h_docs.md)

### `total`

```

// 40 types in total now.
enum class LogicalType : int8_t {
```

[↑ Back to docs](logical_type_h_docs.md)

### `two`

```
    // sparse vector
    // composed of two embedding, one for index, one for value
    kSparse,
```

[↑ Back to docs](logical_type_h_docs.md)

### `type`

```

#include "type/complex/bitmap_type.h"
#include "type/complex/blob_type.h"
```

[↑ Back to docs](logical_type_h_docs.md)

### `type1`

```

extern LogicalType GetCommonLogicalType(const EmbeddingDataType type1, const EmbeddingDataType type2);

```

[↑ Back to docs](logical_type_h_docs.md)

### `type2`

```

extern LogicalType GetCommonLogicalType(const EmbeddingDataType type1, const EmbeddingDataType type2);

```

[↑ Back to docs](logical_type_h_docs.md)

### `types`

```

// 40 types in total now.
enum class LogicalType : int8_t {
```

[↑ Back to docs](logical_type_h_docs.md)


## U

### `Unless`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](logical_type_h_docs.md)

### `under`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](logical_type_h_docs.md)

### `underlying_type_t`

```

constexpr auto to_underlying_val(LogicalType type) { return static_cast<std::underlying_type_t<LogicalType>>(type); }

```

[↑ Back to docs](logical_type_h_docs.md)

### `unit`

```
    // tensor-array type * 1
    // dynamic array of tensor with common tensor type (unit embedding dim, data type)
    // dynamic dim * dynamic dim *...
```

[↑ Back to docs](logical_type_h_docs.md)

### `use`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](logical_type_h_docs.md)

### `used`

```
    kNull,
    // only used in heterogeneous type
    kMissing,
```

[↑ Back to docs](logical_type_h_docs.md)

### `uuid_type`

```
#include "type/complex/embedding_type.h"
#include "type/complex/uuid_type.h"
#include "type/datetime/date_type.h"
```

[↑ Back to docs](logical_type_h_docs.md)


## V

### `Varchar`

```

    // Varchar * 1
    kVarchar,
```

[↑ Back to docs](logical_type_h_docs.md)

### `Version`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](logical_type_h_docs.md)

### `value`

```
    // sparse vector
    // composed of two embedding, one for index, one for value
    kSparse,
```

[↑ Back to docs](logical_type_h_docs.md)

### `vector`

```

    // sparse vector
    // composed of two embedding, one for index, one for value
```

[↑ Back to docs](logical_type_h_docs.md)


## W

### `WARRANTIES`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](logical_type_h_docs.md)

### `WITHOUT`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](logical_type_h_docs.md)

### `will`

```
    // FP16 (IEEE 754-2008)
    // std::float16_t will be supported in C++23
    kFloat16,
```

[↑ Back to docs](logical_type_h_docs.md)

### `with`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](logical_type_h_docs.md)

### `writing`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](logical_type_h_docs.md)

### `www`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](logical_type_h_docs.md)


## Y

### `You`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](logical_type_h_docs.md)

### `you`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](logical_type_h_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
