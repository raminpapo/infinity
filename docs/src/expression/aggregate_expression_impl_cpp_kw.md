# Keywords Index: aggregate_expression_impl.cpp

**Source:** `src/expression/aggregate_expression_impl.cpp`
**Total Keywords:** 96

---


## A

### `ANY`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](aggregate_expression_impl_cpp_docs.md)

### `AggregateExpression`

```

AggregateExpression::AggregateExpression(AggregateFunction aggregate_function, std::vector<std::shared_ptr<BaseExpression>> arguments)
    : BaseExpr...
```

[↑ Back to docs](aggregate_expression_impl_cpp_docs.md)

### `AggregateFunction`

```

AggregateExpression::AggregateExpression(AggregateFunction aggregate_function, std::vector<std::shared_ptr<BaseExpression>> arguments)
    : BaseExpr...
```

[↑ Back to docs](aggregate_expression_impl_cpp_docs.md)

### `All`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](aggregate_expression_impl_cpp_docs.md)

### `Apache`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](aggregate_expression_impl_cpp_docs.md)

### `aggregate_expression`

```

module infinity_core:aggregate_expression.impl;

```

[↑ Back to docs](aggregate_expression_impl_cpp_docs.md)

### `aggregate_function`

```
import :expression_type;
import :aggregate_function;
import :aggregate_expression;
```

[↑ Back to docs](aggregate_expression_impl_cpp_docs.md)

### `aggregate_function_`

```
AggregateExpression::AggregateExpression(AggregateFunction aggregate_function, std::vector<std::shared_ptr<BaseExpression>> arguments)
    : BaseExpre...
```

[↑ Back to docs](aggregate_expression_impl_cpp_docs.md)

### `agreed`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](aggregate_expression_impl_cpp_docs.md)

### `and`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](aggregate_expression_impl_cpp_docs.md)

### `apache`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](aggregate_expression_impl_cpp_docs.md)

### `applicable`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](aggregate_expression_impl_cpp_docs.md)

### `arguments`

```

AggregateExpression::AggregateExpression(AggregateFunction aggregate_function, std::vector<std::shared_ptr<BaseExpression>> arguments)
    : BaseExpr...
```

[↑ Back to docs](aggregate_expression_impl_cpp_docs.md)

### `arguments_`

```
    ss << aggregate_function_.name() << "(";
    if (arguments_.empty()) {
        ss << ")";
```

[↑ Back to docs](aggregate_expression_impl_cpp_docs.md)

### `arguments_count`

```
    } else {
        size_t arguments_count = arguments_.size();
        for (size_t i = 0; i < arguments_count - 1; ++i) {
```

[↑ Back to docs](aggregate_expression_impl_cpp_docs.md)


## B

### `BASIS`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](aggregate_expression_impl_cpp_docs.md)

### `BaseExpression`

```

AggregateExpression::AggregateExpression(AggregateFunction aggregate_function, std::vector<std::shared_ptr<BaseExpression>> arguments)
    : BaseExpr...
```

[↑ Back to docs](aggregate_expression_impl_cpp_docs.md)

### `back`

```
        }
        ss << arguments_.back()->Name() << ")";
    }
```

[↑ Back to docs](aggregate_expression_impl_cpp_docs.md)

### `bool`

```

bool AggregateExpression::IsCountStar() const { return false; }

```

[↑ Back to docs](aggregate_expression_impl_cpp_docs.md)


## C

### `CONDITIONS`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](aggregate_expression_impl_cpp_docs.md)

### `Copyright`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](aggregate_expression_impl_cpp_docs.md)

### `compliance`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](aggregate_expression_impl_cpp_docs.md)

### `const`

```

bool AggregateExpression::IsCountStar() const { return false; }

```

[↑ Back to docs](aggregate_expression_impl_cpp_docs.md)

### `copy`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](aggregate_expression_impl_cpp_docs.md)


## D

### `DataType`

```

DataType AggregateExpression::Type() const { return aggregate_function_.return_type(); }

```

[↑ Back to docs](aggregate_expression_impl_cpp_docs.md)

### `data_type`

```

import data_type;

```

