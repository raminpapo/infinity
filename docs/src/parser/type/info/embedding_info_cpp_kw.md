# Keywords Index: embedding_info.cpp

**Source:** `src/parser/type/info/embedding_info.cpp`
**Total Keywords:** 111

---


## A

### `ANY`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](embedding_info_cpp_docs.md)

### `All`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](embedding_info_cpp_docs.md)

### `Apache`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](embedding_info_cpp_docs.md)

### `agreed`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](embedding_info_cpp_docs.md)

### `and`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](embedding_info_cpp_docs.md)

### `apache`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](embedding_info_cpp_docs.md)

### `applicable`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](embedding_info_cpp_docs.md)

### `arrow`

```

bool EmbeddingInfo::operator==(const arrow::FixedSizeListType &other) const {
    if (static_cast<int32_t>(dimension_) != other.list_size()) {
```

[↑ Back to docs](embedding_info_cpp_docs.md)

### `auto`

```

    auto *embedding_info_ptr = (EmbeddingInfo *)(&other);

```

[↑ Back to docs](embedding_info_cpp_docs.md)


## B

### `BASIS`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](embedding_info_cpp_docs.md)

### `bfloat16`

```
        case EmbeddingDataType::kElemBFloat16:
            return "bfloat16";
        case EmbeddingDataType::kElemInvalid:
```

[↑ Back to docs](embedding_info_cpp_docs.md)

### `bit`

```
        case EmbeddingDataType::kElemBit:
            return "bit";
        case EmbeddingDataType::kElemUInt8:
```

[↑ Back to docs](embedding_info_cpp_docs.md)

### `bool`

```

bool EmbeddingInfo::operator==(const TypeInfo &other) const {
    if (other.type() != TypeInfoType::kEmbedding)
```

[↑ Back to docs](embedding_info_cpp_docs.md)


## C

### `CONDITIONS`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](embedding_info_cpp_docs.md)

### `Copyright`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](embedding_info_cpp_docs.md)

### `case`

```
    switch (type) {
        case EmbeddingDataType::kElemBit:
            return "bit";
```

[↑ Back to docs](embedding_info_cpp_docs.md)

### `compliance`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](embedding_info_cpp_docs.md)

### `const`

```

bool EmbeddingInfo::operator==(const TypeInfo &other) const {
    if (other.type() != TypeInfoType::kEmbedding)
```

[↑ Back to docs](embedding_info_cpp_docs.md)

### `copy`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](embedding_info_cpp_docs.md)


## D

### `define`

```
#ifndef PARESER_USE_THIRD_PARTY_MODULE
#define PARESER_USE_THIRD_PARTY_MODULE 1
import third_party;
```

[↑ Back to docs](embedding_info_cpp_docs.md)

### `dimension`

```

    return this->dimension_ == embedding_info_ptr->dimension_ && this->embedding_data_type_ == embedding_info_ptr->embedding_data_type_;
}
```

[↑ Back to docs](embedding_info_cpp_docs.md)

### `dimension_`

```

    return this->dimension_ == embedding_info_ptr->dimension_ && this->embedding_data_type_ == embedding_info_ptr->embedding_data_type_;
}
```

[↑ Back to docs](embedding_info_cpp_docs.md)

### `distributed`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](embedding_info_cpp_docs.md)

### `double`

```
        case EmbeddingDataType::kElemDouble:
            return "double";
        case EmbeddingDataType::kElemFloat16:
```

[↑ Back to docs](embedding_info_cpp_docs.md)


## E

### `EmbeddingDataType`

```

std::string EmbeddingInfo::EmbeddingDataTypeToString(EmbeddingDataType type) {
    switch (type) {
```

[↑ Back to docs](embedding_info_cpp_docs.md)

### `EmbeddingDataTypeToString`

```

std::string EmbeddingInfo::EmbeddingDataTypeToString(EmbeddingDataType type) {
    switch (type) {
```

[↑ Back to docs](embedding_info_cpp_docs.md)

### `EmbeddingInfo`

```

bool EmbeddingInfo::operator==(const TypeInfo &other) const {
    if (other.type() != TypeInfoType::kEmbedding)
```

[↑ Back to docs](embedding_info_cpp_docs.md)

### `either`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](embedding_info_cpp_docs.md)

### `embedding`

```
// limitations under the License.
#include "embedding_info.h"

```

[↑ Back to docs](embedding_info_cpp_docs.md)

### `embedding_data_type_`

```

    return this->dimension_ == embedding_info_ptr->dimension_ && this->embedding_data_type_ == embedding_info_ptr->embedding_data_type_;
}
```

[↑ Back to docs](embedding_info_cpp_docs.md)

### `embedding_info`

```
// limitations under the License.
#include "embedding_info.h"

```

[↑ Back to docs](embedding_info_cpp_docs.md)

### `embedding_info_ptr`

```

    auto *embedding_info_ptr = (EmbeddingInfo *)(&other);

```

[↑ Back to docs](embedding_info_cpp_docs.md)

### `embedding_type`

```
    res["dimension"] = dimension_;
    res["embedding_type"] = embedding_data_type_;
    return res;
```

