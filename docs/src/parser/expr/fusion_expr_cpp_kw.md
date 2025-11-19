# Keywords Index: fusion_expr.cpp

**Source:** `src/parser/expr/fusion_expr.cpp`
**Total Keywords:** 152

---


## A

### `alias_`

```
std::string FusionExpr::ToString() const {
    if (!alias_.empty()) {
        return alias_;
```

[↑ Back to docs](fusion_expr_cpp_docs.md)

### `array`

```
        }
        case simdjson::json_type::array: {
            const uint32_t array_size = doc.count_elements();
```

[↑ Back to docs](fusion_expr_cpp_docs.md)

### `array_size`

```
        case simdjson::json_type::array: {
            const uint32_t array_size = doc.count_elements();
            if (array_size == 0) {
```

[↑ Back to docs](fusion_expr_cpp_docs.md)

### `auto`

```
        case simdjson::json_type::boolean: {
            auto res = std::make_shared<ConstantExpr>(LiteralType::kBoolean);
            res->bool_value...
```

[↑ Back to docs](fusion_expr_cpp_docs.md)


## B

### `BuildConstantExprFromJson`

```

std::shared_ptr<ConstantExpr> BuildConstantExprFromJson(std::string_view json_str) {
    simdjson::padded_string json(json_str);
```

[↑ Back to docs](fusion_expr_cpp_docs.md)

### `back_inserter`

```
    std::string to_lower_method_;
    std::transform(method_.begin(), method_.end(), std::back_inserter(to_lower_method_), [](unsigned char c) { retur...
```

[↑ Back to docs](fusion_expr_cpp_docs.md)

### `begin`

```
    std::string to_lower_method_;
    std::transform(method_.begin(), method_.end(), std::back_inserter(to_lower_method_), [](unsigned char c) { retur...
```

[↑ Back to docs](fusion_expr_cpp_docs.md)

### `bool`

```
    switch (doc.type()) {
        case simdjson::json_type::boolean: {
            auto res = std::make_shared<ConstantExpr>(LiteralType::kBoolean);
```

[↑ Back to docs](fusion_expr_cpp_docs.md)

### `bool_value_`

```
            auto res = std::make_shared<ConstantExpr>(LiteralType::kBoolean);
            res->bool_value_ = doc.get<bool>();
            return res;
```

[↑ Back to docs](fusion_expr_cpp_docs.md)

### `boolean`

```
    switch (doc.type()) {
        case simdjson::json_type::boolean: {
            auto res = std::make_shared<ConstantExpr>(LiteralType::kBoolean);
```

[↑ Back to docs](fusion_expr_cpp_docs.md)

### `break`

```
                        res->long_sparse_array_.second.push_back((int64_t)num);
                        break;
                    }
```

[↑ Back to docs](fusion_expr_cpp_docs.md)


## C

### `ColumnExpr`

```
    match_tensor_expr->SetSearchMethodStr(std::move(match_method));
    auto column_expr = std::make_unique<ColumnExpr>();
    column_expr->names_.emp...
```

[↑ Back to docs](fusion_expr_cpp_docs.md)

### `ConstantExpr`

```

std::shared_ptr<ConstantExpr> BuildConstantExprFromJson(std::string_view json_str) {
    simdjson::padded_string json(json_str);
```

[↑ Back to docs](fusion_expr_cpp_docs.md)

### `c_str`

```
            auto str = doc.get<std::string>();
            res->str_value_ = strdup(((std::string)doc.get<std::string>()).c_str());
            return...
```

[↑ Back to docs](fusion_expr_cpp_docs.md)

### `case`

```
    switch (doc.type()) {
        case simdjson::json_type::boolean: {
            auto res = std::make_shared<ConstantExpr>(LiteralType::kBoolean);
```

[↑ Back to docs](fusion_expr_cpp_docs.md)

### `cast_column_expr`

```
    column_expr->names_.emplace_back(column_name);
    auto cast_column_expr = static_cast<ParsedExpr *>(column_expr.release());
    match_tensor_expr...
```

[↑ Back to docs](fusion_expr_cpp_docs.md)

### `char`

