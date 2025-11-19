# Keywords Index: index_diskann_impl.cpp

**Source:** `src/storage/definition/index_diskann_impl.cpp`
**Total Keywords:** 172

---


## A

### `ANY`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](index_diskann_impl_cpp_docs.md)

### `All`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](index_diskann_impl_cpp_docs.md)

### `Apache`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](index_diskann_impl_cpp_docs.md)

### `Attempt`

```
        Status status = Status::InvalidIndexDefinition(
            fmt::format("Attempt to create DsikAnn index on column: {}, data type: {}.", colum...
```

[↑ Back to docs](index_diskann_impl_cpp_docs.md)

### `agreed`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](index_diskann_impl_cpp_docs.md)

### `and`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](index_diskann_impl_cpp_docs.md)

### `apache`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](index_diskann_impl_cpp_docs.md)

### `applicable`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](index_diskann_impl_cpp_docs.md)

### `auto`

```

    for (const auto &param : index_param_list) {
        if (param->param_name_ == "metric") {
```

[↑ Back to docs](index_diskann_impl_cpp_docs.md)


## B

### `BASIS`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](index_diskann_impl_cpp_docs.md)

### `BaseTableRef`

```

void IndexDiskAnn::ValidateColumnDataType(const std::shared_ptr<BaseTableRef> &base_table_ref, const std::string &column_name) {
    auto &column_nam...
```

[↑ Back to docs](index_diskann_impl_cpp_docs.md)

### `BuildOtherParamsString`

```

std::string IndexDiskAnn::BuildOtherParamsString() const {
    std::stringstream ss;
```

[↑ Back to docs](index_diskann_impl_cpp_docs.md)

### `base_table_ref`

```

void IndexDiskAnn::ValidateColumnDataType(const std::shared_ptr<BaseTableRef> &base_table_ref, const std::string &column_name) {
    auto &column_nam...
```

[↑ Back to docs](index_diskann_impl_cpp_docs.md)

### `begin`

```
    auto &column_types_vector = *(base_table_ref->column_types_);
    size_t column_id = std::find(column_names_vector.begin(), column_names_vector.en...
```

[↑ Back to docs](index_diskann_impl_cpp_docs.md)

### `bool`

```

bool IndexDiskAnn::operator==(const IndexDiskAnn &other) const {
    if (this->index_type_ != other.index_type_ || this->file_name_ != other.file_nam...
```

[↑ Back to docs](index_diskann_impl_cpp_docs.md)


## C

### `CONDITIONS`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](index_diskann_impl_cpp_docs.md)

### `ColumnNotExist`

```
    if (column_id == column_names_vector.size()) {
        Status status = Status::ColumnNotExist(column_name);
        RecoverableError(status);
```

[↑ Back to docs](index_diskann_impl_cpp_docs.md)

### `Copyright`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](index_diskann_impl_cpp_docs.md)

### `case`

```
    switch (encode_type) {
        case DiskAnnEncodeType::kPlain:
            return "plain";
```

[↑ Back to docs](index_diskann_impl_cpp_docs.md)

### `char`

```

void IndexDiskAnn::WriteAdv(char *&ptr) const {
    IndexBase::WriteAdv(ptr);
```

[↑ Back to docs](index_diskann_impl_cpp_docs.md)

### `column`

```
                                              const std::string &file_name,
                                              std::vector<std::string> col...
```

[↑ Back to docs](index_diskann_impl_cpp_docs.md)

### `column_id`

```
    auto &column_types_vector = *(base_table_ref->column_types_);
    size_t column_id = std::find(column_names_vector.begin(), column_names_vector.en...
```

[↑ Back to docs](index_diskann_impl_cpp_docs.md)

### `column_name`

```
                                              const std::string &file_name,
                                              std::vector<std::string> col...
```

[↑ Back to docs](index_diskann_impl_cpp_docs.md)

### `column_names`

```
                                              const std::string &file_name,
                                              std::vector<std::string> col...
```

[↑ Back to docs](index_diskann_impl_cpp_docs.md)

### `column_names_`

```
bool IndexDiskAnn::operator==(const IndexDiskAnn &other) const {
    if (this->index_type_ != other.index_type_ || this->file_name_ != other.file_name...
```

[↑ Back to docs](index_diskann_impl_cpp_docs.md)

