# Keywords Index: column_def.cpp

**Source:** `src/parser/definition/column_def.cpp`
**Total Keywords:** 240

---


## A

### `ANY`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](column_def_cpp_docs.md)

### `All`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](column_def_cpp_docs.md)

### `Apache`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](column_def_cpp_docs.md)

### `ArrayInfo`

```
            if (column_type.element_types_.size() != 1) {
                return {nullptr, "ArrayInfo::Make: column_type.element_types_ is nullptr or ...
```

[↑ Back to docs](column_def_cpp_docs.md)

### `agreed`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](column_def_cpp_docs.md)

### `and`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](column_def_cpp_docs.md)

### `apache`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](column_def_cpp_docs.md)

### `applicable`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](column_def_cpp_docs.md)

### `array`

```
#include "type/data_type.h"
#include "type/info/array_info.h"
#include "type/info/decimal_info.h"
```

[↑ Back to docs](column_def_cpp_docs.md)

### `array_info`

```
#include "type/data_type.h"
#include "type/info/array_info.h"
#include "type/info/decimal_info.h"
```

[↑ Back to docs](column_def_cpp_docs.md)

### `auto`

```
        case LogicalType::kSparse: {
            const auto store_type = SparseInfo::ParseStoreType(index_param_list);
            type_info_ptr = Spa...
```

[↑ Back to docs](column_def_cpp_docs.md)


## B

### `BASIS`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](column_def_cpp_docs.md)

### `bool`

```

bool ColumnDef::operator==(const ColumnDef &other) const {
    bool res = type_ == other.type_ && id_ == other.id_ && name_ == other.name_ && column_...
```

[↑ Back to docs](column_def_cpp_docs.md)

### `break`

```
            }
            break;
        }
```

[↑ Back to docs](column_def_cpp_docs.md)

### `build_bloom_filter_`

```
               *column_type_ == *other.column_type_ && constraints_.size() == other.constraints_.size() &&
               build_bloom_filter_ == other...
```

[↑ Back to docs](column_def_cpp_docs.md)


## C

### `CONDITIONS`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](column_def_cpp_docs.md)

### `ColumnDef`

```

ColumnDef::ColumnDef(int64_t id,
                     std::shared_ptr<DataType> column_type,
```

[↑ Back to docs](column_def_cpp_docs.md)

### `ColumnType`

```
std::pair<std::shared_ptr<DataType>, std::string>
ColumnType::GetDataTypeFromColumnType(const ColumnType &column_type, const std::vector<std::unique_p...
```

[↑ Back to docs](column_def_cpp_docs.md)

### `ConstantExpr`

```
    if (!default_expr_) {
        default_expr_ = std::make_shared<ConstantExpr>(LiteralType::kNull);
    }
```

[↑ Back to docs](column_def_cpp_docs.md)

### `ConstrainTypeToString`

```

std::string ConstrainTypeToString(ConstraintType type) {
    switch (type) {
```

[↑ Back to docs](column_def_cpp_docs.md)

### `ConstraintType`

```

std::unordered_map<std::string, ConstraintType> string_to_constraint_type = {
    {"primary key", ConstraintType::kPrimaryKey},
```

[↑ Back to docs](column_def_cpp_docs.md)

### `Copyright`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](column_def_cpp_docs.md)

### `case`

```
    switch (column_type.logical_type_) {
        case LogicalType::kDecimal: {
            type_info_ptr = DecimalInfo::Make(column_type.precision, co...
```

[↑ Back to docs](column_def_cpp_docs.md)

### `char`

```

void ColumnDef::WriteAdv(char *&ptr) const {
    WriteBufAdv(ptr, id_);
```

[↑ Back to docs](column_def_cpp_docs.md)

### `check`

```
      constraints_(std::move(constraints)), comment_(std::move(comment)), default_expr_(std::move(default_expr)) {
    // TODO: type check for default...
```

[↑ Back to docs](column_def_cpp_docs.md)

### `col_def_json`

```
    simdjson::parser parser;
    simdjson::padded_string col_def_json(col_def_str);
    simdjson::document doc = parser.iterate(col_def_json);
```

[↑ Back to docs](column_def_cpp_docs.md)

### `col_def_str`

```

std::shared_ptr<ColumnDef> ColumnDef::FromJson(std::string_view col_def_str) {
    simdjson::parser parser;
```

[↑ Back to docs](column_def_cpp_docs.md)

### `column_comment`

```
    if (!(this->comment().empty())) {
        column_def_json["column_comment"] = this->comment();
    }
```

[↑ Back to docs](column_def_cpp_docs.md)

### `column_comment_json`

```
    std::string column_comment;
    if (std::string column_comment_json; doc["column_comment"].get<std::string>(column_comment_json) == simdjson::SUCC...
```

[↑ Back to docs](column_def_cpp_docs.md)

### `column_constraint`

```

    for (const auto &column_constraint : this->constraints_) {
        column_def_json["constraints"].emplace_back(column_constraint);
```

[↑ Back to docs](column_def_cpp_docs.md)

### `column_def`

```

#include "column_def.h"
#include "expr/constant_expr.h"
```

[↑ Back to docs](column_def_cpp_docs.md)

### `column_def_json`

```
nlohmann::json ColumnDef::ToJson() const {
    nlohmann::json column_def_json;
    column_def_json["column_type"] = this->type()->Serialize();
```

