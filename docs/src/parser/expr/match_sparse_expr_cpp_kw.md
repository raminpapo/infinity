# Keywords Index: match_sparse_expr.cpp

**Source:** `src/parser/expr/match_sparse_expr.cpp`
**Total Keywords:** 141

---


## A

### `ANY`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](match_sparse_expr_cpp_docs.md)

### `All`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](match_sparse_expr_cpp_docs.md)

### `Apache`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](match_sparse_expr_cpp_docs.md)

### `agreed`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](match_sparse_expr_cpp_docs.md)

### `and`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](match_sparse_expr_cpp_docs.md)

### `apache`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](match_sparse_expr_cpp_docs.md)

### `applicable`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](match_sparse_expr_cpp_docs.md)

### `auto`

```
    for (size_t i = 0; i < opt_size; ++i) {
        auto &param = (*opt_params)[i];
        opt_params_[i].reset(param);
```

[↑ Back to docs](match_sparse_expr_cpp_docs.md)


## B

### `BASIS`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](match_sparse_expr_cpp_docs.md)


## C

### `CONDITIONS`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](match_sparse_expr_cpp_docs.md)

### `ConstantExpr`

```

void MatchSparseExpr::SetQuerySparse(ConstantExpr *&raw_sparse_expr) {
    query_sparse_expr_.reset(raw_sparse_expr);
```

[↑ Back to docs](match_sparse_expr_cpp_docs.md)

### `Copyright`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](match_sparse_expr_cpp_docs.md)

### `case`

```
    switch (metric) {
        case SparseMetricType::kInnerProduct:
            return "INNER_PRODUCT";
```

[↑ Back to docs](match_sparse_expr_cpp_docs.md)

### `char`

```

void MatchSparseExpr::SetMetricType(char *&raw_metric_type) {
    std::string_view metric_type(raw_metric_type);
```

[↑ Back to docs](match_sparse_expr_cpp_docs.md)

### `column_expr`

```

void MatchSparseExpr::SetSearchColumn(ParsedExpr *&column_expr) {
    column_expr_.reset(column_expr);
```

[↑ Back to docs](match_sparse_expr_cpp_docs.md)

### `column_expr_`

```
void MatchSparseExpr::SetSearchColumn(ParsedExpr *&column_expr) {
    column_expr_.reset(column_expr);
    column_expr = nullptr;
```

[↑ Back to docs](match_sparse_expr_cpp_docs.md)

### `column_str`

```
std::string MatchSparseExpr::ToString() const {
    std::string column_str = column_expr_->ToString();
    std::string query_str = query_sparse_expr_-...
```

[↑ Back to docs](match_sparse_expr_cpp_docs.md)

### `compliance`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](match_sparse_expr_cpp_docs.md)

### `const`

```

void MatchSparseExpr::SetMetricType(const std::string &metric_type) { SetMetricTypeInner(metric_type); }

```

[↑ Back to docs](match_sparse_expr_cpp_docs.md)

### `copy`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](match_sparse_expr_cpp_docs.md)


## D

### `decltype`

```
    std::string_view metric_type(raw_metric_type);
    std::unique_ptr<char[], decltype([](char *p) { std::free(p); })> raw_metric_type_ptr(raw_metric...
```

[↑ Back to docs](match_sparse_expr_cpp_docs.md)

### `default`

```
            return "INNER_PRODUCT";
        default:
            return "INVALID";
```

[↑ Back to docs](match_sparse_expr_cpp_docs.md)

### `define`

```
#ifndef PARESER_USE_THIRD_PARTY_MODULE
#define PARESER_USE_THIRD_PARTY_MODULE 1
import third_party;
```

[↑ Back to docs](match_sparse_expr_cpp_docs.md)

### `delete`

```
    }
    delete opt_params;
    opt_params = nullptr;
```

[↑ Back to docs](match_sparse_expr_cpp_docs.md)

### `distributed`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](match_sparse_expr_cpp_docs.md)


## E

### `either`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](match_sparse_expr_cpp_docs.md)

### `else`

