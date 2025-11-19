# Keywords Index: expression_binder.cppm

**Source:** `src/planner/expression_binder.cppm`
**Total Keywords:** 165

---


## A

### `ANY`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](expression_binder_cppm_docs.md)

### `All`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](expression_binder_cppm_docs.md)

### `Apache`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](expression_binder_cppm_docs.md)

### `agreed`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](expression_binder_cppm_docs.md)

### `also`

```

    // Bind column reference expression also include correlated column reference.
    virtual std::shared_ptr<BaseExpression> BuildColExpr(const Colu...
```

[↑ Back to docs](expression_binder_cppm_docs.md)

### `and`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](expression_binder_cppm_docs.md)

### `apache`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](expression_binder_cppm_docs.md)

### `applicable`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](expression_binder_cppm_docs.md)


## B

### `BASIS`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](expression_binder_cppm_docs.md)

### `BaseExpression`

```
struct ExprBindResult {
    std::shared_ptr<BaseExpression> bound_expression_ptr_{};
    std::string err_msg_{};
```

[↑ Back to docs](expression_binder_cppm_docs.md)

### `BetweenExpr`

```

    virtual std::shared_ptr<BaseExpression> BuildBetweenExpr(const BetweenExpr &expr, BindContext *bind_context_ptr, i64 depth, bool root);

```

[↑ Back to docs](expression_binder_cppm_docs.md)

### `Bind`

```

struct ExprBindResult {
    std::shared_ptr<BaseExpression> bound_expression_ptr_{};
```

[↑ Back to docs](expression_binder_cppm_docs.md)

### `BindContext`

```

    std::shared_ptr<BaseExpression> Bind(const ParsedExpr &expr, BindContext *bind_context_ptr, i64 depth, bool root);

```

[↑ Back to docs](expression_binder_cppm_docs.md)

### `BuildBetweenExpr`

```

    virtual std::shared_ptr<BaseExpression> BuildBetweenExpr(const BetweenExpr &expr, BindContext *bind_context_ptr, i64 depth, bool root);

```

[↑ Back to docs](expression_binder_cppm_docs.md)

### `BuildCaseExpr`

```

    virtual std::shared_ptr<BaseExpression> BuildCaseExpr(const CaseExpr &expr, BindContext *bind_context_ptr, i64 depth, bool root);

```

[↑ Back to docs](expression_binder_cppm_docs.md)

### `BuildCastExpr`

```

    virtual std::shared_ptr<BaseExpression> BuildCastExpr(const CastExpr &expr, BindContext *bind_context_ptr, i64 depth, bool root);

```

[↑ Back to docs](expression_binder_cppm_docs.md)

### `BuildColExpr`

```
    // Bind column reference expression also include correlated column reference.
    virtual std::shared_ptr<BaseExpression> BuildColExpr(const Colum...
```

[↑ Back to docs](expression_binder_cppm_docs.md)

### `BuildExpression`

```
    // Bind expression entry
    virtual std::shared_ptr<BaseExpression> BuildExpression(const ParsedExpr &expr, BindContext *bind_context_ptr, i64 de...
```

[↑ Back to docs](expression_binder_cppm_docs.md)

### `BuildFuncExpr`

```

    virtual std::shared_ptr<BaseExpression> BuildFuncExpr(const FunctionExpr &expr, BindContext *bind_context_ptr, i64 depth, bool root);

```

[↑ Back to docs](expression_binder_cppm_docs.md)

### `BuildInExpr`

```

    virtual std::shared_ptr<BaseExpression> BuildInExpr(const InExpr &expr, BindContext *bind_context_ptr, i64 depth, bool root);

```

[↑ Back to docs](expression_binder_cppm_docs.md)

### `BuildKnnExpr`

```

    virtual std::shared_ptr<BaseExpression> BuildKnnExpr(const KnnExpr &expr, BindContext *bind_context_ptr, i64 depth, bool root);

```

[↑ Back to docs](expression_binder_cppm_docs.md)

### `BuildMatchSparseExpr`

```

    virtual std::shared_ptr<BaseExpression> BuildMatchSparseExpr(MatchSparseExpr &&expr, BindContext *bind_context_ptr, i64 depth, bool root);

```

[↑ Back to docs](expression_binder_cppm_docs.md)

### `BuildMatchTensorExpr`

