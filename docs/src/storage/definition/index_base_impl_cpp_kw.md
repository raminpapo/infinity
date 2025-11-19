# Keywords Index: index_base_impl.cpp

**Source:** `src/storage/definition/index_base_impl.cpp`
**Total Keywords:** 221

---


## A

### `ANY`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](index_base_impl_cpp_docs.md)

### `All`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](index_base_impl_cpp_docs.md)

### `Apache`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](index_base_impl_cpp_docs.md)

### `agreed`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](index_base_impl_cpp_docs.md)

### `analyzer`

```
        case IndexType::kFullText: {
            std::string analyzer = ReadBufAdv<std::string>(ptr);
            u8 flag = ReadBufAdv<u8>(ptr);
```

[↑ Back to docs](index_base_impl_cpp_docs.md)

### `and`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](index_base_impl_cpp_docs.md)

### `apache`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](index_base_impl_cpp_docs.md)

### `applicable`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](index_base_impl_cpp_docs.md)

### `auto`

```
        case IndexType::kIVF: {
            const auto ivf_option = ReadBufAdv<IndexIVFOption>(ptr);
            res = std::make_shared<IndexIVF>(inde...
```

[↑ Back to docs](index_base_impl_cpp_docs.md)


## B

### `BASIS`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](index_base_impl_cpp_docs.md)

### `BMPCompressType`

```
            size_t block_size = ReadBufAdv<size_t>(ptr);
            BMPCompressType compress_type = ReadBufAdv<BMPCompressType>(ptr);
            res...
```

[↑ Back to docs](index_base_impl_cpp_docs.md)

### `block_size`

```
            size_t ef_construction = ReadBufAdv<size_t>(ptr);
            size_t block_size = ReadBufAdv<size_t>(ptr);
            std::optional<LSGCo...
```

[↑ Back to docs](index_base_impl_cpp_docs.md)

### `bmp_util`

```
import :index_bmp;
import :bmp_util;
import :infinity_exception;
```

[↑ Back to docs](index_base_impl_cpp_docs.md)

### `bool`

```

bool IndexBase::operator==(const IndexBase &other) const { return index_type_ == other.index_type_ && column_names_ == other.column_names_; }

```

[↑ Back to docs](index_base_impl_cpp_docs.md)

### `break`

```
            res = std::make_shared<IndexIVF>(index_name, index_comment, file_name, column_names, ivf_option);
            break;
        }
```

[↑ Back to docs](index_base_impl_cpp_docs.md)

### `build_type`

```
            HnswEncodeType encode_type = ReadBufAdv<HnswEncodeType>(ptr);
            HnswBuildType build_type = ReadBufAdv<HnswBuildType>(ptr);
     ...
```

[↑ Back to docs](index_base_impl_cpp_docs.md)

### `build_type_json`

```
            HnswBuildType build_type = HnswBuildType::kPlain;
            if (std::string build_type_json; doc["build_type"].get<std::string>(build_ty...
```

[↑ Back to docs](index_base_impl_cpp_docs.md)


## C

### `CONDITIONS`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](index_base_impl_cpp_docs.md)

### `ContainsColumn`

```

bool IndexBase::ContainsColumn(const std::string &column_name) const {
    for (size_t i = 0; i < column_names_.size(); ++i) {
```

[↑ Back to docs](index_base_impl_cpp_docs.md)

### `Copyright`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](index_base_impl_cpp_docs.md)

### `case`

```
    switch (metric_type) {
        case MetricType::kMetricCosine: {
            return "cosine";
```

[↑ Back to docs](index_base_impl_cpp_docs.md)

### `char`

```

void IndexBase::WriteAdv(char *&ptr) const {
    WriteBufAdv(ptr, index_type_);
```

[↑ Back to docs](index_base_impl_cpp_docs.md)

### `column_name`

```

bool IndexBase::operator==(const IndexBase &other) const { return index_type_ == other.index_type_ && column_names_ == other.column_names_; }

```

[↑ Back to docs](index_base_impl_cpp_docs.md)

### `column_names`

```

bool IndexBase::operator==(const IndexBase &other) const { return index_type_ == other.index_type_ && column_names_ == other.column_names_; }

```

[↑ Back to docs](index_base_impl_cpp_docs.md)

### `column_names_`

```

bool IndexBase::operator==(const IndexBase &other) const { return index_type_ == other.index_type_ && column_names_ == other.column_names_; }

```

[↑ Back to docs](index_base_impl_cpp_docs.md)

### `column_names_size`

```
    std::string file_name = ReadBufAdv<std::string>(ptr);
    int32_t column_names_size = ReadBufAdv<int32_t>(ptr);
    for (int32_t i = 0; i < column...
```

[↑ Back to docs](index_base_impl_cpp_docs.md)

### `compat`

```

import std.compat;

```

[↑ Back to docs](index_base_impl_cpp_docs.md)

### `compliance`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](index_base_impl_cpp_docs.md)

### `compress_type`

