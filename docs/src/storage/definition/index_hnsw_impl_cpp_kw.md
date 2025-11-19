# Keywords Index: index_hnsw_impl.cpp

**Source:** `src/storage/definition/index_hnsw_impl.cpp`
**Total Keywords:** 234

---


## A

### `ANY`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](index_hnsw_impl_cpp_docs.md)

### `All`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](index_hnsw_impl_cpp_docs.md)

### `Apache`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](index_hnsw_impl_cpp_docs.md)

### `Attempt`

```
            RecoverableError(Status::InvalidIndexDefinition(
                fmt::format("Attempt to create HNSW index on column: {}, data type: {}.",...
```

[↑ Back to docs](index_hnsw_impl_cpp_docs.md)

### `agreed`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](index_hnsw_impl_cpp_docs.md)

### `alpha`

```
LSGConfig LSGConfig::FromString(const std::string &str) {
    // example: "sample_raito=0.01,ls_k=10,alpha=1.0"
    LSGConfig lsg_config;
```

[↑ Back to docs](index_hnsw_impl_cpp_docs.md)

### `alpha_`

```
        } else if (key == "alpha") {
            lsg_config.alpha_ = std::stof(std::string(value));
        } else {
```

[↑ Back to docs](index_hnsw_impl_cpp_docs.md)

### `and`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](index_hnsw_impl_cpp_docs.md)

### `apache`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](index_hnsw_impl_cpp_docs.md)

### `applicable`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](index_hnsw_impl_cpp_docs.md)

### `auto`

```
    do {
        auto r = sv.find(',');
        if (r == std::string_view::npos) {
```

[↑ Back to docs](index_hnsw_impl_cpp_docs.md)


## B

### `BASIS`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](index_hnsw_impl_cpp_docs.md)

### `BaseTableRef`

```

void IndexHnsw::ValidateColumnDataType(const std::shared_ptr<BaseTableRef> &base_table_ref,
                                       const std::string ...
```

[↑ Back to docs](index_hnsw_impl_cpp_docs.md)

### `BuildOtherParamsString`

```

std::string IndexHnsw::BuildOtherParamsString() const {
    std::stringstream ss;
```

[↑ Back to docs](index_hnsw_impl_cpp_docs.md)

### `base_table_ref`

```

void IndexHnsw::ValidateColumnDataType(const std::shared_ptr<BaseTableRef> &base_table_ref,
                                       const std::string ...
```

[↑ Back to docs](index_hnsw_impl_cpp_docs.md)

### `begin`

```
    const auto &column_types_vector = *(base_table_ref->column_types_);
    const size_t column_id = std::find(column_names_vector.begin(), column_nam...
```

[↑ Back to docs](index_hnsw_impl_cpp_docs.md)

### `block_size`

```
    size_t ef_construction = HNSW_EF_CONSTRUCTION;
    size_t block_size = HNSW_BLOCK_SIZE;
    MetricType metric_type = MetricType::kInvalid;
```

[↑ Back to docs](index_hnsw_impl_cpp_docs.md)

### `block_size_`

```
    return metric_type_ == other.metric_type_ && encode_type_ == other.encode_type_ && build_type_ == other.build_type_ && M_ == other.M_ &&
         ...
```

[↑ Back to docs](index_hnsw_impl_cpp_docs.md)

### `bool`

```
    std::string_view sv(str);
    bool end = false;
    do {
```

[↑ Back to docs](index_hnsw_impl_cpp_docs.md)

### `break`

```
        case LogicalType::kMultiVector: {
            break;
        }
```

[↑ Back to docs](index_hnsw_impl_cpp_docs.md)

### `build_type`

```

std::string HnswBuildTypeToString(HnswBuildType build_type) {
    switch (build_type) {
```

[↑ Back to docs](index_hnsw_impl_cpp_docs.md)

### `build_type_`

```
    }
    return metric_type_ == other.metric_type_ && encode_type_ == other.encode_type_ && build_type_ == other.build_type_ && M_ == other.M_ &&
   ...
```

[↑ Back to docs](index_hnsw_impl_cpp_docs.md)


## C

### `CONDITIONS`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](index_hnsw_impl_cpp_docs.md)

### `ColumnNotExist`

```
    if (column_id == column_names_vector.size()) {
        RecoverableError(Status::ColumnNotExist(column_name));
    }
```

[↑ Back to docs](index_hnsw_impl_cpp_docs.md)

### `Copyright`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](index_hnsw_impl_cpp_docs.md)

### `case`

```
    switch (encode_type) {
        case HnswEncodeType::kPlain:
            return "plain";
```

[↑ Back to docs](index_hnsw_impl_cpp_docs.md)

### `char`

```

void LSGConfig::WriteAdv(char *&ptr) const {
    WriteBufAdv<float>(ptr, sample_ratio_);
```

[↑ Back to docs](index_hnsw_impl_cpp_docs.md)

### `column`

```
                                           const std::string &file_name,
                                           std::vector<std::string> column_na...
```

[↑ Back to docs](index_hnsw_impl_cpp_docs.md)

### `column_id`

```
    const auto &column_types_vector = *(base_table_ref->column_types_);
    const size_t column_id = std::find(column_names_vector.begin(), column_nam...
```

[↑ Back to docs](index_hnsw_impl_cpp_docs.md)

### `column_name`

```
                                           const std::string &file_name,
                                           std::vector<std::string> column_na...
```

[↑ Back to docs](index_hnsw_impl_cpp_docs.md)

