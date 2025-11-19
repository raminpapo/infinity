# Keywords Index: filter_fulltext_expression_impl.cpp

**Source:** `src/expression/filter_fulltext_expression_impl.cpp`
**Total Keywords:** 134

---


## A

### `ANY`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](filter_fulltext_expression_impl_cpp_docs.md)

### `All`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](filter_fulltext_expression_impl_cpp_docs.md)

### `Apache`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](filter_fulltext_expression_impl_cpp_docs.md)

### `agreed`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](filter_fulltext_expression_impl_cpp_docs.md)

### `alias_`

```
std::string FilterFulltextExpression::ToString() const {
    if (!alias_.empty()) {
        return alias_;
```

[↑ Back to docs](filter_fulltext_expression_impl_cpp_docs.md)

### `and`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](filter_fulltext_expression_impl_cpp_docs.md)

### `apache`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](filter_fulltext_expression_impl_cpp_docs.md)

### `applicable`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](filter_fulltext_expression_impl_cpp_docs.md)

### `arguments`

```
std::shared_ptr<FilterFulltextExpression> FilterFulltextExpression::BuildFilterFulltextExpression(const FunctionExpr &expr) {
    if (!expr.arguments_...
```

[↑ Back to docs](filter_fulltext_expression_impl_cpp_docs.md)

### `arguments_`

```
std::shared_ptr<FilterFulltextExpression> FilterFulltextExpression::BuildFilterFulltextExpression(const FunctionExpr &expr) {
    if (!expr.arguments_...
```

[↑ Back to docs](filter_fulltext_expression_impl_cpp_docs.md)

### `auto`

```
    }
    auto get_str_from_expr = [](const ParsedExpr *pared_expr) -> std::string {
        if (pared_expr->type_ != ParsedExprType::kConstant) {
```

[↑ Back to docs](filter_fulltext_expression_impl_cpp_docs.md)


## B

### `BASIS`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](filter_fulltext_expression_impl_cpp_docs.md)

### `BaseExpression`

```
FilterFulltextExpression::FilterFulltextExpression(std::string fields, std::string matching_text, std::string options_text)
    : BaseExpression(Expre...
```

[↑ Back to docs](filter_fulltext_expression_impl_cpp_docs.md)

### `BuildFilterFulltextExpression`

```

std::shared_ptr<FilterFulltextExpression> FilterFulltextExpression::BuildFilterFulltextExpression(const FunctionExpr &expr) {
    if (!expr.arguments...
```

[↑ Back to docs](filter_fulltext_expression_impl_cpp_docs.md)

### `base_expression`

```
import :filter_fulltext_expression;
import :base_expression;
import :expression_type;
```

[↑ Back to docs](filter_fulltext_expression_impl_cpp_docs.md)

### `block_index`

```
import :status;
import :block_index;

```

[↑ Back to docs](filter_fulltext_expression_impl_cpp_docs.md)

### `bool`

```

bool FilterFulltextExpression::Eq(const BaseExpression &other_base) const {
    if (other_base.type() != ExpressionType::kFilterFullText) {
```

[↑ Back to docs](filter_fulltext_expression_impl_cpp_docs.md)


## C

### `CONDITIONS`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](filter_fulltext_expression_impl_cpp_docs.md)

### `ConstantExpr`

```
        }
        auto *const_expr = static_cast<const ConstantExpr *>(pared_expr);
        if (const_expr->literal_type_ != LiteralType::kString) {
```

[↑ Back to docs](filter_fulltext_expression_impl_cpp_docs.md)

### `Copyright`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](filter_fulltext_expression_impl_cpp_docs.md)

### `c_str`

```
    const auto &other = static_cast<const FilterFulltextExpression &>(other_base);
    return std::strcmp(fields_.c_str(), other.fields_.c_str()) == 0...
```

[↑ Back to docs](filter_fulltext_expression_impl_cpp_docs.md)

