# Keywords Index: match_tensor_expr.cpp

**Source:** `src/parser/expr/match_tensor_expr.cpp`
**Total Keywords:** 231

---


## A

### `ANY`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](match_tensor_expr_cpp_docs.md)

### `All`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](match_tensor_expr_cpp_docs.md)

### `Apache`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](match_tensor_expr_cpp_docs.md)

### `agreed`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](match_tensor_expr_cpp_docs.md)

### `alias_`

```
std::string MatchTensorExpr::ToString() const {
    if (!alias_.empty()) {
        return alias_;
```

[↑ Back to docs](match_tensor_expr_cpp_docs.md)

### `and`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](match_tensor_expr_cpp_docs.md)

### `apache`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](match_tensor_expr_cpp_docs.md)

### `applicable`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](match_tensor_expr_cpp_docs.md)

### `auto`

```
    char *emb_ptr = query_tensor_data_ptr_.get();
    const auto query_embedding = EmbeddingT(std::move(emb_ptr), false);
    const auto query_str = E...
```

[↑ Back to docs](match_tensor_expr_cpp_docs.md)


## B

### `BASIS`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](match_tensor_expr_cpp_docs.md)

### `BFloat16T`

```
        case EmbeddingDataType::kElemBFloat16: {
            query_tensor_data_ptr_ = GetConcatenatedTensorData<BFloat16T>(tensor_expr, fake_assume_te...
```

[↑ Back to docs](match_tensor_expr_cpp_docs.md)

### `basic`

```
std::unique_ptr<char[]>
GetConcatenatedTensorData(const ConstantExpr *tensor_expr_, const uint32_t tensor_column_basic_embedding_dim, uint32_t &query_...
```

[↑ Back to docs](match_tensor_expr_cpp_docs.md)

### `basic_u8_dim`

```
    auto output_data = reinterpret_cast<uint8_t *>(result.get());
    const uint32_t basic_u8_dim = tensor_column_basic_embedding_dim / 8;
    for (ui...
```

[↑ Back to docs](match_tensor_expr_cpp_docs.md)

### `begin`

```
void MatchTensorExpr::SetSearchMethodStr(std::string search_method) {
    std::transform(search_method.begin(), search_method.end(), search_method.beg...
```

[↑ Back to docs](match_tensor_expr_cpp_docs.md)

### `bool`

```
        case EmbeddingDataType::kElemBit: {
            query_tensor_data_ptr_ = GetConcatenatedTensorData<bool>(tensor_expr, fake_assume_tensor_colum...
```

[↑ Back to docs](match_tensor_expr_cpp_docs.md)

### `break`

```
            fake_assume_tensor_column_basic_embedding_dim = tensor_expr->long_array_.size();
            break;
        }
```

[↑ Back to docs](match_tensor_expr_cpp_docs.md)

### `but`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](match_tensor_expr_cpp_docs.md)


## C

### `CONDITIONS`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](match_tensor_expr_cpp_docs.md)

### `ConstantExpr`

```
std::unique_ptr<char[]>
GetConcatenatedTensorData(const ConstantExpr *tensor_expr_, const uint32_t tensor_column_basic_embedding_dim, uint32_t &query_...
```

[↑ Back to docs](match_tensor_expr_cpp_docs.md)

### `Copyright`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](match_tensor_expr_cpp_docs.md)

### `case`

```
    switch (method) {
        case MatchTensorSearchMethod::kMaxSim: {
            return "MAX_SIM";
```

[↑ Back to docs](match_tensor_expr_cpp_docs.md)

### `char`

```
    }
    char *emb_ptr = query_tensor_data_ptr_.get();
    const auto query_embedding = EmbeddingT(std::move(emb_ptr), false);
```

[↑ Back to docs](match_tensor_expr_cpp_docs.md)

### `child_arr`

```
        case LiteralType::kSubArrayArray: {
            switch (const auto &child_arr = tensor_expr->sub_array_array_[0]; child_arr->literal_type_) {
...
```

[↑ Back to docs](match_tensor_expr_cpp_docs.md)

### `child_child_arr`

```
                case LiteralType::kSubArrayArray: {
                    switch (const auto &child_child_arr = child_arr->sub_array_array_[0]; child_ch...
```

[↑ Back to docs](match_tensor_expr_cpp_docs.md)

### `column`

```
    return fmt::format("MATCH TENSOR ({}, {}, {}, {}{}{})",
                       column_expr_->ToString(),
                       query_str,
```

[↑ Back to docs](match_tensor_expr_cpp_docs.md)

### `column_expr`

```
    return fmt::format("MATCH TENSOR ({}, {}, {}, {}{}{})",
                       column_expr_->ToString(),
                       query_str,
```

[↑ Back to docs](match_tensor_expr_cpp_docs.md)

### `column_expr_`

```
    return fmt::format("MATCH TENSOR ({}, {}, {}, {}{}{})",
                       column_expr_->ToString(),
                       query_str,
```

[↑ Back to docs](match_tensor_expr_cpp_docs.md)

### `compliance`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](match_tensor_expr_cpp_docs.md)

### `const`

```

std::string MatchTensorExpr::ToString() const {
    if (!alias_.empty()) {
```

[↑ Back to docs](match_tensor_expr_cpp_docs.md)

### `constexpr`

```
    for (uint32_t i = 0; i < expect_dim; ++i) {
        if constexpr (std::is_same_v<T, Float16T> || std::is_same_v<T, BFloat16T>) {
            outpu...
```

[↑ Back to docs](match_tensor_expr_cpp_docs.md)

### `copy`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](match_tensor_expr_cpp_docs.md)


## D

### `DoubleArray`

```
        }
        case LiteralType::kDoubleArray: {
            fake_assume_tensor_column_basic_embedding_dim = tensor_expr->double_array_.size();
```

[↑ Back to docs](match_tensor_expr_cpp_docs.md)

### `data`

