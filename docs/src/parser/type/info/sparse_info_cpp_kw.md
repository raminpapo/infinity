# Keywords Index: sparse_info.cpp

**Source:** `src/parser/type/info/sparse_info.cpp`
**Total Keywords:** 145

---


## A

### `ANY`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](sparse_info_cpp_docs.md)

### `All`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](sparse_info_cpp_docs.md)

### `Apache`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](sparse_info_cpp_docs.md)

### `agreed`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](sparse_info_cpp_docs.md)

### `and`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](sparse_info_cpp_docs.md)

### `apache`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](sparse_info_cpp_docs.md)

### `applicable`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](sparse_info_cpp_docs.md)

### `arrow`

```

bool SparseInfo::operator==(const arrow::StructType &other) const {
    std::shared_ptr<arrow::Field> index_field = other.GetFieldByName("index");
```

[↑ Back to docs](sparse_info_cpp_docs.md)

### `auto`

```
SparseStoreType SparseInfo::ParseStoreType(const std::vector<std::unique_ptr<InitParameter>> &options) {
    auto store_type = SparseStoreType::kSort;...
```

[↑ Back to docs](sparse_info_cpp_docs.md)


## B

### `BASIS`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](sparse_info_cpp_docs.md)

### `bool`

```

bool SparseInfo::operator==(const TypeInfo &other) const {
    if (other.type() != TypeInfoType::kSparse) {
```

[↑ Back to docs](sparse_info_cpp_docs.md)


## C

### `CONDITIONS`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](sparse_info_cpp_docs.md)

### `Copyright`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](sparse_info_cpp_docs.md)

### `compat`

```
#define PARESER_USE_STD_MODULE 1
import std.compat;
#endif
```

[↑ Back to docs](sparse_info_cpp_docs.md)

### `compliance`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](sparse_info_cpp_docs.md)

### `const`

```

SparseStoreType SparseInfo::ParseStoreType(const std::vector<std::unique_ptr<InitParameter>> &options) {
    auto store_type = SparseStoreType::kSort...
```

[↑ Back to docs](sparse_info_cpp_docs.md)

### `copy`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](sparse_info_cpp_docs.md)


## D

### `Deserialize`

```

std::unique_ptr<SparseInfo> SparseInfo::Deserialize(std::string_view json_str) {
    simdjson::parser parser;
```

[↑ Back to docs](sparse_info_cpp_docs.md)

### `data_type`

```

std::shared_ptr<SparseInfo> SparseInfo::Make(EmbeddingDataType data_type, size_t dimension, SparseStoreType store_type) {
    if (dimension == 0 || s...
```

[↑ Back to docs](sparse_info_cpp_docs.md)

### `data_type_`

```
    const auto *other_sparse_info = static_cast<const SparseInfo *>(&other);
    return data_type_ == other_sparse_info->data_type_ && index_type_ == ...
```

[↑ Back to docs](sparse_info_cpp_docs.md)

### `default`

```
SparseStoreType SparseInfo::ParseStoreType(const std::vector<std::unique_ptr<InitParameter>> &options) {
    auto store_type = SparseStoreType::kSort;...
```

[↑ Back to docs](sparse_info_cpp_docs.md)

### `define`

```
#ifndef PARESER_USE_STD_MODULE
#define PARESER_USE_STD_MODULE 1
import std.compat;
```

[↑ Back to docs](sparse_info_cpp_docs.md)

### `dimension`

```

EmbeddingDataType SparseInfo::GetIndexType(size_t dimension) {
    EmbeddingDataType index_type = EmbeddingDataType::kElemInvalid;
```

[↑ Back to docs](sparse_info_cpp_docs.md)

### `dimension_`

```
    return data_type_ == other_sparse_info->data_type_ && index_type_ == other_sparse_info->index_type_ &&
           dimension_ == other_sparse_info-...
```

[↑ Back to docs](sparse_info_cpp_docs.md)

### `distributed`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](sparse_info_cpp_docs.md)

### `doc`

