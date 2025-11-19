# Keywords Index: index_emvb_impl.cpp

**Source:** `src/storage/definition/index_emvb_impl.cpp`
**Total Keywords:** 166

---


## A

### `ANY`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](index_emvb_impl_cpp_docs.md)

### `All`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](index_emvb_impl_cpp_docs.md)

### `Apache`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](index_emvb_impl_cpp_docs.md)

### `Attempt`

```
        Status status =
            Status::InvalidIndexDefinition(fmt::format("Attempt to create index on column: {}, data type: {}.", column_name, d...
```

[↑ Back to docs](index_emvb_impl_cpp_docs.md)

### `accepable_residual_pq_subspace_bits`

```
constexpr std::array<u32, 8> accepable_residual_pq_subspace_num = {1, 2, 4, 8, 16, 32, 64, 128};
constexpr std::array<u32, 2> accepable_residual_pq_su...
```

[↑ Back to docs](index_emvb_impl_cpp_docs.md)

### `accepable_residual_pq_subspace_num`

```

constexpr std::array<u32, 8> accepable_residual_pq_subspace_num = {1, 2, 4, 8, 16, 32, 64, 128};
constexpr std::array<u32, 2> accepable_residual_pq_s...
```

[↑ Back to docs](index_emvb_impl_cpp_docs.md)

### `agreed`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](index_emvb_impl_cpp_docs.md)

### `and`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](index_emvb_impl_cpp_docs.md)

### `apache`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](index_emvb_impl_cpp_docs.md)

### `applicable`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](index_emvb_impl_cpp_docs.md)

### `array`

```

constexpr std::array<u32, 8> accepable_residual_pq_subspace_num = {1, 2, 4, 8, 16, 32, 64, 128};
constexpr std::array<u32, 2> accepable_residual_pq_s...
```

[↑ Back to docs](index_emvb_impl_cpp_docs.md)

### `auto`

```
void IndexEMVB::ValidateColumnDataType(const std::shared_ptr<BaseTableRef> &base_table_ref, const std::string &column_name) {
    auto &column_names_v...
```

[↑ Back to docs](index_emvb_impl_cpp_docs.md)


## B

### `BASIS`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](index_emvb_impl_cpp_docs.md)

### `BaseTableRef`

```
// TODO: now only support float element type
void IndexEMVB::ValidateColumnDataType(const std::shared_ptr<BaseTableRef> &base_table_ref, const std::st...
```

[↑ Back to docs](index_emvb_impl_cpp_docs.md)

### `BuildOtherParamsString`

```

std::string IndexEMVB::BuildOtherParamsString() const {
    return fmt::format("pq_subspace_num = {}, pq_subspace_bits = {}.", residual_pq_subspace_n...
```

[↑ Back to docs](index_emvb_impl_cpp_docs.md)

### `base_table_ref`

```
import :status;
import :base_table_ref;
import :infinity_exception;
```

[↑ Back to docs](index_emvb_impl_cpp_docs.md)

### `begin`

```
    auto &column_types_vector = *(base_table_ref->column_types_);
    size_t column_id = std::find(column_names_vector.begin(), column_names_vector.en...
```

[↑ Back to docs](index_emvb_impl_cpp_docs.md)


## C

### `CONDITIONS`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](index_emvb_impl_cpp_docs.md)

### `ColumnNotExist`

```
    if (column_id == column_names_vector.size()) {
        Status status = Status::ColumnNotExist(column_name);
        RecoverableError(status);
```

[↑ Back to docs](index_emvb_impl_cpp_docs.md)

### `Copyright`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](index_emvb_impl_cpp_docs.md)

### `char`

```

void IndexEMVB::WriteAdv(char *&ptr) const {
    IndexBase::WriteAdv(ptr);
```

[↑ Back to docs](index_emvb_impl_cpp_docs.md)

### `column`

```

// TODO: now only support tensor column
// TODO: now only support float element type
```

[↑ Back to docs](index_emvb_impl_cpp_docs.md)

### `column_id`

```
    auto &column_types_vector = *(base_table_ref->column_types_);
    size_t column_id = std::find(column_names_vector.begin(), column_names_vector.en...
```