[↑ Back to docs](column_def_cpp_docs.md)

### `column_id`

```
    column_def_json["column_type"] = this->type()->Serialize();
    column_def_json["column_id"] = this->id();
    column_def_json["column_name"] = th...
```

[↑ Back to docs](column_def_cpp_docs.md)

### `column_name`

```
                     std::shared_ptr<DataType> column_type,
                     std::string column_name,
                     std::set<ConstraintType...
```

[↑ Back to docs](column_def_cpp_docs.md)

### `column_type`

```
std::pair<std::shared_ptr<DataType>, std::string>
ColumnType::GetDataTypeFromColumnType(const ColumnType &column_type, const std::vector<std::unique_p...
```

[↑ Back to docs](column_def_cpp_docs.md)

### `column_type_`

```
                     std::shared_ptr<ParsedExpr> default_expr)
    : TableElement(TableElementType::kColumn), id_(id), column_type_(std::move(column_t...
```

[↑ Back to docs](column_def_cpp_docs.md)

### `comment`

```
                     std::set<ConstraintType> constraints,
                     std::string comment,
                     std::shared_ptr<ParsedExpr> ...
```

[↑ Back to docs](column_def_cpp_docs.md)

### `comment_`

```
    : TableElement(TableElementType::kColumn), id_(id), column_type_(std::move(column_type)), name_(std::move(column_name)),
      constraints_(std::m...
```

[↑ Back to docs](column_def_cpp_docs.md)

### `compliance`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](column_def_cpp_docs.md)

### `con`

```
#include "column_def.h"
#include "expr/constant_expr.h"
#include "expr/parsed_expr.h"
```

[↑ Back to docs](column_def_cpp_docs.md)

### `cons`

```
#include "column_def.h"
#include "expr/constant_expr.h"
#include "expr/parsed_expr.h"
```

[↑ Back to docs](column_def_cpp_docs.md)

### `const`

```
#include "column_def.h"
#include "expr/constant_expr.h"
#include "expr/parsed_expr.h"
```

[↑ Back to docs](column_def_cpp_docs.md)

### `constant_expr`

```
#include "column_def.h"
#include "expr/constant_expr.h"
#include "expr/parsed_expr.h"
```

[↑ Back to docs](column_def_cpp_docs.md)

### `constraint`

```

std::unordered_map<std::string, ConstraintType> string_to_constraint_type = {
    {"primary key", ConstraintType::kPrimaryKey},
```

[↑ Back to docs](column_def_cpp_docs.md)

### `constraint_size`

```
    std::string name = ReadBufAdv<std::string>(ptr);
    int32_t constraint_size = ReadBufAdv<int32_t>(ptr);
    std::set<ConstraintType> constraints;
```

[↑ Back to docs](column_def_cpp_docs.md)

### `constraints`

```
                     std::string column_name,
                     std::set<ConstraintType> constraints,
                     std::string comment,
```

[↑ Back to docs](column_def_cpp_docs.md)

### `constraints_`

```
    : TableElement(TableElementType::kColumn), id_(id), column_type_(std::move(column_type)), name_(std::move(column_name)),
      constraints_(std::m...
```

[↑ Back to docs](column_def_cpp_docs.md)

### `constraints_json`

```
    std::set<ConstraintType> constraints;
    if (simdjson::array constraints_json; doc["constraints"].get(constraints_json) == simdjson::SUCCESS) {
 ...
```

[↑ Back to docs](column_def_cpp_docs.md)

### `contains`

```
    for (auto &con : constraints_) {
        if (!other.constraints_.contains(con)) {
            return false;
```

[↑ Back to docs](column_def_cpp_docs.md)

### `copy`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](column_def_cpp_docs.md)

### `create`

```
            if (!type_info_ptr) {
                return {nullptr, "Fail to create decimal info."};
            }
```

[↑ Back to docs](column_def_cpp_docs.md)


## D

### `DataType`

```

std::pair<std::shared_ptr<DataType>, std::string>
ColumnType::GetDataTypeFromColumnType(const ColumnType &column_type, const std::vector<std::unique_...
```

[↑ Back to docs](column_def_cpp_docs.md)

### `DecimalInfo`

```
        case LogicalType::kDecimal: {
            type_info_ptr = DecimalInfo::Make(column_type.precision, column_type.scale);
            if (!type_i...
```

[↑ Back to docs](column_def_cpp_docs.md)

### `Deserialize`

```

    auto column_type = DataType::Deserialize(doc["column_type"].raw_json());
    int64_t column_id = doc["column_id"].get<int64_t>();
```

[↑ Back to docs](column_def_cpp_docs.md)

### `data_type`

```
#include "statement/statement_common.h"
#include "type/data_type.h"
#include "type/info/array_info.h"
```

[↑ Back to docs](column_def_cpp_docs.md)

### `decimal`

```
#include "type/info/array_info.h"
#include "type/info/decimal_info.h"
#include "type/info/embedding_info.h"
```

[↑ Back to docs](column_def_cpp_docs.md)

### `decimal_info`

```
#include "type/info/array_info.h"
#include "type/info/decimal_info.h"
#include "type/info/embedding_info.h"
```

[↑ Back to docs](column_def_cpp_docs.md)

### `default`

```
        }
        default: {
            break;
```

[↑ Back to docs](column_def_cpp_docs.md)

### `default_expr`

