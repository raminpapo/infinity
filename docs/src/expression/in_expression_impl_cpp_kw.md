# Keywords Index: in_expression_impl.cpp

**Source:** `src/expression/in_expression_impl.cpp`
**Total Keywords:** 110

---


## A

### `ANY`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](in_expression_impl_cpp_docs.md)

### `All`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](in_expression_impl_cpp_docs.md)

### `Apache`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](in_expression_impl_cpp_docs.md)

### `agreed`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](in_expression_impl_cpp_docs.md)

### `and`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](in_expression_impl_cpp_docs.md)

### `apache`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](in_expression_impl_cpp_docs.md)

### `applicable`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](in_expression_impl_cpp_docs.md)

### `arg`

```

InExpression::InExpression(InType in_type, std::shared_ptr<BaseExpression> left_operand, std::vector<std::shared_ptr<BaseExpression>> arguments)
    ...
```

[↑ Back to docs](in_expression_impl_cpp_docs.md)

### `argument_ptr`

```

    for (auto &argument_ptr : arguments_) {
        op << argument_ptr->Name() << ", ";
```

[↑ Back to docs](in_expression_impl_cpp_docs.md)

### `arguments`

```

InExpression::InExpression(InType in_type, std::shared_ptr<BaseExpression> left_operand, std::vector<std::shared_ptr<BaseExpression>> arguments)
    ...
```

[↑ Back to docs](in_expression_impl_cpp_docs.md)

### `arguments_`

```

    for (auto &argument_ptr : arguments_) {
        op << argument_ptr->Name() << ", ";
```

[↑ Back to docs](in_expression_impl_cpp_docs.md)

### `auto`

```

    for (auto &argument_ptr : arguments_) {
        op << argument_ptr->Name() << ", ";
```

[↑ Back to docs](in_expression_impl_cpp_docs.md)


## B

### `BASIS`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](in_expression_impl_cpp_docs.md)

### `BaseExpression`

```

InExpression::InExpression(InType in_type, std::shared_ptr<BaseExpression> left_operand, std::vector<std::shared_ptr<BaseExpression>> arguments)
    ...
```

[↑ Back to docs](in_expression_impl_cpp_docs.md)

### `bool`

```

bool InExpression::Eq(const BaseExpression &other_base) const {
    if (other_base.type() != ExpressionType::kIn) {
```

[↑ Back to docs](in_expression_impl_cpp_docs.md)

### `break`

```
            op << " IN ";
            break;
        }
```

[↑ Back to docs](in_expression_impl_cpp_docs.md)


## C

### `CONDITIONS`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](in_expression_impl_cpp_docs.md)

### `Copyright`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](in_expression_impl_cpp_docs.md)

### `case`

```
    switch (in_type_) {
        case InType::kIn: {
            op << " IN ";
```

[↑ Back to docs](in_expression_impl_cpp_docs.md)

### `compliance`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](in_expression_impl_cpp_docs.md)

### `const`

```

std::string InExpression::ToString() const {

```

[↑ Back to docs](in_expression_impl_cpp_docs.md)

### `copy`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](in_expression_impl_cpp_docs.md)


## D

### `default`

```
        }
        default: {
            UnrecoverableError("Unknown IN operator type.");
```

[↑ Back to docs](in_expression_impl_cpp_docs.md)

### `distributed`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](in_expression_impl_cpp_docs.md)


## E

### `ExpressionType`

```
InExpression::InExpression(InType in_type, std::shared_ptr<BaseExpression> left_operand, std::vector<std::shared_ptr<BaseExpression>> arguments)
    :...
```

[↑ Back to docs](in_expression_impl_cpp_docs.md)

### `either`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](in_expression_impl_cpp_docs.md)

### `endl`

```

    op << ")" << std::endl;

```

[↑ Back to docs](in_expression_impl_cpp_docs.md)

### `except`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](in_expression_impl_cpp_docs.md)

### `express`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](in_expression_impl_cpp_docs.md)

### `expression_type`

```

import :expression_type;

```

[↑ Back to docs](in_expression_impl_cpp_docs.md)


## F

### `false`

```
    if (other_base.type() != ExpressionType::kIn) {
        return false;
    }
```

[↑ Back to docs](in_expression_impl_cpp_docs.md)

### `file`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](in_expression_impl_cpp_docs.md)

### `for`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](in_expression_impl_cpp_docs.md)


## G

### `governing`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](in_expression_impl_cpp_docs.md)


## H

### `Hash`

```

u64 InExpression::Hash() const {
    auto h = left_operand_ptr_->Hash();
```

[↑ Back to docs](in_expression_impl_cpp_docs.md)

### `https`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](in_expression_impl_cpp_docs.md)


## I

### `InExpression`

