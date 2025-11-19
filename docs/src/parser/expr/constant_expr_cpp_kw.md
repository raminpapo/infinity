# Keywords Index: constant_expr.cpp

**Source:** `src/parser/expr/constant_expr.cpp`
**Total Keywords:** 231

---


## A

### `ANY`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](constant_expr_cpp_docs.md)

### `All`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](constant_expr_cpp_docs.md)

### `Apache`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](constant_expr_cpp_docs.md)

### `agreed`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](constant_expr_cpp_docs.md)

### `and`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](constant_expr_cpp_docs.md)

### `apache`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](constant_expr_cpp_docs.md)

### `applicable`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](constant_expr_cpp_docs.md)

### `array`

```
    constant_expr.date_value_ = nullptr;
    long_array_ = std::move(constant_expr.long_array_);
    double_array_ = std::move(constant_expr.double_ar...
```

[↑ Back to docs](constant_expr_cpp_docs.md)

### `auto`

```
            size += sizeof(int64_t);
            for (const auto &val : sub_array_array_) {
                size += val->GetSizeInBytes();
```

[↑ Back to docs](constant_expr_cpp_docs.md)


## B

### `BASIS`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](constant_expr_cpp_docs.md)

### `back`

```
            }
            ss << '[' << sub_array_array_.back()->ToString() << ']';
            return ss.str();
```

[↑ Back to docs](constant_expr_cpp_docs.md)

### `begin`

```
            // bit sparse vec
            std::sort(long_sparse_array_.first.begin(), long_sparse_array_.first.end());
        } else {
```

[↑ Back to docs](constant_expr_cpp_docs.md)

### `bit`

```
        if (long_sparse_array_.second.empty()) {
            // bit sparse vec
            std::sort(long_sparse_array_.first.begin(), long_sparse_arr...
```

[↑ Back to docs](constant_expr_cpp_docs.md)

### `bool`

```
    literal_type_ = constant_expr.literal_type_;
    bool_value_ = constant_expr.bool_value_;
    integer_value_ = constant_expr.integer_value_;
```

[↑ Back to docs](constant_expr_cpp_docs.md)

### `bool_value`

```
    literal_type_ = constant_expr.literal_type_;
    bool_value_ = constant_expr.bool_value_;
    integer_value_ = constant_expr.integer_value_;
```

[↑ Back to docs](constant_expr_cpp_docs.md)

### `bool_value_`

```
    literal_type_ = constant_expr.literal_type_;
    bool_value_ = constant_expr.bool_value_;
    integer_value_ = constant_expr.integer_value_;
```

[↑ Back to docs](constant_expr_cpp_docs.md)

### `break`

```
            free(str_value_);
            break;
        }
```

[↑ Back to docs](constant_expr_cpp_docs.md)


## C

### `CONDITIONS`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](constant_expr_cpp_docs.md)

### `ColumnDef`

```

void ConstantExpr::TrySortSparseVec(const ColumnDef *col_def) {
    if (literal_type_ != LiteralType::kLongSparseArray && literal_type_ != LiteralTyp...
```

[↑ Back to docs](constant_expr_cpp_docs.md)

### `ConstantExpr`

```

ConstantExpr::ConstantExpr(ConstantExpr &&constant_expr) noexcept : ParsedExpr(ParsedExprType::kConstant) {
    literal_type_ = constant_expr.literal...
```

[↑ Back to docs](constant_expr_cpp_docs.md)

### `Copyright`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](constant_expr_cpp_docs.md)

### `c_str`

```
            std::string str_value = ReadBufAdv<std::string>(ptr);
            const_expr->str_value_ = strdup(str_value.c_str());
            break;
```

[↑ Back to docs](constant_expr_cpp_docs.md)

### `case`

```
    switch (literal_type_) {
        case LiteralType::kString: {
            free(str_value_);
```

[↑ Back to docs](constant_expr_cpp_docs.md)

### `char`

```
        case LiteralType::kIntegerArray: {
            EmbeddingType embedding((char *)(long_array_.data()), false);
            return EmbeddingType:...
```

[↑ Back to docs](constant_expr_cpp_docs.md)

### `col_def`

```

void ConstantExpr::TrySortSparseVec(const ColumnDef *col_def) {
    if (literal_type_ != LiteralType::kLongSparseArray && literal_type_ != LiteralTyp...
```

[↑ Back to docs](constant_expr_cpp_docs.md)

### `column_def`

```
#include "cstring"
#include "definition/column_def.h"
#include "expr/parsed_expr.h"
```

[↑ Back to docs](constant_expr_cpp_docs.md)

### `compat`

```
#define PARESER_USE_STD_MODULE 1
import std.compat;
#endif
```

[↑ Back to docs](constant_expr_cpp_docs.md)

### `compliance`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](constant_expr_cpp_docs.md)

### `const`

```

#include "constant_expr.h"
#include "cstring"
```

[↑ Back to docs](constant_expr_cpp_docs.md)

### `const_expr`

```
    LiteralType literal_type = ReadBufAdv<LiteralType>(ptr);
    auto const_expr = new ConstantExpr(literal_type);
    switch (literal_type) {
```

[↑ Back to docs](constant_expr_cpp_docs.md)

### `constant`

```

#include "constant_expr.h"
#include "cstring"
```

[↑ Back to docs](constant_expr_cpp_docs.md)

### `constant_expr`