```
            size_t block_size = ReadBufAdv<size_t>(ptr);
            BMPCompressType compress_type = ReadBufAdv<BMPCompressType>(ptr);
            res...
```

[↑ Back to docs](index_base_impl_cpp_docs.md)

### `const`

```

MetricType StringToMetricType(const std::string &str) {
    if (str == "cos" or str == "cosine") {
```

[↑ Back to docs](index_base_impl_cpp_docs.md)

### `copy`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](index_base_impl_cpp_docs.md)

### `cos`

```
        case MetricType::kMetricCosine: {
            return "cosine";
        }
```

[↑ Back to docs](index_base_impl_cpp_docs.md)

### `cosine`

```
        case MetricType::kMetricCosine: {
            return "cosine";
        }
```

[↑ Back to docs](index_base_impl_cpp_docs.md)

### `create_index_info`

```
import serialize;
import create_index_info;

```

[↑ Back to docs](index_base_impl_cpp_docs.md)


## D

### `Deserialize`

```

std::shared_ptr<IndexBase> IndexBase::Deserialize(std::string_view index_def_str) {
    simdjson::padded_string index_def_json(index_def_str);
```

[↑ Back to docs](index_base_impl_cpp_docs.md)

### `DeserializeIndexIVFOption`

```
        case IndexType::kIVF: {
            const auto ivf_option = IndexIVF::DeserializeIndexIVFOption(doc["ivf_option"].raw_json());
            res...
```

[↑ Back to docs](index_base_impl_cpp_docs.md)

### `DiskAnnEncodeType`

```
            MetricType metric_type = ReadBufAdv<MetricType>(ptr);
            DiskAnnEncodeType encode_type = ReadBufAdv<DiskAnnEncodeType>(ptr);
    ...
```

[↑ Back to docs](index_base_impl_cpp_docs.md)

### `default`

```
        }
        default: {
            Status status = Status::NotSupport("Not implemented");
```

[↑ Back to docs](index_base_impl_cpp_docs.md)

### `deserializing`

```
        case IndexType::kInvalid: {
            UnrecoverableError("Error index method while deserializing");
        }
```

[↑ Back to docs](index_base_impl_cpp_docs.md)

### `distributed`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](index_base_impl_cpp_docs.md)

### `doc`

```
    simdjson::parser parser;
    simdjson::document doc = parser.iterate(index_def_json);

```

[↑ Back to docs](index_base_impl_cpp_docs.md)

### `document`

```
    simdjson::parser parser;
    simdjson::document doc = parser.iterate(index_def_json);

```

[↑ Back to docs](index_base_impl_cpp_docs.md)


## E

### `Error`

```
    if (maxbytes <= 0) {
        UnrecoverableError("ptr goes out of range when reading IndexBase");
    }
```

[↑ Back to docs](index_base_impl_cpp_docs.md)

### `ef_construction`

```
            size_t M = ReadBufAdv<size_t>(ptr);
            size_t ef_construction = ReadBufAdv<size_t>(ptr);
            size_t block_size = ReadBufA...
```

[↑ Back to docs](index_base_impl_cpp_docs.md)

### `either`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](index_base_impl_cpp_docs.md)

### `else`

```
        return MetricType::kMetricCosine;
    } else if (str == "ip") {
        return MetricType::kMetricInnerProduct;
```

[↑ Back to docs](index_base_impl_cpp_docs.md)

### `emplace_back`

```
    for (int32_t i = 0; i < column_names_size; ++i) {
        column_names.emplace_back(ReadBufAdv<std::string>(ptr));
    }
```

[↑ Back to docs](index_base_impl_cpp_docs.md)

### `encode_type`

```
            MetricType metric_type = ReadBufAdv<MetricType>(ptr);
            HnswEncodeType encode_type = ReadBufAdv<HnswEncodeType>(ptr);
          ...
```

[↑ Back to docs](index_base_impl_cpp_docs.md)

### `error`

```
            u8 flag_json;
            simdjson::error_code error = doc["flag"].get<u8>(flag_json);
            if (error == simdjson::SUCCESS) {
```

[↑ Back to docs](index_base_impl_cpp_docs.md)

### `error_code`

```
            u8 flag_json;
            simdjson::error_code error = doc["flag"].get<u8>(flag_json);
            if (error == simdjson::SUCCESS) {
```

[↑ Back to docs](index_base_impl_cpp_docs.md)

### `except`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](index_base_impl_cpp_docs.md)

### `express`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](index_base_impl_cpp_docs.md)


## F

### `FromString`

```
            if (std::string lsg_config_json; doc["lsg_config"].get<std::string>(lsg_config_json) == simdjson::SUCCESS) {
                lsg_config = ...
```

[↑ Back to docs](index_base_impl_cpp_docs.md)

### `false`

```
    }
    return false;
}
```

[↑ Back to docs](index_base_impl_cpp_docs.md)

### `file`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](index_base_impl_cpp_docs.md)

### `file_name`

```
    size += sizeof(int32_t);
    size += file_name_.length();
    size += sizeof(int32_t);
```

[↑ Back to docs](index_base_impl_cpp_docs.md)