```
    }
    char *emb_ptr = query_tensor_data_ptr_.get();
    const auto query_embedding = EmbeddingT(std::move(emb_ptr), false);
```

[↑ Back to docs](match_tensor_expr_cpp_docs.md)

### `data_array`

```
template <typename T, typename U>
void FillConcatenatedTensorData(T *output_ptr, const std::vector<U> &data_array, const uint32_t expect_dim) {
    if...
```

[↑ Back to docs](match_tensor_expr_cpp_docs.md)

### `data_type_str`

```
    const auto query_str = EmbeddingT::Embedding2String(query_embedding, embedding_data_type_, dimension_);
    const auto data_type_str = EmbeddingT:...
```

[↑ Back to docs](match_tensor_expr_cpp_docs.md)

### `decltype`

```
void MatchTensorExpr::SetSearchMethod(char *&raw_search_method) {
    const std::unique_ptr<char, decltype([](char *p) { std::free(p); })> raw_search_...
```

[↑ Back to docs](match_tensor_expr_cpp_docs.md)

### `default`

```
                        }
                        default: {
                            ParserError("Wrong query tensor format!");
```

[↑ Back to docs](match_tensor_expr_cpp_docs.md)

### `define`

```
#ifndef PARESER_USE_THIRD_PARTY_MODULE
#define PARESER_USE_THIRD_PARTY_MODULE 1
import third_party;
```

[↑ Back to docs](match_tensor_expr_cpp_docs.md)

### `dimension`

```
    const auto query_embedding = EmbeddingT(std::move(emb_ptr), false);
    const auto query_str = EmbeddingT::Embedding2String(query_embedding, embed...
```

[↑ Back to docs](match_tensor_expr_cpp_docs.md)

### `dimension_`

```
    const auto query_embedding = EmbeddingT(std::move(emb_ptr), false);
    const auto query_str = EmbeddingT::Embedding2String(query_embedding, embed...
```

[↑ Back to docs](match_tensor_expr_cpp_docs.md)

### `distributed`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](match_tensor_expr_cpp_docs.md)

### `doesn`

```
    if (query_total_dimension == 0 or query_total_dimension % tensor_column_basic_embedding_dim != 0) {
        const auto error_info = fmt::format("Q...
```

[↑ Back to docs](match_tensor_expr_cpp_docs.md)

### `double`

```
        case LiteralType::kDoubleArray: {
            fake_assume_tensor_column_basic_embedding_dim = tensor_expr->double_array_.size();
            b...
```

[↑ Back to docs](match_tensor_expr_cpp_docs.md)

### `double_array_`

```
        case LiteralType::kDoubleArray: {
            fake_assume_tensor_column_basic_embedding_dim = tensor_expr->double_array_.size();
            b...
```

[↑ Back to docs](match_tensor_expr_cpp_docs.md)


## E

### `EXTRA`

```
    const auto method_str = SearchMethodToString(search_method_enum_);
    const auto extra_option_str = options_text_.empty() ? "" : fmt::format(", E...
```

[↑ Back to docs](match_tensor_expr_cpp_docs.md)

### `Embedding2String`

```
    const auto query_embedding = EmbeddingT(std::move(emb_ptr), false);
    const auto query_str = EmbeddingT::Embedding2String(query_embedding, embed...
```

[↑ Back to docs](match_tensor_expr_cpp_docs.md)

### `EmbeddingDataType`

```
    const auto query_str = EmbeddingT::Embedding2String(query_embedding, embedding_data_type_, dimension_);
    const auto data_type_str = EmbeddingT:...
```

[↑ Back to docs](match_tensor_expr_cpp_docs.md)

### `EmbeddingDataType2String`

```
    const auto query_str = EmbeddingT::Embedding2String(query_embedding, embedding_data_type_, dimension_);
    const auto data_type_str = EmbeddingT:...
```

[↑ Back to docs](match_tensor_expr_cpp_docs.md)

### `EmbeddingT`

```
    char *emb_ptr = query_tensor_data_ptr_.get();
    const auto query_embedding = EmbeddingT(std::move(emb_ptr), false);
    const auto query_str = E...
```

[↑ Back to docs](match_tensor_expr_cpp_docs.md)

### `either`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](match_tensor_expr_cpp_docs.md)

### `else`

```
        search_method_enum_ = MatchTensorSearchMethod::kMaxSim;
    } else {
        ParserError(fmt::format("Invalid search method: {}", search_metho...
```

[↑ Back to docs](match_tensor_expr_cpp_docs.md)

### `emb_ptr`

```
    }
    char *emb_ptr = query_tensor_data_ptr_.get();
    const auto query_embedding = EmbeddingT(std::move(emb_ptr), false);
```

[↑ Back to docs](match_tensor_expr_cpp_docs.md)

### `embedding`

```
    char *emb_ptr = query_tensor_data_ptr_.get();
    const auto query_embedding = EmbeddingT(std::move(emb_ptr), false);
    const auto query_str = E...
```

[↑ Back to docs](match_tensor_expr_cpp_docs.md)

### `embedding_data_ptr`

```
        auto result = std::make_unique<char[]>(query_total_dimension / 8);
        auto embedding_data_ptr = reinterpret_cast<uint8_t *>(result.get())...
```

[↑ Back to docs](match_tensor_expr_cpp_docs.md)

### `embedding_data_type`

```
    const auto query_embedding = EmbeddingT(std::move(emb_ptr), false);
    const auto query_str = EmbeddingT::Embedding2String(query_embedding, embed...
```

[↑ Back to docs](match_tensor_expr_cpp_docs.md)

### `embedding_data_type_`

```
    const auto query_embedding = EmbeddingT(std::move(emb_ptr), false);
    const auto query_str = EmbeddingT::Embedding2String(query_embedding, embed...
```

[↑ Back to docs](match_tensor_expr_cpp_docs.md)

### `empty`

```
std::string MatchTensorExpr::ToString() const {
    if (!alias_.empty()) {
        return alias_;
```

[↑ Back to docs](match_tensor_expr_cpp_docs.md)