### `compliance`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](filter_fulltext_expression_impl_cpp_docs.md)

### `const`

```
import function_expr;
import constant_expr;
import logical_type;
```

[↑ Back to docs](filter_fulltext_expression_impl_cpp_docs.md)

### `const_expr`

```
        }
        auto *const_expr = static_cast<const ConstantExpr *>(pared_expr);
        if (const_expr->literal_type_ != LiteralType::kString) {
```

[↑ Back to docs](filter_fulltext_expression_impl_cpp_docs.md)

### `constant`

```
import function_expr;
import constant_expr;
import logical_type;
```

[↑ Back to docs](filter_fulltext_expression_impl_cpp_docs.md)

### `constant_expr`

```
import function_expr;
import constant_expr;
import logical_type;
```

[↑ Back to docs](filter_fulltext_expression_impl_cpp_docs.md)

### `copy`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](filter_fulltext_expression_impl_cpp_docs.md)


## D

### `DataType`

```

DataType FilterFulltextExpression::Type() const { return DataType{LogicalType::kBoolean}; }

```

[↑ Back to docs](filter_fulltext_expression_impl_cpp_docs.md)

### `data_type`

```

import data_type;
import parsed_expr;
```

[↑ Back to docs](filter_fulltext_expression_impl_cpp_docs.md)

### `default`

```

FilterFulltextExpression::~FilterFulltextExpression() = default;

```

[↑ Back to docs](filter_fulltext_expression_impl_cpp_docs.md)

### `distributed`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](filter_fulltext_expression_impl_cpp_docs.md)


## E

### `ExpressionType`

```
FilterFulltextExpression::FilterFulltextExpression(std::string fields, std::string matching_text, std::string options_text)
    : BaseExpression(Expre...
```

[↑ Back to docs](filter_fulltext_expression_impl_cpp_docs.md)

### `either`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](filter_fulltext_expression_impl_cpp_docs.md)

### `empty`

```
std::string FilterFulltextExpression::ToString() const {
    if (!alias_.empty()) {
        return alias_;
```

[↑ Back to docs](filter_fulltext_expression_impl_cpp_docs.md)

### `except`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](filter_fulltext_expression_impl_cpp_docs.md)

### `expr`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](filter_fulltext_expression_impl_cpp_docs.md)

### `express`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](filter_fulltext_expression_impl_cpp_docs.md)

### `expression_type`

```
import :base_expression;
import :expression_type;

```

[↑ Back to docs](filter_fulltext_expression_impl_cpp_docs.md)


## F

### `FILTER_FULLTEXT`

```
    }
    return fmt::format("FILTER_FULLTEXT('{}', '{}'{})", fields_, matching_text_, options_text_.empty() ? "" : fmt::format(", '{}'", options_text...
```

[↑ Back to docs](filter_fulltext_expression_impl_cpp_docs.md)

### `FilterFulltextExpression`

```

FilterFulltextExpression::FilterFulltextExpression(std::string fields, std::string matching_text, std::string options_text)
    : BaseExpression(Expr...
```

[↑ Back to docs](filter_fulltext_expression_impl_cpp_docs.md)

### `FunctionExpr`

```

std::shared_ptr<FilterFulltextExpression> FilterFulltextExpression::BuildFilterFulltextExpression(const FunctionExpr &expr) {
    if (!expr.arguments...
```

[↑ Back to docs](filter_fulltext_expression_impl_cpp_docs.md)

### `false`

```
    if (other_base.type() != ExpressionType::kFilterFullText) {
        return false;
    }
```

[↑ Back to docs](filter_fulltext_expression_impl_cpp_docs.md)

### `fields`

```

FilterFulltextExpression::FilterFulltextExpression(std::string fields, std::string matching_text, std::string options_text)
    : BaseExpression(Expr...
```

[↑ Back to docs](filter_fulltext_expression_impl_cpp_docs.md)

