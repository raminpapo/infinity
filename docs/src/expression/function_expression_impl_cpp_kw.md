# Keywords Index: function_expression_impl.cpp

**Source:** `src/expression/function_expression_impl.cpp`
**Total Keywords:** 107

---


## A

### `ANY`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](function_expression_impl_cpp_docs.md)

### `All`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](function_expression_impl_cpp_docs.md)

### `Apache`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](function_expression_impl_cpp_docs.md)

### `agreed`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](function_expression_impl_cpp_docs.md)

### `alias_`

```
std::string FunctionExpression::ToString() const {
    if (!alias_.empty()) {
        return alias_;
```

[↑ Back to docs](function_expression_impl_cpp_docs.md)

### `and`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](function_expression_impl_cpp_docs.md)

### `apache`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](function_expression_impl_cpp_docs.md)

### `applicable`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](function_expression_impl_cpp_docs.md)

### `arg`

```

FunctionExpression::FunctionExpression(ScalarFunction function, std::vector<std::shared_ptr<BaseExpression>> arguments)
    : BaseExpression(Expressi...
```

[↑ Back to docs](function_expression_impl_cpp_docs.md)

### `argument`

```

FunctionExpression::FunctionExpression(ScalarFunction function, std::vector<std::shared_ptr<BaseExpression>> arguments)
    : BaseExpression(Expressi...
```

[↑ Back to docs](function_expression_impl_cpp_docs.md)

### `arguments`

```

FunctionExpression::FunctionExpression(ScalarFunction function, std::vector<std::shared_ptr<BaseExpression>> arguments)
    : BaseExpression(Expressi...
```

[↑ Back to docs](function_expression_impl_cpp_docs.md)

### `arguments_`

```
    : BaseExpression(ExpressionType::kFunction, std::move(arguments)), func_(std::move(function)) {
    if (arguments_.size() == 0) {
        nullary_...
```

[↑ Back to docs](function_expression_impl_cpp_docs.md)

### `arguments_count`

```
    } else {
        auto arguments_count = arguments_.size();
        for (size_t i = 0; i < arguments_count - 1; ++i) {
```

[↑ Back to docs](function_expression_impl_cpp_docs.md)

### `auto`

```
    } else {
        auto arguments_count = arguments_.size();
        for (size_t i = 0; i < arguments_count - 1; ++i) {
```

[↑ Back to docs](function_expression_impl_cpp_docs.md)


## B

### `BASIS`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](function_expression_impl_cpp_docs.md)

### `BaseExpression`

```

FunctionExpression::FunctionExpression(ScalarFunction function, std::vector<std::shared_ptr<BaseExpression>> arguments)
    : BaseExpression(Expressi...
```

[↑ Back to docs](function_expression_impl_cpp_docs.md)

### `Binary`

```
    if (arguments_.size() == 2) {
        // Binary argument function
        ss << '(' << arguments_.at(0)->Name() << " " << func_.name() << " " << a...
```

[↑ Back to docs](function_expression_impl_cpp_docs.md)

### `back`

```
        }
        ss << arguments_.back()->Name() << ")";
    }
```

[↑ Back to docs](function_expression_impl_cpp_docs.md)

### `bool`

```

bool FunctionExpression::Eq(const BaseExpression &other_base) const {
    if (other_base.type() != ExpressionType::kFunction) {
```

[↑ Back to docs](function_expression_impl_cpp_docs.md)


## C

### `CONDITIONS`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](function_expression_impl_cpp_docs.md)

### `Copyright`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](function_expression_impl_cpp_docs.md)

### `compliance`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](function_expression_impl_cpp_docs.md)

### `const`

```

std::string FunctionExpression::ToString() const {
    if (!alias_.empty()) {
```

[↑ Back to docs](function_expression_impl_cpp_docs.md)

### `copy`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](function_expression_impl_cpp_docs.md)


## D

### `distributed`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](function_expression_impl_cpp_docs.md)


## E

### `ExpressionType`

```
FunctionExpression::FunctionExpression(ScalarFunction function, std::vector<std::shared_ptr<BaseExpression>> arguments)
    : BaseExpression(Expressio...
```

[↑ Back to docs](function_expression_impl_cpp_docs.md)

### `either`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](function_expression_impl_cpp_docs.md)

### `else`

```
        ss << ")";
    } else {
        auto arguments_count = arguments_.size();
```

[↑ Back to docs](function_expression_impl_cpp_docs.md)

### `empty`

```
std::string FunctionExpression::ToString() const {
    if (!alias_.empty()) {
        return alias_;
```

[↑ Back to docs](function_expression_impl_cpp_docs.md)