### `end`

```
import third_party;
#endif

```

[↑ Back to docs](match_tensor_expr_cpp_docs.md)

### `endif`

```
import third_party;
#endif

```

[↑ Back to docs](match_tensor_expr_cpp_docs.md)

### `error_info`

```
    if (data_array.size() != expect_dim) {
        const auto error_info = fmt::format("Mismatch in tensor member dimension, expect: {}, but got: {}",...
```

[↑ Back to docs](match_tensor_expr_cpp_docs.md)

### `except`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](match_tensor_expr_cpp_docs.md)

### `expect`

```
    }
    ParserError("Unexpected case!");
    return "invalid";
```

[↑ Back to docs](match_tensor_expr_cpp_docs.md)

### `expect_dim`

```
template <typename T, typename U>
void FillConcatenatedTensorData(T *output_ptr, const std::vector<U> &data_array, const uint32_t expect_dim) {
    if...
```

[↑ Back to docs](match_tensor_expr_cpp_docs.md)

### `express`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](match_tensor_expr_cpp_docs.md)

### `extra_option_str`

```
    const auto method_str = SearchMethodToString(search_method_enum_);
    const auto extra_option_str = options_text_.empty() ? "" : fmt::format(", E...
```

[↑ Back to docs](match_tensor_expr_cpp_docs.md)


## F

### `FillConcatenatedTensorData`

```
template <typename T, typename U>
void FillConcatenatedTensorData(T *output_ptr, const std::vector<U> &data_array, const uint32_t expect_dim) {
    if...
```

[↑ Back to docs](match_tensor_expr_cpp_docs.md)

### `FillConcatenatedTensorDataBit`

```
template <typename T, typename U>
void FillConcatenatedTensorDataBit(T *output_ptr, const std::vector<U> &data_array, const uint32_t expect_dim) {
   ...
```

[↑ Back to docs](match_tensor_expr_cpp_docs.md)

### `Float16T`

```
        case EmbeddingDataType::kElemFloat16: {
            query_tensor_data_ptr_ = GetConcatenatedTensorData<Float16T>(tensor_expr, fake_assume_tens...
```

[↑ Back to docs](match_tensor_expr_cpp_docs.md)

### `fake_assume_tensor_column_basic_embedding_dim`

```
    });
    uint32_t fake_assume_tensor_column_basic_embedding_dim = 0;
    switch (tensor_expr->literal_type_) {
```

[↑ Back to docs](match_tensor_expr_cpp_docs.md)

### `false`

```
    char *emb_ptr = query_tensor_data_ptr_.get();
    const auto query_embedding = EmbeddingT(std::move(emb_ptr), false);
    const auto query_str = E...
```

[↑ Back to docs](match_tensor_expr_cpp_docs.md)

### `file`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](match_tensor_expr_cpp_docs.md)

### `filter_expr`

```
    const auto extra_option_str = options_text_.empty() ? "" : fmt::format(", EXTRA OPTION : '{}'", options_text_);
    const auto filter_str = filter...
```

[↑ Back to docs](match_tensor_expr_cpp_docs.md)

### `filter_expr_`

```
    const auto extra_option_str = options_text_.empty() ? "" : fmt::format(", EXTRA OPTION : '{}'", options_text_);
    const auto filter_str = filter...
```

[↑ Back to docs](match_tensor_expr_cpp_docs.md)

### `filter_str`

```
    const auto extra_option_str = options_text_.empty() ? "" : fmt::format(", EXTRA OPTION : '{}'", options_text_);
    const auto filter_str = filter...
```

[↑ Back to docs](match_tensor_expr_cpp_docs.md)

### `float`

```
        case EmbeddingDataType::kElemFloat: {
            query_tensor_data_ptr_ = GetConcatenatedTensorData<float>(tensor_expr, fake_assume_tensor_co...
```

[↑ Back to docs](match_tensor_expr_cpp_docs.md)

### `fmt`

```
    const auto method_str = SearchMethodToString(search_method_enum_);
    const auto extra_option_str = options_text_.empty() ? "" : fmt::format(", E...
```

[↑ Back to docs](match_tensor_expr_cpp_docs.md)

### `for`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](match_tensor_expr_cpp_docs.md)

### `format`

```
    const auto method_str = SearchMethodToString(search_method_enum_);
    const auto extra_option_str = options_text_.empty() ? "" : fmt::format(", E...
```

[↑ Back to docs](match_tensor_expr_cpp_docs.md)

### `free`

```
void MatchTensorExpr::SetSearchMethod(char *&raw_search_method) {
    const std::unique_ptr<char, decltype([](char *p) { std::free(p); })> raw_search_...
```

[↑ Back to docs](match_tensor_expr_cpp_docs.md)


## G

### `GetConcatenatedTensorData`

```
std::unique_ptr<char[]>
GetConcatenatedTensorData(const ConstantExpr *tensor_expr_, const uint32_t tensor_column_basic_embedding_dim, uint32_t &query_...
```

[↑ Back to docs](match_tensor_expr_cpp_docs.md)

### `GetConcatenatedTensorDataFromSubArray`

```
template <typename T>
std::unique_ptr<char[]> GetConcatenatedTensorDataFromSubArray(const std::vector<std::shared_ptr<ConstantExpr>> &sub_array_array,...
```

[↑ Back to docs](match_tensor_expr_cpp_docs.md)

### `get`

```
    }
    char *emb_ptr = query_tensor_data_ptr_.get();
    const auto query_embedding = EmbeddingT(std::move(emb_ptr), false);
```

[↑ Back to docs](match_tensor_expr_cpp_docs.md)

### `got`

```
    if (data_array.size() != expect_dim) {
        const auto error_info = fmt::format("Mismatch in tensor member dimension, expect: {}, but got: {}",...
```

[↑ Back to docs](match_tensor_expr_cpp_docs.md)

### `governing`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](match_tensor_expr_cpp_docs.md)


## H