```
    std::string to_lower_method_;
    std::transform(method_.begin(), method_.end(), std::back_inserter(to_lower_method_), [](unsigned char c) { retur...
```

[↑ Back to docs](fusion_expr_cpp_docs.md)

### `column_expr`

```
#include "fusion_expr.h"
#include "column_expr.h"
#include "search_options.h"
```

[↑ Back to docs](fusion_expr_cpp_docs.md)

### `column_name`

```
    auto match_tensor_expr = std::make_unique<MatchTensorExpr>();
    std::string column_name;
    std::string search_tensor;
```

[↑ Back to docs](fusion_expr_cpp_docs.md)

### `compat`

```
#define PARESER_USE_STD_MODULE 1
import std.compat;
#endif
```

[↑ Back to docs](fusion_expr_cpp_docs.md)

### `const`

```

std::string FusionExpr::ToString() const {
    if (!alias_.empty()) {
```

[↑ Back to docs](fusion_expr_cpp_docs.md)

### `count_elements`

```
        case simdjson::json_type::array: {
            const uint32_t array_size = doc.count_elements();
            if (array_size == 0) {
```

[↑ Back to docs](fusion_expr_cpp_docs.md)

### `cstring`

```
#include "search_options.h"
#include <cstring>

```

[↑ Back to docs](fusion_expr_cpp_docs.md)


## D

### `default`

```
                }
                default: {
                    const auto error_info = fmt::format("Unrecognized json object type in number");
```

[↑ Back to docs](fusion_expr_cpp_docs.md)

### `define`

```
#ifndef PARESER_USE_STD_MODULE
#define PARESER_USE_STD_MODULE 1
import std.compat;
```

[↑ Back to docs](fusion_expr_cpp_docs.md)

### `doc`

```
    simdjson::parser parser;
    simdjson::document doc = parser.iterate(json);
    switch (doc.type()) {
```

[↑ Back to docs](fusion_expr_cpp_docs.md)

### `document`

```
    simdjson::parser parser;
    simdjson::document doc = parser.iterate(json);
    switch (doc.type()) {
```

[↑ Back to docs](fusion_expr_cpp_docs.md)

### `double`

```
                    auto res = std::make_shared<ConstantExpr>(LiteralType::kDouble);
                    res->double_value_ = (double)num;
           ...
```

[↑ Back to docs](fusion_expr_cpp_docs.md)

### `double_array_`

```
                            auto res = std::make_shared<ConstantExpr>(LiteralType::kDoubleArray);
                            res->double_array_.resiz...
```

[↑ Back to docs](fusion_expr_cpp_docs.md)

### `double_sparse_array_`

```
                        }
                        res->double_sparse_array_.first.push_back(field_key);
                        res->double_sparse_arr...
```

[↑ Back to docs](fusion_expr_cpp_docs.md)

### `double_value_`

```
                    auto res = std::make_shared<ConstantExpr>(LiteralType::kDouble);
                    res->double_value_ = (double)num;
           ...
```

[↑ Back to docs](fusion_expr_cpp_docs.md)


## E

### `Empty`

```
            if (array_size == 0) {
                const auto error_info = "Empty json array!";
                ParserError(error_info);
```

[↑ Back to docs](fusion_expr_cpp_docs.md)

### `else`

```
                            res = std::make_shared<ConstantExpr>(LiteralType::kLongSparseArray);
                        } else if (res->literal_type_...
```

[↑ Back to docs](fusion_expr_cpp_docs.md)

### `emplace_back`

```
    auto column_expr = std::make_unique<ColumnExpr>();
    column_expr->names_.emplace_back(column_name);
    auto cast_column_expr = static_cast<Pars...
```

[↑ Back to docs](fusion_expr_cpp_docs.md)

### `empty`

```
std::string FusionExpr::ToString() const {
    if (!alias_.empty()) {
        return alias_;
```

[↑ Back to docs](fusion_expr_cpp_docs.md)

### `end`

```
import std.compat;
#endif

```

[↑ Back to docs](fusion_expr_cpp_docs.md)

### `endif`

```
import std.compat;
#endif

```

[↑ Back to docs](fusion_expr_cpp_docs.md)

