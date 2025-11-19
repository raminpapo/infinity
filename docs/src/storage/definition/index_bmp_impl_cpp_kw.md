# Keywords Index: index_bmp_impl.cpp

**Source:** `src/storage/definition/index_bmp_impl.cpp`
**Total Keywords:** 161

---


## A

### `ANY`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](index_bmp_impl_cpp_docs.md)

### `All`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](index_bmp_impl_cpp_docs.md)

### `Apache`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](index_bmp_impl_cpp_docs.md)

### `Attempt`

```
        Status status = Status::InvalidIndexDefinition(
            fmt::format("Attempt to create BMP index on column: {}, data type: {}.", column_na...
```

[↑ Back to docs](index_bmp_impl_cpp_docs.md)

### `agreed`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](index_bmp_impl_cpp_docs.md)

### `and`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](index_bmp_impl_cpp_docs.md)

### `apache`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](index_bmp_impl_cpp_docs.md)

### `applicable`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](index_bmp_impl_cpp_docs.md)

### `auto`

```
    BMPCompressType compress_type = BMPCompressType::kCompressed;
    for (const auto *para : index_param_list) {
        if (para->param_name_ == "bl...
```

[↑ Back to docs](index_bmp_impl_cpp_docs.md)


## B

### `BASIS`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](index_bmp_impl_cpp_docs.md)

### `BMP`

```

std::shared_ptr<IndexBMP> IndexBMP::Make(std::shared_ptr<std::string> index_name,
                                         std::shared_ptr<std::strin...
```

[↑ Back to docs](index_bmp_impl_cpp_docs.md)

### `BMPCompressType`

```
    size_t block_size = BMP_BLOCK_SIZE;
    BMPCompressType compress_type = BMPCompressType::kCompressed;
    for (const auto *para : index_param_list...
```

[↑ Back to docs](index_bmp_impl_cpp_docs.md)

### `BMPCompressTypeFromString`

```
        } else if (para->param_name_ == "compress_type") {
            compress_type = BMPCompressTypeFromString(para->param_value_);
        } else {
```

[↑ Back to docs](index_bmp_impl_cpp_docs.md)

### `BMPCompressTypeToString`

```
    ss << IndexBase::ToString() << ", " << block_size_;
    ss << ", " << BMPCompressTypeToString(compress_type_);
    return ss.str();
```

[↑ Back to docs](index_bmp_impl_cpp_docs.md)

### `BMP_BLOCK_SIZE`

```
                                         const std::vector<InitParameter *> &index_param_list) {
    size_t block_size = BMP_BLOCK_SIZE;
    BMPCompre...
```

[↑ Back to docs](index_bmp_impl_cpp_docs.md)

### `BaseTableRef`

```

void IndexBMP::ValidateColumnDataType(const std::shared_ptr<BaseTableRef> &base_table_ref, const std::string &column_name) {
    auto &column_names_v...
```

[↑ Back to docs](index_bmp_impl_cpp_docs.md)

### `Block`

```
            if (block_size <= 0 || block_size > std::numeric_limits<u8>::max() + 1) {
                Status status = Status::InvalidIndexParam("Block...
```

[↑ Back to docs](index_bmp_impl_cpp_docs.md)

### `BuildOtherParamsString`

```

std::string IndexBMP::BuildOtherParamsString() const {
    std::stringstream ss;
```

[↑ Back to docs](index_bmp_impl_cpp_docs.md)

### `base_table_ref`

```

void IndexBMP::ValidateColumnDataType(const std::shared_ptr<BaseTableRef> &base_table_ref, const std::string &column_name) {
    auto &column_names_v...
```

[↑ Back to docs](index_bmp_impl_cpp_docs.md)

### `begin`

```
    auto &column_types_vector = *(base_table_ref->column_types_);
    size_t column_id = std::find(column_names_vector.begin(), column_names_vector.en...
```

[↑ Back to docs](index_bmp_impl_cpp_docs.md)