[↑ Back to docs](embedding_info_cpp_docs.md)

### `endif`

```
import third_party;
#endif

```

[↑ Back to docs](embedding_info_cpp_docs.md)

### `except`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](embedding_info_cpp_docs.md)

### `express`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](embedding_info_cpp_docs.md)


## F

### `FixedSizeListType`

```

bool EmbeddingInfo::operator==(const arrow::FixedSizeListType &other) const {
    if (static_cast<int32_t>(dimension_) != other.list_size()) {
```

[↑ Back to docs](embedding_info_cpp_docs.md)

### `false`

```
    if (other.type() != TypeInfoType::kEmbedding)
        return false;

```

[↑ Back to docs](embedding_info_cpp_docs.md)

### `file`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](embedding_info_cpp_docs.md)

### `float`

```
        case EmbeddingDataType::kElemFloat:
            return "float";
        case EmbeddingDataType::kElemDouble:
```

[↑ Back to docs](embedding_info_cpp_docs.md)

### `float16`

```
        case EmbeddingDataType::kElemFloat16:
            return "float16";
        case EmbeddingDataType::kElemBFloat16:
```

[↑ Back to docs](embedding_info_cpp_docs.md)

### `for`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](embedding_info_cpp_docs.md)


## G

### `governing`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](embedding_info_cpp_docs.md)


## H

### `https`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](embedding_info_cpp_docs.md)


## I

### `Inc`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](embedding_info_cpp_docs.md)

### `InfiniFlow`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](embedding_info_cpp_docs.md)

### `ifndef`

```

#ifndef PARESER_USE_THIRD_PARTY_MODULE
#define PARESER_USE_THIRD_PARTY_MODULE 1
```

[↑ Back to docs](embedding_info_cpp_docs.md)

### `implied`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](embedding_info_cpp_docs.md)

### `import`

```
#define PARESER_USE_THIRD_PARTY_MODULE 1
import third_party;
#endif
```

[↑ Back to docs](embedding_info_cpp_docs.md)

### `include`

```
// limitations under the License.
#include "embedding_info.h"

```

[↑ Back to docs](embedding_info_cpp_docs.md)

### `infinity`

```

namespace infinity {

```

[↑ Back to docs](embedding_info_cpp_docs.md)

### `int16`

```
        case EmbeddingDataType::kElemInt16:
            return "int16";
        case EmbeddingDataType::kElemInt32:
```

[↑ Back to docs](embedding_info_cpp_docs.md)

### `int32`

```
bool EmbeddingInfo::operator==(const arrow::FixedSizeListType &other) const {
    if (static_cast<int32_t>(dimension_) != other.list_size()) {
       ...
```

[↑ Back to docs](embedding_info_cpp_docs.md)

### `int32_t`

```
bool EmbeddingInfo::operator==(const arrow::FixedSizeListType &other) const {
    if (static_cast<int32_t>(dimension_) != other.list_size()) {
       ...
```

[↑ Back to docs](embedding_info_cpp_docs.md)

### `int64`

```
        case EmbeddingDataType::kElemInt64:
            return "int64";
        case EmbeddingDataType::kElemFloat:
```

[↑ Back to docs](embedding_info_cpp_docs.md)

### `int8`

```
        case EmbeddingDataType::kElemUInt8:
            return "uint8";
        case EmbeddingDataType::kElemInt8:
```

[↑ Back to docs](embedding_info_cpp_docs.md)


## J

### `json`

```

nlohmann::json EmbeddingInfo::Serialize() const {
    nlohmann::json res;
```

[↑ Back to docs](embedding_info_cpp_docs.md)


## K

### `KIND`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](embedding_info_cpp_docs.md)


## L

### `LICENSE`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](embedding_info_cpp_docs.md)

### `License`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](embedding_info_cpp_docs.md)

### `Licensed`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](embedding_info_cpp_docs.md)

### `ListType`

```

bool EmbeddingInfo::operator==(const arrow::FixedSizeListType &other) const {
    if (static_cast<int32_t>(dimension_) != other.list_size()) {
```

[↑ Back to docs](embedding_info_cpp_docs.md)

### `language`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](embedding_info_cpp_docs.md)

### `law`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](embedding_info_cpp_docs.md)

### `licenses`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](embedding_info_cpp_docs.md)

### `limitations`

```
// See the License for the specific language governing permissions and
// limitations under the License.
#include "embedding_info.h"
```

[↑ Back to docs](embedding_info_cpp_docs.md)

### `list_size`

```
bool EmbeddingInfo::operator==(const arrow::FixedSizeListType &other) const {
    if (static_cast<int32_t>(dimension_) != other.list_size()) {
       ...
```

[↑ Back to docs](embedding_info_cpp_docs.md)


## M

### `may`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](embedding_info_cpp_docs.md)


## N

### `namespace`

```

namespace infinity {

```

[↑ Back to docs](embedding_info_cpp_docs.md)

### `nlohmann`

```

nlohmann::json EmbeddingInfo::Serialize() const {
    nlohmann::json res;
```

[↑ Back to docs](embedding_info_cpp_docs.md)