### `file_name_`

```
    size += sizeof(int32_t);
    size += file_name_.length();
    size += sizeof(int32_t);
```

[↑ Back to docs](index_base_impl_cpp_docs.md)

### `flag`

```
            std::string analyzer = ReadBufAdv<std::string>(ptr);
            u8 flag = ReadBufAdv<u8>(ptr);
            res = std::make_shared<IndexFu...
```

[↑ Back to docs](index_base_impl_cpp_docs.md)

### `flag_`

```
            u8 flag = ReadBufAdv<u8>(ptr);
            res = std::make_shared<IndexFullText>(index_name, index_comment, file_name, column_names, analy...
```

[↑ Back to docs](index_base_impl_cpp_docs.md)

### `flag_json`

```
            auto ft_res = std::make_shared<IndexFullText>(index_name, index_comment, file_name, std::move(column_names), analyzer);
            u8 fla...
```

[↑ Back to docs](index_base_impl_cpp_docs.md)

### `for`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](index_base_impl_cpp_docs.md)

### `ft_res`

```
            std::string analyzer = doc["analyzer"].get<std::string>();
            auto ft_res = std::make_shared<IndexFullText>(index_name, index_com...
```

[↑ Back to docs](index_base_impl_cpp_docs.md)


## G

### `GetSizeInBytes`

```

int32_t IndexBase::GetSizeInBytes() const {
    int32_t size = 0;
```

[↑ Back to docs](index_base_impl_cpp_docs.md)

### `get`

```
    std::shared_ptr<IndexBase> res = nullptr;
    std::string index_type_name = doc["index_type"].get<std::string>();
    IndexType index_type = Index...
```

[↑ Back to docs](index_base_impl_cpp_docs.md)

### `goes`

```
    if (maxbytes <= 0) {
        UnrecoverableError("ptr goes out of range when reading IndexBase");
    }
```

[↑ Back to docs](index_base_impl_cpp_docs.md)

### `governing`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](index_base_impl_cpp_docs.md)


## H

### `HnswBuildType`

```
            HnswEncodeType encode_type = ReadBufAdv<HnswEncodeType>(ptr);
            HnswBuildType build_type = ReadBufAdv<HnswBuildType>(ptr);
     ...
```

[↑ Back to docs](index_base_impl_cpp_docs.md)

### `HnswEncodeType`

```
            MetricType metric_type = ReadBufAdv<MetricType>(ptr);
            HnswEncodeType encode_type = ReadBufAdv<HnswEncodeType>(ptr);
          ...
```

[↑ Back to docs](index_base_impl_cpp_docs.md)

### `https`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](index_base_impl_cpp_docs.md)


## I

### `Inc`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](index_base_impl_cpp_docs.md)

### `IndexBMP`

```
            BMPCompressType compress_type = ReadBufAdv<BMPCompressType>(ptr);
            res = std::make_shared<IndexBMP>(index_name, index_comment, ...
```

[↑ Back to docs](index_base_impl_cpp_docs.md)

### `IndexBase`

```

bool IndexBase::operator==(const IndexBase &other) const { return index_type_ == other.index_type_ && column_names_ == other.column_names_; }

```

[↑ Back to docs](index_base_impl_cpp_docs.md)

### `IndexDiskAnn`

```
            res = std::make_shared<
                IndexDiskAnn>(index_name, index_comment, file_name, column_names, metric_type, encode_type, R, L, ...
```

[↑ Back to docs](index_base_impl_cpp_docs.md)

### `IndexEMVB`

```
            u32 residual_pq_subspace_bits = ReadBufAdv<u32>(ptr);
            res = std::make_shared<IndexEMVB>(index_name,
                          ...
```

[↑ Back to docs](index_base_impl_cpp_docs.md)

### `IndexFullText`

```
            u8 flag = ReadBufAdv<u8>(ptr);
            res = std::make_shared<IndexFullText>(index_name, index_comment, file_name, column_names, analy...
```

[↑ Back to docs](index_base_impl_cpp_docs.md)

### `IndexHnsw`

```
            }
            res = std::make_shared<IndexHnsw>(index_name,
                                              index_comment,
```

[↑ Back to docs](index_base_impl_cpp_docs.md)

### `IndexIVF`

```
        case IndexType::kIVF: {
            const auto ivf_option = ReadBufAdv<IndexIVFOption>(ptr);
            res = std::make_shared<IndexIVF>(inde...
```

[↑ Back to docs](index_base_impl_cpp_docs.md)

### `IndexIVFOption`

```
        case IndexType::kIVF: {
            const auto ivf_option = ReadBufAdv<IndexIVFOption>(ptr);
            res = std::make_shared<IndexIVF>(inde...
```

[↑ Back to docs](index_base_impl_cpp_docs.md)

### `IndexInfo`

```
    std::stringstream ss;
    ss << "IndexBase: " << IndexInfo::IndexTypeToString(index_type_) << ", name: " << *index_name_ << ", [";
    for (size_t...
```

[↑ Back to docs](index_base_impl_cpp_docs.md)