```
                     std::string comment,
                     std::shared_ptr<ParsedExpr> default_expr)
    : TableElement(TableElementType::kColumn)...
```

[↑ Back to docs](column_def_cpp_docs.md)

### `default_expr_`

```
    : TableElement(TableElementType::kColumn), id_(id), column_type_(std::move(column_type)), name_(std::move(column_name)),
      constraints_(std::m...
```

[↑ Back to docs](column_def_cpp_docs.md)

### `default_expr_json`

```
    std::shared_ptr<ParsedExpr> default_expr = nullptr;
    if (auto default_expr_json = doc["default"]; default_expr_json.error() == simdjson::SUCCES...
```

[↑ Back to docs](column_def_cpp_docs.md)

### `define`

```
#ifndef PARESER_USE_THIRD_PARTY_MODULE
#define PARESER_USE_THIRD_PARTY_MODULE 1
import third_party;
```

[↑ Back to docs](column_def_cpp_docs.md)

### `dimension`

```
            if (column_type.width <= 0) {
                return {nullptr, fmt::format("Embedding dimension column_type.width is {}, shall be positive...
```

[↑ Back to docs](column_def_cpp_docs.md)

### `distributed`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](column_def_cpp_docs.md)

### `doc`

```
    simdjson::padded_string col_def_json(col_def_str);
    simdjson::document doc = parser.iterate(col_def_json);

```

[↑ Back to docs](column_def_cpp_docs.md)

### `document`

```
    simdjson::padded_string col_def_json(col_def_str);
    simdjson::document doc = parser.iterate(col_def_json);

```

[↑ Back to docs](column_def_cpp_docs.md)

### `dynamic_cast`

```
    size += sizeof(int32_t) + comment_.size();
    size += (dynamic_cast<ConstantExpr *>(default_expr_.get()))->GetSizeInBytes();
    size += sizeof(u...
```

[↑ Back to docs](column_def_cpp_docs.md)

### `dynamic_pointer_cast`

```
    if (this->has_default_value()) {
        auto default_expr = dynamic_pointer_cast<ConstantExpr>(this->default_expr_);
        column_def_json["def...
```

[↑ Back to docs](column_def_cpp_docs.md)


## E

### `Embedding`

```
        }
        case LogicalType::kEmbedding:
        case LogicalType::kMultiVector:
```

[↑ Back to docs](column_def_cpp_docs.md)

### `EmbeddingInfo`

```
            }
            type_info_ptr = EmbeddingInfo::Make(column_type.embedding_type_, column_type.width);
            break;
```

[↑ Back to docs](column_def_cpp_docs.md)

### `either`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](column_def_cpp_docs.md)

### `element`

```
        case LogicalType::kArray: {
            if (column_type.element_types_.size() != 1) {
                return {nullptr, "ArrayInfo::Make: colum...
```

[↑ Back to docs](column_def_cpp_docs.md)

### `element_result`

```
            }
            const auto [element_result, fail_reason] = GetDataTypeFromColumnType(*(column_type.element_types_.front()), index_param_list...
```

[↑ Back to docs](column_def_cpp_docs.md)

### `element_types_`

```
        case LogicalType::kArray: {
            if (column_type.element_types_.size() != 1) {
                return {nullptr, "ArrayInfo::Make: colum...
```

[↑ Back to docs](column_def_cpp_docs.md)

### `else`

```
        return iter->second;
    } else {
        return ConstraintType::kInvalid;
```

[↑ Back to docs](column_def_cpp_docs.md)

### `embedding_info`

```
#include "type/info/decimal_info.h"
#include "type/info/embedding_info.h"
#include "type/info/sparse_info.h"
```

[↑ Back to docs](column_def_cpp_docs.md)

### `embedding_type_`

```
            }
            type_info_ptr = EmbeddingInfo::Make(column_type.embedding_type_, column_type.width);
            break;
```

[↑ Back to docs](column_def_cpp_docs.md)

### `emplace_back`

```
    for (const auto &column_constraint : this->constraints_) {
        column_def_json["constraints"].emplace_back(column_constraint);
    }
```

[↑ Back to docs](column_def_cpp_docs.md)

### `empty`

```
    }
    if (!comment_.empty()) {
        ss << " comment " << comment_;
```

[↑ Back to docs](column_def_cpp_docs.md)

### `end`

```
import third_party;
#endif

```

[↑ Back to docs](column_def_cpp_docs.md)

### `endif`

```
import third_party;
#endif

```

[↑ Back to docs](column_def_cpp_docs.md)

### `error`

```
    }
    ParserError("Unexpected error.");
}
```

[↑ Back to docs](column_def_cpp_docs.md)

### `except`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](column_def_cpp_docs.md)

### `expr`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](column_def_cpp_docs.md)

### `express`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](column_def_cpp_docs.md)


## F

### `Fail`

```
            if (!type_info_ptr) {
                return {nullptr, "Fail to create decimal info."};
            }
```

[↑ Back to docs](column_def_cpp_docs.md)

### `FromJson`

```

std::shared_ptr<ColumnDef> ColumnDef::FromJson(std::string_view col_def_str) {
    simdjson::parser parser;
```

[↑ Back to docs](column_def_cpp_docs.md)

### `fail_reason`

```
            }
            const auto [element_result, fail_reason] = GetDataTypeFromColumnType(*(column_type.element_types_.front()), index_param_list...
```

