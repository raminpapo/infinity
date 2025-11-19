# Keywords Index: column_expression_impl.cpp

**Source:** `src/expression/column_expression_impl.cpp`
**Total Keywords:** 114

---


## A

### `ANY`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](column_expression_impl_cpp_docs.md)

### `All`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](column_expression_impl_cpp_docs.md)

### `Apache`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](column_expression_impl_cpp_docs.md)

### `agreed`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](column_expression_impl_cpp_docs.md)

### `alias_`

```
std::string ColumnExpression::ToString() const {
    if (alias_.empty()) {
        bool all_digits{true};
```

[↑ Back to docs](column_expression_impl_cpp_docs.md)

### `all_digits`

```
    if (alias_.empty()) {
        bool all_digits{true};
        size_t column_count = column_name_.size();
```

[↑ Back to docs](column_expression_impl_cpp_docs.md)

### `and`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](column_expression_impl_cpp_docs.md)

### `apache`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](column_expression_impl_cpp_docs.md)

### `applicable`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](column_expression_impl_cpp_docs.md)

### `auto`

```
    }
    const auto &other_column = static_cast<const ColumnExpression &>(other);
    if (bool eq = table_name_ == other_column.table_name_ && column...
```

[↑ Back to docs](column_expression_impl_cpp_docs.md)


## B

### `BASIS`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](column_expression_impl_cpp_docs.md)

### `BaseExpression`

```
                                   std::optional<SpecialType> special)
    : BaseExpression(ExpressionType::kColumn, {}), data_type_(std::move(data_ty...
```

[↑ Back to docs](column_expression_impl_cpp_docs.md)

### `binding_`

```
                                   std::optional<SpecialType> special)
    : BaseExpression(ExpressionType::kColumn, {}), data_type_(std::move(data_ty...
```

[↑ Back to docs](column_expression_impl_cpp_docs.md)

### `bool`

```
    if (alias_.empty()) {
        bool all_digits{true};
        size_t column_count = column_name_.size();
```

[↑ Back to docs](column_expression_impl_cpp_docs.md)

### `break`

```
                all_digits = false;
                break;
            }
```

[↑ Back to docs](column_expression_impl_cpp_docs.md)


## C

### `CONDITIONS`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](column_expression_impl_cpp_docs.md)

### `ColumnExpression`

```

ColumnExpression::ColumnExpression(DataType data_type,
                                   std::string table_name,
```

[↑ Back to docs](column_expression_impl_cpp_docs.md)

### `Copyright`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](column_expression_impl_cpp_docs.md)

### `char`

```
        for (size_t idx = 0; idx < column_count; ++idx) {
            if (char a = column_name_[idx]; !std::isdigit(a)) {
                all_digits =...
```

[↑ Back to docs](column_expression_impl_cpp_docs.md)

### `column_count`

```
        bool all_digits{true};
        size_t column_count = column_name_.size();
        for (size_t idx = 0; idx < column_count; ++idx) {
```

[↑ Back to docs](column_expression_impl_cpp_docs.md)

### `column_expression`

```

module infinity_core:column_expression.impl;

```

[↑ Back to docs](column_expression_impl_cpp_docs.md)

### `column_index`

```
                                   std::string column_name,
                                   i64 column_index,
                                   i6...
```

[↑ Back to docs](column_expression_impl_cpp_docs.md)

### `column_name`

```
                                   u64 table_index,
                                   std::string column_name,
                                   i64...
```

[↑ Back to docs](column_expression_impl_cpp_docs.md)

### `column_name_`

```
    : BaseExpression(ExpressionType::kColumn, {}), data_type_(std::move(data_type)), binding_(table_index, column_index),
      table_name_(std::move(...
```

[↑ Back to docs](column_expression_impl_cpp_docs.md)

### `compliance`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](column_expression_impl_cpp_docs.md)

### `const`

```

std::string ColumnExpression::ToString() const {
    if (alias_.empty()) {
```

[↑ Back to docs](column_expression_impl_cpp_docs.md)

### `copy`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](column_expression_impl_cpp_docs.md)


## D

### `DataType`

```

ColumnExpression::ColumnExpression(DataType data_type,
                                   std::string table_name,
```

[↑ Back to docs](column_expression_impl_cpp_docs.md)

### `data_type`

```

import data_type;

```

[↑ Back to docs](column_expression_impl_cpp_docs.md)

### `data_type_`

```
                                   std::optional<SpecialType> special)
    : BaseExpression(ExpressionType::kColumn, {}), data_type_(std::move(data_ty...
```

[↑ Back to docs](column_expression_impl_cpp_docs.md)

### `depth`

```
                                   i64 column_index,
                                   i64 depth,
                                   std::optional<Sp...
```

[↑ Back to docs](column_expression_impl_cpp_docs.md)

### `depth_`

```
    : BaseExpression(ExpressionType::kColumn, {}), data_type_(std::move(data_type)), binding_(table_index, column_index),
      table_name_(std::move(...
```

[↑ Back to docs](column_expression_impl_cpp_docs.md)