### `column_names`

```
                                           const std::string &file_name,
                                           std::vector<std::string> column_na...
```

[↑ Back to docs](index_hnsw_impl_cpp_docs.md)

### `column_names_`

```
bool IndexHnsw::operator==(const IndexHnsw &other) const {
    if (this->index_type_ != other.index_type_ || this->file_name_ != other.file_name_ || t...
```

[↑ Back to docs](index_hnsw_impl_cpp_docs.md)

### `column_names_vector`

```
                                       const std::vector<InitParameter *> &index_param_list) {
    const auto &column_names_vector = *(base_table_ref-...
```

[↑ Back to docs](index_hnsw_impl_cpp_docs.md)

### `column_types_`

```
    const auto &column_names_vector = *(base_table_ref->column_names_);
    const auto &column_types_vector = *(base_table_ref->column_types_);
    co...
```

[↑ Back to docs](index_hnsw_impl_cpp_docs.md)

### `column_types_vector`

```
    const auto &column_names_vector = *(base_table_ref->column_names_);
    const auto &column_types_vector = *(base_table_ref->column_types_);
    co...
```

[↑ Back to docs](index_hnsw_impl_cpp_docs.md)

### `compliance`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](index_hnsw_impl_cpp_docs.md)

### `const`

```

HnswEncodeType StringToHnswEncodeType(const std::string &str) {
    if (str == "plain") {
```

[↑ Back to docs](index_hnsw_impl_cpp_docs.md)

### `copy`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](index_hnsw_impl_cpp_docs.md)

### `create`

```
            RecoverableError(Status::InvalidIndexDefinition(
                fmt::format("Attempt to create HNSW index on column: {}, data type: {}.",...
```

[↑ Back to docs](index_hnsw_impl_cpp_docs.md)


## D

### `DataType`

```

void IndexHnsw::ValidateColumnDataType(const std::shared_ptr<BaseTableRef> &base_table_ref,
                                       const std::string ...
```

[↑ Back to docs](index_hnsw_impl_cpp_docs.md)

### `data`

```

import data_type;
import embedding_info;
```

[↑ Back to docs](index_hnsw_impl_cpp_docs.md)

### `data_type`

```

import data_type;
import embedding_info;
```

[↑ Back to docs](index_hnsw_impl_cpp_docs.md)

### `data_type_ptr`

```
    }
    const DataType *data_type_ptr = column_types_vector[column_id].get();
    switch (data_type_ptr->type()) {
```

[↑ Back to docs](index_hnsw_impl_cpp_docs.md)

### `default`

```
import :infinity_exception;
import :default_values;
import :index_base;
```

[↑ Back to docs](index_hnsw_impl_cpp_docs.md)

### `default_values`

```
import :infinity_exception;
import :default_values;
import :index_base;
```

[↑ Back to docs](index_hnsw_impl_cpp_docs.md)

### `distributed`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](index_hnsw_impl_cpp_docs.md)

### `dynamic_cast`

```
    }
    const auto embedding_info = dynamic_cast<const EmbeddingInfo *>(data_type_ptr->type_info().get());
    const EmbeddingDataType embedding_dat...
```

[↑ Back to docs](index_hnsw_impl_cpp_docs.md)


## E

### `EmbeddingDataType`

```
    const auto embedding_info = dynamic_cast<const EmbeddingInfo *>(data_type_ptr->type_info().get());
    const EmbeddingDataType embedding_data_type...
```

[↑ Back to docs](index_hnsw_impl_cpp_docs.md)

### `EmbeddingInfo`

```
    }
    const auto embedding_info = dynamic_cast<const EmbeddingInfo *>(data_type_ptr->type_info().get());
    const EmbeddingDataType embedding_dat...
```

[↑ Back to docs](index_hnsw_impl_cpp_docs.md)

### `Encode`

```

HnswEncodeType StringToHnswEncodeType(const std::string &str) {
    if (str == "plain") {
```

[↑ Back to docs](index_hnsw_impl_cpp_docs.md)

### `ef_construction`

```
    size_t M = HNSW_M;
    size_t ef_construction = HNSW_EF_CONSTRUCTION;
    size_t block_size = HNSW_BLOCK_SIZE;
```

[↑ Back to docs](index_hnsw_impl_cpp_docs.md)

### `ef_construction_`

```
    return metric_type_ == other.metric_type_ && encode_type_ == other.encode_type_ && build_type_ == other.build_type_ && M_ == other.M_ &&
         ...
```

[↑ Back to docs](index_hnsw_impl_cpp_docs.md)

### `either`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](index_hnsw_impl_cpp_docs.md)

### `element`

```
                    RecoverableError(Status::InvalidIndexDefinition(fmt::format(
                        "Attempt to create HNSW index with LVQ encodi...
```

[↑ Back to docs](index_hnsw_impl_cpp_docs.md)

### `else`

```
        return HnswEncodeType::kPlain;
    } else if (str == "lvq") {
        return HnswEncodeType::kLVQ;
```

[↑ Back to docs](index_hnsw_impl_cpp_docs.md)

### `embedding_data_type`

```
    const auto embedding_info = dynamic_cast<const EmbeddingInfo *>(data_type_ptr->type_info().get());
    const EmbeddingDataType embedding_data_type...
```

[↑ Back to docs](index_hnsw_impl_cpp_docs.md)

### `embedding_info`

```
import data_type;
import embedding_info;
import internal_types;
```