### `column_names_vector`

```
void IndexDiskAnn::ValidateColumnDataType(const std::shared_ptr<BaseTableRef> &base_table_ref, const std::string &column_name) {
    auto &column_name...
```

[↑ Back to docs](index_diskann_impl_cpp_docs.md)

### `column_types_`

```
    auto &column_names_vector = *(base_table_ref->column_names_);
    auto &column_types_vector = *(base_table_ref->column_types_);
    size_t column_...
```

[↑ Back to docs](index_diskann_impl_cpp_docs.md)

### `column_types_vector`

```
    auto &column_names_vector = *(base_table_ref->column_names_);
    auto &column_types_vector = *(base_table_ref->column_types_);
    size_t column_...
```

[↑ Back to docs](index_diskann_impl_cpp_docs.md)

### `compliance`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](index_diskann_impl_cpp_docs.md)

### `const`

```

DiskAnnEncodeType StringToDiskAnnEncodeType(const std::string &str) {
    if (str == "plain") {
```

[↑ Back to docs](index_diskann_impl_cpp_docs.md)

### `copy`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](index_diskann_impl_cpp_docs.md)

### `create`

```
        Status status = Status::InvalidIndexDefinition(
            fmt::format("Attempt to create DsikAnn index on column: {}, data type: {}.", colum...
```

[↑ Back to docs](index_diskann_impl_cpp_docs.md)


## D

### `DISKANN_L`

```
    size_t R = DISKANN_R;
    size_t L = DISKANN_L;
    size_t num_pq_chunks = DISKANN_NUM_PQ_CHUNKS;
```

[↑ Back to docs](index_diskann_impl_cpp_docs.md)

### `DISKANN_NUM_PARTS`

```
    size_t num_pq_chunks = DISKANN_NUM_PQ_CHUNKS;
    size_t num_parts = DISKANN_NUM_PARTS;

```

[↑ Back to docs](index_diskann_impl_cpp_docs.md)

### `DISKANN_NUM_PQ_CHUNKS`

```
    size_t L = DISKANN_L;
    size_t num_pq_chunks = DISKANN_NUM_PQ_CHUNKS;
    size_t num_parts = DISKANN_NUM_PARTS;
```

[↑ Back to docs](index_diskann_impl_cpp_docs.md)

### `DISKANN_R`

```
                                              const std::vector<InitParameter *> &index_param_list) {
    size_t R = DISKANN_R;
    size_t L = DISKANN...
```

[↑ Back to docs](index_diskann_impl_cpp_docs.md)

### `DiskAnnEncodeType`

```

std::string DiskAnnEncodeTypeToString(DiskAnnEncodeType encode_type) {
    switch (encode_type) {
```

[↑ Back to docs](index_diskann_impl_cpp_docs.md)

### `DiskAnnEncodeTypeToString`

```

std::string DiskAnnEncodeTypeToString(DiskAnnEncodeType encode_type) {
    switch (encode_type) {
```

[↑ Back to docs](index_diskann_impl_cpp_docs.md)

### `DsikAnn`

```
        Status status = Status::InvalidIndexDefinition(
            fmt::format("Attempt to create DsikAnn index on column: {}, data type: {}.", colum...
```

[↑ Back to docs](index_diskann_impl_cpp_docs.md)

### `data`

```
        RecoverableError(status);
    } else if (auto &data_type = column_types_vector[column_id]; data_type->type() != LogicalType::kEmbedding) {
   ...
```

[↑ Back to docs](index_diskann_impl_cpp_docs.md)

### `data_type`

```
        RecoverableError(status);
    } else if (auto &data_type = column_types_vector[column_id]; data_type->type() != LogicalType::kEmbedding) {
   ...
```

[↑ Back to docs](index_diskann_impl_cpp_docs.md)

### `default`

```
import :infinity_exception;
import :default_values;
import :index_base;
```

[↑ Back to docs](index_diskann_impl_cpp_docs.md)

### `default_values`

```
import :infinity_exception;
import :default_values;
import :index_base;
```

[↑ Back to docs](index_diskann_impl_cpp_docs.md)

### `distributed`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](index_diskann_impl_cpp_docs.md)


## E

### `Encode`