```

#include "constant_expr.h"
#include "cstring"
```

[↑ Back to docs](constant_expr_cpp_docs.md)

### `constant_expr_json`

```
    simdjson::parser parser;
    simdjson::padded_string constant_expr_json(constant_expr_str);
    simdjson::document doc = parser.iterate(constant_e...
```

[↑ Back to docs](constant_expr_cpp_docs.md)

### `constant_expr_str`

```

std::shared_ptr<ParsedExpr> ConstantExpr::Deserialize(std::string_view constant_expr_str) {
    simdjson::parser parser;
```

[↑ Back to docs](constant_expr_cpp_docs.md)

### `copy`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](constant_expr_cpp_docs.md)

### `cstring`

```
#include "constant_expr.h"
#include "cstring"
#include "definition/column_def.h"
```

[↑ Back to docs](constant_expr_cpp_docs.md)

### `curly_brackets_array_`

```
    double_sparse_array_ = std::move(constant_expr.double_sparse_array_);
    curly_brackets_array_ = std::move(constant_expr.curly_brackets_array_);
...
```

[↑ Back to docs](constant_expr_cpp_docs.md)


## D

### `Deserialize`

```

std::shared_ptr<ParsedExpr> ConstantExpr::Deserialize(std::string_view constant_expr_str) {
    simdjson::parser parser;
```

[↑ Back to docs](constant_expr_cpp_docs.md)

### `data`

```
        case LiteralType::kIntegerArray: {
            EmbeddingType embedding((char *)(long_array_.data()), false);
            return EmbeddingType:...
```

[↑ Back to docs](constant_expr_cpp_docs.md)

### `data_type`

```
    if (col_def != nullptr) {
        auto data_type = col_def->type()->type();
        if (data_type != LogicalType::kSparse) {
```

[↑ Back to docs](constant_expr_cpp_docs.md)

### `date_value`

```
    interval_type_ = constant_expr.interval_type_;
    date_value_ = constant_expr.date_value_;
    constant_expr.date_value_ = nullptr;
```

[↑ Back to docs](constant_expr_cpp_docs.md)

### `date_value_`

```
    interval_type_ = constant_expr.interval_type_;
    date_value_ = constant_expr.date_value_;
    constant_expr.date_value_ = nullptr;
```

[↑ Back to docs](constant_expr_cpp_docs.md)

### `datetime`

```
#include "parser_assert.h"
#include "type/datetime/interval_type.h"
#include "type/info/sparse_info.h"
```

[↑ Back to docs](constant_expr_cpp_docs.md)

### `days`

```
                case TimeUnit::kDay: {
                    return fmt::format("{} days", integer_value_);
                }
```

[↑ Back to docs](constant_expr_cpp_docs.md)

### `default`

```
        }
        default:
            break;
```

[↑ Back to docs](constant_expr_cpp_docs.md)

### `define`

```
#ifndef PARESER_USE_STD_MODULE
#define PARESER_USE_STD_MODULE 1
import std.compat;
```

[↑ Back to docs](constant_expr_cpp_docs.md)

### `definition`

```
#include "cstring"
#include "definition/column_def.h"
#include "expr/parsed_expr.h"
```

[↑ Back to docs](constant_expr_cpp_docs.md)

### `detail`

```
        case LiteralType::kSubArrayArray: {
            nlohmann::json sub_array_j(nlohmann::detail::value_t::array);
            for (const auto &val...
```

[↑ Back to docs](constant_expr_cpp_docs.md)

### `distributed`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](constant_expr_cpp_docs.md)

### `doc`

```
    simdjson::padded_string constant_expr_json(constant_expr_str);
    simdjson::document doc = parser.iterate(constant_expr_json);
    LiteralType li...
```

[↑ Back to docs](constant_expr_cpp_docs.md)

### `document`

```
    simdjson::padded_string constant_expr_json(constant_expr_str);
    simdjson::document doc = parser.iterate(constant_expr_json);
    LiteralType li...
```

[↑ Back to docs](constant_expr_cpp_docs.md)

### `double`

```
    integer_value_ = constant_expr.integer_value_;
    double_value_ = constant_expr.double_value_;
    str_value_ = constant_expr.str_value_;
```

[↑ Back to docs](constant_expr_cpp_docs.md)

### `double_array_`

```
    long_array_ = std::move(constant_expr.long_array_);
    double_array_ = std::move(constant_expr.double_array_);
    sub_array_array_ = std::move(c...
```

[↑ Back to docs](constant_expr_cpp_docs.md)

### `double_sparse_array_`

```
    long_sparse_array_ = std::move(constant_expr.long_sparse_array_);
    double_sparse_array_ = std::move(constant_expr.double_sparse_array_);
    cu...
```

[↑ Back to docs](constant_expr_cpp_docs.md)

### `double_value`

```
    integer_value_ = constant_expr.integer_value_;
    double_value_ = constant_expr.double_value_;
    str_value_ = constant_expr.str_value_;
```

[↑ Back to docs](constant_expr_cpp_docs.md)

### `double_value_`

```
    integer_value_ = constant_expr.integer_value_;
    double_value_ = constant_expr.double_value_;
    str_value_ = constant_expr.str_value_;
```

[↑ Back to docs](constant_expr_cpp_docs.md)


## E

### `Embedding2String`

