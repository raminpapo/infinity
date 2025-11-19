# Keywords Index: index_full_text_impl.cpp

**Source:** `src/storage/definition/index_full_text_impl.cpp`
**Total Keywords:** 184

---


## A

### `ANY`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](index_full_text_impl_cpp_docs.md)

### `All`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](index_full_text_impl_cpp_docs.md)

### `AnalyzerPool`

```
    }
    auto [analyzer, status] = AnalyzerPool::instance().GetAnalyzer(analyzer_name);
    if (!status.ok()) {
```

[↑ Back to docs](index_full_text_impl_cpp_docs.md)

### `Apache`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](index_full_text_impl_cpp_docs.md)

### `Attempt`

```
        Status status = Status::InvalidIndexDefinition(
            fmt::format("Attempt to create full-text index on column: {}, data type: {}.", col...
```

[↑ Back to docs](index_full_text_impl_cpp_docs.md)

### `agreed`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](index_full_text_impl_cpp_docs.md)

### `analyzer`

```
import :index_defines;
import :analyzer_pool;
import :analyzer;
```

[↑ Back to docs](index_full_text_impl_cpp_docs.md)

### `analyzer_`

```
import :index_defines;
import :analyzer_pool;
import :analyzer;
```

[↑ Back to docs](index_full_text_impl_cpp_docs.md)

### `analyzer_name`

```
                                               const std::vector<InitParameter *> &index_param_list) {
    std::string analyzer_name{};
    optionflag...
```

[↑ Back to docs](index_full_text_impl_cpp_docs.md)

### `analyzer_pool`

```
import :index_defines;
import :analyzer_pool;
import :analyzer;
```

[↑ Back to docs](index_full_text_impl_cpp_docs.md)

### `and`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](index_full_text_impl_cpp_docs.md)

### `apache`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](index_full_text_impl_cpp_docs.md)

### `applicable`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](index_full_text_impl_cpp_docs.md)

### `auto`

```
void ToLowerString(std::string &lower) {
    for (auto &c : lower) {
        c = tolower(c);
```

[↑ Back to docs](index_full_text_impl_cpp_docs.md)


## B

### `BASIS`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](index_full_text_impl_cpp_docs.md)

### `BaseTableRef`

```

void IndexFullText::ValidateColumnDataType(const std::shared_ptr<BaseTableRef> &base_table_ref, const std::string &column_name) {
    auto &column_na...
```

[↑ Back to docs](index_full_text_impl_cpp_docs.md)

### `BuildOtherParamsString`

```

std::string IndexFullText::BuildOtherParamsString() const {
    std::stringstream ss;
```

[↑ Back to docs](index_full_text_impl_cpp_docs.md)

### `base_table_ref`

```
import :infinity_exception;
import :base_table_ref;
import :index_defines;
```

[↑ Back to docs](index_full_text_impl_cpp_docs.md)

### `begin`

```
    auto &column_types_vector = *(base_table_ref->column_types_);
    size_t column_id = std::find(column_names_vector.begin(), column_names_vector.en...
```

[↑ Back to docs](index_full_text_impl_cpp_docs.md)

### `bool`

```

bool IndexFullText::operator==(const IndexFullText &other) const {
    if (this->index_type_ != other.index_type_ || this->file_name_ != other.file_n...
```

[↑ Back to docs](index_full_text_impl_cpp_docs.md)


## C

### `CONDITIONS`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](index_full_text_impl_cpp_docs.md)

### `ColumnNotExist`

```
    if (column_id == column_names_vector.size()) {
        Status status = Status::ColumnNotExist(column_name);
        RecoverableError(status);
```

[↑ Back to docs](index_full_text_impl_cpp_docs.md)

### `Copyright`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](index_full_text_impl_cpp_docs.md)

### `c_str`

```
        } else if (para_name == "flag") {
            flag = std::strtoul(parameter->param_value_.c_str(), nullptr, 10);
        } else if (para_name ...
```

