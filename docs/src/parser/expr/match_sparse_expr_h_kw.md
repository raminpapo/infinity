# Keywords Index: match_sparse_expr.h

**Source:** `src/parser/expr/match_sparse_expr.h`
**Total Keywords:** 126

---


## A

### `ANY`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](match_sparse_expr_h_docs.md)

### `All`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](match_sparse_expr_h_docs.md)

### `Apache`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](match_sparse_expr_h_docs.md)

### `agreed`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](match_sparse_expr_h_docs.md)

### `and`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](match_sparse_expr_h_docs.md)

### `apache`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](match_sparse_expr_h_docs.md)

### `applicable`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](match_sparse_expr_h_docs.md)


## B

### `BASIS`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](match_sparse_expr_h_docs.md)

### `bool`

```
public:
    explicit MatchSparseExpr(bool own_memory = true) : ParsedExpr(ParsedExprType::kMatchSparse), own_memory_(own_memory) {}

```

[↑ Back to docs](match_sparse_expr_h_docs.md)


## C

### `CONDITIONS`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](match_sparse_expr_h_docs.md)

### `ConstantExpr`

```

    void SetQuerySparse(ConstantExpr *&raw_sparse_expr);

```

[↑ Back to docs](match_sparse_expr_h_docs.md)

### `Copyright`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](match_sparse_expr_h_docs.md)

### `char`

```

    void SetMetricType(char *&raw_metric_type);

```

[↑ Back to docs](match_sparse_expr_h_docs.md)

### `class`

```

enum class SparseMetricType : uint8_t {
    kInnerProduct,
```

[↑ Back to docs](match_sparse_expr_h_docs.md)

### `column_expr`

```

    void SetSearchColumn(ParsedExpr *&column_expr);

```

[↑ Back to docs](match_sparse_expr_h_docs.md)

### `column_expr_`

```
    const bool own_memory_;
    std::unique_ptr<ParsedExpr> column_expr_;

```

[↑ Back to docs](match_sparse_expr_h_docs.md)

### `compliance`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](match_sparse_expr_h_docs.md)

### `const`

```

#include "constant_expr.h"
#include "parsed_expr.h"
```

[↑ Back to docs](match_sparse_expr_h_docs.md)

### `constant_expr`

```

#include "constant_expr.h"
#include "parsed_expr.h"
```

[↑ Back to docs](match_sparse_expr_h_docs.md)

### `copy`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](match_sparse_expr_h_docs.md)


## D

### `DEFAULT_MATCH_SPARSE_TOP_N`

```
    size_t query_n_ = 1; // TODO: support multiple queries
    size_t topn_{DEFAULT_MATCH_SPARSE_TOP_N};

```

[↑ Back to docs](match_sparse_expr_h_docs.md)

### `distributed`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](match_sparse_expr_h_docs.md)


## E

### `either`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](match_sparse_expr_h_docs.md)

### `enum`

```

enum class SparseMetricType : uint8_t {
    kInnerProduct,
```

[↑ Back to docs](match_sparse_expr_h_docs.md)

### `except`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](match_sparse_expr_h_docs.md)

### `explicit`

```
public:
    explicit MatchSparseExpr(bool own_memory = true) : ParsedExpr(ParsedExprType::kMatchSparse), own_memory_(own_memory) {}

```

[↑ Back to docs](match_sparse_expr_h_docs.md)

### `express`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](match_sparse_expr_h_docs.md)


## F

### `false`

```

    bool ignore_index_{false};
    std::string index_name_;
```

[↑ Back to docs](match_sparse_expr_h_docs.md)

### `file`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](match_sparse_expr_h_docs.md)

### `filter_expr`

```

    void SetOptionalFilter(ParsedExpr *&filter_expr);

```

[↑ Back to docs](match_sparse_expr_h_docs.md)

### `filter_expr_`

```

    std::unique_ptr<ParsedExpr> filter_expr_;
};
```

[↑ Back to docs](match_sparse_expr_h_docs.md)

### `final`

```

class MatchSparseExpr final : public ParsedExpr {
public:
```

[↑ Back to docs](match_sparse_expr_h_docs.md)

### `for`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](match_sparse_expr_h_docs.md)


## G

### `governing`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](match_sparse_expr_h_docs.md)


## H