[↑ Back to docs](index_hnsw_impl_cpp_docs.md)

### `empty`

```
void TrimSpace(std::string_view &str) {
    if (str.empty()) {
        return;
```

[↑ Back to docs](index_hnsw_impl_cpp_docs.md)

### `encode`

```

std::string HnswEncodeTypeToString(HnswEncodeType encode_type) {
    switch (encode_type) {
```

[↑ Back to docs](index_hnsw_impl_cpp_docs.md)

### `encode_type`

```

std::string HnswEncodeTypeToString(HnswEncodeType encode_type) {
    switch (encode_type) {
```

[↑ Back to docs](index_hnsw_impl_cpp_docs.md)

### `encode_type_`

```
    }
    return metric_type_ == other.metric_type_ && encode_type_ == other.encode_type_ && build_type_ == other.build_type_ && M_ == other.M_ &&
   ...
```

[↑ Back to docs](index_hnsw_impl_cpp_docs.md)

### `encoding`

```
                    RecoverableError(Status::InvalidIndexDefinition(fmt::format(
                        "Attempt to create HNSW index with LVQ encodi...
```

[↑ Back to docs](index_hnsw_impl_cpp_docs.md)

### `end`

```
    std::string_view sv(str);
    bool end = false;
    do {
```

[↑ Back to docs](index_hnsw_impl_cpp_docs.md)

### `example`

```
LSGConfig LSGConfig::FromString(const std::string &str) {
    // example: "sample_raito=0.01,ls_k=10,alpha=1.0"
    LSGConfig lsg_config;
```

[↑ Back to docs](index_hnsw_impl_cpp_docs.md)

### `except`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](index_hnsw_impl_cpp_docs.md)

### `express`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](index_hnsw_impl_cpp_docs.md)


## F

### `FromString`

```

LSGConfig LSGConfig::FromString(const std::string &str) {
    // example: "sample_raito=0.01,ls_k=10,alpha=1.0"
```

[↑ Back to docs](index_hnsw_impl_cpp_docs.md)

### `false`

```
    std::string_view sv(str);
    bool end = false;
    do {
```

[↑ Back to docs](index_hnsw_impl_cpp_docs.md)

### `file`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](index_hnsw_impl_cpp_docs.md)

### `file_name`

```
                                           std::shared_ptr<std::string> index_comment,
                                           const std::string &f...
```

[↑ Back to docs](index_hnsw_impl_cpp_docs.md)

### `file_name_`

```
bool IndexHnsw::operator==(const IndexHnsw &other) const {
    if (this->index_type_ != other.index_type_ || this->file_name_ != other.file_name_ || t...
```

[↑ Back to docs](index_hnsw_impl_cpp_docs.md)

### `find`

```
    }
    str.remove_prefix(str.find_first_not_of(' '));
    str.remove_suffix(str.size() - str.find_last_not_of(' ') - 1);
```

[↑ Back to docs](index_hnsw_impl_cpp_docs.md)

### `find_first_not_of`

```
    }
    str.remove_prefix(str.find_first_not_of(' '));
    str.remove_suffix(str.size() - str.find_last_not_of(' ') - 1);
```

[↑ Back to docs](index_hnsw_impl_cpp_docs.md)

### `find_last_not_of`

```
    str.remove_prefix(str.find_first_not_of(' '));
    str.remove_suffix(str.size() - str.find_last_not_of(' ') - 1);
}
```

[↑ Back to docs](index_hnsw_impl_cpp_docs.md)

### `float`

```
void LSGConfig::WriteAdv(char *&ptr) const {
    WriteBufAdv<float>(ptr, sample_ratio_);
    WriteBufAdv<size_t>(ptr, ls_k_);
```

[↑ Back to docs](index_hnsw_impl_cpp_docs.md)

### `fmt`

```
            RecoverableError(Status::InvalidIndexDefinition(
                fmt::format("Attempt to create HNSW index on column: {}, data type: {}.",...
```

[↑ Back to docs](index_hnsw_impl_cpp_docs.md)

### `for`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](index_hnsw_impl_cpp_docs.md)

### `format`

```
            RecoverableError(Status::InvalidIndexDefinition(
                fmt::format("Attempt to create HNSW index on column: {}, data type: {}.",...
```

[↑ Back to docs](index_hnsw_impl_cpp_docs.md)


## G

### `GetSizeInBytes`

```

size_t LSGConfig::GetSizeInBytes() const {
    size_t size = 0;
```

[↑ Back to docs](index_hnsw_impl_cpp_docs.md)

### `get`

```
    }
    const DataType *data_type_ptr = column_types_vector[column_id].get();
    switch (data_type_ptr->type()) {
```

[↑ Back to docs](index_hnsw_impl_cpp_docs.md)

### `governing`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](index_hnsw_impl_cpp_docs.md)


## H

### `HNSW`

```
                                           const std::vector<InitParameter *> &index_param_list) {
    size_t M = HNSW_M;
    size_t ef_construction =...
```

[↑ Back to docs](index_hnsw_impl_cpp_docs.md)

### `HNSW_BLOCK_SIZE`

```
    size_t ef_construction = HNSW_EF_CONSTRUCTION;
    size_t block_size = HNSW_BLOCK_SIZE;
    MetricType metric_type = MetricType::kInvalid;
```

[↑ Back to docs](index_hnsw_impl_cpp_docs.md)

### `HNSW_EF_CONSTRUCTION`