[↑ Back to docs](index_full_text_impl_cpp_docs.md)

### `char`

```

void IndexFullText::WriteAdv(char *&ptr) const {
    IndexBase::WriteAdv(ptr);
```

[↑ Back to docs](index_full_text_impl_cpp_docs.md)

### `column`

```
                                               const std::string &file_name,
                                               std::vector<std::string> c...
```

[↑ Back to docs](index_full_text_impl_cpp_docs.md)

### `column_id`

```
    auto &column_types_vector = *(base_table_ref->column_types_);
    size_t column_id = std::find(column_names_vector.begin(), column_names_vector.en...
```

[↑ Back to docs](index_full_text_impl_cpp_docs.md)

### `column_name`

```
                                               const std::string &file_name,
                                               std::vector<std::string> c...
```

[↑ Back to docs](index_full_text_impl_cpp_docs.md)

### `column_names`

```
                                               const std::string &file_name,
                                               std::vector<std::string> c...
```

[↑ Back to docs](index_full_text_impl_cpp_docs.md)

### `column_names_`

```
bool IndexFullText::operator==(const IndexFullText &other) const {
    if (this->index_type_ != other.index_type_ || this->file_name_ != other.file_na...
```

[↑ Back to docs](index_full_text_impl_cpp_docs.md)

### `column_names_vector`

```
void IndexFullText::ValidateColumnDataType(const std::shared_ptr<BaseTableRef> &base_table_ref, const std::string &column_name) {
    auto &column_nam...
```

[↑ Back to docs](index_full_text_impl_cpp_docs.md)

### `column_types_`

```
    auto &column_names_vector = *(base_table_ref->column_names_);
    auto &column_types_vector = *(base_table_ref->column_types_);
    size_t column_...
```

[↑ Back to docs](index_full_text_impl_cpp_docs.md)

### `column_types_vector`

```
    auto &column_names_vector = *(base_table_ref->column_names_);
    auto &column_types_vector = *(base_table_ref->column_types_);
    size_t column_...
```

[↑ Back to docs](index_full_text_impl_cpp_docs.md)

### `compat`

```

import std.compat;
import third_party;
```

[↑ Back to docs](index_full_text_impl_cpp_docs.md)

### `compliance`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](index_full_text_impl_cpp_docs.md)

### `const`

```
                                               std::shared_ptr<std::string> index_comment,
                                               const std::s...
```

[↑ Back to docs](index_full_text_impl_cpp_docs.md)

### `copy`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](index_full_text_impl_cpp_docs.md)

### `create`

```
        Status status = Status::InvalidIndexDefinition(
            fmt::format("Attempt to create full-text index on column: {}, data type: {}.", col...
```

[↑ Back to docs](index_full_text_impl_cpp_docs.md)


## D

### `Deserialize`

```

std::shared_ptr<IndexFullText> IndexFullText::Deserialize(std::string_view index_def_str) {
    Status status = Status::NotSupport("Not implemented")...
```

[↑ Back to docs](index_full_text_impl_cpp_docs.md)

### `data`

```
        RecoverableError(status);
    } else if (auto &data_type = column_types_vector[column_id]; data_type->type() != LogicalType::kVarchar) {
     ...
```

[↑ Back to docs](index_full_text_impl_cpp_docs.md)

### `data_type`

```
        RecoverableError(status);
    } else if (auto &data_type = column_types_vector[column_id]; data_type->type() != LogicalType::kVarchar) {
     ...
```

[↑ Back to docs](index_full_text_impl_cpp_docs.md)

### `distributed`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](index_full_text_impl_cpp_docs.md)


## E

### `either`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](index_full_text_impl_cpp_docs.md)

### `else`

```
            analyzer_name = parameter->param_value_;
        } else if (para_name == "flag") {
            flag = std::strtoul(parameter->param_value_...
```

[↑ Back to docs](index_full_text_impl_cpp_docs.md)

### `empty`

```
    }
    if (analyzer_name.empty()) {
        analyzer_name = "standard";
```

