# Keywords Index: sparse_type.h

**Source:** `src/parser/type/complex/sparse_type.h`
**Total Keywords:** 110

---


## A

### `ANY`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](sparse_type_h_docs.md)

### `All`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](sparse_type_h_docs.md)

### `Apache`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](sparse_type_h_docs.md)

### `agreed`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](sparse_type_h_docs.md)

### `and`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](sparse_type_h_docs.md)

### `apache`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](sparse_type_h_docs.md)

### `applicable`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](sparse_type_h_docs.md)


## B

### `BASIS`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](sparse_type_h_docs.md)

### `bool`

```
        ss << "[";
        if constexpr (std::is_same_v<DataType, bool>) {
            for (size_t i = 0; i < nnz; ++i) {
```

[↑ Back to docs](sparse_type_h_docs.md)


## C

### `CONDITIONS`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](sparse_type_h_docs.md)

### `Copyright`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](sparse_type_h_docs.md)

### `case`

```
        switch (indice_type) {
            case EmbeddingDataType::kElemInt8: {
                return Sparse2StringT2(data_ptr, reinterpret_cast<cons...
```

[↑ Back to docs](sparse_type_h_docs.md)

### `char`

```
    template <typename DataType>
    static std::string Sparse2StringT1(const DataType *data_ptr, const char *indice_ptr, EmbeddingDataType indice_typ...
```

[↑ Back to docs](sparse_type_h_docs.md)

### `compat`

```
#define PARESER_USE_STD_MODULE 1
import std.compat;
#endif
```

[↑ Back to docs](sparse_type_h_docs.md)

### `compliance`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](sparse_type_h_docs.md)

### `const`

```
    template <typename DataType, typename IndiceType>
    static std::string Sparse2StringT2(const DataType *data_ptr, const IndiceType *indice_ptr, s...
```

[↑ Back to docs](sparse_type_h_docs.md)

### `constexpr`

```
        ss << "[";
        if constexpr (std::is_same_v<DataType, bool>) {
            for (size_t i = 0; i < nnz; ++i) {
```

[↑ Back to docs](sparse_type_h_docs.md)

### `copy`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](sparse_type_h_docs.md)


## D

### `DataType`

```
struct SparseType {
    template <typename DataType, typename IndiceType>
    static std::string Sparse2StringT2(const DataType *data_ptr, const Indic...
```

[↑ Back to docs](sparse_type_h_docs.md)

### `data_ptr`

```
    template <typename DataType, typename IndiceType>
    static std::string Sparse2StringT2(const DataType *data_ptr, const IndiceType *indice_ptr, s...
```

[↑ Back to docs](sparse_type_h_docs.md)

### `data_type`

```
    static std::string
    Sparse2String(const char *data_ptr, const char *indice_ptr, EmbeddingDataType data_type, EmbeddingDataType indice_type, siz...
```

[↑ Back to docs](sparse_type_h_docs.md)

### `default`

```
            }
            default: {
                return {};
```

[↑ Back to docs](sparse_type_h_docs.md)

### `define`

```
#ifndef PARESER_USE_STD_MODULE
#define PARESER_USE_STD_MODULE 1
import std.compat;
```

[↑ Back to docs](sparse_type_h_docs.md)

### `distributed`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](sparse_type_h_docs.md)

### `double`

```
            case EmbeddingDataType::kElemDouble: {
                return Sparse2StringT1(reinterpret_cast<const double *>(data_ptr), indice_ptr, indi...
```

[↑ Back to docs](sparse_type_h_docs.md)


## E

### `EmbeddingDataType`

```
    template <typename DataType>
    static std::string Sparse2StringT1(const DataType *data_ptr, const char *indice_ptr, EmbeddingDataType indice_typ...
```

[↑ Back to docs](sparse_type_h_docs.md)

### `either`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](sparse_type_h_docs.md)

### `else`

```
            }
        } else {
            for (size_t i = 0; i < nnz; ++i) {
```

[↑ Back to docs](sparse_type_h_docs.md)

### `endif`

```
import std.compat;
#endif

```

[↑ Back to docs](sparse_type_h_docs.md)

### `except`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](sparse_type_h_docs.md)

### `express`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](sparse_type_h_docs.md)


## F

### `file`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](sparse_type_h_docs.md)

### `file_offset_`

```
    int64_t nnz_ = 0;
    int64_t file_offset_ = 0;

```

[↑ Back to docs](sparse_type_h_docs.md)

### `float`

```
            case EmbeddingDataType::kElemFloat: {
                return Sparse2StringT1(reinterpret_cast<const float *>(data_ptr), indice_ptr, indice...
```

[↑ Back to docs](sparse_type_h_docs.md)

### `for`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](sparse_type_h_docs.md)


## G

### `governing`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](sparse_type_h_docs.md)


