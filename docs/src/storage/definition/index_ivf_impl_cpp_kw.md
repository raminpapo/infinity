# Keywords Index: index_ivf_impl.cpp

**Source:** `src/storage/definition/index_ivf_impl.cpp`
**Total Keywords:** 309

---


## A

### `ANY`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](index_ivf_impl_cpp_docs.md)

### `All`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](index_ivf_impl_cpp_docs.md)

### `Apache`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](index_ivf_impl_cpp_docs.md)

### `Attempt`

```
                            RecoverableError(Status::InvalidIndexDefinition(
                                std::format("Attempt to use floating poin...
```

[↑ Back to docs](index_ivf_impl_cpp_docs.md)

### `agreed`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](index_ivf_impl_cpp_docs.md)

### `allowed`

```
        case IndexIVFStorageOption::Type::kProductQuantization: {
            // only allowed on float32, float16, bfloat16, float64 embedding
       ...
```

[↑ Back to docs](index_ivf_impl_cpp_docs.md)

### `and`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](index_ivf_impl_cpp_docs.md)

### `apache`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](index_ivf_impl_cpp_docs.md)

### `applicable`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](index_ivf_impl_cpp_docs.md)

### `are`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](index_ivf_impl_cpp_docs.md)

### `auto`

```
    requires(min_v <= max_v)
T GetIntegerFromNodeHandler(const auto &nh) {
    const auto val = DataType::StringToValue<BigIntT>(nh.mapped());
```

[↑ Back to docs](index_ivf_impl_cpp_docs.md)


## B

### `BASIS`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](index_ivf_impl_cpp_docs.md)

### `BaseTableRef`

```

void IndexIVF::ValidateColumnDataType(const std::shared_ptr<BaseTableRef> &base_table_ref, const std::string &column_name) {
    const auto &column_n...
```

[↑ Back to docs](index_ivf_impl_cpp_docs.md)

### `BasicJsonType`

```
// NLOHMANN_DEFINE_TYPE_NON_INTRUSIVE(IndexIVFCentroidOption, centroids_num_ratio_, min_points_per_centroid_, max_points_per_centroid_);
template <typ...
```

[↑ Back to docs](index_ivf_impl_cpp_docs.md)

### `BigIntT`

```
T GetIntegerFromNodeHandler(const auto &nh) {
    const auto val = DataType::StringToValue<BigIntT>(nh.mapped());
    if (val < min_v || val > max_v) ...
```

[↑ Back to docs](index_ivf_impl_cpp_docs.md)

### `BuildIndexIVFStorageOptionStr`

```

std::string BuildIndexIVFStorageOptionStr();

```

[↑ Back to docs](index_ivf_impl_cpp_docs.md)

### `BuildOtherParamsString`

```
    std::stringstream ss;
    ss << IndexBase::ToString() << ", " << BuildOtherParamsString();
    return std::move(ss).str();
```

[↑ Back to docs](index_ivf_impl_cpp_docs.md)

### `base_table_ref`

```

void IndexIVF::ValidateColumnDataType(const std::shared_ptr<BaseTableRef> &base_table_ref, const std::string &column_name) {
    const auto &column_n...
```

[↑ Back to docs](index_ivf_impl_cpp_docs.md)

### `begin`

```
    const auto &column_types_vector = *(base_table_ref->column_types_);
    const auto name_it = std::find(column_names_vector.begin(), column_names_v...
```

[↑ Back to docs](index_ivf_impl_cpp_docs.md)

### `bfloat16`

```
                                    EmbeddingT::EmbeddingDataType2String(storage_option.plain_storage_data_type_)) +
                        " Can onl...
```

[↑ Back to docs](index_ivf_impl_cpp_docs.md)

### `bool`

```

bool IndexIVF::operator==(const IndexIVF &other) const {
    return (*static_cast<const IndexBase *>(this) == static_cast<const IndexBase &>(other)) ...
```

[↑ Back to docs](index_ivf_impl_cpp_docs.md)

### `break`

```
                }
                break;
            }
```

[↑ Back to docs](index_ivf_impl_cpp_docs.md)


## C

### `CONDITIONS`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](index_ivf_impl_cpp_docs.md)

### `Can`

```
                                    EmbeddingT::EmbeddingDataType2String(storage_option.plain_storage_data_type_)) +
                        " Can onl...
```

[↑ Back to docs](index_ivf_impl_cpp_docs.md)

### `CheckIndexIVFCentroidOption`

```

void CheckIndexIVFCentroidOption(const IndexIVFCentroidOption &centroid_option) {
    if (centroid_option.centroids_num_ratio_ < 0.0f) {
```

[↑ Back to docs](index_ivf_impl_cpp_docs.md)

### `CheckIndexIVFStorageOption`

```

void CheckIndexIVFStorageOption(IndexIVFStorageOption &storage_option, const DataType *column_data_type) {
    const auto *embedding_type_info = stat...
```

[↑ Back to docs](index_ivf_impl_cpp_docs.md)

### `ColumnNotExist`

```
    if (name_it == column_names_vector.end()) {
        RecoverableError(Status::ColumnNotExist(column_name));
    }
```

[↑ Back to docs](index_ivf_impl_cpp_docs.md)

### `Copyright`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](index_ivf_impl_cpp_docs.md)

### `can`

```
                    RecoverableError(Status::InvalidIndexDefinition(
                        std::format("scalar_quantization_bits can only be 4 or 8,...
```

[↑ Back to docs](index_ivf_impl_cpp_docs.md)

### `case`

```
        switch (ivf_option.storage_option_.type_) {
            case IndexIVFStorageOption::Type::kPlain: {
                if (const auto nh = params...
```

[↑ Back to docs](index_ivf_impl_cpp_docs.md)

### `centroid_option`

```
        if (const auto nh = params_map.extract("centroids_num_ratio"); nh) {
            ivf_option.centroid_option_.centroids_num_ratio_ = DataType::...
```

[↑ Back to docs](index_ivf_impl_cpp_docs.md)

### `centroid_option_`

```
        if (const auto nh = params_map.extract("centroids_num_ratio"); nh) {
            ivf_option.centroid_option_.centroids_num_ratio_ = DataType::...
```

[↑ Back to docs](index_ivf_impl_cpp_docs.md)

### `centroids_num_ratio`

```
        // IndexIVFCentroidOption
        if (const auto nh = params_map.extract("centroids_num_ratio"); nh) {
            ivf_option.centroid_option_...
```

[↑ Back to docs](index_ivf_impl_cpp_docs.md)

### `centroids_num_ratio_`

```
        if (const auto nh = params_map.extract("centroids_num_ratio"); nh) {
            ivf_option.centroid_option_.centroids_num_ratio_ = DataType::...
```

[↑ Back to docs](index_ivf_impl_cpp_docs.md)

### `char`

```

void IndexIVF::WriteAdv(char *&ptr) const {
    IndexBase::WriteAdv(ptr);
```

[↑ Back to docs](index_ivf_impl_cpp_docs.md)

### `check`

```
        case IndexIVFStorageOption::Type::kPlain: {
            // check plain_storage_data_type_
            switch (storage_option.plain_storage_dat...
```

[↑ Back to docs](index_ivf_impl_cpp_docs.md)

### `choices`

```
                RecoverableError(Status::InvalidIndexDefinition(
                    std::format("Unrecognized storage_type '{}', valid choices: 'plai...
```

[↑ Back to docs](index_ivf_impl_cpp_docs.md)

### `choose`

```
                                    EmbeddingT::EmbeddingDataType2String(storage_option.plain_storage_data_type_)) +
                        " Can onl...
```

[↑ Back to docs](index_ivf_impl_cpp_docs.md)

### `column`

```
                   const std::string &file_name,
                   std::vector<std::string> column_names,
                   const IndexIVFOption &iv...
```

[↑ Back to docs](index_ivf_impl_cpp_docs.md)

### `column_data_type`

```

void CheckIndexIVFStorageOption(IndexIVFStorageOption &storage_option, const DataType *column_data_type) {
    const auto *embedding_type_info = stat...
```