```
    simdjson::padded_string json(json_str);
    simdjson::document doc = parser.iterate(json);
    return std::make_unique<SparseInfo>((EmbeddingDataT...
```

[↑ Back to docs](sparse_info_cpp_docs.md)

### `document`

```
    simdjson::padded_string json(json_str);
    simdjson::document doc = parser.iterate(json);
    return std::make_unique<SparseInfo>((EmbeddingDataT...
```

[↑ Back to docs](sparse_info_cpp_docs.md)

### `dynamic_pointer_cast`

```
    }
    auto index_type = std::dynamic_pointer_cast<arrow::ListType>(index_field->type());
    if (!index_type) {
```

[↑ Back to docs](sparse_info_cpp_docs.md)


## E

### `EmbeddingDataType`

```

EmbeddingDataType SparseInfo::GetIndexType(size_t dimension) {
    EmbeddingDataType index_type = EmbeddingDataType::kElemInvalid;
```

[↑ Back to docs](sparse_info_cpp_docs.md)

### `either`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](sparse_info_cpp_docs.md)

### `else`

```
            store_type = SparseStoreType::kSort;
        } else if (option->param_name_ == "sorted") {
            store_type = SparseStoreType::kSort...
```

[↑ Back to docs](sparse_info_cpp_docs.md)

### `embedding`

```
    } else {
        ParserAssert(false, "Sparse embedding dimension is too large");
    }
```

[↑ Back to docs](sparse_info_cpp_docs.md)

### `endif`

```
import std.compat;
#endif

```

[↑ Back to docs](sparse_info_cpp_docs.md)

### `except`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](sparse_info_cpp_docs.md)

### `express`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](sparse_info_cpp_docs.md)


## F

### `Field`

```
bool SparseInfo::operator==(const arrow::StructType &other) const {
    std::shared_ptr<arrow::Field> index_field = other.GetFieldByName("index");
   ...
```

[↑ Back to docs](sparse_info_cpp_docs.md)

### `false`

```
    } else {
        ParserAssert(false, "Sparse embedding dimension is too large");
    }
```

[↑ Back to docs](sparse_info_cpp_docs.md)

### `file`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](sparse_info_cpp_docs.md)

### `for`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](sparse_info_cpp_docs.md)


## G

### `GetFieldByName`

```
bool SparseInfo::operator==(const arrow::StructType &other) const {
    std::shared_ptr<arrow::Field> index_field = other.GetFieldByName("index");
   ...
```

[↑ Back to docs](sparse_info_cpp_docs.md)

### `GetIndexType`

```

EmbeddingDataType SparseInfo::GetIndexType(size_t dimension) {
    EmbeddingDataType index_type = EmbeddingDataType::kElemInvalid;
```

[↑ Back to docs](sparse_info_cpp_docs.md)

### `get`

```
    simdjson::document doc = parser.iterate(json);
    return std::make_unique<SparseInfo>((EmbeddingDataType)(int8_t)doc["data_type"].get<int8_t>(),
...
```

[↑ Back to docs](sparse_info_cpp_docs.md)

### `governing`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](sparse_info_cpp_docs.md)


## H

### `https`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](sparse_info_cpp_docs.md)


## I

### `Inc`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](sparse_info_cpp_docs.md)

### `InfiniFlow`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](sparse_info_cpp_docs.md)

### `InitParameter`

```

SparseStoreType SparseInfo::ParseStoreType(const std::vector<std::unique_ptr<InitParameter>> &options) {
    auto store_type = SparseStoreType::kSort...
```

[↑ Back to docs](sparse_info_cpp_docs.md)

### `ifndef`

```

#ifndef PARESER_USE_STD_MODULE
#define PARESER_USE_STD_MODULE 1
```

[↑ Back to docs](sparse_info_cpp_docs.md)

### `implied`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](sparse_info_cpp_docs.md)

### `import`

```
#define PARESER_USE_STD_MODULE 1
import std.compat;
#endif
```

[↑ Back to docs](sparse_info_cpp_docs.md)

### `include`

```

#include "sparse_info.h"

```

[↑ Back to docs](sparse_info_cpp_docs.md)