[↑ Back to docs](column_def_cpp_docs.md)

### `false`

```
    if (!res) {
        return false;
    }
```

[↑ Back to docs](column_def_cpp_docs.md)

### `file`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](column_def_cpp_docs.md)

### `find`

```
ConstraintType StringToConstraintType(const std::string &type) {
    auto iter = string_to_constraint_type.find(type);
    if (iter != string_to_const...
```

[↑ Back to docs](column_def_cpp_docs.md)

### `fmt`

```
            if (column_type.width <= 0) {
                return {nullptr, fmt::format("Embedding dimension column_type.width is {}, shall be positive...
```

[↑ Back to docs](column_def_cpp_docs.md)

### `for`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](column_def_cpp_docs.md)

### `format`

```
            if (column_type.width <= 0) {
                return {nullptr, fmt::format("Embedding dimension column_type.width is {}, shall be positive...
```

[↑ Back to docs](column_def_cpp_docs.md)

### `front`

```
            }
            const auto [element_result, fail_reason] = GetDataTypeFromColumnType(*(column_type.element_types_.front()), index_param_list...
```

[↑ Back to docs](column_def_cpp_docs.md)


## G

### `GetDataTypeFromColumnType`

```
std::pair<std::shared_ptr<DataType>, std::string>
ColumnType::GetDataTypeFromColumnType(const ColumnType &column_type, const std::vector<std::unique_p...
```

[↑ Back to docs](column_def_cpp_docs.md)

### `GetSizeInBytes`

```

int32_t ColumnDef::GetSizeInBytes() const {
    int32_t size = 0;
```

[↑ Back to docs](column_def_cpp_docs.md)

### `get`

```
    size += sizeof(int32_t) + comment_.size();
    size += (dynamic_cast<ConstantExpr *>(default_expr_.get()))->GetSizeInBytes();
    size += sizeof(u...
```

[↑ Back to docs](column_def_cpp_docs.md)

### `governing`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](column_def_cpp_docs.md)


## H

### `has_default_value`

```

    if (this->has_default_value()) {
        auto default_expr = dynamic_pointer_cast<ConstantExpr>(this->default_expr_);
```

[↑ Back to docs](column_def_cpp_docs.md)

### `https`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](column_def_cpp_docs.md)


## I

### `Inc`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](column_def_cpp_docs.md)

### `InfiniFlow`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](column_def_cpp_docs.md)

### `InitParameter`

```
std::pair<std::shared_ptr<DataType>, std::string>
ColumnType::GetDataTypeFromColumnType(const ColumnType &column_type, const std::vector<std::unique_p...
```

[↑ Back to docs](column_def_cpp_docs.md)

### `Invalid`

```
    {"not null", ConstraintType::kNotNull},
    {"invalid", ConstraintType::kInvalid},
};
```

[↑ Back to docs](column_def_cpp_docs.md)

### `id_`

```
                     std::shared_ptr<ParsedExpr> default_expr)
    : TableElement(TableElementType::kColumn), id_(id), column_type_(std::move(column_t...
```

[↑ Back to docs](column_def_cpp_docs.md)

### `ifndef`

```

#ifndef PARESER_USE_THIRD_PARTY_MODULE
#define PARESER_USE_THIRD_PARTY_MODULE 1
```

[↑ Back to docs](column_def_cpp_docs.md)

### `implied`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](column_def_cpp_docs.md)

### `import`

```
#define PARESER_USE_THIRD_PARTY_MODULE 1
import third_party;
#endif
```

[↑ Back to docs](column_def_cpp_docs.md)

### `include`

```

#include "column_def.h"
#include "expr/constant_expr.h"
```

[↑ Back to docs](column_def_cpp_docs.md)

### `index_param_list`

```
std::pair<std::shared_ptr<DataType>, std::string>
ColumnType::GetDataTypeFromColumnType(const ColumnType &column_type, const std::vector<std::unique_p...
```

[↑ Back to docs](column_def_cpp_docs.md)

### `infinity`

```

namespace infinity {

```

[↑ Back to docs](column_def_cpp_docs.md)

### `info`

```
#include "type/data_type.h"
#include "type/info/array_info.h"
#include "type/info/decimal_info.h"
```

[↑ Back to docs](column_def_cpp_docs.md)

### `insert`

```
    for (int32_t i = 0; i < constraint_size; i++) {
        constraints.insert(ReadBufAdv<ConstraintType>(ptr));
    }
```

[↑ Back to docs](column_def_cpp_docs.md)

### `int32_t`

```

int32_t ColumnDef::GetSizeInBytes() const {
    int32_t size = 0;
```

[↑ Back to docs](column_def_cpp_docs.md)

### `int64_t`

```

ColumnDef::ColumnDef(int64_t id,
                     std::shared_ptr<DataType> column_type,
```

[↑ Back to docs](column_def_cpp_docs.md)

### `invalid`

```
    {"not null", ConstraintType::kNotNull},
    {"invalid", ConstraintType::kInvalid},
};
```

[↑ Back to docs](column_def_cpp_docs.md)

### `item`

```
    if (simdjson::array constraints_json; doc["constraints"].get(constraints_json) == simdjson::SUCCESS) {
        for (auto item : constraints_json) ...
```

[↑ Back to docs](column_def_cpp_docs.md)

### `iter`

```
ConstraintType StringToConstraintType(const std::string &type) {
    auto iter = string_to_constraint_type.find(type);
    if (iter != string_to_const...
```