```

InExpression::InExpression(InType in_type, std::shared_ptr<BaseExpression> left_operand, std::vector<std::shared_ptr<BaseExpression>> arguments)
    ...
```

[↑ Back to docs](in_expression_impl_cpp_docs.md)

### `InType`

```

InExpression::InExpression(InType in_type, std::shared_ptr<BaseExpression> left_operand, std::vector<std::shared_ptr<BaseExpression>> arguments)
    ...
```

[↑ Back to docs](in_expression_impl_cpp_docs.md)

### `Inc`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](in_expression_impl_cpp_docs.md)

### `InfiniFlow`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](in_expression_impl_cpp_docs.md)

### `impl`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](in_expression_impl_cpp_docs.md)

### `implied`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](in_expression_impl_cpp_docs.md)

### `import`

```

import :in_expression;
import :infinity_exception;
```

[↑ Back to docs](in_expression_impl_cpp_docs.md)

### `in_expression`

```

module infinity_core:in_expression.impl;

```

[↑ Back to docs](in_expression_impl_cpp_docs.md)

### `in_type`

```

InExpression::InExpression(InType in_type, std::shared_ptr<BaseExpression> left_operand, std::vector<std::shared_ptr<BaseExpression>> arguments)
    ...
```

[↑ Back to docs](in_expression_impl_cpp_docs.md)

### `in_type_`

```
InExpression::InExpression(InType in_type, std::shared_ptr<BaseExpression> left_operand, std::vector<std::shared_ptr<BaseExpression>> arguments)
    :...
```

[↑ Back to docs](in_expression_impl_cpp_docs.md)

### `infinity`

```

module infinity_core:in_expression.impl;

```

[↑ Back to docs](in_expression_impl_cpp_docs.md)

### `infinity_core`

```

module infinity_core:in_expression.impl;

```

[↑ Back to docs](in_expression_impl_cpp_docs.md)

### `infinity_exception`

```
import :in_expression;
import :infinity_exception;

```

[↑ Back to docs](in_expression_impl_cpp_docs.md)


## K

### `KIND`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](in_expression_impl_cpp_docs.md)


## L

### `LICENSE`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](in_expression_impl_cpp_docs.md)

### `License`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](in_expression_impl_cpp_docs.md)

### `Licensed`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](in_expression_impl_cpp_docs.md)

### `language`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](in_expression_impl_cpp_docs.md)

### `law`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](in_expression_impl_cpp_docs.md)

### `left_operand`

```

InExpression::InExpression(InType in_type, std::shared_ptr<BaseExpression> left_operand, std::vector<std::shared_ptr<BaseExpression>> arguments)
    ...
```

[↑ Back to docs](in_expression_impl_cpp_docs.md)

### `left_operand_ptr_`

```
InExpression::InExpression(InType in_type, std::shared_ptr<BaseExpression> left_operand, std::vector<std::shared_ptr<BaseExpression>> arguments)
    :...
```

[↑ Back to docs](in_expression_impl_cpp_docs.md)

### `licenses`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](in_expression_impl_cpp_docs.md)

### `limitations`

```
// See the License for the specific language governing permissions and
// limitations under the License.

```

[↑ Back to docs](in_expression_impl_cpp_docs.md)


## M

### `may`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](in_expression_impl_cpp_docs.md)

### `module`

```

module;

```

[↑ Back to docs](in_expression_impl_cpp_docs.md)

### `move`

```
InExpression::InExpression(InType in_type, std::shared_ptr<BaseExpression> left_operand, std::vector<std::shared_ptr<BaseExpression>> arguments)
    :...
```

[↑ Back to docs](in_expression_impl_cpp_docs.md)


## N

### `NOT`

```
        case InType::kNotIn: {
            op << " NOT IN ";
            break;
```

[↑ Back to docs](in_expression_impl_cpp_docs.md)

### `Name`

```

    op << left_operand_ptr_->Name();

```

[↑ Back to docs](in_expression_impl_cpp_docs.md)

### `namespace`

```

namespace infinity {

```

[↑ Back to docs](in_expression_impl_cpp_docs.md)

### `not`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](in_expression_impl_cpp_docs.md)


## O

### `obtain`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](in_expression_impl_cpp_docs.md)

### `operator`

```
        default: {
            UnrecoverableError("Unknown IN operator type.");
            break;
```

[↑ Back to docs](in_expression_impl_cpp_docs.md)

### `org`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](in_expression_impl_cpp_docs.md)

### `other`

```

bool InExpression::Eq(const BaseExpression &other_base) const {
    if (other_base.type() != ExpressionType::kIn) {
```

[↑ Back to docs](in_expression_impl_cpp_docs.md)

### `other_base`

```

bool InExpression::Eq(const BaseExpression &other_base) const {
    if (other_base.type() != ExpressionType::kIn) {
```