### `block_size`

```
                                         const std::vector<InitParameter *> &index_param_list) {
    size_t block_size = BMP_BLOCK_SIZE;
    BMPCompre...
```

[↑ Back to docs](index_bmp_impl_cpp_docs.md)

### `block_size_`

```
    i32 size = IndexBase::GetSizeInBytes();
    size += sizeof(block_size_);
    size += sizeof(i8);
```

[↑ Back to docs](index_bmp_impl_cpp_docs.md)

### `bool`

```
    }
    bool error_type = false;
    auto &data_type = column_types_vector[column_id];
```

[↑ Back to docs](index_bmp_impl_cpp_docs.md)


## C

### `CONDITIONS`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](index_bmp_impl_cpp_docs.md)

### `ColumnNotExist`

```
    if (column_id == column_names_vector.size()) {
        Status status = Status::ColumnNotExist(column_name);
        RecoverableError(status);
```

[↑ Back to docs](index_bmp_impl_cpp_docs.md)

### `Compress`

```
    size_t block_size = BMP_BLOCK_SIZE;
    BMPCompressType compress_type = BMPCompressType::kCompressed;
    for (const auto *para : index_param_list...
```

[↑ Back to docs](index_bmp_impl_cpp_docs.md)

### `Copyright`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](index_bmp_impl_cpp_docs.md)

### `char`

```

void IndexBMP::WriteAdv(char *&ptr) const {
    IndexBase::WriteAdv(ptr);
```

[↑ Back to docs](index_bmp_impl_cpp_docs.md)

### `column`

```
                                         const std::string &file_name,
                                         std::vector<std::string> column_names,...
```

[↑ Back to docs](index_bmp_impl_cpp_docs.md)

### `column_id`

```
    auto &column_types_vector = *(base_table_ref->column_types_);
    size_t column_id = std::find(column_names_vector.begin(), column_names_vector.en...
```

[↑ Back to docs](index_bmp_impl_cpp_docs.md)

### `column_name`

```
                                         const std::string &file_name,
                                         std::vector<std::string> column_names,...
```

[↑ Back to docs](index_bmp_impl_cpp_docs.md)

### `column_names`

```
                                         const std::string &file_name,
                                         std::vector<std::string> column_names,...
```

[↑ Back to docs](index_bmp_impl_cpp_docs.md)

### `column_names_`

```
void IndexBMP::ValidateColumnDataType(const std::shared_ptr<BaseTableRef> &base_table_ref, const std::string &column_name) {
    auto &column_names_ve...
```

[↑ Back to docs](index_bmp_impl_cpp_docs.md)

### `column_names_vector`

```
void IndexBMP::ValidateColumnDataType(const std::shared_ptr<BaseTableRef> &base_table_ref, const std::string &column_name) {
    auto &column_names_ve...
```

[↑ Back to docs](index_bmp_impl_cpp_docs.md)

### `column_types_`

```
    auto &column_names_vector = *(base_table_ref->column_names_);
    auto &column_types_vector = *(base_table_ref->column_types_);
    size_t column_...
```

[↑ Back to docs](index_bmp_impl_cpp_docs.md)

### `column_types_vector`

```
    auto &column_names_vector = *(base_table_ref->column_names_);
    auto &column_types_vector = *(base_table_ref->column_types_);
    size_t column_...
```

[↑ Back to docs](index_bmp_impl_cpp_docs.md)

### `compliance`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](index_bmp_impl_cpp_docs.md)

### `compress_type`

```
    size_t block_size = BMP_BLOCK_SIZE;
    BMPCompressType compress_type = BMPCompressType::kCompressed;
    for (const auto *para : index_param_list...
```

[↑ Back to docs](index_bmp_impl_cpp_docs.md)

### `compress_type_`

```
    WriteBufAdv(ptr, block_size_);
    WriteBufAdv(ptr, static_cast<i8>(compress_type_));
}
```

