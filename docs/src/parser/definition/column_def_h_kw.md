# Keywords Index: column_def.h

**Source:** `src/parser/definition/column_def.h`
**Total Keywords:** 160

---


## A

### `ANY`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](column_def_h_docs.md)

### `All`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](column_def_h_docs.md)

### `Apache`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](column_def_h_docs.md)

### `agreed`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](column_def_h_docs.md)

### `and`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](column_def_h_docs.md)

### `apache`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](column_def_h_docs.md)

### `applicable`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](column_def_h_docs.md)

### `auto`

```
    inline bool has_default_value() const {
        auto const_expr = std::dynamic_pointer_cast<ConstantExpr>(default_expr_);
        return const_exp...
```

[↑ Back to docs](column_def_h_docs.md)


## B

### `BASIS`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](column_def_h_docs.md)

### `bool`

```

    bool operator==(const ColumnDef &other) const;

```

[↑ Back to docs](column_def_h_docs.md)

### `build_bloom_filter_`

```
    std::shared_ptr<ParsedExpr> default_expr_{nullptr};
    bool build_bloom_filter_{};
};
```

[↑ Back to docs](column_def_h_docs.md)


## C

### `CONDITIONS`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](column_def_h_docs.md)

### `ColumnDef`

```

class ColumnDef : public TableElement {
public:
```

[↑ Back to docs](column_def_h_docs.md)

### `ColumnType`

```

struct ColumnType {
    LogicalType logical_type_;
```

[↑ Back to docs](column_def_h_docs.md)

### `ConstantExpr`

```
    inline bool has_default_value() const {
        auto const_expr = std::dynamic_pointer_cast<ConstantExpr>(default_expr_);
        return const_exp...
```

[↑ Back to docs](column_def_h_docs.md)

### `ConstrainTypeToString`

```

std::string ConstrainTypeToString(ConstraintType type);
ConstraintType StringToConstraintType(const std::string &type);
```

[↑ Back to docs](column_def_h_docs.md)

### `ConstraintType`

```

enum class ConstraintType : char {
    kNull,
```

[↑ Back to docs](column_def_h_docs.md)

### `Copyright`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](column_def_h_docs.md)

### `char`

```

enum class ConstraintType : char {
    kNull,
```

[↑ Back to docs](column_def_h_docs.md)

### `class`

```

enum class TableElementType {
    kConstraint,
```

[↑ Back to docs](column_def_h_docs.md)

### `col_def_str`

```
    nlohmann::json ToJson() const;
    static std::shared_ptr<ColumnDef> FromJson(std::string_view col_def_str);

```

[↑ Back to docs](column_def_h_docs.md)

### `column_name`

```
              std::shared_ptr<DataType> column_type,
              std::string column_name,
              std::set<ConstraintType> constraints,
```

[↑ Back to docs](column_def_h_docs.md)

### `column_type`

```
    static std::pair<std::shared_ptr<DataType>, std::string>
    GetDataTypeFromColumnType(const ColumnType &column_type, const std::vector<std::uniqu...
```

[↑ Back to docs](column_def_h_docs.md)

### `column_type_`

```

    inline const std::shared_ptr<DataType> &type() const { return column_type_; }

```

[↑ Back to docs](column_def_h_docs.md)

### `comment`

```
              std::set<ConstraintType> constraints,
              std::string comment,
              std::shared_ptr<ParsedExpr> default_expr = nullpt...
```

[↑ Back to docs](column_def_h_docs.md)

### `comment_`

```

    inline const std::string &comment() const { return comment_; }

```

[↑ Back to docs](column_def_h_docs.md)

### `compat`

```
#define PARESER_USE_STD_MODULE 1
import std.compat;
#endif
```

[↑ Back to docs](column_def_h_docs.md)

### `compliance`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](column_def_h_docs.md)

### `const`

```

#include "expr/constant_expr.h"
#include "expr/parsed_expr.h"
```

[↑ Back to docs](column_def_h_docs.md)

### `const_expr`

```
    inline bool has_default_value() const {
        auto const_expr = std::dynamic_pointer_cast<ConstantExpr>(default_expr_);
        return const_exp...
```

[↑ Back to docs](column_def_h_docs.md)

### `constant_expr`

```

#include "expr/constant_expr.h"
#include "expr/parsed_expr.h"
```

[↑ Back to docs](column_def_h_docs.md)

### `constraint_`