[↑ Back to docs](index_emvb_impl_cpp_docs.md)

### `column_name`

```
// TODO: now only support float element type
void IndexEMVB::ValidateColumnDataType(const std::shared_ptr<BaseTableRef> &base_table_ref, const std::st...
```

[↑ Back to docs](index_emvb_impl_cpp_docs.md)

### `column_names`

```
void IndexEMVB::ValidateColumnDataType(const std::shared_ptr<BaseTableRef> &base_table_ref, const std::string &column_name) {
    auto &column_names_v...
```

[↑ Back to docs](index_emvb_impl_cpp_docs.md)

### `column_names_`

```
void IndexEMVB::ValidateColumnDataType(const std::shared_ptr<BaseTableRef> &base_table_ref, const std::string &column_name) {
    auto &column_names_v...
```

[↑ Back to docs](index_emvb_impl_cpp_docs.md)

### `column_names_vector`

```
void IndexEMVB::ValidateColumnDataType(const std::shared_ptr<BaseTableRef> &base_table_ref, const std::string &column_name) {
    auto &column_names_v...
```

[↑ Back to docs](index_emvb_impl_cpp_docs.md)

### `column_types_`

```
    auto &column_names_vector = *(base_table_ref->column_names_);
    auto &column_types_vector = *(base_table_ref->column_types_);
    size_t column_...
```

[↑ Back to docs](index_emvb_impl_cpp_docs.md)

### `column_types_vector`

```
    auto &column_names_vector = *(base_table_ref->column_names_);
    auto &column_types_vector = *(base_table_ref->column_types_);
    size_t column_...
```

[↑ Back to docs](index_emvb_impl_cpp_docs.md)

### `compliance`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](index_emvb_impl_cpp_docs.md)

### `const`

```
// TODO: now only support float element type
void IndexEMVB::ValidateColumnDataType(const std::shared_ptr<BaseTableRef> &base_table_ref, const std::st...
```

[↑ Back to docs](index_emvb_impl_cpp_docs.md)

### `constexpr`

```

constexpr std::array<u32, 8> accepable_residual_pq_subspace_num = {1, 2, 4, 8, 16, 32, 64, 128};
constexpr std::array<u32, 2> accepable_residual_pq_s...
```

[↑ Back to docs](index_emvb_impl_cpp_docs.md)

### `copy`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](index_emvb_impl_cpp_docs.md)

### `create`

```
        Status status =
            Status::InvalidIndexDefinition(fmt::format("Attempt to create index on column: {}, data type: {}.", column_name, d...
```

[↑ Back to docs](index_emvb_impl_cpp_docs.md)


## D

### `data`

```
        RecoverableError(status);
    } else if (auto &data_type = column_types_vector[column_id]; data_type->type() != LogicalType::kTensor) {
      ...
```

[↑ Back to docs](index_emvb_impl_cpp_docs.md)

### `data_type`

```
        RecoverableError(status);
    } else if (auto &data_type = column_types_vector[column_id]; data_type->type() != LogicalType::kTensor) {
      ...
```

[↑ Back to docs](index_emvb_impl_cpp_docs.md)

### `distributed`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](index_emvb_impl_cpp_docs.md)


## E

### `EmbeddingDataType`

```
    } else if (const auto embedding_info = static_cast<EmbeddingInfo *>(data_type->type_info().get());
               embedding_info->Type() != Embedd...
```

[↑ Back to docs](index_emvb_impl_cpp_docs.md)

### `EmbeddingInfo`

```
        RecoverableError(status);
    } else if (const auto embedding_info = static_cast<EmbeddingInfo *>(data_type->type_info().get());
             ...
```

[↑ Back to docs](index_emvb_impl_cpp_docs.md)

### `either`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](index_emvb_impl_cpp_docs.md)

### `element`

```
// TODO: now only support tensor column
// TODO: now only support float element type
void IndexEMVB::ValidateColumnDataType(const std::shared_ptr<Base...
```

[↑ Back to docs](index_emvb_impl_cpp_docs.md)

### `else`