[↑ Back to docs](index_ivf_impl_cpp_docs.md)

### `column_id`

```
    }
    const auto column_id = std::distance(column_names_vector.begin(), name_it);
    if (const auto &data_type = column_types_vector[column_id];
```

[↑ Back to docs](index_ivf_impl_cpp_docs.md)

### `column_name`

```
                   const std::string &file_name,
                   std::vector<std::string> column_names,
                   const IndexIVFOption &iv...
```

[↑ Back to docs](index_ivf_impl_cpp_docs.md)

### `column_names`

```
                   const std::string &file_name,
                   std::vector<std::string> column_names,
                   const IndexIVFOption &iv...
```

[↑ Back to docs](index_ivf_impl_cpp_docs.md)

### `column_names_`

```
void IndexIVF::ValidateColumnDataType(const std::shared_ptr<BaseTableRef> &base_table_ref, const std::string &column_name) {
    const auto &column_na...
```

[↑ Back to docs](index_ivf_impl_cpp_docs.md)

### `column_names_vector`

```
void IndexIVF::ValidateColumnDataType(const std::shared_ptr<BaseTableRef> &base_table_ref, const std::string &column_name) {
    const auto &column_na...
```

[↑ Back to docs](index_ivf_impl_cpp_docs.md)

### `column_types_`

```
    const auto &column_names_vector = *(base_table_ref->column_names_);
    const auto &column_types_vector = *(base_table_ref->column_types_);
    co...
```

[↑ Back to docs](index_ivf_impl_cpp_docs.md)

### `column_types_vector`

```
    const auto &column_names_vector = *(base_table_ref->column_names_);
    const auto &column_types_vector = *(base_table_ref->column_types_);
    co...
```

[↑ Back to docs](index_ivf_impl_cpp_docs.md)

### `compliance`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](index_ivf_impl_cpp_docs.md)

### `const`

```

bool IndexIVF::operator==(const IndexIVF &other) const {
    return (*static_cast<const IndexBase *>(this) == static_cast<const IndexBase &>(other)) ...
```

[↑ Back to docs](index_ivf_impl_cpp_docs.md)

### `copy`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](index_ivf_impl_cpp_docs.md)

### `create`

```
import data_type;
import create_index_info;
import serialize;
```

[↑ Back to docs](index_ivf_impl_cpp_docs.md)

### `create_index_info`

```
import data_type;
import create_index_info;
import serialize;
```

[↑ Back to docs](index_ivf_impl_cpp_docs.md)


## D

### `DataType`

```
T GetIntegerFromNodeHandler(const auto &nh) {
    const auto val = DataType::StringToValue<BigIntT>(nh.mapped());
    if (val < min_v || val > max_v) ...
```

[↑ Back to docs](index_ivf_impl_cpp_docs.md)

### `DeserializeIndexIVFOption`

```

IndexIVFOption IndexIVF::DeserializeIndexIVFOption(std::string_view ivf_option_str) {
    simdjson::padded_string ivf_option_json(ivf_option_str);
```

[↑ Back to docs](index_ivf_impl_cpp_docs.md)

### `Dimension`

```
    const auto embedding_data_type = embedding_type_info->Type();
    const auto embedding_dimension = embedding_type_info->Dimension();
    switch (s...
```

[↑ Back to docs](index_ivf_impl_cpp_docs.md)

### `Duplicate`

```
        if (const auto [_, success] = params_map.emplace(std::move(param_name), param_v); !success) {
            RecoverableError(Status::InvalidInde...
```

[↑ Back to docs](index_ivf_impl_cpp_docs.md)

### `data`

```
import internal_types;
import data_type;
import create_index_info;
```

[↑ Back to docs](index_ivf_impl_cpp_docs.md)

### `data_type`

```
import internal_types;
import data_type;
import create_index_info;
```

[↑ Back to docs](index_ivf_impl_cpp_docs.md)

### `deserialize_tag`

```
template <typename simdjson_value>
auto tag_invoke(simdjson::deserialize_tag, simdjson_value &val, IndexIVFCentroidOption &ivf_centroid_option) {
    ...
```

[↑ Back to docs](index_ivf_impl_cpp_docs.md)

### `detail`

```
// NLOHMANN_DEFINE_TYPE_NON_INTRUSIVE(IndexIVFCentroidOption, centroids_num_ratio_, min_points_per_centroid_, max_points_per_centroid_);
template <typ...
```

[↑ Back to docs](index_ivf_impl_cpp_docs.md)

### `distance`

```
    }
    const auto column_id = std::distance(column_names_vector.begin(), name_it);
    if (const auto &data_type = column_types_vector[column_id];
```

[↑ Back to docs](index_ivf_impl_cpp_docs.md)

### `distributed`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](index_ivf_impl_cpp_docs.md)

### `divisor`

```
                    RecoverableError(Status::InvalidIndexDefinition(
                        std::format("product_quantization_subspace_num ({}) is no...
```

[↑ Back to docs](index_ivf_impl_cpp_docs.md)

### `doc`

```
    simdjson::parser parser;
    simdjson::document doc = parser.iterate(ivf_option_json);
    return doc.get<IndexIVFOption>();
```

[↑ Back to docs](index_ivf_impl_cpp_docs.md)

### `document`

```
    simdjson::parser parser;
    simdjson::document doc = parser.iterate(ivf_option_json);
    return doc.get<IndexIVFOption>();
```

[↑ Back to docs](index_ivf_impl_cpp_docs.md)


## E

### `Embedding`

```
                    ToUpper(nh.mapped());
                    ivf_option.storage_option_.plain_storage_data_type_ = EmbeddingT::String2EmbeddingDataTy...
```

[↑ Back to docs](index_ivf_impl_cpp_docs.md)

### `EmbeddingDataType`

```
                    ToUpper(nh.mapped());
                    ivf_option.storage_option_.plain_storage_data_type_ = EmbeddingT::String2EmbeddingDataTy...
```

[↑ Back to docs](index_ivf_impl_cpp_docs.md)

### `EmbeddingDataType2String`

```
                            Status::InvalidIndexDefinition(std::format("Invalid plain storage type: {} on Embedding column: {}",
                     ...
```

[↑ Back to docs](index_ivf_impl_cpp_docs.md)

### `EmbeddingInfo`

```
void CheckIndexIVFStorageOption(IndexIVFStorageOption &storage_option, const DataType *column_data_type) {
    const auto *embedding_type_info = stati...
```

[↑ Back to docs](index_ivf_impl_cpp_docs.md)

### `EmbeddingT`

```
                    ToUpper(nh.mapped());
                    ivf_option.storage_option_.plain_storage_data_type_ = EmbeddingT::String2EmbeddingDataTy...
```

[↑ Back to docs](index_ivf_impl_cpp_docs.md)

### `either`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](index_ivf_impl_cpp_docs.md)

### `else`

```
                ivf_option.storage_option_.type_ = IndexIVFStorageOption::Type::kPlain;
            } else if (nh.mapped() == "scalar_quantization") {...
```

[↑ Back to docs](index_ivf_impl_cpp_docs.md)

### `embedding`

```

import embedding_info;
import internal_types;
```

[↑ Back to docs](index_ivf_impl_cpp_docs.md)

### `embedding_data_type`

```
    const auto *embedding_type_info = static_cast<const EmbeddingInfo *>(column_data_type->type_info().get());
    const auto embedding_data_type = em...
```

[↑ Back to docs](index_ivf_impl_cpp_docs.md)

### `embedding_dimension`

```
    const auto embedding_data_type = embedding_type_info->Type();
    const auto embedding_dimension = embedding_type_info->Dimension();
    switch (s...
```

[↑ Back to docs](index_ivf_impl_cpp_docs.md)

### `embedding_info`

```

import embedding_info;
import internal_types;
```

[↑ Back to docs](index_ivf_impl_cpp_docs.md)

### `embedding_type_info`

```
void CheckIndexIVFStorageOption(IndexIVFStorageOption &storage_option, const DataType *column_data_type) {
    const auto *embedding_type_info = stati...
```