[↑ Back to docs](column_def_cpp_docs.md)

### `iterate`

```
    simdjson::padded_string col_def_json(col_def_str);
    simdjson::document doc = parser.iterate(col_def_json);

```

[↑ Back to docs](column_def_cpp_docs.md)


## J

### `json`

```

nlohmann::json ColumnDef::ToJson() const {
    nlohmann::json column_def_json;
```

[↑ Back to docs](column_def_cpp_docs.md)


## K

### `KIND`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](column_def_cpp_docs.md)

### `key`

```
std::unordered_map<std::string, ConstraintType> string_to_constraint_type = {
    {"primary key", ConstraintType::kPrimaryKey},
    {"unique", Constra...
```

[↑ Back to docs](column_def_cpp_docs.md)


## L

### `LICENSE`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](column_def_cpp_docs.md)

### `License`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](column_def_cpp_docs.md)

### `Licensed`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](column_def_cpp_docs.md)

### `LiteralType`

```
    if (!default_expr_) {
        default_expr_ = std::make_shared<ConstantExpr>(LiteralType::kNull);
    }
```

[↑ Back to docs](column_def_cpp_docs.md)

### `LogicalType`

```
    switch (column_type.logical_type_) {
        case LogicalType::kDecimal: {
            type_info_ptr = DecimalInfo::Make(column_type.precision, co...
```

[↑ Back to docs](column_def_cpp_docs.md)

### `language`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](column_def_cpp_docs.md)

### `law`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](column_def_cpp_docs.md)

### `licenses`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](column_def_cpp_docs.md)

### `limitations`

```
// See the License for the specific language governing permissions and
// limitations under the License.

```

[↑ Back to docs](column_def_cpp_docs.md)

### `logical_type_`

```
    std::shared_ptr<TypeInfo> type_info_ptr{};
    switch (column_type.logical_type_) {
        case LogicalType::kDecimal: {
```

[↑ Back to docs](column_def_cpp_docs.md)


## M

### `Make`

```
        case LogicalType::kDecimal: {
            type_info_ptr = DecimalInfo::Make(column_type.precision, column_type.scale);
            if (!type_i...
```

[↑ Back to docs](column_def_cpp_docs.md)

### `make_pair`

```
    }
    return std::make_pair(std::make_shared<DataType>(column_type.logical_type_, std::move(type_info_ptr)), std::string{});
}
```

[↑ Back to docs](column_def_cpp_docs.md)

### `make_shared`

```
    }
    return std::make_pair(std::make_shared<DataType>(column_type.logical_type_, std::move(type_info_ptr)), std::string{});
}
```

[↑ Back to docs](column_def_cpp_docs.md)

### `maxbytes`

```

std::shared_ptr<ColumnDef> ColumnDef::ReadAdv(const char *&ptr, int32_t maxbytes) {
    int64_t id = ReadBufAdv<int64_t>(ptr);
```

[↑ Back to docs](column_def_cpp_docs.md)

### `may`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](column_def_cpp_docs.md)

### `move`

```
            }
            type_info_ptr = ArrayInfo::Make(std::move(*element_result));
            break;
```

[↑ Back to docs](column_def_cpp_docs.md)


## N

### `Not`

```
    {"null", ConstraintType::kNull},
    {"not null", ConstraintType::kNotNull},
    {"invalid", ConstraintType::kInvalid},
```

[↑ Back to docs](column_def_cpp_docs.md)

### `Nullable`

```
        case ConstraintType::kNull:
            return "Nullable";
        case ConstraintType::kNotNull:
```

[↑ Back to docs](column_def_cpp_docs.md)

### `name`

```

namespace infinity {

```

[↑ Back to docs](column_def_cpp_docs.md)

### `name_`

```
                     std::shared_ptr<ParsedExpr> default_expr)
    : TableElement(TableElementType::kColumn), id_(id), column_type_(std::move(column_t...
```

[↑ Back to docs](column_def_cpp_docs.md)

### `namespace`

```

namespace infinity {

```

[↑ Back to docs](column_def_cpp_docs.md)

### `nlohmann`

```

nlohmann::json ColumnDef::ToJson() const {
    nlohmann::json column_def_json;
```

[↑ Back to docs](column_def_cpp_docs.md)

### `not`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](column_def_cpp_docs.md)

### `null`

```
            if (!type_info_ptr) {
                return {nullptr, "Fail to create decimal info."};
            }
```

[↑ Back to docs](column_def_cpp_docs.md)

### `nullable`

```
        case ConstraintType::kNotNull:
            return "Not nullable";
        case ConstraintType::kInvalid:
```

[↑ Back to docs](column_def_cpp_docs.md)

### `nullptr`

```
            if (!type_info_ptr) {
                return {nullptr, "Fail to create decimal info."};
            }
```

[↑ Back to docs](column_def_cpp_docs.md)


## O

### `obtain`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](column_def_cpp_docs.md)

### `operator`

```

bool ColumnDef::operator==(const ColumnDef &other) const {
    bool res = type_ == other.type_ && id_ == other.id_ && name_ == other.name_ && column_...
```

[↑ Back to docs](column_def_cpp_docs.md)

### `org`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](column_def_cpp_docs.md)

### `other`

```

bool ColumnDef::operator==(const ColumnDef &other) const {
    bool res = type_ == other.type_ && id_ == other.id_ && name_ == other.name_ && column_...
```