### `error_info`

```
                default: {
                    const auto error_info = fmt::format("Unrecognized json object type in number");
                    Par...
```

[↑ Back to docs](fusion_expr_cpp_docs.md)


## F

### `FUSION`

```
    std::ostringstream oss;
    oss << "FUSION('";
    oss << method_;
```

[↑ Back to docs](fusion_expr_cpp_docs.md)

### `FusionExpr`

```

FusionExpr::FusionExpr() : ParsedExpr(ParsedExprType::kFusion) {}

```

[↑ Back to docs](fusion_expr_cpp_docs.md)

### `field`

```
            std::vector<simdjson::value> values(array_size);
            for (size_t index = 0; auto field : doc.get_array()) {
                values...
```

[↑ Back to docs](fusion_expr_cpp_docs.md)

### `field_key`

```
            for (auto field : doc.get_object()) {
                int64_t field_key = std::stoll(std::string((std::string_view)field.unescaped_key()))...
```

[↑ Back to docs](fusion_expr_cpp_docs.md)

### `field_value`

```
                int64_t field_key = std::stoll(std::string((std::string_view)field.unescaped_key()));
                auto field_value = field.value()...
```

[↑ Back to docs](fusion_expr_cpp_docs.md)

### `find`

```
    std::string match_method;
    // find parameters
    const auto &options = search_options.options_;
```

[↑ Back to docs](fusion_expr_cpp_docs.md)

### `first`

```
                        }
                        res->long_sparse_array_.first.push_back(field_key);
                        res->long_sparse_array_....
```

[↑ Back to docs](fusion_expr_cpp_docs.md)

### `floating_point_number`

```
                }
                case simdjson::number_type::floating_point_number: {
                    auto res = std::make_shared<ConstantExpr>(L...
```

[↑ Back to docs](fusion_expr_cpp_docs.md)

### `fmt`

```
                default: {
                    const auto error_info = fmt::format("Unrecognized json object type in number");
                    Par...
```

[↑ Back to docs](fusion_expr_cpp_docs.md)

### `for`

```
    std::string to_lower_method_;
    std::transform(method_.begin(), method_.end(), std::back_inserter(to_lower_method_), [](unsigned char c) { retur...
```

[↑ Back to docs](fusion_expr_cpp_docs.md)

### `format`

```
                default: {
                    const auto error_info = fmt::format("Unrecognized json object type in number");
                    Par...
```

[↑ Back to docs](fusion_expr_cpp_docs.md)

### `fusion_expr`

```
#include "fusion_expr.h"
#include "column_expr.h"
```

[↑ Back to docs](fusion_expr_cpp_docs.md)


## G

### `GetFusionMatchTensorExpr`

```

std::unique_ptr<MatchTensorExpr> GetFusionMatchTensorExpr(SearchOptions &search_options);

```

[↑ Back to docs](fusion_expr_cpp_docs.md)

### `get`

```
            auto res = std::make_shared<ConstantExpr>(LiteralType::kBoolean);
            res->bool_value_ = doc.get<bool>();
            return res;
```

[↑ Back to docs](fusion_expr_cpp_docs.md)

### `get_array`

```
            std::vector<simdjson::value> values(array_size);
            for (size_t index = 0; auto field : doc.get_array()) {
                values...
```

[↑ Back to docs](fusion_expr_cpp_docs.md)

### `get_number`

```
        case simdjson::json_type::number: {
            simdjson::number num = doc.get_number();
            switch (num.get_number_type()) {
```

[↑ Back to docs](fusion_expr_cpp_docs.md)

### `get_number_type`

```
            simdjson::number num = doc.get_number();
            switch (num.get_number_type()) {
                case simdjson::number_type::signed_i...
```

[↑ Back to docs](fusion_expr_cpp_docs.md)

### `get_object`

```
            std::shared_ptr<ConstantExpr> res = nullptr;
            for (auto field : doc.get_object()) {
                int64_t field_key = std::st...
```

[↑ Back to docs](fusion_expr_cpp_docs.md)


## I

### `Invalid`