```

    virtual std::shared_ptr<BaseExpression> BuildMatchTensorExpr(const MatchTensorExpr &expr, BindContext *bind_context_ptr, i64 depth, bool root);

```

[↑ Back to docs](expression_binder_cppm_docs.md)

### `BuildMatchTextExpr`

```

    virtual std::shared_ptr<BaseExpression> BuildMatchTextExpr(const MatchExpr &expr, BindContext *bind_context_ptr, i64 depth, bool root);

```

[↑ Back to docs](expression_binder_cppm_docs.md)

### `BuildSearchExpr`

```

    virtual std::shared_ptr<BaseExpression> BuildSearchExpr(const SearchExpr &expr, BindContext *bind_context_ptr, i64 depth, bool root);

```

[↑ Back to docs](expression_binder_cppm_docs.md)

### `BuildSubquery`

```
    virtual std::shared_ptr<SubqueryExpression>
    BuildSubquery(const SubqueryExpr &expr, BindContext *bind_context_ptr, SubqueryType subquery_type,...
```

[↑ Back to docs](expression_binder_cppm_docs.md)

### `BuildUnnestExpr`

```

    virtual std::shared_ptr<BaseExpression> BuildUnnestExpr(const FunctionExpr &expr, BindContext *bind_context_ptr, i64 depth, bool root);

```

[↑ Back to docs](expression_binder_cppm_docs.md)

### `BuildValueExpr`

```

    virtual std::shared_ptr<BaseExpression> BuildValueExpr(const ConstantExpr &expr, BindContext *bind_context_ptr, i64 depth, bool root);

```

[↑ Back to docs](expression_binder_cppm_docs.md)

### `BuildWindow`

```
    //    virtual std::shared_ptr<BaseExpression>
    //    BuildWindow(const hsql::Expr &expr, const std::shared_ptr<BindContext>& bind_context_ptr);...
```

[↑ Back to docs](expression_binder_cppm_docs.md)

### `base_expression`

```
import :bind_context;
import :base_expression;
import :subquery_expression;
```

[↑ Back to docs](expression_binder_cppm_docs.md)

### `between_expr`

```
import constant_expr;
import between_expr;
import function_expr;
```

[↑ Back to docs](expression_binder_cppm_docs.md)

### `bind_context`

```
import :function;
import :bind_context;
import :base_expression;
```

[↑ Back to docs](expression_binder_cppm_docs.md)

### `bind_context_ptr`

```

    std::shared_ptr<BaseExpression> Bind(const ParsedExpr &expr, BindContext *bind_context_ptr, i64 depth, bool root);

```

[↑ Back to docs](expression_binder_cppm_docs.md)

### `bool`

```

    inline bool IsOk() { return err_msg_.empty(); }
};
```

[↑ Back to docs](expression_binder_cppm_docs.md)

### `bound_expression_ptr_`

```
struct ExprBindResult {
    std::shared_ptr<BaseExpression> bound_expression_ptr_{};
    std::string err_msg_{};
```

[↑ Back to docs](expression_binder_cppm_docs.md)


## C

### `CONDITIONS`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](expression_binder_cppm_docs.md)

### `CaseExpr`

```

    virtual std::shared_ptr<BaseExpression> BuildCaseExpr(const CaseExpr &expr, BindContext *bind_context_ptr, i64 depth, bool root);

```

[↑ Back to docs](expression_binder_cppm_docs.md)

### `CastExpr`

```

    virtual std::shared_ptr<BaseExpression> BuildCastExpr(const CastExpr &expr, BindContext *bind_context_ptr, i64 depth, bool root);

```

[↑ Back to docs](expression_binder_cppm_docs.md)

### `CheckFuncType`

```

    virtual void CheckFuncType(FunctionType) const {}

```

[↑ Back to docs](expression_binder_cppm_docs.md)

### `ColumnExpr`

```
    // Bind column reference expression also include correlated column reference.
    virtual std::shared_ptr<BaseExpression> BuildColExpr(const Colum...
```

[↑ Back to docs](expression_binder_cppm_docs.md)

### `ConstantExpr`

```

    virtual std::shared_ptr<BaseExpression> BuildValueExpr(const ConstantExpr &expr, BindContext *bind_context_ptr, i64 depth, bool root);

```

[↑ Back to docs](expression_binder_cppm_docs.md)

### `Copyright`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](expression_binder_cppm_docs.md)

### `case_expr`

```
import function_expr;
import case_expr;
import in_expr;
```