```
            EmbeddingType embedding((char *)(long_array_.data()), false);
            return EmbeddingType::Embedding2String(embedding, EmbeddingDataT...
```

[↑ Back to docs](constant_expr_cpp_docs.md)

### `EmbeddingDataType`

```
            EmbeddingType embedding((char *)(long_array_.data()), false);
            return EmbeddingType::Embedding2String(embedding, EmbeddingDataT...
```

[↑ Back to docs](constant_expr_cpp_docs.md)

### `EmbeddingType`

```
        case LiteralType::kIntegerArray: {
            EmbeddingType embedding((char *)(long_array_.data()), false);
            return EmbeddingType:...
```

[↑ Back to docs](constant_expr_cpp_docs.md)

### `either`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](constant_expr_cpp_docs.md)

### `else`

```
            std::sort(long_sparse_array_.first.begin(), long_sparse_array_.first.end());
        } else {
            std::vector<std::pair<int64_t, i...
```

[↑ Back to docs](constant_expr_cpp_docs.md)

### `embedding`

```
        case LiteralType::kIntegerArray: {
            EmbeddingType embedding((char *)(long_array_.data()), false);
            return EmbeddingType:...
```

[↑ Back to docs](constant_expr_cpp_docs.md)

### `emplace_back`

```
            for (const auto &val : sub_array_array_) {
                sub_array_j.emplace_back(val->Serialize());
            }
```

[↑ Back to docs](constant_expr_cpp_docs.md)

### `empty`

```
    if (literal_type_ == LiteralType::kLongSparseArray) {
        if (long_sparse_array_.second.empty()) {
            // bit sparse vec
```

[↑ Back to docs](constant_expr_cpp_docs.md)

### `end`

```
import std.compat;
#endif

```

[↑ Back to docs](constant_expr_cpp_docs.md)

### `endif`

```
import std.compat;
#endif

```

[↑ Back to docs](constant_expr_cpp_docs.md)

### `except`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](constant_expr_cpp_docs.md)

### `expr`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](constant_expr_cpp_docs.md)

### `express`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](constant_expr_cpp_docs.md)

### `expression`

```
    maxbytes = ptr_end - ptr;
    ParserAssert(maxbytes >= 0, "ptr goes out of range when reading constant expression");
    return std::shared_ptr<Pa...
```

[↑ Back to docs](constant_expr_cpp_docs.md)


## F

### `false`

```
        case LiteralType::kIntegerArray: {
            EmbeddingType embedding((char *)(long_array_.data()), false);
            return EmbeddingType:...
```

[↑ Back to docs](constant_expr_cpp_docs.md)

### `file`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](constant_expr_cpp_docs.md)

### `first`

```
        case LiteralType::kLongSparseArray: {
            size_t nnz = long_sparse_array_.first.size();
            return SparseT::Sparse2StringT2(lo...
```

[↑ Back to docs](constant_expr_cpp_docs.md)

### `fmt`

```
        case LiteralType::kBoolean:
            return fmt::format("{}", bool_value_);
        case LiteralType::kDouble:
```

[↑ Back to docs](constant_expr_cpp_docs.md)

### `for`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](constant_expr_cpp_docs.md)

### `format`

```
        case LiteralType::kBoolean:
            return fmt::format("{}", bool_value_);
        case LiteralType::kDouble:
```

[↑ Back to docs](constant_expr_cpp_docs.md)

### `free`

```
        case LiteralType::kString: {
            free(str_value_);
            break;
```

[↑ Back to docs](constant_expr_cpp_docs.md)


## G

### `GetSizeInBytes`

```

int32_t ConstantExpr::GetSizeInBytes() const {
    int32_t size = sizeof(LiteralType);
```

[↑ Back to docs](constant_expr_cpp_docs.md)

### `get`

```
    simdjson::document doc = parser.iterate(constant_expr_json);
    LiteralType literal_type = (LiteralType)(int32_t)doc["type"].get<int32_t>();
    ...
```

[↑ Back to docs](constant_expr_cpp_docs.md)

### `goes`

```
    maxbytes = ptr_end - ptr;
    ParserAssert(maxbytes >= 0, "ptr goes out of range when reading constant expression");
    return std::shared_ptr<Pa...
```

[↑ Back to docs](constant_expr_cpp_docs.md)

### `governing`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](constant_expr_cpp_docs.md)


## H

### `hours`

```
                case TimeUnit::kHour: {
                    return fmt::format("{} hours", integer_value_);
                }
```

[↑ Back to docs](constant_expr_cpp_docs.md)

### `https`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](constant_expr_cpp_docs.md)


## I

### `Inc`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](constant_expr_cpp_docs.md)

### `InfiniFlow`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](constant_expr_cpp_docs.md)

### `Interval`

```
        }
        case LiteralType::kInterval: {
            switch (interval_type_) {
```

[↑ Back to docs](constant_expr_cpp_docs.md)

### `Invalid`

```
                default: {
                    ParserError("Invalid interval type.");
                }
```

[↑ Back to docs](constant_expr_cpp_docs.md)

### `ifndef`

```

#ifndef PARESER_USE_STD_MODULE
#define PARESER_USE_STD_MODULE 1
```

[↑ Back to docs](constant_expr_cpp_docs.md)

### `implied`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](constant_expr_cpp_docs.md)

### `import`

```
#define PARESER_USE_STD_MODULE 1
import std.compat;
#endif
```