[↑ Back to docs](index_bmp_impl_cpp_docs.md)

### `const`

```
                                         std::shared_ptr<std::string> index_comment,
                                         const std::string &file_...
```

[↑ Back to docs](index_bmp_impl_cpp_docs.md)

### `copy`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](index_bmp_impl_cpp_docs.md)

### `create`

```
        Status status = Status::InvalidIndexDefinition(
            fmt::format("Attempt to create BMP index on column: {}, data type: {}.", column_na...
```

[↑ Back to docs](index_bmp_impl_cpp_docs.md)


## D

### `DataType`

```

void IndexBMP::ValidateColumnDataType(const std::shared_ptr<BaseTableRef> &base_table_ref, const std::string &column_name) {
    auto &column_names_v...
```

[↑ Back to docs](index_bmp_impl_cpp_docs.md)

### `data`

```
    bool error_type = false;
    auto &data_type = column_types_vector[column_id];
    if (data_type->type() != LogicalType::kSparse) {
```

[↑ Back to docs](index_bmp_impl_cpp_docs.md)

### `data_type`

```
    bool error_type = false;
    auto &data_type = column_types_vector[column_id];
    if (data_type->type() != LogicalType::kSparse) {
```

[↑ Back to docs](index_bmp_impl_cpp_docs.md)

### `default_values`

```
import :infinity_exception;
import :default_values;
import :index_bmp;
```

[↑ Back to docs](index_bmp_impl_cpp_docs.md)

### `distributed`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](index_bmp_impl_cpp_docs.md)


## E

### `EmbeddingDataType`

```
        auto *sparse_info = static_cast<SparseInfo *>(data_type->type_info().get());
        if (sparse_info->DataType() != EmbeddingDataType::kElemFl...
```

[↑ Back to docs](index_bmp_impl_cpp_docs.md)

### `either`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](index_bmp_impl_cpp_docs.md)

### `else`

```
            }
        } else if (para->param_name_ == "compress_type") {
            compress_type = BMPCompressTypeFromString(para->param_value_);
```

[↑ Back to docs](index_bmp_impl_cpp_docs.md)

### `end`

```
    auto &column_types_vector = *(base_table_ref->column_types_);
    size_t column_id = std::find(column_names_vector.begin(), column_names_vector.en...
```

[↑ Back to docs](index_bmp_impl_cpp_docs.md)

### `error_type`

```
    }
    bool error_type = false;
    auto &data_type = column_types_vector[column_id];
```

[↑ Back to docs](index_bmp_impl_cpp_docs.md)

### `except`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](index_bmp_impl_cpp_docs.md)

### `express`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](index_bmp_impl_cpp_docs.md)


## F

### `false`

```
    }
    bool error_type = false;
    auto &data_type = column_types_vector[column_id];
```

[↑ Back to docs](index_bmp_impl_cpp_docs.md)

### `file`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](index_bmp_impl_cpp_docs.md)

### `file_name`

```
                                         std::shared_ptr<std::string> index_comment,
                                         const std::string &file_...
```

[↑ Back to docs](index_bmp_impl_cpp_docs.md)

### `find`

```
    auto &column_types_vector = *(base_table_ref->column_types_);
    size_t column_id = std::find(column_names_vector.begin(), column_names_vector.en...
```

[↑ Back to docs](index_bmp_impl_cpp_docs.md)

### `fmt`

```
        Status status = Status::InvalidIndexDefinition(
            fmt::format("Attempt to create BMP index on column: {}, data type: {}.", column_na...
```

[↑ Back to docs](index_bmp_impl_cpp_docs.md)

### `for`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](index_bmp_impl_cpp_docs.md)

### `format`

```
        Status status = Status::InvalidIndexDefinition(
            fmt::format("Attempt to create BMP index on column: {}, data type: {}.", column_na...
```

[↑ Back to docs](index_bmp_impl_cpp_docs.md)