[↑ Back to docs](expression_binder_cppm_docs.md)

### `cast_expr`

```
import subquery_expr;
import cast_expr;

```

[↑ Back to docs](expression_binder_cppm_docs.md)

### `class`

```

export class ExpressionBinder {
public:
```

[↑ Back to docs](expression_binder_cppm_docs.md)

### `column`

```
import parsed_expr;
import column_expr;
import constant_expr;
```

[↑ Back to docs](expression_binder_cppm_docs.md)

### `column_expr`

```
import parsed_expr;
import column_expr;
import constant_expr;
```

[↑ Back to docs](expression_binder_cppm_docs.md)

### `compliance`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](expression_binder_cppm_docs.md)

### `const`

```
import column_expr;
import constant_expr;
import between_expr;
```

[↑ Back to docs](expression_binder_cppm_docs.md)

### `constant_expr`

```
import column_expr;
import constant_expr;
import between_expr;
```

[↑ Back to docs](expression_binder_cppm_docs.md)

### `copy`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](expression_binder_cppm_docs.md)

### `correlated`

```

    // Bind column reference expression also include correlated column reference.
    virtual std::shared_ptr<BaseExpression> BuildColExpr(const Colu...
```

[↑ Back to docs](expression_binder_cppm_docs.md)


## D

### `default`

```

    virtual ~ExpressionBinder() = default;

```

[↑ Back to docs](expression_binder_cppm_docs.md)

### `depth`

```

    std::shared_ptr<BaseExpression> Bind(const ParsedExpr &expr, BindContext *bind_context_ptr, i64 depth, bool root);

```

[↑ Back to docs](expression_binder_cppm_docs.md)

### `distributed`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](expression_binder_cppm_docs.md)


## E

### `Expr`

```

struct ExprBindResult {
    std::shared_ptr<BaseExpression> bound_expression_ptr_{};
```

[↑ Back to docs](expression_binder_cppm_docs.md)

### `ExprBindResult`

```

struct ExprBindResult {
    std::shared_ptr<BaseExpression> bound_expression_ptr_{};
```

[↑ Back to docs](expression_binder_cppm_docs.md)

### `ExpressionBinder`

```

export class ExpressionBinder {
public:
```

[↑ Back to docs](expression_binder_cppm_docs.md)

### `either`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](expression_binder_cppm_docs.md)

### `empty`

```

    inline bool IsOk() { return err_msg_.empty(); }
};
```

[↑ Back to docs](expression_binder_cppm_docs.md)

### `entry`

```

    // Bind expression entry
    virtual std::shared_ptr<BaseExpression> BuildExpression(const ParsedExpr &expr, BindContext *bind_context_ptr, i64 d...
```

[↑ Back to docs](expression_binder_cppm_docs.md)

### `err_msg_`

```
    std::shared_ptr<BaseExpression> bound_expression_ptr_{};
    std::string err_msg_{};

```

[↑ Back to docs](expression_binder_cppm_docs.md)

### `except`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](expression_binder_cppm_docs.md)

### `explicit`

```
public:
    explicit ExpressionBinder(QueryContext *query_context) : query_context_(query_context) {}

```

[↑ Back to docs](expression_binder_cppm_docs.md)

### `export`

```

export module infinity_core:expression_binder;

```

[↑ Back to docs](expression_binder_cppm_docs.md)

### `expr`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](expression_binder_cppm_docs.md)

### `express`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](expression_binder_cppm_docs.md)

### `expression`

```

export module infinity_core:expression_binder;

```

[↑ Back to docs](expression_binder_cppm_docs.md)

### `expression_binder`

```

export module infinity_core:expression_binder;

```

[↑ Back to docs](expression_binder_cppm_docs.md)


## F

### `FunctionExpr`

```

    virtual std::shared_ptr<BaseExpression> BuildFuncExpr(const FunctionExpr &expr, BindContext *bind_context_ptr, i64 depth, bool root);

```

[↑ Back to docs](expression_binder_cppm_docs.md)

### `FunctionType`

```

    virtual void CheckFuncType(FunctionType) const {}

```

[↑ Back to docs](expression_binder_cppm_docs.md)

### `file`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](expression_binder_cppm_docs.md)

### `for`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](expression_binder_cppm_docs.md)

### `function`

```

import :function;
import :bind_context;
```

[↑ Back to docs](expression_binder_cppm_docs.md)

### `function_expr`