[↑ Back to docs](constant_expr_cpp_docs.md)

### `include`

```

#include "constant_expr.h"
#include "cstring"
```

[↑ Back to docs](constant_expr_cpp_docs.md)

### `indices`

```
            nlohmann::json sub_array_j;
            sub_array_j["indices"] = long_sparse_array_.first;
            sub_array_j["data"] = long_sparse_a...
```

[↑ Back to docs](constant_expr_cpp_docs.md)

### `infinity`

```

namespace infinity {

```

[↑ Back to docs](constant_expr_cpp_docs.md)

### `info`

```
#include "type/datetime/interval_type.h"
#include "type/info/sparse_info.h"
#include "type/internal_types.h"
```

[↑ Back to docs](constant_expr_cpp_docs.md)

### `int32_t`

```

int32_t ConstantExpr::GetSizeInBytes() const {
    int32_t size = sizeof(LiteralType);
```

[↑ Back to docs](constant_expr_cpp_docs.md)

### `int64_t`

```
        case LiteralType::kInteger: {
            size += sizeof(int64_t);
            break;
```

[↑ Back to docs](constant_expr_cpp_docs.md)

### `integer_value`

```
    bool_value_ = constant_expr.bool_value_;
    integer_value_ = constant_expr.integer_value_;
    double_value_ = constant_expr.double_value_;
```

[↑ Back to docs](constant_expr_cpp_docs.md)

### `integer_value_`

```
    bool_value_ = constant_expr.bool_value_;
    integer_value_ = constant_expr.integer_value_;
    double_value_ = constant_expr.double_value_;
```

[↑ Back to docs](constant_expr_cpp_docs.md)

### `internal_types`

```
#include "type/info/sparse_info.h"
#include "type/internal_types.h"
#include "type/serialize.h"
```

[↑ Back to docs](constant_expr_cpp_docs.md)

### `interval`

```
#include "parser_assert.h"
#include "type/datetime/interval_type.h"
#include "type/info/sparse_info.h"
```

[↑ Back to docs](constant_expr_cpp_docs.md)

### `interval_type`

```
#include "parser_assert.h"
#include "type/datetime/interval_type.h"
#include "type/info/sparse_info.h"
```

[↑ Back to docs](constant_expr_cpp_docs.md)

### `interval_type_`

```
    constant_expr.str_value_ = nullptr;
    interval_type_ = constant_expr.interval_type_;
    date_value_ = constant_expr.date_value_;
```

[↑ Back to docs](constant_expr_cpp_docs.md)

### `iterate`

```
    simdjson::padded_string constant_expr_json(constant_expr_str);
    simdjson::document doc = parser.iterate(constant_expr_json);
    LiteralType li...
```

[↑ Back to docs](constant_expr_cpp_docs.md)


## J

### `JSON`

```
        case LiteralType::kInterval: {
            ParserError("Interval type is not supported in JSON serialization");
        }
```

[↑ Back to docs](constant_expr_cpp_docs.md)

### `json`

```

nlohmann::json ConstantExpr::Serialize() const {
    nlohmann::json j;
```

[↑ Back to docs](constant_expr_cpp_docs.md)


## K

### `KIND`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](constant_expr_cpp_docs.md)


## L

### `LICENSE`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](constant_expr_cpp_docs.md)

### `License`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](constant_expr_cpp_docs.md)

### `Licensed`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](constant_expr_cpp_docs.md)

### `LiteralType`

```
    switch (literal_type_) {
        case LiteralType::kString: {
            free(str_value_);
```

[↑ Back to docs](constant_expr_cpp_docs.md)

### `LogicalType`

```
        auto data_type = col_def->type()->type();
        if (data_type != LogicalType::kSparse) {
            return;
```

[↑ Back to docs](constant_expr_cpp_docs.md)

### `language`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](constant_expr_cpp_docs.md)

### `law`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](constant_expr_cpp_docs.md)

### `len`

```
            std::stringstream ss;
            size_t len = sub_array_array_.size();
            if (len <= 0) {
```

[↑ Back to docs](constant_expr_cpp_docs.md)

### `length`

```
            if (len <= 0) {
                ParserError("Invalid array array length");
            }
```

[↑ Back to docs](constant_expr_cpp_docs.md)

### `licenses`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](constant_expr_cpp_docs.md)

### `limitations`

```
// See the License for the specific language governing permissions and
// limitations under the License.

```

[↑ Back to docs](constant_expr_cpp_docs.md)

### `literal_type`

```
ConstantExpr::ConstantExpr(ConstantExpr &&constant_expr) noexcept : ParsedExpr(ParsedExprType::kConstant) {
    literal_type_ = constant_expr.literal_...
```

[↑ Back to docs](constant_expr_cpp_docs.md)

### `literal_type_`

```
ConstantExpr::ConstantExpr(ConstantExpr &&constant_expr) noexcept : ParsedExpr(ParsedExprType::kConstant) {
    literal_type_ = constant_expr.literal_...
```

[↑ Back to docs](constant_expr_cpp_docs.md)

### `long_array_`

```
    constant_expr.date_value_ = nullptr;
    long_array_ = std::move(constant_expr.long_array_);
    double_array_ = std::move(constant_expr.double_ar...
```

[↑ Back to docs](constant_expr_cpp_docs.md)

### `long_sparse_array_`

