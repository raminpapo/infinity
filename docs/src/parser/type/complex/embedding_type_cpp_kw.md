# Keywords Index: embedding_type.cpp

**Source:** `src/parser/type/complex/embedding_type.cpp`
**Total Keywords:** 119

---


## A

### `ANY`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](embedding_type_cpp_docs.md)

### `All`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](embedding_type_cpp_docs.md)

### `Apache`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](embedding_type_cpp_docs.md)

### `agreed`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](embedding_type_cpp_docs.md)

### `and`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](embedding_type_cpp_docs.md)

### `apache`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](embedding_type_cpp_docs.md)

### `applicable`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](embedding_type_cpp_docs.md)

### `arrow`

```

bool operator==(const EmbeddingDataType &type, const arrow::Type::type &arrow_type) {
    switch (type) {
```

[↑ Back to docs](embedding_type_cpp_docs.md)

### `arrow_type`

```

bool operator==(const EmbeddingDataType &type, const arrow::Type::type &arrow_type) {
    switch (type) {
```

[↑ Back to docs](embedding_type_cpp_docs.md)


## B

### `BASIS`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](embedding_type_cpp_docs.md)

### `BOOL`

```
        case EmbeddingDataType::kElemBit:
            return arrow_type == arrow::Type::BOOL;
        case EmbeddingDataType::kElemUInt8:
```

[↑ Back to docs](embedding_type_cpp_docs.md)

### `bfloat16`

```
    2, // float16
    2, // bfloat16
};
```

[↑ Back to docs](embedding_type_cpp_docs.md)

### `bit`

```
size_t EmbeddingType::embedding_type_width[] = {
    0, // bit
    1, // int8
```

[↑ Back to docs](embedding_type_cpp_docs.md)

### `bool`

```

bool operator==(const EmbeddingDataType &type, const arrow::Type::type &arrow_type) {
    switch (type) {
```

[↑ Back to docs](embedding_type_cpp_docs.md)


## C

### `CONDITIONS`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](embedding_type_cpp_docs.md)

### `Copyright`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](embedding_type_cpp_docs.md)

### `case`

```
    switch (type) {
        case EmbeddingDataType::kElemBit:
            return arrow_type == arrow::Type::BOOL;
```

[↑ Back to docs](embedding_type_cpp_docs.md)

### `compat`

```
#define PARESER_USE_STD_MODULE 1
import std.compat;
#endif
```

[↑ Back to docs](embedding_type_cpp_docs.md)

### `compliance`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](embedding_type_cpp_docs.md)

### `const`

```

bool operator==(const EmbeddingDataType &type, const arrow::Type::type &arrow_type) {
    switch (type) {
```

[↑ Back to docs](embedding_type_cpp_docs.md)

### `copy`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](embedding_type_cpp_docs.md)


## D

### `DOUBLE`

```
        case EmbeddingDataType::kElemDouble:
            return arrow_type == arrow::Type::DOUBLE;
        default:
```

[↑ Back to docs](embedding_type_cpp_docs.md)

### `default`

```
            return arrow_type == arrow::Type::DOUBLE;
        default:
            return false;
```

[↑ Back to docs](embedding_type_cpp_docs.md)

### `define`

```
#ifndef PARESER_USE_STD_MODULE
#define PARESER_USE_STD_MODULE 1
import std.compat;
```

[↑ Back to docs](embedding_type_cpp_docs.md)

### `distributed`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](embedding_type_cpp_docs.md)

### `double64`

```
    4, // float32
    8, // double64
    1, // uint8
```

[↑ Back to docs](embedding_type_cpp_docs.md)


## E

### `EmbeddingDataType`

```

bool operator==(const EmbeddingDataType &type, const arrow::Type::type &arrow_type) {
    switch (type) {
```

[↑ Back to docs](embedding_type_cpp_docs.md)

### `EmbeddingType`

```

size_t EmbeddingType::embedding_type_width[] = {
    0, // bit
```

[↑ Back to docs](embedding_type_cpp_docs.md)

### `either`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](embedding_type_cpp_docs.md)

### `embedding_type`

```

#include "embedding_type.h"

```