```
    std::vector<std::string> *names_ptr_{nullptr};
    ConstraintType constraint_{ConstraintType::kNotNull};
};
```

[↑ Back to docs](column_def_h_docs.md)

### `constraints`

```
              std::string column_name,
              std::set<ConstraintType> constraints,
              std::string comment,
```

[↑ Back to docs](column_def_h_docs.md)

### `constraints_`

```
    std::string name_{};
    std::set<ConstraintType> constraints_{};
    std::string comment_{};
```

[↑ Back to docs](column_def_h_docs.md)

### `copy`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](column_def_h_docs.md)


## D

### `DataType`

```
    int64_t scale;
    EmbeddingDataType embedding_type_;
    std::vector<std::unique_ptr<ColumnType>> element_types_;
```

[↑ Back to docs](column_def_h_docs.md)

### `data_type`

```
#include "expr/parsed_expr.h"
#include "type/data_type.h"
#include "type/logical_type.h"
```

[↑ Back to docs](column_def_h_docs.md)

### `default`

```
    explicit TableElement(TableElementType type) : type_(type) {}
    virtual ~TableElement() = default;
    TableElementType type_{TableElementType::...
```

[↑ Back to docs](column_def_h_docs.md)

### `default_expr`

```
              std::string comment,
              std::shared_ptr<ParsedExpr> default_expr = nullptr);

```

[↑ Back to docs](column_def_h_docs.md)

### `default_expr_`

```
    inline bool has_default_value() const {
        auto const_expr = std::dynamic_pointer_cast<ConstantExpr>(default_expr_);
        return const_exp...
```

[↑ Back to docs](column_def_h_docs.md)

### `default_value`

```

    inline bool has_default_value() const {
        auto const_expr = std::dynamic_pointer_cast<ConstantExpr>(default_expr_);
```

[↑ Back to docs](column_def_h_docs.md)

### `define`

```
#ifndef PARESER_USE_STD_MODULE
#define PARESER_USE_STD_MODULE 1
import std.compat;
```

[↑ Back to docs](column_def_h_docs.md)

### `delete`

```
    inline ~TableConstraint() override {
        delete names_ptr_;
        names_ptr_ = nullptr;
```

[↑ Back to docs](column_def_h_docs.md)

### `distributed`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](column_def_h_docs.md)

### `dynamic_pointer_cast`

```
    inline bool has_default_value() const {
        auto const_expr = std::dynamic_pointer_cast<ConstantExpr>(default_expr_);
        return const_exp...
```

[↑ Back to docs](column_def_h_docs.md)


## E

### `EmbeddingDataType`

```
    int64_t scale;
    EmbeddingDataType embedding_type_;
    std::vector<std::unique_ptr<ColumnType>> element_types_;
```

[↑ Back to docs](column_def_h_docs.md)

### `either`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](column_def_h_docs.md)

### `element_types_`

```
    EmbeddingDataType embedding_type_;
    std::vector<std::unique_ptr<ColumnType>> element_types_;
    ColumnType(LogicalType logical_type, int64_t w...
```

[↑ Back to docs](column_def_h_docs.md)

### `embedding_type`

```
    int64_t scale;
    EmbeddingDataType embedding_type_;
    std::vector<std::unique_ptr<ColumnType>> element_types_;
```

[↑ Back to docs](column_def_h_docs.md)

### `embedding_type_`

```
    int64_t scale;
    EmbeddingDataType embedding_type_;
    std::vector<std::unique_ptr<ColumnType>> element_types_;
```

[↑ Back to docs](column_def_h_docs.md)

### `endif`

```
import std.compat;
#endif

```

[↑ Back to docs](column_def_h_docs.md)

### `enum`

```

enum class TableElementType {
    kConstraint,
```

[↑ Back to docs](column_def_h_docs.md)

### `except`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](column_def_h_docs.md)

### `explicit`

```
public:
    explicit TableElement(TableElementType type) : type_(type) {}
    virtual ~TableElement() = default;
```

[↑ Back to docs](column_def_h_docs.md)

### `expr`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](column_def_h_docs.md)

### `express`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](column_def_h_docs.md)


## F

### `FromJson`

```
    nlohmann::json ToJson() const;
    static std::shared_ptr<ColumnDef> FromJson(std::string_view col_def_str);

```

[↑ Back to docs](column_def_h_docs.md)

### `file`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](column_def_h_docs.md)