```
        metric_type_ = SparseMetricType::kInnerProduct;
    } else {
        ParserError(fmt::format("Unrecognized search method: {}", metric_type));
```

[↑ Back to docs](match_sparse_expr_cpp_docs.md)

### `endif`

```
import third_party;
#endif

```

[↑ Back to docs](match_sparse_expr_cpp_docs.md)

### `except`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](match_sparse_expr_cpp_docs.md)

### `express`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](match_sparse_expr_cpp_docs.md)


## F

### `file`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](match_sparse_expr_cpp_docs.md)

### `filter_expr`

```

void MatchSparseExpr::SetOptionalFilter(ParsedExpr *&filter_expr) {
    filter_expr_.reset(filter_expr);
```

[↑ Back to docs](match_sparse_expr_cpp_docs.md)

### `filter_expr_`

```
void MatchSparseExpr::SetOptionalFilter(ParsedExpr *&filter_expr) {
    filter_expr_.reset(filter_expr);
    filter_expr = nullptr;
```

[↑ Back to docs](match_sparse_expr_cpp_docs.md)

### `filter_str`

```
    std::string opt_str = std::move(ss).str();
    const auto filter_str = filter_expr_ ? fmt::format(", WHERE {}", filter_expr_->ToString()) : "";
  ...
```

[↑ Back to docs](match_sparse_expr_cpp_docs.md)

### `fmt`

```
    std::string opt_str = std::move(ss).str();
    const auto filter_str = filter_expr_ ? fmt::format(", WHERE {}", filter_expr_->ToString()) : "";
  ...
```

[↑ Back to docs](match_sparse_expr_cpp_docs.md)

### `for`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](match_sparse_expr_cpp_docs.md)

### `format`

```
    std::string opt_str = std::move(ss).str();
    const auto filter_str = filter_expr_ ? fmt::format(", WHERE {}", filter_expr_->ToString()) : "";
  ...
```

[↑ Back to docs](match_sparse_expr_cpp_docs.md)

### `free`

```
    std::string_view metric_type(raw_metric_type);
    std::unique_ptr<char[], decltype([](char *p) { std::free(p); })> raw_metric_type_ptr(raw_metric...
```

[↑ Back to docs](match_sparse_expr_cpp_docs.md)


## G

### `governing`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](match_sparse_expr_cpp_docs.md)


## H

### `https`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](match_sparse_expr_cpp_docs.md)


## I

### `INNER_PRODUCT`

```
        case SparseMetricType::kInnerProduct:
            return "INNER_PRODUCT";
        default:
```

[↑ Back to docs](match_sparse_expr_cpp_docs.md)

### `INVALID`

```
        default:
            return "INVALID";
    }
```

[↑ Back to docs](match_sparse_expr_cpp_docs.md)

### `Inc`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](match_sparse_expr_cpp_docs.md)

### `InfiniFlow`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](match_sparse_expr_cpp_docs.md)

### `InitParameter`

```

void MatchSparseExpr::SetOptParams(size_t topn, std::vector<InitParameter *> *&opt_params) {
    topn_ = topn;
```

[↑ Back to docs](match_sparse_expr_cpp_docs.md)

### `ifndef`

```

#ifndef PARESER_USE_THIRD_PARTY_MODULE
#define PARESER_USE_THIRD_PARTY_MODULE 1
```

[↑ Back to docs](match_sparse_expr_cpp_docs.md)

### `implied`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](match_sparse_expr_cpp_docs.md)

### `import`

```
#define PARESER_USE_THIRD_PARTY_MODULE 1
import third_party;
#endif
```

[↑ Back to docs](match_sparse_expr_cpp_docs.md)

### `include`

```

#include "match_sparse_expr.h"
#include "type/internal_types.h"
```

[↑ Back to docs](match_sparse_expr_cpp_docs.md)

### `infinity`

```

namespace infinity {

```

[↑ Back to docs](match_sparse_expr_cpp_docs.md)

### `internal_types`

```
#include "match_sparse_expr.h"
#include "type/internal_types.h"

```