```
        RecoverableError(status);
    } else if (auto &data_type = column_types_vector[column_id]; data_type->type() != LogicalType::kTensor) {
      ...
```

[↑ Back to docs](index_emvb_impl_cpp_docs.md)

### `embedding`

```
import type_info;
import embedding_info;
import internal_types;
```

[↑ Back to docs](index_emvb_impl_cpp_docs.md)

### `embedding_info`

```
import type_info;
import embedding_info;
import internal_types;
```

[↑ Back to docs](index_emvb_impl_cpp_docs.md)

### `end`

```
    auto &column_types_vector = *(base_table_ref->column_types_);
    size_t column_id = std::find(column_names_vector.begin(), column_names_vector.en...
```

[↑ Back to docs](index_emvb_impl_cpp_docs.md)

### `except`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](index_emvb_impl_cpp_docs.md)

### `express`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](index_emvb_impl_cpp_docs.md)


## F

### `file`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](index_emvb_impl_cpp_docs.md)

### `file_name`

```
                                           std::shared_ptr<std::string> index_comment,
                                           const std::string &f...
```

[↑ Back to docs](index_emvb_impl_cpp_docs.md)

### `find`

```
    auto &column_types_vector = *(base_table_ref->column_types_);
    size_t column_id = std::find(column_names_vector.begin(), column_names_vector.en...
```

[↑ Back to docs](index_emvb_impl_cpp_docs.md)

### `float`

```
// TODO: now only support tensor column
// TODO: now only support float element type
void IndexEMVB::ValidateColumnDataType(const std::shared_ptr<Base...
```

[↑ Back to docs](index_emvb_impl_cpp_docs.md)

### `fmt`

```
        Status status =
            Status::InvalidIndexDefinition(fmt::format("Attempt to create index on column: {}, data type: {}.", column_name, d...
```

[↑ Back to docs](index_emvb_impl_cpp_docs.md)

### `for`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](index_emvb_impl_cpp_docs.md)

### `format`

```
        Status status =
            Status::InvalidIndexDefinition(fmt::format("Attempt to create index on column: {}, data type: {}.", column_name, d...
```

[↑ Back to docs](index_emvb_impl_cpp_docs.md)


## G

### `GetSizeInBytes`

```

i32 IndexEMVB::GetSizeInBytes() const {
    size_t size = IndexBase::GetSizeInBytes();
```

[↑ Back to docs](index_emvb_impl_cpp_docs.md)

### `get`

```
        RecoverableError(status);
    } else if (const auto embedding_info = static_cast<EmbeddingInfo *>(data_type->type_info().get());
             ...
```

[↑ Back to docs](index_emvb_impl_cpp_docs.md)

### `governing`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](index_emvb_impl_cpp_docs.md)


## H

### `https`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](index_emvb_impl_cpp_docs.md)


## I

### `Inc`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](index_emvb_impl_cpp_docs.md)

### `IndexBase`

```

std::shared_ptr<IndexBase> IndexEMVB::Make(std::shared_ptr<std::string> index_name,
                                           std::shared_ptr<std::s...
```

[↑ Back to docs](index_emvb_impl_cpp_docs.md)

### `IndexEMVB`

```
// TODO: now only support float element type
void IndexEMVB::ValidateColumnDataType(const std::shared_ptr<BaseTableRef> &base_table_ref, const std::st...
```

[↑ Back to docs](index_emvb_impl_cpp_docs.md)

### `InfiniFlow`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](index_emvb_impl_cpp_docs.md)

### `InitParameter`

```
                                           std::vector<std::string> column_names,
                                           const std::vector<InitPar...
```

[↑ Back to docs](index_emvb_impl_cpp_docs.md)

### `InvalidIndexDefinition`

```
        Status status =
            Status::InvalidIndexDefinition(fmt::format("Attempt to create index on column: {}, data type: {}.", column_name, d...
```

[↑ Back to docs](index_emvb_impl_cpp_docs.md)

### `InvalidIndexParam`

```
            if (val <= 0) {
                Status status = Status::InvalidIndexParam("pq_subspace_num");
                RecoverableError(status);
```