## G

### `GetSizeInBytes`

```

i32 IndexBMP::GetSizeInBytes() const {
    i32 size = IndexBase::GetSizeInBytes();
```

[↑ Back to docs](index_bmp_impl_cpp_docs.md)

### `get`

```
    } else {
        auto *sparse_info = static_cast<SparseInfo *>(data_type->type_info().get());
        if (sparse_info->DataType() != EmbeddingData...
```

[↑ Back to docs](index_bmp_impl_cpp_docs.md)

### `governing`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](index_bmp_impl_cpp_docs.md)


## H

### `https`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](index_bmp_impl_cpp_docs.md)


## I

### `Inc`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](index_bmp_impl_cpp_docs.md)

### `IndexBMP`

```

std::shared_ptr<IndexBMP> IndexBMP::Make(std::shared_ptr<std::string> index_name,
                                         std::shared_ptr<std::strin...
```

[↑ Back to docs](index_bmp_impl_cpp_docs.md)

### `IndexBase`

```
i32 IndexBMP::GetSizeInBytes() const {
    i32 size = IndexBase::GetSizeInBytes();
    size += sizeof(block_size_);
```

[↑ Back to docs](index_bmp_impl_cpp_docs.md)

### `IndexType`

```
            error_type = true;
        } else if (sparse_info->IndexType() != EmbeddingDataType::kElemInt32 && sparse_info->IndexType() != EmbeddingDa...
```

[↑ Back to docs](index_bmp_impl_cpp_docs.md)

### `InfiniFlow`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](index_bmp_impl_cpp_docs.md)

### `InitParameter`

```
                                         std::vector<std::string> column_names,
                                         const std::vector<InitParamet...
```

[↑ Back to docs](index_bmp_impl_cpp_docs.md)

### `InvalidIndexDefinition`

```
    if (error_type) {
        Status status = Status::InvalidIndexDefinition(
            fmt::format("Attempt to create BMP index on column: {}, data...
```

[↑ Back to docs](index_bmp_impl_cpp_docs.md)

### `InvalidIndexParam`

```
            if (block_size <= 0 || block_size > std::numeric_limits<u8>::max() + 1) {
                Status status = Status::InvalidIndexParam("Block...
```

[↑ Back to docs](index_bmp_impl_cpp_docs.md)

### `i32`

```

i32 IndexBMP::GetSizeInBytes() const {
    i32 size = IndexBase::GetSizeInBytes();
```

[↑ Back to docs](index_bmp_impl_cpp_docs.md)

### `impl`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](index_bmp_impl_cpp_docs.md)

### `implied`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](index_bmp_impl_cpp_docs.md)

### `import`

```

import :index_bmp;
import :status;
```

[↑ Back to docs](index_bmp_impl_cpp_docs.md)

### `index`

```

module infinity_core:index_bmp.impl;

```

[↑ Back to docs](index_bmp_impl_cpp_docs.md)

### `index_bmp`

```

module infinity_core:index_bmp.impl;

```

[↑ Back to docs](index_bmp_impl_cpp_docs.md)

### `index_comment`

```
std::shared_ptr<IndexBMP> IndexBMP::Make(std::shared_ptr<std::string> index_name,
                                         std::shared_ptr<std::string...
```

[↑ Back to docs](index_bmp_impl_cpp_docs.md)

### `index_name`

```

std::shared_ptr<IndexBMP> IndexBMP::Make(std::shared_ptr<std::string> index_name,
                                         std::shared_ptr<std::strin...
```

[↑ Back to docs](index_bmp_impl_cpp_docs.md)

### `index_param_list`

```
                                         std::vector<std::string> column_names,
                                         const std::vector<InitParamet...
```

[↑ Back to docs](index_bmp_impl_cpp_docs.md)

### `infinity`

```

module infinity_core:index_bmp.impl;

```

[↑ Back to docs](index_bmp_impl_cpp_docs.md)