[↑ Back to docs](index_ivf_impl_cpp_docs.md)

### `emplace`

```
        ToLower(param_name);
        if (const auto [_, success] = params_map.emplace(std::move(param_name), param_v); !success) {
            Recover...
```

[↑ Back to docs](index_ivf_impl_cpp_docs.md)

### `empty`

```
    }
    if (!params_map.empty()) {
        std::ostringstream oss;
```

[↑ Back to docs](index_ivf_impl_cpp_docs.md)

### `enable_if_t`

```
// NLOHMANN_DEFINE_TYPE_NON_INTRUSIVE(IndexIVFCentroidOption, centroids_num_ratio_, min_points_per_centroid_, max_points_per_centroid_);
template <typ...
```

[↑ Back to docs](index_ivf_impl_cpp_docs.md)

### `end`

```
    const auto &column_types_vector = *(base_table_ref->column_types_);
    const auto name_it = std::find(column_names_vector.begin(), column_names_v...
```

[↑ Back to docs](index_ivf_impl_cpp_docs.md)

### `except`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](index_ivf_impl_cpp_docs.md)

### `express`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](index_ivf_impl_cpp_docs.md)

### `extract`

```
auto GetMandatoryParamNodeHandler(std::map<std::string, std::string> &params_map, std::string_view param_name) {
    auto nh = params_map.extract(std:...
```

[↑ Back to docs](index_ivf_impl_cpp_docs.md)


## F

### `FloatT`

```
        if (const auto nh = params_map.extract("centroids_num_ratio"); nh) {
            ivf_option.centroid_option_.centroids_num_ratio_ = DataType::...
```

[↑ Back to docs](index_ivf_impl_cpp_docs.md)

### `Following`

```
        std::ostringstream oss;
        oss << "Following parameters are left unused:";
        for (const auto &[k, v] : params_map) {
```

[↑ Back to docs](index_ivf_impl_cpp_docs.md)

### `f32`

```
                case EmbeddingDataType::kElemInvalid: {
                    // i8 -> i8, u8 -> u8, floating -> f32
                    switch (embeddi...
```

[↑ Back to docs](index_ivf_impl_cpp_docs.md)

### `file`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](index_ivf_impl_cpp_docs.md)

### `file_name`

```
                   std::shared_ptr<std::string> index_comment,
                   const std::string &file_name,
                   std::vector<std::st...
```

[↑ Back to docs](index_ivf_impl_cpp_docs.md)

### `find`

```
    const auto &column_types_vector = *(base_table_ref->column_types_);
    const auto name_it = std::find(column_names_vector.begin(), column_names_v...
```

[↑ Back to docs](index_ivf_impl_cpp_docs.md)

### `float`

```
                            RecoverableError(Status::InvalidIndexDefinition(
                                std::format("Attempt to use floating poin...
```

[↑ Back to docs](index_ivf_impl_cpp_docs.md)

### `float16`

```
                                    EmbeddingT::EmbeddingDataType2String(storage_option.plain_storage_data_type_)) +
                        " Can onl...
```

[↑ Back to docs](index_ivf_impl_cpp_docs.md)

### `float32`

```
        case IndexIVFStorageOption::Type::kProductQuantization: {
            // only allowed on float32, float16, bfloat16, float64 embedding
       ...
```

[↑ Back to docs](index_ivf_impl_cpp_docs.md)

### `float64`

```
        case IndexIVFStorageOption::Type::kProductQuantization: {
            // only allowed on float32, float16, bfloat16, float64 embedding
       ...
```

[↑ Back to docs](index_ivf_impl_cpp_docs.md)

### `floating`

```
                            RecoverableError(Status::InvalidIndexDefinition(
                                std::format("Attempt to use floating poin...
```

[↑ Back to docs](index_ivf_impl_cpp_docs.md)

### `for`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](index_ivf_impl_cpp_docs.md)

### `format`

```
    if (val < min_v || val > max_v) {
        RecoverableError(Status::InvalidIndexDefinition(std::format("'{}' parameter value '{}' is out of range."...
```

[↑ Back to docs](index_ivf_impl_cpp_docs.md)

### `from_json`

```
template <typename BasicJsonType, nlohmann::detail::enable_if_t<nlohmann::detail::is_basic_json<BasicJsonType>::value, int> = 0>
void from_json(const ...
```

[↑ Back to docs](index_ivf_impl_cpp_docs.md)


## G

### `GetIntegerFromNodeHandler`

```
    requires(min_v <= max_v)
T GetIntegerFromNodeHandler(const auto &nh) {
    const auto val = DataType::StringToValue<BigIntT>(nh.mapped());
```

[↑ Back to docs](index_ivf_impl_cpp_docs.md)

### `GetMandatoryParamNodeHandler`

```

auto GetMandatoryParamNodeHandler(std::map<std::string, std::string> &params_map, std::string_view param_name) {
    auto nh = params_map.extract(std...
```

[↑ Back to docs](index_ivf_impl_cpp_docs.md)

### `GetSizeInBytes`

```

i32 IndexIVF::GetSizeInBytes() const {
    size_t size = IndexBase::GetSizeInBytes();
```

[↑ Back to docs](index_ivf_impl_cpp_docs.md)

### `get`

```
void CheckIndexIVFStorageOption(IndexIVFStorageOption &storage_option, const DataType *column_data_type) {
    const auto *embedding_type_info = stati...
```

[↑ Back to docs](index_ivf_impl_cpp_docs.md)

### `get_object`

```
auto tag_invoke(simdjson::deserialize_tag, simdjson_value &val, IndexIVFCentroidOption &ivf_centroid_option) {
    simdjson::object obj = val.get_obje...
```

[↑ Back to docs](index_ivf_impl_cpp_docs.md)

### `get_to`

```
void from_json(const BasicJsonType &nlohmann_json_j, IndexIVFCentroidOption &nlohmann_json_t) {
    nlohmann_json_j.at("centroids_num_ratio_").get_to(...
```

[↑ Back to docs](index_ivf_impl_cpp_docs.md)

### `governing`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](index_ivf_impl_cpp_docs.md)

### `greater`

```
    if (centroid_option.min_points_per_centroid_ > centroid_option.max_points_per_centroid_) {
        RecoverableError(Status::InvalidIndexDefinition...
```

[↑ Back to docs](index_ivf_impl_cpp_docs.md)


## H

### `https`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](index_ivf_impl_cpp_docs.md)


## I

### `IVF`

```

bool IndexIVF::operator==(const IndexIVF &other) const {
    return (*static_cast<const IndexBase *>(this) == static_cast<const IndexBase &>(other)) ...
```

[↑ Back to docs](index_ivf_impl_cpp_docs.md)

### `Inc`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](index_ivf_impl_cpp_docs.md)

### `IndexBase`

```
bool IndexIVF::operator==(const IndexIVF &other) const {
    return (*static_cast<const IndexBase *>(this) == static_cast<const IndexBase &>(other)) &...
```

[↑ Back to docs](index_ivf_impl_cpp_docs.md)

### `IndexIVF`

```

bool IndexIVF::operator==(const IndexIVF &other) const {
    return (*static_cast<const IndexBase *>(this) == static_cast<const IndexBase &>(other)) ...
```

[↑ Back to docs](index_ivf_impl_cpp_docs.md)

### `IndexIVFCentroidOption`

```
    {
        // IndexIVFCentroidOption
        if (const auto nh = params_map.extract("centroids_num_ratio"); nh) {
```

[↑ Back to docs](index_ivf_impl_cpp_docs.md)

### `IndexIVFOption`

```
                   std::vector<std::string> column_names,
                   const IndexIVFOption &ivf_option)
    : IndexBase(IndexType::kIVF, std::m...
```

[↑ Back to docs](index_ivf_impl_cpp_docs.md)

### `IndexIVFStorageOption`

```
    {
        // IndexIVFStorageOption
        if (const auto nh = params_map.extract("storage_type"); nh) {
```