### `distributed`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](column_expression_impl_cpp_docs.md)


## E

### `ExpressionType`

```
                                   std::optional<SpecialType> special)
    : BaseExpression(ExpressionType::kColumn, {}), data_type_(std::move(data_ty...
```

[↑ Back to docs](column_expression_impl_cpp_docs.md)

### `either`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](column_expression_impl_cpp_docs.md)

### `else`

```
            return fmt::format("{}.{}", table_name_, column_name_);
        } else {
            return column_name_;
```

[↑ Back to docs](column_expression_impl_cpp_docs.md)

### `empty`

```
std::string ColumnExpression::ToString() const {
    if (alias_.empty()) {
        bool all_digits{true};
```

[↑ Back to docs](column_expression_impl_cpp_docs.md)

### `except`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](column_expression_impl_cpp_docs.md)

### `express`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](column_expression_impl_cpp_docs.md)

### `expression_type`

```

import :expression_type;
import :special_function;
```

[↑ Back to docs](column_expression_impl_cpp_docs.md)


## F

### `false`

```
            if (char a = column_name_[idx]; !std::isdigit(a)) {
                all_digits = false;
                break;
```

[↑ Back to docs](column_expression_impl_cpp_docs.md)

### `file`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](column_expression_impl_cpp_docs.md)

### `fmt`

```
        if (all_digits) {
            return fmt::format("{}.{}", table_name_, column_name_);
        } else {
```

[↑ Back to docs](column_expression_impl_cpp_docs.md)

### `for`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](column_expression_impl_cpp_docs.md)

### `format`

```
        if (all_digits) {
            return fmt::format("{}.{}", table_name_, column_name_);
        } else {
```

[↑ Back to docs](column_expression_impl_cpp_docs.md)


## G

### `governing`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](column_expression_impl_cpp_docs.md)


## H

### `Hash`

```

u64 ColumnExpression::Hash() const {
    u64 h = 0;
```

[↑ Back to docs](column_expression_impl_cpp_docs.md)

### `hash`

```
    u64 h = 0;
    h ^= std::hash<std::string>()(table_name_);
    h ^= std::hash<std::string>()(column_name_);
```

[↑ Back to docs](column_expression_impl_cpp_docs.md)

### `https`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](column_expression_impl_cpp_docs.md)


## I

### `Inc`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](column_expression_impl_cpp_docs.md)

### `InfiniFlow`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](column_expression_impl_cpp_docs.md)

### `i64`

```
                                   std::string column_name,
                                   i64 column_index,
                                   i6...
```

[↑ Back to docs](column_expression_impl_cpp_docs.md)

### `idx`

```
        size_t column_count = column_name_.size();
        for (size_t idx = 0; idx < column_count; ++idx) {
            if (char a = column_name_[idx...
```

[↑ Back to docs](column_expression_impl_cpp_docs.md)

### `impl`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](column_expression_impl_cpp_docs.md)

### `implied`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](column_expression_impl_cpp_docs.md)

### `import`

```

import :column_expression;

```

[↑ Back to docs](column_expression_impl_cpp_docs.md)

### `infinity`

```

module infinity_core:column_expression.impl;

```

[↑ Back to docs](column_expression_impl_cpp_docs.md)

### `infinity_core`

```

module infinity_core:column_expression.impl;

```

[↑ Back to docs](column_expression_impl_cpp_docs.md)

### `isdigit`

```
        for (size_t idx = 0; idx < column_count; ++idx) {
            if (char a = column_name_[idx]; !std::isdigit(a)) {
                all_digits =...
```

[↑ Back to docs](column_expression_impl_cpp_docs.md)


## K

### `KIND`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](column_expression_impl_cpp_docs.md)


## L

### `LICENSE`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](column_expression_impl_cpp_docs.md)

### `License`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](column_expression_impl_cpp_docs.md)

### `Licensed`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](column_expression_impl_cpp_docs.md)

### `language`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](column_expression_impl_cpp_docs.md)

### `law`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](column_expression_impl_cpp_docs.md)

### `licenses`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](column_expression_impl_cpp_docs.md)

### `limitations`

```
// See the License for the specific language governing permissions and
// limitations under the License.

```

[↑ Back to docs](column_expression_impl_cpp_docs.md)


## M

### `may`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](column_expression_impl_cpp_docs.md)

### `module`

```

module;

```

[↑ Back to docs](column_expression_impl_cpp_docs.md)

### `move`

```
                                   std::optional<SpecialType> special)
    : BaseExpression(ExpressionType::kColumn, {}), data_type_(std::move(data_ty...
```

[↑ Back to docs](column_expression_impl_cpp_docs.md)


## N

### `namespace`

```

namespace infinity {

```

[↑ Back to docs](column_expression_impl_cpp_docs.md)

### `not`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](column_expression_impl_cpp_docs.md)


## O

### `obtain`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](column_expression_impl_cpp_docs.md)

### `optional`

```
                                   i64 depth,
                                   std::optional<SpecialType> special)
    : BaseExpression(ExpressionTy...
```

