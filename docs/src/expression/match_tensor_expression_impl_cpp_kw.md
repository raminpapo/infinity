# Keywords Index: match_tensor_expression_impl.cpp

**Source:** `src/expression/match_tensor_expression_impl.cpp`
**Total Keywords:** 147

---


## A

### `ANY`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](match_tensor_expression_impl_cpp_docs.md)

### `All`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](match_tensor_expression_impl_cpp_docs.md)

### `Apache`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](match_tensor_expression_impl_cpp_docs.md)

### `agreed`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](match_tensor_expression_impl_cpp_docs.md)

### `alias_`

```
std::string MatchTensorExpression::ToString() const {
    if (!alias_.empty()) {
        return alias_;
```

[↑ Back to docs](match_tensor_expression_impl_cpp_docs.md)

### `and`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](match_tensor_expression_impl_cpp_docs.md)

### `apache`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](match_tensor_expression_impl_cpp_docs.md)

### `applicable`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](match_tensor_expression_impl_cpp_docs.md)

### `arg`

```
      index_name_(index_name), ignore_index_(ignore_index) {
    column_expr_ = static_cast<ColumnExpression *>(arguments_[0].get());
}
```

[↑ Back to docs](match_tensor_expression_impl_cpp_docs.md)

### `arguments_`

```
      index_name_(index_name), ignore_index_(ignore_index) {
    column_expr_ = static_cast<ColumnExpression *>(arguments_[0].get());
}
```

[↑ Back to docs](match_tensor_expression_impl_cpp_docs.md)

### `auto`

```
    }
    auto tensor_str =
        TensorT::Tensor2String(query_embedding_.ptr, embedding_data_type_, tensor_basic_embedding_dimension_, num_of_embed...
```

[↑ Back to docs](match_tensor_expression_impl_cpp_docs.md)


## B

### `BASIS`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](match_tensor_expression_impl_cpp_docs.md)

### `BaseExpression`

```

MatchTensorExpression::MatchTensorExpression(std::vector<std::shared_ptr<BaseExpression>> search_column,
                                            ...
```

[↑ Back to docs](match_tensor_expression_impl_cpp_docs.md)

### `base_expression`

```
import :expression_type;
import :base_expression;
import :column_expression;
```

[↑ Back to docs](match_tensor_expression_impl_cpp_docs.md)

### `bool`

```
                                             std::string index_name,
                                             bool ignore_index)
    : BaseExpress...
```

[↑ Back to docs](match_tensor_expression_impl_cpp_docs.md)


## C

### `CONDITIONS`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](match_tensor_expression_impl_cpp_docs.md)

### `ColumnExpression`

```
      index_name_(index_name), ignore_index_(ignore_index) {
    column_expr_ = static_cast<ColumnExpression *>(arguments_[0].get());
}
```

[↑ Back to docs](match_tensor_expression_impl_cpp_docs.md)

### `Copyright`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](match_tensor_expression_impl_cpp_docs.md)

### `column_expr_`

```
      index_name_(index_name), ignore_index_(ignore_index) {
    column_expr_ = static_cast<ColumnExpression *>(arguments_[0].get());
}
```

[↑ Back to docs](match_tensor_expression_impl_cpp_docs.md)

### `column_expression`

```
import :base_expression;
import :column_expression;
import :infinity_exception;
```

[↑ Back to docs](match_tensor_expression_impl_cpp_docs.md)

### `compliance`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](match_tensor_expression_impl_cpp_docs.md)

### `const`

```
MatchTensorExpression::MatchTensorExpression(std::vector<std::shared_ptr<BaseExpression>> search_column,
                                             ...
```

[↑ Back to docs](match_tensor_expression_impl_cpp_docs.md)

### `copy`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](match_tensor_expression_impl_cpp_docs.md)


## D

### `DataType`

```
                                             const MatchTensorSearchMethod search_method,
                                             const Embedding...
```

[↑ Back to docs](match_tensor_expression_impl_cpp_docs.md)

### `data_type`

```
import match_tensor_expr;
import data_type;

```

[↑ Back to docs](match_tensor_expression_impl_cpp_docs.md)

### `dimension`

