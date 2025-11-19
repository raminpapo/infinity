# Keywords Index: match_sparse_expression_impl.cpp

**Source:** `src/expression/match_sparse_expression_impl.cpp`
**Total Keywords:** 168

---


## A

### `ANY`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](match_sparse_expression_impl_cpp_docs.md)

### `All`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](match_sparse_expression_impl_cpp_docs.md)

### `Apache`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](match_sparse_expression_impl_cpp_docs.md)

### `agreed`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](match_sparse_expression_impl_cpp_docs.md)

### `and`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](match_sparse_expression_impl_cpp_docs.md)

### `apache`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](match_sparse_expression_impl_cpp_docs.md)

### `applicable`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](match_sparse_expression_impl_cpp_docs.md)

### `arg`

```
      ignore_index_(ignore_index) {
    column_expr_ = static_cast<const ColumnExpression *>(arguments_[0].get());
    this->MakeQuery(query_sparse_ex...
```

[↑ Back to docs](match_sparse_expression_impl_cpp_docs.md)

### `arguments_`

```
      ignore_index_(ignore_index) {
    column_expr_ = static_cast<const ColumnExpression *>(arguments_[0].get());
    this->MakeQuery(query_sparse_ex...
```

[↑ Back to docs](match_sparse_expression_impl_cpp_docs.md)

### `auto`

```
    const DataType &column_type = column_expr_->Type();
    const auto *sparse_info = static_cast<const SparseInfo *>(column_type.type_info().get());
...
```

[↑ Back to docs](match_sparse_expression_impl_cpp_docs.md)


## B

### `BASIS`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](match_sparse_expression_impl_cpp_docs.md)

### `BaseExpression`

```

MatchSparseExpression::MatchSparseExpression(std::vector<std::shared_ptr<BaseExpression>> search_column,
                                            ...
```

[↑ Back to docs](match_sparse_expression_impl_cpp_docs.md)

### `BoundCastFunc`

```
    const auto &column_type = column_expr_->Type();
    BoundCastFunc cast = CastFunction::GetBoundFunc(query_sparse_expr->Type(), column_type);
    q...
```

[↑ Back to docs](match_sparse_expression_impl_cpp_docs.md)

### `bool`

```
                                             std::string index_name,
                                             bool ignore_index)
    : BaseExpress...
```

[↑ Back to docs](match_sparse_expression_impl_cpp_docs.md)

### `bound_cast_func`

```
import :cast_expression;
import :bound_cast_func;
import :value;
```

[↑ Back to docs](match_sparse_expression_impl_cpp_docs.md)


## C

### `CONDITIONS`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](match_sparse_expression_impl_cpp_docs.md)

### `CastExpression`

```
    BoundCastFunc cast = CastFunction::GetBoundFunc(query_sparse_expr->Type(), column_type);
    query_sparse_expr_ = std::make_shared<CastExpression>...
```

[↑ Back to docs](match_sparse_expression_impl_cpp_docs.md)

### `CastFunction`

```
    const auto &column_type = column_expr_->Type();
    BoundCastFunc cast = CastFunction::GetBoundFunc(query_sparse_expr->Type(), column_type);
    q...
```

[↑ Back to docs](match_sparse_expression_impl_cpp_docs.md)

### `ColumnExpression`

```
      ignore_index_(ignore_index) {
    column_expr_ = static_cast<const ColumnExpression *>(arguments_[0].get());
    this->MakeQuery(query_sparse_ex...
```

[↑ Back to docs](match_sparse_expression_impl_cpp_docs.md)

### `Copyright`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](match_sparse_expression_impl_cpp_docs.md)

### `case`

```
    switch (sparse_info->DataType()) {
        case EmbeddingDataType::kElemBit: {
            switch (sparse_info->IndexType()) {
```

[↑ Back to docs](match_sparse_expression_impl_cpp_docs.md)

### `cast`

```
import :infinity_exception;
import :cast_function;
import :cast_expression;
```

[↑ Back to docs](match_sparse_expression_impl_cpp_docs.md)

### `cast_expression`

```
import :cast_function;
import :cast_expression;
import :bound_cast_func;
```