[↑ Back to docs](index_full_text_impl_cpp_docs.md)

### `end`

```
    auto &column_types_vector = *(base_table_ref->column_types_);
    size_t column_id = std::find(column_names_vector.begin(), column_names_vector.en...
```

[↑ Back to docs](index_full_text_impl_cpp_docs.md)

### `except`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](index_full_text_impl_cpp_docs.md)

### `express`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](index_full_text_impl_cpp_docs.md)


## F

### `FlagAddRealtime`

```
            if (realtime_str == "true") {
                FlagAddRealtime(flag);
            } else if (realtime_str != "false") {
```

[↑ Back to docs](index_full_text_impl_cpp_docs.md)

### `false`

```
                FlagAddRealtime(flag);
            } else if (realtime_str != "false") {
                LOG_WARN(fmt::format("Unknown parameter value...
```

[↑ Back to docs](index_full_text_impl_cpp_docs.md)

### `file`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](index_full_text_impl_cpp_docs.md)

### `file_name`

```
                                               std::shared_ptr<std::string> index_comment,
                                               const std::s...
```

[↑ Back to docs](index_full_text_impl_cpp_docs.md)

### `file_name_`

```
bool IndexFullText::operator==(const IndexFullText &other) const {
    if (this->index_type_ != other.index_type_ || this->file_name_ != other.file_na...
```

[↑ Back to docs](index_full_text_impl_cpp_docs.md)

### `find`

```
    auto &column_types_vector = *(base_table_ref->column_types_);
    size_t column_id = std::find(column_names_vector.begin(), column_names_vector.en...
```

[↑ Back to docs](index_full_text_impl_cpp_docs.md)

### `flag`

```
    std::string analyzer_name{};
    optionflag_t flag = OPTION_FLAG_ALL;
    size_t param_count = index_param_list.size();
```

[↑ Back to docs](index_full_text_impl_cpp_docs.md)

### `flag_`

```
    std::string analyzer_name{};
    optionflag_t flag = OPTION_FLAG_ALL;
    size_t param_count = index_param_list.size();
```

[↑ Back to docs](index_full_text_impl_cpp_docs.md)

### `fmt`

```
            } else if (realtime_str != "false") {
                LOG_WARN(fmt::format("Unknown parameter value: {}, {}", para_name, parameter->param_...
```

[↑ Back to docs](index_full_text_impl_cpp_docs.md)

### `for`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](index_full_text_impl_cpp_docs.md)

### `format`

```
            } else if (realtime_str != "false") {
                LOG_WARN(fmt::format("Unknown parameter value: {}, {}", para_name, parameter->param_...
```

[↑ Back to docs](index_full_text_impl_cpp_docs.md)

### `full`

```

module infinity_core:index_full_text.impl;

```

[↑ Back to docs](index_full_text_impl_cpp_docs.md)


## G

### `GetAnalyzer`

```
    }
    auto [analyzer, status] = AnalyzerPool::instance().GetAnalyzer(analyzer_name);
    if (!status.ok()) {
```

[↑ Back to docs](index_full_text_impl_cpp_docs.md)

### `GetSizeInBytes`

```

i32 IndexFullText::GetSizeInBytes() const {
    size_t size = IndexBase::GetSizeInBytes();
```

[↑ Back to docs](index_full_text_impl_cpp_docs.md)

### `governing`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](index_full_text_impl_cpp_docs.md)


## H

### `https`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](index_full_text_impl_cpp_docs.md)


## I

### `Inc`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](index_full_text_impl_cpp_docs.md)

### `IndexBase`

```

std::shared_ptr<IndexBase> IndexFullText::Make(std::shared_ptr<std::string> index_name,
                                               std::shared_pt...
```

[↑ Back to docs](index_full_text_impl_cpp_docs.md)

### `IndexFullText`

```

std::shared_ptr<IndexBase> IndexFullText::Make(std::shared_ptr<std::string> index_name,
                                               std::shared_pt...
```