[↑ Back to docs](match_sparse_expr_cpp_docs.md)


## K

### `KIND`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](match_sparse_expr_cpp_docs.md)


## L

### `LICENSE`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](match_sparse_expr_cpp_docs.md)

### `License`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](match_sparse_expr_cpp_docs.md)

### `Licensed`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](match_sparse_expr_cpp_docs.md)

### `language`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](match_sparse_expr_cpp_docs.md)

### `law`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](match_sparse_expr_cpp_docs.md)

### `licenses`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](match_sparse_expr_cpp_docs.md)

### `limitations`

```
// See the License for the specific language governing permissions and
// limitations under the License.

```

[↑ Back to docs](match_sparse_expr_cpp_docs.md)


## M

### `MATCH`

```
    const auto filter_str = filter_expr_ ? fmt::format(", WHERE {}", filter_expr_->ToString()) : "";
    return fmt::format("MATCH SPARSE ({}, [{}], {...
```

[↑ Back to docs](match_sparse_expr_cpp_docs.md)

### `MatchSparseExpr`

```

void MatchSparseExpr::SetSearchColumn(ParsedExpr *&column_expr) {
    column_expr_.reset(column_expr);
```

[↑ Back to docs](match_sparse_expr_cpp_docs.md)

### `MetricTypeToString`

```
    std::string query_str = query_sparse_expr_->ToString();
    std::string method_str = MetricTypeToString(metric_type_);

```

[↑ Back to docs](match_sparse_expr_cpp_docs.md)

### `match_sparse_expr`

```

#include "match_sparse_expr.h"
#include "type/internal_types.h"
```

[↑ Back to docs](match_sparse_expr_cpp_docs.md)

### `may`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](match_sparse_expr_cpp_docs.md)

### `method`

```
    std::string query_str = query_sparse_expr_->ToString();
    std::string method_str = MetricTypeToString(metric_type_);

```

[↑ Back to docs](match_sparse_expr_cpp_docs.md)

### `method_str`

```
    std::string query_str = query_sparse_expr_->ToString();
    std::string method_str = MetricTypeToString(metric_type_);

```

[↑ Back to docs](match_sparse_expr_cpp_docs.md)

### `metric`

```

void MatchSparseExpr::SetMetricType(char *&raw_metric_type) {
    std::string_view metric_type(raw_metric_type);
```

[↑ Back to docs](match_sparse_expr_cpp_docs.md)

### `metric_type`

```

void MatchSparseExpr::SetMetricType(char *&raw_metric_type) {
    std::string_view metric_type(raw_metric_type);
```

[↑ Back to docs](match_sparse_expr_cpp_docs.md)

### `metric_type_`

```
    std::string_view metric_type(raw_metric_type);
    std::unique_ptr<char[], decltype([](char *p) { std::free(p); })> raw_metric_type_ptr(raw_metric...
```

[↑ Back to docs](match_sparse_expr_cpp_docs.md)

### `move`

```
    }
    std::string opt_str = std::move(ss).str();
    const auto filter_str = filter_expr_ ? fmt::format(", WHERE {}", filter_expr_->ToString()) : ...
```

[↑ Back to docs](match_sparse_expr_cpp_docs.md)


## N

### `namespace`

```

namespace infinity {

```

[↑ Back to docs](match_sparse_expr_cpp_docs.md)

### `not`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](match_sparse_expr_cpp_docs.md)

### `nullptr`

```
    column_expr_.reset(column_expr);
    column_expr = nullptr;
}
```

[↑ Back to docs](match_sparse_expr_cpp_docs.md)


## O

### `obtain`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](match_sparse_expr_cpp_docs.md)

### `opt_num`

```
    std::stringstream ss;
    size_t opt_num = opt_params_.size();
    for (size_t i = 0; i < opt_num; ++i) {
```

[↑ Back to docs](match_sparse_expr_cpp_docs.md)

### `opt_params`

```

void MatchSparseExpr::SetOptParams(size_t topn, std::vector<InitParameter *> *&opt_params) {
    topn_ = topn;
```