### `https`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](match_tensor_expr_cpp_docs.md)


## I

### `INVALID`

```
        case MatchTensorSearchMethod::kInvalid: {
            return "INVALID";
        }
```

[↑ Back to docs](match_tensor_expr_cpp_docs.md)

### `Inc`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](match_tensor_expr_cpp_docs.md)

### `InfiniFlow`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](match_tensor_expr_cpp_docs.md)

### `IntegerArray`

```
    switch (tensor_expr->literal_type_) {
        case LiteralType::kIntegerArray: {
            fake_assume_tensor_column_basic_embedding_dim = tenso...
```

[↑ Back to docs](match_tensor_expr_cpp_docs.md)

### `Invalid`

```
        }
        case MatchTensorSearchMethod::kInvalid: {
            return "INVALID";
```

[↑ Back to docs](match_tensor_expr_cpp_docs.md)

### `ifndef`

```

#ifndef PARESER_USE_THIRD_PARTY_MODULE
#define PARESER_USE_THIRD_PARTY_MODULE 1
```

[↑ Back to docs](match_tensor_expr_cpp_docs.md)

### `implied`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](match_tensor_expr_cpp_docs.md)

### `import`

```
#define PARESER_USE_THIRD_PARTY_MODULE 1
import third_party;
#endif
```

[↑ Back to docs](match_tensor_expr_cpp_docs.md)

### `include`

```

#include "match_tensor_expr.h"
#include "type/internal_types.h"
```

[↑ Back to docs](match_tensor_expr_cpp_docs.md)

### `infinity`

```

namespace infinity {

```

[↑ Back to docs](match_tensor_expr_cpp_docs.md)

### `int16_t`

```
        case EmbeddingDataType::kElemInt16: {
            query_tensor_data_ptr_ = GetConcatenatedTensorData<int16_t>(tensor_expr, fake_assume_tensor_...
```

[↑ Back to docs](match_tensor_expr_cpp_docs.md)

### `int32_t`

```
std::unique_ptr<char[]>
GetConcatenatedTensorData(const ConstantExpr *tensor_expr_, const uint32_t tensor_column_basic_embedding_dim, uint32_t &query_...
```

[↑ Back to docs](match_tensor_expr_cpp_docs.md)

### `int64_t`

```
        case EmbeddingDataType::kElemInt64: {
            query_tensor_data_ptr_ = GetConcatenatedTensorData<int64_t>(tensor_expr, fake_assume_tensor_...
```

[↑ Back to docs](match_tensor_expr_cpp_docs.md)

### `int8_t`

```
        case EmbeddingDataType::kElemUInt8: {
            query_tensor_data_ptr_ = GetConcatenatedTensorData<uint8_t>(tensor_expr, fake_assume_tensor_...
```

[↑ Back to docs](match_tensor_expr_cpp_docs.md)

### `internal_types`

```
#include "match_tensor_expr.h"
#include "type/internal_types.h"

```

[↑ Back to docs](match_tensor_expr_cpp_docs.md)

### `invalid`

```
    ParserError("Unexpected case!");
    return "invalid";
}
```

[↑ Back to docs](match_tensor_expr_cpp_docs.md)

### `is_same_v`

```
    for (uint32_t i = 0; i < expect_dim; ++i) {
        if constexpr (std::is_same_v<T, Float16T> || std::is_same_v<T, BFloat16T>) {
            outpu...
```

[↑ Back to docs](match_tensor_expr_cpp_docs.md)


## K

### `KIND`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](match_tensor_expr_cpp_docs.md)


## L

### `LICENSE`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](match_tensor_expr_cpp_docs.md)

### `License`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](match_tensor_expr_cpp_docs.md)

### `Licensed`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](match_tensor_expr_cpp_docs.md)

### `LiteralType`

```
    switch (tensor_expr->literal_type_) {
        case LiteralType::kIntegerArray: {
            fake_assume_tensor_column_basic_embedding_dim = tenso...
```

[↑ Back to docs](match_tensor_expr_cpp_docs.md)

### `language`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](match_tensor_expr_cpp_docs.md)

### `law`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](match_tensor_expr_cpp_docs.md)

### `licenses`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](match_tensor_expr_cpp_docs.md)

### `limitations`

```
// See the License for the specific language governing permissions and
// limitations under the License.

```

[↑ Back to docs](match_tensor_expr_cpp_docs.md)

### `literal_type_`

```
    uint32_t fake_assume_tensor_column_basic_embedding_dim = 0;
    switch (tensor_expr->literal_type_) {
        case LiteralType::kIntegerArray: {
```

[↑ Back to docs](match_tensor_expr_cpp_docs.md)

### `long_array_`

```
        case LiteralType::kIntegerArray: {
            fake_assume_tensor_column_basic_embedding_dim = tensor_expr->long_array_.size();
            br...
```

[↑ Back to docs](match_tensor_expr_cpp_docs.md)


## M

### `MATCH`

```
    const auto filter_str = filter_expr_ ? fmt::format(", WHERE {}", filter_expr_->ToString()) : "";
    return fmt::format("MATCH TENSOR ({}, {}, {},...
```

[↑ Back to docs](match_tensor_expr_cpp_docs.md)

### `MAX_SIM`

```
        case MatchTensorSearchMethod::kMaxSim: {
            return "MAX_SIM";
        }
```

[↑ Back to docs](match_tensor_expr_cpp_docs.md)

### `MatchTensorExpr`

```

std::string MatchTensorExpr::SearchMethodToString(MatchTensorSearchMethod method) {
    switch (method) {
```

[↑ Back to docs](match_tensor_expr_cpp_docs.md)

### `MatchTensorSearchMethod`

```

std::string MatchTensorExpr::SearchMethodToString(MatchTensorSearchMethod method) {
    switch (method) {
```

[↑ Back to docs](match_tensor_expr_cpp_docs.md)

### `Mismatch`

```
    if (data_array.size() != expect_dim) {
        const auto error_info = fmt::format("Mismatch in tensor member dimension, expect: {}, but got: {}",...
```