### `fields_`

```
FilterFulltextExpression::FilterFulltextExpression(std::string fields, std::string matching_text, std::string options_text)
    : BaseExpression(Expre...
```

[↑ Back to docs](filter_fulltext_expression_impl_cpp_docs.md)

### `file`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](filter_fulltext_expression_impl_cpp_docs.md)

### `filter_fulltext_expression`

```

module infinity_core:filter_fulltext_expression.impl;

```

[↑ Back to docs](filter_fulltext_expression_impl_cpp_docs.md)

### `fmt`

```
    }
    return fmt::format("FILTER_FULLTEXT('{}', '{}'{})", fields_, matching_text_, options_text_.empty() ? "" : fmt::format(", '{}'", options_text...
```

[↑ Back to docs](filter_fulltext_expression_impl_cpp_docs.md)

### `for`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](filter_fulltext_expression_impl_cpp_docs.md)

### `format`

```
    }
    return fmt::format("FILTER_FULLTEXT('{}', '{}'{})", fields_, matching_text_, options_text_.empty() ? "" : fmt::format(", '{}'", options_text...
```

[↑ Back to docs](filter_fulltext_expression_impl_cpp_docs.md)

### `function_expr`

```
import parsed_expr;
import function_expr;
import constant_expr;
```

[↑ Back to docs](filter_fulltext_expression_impl_cpp_docs.md)


## G

### `get_str_from_expr`

```
    }
    auto get_str_from_expr = [](const ParsedExpr *pared_expr) -> std::string {
        if (pared_expr->type_ != ParsedExprType::kConstant) {
```

[↑ Back to docs](filter_fulltext_expression_impl_cpp_docs.md)

### `governing`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](filter_fulltext_expression_impl_cpp_docs.md)


## H

### `Hash`

```

u64 FilterFulltextExpression::Hash() const {
    u64 h = 0;
```

[↑ Back to docs](filter_fulltext_expression_impl_cpp_docs.md)

### `hash`

```
    u64 h = 0;
    h ^= std::hash<std::string>()(fields_);
    h ^= std::hash<std::string>()(matching_text_);
```

[↑ Back to docs](filter_fulltext_expression_impl_cpp_docs.md)

### `https`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](filter_fulltext_expression_impl_cpp_docs.md)


## I

### `Inc`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](filter_fulltext_expression_impl_cpp_docs.md)

### `InfiniFlow`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](filter_fulltext_expression_impl_cpp_docs.md)

### `impl`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](filter_fulltext_expression_impl_cpp_docs.md)

### `implied`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](filter_fulltext_expression_impl_cpp_docs.md)

### `import`

```

import :filter_fulltext_expression;
import :base_expression;
```

[↑ Back to docs](filter_fulltext_expression_impl_cpp_docs.md)

### `infinity`

```

module infinity_core:filter_fulltext_expression.impl;

```

[↑ Back to docs](filter_fulltext_expression_impl_cpp_docs.md)

### `infinity_core`

```

module infinity_core:filter_fulltext_expression.impl;

```

[↑ Back to docs](filter_fulltext_expression_impl_cpp_docs.md)

### `infinity_exception`

```

import :infinity_exception;
import :status;
```

[↑ Back to docs](filter_fulltext_expression_impl_cpp_docs.md)


## K

### `KIND`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](filter_fulltext_expression_impl_cpp_docs.md)


## L

### `LICENSE`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](filter_fulltext_expression_impl_cpp_docs.md)

### `License`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](filter_fulltext_expression_impl_cpp_docs.md)

### `Licensed`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](filter_fulltext_expression_impl_cpp_docs.md)

### `LiteralType`

```
        auto *const_expr = static_cast<const ConstantExpr *>(pared_expr);
        if (const_expr->literal_type_ != LiteralType::kString) {
           ...
```

[↑ Back to docs](filter_fulltext_expression_impl_cpp_docs.md)