```
    size_t M = HNSW_M;
    size_t ef_construction = HNSW_EF_CONSTRUCTION;
    size_t block_size = HNSW_BLOCK_SIZE;
```

[↑ Back to docs](index_hnsw_impl_cpp_docs.md)

### `HNSW_M`

```
                                           const std::vector<InitParameter *> &index_param_list) {
    size_t M = HNSW_M;
    size_t ef_construction =...
```

[↑ Back to docs](index_hnsw_impl_cpp_docs.md)

### `HnswBuildType`

```

std::string HnswBuildTypeToString(HnswBuildType build_type) {
    switch (build_type) {
```

[↑ Back to docs](index_hnsw_impl_cpp_docs.md)

### `HnswBuildTypeToString`

```

std::string HnswBuildTypeToString(HnswBuildType build_type) {
    switch (build_type) {
```

[↑ Back to docs](index_hnsw_impl_cpp_docs.md)

### `HnswEncodeType`

```

HnswEncodeType StringToHnswEncodeType(const std::string &str) {
    if (str == "plain") {
```

[↑ Back to docs](index_hnsw_impl_cpp_docs.md)

### `HnswEncodeTypeToString`

```

std::string HnswEncodeTypeToString(HnswEncodeType encode_type) {
    switch (encode_type) {
```

[↑ Back to docs](index_hnsw_impl_cpp_docs.md)

### `has_value`

```
    WriteBufAdv(ptr, block_size_);
    WriteBufAdv(ptr, lsg_config_.has_value());
    if (lsg_config_) {
```

[↑ Back to docs](index_hnsw_impl_cpp_docs.md)

### `hnsw_lsg_builder`

```
import :index_base;
import :hnsw_lsg_builder;

```

[↑ Back to docs](index_hnsw_impl_cpp_docs.md)

### `https`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](index_hnsw_impl_cpp_docs.md)


## I

### `Inc`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](index_hnsw_impl_cpp_docs.md)

### `IndexBase`

```

std::shared_ptr<IndexBase> IndexHnsw::Make(std::shared_ptr<std::string> index_name,
                                           std::shared_ptr<std::s...
```

[↑ Back to docs](index_hnsw_impl_cpp_docs.md)

### `IndexHnsw`

```

std::shared_ptr<IndexBase> IndexHnsw::Make(std::shared_ptr<std::string> index_name,
                                           std::shared_ptr<std::s...
```

[↑ Back to docs](index_hnsw_impl_cpp_docs.md)

### `InfiniFlow`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](index_hnsw_impl_cpp_docs.md)

### `InitParameter`

```
                                           std::vector<std::string> column_names,
                                           const std::vector<InitPar...
```

[↑ Back to docs](index_hnsw_impl_cpp_docs.md)

### `InvalidIndexDefinition`

```
        default: {
            RecoverableError(Status::InvalidIndexDefinition(
                fmt::format("Attempt to create HNSW index on column: {...
```

[↑ Back to docs](index_hnsw_impl_cpp_docs.md)

### `InvalidIndexParam`

```
        if (pos == std::string_view::npos) {
            Status status = Status::InvalidIndexParam(std::string(kv));
            RecoverableError(stat...
```

[↑ Back to docs](index_hnsw_impl_cpp_docs.md)

### `i32`

```

i32 IndexHnsw::GetSizeInBytes() const {
    size_t size = IndexBase::GetSizeInBytes();
```

[↑ Back to docs](index_hnsw_impl_cpp_docs.md)

### `impl`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](index_hnsw_impl_cpp_docs.md)

### `implied`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](index_hnsw_impl_cpp_docs.md)

### `import`

```

import :index_hnsw;
import :status;
```

[↑ Back to docs](index_hnsw_impl_cpp_docs.md)

### `index`

```

module infinity_core:index_hnsw.impl;

```

[↑ Back to docs](index_hnsw_impl_cpp_docs.md)

### `index_base`

```
import :status;
import :index_base;
import :infinity_exception;
```

[↑ Back to docs](index_hnsw_impl_cpp_docs.md)

### `index_comment`

```
std::shared_ptr<IndexBase> IndexHnsw::Make(std::shared_ptr<std::string> index_name,
                                           std::shared_ptr<std::st...
```

[↑ Back to docs](index_hnsw_impl_cpp_docs.md)

### `index_hnsw`

```

module infinity_core:index_hnsw.impl;

```

[↑ Back to docs](index_hnsw_impl_cpp_docs.md)

### `index_name`

```

std::shared_ptr<IndexBase> IndexHnsw::Make(std::shared_ptr<std::string> index_name,
                                           std::shared_ptr<std::s...
```

[↑ Back to docs](index_hnsw_impl_cpp_docs.md)

### `index_param_list`

```
                                           std::vector<std::string> column_names,
                                           const std::vector<InitPar...
```

[↑ Back to docs](index_hnsw_impl_cpp_docs.md)

### `index_type_`

```
bool IndexHnsw::operator==(const IndexHnsw &other) const {
    if (this->index_type_ != other.index_type_ || this->file_name_ != other.file_name_ || t...
```

[↑ Back to docs](index_hnsw_impl_cpp_docs.md)

### `infinity`

```

module infinity_core:index_hnsw.impl;

```

[↑ Back to docs](index_hnsw_impl_cpp_docs.md)

### `infinity_core`

```

module infinity_core:index_hnsw.impl;

```

[↑ Back to docs](index_hnsw_impl_cpp_docs.md)

### `infinity_exception`

