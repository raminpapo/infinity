# Keywords Index: project_binder.cppm

**Source:** `src/planner/binder/project_binder.cppm`
**Total Keywords:** 109

---


## A

### `ANY`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](project_binder_cppm_docs.md)

### `All`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](project_binder_cppm_docs.md)

### `Apache`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](project_binder_cppm_docs.md)

### `agreed`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](project_binder_cppm_docs.md)

### `and`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](project_binder_cppm_docs.md)

### `apache`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](project_binder_cppm_docs.md)

### `applicable`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](project_binder_cppm_docs.md)


## B

### `BASIS`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](project_binder_cppm_docs.md)

### `BaseExpression`

```
    // Bind expression entry
    std::shared_ptr<BaseExpression> BuildExpression(const ParsedExpr &expr, BindContext *bind_context_ptr, i64 depth, boo...
```

[↑ Back to docs](project_binder_cppm_docs.md)

### `Bind`

```

export class ProjectBinder final : public ExpressionBinder {
public:
```

[↑ Back to docs](project_binder_cppm_docs.md)

### `BindContext`

```
    // Bind expression entry
    std::shared_ptr<BaseExpression> BuildExpression(const ParsedExpr &expr, BindContext *bind_context_ptr, i64 depth, boo...
```

[↑ Back to docs](project_binder_cppm_docs.md)

### `BoundColumn`

```

    [[nodiscard]] const std::string &BoundColumn() const { return bound_column_name_; }

```

[↑ Back to docs](project_binder_cppm_docs.md)

### `BoundSelectStatement`

```
    explicit ProjectBinder(QueryContext *query_context) : ExpressionBinder(query_context) {}
    ProjectBinder(QueryContext *query_context, BoundSelec...
```

[↑ Back to docs](project_binder_cppm_docs.md)

### `BuildColExpr`

```

    std::shared_ptr<BaseExpression> BuildColExpr(const ColumnExpr &expr, BindContext *bind_context_ptr, i64 depth, bool root) final;

```

[↑ Back to docs](project_binder_cppm_docs.md)

### `BuildExpression`

```
    // Bind expression entry
    std::shared_ptr<BaseExpression> BuildExpression(const ParsedExpr &expr, BindContext *bind_context_ptr, i64 depth, boo...
```

[↑ Back to docs](project_binder_cppm_docs.md)

### `BuildFuncExpr`

```

    std::shared_ptr<BaseExpression> BuildFuncExpr(const FunctionExpr &expr, BindContext *bind_context_ptr, i64 depth, bool root) final;

```

[↑ Back to docs](project_binder_cppm_docs.md)

### `BuildUnnestExpr`

```

    std::shared_ptr<BaseExpression> BuildUnnestExpr(const FunctionExpr &expr, BindContext *bind_context_ptr, i64 depth, bool root) final;

```

[↑ Back to docs](project_binder_cppm_docs.md)

### `base_expression`

```

import :base_expression;
import :bind_context;
```

[↑ Back to docs](project_binder_cppm_docs.md)

### `bind_context`

```
import :base_expression;
import :bind_context;
import :expression_binder;
```

[↑ Back to docs](project_binder_cppm_docs.md)

### `bind_context_ptr`

```
    // Bind expression entry
    std::shared_ptr<BaseExpression> BuildExpression(const ParsedExpr &expr, BindContext *bind_context_ptr, i64 depth, boo...
```

[↑ Back to docs](project_binder_cppm_docs.md)

### `binding_agg_func_`

```
private:
    bool binding_agg_func_ = false;
    std::string bound_column_name_;
```

[↑ Back to docs](project_binder_cppm_docs.md)

### `bool`

```
    // Bind expression entry
    std::shared_ptr<BaseExpression> BuildExpression(const ParsedExpr &expr, BindContext *bind_context_ptr, i64 depth, boo...
```

[↑ Back to docs](project_binder_cppm_docs.md)

### `bound_column_name_`

```

    [[nodiscard]] const std::string &BoundColumn() const { return bound_column_name_; }

```

[↑ Back to docs](project_binder_cppm_docs.md)

### `bound_select_statement`

```
import :expression_binder;
import :bound_select_statement;

```

[↑ Back to docs](project_binder_cppm_docs.md)

### `bound_select_statement_`

```
    ProjectBinder(QueryContext *query_context, BoundSelectStatement *bound_select_statement)
        : ExpressionBinder(query_context), bound_select_s...
```

[↑ Back to docs](project_binder_cppm_docs.md)


## C

### `CONDITIONS`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](project_binder_cppm_docs.md)

### `ColumnExpr`

```

    std::shared_ptr<BaseExpression> BuildColExpr(const ColumnExpr &expr, BindContext *bind_context_ptr, i64 depth, bool root) final;

```