### `LogicalType`

```

DataType FilterFulltextExpression::Type() const { return DataType{LogicalType::kBoolean}; }

```

[↑ Back to docs](filter_fulltext_expression_impl_cpp_docs.md)

### `language`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](filter_fulltext_expression_impl_cpp_docs.md)

### `law`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](filter_fulltext_expression_impl_cpp_docs.md)

### `licenses`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](filter_fulltext_expression_impl_cpp_docs.md)

### `limitations`

```
// See the License for the specific language governing permissions and
// limitations under the License.

```

[↑ Back to docs](filter_fulltext_expression_impl_cpp_docs.md)

### `literal_type_`

```
        auto *const_expr = static_cast<const ConstantExpr *>(pared_expr);
        if (const_expr->literal_type_ != LiteralType::kString) {
           ...
```

[↑ Back to docs](filter_fulltext_expression_impl_cpp_docs.md)

### `logical_type`

```
import constant_expr;
import logical_type;

```

[↑ Back to docs](filter_fulltext_expression_impl_cpp_docs.md)


## M

### `make_shared`

```
    auto options_text = expr.arguments_->size() < 3 ? "" : get_str_from_expr((*expr.arguments_)[2]);
    return std::make_shared<FilterFulltextExpress...
```

[↑ Back to docs](filter_fulltext_expression_impl_cpp_docs.md)

### `matching_text`

```

FilterFulltextExpression::FilterFulltextExpression(std::string fields, std::string matching_text, std::string options_text)
    : BaseExpression(Expr...
```

[↑ Back to docs](filter_fulltext_expression_impl_cpp_docs.md)

### `matching_text_`

```
    : BaseExpression(ExpressionType::kFilterFullText, std::vector<std::shared_ptr<BaseExpression>>()), fields_(std::move(fields)),
      matching_text...
```

[↑ Back to docs](filter_fulltext_expression_impl_cpp_docs.md)

### `may`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](filter_fulltext_expression_impl_cpp_docs.md)

### `module`

```

module;

```

[↑ Back to docs](filter_fulltext_expression_impl_cpp_docs.md)

### `move`

```
FilterFulltextExpression::FilterFulltextExpression(std::string fields, std::string matching_text, std::string options_text)
    : BaseExpression(Expre...
```

[↑ Back to docs](filter_fulltext_expression_impl_cpp_docs.md)

### `must`

```
        if (pared_expr->type_ != ParsedExprType::kConstant) {
            RecoverableError(Status::SyntaxError("FILTER_FULLTEXT() arguments must be co...
```

[↑ Back to docs](filter_fulltext_expression_impl_cpp_docs.md)


## N

### `namespace`

```

namespace infinity {

```

[↑ Back to docs](filter_fulltext_expression_impl_cpp_docs.md)

### `not`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](filter_fulltext_expression_impl_cpp_docs.md)


## O

### `obtain`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](filter_fulltext_expression_impl_cpp_docs.md)

### `options_text`

```

FilterFulltextExpression::FilterFulltextExpression(std::string fields, std::string matching_text, std::string options_text)
    : BaseExpression(Expr...
```

[↑ Back to docs](filter_fulltext_expression_impl_cpp_docs.md)

### `options_text_`

```
    : BaseExpression(ExpressionType::kFilterFullText, std::vector<std::shared_ptr<BaseExpression>>()), fields_(std::move(fields)),
      matching_text...
```

[↑ Back to docs](filter_fulltext_expression_impl_cpp_docs.md)

### `org`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](filter_fulltext_expression_impl_cpp_docs.md)

### `other`

```

bool FilterFulltextExpression::Eq(const BaseExpression &other_base) const {
    if (other_base.type() != ExpressionType::kFilterFullText) {
```

[↑ Back to docs](filter_fulltext_expression_impl_cpp_docs.md)

### `other_base`