### `https`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](match_sparse_expr_h_docs.md)


## I

### `Inc`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](match_sparse_expr_h_docs.md)

### `InfiniFlow`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](match_sparse_expr_h_docs.md)

### `InitParameter`

```

    void SetOptParams(size_t topn, std::vector<InitParameter *> *&opt_params);

```

[↑ Back to docs](match_sparse_expr_h_docs.md)

### `ignore_index_`

```

    bool ignore_index_{false};
    std::string index_name_;
```

[↑ Back to docs](match_sparse_expr_h_docs.md)

### `implied`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](match_sparse_expr_h_docs.md)

### `include`

```

#include "constant_expr.h"
#include "parsed_expr.h"
```

[↑ Back to docs](match_sparse_expr_h_docs.md)

### `index_name_`

```
    bool ignore_index_{false};
    std::string index_name_;

```

[↑ Back to docs](match_sparse_expr_h_docs.md)

### `infinity`

```

namespace infinity {

```

[↑ Back to docs](match_sparse_expr_h_docs.md)


## K

### `KIND`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](match_sparse_expr_h_docs.md)


## L

### `LICENSE`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](match_sparse_expr_h_docs.md)

### `License`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](match_sparse_expr_h_docs.md)

### `Licensed`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](match_sparse_expr_h_docs.md)

### `language`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](match_sparse_expr_h_docs.md)

### `law`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](match_sparse_expr_h_docs.md)

### `licenses`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](match_sparse_expr_h_docs.md)

### `limitations`

```
// See the License for the specific language governing permissions and
// limitations under the License.

```

[↑ Back to docs](match_sparse_expr_h_docs.md)


## M

### `MatchSparseExpr`

```

class MatchSparseExpr final : public ParsedExpr {
public:
```

[↑ Back to docs](match_sparse_expr_h_docs.md)

### `MetricTypeToString`

```

    static std::string MetricTypeToString(SparseMetricType metric);

```

[↑ Back to docs](match_sparse_expr_h_docs.md)

### `may`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](match_sparse_expr_h_docs.md)

### `metric`

```

    void SetMetricType(char *&raw_metric_type);

```

[↑ Back to docs](match_sparse_expr_h_docs.md)

### `metric_type`

```

    void SetMetricType(char *&raw_metric_type);

```

[↑ Back to docs](match_sparse_expr_h_docs.md)

### `metric_type_`

```

    SparseMetricType metric_type_;
    size_t query_n_ = 1; // TODO: support multiple queries
```

[↑ Back to docs](match_sparse_expr_h_docs.md)

### `multiple`

```
    SparseMetricType metric_type_;
    size_t query_n_ = 1; // TODO: support multiple queries
    size_t topn_{DEFAULT_MATCH_SPARSE_TOP_N};
```

[↑ Back to docs](match_sparse_expr_h_docs.md)


## N

### `namespace`

```

namespace infinity {

```

[↑ Back to docs](match_sparse_expr_h_docs.md)

### `nnz_`

```
    std::unique_ptr<ConstantExpr> query_sparse_expr_{};
    uint32_t nnz_ = 0;

```

[↑ Back to docs](match_sparse_expr_h_docs.md)

### `nodiscard`

```

    [[nodiscard]] std::string ToString() const override;

```

[↑ Back to docs](match_sparse_expr_h_docs.md)

### `not`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](match_sparse_expr_h_docs.md)


## O

### `obtain`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](match_sparse_expr_h_docs.md)

### `once`

```

#pragma once

```

[↑ Back to docs](match_sparse_expr_h_docs.md)

### `opt_params`

```

    void SetOptParams(size_t topn, std::vector<InitParameter *> *&opt_params);

```

[↑ Back to docs](match_sparse_expr_h_docs.md)

### `opt_params_`

```

    std::vector<std::unique_ptr<InitParameter>> opt_params_{};

```

[↑ Back to docs](match_sparse_expr_h_docs.md)

### `org`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](match_sparse_expr_h_docs.md)

### `override`

```

    [[nodiscard]] std::string ToString() const override;

```

[↑ Back to docs](match_sparse_expr_h_docs.md)

### `own_memory`

```
public:
    explicit MatchSparseExpr(bool own_memory = true) : ParsedExpr(ParsedExprType::kMatchSparse), own_memory_(own_memory) {}

```