```
                        } else if (res->literal_type_ != LiteralType::kLongSparseArray) {
                            const auto error_info = "Invalid...
```

[↑ Back to docs](fusion_expr_cpp_docs.md)

### `ifndef`

```

#ifndef PARESER_USE_STD_MODULE
#define PARESER_USE_STD_MODULE 1
```

[↑ Back to docs](fusion_expr_cpp_docs.md)

### `import`

```
#define PARESER_USE_STD_MODULE 1
import std.compat;
#endif
```

[↑ Back to docs](fusion_expr_cpp_docs.md)

### `include`

```
#include "fusion_expr.h"
#include "column_expr.h"
```

[↑ Back to docs](fusion_expr_cpp_docs.md)

### `index`

```
            std::vector<simdjson::value> values(array_size);
            for (size_t index = 0; auto field : doc.get_array()) {
                values...
```

[↑ Back to docs](fusion_expr_cpp_docs.md)

### `infinity`

```

namespace infinity {

```

[↑ Back to docs](fusion_expr_cpp_docs.md)

### `int64_t`

```
                    auto res = std::make_shared<ConstantExpr>(LiteralType::kInteger);
                    res->integer_value_ = (int64_t)num;
        ...
```

[↑ Back to docs](fusion_expr_cpp_docs.md)

### `integer_value_`

```
                    auto res = std::make_shared<ConstantExpr>(LiteralType::kInteger);
                    res->integer_value_ = (int64_t)num;
        ...
```

[↑ Back to docs](fusion_expr_cpp_docs.md)

### `item`

```
                    std::vector<simdjson::number> nums(array_size);
                    for (size_t index = 0; auto item : values) {
                 ...
```

[↑ Back to docs](fusion_expr_cpp_docs.md)

### `iterate`

```
    simdjson::parser parser;
    simdjson::document doc = parser.iterate(json);
    switch (doc.type()) {
```

[↑ Back to docs](fusion_expr_cpp_docs.md)


## J

### `JobAfterParser`

```

void FusionExpr::JobAfterParser() {
    std::string to_lower_method_;
```

[↑ Back to docs](fusion_expr_cpp_docs.md)

### `json`

```

std::shared_ptr<ConstantExpr> BuildConstantExprFromJson(std::string_view json_str) {
    simdjson::padded_string json(json_str);
```

[↑ Back to docs](fusion_expr_cpp_docs.md)

### `json_str`

```

std::shared_ptr<ConstantExpr> BuildConstantExprFromJson(std::string_view json_str) {
    simdjson::padded_string json(json_str);
```

[↑ Back to docs](fusion_expr_cpp_docs.md)

### `json_strs`

```
            }
            std::vector<std::string_view> json_strs(array_size);
            std::vector<simdjson::value> values(array_size);
```

[↑ Back to docs](fusion_expr_cpp_docs.md)

### `json_type`

```
    switch (doc.type()) {
        case simdjson::json_type::boolean: {
            auto res = std::make_shared<ConstantExpr>(LiteralType::kBoolean);
```

[↑ Back to docs](fusion_expr_cpp_docs.md)


## L

### `LiteralType`

```
        case simdjson::json_type::boolean: {
            auto res = std::make_shared<ConstantExpr>(LiteralType::kBoolean);
            res->bool_value...
```

[↑ Back to docs](fusion_expr_cpp_docs.md)

### `literal_type_`

```
                            res = std::make_shared<ConstantExpr>(LiteralType::kLongSparseArray);
                        } else if (res->literal_type_...
```

[↑ Back to docs](fusion_expr_cpp_docs.md)

### `long_array_`

```
                            auto res = std::make_shared<ConstantExpr>(LiteralType::kIntegerArray);
                            res->long_array_.resize...
```

[↑ Back to docs](fusion_expr_cpp_docs.md)

### `long_sparse_array_`

```
                        }
                        res->long_sparse_array_.first.push_back(field_key);
                        res->long_sparse_array_....
```

[↑ Back to docs](fusion_expr_cpp_docs.md)


## M

### `MatchTensorExpr`

```

std::unique_ptr<MatchTensorExpr> GetFusionMatchTensorExpr(SearchOptions &search_options);

```