[↑ Back to docs](match_sparse_expr_cpp_docs.md)

### `opt_params_`

```
    size_t opt_size = opt_params->size();
    opt_params_.resize(opt_size);
    for (size_t i = 0; i < opt_size; ++i) {
```

[↑ Back to docs](match_sparse_expr_cpp_docs.md)

### `opt_size`

```

    size_t opt_size = opt_params->size();
    opt_params_.resize(opt_size);
```

[↑ Back to docs](match_sparse_expr_cpp_docs.md)

### `opt_str`

```
    }
    std::string opt_str = std::move(ss).str();
    const auto filter_str = filter_expr_ ? fmt::format(", WHERE {}", filter_expr_->ToString()) : ...
```

[↑ Back to docs](match_sparse_expr_cpp_docs.md)

### `org`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](match_sparse_expr_cpp_docs.md)


## P

### `PARESER_USE_THIRD_PARTY_MODULE`

```

#ifndef PARESER_USE_THIRD_PARTY_MODULE
#define PARESER_USE_THIRD_PARTY_MODULE 1
```

[↑ Back to docs](match_sparse_expr_cpp_docs.md)

### `ParsedExpr`

```

void MatchSparseExpr::SetSearchColumn(ParsedExpr *&column_expr) {
    column_expr_.reset(column_expr);
```

[↑ Back to docs](match_sparse_expr_cpp_docs.md)

### `ParserError`

```
    } else {
        ParserError(fmt::format("Unrecognized search method: {}", metric_type));
        metric_type_ = SparseMetricType::kInvalid;
```

[↑ Back to docs](match_sparse_expr_cpp_docs.md)

### `param`

```

void MatchSparseExpr::SetOptParams(size_t topn, std::vector<InitParameter *> *&opt_params) {
    topn_ = topn;
```

[↑ Back to docs](match_sparse_expr_cpp_docs.md)

### `permissions`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](match_sparse_expr_cpp_docs.md)


## Q

### `query_sparse_expr_`

```
void MatchSparseExpr::SetQuerySparse(ConstantExpr *&raw_sparse_expr) {
    query_sparse_expr_.reset(raw_sparse_expr);
    query_sparse_expr_->TrySortS...
```

[↑ Back to docs](match_sparse_expr_cpp_docs.md)

### `query_str`

```
    std::string column_str = column_expr_->ToString();
    std::string query_str = query_sparse_expr_->ToString();
    std::string method_str = Metric...
```

[↑ Back to docs](match_sparse_expr_cpp_docs.md)


## R

### `raw_metric_type`

```

void MatchSparseExpr::SetMetricType(char *&raw_metric_type) {
    std::string_view metric_type(raw_metric_type);
```

[↑ Back to docs](match_sparse_expr_cpp_docs.md)

### `raw_metric_type_ptr`

```
    std::string_view metric_type(raw_metric_type);
    std::unique_ptr<char[], decltype([](char *p) { std::free(p); })> raw_metric_type_ptr(raw_metric...
```

[↑ Back to docs](match_sparse_expr_cpp_docs.md)

### `raw_sparse_expr`

```

void MatchSparseExpr::SetQuerySparse(ConstantExpr *&raw_sparse_expr) {
    query_sparse_expr_.reset(raw_sparse_expr);
```

[↑ Back to docs](match_sparse_expr_cpp_docs.md)

### `required`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](match_sparse_expr_cpp_docs.md)

### `reserved`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](match_sparse_expr_cpp_docs.md)

### `reset`

```
void MatchSparseExpr::SetSearchColumn(ParsedExpr *&column_expr) {
    column_expr_.reset(column_expr);
    column_expr = nullptr;
```

[↑ Back to docs](match_sparse_expr_cpp_docs.md)

### `resize`

```
    size_t opt_size = opt_params->size();
    opt_params_.resize(opt_size);
    for (size_t i = 0; i < opt_size; ++i) {
```

[↑ Back to docs](match_sparse_expr_cpp_docs.md)

### `return`