```

bool FilterFulltextExpression::Eq(const BaseExpression &other_base) const {
    if (other_base.type() != ExpressionType::kFilterFullText) {
```

[↑ Back to docs](filter_fulltext_expression_impl_cpp_docs.md)


## P

### `ParsedExpr`

```
    }
    auto get_str_from_expr = [](const ParsedExpr *pared_expr) -> std::string {
        if (pared_expr->type_ != ParsedExprType::kConstant) {
```

[↑ Back to docs](filter_fulltext_expression_impl_cpp_docs.md)

### `ParsedExprType`

```
    auto get_str_from_expr = [](const ParsedExpr *pared_expr) -> std::string {
        if (pared_expr->type_ != ParsedExprType::kConstant) {
         ...
```

[↑ Back to docs](filter_fulltext_expression_impl_cpp_docs.md)

### `pared_expr`

```
    }
    auto get_str_from_expr = [](const ParsedExpr *pared_expr) -> std::string {
        if (pared_expr->type_ != ParsedExprType::kConstant) {
```

[↑ Back to docs](filter_fulltext_expression_impl_cpp_docs.md)

### `parsed_expr`

```
import data_type;
import parsed_expr;
import function_expr;
```

[↑ Back to docs](filter_fulltext_expression_impl_cpp_docs.md)

### `permissions`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](filter_fulltext_expression_impl_cpp_docs.md)


## R

### `RecoverableError`

```
    if (!expr.arguments_ || expr.arguments_->size() < 2 || expr.arguments_->size() > 3) {
        RecoverableError(Status::SyntaxError("FILTER_FULLTEX...
```

[↑ Back to docs](filter_fulltext_expression_impl_cpp_docs.md)

### `required`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](filter_fulltext_expression_impl_cpp_docs.md)

### `requires`

```
    if (!expr.arguments_ || expr.arguments_->size() < 2 || expr.arguments_->size() > 3) {
        RecoverableError(Status::SyntaxError("FILTER_FULLTEX...
```

[↑ Back to docs](filter_fulltext_expression_impl_cpp_docs.md)

### `reserved`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](filter_fulltext_expression_impl_cpp_docs.md)

### `return`

```
    if (!alias_.empty()) {
        return alias_;
    }
```

[↑ Back to docs](filter_fulltext_expression_impl_cpp_docs.md)

### `rights`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](filter_fulltext_expression_impl_cpp_docs.md)


## S

### `See`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](filter_fulltext_expression_impl_cpp_docs.md)

### `Status`

```
    if (!expr.arguments_ || expr.arguments_->size() < 2 || expr.arguments_->size() > 3) {
        RecoverableError(Status::SyntaxError("FILTER_FULLTEX...
```

[↑ Back to docs](filter_fulltext_expression_impl_cpp_docs.md)

### `SyntaxError`

```
    if (!expr.arguments_ || expr.arguments_->size() < 2 || expr.arguments_->size() > 3) {
        RecoverableError(Status::SyntaxError("FILTER_FULLTEX...
```

[↑ Back to docs](filter_fulltext_expression_impl_cpp_docs.md)

### `shared_ptr`

```
FilterFulltextExpression::FilterFulltextExpression(std::string fields, std::string matching_text, std::string options_text)
    : BaseExpression(Expre...
```

[↑ Back to docs](filter_fulltext_expression_impl_cpp_docs.md)

### `size`

```
std::shared_ptr<FilterFulltextExpression> FilterFulltextExpression::BuildFilterFulltextExpression(const FunctionExpr &expr) {
    if (!expr.arguments_...
```

[↑ Back to docs](filter_fulltext_expression_impl_cpp_docs.md)

### `software`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](filter_fulltext_expression_impl_cpp_docs.md)

### `specific`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](filter_fulltext_expression_impl_cpp_docs.md)

### `static_cast`

```
        }
        auto *const_expr = static_cast<const ConstantExpr *>(pared_expr);
        if (const_expr->literal_type_ != LiteralType::kString) {
```