```
    sub_array_array_ = std::move(constant_expr.sub_array_array_);
    long_sparse_array_ = std::move(constant_expr.long_sparse_array_);
    double_spa...
```

[↑ Back to docs](constant_expr_cpp_docs.md)


## M

### `maxbytes`

```

std::shared_ptr<ParsedExpr> ConstantExpr::ReadAdv(const char *&ptr, int32_t maxbytes) {
    const char *const ptr_end = ptr + maxbytes;
```

[↑ Back to docs](constant_expr_cpp_docs.md)

### `may`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](constant_expr_cpp_docs.md)

### `minutes`

```
                case TimeUnit::kMinute: {
                    return fmt::format("{} minutes", integer_value_);
                }
```

[↑ Back to docs](constant_expr_cpp_docs.md)

### `months`

```
                case TimeUnit::kMonth: {
                    return fmt::format("{} months", integer_value_);
                }
```

[↑ Back to docs](constant_expr_cpp_docs.md)

### `move`

```
    constant_expr.date_value_ = nullptr;
    long_array_ = std::move(constant_expr.long_array_);
    double_array_ = std::move(constant_expr.double_ar...
```

[↑ Back to docs](constant_expr_cpp_docs.md)


## N

### `Null`

```
            return fmt::format("{}", integer_value_);
        case LiteralType::kNull: {
            return fmt::format("Null");
```

[↑ Back to docs](constant_expr_cpp_docs.md)

### `namespace`

```

namespace infinity {

```

[↑ Back to docs](constant_expr_cpp_docs.md)

### `new`

```
    LiteralType literal_type = ReadBufAdv<LiteralType>(ptr);
    auto const_expr = new ConstantExpr(literal_type);
    switch (literal_type) {
```

[↑ Back to docs](constant_expr_cpp_docs.md)

### `nlohmann`

```

nlohmann::json ConstantExpr::Serialize() const {
    nlohmann::json j;
```

[↑ Back to docs](constant_expr_cpp_docs.md)

### `nnz`

```
        case LiteralType::kLongSparseArray: {
            size_t nnz = long_sparse_array_.first.size();
            return SparseT::Sparse2StringT2(lo...
```

[↑ Back to docs](constant_expr_cpp_docs.md)

### `noexcept`

```

ConstantExpr::ConstantExpr(ConstantExpr &&constant_expr) noexcept : ParsedExpr(ParsedExprType::kConstant) {
    literal_type_ = constant_expr.literal...
```

[↑ Back to docs](constant_expr_cpp_docs.md)

### `not`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](constant_expr_cpp_docs.md)

### `nullptr`

```
    str_value_ = constant_expr.str_value_;
    constant_expr.str_value_ = nullptr;
    interval_type_ = constant_expr.interval_type_;
```

[↑ Back to docs](constant_expr_cpp_docs.md)


## O

### `obtain`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](constant_expr_cpp_docs.md)

### `org`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](constant_expr_cpp_docs.md)

### `oss`

```
        case LiteralType::kCurlyBracketsArray: {
            std::ostringstream oss;
            oss << '{';
```

[↑ Back to docs](constant_expr_cpp_docs.md)

### `ostringstream`

```
        case LiteralType::kCurlyBracketsArray: {
            std::ostringstream oss;
            oss << '{';
```

[↑ Back to docs](constant_expr_cpp_docs.md)

### `out`

```
    maxbytes = ptr_end - ptr;
    ParserAssert(maxbytes >= 0, "ptr goes out of range when reading constant expression");
    return std::shared_ptr<Pa...
```

[↑ Back to docs](constant_expr_cpp_docs.md)


## P

### `PARESER_USE_STD_MODULE`

```

#ifndef PARESER_USE_STD_MODULE
#define PARESER_USE_STD_MODULE 1
```

[↑ Back to docs](constant_expr_cpp_docs.md)

### `PARESER_USE_THIRD_PARTY_MODULE`

```

#ifndef PARESER_USE_THIRD_PARTY_MODULE
#define PARESER_USE_THIRD_PARTY_MODULE 1
```

[↑ Back to docs](constant_expr_cpp_docs.md)

### `ParsedExpr`

```

ConstantExpr::ConstantExpr(ConstantExpr &&constant_expr) noexcept : ParsedExpr(ParsedExprType::kConstant) {
    literal_type_ = constant_expr.literal...
```

[↑ Back to docs](constant_expr_cpp_docs.md)

### `ParsedExprType`

```

ConstantExpr::ConstantExpr(ConstantExpr &&constant_expr) noexcept : ParsedExpr(ParsedExprType::kConstant) {
    literal_type_ = constant_expr.literal...
```

[↑ Back to docs](constant_expr_cpp_docs.md)

### `ParserAssert`

```
    maxbytes = ptr_end - ptr;
    ParserAssert(maxbytes >= 0, "ptr goes out of range when reading constant expression");
    return std::shared_ptr<Pa...
```

[↑ Back to docs](constant_expr_cpp_docs.md)

### `ParserError`

```
                default: {
                    ParserError("Invalid interval type.");
                }
```

[↑ Back to docs](constant_expr_cpp_docs.md)

### `padded_string`

```
    simdjson::parser parser;
    simdjson::padded_string constant_expr_json(constant_expr_str);
    simdjson::document doc = parser.iterate(constant_e...
```

[↑ Back to docs](constant_expr_cpp_docs.md)

### `pair`