```
                                             const EmbeddingDataType embedding_data_type,
                                             const u32 dimen...
```

[↑ Back to docs](match_tensor_expression_impl_cpp_docs.md)

### `dimension_`

```
    : BaseExpression(ExpressionType::kMatchTensor, std::move(search_column)), search_method_(search_method),
      embedding_data_type_(embedding_data...
```

[↑ Back to docs](match_tensor_expression_impl_cpp_docs.md)

### `distributed`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](match_tensor_expression_impl_cpp_docs.md)


## E

### `EmbeddingDataType`

```
                                             const MatchTensorSearchMethod search_method,
                                             const Embedding...
```

[↑ Back to docs](match_tensor_expression_impl_cpp_docs.md)

### `EmbeddingT`

```
                                             const u32 dimension,
                                             EmbeddingT query_embedding,
           ...
```

[↑ Back to docs](match_tensor_expression_impl_cpp_docs.md)

### `ExpressionType`

```
                                             bool ignore_index)
    : BaseExpression(ExpressionType::kMatchTensor, std::move(search_column)), search_m...
```

[↑ Back to docs](match_tensor_expression_impl_cpp_docs.md)

### `either`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](match_tensor_expression_impl_cpp_docs.md)

### `embedding_data_type`

```
                                             const MatchTensorSearchMethod search_method,
                                             const Embedding...
```

[↑ Back to docs](match_tensor_expression_impl_cpp_docs.md)

### `embedding_data_type_`

```
    : BaseExpression(ExpressionType::kMatchTensor, std::move(search_column)), search_method_(search_method),
      embedding_data_type_(embedding_data...
```

[↑ Back to docs](match_tensor_expression_impl_cpp_docs.md)

### `embedding_info`

```
import internal_types;
import embedding_info;
import logical_type;
```

[↑ Back to docs](match_tensor_expression_impl_cpp_docs.md)

### `empty`

```
std::string MatchTensorExpression::ToString() const {
    if (!alias_.empty()) {
        return alias_;
```

[↑ Back to docs](match_tensor_expression_impl_cpp_docs.md)

### `except`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](match_tensor_expression_impl_cpp_docs.md)

### `express`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](match_tensor_expression_impl_cpp_docs.md)

### `expression_type`

```

import :expression_type;
import :base_expression;
```

[↑ Back to docs](match_tensor_expression_impl_cpp_docs.md)


## F

### `false`

```
    if (other_base.type() != ExpressionType::kMatchTensor) {
        return false;
    }
```

[↑ Back to docs](match_tensor_expression_impl_cpp_docs.md)

### `file`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](match_tensor_expression_impl_cpp_docs.md)

### `filter_str`

```
    const auto options_str = options_text_.empty() ? "" : fmt::format(", '{}'", options_text_);
    const auto filter_str = optional_filter_ ? fmt::fo...
```

[↑ Back to docs](match_tensor_expression_impl_cpp_docs.md)

### `fmt`

```
        TensorT::Tensor2String(query_embedding_.ptr, embedding_data_type_, tensor_basic_embedding_dimension_, num_of_embedding_in_query_tensor_);
    ...
```

[↑ Back to docs](match_tensor_expression_impl_cpp_docs.md)

### `for`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](match_tensor_expression_impl_cpp_docs.md)

### `format`

```
        TensorT::Tensor2String(query_embedding_.ptr, embedding_data_type_, tensor_basic_embedding_dimension_, num_of_embedding_in_query_tensor_);
    ...
```

[↑ Back to docs](match_tensor_expression_impl_cpp_docs.md)


## G

### `get`

```
      index_name_(index_name), ignore_index_(ignore_index) {
    column_expr_ = static_cast<ColumnExpression *>(arguments_[0].get());
}
```

[↑ Back to docs](match_tensor_expression_impl_cpp_docs.md)

### `governing`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](match_tensor_expression_impl_cpp_docs.md)


## H

### `Hash`

```

u64 MatchTensorExpression::Hash() const {
    u64 h = 0;
```

[↑ Back to docs](match_tensor_expression_impl_cpp_docs.md)

### `hash`

```
    }
    h ^= std::hash<MatchTensorSearchMethod>()(search_method_);
    h ^= column_expr_->Hash();
```

