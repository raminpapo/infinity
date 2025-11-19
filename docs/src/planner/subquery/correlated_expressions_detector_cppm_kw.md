# Keywords Index: correlated_expressions_detector.cppm

**Source:** `src/planner/subquery/correlated_expressions_detector.cppm`
**Total Keywords:** 95

---


## A

### `ANY`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](correlated_expressions_detector_cppm_docs.md)

### `All`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](correlated_expressions_detector_cppm_docs.md)

### `Apache`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](correlated_expressions_detector_cppm_docs.md)

### `agreed`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](correlated_expressions_detector_cppm_docs.md)

### `and`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](correlated_expressions_detector_cppm_docs.md)

### `apache`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](correlated_expressions_detector_cppm_docs.md)

### `applicable`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](correlated_expressions_detector_cppm_docs.md)


## B

### `BASIS`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](correlated_expressions_detector_cppm_docs.md)

### `BaseExpression`

```

    virtual std::shared_ptr<BaseExpression> VisitReplace(const std::shared_ptr<ColumnExpression> &expression) override;

```

[↑ Back to docs](correlated_expressions_detector_cppm_docs.md)

### `bool`

```

    [[nodiscard]] inline bool IsCorrelated() const { return is_correlated_; }

```

[↑ Back to docs](correlated_expressions_detector_cppm_docs.md)


## C

### `CONDITIONS`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](correlated_expressions_detector_cppm_docs.md)

### `ColumnExpression`

```
public:
    explicit CorrelatedExpressionsDetector(const std::vector<std::shared_ptr<ColumnExpression>> &correlated_column_exprs)
        : correlated...
```

[↑ Back to docs](correlated_expressions_detector_cppm_docs.md)

### `Copyright`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](correlated_expressions_detector_cppm_docs.md)

### `CorrelatedExpressionsDetector`

```

export class CorrelatedExpressionsDetector final : public LogicalNodeVisitor {
public:
```

[↑ Back to docs](correlated_expressions_detector_cppm_docs.md)

### `class`

```

export class CorrelatedExpressionsDetector final : public LogicalNodeVisitor {
public:
```

[↑ Back to docs](correlated_expressions_detector_cppm_docs.md)

### `compliance`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](correlated_expressions_detector_cppm_docs.md)

### `const`

```
public:
    explicit CorrelatedExpressionsDetector(const std::vector<std::shared_ptr<ColumnExpression>> &correlated_column_exprs)
        : correlated...
```

[↑ Back to docs](correlated_expressions_detector_cppm_docs.md)

### `copy`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](correlated_expressions_detector_cppm_docs.md)

### `correlated_column_exprs`

```
public:
    explicit CorrelatedExpressionsDetector(const std::vector<std::shared_ptr<ColumnExpression>> &correlated_column_exprs)
        : correlated...
```

[↑ Back to docs](correlated_expressions_detector_cppm_docs.md)

### `correlated_column_exprs_`

```
    explicit CorrelatedExpressionsDetector(const std::vector<std::shared_ptr<ColumnExpression>> &correlated_column_exprs)
        : correlated_column_...
```

[↑ Back to docs](correlated_expressions_detector_cppm_docs.md)

### `corrlated_expr_detector`

```

export module infinity_core:corrlated_expr_detector;

```

[↑ Back to docs](correlated_expressions_detector_cppm_docs.md)


## D

### `distributed`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](correlated_expressions_detector_cppm_docs.md)


## E

### `either`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](correlated_expressions_detector_cppm_docs.md)

### `except`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](correlated_expressions_detector_cppm_docs.md)

### `explicit`

```
public:
    explicit CorrelatedExpressionsDetector(const std::vector<std::shared_ptr<ColumnExpression>> &correlated_column_exprs)
        : correlated...
```

[↑ Back to docs](correlated_expressions_detector_cppm_docs.md)

### `export`

```

export module infinity_core:corrlated_expr_detector;

```

[↑ Back to docs](correlated_expressions_detector_cppm_docs.md)

### `express`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](correlated_expressions_detector_cppm_docs.md)

### `expression`

```
import :logical_node;
import :subquery_expression;

```

[↑ Back to docs](correlated_expressions_detector_cppm_docs.md)


## F

### `false`