[↑ Back to docs](embedding_type_cpp_docs.md)

### `embedding_type_width`

```

size_t EmbeddingType::embedding_type_width[] = {
    0, // bit
```

[↑ Back to docs](embedding_type_cpp_docs.md)

### `endif`

```
import std.compat;
#endif

```

[↑ Back to docs](embedding_type_cpp_docs.md)

### `enum`

```
static_assert(std::size(EmbeddingType::embedding_type_width) == static_cast<size_t>(EmbeddingDataType::kElemInvalid),
              "embedding_type_wi...
```

[↑ Back to docs](embedding_type_cpp_docs.md)

### `equal`

```
static_assert(std::size(EmbeddingType::embedding_type_width) == static_cast<size_t>(EmbeddingDataType::kElemInvalid),
              "embedding_type_wi...
```

[↑ Back to docs](embedding_type_cpp_docs.md)

### `except`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](embedding_type_cpp_docs.md)

### `express`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](embedding_type_cpp_docs.md)


## F

### `FLOAT`

```
        case EmbeddingDataType::kElemFloat:
            return arrow_type == arrow::Type::FLOAT;
        case EmbeddingDataType::kElemFloat16:
```

[↑ Back to docs](embedding_type_cpp_docs.md)

### `false`

```
        default:
            return false;
    }
```

[↑ Back to docs](embedding_type_cpp_docs.md)

### `file`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](embedding_type_cpp_docs.md)

### `float16`

```
    1, // uint8
    2, // float16
    2, // bfloat16
```

[↑ Back to docs](embedding_type_cpp_docs.md)

### `float32`

```
    8, // int64
    4, // float32
    8, // double64
```

[↑ Back to docs](embedding_type_cpp_docs.md)

### `for`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](embedding_type_cpp_docs.md)

### `from_ptr`

```

void EmbeddingType::Init(const void *from_ptr, size_t size) {
    // User need to guarantee the size is matched.
```

[↑ Back to docs](embedding_type_cpp_docs.md)


## G

### `governing`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](embedding_type_cpp_docs.md)

### `guarantee`

```
void EmbeddingType::Init(const void *from_ptr, size_t size) {
    // User need to guarantee the size is matched.
    memcpy(ptr, from_ptr, size);
```

[↑ Back to docs](embedding_type_cpp_docs.md)


## H

### `HALF_FLOAT`

```
        case EmbeddingDataType::kElemFloat16:
            return arrow_type == arrow::Type::HALF_FLOAT;
        case EmbeddingDataType::kElemDouble:
```

[↑ Back to docs](embedding_type_cpp_docs.md)

### `https`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](embedding_type_cpp_docs.md)


## I

### `INT16`

```
        case EmbeddingDataType::kElemInt16:
            return arrow_type == arrow::Type::INT16;
        case EmbeddingDataType::kElemInt32:
```

[↑ Back to docs](embedding_type_cpp_docs.md)

### `INT32`

```
        case EmbeddingDataType::kElemInt32:
            return arrow_type == arrow::Type::INT32;
        case EmbeddingDataType::kElemInt64:
```

[↑ Back to docs](embedding_type_cpp_docs.md)

### `INT64`

```
        case EmbeddingDataType::kElemInt64:
            return arrow_type == arrow::Type::INT64;
        case EmbeddingDataType::kElemFloat:
```

[↑ Back to docs](embedding_type_cpp_docs.md)

### `INT8`

```
        case EmbeddingDataType::kElemUInt8:
            return arrow_type == arrow::Type::UINT8;
        case EmbeddingDataType::kElemInt8:
```

[↑ Back to docs](embedding_type_cpp_docs.md)

### `Inc`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](embedding_type_cpp_docs.md)

### `InfiniFlow`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](embedding_type_cpp_docs.md)

### `Init`

```

void EmbeddingType::Init(const void *from_ptr, size_t size) {
    // User need to guarantee the size is matched.
```

[↑ Back to docs](embedding_type_cpp_docs.md)

### `ifndef`

```

#ifndef PARESER_USE_STD_MODULE
#define PARESER_USE_STD_MODULE 1
```