### `except`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](function_expression_impl_cpp_docs.md)

### `express`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](function_expression_impl_cpp_docs.md)

### `expression_type`

```

import :expression_type;
import :scalar_function;
```

[↑ Back to docs](function_expression_impl_cpp_docs.md)


## F

### `FunctionExpression`

```

FunctionExpression::FunctionExpression(ScalarFunction function, std::vector<std::shared_ptr<BaseExpression>> arguments)
    : BaseExpression(Expressi...
```

[↑ Back to docs](function_expression_impl_cpp_docs.md)

### `false`

```
    if (other_base.type() != ExpressionType::kFunction) {
        return false;
    }
```

[↑ Back to docs](function_expression_impl_cpp_docs.md)

### `file`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](function_expression_impl_cpp_docs.md)

### `for`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](function_expression_impl_cpp_docs.md)

### `func_`

```
FunctionExpression::FunctionExpression(ScalarFunction function, std::vector<std::shared_ptr<BaseExpression>> arguments)
    : BaseExpression(Expressio...
```

[↑ Back to docs](function_expression_impl_cpp_docs.md)

### `function`

```

module infinity_core:function_expression.impl;

```

[↑ Back to docs](function_expression_impl_cpp_docs.md)

### `function_expression`

```

module infinity_core:function_expression.impl;

```

[↑ Back to docs](function_expression_impl_cpp_docs.md)


## G

### `governing`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](function_expression_impl_cpp_docs.md)


## H

### `Hash`

```

u64 FunctionExpression::Hash() const {
    u64 h = 0;
```

[↑ Back to docs](function_expression_impl_cpp_docs.md)

### `https`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](function_expression_impl_cpp_docs.md)


## I

### `Inc`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](function_expression_impl_cpp_docs.md)

### `InfiniFlow`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](function_expression_impl_cpp_docs.md)

### `impl`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](function_expression_impl_cpp_docs.md)

### `implied`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](function_expression_impl_cpp_docs.md)

### `import`

```

import :function_expression;

```

[↑ Back to docs](function_expression_impl_cpp_docs.md)

### `infinity`

```

module infinity_core:function_expression.impl;

```

[↑ Back to docs](function_expression_impl_cpp_docs.md)

### `infinity_core`

```

module infinity_core:function_expression.impl;

```

[↑ Back to docs](function_expression_impl_cpp_docs.md)


## K

### `KIND`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](function_expression_impl_cpp_docs.md)


## L

### `LICENSE`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](function_expression_impl_cpp_docs.md)

### `License`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](function_expression_impl_cpp_docs.md)

### `Licensed`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](function_expression_impl_cpp_docs.md)

### `language`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](function_expression_impl_cpp_docs.md)

### `law`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](function_expression_impl_cpp_docs.md)

### `licenses`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](function_expression_impl_cpp_docs.md)

### `limitations`

```
// See the License for the specific language governing permissions and
// limitations under the License.

```

[↑ Back to docs](function_expression_impl_cpp_docs.md)


## M

### `may`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](function_expression_impl_cpp_docs.md)

### `module`

```

module;

```

[↑ Back to docs](function_expression_impl_cpp_docs.md)

### `move`

```
FunctionExpression::FunctionExpression(ScalarFunction function, std::vector<std::shared_ptr<BaseExpression>> arguments)
    : BaseExpression(Expressio...
```

[↑ Back to docs](function_expression_impl_cpp_docs.md)


## N

### `Name`

```
        // Unary argument function
        ss << func_.name() << '(' << arguments_.at(0)->Name() << ")";
        return ss.str();
```

[↑ Back to docs](function_expression_impl_cpp_docs.md)

### `name`

```

namespace infinity {

```

[↑ Back to docs](function_expression_impl_cpp_docs.md)

### `namespace`

```

namespace infinity {

```

[↑ Back to docs](function_expression_impl_cpp_docs.md)

### `not`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](function_expression_impl_cpp_docs.md)

### `nullary_`

```
    if (arguments_.size() == 0) {
        nullary_ = true;
    }
```

[↑ Back to docs](function_expression_impl_cpp_docs.md)


## O

### `obtain`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](function_expression_impl_cpp_docs.md)

### `org`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](function_expression_impl_cpp_docs.md)

### `other`

```

bool FunctionExpression::Eq(const BaseExpression &other_base) const {
    if (other_base.type() != ExpressionType::kFunction) {
```

[↑ Back to docs](function_expression_impl_cpp_docs.md)

### `other_base`

```

bool FunctionExpression::Eq(const BaseExpression &other_base) const {
    if (other_base.type() != ExpressionType::kFunction) {
```

[↑ Back to docs](function_expression_impl_cpp_docs.md)