### `index`

```
EmbeddingDataType SparseInfo::GetIndexType(size_t dimension) {
    EmbeddingDataType index_type = EmbeddingDataType::kElemInvalid;
    if (dimension <...
```

[↑ Back to docs](sparse_info_cpp_docs.md)

### `index_field`

```
bool SparseInfo::operator==(const arrow::StructType &other) const {
    std::shared_ptr<arrow::Field> index_field = other.GetFieldByName("index");
   ...
```

[↑ Back to docs](sparse_info_cpp_docs.md)

### `index_type`

```
EmbeddingDataType SparseInfo::GetIndexType(size_t dimension) {
    EmbeddingDataType index_type = EmbeddingDataType::kElemInvalid;
    if (dimension <...
```

[↑ Back to docs](sparse_info_cpp_docs.md)

### `index_type_`

```
    const auto *other_sparse_info = static_cast<const SparseInfo *>(&other);
    return data_type_ == other_sparse_info->data_type_ && index_type_ == ...
```

[↑ Back to docs](sparse_info_cpp_docs.md)

### `infinity`

```

namespace infinity {

```

[↑ Back to docs](sparse_info_cpp_docs.md)

### `int16_t`

```
        index_type = EmbeddingDataType::kElemInt8;
    } else if (dimension <= std::numeric_limits<int16_t>::max() + 1) {
        index_type = Embeddi...
```

[↑ Back to docs](sparse_info_cpp_docs.md)

### `int32_t`

```
        index_type = EmbeddingDataType::kElemInt16;
    } else if (dimension <= std::numeric_limits<int32_t>::max() + 1ull) {
        index_type = Emb...
```

[↑ Back to docs](sparse_info_cpp_docs.md)

### `int64_t`

```
        index_type = EmbeddingDataType::kElemInt32;
    } else if (dimension <= std::numeric_limits<int64_t>::max() + 1ull) {
        index_type = Emb...
```

[↑ Back to docs](sparse_info_cpp_docs.md)

### `int8_t`

```
    EmbeddingDataType index_type = EmbeddingDataType::kElemInvalid;
    if (dimension <= std::numeric_limits<int8_t>::max() + 1) {
        index_type ...
```

[↑ Back to docs](sparse_info_cpp_docs.md)

### `iterate`

```
    simdjson::padded_string json(json_str);
    simdjson::document doc = parser.iterate(json);
    return std::make_unique<SparseInfo>((EmbeddingDataT...
```

[↑ Back to docs](sparse_info_cpp_docs.md)


## J

### `json`

```

nlohmann::json SparseInfo::Serialize() const {
    nlohmann::json res;
```

[↑ Back to docs](sparse_info_cpp_docs.md)

### `json_str`

```

std::unique_ptr<SparseInfo> SparseInfo::Deserialize(std::string_view json_str) {
    simdjson::parser parser;
```

[↑ Back to docs](sparse_info_cpp_docs.md)


## K

### `KIND`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](sparse_info_cpp_docs.md)


## L

### `LICENSE`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](sparse_info_cpp_docs.md)

### `License`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](sparse_info_cpp_docs.md)

### `Licensed`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](sparse_info_cpp_docs.md)

### `ListType`

```
    }
    auto index_type = std::dynamic_pointer_cast<arrow::ListType>(index_field->type());
    if (!index_type) {
```

[↑ Back to docs](sparse_info_cpp_docs.md)

### `language`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](sparse_info_cpp_docs.md)

### `large`

```
    } else {
        ParserAssert(false, "Sparse embedding dimension is too large");
    }
```

[↑ Back to docs](sparse_info_cpp_docs.md)

### `law`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](sparse_info_cpp_docs.md)

### `licenses`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](sparse_info_cpp_docs.md)

### `limitations`

```
// See the License for the specific language governing permissions and
// limitations under the License.

```

[↑ Back to docs](sparse_info_cpp_docs.md)


## M

### `Make`

```

std::shared_ptr<SparseInfo> SparseInfo::Make(EmbeddingDataType data_type, size_t dimension, SparseStoreType store_type) {
    if (dimension == 0 || s...
```