[↑ Back to docs](project_binder_cppm_docs.md)

### `Copyright`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](project_binder_cppm_docs.md)

### `class`

```

export class ProjectBinder final : public ExpressionBinder {
public:
```

[↑ Back to docs](project_binder_cppm_docs.md)

### `column_expr`

```
import function_expr;
import column_expr;

```

[↑ Back to docs](project_binder_cppm_docs.md)

### `compliance`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](project_binder_cppm_docs.md)

### `const`

```
    // Bind expression entry
    std::shared_ptr<BaseExpression> BuildExpression(const ParsedExpr &expr, BindContext *bind_context_ptr, i64 depth, boo...
```

[↑ Back to docs](project_binder_cppm_docs.md)

### `copy`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](project_binder_cppm_docs.md)


## D

### `depth`

```
    // Bind expression entry
    std::shared_ptr<BaseExpression> BuildExpression(const ParsedExpr &expr, BindContext *bind_context_ptr, i64 depth, boo...
```

[↑ Back to docs](project_binder_cppm_docs.md)

### `distributed`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](project_binder_cppm_docs.md)


## E

### `ExpressionBinder`

```

export class ProjectBinder final : public ExpressionBinder {
public:
```

[↑ Back to docs](project_binder_cppm_docs.md)

### `either`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](project_binder_cppm_docs.md)

### `entry`

```

    // Bind expression entry
    std::shared_ptr<BaseExpression> BuildExpression(const ParsedExpr &expr, BindContext *bind_context_ptr, i64 depth, bo...
```

[↑ Back to docs](project_binder_cppm_docs.md)

### `except`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](project_binder_cppm_docs.md)

### `explicit`

```
public:
    explicit ProjectBinder(QueryContext *query_context) : ExpressionBinder(query_context) {}
    ProjectBinder(QueryContext *query_context, Bo...
```

[↑ Back to docs](project_binder_cppm_docs.md)

### `export`

```

export module infinity_core:project_binder;

```

[↑ Back to docs](project_binder_cppm_docs.md)

### `expr`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](project_binder_cppm_docs.md)

### `express`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](project_binder_cppm_docs.md)

### `expression`

```

import :base_expression;
import :bind_context;
```

[↑ Back to docs](project_binder_cppm_docs.md)

### `expression_binder`

```
import :bind_context;
import :expression_binder;
import :bound_select_statement;
```

[↑ Back to docs](project_binder_cppm_docs.md)


## F

### `FunctionExpr`

```

    std::shared_ptr<BaseExpression> BuildFuncExpr(const FunctionExpr &expr, BindContext *bind_context_ptr, i64 depth, bool root) final;

```

[↑ Back to docs](project_binder_cppm_docs.md)

### `false`

```
private:
    bool binding_agg_func_ = false;
    std::string bound_column_name_;
```

[↑ Back to docs](project_binder_cppm_docs.md)

### `file`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](project_binder_cppm_docs.md)

### `final`

```

export class ProjectBinder final : public ExpressionBinder {
public:
```

[↑ Back to docs](project_binder_cppm_docs.md)

### `for`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](project_binder_cppm_docs.md)

### `function_expr`

```
import parsed_expr;
import function_expr;
import column_expr;
```

[↑ Back to docs](project_binder_cppm_docs.md)


## G

### `governing`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](project_binder_cppm_docs.md)


## H

### `https`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](project_binder_cppm_docs.md)


## I

### `Inc`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](project_binder_cppm_docs.md)

### `InfiniFlow`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](project_binder_cppm_docs.md)

### `i64`

```
    // Bind expression entry
    std::shared_ptr<BaseExpression> BuildExpression(const ParsedExpr &expr, BindContext *bind_context_ptr, i64 depth, boo...
```

[↑ Back to docs](project_binder_cppm_docs.md)

### `implied`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](project_binder_cppm_docs.md)

### `import`

```

import :base_expression;
import :bind_context;
```

[↑ Back to docs](project_binder_cppm_docs.md)

### `infinity`

```

export module infinity_core:project_binder;

```

[↑ Back to docs](project_binder_cppm_docs.md)

### `infinity_core`

```

export module infinity_core:project_binder;

```

[↑ Back to docs](project_binder_cppm_docs.md)


## K

### `KIND`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](project_binder_cppm_docs.md)


## L

### `LICENSE`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](project_binder_cppm_docs.md)

### `License`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](project_binder_cppm_docs.md)

### `Licensed`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](project_binder_cppm_docs.md)

### `language`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](project_binder_cppm_docs.md)

### `law`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](project_binder_cppm_docs.md)

### `licenses`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](project_binder_cppm_docs.md)

### `limitations`

```
// See the License for the specific language governing permissions and
// limitations under the License.

```