[↑ Back to docs](match_tensor_expression_impl_cpp_docs.md)

### `https`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](match_tensor_expression_impl_cpp_docs.md)


## I

### `Inc`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](match_tensor_expression_impl_cpp_docs.md)

### `InfiniFlow`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](match_tensor_expression_impl_cpp_docs.md)

### `ignore_index`

```
                                             std::string index_name,
                                             bool ignore_index)
    : BaseExpress...
```

[↑ Back to docs](match_tensor_expression_impl_cpp_docs.md)

### `ignore_index_`

```
      tensor_basic_embedding_dimension_(tensor_basic_embedding_dimension), options_text_(options_text), optional_filter_(std::move(optional_filter)),
...
```

[↑ Back to docs](match_tensor_expression_impl_cpp_docs.md)

### `impl`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](match_tensor_expression_impl_cpp_docs.md)

### `implied`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](match_tensor_expression_impl_cpp_docs.md)

### `import`

```

import :match_tensor_expression;

```

[↑ Back to docs](match_tensor_expression_impl_cpp_docs.md)

### `index_name`

```
                                             std::shared_ptr<BaseExpression> optional_filter,
                                             std::string...
```

[↑ Back to docs](match_tensor_expression_impl_cpp_docs.md)

### `index_name_`

```
      tensor_basic_embedding_dimension_(tensor_basic_embedding_dimension), options_text_(options_text), optional_filter_(std::move(optional_filter)),
...
```

[↑ Back to docs](match_tensor_expression_impl_cpp_docs.md)

### `infinity`

```

module infinity_core:match_tensor_expression.impl;

```

[↑ Back to docs](match_tensor_expression_impl_cpp_docs.md)

### `infinity_core`

```

module infinity_core:match_tensor_expression.impl;

```

[↑ Back to docs](match_tensor_expression_impl_cpp_docs.md)

### `infinity_exception`

```
import :column_expression;
import :infinity_exception;
import :status;
```

[↑ Back to docs](match_tensor_expression_impl_cpp_docs.md)

### `internal_types`

```

import internal_types;
import embedding_info;
```

[↑ Back to docs](match_tensor_expression_impl_cpp_docs.md)


## K

### `KIND`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](match_tensor_expression_impl_cpp_docs.md)


## L

### `LICENSE`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](match_tensor_expression_impl_cpp_docs.md)

### `License`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](match_tensor_expression_impl_cpp_docs.md)

### `Licensed`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](match_tensor_expression_impl_cpp_docs.md)

### `LogicalType`

```

DataType MatchTensorExpression::Type() const { return DataType(LogicalType::kFloat); }

```

[↑ Back to docs](match_tensor_expression_impl_cpp_docs.md)

### `language`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](match_tensor_expression_impl_cpp_docs.md)

### `law`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](match_tensor_expression_impl_cpp_docs.md)

### `licenses`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](match_tensor_expression_impl_cpp_docs.md)

### `limitations`

```
// See the License for the specific language governing permissions and
// limitations under the License.

```

[↑ Back to docs](match_tensor_expression_impl_cpp_docs.md)

### `logger`

```
import :status;
import :logger;

```

[↑ Back to docs](match_tensor_expression_impl_cpp_docs.md)

### `logical_type`

```
import embedding_info;
import logical_type;
import match_tensor_expr;
```

[↑ Back to docs](match_tensor_expression_impl_cpp_docs.md)


## M

### `MATCH`

```
    const auto filter_str = optional_filter_ ? fmt::format(", WHERE {}", optional_filter_->ToString()) : "";
    return fmt::format("MATCH TENSOR ({},...
```

[↑ Back to docs](match_tensor_expression_impl_cpp_docs.md)

### `MatchTensorExpr`

```

MatchTensorExpression::MatchTensorExpression(std::vector<std::shared_ptr<BaseExpression>> search_column,
                                            ...
```

[↑ Back to docs](match_tensor_expression_impl_cpp_docs.md)

### `MatchTensorExpression`

```

MatchTensorExpression::MatchTensorExpression(std::vector<std::shared_ptr<BaseExpression>> search_column,
                                            ...
```