```

std::string DiskAnnEncodeTypeToString(DiskAnnEncodeType encode_type) {
    switch (encode_type) {
```

[↑ Back to docs](index_diskann_impl_cpp_docs.md)

### `either`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](index_diskann_impl_cpp_docs.md)

### `else`

```
        return DiskAnnEncodeType::kPlain;
    } else {
        return DiskAnnEncodeType::kInvalid;
```

[↑ Back to docs](index_diskann_impl_cpp_docs.md)

### `encode`

```

std::string DiskAnnEncodeTypeToString(DiskAnnEncodeType encode_type) {
    switch (encode_type) {
```

[↑ Back to docs](index_diskann_impl_cpp_docs.md)

### `encode_type`

```

std::string DiskAnnEncodeTypeToString(DiskAnnEncodeType encode_type) {
    switch (encode_type) {
```

[↑ Back to docs](index_diskann_impl_cpp_docs.md)

### `encode_type_`

```
    }
    return metric_type_ == other.metric_type_ && encode_type_ == other.encode_type_ && R_ == other.R_ && L_ == other.L_ &&
           num_pq_chu...
```

[↑ Back to docs](index_diskann_impl_cpp_docs.md)

### `end`

```
    auto &column_types_vector = *(base_table_ref->column_types_);
    size_t column_id = std::find(column_names_vector.begin(), column_names_vector.en...
```

[↑ Back to docs](index_diskann_impl_cpp_docs.md)

### `except`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](index_diskann_impl_cpp_docs.md)

### `express`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](index_diskann_impl_cpp_docs.md)


## F

### `false`

```
    if (this->index_type_ != other.index_type_ || this->file_name_ != other.file_name_ || this->column_names_ != other.column_names_) {
        return...
```

[↑ Back to docs](index_diskann_impl_cpp_docs.md)

### `file`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](index_diskann_impl_cpp_docs.md)

### `file_name`

```
                                              std::shared_ptr<std::string> index_comment,
                                              const std::str...
```

[↑ Back to docs](index_diskann_impl_cpp_docs.md)

### `file_name_`

```
bool IndexDiskAnn::operator==(const IndexDiskAnn &other) const {
    if (this->index_type_ != other.index_type_ || this->file_name_ != other.file_name...
```

[↑ Back to docs](index_diskann_impl_cpp_docs.md)

### `find`

```
    auto &column_types_vector = *(base_table_ref->column_types_);
    size_t column_id = std::find(column_names_vector.begin(), column_names_vector.en...
```

[↑ Back to docs](index_diskann_impl_cpp_docs.md)

### `fmt`

```
        Status status = Status::InvalidIndexDefinition(
            fmt::format("Attempt to create DsikAnn index on column: {}, data type: {}.", colum...
```

[↑ Back to docs](index_diskann_impl_cpp_docs.md)

### `for`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](index_diskann_impl_cpp_docs.md)

### `format`

```
        Status status = Status::InvalidIndexDefinition(
            fmt::format("Attempt to create DsikAnn index on column: {}, data type: {}.", colum...
```

[↑ Back to docs](index_diskann_impl_cpp_docs.md)


## G

### `GetSizeInBytes`

```

i32 IndexDiskAnn::GetSizeInBytes() const {
    size_t size = IndexBase::GetSizeInBytes();
```

[↑ Back to docs](index_diskann_impl_cpp_docs.md)

### `governing`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](index_diskann_impl_cpp_docs.md)


## H

### `https`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](index_diskann_impl_cpp_docs.md)


## I

### `Inc`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](index_diskann_impl_cpp_docs.md)

### `IndexBase`

```

std::shared_ptr<IndexBase> IndexDiskAnn::Make(std::shared_ptr<std::string> index_name,
                                              std::shared_ptr<...
```

[↑ Back to docs](index_diskann_impl_cpp_docs.md)

### `IndexDiskAnn`

```

std::shared_ptr<IndexBase> IndexDiskAnn::Make(std::shared_ptr<std::string> index_name,
                                              std::shared_ptr<...
```

[↑ Back to docs](index_diskann_impl_cpp_docs.md)

### `InfiniFlow`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](index_diskann_impl_cpp_docs.md)

### `InitParameter`

```
                                              std::vector<std::string> column_names,
                                              const std::vector<I...
```