### `IndexSecondary`

```
        case IndexType::kSecondary: {
            res = std::make_shared<IndexSecondary>(index_name, index_comment, file_name, std::move(column_names)...
```

[↑ Back to docs](index_base_impl_cpp_docs.md)

### `IndexType`

```
    }
    IndexType index_type = ReadBufAdv<IndexType>(ptr);
    std::vector<std::string> column_names;
```

[↑ Back to docs](index_base_impl_cpp_docs.md)

### `IndexTypeToString`

```
    std::stringstream ss;
    ss << "IndexBase: " << IndexInfo::IndexTypeToString(index_type_) << ", name: " << *index_name_ << ", [";
    for (size_t...
```

[↑ Back to docs](index_base_impl_cpp_docs.md)

### `InfiniFlow`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](index_base_impl_cpp_docs.md)

### `Invalid`

```
        }
        case MetricType::kInvalid: {
            return "Invalid";
```

[↑ Back to docs](index_base_impl_cpp_docs.md)

### `impl`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](index_base_impl_cpp_docs.md)

### `implemented`

```
        default: {
            Status status = Status::NotSupport("Not implemented");
            RecoverableError(status);
```

[↑ Back to docs](index_base_impl_cpp_docs.md)

### `implied`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](index_base_impl_cpp_docs.md)

### `import`

```

import :index_base;
import :index_ivf;
```

[↑ Back to docs](index_base_impl_cpp_docs.md)

### `index`

```

module infinity_core:index_base.impl;

```

[↑ Back to docs](index_base_impl_cpp_docs.md)

### `index_base`

```

module infinity_core:index_base.impl;

```

[↑ Back to docs](index_base_impl_cpp_docs.md)

### `index_bmp`

```
import :index_emvb;
import :index_bmp;
import :bmp_util;
```

[↑ Back to docs](index_base_impl_cpp_docs.md)

### `index_comment`

```
    size += sizeof(int32_t);
    size += index_comment_->length();
    size += sizeof(int32_t);
```

[↑ Back to docs](index_base_impl_cpp_docs.md)

### `index_comment_`

```
    size += sizeof(int32_t);
    size += index_comment_->length();
    size += sizeof(int32_t);
```

[↑ Back to docs](index_base_impl_cpp_docs.md)

### `index_comment_json`

```
    std::shared_ptr<std::string> index_comment;
    if (std::string index_comment_json; doc["index_comment"].get<std::string>(index_comment_json) == s...
```

[↑ Back to docs](index_base_impl_cpp_docs.md)

### `index_def_json`

```
std::shared_ptr<IndexBase> IndexBase::Deserialize(std::string_view index_def_str) {
    simdjson::padded_string index_def_json(index_def_str);
    sim...
```

[↑ Back to docs](index_base_impl_cpp_docs.md)

### `index_def_str`

```

std::shared_ptr<IndexBase> IndexBase::Deserialize(std::string_view index_def_str) {
    simdjson::padded_string index_def_json(index_def_str);
```

[↑ Back to docs](index_base_impl_cpp_docs.md)

### `index_defines`

```
import :infinity_exception;
import :index_defines;

```

[↑ Back to docs](index_base_impl_cpp_docs.md)

### `index_diskann`

```
import :index_hnsw;
import :index_diskann;
import :index_full_text;
```

[↑ Back to docs](index_base_impl_cpp_docs.md)

### `index_emvb`

```
import :index_secondary;
import :index_emvb;
import :index_bmp;
```

[↑ Back to docs](index_base_impl_cpp_docs.md)

### `index_full_text`

```
import :index_diskann;
import :index_full_text;
import :index_secondary;
```

[↑ Back to docs](index_base_impl_cpp_docs.md)

### `index_hnsw`

```
import :index_ivf;
import :index_hnsw;
import :index_diskann;
```

[↑ Back to docs](index_base_impl_cpp_docs.md)

### `index_ivf`

```
import :index_base;
import :index_ivf;
import :index_hnsw;
```

[↑ Back to docs](index_base_impl_cpp_docs.md)

### `index_name`

```
    size += sizeof(int32_t);
    size += index_name_->length();
    size += sizeof(int32_t);
```

[↑ Back to docs](index_base_impl_cpp_docs.md)

### `index_name_`

```
    size += sizeof(int32_t);
    size += index_name_->length();
    size += sizeof(int32_t);
```

[↑ Back to docs](index_base_impl_cpp_docs.md)

### `index_secondary`

```
import :index_full_text;
import :index_secondary;
import :index_emvb;
```

[↑ Back to docs](index_base_impl_cpp_docs.md)

### `index_type`

```

bool IndexBase::operator==(const IndexBase &other) const { return index_type_ == other.index_type_ && column_names_ == other.column_names_; }

```

[↑ Back to docs](index_base_impl_cpp_docs.md)

### `index_type_`

```

bool IndexBase::operator==(const IndexBase &other) const { return index_type_ == other.index_type_ && column_names_ == other.column_names_; }

```