[↑ Back to docs](match_tensor_expression_impl_cpp_docs.md)

### `MatchTensorSearchMethod`

```
MatchTensorExpression::MatchTensorExpression(std::vector<std::shared_ptr<BaseExpression>> search_column,
                                             ...
```

[↑ Back to docs](match_tensor_expression_impl_cpp_docs.md)

### `MethodToString`

```

std::string MatchTensorExpression::MethodToString(const MatchTensorSearchMethod method) { return MatchTensorExpr::SearchMethodToString(method); }

```

[↑ Back to docs](match_tensor_expression_impl_cpp_docs.md)

### `match_tensor_expr`

```

module infinity_core:match_tensor_expression.impl;

```

[↑ Back to docs](match_tensor_expression_impl_cpp_docs.md)

### `match_tensor_expression`

```

module infinity_core:match_tensor_expression.impl;

```

[↑ Back to docs](match_tensor_expression_impl_cpp_docs.md)

### `may`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](match_tensor_expression_impl_cpp_docs.md)

### `method`

```
MatchTensorExpression::MatchTensorExpression(std::vector<std::shared_ptr<BaseExpression>> search_column,
                                             ...
```

[↑ Back to docs](match_tensor_expression_impl_cpp_docs.md)

### `module`

```

module;

```

[↑ Back to docs](match_tensor_expression_impl_cpp_docs.md)

### `move`

```
                                             bool ignore_index)
    : BaseExpression(ExpressionType::kMatchTensor, std::move(search_column)), search_m...
```

[↑ Back to docs](match_tensor_expression_impl_cpp_docs.md)


## N

### `Name`

```
    const auto filter_str = optional_filter_ ? fmt::format(", WHERE {}", optional_filter_->ToString()) : "";
    return fmt::format("MATCH TENSOR ({},...
```

[↑ Back to docs](match_tensor_expression_impl_cpp_docs.md)

### `namespace`

```

namespace infinity {

```

[↑ Back to docs](match_tensor_expression_impl_cpp_docs.md)

### `not`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](match_tensor_expression_impl_cpp_docs.md)

### `num_of_embedding_in_query_tensor_`

```
    auto tensor_str =
        TensorT::Tensor2String(query_embedding_.ptr, embedding_data_type_, tensor_basic_embedding_dimension_, num_of_embedding_i...
```

[↑ Back to docs](match_tensor_expression_impl_cpp_docs.md)


## O

### `obtain`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](match_tensor_expression_impl_cpp_docs.md)

### `optional_filter`

```
                                             const std::string &options_text,
                                             std::shared_ptr<BaseExpress...
```

[↑ Back to docs](match_tensor_expression_impl_cpp_docs.md)

### `optional_filter_`

```
      embedding_data_type_(embedding_data_type), dimension_(dimension), query_embedding_(std::move(query_embedding)),
      tensor_basic_embedding_dim...
```

[↑ Back to docs](match_tensor_expression_impl_cpp_docs.md)

### `options_str`

```
        TensorT::Tensor2String(query_embedding_.ptr, embedding_data_type_, tensor_basic_embedding_dimension_, num_of_embedding_in_query_tensor_);
    ...
```

[↑ Back to docs](match_tensor_expression_impl_cpp_docs.md)

### `options_text`

```
                                             const u32 tensor_basic_embedding_dimension,
                                             const std::strin...
```

[↑ Back to docs](match_tensor_expression_impl_cpp_docs.md)

### `options_text_`

```
      embedding_data_type_(embedding_data_type), dimension_(dimension), query_embedding_(std::move(query_embedding)),
      tensor_basic_embedding_dim...
```

[↑ Back to docs](match_tensor_expression_impl_cpp_docs.md)

### `org`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](match_tensor_expression_impl_cpp_docs.md)

### `other`

```

bool MatchTensorExpression::Eq(const BaseExpression &other_base) const {
    if (other_base.type() != ExpressionType::kMatchTensor) {
```

[↑ Back to docs](match_tensor_expression_impl_cpp_docs.md)

### `other_base`

```

bool MatchTensorExpression::Eq(const BaseExpression &other_base) const {
    if (other_base.type() != ExpressionType::kMatchTensor) {
```