[↑ Back to docs](match_sparse_expression_impl_cpp_docs.md)

### `cast_function`

```
import :infinity_exception;
import :cast_function;
import :cast_expression;
```

[↑ Back to docs](match_sparse_expression_impl_cpp_docs.md)

### `column_expr_`

```
      ignore_index_(ignore_index) {
    column_expr_ = static_cast<const ColumnExpression *>(arguments_[0].get());
    this->MakeQuery(query_sparse_ex...
```

[↑ Back to docs](match_sparse_expression_impl_cpp_docs.md)

### `column_expression`

```

import :column_expression;
import :status;
```

[↑ Back to docs](match_sparse_expression_impl_cpp_docs.md)

### `column_type`

```
DataType MatchSparseExpression::Type() const {
    const DataType &column_type = column_expr_->Type();
    const auto *sparse_info = static_cast<const...
```

[↑ Back to docs](match_sparse_expression_impl_cpp_docs.md)

### `compat`

```

import std.compat;
import third_party;
```

[↑ Back to docs](match_sparse_expression_impl_cpp_docs.md)

### `compliance`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](match_sparse_expression_impl_cpp_docs.md)

### `const`

```
import data_type;
import constant_expr;
import sparse_info;
```

[↑ Back to docs](match_sparse_expression_impl_cpp_docs.md)

### `constant_expr`

```
import data_type;
import constant_expr;
import sparse_info;
```

[↑ Back to docs](match_sparse_expression_impl_cpp_docs.md)

### `copy`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](match_sparse_expression_impl_cpp_docs.md)


## D

### `DataType`

```

DataType MatchSparseExpression::Type() const {
    const DataType &column_type = column_expr_->Type();
```

[↑ Back to docs](match_sparse_expression_impl_cpp_docs.md)

### `data_type`

```
import statement_common;
import data_type;
import constant_expr;
```

[↑ Back to docs](match_sparse_expression_impl_cpp_docs.md)

### `default`

```
                }
                default: {
                    UnrecoverableError("Invalid index type.");
```

[↑ Back to docs](match_sparse_expression_impl_cpp_docs.md)

### `distributed`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](match_sparse_expression_impl_cpp_docs.md)


## E

### `EmbeddingDataType`

```
    switch (sparse_info->DataType()) {
        case EmbeddingDataType::kElemBit: {
            switch (sparse_info->IndexType()) {
```

[↑ Back to docs](match_sparse_expression_impl_cpp_docs.md)

### `ExpressionType`

```
                                             bool ignore_index)
    : BaseExpression(ExpressionType::kMatchSparse, std::move(search_column)), metric_t...
```

[↑ Back to docs](match_sparse_expression_impl_cpp_docs.md)

### `either`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](match_sparse_expression_impl_cpp_docs.md)

### `except`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](match_sparse_expression_impl_cpp_docs.md)

### `express`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](match_sparse_expression_impl_cpp_docs.md)


## F

### `false`

```
    if (other_base.type() != ExpressionType::kMatchSparse) {
        return false;
    }
```

[↑ Back to docs](match_sparse_expression_impl_cpp_docs.md)

### `file`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](match_sparse_expression_impl_cpp_docs.md)

### `fmt`

```

    return fmt::format("MATCH SPARSE ({}, [{}], {}, {}{}) WITH ({}) USING INDEX ({})",
                       column_expr_->Name(),
```

[↑ Back to docs](match_sparse_expression_impl_cpp_docs.md)

### `for`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](match_sparse_expression_impl_cpp_docs.md)

### `format`

```

    return fmt::format("MATCH SPARSE ({}, [{}], {}, {}{}) WITH ({}) USING INDEX ({})",
                       column_expr_->Name(),
```

[↑ Back to docs](match_sparse_expression_impl_cpp_docs.md)


## G

### `GetBoundFunc`

```
    const auto &column_type = column_expr_->Type();
    BoundCastFunc cast = CastFunction::GetBoundFunc(query_sparse_expr->Type(), column_type);
    q...
```

[↑ Back to docs](match_sparse_expression_impl_cpp_docs.md)