```
    const std::vector<std::shared_ptr<ColumnExpression>> &correlated_column_exprs_;
    bool is_correlated_{false};
};
```

[↑ Back to docs](correlated_expressions_detector_cppm_docs.md)

### `file`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](correlated_expressions_detector_cppm_docs.md)

### `final`

```

export class CorrelatedExpressionsDetector final : public LogicalNodeVisitor {
public:
```

[↑ Back to docs](correlated_expressions_detector_cppm_docs.md)

### `for`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](correlated_expressions_detector_cppm_docs.md)


## G

### `governing`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](correlated_expressions_detector_cppm_docs.md)


## H

### `https`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](correlated_expressions_detector_cppm_docs.md)


## I

### `Inc`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](correlated_expressions_detector_cppm_docs.md)

### `InfiniFlow`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](correlated_expressions_detector_cppm_docs.md)

### `IsCorrelated`

```

    [[nodiscard]] inline bool IsCorrelated() const { return is_correlated_; }

```

[↑ Back to docs](correlated_expressions_detector_cppm_docs.md)

### `implied`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](correlated_expressions_detector_cppm_docs.md)

### `import`

```

import :logical_node_visitor;
import :logical_node;
```

[↑ Back to docs](correlated_expressions_detector_cppm_docs.md)

### `infinity`

```

export module infinity_core:corrlated_expr_detector;

```

[↑ Back to docs](correlated_expressions_detector_cppm_docs.md)

### `infinity_core`

```

export module infinity_core:corrlated_expr_detector;

```

[↑ Back to docs](correlated_expressions_detector_cppm_docs.md)

### `inline`

```

    [[nodiscard]] inline bool IsCorrelated() const { return is_correlated_; }

```

[↑ Back to docs](correlated_expressions_detector_cppm_docs.md)

### `is_correlated_`

```

    [[nodiscard]] inline bool IsCorrelated() const { return is_correlated_; }

```

[↑ Back to docs](correlated_expressions_detector_cppm_docs.md)


## K

### `KIND`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](correlated_expressions_detector_cppm_docs.md)


## L

### `LICENSE`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](correlated_expressions_detector_cppm_docs.md)

### `License`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](correlated_expressions_detector_cppm_docs.md)

### `Licensed`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](correlated_expressions_detector_cppm_docs.md)

### `LogicalNode`

```

export class CorrelatedExpressionsDetector final : public LogicalNodeVisitor {
public:
```

[↑ Back to docs](correlated_expressions_detector_cppm_docs.md)

### `LogicalNodeVisitor`

```

export class CorrelatedExpressionsDetector final : public LogicalNodeVisitor {
public:
```

[↑ Back to docs](correlated_expressions_detector_cppm_docs.md)

### `language`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](correlated_expressions_detector_cppm_docs.md)

### `law`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](correlated_expressions_detector_cppm_docs.md)

### `licenses`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](correlated_expressions_detector_cppm_docs.md)

### `limitations`

```
// See the License for the specific language governing permissions and
// limitations under the License.

```

[↑ Back to docs](correlated_expressions_detector_cppm_docs.md)

### `logical_node`

```

import :logical_node_visitor;
import :logical_node;
```

[↑ Back to docs](correlated_expressions_detector_cppm_docs.md)

### `logical_node_visitor`

```

import :logical_node_visitor;
import :logical_node;
```

[↑ Back to docs](correlated_expressions_detector_cppm_docs.md)


## M

### `may`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](correlated_expressions_detector_cppm_docs.md)

### `module`

```

export module infinity_core:corrlated_expr_detector;

```

[↑ Back to docs](correlated_expressions_detector_cppm_docs.md)


## N

### `namespace`

```

namespace infinity {

```

[↑ Back to docs](correlated_expressions_detector_cppm_docs.md)

### `nodiscard`

```

    [[nodiscard]] inline bool IsCorrelated() const { return is_correlated_; }

```

[↑ Back to docs](correlated_expressions_detector_cppm_docs.md)

### `not`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](correlated_expressions_detector_cppm_docs.md)


## O

### `obtain`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](correlated_expressions_detector_cppm_docs.md)

### `org`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](correlated_expressions_detector_cppm_docs.md)

### `override`