[↑ Back to docs](in_expression_impl_cpp_docs.md)


## P

### `permissions`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](in_expression_impl_cpp_docs.md)


## R

### `required`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](in_expression_impl_cpp_docs.md)

### `reserved`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](in_expression_impl_cpp_docs.md)

### `return`

```

    return op.str();
}
```

[↑ Back to docs](in_expression_impl_cpp_docs.md)

### `rights`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](in_expression_impl_cpp_docs.md)


## S

### `See`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](in_expression_impl_cpp_docs.md)

### `set_`

```
    : BaseExpression(ExpressionType::kIn, arguments), left_operand_ptr_(std::move(left_operand)), in_type_(in_type),
      set_(left_operand_ptr_->Typ...
```

[↑ Back to docs](in_expression_impl_cpp_docs.md)

### `shared_ptr`

```

InExpression::InExpression(InType in_type, std::shared_ptr<BaseExpression> left_operand, std::vector<std::shared_ptr<BaseExpression>> arguments)
    ...
```

[↑ Back to docs](in_expression_impl_cpp_docs.md)

### `size`

```
    }
    if (arguments_.size() != other.arguments_.size()) {
        return false;
```

[↑ Back to docs](in_expression_impl_cpp_docs.md)

### `size_t`

```
    }
    for (size_t i = 0; i < arguments_.size(); ++i) {
        if (!arguments_[i]->Eq(*other.arguments_[i])) {
```

[↑ Back to docs](in_expression_impl_cpp_docs.md)

### `software`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](in_expression_impl_cpp_docs.md)

### `specific`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](in_expression_impl_cpp_docs.md)

### `static_cast`

```
    }
    const auto &other = static_cast<const InExpression &>(other_base);
    if (in_type_ != other.in_type_) {
```

[↑ Back to docs](in_expression_impl_cpp_docs.md)

### `std`

```

import std;

```

[↑ Back to docs](in_expression_impl_cpp_docs.md)

### `str`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](in_expression_impl_cpp_docs.md)

### `string`

```

std::string InExpression::ToString() const {

```

[↑ Back to docs](in_expression_impl_cpp_docs.md)

### `stringstream`

```

    std::stringstream op;

```

[↑ Back to docs](in_expression_impl_cpp_docs.md)

### `switch`

```

    switch (in_type_) {
        case InType::kIn: {
```

[↑ Back to docs](in_expression_impl_cpp_docs.md)


## T

### `ToString`

```

std::string InExpression::ToString() const {

```

[↑ Back to docs](in_expression_impl_cpp_docs.md)

### `Type`

```

InExpression::InExpression(InType in_type, std::shared_ptr<BaseExpression> left_operand, std::vector<std::shared_ptr<BaseExpression>> arguments)
    ...
```

[↑ Back to docs](in_expression_impl_cpp_docs.md)

### `the`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](in_expression_impl_cpp_docs.md)

### `this`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](in_expression_impl_cpp_docs.md)

### `true`

```
    }
    return true;
}
```

[↑ Back to docs](in_expression_impl_cpp_docs.md)

### `type`

```

import :expression_type;

```

[↑ Back to docs](in_expression_impl_cpp_docs.md)


## U

### `Unknown`

```
        default: {
            UnrecoverableError("Unknown IN operator type.");
            break;
```

[↑ Back to docs](in_expression_impl_cpp_docs.md)

### `Unless`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](in_expression_impl_cpp_docs.md)

### `UnrecoverableError`

```
        default: {
            UnrecoverableError("Unknown IN operator type.");
            break;
```

[↑ Back to docs](in_expression_impl_cpp_docs.md)

### `u64`

```

u64 InExpression::Hash() const {
    auto h = left_operand_ptr_->Hash();
```

[↑ Back to docs](in_expression_impl_cpp_docs.md)

### `under`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](in_expression_impl_cpp_docs.md)

### `use`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](in_expression_impl_cpp_docs.md)


## V

### `Version`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](in_expression_impl_cpp_docs.md)

### `vector`

```

InExpression::InExpression(InType in_type, std::shared_ptr<BaseExpression> left_operand, std::vector<std::shared_ptr<BaseExpression>> arguments)
    ...
```

[↑ Back to docs](in_expression_impl_cpp_docs.md)


## W

### `WARRANTIES`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](in_expression_impl_cpp_docs.md)

### `WITHOUT`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](in_expression_impl_cpp_docs.md)

### `with`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](in_expression_impl_cpp_docs.md)

### `writing`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](in_expression_impl_cpp_docs.md)

### `www`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](in_expression_impl_cpp_docs.md)


## Y

### `You`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](in_expression_impl_cpp_docs.md)

### `you`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](in_expression_impl_cpp_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