[↑ Back to docs](fusion_expr_cpp_docs.md)

### `make_shared`

```

void FusionExpr::SetOptions(const std::string &options) { options_ = std::make_shared<SearchOptions>(options); }

```

[↑ Back to docs](fusion_expr_cpp_docs.md)

### `make_unique`

```
std::unique_ptr<MatchTensorExpr> GetFusionMatchTensorExpr(SearchOptions &search_options) {
    auto match_tensor_expr = std::make_unique<MatchTensorEx...
```

[↑ Back to docs](fusion_expr_cpp_docs.md)

### `match_method`

```
    std::string tensor_data_type;
    std::string match_method;
    // find parameters
```

[↑ Back to docs](fusion_expr_cpp_docs.md)

### `match_tensor`

```
    oss << options_->ToString();
    if (match_tensor_expr_ != nullptr) {
        oss << "', '";
```

[↑ Back to docs](fusion_expr_cpp_docs.md)

### `match_tensor_expr`

```
    oss << options_->ToString();
    if (match_tensor_expr_ != nullptr) {
        oss << "', '";
```

[↑ Back to docs](fusion_expr_cpp_docs.md)

### `match_tensor_expr_`

```
    oss << options_->ToString();
    if (match_tensor_expr_ != nullptr) {
        oss << "', '";
```

[↑ Back to docs](fusion_expr_cpp_docs.md)

### `method_`

```
    oss << "FUSION('";
    oss << method_;
    oss << "', '";
```

[↑ Back to docs](fusion_expr_cpp_docs.md)

### `move`

```
    }
    match_tensor_expr->SetSearchMethodStr(std::move(match_method));
    auto column_expr = std::make_unique<ColumnExpr>();
```

[↑ Back to docs](fusion_expr_cpp_docs.md)


## N

### `names_`

```
    auto column_expr = std::make_unique<ColumnExpr>();
    column_expr->names_.emplace_back(column_name);
    auto cast_column_expr = static_cast<Pars...
```

[↑ Back to docs](fusion_expr_cpp_docs.md)

### `namespace`

```

namespace infinity {

```

[↑ Back to docs](fusion_expr_cpp_docs.md)

### `nullptr`

```
    oss << options_->ToString();
    if (match_tensor_expr_ != nullptr) {
        oss << "', '";
```

[↑ Back to docs](fusion_expr_cpp_docs.md)

### `num`

```
        }
        case simdjson::json_type::number: {
            simdjson::number num = doc.get_number();
```

[↑ Back to docs](fusion_expr_cpp_docs.md)

### `number`

```
        }
        case simdjson::json_type::number: {
            simdjson::number num = doc.get_number();
```

[↑ Back to docs](fusion_expr_cpp_docs.md)

### `number_type`

```
            simdjson::number num = doc.get_number();
            switch (num.get_number_type()) {
                case simdjson::number_type::signed_i...
```

[↑ Back to docs](fusion_expr_cpp_docs.md)

### `nums`

```
                case simdjson::json_type::number: {
                    std::vector<simdjson::number> nums(array_size);
                    for (size_...
```

[↑ Back to docs](fusion_expr_cpp_docs.md)


## O

### `object`

```
                default: {
                    const auto error_info = fmt::format("Unrecognized json object type in number");
                    Par...
```

[↑ Back to docs](fusion_expr_cpp_docs.md)

### `options`

```
#include "column_expr.h"
#include "search_options.h"
#include <cstring>
```

[↑ Back to docs](fusion_expr_cpp_docs.md)

### `options_`

```
    oss << "', '";
    oss << options_->ToString();
    if (match_tensor_expr_ != nullptr) {
```

[↑ Back to docs](fusion_expr_cpp_docs.md)

### `oss`

```
    }
    std::ostringstream oss;
    oss << "FUSION('";
```

[↑ Back to docs](fusion_expr_cpp_docs.md)

### `ostringstream`

```
    }
    std::ostringstream oss;
    oss << "FUSION('";
```

[↑ Back to docs](fusion_expr_cpp_docs.md)


## P

### `PARESER_USE_STD_MODULE`