[↑ Back to docs](filter_fulltext_expression_impl_cpp_docs.md)

### `status`

```
import :infinity_exception;
import :status;
import :block_index;
```

[↑ Back to docs](filter_fulltext_expression_impl_cpp_docs.md)

### `std`

```

FilterFulltextExpression::FilterFulltextExpression(std::string fields, std::string matching_text, std::string options_text)
    : BaseExpression(Expr...
```

[↑ Back to docs](filter_fulltext_expression_impl_cpp_docs.md)

### `strcmp`

```
    const auto &other = static_cast<const FilterFulltextExpression &>(other_base);
    return std::strcmp(fields_.c_str(), other.fields_.c_str()) == 0...
```

[↑ Back to docs](filter_fulltext_expression_impl_cpp_docs.md)

### `string`

```

FilterFulltextExpression::FilterFulltextExpression(std::string fields, std::string matching_text, std::string options_text)
    : BaseExpression(Expr...
```

[↑ Back to docs](filter_fulltext_expression_impl_cpp_docs.md)

### `strings`

```
        if (pared_expr->type_ != ParsedExprType::kConstant) {
            RecoverableError(Status::SyntaxError("FILTER_FULLTEXT() arguments must be co...
```

[↑ Back to docs](filter_fulltext_expression_impl_cpp_docs.md)


## T

### `ToString`

```

std::string FilterFulltextExpression::ToString() const {
    if (!alias_.empty()) {
```

[↑ Back to docs](filter_fulltext_expression_impl_cpp_docs.md)

### `Type`

```
FilterFulltextExpression::FilterFulltextExpression(std::string fields, std::string matching_text, std::string options_text)
    : BaseExpression(Expre...
```

[↑ Back to docs](filter_fulltext_expression_impl_cpp_docs.md)

### `the`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](filter_fulltext_expression_impl_cpp_docs.md)

### `third_party`

```

import third_party;

```

[↑ Back to docs](filter_fulltext_expression_impl_cpp_docs.md)

### `this`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](filter_fulltext_expression_impl_cpp_docs.md)

### `type`

```
import :base_expression;
import :expression_type;

```

[↑ Back to docs](filter_fulltext_expression_impl_cpp_docs.md)

### `type_`

```
    auto get_str_from_expr = [](const ParsedExpr *pared_expr) -> std::string {
        if (pared_expr->type_ != ParsedExprType::kConstant) {
         ...
```

[↑ Back to docs](filter_fulltext_expression_impl_cpp_docs.md)


## U

### `Unless`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](filter_fulltext_expression_impl_cpp_docs.md)

### `u64`

```

u64 FilterFulltextExpression::Hash() const {
    u64 h = 0;
```

[↑ Back to docs](filter_fulltext_expression_impl_cpp_docs.md)

### `under`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](filter_fulltext_expression_impl_cpp_docs.md)

### `use`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](filter_fulltext_expression_impl_cpp_docs.md)


## V

### `Version`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](filter_fulltext_expression_impl_cpp_docs.md)

### `vector`

```
FilterFulltextExpression::FilterFulltextExpression(std::string fields, std::string matching_text, std::string options_text)
    : BaseExpression(Expre...
```

[↑ Back to docs](filter_fulltext_expression_impl_cpp_docs.md)


## W

### `WARRANTIES`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](filter_fulltext_expression_impl_cpp_docs.md)

### `WITHOUT`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](filter_fulltext_expression_impl_cpp_docs.md)

### `with`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](filter_fulltext_expression_impl_cpp_docs.md)

### `writing`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](filter_fulltext_expression_impl_cpp_docs.md)

### `www`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](filter_fulltext_expression_impl_cpp_docs.md)


## Y

### `You`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](filter_fulltext_expression_impl_cpp_docs.md)

### `you`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](filter_fulltext_expression_impl_cpp_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