[↑ Back to docs](index_full_text_impl_cpp_docs.md)

### `InfiniFlow`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](index_full_text_impl_cpp_docs.md)

### `InitParameter`

```
                                               std::vector<std::string> column_names,
                                               const std::vector...
```

[↑ Back to docs](index_full_text_impl_cpp_docs.md)

### `InvalidIndexDefinition`

```
    } else if (auto &data_type = column_types_vector[column_id]; data_type->type() != LogicalType::kVarchar) {
        Status status = Status::Invalid...
```

[↑ Back to docs](index_full_text_impl_cpp_docs.md)

### `i32`

```

i32 IndexFullText::GetSizeInBytes() const {
    size_t size = IndexBase::GetSizeInBytes();
```

[↑ Back to docs](index_full_text_impl_cpp_docs.md)

### `impl`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](index_full_text_impl_cpp_docs.md)

### `implemented`

```
std::shared_ptr<IndexFullText> IndexFullText::Deserialize(std::string_view index_def_str) {
    Status status = Status::NotSupport("Not implemented");...
```

[↑ Back to docs](index_full_text_impl_cpp_docs.md)

### `implied`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](index_full_text_impl_cpp_docs.md)

### `import`

```

import :index_full_text;
import :index_base;
```

[↑ Back to docs](index_full_text_impl_cpp_docs.md)

### `index`

```

module infinity_core:index_full_text.impl;

```

[↑ Back to docs](index_full_text_impl_cpp_docs.md)

### `index_base`

```
import :index_full_text;
import :index_base;
import :status;
```

[↑ Back to docs](index_full_text_impl_cpp_docs.md)

### `index_comment`

```
std::shared_ptr<IndexBase> IndexFullText::Make(std::shared_ptr<std::string> index_name,
                                               std::shared_ptr...
```

[↑ Back to docs](index_full_text_impl_cpp_docs.md)

### `index_def_str`

```

std::shared_ptr<IndexFullText> IndexFullText::Deserialize(std::string_view index_def_str) {
    Status status = Status::NotSupport("Not implemented")...
```

[↑ Back to docs](index_full_text_impl_cpp_docs.md)

### `index_defines`

```
import :base_table_ref;
import :index_defines;
import :analyzer_pool;
```

[↑ Back to docs](index_full_text_impl_cpp_docs.md)

### `index_full_text`

```

module infinity_core:index_full_text.impl;

```

[↑ Back to docs](index_full_text_impl_cpp_docs.md)

### `index_name`

```

std::shared_ptr<IndexBase> IndexFullText::Make(std::shared_ptr<std::string> index_name,
                                               std::shared_pt...
```

[↑ Back to docs](index_full_text_impl_cpp_docs.md)

### `index_param_list`

```
                                               std::vector<std::string> column_names,
                                               const std::vector...
```

[↑ Back to docs](index_full_text_impl_cpp_docs.md)

### `index_type_`

```
bool IndexFullText::operator==(const IndexFullText &other) const {
    if (this->index_type_ != other.index_type_ || this->file_name_ != other.file_na...
```

[↑ Back to docs](index_full_text_impl_cpp_docs.md)

### `infinity`

```

module infinity_core:index_full_text.impl;

```

[↑ Back to docs](index_full_text_impl_cpp_docs.md)

### `infinity_core`

```

module infinity_core:index_full_text.impl;

```

[↑ Back to docs](index_full_text_impl_cpp_docs.md)

### `infinity_exception`

```
import :status;
import :infinity_exception;
import :base_table_ref;
```

[↑ Back to docs](index_full_text_impl_cpp_docs.md)

### `instance`

```
    }
    auto [analyzer, status] = AnalyzerPool::instance().GetAnalyzer(analyzer_name);
    if (!status.ok()) {
```

[↑ Back to docs](index_full_text_impl_cpp_docs.md)

### `int32_t`