[↑ Back to docs](project_binder_cppm_docs.md)


## M

### `may`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](project_binder_cppm_docs.md)

### `module`

```

export module infinity_core:project_binder;

```

[↑ Back to docs](project_binder_cppm_docs.md)


## N

### `namespace`

```

namespace infinity {

```

[↑ Back to docs](project_binder_cppm_docs.md)

### `nodiscard`

```

    [[nodiscard]] const std::string &BoundColumn() const { return bound_column_name_; }

```

[↑ Back to docs](project_binder_cppm_docs.md)

### `not`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](project_binder_cppm_docs.md)

### `nullptr`

```

    BoundSelectStatement *bound_select_statement_ = nullptr;
};
```

[↑ Back to docs](project_binder_cppm_docs.md)


## O

### `obtain`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](project_binder_cppm_docs.md)

### `org`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](project_binder_cppm_docs.md)


## P

### `ParsedExpr`

```
    // Bind expression entry
    std::shared_ptr<BaseExpression> BuildExpression(const ParsedExpr &expr, BindContext *bind_context_ptr, i64 depth, boo...
```

[↑ Back to docs](project_binder_cppm_docs.md)

### `ProjectBinder`

```

export class ProjectBinder final : public ExpressionBinder {
public:
```

[↑ Back to docs](project_binder_cppm_docs.md)

### `parsed_expr`

```

import parsed_expr;
import function_expr;
```

[↑ Back to docs](project_binder_cppm_docs.md)

### `permissions`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](project_binder_cppm_docs.md)

### `private`

```

private:
    bool binding_agg_func_ = false;
```

[↑ Back to docs](project_binder_cppm_docs.md)

### `project_binder`

```

export module infinity_core:project_binder;

```

[↑ Back to docs](project_binder_cppm_docs.md)

### `public`

```

export class ProjectBinder final : public ExpressionBinder {
public:
```

[↑ Back to docs](project_binder_cppm_docs.md)


## Q

### `QueryContext`

```
public:
    explicit ProjectBinder(QueryContext *query_context) : ExpressionBinder(query_context) {}
    ProjectBinder(QueryContext *query_context, Bo...
```

[↑ Back to docs](project_binder_cppm_docs.md)

### `query_context`

```
public:
    explicit ProjectBinder(QueryContext *query_context) : ExpressionBinder(query_context) {}
    ProjectBinder(QueryContext *query_context, Bo...
```

[↑ Back to docs](project_binder_cppm_docs.md)


## R

### `required`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](project_binder_cppm_docs.md)

### `reserved`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](project_binder_cppm_docs.md)

### `return`

```

    [[nodiscard]] const std::string &BoundColumn() const { return bound_column_name_; }

```

[↑ Back to docs](project_binder_cppm_docs.md)

### `rights`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](project_binder_cppm_docs.md)

### `root`

```
    // Bind expression entry
    std::shared_ptr<BaseExpression> BuildExpression(const ParsedExpr &expr, BindContext *bind_context_ptr, i64 depth, boo...
```

[↑ Back to docs](project_binder_cppm_docs.md)


## S

### `See`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](project_binder_cppm_docs.md)

### `shared_ptr`

```
    // Bind expression entry
    std::shared_ptr<BaseExpression> BuildExpression(const ParsedExpr &expr, BindContext *bind_context_ptr, i64 depth, boo...
```

[↑ Back to docs](project_binder_cppm_docs.md)

### `software`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](project_binder_cppm_docs.md)

### `specific`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](project_binder_cppm_docs.md)

### `std`

```
    // Bind expression entry
    std::shared_ptr<BaseExpression> BuildExpression(const ParsedExpr &expr, BindContext *bind_context_ptr, i64 depth, boo...
```

[↑ Back to docs](project_binder_cppm_docs.md)

### `string`

```

    [[nodiscard]] const std::string &BoundColumn() const { return bound_column_name_; }

```

[↑ Back to docs](project_binder_cppm_docs.md)


## T

### `the`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](project_binder_cppm_docs.md)

### `this`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](project_binder_cppm_docs.md)


## U

### `Unless`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](project_binder_cppm_docs.md)

### `under`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](project_binder_cppm_docs.md)

### `use`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](project_binder_cppm_docs.md)


## V

### `Version`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](project_binder_cppm_docs.md)


## W

### `WARRANTIES`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](project_binder_cppm_docs.md)

### `WITHOUT`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](project_binder_cppm_docs.md)

### `with`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](project_binder_cppm_docs.md)

### `writing`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](project_binder_cppm_docs.md)

### `www`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](project_binder_cppm_docs.md)


## Y

### `You`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](project_binder_cppm_docs.md)

### `you`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](project_binder_cppm_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