```
    const auto filter_str = filter_expr_ ? fmt::format(", WHERE {}", filter_expr_->ToString()) : "";
    return fmt::format("MATCH SPARSE ({}, [{}], {...
```

[↑ Back to docs](match_sparse_expr_cpp_docs.md)

### `rights`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](match_sparse_expr_cpp_docs.md)


## S

### `SPARSE`

```
    const auto filter_str = filter_expr_ ? fmt::format(", WHERE {}", filter_expr_->ToString()) : "";
    return fmt::format("MATCH SPARSE ({}, [{}], {...
```

[↑ Back to docs](match_sparse_expr_cpp_docs.md)

### `See`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](match_sparse_expr_cpp_docs.md)

### `SetMetricType`

```

void MatchSparseExpr::SetMetricType(char *&raw_metric_type) {
    std::string_view metric_type(raw_metric_type);
```

[↑ Back to docs](match_sparse_expr_cpp_docs.md)

### `SetMetricTypeInner`

```
    raw_metric_type = nullptr;
    SetMetricTypeInner(metric_type);
}
```

[↑ Back to docs](match_sparse_expr_cpp_docs.md)

### `SetOptParams`

```

void MatchSparseExpr::SetOptParams(size_t topn, std::vector<InitParameter *> *&opt_params) {
    topn_ = topn;
```

[↑ Back to docs](match_sparse_expr_cpp_docs.md)

### `SetOptionalFilter`

```

void MatchSparseExpr::SetOptionalFilter(ParsedExpr *&filter_expr) {
    filter_expr_.reset(filter_expr);
```

[↑ Back to docs](match_sparse_expr_cpp_docs.md)

### `SetQuerySparse`

```

void MatchSparseExpr::SetQuerySparse(ConstantExpr *&raw_sparse_expr) {
    query_sparse_expr_.reset(raw_sparse_expr);
```

[↑ Back to docs](match_sparse_expr_cpp_docs.md)

### `SetSearchColumn`

```

void MatchSparseExpr::SetSearchColumn(ParsedExpr *&column_expr) {
    column_expr_.reset(column_expr);
```

[↑ Back to docs](match_sparse_expr_cpp_docs.md)

### `SparseMetricType`

```
    if (metric_type == "ip") {
        metric_type_ = SparseMetricType::kInnerProduct;
    } else {
```

[↑ Back to docs](match_sparse_expr_cpp_docs.md)

### `search`

```
    } else {
        ParserError(fmt::format("Unrecognized search method: {}", metric_type));
        metric_type_ = SparseMetricType::kInvalid;
```

[↑ Back to docs](match_sparse_expr_cpp_docs.md)

### `size`

```

void MatchSparseExpr::SetOptParams(size_t topn, std::vector<InitParameter *> *&opt_params) {
    topn_ = topn;
```

[↑ Back to docs](match_sparse_expr_cpp_docs.md)

### `size_t`

```

void MatchSparseExpr::SetOptParams(size_t topn, std::vector<InitParameter *> *&opt_params) {
    topn_ = topn;
```

[↑ Back to docs](match_sparse_expr_cpp_docs.md)

### `software`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](match_sparse_expr_cpp_docs.md)

### `specific`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](match_sparse_expr_cpp_docs.md)

### `std`

```
void MatchSparseExpr::SetMetricType(char *&raw_metric_type) {
    std::string_view metric_type(raw_metric_type);
    std::unique_ptr<char[], decltype(...
```

[↑ Back to docs](match_sparse_expr_cpp_docs.md)

### `str`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](match_sparse_expr_cpp_docs.md)

### `string`

```
void MatchSparseExpr::SetMetricType(char *&raw_metric_type) {
    std::string_view metric_type(raw_metric_type);
    std::unique_ptr<char[], decltype(...
```

[↑ Back to docs](match_sparse_expr_cpp_docs.md)

### `string_view`

```
void MatchSparseExpr::SetMetricType(char *&raw_metric_type) {
    std::string_view metric_type(raw_metric_type);
    std::unique_ptr<char[], decltype(...
```