[↑ Back to docs](column_expression_impl_cpp_docs.md)

### `org`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](column_expression_impl_cpp_docs.md)

### `other`

```

bool ColumnExpression::Eq(const BaseExpression &other) const {
    if (other.type() != ExpressionType::kColumn) {
```

[↑ Back to docs](column_expression_impl_cpp_docs.md)

### `other_column`

```
    }
    const auto &other_column = static_cast<const ColumnExpression &>(other);
    if (bool eq = table_name_ == other_column.table_name_ && column...
```

[↑ Back to docs](column_expression_impl_cpp_docs.md)


## P

### `permissions`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](column_expression_impl_cpp_docs.md)


## R

### `required`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](column_expression_impl_cpp_docs.md)

### `reserved`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](column_expression_impl_cpp_docs.md)

### `return`

```
        if (all_digits) {
            return fmt::format("{}.{}", table_name_, column_name_);
        } else {
```

[↑ Back to docs](column_expression_impl_cpp_docs.md)

### `rights`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](column_expression_impl_cpp_docs.md)


## S

### `See`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](column_expression_impl_cpp_docs.md)

### `SpecialType`

```
                                   i64 depth,
                                   std::optional<SpecialType> special)
    : BaseExpression(ExpressionTy...
```

[↑ Back to docs](column_expression_impl_cpp_docs.md)

### `size`

```
        bool all_digits{true};
        size_t column_count = column_name_.size();
        for (size_t idx = 0; idx < column_count; ++idx) {
```

[↑ Back to docs](column_expression_impl_cpp_docs.md)

### `size_t`

```
        bool all_digits{true};
        size_t column_count = column_name_.size();
        for (size_t idx = 0; idx < column_count; ++idx) {
```

[↑ Back to docs](column_expression_impl_cpp_docs.md)

### `software`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](column_expression_impl_cpp_docs.md)

### `special`

```
import :expression_type;
import :special_function;

```

[↑ Back to docs](column_expression_impl_cpp_docs.md)

### `special_`

```
import :expression_type;
import :special_function;

```

[↑ Back to docs](column_expression_impl_cpp_docs.md)

### `special_function`

```
import :expression_type;
import :special_function;

```

[↑ Back to docs](column_expression_impl_cpp_docs.md)

### `specific`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](column_expression_impl_cpp_docs.md)

### `static_cast`

```
    }
    const auto &other_column = static_cast<const ColumnExpression &>(other);
    if (bool eq = table_name_ == other_column.table_name_ && column...
```

[↑ Back to docs](column_expression_impl_cpp_docs.md)

### `std`

```

import std;

```

[↑ Back to docs](column_expression_impl_cpp_docs.md)

### `string`

```
ColumnExpression::ColumnExpression(DataType data_type,
                                   std::string table_name,
                                   u...
```

[↑ Back to docs](column_expression_impl_cpp_docs.md)


## T

### `ToString`

```

std::string ColumnExpression::ToString() const {
    if (alias_.empty()) {
```

[↑ Back to docs](column_expression_impl_cpp_docs.md)

### `table_index`

```
                                   std::string table_name,
                                   u64 table_index,
                                   std:...
```

[↑ Back to docs](column_expression_impl_cpp_docs.md)

### `table_name`

```
ColumnExpression::ColumnExpression(DataType data_type,
                                   std::string table_name,
                                   u...
```

[↑ Back to docs](column_expression_impl_cpp_docs.md)

### `table_name_`

```
    : BaseExpression(ExpressionType::kColumn, {}), data_type_(std::move(data_type)), binding_(table_index, column_index),
      table_name_(std::move(...
```

[↑ Back to docs](column_expression_impl_cpp_docs.md)

### `the`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](column_expression_impl_cpp_docs.md)

### `this`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](column_expression_impl_cpp_docs.md)

### `true`

```
    if (alias_.empty()) {
        bool all_digits{true};
        size_t column_count = column_name_.size();
```

[↑ Back to docs](column_expression_impl_cpp_docs.md)

### `type`

```

import :expression_type;
import :special_function;
```

[↑ Back to docs](column_expression_impl_cpp_docs.md)


## U

### `Unless`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](column_expression_impl_cpp_docs.md)

### `u64`

```
                                   std::string table_name,
                                   u64 table_index,
                                   std:...
```

[↑ Back to docs](column_expression_impl_cpp_docs.md)

### `under`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](column_expression_impl_cpp_docs.md)

### `use`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](column_expression_impl_cpp_docs.md)


## V

### `Version`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](column_expression_impl_cpp_docs.md)


## W

### `WARRANTIES`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](column_expression_impl_cpp_docs.md)

### `WITHOUT`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](column_expression_impl_cpp_docs.md)

### `with`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](column_expression_impl_cpp_docs.md)

### `writing`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](column_expression_impl_cpp_docs.md)

### `www`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](column_expression_impl_cpp_docs.md)


## Y

### `You`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](column_expression_impl_cpp_docs.md)

### `you`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](column_expression_impl_cpp_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