[↑ Back to docs](index_emvb_impl_cpp_docs.md)

### `i32`

```

i32 IndexEMVB::GetSizeInBytes() const {
    size_t size = IndexBase::GetSizeInBytes();
```

[↑ Back to docs](index_emvb_impl_cpp_docs.md)

### `impl`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](index_emvb_impl_cpp_docs.md)

### `implied`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](index_emvb_impl_cpp_docs.md)

### `import`

```

import :index_emvb;
import :status;
```

[↑ Back to docs](index_emvb_impl_cpp_docs.md)

### `index`

```

module infinity_core:index_emvb.impl;

```

[↑ Back to docs](index_emvb_impl_cpp_docs.md)

### `index_comment`

```
std::shared_ptr<IndexBase> IndexEMVB::Make(std::shared_ptr<std::string> index_name,
                                           std::shared_ptr<std::st...
```

[↑ Back to docs](index_emvb_impl_cpp_docs.md)

### `index_emvb`

```

module infinity_core:index_emvb.impl;

```

[↑ Back to docs](index_emvb_impl_cpp_docs.md)

### `index_name`

```

std::shared_ptr<IndexBase> IndexEMVB::Make(std::shared_ptr<std::string> index_name,
                                           std::shared_ptr<std::s...
```

[↑ Back to docs](index_emvb_impl_cpp_docs.md)

### `index_param_list`

```
                                           std::vector<std::string> column_names,
                                           const std::vector<InitPar...
```

[↑ Back to docs](index_emvb_impl_cpp_docs.md)

### `infinity`

```

module infinity_core:index_emvb.impl;

```

[↑ Back to docs](index_emvb_impl_cpp_docs.md)

### `infinity_core`

```

module infinity_core:index_emvb.impl;

```

[↑ Back to docs](index_emvb_impl_cpp_docs.md)

### `infinity_exception`

```
import :base_table_ref;
import :infinity_exception;

```

[↑ Back to docs](index_emvb_impl_cpp_docs.md)

### `info`

```
import logical_type;
import type_info;
import embedding_info;
```

[↑ Back to docs](index_emvb_impl_cpp_docs.md)

### `int`

```
import embedding_info;
import internal_types;
import serialize;
```

[↑ Back to docs](index_emvb_impl_cpp_docs.md)

### `internal_types`

```
import embedding_info;
import internal_types;
import serialize;
```

[↑ Back to docs](index_emvb_impl_cpp_docs.md)


## J

### `json`

```

nlohmann::json IndexEMVB::Serialize() const {
    nlohmann::json res = IndexBase::Serialize();
```

[↑ Back to docs](index_emvb_impl_cpp_docs.md)


## K

### `KIND`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](index_emvb_impl_cpp_docs.md)


## L

### `LICENSE`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](index_emvb_impl_cpp_docs.md)

### `License`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](index_emvb_impl_cpp_docs.md)

### `Licensed`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](index_emvb_impl_cpp_docs.md)

### `LogicalType`

```
        RecoverableError(status);
    } else if (auto &data_type = column_types_vector[column_id]; data_type->type() != LogicalType::kTensor) {
      ...
```

[↑ Back to docs](index_emvb_impl_cpp_docs.md)

### `language`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](index_emvb_impl_cpp_docs.md)

### `law`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](index_emvb_impl_cpp_docs.md)

### `licenses`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](index_emvb_impl_cpp_docs.md)

### `limitations`

```
// See the License for the specific language governing permissions and
// limitations under the License.

```

[↑ Back to docs](index_emvb_impl_cpp_docs.md)

### `logical_type`

```

import logical_type;
import type_info;
```

[↑ Back to docs](index_emvb_impl_cpp_docs.md)


## M

### `Make`

```

std::shared_ptr<IndexBase> IndexEMVB::Make(std::shared_ptr<std::string> index_name,
                                           std::shared_ptr<std::s...
```

[↑ Back to docs](index_emvb_impl_cpp_docs.md)

### `make_shared`

```
    }
    return std::make_shared<IndexEMVB>(index_name,
                                       index_comment,
```

[↑ Back to docs](index_emvb_impl_cpp_docs.md)

