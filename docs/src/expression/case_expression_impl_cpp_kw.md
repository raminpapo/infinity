# Keywords Index: case_expression_impl.cpp

**Source:** `src/expression/case_expression_impl.cpp`
**Total Keywords:** 106

---


## A

### `ANY`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](case_expression_impl_cpp_docs.md)

### `AddCaseCheck`

```

void CaseExpression::AddCaseCheck(const std::shared_ptr<BaseExpression> &when_expr, const std::shared_ptr<BaseExpression> &then_expr) {
    case_chec...
```

[↑ Back to docs](case_expression_impl_cpp_docs.md)

### `AddElseExpr`

```

void CaseExpression::AddElseExpr(const std::shared_ptr<BaseExpression> &else_expr) {
    if (else_expr_.get() != nullptr) {
```

[↑ Back to docs](case_expression_impl_cpp_docs.md)

### `All`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](case_expression_impl_cpp_docs.md)

### `Apache`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](case_expression_impl_cpp_docs.md)

### `agreed`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](case_expression_impl_cpp_docs.md)

### `already`

```
    if (else_expr_.get() != nullptr) {
        UnrecoverableError("else expression already been assigned before.");
    }
```

[↑ Back to docs](case_expression_impl_cpp_docs.md)

### `and`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](case_expression_impl_cpp_docs.md)

### `apache`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](case_expression_impl_cpp_docs.md)

### `applicable`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](case_expression_impl_cpp_docs.md)

### `assigned`

```
    if (else_expr_.get() != nullptr) {
        UnrecoverableError("else expression already been assigned before.");
    }
```

[↑ Back to docs](case_expression_impl_cpp_docs.md)

### `auto`

```

    for (auto &check : case_check_) {
        ss << "When: " << check.when_expr_->Name() << " Then: " << check.then_expr_->Name() << std::endl;
```

[↑ Back to docs](case_expression_impl_cpp_docs.md)


## B

### `BASIS`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](case_expression_impl_cpp_docs.md)

### `BaseExpression`

```

CaseExpression::CaseExpression() : BaseExpression(ExpressionType::kCase, {}) {}

```

[↑ Back to docs](case_expression_impl_cpp_docs.md)

### `been`

```
    if (else_expr_.get() != nullptr) {
        UnrecoverableError("else expression already been assigned before.");
    }
```

[↑ Back to docs](case_expression_impl_cpp_docs.md)

### `before`

```
    if (else_expr_.get() != nullptr) {
        UnrecoverableError("else expression already been assigned before.");
    }
```

[↑ Back to docs](case_expression_impl_cpp_docs.md)


## C

### `CONDITIONS`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](case_expression_impl_cpp_docs.md)

### `CaseExpression`

```

CaseExpression::CaseExpression() : BaseExpression(ExpressionType::kCase, {}) {}

```

[↑ Back to docs](case_expression_impl_cpp_docs.md)

### `Copyright`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](case_expression_impl_cpp_docs.md)

### `case_check_`

```
void CaseExpression::AddCaseCheck(const std::shared_ptr<BaseExpression> &when_expr, const std::shared_ptr<BaseExpression> &then_expr) {
    case_check...
```

[↑ Back to docs](case_expression_impl_cpp_docs.md)

### `case_expression`

```

module infinity_core:case_expression.impl;

```

[↑ Back to docs](case_expression_impl_cpp_docs.md)

### `check`

```
void CaseExpression::AddCaseCheck(const std::shared_ptr<BaseExpression> &when_expr, const std::shared_ptr<BaseExpression> &then_expr) {
    case_check...
```

[↑ Back to docs](case_expression_impl_cpp_docs.md)

### `compliance`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](case_expression_impl_cpp_docs.md)

### `const`

```

void CaseExpression::AddCaseCheck(const std::shared_ptr<BaseExpression> &when_expr, const std::shared_ptr<BaseExpression> &then_expr) {
    case_chec...
```

[↑ Back to docs](case_expression_impl_cpp_docs.md)

### `copy`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](case_expression_impl_cpp_docs.md)


## D

### `DataType`

```

DataType CaseExpression::Type() const { return return_type_; }

```

[↑ Back to docs](case_expression_impl_cpp_docs.md)

### `data_type`

```

import data_type;

```

[↑ Back to docs](case_expression_impl_cpp_docs.md)

### `distributed`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](case_expression_impl_cpp_docs.md)


## E

### `Else`

```

void CaseExpression::AddElseExpr(const std::shared_ptr<BaseExpression> &else_expr) {
    if (else_expr_.get() != nullptr) {
```

[↑ Back to docs](case_expression_impl_cpp_docs.md)

### `ExpressionType`

```

CaseExpression::CaseExpression() : BaseExpression(ExpressionType::kCase, {}) {}

```

[↑ Back to docs](case_expression_impl_cpp_docs.md)