[↑ Back to docs](index_ivf_impl_cpp_docs.md)

### `IndexType`

```
                   const IndexIVFOption &ivf_option)
    : IndexBase(IndexType::kIVF, std::move(index_name), index_comment, file_name, std::move(colum...
```

[↑ Back to docs](index_ivf_impl_cpp_docs.md)

### `InfiniFlow`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](index_ivf_impl_cpp_docs.md)

### `InitParameter`

```
                                         std::vector<std::string> column_names,
                                         const std::vector<InitParamet...
```

[↑ Back to docs](index_ivf_impl_cpp_docs.md)

### `Invalid`

```
    if (val < min_v || val > max_v) {
        RecoverableError(Status::InvalidIndexDefinition(std::format("'{}' parameter value '{}' is out of range."...
```

[↑ Back to docs](index_ivf_impl_cpp_docs.md)

### `InvalidIndexDefinition`

```
    if (val < min_v || val > max_v) {
        RecoverableError(Status::InvalidIndexDefinition(std::format("'{}' parameter value '{}' is out of range."...
```

[↑ Back to docs](index_ivf_impl_cpp_docs.md)

### `i32`

```

i32 IndexIVF::GetSizeInBytes() const {
    size_t size = IndexBase::GetSizeInBytes();
```

[↑ Back to docs](index_ivf_impl_cpp_docs.md)

### `impl`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](index_ivf_impl_cpp_docs.md)

### `implied`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](index_ivf_impl_cpp_docs.md)

### `import`

```

import :index_ivf;
import :infinity_exception;
```

[↑ Back to docs](index_ivf_impl_cpp_docs.md)

### `index`

```

module infinity_core:index_ivf.impl;

```

[↑ Back to docs](index_ivf_impl_cpp_docs.md)

### `index_base`

```
import :infinity_exception;
import :index_base;
import :status;
```

[↑ Back to docs](index_ivf_impl_cpp_docs.md)

### `index_comment`

```
IndexIVF::IndexIVF(std::shared_ptr<std::string> index_name,
                   std::shared_ptr<std::string> index_comment,
                   const st...
```

[↑ Back to docs](index_ivf_impl_cpp_docs.md)

### `index_ivf`

```

module infinity_core:index_ivf.impl;

```

[↑ Back to docs](index_ivf_impl_cpp_docs.md)

### `index_name`

```

IndexIVF::IndexIVF(std::shared_ptr<std::string> index_name,
                   std::shared_ptr<std::string> index_comment,
```

[↑ Back to docs](index_ivf_impl_cpp_docs.md)

### `index_param_list`

```
                                         std::vector<std::string> column_names,
                                         const std::vector<InitParamet...
```

[↑ Back to docs](index_ivf_impl_cpp_docs.md)

### `infinity`

```

module infinity_core:index_ivf.impl;

```

[↑ Back to docs](index_ivf_impl_cpp_docs.md)

### `infinity_core`

```

module infinity_core:index_ivf.impl;

```

[↑ Back to docs](index_ivf_impl_cpp_docs.md)

### `infinity_exception`

```
import :index_ivf;
import :infinity_exception;
import :index_base;
```

[↑ Back to docs](index_ivf_impl_cpp_docs.md)

### `int`

```
import embedding_info;
import internal_types;
import data_type;
```

[↑ Back to docs](index_ivf_impl_cpp_docs.md)

### `int8`

```
                                    EmbeddingT::EmbeddingDataType2String(storage_option.plain_storage_data_type_)) +
                        " Can onl...
```

[↑ Back to docs](index_ivf_impl_cpp_docs.md)

### `int8_t`

```
    ivf_storage_option.type_ = (IndexIVFStorageOption::Type)(i8)obj["type_"].get<i8>();
    ivf_storage_option.plain_storage_data_type_ = (EmbeddingDa...
```

[↑ Back to docs](index_ivf_impl_cpp_docs.md)

### `integral`

```

template <std::integral T, T min_v = std::numeric_limits<T>::min(), T max_v = std::numeric_limits<T>::max()>
    requires(min_v <= max_v)
```

[↑ Back to docs](index_ivf_impl_cpp_docs.md)

### `internal_types`

```
import embedding_info;
import internal_types;
import data_type;
```

[↑ Back to docs](index_ivf_impl_cpp_docs.md)

### `is_basic_json`

```
// NLOHMANN_DEFINE_TYPE_NON_INTRUSIVE(IndexIVFCentroidOption, centroids_num_ratio_, min_points_per_centroid_, max_points_per_centroid_);
template <typ...
```

[↑ Back to docs](index_ivf_impl_cpp_docs.md)

### `iterate`

```
    simdjson::parser parser;
    simdjson::document doc = parser.iterate(ivf_option_json);
    return doc.get<IndexIVFOption>();
```

[↑ Back to docs](index_ivf_impl_cpp_docs.md)

### `ivf_centroid_option`

```
template <typename simdjson_value>
auto tag_invoke(simdjson::deserialize_tag, simdjson_value &val, IndexIVFCentroidOption &ivf_centroid_option) {
    ...
```

[↑ Back to docs](index_ivf_impl_cpp_docs.md)

### `ivf_option`

```
bool IndexIVF::operator==(const IndexIVF &other) const {
    return (*static_cast<const IndexBase *>(this) == static_cast<const IndexBase &>(other)) &...
```

[↑ Back to docs](index_ivf_impl_cpp_docs.md)

### `ivf_option_`

```
bool IndexIVF::operator==(const IndexIVF &other) const {
    return (*static_cast<const IndexBase *>(this) == static_cast<const IndexBase &>(other)) &...
```

[↑ Back to docs](index_ivf_impl_cpp_docs.md)

### `ivf_option_json`

```
IndexIVFOption IndexIVF::DeserializeIndexIVFOption(std::string_view ivf_option_str) {
    simdjson::padded_string ivf_option_json(ivf_option_str);
   ...
```

[↑ Back to docs](index_ivf_impl_cpp_docs.md)

### `ivf_option_str`

```

IndexIVFOption IndexIVF::DeserializeIndexIVFOption(std::string_view ivf_option_str) {
    simdjson::padded_string ivf_option_json(ivf_option_str);
```

[↑ Back to docs](index_ivf_impl_cpp_docs.md)

### `ivf_storage_option`

```
template <typename simdjson_value>
auto tag_invoke(simdjson::deserialize_tag, simdjson_value &val, IndexIVFStorageOption &ivf_storage_option) {
    si...
```

[↑ Back to docs](index_ivf_impl_cpp_docs.md)


## J

### `json`

```
// NLOHMANN_DEFINE_TYPE_NON_INTRUSIVE(IndexIVFCentroidOption, centroids_num_ratio_, min_points_per_centroid_, max_points_per_centroid_);
template <typ...
```

[↑ Back to docs](index_ivf_impl_cpp_docs.md)


## K

### `KIND`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](index_ivf_impl_cpp_docs.md)

### `key`

```
    if (val < min_v || val > max_v) {
        RecoverableError(Status::InvalidIndexDefinition(std::format("'{}' parameter value '{}' is out of range."...
```

[↑ Back to docs](index_ivf_impl_cpp_docs.md)


## L

### `LICENSE`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](index_ivf_impl_cpp_docs.md)

### `License`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](index_ivf_impl_cpp_docs.md)

### `Licensed`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](index_ivf_impl_cpp_docs.md)

### `LogicalType`

```
    if (const auto &data_type = column_types_vector[column_id];
        data_type->type() != LogicalType::kEmbedding && data_type->type() != LogicalTy...
```

[↑ Back to docs](index_ivf_impl_cpp_docs.md)

### `language`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](index_ivf_impl_cpp_docs.md)

### `law`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](index_ivf_impl_cpp_docs.md)

### `left`

```
        std::ostringstream oss;
        oss << "Following parameters are left unused:";
        for (const auto &[k, v] : params_map) {
```

[↑ Back to docs](index_ivf_impl_cpp_docs.md)

### `licenses`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](index_ivf_impl_cpp_docs.md)

### `limitations`