### `for`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](column_def_h_docs.md)


## G

### `GetDataTypeFromColumnType`

```
    static std::pair<std::shared_ptr<DataType>, std::string>
    GetDataTypeFromColumnType(const ColumnType &column_type, const std::vector<std::uniqu...
```

[↑ Back to docs](column_def_h_docs.md)

### `GetSizeInBytes`

```

    int32_t GetSizeInBytes() const;

```

[↑ Back to docs](column_def_h_docs.md)

### `governing`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](column_def_h_docs.md)


## H

### `has_default_value`

```

    inline bool has_default_value() const {
        auto const_expr = std::dynamic_pointer_cast<ConstantExpr>(default_expr_);
```

[↑ Back to docs](column_def_h_docs.md)

### `https`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](column_def_h_docs.md)


## I

### `Inc`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](column_def_h_docs.md)

### `InfiniFlow`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](column_def_h_docs.md)

### `InitParameter`

```

struct InitParameter;

```

[↑ Back to docs](column_def_h_docs.md)

### `id_`

```

    [[nodiscard]] inline int64_t id() const { return id_; }

```

[↑ Back to docs](column_def_h_docs.md)

### `ifndef`

```

#ifndef PARESER_USE_STD_MODULE
#define PARESER_USE_STD_MODULE 1
```

[↑ Back to docs](column_def_h_docs.md)

### `implied`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](column_def_h_docs.md)

### `import`

```
#define PARESER_USE_STD_MODULE 1
import std.compat;
#endif
```

[↑ Back to docs](column_def_h_docs.md)

### `include`

```

#include "expr/constant_expr.h"
#include "expr/parsed_expr.h"
```

[↑ Back to docs](column_def_h_docs.md)

### `index_param_list`

```
    static std::pair<std::shared_ptr<DataType>, std::string>
    GetDataTypeFromColumnType(const ColumnType &column_type, const std::vector<std::uniqu...
```

[↑ Back to docs](column_def_h_docs.md)

### `infinity`

```

namespace infinity {

```

[↑ Back to docs](column_def_h_docs.md)

### `inline`

```

    inline ~TableConstraint() override {
        delete names_ptr_;
```

[↑ Back to docs](column_def_h_docs.md)

### `int32_t`

```

    int32_t GetSizeInBytes() const;

```

[↑ Back to docs](column_def_h_docs.md)

### `int64_t`

```
    LogicalType logical_type_;
    int64_t width;
    int64_t precision;
```

[↑ Back to docs](column_def_h_docs.md)


## J

### `json`

```

    nlohmann::json ToJson() const;
    static std::shared_ptr<ColumnDef> FromJson(std::string_view col_def_str);
```

[↑ Back to docs](column_def_h_docs.md)


## K

### `KIND`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](column_def_h_docs.md)


## L

### `LICENSE`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](column_def_h_docs.md)

### `License`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](column_def_h_docs.md)

### `Licensed`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](column_def_h_docs.md)

### `LiteralType`

```
        auto const_expr = std::dynamic_pointer_cast<ConstantExpr>(default_expr_);
        return const_expr != nullptr && const_expr->literal_type_ !=...
```

[↑ Back to docs](column_def_h_docs.md)

### `LogicalType`

```
struct ColumnType {
    LogicalType logical_type_;
    int64_t width;
```

[↑ Back to docs](column_def_h_docs.md)

### `language`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](column_def_h_docs.md)

### `law`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](column_def_h_docs.md)

### `licenses`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](column_def_h_docs.md)

### `limitations`

```
// See the License for the specific language governing permissions and
// limitations under the License.

```

[↑ Back to docs](column_def_h_docs.md)

### `literal_type_`

```
        auto const_expr = std::dynamic_pointer_cast<ConstantExpr>(default_expr_);
        return const_expr != nullptr && const_expr->literal_type_ !=...
```

[↑ Back to docs](column_def_h_docs.md)

### `logical_type`

```
#include "type/data_type.h"
#include "type/logical_type.h"
#include "type/type_info.h"
```

[↑ Back to docs](column_def_h_docs.md)

### `logical_type_`

```
struct ColumnType {
    LogicalType logical_type_;
    int64_t width;
```

[↑ Back to docs](column_def_h_docs.md)


## M

### `maxbytes`

```

    static std::shared_ptr<ColumnDef> ReadAdv(const char *&ptr, int32_t maxbytes);

```