### `get`

```
      ignore_index_(ignore_index) {
    column_expr_ = static_cast<const ColumnExpression *>(arguments_[0].get());
    this->MakeQuery(query_sparse_ex...
```

[↑ Back to docs](match_sparse_expression_impl_cpp_docs.md)

### `governing`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](match_sparse_expression_impl_cpp_docs.md)


## H

### `Hash`

```

u64 MatchSparseExpression::Hash() const {
    u64 h = 0;
```

[↑ Back to docs](match_sparse_expression_impl_cpp_docs.md)

### `hash`

```
    h ^= query_sparse_expr_->Hash();
    h ^= std::hash<SparseMetricType>()(metric_type_);
    h ^= std::hash<size_t>()(query_n_);
```

[↑ Back to docs](match_sparse_expression_impl_cpp_docs.md)

### `https`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](match_sparse_expression_impl_cpp_docs.md)


## I

### `INDEX`

```

    return fmt::format("MATCH SPARSE ({}, [{}], {}, {}{}) WITH ({}) USING INDEX ({})",
                       column_expr_->Name(),
```

[↑ Back to docs](match_sparse_expression_impl_cpp_docs.md)

### `Inc`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](match_sparse_expression_impl_cpp_docs.md)

### `IndexType`

```
        case EmbeddingDataType::kElemBit: {
            switch (sparse_info->IndexType()) {
                case EmbeddingDataType::kElemInt8: {
```

[↑ Back to docs](match_sparse_expression_impl_cpp_docs.md)

### `InfiniFlow`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](match_sparse_expression_impl_cpp_docs.md)

### `InitParameter`

```
                                             size_t topn,
                                             std::vector<std::unique_ptr<InitParameter>> opt...
```

[↑ Back to docs](match_sparse_expression_impl_cpp_docs.md)

### `Invalid`

```
                default: {
                    UnrecoverableError("Invalid index type.");
                }
```

[↑ Back to docs](match_sparse_expression_impl_cpp_docs.md)

### `ignore_index`

```
                                             std::string index_name,
                                             bool ignore_index)
    : BaseExpress...
```

[↑ Back to docs](match_sparse_expression_impl_cpp_docs.md)

### `ignore_index_`

```
      opt_params_(std::move(opt_params)), optional_filter_(std::move(optional_filter)), index_name_(std::move(index_name)),
      ignore_index_(ignore...
```

[↑ Back to docs](match_sparse_expression_impl_cpp_docs.md)

### `impl`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](match_sparse_expression_impl_cpp_docs.md)

### `implied`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](match_sparse_expression_impl_cpp_docs.md)

### `import`

```

import :match_sparse_expression;

```

[↑ Back to docs](match_sparse_expression_impl_cpp_docs.md)

### `index`

```
                                             std::shared_ptr<BaseExpression> optional_filter,
                                             std::string...
```

[↑ Back to docs](match_sparse_expression_impl_cpp_docs.md)

### `index_name`

```
                                             std::shared_ptr<BaseExpression> optional_filter,
                                             std::string...
```

[↑ Back to docs](match_sparse_expression_impl_cpp_docs.md)

### `index_name_`

```
    : BaseExpression(ExpressionType::kMatchSparse, std::move(search_column)), metric_type_(metric_type), query_n_(query_n), topn_(topn),
      opt_par...
```

[↑ Back to docs](match_sparse_expression_impl_cpp_docs.md)

### `infinity`

```

module infinity_core:match_sparse_expression.impl;

```

[↑ Back to docs](match_sparse_expression_impl_cpp_docs.md)

### `infinity_core`

```

module infinity_core:match_sparse_expression.impl;

```

[↑ Back to docs](match_sparse_expression_impl_cpp_docs.md)

### `infinity_exception`

```
import :logger;
import :infinity_exception;
import :cast_function;
```

[↑ Back to docs](match_sparse_expression_impl_cpp_docs.md)

### `internal_types`

```
import logical_type;
import internal_types;

```

[↑ Back to docs](match_sparse_expression_impl_cpp_docs.md)


## K