[↑ Back to docs](index_base_impl_cpp_docs.md)

### `index_type_name`

```
    std::shared_ptr<IndexBase> res = nullptr;
    std::string index_type_name = doc["index_type"].get<std::string>();
    IndexType index_type = Index...
```

[↑ Back to docs](index_base_impl_cpp_docs.md)

### `infinity`

```

module infinity_core:index_base.impl;

```

[↑ Back to docs](index_base_impl_cpp_docs.md)

### `infinity_core`

```

module infinity_core:index_base.impl;

```

[↑ Back to docs](index_base_impl_cpp_docs.md)

### `infinity_exception`

```
import :bmp_util;
import :infinity_exception;
import :index_defines;
```

[↑ Back to docs](index_base_impl_cpp_docs.md)

### `int32_t`

```

int32_t IndexBase::GetSizeInBytes() const {
    int32_t size = 0;
```

[↑ Back to docs](index_base_impl_cpp_docs.md)

### `iterate`

```
    simdjson::parser parser;
    simdjson::document doc = parser.iterate(index_def_json);

```

[↑ Back to docs](index_base_impl_cpp_docs.md)

### `ivf_option`

```
        case IndexType::kIVF: {
            const auto ivf_option = ReadBufAdv<IndexIVFOption>(ptr);
            res = std::make_shared<IndexIVF>(inde...
```

[↑ Back to docs](index_base_impl_cpp_docs.md)


## J

### `json`

```

nlohmann::json IndexBase::Serialize() const {
    nlohmann::json res;
```

[↑ Back to docs](index_base_impl_cpp_docs.md)


## K

### `KIND`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](index_base_impl_cpp_docs.md)


## L

### `LICENSE`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](index_base_impl_cpp_docs.md)

### `LSGConfig`

```
            size_t block_size = ReadBufAdv<size_t>(ptr);
            std::optional<LSGConfig> lsg_config = std::nullopt;
            if (ReadBufAdv<bo...
```

[↑ Back to docs](index_base_impl_cpp_docs.md)

### `License`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](index_base_impl_cpp_docs.md)

### `Licensed`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](index_base_impl_cpp_docs.md)

### `language`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](index_base_impl_cpp_docs.md)

### `law`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](index_base_impl_cpp_docs.md)

### `length`

```
    size += sizeof(int32_t);
    size += index_name_->length();
    size += sizeof(int32_t);
```

[↑ Back to docs](index_base_impl_cpp_docs.md)

### `licenses`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](index_base_impl_cpp_docs.md)

### `limitations`

```
// See the License for the specific language governing permissions and
// limitations under the License.

```

[↑ Back to docs](index_base_impl_cpp_docs.md)

### `lsg_config`

```
            size_t block_size = ReadBufAdv<size_t>(ptr);
            std::optional<LSGConfig> lsg_config = std::nullopt;
            if (ReadBufAdv<bo...
```

[↑ Back to docs](index_base_impl_cpp_docs.md)

### `lsg_config_json`

```
            std::optional<LSGConfig> lsg_config = std::nullopt;
            if (std::string lsg_config_json; doc["lsg_config"].get<std::string>(lsg_co...
```

[↑ Back to docs](index_base_impl_cpp_docs.md)


## M

### `MetricType`

```

std::string MetricTypeToString(MetricType metric_type) {
    switch (metric_type) {
```

[↑ Back to docs](index_base_impl_cpp_docs.md)

### `MetricTypeToString`

```

std::string MetricTypeToString(MetricType metric_type) {
    switch (metric_type) {
```

[↑ Back to docs](index_base_impl_cpp_docs.md)

### `make_shared`

```
    std::vector<std::string> column_names;
    std::shared_ptr<std::string> index_name = std::make_shared<std::string>(ReadBufAdv<std::string>(ptr));
...
```

[↑ Back to docs](index_base_impl_cpp_docs.md)

### `maxbytes`

```

std::shared_ptr<IndexBase> IndexBase::ReadAdv(const char *&ptr, int32_t maxbytes) {
    const char *const ptr_end = ptr + maxbytes;
```

[↑ Back to docs](index_base_impl_cpp_docs.md)

### `may`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](index_base_impl_cpp_docs.md)

### `method`

```
        case IndexType::kInvalid: {
            UnrecoverableError("Error index method while reading");
        }
```

[↑ Back to docs](index_base_impl_cpp_docs.md)

### `metric_type`

```

std::string MetricTypeToString(MetricType metric_type) {
    switch (metric_type) {
```

[↑ Back to docs](index_base_impl_cpp_docs.md)

### `module`

```

module infinity_core:index_base.impl;

```

[↑ Back to docs](index_base_impl_cpp_docs.md)

### `move`

```
        case IndexType::kSecondary: {
            res = std::make_shared<IndexSecondary>(index_name, index_comment, file_name, std::move(column_names)...
```

[↑ Back to docs](index_base_impl_cpp_docs.md)


## N

### `Not`

```
        default: {
            Status status = Status::NotSupport("Not implemented");
            RecoverableError(status);
```