[↑ Back to docs](match_sparse_expr_cpp_docs.md)

### `stringstream`

```

    std::stringstream ss;
    size_t opt_num = opt_params_.size();
```

[↑ Back to docs](match_sparse_expr_cpp_docs.md)

### `switch`

```
std::string MatchSparseExpr::MetricTypeToString(SparseMetricType metric) {
    switch (metric) {
        case SparseMetricType::kInnerProduct:
```

[↑ Back to docs](match_sparse_expr_cpp_docs.md)


## T

### `ToString`

```

std::string MatchSparseExpr::ToString() const {
    std::string column_str = column_expr_->ToString();
```

[↑ Back to docs](match_sparse_expr_cpp_docs.md)

### `TrySortSparseVec`

```
    query_sparse_expr_.reset(raw_sparse_expr);
    query_sparse_expr_->TrySortSparseVec(nullptr);
    raw_sparse_expr = nullptr;
```

[↑ Back to docs](match_sparse_expr_cpp_docs.md)

### `the`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](match_sparse_expr_cpp_docs.md)

### `third_party`

```
#define PARESER_USE_THIRD_PARTY_MODULE 1
import third_party;
#endif
```

[↑ Back to docs](match_sparse_expr_cpp_docs.md)

### `this`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](match_sparse_expr_cpp_docs.md)

### `topn`

```

void MatchSparseExpr::SetOptParams(size_t topn, std::vector<InitParameter *> *&opt_params) {
    topn_ = topn;
```

[↑ Back to docs](match_sparse_expr_cpp_docs.md)

### `topn_`

```
void MatchSparseExpr::SetOptParams(size_t topn, std::vector<InitParameter *> *&opt_params) {
    topn_ = topn;

```

[↑ Back to docs](match_sparse_expr_cpp_docs.md)

### `type`

```
#include "match_sparse_expr.h"
#include "type/internal_types.h"

```

[↑ Back to docs](match_sparse_expr_cpp_docs.md)


## U

### `Unless`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](match_sparse_expr_cpp_docs.md)

### `Unrecognized`

```
    } else {
        ParserError(fmt::format("Unrecognized search method: {}", metric_type));
        metric_type_ = SparseMetricType::kInvalid;
```

[↑ Back to docs](match_sparse_expr_cpp_docs.md)

### `under`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](match_sparse_expr_cpp_docs.md)

### `unique_ptr`

```
    std::string_view metric_type(raw_metric_type);
    std::unique_ptr<char[], decltype([](char *p) { std::free(p); })> raw_metric_type_ptr(raw_metric...
```

[↑ Back to docs](match_sparse_expr_cpp_docs.md)

### `use`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](match_sparse_expr_cpp_docs.md)


## V

### `Version`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](match_sparse_expr_cpp_docs.md)

### `vector`

```

void MatchSparseExpr::SetOptParams(size_t topn, std::vector<InitParameter *> *&opt_params) {
    topn_ = topn;
```

[↑ Back to docs](match_sparse_expr_cpp_docs.md)

### `void`

```

void MatchSparseExpr::SetSearchColumn(ParsedExpr *&column_expr) {
    column_expr_.reset(column_expr);
```

[↑ Back to docs](match_sparse_expr_cpp_docs.md)


## W

### `WARRANTIES`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](match_sparse_expr_cpp_docs.md)

### `WHERE`

```
    std::string opt_str = std::move(ss).str();
    const auto filter_str = filter_expr_ ? fmt::format(", WHERE {}", filter_expr_->ToString()) : "";
  ...
```

[↑ Back to docs](match_sparse_expr_cpp_docs.md)

### `WITH`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](match_sparse_expr_cpp_docs.md)

### `WITHOUT`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](match_sparse_expr_cpp_docs.md)

### `with`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](match_sparse_expr_cpp_docs.md)

### `writing`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](match_sparse_expr_cpp_docs.md)

### `www`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](match_sparse_expr_cpp_docs.md)


## Y

### `You`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](match_sparse_expr_cpp_docs.md)

### `you`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](match_sparse_expr_cpp_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