```
    size_t size = IndexBase::GetSizeInBytes();
    size += sizeof(int32_t) + analyzer_.length();
    size += sizeof(optionflag_t); // for flag_
```

[↑ Back to docs](index_full_text_impl_cpp_docs.md)


## J

### `json`

```

nlohmann::json IndexFullText::Serialize() const {
    nlohmann::json res = IndexBase::Serialize();
```

[↑ Back to docs](index_full_text_impl_cpp_docs.md)


## K

### `KIND`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](index_full_text_impl_cpp_docs.md)


## L

### `LICENSE`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](index_full_text_impl_cpp_docs.md)

### `LOG_WARN`

```
            } else if (realtime_str != "false") {
                LOG_WARN(fmt::format("Unknown parameter value: {}, {}", para_name, parameter->param_...
```

[↑ Back to docs](index_full_text_impl_cpp_docs.md)

### `License`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](index_full_text_impl_cpp_docs.md)

### `Licensed`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](index_full_text_impl_cpp_docs.md)

### `LogicalType`

```
        RecoverableError(status);
    } else if (auto &data_type = column_types_vector[column_id]; data_type->type() != LogicalType::kVarchar) {
     ...
```

[↑ Back to docs](index_full_text_impl_cpp_docs.md)

### `language`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](index_full_text_impl_cpp_docs.md)

### `law`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](index_full_text_impl_cpp_docs.md)

### `length`

```
    size_t size = IndexBase::GetSizeInBytes();
    size += sizeof(int32_t) + analyzer_.length();
    size += sizeof(optionflag_t); // for flag_
```

[↑ Back to docs](index_full_text_impl_cpp_docs.md)

### `licenses`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](index_full_text_impl_cpp_docs.md)

### `limitations`

```
// See the License for the specific language governing permissions and
// limitations under the License.

```

[↑ Back to docs](index_full_text_impl_cpp_docs.md)

### `logger`

```
import :analyzer;
import :logger;

```

[↑ Back to docs](index_full_text_impl_cpp_docs.md)

### `logical_type`

```

import logical_type;
import statement_common;
```

[↑ Back to docs](index_full_text_impl_cpp_docs.md)

### `lower`

```

void ToLowerString(std::string &lower) {
    for (auto &c : lower) {
```

[↑ Back to docs](index_full_text_impl_cpp_docs.md)


## M

### `Make`

```

std::shared_ptr<IndexBase> IndexFullText::Make(std::shared_ptr<std::string> index_name,
                                               std::shared_pt...
```

[↑ Back to docs](index_full_text_impl_cpp_docs.md)

### `make_shared`

```
    }
    return std::make_shared<IndexFullText>(index_name, index_comment, file_name, std::move(column_names), analyzer_name, (optionflag_t)flag);
}
```

[↑ Back to docs](index_full_text_impl_cpp_docs.md)

### `may`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](index_full_text_impl_cpp_docs.md)

### `module`

```

module;

```

[↑ Back to docs](index_full_text_impl_cpp_docs.md)

### `move`

```
    }
    return std::make_shared<IndexFullText>(index_name, index_comment, file_name, std::move(column_names), analyzer_name, (optionflag_t)flag);
}
```

[↑ Back to docs](index_full_text_impl_cpp_docs.md)


## N

### `Not`

```
std::shared_ptr<IndexFullText> IndexFullText::Deserialize(std::string_view index_def_str) {
    Status status = Status::NotSupport("Not implemented");...
```

[↑ Back to docs](index_full_text_impl_cpp_docs.md)

### `NotSupport`

```
std::shared_ptr<IndexFullText> IndexFullText::Deserialize(std::string_view index_def_str) {
    Status status = Status::NotSupport("Not implemented");...
```

[↑ Back to docs](index_full_text_impl_cpp_docs.md)

### `namespace`

```

namespace infinity {

```

[↑ Back to docs](index_full_text_impl_cpp_docs.md)

### `nlohmann`

```

nlohmann::json IndexFullText::Serialize() const {
    nlohmann::json res = IndexBase::Serialize();
```