[↑ Back to docs](index_base_impl_cpp_docs.md)

### `NotSupport`

```
        default: {
            Status status = Status::NotSupport("Not implemented");
            RecoverableError(status);
```

[↑ Back to docs](index_base_impl_cpp_docs.md)

### `name`

```

namespace infinity {

```

[↑ Back to docs](index_base_impl_cpp_docs.md)

### `namespace`

```

namespace infinity {

```

[↑ Back to docs](index_base_impl_cpp_docs.md)

### `nlohmann`

```

nlohmann::json IndexBase::Serialize() const {
    nlohmann::json res;
```

[↑ Back to docs](index_base_impl_cpp_docs.md)

### `not`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](index_base_impl_cpp_docs.md)

### `nullopt`

```
            size_t block_size = ReadBufAdv<size_t>(ptr);
            std::optional<LSGConfig> lsg_config = std::nullopt;
            if (ReadBufAdv<bo...
```

[↑ Back to docs](index_base_impl_cpp_docs.md)

### `nullptr`

```
    }
    std::shared_ptr<IndexBase> res = nullptr;
    switch (index_type) {
```

[↑ Back to docs](index_base_impl_cpp_docs.md)

### `num_parts`

```
            size_t num_pq_chunks = ReadBufAdv<size_t>(ptr);
            size_t num_parts = ReadBufAdv<size_t>(ptr);
            res = std::make_shared...
```

[↑ Back to docs](index_base_impl_cpp_docs.md)

### `num_pq_chunks`

```
            size_t L = ReadBufAdv<size_t>(ptr);
            size_t num_pq_chunks = ReadBufAdv<size_t>(ptr);
            size_t num_parts = ReadBufAdv<...
```

[↑ Back to docs](index_base_impl_cpp_docs.md)


## O

### `obtain`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](index_base_impl_cpp_docs.md)

### `operator`

```

bool IndexBase::operator==(const IndexBase &other) const { return index_type_ == other.index_type_ && column_names_ == other.column_names_; }

```

[↑ Back to docs](index_base_impl_cpp_docs.md)

### `optional`

```
            size_t block_size = ReadBufAdv<size_t>(ptr);
            std::optional<LSGConfig> lsg_config = std::nullopt;
            if (ReadBufAdv<bo...
```

[↑ Back to docs](index_base_impl_cpp_docs.md)

### `optionflag_t`

```
            u8 flag = ReadBufAdv<u8>(ptr);
            res = std::make_shared<IndexFullText>(index_name, index_comment, file_name, column_names, analy...
```

[↑ Back to docs](index_base_impl_cpp_docs.md)

### `org`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](index_base_impl_cpp_docs.md)

### `other`

```

bool IndexBase::operator==(const IndexBase &other) const { return index_type_ == other.index_type_ && column_names_ == other.column_names_; }

```

[↑ Back to docs](index_base_impl_cpp_docs.md)

### `out`

```
    if (maxbytes <= 0) {
        UnrecoverableError("ptr goes out of range when reading IndexBase");
    }
```

[↑ Back to docs](index_base_impl_cpp_docs.md)


## P

### `padded_string`

```
std::shared_ptr<IndexBase> IndexBase::Deserialize(std::string_view index_def_str) {
    simdjson::padded_string index_def_json(index_def_str);
    sim...
```

[↑ Back to docs](index_base_impl_cpp_docs.md)

### `parser`

```
    simdjson::padded_string index_def_json(index_def_str);
    simdjson::parser parser;
    simdjson::document doc = parser.iterate(index_def_json);
```

[↑ Back to docs](index_base_impl_cpp_docs.md)

### `permissions`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](index_base_impl_cpp_docs.md)

### `pq_subspace_bits`

```
            u32 residual_pq_subspace_num = ReadBufAdv<u32>(ptr);
            u32 residual_pq_subspace_bits = ReadBufAdv<u32>(ptr);
            res = s...
```

[↑ Back to docs](index_base_impl_cpp_docs.md)

### `pq_subspace_num`

```
        case IndexType::kEMVB: {
            u32 residual_pq_subspace_num = ReadBufAdv<u32>(ptr);
            u32 residual_pq_subspace_bits = ReadBufA...
```

[↑ Back to docs](index_base_impl_cpp_docs.md)

### `ptr`

```

void IndexBase::WriteAdv(char *&ptr) const {
    WriteBufAdv(ptr, index_type_);
```

[↑ Back to docs](index_base_impl_cpp_docs.md)

### `ptr_end`

```
std::shared_ptr<IndexBase> IndexBase::ReadAdv(const char *&ptr, int32_t maxbytes) {
    const char *const ptr_end = ptr + maxbytes;
    if (maxbytes <...
```

[↑ Back to docs](index_base_impl_cpp_docs.md)


## R

### `ReadAdv`

```

std::shared_ptr<IndexBase> IndexBase::ReadAdv(const char *&ptr, int32_t maxbytes) {
    const char *const ptr_end = ptr + maxbytes;
```

[↑ Back to docs](index_base_impl_cpp_docs.md)