[↑ Back to docs](sparse_info_cpp_docs.md)

### `make_shared`

```
    EmbeddingDataType index_type = SparseInfo::GetIndexType(dimension);
    return std::make_shared<SparseInfo>(data_type, index_type, dimension, stor...
```

[↑ Back to docs](sparse_info_cpp_docs.md)

### `make_unique`

```
    simdjson::document doc = parser.iterate(json);
    return std::make_unique<SparseInfo>((EmbeddingDataType)(int8_t)doc["data_type"].get<int8_t>(),
...
```

[↑ Back to docs](sparse_info_cpp_docs.md)

### `max`

```
    EmbeddingDataType index_type = EmbeddingDataType::kElemInvalid;
    if (dimension <= std::numeric_limits<int8_t>::max() + 1) {
        index_type ...
```

[↑ Back to docs](sparse_info_cpp_docs.md)

### `may`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](sparse_info_cpp_docs.md)


## N

### `namespace`

```

namespace infinity {

```

[↑ Back to docs](sparse_info_cpp_docs.md)

### `nlohmann`

```

nlohmann::json SparseInfo::Serialize() const {
    nlohmann::json res;
```

[↑ Back to docs](sparse_info_cpp_docs.md)

### `not`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](sparse_info_cpp_docs.md)

### `nullptr`

```
    if (dimension == 0 || store_type == SparseStoreType::kInvalid) {
        return nullptr;
    }
```

[↑ Back to docs](sparse_info_cpp_docs.md)

### `numeric_limits`

```
    EmbeddingDataType index_type = EmbeddingDataType::kElemInvalid;
    if (dimension <= std::numeric_limits<int8_t>::max() + 1) {
        index_type ...
```

[↑ Back to docs](sparse_info_cpp_docs.md)


## O

### `obtain`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](sparse_info_cpp_docs.md)

### `operator`

```

bool SparseInfo::operator==(const TypeInfo &other) const {
    if (other.type() != TypeInfoType::kSparse) {
```

[↑ Back to docs](sparse_info_cpp_docs.md)

### `option`

```

SparseStoreType SparseInfo::ParseStoreType(const std::vector<std::unique_ptr<InitParameter>> &options) {
    auto store_type = SparseStoreType::kSort...
```

[↑ Back to docs](sparse_info_cpp_docs.md)

### `options`

```

SparseStoreType SparseInfo::ParseStoreType(const std::vector<std::unique_ptr<InitParameter>> &options) {
    auto store_type = SparseStoreType::kSort...
```

[↑ Back to docs](sparse_info_cpp_docs.md)

### `org`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](sparse_info_cpp_docs.md)

### `other`

```

bool SparseInfo::operator==(const TypeInfo &other) const {
    if (other.type() != TypeInfoType::kSparse) {
```

[↑ Back to docs](sparse_info_cpp_docs.md)

### `other_sparse_info`

```
    }
    const auto *other_sparse_info = static_cast<const SparseInfo *>(&other);
    return data_type_ == other_sparse_info->data_type_ && index_typ...
```

[↑ Back to docs](sparse_info_cpp_docs.md)


## P

### `PARESER_USE_STD_MODULE`

```

#ifndef PARESER_USE_STD_MODULE
#define PARESER_USE_STD_MODULE 1
```

[↑ Back to docs](sparse_info_cpp_docs.md)

### `PARESER_USE_THIRD_PARTY_MODULE`

```

#ifndef PARESER_USE_THIRD_PARTY_MODULE
#define PARESER_USE_THIRD_PARTY_MODULE 1
```

[↑ Back to docs](sparse_info_cpp_docs.md)

### `ParseStoreType`

```

SparseStoreType SparseInfo::ParseStoreType(const std::vector<std::unique_ptr<InitParameter>> &options) {
    auto store_type = SparseStoreType::kSort...
```

[↑ Back to docs](sparse_info_cpp_docs.md)

### `ParserAssert`

```
    } else {
        ParserAssert(false, "Sparse embedding dimension is too large");
    }
```