### `infinity_core`

```

module infinity_core:index_bmp.impl;

```

[↑ Back to docs](index_bmp_impl_cpp_docs.md)

### `infinity_exception`

```
import :status;
import :infinity_exception;
import :default_values;
```

[↑ Back to docs](index_bmp_impl_cpp_docs.md)

### `internal_types`

```
import sparse_info;
import internal_types;
import logical_type;
```

[↑ Back to docs](index_bmp_impl_cpp_docs.md)


## J

### `json`

```

nlohmann::json IndexBMP::Serialize() const {
    nlohmann::json res = IndexBase::Serialize();
```

[↑ Back to docs](index_bmp_impl_cpp_docs.md)


## K

### `KIND`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](index_bmp_impl_cpp_docs.md)


## L

### `LICENSE`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](index_bmp_impl_cpp_docs.md)

### `License`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](index_bmp_impl_cpp_docs.md)

### `Licensed`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](index_bmp_impl_cpp_docs.md)

### `LogicalType`

```
    auto &data_type = column_types_vector[column_id];
    if (data_type->type() != LogicalType::kSparse) {
        error_type = true;
```

[↑ Back to docs](index_bmp_impl_cpp_docs.md)

### `language`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](index_bmp_impl_cpp_docs.md)

### `law`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](index_bmp_impl_cpp_docs.md)

### `licenses`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](index_bmp_impl_cpp_docs.md)

### `limitations`

```
// See the License for the specific language governing permissions and
// limitations under the License.

```

[↑ Back to docs](index_bmp_impl_cpp_docs.md)

### `logical_type`

```
import internal_types;
import logical_type;

```

[↑ Back to docs](index_bmp_impl_cpp_docs.md)


## M

### `Make`

```

std::shared_ptr<IndexBMP> IndexBMP::Make(std::shared_ptr<std::string> index_name,
                                         std::shared_ptr<std::strin...
```

[↑ Back to docs](index_bmp_impl_cpp_docs.md)

### `make_shared`

```
    }
    return std::make_shared<IndexBMP>(index_name, index_comment, file_name, column_names, block_size, compress_type);
}
```

[↑ Back to docs](index_bmp_impl_cpp_docs.md)

### `max`

```
            block_size = std::stoi(para->param_value_);
            if (block_size <= 0 || block_size > std::numeric_limits<u8>::max() + 1) {
        ...
```

[↑ Back to docs](index_bmp_impl_cpp_docs.md)

### `may`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](index_bmp_impl_cpp_docs.md)

### `module`

```

module;

```

[↑ Back to docs](index_bmp_impl_cpp_docs.md)


## N

### `namespace`

```

namespace infinity {

```

[↑ Back to docs](index_bmp_impl_cpp_docs.md)

### `nlohmann`

```

nlohmann::json IndexBMP::Serialize() const {
    nlohmann::json res = IndexBase::Serialize();
```

[↑ Back to docs](index_bmp_impl_cpp_docs.md)

### `not`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](index_bmp_impl_cpp_docs.md)

### `numeric_limits`

```
            block_size = std::stoi(para->param_value_);
            if (block_size <= 0 || block_size > std::numeric_limits<u8>::max() + 1) {
        ...
```

[↑ Back to docs](index_bmp_impl_cpp_docs.md)


## O

### `obtain`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](index_bmp_impl_cpp_docs.md)

### `org`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](index_bmp_impl_cpp_docs.md)


## P

### `para`

```
                                         std::vector<std::string> column_names,
                                         const std::vector<InitParamet...
```

[↑ Back to docs](index_bmp_impl_cpp_docs.md)

### `param_name_`

```
    for (const auto *para : index_param_list) {
        if (para->param_name_ == "block_size") {
            block_size = std::stoi(para->param_value_...
```

[↑ Back to docs](index_bmp_impl_cpp_docs.md)

### `param_value_`