```
// See the License for the specific language governing permissions and
// limitations under the License.

```

[↑ Back to docs](index_ivf_impl_cpp_docs.md)

### `logical_type`

```
import serialize;
import logical_type;
import statement_common;
```

[↑ Back to docs](index_ivf_impl_cpp_docs.md)


## M

### `Make`

```

std::shared_ptr<IndexIVF> IndexIVF::Make(std::shared_ptr<std::string> index_name,
                                         std::shared_ptr<std::strin...
```

[↑ Back to docs](index_ivf_impl_cpp_docs.md)

### `MetricType`

```
        ToLower(nh.mapped());
        ivf_option.metric_ = StringToMetricType(nh.mapped());
    }
```

[↑ Back to docs](index_ivf_impl_cpp_docs.md)

### `MetricTypeToString`

```
    return std::format("metric: {}, {}, {}",
                       MetricTypeToString(ivf_option_.metric_),
                       ivf_option_.centro...
```

[↑ Back to docs](index_ivf_impl_cpp_docs.md)

### `Missing`

```
    if (!nh) {
        RecoverableError(Status::InvalidIndexDefinition(std::format("Missing parameter '{}'.", param_name)));
    }
```

[↑ Back to docs](index_ivf_impl_cpp_docs.md)

### `make_shared`

```
    }
    return std::make_shared<IndexIVF>(std::move(index_name), index_comment, file_name, std::move(column_names), ivf_option);
}
```

[↑ Back to docs](index_ivf_impl_cpp_docs.md)

### `map`

```
T GetIntegerFromNodeHandler(const auto &nh) {
    const auto val = DataType::StringToValue<BigIntT>(nh.mapped());
    if (val < min_v || val > max_v) ...
```

[↑ Back to docs](index_ivf_impl_cpp_docs.md)

### `mapped`

```
T GetIntegerFromNodeHandler(const auto &nh) {
    const auto val = DataType::StringToValue<BigIntT>(nh.mapped());
    if (val < min_v || val > max_v) ...
```

[↑ Back to docs](index_ivf_impl_cpp_docs.md)

### `max`

```

template <std::integral T, T min_v = std::numeric_limits<T>::min(), T max_v = std::numeric_limits<T>::max()>
    requires(min_v <= max_v)
```

[↑ Back to docs](index_ivf_impl_cpp_docs.md)

### `max_points_per_centroid`

```
        }
        if (const auto nh = params_map.extract("max_points_per_centroid"); nh) {
            ivf_option.centroid_option_.max_points_per_cent...
```

[↑ Back to docs](index_ivf_impl_cpp_docs.md)

### `max_points_per_centroid_`

```
        if (const auto nh = params_map.extract("max_points_per_centroid"); nh) {
            ivf_option.centroid_option_.max_points_per_centroid_ = Ge...
```

[↑ Back to docs](index_ivf_impl_cpp_docs.md)

### `max_v`

```

template <std::integral T, T min_v = std::numeric_limits<T>::min(), T max_v = std::numeric_limits<T>::max()>
    requires(min_v <= max_v)
```

[↑ Back to docs](index_ivf_impl_cpp_docs.md)

### `may`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](index_ivf_impl_cpp_docs.md)

### `metric`

```
    {
        const auto nh = GetMandatoryParamNodeHandler(params_map, "metric");
        ToLower(nh.mapped());
```

[↑ Back to docs](index_ivf_impl_cpp_docs.md)

### `metric_`

```
        ToLower(nh.mapped());
        ivf_option.metric_ = StringToMetricType(nh.mapped());
    }
```

[↑ Back to docs](index_ivf_impl_cpp_docs.md)

### `min`

```

template <std::integral T, T min_v = std::numeric_limits<T>::min(), T max_v = std::numeric_limits<T>::max()>
    requires(min_v <= max_v)
```

[↑ Back to docs](index_ivf_impl_cpp_docs.md)

### `min_points_per_centroid`

```
        }
        if (const auto nh = params_map.extract("min_points_per_centroid"); nh) {
            ivf_option.centroid_option_.min_points_per_cent...
```

[↑ Back to docs](index_ivf_impl_cpp_docs.md)

### `min_points_per_centroid_`

```
        if (const auto nh = params_map.extract("min_points_per_centroid"); nh) {
            ivf_option.centroid_option_.min_points_per_centroid_ = Ge...
```

[↑ Back to docs](index_ivf_impl_cpp_docs.md)

### `min_v`

```

template <std::integral T, T min_v = std::numeric_limits<T>::min(), T max_v = std::numeric_limits<T>::max()>
    requires(min_v <= max_v)
```

[↑ Back to docs](index_ivf_impl_cpp_docs.md)

### `module`

```

module infinity_core:index_ivf.impl;

```

[↑ Back to docs](index_ivf_impl_cpp_docs.md)

### `move`

```
    ss << IndexBase::ToString() << ", " << BuildOtherParamsString();
    return std::move(ss).str();
}
```

[↑ Back to docs](index_ivf_impl_cpp_docs.md)


## N

### `NLOHMANN_DEFINE_TYPE_NON_INTRUSIVE`

```

// NLOHMANN_DEFINE_TYPE_NON_INTRUSIVE(IndexIVFCentroidOption, centroids_num_ratio_, min_points_per_centroid_, max_points_per_centroid_);
template <ty...
```

[↑ Back to docs](index_ivf_impl_cpp_docs.md)

### `name_it`

```
    const auto &column_types_vector = *(base_table_ref->column_types_);
    const auto name_it = std::find(column_names_vector.begin(), column_names_v...
```

[↑ Back to docs](index_ivf_impl_cpp_docs.md)

### `names`

```

namespace infinity {

```

[↑ Back to docs](index_ivf_impl_cpp_docs.md)

### `namespace`

```

namespace infinity {

```

[↑ Back to docs](index_ivf_impl_cpp_docs.md)

### `nh1`

```
            case IndexIVFStorageOption::Type::kProductQuantization: {
                const auto nh1 = GetMandatoryParamNodeHandler(params_map, "produ...
```

[↑ Back to docs](index_ivf_impl_cpp_docs.md)

### `nh2`

```
                ivf_option.storage_option_.product_quantization_subspace_num_ = GetIntegerFromNodeHandler<u32, 1>(nh1);
                const auto nh2...
```

[↑ Back to docs](index_ivf_impl_cpp_docs.md)

### `nlohmann`

```
// NLOHMANN_DEFINE_TYPE_NON_INTRUSIVE(IndexIVFCentroidOption, centroids_num_ratio_, min_points_per_centroid_, max_points_per_centroid_);
template <typ...
```

[↑ Back to docs](index_ivf_impl_cpp_docs.md)

### `nlohmann_json_j`

```
template <typename BasicJsonType, nlohmann::detail::enable_if_t<nlohmann::detail::is_basic_json<BasicJsonType>::value, int> = 0>
void to_json(BasicJso...
```

[↑ Back to docs](index_ivf_impl_cpp_docs.md)

### `nlohmann_json_t`

```
template <typename BasicJsonType, nlohmann::detail::enable_if_t<nlohmann::detail::is_basic_json<BasicJsonType>::value, int> = 0>
void to_json(BasicJso...
```

[↑ Back to docs](index_ivf_impl_cpp_docs.md)

### `not`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](index_ivf_impl_cpp_docs.md)

### `now`

```
                    RecoverableError(Status::InvalidIndexDefinition(
                        std::format("scalar_quantization_bits can only be 4 or 8,...
```

[↑ Back to docs](index_ivf_impl_cpp_docs.md)

### `numeric_limits`

```

template <std::integral T, T min_v = std::numeric_limits<T>::min(), T max_v = std::numeric_limits<T>::max()>
    requires(min_v <= max_v)
```

[↑ Back to docs](index_ivf_impl_cpp_docs.md)


## O

### `obj`

```
auto tag_invoke(simdjson::deserialize_tag, simdjson_value &val, IndexIVFCentroidOption &ivf_centroid_option) {
    simdjson::object obj = val.get_obje...
```