[↑ Back to docs](column_def_cpp_docs.md)


## P

### `PARESER_USE_THIRD_PARTY_MODULE`

```

#ifndef PARESER_USE_THIRD_PARTY_MODULE
#define PARESER_USE_THIRD_PARTY_MODULE 1
```

[↑ Back to docs](column_def_cpp_docs.md)

### `ParseStoreType`

```
        case LogicalType::kSparse: {
            const auto store_type = SparseInfo::ParseStoreType(index_param_list);
            type_info_ptr = Spa...
```

[↑ Back to docs](column_def_cpp_docs.md)

### `ParsedExpr`

```
                     std::string comment,
                     std::shared_ptr<ParsedExpr> default_expr)
    : TableElement(TableElementType::kColumn)...
```

[↑ Back to docs](column_def_cpp_docs.md)

### `ParserError`

```
    }
    ParserError("Unexpected error.");
}
```

[↑ Back to docs](column_def_cpp_docs.md)

### `PrimaryKey`

```
std::unordered_map<std::string, ConstraintType> string_to_constraint_type = {
    {"primary key", ConstraintType::kPrimaryKey},
    {"unique", Constra...
```

[↑ Back to docs](column_def_cpp_docs.md)

### `padded_string`

```
    simdjson::parser parser;
    simdjson::padded_string col_def_json(col_def_str);
    simdjson::document doc = parser.iterate(col_def_json);
```

[↑ Back to docs](column_def_cpp_docs.md)

### `pair`

```

std::pair<std::shared_ptr<DataType>, std::string>
ColumnType::GetDataTypeFromColumnType(const ColumnType &column_type, const std::vector<std::unique_...
```

[↑ Back to docs](column_def_cpp_docs.md)

### `parsed_expr`

```
#include "expr/constant_expr.h"
#include "expr/parsed_expr.h"
#include "statement/statement_common.h"
```

[↑ Back to docs](column_def_cpp_docs.md)

### `parser`

```
std::shared_ptr<ColumnDef> ColumnDef::FromJson(std::string_view col_def_str) {
    simdjson::parser parser;
    simdjson::padded_string col_def_json(c...
```

[↑ Back to docs](column_def_cpp_docs.md)

### `permissions`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](column_def_cpp_docs.md)

### `positive`

```
            if (column_type.width <= 0) {
                return {nullptr, fmt::format("Embedding dimension column_type.width is {}, shall be positive...
```

[↑ Back to docs](column_def_cpp_docs.md)

### `precision`

```
        case LogicalType::kDecimal: {
            type_info_ptr = DecimalInfo::Make(column_type.precision, column_type.scale);
            if (!type_i...
```

[↑ Back to docs](column_def_cpp_docs.md)

### `primary`

```
std::unordered_map<std::string, ConstraintType> string_to_constraint_type = {
    {"primary key", ConstraintType::kPrimaryKey},
    {"unique", Constra...
```

[↑ Back to docs](column_def_cpp_docs.md)

### `ptr`

```

std::pair<std::shared_ptr<DataType>, std::string>
ColumnType::GetDataTypeFromColumnType(const ColumnType &column_type, const std::vector<std::unique_...
```

[↑ Back to docs](column_def_cpp_docs.md)


## R

### `ReadAdv`

```

std::shared_ptr<ColumnDef> ColumnDef::ReadAdv(const char *&ptr, int32_t maxbytes) {
    int64_t id = ReadBufAdv<int64_t>(ptr);
```

[↑ Back to docs](column_def_cpp_docs.md)

### `ReadBufAdv`

```
std::shared_ptr<ColumnDef> ColumnDef::ReadAdv(const char *&ptr, int32_t maxbytes) {
    int64_t id = ReadBufAdv<int64_t>(ptr);
    std::shared_ptr<Dat...
```

[↑ Back to docs](column_def_cpp_docs.md)

### `Reason`

```
            if (!element_result) {
                return {nullptr, std::format("Fail to create element type for array. Reason: {}", fail_reason)};
  ...
```

[↑ Back to docs](column_def_cpp_docs.md)

### `raw_json`

```

    auto column_type = DataType::Deserialize(doc["column_type"].raw_json());
    int64_t column_id = doc["column_id"].get<int64_t>();
```

[↑ Back to docs](column_def_cpp_docs.md)

### `required`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](column_def_cpp_docs.md)

### `res`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](column_def_cpp_docs.md)

### `reserved`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](column_def_cpp_docs.md)

### `return`

```
            if (!type_info_ptr) {
                return {nullptr, "Fail to create decimal info."};
            }
```

[↑ Back to docs](column_def_cpp_docs.md)

### `rights`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](column_def_cpp_docs.md)


## S

### `SUCCESS`

```
    std::set<ConstraintType> constraints;
    if (simdjson::array constraints_json; doc["constraints"].get(constraints_json) == simdjson::SUCCESS) {
 ...
```

[↑ Back to docs](column_def_cpp_docs.md)

### `See`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](column_def_cpp_docs.md)

### `Serialize`

```
    nlohmann::json column_def_json;
    column_def_json["column_type"] = this->type()->Serialize();
    column_def_json["column_id"] = this->id();
```

[↑ Back to docs](column_def_cpp_docs.md)

### `SparseInfo`