### `may`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](index_emvb_impl_cpp_docs.md)

### `module`

```

module infinity_core:index_emvb.impl;

```

[↑ Back to docs](index_emvb_impl_cpp_docs.md)

### `move`

```
                                       file_name,
                                       std::move(column_names),
                                    ...
```

[↑ Back to docs](index_emvb_impl_cpp_docs.md)


## N

### `namespace`

```

namespace infinity {

```

[↑ Back to docs](index_emvb_impl_cpp_docs.md)

### `nlohmann`

```

nlohmann::json IndexEMVB::Serialize() const {
    nlohmann::json res = IndexBase::Serialize();
```

[↑ Back to docs](index_emvb_impl_cpp_docs.md)

### `not`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](index_emvb_impl_cpp_docs.md)

### `now`

```

// TODO: now only support tensor column
// TODO: now only support float element type
```

[↑ Back to docs](index_emvb_impl_cpp_docs.md)


## O

### `obtain`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](index_emvb_impl_cpp_docs.md)

### `only`

```

// TODO: now only support tensor column
// TODO: now only support float element type
```

[↑ Back to docs](index_emvb_impl_cpp_docs.md)

### `org`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](index_emvb_impl_cpp_docs.md)


## P

### `para`

```
                                           std::vector<std::string> column_names,
                                           const std::vector<InitPar...
```

[↑ Back to docs](index_emvb_impl_cpp_docs.md)

### `param_name_`

```
    for (auto para : index_param_list) {
        if (para->param_name_ == "pq_subspace_num") {
            const int val = std::stoi(para->param_value...
```

[↑ Back to docs](index_emvb_impl_cpp_docs.md)

### `param_value_`

```
        if (para->param_name_ == "pq_subspace_num") {
            const int val = std::stoi(para->param_value_);
            if (val <= 0) {
```

[↑ Back to docs](index_emvb_impl_cpp_docs.md)

### `permissions`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](index_emvb_impl_cpp_docs.md)

### `pq_subspace_bits`

```
std::string IndexEMVB::BuildOtherParamsString() const {
    return fmt::format("pq_subspace_num = {}, pq_subspace_bits = {}.", residual_pq_subspace_nu...
```

[↑ Back to docs](index_emvb_impl_cpp_docs.md)

### `pq_subspace_num`

```
std::string IndexEMVB::BuildOtherParamsString() const {
    return fmt::format("pq_subspace_num = {}, pq_subspace_bits = {}.", residual_pq_subspace_nu...
```

[↑ Back to docs](index_emvb_impl_cpp_docs.md)

### `ptr`

```
// TODO: now only support float element type
void IndexEMVB::ValidateColumnDataType(const std::shared_ptr<BaseTableRef> &base_table_ref, const std::st...
```

[↑ Back to docs](index_emvb_impl_cpp_docs.md)


## R

### `RecoverableError`

```
        Status status = Status::ColumnNotExist(column_name);
        RecoverableError(status);
    } else if (auto &data_type = column_types_vector[co...
```

[↑ Back to docs](index_emvb_impl_cpp_docs.md)

### `required`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](index_emvb_impl_cpp_docs.md)

### `res`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](index_emvb_impl_cpp_docs.md)

### `reserved`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](index_emvb_impl_cpp_docs.md)

### `residual_pq_subspace_bits`

```
std::string IndexEMVB::BuildOtherParamsString() const {
    return fmt::format("pq_subspace_num = {}, pq_subspace_bits = {}.", residual_pq_subspace_nu...
```

[↑ Back to docs](index_emvb_impl_cpp_docs.md)

### `residual_pq_subspace_bits_`

```
std::string IndexEMVB::BuildOtherParamsString() const {
    return fmt::format("pq_subspace_num = {}, pq_subspace_bits = {}.", residual_pq_subspace_nu...
```

[↑ Back to docs](index_emvb_impl_cpp_docs.md)

### `residual_pq_subspace_num`

```
std::string IndexEMVB::BuildOtherParamsString() const {
    return fmt::format("pq_subspace_num = {}, pq_subspace_bits = {}.", residual_pq_subspace_nu...
```