### `KIND`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](match_sparse_expression_impl_cpp_docs.md)


## L

### `LICENSE`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](match_sparse_expression_impl_cpp_docs.md)

### `License`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](match_sparse_expression_impl_cpp_docs.md)

### `Licensed`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](match_sparse_expression_impl_cpp_docs.md)

### `LogicalType`

```
                case EmbeddingDataType::kElemInt8: {
                    return DataType(LogicalType::kTinyInt);
                }
```

[↑ Back to docs](match_sparse_expression_impl_cpp_docs.md)

### `language`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](match_sparse_expression_impl_cpp_docs.md)

### `law`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](match_sparse_expression_impl_cpp_docs.md)

### `licenses`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](match_sparse_expression_impl_cpp_docs.md)

### `limitations`

```
// See the License for the specific language governing permissions and
// limitations under the License.

```

[↑ Back to docs](match_sparse_expression_impl_cpp_docs.md)

### `logger`

```
import :status;
import :logger;
import :infinity_exception;
```

[↑ Back to docs](match_sparse_expression_impl_cpp_docs.md)

### `logical_type`

```
import sparse_info;
import logical_type;
import internal_types;
```

[↑ Back to docs](match_sparse_expression_impl_cpp_docs.md)


## M

### `MATCH`

```

    return fmt::format("MATCH SPARSE ({}, [{}], {}, {}{}) WITH ({}) USING INDEX ({})",
                       column_expr_->Name(),
```

[↑ Back to docs](match_sparse_expression_impl_cpp_docs.md)

### `MakeQuery`

```
    column_expr_ = static_cast<const ColumnExpression *>(arguments_[0].get());
    this->MakeQuery(query_sparse_expr);
}
```

[↑ Back to docs](match_sparse_expression_impl_cpp_docs.md)

### `MatchSparseExpr`

```

MatchSparseExpression::MatchSparseExpression(std::vector<std::shared_ptr<BaseExpression>> search_column,
                                            ...
```

[↑ Back to docs](match_sparse_expression_impl_cpp_docs.md)

### `MatchSparseExpression`

```

MatchSparseExpression::MatchSparseExpression(std::vector<std::shared_ptr<BaseExpression>> search_column,
                                            ...
```

[↑ Back to docs](match_sparse_expression_impl_cpp_docs.md)

### `MetricTypeToString`

```
                       sparse_str,
                       MatchSparseExpr::MetricTypeToString(metric_type_),
                       topn_,
```

[↑ Back to docs](match_sparse_expression_impl_cpp_docs.md)

### `make_shared`

```
    BoundCastFunc cast = CastFunction::GetBoundFunc(query_sparse_expr->Type(), column_type);
    query_sparse_expr_ = std::make_shared<CastExpression>...
```

[↑ Back to docs](match_sparse_expression_impl_cpp_docs.md)

### `match_sparse_expr`

```

module infinity_core:match_sparse_expression.impl;

```

[↑ Back to docs](match_sparse_expression_impl_cpp_docs.md)

### `match_sparse_expression`

```

module infinity_core:match_sparse_expression.impl;

```

[↑ Back to docs](match_sparse_expression_impl_cpp_docs.md)

### `may`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](match_sparse_expression_impl_cpp_docs.md)

### `metric_type`

```
                                             std::shared_ptr<BaseExpression> query_sparse_expr,
                                             SparseMet...
```

[↑ Back to docs](match_sparse_expression_impl_cpp_docs.md)

### `metric_type_`

```
                                             bool ignore_index)
    : BaseExpression(ExpressionType::kMatchSparse, std::move(search_column)), metric_t...
```

[↑ Back to docs](match_sparse_expression_impl_cpp_docs.md)

### `module`

```

module;

```

[↑ Back to docs](match_sparse_expression_impl_cpp_docs.md)

### `move`

```
                                             bool ignore_index)
    : BaseExpression(ExpressionType::kMatchSparse, std::move(search_column)), metric_t...
```

[↑ Back to docs](match_sparse_expression_impl_cpp_docs.md)


## N

### `Name`