[↑ Back to docs](match_tensor_expr_cpp_docs.md)

### `make_unique`

```
            query_total_dimension = sub_array_array.size() * tensor_column_basic_embedding_dim;
            result = std::make_unique_for_overwrite<ch...
```

[↑ Back to docs](match_tensor_expr_cpp_docs.md)

### `make_unique_for_overwrite`

```
            query_total_dimension = sub_array_array.size() * tensor_column_basic_embedding_dim;
            result = std::make_unique_for_overwrite<ch...
```

[↑ Back to docs](match_tensor_expr_cpp_docs.md)

### `match`

```

#include "match_tensor_expr.h"
#include "type/internal_types.h"
```

[↑ Back to docs](match_tensor_expr_cpp_docs.md)

### `match_tensor_expr`

```

#include "match_tensor_expr.h"
#include "type/internal_types.h"
```

[↑ Back to docs](match_tensor_expr_cpp_docs.md)

### `max_sim`

```
    std::transform(search_method.begin(), search_method.end(), search_method.begin(), [](unsigned char c) { return std::tolower(c); });
    if (search...
```

[↑ Back to docs](match_tensor_expr_cpp_docs.md)

### `maxsim`

```
    std::transform(search_method.begin(), search_method.end(), search_method.begin(), [](unsigned char c) { return std::tolower(c); });
    if (search...
```

[↑ Back to docs](match_tensor_expr_cpp_docs.md)

### `may`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](match_tensor_expr_cpp_docs.md)

### `member`

```
    if (data_array.size() != expect_dim) {
        const auto error_info = fmt::format("Mismatch in tensor member dimension, expect: {}, but got: {}",...
```

[↑ Back to docs](match_tensor_expr_cpp_docs.md)

### `method`

```

std::string MatchTensorExpr::SearchMethodToString(MatchTensorSearchMethod method) {
    switch (method) {
```

[↑ Back to docs](match_tensor_expr_cpp_docs.md)

### `method_str`

```
    const auto data_type_str = EmbeddingT::EmbeddingDataType2String(embedding_data_type_);
    const auto method_str = SearchMethodToString(search_met...
```

[↑ Back to docs](match_tensor_expr_cpp_docs.md)

### `move`

```
    char *emb_ptr = query_tensor_data_ptr_.get();
    const auto query_embedding = EmbeddingT(std::move(emb_ptr), false);
    const auto query_str = E...
```

[↑ Back to docs](match_tensor_expr_cpp_docs.md)

### `multiple`

```
        if (tensor_column_basic_embedding_dim % 8 != 0) {
            ParserError("The tensor column basic embedding dimension should be multiple of 8...
```

[↑ Back to docs](match_tensor_expr_cpp_docs.md)


## N

### `namespace`

```

namespace infinity {

```

[↑ Back to docs](match_tensor_expr_cpp_docs.md)

### `noexcept`

```

void MatchTensorExpr::SetSearchColumn(ParsedExpr *&column_expr) noexcept {
    column_expr_.reset(column_expr);
```

[↑ Back to docs](match_tensor_expr_cpp_docs.md)

### `not`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](match_tensor_expr_cpp_docs.md)

### `nullptr`

```
    const std::unique_ptr<char, decltype([](char *p) { std::free(p); })> raw_search_method_destructor(raw_search_method);
    raw_search_method = null...
```

[↑ Back to docs](match_tensor_expr_cpp_docs.md)


## O

### `OPTION`

```
    const auto method_str = SearchMethodToString(search_method_enum_);
    const auto extra_option_str = options_text_.empty() ? "" : fmt::format(", E...
```

[↑ Back to docs](match_tensor_expr_cpp_docs.md)

### `obtain`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](match_tensor_expr_cpp_docs.md)

### `options_text_`

```
    const auto method_str = SearchMethodToString(search_method_enum_);
    const auto extra_option_str = options_text_.empty() ? "" : fmt::format(", E...
```

[↑ Back to docs](match_tensor_expr_cpp_docs.md)

### `org`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](match_tensor_expr_cpp_docs.md)

### `output_data`

```
    std::unique_ptr<char[]> result;
    T *output_data = nullptr;
    switch (sub_array_array[0]->literal_type_) {
```

[↑ Back to docs](match_tensor_expr_cpp_docs.md)

### `output_ptr`

```
template <typename T, typename U>
void FillConcatenatedTensorData(T *output_ptr, const std::vector<U> &data_array, const uint32_t expect_dim) {
    if...
```

[↑ Back to docs](match_tensor_expr_cpp_docs.md)


## P

### `PARESER_USE_THIRD_PARTY_MODULE`

```

#ifndef PARESER_USE_THIRD_PARTY_MODULE
#define PARESER_USE_THIRD_PARTY_MODULE 1
```

[↑ Back to docs](match_tensor_expr_cpp_docs.md)

### `ParsedExpr`

```

void MatchTensorExpr::SetSearchColumn(ParsedExpr *&column_expr) noexcept {
    column_expr_.reset(column_expr);
```

[↑ Back to docs](match_tensor_expr_cpp_docs.md)

### `ParserError`

```
    }
    ParserError("Unexpected case!");
    return "invalid";
```

[↑ Back to docs](match_tensor_expr_cpp_docs.md)

### `permissions`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](match_tensor_expr_cpp_docs.md)


## Q

### `Query`

```

void MatchTensorExpr::SetQueryTensor(char *&raw_embedding_data_type, ConstantExpr *&raw_tensor_expr) {
    const std::unique_ptr<ConstantExpr> tensor...
```

[↑ Back to docs](match_tensor_expr_cpp_docs.md)

### `query`

```
    }
    char *emb_ptr = query_tensor_data_ptr_.get();
    const auto query_embedding = EmbeddingT(std::move(emb_ptr), false);
```

[↑ Back to docs](match_tensor_expr_cpp_docs.md)

### `query_embedding`