[↑ Back to docs](index_emvb_impl_cpp_docs.md)

### `residual_pq_subspace_num_`

```
std::string IndexEMVB::BuildOtherParamsString() const {
    return fmt::format("pq_subspace_num = {}, pq_subspace_bits = {}.", residual_pq_subspace_nu...
```

[↑ Back to docs](index_emvb_impl_cpp_docs.md)

### `return`

```
std::string IndexEMVB::BuildOtherParamsString() const {
    return fmt::format("pq_subspace_num = {}, pq_subspace_bits = {}.", residual_pq_subspace_nu...
```

[↑ Back to docs](index_emvb_impl_cpp_docs.md)

### `rights`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](index_emvb_impl_cpp_docs.md)


## S

### `See`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](index_emvb_impl_cpp_docs.md)

### `Serialize`

```

nlohmann::json IndexEMVB::Serialize() const {
    nlohmann::json res = IndexBase::Serialize();
```

[↑ Back to docs](index_emvb_impl_cpp_docs.md)

### `Status`

```
    if (column_id == column_names_vector.size()) {
        Status status = Status::ColumnNotExist(column_name);
        RecoverableError(status);
```

[↑ Back to docs](index_emvb_impl_cpp_docs.md)

### `serialize`

```
import internal_types;
import serialize;
import statement_common;
```

[↑ Back to docs](index_emvb_impl_cpp_docs.md)

### `shared_ptr`

```
// TODO: now only support float element type
void IndexEMVB::ValidateColumnDataType(const std::shared_ptr<BaseTableRef> &base_table_ref, const std::st...
```

[↑ Back to docs](index_emvb_impl_cpp_docs.md)

### `size`

```
    auto &column_types_vector = *(base_table_ref->column_types_);
    size_t column_id = std::find(column_names_vector.begin(), column_names_vector.en...
```

[↑ Back to docs](index_emvb_impl_cpp_docs.md)

### `size_t`

```
    auto &column_types_vector = *(base_table_ref->column_types_);
    size_t column_id = std::find(column_names_vector.begin(), column_names_vector.en...
```

[↑ Back to docs](index_emvb_impl_cpp_docs.md)

### `sizeof`

```
    size_t size = IndexBase::GetSizeInBytes();
    size += sizeof(residual_pq_subspace_num_);
    size += sizeof(residual_pq_subspace_bits_);
```

[↑ Back to docs](index_emvb_impl_cpp_docs.md)

### `software`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](index_emvb_impl_cpp_docs.md)

### `specific`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](index_emvb_impl_cpp_docs.md)

### `statement_common`

```
import serialize;
import statement_common;

```

[↑ Back to docs](index_emvb_impl_cpp_docs.md)

### `static_cast`

```
        RecoverableError(status);
    } else if (const auto embedding_info = static_cast<EmbeddingInfo *>(data_type->type_info().get());
             ...
```

[↑ Back to docs](index_emvb_impl_cpp_docs.md)

### `status`

```
import :index_emvb;
import :status;
import :base_table_ref;
```

[↑ Back to docs](index_emvb_impl_cpp_docs.md)

### `std`

```

import std;
import third_party;
```

[↑ Back to docs](index_emvb_impl_cpp_docs.md)

### `stoi`

```
        if (para->param_name_ == "pq_subspace_num") {
            const int val = std::stoi(para->param_value_);
            if (val <= 0) {
```

[↑ Back to docs](index_emvb_impl_cpp_docs.md)

### `str`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](index_emvb_impl_cpp_docs.md)

### `string`

```
// TODO: now only support float element type
void IndexEMVB::ValidateColumnDataType(const std::shared_ptr<BaseTableRef> &base_table_ref, const std::st...
```

[↑ Back to docs](index_emvb_impl_cpp_docs.md)

### `stringstream`

```
std::string IndexEMVB::ToString() const {
    std::stringstream ss;
    ss << IndexBase::ToString() << ", " << BuildOtherParamsString();
```

[↑ Back to docs](index_emvb_impl_cpp_docs.md)

### `support`