## P

### `permissions`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](function_expression_impl_cpp_docs.md)


## R

### `required`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](function_expression_impl_cpp_docs.md)

### `reserved`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](function_expression_impl_cpp_docs.md)

### `return`

```
    if (!alias_.empty()) {
        return alias_;
    }
```

[↑ Back to docs](function_expression_impl_cpp_docs.md)

### `rights`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](function_expression_impl_cpp_docs.md)


## S

### `ScalarFunction`

```

FunctionExpression::FunctionExpression(ScalarFunction function, std::vector<std::shared_ptr<BaseExpression>> arguments)
    : BaseExpression(Expressi...
```

[↑ Back to docs](function_expression_impl_cpp_docs.md)

### `See`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](function_expression_impl_cpp_docs.md)

### `scalar_function`

```
import :expression_type;
import :scalar_function;

```

[↑ Back to docs](function_expression_impl_cpp_docs.md)

### `shared_ptr`

```

FunctionExpression::FunctionExpression(ScalarFunction function, std::vector<std::shared_ptr<BaseExpression>> arguments)
    : BaseExpression(Expressi...
```

[↑ Back to docs](function_expression_impl_cpp_docs.md)

### `size`

```
    : BaseExpression(ExpressionType::kFunction, std::move(arguments)), func_(std::move(function)) {
    if (arguments_.size() == 0) {
        nullary_...
```

[↑ Back to docs](function_expression_impl_cpp_docs.md)

### `size_t`

```
        auto arguments_count = arguments_.size();
        for (size_t i = 0; i < arguments_count - 1; ++i) {
            ss << arguments_[i]->Name() <...
```

[↑ Back to docs](function_expression_impl_cpp_docs.md)

### `software`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](function_expression_impl_cpp_docs.md)

### `specific`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](function_expression_impl_cpp_docs.md)

### `ss`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](function_expression_impl_cpp_docs.md)

### `static_cast`

```
    }
    const auto &other = static_cast<const FunctionExpression &>(other_base);
    if (!func_.Eq(other.func_)) {
```

[↑ Back to docs](function_expression_impl_cpp_docs.md)

### `std`

```

import std;

```

[↑ Back to docs](function_expression_impl_cpp_docs.md)

### `str`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](function_expression_impl_cpp_docs.md)

### `string`

```

std::string FunctionExpression::ToString() const {
    if (!alias_.empty()) {
```

[↑ Back to docs](function_expression_impl_cpp_docs.md)

### `stringstream`

```

    std::stringstream ss;
    if (arguments_.size() == 1) {
```

[↑ Back to docs](function_expression_impl_cpp_docs.md)


## T

### `ToString`

```

std::string FunctionExpression::ToString() const {
    if (!alias_.empty()) {
```

[↑ Back to docs](function_expression_impl_cpp_docs.md)

### `the`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](function_expression_impl_cpp_docs.md)

### `this`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](function_expression_impl_cpp_docs.md)

### `true`

```
    if (arguments_.size() == 0) {
        nullary_ = true;
    }
```

[↑ Back to docs](function_expression_impl_cpp_docs.md)

### `type`

```

import :expression_type;
import :scalar_function;
```

[↑ Back to docs](function_expression_impl_cpp_docs.md)


## U

### `Unary`

```
    if (arguments_.size() == 1) {
        // Unary argument function
        ss << func_.name() << '(' << arguments_.at(0)->Name() << ")";
```

[↑ Back to docs](function_expression_impl_cpp_docs.md)

### `Unless`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](function_expression_impl_cpp_docs.md)

### `u64`

```

u64 FunctionExpression::Hash() const {
    u64 h = 0;
```

[↑ Back to docs](function_expression_impl_cpp_docs.md)

### `under`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](function_expression_impl_cpp_docs.md)

### `use`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](function_expression_impl_cpp_docs.md)


## V

### `Version`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](function_expression_impl_cpp_docs.md)

### `vector`

```

FunctionExpression::FunctionExpression(ScalarFunction function, std::vector<std::shared_ptr<BaseExpression>> arguments)
    : BaseExpression(Expressi...
```

[↑ Back to docs](function_expression_impl_cpp_docs.md)


## W

### `WARRANTIES`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](function_expression_impl_cpp_docs.md)

### `WITHOUT`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](function_expression_impl_cpp_docs.md)

### `with`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](function_expression_impl_cpp_docs.md)

### `writing`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](function_expression_impl_cpp_docs.md)

### `www`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](function_expression_impl_cpp_docs.md)


## Y

### `You`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](function_expression_impl_cpp_docs.md)

### `you`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](function_expression_impl_cpp_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