```
        } else {
            std::vector<std::pair<int64_t, int64_t>> pairs;
            for (size_t i = 0; i < long_sparse_array_.first.size(); ++i) ...
```

[↑ Back to docs](constant_expr_cpp_docs.md)

### `pairs`

```
        } else {
            std::vector<std::pair<int64_t, int64_t>> pairs;
            for (size_t i = 0; i < long_sparse_array_.first.size(); ++i) ...
```

[↑ Back to docs](constant_expr_cpp_docs.md)

### `parsed_expr`

```
#include "definition/column_def.h"
#include "expr/parsed_expr.h"
#include "parser_assert.h"
```

[↑ Back to docs](constant_expr_cpp_docs.md)

### `parser`

```
#include "expr/parsed_expr.h"
#include "parser_assert.h"
#include "type/datetime/interval_type.h"
```

[↑ Back to docs](constant_expr_cpp_docs.md)

### `parser_assert`

```
#include "expr/parsed_expr.h"
#include "parser_assert.h"
#include "type/datetime/interval_type.h"
```

[↑ Back to docs](constant_expr_cpp_docs.md)

### `permissions`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](constant_expr_cpp_docs.md)

### `ptr`

```
    str_value_ = constant_expr.str_value_;
    constant_expr.str_value_ = nullptr;
    interval_type_ = constant_expr.interval_type_;
```

[↑ Back to docs](constant_expr_cpp_docs.md)

### `ptr_end`

```
std::shared_ptr<ParsedExpr> ConstantExpr::ReadAdv(const char *&ptr, int32_t maxbytes) {
    const char *const ptr_end = ptr + maxbytes;
    LiteralTyp...
```

[↑ Back to docs](constant_expr_cpp_docs.md)

### `push_back`

```
                int64_t val = ReadBufAdv<int64_t>(ptr);
                const_expr->long_array_.push_back(val);
            }
```

[↑ Back to docs](constant_expr_cpp_docs.md)


## R

### `ReadAdv`

```

std::shared_ptr<ParsedExpr> ConstantExpr::ReadAdv(const char *&ptr, int32_t maxbytes) {
    const char *const ptr_end = ptr + maxbytes;
```

[↑ Back to docs](constant_expr_cpp_docs.md)

### `ReadBufAdv`

```
    const char *const ptr_end = ptr + maxbytes;
    LiteralType literal_type = ReadBufAdv<LiteralType>(ptr);
    auto const_expr = new ConstantExpr(li...
```

[↑ Back to docs](constant_expr_cpp_docs.md)

### `range`

```
    maxbytes = ptr_end - ptr;
    ParserAssert(maxbytes >= 0, "ptr goes out of range when reading constant expression");
    return std::shared_ptr<Pa...
```

[↑ Back to docs](constant_expr_cpp_docs.md)

### `raw_json`

```
            for (simdjson::array array = doc["value"]; simdjson::simdjson_result<simdjson::value> val : array) {
                auto sub_arr = std::s...
```

[↑ Back to docs](constant_expr_cpp_docs.md)

### `reading`

```
    maxbytes = ptr_end - ptr;
    ParserAssert(maxbytes >= 0, "ptr goes out of range when reading constant expression");
    return std::shared_ptr<Pa...
```

[↑ Back to docs](constant_expr_cpp_docs.md)

### `required`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](constant_expr_cpp_docs.md)

### `reserved`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](constant_expr_cpp_docs.md)

### `resize`

```
            size_t len = ReadBufAdv<int64_t>(ptr);
            const_expr->long_sparse_array_.first.resize(len);
            for (size_t i = 0; i < le...
```

[↑ Back to docs](constant_expr_cpp_docs.md)

### `return`

```
        case LiteralType::kBoolean:
            return fmt::format("{}", bool_value_);
        case LiteralType::kDouble:
```

[↑ Back to docs](constant_expr_cpp_docs.md)

### `rights`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](constant_expr_cpp_docs.md)


## S

### `See`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](constant_expr_cpp_docs.md)

### `Serialize`

```

nlohmann::json ConstantExpr::Serialize() const {
    nlohmann::json j;
```

[↑ Back to docs](constant_expr_cpp_docs.md)

### `Sparse2StringT2`

```
            size_t nnz = long_sparse_array_.first.size();
            return SparseT::Sparse2StringT2(long_sparse_array_.first.data(), long_sparse_arr...
```

[↑ Back to docs](constant_expr_cpp_docs.md)

### `SparseInfo`

```
        }
        const auto *sparse_info = static_cast<const SparseInfo *>(col_def->type()->type_info().get());
        if (sparse_info->StoreType() ...
```

[↑ Back to docs](constant_expr_cpp_docs.md)

### `SparseStoreType`

```
        const auto *sparse_info = static_cast<const SparseInfo *>(col_def->type()->type_info().get());
        if (sparse_info->StoreType() == SparseS...
```

[↑ Back to docs](constant_expr_cpp_docs.md)

### `SparseT`

```
            size_t nnz = long_sparse_array_.first.size();
            return SparseT::Sparse2StringT2(long_sparse_array_.first.data(), long_sparse_arr...
```

[↑ Back to docs](constant_expr_cpp_docs.md)

### `StoreType`

```
        const auto *sparse_info = static_cast<const SparseInfo *>(col_def->type()->type_info().get());
        if (sparse_info->StoreType() == SparseS...
```