[↑ Back to docs](match_sparse_expr_h_docs.md)

### `own_memory_`

```
public:
    explicit MatchSparseExpr(bool own_memory = true) : ParsedExpr(ParsedExprType::kMatchSparse), own_memory_(own_memory) {}

```

[↑ Back to docs](match_sparse_expr_h_docs.md)


## P

### `ParsedExpr`

```

class MatchSparseExpr final : public ParsedExpr {
public:
```

[↑ Back to docs](match_sparse_expr_h_docs.md)

### `ParsedExprType`

```
public:
    explicit MatchSparseExpr(bool own_memory = true) : ParsedExpr(ParsedExprType::kMatchSparse), own_memory_(own_memory) {}

```

[↑ Back to docs](match_sparse_expr_h_docs.md)

### `parsed_expr`

```
#include "constant_expr.h"
#include "parsed_expr.h"
#include "statement/statement_common.h"
```

[↑ Back to docs](match_sparse_expr_h_docs.md)

### `permissions`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](match_sparse_expr_h_docs.md)

### `pragma`

```

#pragma once

```

[↑ Back to docs](match_sparse_expr_h_docs.md)

### `private`

```

private:
    void SetMetricTypeInner(std::string_view metric_type);
```

[↑ Back to docs](match_sparse_expr_h_docs.md)

### `public`

```

class MatchSparseExpr final : public ParsedExpr {
public:
```

[↑ Back to docs](match_sparse_expr_h_docs.md)


## Q

### `queries`

```
    SparseMetricType metric_type_;
    size_t query_n_ = 1; // TODO: support multiple queries
    size_t topn_{DEFAULT_MATCH_SPARSE_TOP_N};
```

[↑ Back to docs](match_sparse_expr_h_docs.md)

### `query_n_`

```
    SparseMetricType metric_type_;
    size_t query_n_ = 1; // TODO: support multiple queries
    size_t topn_{DEFAULT_MATCH_SPARSE_TOP_N};
```

[↑ Back to docs](match_sparse_expr_h_docs.md)

### `query_sparse_expr_`

```

    std::unique_ptr<ConstantExpr> query_sparse_expr_{};
    uint32_t nnz_ = 0;
```

[↑ Back to docs](match_sparse_expr_h_docs.md)


## R

### `raw_metric_type`

```

    void SetMetricType(char *&raw_metric_type);

```

[↑ Back to docs](match_sparse_expr_h_docs.md)

### `raw_sparse_expr`

```

    void SetQuerySparse(ConstantExpr *&raw_sparse_expr);

```

[↑ Back to docs](match_sparse_expr_h_docs.md)

### `required`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](match_sparse_expr_h_docs.md)

### `reserved`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](match_sparse_expr_h_docs.md)

### `rights`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](match_sparse_expr_h_docs.md)


## S

### `See`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](match_sparse_expr_h_docs.md)

### `SetMetricType`

```

    void SetMetricType(char *&raw_metric_type);

```

[↑ Back to docs](match_sparse_expr_h_docs.md)

### `SetMetricTypeInner`

```
private:
    void SetMetricTypeInner(std::string_view metric_type);

```

[↑ Back to docs](match_sparse_expr_h_docs.md)

### `SetOptParams`

```

    void SetOptParams(size_t topn, std::vector<InitParameter *> *&opt_params);

```

[↑ Back to docs](match_sparse_expr_h_docs.md)

### `SetOptionalFilter`

```

    void SetOptionalFilter(ParsedExpr *&filter_expr);

```

[↑ Back to docs](match_sparse_expr_h_docs.md)

### `SetQuerySparse`

```

    void SetQuerySparse(ConstantExpr *&raw_sparse_expr);

```

[↑ Back to docs](match_sparse_expr_h_docs.md)

### `SetSearchColumn`

```

    void SetSearchColumn(ParsedExpr *&column_expr);

```

[↑ Back to docs](match_sparse_expr_h_docs.md)

### `SparseMetricType`

```

enum class SparseMetricType : uint8_t {
    kInnerProduct,
```

[↑ Back to docs](match_sparse_expr_h_docs.md)

### `size_t`

```

    void SetOptParams(size_t topn, std::vector<InitParameter *> *&opt_params);

```