```
    return fmt::format("MATCH SPARSE ({}, [{}], {}, {}{}) WITH ({}) USING INDEX ({})",
                       column_expr_->Name(),
                  ...
```

[↑ Back to docs](match_sparse_expression_impl_cpp_docs.md)

### `namespace`

```

namespace infinity {

```

[↑ Back to docs](match_sparse_expression_impl_cpp_docs.md)

### `not`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](match_sparse_expression_impl_cpp_docs.md)


## O

### `obtain`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](match_sparse_expression_impl_cpp_docs.md)

### `opt_num`

```
    std::stringstream ss;
    size_t opt_num = opt_params_.size();
    for (size_t i = 0; i < opt_num; ++i) {
```

[↑ Back to docs](match_sparse_expression_impl_cpp_docs.md)

### `opt_params`

```
                                             size_t topn,
                                             std::vector<std::unique_ptr<InitParameter>> opt...
```

[↑ Back to docs](match_sparse_expression_impl_cpp_docs.md)

### `opt_params_`

```
    : BaseExpression(ExpressionType::kMatchSparse, std::move(search_column)), metric_type_(metric_type), query_n_(query_n), topn_(topn),
      opt_par...
```

[↑ Back to docs](match_sparse_expression_impl_cpp_docs.md)

### `opt_str`

```
    }
    std::string opt_str = ss.str();

```

[↑ Back to docs](match_sparse_expression_impl_cpp_docs.md)

### `optional_filter`

```
                                             std::vector<std::unique_ptr<InitParameter>> opt_params,
                                             std:...
```

[↑ Back to docs](match_sparse_expression_impl_cpp_docs.md)

### `optional_filter_`

```
    : BaseExpression(ExpressionType::kMatchSparse, std::move(search_column)), metric_type_(metric_type), query_n_(query_n), topn_(topn),
      opt_par...
```

[↑ Back to docs](match_sparse_expression_impl_cpp_docs.md)

### `org`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](match_sparse_expression_impl_cpp_docs.md)

### `other`

```

bool MatchSparseExpression::Eq(const BaseExpression &other_base) const {
    if (other_base.type() != ExpressionType::kMatchSparse) {
```

[↑ Back to docs](match_sparse_expression_impl_cpp_docs.md)

### `other_base`

```

bool MatchSparseExpression::Eq(const BaseExpression &other_base) const {
    if (other_base.type() != ExpressionType::kMatchSparse) {
```

[↑ Back to docs](match_sparse_expression_impl_cpp_docs.md)


## P

### `permissions`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](match_sparse_expression_impl_cpp_docs.md)


## Q

### `query_n`

```
                                             SparseMetricType metric_type,
                                             size_t query_n,
              ...
```

[↑ Back to docs](match_sparse_expression_impl_cpp_docs.md)

### `query_n_`

```
                                             bool ignore_index)
    : BaseExpression(ExpressionType::kMatchSparse, std::move(search_column)), metric_t...
```

[↑ Back to docs](match_sparse_expression_impl_cpp_docs.md)

### `query_sparse_expr`

```
MatchSparseExpression::MatchSparseExpression(std::vector<std::shared_ptr<BaseExpression>> search_column,
                                             ...
```

[↑ Back to docs](match_sparse_expression_impl_cpp_docs.md)

### `query_sparse_expr_`

```
    h ^= column_expr_->Hash();
    h ^= query_sparse_expr_->Hash();
    h ^= std::hash<SparseMetricType>()(metric_type_);
```

[↑ Back to docs](match_sparse_expression_impl_cpp_docs.md)


## R

### `required`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](match_sparse_expression_impl_cpp_docs.md)

### `reserved`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](match_sparse_expression_impl_cpp_docs.md)

### `return`

```
                case EmbeddingDataType::kElemInt8: {
                    return DataType(LogicalType::kTinyInt);
                }
```

[↑ Back to docs](match_sparse_expression_impl_cpp_docs.md)

### `rights`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](match_sparse_expression_impl_cpp_docs.md)


## S

### `SPARSE`

```

    return fmt::format("MATCH SPARSE ({}, [{}], {}, {}{}) WITH ({}) USING INDEX ({})",
                       column_expr_->Name(),
```