### `ReadBufAdv`

```
    }
    IndexType index_type = ReadBufAdv<IndexType>(ptr);
    std::vector<std::string> column_names;
```

[↑ Back to docs](index_base_impl_cpp_docs.md)

### `RecoverableError`

```
            Status status = Status::NotSupport("Not implemented");
            RecoverableError(status);
        }
```

[↑ Back to docs](index_base_impl_cpp_docs.md)

### `range`

```
    if (maxbytes <= 0) {
        UnrecoverableError("ptr goes out of range when reading IndexBase");
    }
```

[↑ Back to docs](index_base_impl_cpp_docs.md)

### `raw_json`

```
        case IndexType::kIVF: {
            const auto ivf_option = IndexIVF::DeserializeIndexIVFOption(doc["ivf_option"].raw_json());
            res...
```

[↑ Back to docs](index_base_impl_cpp_docs.md)

### `reading`

```
    if (maxbytes <= 0) {
        UnrecoverableError("ptr goes out of range when reading IndexBase");
    }
```

[↑ Back to docs](index_base_impl_cpp_docs.md)

### `required`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](index_base_impl_cpp_docs.md)

### `res`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](index_base_impl_cpp_docs.md)

### `reserved`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](index_base_impl_cpp_docs.md)

### `residual_pq_subspace_bits`

```
            u32 residual_pq_subspace_num = ReadBufAdv<u32>(ptr);
            u32 residual_pq_subspace_bits = ReadBufAdv<u32>(ptr);
            res = s...
```

[↑ Back to docs](index_base_impl_cpp_docs.md)

### `residual_pq_subspace_num`

```
        case IndexType::kEMVB: {
            u32 residual_pq_subspace_num = ReadBufAdv<u32>(ptr);
            u32 residual_pq_subspace_bits = ReadBufA...
```

[↑ Back to docs](index_base_impl_cpp_docs.md)

### `return`

```
        case MetricType::kMetricCosine: {
            return "cosine";
        }
```

[↑ Back to docs](index_base_impl_cpp_docs.md)

### `rights`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](index_base_impl_cpp_docs.md)


## S

### `SUCCESS`

```
    std::shared_ptr<std::string> index_comment;
    if (std::string index_comment_json; doc["index_comment"].get<std::string>(index_comment_json) == s...
```

[↑ Back to docs](index_base_impl_cpp_docs.md)

### `See`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](index_base_impl_cpp_docs.md)

### `Serialize`

```

nlohmann::json IndexBase::Serialize() const {
    nlohmann::json res;
```

[↑ Back to docs](index_base_impl_cpp_docs.md)

### `Status`

```
        default: {
            Status status = Status::NotSupport("Not implemented");
            RecoverableError(status);
```

[↑ Back to docs](index_base_impl_cpp_docs.md)

### `StringToDiskAnnEncodeType`

```
            MetricType metric_type = StringToMetricType(doc["metric_type"].get<std::string>());
            DiskAnnEncodeType encode_type = StringToDi...
```

[↑ Back to docs](index_base_impl_cpp_docs.md)

### `StringToHnswBuildType`

```
            if (std::string build_type_json; doc["build_type"].get<std::string>(build_type_json) == simdjson::SUCCESS) {
                build_type = ...
```

[↑ Back to docs](index_base_impl_cpp_docs.md)

### `StringToHnswEncodeType`

```
            MetricType metric_type = StringToMetricType(doc["metric_type"].get<std::string>());
            HnswEncodeType encode_type = StringToHnswE...
```

[↑ Back to docs](index_base_impl_cpp_docs.md)

### `StringToIndexType`

```
    std::string index_type_name = doc["index_type"].get<std::string>();
    IndexType index_type = IndexInfo::StringToIndexType(index_type_name);
    ...
```

[↑ Back to docs](index_base_impl_cpp_docs.md)

### `StringToMetricType`

```

MetricType StringToMetricType(const std::string &str) {
    if (str == "cos" or str == "cosine") {
```

[↑ Back to docs](index_base_impl_cpp_docs.md)

### `serialize`

```

import serialize;
import create_index_info;
```

[↑ Back to docs](index_base_impl_cpp_docs.md)

### `shared_ptr`

```

std::shared_ptr<IndexBase> IndexBase::ReadAdv(const char *&ptr, int32_t maxbytes) {
    const char *const ptr_end = ptr + maxbytes;
```

[↑ Back to docs](index_base_impl_cpp_docs.md)

### `simdjson`

```
std::shared_ptr<IndexBase> IndexBase::Deserialize(std::string_view index_def_str) {
    simdjson::padded_string index_def_json(index_def_str);
    sim...
```

[↑ Back to docs](index_base_impl_cpp_docs.md)

### `size`

```
int32_t IndexBase::GetSizeInBytes() const {
    int32_t size = 0;
    size += sizeof(index_type_);
```

[↑ Back to docs](index_base_impl_cpp_docs.md)

### `size_t`