```

    virtual std::shared_ptr<BaseExpression> VisitReplace(const std::shared_ptr<ColumnExpression> &expression) override;

```

[↑ Back to docs](correlated_expressions_detector_cppm_docs.md)


## P

### `permissions`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](correlated_expressions_detector_cppm_docs.md)

### `private`

```

private:
    const std::vector<std::shared_ptr<ColumnExpression>> &correlated_column_exprs_;
```

[↑ Back to docs](correlated_expressions_detector_cppm_docs.md)

### `public`

```

export class CorrelatedExpressionsDetector final : public LogicalNodeVisitor {
public:
```

[↑ Back to docs](correlated_expressions_detector_cppm_docs.md)


## R

### `required`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](correlated_expressions_detector_cppm_docs.md)

### `reserved`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](correlated_expressions_detector_cppm_docs.md)

### `return`

```

    [[nodiscard]] inline bool IsCorrelated() const { return is_correlated_; }

```

[↑ Back to docs](correlated_expressions_detector_cppm_docs.md)

### `rights`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](correlated_expressions_detector_cppm_docs.md)


## S

### `See`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](correlated_expressions_detector_cppm_docs.md)

### `SubqueryExpression`

```

    virtual std::shared_ptr<BaseExpression> VisitReplace(const std::shared_ptr<SubqueryExpression> &expression) override;

```

[↑ Back to docs](correlated_expressions_detector_cppm_docs.md)

### `shared_ptr`

```
public:
    explicit CorrelatedExpressionsDetector(const std::vector<std::shared_ptr<ColumnExpression>> &correlated_column_exprs)
        : correlated...
```

[↑ Back to docs](correlated_expressions_detector_cppm_docs.md)

### `software`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](correlated_expressions_detector_cppm_docs.md)

### `specific`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](correlated_expressions_detector_cppm_docs.md)

### `std`

```
public:
    explicit CorrelatedExpressionsDetector(const std::vector<std::shared_ptr<ColumnExpression>> &correlated_column_exprs)
        : correlated...
```

[↑ Back to docs](correlated_expressions_detector_cppm_docs.md)

### `subquery_expression`

```
import :logical_node;
import :subquery_expression;

```

[↑ Back to docs](correlated_expressions_detector_cppm_docs.md)


## T

### `the`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](correlated_expressions_detector_cppm_docs.md)

### `this`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](correlated_expressions_detector_cppm_docs.md)


## U

### `Unless`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](correlated_expressions_detector_cppm_docs.md)

### `under`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](correlated_expressions_detector_cppm_docs.md)

### `use`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](correlated_expressions_detector_cppm_docs.md)


## V

### `Version`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](correlated_expressions_detector_cppm_docs.md)

### `VisitNode`

```

    void VisitNode(LogicalNode &op) final;

```

[↑ Back to docs](correlated_expressions_detector_cppm_docs.md)

### `VisitReplace`

```

    virtual std::shared_ptr<BaseExpression> VisitReplace(const std::shared_ptr<ColumnExpression> &expression) override;

```

[↑ Back to docs](correlated_expressions_detector_cppm_docs.md)

### `vector`

```
public:
    explicit CorrelatedExpressionsDetector(const std::vector<std::shared_ptr<ColumnExpression>> &correlated_column_exprs)
        : correlated...
```

[↑ Back to docs](correlated_expressions_detector_cppm_docs.md)

### `virtual`

```

    virtual std::shared_ptr<BaseExpression> VisitReplace(const std::shared_ptr<ColumnExpression> &expression) override;

```

[↑ Back to docs](correlated_expressions_detector_cppm_docs.md)

### `void`

```

    void VisitNode(LogicalNode &op) final;

```

[↑ Back to docs](correlated_expressions_detector_cppm_docs.md)


## W

### `WARRANTIES`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](correlated_expressions_detector_cppm_docs.md)

### `WITHOUT`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](correlated_expressions_detector_cppm_docs.md)

### `with`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](correlated_expressions_detector_cppm_docs.md)

### `writing`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](correlated_expressions_detector_cppm_docs.md)

### `www`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](correlated_expressions_detector_cppm_docs.md)


## Y

### `You`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](correlated_expressions_detector_cppm_docs.md)

### `you`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](correlated_expressions_detector_cppm_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