[↑ Back to docs](match_sparse_expr_h_docs.md)

### `software`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](match_sparse_expr_h_docs.md)

### `specific`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](match_sparse_expr_h_docs.md)

### `statement`

```
#include "parsed_expr.h"
#include "statement/statement_common.h"

```

[↑ Back to docs](match_sparse_expr_h_docs.md)

### `statement_common`

```
#include "parsed_expr.h"
#include "statement/statement_common.h"

```

[↑ Back to docs](match_sparse_expr_h_docs.md)

### `static`

```

    static std::string MetricTypeToString(SparseMetricType metric);

```

[↑ Back to docs](match_sparse_expr_h_docs.md)

### `std`

```

    void SetMetricType(const std::string &metric_type);

```

[↑ Back to docs](match_sparse_expr_h_docs.md)

### `string`

```

    void SetMetricType(const std::string &metric_type);

```

[↑ Back to docs](match_sparse_expr_h_docs.md)

### `string_view`

```
private:
    void SetMetricTypeInner(std::string_view metric_type);

```

[↑ Back to docs](match_sparse_expr_h_docs.md)

### `support`

```
    SparseMetricType metric_type_;
    size_t query_n_ = 1; // TODO: support multiple queries
    size_t topn_{DEFAULT_MATCH_SPARSE_TOP_N};
```

[↑ Back to docs](match_sparse_expr_h_docs.md)


## T

### `TODO`

```
    SparseMetricType metric_type_;
    size_t query_n_ = 1; // TODO: support multiple queries
    size_t topn_{DEFAULT_MATCH_SPARSE_TOP_N};
```

[↑ Back to docs](match_sparse_expr_h_docs.md)

### `ToString`

```

    static std::string MetricTypeToString(SparseMetricType metric);

```

[↑ Back to docs](match_sparse_expr_h_docs.md)

### `the`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](match_sparse_expr_h_docs.md)

### `this`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](match_sparse_expr_h_docs.md)

### `topn`

```

    void SetOptParams(size_t topn, std::vector<InitParameter *> *&opt_params);

```

[↑ Back to docs](match_sparse_expr_h_docs.md)

### `topn_`

```
    size_t query_n_ = 1; // TODO: support multiple queries
    size_t topn_{DEFAULT_MATCH_SPARSE_TOP_N};

```

[↑ Back to docs](match_sparse_expr_h_docs.md)

### `true`

```
public:
    explicit MatchSparseExpr(bool own_memory = true) : ParsedExpr(ParsedExprType::kMatchSparse), own_memory_(own_memory) {}

```

[↑ Back to docs](match_sparse_expr_h_docs.md)


## U

### `Unless`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](match_sparse_expr_h_docs.md)

### `uint32_t`

```
    std::unique_ptr<ConstantExpr> query_sparse_expr_{};
    uint32_t nnz_ = 0;

```

[↑ Back to docs](match_sparse_expr_h_docs.md)

### `uint8_t`

```

enum class SparseMetricType : uint8_t {
    kInnerProduct,
```

[↑ Back to docs](match_sparse_expr_h_docs.md)

### `under`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](match_sparse_expr_h_docs.md)

### `unique_ptr`

```
    const bool own_memory_;
    std::unique_ptr<ParsedExpr> column_expr_;

```

[↑ Back to docs](match_sparse_expr_h_docs.md)

### `use`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](match_sparse_expr_h_docs.md)


## V

### `Version`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](match_sparse_expr_h_docs.md)

### `vector`

```

    void SetOptParams(size_t topn, std::vector<InitParameter *> *&opt_params);

```

[↑ Back to docs](match_sparse_expr_h_docs.md)

### `void`

```

    void SetSearchColumn(ParsedExpr *&column_expr);

```

[↑ Back to docs](match_sparse_expr_h_docs.md)


## W

### `WARRANTIES`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](match_sparse_expr_h_docs.md)

### `WITHOUT`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](match_sparse_expr_h_docs.md)

### `with`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](match_sparse_expr_h_docs.md)

### `writing`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](match_sparse_expr_h_docs.md)

### `www`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](match_sparse_expr_h_docs.md)


## Y

### `You`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](match_sparse_expr_h_docs.md)

### `you`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](match_sparse_expr_h_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