[↑ Back to docs](match_sparse_expression_impl_cpp_docs.md)

### `See`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](match_sparse_expression_impl_cpp_docs.md)

### `SparseInfo`

```
    const DataType &column_type = column_expr_->Type();
    const auto *sparse_info = static_cast<const SparseInfo *>(column_type.type_info().get());
...
```

[↑ Back to docs](match_sparse_expression_impl_cpp_docs.md)

### `SparseMetricType`

```
                                             std::shared_ptr<BaseExpression> query_sparse_expr,
                                             SparseMet...
```

[↑ Back to docs](match_sparse_expression_impl_cpp_docs.md)

### `search_column`

```

MatchSparseExpression::MatchSparseExpression(std::vector<std::shared_ptr<BaseExpression>> search_column,
                                            ...
```

[↑ Back to docs](match_sparse_expression_impl_cpp_docs.md)

### `shared_ptr`

```

MatchSparseExpression::MatchSparseExpression(std::vector<std::shared_ptr<BaseExpression>> search_column,
                                            ...
```

[↑ Back to docs](match_sparse_expression_impl_cpp_docs.md)

### `size`

```
                                             SparseMetricType metric_type,
                                             size_t query_n,
              ...
```

[↑ Back to docs](match_sparse_expression_impl_cpp_docs.md)

### `size_t`

```
                                             SparseMetricType metric_type,
                                             size_t query_n,
              ...
```

[↑ Back to docs](match_sparse_expression_impl_cpp_docs.md)

### `software`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](match_sparse_expression_impl_cpp_docs.md)

### `sparse_info`

```
import constant_expr;
import sparse_info;
import logical_type;
```

[↑ Back to docs](match_sparse_expression_impl_cpp_docs.md)

### `sparse_str`

```
std::string MatchSparseExpression::ToString() const {
    std::string sparse_str = query_sparse_expr_->ToString();

```

[↑ Back to docs](match_sparse_expression_impl_cpp_docs.md)

### `specific`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](match_sparse_expression_impl_cpp_docs.md)

### `statement_common`

```
import match_sparse_expr;
import statement_common;
import data_type;
```

[↑ Back to docs](match_sparse_expression_impl_cpp_docs.md)

### `static_cast`

```
      ignore_index_(ignore_index) {
    column_expr_ = static_cast<const ColumnExpression *>(arguments_[0].get());
    this->MakeQuery(query_sparse_ex...
```

[↑ Back to docs](match_sparse_expression_impl_cpp_docs.md)

### `status`

```
import :column_expression;
import :status;
import :logger;
```

[↑ Back to docs](match_sparse_expression_impl_cpp_docs.md)

### `std`

```

import std.compat;
import third_party;
```

[↑ Back to docs](match_sparse_expression_impl_cpp_docs.md)

### `str`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](match_sparse_expression_impl_cpp_docs.md)

### `string`

```
                                             std::shared_ptr<BaseExpression> optional_filter,
                                             std::string...
```

[↑ Back to docs](match_sparse_expression_impl_cpp_docs.md)

### `stringstream`

```

    std::stringstream ss;
    size_t opt_num = opt_params_.size();
```

[↑ Back to docs](match_sparse_expression_impl_cpp_docs.md)

### `switch`

```
    const auto *sparse_info = static_cast<const SparseInfo *>(column_type.type_info().get());
    switch (sparse_info->DataType()) {
        case Embe...
```

[↑ Back to docs](match_sparse_expression_impl_cpp_docs.md)


## T

### `ToString`

```

std::string MatchSparseExpression::ToString() const {
    std::string sparse_str = query_sparse_expr_->ToString();
```

[↑ Back to docs](match_sparse_expression_impl_cpp_docs.md)

### `Type`

```
                                             std::shared_ptr<BaseExpression> query_sparse_expr,
                                             SparseMet...
```

[↑ Back to docs](match_sparse_expression_impl_cpp_docs.md)

### `the`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](match_sparse_expression_impl_cpp_docs.md)

### `third_party`

```
import std.compat;
import third_party;

```