[↑ Back to docs](aggregate_expression_impl_cpp_docs.md)

### `distributed`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](aggregate_expression_impl_cpp_docs.md)


## E

### `ExpressionType`

```
AggregateExpression::AggregateExpression(AggregateFunction aggregate_function, std::vector<std::shared_ptr<BaseExpression>> arguments)
    : BaseExpre...
```

[↑ Back to docs](aggregate_expression_impl_cpp_docs.md)

### `either`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](aggregate_expression_impl_cpp_docs.md)

### `else`

```
        ss << ")";
    } else {
        size_t arguments_count = arguments_.size();
```

[↑ Back to docs](aggregate_expression_impl_cpp_docs.md)

### `empty`

```
    ss << aggregate_function_.name() << "(";
    if (arguments_.empty()) {
        ss << ")";
```

[↑ Back to docs](aggregate_expression_impl_cpp_docs.md)

### `except`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](aggregate_expression_impl_cpp_docs.md)

### `express`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](aggregate_expression_impl_cpp_docs.md)

### `expression_type`

```

import :expression_type;
import :aggregate_function;
```

[↑ Back to docs](aggregate_expression_impl_cpp_docs.md)


## F

### `false`

```

bool AggregateExpression::IsCountStar() const { return false; }

```

[↑ Back to docs](aggregate_expression_impl_cpp_docs.md)

### `file`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](aggregate_expression_impl_cpp_docs.md)

### `for`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](aggregate_expression_impl_cpp_docs.md)


## G

### `governing`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](aggregate_expression_impl_cpp_docs.md)


## H

### `https`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](aggregate_expression_impl_cpp_docs.md)


## I

### `Inc`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](aggregate_expression_impl_cpp_docs.md)

### `InfiniFlow`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](aggregate_expression_impl_cpp_docs.md)

### `IsCountStar`

```

bool AggregateExpression::IsCountStar() const { return false; }

```

[↑ Back to docs](aggregate_expression_impl_cpp_docs.md)

### `impl`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](aggregate_expression_impl_cpp_docs.md)

### `implied`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](aggregate_expression_impl_cpp_docs.md)

### `import`

```

import :aggregate_expression;

```

[↑ Back to docs](aggregate_expression_impl_cpp_docs.md)

### `infinity`

```

module infinity_core:aggregate_expression.impl;

```

[↑ Back to docs](aggregate_expression_impl_cpp_docs.md)

### `infinity_core`

```

module infinity_core:aggregate_expression.impl;

```

[↑ Back to docs](aggregate_expression_impl_cpp_docs.md)


## K

### `KIND`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](aggregate_expression_impl_cpp_docs.md)


## L

### `LICENSE`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](aggregate_expression_impl_cpp_docs.md)

### `License`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](aggregate_expression_impl_cpp_docs.md)

### `Licensed`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](aggregate_expression_impl_cpp_docs.md)

### `language`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](aggregate_expression_impl_cpp_docs.md)

### `law`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](aggregate_expression_impl_cpp_docs.md)

### `licenses`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](aggregate_expression_impl_cpp_docs.md)

### `limitations`

```
// See the License for the specific language governing permissions and
// limitations under the License.

```

[↑ Back to docs](aggregate_expression_impl_cpp_docs.md)


## M

### `may`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](aggregate_expression_impl_cpp_docs.md)

### `module`

```

module;

```

[↑ Back to docs](aggregate_expression_impl_cpp_docs.md)

### `move`

```
AggregateExpression::AggregateExpression(AggregateFunction aggregate_function, std::vector<std::shared_ptr<BaseExpression>> arguments)
    : BaseExpre...
```

[↑ Back to docs](aggregate_expression_impl_cpp_docs.md)


## N

### `Name`

```
        for (size_t i = 0; i < arguments_count - 1; ++i) {
            ss << arguments_[i]->Name() << ", ";
        }
```

[↑ Back to docs](aggregate_expression_impl_cpp_docs.md)

### `name`

```

namespace infinity {

```

[↑ Back to docs](aggregate_expression_impl_cpp_docs.md)

### `namespace`

```

namespace infinity {

```