```

// TODO: now only support tensor column
// TODO: now only support float element type
```

[↑ Back to docs](index_emvb_impl_cpp_docs.md)


## T

### `TODO`

```

// TODO: now only support tensor column
// TODO: now only support float element type
```

[↑ Back to docs](index_emvb_impl_cpp_docs.md)

### `ToString`

```
        Status status =
            Status::InvalidIndexDefinition(fmt::format("Attempt to create index on column: {}, data type: {}.", column_name, d...
```

[↑ Back to docs](index_emvb_impl_cpp_docs.md)

### `Type`

```
// TODO: now only support float element type
void IndexEMVB::ValidateColumnDataType(const std::shared_ptr<BaseTableRef> &base_table_ref, const std::st...
```

[↑ Back to docs](index_emvb_impl_cpp_docs.md)

### `tensor`

```

// TODO: now only support tensor column
// TODO: now only support float element type
```

[↑ Back to docs](index_emvb_impl_cpp_docs.md)

### `the`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](index_emvb_impl_cpp_docs.md)

### `third_party`

```
import std;
import third_party;

```

[↑ Back to docs](index_emvb_impl_cpp_docs.md)

### `this`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](index_emvb_impl_cpp_docs.md)

### `type`

```

import logical_type;
import type_info;
```

[↑ Back to docs](index_emvb_impl_cpp_docs.md)

### `type_info`

```
import logical_type;
import type_info;
import embedding_info;
```

[↑ Back to docs](index_emvb_impl_cpp_docs.md)


## U

### `Unless`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](index_emvb_impl_cpp_docs.md)

### `u32`

```

constexpr std::array<u32, 8> accepable_residual_pq_subspace_num = {1, 2, 4, 8, 16, 32, 64, 128};
constexpr std::array<u32, 2> accepable_residual_pq_s...
```

[↑ Back to docs](index_emvb_impl_cpp_docs.md)

### `under`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](index_emvb_impl_cpp_docs.md)

### `use`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](index_emvb_impl_cpp_docs.md)


## V

### `ValidateColumnDataType`

```
// TODO: now only support float element type
void IndexEMVB::ValidateColumnDataType(const std::shared_ptr<BaseTableRef> &base_table_ref, const std::st...
```

[↑ Back to docs](index_emvb_impl_cpp_docs.md)

### `Version`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](index_emvb_impl_cpp_docs.md)

### `val`

```
        Status status =
            Status::InvalidIndexDefinition(fmt::format("Attempt to create index on column: {}, data type: {}.", column_name, d...
```

[↑ Back to docs](index_emvb_impl_cpp_docs.md)

### `vector`

```
void IndexEMVB::ValidateColumnDataType(const std::shared_ptr<BaseTableRef> &base_table_ref, const std::string &column_name) {
    auto &column_names_v...
```

[↑ Back to docs](index_emvb_impl_cpp_docs.md)

### `void`

```
// TODO: now only support float element type
void IndexEMVB::ValidateColumnDataType(const std::shared_ptr<BaseTableRef> &base_table_ref, const std::st...
```

[↑ Back to docs](index_emvb_impl_cpp_docs.md)


## W

### `WARRANTIES`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](index_emvb_impl_cpp_docs.md)

### `WITHOUT`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](index_emvb_impl_cpp_docs.md)

### `WriteAdv`

```

void IndexEMVB::WriteAdv(char *&ptr) const {
    IndexBase::WriteAdv(ptr);
```

[↑ Back to docs](index_emvb_impl_cpp_docs.md)

### `WriteBufAdv`

```
    IndexBase::WriteAdv(ptr);
    WriteBufAdv(ptr, residual_pq_subspace_num_);
    WriteBufAdv(ptr, residual_pq_subspace_bits_);
```

[↑ Back to docs](index_emvb_impl_cpp_docs.md)

### `with`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](index_emvb_impl_cpp_docs.md)

### `writing`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](index_emvb_impl_cpp_docs.md)

### `www`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](index_emvb_impl_cpp_docs.md)


## Y

### `You`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](index_emvb_impl_cpp_docs.md)

### `you`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](index_emvb_impl_cpp_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