```
        if (para->param_name_ == "block_size") {
            block_size = std::stoi(para->param_value_);
            if (block_size <= 0 || block_size...
```

[↑ Back to docs](index_bmp_impl_cpp_docs.md)

### `permissions`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](index_bmp_impl_cpp_docs.md)

### `ptr`

```

std::shared_ptr<IndexBMP> IndexBMP::Make(std::shared_ptr<std::string> index_name,
                                         std::shared_ptr<std::strin...
```

[↑ Back to docs](index_bmp_impl_cpp_docs.md)


## R

### `RecoverableError`

```
                Status status = Status::InvalidIndexParam("Block size");
                RecoverableError(status);
            }
```

[↑ Back to docs](index_bmp_impl_cpp_docs.md)

### `required`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](index_bmp_impl_cpp_docs.md)

### `res`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](index_bmp_impl_cpp_docs.md)

### `reserved`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](index_bmp_impl_cpp_docs.md)

### `return`

```
    }
    return std::make_shared<IndexBMP>(index_name, index_comment, file_name, column_names, block_size, compress_type);
}
```

[↑ Back to docs](index_bmp_impl_cpp_docs.md)

### `rights`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](index_bmp_impl_cpp_docs.md)


## S

### `See`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](index_bmp_impl_cpp_docs.md)

### `Serialize`

```

nlohmann::json IndexBMP::Serialize() const {
    nlohmann::json res = IndexBase::Serialize();
```

[↑ Back to docs](index_bmp_impl_cpp_docs.md)

### `SparseInfo`

```
    } else {
        auto *sparse_info = static_cast<SparseInfo *>(data_type->type_info().get());
        if (sparse_info->DataType() != EmbeddingData...
```

[↑ Back to docs](index_bmp_impl_cpp_docs.md)

### `Status`

```
            if (block_size <= 0 || block_size > std::numeric_limits<u8>::max() + 1) {
                Status status = Status::InvalidIndexParam("Block...
```

[↑ Back to docs](index_bmp_impl_cpp_docs.md)

### `serialize`

```
import statement_common;
import serialize;
import sparse_info;
```

[↑ Back to docs](index_bmp_impl_cpp_docs.md)

### `shared_ptr`

```

std::shared_ptr<IndexBMP> IndexBMP::Make(std::shared_ptr<std::string> index_name,
                                         std::shared_ptr<std::strin...
```

[↑ Back to docs](index_bmp_impl_cpp_docs.md)

### `size`

```
                                         const std::vector<InitParameter *> &index_param_list) {
    size_t block_size = BMP_BLOCK_SIZE;
    BMPCompre...
```

[↑ Back to docs](index_bmp_impl_cpp_docs.md)

### `size_t`

```
                                         const std::vector<InitParameter *> &index_param_list) {
    size_t block_size = BMP_BLOCK_SIZE;
    BMPCompre...
```

[↑ Back to docs](index_bmp_impl_cpp_docs.md)

### `sizeof`

```
    i32 size = IndexBase::GetSizeInBytes();
    size += sizeof(block_size_);
    size += sizeof(i8);
```

[↑ Back to docs](index_bmp_impl_cpp_docs.md)

### `software`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](index_bmp_impl_cpp_docs.md)

### `sparse_info`

```
import serialize;
import sparse_info;
import internal_types;
```

[↑ Back to docs](index_bmp_impl_cpp_docs.md)

### `specific`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](index_bmp_impl_cpp_docs.md)

### `statement_common`

```

import statement_common;
import serialize;
```

[↑ Back to docs](index_bmp_impl_cpp_docs.md)

### `static_cast`

```
    } else {
        auto *sparse_info = static_cast<SparseInfo *>(data_type->type_info().get());
        if (sparse_info->DataType() != EmbeddingData...
```

[↑ Back to docs](index_bmp_impl_cpp_docs.md)

### `status`

```
import :index_bmp;
import :status;
import :infinity_exception;
```