```

#ifndef PARESER_USE_STD_MODULE
#define PARESER_USE_STD_MODULE 1
```

[↑ Back to docs](fusion_expr_cpp_docs.md)

### `PARESER_USE_THIRD_PARTY_MODULE`

```

#ifndef PARESER_USE_THIRD_PARTY_MODULE
#define PARESER_USE_THIRD_PARTY_MODULE 1
```

[↑ Back to docs](fusion_expr_cpp_docs.md)

### `ParsedExpr`

```

FusionExpr::FusionExpr() : ParsedExpr(ParsedExprType::kFusion) {}

```

[↑ Back to docs](fusion_expr_cpp_docs.md)

### `ParsedExprType`

```

FusionExpr::FusionExpr() : ParsedExpr(ParsedExprType::kFusion) {}

```

[↑ Back to docs](fusion_expr_cpp_docs.md)

### `ParserError`

```
                    const auto error_info = fmt::format("Unrecognized json object type in number");
                    ParserError(error_info);
     ...
```

[↑ Back to docs](fusion_expr_cpp_docs.md)

### `padded_string`

```
std::shared_ptr<ConstantExpr> BuildConstantExprFromJson(std::string_view json_str) {
    simdjson::padded_string json(json_str);
    simdjson::parser ...
```

[↑ Back to docs](fusion_expr_cpp_docs.md)

### `parameters`

```
    std::string match_method;
    // find parameters
    const auto &options = search_options.options_;
```

[↑ Back to docs](fusion_expr_cpp_docs.md)

### `parser`

```
    simdjson::padded_string json(json_str);
    simdjson::parser parser;
    simdjson::document doc = parser.iterate(json);
```

[↑ Back to docs](fusion_expr_cpp_docs.md)

### `push_back`

```
                        }
                        res->long_sparse_array_.first.push_back(field_key);
                        res->long_sparse_array_....
```

[↑ Back to docs](fusion_expr_cpp_docs.md)


## R

### `raw_json`

```
                values[index] = field.value();
                json_strs[index++] = values[index].raw_json();
            }
```

[↑ Back to docs](fusion_expr_cpp_docs.md)

### `release`

```
    column_expr->names_.emplace_back(column_name);
    auto cast_column_expr = static_cast<ParsedExpr *>(column_expr.release());
    match_tensor_expr...
```

[↑ Back to docs](fusion_expr_cpp_docs.md)

### `res`

```
        case simdjson::json_type::boolean: {
            auto res = std::make_shared<ConstantExpr>(LiteralType::kBoolean);
            res->bool_value...
```

[↑ Back to docs](fusion_expr_cpp_docs.md)

### `resize`

```
                            auto res = std::make_shared<ConstantExpr>(LiteralType::kIntegerArray);
                            res->long_array_.resize...
```

[↑ Back to docs](fusion_expr_cpp_docs.md)

### `return`

```
    if (!alias_.empty()) {
        return alias_;
    }
```

[↑ Back to docs](fusion_expr_cpp_docs.md)


## S

### `SearchOptions`

```

void FusionExpr::SetOptions(const std::string &options) { options_ = std::make_shared<SearchOptions>(options); }

```

[↑ Back to docs](fusion_expr_cpp_docs.md)

### `SetOptions`

```

void FusionExpr::SetOptions(const std::string &options) { options_ = std::make_shared<SearchOptions>(options); }

```

[↑ Back to docs](fusion_expr_cpp_docs.md)

### `SetQueryTensorStr`

```
    const auto tensor_expr = BuildConstantExprFromJson(search_tensor);
    match_tensor_expr->SetQueryTensorStr(std::move(tensor_data_type), tensor_ex...
```

[↑ Back to docs](fusion_expr_cpp_docs.md)

### `SetSearchColumn`

```
    auto cast_column_expr = static_cast<ParsedExpr *>(column_expr.release());
    match_tensor_expr->SetSearchColumn(cast_column_expr);
    const auto...
```

[↑ Back to docs](fusion_expr_cpp_docs.md)

### `SetSearchMethodStr`

```
    }
    match_tensor_expr->SetSearchMethodStr(std::move(match_method));
    auto column_expr = std::make_unique<ColumnExpr>();
```