```
import between_expr;
import function_expr;
import case_expr;
```

[↑ Back to docs](expression_binder_cppm_docs.md)

### `function_name`

```

    static bool IsUnnestedFunction(const std::string &function_name);

```

[↑ Back to docs](expression_binder_cppm_docs.md)


## G

### `governing`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](expression_binder_cppm_docs.md)


## H

### `hsql`

```
    //    virtual std::shared_ptr<BaseExpression>
    //    BuildWindow(const hsql::Expr &expr, const std::shared_ptr<BindContext>& bind_context_ptr);...
```

[↑ Back to docs](expression_binder_cppm_docs.md)

### `https`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](expression_binder_cppm_docs.md)


## I

### `InExpr`

```

    virtual std::shared_ptr<BaseExpression> BuildInExpr(const InExpr &expr, BindContext *bind_context_ptr, i64 depth, bool root);

```

[↑ Back to docs](expression_binder_cppm_docs.md)

### `Inc`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](expression_binder_cppm_docs.md)

### `InfiniFlow`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](expression_binder_cppm_docs.md)

### `IsOk`

```

    inline bool IsOk() { return err_msg_.empty(); }
};
```

[↑ Back to docs](expression_binder_cppm_docs.md)

### `IsUnnestedFunction`

```

    static bool IsUnnestedFunction(const std::string &function_name);

```

[↑ Back to docs](expression_binder_cppm_docs.md)

### `i64`

```

    std::shared_ptr<BaseExpression> Bind(const ParsedExpr &expr, BindContext *bind_context_ptr, i64 depth, bool root);

```

[↑ Back to docs](expression_binder_cppm_docs.md)

### `implied`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](expression_binder_cppm_docs.md)

### `import`

```

import :function;
import :bind_context;
```

[↑ Back to docs](expression_binder_cppm_docs.md)

### `in_expr`

```
import case_expr;
import in_expr;
import knn_expr;
```

[↑ Back to docs](expression_binder_cppm_docs.md)

### `include`

```

    // Bind column reference expression also include correlated column reference.
    virtual std::shared_ptr<BaseExpression> BuildColExpr(const Colu...
```

[↑ Back to docs](expression_binder_cppm_docs.md)

### `infinity`

```

export module infinity_core:expression_binder;

```

[↑ Back to docs](expression_binder_cppm_docs.md)

### `infinity_core`

```

export module infinity_core:expression_binder;

```

[↑ Back to docs](expression_binder_cppm_docs.md)

### `inline`

```

    inline bool IsOk() { return err_msg_.empty(); }
};
```

[↑ Back to docs](expression_binder_cppm_docs.md)


## K

### `KIND`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](expression_binder_cppm_docs.md)

### `KnnExpr`

```

    virtual std::shared_ptr<BaseExpression> BuildKnnExpr(const KnnExpr &expr, BindContext *bind_context_ptr, i64 depth, bool root);

```

[↑ Back to docs](expression_binder_cppm_docs.md)

### `knn_expr`

```
import in_expr;
import knn_expr;
import match_expr;
```

[↑ Back to docs](expression_binder_cppm_docs.md)


## L

### `LICENSE`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](expression_binder_cppm_docs.md)

### `License`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](expression_binder_cppm_docs.md)

### `Licensed`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](expression_binder_cppm_docs.md)

### `language`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](expression_binder_cppm_docs.md)

### `law`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](expression_binder_cppm_docs.md)

### `licenses`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](expression_binder_cppm_docs.md)

### `limitations`

```
// See the License for the specific language governing permissions and
// limitations under the License.

```

[↑ Back to docs](expression_binder_cppm_docs.md)


## M

### `MatchExpr`

```

    virtual std::shared_ptr<BaseExpression> BuildMatchTextExpr(const MatchExpr &expr, BindContext *bind_context_ptr, i64 depth, bool root);

```

[↑ Back to docs](expression_binder_cppm_docs.md)

### `MatchSparseExpr`

```

    virtual std::shared_ptr<BaseExpression> BuildMatchSparseExpr(MatchSparseExpr &&expr, BindContext *bind_context_ptr, i64 depth, bool root);

```

[↑ Back to docs](expression_binder_cppm_docs.md)

### `MatchTensorExpr`

```

    virtual std::shared_ptr<BaseExpression> BuildMatchTensorExpr(const MatchTensorExpr &expr, BindContext *bind_context_ptr, i64 depth, bool root);

```