```
import :index_base;
import :infinity_exception;
import :default_values;
```

[↑ Back to docs](index_hnsw_impl_cpp_docs.md)

### `int8`

```
    }
    // TODO: now only support float, int8, uint8?
    switch (embedding_data_type) {
```

[↑ Back to docs](index_hnsw_impl_cpp_docs.md)

### `internal_types`

```
import embedding_info;
import internal_types;
import logical_type;
```

[↑ Back to docs](index_hnsw_impl_cpp_docs.md)

### `invalid`

```
        default:
            return "invalid";
    }
```

[↑ Back to docs](index_hnsw_impl_cpp_docs.md)


## J

### `json`

```

nlohmann::json IndexHnsw::Serialize() const {
    nlohmann::json res = IndexBase::Serialize();
```

[↑ Back to docs](index_hnsw_impl_cpp_docs.md)


## K

### `KIND`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](index_hnsw_impl_cpp_docs.md)

### `key`

```
        }
        auto key = kv.substr(0, pos);
        auto value = kv.substr(pos + 1);
```

[↑ Back to docs](index_hnsw_impl_cpp_docs.md)


## L

### `LICENSE`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](index_hnsw_impl_cpp_docs.md)

### `LSGConfig`

```

LSGConfig LSGConfig::FromString(const std::string &str) {
    // example: "sample_raito=0.01,ls_k=10,alpha=1.0"
```

[↑ Back to docs](index_hnsw_impl_cpp_docs.md)

### `LVQ`

```
    } else if (str == "lvq") {
        return HnswEncodeType::kLVQ;
    } else if (str == "rabitq") {
```

[↑ Back to docs](index_hnsw_impl_cpp_docs.md)

### `License`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](index_hnsw_impl_cpp_docs.md)

### `Licensed`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](index_hnsw_impl_cpp_docs.md)

### `LogicalType`

```
    switch (data_type_ptr->type()) {
        case LogicalType::kEmbedding:
        case LogicalType::kMultiVector: {
```

[↑ Back to docs](index_hnsw_impl_cpp_docs.md)

### `language`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](index_hnsw_impl_cpp_docs.md)

### `law`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](index_hnsw_impl_cpp_docs.md)

### `licenses`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](index_hnsw_impl_cpp_docs.md)

### `limitations`

```
// See the License for the specific language governing permissions and
// limitations under the License.

```

[↑ Back to docs](index_hnsw_impl_cpp_docs.md)

### `logical_type`

```
import internal_types;
import logical_type;
import statement_common;
```

[↑ Back to docs](index_hnsw_impl_cpp_docs.md)

### `ls_k`

```
LSGConfig LSGConfig::FromString(const std::string &str) {
    // example: "sample_raito=0.01,ls_k=10,alpha=1.0"
    LSGConfig lsg_config;
```

[↑ Back to docs](index_hnsw_impl_cpp_docs.md)

### `ls_k_`

```
        } else if (key == "ls_k") {
            lsg_config.ls_k_ = std::stoi(std::string(value));
        } else if (key == "alpha") {
```

[↑ Back to docs](index_hnsw_impl_cpp_docs.md)

### `lsg`

```
import :index_base;
import :hnsw_lsg_builder;

```

[↑ Back to docs](index_hnsw_impl_cpp_docs.md)

### `lsg_config`

```
    // example: "sample_raito=0.01,ls_k=10,alpha=1.0"
    LSGConfig lsg_config;
    std::string_view sv(str);
```

[↑ Back to docs](index_hnsw_impl_cpp_docs.md)

### `lsg_config_`

```
    size += sizeof(bool);
    if (lsg_config_) {
        size += lsg_config_->GetSizeInBytes();
```

[↑ Back to docs](index_hnsw_impl_cpp_docs.md)

### `lvq`

```
        return HnswEncodeType::kPlain;
    } else if (str == "lvq") {
        return HnswEncodeType::kLVQ;
```

[↑ Back to docs](index_hnsw_impl_cpp_docs.md)


## M

### `Make`

```

std::shared_ptr<IndexBase> IndexHnsw::Make(std::shared_ptr<std::string> index_name,
                                           std::shared_ptr<std::s...
```

[↑ Back to docs](index_hnsw_impl_cpp_docs.md)

### `Metric`

```
    size_t block_size = HNSW_BLOCK_SIZE;
    MetricType metric_type = MetricType::kInvalid;
    HnswEncodeType encode_type = HnswEncodeType::kPlain;
```

[↑ Back to docs](index_hnsw_impl_cpp_docs.md)

### `MetricType`

```
    size_t block_size = HNSW_BLOCK_SIZE;
    MetricType metric_type = MetricType::kInvalid;
    HnswEncodeType encode_type = HnswEncodeType::kPlain;
```

[↑ Back to docs](index_hnsw_impl_cpp_docs.md)

### `MetricTypeToString`

```
    std::stringstream ss;
    ss << IndexBase::ToString() << ", " << MetricTypeToString(metric_type_) << HnswBuildTypeToString(build_type_) << ", " <<...
```

[↑ Back to docs](index_hnsw_impl_cpp_docs.md)

### `make_shared`

```

    return std::make_shared<IndexHnsw>(index_name,
                                       index_comment,
```

[↑ Back to docs](index_hnsw_impl_cpp_docs.md)

### `may`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](index_hnsw_impl_cpp_docs.md)

### `metric`