[↑ Back to docs](column_def_h_docs.md)

### `may`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](column_def_h_docs.md)


## N

### `name`

```

namespace infinity {

```

[↑ Back to docs](column_def_h_docs.md)

### `name_`

```

    inline const std::string &name() const { return name_; }

```

[↑ Back to docs](column_def_h_docs.md)

### `names_ptr_`

```
    inline ~TableConstraint() override {
        delete names_ptr_;
        names_ptr_ = nullptr;
```

[↑ Back to docs](column_def_h_docs.md)

### `namespace`

```

namespace infinity {

```

[↑ Back to docs](column_def_h_docs.md)

### `nlohmann`

```

    nlohmann::json ToJson() const;
    static std::shared_ptr<ColumnDef> FromJson(std::string_view col_def_str);
```

[↑ Back to docs](column_def_h_docs.md)

### `nodiscard`

```

    [[nodiscard]] std::string ToString() const;

```

[↑ Back to docs](column_def_h_docs.md)

### `not`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](column_def_h_docs.md)

### `nullptr`

```
        delete names_ptr_;
        names_ptr_ = nullptr;
    }
```

[↑ Back to docs](column_def_h_docs.md)


## O

### `obtain`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](column_def_h_docs.md)

### `once`

```

#pragma once

```

[↑ Back to docs](column_def_h_docs.md)

### `operator`

```

    bool operator==(const ColumnDef &other) const;

```

[↑ Back to docs](column_def_h_docs.md)

### `org`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](column_def_h_docs.md)

### `other`

```

    bool operator==(const ColumnDef &other) const;

```

[↑ Back to docs](column_def_h_docs.md)

### `override`

```

    inline ~TableConstraint() override {
        delete names_ptr_;
```

[↑ Back to docs](column_def_h_docs.md)


## P

### `PARESER_USE_STD_MODULE`

```

#ifndef PARESER_USE_STD_MODULE
#define PARESER_USE_STD_MODULE 1
```

[↑ Back to docs](column_def_h_docs.md)

### `ParsedExpr`

```
              std::string comment,
              std::shared_ptr<ParsedExpr> default_expr = nullptr);

```

[↑ Back to docs](column_def_h_docs.md)

### `pair`

```
        : logical_type_(logical_type), width(width), precision(precision), scale(scale), embedding_type_(embedding_type) {}
    static std::pair<std::...
```

[↑ Back to docs](column_def_h_docs.md)

### `parsed_expr`

```
#include "expr/constant_expr.h"
#include "expr/parsed_expr.h"
#include "type/data_type.h"
```

[↑ Back to docs](column_def_h_docs.md)

### `permissions`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](column_def_h_docs.md)

### `pragma`

```

#pragma once

```

[↑ Back to docs](column_def_h_docs.md)

### `precision`

```
    int64_t width;
    int64_t precision;
    int64_t scale;
```

[↑ Back to docs](column_def_h_docs.md)

### `ptr`

```
    EmbeddingDataType embedding_type_;
    std::vector<std::unique_ptr<ColumnType>> element_types_;
    ColumnType(LogicalType logical_type, int64_t w...
```

[↑ Back to docs](column_def_h_docs.md)

### `public`

```
class TableElement {
public:
    explicit TableElement(TableElementType type) : type_(type) {}
```

[↑ Back to docs](column_def_h_docs.md)


## R

### `ReadAdv`

```

    static std::shared_ptr<ColumnDef> ReadAdv(const char *&ptr, int32_t maxbytes);

```

[↑ Back to docs](column_def_h_docs.md)

### `required`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](column_def_h_docs.md)

### `reserved`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](column_def_h_docs.md)

### `return`

```

    inline const std::string &name() const { return name_; }

```

[↑ Back to docs](column_def_h_docs.md)

### `rights`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](column_def_h_docs.md)


## S

### `See`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](column_def_h_docs.md)

### `StringToConstraintType`

```
std::string ConstrainTypeToString(ConstraintType type);
ConstraintType StringToConstraintType(const std::string &type);

```

[↑ Back to docs](column_def_h_docs.md)

### `scale`

```
    int64_t precision;
    int64_t scale;
    EmbeddingDataType embedding_type_;
```

[↑ Back to docs](column_def_h_docs.md)

### `set`

```
              std::string column_name,
              std::set<ConstraintType> constraints,
              std::string comment,
```