[↑ Back to docs](expression_binder_cppm_docs.md)

### `match_expr`

```
import knn_expr;
import match_expr;
import match_tensor_expr;
```

[↑ Back to docs](expression_binder_cppm_docs.md)

### `match_sparse_expr`

```
import match_tensor_expr;
import match_sparse_expr;
import search_expr;
```

[↑ Back to docs](expression_binder_cppm_docs.md)

### `match_tensor_expr`

```
import match_expr;
import match_tensor_expr;
import match_sparse_expr;
```

[↑ Back to docs](expression_binder_cppm_docs.md)

### `may`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](expression_binder_cppm_docs.md)

### `module`

```

export module infinity_core:expression_binder;

```

[↑ Back to docs](expression_binder_cppm_docs.md)


## N

### `namespace`

```

namespace infinity {

```

[↑ Back to docs](expression_binder_cppm_docs.md)

### `not`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](expression_binder_cppm_docs.md)


## O

### `obtain`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](expression_binder_cppm_docs.md)

### `optional`

```
protected:
    std::optional<std::shared_ptr<BaseExpression>> TryBuildSpecialFuncExpr(const FunctionExpr &expr, BindContext *bind_context_ptr, i64 dep...
```

[↑ Back to docs](expression_binder_cppm_docs.md)

### `org`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](expression_binder_cppm_docs.md)


## P

### `ParsedExpr`

```

    std::shared_ptr<BaseExpression> Bind(const ParsedExpr &expr, BindContext *bind_context_ptr, i64 depth, bool root);

```

[↑ Back to docs](expression_binder_cppm_docs.md)

### `PlanBuilder`

```

    //    std::shared_ptr<PlanBuilder> plan_builder_ptr_;

```

[↑ Back to docs](expression_binder_cppm_docs.md)

### `parsed_expr`

```

import parsed_expr;
import column_expr;
```

[↑ Back to docs](expression_binder_cppm_docs.md)

### `permissions`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](expression_binder_cppm_docs.md)

### `plan_builder_ptr_`

```

    //    std::shared_ptr<PlanBuilder> plan_builder_ptr_;

```

[↑ Back to docs](expression_binder_cppm_docs.md)

### `protected`

```

protected:
    std::optional<std::shared_ptr<BaseExpression>> TryBuildSpecialFuncExpr(const FunctionExpr &expr, BindContext *bind_context_ptr, i64 de...
```

[↑ Back to docs](expression_binder_cppm_docs.md)

### `public`

```
export class ExpressionBinder {
public:
    explicit ExpressionBinder(QueryContext *query_context) : query_context_(query_context) {}
```

[↑ Back to docs](expression_binder_cppm_docs.md)


## Q

### `QueryContext`

```
public:
    explicit ExpressionBinder(QueryContext *query_context) : query_context_(query_context) {}

```

[↑ Back to docs](expression_binder_cppm_docs.md)

### `query_context`

```
public:
    explicit ExpressionBinder(QueryContext *query_context) : query_context_(query_context) {}

```

[↑ Back to docs](expression_binder_cppm_docs.md)

### `query_context_`

```
public:
    explicit ExpressionBinder(QueryContext *query_context) : query_context_(query_context) {}

```

[↑ Back to docs](expression_binder_cppm_docs.md)


## R

### `reference`

```

    // Bind column reference expression also include correlated column reference.
    virtual std::shared_ptr<BaseExpression> BuildColExpr(const Colu...
```

[↑ Back to docs](expression_binder_cppm_docs.md)

### `required`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](expression_binder_cppm_docs.md)

### `reserved`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](expression_binder_cppm_docs.md)

### `return`

```

    inline bool IsOk() { return err_msg_.empty(); }
};
```

[↑ Back to docs](expression_binder_cppm_docs.md)

### `rights`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](expression_binder_cppm_docs.md)

### `root`

```

    std::shared_ptr<BaseExpression> Bind(const ParsedExpr &expr, BindContext *bind_context_ptr, i64 depth, bool root);

```

[↑ Back to docs](expression_binder_cppm_docs.md)


## S

### `SearchExpr`

```

    virtual std::shared_ptr<BaseExpression> BuildSearchExpr(const SearchExpr &expr, BindContext *bind_context_ptr, i64 depth, bool root);

```

[↑ Back to docs](expression_binder_cppm_docs.md)

### `See`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](expression_binder_cppm_docs.md)