```
    size_t block_size = HNSW_BLOCK_SIZE;
    MetricType metric_type = MetricType::kInvalid;
    HnswEncodeType encode_type = HnswEncodeType::kPlain;
```

[↑ Back to docs](index_hnsw_impl_cpp_docs.md)

### `metric_type`

```
    size_t block_size = HNSW_BLOCK_SIZE;
    MetricType metric_type = MetricType::kInvalid;
    HnswEncodeType encode_type = HnswEncodeType::kPlain;
```

[↑ Back to docs](index_hnsw_impl_cpp_docs.md)

### `metric_type_`

```
    }
    return metric_type_ == other.metric_type_ && encode_type_ == other.encode_type_ && build_type_ == other.build_type_ && M_ == other.M_ &&
   ...
```

[↑ Back to docs](index_hnsw_impl_cpp_docs.md)

### `module`

```

module infinity_core:index_hnsw.impl;

```

[↑ Back to docs](index_hnsw_impl_cpp_docs.md)

### `move`

```
    }
    str.remove_prefix(str.find_first_not_of(' '));
    str.remove_suffix(str.size() - str.find_last_not_of(' ') - 1);
```

[↑ Back to docs](index_hnsw_impl_cpp_docs.md)


## N

### `namespace`

```

namespace infinity {

```

[↑ Back to docs](index_hnsw_impl_cpp_docs.md)

### `nlohmann`

```

nlohmann::json IndexHnsw::Serialize() const {
    nlohmann::json res = IndexBase::Serialize();
```

[↑ Back to docs](index_hnsw_impl_cpp_docs.md)

### `not`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](index_hnsw_impl_cpp_docs.md)

### `now`

```
            if (encode_type == HnswEncodeType::kLVQ || encode_type == HnswEncodeType::kRabitq) {
                // TODO: now only support float?
    ...
```

[↑ Back to docs](index_hnsw_impl_cpp_docs.md)

### `npos`

```
        auto r = sv.find(',');
        if (r == std::string_view::npos) {
            r = sv.size();
```

[↑ Back to docs](index_hnsw_impl_cpp_docs.md)

### `nullopt`

```
    HnswBuildType build_type = HnswBuildType::kPlain;
    std::optional<LSGConfig> lsg_config = std::nullopt;
    for (const auto *param : index_param...
```

[↑ Back to docs](index_hnsw_impl_cpp_docs.md)


## O

### `obtain`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](index_hnsw_impl_cpp_docs.md)

### `only`

```
            if (encode_type == HnswEncodeType::kLVQ || encode_type == HnswEncodeType::kRabitq) {
                // TODO: now only support float?
    ...
```

[↑ Back to docs](index_hnsw_impl_cpp_docs.md)

### `operator`

```

bool IndexHnsw::operator==(const IndexHnsw &other) const {
    if (this->index_type_ != other.index_type_ || this->file_name_ != other.file_name_ || ...
```

[↑ Back to docs](index_hnsw_impl_cpp_docs.md)

### `optional`

```
    HnswBuildType build_type = HnswBuildType::kPlain;
    std::optional<LSGConfig> lsg_config = std::nullopt;
    for (const auto *param : index_param...
```

[↑ Back to docs](index_hnsw_impl_cpp_docs.md)

### `org`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](index_hnsw_impl_cpp_docs.md)

### `other`

```

bool IndexHnsw::operator==(const IndexHnsw &other) const {
    if (this->index_type_ != other.index_type_ || this->file_name_ != other.file_name_ || ...
```

[↑ Back to docs](index_hnsw_impl_cpp_docs.md)


## P

### `param`

```
                                           std::vector<std::string> column_names,
                                           const std::vector<InitPar...
```

[↑ Back to docs](index_hnsw_impl_cpp_docs.md)

### `param_name_`

```
    for (const auto *param : index_param_list) {
        if (param->param_name_ == "m") {
            M = std::stoi(param->param_value_);
```

[↑ Back to docs](index_hnsw_impl_cpp_docs.md)

### `param_value_`

```
        if (param->param_name_ == "m") {
            M = std::stoi(param->param_value_);
        } else if (param->param_name_ == "ef_construction") {
```

[↑ Back to docs](index_hnsw_impl_cpp_docs.md)

### `permissions`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](index_hnsw_impl_cpp_docs.md)

### `plain`

```
HnswEncodeType StringToHnswEncodeType(const std::string &str) {
    if (str == "plain") {
        return HnswEncodeType::kPlain;
```

[↑ Back to docs](index_hnsw_impl_cpp_docs.md)

### `pos`

```
        auto r = sv.find(',');
        if (r == std::string_view::npos) {
            r = sv.size();
```

[↑ Back to docs](index_hnsw_impl_cpp_docs.md)

### `ptr`

```

void LSGConfig::WriteAdv(char *&ptr) const {
    WriteBufAdv<float>(ptr, sample_ratio_);
```

[↑ Back to docs](index_hnsw_impl_cpp_docs.md)


## R

### `ReadAdv`

```

LSGConfig LSGConfig::ReadAdv(const char *&ptr) {
    LSGConfig lsg_config;
```

[↑ Back to docs](index_hnsw_impl_cpp_docs.md)

### `ReadBufAdv`

```
    LSGConfig lsg_config;
    lsg_config.sample_ratio_ = ReadBufAdv<float>(ptr);
    lsg_config.ls_k_ = ReadBufAdv<size_t>(ptr);
```

[↑ Back to docs](index_hnsw_impl_cpp_docs.md)

### `RecoverableError`