[↑ Back to docs](index_diskann_impl_cpp_docs.md)

### `InvalidIndexDefinition`

```
    } else if (auto &data_type = column_types_vector[column_id]; data_type->type() != LogicalType::kEmbedding) {
        Status status = Status::Inval...
```

[↑ Back to docs](index_diskann_impl_cpp_docs.md)

### `InvalidIndexParam`

```
        } else {
            Status status = Status::InvalidIndexParam(param->param_name_);
            RecoverableError(status);
```

[↑ Back to docs](index_diskann_impl_cpp_docs.md)

### `i32`

```

i32 IndexDiskAnn::GetSizeInBytes() const {
    size_t size = IndexBase::GetSizeInBytes();
```

[↑ Back to docs](index_diskann_impl_cpp_docs.md)

### `impl`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](index_diskann_impl_cpp_docs.md)

### `implied`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](index_diskann_impl_cpp_docs.md)

### `import`

```

import :index_diskann;
import :status;
```

[↑ Back to docs](index_diskann_impl_cpp_docs.md)

### `index`

```

module infinity_core:index_diskann.impl;

```

[↑ Back to docs](index_diskann_impl_cpp_docs.md)

### `index_base`

```
import :status;
import :index_base;
import :infinity_exception;
```

[↑ Back to docs](index_diskann_impl_cpp_docs.md)

### `index_comment`

```
std::shared_ptr<IndexBase> IndexDiskAnn::Make(std::shared_ptr<std::string> index_name,
                                              std::shared_ptr<s...
```

[↑ Back to docs](index_diskann_impl_cpp_docs.md)

### `index_diskann`

```

module infinity_core:index_diskann.impl;

```

[↑ Back to docs](index_diskann_impl_cpp_docs.md)

### `index_name`

```

std::shared_ptr<IndexBase> IndexDiskAnn::Make(std::shared_ptr<std::string> index_name,
                                              std::shared_ptr<...
```

[↑ Back to docs](index_diskann_impl_cpp_docs.md)

### `index_param_list`

```
                                              std::vector<std::string> column_names,
                                              const std::vector<I...
```

[↑ Back to docs](index_diskann_impl_cpp_docs.md)

### `index_type_`

```
bool IndexDiskAnn::operator==(const IndexDiskAnn &other) const {
    if (this->index_type_ != other.index_type_ || this->file_name_ != other.file_name...
```

[↑ Back to docs](index_diskann_impl_cpp_docs.md)

### `infinity`

```

module infinity_core:index_diskann.impl;

```

[↑ Back to docs](index_diskann_impl_cpp_docs.md)

### `infinity_core`

```

module infinity_core:index_diskann.impl;

```

[↑ Back to docs](index_diskann_impl_cpp_docs.md)

### `infinity_exception`

```
import :index_base;
import :infinity_exception;
import :default_values;
```

[↑ Back to docs](index_diskann_impl_cpp_docs.md)

### `invalid`

```
        default:
            return "invalid";
    }
```

[↑ Back to docs](index_diskann_impl_cpp_docs.md)


## J

### `json`

```

nlohmann::json IndexDiskAnn::Serialize() const {
    nlohmann::json res = IndexBase::Serialize();
```

[↑ Back to docs](index_diskann_impl_cpp_docs.md)


## K

### `KIND`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](index_diskann_impl_cpp_docs.md)


## L

### `LICENSE`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](index_diskann_impl_cpp_docs.md)

### `License`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](index_diskann_impl_cpp_docs.md)

### `Licensed`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](index_diskann_impl_cpp_docs.md)

### `LogicalType`

```
        RecoverableError(status);
    } else if (auto &data_type = column_types_vector[column_id]; data_type->type() != LogicalType::kEmbedding) {
   ...
```

[↑ Back to docs](index_diskann_impl_cpp_docs.md)

### `language`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](index_diskann_impl_cpp_docs.md)

### `law`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](index_diskann_impl_cpp_docs.md)

### `licenses`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](index_diskann_impl_cpp_docs.md)

### `limitations`

```
// See the License for the specific language governing permissions and
// limitations under the License.

```

[↑ Back to docs](index_diskann_impl_cpp_docs.md)

### `logical_type`

```

import logical_type;
import statement_common;
```

[↑ Back to docs](index_diskann_impl_cpp_docs.md)