[↑ Back to docs](match_sparse_expression_impl_cpp_docs.md)

### `this`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](match_sparse_expression_impl_cpp_docs.md)

### `topn`

```
                                             size_t query_n,
                                             size_t topn,
                               ...
```

[↑ Back to docs](match_sparse_expression_impl_cpp_docs.md)

### `topn_`

```
                                             bool ignore_index)
    : BaseExpression(ExpressionType::kMatchSparse, std::move(search_column)), metric_t...
```

[↑ Back to docs](match_sparse_expression_impl_cpp_docs.md)

### `true`

```
    }
    return true;
}
```

[↑ Back to docs](match_sparse_expression_impl_cpp_docs.md)

### `type`

```
import statement_common;
import data_type;
import constant_expr;
```

[↑ Back to docs](match_sparse_expression_impl_cpp_docs.md)

### `type_info`

```
    const DataType &column_type = column_expr_->Type();
    const auto *sparse_info = static_cast<const SparseInfo *>(column_type.type_info().get());
...
```

[↑ Back to docs](match_sparse_expression_impl_cpp_docs.md)


## U

### `USING`

```

    return fmt::format("MATCH SPARSE ({}, [{}], {}, {}{}) WITH ({}) USING INDEX ({})",
                       column_expr_->Name(),
```

[↑ Back to docs](match_sparse_expression_impl_cpp_docs.md)

### `Unimpelmented`

```
        default: {
            UnrecoverableError("Unimpelmented.");
        }
```

[↑ Back to docs](match_sparse_expression_impl_cpp_docs.md)

### `Unless`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](match_sparse_expression_impl_cpp_docs.md)

### `UnrecoverableError`

```
                default: {
                    UnrecoverableError("Invalid index type.");
                }
```

[↑ Back to docs](match_sparse_expression_impl_cpp_docs.md)

### `u64`

```

u64 MatchSparseExpression::Hash() const {
    u64 h = 0;
```

[↑ Back to docs](match_sparse_expression_impl_cpp_docs.md)

### `under`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](match_sparse_expression_impl_cpp_docs.md)

### `unique_ptr`

```
                                             size_t topn,
                                             std::vector<std::unique_ptr<InitParameter>> opt...
```

[↑ Back to docs](match_sparse_expression_impl_cpp_docs.md)

### `use`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](match_sparse_expression_impl_cpp_docs.md)


## V

### `Version`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](match_sparse_expression_impl_cpp_docs.md)

### `value`

```
import :bound_cast_func;
import :value;
import :value_expression;
```

[↑ Back to docs](match_sparse_expression_impl_cpp_docs.md)

### `value_expression`

```
import :value;
import :value_expression;

```

[↑ Back to docs](match_sparse_expression_impl_cpp_docs.md)

### `vector`

```

MatchSparseExpression::MatchSparseExpression(std::vector<std::shared_ptr<BaseExpression>> search_column,
                                            ...
```

[↑ Back to docs](match_sparse_expression_impl_cpp_docs.md)

### `void`

```

void MatchSparseExpression::MakeQuery(std::shared_ptr<BaseExpression> query_sparse_expr) {
    const auto &column_type = column_expr_->Type();
```

[↑ Back to docs](match_sparse_expression_impl_cpp_docs.md)


## W

### `WARRANTIES`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](match_sparse_expression_impl_cpp_docs.md)

### `WHERE`

```
                       topn_,
                       optional_filter_ ? fmt::format(", WHERE {}", optional_filter_->ToString()) : "",
                ...
```

[↑ Back to docs](match_sparse_expression_impl_cpp_docs.md)

### `WITH`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](match_sparse_expression_impl_cpp_docs.md)

### `WITHOUT`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](match_sparse_expression_impl_cpp_docs.md)

### `with`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](match_sparse_expression_impl_cpp_docs.md)

### `writing`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](match_sparse_expression_impl_cpp_docs.md)

### `www`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](match_sparse_expression_impl_cpp_docs.md)


## Y

### `You`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](match_sparse_expression_impl_cpp_docs.md)

### `you`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](match_sparse_expression_impl_cpp_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