```
    char *emb_ptr = query_tensor_data_ptr_.get();
    const auto query_embedding = EmbeddingT(std::move(emb_ptr), false);
    const auto query_str = E...
```

[↑ Back to docs](match_tensor_expr_cpp_docs.md)

### `query_str`

```
    const auto query_embedding = EmbeddingT(std::move(emb_ptr), false);
    const auto query_str = EmbeddingT::Embedding2String(query_embedding, embed...
```

[↑ Back to docs](match_tensor_expr_cpp_docs.md)

### `query_tensor_data_ptr_`

```
    }
    char *emb_ptr = query_tensor_data_ptr_.get();
    const auto query_embedding = EmbeddingT(std::move(emb_ptr), false);
```

[↑ Back to docs](match_tensor_expr_cpp_docs.md)

### `query_total_dimension`

```
std::unique_ptr<char[]>
GetConcatenatedTensorData(const ConstantExpr *tensor_expr_, const uint32_t tensor_column_basic_embedding_dim, uint32_t &query_...
```

[↑ Back to docs](match_tensor_expr_cpp_docs.md)


## R

### `raw_embedding_data_type`

```

void MatchTensorExpr::SetQueryTensor(char *&raw_embedding_data_type, ConstantExpr *&raw_tensor_expr) {
    const std::unique_ptr<ConstantExpr> tensor...
```

[↑ Back to docs](match_tensor_expr_cpp_docs.md)

### `raw_embedding_data_type_destructor`

```
    raw_tensor_expr = nullptr;
    const std::unique_ptr<char, decltype([](char *p) { std::free(p); })> raw_embedding_data_type_destructor(raw_embeddi...
```

[↑ Back to docs](match_tensor_expr_cpp_docs.md)

### `raw_options_text`

```

void MatchTensorExpr::SetExtraOptions(char *&raw_options_text) {
    const std::unique_ptr<char, decltype([](char *p) { std::free(p); })> raw_options...
```

[↑ Back to docs](match_tensor_expr_cpp_docs.md)

### `raw_options_text_destructor`

```
void MatchTensorExpr::SetExtraOptions(char *&raw_options_text) {
    const std::unique_ptr<char, decltype([](char *p) { std::free(p); })> raw_options_...
```

[↑ Back to docs](match_tensor_expr_cpp_docs.md)

### `raw_search_method`

```

void MatchTensorExpr::SetSearchMethod(char *&raw_search_method) {
    const std::unique_ptr<char, decltype([](char *p) { std::free(p); })> raw_search...
```

[↑ Back to docs](match_tensor_expr_cpp_docs.md)

### `raw_search_method_destructor`

```
void MatchTensorExpr::SetSearchMethod(char *&raw_search_method) {
    const std::unique_ptr<char, decltype([](char *p) { std::free(p); })> raw_search_...
```

[↑ Back to docs](match_tensor_expr_cpp_docs.md)

### `raw_tensor_expr`

```

void MatchTensorExpr::SetQueryTensor(char *&raw_embedding_data_type, ConstantExpr *&raw_tensor_expr) {
    const std::unique_ptr<ConstantExpr> tensor...
```

[↑ Back to docs](match_tensor_expr_cpp_docs.md)

### `reinterpret_cast`

```
            result = std::make_unique_for_overwrite<char[]>(query_total_dimension * sizeof(T));
            output_data = reinterpret_cast<T *>(result...
```

[↑ Back to docs](match_tensor_expr_cpp_docs.md)

### `required`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](match_tensor_expr_cpp_docs.md)

### `reserved`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](match_tensor_expr_cpp_docs.md)

### `reset`

```
void MatchTensorExpr::SetSearchColumn(ParsedExpr *&column_expr) noexcept {
    column_expr_.reset(column_expr);
    column_expr = nullptr;
```

[↑ Back to docs](match_tensor_expr_cpp_docs.md)

### `result`

```
    static_assert(!std::is_same_v<T, bool>);
    std::unique_ptr<char[]> result;
    T *output_data = nullptr;
```

[↑ Back to docs](match_tensor_expr_cpp_docs.md)

### `return`

```
        case MatchTensorSearchMethod::kMaxSim: {
            return "MAX_SIM";
        }
```

[↑ Back to docs](match_tensor_expr_cpp_docs.md)

### `rights`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](match_tensor_expr_cpp_docs.md)


## S

### `SearchMethodToString`

```

std::string MatchTensorExpr::SearchMethodToString(MatchTensorSearchMethod method) {
    switch (method) {
```

[↑ Back to docs](match_tensor_expr_cpp_docs.md)

### `See`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](match_tensor_expr_cpp_docs.md)

### `SetExtraOptions`

```

void MatchTensorExpr::SetExtraOptions(char *&raw_options_text) {
    const std::unique_ptr<char, decltype([](char *p) { std::free(p); })> raw_options...
```

[↑ Back to docs](match_tensor_expr_cpp_docs.md)

### `SetOptionalFilter`

```

void MatchTensorExpr::SetOptionalFilter(ParsedExpr *&filter_expr) noexcept {
    filter_expr_.reset(filter_expr);
```

[↑ Back to docs](match_tensor_expr_cpp_docs.md)

### `SetQueryTensor`

```

void MatchTensorExpr::SetQueryTensor(char *&raw_embedding_data_type, ConstantExpr *&raw_tensor_expr) {
    const std::unique_ptr<ConstantExpr> tensor...
```

[↑ Back to docs](match_tensor_expr_cpp_docs.md)

### `SetQueryTensorStr`

```
    std::string embedding_data_type(raw_embedding_data_type_destructor.get());
    SetQueryTensorStr(std::move(embedding_data_type), tensor_expr.get()...
```

[↑ Back to docs](match_tensor_expr_cpp_docs.md)

### `SetSearchColumn`

```

void MatchTensorExpr::SetSearchColumn(ParsedExpr *&column_expr) noexcept {
    column_expr_.reset(column_expr);
```