```
        case LogicalType::kSparse: {
            const auto store_type = SparseInfo::ParseStoreType(index_param_list);
            type_info_ptr = Spa...
```

[↑ Back to docs](column_def_cpp_docs.md)

### `StringToConstraintType`

```

ConstraintType StringToConstraintType(const std::string &type) {
    auto iter = string_to_constraint_type.find(type);
```

[↑ Back to docs](column_def_cpp_docs.md)

### `scale`

```
        case LogicalType::kDecimal: {
            type_info_ptr = DecimalInfo::Make(column_type.precision, column_type.scale);
            if (!type_i...
```

[↑ Back to docs](column_def_cpp_docs.md)

### `second`

```
    if (iter != string_to_constraint_type.end()) {
        return iter->second;
    } else {
```

[↑ Back to docs](column_def_cpp_docs.md)

### `serialize`

```
#include "type/info/sparse_info.h"
#include "type/serialize.h"

```

[↑ Back to docs](column_def_cpp_docs.md)

### `set`

```
                     std::string column_name,
                     std::set<ConstraintType> constraints,
                     std::string comment,
```

[↑ Back to docs](column_def_cpp_docs.md)

### `shall`

```
            if (column_type.width <= 0) {
                return {nullptr, fmt::format("Embedding dimension column_type.width is {}, shall be positive...
```

[↑ Back to docs](column_def_cpp_docs.md)

### `shared_ptr`

```

std::pair<std::shared_ptr<DataType>, std::string>
ColumnType::GetDataTypeFromColumnType(const ColumnType &column_type, const std::vector<std::unique_...
```

[↑ Back to docs](column_def_cpp_docs.md)

### `simdjson`

```
std::shared_ptr<ColumnDef> ColumnDef::FromJson(std::string_view col_def_str) {
    simdjson::parser parser;
    simdjson::padded_string col_def_json(c...
```

[↑ Back to docs](column_def_cpp_docs.md)

### `size`

```
        case LogicalType::kArray: {
            if (column_type.element_types_.size() != 1) {
                return {nullptr, "ArrayInfo::Make: colum...
```

[↑ Back to docs](column_def_cpp_docs.md)

### `sizeof`

```
    int32_t size = 0;
    size += sizeof(int64_t); // id_
    size += column_type_->GetSizeInBytes();
```

[↑ Back to docs](column_def_cpp_docs.md)

### `software`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](column_def_cpp_docs.md)

### `sparse`

```
#include "type/info/embedding_info.h"
#include "type/info/sparse_info.h"
#include "type/serialize.h"
```

[↑ Back to docs](column_def_cpp_docs.md)

### `sparse_info`

```
#include "type/info/embedding_info.h"
#include "type/info/sparse_info.h"
#include "type/serialize.h"
```

[↑ Back to docs](column_def_cpp_docs.md)

### `specific`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](column_def_cpp_docs.md)

### `statement`

```
#include "expr/parsed_expr.h"
#include "statement/statement_common.h"
#include "type/data_type.h"
```

[↑ Back to docs](column_def_cpp_docs.md)

### `statement_common`

```
#include "expr/parsed_expr.h"
#include "statement/statement_common.h"
#include "type/data_type.h"
```

[↑ Back to docs](column_def_cpp_docs.md)

### `static_cast`

```
        for (auto item : constraints_json) {
            ConstraintType constraint = static_cast<ConstraintType>(static_cast<char>(item.get<char>()));...
```

[↑ Back to docs](column_def_cpp_docs.md)

### `std`

```

std::pair<std::shared_ptr<DataType>, std::string>
ColumnType::GetDataTypeFromColumnType(const ColumnType &column_type, const std::vector<std::unique_...
```

[↑ Back to docs](column_def_cpp_docs.md)

### `store_type`

```
        case LogicalType::kSparse: {
            const auto store_type = SparseInfo::ParseStoreType(index_param_list);
            type_info_ptr = Spa...
```

[↑ Back to docs](column_def_cpp_docs.md)

### `str`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](column_def_cpp_docs.md)

### `string`

```

std::pair<std::shared_ptr<DataType>, std::string>
ColumnType::GetDataTypeFromColumnType(const ColumnType &column_type, const std::vector<std::unique_...
```

[↑ Back to docs](column_def_cpp_docs.md)

### `string_to_constraint_type`

```

std::unordered_map<std::string, ConstraintType> string_to_constraint_type = {
    {"primary key", ConstraintType::kPrimaryKey},
```

[↑ Back to docs](column_def_cpp_docs.md)

### `string_view`

```

std::shared_ptr<ColumnDef> ColumnDef::FromJson(std::string_view col_def_str) {
    simdjson::parser parser;
```

[↑ Back to docs](column_def_cpp_docs.md)

### `stringstream`

```
std::string ColumnDef::ToString() const {
    std::stringstream ss;
    ss << name_ << " " << column_type_->ToString();
```

[↑ Back to docs](column_def_cpp_docs.md)

### `switch`

```
    std::shared_ptr<TypeInfo> type_info_ptr{};
    switch (column_type.logical_type_) {
        case LogicalType::kDecimal: {
```

[↑ Back to docs](column_def_cpp_docs.md)


## T

### `TODO`

```
      constraints_(std::move(constraints)), comment_(std::move(comment)), default_expr_(std::move(default_expr)) {
    // TODO: type check for default...
```

[↑ Back to docs](column_def_cpp_docs.md)