### `either`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](case_expression_impl_cpp_docs.md)

### `else`

```

void CaseExpression::AddElseExpr(const std::shared_ptr<BaseExpression> &else_expr) {
    if (else_expr_.get() != nullptr) {
```

[↑ Back to docs](case_expression_impl_cpp_docs.md)

### `else_expr`

```

void CaseExpression::AddElseExpr(const std::shared_ptr<BaseExpression> &else_expr) {
    if (else_expr_.get() != nullptr) {
```

[↑ Back to docs](case_expression_impl_cpp_docs.md)

### `else_expr_`

```
void CaseExpression::AddElseExpr(const std::shared_ptr<BaseExpression> &else_expr) {
    if (else_expr_.get() != nullptr) {
        UnrecoverableError...
```

[↑ Back to docs](case_expression_impl_cpp_docs.md)

### `emplace_back`

```
void CaseExpression::AddCaseCheck(const std::shared_ptr<BaseExpression> &when_expr, const std::shared_ptr<BaseExpression> &then_expr) {
    case_check...
```

[↑ Back to docs](case_expression_impl_cpp_docs.md)

### `endl`

```
    for (auto &check : case_check_) {
        ss << "When: " << check.when_expr_->Name() << " Then: " << check.then_expr_->Name() << std::endl;
    }
```

[↑ Back to docs](case_expression_impl_cpp_docs.md)

### `except`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](case_expression_impl_cpp_docs.md)

### `express`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](case_expression_impl_cpp_docs.md)

### `expression`

```

module infinity_core:case_expression.impl;

```

[↑ Back to docs](case_expression_impl_cpp_docs.md)

### `expression_type`

```

import :expression_type;
import :infinity_exception;
```

[↑ Back to docs](case_expression_impl_cpp_docs.md)


## F

### `file`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](case_expression_impl_cpp_docs.md)

### `for`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](case_expression_impl_cpp_docs.md)


## G

### `get`

```
void CaseExpression::AddElseExpr(const std::shared_ptr<BaseExpression> &else_expr) {
    if (else_expr_.get() != nullptr) {
        UnrecoverableError...
```

[↑ Back to docs](case_expression_impl_cpp_docs.md)

### `governing`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](case_expression_impl_cpp_docs.md)


## H

### `https`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](case_expression_impl_cpp_docs.md)


## I

### `Inc`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](case_expression_impl_cpp_docs.md)

### `InfiniFlow`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](case_expression_impl_cpp_docs.md)

### `impl`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](case_expression_impl_cpp_docs.md)

### `implied`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](case_expression_impl_cpp_docs.md)

### `import`

```

import :case_expression;

```

[↑ Back to docs](case_expression_impl_cpp_docs.md)

### `infinity`

```

module infinity_core:case_expression.impl;

```

[↑ Back to docs](case_expression_impl_cpp_docs.md)

### `infinity_core`

```

module infinity_core:case_expression.impl;

```

[↑ Back to docs](case_expression_impl_cpp_docs.md)

### `infinity_exception`

```
import :expression_type;
import :infinity_exception;
import :case_expression;
```

[↑ Back to docs](case_expression_impl_cpp_docs.md)


## K

### `KIND`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](case_expression_impl_cpp_docs.md)


## L

### `LICENSE`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](case_expression_impl_cpp_docs.md)

### `License`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](case_expression_impl_cpp_docs.md)

### `Licensed`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](case_expression_impl_cpp_docs.md)

### `language`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](case_expression_impl_cpp_docs.md)

### `law`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](case_expression_impl_cpp_docs.md)

### `licenses`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](case_expression_impl_cpp_docs.md)

### `limitations`

```
// See the License for the specific language governing permissions and
// limitations under the License.

```

[↑ Back to docs](case_expression_impl_cpp_docs.md)


## M

### `may`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](case_expression_impl_cpp_docs.md)

### `module`

```

module;

```

[↑ Back to docs](case_expression_impl_cpp_docs.md)


## N

### `Name`

```
    for (auto &check : case_check_) {
        ss << "When: " << check.when_expr_->Name() << " Then: " << check.then_expr_->Name() << std::endl;
    }
```

[↑ Back to docs](case_expression_impl_cpp_docs.md)

### `namespace`

```

namespace infinity {

```

[↑ Back to docs](case_expression_impl_cpp_docs.md)

### `not`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](case_expression_impl_cpp_docs.md)

### `nullptr`

```
void CaseExpression::AddElseExpr(const std::shared_ptr<BaseExpression> &else_expr) {
    if (else_expr_.get() != nullptr) {
        UnrecoverableError...
```

[↑ Back to docs](case_expression_impl_cpp_docs.md)


## O

### `obtain`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](case_expression_impl_cpp_docs.md)

### `org`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](case_expression_impl_cpp_docs.md)