```
            Status status = Status::InvalidIndexParam(std::string(kv));
            RecoverableError(status);
        }
```

[↑ Back to docs](index_hnsw_impl_cpp_docs.md)

### `rabitq`

```
        return HnswEncodeType::kLVQ;
    } else if (str == "rabitq") {
        return HnswEncodeType::kRabitq;
```

[↑ Back to docs](index_hnsw_impl_cpp_docs.md)

### `remove_prefix`

```
    }
    str.remove_prefix(str.find_first_not_of(' '));
    str.remove_suffix(str.size() - str.find_last_not_of(' ') - 1);
```

[↑ Back to docs](index_hnsw_impl_cpp_docs.md)

### `remove_suffix`

```
    str.remove_prefix(str.find_first_not_of(' '));
    str.remove_suffix(str.size() - str.find_last_not_of(' ') - 1);
}
```

[↑ Back to docs](index_hnsw_impl_cpp_docs.md)

### `required`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](index_hnsw_impl_cpp_docs.md)

### `res`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](index_hnsw_impl_cpp_docs.md)

### `reserved`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](index_hnsw_impl_cpp_docs.md)

### `return`

```
    if (str == "plain") {
        return HnswEncodeType::kPlain;
    } else if (str == "lvq") {
```

[↑ Back to docs](index_hnsw_impl_cpp_docs.md)

### `rights`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](index_hnsw_impl_cpp_docs.md)


## S

### `See`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](index_hnsw_impl_cpp_docs.md)

### `Serialize`

```

nlohmann::json IndexHnsw::Serialize() const {
    nlohmann::json res = IndexBase::Serialize();
```

[↑ Back to docs](index_hnsw_impl_cpp_docs.md)

### `Status`

```
        if (pos == std::string_view::npos) {
            Status status = Status::InvalidIndexParam(std::string(kv));
            RecoverableError(stat...
```

[↑ Back to docs](index_hnsw_impl_cpp_docs.md)

### `StringToHnswBuildType`

```

HnswBuildType StringToHnswBuildType(const std::string &str) {
    if (str == "plain") {
```

[↑ Back to docs](index_hnsw_impl_cpp_docs.md)

### `StringToHnswEncodeType`

```

HnswEncodeType StringToHnswEncodeType(const std::string &str) {
    if (str == "plain") {
```

[↑ Back to docs](index_hnsw_impl_cpp_docs.md)

### `StringToMetricType`

```
        } else if (param->param_name_ == "metric") {
            metric_type = StringToMetricType(param->param_value_);
        } else if (param->para...
```

[↑ Back to docs](index_hnsw_impl_cpp_docs.md)

### `sample_raito`

```
LSGConfig LSGConfig::FromString(const std::string &str) {
    // example: "sample_raito=0.01,ls_k=10,alpha=1.0"
    LSGConfig lsg_config;
```

[↑ Back to docs](index_hnsw_impl_cpp_docs.md)

### `sample_ratio_`

```
        if (key == "sample_raito") {
            lsg_config.sample_ratio_ = std::stof(std::string(value));
        } else if (key == "ls_k") {
```

[↑ Back to docs](index_hnsw_impl_cpp_docs.md)

### `serialize`

```
import statement_common;
import serialize;

```

[↑ Back to docs](index_hnsw_impl_cpp_docs.md)

### `shared_ptr`

```

std::shared_ptr<IndexBase> IndexHnsw::Make(std::shared_ptr<std::string> index_name,
                                           std::shared_ptr<std::s...
```

[↑ Back to docs](index_hnsw_impl_cpp_docs.md)

### `size`

```
    str.remove_prefix(str.find_first_not_of(' '));
    str.remove_suffix(str.size() - str.find_last_not_of(' ') - 1);
}
```

[↑ Back to docs](index_hnsw_impl_cpp_docs.md)

### `size_t`

```

size_t LSGConfig::GetSizeInBytes() const {
    size_t size = 0;
```

[↑ Back to docs](index_hnsw_impl_cpp_docs.md)

### `sizeof`

```
    size_t size = 0;
    size += sizeof(sample_ratio_);
    size += sizeof(ls_k_);
```

[↑ Back to docs](index_hnsw_impl_cpp_docs.md)

### `software`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](index_hnsw_impl_cpp_docs.md)

### `specific`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](index_hnsw_impl_cpp_docs.md)

### `statement_common`

```
import logical_type;
import statement_common;
import serialize;
```

[↑ Back to docs](index_hnsw_impl_cpp_docs.md)

### `status`

```
import :index_hnsw;
import :status;
import :index_base;
```

[↑ Back to docs](index_hnsw_impl_cpp_docs.md)

### `std`

```

import std;
import third_party;
```

[↑ Back to docs](index_hnsw_impl_cpp_docs.md)

### `stof`

```
        if (key == "sample_raito") {
            lsg_config.sample_ratio_ = std::stof(std::string(value));
        } else if (key == "ls_k") {
```

[↑ Back to docs](index_hnsw_impl_cpp_docs.md)

### `stoi`

```
        } else if (key == "ls_k") {
            lsg_config.ls_k_ = std::stoi(std::string(value));
        } else if (key == "alpha") {
```

[↑ Back to docs](index_hnsw_impl_cpp_docs.md)

### `str`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](index_hnsw_impl_cpp_docs.md)

### `string`

```

HnswEncodeType StringToHnswEncodeType(const std::string &str) {
    if (str == "plain") {
```