[↑ Back to docs](match_tensor_expression_impl_cpp_docs.md)


## P

### `permissions`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](match_tensor_expression_impl_cpp_docs.md)

### `ptr`

```

MatchTensorExpression::MatchTensorExpression(std::vector<std::shared_ptr<BaseExpression>> search_column,
                                            ...
```

[↑ Back to docs](match_tensor_expression_impl_cpp_docs.md)


## Q

### `query_embedding`

```
                                             const u32 dimension,
                                             EmbeddingT query_embedding,
           ...
```

[↑ Back to docs](match_tensor_expression_impl_cpp_docs.md)

### `query_embedding_`

```
    : BaseExpression(ExpressionType::kMatchTensor, std::move(search_column)), search_method_(search_method),
      embedding_data_type_(embedding_data...
```

[↑ Back to docs](match_tensor_expression_impl_cpp_docs.md)


## R

### `required`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](match_tensor_expression_impl_cpp_docs.md)

### `reserved`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](match_tensor_expression_impl_cpp_docs.md)

### `return`

```

DataType MatchTensorExpression::Type() const { return DataType(LogicalType::kFloat); }

```

[↑ Back to docs](match_tensor_expression_impl_cpp_docs.md)

### `rights`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](match_tensor_expression_impl_cpp_docs.md)


## S

### `SearchMethodToString`

```

std::string MatchTensorExpression::MethodToString(const MatchTensorSearchMethod method) { return MatchTensorExpr::SearchMethodToString(method); }

```

[↑ Back to docs](match_tensor_expression_impl_cpp_docs.md)

### `See`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](match_tensor_expression_impl_cpp_docs.md)

### `search_column`

```

MatchTensorExpression::MatchTensorExpression(std::vector<std::shared_ptr<BaseExpression>> search_column,
                                            ...
```

[↑ Back to docs](match_tensor_expression_impl_cpp_docs.md)

### `search_method`

```
MatchTensorExpression::MatchTensorExpression(std::vector<std::shared_ptr<BaseExpression>> search_column,
                                             ...
```

[↑ Back to docs](match_tensor_expression_impl_cpp_docs.md)

### `search_method_`

```
                                             bool ignore_index)
    : BaseExpression(ExpressionType::kMatchTensor, std::move(search_column)), search_m...
```

[↑ Back to docs](match_tensor_expression_impl_cpp_docs.md)

### `shared_ptr`

```

MatchTensorExpression::MatchTensorExpression(std::vector<std::shared_ptr<BaseExpression>> search_column,
                                            ...
```

[↑ Back to docs](match_tensor_expression_impl_cpp_docs.md)

### `size`

```
    const auto &other = static_cast<const MatchTensorExpression &>(other_base);
    if (arguments_.size() != other.arguments_.size()) {
        return...
```

[↑ Back to docs](match_tensor_expression_impl_cpp_docs.md)

### `size_t`

```
    }
    for (size_t i = 0; i < arguments_.size(); ++i) {
        if (!arguments_[i]->Eq(*other.arguments_[i])) {
```

[↑ Back to docs](match_tensor_expression_impl_cpp_docs.md)

### `software`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](match_tensor_expression_impl_cpp_docs.md)

### `specific`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](match_tensor_expression_impl_cpp_docs.md)

### `static_cast`

```
      index_name_(index_name), ignore_index_(ignore_index) {
    column_expr_ = static_cast<ColumnExpression *>(arguments_[0].get());
}
```

[↑ Back to docs](match_tensor_expression_impl_cpp_docs.md)

### `status`

```
import :infinity_exception;
import :status;
import :logger;
```

[↑ Back to docs](match_tensor_expression_impl_cpp_docs.md)

### `std`

```

import std;
import third_party;
```

[↑ Back to docs](match_tensor_expression_impl_cpp_docs.md)

### `string`

```
                                             const u32 tensor_basic_embedding_dimension,
                                             const std::strin...
```

[↑ Back to docs](match_tensor_expression_impl_cpp_docs.md)


## T

### `TENSOR`