### `not`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](embedding_info_cpp_docs.md)


## O

### `obtain`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](embedding_info_cpp_docs.md)

### `operator`

```

bool EmbeddingInfo::operator==(const TypeInfo &other) const {
    if (other.type() != TypeInfoType::kEmbedding)
```

[↑ Back to docs](embedding_info_cpp_docs.md)

### `org`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](embedding_info_cpp_docs.md)

### `other`

```

bool EmbeddingInfo::operator==(const TypeInfo &other) const {
    if (other.type() != TypeInfoType::kEmbedding)
```

[↑ Back to docs](embedding_info_cpp_docs.md)


## P

### `PARESER_USE_THIRD_PARTY_MODULE`

```

#ifndef PARESER_USE_THIRD_PARTY_MODULE
#define PARESER_USE_THIRD_PARTY_MODULE 1
```

[↑ Back to docs](embedding_info_cpp_docs.md)

### `ParserError`

```
        case EmbeddingDataType::kElemInvalid:
            ParserError("Unexpected embedding type");
    }
```

[↑ Back to docs](embedding_info_cpp_docs.md)

### `permissions`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](embedding_info_cpp_docs.md)


## R

### `required`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](embedding_info_cpp_docs.md)

### `res`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](embedding_info_cpp_docs.md)

### `reserved`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](embedding_info_cpp_docs.md)

### `return`

```
    if (other.type() != TypeInfoType::kEmbedding)
        return false;

```

[↑ Back to docs](embedding_info_cpp_docs.md)

### `rights`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](embedding_info_cpp_docs.md)


## S

### `See`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](embedding_info_cpp_docs.md)

### `Serialize`

```

nlohmann::json EmbeddingInfo::Serialize() const {
    nlohmann::json res;
```

[↑ Back to docs](embedding_info_cpp_docs.md)

### `software`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](embedding_info_cpp_docs.md)

### `specific`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](embedding_info_cpp_docs.md)

### `static_cast`

```
bool EmbeddingInfo::operator==(const arrow::FixedSizeListType &other) const {
    if (static_cast<int32_t>(dimension_) != other.list_size()) {
       ...
```

[↑ Back to docs](embedding_info_cpp_docs.md)

### `std`

```

std::string EmbeddingInfo::EmbeddingDataTypeToString(EmbeddingDataType type) {
    switch (type) {
```

[↑ Back to docs](embedding_info_cpp_docs.md)

### `string`

```

std::string EmbeddingInfo::EmbeddingDataTypeToString(EmbeddingDataType type) {
    switch (type) {
```

[↑ Back to docs](embedding_info_cpp_docs.md)

### `switch`

```
std::string EmbeddingInfo::EmbeddingDataTypeToString(EmbeddingDataType type) {
    switch (type) {
        case EmbeddingDataType::kElemBit:
```

[↑ Back to docs](embedding_info_cpp_docs.md)


## T

### `TypeInfo`

```

bool EmbeddingInfo::operator==(const TypeInfo &other) const {
    if (other.type() != TypeInfoType::kEmbedding)
```

[↑ Back to docs](embedding_info_cpp_docs.md)

### `TypeInfoType`

```
bool EmbeddingInfo::operator==(const TypeInfo &other) const {
    if (other.type() != TypeInfoType::kEmbedding)
        return false;
```

[↑ Back to docs](embedding_info_cpp_docs.md)

### `the`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](embedding_info_cpp_docs.md)

### `third_party`

```
#define PARESER_USE_THIRD_PARTY_MODULE 1
import third_party;
#endif
```

[↑ Back to docs](embedding_info_cpp_docs.md)

### `this`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](embedding_info_cpp_docs.md)

### `type`

```
bool EmbeddingInfo::operator==(const TypeInfo &other) const {
    if (other.type() != TypeInfoType::kEmbedding)
        return false;
```

[↑ Back to docs](embedding_info_cpp_docs.md)


## U

### `Unexpected`

```
        case EmbeddingDataType::kElemInvalid:
            ParserError("Unexpected embedding type");
    }
```

[↑ Back to docs](embedding_info_cpp_docs.md)

### `Unless`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](embedding_info_cpp_docs.md)

### `uint8`

```
        case EmbeddingDataType::kElemUInt8:
            return "uint8";
        case EmbeddingDataType::kElemInt8:
```

[↑ Back to docs](embedding_info_cpp_docs.md)

### `under`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](embedding_info_cpp_docs.md)

### `use`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](embedding_info_cpp_docs.md)


## V

### `Version`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](embedding_info_cpp_docs.md)

### `value_type`

```
    }
    return embedding_data_type_ == other.value_type()->id();
}
```

[↑ Back to docs](embedding_info_cpp_docs.md)


## W

### `WARRANTIES`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](embedding_info_cpp_docs.md)

### `WITHOUT`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](embedding_info_cpp_docs.md)

### `with`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](embedding_info_cpp_docs.md)

### `writing`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](embedding_info_cpp_docs.md)

### `www`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](embedding_info_cpp_docs.md)


## Y

### `You`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](embedding_info_cpp_docs.md)

### `you`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](embedding_info_cpp_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