[↑ Back to docs](sparse_info_cpp_docs.md)

### `padded_string`

```
    simdjson::parser parser;
    simdjson::padded_string json(json_str);
    simdjson::document doc = parser.iterate(json);
```

[↑ Back to docs](sparse_info_cpp_docs.md)

### `param_name_`

```
    for (auto &option : options) {
        if (option->param_name_ == "sort") {
            store_type = SparseStoreType::kSort;
```

[↑ Back to docs](sparse_info_cpp_docs.md)

### `parser`

```
std::unique_ptr<SparseInfo> SparseInfo::Deserialize(std::string_view json_str) {
    simdjson::parser parser;
    simdjson::padded_string json(json_st...
```

[↑ Back to docs](sparse_info_cpp_docs.md)

### `permissions`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](sparse_info_cpp_docs.md)


## R

### `required`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](sparse_info_cpp_docs.md)

### `res`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](sparse_info_cpp_docs.md)

### `reserved`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](sparse_info_cpp_docs.md)

### `return`

```

    return store_type;
}
```

[↑ Back to docs](sparse_info_cpp_docs.md)

### `rights`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](sparse_info_cpp_docs.md)


## S

### `See`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](sparse_info_cpp_docs.md)

### `Serialize`

```

nlohmann::json SparseInfo::Serialize() const {
    nlohmann::json res;
```

[↑ Back to docs](sparse_info_cpp_docs.md)

### `Sparse`

```

SparseStoreType SparseInfo::ParseStoreType(const std::vector<std::unique_ptr<InitParameter>> &options) {
    auto store_type = SparseStoreType::kSort...
```

[↑ Back to docs](sparse_info_cpp_docs.md)

### `SparseInfo`

```

SparseStoreType SparseInfo::ParseStoreType(const std::vector<std::unique_ptr<InitParameter>> &options) {
    auto store_type = SparseStoreType::kSort...
```

[↑ Back to docs](sparse_info_cpp_docs.md)

### `SparseStoreType`

```

SparseStoreType SparseInfo::ParseStoreType(const std::vector<std::unique_ptr<InitParameter>> &options) {
    auto store_type = SparseStoreType::kSort...
```

[↑ Back to docs](sparse_info_cpp_docs.md)

### `StructType`

```

bool SparseInfo::operator==(const arrow::StructType &other) const {
    std::shared_ptr<arrow::Field> index_field = other.GetFieldByName("index");
```

[↑ Back to docs](sparse_info_cpp_docs.md)

### `shared_ptr`

```

std::shared_ptr<SparseInfo> SparseInfo::Make(EmbeddingDataType data_type, size_t dimension, SparseStoreType store_type) {
    if (dimension == 0 || s...
```

[↑ Back to docs](sparse_info_cpp_docs.md)

### `simdjson`

```
std::unique_ptr<SparseInfo> SparseInfo::Deserialize(std::string_view json_str) {
    simdjson::parser parser;
    simdjson::padded_string json(json_st...
```

[↑ Back to docs](sparse_info_cpp_docs.md)

### `size_t`

```

EmbeddingDataType SparseInfo::GetIndexType(size_t dimension) {
    EmbeddingDataType index_type = EmbeddingDataType::kElemInvalid;
```

[↑ Back to docs](sparse_info_cpp_docs.md)

### `software`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](sparse_info_cpp_docs.md)

### `sort`

```
    for (auto &option : options) {
        if (option->param_name_ == "sort") {
            store_type = SparseStoreType::kSort;
```

[↑ Back to docs](sparse_info_cpp_docs.md)

### `sorted`

```
            store_type = SparseStoreType::kSort;
        } else if (option->param_name_ == "sorted") {
            store_type = SparseStoreType::kSort...
```

[↑ Back to docs](sparse_info_cpp_docs.md)

### `sparse_info`

```

#include "sparse_info.h"

```

[↑ Back to docs](sparse_info_cpp_docs.md)

### `specific`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](sparse_info_cpp_docs.md)

### `static_cast`