[↑ Back to docs](index_ivf_impl_cpp_docs.md)

### `object`

```
auto tag_invoke(simdjson::deserialize_tag, simdjson_value &val, IndexIVFCentroidOption &ivf_centroid_option) {
    simdjson::object obj = val.get_obje...
```

[↑ Back to docs](index_ivf_impl_cpp_docs.md)

### `obtain`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](index_ivf_impl_cpp_docs.md)

### `only`

```
                                    EmbeddingT::EmbeddingDataType2String(storage_option.plain_storage_data_type_)) +
                        " Can onl...
```

[↑ Back to docs](index_ivf_impl_cpp_docs.md)

### `operator`

```

bool IndexIVF::operator==(const IndexIVF &other) const {
    return (*static_cast<const IndexBase *>(this) == static_cast<const IndexBase &>(other)) ...
```

[↑ Back to docs](index_ivf_impl_cpp_docs.md)

### `org`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](index_ivf_impl_cpp_docs.md)

### `oss`

```
    if (!params_map.empty()) {
        std::ostringstream oss;
        oss << "Following parameters are left unused:";
```

[↑ Back to docs](index_ivf_impl_cpp_docs.md)

### `ostringstream`

```
    if (!params_map.empty()) {
        std::ostringstream oss;
        oss << "Following parameters are left unused:";
```

[↑ Back to docs](index_ivf_impl_cpp_docs.md)

### `other`

```

bool IndexIVF::operator==(const IndexIVF &other) const {
    return (*static_cast<const IndexBase *>(this) == static_cast<const IndexBase &>(other)) ...
```

[↑ Back to docs](index_ivf_impl_cpp_docs.md)

### `out`

```
    if (val < min_v || val > max_v) {
        RecoverableError(Status::InvalidIndexDefinition(std::format("'{}' parameter value '{}' is out of range."...
```

[↑ Back to docs](index_ivf_impl_cpp_docs.md)


## P

### `Plain`

```
            if (nh.mapped() == "plain") {
                ivf_option.storage_option_.type_ = IndexIVFStorageOption::Type::kPlain;
            } else i...
```

[↑ Back to docs](index_ivf_impl_cpp_docs.md)

### `ProductQuantization`

```
            } else if (nh.mapped() == "product_quantization") {
                ivf_option.storage_option_.type_ = IndexIVFStorageOption::Type::kProdu...
```

[↑ Back to docs](index_ivf_impl_cpp_docs.md)

### `padded_string`

```
IndexIVFOption IndexIVF::DeserializeIndexIVFOption(std::string_view ivf_option_str) {
    simdjson::padded_string ivf_option_json(ivf_option_str);
   ...
```

[↑ Back to docs](index_ivf_impl_cpp_docs.md)

### `para`

```
    if (val < min_v || val > max_v) {
        RecoverableError(Status::InvalidIndexDefinition(std::format("'{}' parameter value '{}' is out of range."...
```

[↑ Back to docs](index_ivf_impl_cpp_docs.md)

### `param_name`

```

auto GetMandatoryParamNodeHandler(std::map<std::string, std::string> &params_map, std::string_view param_name) {
    auto nh = params_map.extract(std...
```

[↑ Back to docs](index_ivf_impl_cpp_docs.md)

### `param_name_`

```
    for (const auto *para : index_param_list) {
        std::string param_name = para->param_name_;
        const auto &param_v = para->param_value_;
```

[↑ Back to docs](index_ivf_impl_cpp_docs.md)

### `param_v`

```
        std::string param_name = para->param_name_;
        const auto &param_v = para->param_value_;
        ToLower(param_name);
```

[↑ Back to docs](index_ivf_impl_cpp_docs.md)

### `param_value_`

```
        std::string param_name = para->param_name_;
        const auto &param_v = para->param_value_;
        ToLower(param_name);
```

[↑ Back to docs](index_ivf_impl_cpp_docs.md)

### `parameter`

```
    if (val < min_v || val > max_v) {
        RecoverableError(Status::InvalidIndexDefinition(std::format("'{}' parameter value '{}' is out of range."...
```

[↑ Back to docs](index_ivf_impl_cpp_docs.md)

### `parameters`

```
        std::ostringstream oss;
        oss << "Following parameters are left unused:";
        for (const auto &[k, v] : params_map) {
```

[↑ Back to docs](index_ivf_impl_cpp_docs.md)

### `params_map`

```

auto GetMandatoryParamNodeHandler(std::map<std::string, std::string> &params_map, std::string_view param_name) {
    auto nh = params_map.extract(std...
```

[↑ Back to docs](index_ivf_impl_cpp_docs.md)

### `parser`

```
    simdjson::padded_string ivf_option_json(ivf_option_str);
    simdjson::parser parser;
    simdjson::document doc = parser.iterate(ivf_option_json)...
```

[↑ Back to docs](index_ivf_impl_cpp_docs.md)

### `permissions`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](index_ivf_impl_cpp_docs.md)

### `plain`

```
            ToLower(nh.mapped());
            if (nh.mapped() == "plain") {
                ivf_option.storage_option_.type_ = IndexIVFStorageOption::...
```

[↑ Back to docs](index_ivf_impl_cpp_docs.md)

### `plain_storage_data_type`

```
            case IndexIVFStorageOption::Type::kPlain: {
                if (const auto nh = params_map.extract("plain_storage_data_type"); nh) {
     ...
```

[↑ Back to docs](index_ivf_impl_cpp_docs.md)

### `plain_storage_data_type_`

```
                    ToUpper(nh.mapped());
                    ivf_option.storage_option_.plain_storage_data_type_ = EmbeddingT::String2EmbeddingDataTy...
```

[↑ Back to docs](index_ivf_impl_cpp_docs.md)

### `point`

```
        }
        if (const auto nh = params_map.extract("min_points_per_centroid"); nh) {
            ivf_option.centroid_option_.min_points_per_cent...
```

[↑ Back to docs](index_ivf_impl_cpp_docs.md)

### `positive`

```
        RecoverableError(Status::InvalidIndexDefinition(
            std::format("centroids_num_ratio parameter value '{}' is not positive.", centroid...
```

[↑ Back to docs](index_ivf_impl_cpp_docs.md)

### `product_quantization`

```
                ivf_option.storage_option_.type_ = IndexIVFStorageOption::Type::kScalarQuantization;
            } else if (nh.mapped() == "product_qu...
```

[↑ Back to docs](index_ivf_impl_cpp_docs.md)

### `product_quantization_subspace_bits`

```
                ivf_option.storage_option_.product_quantization_subspace_num_ = GetIntegerFromNodeHandler<u32, 1>(nh1);
                const auto nh2...
```

[↑ Back to docs](index_ivf_impl_cpp_docs.md)

### `product_quantization_subspace_bits_`

```
                const auto nh2 = GetMandatoryParamNodeHandler(params_map, "product_quantization_subspace_bits");
                ivf_option.storage_op...
```

[↑ Back to docs](index_ivf_impl_cpp_docs.md)

### `product_quantization_subspace_num`

```
            case IndexIVFStorageOption::Type::kProductQuantization: {
                const auto nh1 = GetMandatoryParamNodeHandler(params_map, "produ...
```

[↑ Back to docs](index_ivf_impl_cpp_docs.md)

### `product_quantization_subspace_num_`

```
                const auto nh1 = GetMandatoryParamNodeHandler(params_map, "product_quantization_subspace_num");
                ivf_option.storage_opt...
```

[↑ Back to docs](index_ivf_impl_cpp_docs.md)

### `ptr`

```

void IndexIVF::WriteAdv(char *&ptr) const {
    IndexBase::WriteAdv(ptr);
```

[↑ Back to docs](index_ivf_impl_cpp_docs.md)


## Q

### `quantization`

```
                ivf_option.storage_option_.type_ = IndexIVFStorageOption::Type::kPlain;
            } else if (nh.mapped() == "scalar_quantization") {...
```

[↑ Back to docs](index_ivf_impl_cpp_docs.md)


## R

### `RecoverableError`