[↑ Back to docs](match_tensor_expr_cpp_docs.md)

### `SetSearchMethod`

```

void MatchTensorExpr::SetSearchMethod(char *&raw_search_method) {
    const std::unique_ptr<char, decltype([](char *p) { std::free(p); })> raw_search...
```

[↑ Back to docs](match_tensor_expr_cpp_docs.md)

### `SetSearchMethodStr`

```
    raw_search_method = nullptr;
    SetSearchMethodStr(raw_search_method_destructor.get());
}
```

[↑ Back to docs](match_tensor_expr_cpp_docs.md)

### `String2EmbeddingDataType`

```
    }
    embedding_data_type_ = EmbeddingT::String2EmbeddingDataType(embedding_data_type);
    switch (embedding_data_type_) {
```

[↑ Back to docs](match_tensor_expr_cpp_docs.md)

### `SubArrayArray`

```
        }
        case LiteralType::kSubArrayArray: {
            switch (const auto &child_arr = tensor_expr->sub_array_array_[0]; child_arr->literal...
```

[↑ Back to docs](match_tensor_expr_cpp_docs.md)

### `search`

```
    const auto data_type_str = EmbeddingT::EmbeddingDataType2String(embedding_data_type_);
    const auto method_str = SearchMethodToString(search_met...
```

[↑ Back to docs](match_tensor_expr_cpp_docs.md)

### `search_method`

```
    const auto data_type_str = EmbeddingT::EmbeddingDataType2String(embedding_data_type_);
    const auto method_str = SearchMethodToString(search_met...
```

[↑ Back to docs](match_tensor_expr_cpp_docs.md)

### `search_method_enum_`

```
    const auto data_type_str = EmbeddingT::EmbeddingDataType2String(embedding_data_type_);
    const auto method_str = SearchMethodToString(search_met...
```

[↑ Back to docs](match_tensor_expr_cpp_docs.md)

### `shared_ptr`

```
template <typename T>
std::unique_ptr<char[]> GetConcatenatedTensorDataFromSubArray(const std::vector<std::shared_ptr<ConstantExpr>> &sub_array_array,...
```

[↑ Back to docs](match_tensor_expr_cpp_docs.md)

### `should`

```
        default: {
            const auto error_info = "Tensor subarray type should be IntegerArray or DoubleArray or SubArrayArray.";
            Par...
```

[↑ Back to docs](match_tensor_expr_cpp_docs.md)

### `size`

```
        case LiteralType::kIntegerArray: {
            fake_assume_tensor_column_basic_embedding_dim = tensor_expr->long_array_.size();
            br...
```

[↑ Back to docs](match_tensor_expr_cpp_docs.md)

### `sizeof`

```
            query_total_dimension = sub_array_array.size() * tensor_column_basic_embedding_dim;
            result = std::make_unique_for_overwrite<ch...
```

[↑ Back to docs](match_tensor_expr_cpp_docs.md)

### `software`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](match_tensor_expr_cpp_docs.md)

### `specific`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](match_tensor_expr_cpp_docs.md)

### `static_assert`

```
                                                              uint32_t &query_total_dimension) {
    static_assert(!std::is_same_v<T, bool>);
    std:...
```

[↑ Back to docs](match_tensor_expr_cpp_docs.md)

### `static_cast`

```
        if constexpr (std::is_same_v<T, Float16T> || std::is_same_v<T, BFloat16T>) {
            output_ptr[i] = static_cast<float>(data_array[i]);
  ...
```

[↑ Back to docs](match_tensor_expr_cpp_docs.md)

### `std`

```

std::string MatchTensorExpr::SearchMethodToString(MatchTensorSearchMethod method) {
    switch (method) {
```

[↑ Back to docs](match_tensor_expr_cpp_docs.md)

### `string`

```

std::string MatchTensorExpr::SearchMethodToString(MatchTensorSearchMethod method) {
    switch (method) {
```

[↑ Back to docs](match_tensor_expr_cpp_docs.md)

### `sub_array_array`

```
        case LiteralType::kSubArrayArray: {
            switch (const auto &child_arr = tensor_expr->sub_array_array_[0]; child_arr->literal_type_) {
...
```

[↑ Back to docs](match_tensor_expr_cpp_docs.md)

### `sub_array_array_`

```
        case LiteralType::kSubArrayArray: {
            switch (const auto &child_arr = tensor_expr->sub_array_array_[0]; child_arr->literal_type_) {
...
```

[↑ Back to docs](match_tensor_expr_cpp_docs.md)

### `subarray`

```
        default: {
            const auto error_info = "Tensor subarray type should be IntegerArray or DoubleArray or SubArrayArray.";
            Par...
```

[↑ Back to docs](match_tensor_expr_cpp_docs.md)

### `switch`

```
std::string MatchTensorExpr::SearchMethodToString(MatchTensorSearchMethod method) {
    switch (method) {
        case MatchTensorSearchMethod::kMaxSi...
```

[↑ Back to docs](match_tensor_expr_cpp_docs.md)


## T

### `TENSOR`

```
    const auto filter_str = filter_expr_ ? fmt::format(", WHERE {}", filter_expr_->ToString()) : "";
    return fmt::format("MATCH TENSOR ({}, {}, {},...
```

[↑ Back to docs](match_tensor_expr_cpp_docs.md)

### `Tensor`

```

std::string MatchTensorExpr::SearchMethodToString(MatchTensorSearchMethod method) {
    switch (method) {
```

[↑ Back to docs](match_tensor_expr_cpp_docs.md)

### `Tensorarray`

```
                        default: {
                            const auto error_info = "Tensorarray subarray type should be IntegerArray or DoubleArra...
```

[↑ Back to docs](match_tensor_expr_cpp_docs.md)

### `The`

```
        if (tensor_column_basic_embedding_dim % 8 != 0) {
            ParserError("The tensor column basic embedding dimension should be multiple of 8...
```

[↑ Back to docs](match_tensor_expr_cpp_docs.md)

### `ToString`