```
            HnswBuildType build_type = ReadBufAdv<HnswBuildType>(ptr);
            size_t M = ReadBufAdv<size_t>(ptr);
            size_t ef_construct...
```

[↑ Back to docs](index_base_impl_cpp_docs.md)

### `sizeof`

```
    int32_t size = 0;
    size += sizeof(index_type_);
    size += sizeof(int32_t);
```

[↑ Back to docs](index_base_impl_cpp_docs.md)

### `software`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](index_base_impl_cpp_docs.md)

### `specific`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](index_base_impl_cpp_docs.md)

### `static_cast`

```
    WriteBufAdv(ptr, file_name_);
    WriteBufAdv(ptr, static_cast<int32_t>(column_names_.size()));
    for (const std::string &column_name : column_n...
```

[↑ Back to docs](index_base_impl_cpp_docs.md)

### `status`

```
        default: {
            Status status = Status::NotSupport("Not implemented");
            RecoverableError(status);
```

[↑ Back to docs](index_base_impl_cpp_docs.md)

### `std`

```

import std.compat;

```

[↑ Back to docs](index_base_impl_cpp_docs.md)

### `str`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](index_base_impl_cpp_docs.md)

### `string`

```

std::string MetricTypeToString(MetricType metric_type) {
    switch (metric_type) {
```

[↑ Back to docs](index_base_impl_cpp_docs.md)

### `string_view`

```

std::shared_ptr<IndexBase> IndexBase::Deserialize(std::string_view index_def_str) {
    simdjson::padded_string index_def_json(index_def_str);
```

[↑ Back to docs](index_base_impl_cpp_docs.md)

### `stringstream`

```
std::string IndexBase::ToString() const {
    std::stringstream ss;
    ss << "IndexBase: " << IndexInfo::IndexTypeToString(index_type_) << ", name: "...
```

[↑ Back to docs](index_base_impl_cpp_docs.md)

### `switch`

```
std::string MetricTypeToString(MetricType metric_type) {
    switch (metric_type) {
        case MetricType::kMetricCosine: {
```

[↑ Back to docs](index_base_impl_cpp_docs.md)


## T

### `ToString`

```

std::string MetricTypeToString(MetricType metric_type) {
    switch (metric_type) {
```

[↑ Back to docs](index_base_impl_cpp_docs.md)

### `the`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](index_base_impl_cpp_docs.md)

### `this`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](index_base_impl_cpp_docs.md)

### `true`

```
        if (column_names_[i] == column_name) {
            return true;
        }
```

[↑ Back to docs](index_base_impl_cpp_docs.md)


## U

### `Unless`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](index_base_impl_cpp_docs.md)

### `UnrecoverableError`

```
    if (maxbytes <= 0) {
        UnrecoverableError("ptr goes out of range when reading IndexBase");
    }
```

[↑ Back to docs](index_base_impl_cpp_docs.md)

### `u32`

```
        case IndexType::kEMVB: {
            u32 residual_pq_subspace_num = ReadBufAdv<u32>(ptr);
            u32 residual_pq_subspace_bits = ReadBufA...
```

[↑ Back to docs](index_base_impl_cpp_docs.md)

### `under`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](index_base_impl_cpp_docs.md)

### `use`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](index_base_impl_cpp_docs.md)


## V

### `Version`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](index_base_impl_cpp_docs.md)

### `vector`

```
    IndexType index_type = ReadBufAdv<IndexType>(ptr);
    std::vector<std::string> column_names;
    std::shared_ptr<std::string> index_name = std::m...
```

[↑ Back to docs](index_base_impl_cpp_docs.md)

### `void`

```

void IndexBase::WriteAdv(char *&ptr) const {
    WriteBufAdv(ptr, index_type_);
```

[↑ Back to docs](index_base_impl_cpp_docs.md)


## W

### `WARRANTIES`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](index_base_impl_cpp_docs.md)

### `WITHOUT`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](index_base_impl_cpp_docs.md)

### `WriteAdv`

```

void IndexBase::WriteAdv(char *&ptr) const {
    WriteBufAdv(ptr, index_type_);
```

[↑ Back to docs](index_base_impl_cpp_docs.md)

### `WriteBufAdv`

```
void IndexBase::WriteAdv(char *&ptr) const {
    WriteBufAdv(ptr, index_type_);
    WriteBufAdv(ptr, *index_name_);
```

[↑ Back to docs](index_base_impl_cpp_docs.md)

### `when`

```
    if (maxbytes <= 0) {
        UnrecoverableError("ptr goes out of range when reading IndexBase");
    }
```

[↑ Back to docs](index_base_impl_cpp_docs.md)

### `while`

```
        case IndexType::kInvalid: {
            UnrecoverableError("Error index method while reading");
        }
```

[↑ Back to docs](index_base_impl_cpp_docs.md)

### `with`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](index_base_impl_cpp_docs.md)

### `writing`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](index_base_impl_cpp_docs.md)

### `www`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](index_base_impl_cpp_docs.md)


## Y

### `You`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](index_base_impl_cpp_docs.md)

### `you`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](index_base_impl_cpp_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