```
    }
    const auto *other_sparse_info = static_cast<const SparseInfo *>(&other);
    return data_type_ == other_sparse_info->data_type_ && index_typ...
```

[↑ Back to docs](sparse_info_cpp_docs.md)

### `std`

```
#define PARESER_USE_STD_MODULE 1
import std.compat;
#endif
```

[↑ Back to docs](sparse_info_cpp_docs.md)

### `store_type`

```
SparseStoreType SparseInfo::ParseStoreType(const std::vector<std::unique_ptr<InitParameter>> &options) {
    auto store_type = SparseStoreType::kSort;...
```

[↑ Back to docs](sparse_info_cpp_docs.md)

### `store_type_`

```
    res["dimension"] = dimension_;
    res["sort"] = static_cast<int8_t>(store_type_);
    return res;
```

[↑ Back to docs](sparse_info_cpp_docs.md)

### `string_view`

```

std::unique_ptr<SparseInfo> SparseInfo::Deserialize(std::string_view json_str) {
    simdjson::parser parser;
```

[↑ Back to docs](sparse_info_cpp_docs.md)


## T

### `TypeInfo`

```

bool SparseInfo::operator==(const TypeInfo &other) const {
    if (other.type() != TypeInfoType::kSparse) {
```

[↑ Back to docs](sparse_info_cpp_docs.md)

### `TypeInfoType`

```
bool SparseInfo::operator==(const TypeInfo &other) const {
    if (other.type() != TypeInfoType::kSparse) {
        return false;
```

[↑ Back to docs](sparse_info_cpp_docs.md)

### `the`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](sparse_info_cpp_docs.md)

### `third_party`

```
#define PARESER_USE_THIRD_PARTY_MODULE 1
import third_party;
#endif
```

[↑ Back to docs](sparse_info_cpp_docs.md)

### `this`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](sparse_info_cpp_docs.md)

### `too`

```
    } else {
        ParserAssert(false, "Sparse embedding dimension is too large");
    }
```

[↑ Back to docs](sparse_info_cpp_docs.md)

### `type`

```
SparseStoreType SparseInfo::ParseStoreType(const std::vector<std::unique_ptr<InitParameter>> &options) {
    auto store_type = SparseStoreType::kSort;...
```

[↑ Back to docs](sparse_info_cpp_docs.md)


## U

### `Unless`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](sparse_info_cpp_docs.md)

### `under`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](sparse_info_cpp_docs.md)

### `unique_ptr`

```

SparseStoreType SparseInfo::ParseStoreType(const std::vector<std::unique_ptr<InitParameter>> &options) {
    auto store_type = SparseStoreType::kSort...
```

[↑ Back to docs](sparse_info_cpp_docs.md)

### `use`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](sparse_info_cpp_docs.md)


## V

### `Version`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](sparse_info_cpp_docs.md)

### `value`

```
    }
    if (index_type_ != index_type->value_type()->id()) {
        return false;
```

[↑ Back to docs](sparse_info_cpp_docs.md)

### `value_field`

```
    }
    std::shared_ptr<arrow::Field> value_field = other.GetFieldByName("value");
    if (!value_field) {
```

[↑ Back to docs](sparse_info_cpp_docs.md)

### `value_type`

```
    }
    if (index_type_ != index_type->value_type()->id()) {
        return false;
```

[↑ Back to docs](sparse_info_cpp_docs.md)

### `vector`

```

SparseStoreType SparseInfo::ParseStoreType(const std::vector<std::unique_ptr<InitParameter>> &options) {
    auto store_type = SparseStoreType::kSort...
```

[↑ Back to docs](sparse_info_cpp_docs.md)


## W

### `WARRANTIES`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](sparse_info_cpp_docs.md)

### `WITHOUT`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](sparse_info_cpp_docs.md)

### `with`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](sparse_info_cpp_docs.md)

### `writing`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](sparse_info_cpp_docs.md)

### `www`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](sparse_info_cpp_docs.md)


## Y

### `You`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](sparse_info_cpp_docs.md)

### `you`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](sparse_info_cpp_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