## M

### `Make`

```

std::shared_ptr<IndexBase> IndexDiskAnn::Make(std::shared_ptr<std::string> index_name,
                                              std::shared_ptr<...
```

[↑ Back to docs](index_diskann_impl_cpp_docs.md)

### `Metric`

```
    DiskAnnEncodeType encode_type = DiskAnnEncodeType::kPlain;
    MetricType metric_type = MetricType::kInvalid;

```

[↑ Back to docs](index_diskann_impl_cpp_docs.md)

### `MetricType`

```
    DiskAnnEncodeType encode_type = DiskAnnEncodeType::kPlain;
    MetricType metric_type = MetricType::kInvalid;

```

[↑ Back to docs](index_diskann_impl_cpp_docs.md)

### `MetricTypeToString`

```
    std::stringstream ss;
    ss << IndexBase::ToString() << ", " << MetricTypeToString(metric_type_) << ", " << R_ << ", " << L_ << ", " << num_pq_ch...
```

[↑ Back to docs](index_diskann_impl_cpp_docs.md)

### `make_shared`

```

    return std::make_shared<
        IndexDiskAnn>(index_name, index_comment, file_name, std::move(column_names), metric_type, encode_type, R, L, num...
```

[↑ Back to docs](index_diskann_impl_cpp_docs.md)

### `may`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](index_diskann_impl_cpp_docs.md)

### `metric`

```
    DiskAnnEncodeType encode_type = DiskAnnEncodeType::kPlain;
    MetricType metric_type = MetricType::kInvalid;

```

[↑ Back to docs](index_diskann_impl_cpp_docs.md)

### `metric_type`

```
    DiskAnnEncodeType encode_type = DiskAnnEncodeType::kPlain;
    MetricType metric_type = MetricType::kInvalid;

```

[↑ Back to docs](index_diskann_impl_cpp_docs.md)

### `metric_type_`

```
    }
    return metric_type_ == other.metric_type_ && encode_type_ == other.encode_type_ && R_ == other.R_ && L_ == other.L_ &&
           num_pq_chu...
```

[↑ Back to docs](index_diskann_impl_cpp_docs.md)

### `module`

```

module infinity_core:index_diskann.impl;

```

[↑ Back to docs](index_diskann_impl_cpp_docs.md)

### `move`

```
    return std::make_shared<
        IndexDiskAnn>(index_name, index_comment, file_name, std::move(column_names), metric_type, encode_type, R, L, num_...
```

[↑ Back to docs](index_diskann_impl_cpp_docs.md)


## N

### `namespace`

```

namespace infinity {

```

[↑ Back to docs](index_diskann_impl_cpp_docs.md)

### `nlohmann`

```

nlohmann::json IndexDiskAnn::Serialize() const {
    nlohmann::json res = IndexBase::Serialize();
```

[↑ Back to docs](index_diskann_impl_cpp_docs.md)

### `not`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](index_diskann_impl_cpp_docs.md)

### `num_parts`

```
    size_t num_pq_chunks = DISKANN_NUM_PQ_CHUNKS;
    size_t num_parts = DISKANN_NUM_PARTS;

```

[↑ Back to docs](index_diskann_impl_cpp_docs.md)

### `num_parts_`

```
    return metric_type_ == other.metric_type_ && encode_type_ == other.encode_type_ && R_ == other.R_ && L_ == other.L_ &&
           num_pq_chunks_ =...
```

[↑ Back to docs](index_diskann_impl_cpp_docs.md)

### `num_pq_chunks`

```
    size_t L = DISKANN_L;
    size_t num_pq_chunks = DISKANN_NUM_PQ_CHUNKS;
    size_t num_parts = DISKANN_NUM_PARTS;
```

[↑ Back to docs](index_diskann_impl_cpp_docs.md)

### `num_pq_chunks_`

```
    return metric_type_ == other.metric_type_ && encode_type_ == other.encode_type_ && R_ == other.R_ && L_ == other.L_ &&
           num_pq_chunks_ =...
```

[↑ Back to docs](index_diskann_impl_cpp_docs.md)


## O

### `obtain`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](index_diskann_impl_cpp_docs.md)

### `operator`