[↑ Back to docs](index_bmp_impl_cpp_docs.md)

### `std`

```

import std;

```

[↑ Back to docs](index_bmp_impl_cpp_docs.md)

### `stoi`

```
        if (para->param_name_ == "block_size") {
            block_size = std::stoi(para->param_value_);
            if (block_size <= 0 || block_size...
```

[↑ Back to docs](index_bmp_impl_cpp_docs.md)

### `str`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](index_bmp_impl_cpp_docs.md)

### `string`

```

std::shared_ptr<IndexBMP> IndexBMP::Make(std::shared_ptr<std::string> index_name,
                                         std::shared_ptr<std::strin...
```

[↑ Back to docs](index_bmp_impl_cpp_docs.md)

### `stringstream`

```
std::string IndexBMP::ToString() const {
    std::stringstream ss;
    ss << IndexBase::ToString() << ", " << block_size_;
```

[↑ Back to docs](index_bmp_impl_cpp_docs.md)


## T

### `ToString`

```
        Status status = Status::InvalidIndexDefinition(
            fmt::format("Attempt to create BMP index on column: {}, data type: {}.", column_na...
```

[↑ Back to docs](index_bmp_impl_cpp_docs.md)

### `the`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](index_bmp_impl_cpp_docs.md)

### `this`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](index_bmp_impl_cpp_docs.md)

### `true`

```
    if (data_type->type() != LogicalType::kSparse) {
        error_type = true;
    } else {
```

[↑ Back to docs](index_bmp_impl_cpp_docs.md)

### `type`

```
import sparse_info;
import internal_types;
import logical_type;
```

[↑ Back to docs](index_bmp_impl_cpp_docs.md)

### `type_info`

```
    } else {
        auto *sparse_info = static_cast<SparseInfo *>(data_type->type_info().get());
        if (sparse_info->DataType() != EmbeddingData...
```

[↑ Back to docs](index_bmp_impl_cpp_docs.md)


## U

### `Unless`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](index_bmp_impl_cpp_docs.md)

### `under`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](index_bmp_impl_cpp_docs.md)

### `use`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](index_bmp_impl_cpp_docs.md)


## V

### `ValidateColumnDataType`

```

void IndexBMP::ValidateColumnDataType(const std::shared_ptr<BaseTableRef> &base_table_ref, const std::string &column_name) {
    auto &column_names_v...
```

[↑ Back to docs](index_bmp_impl_cpp_docs.md)

### `Version`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](index_bmp_impl_cpp_docs.md)

### `vector`

```
                                         const std::string &file_name,
                                         std::vector<std::string> column_names,...
```

[↑ Back to docs](index_bmp_impl_cpp_docs.md)

### `void`

```

void IndexBMP::ValidateColumnDataType(const std::shared_ptr<BaseTableRef> &base_table_ref, const std::string &column_name) {
    auto &column_names_v...
```

[↑ Back to docs](index_bmp_impl_cpp_docs.md)


## W

### `WARRANTIES`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](index_bmp_impl_cpp_docs.md)

### `WITHOUT`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](index_bmp_impl_cpp_docs.md)

### `WriteAdv`

```

void IndexBMP::WriteAdv(char *&ptr) const {
    IndexBase::WriteAdv(ptr);
```

[↑ Back to docs](index_bmp_impl_cpp_docs.md)

### `WriteBufAdv`

```
    IndexBase::WriteAdv(ptr);
    WriteBufAdv(ptr, block_size_);
    WriteBufAdv(ptr, static_cast<i8>(compress_type_));
```

[↑ Back to docs](index_bmp_impl_cpp_docs.md)

### `with`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](index_bmp_impl_cpp_docs.md)

### `writing`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](index_bmp_impl_cpp_docs.md)

### `www`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](index_bmp_impl_cpp_docs.md)


## Y

### `You`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](index_bmp_impl_cpp_docs.md)

### `you`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](index_bmp_impl_cpp_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