```

std::string MatchTensorExpr::SearchMethodToString(MatchTensorSearchMethod method) {
    switch (method) {
```

[↑ Back to docs](match_tensor_expr_cpp_docs.md)

### `template`

```

template <typename T>
std::unique_ptr<char[]>
```

[↑ Back to docs](match_tensor_expr_cpp_docs.md)

### `tensor`

```

#include "match_tensor_expr.h"
#include "type/internal_types.h"
```

[↑ Back to docs](match_tensor_expr_cpp_docs.md)

### `tensor_column_basic_embedding_dim`

```
std::unique_ptr<char[]>
GetConcatenatedTensorData(const ConstantExpr *tensor_expr_, const uint32_t tensor_column_basic_embedding_dim, uint32_t &query_...
```

[↑ Back to docs](match_tensor_expr_cpp_docs.md)

### `tensor_expr`

```

#include "match_tensor_expr.h"
#include "type/internal_types.h"
```

[↑ Back to docs](match_tensor_expr_cpp_docs.md)

### `tensor_expr_`

```
std::unique_ptr<char[]>
GetConcatenatedTensorData(const ConstantExpr *tensor_expr_, const uint32_t tensor_column_basic_embedding_dim, uint32_t &query_...
```

[↑ Back to docs](match_tensor_expr_cpp_docs.md)

### `the`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](match_tensor_expr_cpp_docs.md)

### `third_party`

```
#define PARESER_USE_THIRD_PARTY_MODULE 1
import third_party;
#endif
```

[↑ Back to docs](match_tensor_expr_cpp_docs.md)

### `this`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](match_tensor_expr_cpp_docs.md)

### `tolower`

```
void MatchTensorExpr::SetSearchMethodStr(std::string search_method) {
    std::transform(search_method.begin(), search_method.end(), search_method.beg...
```

[↑ Back to docs](match_tensor_expr_cpp_docs.md)

### `toupper`

```
    std::transform(embedding_data_type.begin(), embedding_data_type.end(), embedding_data_type.begin(), [](unsigned char c) {
        return std::toup...
```

[↑ Back to docs](match_tensor_expr_cpp_docs.md)

### `transform`

```
void MatchTensorExpr::SetSearchMethodStr(std::string search_method) {
    std::transform(search_method.begin(), search_method.end(), search_method.beg...
```

[↑ Back to docs](match_tensor_expr_cpp_docs.md)

### `type`

```
#include "match_tensor_expr.h"
#include "type/internal_types.h"

```

[↑ Back to docs](match_tensor_expr_cpp_docs.md)

### `typename`

```

template <typename T>
std::unique_ptr<char[]>
```

[↑ Back to docs](match_tensor_expr_cpp_docs.md)


## U

### `Unexpected`

```
    }
    ParserError("Unexpected case!");
    return "invalid";
```

[↑ Back to docs](match_tensor_expr_cpp_docs.md)

### `Unless`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](match_tensor_expr_cpp_docs.md)

### `uint32_t`

```
std::unique_ptr<char[]>
GetConcatenatedTensorData(const ConstantExpr *tensor_expr_, const uint32_t tensor_column_basic_embedding_dim, uint32_t &query_...
```

[↑ Back to docs](match_tensor_expr_cpp_docs.md)

### `uint8_t`

```
        case EmbeddingDataType::kElemUInt8: {
            query_tensor_data_ptr_ = GetConcatenatedTensorData<uint8_t>(tensor_expr, fake_assume_tensor_...
```

[↑ Back to docs](match_tensor_expr_cpp_docs.md)

### `under`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](match_tensor_expr_cpp_docs.md)

### `unique_ptr`

```
void MatchTensorExpr::SetSearchMethod(char *&raw_search_method) {
    const std::unique_ptr<char, decltype([](char *p) { std::free(p); })> raw_search_...
```

[↑ Back to docs](match_tensor_expr_cpp_docs.md)

### `unsigned`

```
void MatchTensorExpr::SetSearchMethodStr(std::string search_method) {
    std::transform(search_method.begin(), search_method.end(), search_method.beg...
```

[↑ Back to docs](match_tensor_expr_cpp_docs.md)

### `use`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](match_tensor_expr_cpp_docs.md)


## V

### `Version`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](match_tensor_expr_cpp_docs.md)

### `vector`

```
template <typename T, typename U>
void FillConcatenatedTensorData(T *output_ptr, const std::vector<U> &data_array, const uint32_t expect_dim) {
    if...
```

[↑ Back to docs](match_tensor_expr_cpp_docs.md)

### `void`

```

void MatchTensorExpr::SetSearchMethod(char *&raw_search_method) {
    const std::unique_ptr<char, decltype([](char *p) { std::free(p); })> raw_search...
```

[↑ Back to docs](match_tensor_expr_cpp_docs.md)


## W

### `WARRANTIES`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](match_tensor_expr_cpp_docs.md)

### `WHERE`

```
    const auto extra_option_str = options_text_.empty() ? "" : fmt::format(", EXTRA OPTION : '{}'", options_text_);
    const auto filter_str = filter...
```

[↑ Back to docs](match_tensor_expr_cpp_docs.md)

### `WITHOUT`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](match_tensor_expr_cpp_docs.md)

### `Wrong`

```
                        default: {
                            ParserError("Wrong query tensor format!");
                            break;
```

[↑ Back to docs](match_tensor_expr_cpp_docs.md)

### `which`

```
    if (query_total_dimension == 0 or query_total_dimension % tensor_column_basic_embedding_dim != 0) {
        const auto error_info = fmt::format("Q...
```

[↑ Back to docs](match_tensor_expr_cpp_docs.md)

### `with`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](match_tensor_expr_cpp_docs.md)

### `writing`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](match_tensor_expr_cpp_docs.md)

### `www`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](match_tensor_expr_cpp_docs.md)


## Y

### `You`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](match_tensor_expr_cpp_docs.md)

### `you`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](match_tensor_expr_cpp_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