### `TableElement`

```
                     std::shared_ptr<ParsedExpr> default_expr)
    : TableElement(TableElementType::kColumn), id_(id), column_type_(std::move(column_t...
```

[↑ Back to docs](column_def_cpp_docs.md)

### `TableElementType`

```
                     std::shared_ptr<ParsedExpr> default_expr)
    : TableElement(TableElementType::kColumn), id_(id), column_type_(std::move(column_t...
```

[↑ Back to docs](column_def_cpp_docs.md)

### `ToJson`

```

nlohmann::json ColumnDef::ToJson() const {
    nlohmann::json column_def_json;
```

[↑ Back to docs](column_def_cpp_docs.md)

### `ToString`

```

std::string ConstrainTypeToString(ConstraintType type) {
    switch (type) {
```

[↑ Back to docs](column_def_cpp_docs.md)

### `TypeInfo`

```
ColumnType::GetDataTypeFromColumnType(const ColumnType &column_type, const std::vector<std::unique_ptr<InitParameter>> &index_param_list) {
    std::s...
```

[↑ Back to docs](column_def_cpp_docs.md)

### `the`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](column_def_cpp_docs.md)

### `third_party`

```
#define PARESER_USE_THIRD_PARTY_MODULE 1
import third_party;
#endif
```

[↑ Back to docs](column_def_cpp_docs.md)

### `this`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](column_def_cpp_docs.md)

### `true`

```
    }
    return true;
}
```

[↑ Back to docs](column_def_cpp_docs.md)

### `type`

```
#include "statement/statement_common.h"
#include "type/data_type.h"
#include "type/info/array_info.h"
```

[↑ Back to docs](column_def_cpp_docs.md)

### `type_`

```
ColumnType::GetDataTypeFromColumnType(const ColumnType &column_type, const std::vector<std::unique_ptr<InitParameter>> &index_param_list) {
    std::s...
```

[↑ Back to docs](column_def_cpp_docs.md)

### `type_info_ptr`

```
ColumnType::GetDataTypeFromColumnType(const ColumnType &column_type, const std::vector<std::unique_ptr<InitParameter>> &index_param_list) {
    std::s...
```

[↑ Back to docs](column_def_cpp_docs.md)


## U

### `Unexpected`

```
    }
    ParserError("Unexpected error.");
}
```

[↑ Back to docs](column_def_cpp_docs.md)

### `Unique`

```
    {"primary key", ConstraintType::kPrimaryKey},
    {"unique", ConstraintType::kUnique},
    {"null", ConstraintType::kNull},
```

[↑ Back to docs](column_def_cpp_docs.md)

### `Unless`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](column_def_cpp_docs.md)

### `uint8_t`

```
    size += (dynamic_cast<ConstantExpr *>(default_expr_.get()))->GetSizeInBytes();
    size += sizeof(uint8_t); // build_bloom_filter_
    return size...
```

[↑ Back to docs](column_def_cpp_docs.md)

### `under`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](column_def_cpp_docs.md)

### `unique`

```
std::pair<std::shared_ptr<DataType>, std::string>
ColumnType::GetDataTypeFromColumnType(const ColumnType &column_type, const std::vector<std::unique_p...
```

[↑ Back to docs](column_def_cpp_docs.md)

### `unique_ptr`

```
std::pair<std::shared_ptr<DataType>, std::string>
ColumnType::GetDataTypeFromColumnType(const ColumnType &column_type, const std::vector<std::unique_p...
```

[↑ Back to docs](column_def_cpp_docs.md)

### `unordered_map`

```

std::unordered_map<std::string, ConstraintType> string_to_constraint_type = {
    {"primary key", ConstraintType::kPrimaryKey},
```

[↑ Back to docs](column_def_cpp_docs.md)

### `use`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](column_def_cpp_docs.md)


## V

### `Version`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](column_def_cpp_docs.md)

### `vector`

```
std::pair<std::shared_ptr<DataType>, std::string>
ColumnType::GetDataTypeFromColumnType(const ColumnType &column_type, const std::vector<std::unique_p...
```

[↑ Back to docs](column_def_cpp_docs.md)

### `void`

```

void ColumnDef::WriteAdv(char *&ptr) const {
    WriteBufAdv(ptr, id_);
```

[↑ Back to docs](column_def_cpp_docs.md)


## W

### `WARRANTIES`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](column_def_cpp_docs.md)

### `WITHOUT`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](column_def_cpp_docs.md)

### `WriteAdv`

```

void ColumnDef::WriteAdv(char *&ptr) const {
    WriteBufAdv(ptr, id_);
```

[↑ Back to docs](column_def_cpp_docs.md)

### `WriteBufAdv`

```
void ColumnDef::WriteAdv(char *&ptr) const {
    WriteBufAdv(ptr, id_);
    column_type_->WriteAdv(ptr);
```

[↑ Back to docs](column_def_cpp_docs.md)

### `width`

```
        case LogicalType::kTensorArray: {
            if (column_type.width <= 0) {
                return {nullptr, fmt::format("Embedding dimension ...
```

[↑ Back to docs](column_def_cpp_docs.md)

### `with`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](column_def_cpp_docs.md)

### `writing`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](column_def_cpp_docs.md)

### `www`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](column_def_cpp_docs.md)


## Y

### `You`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](column_def_cpp_docs.md)

### `you`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](column_def_cpp_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