[↑ Back to docs](constant_expr_cpp_docs.md)

### `second`

```
                case TimeUnit::kSecond: {
                    return fmt::format("{} seconds", integer_value_);
                }
```

[↑ Back to docs](constant_expr_cpp_docs.md)

### `seconds`

```
                case TimeUnit::kSecond: {
                    return fmt::format("{} seconds", integer_value_);
                }
```

[↑ Back to docs](constant_expr_cpp_docs.md)

### `serialization`

```
        case LiteralType::kInterval: {
            ParserError("Interval type is not supported in JSON serialization");
        }
```

[↑ Back to docs](constant_expr_cpp_docs.md)

### `serialize`

```
#include "type/internal_types.h"
#include "type/serialize.h"

```

[↑ Back to docs](constant_expr_cpp_docs.md)

### `shared_ptr`

```

std::shared_ptr<ParsedExpr> ConstantExpr::ReadAdv(const char *&ptr, int32_t maxbytes) {
    const char *const ptr_end = ptr + maxbytes;
```

[↑ Back to docs](constant_expr_cpp_docs.md)

### `simdjson`

```
std::shared_ptr<ParsedExpr> ConstantExpr::Deserialize(std::string_view constant_expr_str) {
    simdjson::parser parser;
    simdjson::padded_string c...
```

[↑ Back to docs](constant_expr_cpp_docs.md)

### `simdjson_result`

```
        case LiteralType::kSubArrayArray: {
            for (simdjson::array array = doc["value"]; simdjson::simdjson_result<simdjson::value> val : ar...
```

[↑ Back to docs](constant_expr_cpp_docs.md)

### `size`

```
            EmbeddingType embedding((char *)(long_array_.data()), false);
            return EmbeddingType::Embedding2String(embedding, EmbeddingDataT...
```

[↑ Back to docs](constant_expr_cpp_docs.md)

### `size_t`

```
            std::stringstream ss;
            size_t len = sub_array_array_.size();
            if (len <= 0) {
```

[↑ Back to docs](constant_expr_cpp_docs.md)

### `sizeof`

```
int32_t ConstantExpr::GetSizeInBytes() const {
    int32_t size = sizeof(LiteralType);
    switch (literal_type_) {
```

[↑ Back to docs](constant_expr_cpp_docs.md)

### `software`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](constant_expr_cpp_docs.md)

### `sort`

```
            // bit sparse vec
            std::sort(long_sparse_array_.first.begin(), long_sparse_array_.first.end());
        } else {
```

[↑ Back to docs](constant_expr_cpp_docs.md)

### `sparse`

```
#include "type/datetime/interval_type.h"
#include "type/info/sparse_info.h"
#include "type/internal_types.h"
```

[↑ Back to docs](constant_expr_cpp_docs.md)

### `sparse_info`

```
#include "type/datetime/interval_type.h"
#include "type/info/sparse_info.h"
#include "type/internal_types.h"
```

[↑ Back to docs](constant_expr_cpp_docs.md)

### `specific`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](constant_expr_cpp_docs.md)

### `static_cast`

```
    nlohmann::json j;
    j["type"] = static_cast<int32_t>(literal_type_);
    switch (literal_type_) {
```

[↑ Back to docs](constant_expr_cpp_docs.md)

### `static_pointer_cast`

```
            for (size_t i = 0; i < len; ++i) {
                auto sub_arr = std::static_pointer_cast<ConstantExpr>(ReadAdv(ptr, ptr_end - ptr));
   ...
```

[↑ Back to docs](constant_expr_cpp_docs.md)

### `std`

```
#define PARESER_USE_STD_MODULE 1
import std.compat;
#endif
```

[↑ Back to docs](constant_expr_cpp_docs.md)

### `str`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](constant_expr_cpp_docs.md)

### `str_value`

```
    double_value_ = constant_expr.double_value_;
    str_value_ = constant_expr.str_value_;
    constant_expr.str_value_ = nullptr;
```

[↑ Back to docs](constant_expr_cpp_docs.md)

### `str_value_`

```
    double_value_ = constant_expr.double_value_;
    str_value_ = constant_expr.str_value_;
    constant_expr.str_value_ = nullptr;
```

[↑ Back to docs](constant_expr_cpp_docs.md)

### `strdup`

```
            std::string str_value = ReadBufAdv<std::string>(ptr);
            const_expr->str_value_ = strdup(str_value.c_str());
            break;
```

[↑ Back to docs](constant_expr_cpp_docs.md)

### `string`

```
#include "constant_expr.h"
#include "cstring"
#include "definition/column_def.h"
```

[↑ Back to docs](constant_expr_cpp_docs.md)

### `string_view`

```

std::shared_ptr<ParsedExpr> ConstantExpr::Deserialize(std::string_view constant_expr_str) {
    simdjson::parser parser;
```

[↑ Back to docs](constant_expr_cpp_docs.md)

### `stringstream`

```
        case LiteralType::kSubArrayArray: {
            std::stringstream ss;
            size_t len = sub_array_array_.size();
```

[↑ Back to docs](constant_expr_cpp_docs.md)

### `sub_arr`

```
    double_array_ = std::move(constant_expr.double_array_);
    sub_array_array_ = std::move(constant_expr.sub_array_array_);
    long_sparse_array_ =...
```

[↑ Back to docs](constant_expr_cpp_docs.md)