```

bool IndexDiskAnn::operator==(const IndexDiskAnn &other) const {
    if (this->index_type_ != other.index_type_ || this->file_name_ != other.file_nam...
```

[↑ Back to docs](index_diskann_impl_cpp_docs.md)

### `org`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](index_diskann_impl_cpp_docs.md)

### `other`

```

bool IndexDiskAnn::operator==(const IndexDiskAnn &other) const {
    if (this->index_type_ != other.index_type_ || this->file_name_ != other.file_nam...
```

[↑ Back to docs](index_diskann_impl_cpp_docs.md)


## P

### `param`

```
                                              std::vector<std::string> column_names,
                                              const std::vector<I...
```

[↑ Back to docs](index_diskann_impl_cpp_docs.md)

### `param_name_`

```
    for (const auto &param : index_param_list) {
        if (param->param_name_ == "metric") {
            metric_type = StringToMetricType(param->par...
```

[↑ Back to docs](index_diskann_impl_cpp_docs.md)

### `param_value_`

```
        if (param->param_name_ == "metric") {
            metric_type = StringToMetricType(param->param_value_);
        } else if (param->param_name_...
```

[↑ Back to docs](index_diskann_impl_cpp_docs.md)

### `permissions`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](index_diskann_impl_cpp_docs.md)

### `plain`

```
        case DiskAnnEncodeType::kPlain:
            return "plain";
        default:
```

[↑ Back to docs](index_diskann_impl_cpp_docs.md)

### `ptr`

```

std::shared_ptr<IndexBase> IndexDiskAnn::Make(std::shared_ptr<std::string> index_name,
                                              std::shared_ptr<...
```

[↑ Back to docs](index_diskann_impl_cpp_docs.md)


## R

### `RecoverableError`

```
            Status status = Status::InvalidIndexParam(param->param_name_);
            RecoverableError(status);
        }
```

[↑ Back to docs](index_diskann_impl_cpp_docs.md)

### `required`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](index_diskann_impl_cpp_docs.md)

### `res`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](index_diskann_impl_cpp_docs.md)

### `reserved`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](index_diskann_impl_cpp_docs.md)

### `return`

```
        case DiskAnnEncodeType::kPlain:
            return "plain";
        default:
```

[↑ Back to docs](index_diskann_impl_cpp_docs.md)

### `rights`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](index_diskann_impl_cpp_docs.md)


## S

### `See`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](index_diskann_impl_cpp_docs.md)

### `Serialize`

```

nlohmann::json IndexDiskAnn::Serialize() const {
    nlohmann::json res = IndexBase::Serialize();
```

[↑ Back to docs](index_diskann_impl_cpp_docs.md)

### `Status`

```
        } else {
            Status status = Status::InvalidIndexParam(param->param_name_);
            RecoverableError(status);
```

[↑ Back to docs](index_diskann_impl_cpp_docs.md)

### `StringToDiskAnnEncodeType`

```

DiskAnnEncodeType StringToDiskAnnEncodeType(const std::string &str) {
    if (str == "plain") {
```

[↑ Back to docs](index_diskann_impl_cpp_docs.md)

### `StringToMetricType`

```
        if (param->param_name_ == "metric") {
            metric_type = StringToMetricType(param->param_value_);
        } else if (param->param_name_...
```

[↑ Back to docs](index_diskann_impl_cpp_docs.md)

### `serialize`

```
import statement_common;
import serialize;

```

[↑ Back to docs](index_diskann_impl_cpp_docs.md)

### `shared_ptr`

```

std::shared_ptr<IndexBase> IndexDiskAnn::Make(std::shared_ptr<std::string> index_name,
                                              std::shared_ptr<...
```

[↑ Back to docs](index_diskann_impl_cpp_docs.md)

### `size`

```
                                              const std::vector<InitParameter *> &index_param_list) {
    size_t R = DISKANN_R;
    size_t L = DISKANN...
```

[↑ Back to docs](index_diskann_impl_cpp_docs.md)

### `size_t`

```
                                              const std::vector<InitParameter *> &index_param_list) {
    size_t R = DISKANN_R;
    size_t L = DISKANN...
```

[↑ Back to docs](index_diskann_impl_cpp_docs.md)

### `sizeof`

```
    size_t size = IndexBase::GetSizeInBytes();
    size += sizeof(metric_type_);
    size += sizeof(encode_type_);
```