### `SubqueryExpr`

```
    // Bind subquery expression.
    virtual std::shared_ptr<SubqueryExpression>
    BuildSubquery(const SubqueryExpr &expr, BindContext *bind_context...
```

[↑ Back to docs](expression_binder_cppm_docs.md)

### `SubqueryExpression`

```
    // Bind subquery expression.
    virtual std::shared_ptr<SubqueryExpression>
    BuildSubquery(const SubqueryExpr &expr, BindContext *bind_context...
```

[↑ Back to docs](expression_binder_cppm_docs.md)

### `SubqueryType`

```
    virtual std::shared_ptr<SubqueryExpression>
    BuildSubquery(const SubqueryExpr &expr, BindContext *bind_context_ptr, SubqueryType subquery_type,...
```

[↑ Back to docs](expression_binder_cppm_docs.md)

### `search_expr`

```
import match_sparse_expr;
import search_expr;
import subquery_expr;
```

[↑ Back to docs](expression_binder_cppm_docs.md)

### `shared_ptr`

```
struct ExprBindResult {
    std::shared_ptr<BaseExpression> bound_expression_ptr_{};
    std::string err_msg_{};
```

[↑ Back to docs](expression_binder_cppm_docs.md)

### `software`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](expression_binder_cppm_docs.md)

### `specific`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](expression_binder_cppm_docs.md)

### `static`

```

    static bool IsUnnestedFunction(const std::string &function_name);

```

[↑ Back to docs](expression_binder_cppm_docs.md)

### `std`

```
struct ExprBindResult {
    std::shared_ptr<BaseExpression> bound_expression_ptr_{};
    std::string err_msg_{};
```

[↑ Back to docs](expression_binder_cppm_docs.md)

### `string`

```
    std::shared_ptr<BaseExpression> bound_expression_ptr_{};
    std::string err_msg_{};

```

[↑ Back to docs](expression_binder_cppm_docs.md)

### `struct`

```

struct ExprBindResult {
    std::shared_ptr<BaseExpression> bound_expression_ptr_{};
```

[↑ Back to docs](expression_binder_cppm_docs.md)

### `subquery`

```
import :base_expression;
import :subquery_expression;

```

[↑ Back to docs](expression_binder_cppm_docs.md)

### `subquery_expr`

```
import :base_expression;
import :subquery_expression;

```

[↑ Back to docs](expression_binder_cppm_docs.md)

### `subquery_expression`

```
import :base_expression;
import :subquery_expression;

```

[↑ Back to docs](expression_binder_cppm_docs.md)

### `subquery_type`

```
    virtual std::shared_ptr<SubqueryExpression>
    BuildSubquery(const SubqueryExpr &expr, BindContext *bind_context_ptr, SubqueryType subquery_type,...
```

[↑ Back to docs](expression_binder_cppm_docs.md)


## T

### `TryBuildSpecialFuncExpr`

```
protected:
    std::optional<std::shared_ptr<BaseExpression>> TryBuildSpecialFuncExpr(const FunctionExpr &expr, BindContext *bind_context_ptr, i64 dep...
```

[↑ Back to docs](expression_binder_cppm_docs.md)

### `the`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](expression_binder_cppm_docs.md)

### `this`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](expression_binder_cppm_docs.md)


## U

### `Unless`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](expression_binder_cppm_docs.md)

### `under`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](expression_binder_cppm_docs.md)

### `use`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](expression_binder_cppm_docs.md)


## V

### `Version`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](expression_binder_cppm_docs.md)

### `virtual`

```

    virtual ~ExpressionBinder() = default;

```

[↑ Back to docs](expression_binder_cppm_docs.md)

### `void`

```

    virtual void CheckFuncType(FunctionType) const {}

```

[↑ Back to docs](expression_binder_cppm_docs.md)


## W

### `WARRANTIES`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](expression_binder_cppm_docs.md)

### `WITHOUT`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](expression_binder_cppm_docs.md)

### `window`

```

    //    // Bind window function.
    //    virtual std::shared_ptr<BaseExpression>
```

[↑ Back to docs](expression_binder_cppm_docs.md)

### `with`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](expression_binder_cppm_docs.md)

### `writing`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](expression_binder_cppm_docs.md)

### `www`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](expression_binder_cppm_docs.md)


## Y

### `You`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](expression_binder_cppm_docs.md)

### `you`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](expression_binder_cppm_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