[↑ Back to docs](fusion_expr_cpp_docs.md)

### `search_options`

```
#include "column_expr.h"
#include "search_options.h"
#include <cstring>
```

[↑ Back to docs](fusion_expr_cpp_docs.md)

### `search_tensor`

```
    std::string column_name;
    std::string search_tensor;
    std::string tensor_data_type;
```

[↑ Back to docs](fusion_expr_cpp_docs.md)

### `second`

```
                        res->long_sparse_array_.first.push_back(field_key);
                        res->long_sparse_array_.second.push_back((int64_t)...
```

[↑ Back to docs](fusion_expr_cpp_docs.md)

### `shared_ptr`

```

std::shared_ptr<ConstantExpr> BuildConstantExprFromJson(std::string_view json_str) {
    simdjson::padded_string json(json_str);
```

[↑ Back to docs](fusion_expr_cpp_docs.md)

### `signed_integer`

```
            switch (num.get_number_type()) {
                case simdjson::number_type::signed_integer:
                case simdjson::number_type::u...
```

[↑ Back to docs](fusion_expr_cpp_docs.md)

### `simdjson`

```
std::shared_ptr<ConstantExpr> BuildConstantExprFromJson(std::string_view json_str) {
    simdjson::padded_string json(json_str);
    simdjson::parser ...
```

[↑ Back to docs](fusion_expr_cpp_docs.md)

### `size_t`

```
            std::vector<simdjson::value> values(array_size);
            for (size_t index = 0; auto field : doc.get_array()) {
                values...
```

[↑ Back to docs](fusion_expr_cpp_docs.md)

### `sparse`

```
                        } else if (res->literal_type_ != LiteralType::kLongSparseArray) {
                            const auto error_info = "Invalid...
```

[↑ Back to docs](fusion_expr_cpp_docs.md)

### `static_cast`

```
    column_expr->names_.emplace_back(column_name);
    auto cast_column_expr = static_cast<ParsedExpr *>(column_expr.release());
    match_tensor_expr...
```

[↑ Back to docs](fusion_expr_cpp_docs.md)

### `std`

```
#define PARESER_USE_STD_MODULE 1
import std.compat;
#endif
```

[↑ Back to docs](fusion_expr_cpp_docs.md)

### `stoll`

```
            for (auto field : doc.get_object()) {
                int64_t field_key = std::stoll(std::string((std::string_view)field.unescaped_key()))...
```

[↑ Back to docs](fusion_expr_cpp_docs.md)

### `str`

```
#include "search_options.h"
#include <cstring>

```

[↑ Back to docs](fusion_expr_cpp_docs.md)

### `str_value_`

```
            auto str = doc.get<std::string>();
            res->str_value_ = strdup(((std::string)doc.get<std::string>()).c_str());
            return...
```

[↑ Back to docs](fusion_expr_cpp_docs.md)

### `strdup`

```
            auto str = doc.get<std::string>();
            res->str_value_ = strdup(((std::string)doc.get<std::string>()).c_str());
            return...
```

[↑ Back to docs](fusion_expr_cpp_docs.md)

### `string`

```
#include "search_options.h"
#include <cstring>

```

[↑ Back to docs](fusion_expr_cpp_docs.md)

### `string_view`

```

std::shared_ptr<ConstantExpr> BuildConstantExprFromJson(std::string_view json_str) {
    simdjson::padded_string json(json_str);
```

[↑ Back to docs](fusion_expr_cpp_docs.md)

### `sub_array_array_`

```
                    auto res = std::make_shared<ConstantExpr>(LiteralType::kSubArrayArray);
                    res->sub_array_array_.resize(array_siz...
```

[↑ Back to docs](fusion_expr_cpp_docs.md)

### `switch`

```
    simdjson::document doc = parser.iterate(json);
    switch (doc.type()) {
        case simdjson::json_type::boolean: {
```

[↑ Back to docs](fusion_expr_cpp_docs.md)


## T

### `ToString`

```

std::string FusionExpr::ToString() const {
    if (!alias_.empty()) {
```