[↑ Back to docs](index_hnsw_impl_cpp_docs.md)

### `string_view`

```

void TrimSpace(std::string_view &str) {
    if (str.empty()) {
```

[↑ Back to docs](index_hnsw_impl_cpp_docs.md)

### `stringstream`

```
std::string LSGConfig::ToString() const {
    std::stringstream ss;
    ss << "sample_raito = " << sample_ratio_ << ", ls_k = " << ls_k_ << ", alpha =...
```

[↑ Back to docs](index_hnsw_impl_cpp_docs.md)

### `substr`

```
        }
        auto kv = sv.substr(0, r);
        if (!end) {
```

[↑ Back to docs](index_hnsw_impl_cpp_docs.md)

### `support`

```
            if (encode_type == HnswEncodeType::kLVQ || encode_type == HnswEncodeType::kRabitq) {
                // TODO: now only support float?
    ...
```

[↑ Back to docs](index_hnsw_impl_cpp_docs.md)

### `supported`

```
        case EmbeddingDataType::kElemUInt8: {
            // supported
            break;
```

[↑ Back to docs](index_hnsw_impl_cpp_docs.md)

### `switch`

```
std::string HnswEncodeTypeToString(HnswEncodeType encode_type) {
    switch (encode_type) {
        case HnswEncodeType::kPlain:
```

[↑ Back to docs](index_hnsw_impl_cpp_docs.md)


## T

### `TODO`

```
            if (encode_type == HnswEncodeType::kLVQ || encode_type == HnswEncodeType::kRabitq) {
                // TODO: now only support float?
    ...
```

[↑ Back to docs](index_hnsw_impl_cpp_docs.md)

### `ToString`

```

std::string HnswEncodeTypeToString(HnswEncodeType encode_type) {
    switch (encode_type) {
```

[↑ Back to docs](index_hnsw_impl_cpp_docs.md)

### `TrimSpace`

```

void TrimSpace(std::string_view &str) {
    if (str.empty()) {
```

[↑ Back to docs](index_hnsw_impl_cpp_docs.md)

### `Type`

```

HnswEncodeType StringToHnswEncodeType(const std::string &str) {
    if (str == "plain") {
```

[↑ Back to docs](index_hnsw_impl_cpp_docs.md)

### `the`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](index_hnsw_impl_cpp_docs.md)

### `third_party`

```
import std;
import third_party;

```

[↑ Back to docs](index_hnsw_impl_cpp_docs.md)

### `this`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](index_hnsw_impl_cpp_docs.md)

### `true`

```
            r = sv.size();
            end = true;
        }
```

[↑ Back to docs](index_hnsw_impl_cpp_docs.md)

### `type`

```

import data_type;
import embedding_info;
```

[↑ Back to docs](index_hnsw_impl_cpp_docs.md)

### `type_info`

```
    }
    const auto embedding_info = dynamic_cast<const EmbeddingInfo *>(data_type_ptr->type_info().get());
    const EmbeddingDataType embedding_dat...
```

[↑ Back to docs](index_hnsw_impl_cpp_docs.md)


## U

### `Unless`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](index_hnsw_impl_cpp_docs.md)

### `uint8`

```
    }
    // TODO: now only support float, int8, uint8?
    switch (embedding_data_type) {
```

[↑ Back to docs](index_hnsw_impl_cpp_docs.md)

### `under`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](index_hnsw_impl_cpp_docs.md)

### `use`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](index_hnsw_impl_cpp_docs.md)


## V

### `ValidateColumnDataType`

```

void IndexHnsw::ValidateColumnDataType(const std::shared_ptr<BaseTableRef> &base_table_ref,
                                       const std::string ...
```

[↑ Back to docs](index_hnsw_impl_cpp_docs.md)

### `Version`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](index_hnsw_impl_cpp_docs.md)

### `value`

```
import :infinity_exception;
import :default_values;
import :index_base;
```

[↑ Back to docs](index_hnsw_impl_cpp_docs.md)

### `vector`

```
                                           const std::string &file_name,
                                           std::vector<std::string> column_na...
```

[↑ Back to docs](index_hnsw_impl_cpp_docs.md)

### `void`

```

void TrimSpace(std::string_view &str) {
    if (str.empty()) {
```

[↑ Back to docs](index_hnsw_impl_cpp_docs.md)


## W

### `WARRANTIES`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](index_hnsw_impl_cpp_docs.md)

### `WITHOUT`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](index_hnsw_impl_cpp_docs.md)

### `WriteAdv`

```

void LSGConfig::WriteAdv(char *&ptr) const {
    WriteBufAdv<float>(ptr, sample_ratio_);
```

[↑ Back to docs](index_hnsw_impl_cpp_docs.md)

### `WriteBufAdv`

```
void LSGConfig::WriteAdv(char *&ptr) const {
    WriteBufAdv<float>(ptr, sample_ratio_);
    WriteBufAdv<size_t>(ptr, ls_k_);
```

[↑ Back to docs](index_hnsw_impl_cpp_docs.md)

### `while`

```
        }
    } while (!end);
    return lsg_config;
```

[↑ Back to docs](index_hnsw_impl_cpp_docs.md)

### `with`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](index_hnsw_impl_cpp_docs.md)

### `writing`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](index_hnsw_impl_cpp_docs.md)

### `www`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](index_hnsw_impl_cpp_docs.md)


## Y

### `You`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](index_hnsw_impl_cpp_docs.md)

### `you`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](index_hnsw_impl_cpp_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