[↑ Back to docs](aggregate_expression_impl_cpp_docs.md)

### `not`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](aggregate_expression_impl_cpp_docs.md)


## O

### `obtain`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](aggregate_expression_impl_cpp_docs.md)

### `org`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](aggregate_expression_impl_cpp_docs.md)


## P

### `permissions`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](aggregate_expression_impl_cpp_docs.md)


## R

### `required`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](aggregate_expression_impl_cpp_docs.md)

### `reserved`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](aggregate_expression_impl_cpp_docs.md)

### `return`

```

bool AggregateExpression::IsCountStar() const { return false; }

```

[↑ Back to docs](aggregate_expression_impl_cpp_docs.md)

### `return_type`

```

DataType AggregateExpression::Type() const { return aggregate_function_.return_type(); }

```

[↑ Back to docs](aggregate_expression_impl_cpp_docs.md)

### `rights`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](aggregate_expression_impl_cpp_docs.md)


## S

### `See`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](aggregate_expression_impl_cpp_docs.md)

### `shared_ptr`

```

AggregateExpression::AggregateExpression(AggregateFunction aggregate_function, std::vector<std::shared_ptr<BaseExpression>> arguments)
    : BaseExpr...
```

[↑ Back to docs](aggregate_expression_impl_cpp_docs.md)

### `size`

```
    } else {
        size_t arguments_count = arguments_.size();
        for (size_t i = 0; i < arguments_count - 1; ++i) {
```

[↑ Back to docs](aggregate_expression_impl_cpp_docs.md)

### `size_t`

```
    } else {
        size_t arguments_count = arguments_.size();
        for (size_t i = 0; i < arguments_count - 1; ++i) {
```

[↑ Back to docs](aggregate_expression_impl_cpp_docs.md)

### `software`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](aggregate_expression_impl_cpp_docs.md)

### `specific`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](aggregate_expression_impl_cpp_docs.md)

### `std`

```

import std;

```

[↑ Back to docs](aggregate_expression_impl_cpp_docs.md)

### `str`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](aggregate_expression_impl_cpp_docs.md)

### `string`

```

std::string AggregateExpression::ToString() const {
    std::stringstream ss;
```

[↑ Back to docs](aggregate_expression_impl_cpp_docs.md)

### `stringstream`

```
std::string AggregateExpression::ToString() const {
    std::stringstream ss;
    ss << aggregate_function_.name() << "(";
```

[↑ Back to docs](aggregate_expression_impl_cpp_docs.md)


## T

### `ToString`

```

std::string AggregateExpression::ToString() const {
    std::stringstream ss;
```

[↑ Back to docs](aggregate_expression_impl_cpp_docs.md)

### `Type`

```
AggregateExpression::AggregateExpression(AggregateFunction aggregate_function, std::vector<std::shared_ptr<BaseExpression>> arguments)
    : BaseExpre...
```

[↑ Back to docs](aggregate_expression_impl_cpp_docs.md)

### `the`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](aggregate_expression_impl_cpp_docs.md)

### `this`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](aggregate_expression_impl_cpp_docs.md)


## U

### `Unless`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](aggregate_expression_impl_cpp_docs.md)

### `under`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](aggregate_expression_impl_cpp_docs.md)

### `use`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](aggregate_expression_impl_cpp_docs.md)


## V

### `Version`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](aggregate_expression_impl_cpp_docs.md)

### `vector`

```

AggregateExpression::AggregateExpression(AggregateFunction aggregate_function, std::vector<std::shared_ptr<BaseExpression>> arguments)
    : BaseExpr...
```

[↑ Back to docs](aggregate_expression_impl_cpp_docs.md)


## W

### `WARRANTIES`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](aggregate_expression_impl_cpp_docs.md)

### `WITHOUT`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](aggregate_expression_impl_cpp_docs.md)

### `with`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](aggregate_expression_impl_cpp_docs.md)

### `writing`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](aggregate_expression_impl_cpp_docs.md)

### `www`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](aggregate_expression_impl_cpp_docs.md)


## Y

### `You`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](aggregate_expression_impl_cpp_docs.md)

### `you`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](aggregate_expression_impl_cpp_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