[↑ Back to docs](index_full_text_impl_cpp_docs.md)

### `not`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](index_full_text_impl_cpp_docs.md)

### `nullptr`

```
        } else if (para_name == "flag") {
            flag = std::strtoul(parameter->param_value_.c_str(), nullptr, 10);
        } else if (para_name ...
```

[↑ Back to docs](index_full_text_impl_cpp_docs.md)


## O

### `OPTION_FLAG_ALL`

```
    std::string analyzer_name{};
    optionflag_t flag = OPTION_FLAG_ALL;
    size_t param_count = index_param_list.size();
```

[↑ Back to docs](index_full_text_impl_cpp_docs.md)

### `obtain`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](index_full_text_impl_cpp_docs.md)

### `operator`

```

bool IndexFullText::operator==(const IndexFullText &other) const {
    if (this->index_type_ != other.index_type_ || this->file_name_ != other.file_n...
```

[↑ Back to docs](index_full_text_impl_cpp_docs.md)

### `optionflag_t`

```
    std::string analyzer_name{};
    optionflag_t flag = OPTION_FLAG_ALL;
    size_t param_count = index_param_list.size();
```

[↑ Back to docs](index_full_text_impl_cpp_docs.md)

### `org`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](index_full_text_impl_cpp_docs.md)

### `other`

```

bool IndexFullText::operator==(const IndexFullText &other) const {
    if (this->index_type_ != other.index_type_ || this->file_name_ != other.file_n...
```

[↑ Back to docs](index_full_text_impl_cpp_docs.md)

### `output_str`

```
    std::stringstream ss;
    std::string output_str = IndexBase::ToString();
    if (!analyzer_.empty()) {
```

[↑ Back to docs](index_full_text_impl_cpp_docs.md)


## P

### `para_name`

```
        InitParameter *parameter = index_param_list[param_idx];
        std::string para_name = parameter->param_name_;
        ToLowerString(para_nam...
```

[↑ Back to docs](index_full_text_impl_cpp_docs.md)

### `param_count`

```
    optionflag_t flag = OPTION_FLAG_ALL;
    size_t param_count = index_param_list.size();
    for (size_t param_idx = 0; param_idx < param_count; ++p...
```

[↑ Back to docs](index_full_text_impl_cpp_docs.md)

### `param_idx`

```
    size_t param_count = index_param_list.size();
    for (size_t param_idx = 0; param_idx < param_count; ++param_idx) {
        InitParameter *parame...
```

[↑ Back to docs](index_full_text_impl_cpp_docs.md)

### `param_name_`

```
        InitParameter *parameter = index_param_list[param_idx];
        std::string para_name = parameter->param_name_;
        ToLowerString(para_nam...
```

[↑ Back to docs](index_full_text_impl_cpp_docs.md)

### `param_value_`

```
        if (para_name == "analyzer") {
            analyzer_name = parameter->param_value_;
        } else if (para_name == "flag") {
```

[↑ Back to docs](index_full_text_impl_cpp_docs.md)

### `parameter`

```
    for (size_t param_idx = 0; param_idx < param_count; ++param_idx) {
        InitParameter *parameter = index_param_list[param_idx];
        std::st...
```

[↑ Back to docs](index_full_text_impl_cpp_docs.md)

### `permissions`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](index_full_text_impl_cpp_docs.md)

### `ptr`

```

std::shared_ptr<IndexBase> IndexFullText::Make(std::shared_ptr<std::string> index_name,
                                               std::shared_pt...
```

[↑ Back to docs](index_full_text_impl_cpp_docs.md)


## R

### `RecoverableError`

```
    if (!status.ok()) {
        RecoverableError(status);
    }
```

[↑ Back to docs](index_full_text_impl_cpp_docs.md)

### `realtime`

```
            flag = std::strtoul(parameter->param_value_.c_str(), nullptr, 10);
        } else if (para_name == "realtime") {
            std::string r...
```