[↑ Back to docs](embedding_type_cpp_docs.md)

### `implied`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](embedding_type_cpp_docs.md)

### `import`

```
#define PARESER_USE_STD_MODULE 1
import std.compat;
#endif
```

[↑ Back to docs](embedding_type_cpp_docs.md)

### `include`

```

#include "embedding_type.h"

```

[↑ Back to docs](embedding_type_cpp_docs.md)

### `infinity`

```

namespace infinity {

```

[↑ Back to docs](embedding_type_cpp_docs.md)

### `int16`

```
    1, // int8
    2, // int16
    4, // int32
```

[↑ Back to docs](embedding_type_cpp_docs.md)

### `int32`

```
    2, // int16
    4, // int32
    8, // int64
```

[↑ Back to docs](embedding_type_cpp_docs.md)

### `int64`

```
    4, // int32
    8, // int64
    4, // float32
```

[↑ Back to docs](embedding_type_cpp_docs.md)

### `int8`

```
    0, // bit
    1, // int8
    2, // int16
```

[↑ Back to docs](embedding_type_cpp_docs.md)


## K

### `KIND`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](embedding_type_cpp_docs.md)


## L

### `LICENSE`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](embedding_type_cpp_docs.md)

### `License`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](embedding_type_cpp_docs.md)

### `Licensed`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](embedding_type_cpp_docs.md)

### `language`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](embedding_type_cpp_docs.md)

### `law`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](embedding_type_cpp_docs.md)

### `licenses`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](embedding_type_cpp_docs.md)

### `limitations`

```
// See the License for the specific language governing permissions and
// limitations under the License.

```

[↑ Back to docs](embedding_type_cpp_docs.md)


## M

### `matched`

```
void EmbeddingType::Init(const void *from_ptr, size_t size) {
    // User need to guarantee the size is matched.
    memcpy(ptr, from_ptr, size);
```

[↑ Back to docs](embedding_type_cpp_docs.md)

### `may`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](embedding_type_cpp_docs.md)

### `memcpy`

```
    // User need to guarantee the size is matched.
    memcpy(ptr, from_ptr, size);
}
```

[↑ Back to docs](embedding_type_cpp_docs.md)


## N

### `namespace`

```

namespace infinity {

```

[↑ Back to docs](embedding_type_cpp_docs.md)

### `need`

```
void EmbeddingType::Init(const void *from_ptr, size_t size) {
    // User need to guarantee the size is matched.
    memcpy(ptr, from_ptr, size);
```

[↑ Back to docs](embedding_type_cpp_docs.md)

### `not`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](embedding_type_cpp_docs.md)

### `num`

```
static_assert(std::size(EmbeddingType::embedding_type_width) == static_cast<size_t>(EmbeddingDataType::kElemInvalid),
              "embedding_type_wi...
```

[↑ Back to docs](embedding_type_cpp_docs.md)


## O

### `obtain`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](embedding_type_cpp_docs.md)

### `operator`

```

bool operator==(const EmbeddingDataType &type, const arrow::Type::type &arrow_type) {
    switch (type) {
```

[↑ Back to docs](embedding_type_cpp_docs.md)

### `org`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](embedding_type_cpp_docs.md)


## P

### `PARESER_USE_STD_MODULE`

```

#ifndef PARESER_USE_STD_MODULE
#define PARESER_USE_STD_MODULE 1
```

[↑ Back to docs](embedding_type_cpp_docs.md)

### `PARESER_USE_THIRD_PARTY_MODULE`

```

#ifndef PARESER_USE_THIRD_PARTY_MODULE
#define PARESER_USE_THIRD_PARTY_MODULE 1
```

[↑ Back to docs](embedding_type_cpp_docs.md)

### `permissions`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](embedding_type_cpp_docs.md)

### `ptr`

```

void EmbeddingType::Init(const void *from_ptr, size_t size) {
    // User need to guarantee the size is matched.
```

[↑ Back to docs](embedding_type_cpp_docs.md)


## R

### `required`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](embedding_type_cpp_docs.md)

### `reserved`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](embedding_type_cpp_docs.md)

### `return`