## H

### `https`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](sparse_type_h_docs.md)


## I

### `Inc`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](sparse_type_h_docs.md)

### `IndiceType`

```
struct SparseType {
    template <typename DataType, typename IndiceType>
    static std::string Sparse2StringT2(const DataType *data_ptr, const Indic...
```

[↑ Back to docs](sparse_type_h_docs.md)

### `InfiniFlow`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](sparse_type_h_docs.md)

### `ifndef`

```

#ifndef PARESER_USE_STD_MODULE
#define PARESER_USE_STD_MODULE 1
```

[↑ Back to docs](sparse_type_h_docs.md)

### `implied`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](sparse_type_h_docs.md)

### `import`

```
#define PARESER_USE_STD_MODULE 1
import std.compat;
#endif
```

[↑ Back to docs](sparse_type_h_docs.md)

### `include`

```

#include "tensor_type.h"

```

[↑ Back to docs](sparse_type_h_docs.md)

### `indice_ptr`

```
    template <typename DataType, typename IndiceType>
    static std::string Sparse2StringT2(const DataType *data_ptr, const IndiceType *indice_ptr, s...
```

[↑ Back to docs](sparse_type_h_docs.md)

### `indice_type`

```
    template <typename DataType>
    static std::string Sparse2StringT1(const DataType *data_ptr, const char *indice_ptr, EmbeddingDataType indice_typ...
```

[↑ Back to docs](sparse_type_h_docs.md)

### `infinity`

```

namespace infinity {

```

[↑ Back to docs](sparse_type_h_docs.md)

### `int16_t`

```
            case EmbeddingDataType::kElemInt16: {
                return Sparse2StringT2(data_ptr, reinterpret_cast<const int16_t *>(indice_ptr), nnz)...
```

[↑ Back to docs](sparse_type_h_docs.md)

### `int32_t`

```
            case EmbeddingDataType::kElemInt32: {
                return Sparse2StringT2(data_ptr, reinterpret_cast<const int32_t *>(indice_ptr), nnz)...
```

[↑ Back to docs](sparse_type_h_docs.md)

### `int64_t`

```
            case EmbeddingDataType::kElemInt64: {
                return Sparse2StringT2(data_ptr, reinterpret_cast<const int64_t *>(indice_ptr), nnz)...
```

[↑ Back to docs](sparse_type_h_docs.md)

### `int8_t`

```
            case EmbeddingDataType::kElemInt8: {
                return Sparse2StringT2(data_ptr, reinterpret_cast<const int8_t *>(indice_ptr), nnz);
...
```

[↑ Back to docs](sparse_type_h_docs.md)

### `is_same_v`

```
        ss << "[";
        if constexpr (std::is_same_v<DataType, bool>) {
            for (size_t i = 0; i < nnz; ++i) {
```

[↑ Back to docs](sparse_type_h_docs.md)


## K

### `KIND`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](sparse_type_h_docs.md)


## L

### `LICENSE`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](sparse_type_h_docs.md)

### `License`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](sparse_type_h_docs.md)

### `Licensed`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](sparse_type_h_docs.md)

### `language`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](sparse_type_h_docs.md)

### `law`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](sparse_type_h_docs.md)

### `licenses`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](sparse_type_h_docs.md)

### `limitations`

```
// See the License for the specific language governing permissions and
// limitations under the License.

```

[↑ Back to docs](sparse_type_h_docs.md)


## M

### `may`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](sparse_type_h_docs.md)

### `move`

```
        ss << "]";
        return std::move(ss).str();
    }
```

[↑ Back to docs](sparse_type_h_docs.md)


## N

### `namespace`

```

namespace infinity {

```

[↑ Back to docs](sparse_type_h_docs.md)

### `nnz`

```
    template <typename DataType, typename IndiceType>
    static std::string Sparse2StringT2(const DataType *data_ptr, const IndiceType *indice_ptr, s...
```

[↑ Back to docs](sparse_type_h_docs.md)

### `nnz_`

```

    int64_t nnz_ = 0;
    int64_t file_offset_ = 0;
```

[↑ Back to docs](sparse_type_h_docs.md)

### `not`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](sparse_type_h_docs.md)


## O

### `obtain`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](sparse_type_h_docs.md)

### `once`

```

#pragma once

```

[↑ Back to docs](sparse_type_h_docs.md)

### `org`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](sparse_type_h_docs.md)


## P

### `PARESER_USE_STD_MODULE`

```

#ifndef PARESER_USE_STD_MODULE
#define PARESER_USE_STD_MODULE 1
```

[↑ Back to docs](sparse_type_h_docs.md)

### `pack`

```

#pragma pack(1)

```

[↑ Back to docs](sparse_type_h_docs.md)

### `permissions`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](sparse_type_h_docs.md)