## P

### `permissions`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](case_expression_impl_cpp_docs.md)


## R

### `required`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](case_expression_impl_cpp_docs.md)

### `reserved`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](case_expression_impl_cpp_docs.md)

### `return`

```

    return ss.str();
}
```

[↑ Back to docs](case_expression_impl_cpp_docs.md)

### `return_type_`

```

DataType CaseExpression::Type() const { return return_type_; }

```

[↑ Back to docs](case_expression_impl_cpp_docs.md)

### `rights`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](case_expression_impl_cpp_docs.md)


## S

### `See`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](case_expression_impl_cpp_docs.md)

### `shared_ptr`

```

void CaseExpression::AddCaseCheck(const std::shared_ptr<BaseExpression> &when_expr, const std::shared_ptr<BaseExpression> &then_expr) {
    case_chec...
```

[↑ Back to docs](case_expression_impl_cpp_docs.md)

### `software`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](case_expression_impl_cpp_docs.md)

### `specific`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](case_expression_impl_cpp_docs.md)

### `std`

```

import std;

```

[↑ Back to docs](case_expression_impl_cpp_docs.md)

### `str`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](case_expression_impl_cpp_docs.md)

### `string`

```

std::string CaseExpression::ToString() const {
    std::stringstream ss;
```

[↑ Back to docs](case_expression_impl_cpp_docs.md)

### `stringstream`

```
std::string CaseExpression::ToString() const {
    std::stringstream ss;

```

[↑ Back to docs](case_expression_impl_cpp_docs.md)


## T

### `Then`

```
    for (auto &check : case_check_) {
        ss << "When: " << check.when_expr_->Name() << " Then: " << check.then_expr_->Name() << std::endl;
    }
```

[↑ Back to docs](case_expression_impl_cpp_docs.md)

### `ToString`

```

std::string CaseExpression::ToString() const {
    std::stringstream ss;
```

[↑ Back to docs](case_expression_impl_cpp_docs.md)

### `Type`

```

CaseExpression::CaseExpression() : BaseExpression(ExpressionType::kCase, {}) {}

```

[↑ Back to docs](case_expression_impl_cpp_docs.md)

### `the`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](case_expression_impl_cpp_docs.md)

### `then_expr`

```

void CaseExpression::AddCaseCheck(const std::shared_ptr<BaseExpression> &when_expr, const std::shared_ptr<BaseExpression> &then_expr) {
    case_chec...
```

[↑ Back to docs](case_expression_impl_cpp_docs.md)

### `then_expr_`

```
    for (auto &check : case_check_) {
        ss << "When: " << check.when_expr_->Name() << " Then: " << check.then_expr_->Name() << std::endl;
    }
```

[↑ Back to docs](case_expression_impl_cpp_docs.md)

### `this`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](case_expression_impl_cpp_docs.md)


## U

### `Unless`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](case_expression_impl_cpp_docs.md)

### `UnrecoverableError`

```
    if (else_expr_.get() != nullptr) {
        UnrecoverableError("else expression already been assigned before.");
    }
```

[↑ Back to docs](case_expression_impl_cpp_docs.md)

### `under`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](case_expression_impl_cpp_docs.md)

### `use`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](case_expression_impl_cpp_docs.md)


## V

### `Version`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](case_expression_impl_cpp_docs.md)

### `void`

```

void CaseExpression::AddCaseCheck(const std::shared_ptr<BaseExpression> &when_expr, const std::shared_ptr<BaseExpression> &then_expr) {
    case_chec...
```

[↑ Back to docs](case_expression_impl_cpp_docs.md)


## W

### `WARRANTIES`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](case_expression_impl_cpp_docs.md)

### `WITHOUT`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](case_expression_impl_cpp_docs.md)

### `When`

```
    for (auto &check : case_check_) {
        ss << "When: " << check.when_expr_->Name() << " Then: " << check.then_expr_->Name() << std::endl;
    }
```

[↑ Back to docs](case_expression_impl_cpp_docs.md)

### `when_expr`

```

void CaseExpression::AddCaseCheck(const std::shared_ptr<BaseExpression> &when_expr, const std::shared_ptr<BaseExpression> &then_expr) {
    case_chec...
```

[↑ Back to docs](case_expression_impl_cpp_docs.md)

### `when_expr_`

```
    for (auto &check : case_check_) {
        ss << "When: " << check.when_expr_->Name() << " Then: " << check.then_expr_->Name() << std::endl;
    }
```

[↑ Back to docs](case_expression_impl_cpp_docs.md)

### `with`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](case_expression_impl_cpp_docs.md)

### `writing`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](case_expression_impl_cpp_docs.md)

### `www`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](case_expression_impl_cpp_docs.md)


## Y

### `You`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](case_expression_impl_cpp_docs.md)

### `you`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](case_expression_impl_cpp_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