```
    if (val < min_v || val > max_v) {
        RecoverableError(Status::InvalidIndexDefinition(std::format("'{}' parameter value '{}' is out of range."...
```

[↑ Back to docs](index_ivf_impl_cpp_docs.md)

### `range`

```
    if (val < min_v || val > max_v) {
        RecoverableError(Status::InvalidIndexDefinition(std::format("'{}' parameter value '{}' is out of range."...
```

[↑ Back to docs](index_ivf_impl_cpp_docs.md)

### `required`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](index_ivf_impl_cpp_docs.md)

### `requires`

```
template <std::integral T, T min_v = std::numeric_limits<T>::min(), T max_v = std::numeric_limits<T>::max()>
    requires(min_v <= max_v)
T GetInteger...
```

[↑ Back to docs](index_ivf_impl_cpp_docs.md)

### `res`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](index_ivf_impl_cpp_docs.md)

### `reserved`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](index_ivf_impl_cpp_docs.md)

### `return`

```
bool IndexIVF::operator==(const IndexIVF &other) const {
    return (*static_cast<const IndexBase *>(this) == static_cast<const IndexBase &>(other)) &...
```

[↑ Back to docs](index_ivf_impl_cpp_docs.md)

### `rights`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](index_ivf_impl_cpp_docs.md)


## S

### `SUCCESS`

```
    ivf_centroid_option.max_points_per_centroid_ = obj["max_points_per_centroid_"].get<u32>();
    return simdjson::SUCCESS;
}
```

[↑ Back to docs](index_ivf_impl_cpp_docs.md)

### `ScalarQuantization`

```
            } else if (nh.mapped() == "scalar_quantization") {
                ivf_option.storage_option_.type_ = IndexIVFStorageOption::Type::kScalar...
```

[↑ Back to docs](index_ivf_impl_cpp_docs.md)

### `See`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](index_ivf_impl_cpp_docs.md)

### `Serialize`

```

nlohmann::json IndexIVF::Serialize() const {
    nlohmann::json res = IndexBase::Serialize();
```

[↑ Back to docs](index_ivf_impl_cpp_docs.md)

### `Status`

```
    if (val < min_v || val > max_v) {
        RecoverableError(Status::InvalidIndexDefinition(std::format("'{}' parameter value '{}' is out of range."...
```

[↑ Back to docs](index_ivf_impl_cpp_docs.md)

### `String2EmbeddingDataType`

```
                    ToUpper(nh.mapped());
                    ivf_option.storage_option_.plain_storage_data_type_ = EmbeddingT::String2EmbeddingDataTy...
```

[↑ Back to docs](index_ivf_impl_cpp_docs.md)

### `StringToMetricType`

```
        ToLower(nh.mapped());
        ivf_option.metric_ = StringToMetricType(nh.mapped());
    }
```

[↑ Back to docs](index_ivf_impl_cpp_docs.md)

### `StringToValue`

```
T GetIntegerFromNodeHandler(const auto &nh) {
    const auto val = DataType::StringToValue<BigIntT>(nh.mapped());
    if (val < min_v || val > max_v) ...
```

[↑ Back to docs](index_ivf_impl_cpp_docs.md)

### `scalar`

```
                ivf_option.storage_option_.type_ = IndexIVFStorageOption::Type::kPlain;
            } else if (nh.mapped() == "scalar_quantization") {...
```

[↑ Back to docs](index_ivf_impl_cpp_docs.md)

### `scalar_quantization`

```
                ivf_option.storage_option_.type_ = IndexIVFStorageOption::Type::kPlain;
            } else if (nh.mapped() == "scalar_quantization") {...
```

[↑ Back to docs](index_ivf_impl_cpp_docs.md)

### `scalar_quantization_bits`

```
            case IndexIVFStorageOption::Type::kScalarQuantization: {
                const auto nh = GetMandatoryParamNodeHandler(params_map, "scalar_...
```

[↑ Back to docs](index_ivf_impl_cpp_docs.md)

### `scalar_quantization_bits_`

```
                const auto nh = GetMandatoryParamNodeHandler(params_map, "scalar_quantization_bits");
                ivf_option.storage_option_.scala...
```

[↑ Back to docs](index_ivf_impl_cpp_docs.md)

### `serialize`

```
import create_index_info;
import serialize;
import logical_type;
```

[↑ Back to docs](index_ivf_impl_cpp_docs.md)

### `shared_ptr`

```

IndexIVF::IndexIVF(std::shared_ptr<std::string> index_name,
                   std::shared_ptr<std::string> index_comment,
```

[↑ Back to docs](index_ivf_impl_cpp_docs.md)

### `simdjson`

```

template <typename simdjson_value>
auto tag_invoke(simdjson::deserialize_tag, simdjson_value &val, IndexIVFCentroidOption &ivf_centroid_option) {
```

[↑ Back to docs](index_ivf_impl_cpp_docs.md)

### `simdjson_value`

```

template <typename simdjson_value>
auto tag_invoke(simdjson::deserialize_tag, simdjson_value &val, IndexIVFCentroidOption &ivf_centroid_option) {
```

[↑ Back to docs](index_ivf_impl_cpp_docs.md)

### `size`

```
i32 IndexIVF::GetSizeInBytes() const {
    size_t size = IndexBase::GetSizeInBytes();
    size += sizeof(ivf_option_);
```

[↑ Back to docs](index_ivf_impl_cpp_docs.md)

### `size_t`

```
i32 IndexIVF::GetSizeInBytes() const {
    size_t size = IndexBase::GetSizeInBytes();
    size += sizeof(ivf_option_);
```

[↑ Back to docs](index_ivf_impl_cpp_docs.md)

### `sizeof`

```
    size_t size = IndexBase::GetSizeInBytes();
    size += sizeof(ivf_option_);
    return size;
```

[↑ Back to docs](index_ivf_impl_cpp_docs.md)

### `software`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](index_ivf_impl_cpp_docs.md)

### `specific`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](index_ivf_impl_cpp_docs.md)

### `statement_common`

```
import logical_type;
import statement_common;

```

[↑ Back to docs](index_ivf_impl_cpp_docs.md)

### `static_cast`

```
bool IndexIVF::operator==(const IndexIVF &other) const {
    return (*static_cast<const IndexBase *>(this) == static_cast<const IndexBase &>(other)) &...
```

[↑ Back to docs](index_ivf_impl_cpp_docs.md)

### `status`

```
import :index_base;
import :status;
import :utility;
```

[↑ Back to docs](index_ivf_impl_cpp_docs.md)

### `std`

```

import std;
import third_party;
```

[↑ Back to docs](index_ivf_impl_cpp_docs.md)

### `storage`

```
        // IndexIVFStorageOption
        if (const auto nh = params_map.extract("storage_type"); nh) {
            ToLower(nh.mapped());
```

[↑ Back to docs](index_ivf_impl_cpp_docs.md)

### `storage_option`

```
            if (nh.mapped() == "plain") {
                ivf_option.storage_option_.type_ = IndexIVFStorageOption::Type::kPlain;
            } else i...
```

[↑ Back to docs](index_ivf_impl_cpp_docs.md)

### `storage_option_`

```
            if (nh.mapped() == "plain") {
                ivf_option.storage_option_.type_ = IndexIVFStorageOption::Type::kPlain;
            } else i...
```

[↑ Back to docs](index_ivf_impl_cpp_docs.md)

### `storage_type`

```
        // IndexIVFStorageOption
        if (const auto nh = params_map.extract("storage_type"); nh) {
            ToLower(nh.mapped());
```

[↑ Back to docs](index_ivf_impl_cpp_docs.md)

### `str`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](index_ivf_impl_cpp_docs.md)

### `string`

```

std::string IndexIVF::ToString() const {
    std::stringstream ss;
```

[↑ Back to docs](index_ivf_impl_cpp_docs.md)

### `string_view`

```

auto GetMandatoryParamNodeHandler(std::map<std::string, std::string> &params_map, std::string_view param_name) {
    auto nh = params_map.extract(std...
```