```
        case EmbeddingDataType::kElemBit:
            return arrow_type == arrow::Type::BOOL;
        case EmbeddingDataType::kElemUInt8:
```

[↑ Back to docs](embedding_type_cpp_docs.md)

### `rights`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](embedding_type_cpp_docs.md)


## S

### `See`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](embedding_type_cpp_docs.md)

### `should`

```
static_assert(std::size(EmbeddingType::embedding_type_width) == static_cast<size_t>(EmbeddingDataType::kElemInvalid),
              "embedding_type_wi...
```

[↑ Back to docs](embedding_type_cpp_docs.md)

### `size`

```

size_t EmbeddingType::embedding_type_width[] = {
    0, // bit
```

[↑ Back to docs](embedding_type_cpp_docs.md)

### `size_t`

```

size_t EmbeddingType::embedding_type_width[] = {
    0, // bit
```

[↑ Back to docs](embedding_type_cpp_docs.md)

### `software`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](embedding_type_cpp_docs.md)

### `specific`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](embedding_type_cpp_docs.md)

### `static_assert`

```

static_assert(std::size(EmbeddingType::embedding_type_width) == static_cast<size_t>(EmbeddingDataType::kElemInvalid),
              "embedding_type_w...
```

[↑ Back to docs](embedding_type_cpp_docs.md)

### `static_cast`

```

static_assert(std::size(EmbeddingType::embedding_type_width) == static_cast<size_t>(EmbeddingDataType::kElemInvalid),
              "embedding_type_w...
```

[↑ Back to docs](embedding_type_cpp_docs.md)

### `std`

```
#define PARESER_USE_STD_MODULE 1
import std.compat;
#endif
```

[↑ Back to docs](embedding_type_cpp_docs.md)

### `switch`

```
bool operator==(const EmbeddingDataType &type, const arrow::Type::type &arrow_type) {
    switch (type) {
        case EmbeddingDataType::kElemBit:
```

[↑ Back to docs](embedding_type_cpp_docs.md)


## T

### `Type`

```

bool operator==(const EmbeddingDataType &type, const arrow::Type::type &arrow_type) {
    switch (type) {
```

[↑ Back to docs](embedding_type_cpp_docs.md)

### `the`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](embedding_type_cpp_docs.md)

### `third_party`

```
#define PARESER_USE_THIRD_PARTY_MODULE 1
import third_party;
#endif
```

[↑ Back to docs](embedding_type_cpp_docs.md)

### `this`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](embedding_type_cpp_docs.md)

### `type`

```

#include "embedding_type.h"

```

[↑ Back to docs](embedding_type_cpp_docs.md)


## U

### `UINT8`

```
        case EmbeddingDataType::kElemUInt8:
            return arrow_type == arrow::Type::UINT8;
        case EmbeddingDataType::kElemInt8:
```

[↑ Back to docs](embedding_type_cpp_docs.md)

### `Unless`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](embedding_type_cpp_docs.md)

### `User`

```
void EmbeddingType::Init(const void *from_ptr, size_t size) {
    // User need to guarantee the size is matched.
    memcpy(ptr, from_ptr, size);
```

[↑ Back to docs](embedding_type_cpp_docs.md)

### `uint8`

```
    8, // double64
    1, // uint8
    2, // float16
```

[↑ Back to docs](embedding_type_cpp_docs.md)

### `under`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](embedding_type_cpp_docs.md)

### `use`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](embedding_type_cpp_docs.md)


## V

### `Version`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](embedding_type_cpp_docs.md)

### `void`

```

void EmbeddingType::Init(const void *from_ptr, size_t size) {
    // User need to guarantee the size is matched.
```

[↑ Back to docs](embedding_type_cpp_docs.md)


## W

### `WARRANTIES`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](embedding_type_cpp_docs.md)

### `WITHOUT`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](embedding_type_cpp_docs.md)

### `with`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](embedding_type_cpp_docs.md)

### `writing`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](embedding_type_cpp_docs.md)

### `www`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](embedding_type_cpp_docs.md)


## Y

### `You`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](embedding_type_cpp_docs.md)

### `you`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](embedding_type_cpp_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