[↑ Back to docs](column_def_h_docs.md)

### `shared_ptr`

```
        : logical_type_(logical_type), width(width), precision(precision), scale(scale), embedding_type_(embedding_type) {}
    static std::pair<std::...
```

[↑ Back to docs](column_def_h_docs.md)

### `software`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](column_def_h_docs.md)

### `specific`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](column_def_h_docs.md)

### `static`

```
        : logical_type_(logical_type), width(width), precision(precision), scale(scale), embedding_type_(embedding_type) {}
    static std::pair<std::...
```

[↑ Back to docs](column_def_h_docs.md)

### `std`

```
#define PARESER_USE_STD_MODULE 1
import std.compat;
#endif
```

[↑ Back to docs](column_def_h_docs.md)

### `string`

```

std::string ConstrainTypeToString(ConstraintType type);
ConstraintType StringToConstraintType(const std::string &type);
```

[↑ Back to docs](column_def_h_docs.md)

### `string_view`

```
    nlohmann::json ToJson() const;
    static std::shared_ptr<ColumnDef> FromJson(std::string_view col_def_str);

```

[↑ Back to docs](column_def_h_docs.md)

### `struct`

```

struct InitParameter;

```

[↑ Back to docs](column_def_h_docs.md)


## T

### `TableConstraint`

```

class TableConstraint : public TableElement {
public:
```

[↑ Back to docs](column_def_h_docs.md)

### `TableElement`

```

enum class TableElementType {
    kConstraint,
```

[↑ Back to docs](column_def_h_docs.md)

### `TableElementType`

```

enum class TableElementType {
    kConstraint,
```

[↑ Back to docs](column_def_h_docs.md)

### `ToJson`

```

    nlohmann::json ToJson() const;
    static std::shared_ptr<ColumnDef> FromJson(std::string_view col_def_str);
```

[↑ Back to docs](column_def_h_docs.md)

### `ToString`

```

std::string ConstrainTypeToString(ConstraintType type);
ConstraintType StringToConstraintType(const std::string &type);
```

[↑ Back to docs](column_def_h_docs.md)

### `the`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](column_def_h_docs.md)

### `this`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](column_def_h_docs.md)

### `type`

```
#include "expr/parsed_expr.h"
#include "type/data_type.h"
#include "type/logical_type.h"
```

[↑ Back to docs](column_def_h_docs.md)

### `type_`

```
#include "type/logical_type.h"
#include "type/type_info.h"

```

[↑ Back to docs](column_def_h_docs.md)

### `type_info`

```
#include "type/logical_type.h"
#include "type/type_info.h"

```

[↑ Back to docs](column_def_h_docs.md)


## U

### `Unless`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](column_def_h_docs.md)

### `under`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](column_def_h_docs.md)

### `unique_ptr`

```
    EmbeddingDataType embedding_type_;
    std::vector<std::unique_ptr<ColumnType>> element_types_;
    ColumnType(LogicalType logical_type, int64_t w...
```

[↑ Back to docs](column_def_h_docs.md)

### `use`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](column_def_h_docs.md)


## V

### `Version`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](column_def_h_docs.md)

### `vector`

```
    EmbeddingDataType embedding_type_;
    std::vector<std::unique_ptr<ColumnType>> element_types_;
    ColumnType(LogicalType logical_type, int64_t w...
```

[↑ Back to docs](column_def_h_docs.md)

### `virtual`

```
    explicit TableElement(TableElementType type) : type_(type) {}
    virtual ~TableElement() = default;
    TableElementType type_{TableElementType::...
```

[↑ Back to docs](column_def_h_docs.md)

### `void`

```

    void WriteAdv(char *&ptr) const;

```

[↑ Back to docs](column_def_h_docs.md)


## W

### `WARRANTIES`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](column_def_h_docs.md)

### `WITHOUT`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](column_def_h_docs.md)

### `WriteAdv`

```

    void WriteAdv(char *&ptr) const;

```

[↑ Back to docs](column_def_h_docs.md)

### `width`

```
    LogicalType logical_type_;
    int64_t width;
    int64_t precision;
```

[↑ Back to docs](column_def_h_docs.md)

### `with`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](column_def_h_docs.md)

### `writing`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](column_def_h_docs.md)

### `www`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](column_def_h_docs.md)


## Y

### `You`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](column_def_h_docs.md)

### `you`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](column_def_h_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