[↑ Back to docs](index_diskann_impl_cpp_docs.md)

### `software`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](index_diskann_impl_cpp_docs.md)

### `specific`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](index_diskann_impl_cpp_docs.md)

### `statement_common`

```
import logical_type;
import statement_common;
import serialize;
```

[↑ Back to docs](index_diskann_impl_cpp_docs.md)

### `status`

```
import :index_diskann;
import :status;
import :index_base;
```

[↑ Back to docs](index_diskann_impl_cpp_docs.md)

### `std`

```

import std;
import third_party;
```

[↑ Back to docs](index_diskann_impl_cpp_docs.md)

### `stoul`

```
        } else if (param->param_name_ == "r") {
            R = std::stoul(param->param_value_);
        } else if (param->param_name_ == "l") {
```

[↑ Back to docs](index_diskann_impl_cpp_docs.md)

### `str`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](index_diskann_impl_cpp_docs.md)

### `string`

```

std::string DiskAnnEncodeTypeToString(DiskAnnEncodeType encode_type) {
    switch (encode_type) {
```

[↑ Back to docs](index_diskann_impl_cpp_docs.md)

### `stringstream`

```
std::string IndexDiskAnn::ToString() const {
    std::stringstream ss;
    ss << IndexBase::ToString() << ", " << MetricTypeToString(metric_type_) << ...
```

[↑ Back to docs](index_diskann_impl_cpp_docs.md)

### `switch`

```
std::string DiskAnnEncodeTypeToString(DiskAnnEncodeType encode_type) {
    switch (encode_type) {
        case DiskAnnEncodeType::kPlain:
```

[↑ Back to docs](index_diskann_impl_cpp_docs.md)


## T

### `ToString`

```

std::string DiskAnnEncodeTypeToString(DiskAnnEncodeType encode_type) {
    switch (encode_type) {
```

[↑ Back to docs](index_diskann_impl_cpp_docs.md)

### `the`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](index_diskann_impl_cpp_docs.md)

### `third_party`

```
import std;
import third_party;

```

[↑ Back to docs](index_diskann_impl_cpp_docs.md)

### `this`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](index_diskann_impl_cpp_docs.md)

### `type`

```

import logical_type;
import statement_common;
```

[↑ Back to docs](index_diskann_impl_cpp_docs.md)


## U

### `Unless`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](index_diskann_impl_cpp_docs.md)

### `under`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](index_diskann_impl_cpp_docs.md)

### `use`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](index_diskann_impl_cpp_docs.md)


## V

### `ValidateColumnDataType`

```

void IndexDiskAnn::ValidateColumnDataType(const std::shared_ptr<BaseTableRef> &base_table_ref, const std::string &column_name) {
    auto &column_nam...
```

[↑ Back to docs](index_diskann_impl_cpp_docs.md)

### `Version`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](index_diskann_impl_cpp_docs.md)

### `vector`

```
                                              const std::string &file_name,
                                              std::vector<std::string> col...
```

[↑ Back to docs](index_diskann_impl_cpp_docs.md)

### `void`

```

void IndexDiskAnn::WriteAdv(char *&ptr) const {
    IndexBase::WriteAdv(ptr);
```

[↑ Back to docs](index_diskann_impl_cpp_docs.md)


## W

### `WARRANTIES`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](index_diskann_impl_cpp_docs.md)

### `WITHOUT`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](index_diskann_impl_cpp_docs.md)

### `WriteAdv`

```

void IndexDiskAnn::WriteAdv(char *&ptr) const {
    IndexBase::WriteAdv(ptr);
```

[↑ Back to docs](index_diskann_impl_cpp_docs.md)

### `WriteBufAdv`

```
    IndexBase::WriteAdv(ptr);
    WriteBufAdv(ptr, metric_type_);
    WriteBufAdv(ptr, encode_type_);
```

[↑ Back to docs](index_diskann_impl_cpp_docs.md)

### `with`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](index_diskann_impl_cpp_docs.md)

### `writing`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](index_diskann_impl_cpp_docs.md)

### `www`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](index_diskann_impl_cpp_docs.md)


## Y

### `You`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](index_diskann_impl_cpp_docs.md)

### `you`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](index_diskann_impl_cpp_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