[↑ Back to docs](fusion_expr_cpp_docs.md)

### `tensor_data_type`

```
    std::string search_tensor;
    std::string tensor_data_type;
    std::string match_method;
```

[↑ Back to docs](fusion_expr_cpp_docs.md)

### `tensor_expr`

```
    oss << options_->ToString();
    if (match_tensor_expr_ != nullptr) {
        oss << "', '";
```

[↑ Back to docs](fusion_expr_cpp_docs.md)

### `third_party`

```
#define PARESER_USE_THIRD_PARTY_MODULE 1
import third_party;
#endif
```

[↑ Back to docs](fusion_expr_cpp_docs.md)

### `to_lower`

```
void FusionExpr::JobAfterParser() {
    std::string to_lower_method_;
    std::transform(method_.begin(), method_.end(), std::back_inserter(to_lower_m...
```

[↑ Back to docs](fusion_expr_cpp_docs.md)

### `to_lower_method_`

```
void FusionExpr::JobAfterParser() {
    std::string to_lower_method_;
    std::transform(method_.begin(), method_.end(), std::back_inserter(to_lower_m...
```

[↑ Back to docs](fusion_expr_cpp_docs.md)

### `tolower`

```
    std::string to_lower_method_;
    std::transform(method_.begin(), method_.end(), std::back_inserter(to_lower_method_), [](unsigned char c) { retur...
```

[↑ Back to docs](fusion_expr_cpp_docs.md)

### `transform`

```
    std::string to_lower_method_;
    std::transform(method_.begin(), method_.end(), std::back_inserter(to_lower_method_), [](unsigned char c) { retur...
```

[↑ Back to docs](fusion_expr_cpp_docs.md)

### `type`

```
    simdjson::document doc = parser.iterate(json);
    switch (doc.type()) {
        case simdjson::json_type::boolean: {
```

[↑ Back to docs](fusion_expr_cpp_docs.md)


## U

### `Unrecognized`

```
                default: {
                    const auto error_info = fmt::format("Unrecognized json object type in number");
                    Par...
```

[↑ Back to docs](fusion_expr_cpp_docs.md)

### `uint32_t`

```
        case simdjson::json_type::array: {
            const uint32_t array_size = doc.count_elements();
            if (array_size == 0) {
```

[↑ Back to docs](fusion_expr_cpp_docs.md)

### `unescaped_key`

```
            for (auto field : doc.get_object()) {
                int64_t field_key = std::stoll(std::string((std::string_view)field.unescaped_key()))...
```

[↑ Back to docs](fusion_expr_cpp_docs.md)

### `unique_ptr`

```

std::unique_ptr<MatchTensorExpr> GetFusionMatchTensorExpr(SearchOptions &search_options);

```

[↑ Back to docs](fusion_expr_cpp_docs.md)

### `unsigned`

```
    std::string to_lower_method_;
    std::transform(method_.begin(), method_.end(), std::back_inserter(to_lower_method_), [](unsigned char c) { retur...
```

[↑ Back to docs](fusion_expr_cpp_docs.md)

### `unsigned_integer`

```
                case simdjson::number_type::signed_integer:
                case simdjson::number_type::unsigned_integer: {
                    auto r...
```

[↑ Back to docs](fusion_expr_cpp_docs.md)


## V

### `value`

```
            auto res = std::make_shared<ConstantExpr>(LiteralType::kBoolean);
            res->bool_value_ = doc.get<bool>();
            return res;
```

[↑ Back to docs](fusion_expr_cpp_docs.md)

### `values`

```
            std::vector<std::string_view> json_strs(array_size);
            std::vector<simdjson::value> values(array_size);
            for (size_t ...
```

[↑ Back to docs](fusion_expr_cpp_docs.md)

### `vector`

```
            }
            std::vector<std::string_view> json_strs(array_size);
            std::vector<simdjson::value> values(array_size);
```

[↑ Back to docs](fusion_expr_cpp_docs.md)

### `void`

```

void FusionExpr::SetOptions(const std::string &options) { options_ = std::make_shared<SearchOptions>(options); }

```

[↑ Back to docs](fusion_expr_cpp_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