### `sub_array_array_`

```
    double_array_ = std::move(constant_expr.double_array_);
    sub_array_array_ = std::move(constant_expr.sub_array_array_);
    long_sparse_array_ =...
```

[↑ Back to docs](constant_expr_cpp_docs.md)

### `sub_array_j`

```
        case LiteralType::kSubArrayArray: {
            nlohmann::json sub_array_j(nlohmann::detail::value_t::array);
            for (const auto &val...
```

[↑ Back to docs](constant_expr_cpp_docs.md)

### `supported`

```
        case LiteralType::kInterval: {
            ParserError("Interval type is not supported in JSON serialization");
        }
```

[↑ Back to docs](constant_expr_cpp_docs.md)

### `switch`

```
ConstantExpr::~ConstantExpr() {
    switch (literal_type_) {
        case LiteralType::kString: {
```

[↑ Back to docs](constant_expr_cpp_docs.md)


## T

### `TimeUnit`

```
            switch (interval_type_) {
                case TimeUnit::kSecond: {
                    return fmt::format("{} seconds", integer_value_);
```

[↑ Back to docs](constant_expr_cpp_docs.md)

### `ToString`

```

std::string ConstantExpr::ToString() const {
    switch (literal_type_) {
```

[↑ Back to docs](constant_expr_cpp_docs.md)

### `TrySortSparseVec`

```

void ConstantExpr::TrySortSparseVec(const ColumnDef *col_def) {
    if (literal_type_ != LiteralType::kLongSparseArray && literal_type_ != LiteralTyp...
```

[↑ Back to docs](constant_expr_cpp_docs.md)

### `the`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](constant_expr_cpp_docs.md)

### `third_party`

```
#define PARESER_USE_THIRD_PARTY_MODULE 1
import third_party;
#endif
```

[↑ Back to docs](constant_expr_cpp_docs.md)

### `this`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](constant_expr_cpp_docs.md)

### `type`

```
#include "parser_assert.h"
#include "type/datetime/interval_type.h"
#include "type/info/sparse_info.h"
```

[↑ Back to docs](constant_expr_cpp_docs.md)

### `type_info`

```
        }
        const auto *sparse_info = static_cast<const SparseInfo *>(col_def->type()->type_info().get());
        if (sparse_info->StoreType() ...
```

[↑ Back to docs](constant_expr_cpp_docs.md)


## U

### `Unless`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](constant_expr_cpp_docs.md)

### `under`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](constant_expr_cpp_docs.md)

### `use`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](constant_expr_cpp_docs.md)


## V

### `Version`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](constant_expr_cpp_docs.md)

### `val`

```
#include "parser_assert.h"
#include "type/datetime/interval_type.h"
#include "type/info/sparse_info.h"
```

[↑ Back to docs](constant_expr_cpp_docs.md)

### `value`

```
    literal_type_ = constant_expr.literal_type_;
    bool_value_ = constant_expr.bool_value_;
    integer_value_ = constant_expr.integer_value_;
```

[↑ Back to docs](constant_expr_cpp_docs.md)

### `value_t`

```
        case LiteralType::kSubArrayArray: {
            nlohmann::json sub_array_j(nlohmann::detail::value_t::array);
            for (const auto &val...
```

[↑ Back to docs](constant_expr_cpp_docs.md)

### `vec`

```
        case LiteralType::kIntegerArray: {
            const_expr->long_array_ = doc["value"].get<std::vector<int64_t>>();
            break;
```

[↑ Back to docs](constant_expr_cpp_docs.md)

### `vector`

```
        case LiteralType::kIntegerArray: {
            const_expr->long_array_ = doc["value"].get<std::vector<int64_t>>();
            break;
```

[↑ Back to docs](constant_expr_cpp_docs.md)

### `void`

```

void ConstantExpr::WriteAdv(char *&ptr) const {
    WriteBufAdv<LiteralType>(ptr, literal_type_);
```

[↑ Back to docs](constant_expr_cpp_docs.md)


## W

### `WARRANTIES`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](constant_expr_cpp_docs.md)

### `WITHOUT`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](constant_expr_cpp_docs.md)

### `WriteAdv`

```

void ConstantExpr::WriteAdv(char *&ptr) const {
    WriteBufAdv<LiteralType>(ptr, literal_type_);
```

[↑ Back to docs](constant_expr_cpp_docs.md)

### `WriteBufAdv`

```
void ConstantExpr::WriteAdv(char *&ptr) const {
    WriteBufAdv<LiteralType>(ptr, literal_type_);
    switch (literal_type_) {
```

[↑ Back to docs](constant_expr_cpp_docs.md)

### `when`

```
    maxbytes = ptr_end - ptr;
    ParserAssert(maxbytes >= 0, "ptr goes out of range when reading constant expression");
    return std::shared_ptr<Pa...
```

[↑ Back to docs](constant_expr_cpp_docs.md)

### `with`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](constant_expr_cpp_docs.md)

### `writing`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](constant_expr_cpp_docs.md)

### `www`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](constant_expr_cpp_docs.md)


## Y

### `You`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](constant_expr_cpp_docs.md)

### `years`

```
                case TimeUnit::kYear: {
                    return fmt::format("{} years", integer_value_);
                }
```

[↑ Back to docs](constant_expr_cpp_docs.md)

### `you`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](constant_expr_cpp_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