### `pragma`

```

#pragma once

```

[↑ Back to docs](sparse_type_h_docs.md)


## R

### `reinterpret_cast`

```
            case EmbeddingDataType::kElemInt8: {
                return Sparse2StringT2(data_ptr, reinterpret_cast<const int8_t *>(indice_ptr), nnz);
...
```

[↑ Back to docs](sparse_type_h_docs.md)

### `required`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](sparse_type_h_docs.md)

### `reserved`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](sparse_type_h_docs.md)

### `return`

```
        if (nnz == 0) {
            return {};
        }
```

[↑ Back to docs](sparse_type_h_docs.md)

### `rights`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](sparse_type_h_docs.md)


## S

### `See`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](sparse_type_h_docs.md)

### `Sparse2String`

```
    template <typename DataType, typename IndiceType>
    static std::string Sparse2StringT2(const DataType *data_ptr, const IndiceType *indice_ptr, s...
```

[↑ Back to docs](sparse_type_h_docs.md)

### `Sparse2StringT1`

```
    template <typename DataType>
    static std::string Sparse2StringT1(const DataType *data_ptr, const char *indice_ptr, EmbeddingDataType indice_typ...
```

[↑ Back to docs](sparse_type_h_docs.md)

### `Sparse2StringT2`

```
    template <typename DataType, typename IndiceType>
    static std::string Sparse2StringT2(const DataType *data_ptr, const IndiceType *indice_ptr, s...
```

[↑ Back to docs](sparse_type_h_docs.md)

### `SparseType`

```

struct SparseType {
    template <typename DataType, typename IndiceType>
```

[↑ Back to docs](sparse_type_h_docs.md)

### `size_t`

```
    template <typename DataType, typename IndiceType>
    static std::string Sparse2StringT2(const DataType *data_ptr, const IndiceType *indice_ptr, s...
```

[↑ Back to docs](sparse_type_h_docs.md)

### `software`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](sparse_type_h_docs.md)

### `specific`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](sparse_type_h_docs.md)

### `static`

```
    template <typename DataType, typename IndiceType>
    static std::string Sparse2StringT2(const DataType *data_ptr, const IndiceType *indice_ptr, s...
```

[↑ Back to docs](sparse_type_h_docs.md)

### `std`

```
#define PARESER_USE_STD_MODULE 1
import std.compat;
#endif
```

[↑ Back to docs](sparse_type_h_docs.md)

### `str`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](sparse_type_h_docs.md)

### `string`

```
    template <typename DataType, typename IndiceType>
    static std::string Sparse2StringT2(const DataType *data_ptr, const IndiceType *indice_ptr, s...
```

[↑ Back to docs](sparse_type_h_docs.md)

### `stringstream`

```
        }
        std::stringstream ss;
        ss << "[";
```

[↑ Back to docs](sparse_type_h_docs.md)

### `struct`

```

struct SparseType {
    template <typename DataType, typename IndiceType>
```

[↑ Back to docs](sparse_type_h_docs.md)

### `switch`

```
    static std::string Sparse2StringT1(const DataType *data_ptr, const char *indice_ptr, EmbeddingDataType indice_type, size_t nnz) {
        switch (...
```

[↑ Back to docs](sparse_type_h_docs.md)


## T

### `template`

```
struct SparseType {
    template <typename DataType, typename IndiceType>
    static std::string Sparse2StringT2(const DataType *data_ptr, const Indic...
```

[↑ Back to docs](sparse_type_h_docs.md)

### `tensor_type`

```

#include "tensor_type.h"

```

[↑ Back to docs](sparse_type_h_docs.md)

### `the`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](sparse_type_h_docs.md)

### `this`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](sparse_type_h_docs.md)

### `to_string`

```
            for (size_t i = 0; i < nnz; ++i) {
                ss << std::to_string(indice_ptr[i]);
                if (i < nnz - 1) {
```

[↑ Back to docs](sparse_type_h_docs.md)

### `typename`

```
struct SparseType {
    template <typename DataType, typename IndiceType>
    static std::string Sparse2StringT2(const DataType *data_ptr, const Indic...
```

[↑ Back to docs](sparse_type_h_docs.md)


## U

### `Unless`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](sparse_type_h_docs.md)

### `under`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](sparse_type_h_docs.md)

### `use`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](sparse_type_h_docs.md)


## V

### `Version`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](sparse_type_h_docs.md)


## W

### `WARRANTIES`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](sparse_type_h_docs.md)

### `WITHOUT`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](sparse_type_h_docs.md)

### `with`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](sparse_type_h_docs.md)

### `writing`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](sparse_type_h_docs.md)

### `www`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](sparse_type_h_docs.md)


## Y

### `You`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](sparse_type_h_docs.md)

### `you`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](sparse_type_h_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