[↑ Back to docs](index_full_text_impl_cpp_docs.md)

### `realtime_str`

```
        } else if (para_name == "realtime") {
            std::string realtime_str = parameter->param_value_;
            ToLowerString(realtime_str);
```

[↑ Back to docs](index_full_text_impl_cpp_docs.md)

### `required`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](index_full_text_impl_cpp_docs.md)

### `res`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](index_full_text_impl_cpp_docs.md)

### `reserved`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](index_full_text_impl_cpp_docs.md)

### `return`

```
    }
    return std::make_shared<IndexFullText>(index_name, index_comment, file_name, std::move(column_names), analyzer_name, (optionflag_t)flag);
}
```

[↑ Back to docs](index_full_text_impl_cpp_docs.md)

### `rights`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](index_full_text_impl_cpp_docs.md)


## S

### `See`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](index_full_text_impl_cpp_docs.md)

### `Serialize`

```

nlohmann::json IndexFullText::Serialize() const {
    nlohmann::json res = IndexBase::Serialize();
```

[↑ Back to docs](index_full_text_impl_cpp_docs.md)

### `Status`

```
std::shared_ptr<IndexFullText> IndexFullText::Deserialize(std::string_view index_def_str) {
    Status status = Status::NotSupport("Not implemented");...
```

[↑ Back to docs](index_full_text_impl_cpp_docs.md)

### `serialize`

```
import statement_common;
import serialize;

```

[↑ Back to docs](index_full_text_impl_cpp_docs.md)

### `shared_ptr`

```

std::shared_ptr<IndexBase> IndexFullText::Make(std::shared_ptr<std::string> index_name,
                                               std::shared_pt...
```

[↑ Back to docs](index_full_text_impl_cpp_docs.md)

### `size`

```
    optionflag_t flag = OPTION_FLAG_ALL;
    size_t param_count = index_param_list.size();
    for (size_t param_idx = 0; param_idx < param_count; ++p...
```

[↑ Back to docs](index_full_text_impl_cpp_docs.md)

### `size_t`

```
    optionflag_t flag = OPTION_FLAG_ALL;
    size_t param_count = index_param_list.size();
    for (size_t param_idx = 0; param_idx < param_count; ++p...
```

[↑ Back to docs](index_full_text_impl_cpp_docs.md)

### `sizeof`

```
    size_t size = IndexBase::GetSizeInBytes();
    size += sizeof(int32_t) + analyzer_.length();
    size += sizeof(optionflag_t); // for flag_
```

[↑ Back to docs](index_full_text_impl_cpp_docs.md)

### `software`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](index_full_text_impl_cpp_docs.md)

### `specific`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](index_full_text_impl_cpp_docs.md)

### `standard`

```
    if (analyzer_name.empty()) {
        analyzer_name = "standard";
    }
```

[↑ Back to docs](index_full_text_impl_cpp_docs.md)

### `statement_common`

```
import logical_type;
import statement_common;
import serialize;
```

[↑ Back to docs](index_full_text_impl_cpp_docs.md)

### `status`

```
import :index_base;
import :status;
import :infinity_exception;
```

[↑ Back to docs](index_full_text_impl_cpp_docs.md)

### `std`

```

import std.compat;
import third_party;
```

[↑ Back to docs](index_full_text_impl_cpp_docs.md)

### `str`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](index_full_text_impl_cpp_docs.md)

### `string`

```

void ToLowerString(std::string &lower) {
    for (auto &c : lower) {
```

[↑ Back to docs](index_full_text_impl_cpp_docs.md)

### `string_view`

```

std::shared_ptr<IndexFullText> IndexFullText::Deserialize(std::string_view index_def_str) {
    Status status = Status::NotSupport("Not implemented")...
```

[↑ Back to docs](index_full_text_impl_cpp_docs.md)

### `stringstream`

```
std::string IndexFullText::ToString() const {
    std::stringstream ss;
    std::string output_str = IndexBase::ToString();
```