```
    const auto filter_str = optional_filter_ ? fmt::format(", WHERE {}", optional_filter_->ToString()) : "";
    return fmt::format("MATCH TENSOR ({},...
```

[↑ Back to docs](match_tensor_expression_impl_cpp_docs.md)

### `Tensor2String`

```
    auto tensor_str =
        TensorT::Tensor2String(query_embedding_.ptr, embedding_data_type_, tensor_basic_embedding_dimension_, num_of_embedding_i...
```

[↑ Back to docs](match_tensor_expression_impl_cpp_docs.md)

### `TensorT`

```
    auto tensor_str =
        TensorT::Tensor2String(query_embedding_.ptr, embedding_data_type_, tensor_basic_embedding_dimension_, num_of_embedding_i...
```

[↑ Back to docs](match_tensor_expression_impl_cpp_docs.md)

### `ToString`

```

std::string MatchTensorExpression::MethodToString(const MatchTensorSearchMethod method) { return MatchTensorExpr::SearchMethodToString(method); }

```

[↑ Back to docs](match_tensor_expression_impl_cpp_docs.md)

### `Type`

```
                                             const MatchTensorSearchMethod search_method,
                                             const Embedding...
```

[↑ Back to docs](match_tensor_expression_impl_cpp_docs.md)

### `tensor_basic_embedding_dimension`

```
                                             EmbeddingT query_embedding,
                                             const u32 tensor_basic_embedding...
```

[↑ Back to docs](match_tensor_expression_impl_cpp_docs.md)

### `tensor_basic_embedding_dimension_`

```
      embedding_data_type_(embedding_data_type), dimension_(dimension), query_embedding_(std::move(query_embedding)),
      tensor_basic_embedding_dim...
```

[↑ Back to docs](match_tensor_expression_impl_cpp_docs.md)

### `tensor_str`

```
    }
    auto tensor_str =
        TensorT::Tensor2String(query_embedding_.ptr, embedding_data_type_, tensor_basic_embedding_dimension_, num_of_embed...
```

[↑ Back to docs](match_tensor_expression_impl_cpp_docs.md)

### `the`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](match_tensor_expression_impl_cpp_docs.md)

### `third_party`

```
import std;
import third_party;

```

[↑ Back to docs](match_tensor_expression_impl_cpp_docs.md)

### `this`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](match_tensor_expression_impl_cpp_docs.md)

### `type`

```

import :expression_type;
import :base_expression;
```

[↑ Back to docs](match_tensor_expression_impl_cpp_docs.md)


## U

### `Unless`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](match_tensor_expression_impl_cpp_docs.md)

### `u32`

```
                                             const EmbeddingDataType embedding_data_type,
                                             const u32 dimen...
```

[↑ Back to docs](match_tensor_expression_impl_cpp_docs.md)

### `u64`

```

u64 MatchTensorExpression::Hash() const {
    u64 h = 0;
```

[↑ Back to docs](match_tensor_expression_impl_cpp_docs.md)

### `under`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](match_tensor_expression_impl_cpp_docs.md)

### `use`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](match_tensor_expression_impl_cpp_docs.md)


## V

### `Version`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](match_tensor_expression_impl_cpp_docs.md)

### `vector`

```

MatchTensorExpression::MatchTensorExpression(std::vector<std::shared_ptr<BaseExpression>> search_column,
                                            ...
```

[↑ Back to docs](match_tensor_expression_impl_cpp_docs.md)


## W

### `WARRANTIES`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](match_tensor_expression_impl_cpp_docs.md)

### `WHERE`

```
    const auto options_str = options_text_.empty() ? "" : fmt::format(", '{}'", options_text_);
    const auto filter_str = optional_filter_ ? fmt::fo...
```

[↑ Back to docs](match_tensor_expression_impl_cpp_docs.md)

### `WITHOUT`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](match_tensor_expression_impl_cpp_docs.md)

### `with`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](match_tensor_expression_impl_cpp_docs.md)

### `writing`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](match_tensor_expression_impl_cpp_docs.md)

### `www`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](match_tensor_expression_impl_cpp_docs.md)


## Y

### `You`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](match_tensor_expression_impl_cpp_docs.md)

### `you`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](match_tensor_expression_impl_cpp_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