[↑ Back to docs](index_ivf_impl_cpp_docs.md)

### `stringstream`

```
std::string IndexIVF::ToString() const {
    std::stringstream ss;
    ss << IndexBase::ToString() << ", " << BuildOtherParamsString();
```

[↑ Back to docs](index_ivf_impl_cpp_docs.md)

### `success`

```
        ToLower(param_name);
        if (const auto [_, success] = params_map.emplace(std::move(param_name), param_v); !success) {
            Recover...
```

[↑ Back to docs](index_ivf_impl_cpp_docs.md)

### `switch`

```
        }
        switch (ivf_option.storage_option_.type_) {
            case IndexIVFStorageOption::Type::kPlain: {
```

[↑ Back to docs](index_ivf_impl_cpp_docs.md)


## T

### `ToLower`

```
        const auto &param_v = para->param_value_;
        ToLower(param_name);
        if (const auto [_, success] = params_map.emplace(std::move(para...
```

[↑ Back to docs](index_ivf_impl_cpp_docs.md)

### `ToString`

```

std::string IndexIVF::ToString() const {
    std::stringstream ss;
```

[↑ Back to docs](index_ivf_impl_cpp_docs.md)

### `ToUpper`

```
                if (const auto nh = params_map.extract("plain_storage_data_type"); nh) {
                    ToUpper(nh.mapped());
                   ...
```

[↑ Back to docs](index_ivf_impl_cpp_docs.md)

### `Type`

```
                   const IndexIVFOption &ivf_option)
    : IndexBase(IndexType::kIVF, std::move(index_name), index_comment, file_name, std::move(colum...
```

[↑ Back to docs](index_ivf_impl_cpp_docs.md)

### `tag_invoke`

```
template <typename simdjson_value>
auto tag_invoke(simdjson::deserialize_tag, simdjson_value &val, IndexIVFCentroidOption &ivf_centroid_option) {
    ...
```

[↑ Back to docs](index_ivf_impl_cpp_docs.md)

### `template`

```

template <std::integral T, T min_v = std::numeric_limits<T>::min(), T max_v = std::numeric_limits<T>::max()>
    requires(min_v <= max_v)
```

[↑ Back to docs](index_ivf_impl_cpp_docs.md)

### `than`

```
    if (centroid_option.min_points_per_centroid_ > centroid_option.max_points_per_centroid_) {
        RecoverableError(Status::InvalidIndexDefinition...
```

[↑ Back to docs](index_ivf_impl_cpp_docs.md)

### `the`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](index_ivf_impl_cpp_docs.md)

### `third_party`

```
import std;
import third_party;

```

[↑ Back to docs](index_ivf_impl_cpp_docs.md)

### `this`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](index_ivf_impl_cpp_docs.md)

### `to_json`

```
template <typename BasicJsonType, nlohmann::detail::enable_if_t<nlohmann::detail::is_basic_json<BasicJsonType>::value, int> = 0>
void to_json(BasicJso...
```

[↑ Back to docs](index_ivf_impl_cpp_docs.md)

### `type`

```
import embedding_info;
import internal_types;
import data_type;
```

[↑ Back to docs](index_ivf_impl_cpp_docs.md)

### `type_`

```
            if (nh.mapped() == "plain") {
                ivf_option.storage_option_.type_ = IndexIVFStorageOption::Type::kPlain;
            } else i...
```

[↑ Back to docs](index_ivf_impl_cpp_docs.md)

### `type_info`

```
void CheckIndexIVFStorageOption(IndexIVFStorageOption &storage_option, const DataType *column_data_type) {
    const auto *embedding_type_info = stati...
```

[↑ Back to docs](index_ivf_impl_cpp_docs.md)

### `typename`

```
// NLOHMANN_DEFINE_TYPE_NON_INTRUSIVE(IndexIVFCentroidOption, centroids_num_ratio_, min_points_per_centroid_, max_points_per_centroid_);
template <typ...
```

[↑ Back to docs](index_ivf_impl_cpp_docs.md)


## U

### `Unexpected`

```
            } else {
                UnrecoverableError("Unexpected case");
            }
```

[↑ Back to docs](index_ivf_impl_cpp_docs.md)

### `Unless`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](index_ivf_impl_cpp_docs.md)

### `Unrecognized`

```
                RecoverableError(Status::InvalidIndexDefinition(
                    std::format("Unrecognized storage_type '{}', valid choices: 'plai...
```

[↑ Back to docs](index_ivf_impl_cpp_docs.md)

### `UnrecoverableError`

```
            } else {
                UnrecoverableError("Unexpected case");
            }
```

[↑ Back to docs](index_ivf_impl_cpp_docs.md)

### `u32`

```
        if (const auto nh = params_map.extract("min_points_per_centroid"); nh) {
            ivf_option.centroid_option_.min_points_per_centroid_ = Ge...
```

[↑ Back to docs](index_ivf_impl_cpp_docs.md)

### `uint8`

```
                                    EmbeddingT::EmbeddingDataType2String(storage_option.plain_storage_data_type_)) +
                        " Can onl...
```

[↑ Back to docs](index_ivf_impl_cpp_docs.md)

### `under`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](index_ivf_impl_cpp_docs.md)

### `unused`

```
        std::ostringstream oss;
        oss << "Following parameters are left unused:";
        for (const auto &[k, v] : params_map) {
```

[↑ Back to docs](index_ivf_impl_cpp_docs.md)

### `use`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](index_ivf_impl_cpp_docs.md)

### `utility`

```
import :status;
import :utility;

```

[↑ Back to docs](index_ivf_impl_cpp_docs.md)


## V

### `ValidateColumnDataType`

```

void IndexIVF::ValidateColumnDataType(const std::shared_ptr<BaseTableRef> &base_table_ref, const std::string &column_name) {
    const auto &column_n...
```

[↑ Back to docs](index_ivf_impl_cpp_docs.md)

### `Version`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](index_ivf_impl_cpp_docs.md)

### `val`

```
T GetIntegerFromNodeHandler(const auto &nh) {
    const auto val = DataType::StringToValue<BigIntT>(nh.mapped());
    if (val < min_v || val > max_v) ...
```

[↑ Back to docs](index_ivf_impl_cpp_docs.md)

### `valid`

```
    if (val < min_v || val > max_v) {
        RecoverableError(Status::InvalidIndexDefinition(std::format("'{}' parameter value '{}' is out of range."...
```

[↑ Back to docs](index_ivf_impl_cpp_docs.md)

### `value`

```
    if (val < min_v || val > max_v) {
        RecoverableError(Status::InvalidIndexDefinition(std::format("'{}' parameter value '{}' is out of range."...
```

[↑ Back to docs](index_ivf_impl_cpp_docs.md)

### `vector`

```
                   const std::string &file_name,
                   std::vector<std::string> column_names,
                   const IndexIVFOption &iv...
```

[↑ Back to docs](index_ivf_impl_cpp_docs.md)

### `void`

```

void IndexIVF::WriteAdv(char *&ptr) const {
    IndexBase::WriteAdv(ptr);
```

[↑ Back to docs](index_ivf_impl_cpp_docs.md)


## W

### `WARRANTIES`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](index_ivf_impl_cpp_docs.md)

### `WITHOUT`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](index_ivf_impl_cpp_docs.md)

### `WriteAdv`

```

void IndexIVF::WriteAdv(char *&ptr) const {
    IndexBase::WriteAdv(ptr);
```

[↑ Back to docs](index_ivf_impl_cpp_docs.md)

### `WriteBufAdv`

```
    IndexBase::WriteAdv(ptr);
    WriteBufAdv(ptr, ivf_option_);
}
```

[↑ Back to docs](index_ivf_impl_cpp_docs.md)

### `with`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](index_ivf_impl_cpp_docs.md)

### `writing`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](index_ivf_impl_cpp_docs.md)

### `www`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](index_ivf_impl_cpp_docs.md)


## Y

### `You`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](index_ivf_impl_cpp_docs.md)

### `you`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](index_ivf_impl_cpp_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