[↑ Back to docs](index_full_text_impl_cpp_docs.md)

### `strtoul`

```
        } else if (para_name == "flag") {
            flag = std::strtoul(parameter->param_value_.c_str(), nullptr, 10);
        } else if (para_name ...
```

[↑ Back to docs](index_full_text_impl_cpp_docs.md)


## T

### `ToLowerString`

```

void ToLowerString(std::string &lower) {
    for (auto &c : lower) {
```

[↑ Back to docs](index_full_text_impl_cpp_docs.md)

### `ToString`

```

std::string IndexFullText::ToString() const {
    std::stringstream ss;
```

[↑ Back to docs](index_full_text_impl_cpp_docs.md)

### `text`

```

module infinity_core:index_full_text.impl;

```

[↑ Back to docs](index_full_text_impl_cpp_docs.md)

### `the`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](index_full_text_impl_cpp_docs.md)

### `third_party`

```
import std.compat;
import third_party;

```

[↑ Back to docs](index_full_text_impl_cpp_docs.md)

### `this`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](index_full_text_impl_cpp_docs.md)

### `tolower`

```
    for (auto &c : lower) {
        c = tolower(c);
    }
```

[↑ Back to docs](index_full_text_impl_cpp_docs.md)

### `true`

```
            ToLowerString(realtime_str);
            if (realtime_str == "true") {
                FlagAddRealtime(flag);
```

[↑ Back to docs](index_full_text_impl_cpp_docs.md)

### `type`

```

import logical_type;
import statement_common;
```

[↑ Back to docs](index_full_text_impl_cpp_docs.md)


## U

### `Unknown`

```
            } else if (realtime_str != "false") {
                LOG_WARN(fmt::format("Unknown parameter value: {}, {}", para_name, parameter->param_...
```

[↑ Back to docs](index_full_text_impl_cpp_docs.md)

### `Unless`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](index_full_text_impl_cpp_docs.md)

### `under`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](index_full_text_impl_cpp_docs.md)

### `use`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](index_full_text_impl_cpp_docs.md)


## V

### `ValidateColumnDataType`

```

void IndexFullText::ValidateColumnDataType(const std::shared_ptr<BaseTableRef> &base_table_ref, const std::string &column_name) {
    auto &column_na...
```

[↑ Back to docs](index_full_text_impl_cpp_docs.md)

### `Version`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](index_full_text_impl_cpp_docs.md)

### `value`

```
        if (para_name == "analyzer") {
            analyzer_name = parameter->param_value_;
        } else if (para_name == "flag") {
```

[↑ Back to docs](index_full_text_impl_cpp_docs.md)

### `vector`

```
                                               const std::string &file_name,
                                               std::vector<std::string> c...
```

[↑ Back to docs](index_full_text_impl_cpp_docs.md)

### `void`

```

void ToLowerString(std::string &lower) {
    for (auto &c : lower) {
```

[↑ Back to docs](index_full_text_impl_cpp_docs.md)


## W

### `WARRANTIES`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](index_full_text_impl_cpp_docs.md)

### `WITHOUT`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](index_full_text_impl_cpp_docs.md)

### `WriteAdv`

```

void IndexFullText::WriteAdv(char *&ptr) const {
    IndexBase::WriteAdv(ptr);
```

[↑ Back to docs](index_full_text_impl_cpp_docs.md)

### `WriteBufAdv`

```
    IndexBase::WriteAdv(ptr);
    WriteBufAdv(ptr, analyzer_);
    WriteBufAdv(ptr, u8(flag_));
```

[↑ Back to docs](index_full_text_impl_cpp_docs.md)

### `with`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](index_full_text_impl_cpp_docs.md)

### `writing`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](index_full_text_impl_cpp_docs.md)

### `www`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](index_full_text_impl_cpp_docs.md)


## Y

### `You`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](index_full_text_impl_cpp_docs.md)

### `you`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](index_full_text_impl_cpp_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
