# Keywords Index: value_expression.cppm

**Source:** `src/expression/value_expression.cppm`
**Total Keywords:** 99

---


## A

### `ANY`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](value_expression_cppm_docs.md)

### `All`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](value_expression_cppm_docs.md)

### `Apache`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](value_expression_cppm_docs.md)

### `AppendToChunk`

```

    inline void AppendToChunk(std::shared_ptr<ColumnVector> &column_vector) { column_vector->AppendValue(value_); }

```

[↑ Back to docs](value_expression_cppm_docs.md)

### `AppendValue`

```

    inline void AppendToChunk(std::shared_ptr<ColumnVector> &column_vector) { column_vector->AppendValue(value_); }

```

[↑ Back to docs](value_expression_cppm_docs.md)

### `agreed`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](value_expression_cppm_docs.md)

### `and`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](value_expression_cppm_docs.md)

### `apache`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](value_expression_cppm_docs.md)

### `applicable`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](value_expression_cppm_docs.md)


## B

### `BASIS`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](value_expression_cppm_docs.md)

### `BaseExpression`

```

export class ValueExpression : public BaseExpression {
public:
```

[↑ Back to docs](value_expression_cppm_docs.md)

### `base_expression`

```

import :base_expression;
import :bound_select_statement;
```

[↑ Back to docs](value_expression_cppm_docs.md)

### `bool`

```

    bool Eq(const BaseExpression &other) const override;

```

[↑ Back to docs](value_expression_cppm_docs.md)

### `bound_select_statement`

```
import :base_expression;
import :bound_select_statement;
import :column_vector;
```

[↑ Back to docs](value_expression_cppm_docs.md)


## C

### `CONDITIONS`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](value_expression_cppm_docs.md)

### `ColumnVector`

```

    inline void AppendToChunk(std::shared_ptr<ColumnVector> &column_vector) { column_vector->AppendValue(value_); }

```

[↑ Back to docs](value_expression_cppm_docs.md)

### `Copyright`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](value_expression_cppm_docs.md)

### `class`

```

export class ValueExpression : public BaseExpression {
public:
```

[↑ Back to docs](value_expression_cppm_docs.md)

### `column_vector`

```
import :bound_select_statement;
import :column_vector;
import :expression_type;
```

[↑ Back to docs](value_expression_cppm_docs.md)

### `compliance`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](value_expression_cppm_docs.md)

### `const`

```

    std::string ToString() const override;

```

[↑ Back to docs](value_expression_cppm_docs.md)

### `copy`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](value_expression_cppm_docs.md)


## D

### `DataType`

```

    inline DataType Type() const override { return value_.type(); }

```

[↑ Back to docs](value_expression_cppm_docs.md)

### `data_type`

```
import internal_types;
import data_type;

```

[↑ Back to docs](value_expression_cppm_docs.md)

### `distributed`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](value_expression_cppm_docs.md)


## E

### `ExpressionType`

```
public:
    explicit ValueExpression(Value value) : BaseExpression(ExpressionType::kValue, {}), value_(std::move(value)) {}

```

[↑ Back to docs](value_expression_cppm_docs.md)

### `either`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](value_expression_cppm_docs.md)

### `except`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](value_expression_cppm_docs.md)

### `explicit`

```
public:
    explicit ValueExpression(Value value) : BaseExpression(ExpressionType::kValue, {}), value_(std::move(value)) {}

```

[↑ Back to docs](value_expression_cppm_docs.md)

### `export`

```

export module infinity_core:value_expression;

```

[↑ Back to docs](value_expression_cppm_docs.md)

### `express`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](value_expression_cppm_docs.md)

### `expression_type`

```
import :column_vector;
import :expression_type;
import :value;
```

[↑ Back to docs](value_expression_cppm_docs.md)


## F

### `file`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](value_expression_cppm_docs.md)

### `for`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](value_expression_cppm_docs.md)


## G

### `GetValue`

```

    const Value &GetValue() const { return value_; }

```

[↑ Back to docs](value_expression_cppm_docs.md)

### `governing`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](value_expression_cppm_docs.md)


## H

### `Hash`

```

    u64 Hash() const override;

```

[↑ Back to docs](value_expression_cppm_docs.md)

### `https`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](value_expression_cppm_docs.md)


## I

### `Inc`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](value_expression_cppm_docs.md)

### `InfiniFlow`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](value_expression_cppm_docs.md)

### `implied`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](value_expression_cppm_docs.md)

### `import`

```

import :base_expression;
import :bound_select_statement;
```

[↑ Back to docs](value_expression_cppm_docs.md)

### `infinity`

```

export module infinity_core:value_expression;

```

[↑ Back to docs](value_expression_cppm_docs.md)

### `infinity_core`

```

export module infinity_core:value_expression;

```

[↑ Back to docs](value_expression_cppm_docs.md)

### `inline`

```

    inline DataType Type() const override { return value_.type(); }

```

[↑ Back to docs](value_expression_cppm_docs.md)

### `internal_types`

```

import internal_types;
import data_type;
```

[↑ Back to docs](value_expression_cppm_docs.md)


## K

### `KIND`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](value_expression_cppm_docs.md)


## L

### `LICENSE`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](value_expression_cppm_docs.md)

### `License`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](value_expression_cppm_docs.md)

### `Licensed`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](value_expression_cppm_docs.md)

### `language`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](value_expression_cppm_docs.md)

### `law`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](value_expression_cppm_docs.md)

### `licenses`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](value_expression_cppm_docs.md)

### `limitations`

```
// See the License for the specific language governing permissions and
// limitations under the License.

```

[↑ Back to docs](value_expression_cppm_docs.md)


## M

### `may`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](value_expression_cppm_docs.md)

### `module`

```

export module infinity_core:value_expression;

```

[↑ Back to docs](value_expression_cppm_docs.md)

### `move`

```
public:
    explicit ValueExpression(Value value) : BaseExpression(ExpressionType::kValue, {}), value_(std::move(value)) {}

```

[↑ Back to docs](value_expression_cppm_docs.md)


## N

### `namespace`

```

namespace infinity {

```

[↑ Back to docs](value_expression_cppm_docs.md)

### `not`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](value_expression_cppm_docs.md)


## O

### `obtain`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](value_expression_cppm_docs.md)

### `org`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](value_expression_cppm_docs.md)

### `other`

```

    bool Eq(const BaseExpression &other) const override;

```

[↑ Back to docs](value_expression_cppm_docs.md)

### `override`

```

    std::string ToString() const override;

```

[↑ Back to docs](value_expression_cppm_docs.md)


## P

### `permissions`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](value_expression_cppm_docs.md)

### `private`

```

private:
    Value value_;
```

[↑ Back to docs](value_expression_cppm_docs.md)

### `public`

```

export class ValueExpression : public BaseExpression {
public:
```

[↑ Back to docs](value_expression_cppm_docs.md)


## R

### `required`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](value_expression_cppm_docs.md)

### `reserved`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](value_expression_cppm_docs.md)

### `return`

```

    inline DataType Type() const override { return value_.type(); }

```

[↑ Back to docs](value_expression_cppm_docs.md)

### `rights`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](value_expression_cppm_docs.md)


## S

### `See`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](value_expression_cppm_docs.md)

### `shared_ptr`

```

    inline void AppendToChunk(std::shared_ptr<ColumnVector> &column_vector) { column_vector->AppendValue(value_); }

```

[↑ Back to docs](value_expression_cppm_docs.md)

### `software`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](value_expression_cppm_docs.md)

### `specific`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](value_expression_cppm_docs.md)

### `std`

```
public:
    explicit ValueExpression(Value value) : BaseExpression(ExpressionType::kValue, {}), value_(std::move(value)) {}

```

[↑ Back to docs](value_expression_cppm_docs.md)

### `string`

```

    std::string ToString() const override;

```

[↑ Back to docs](value_expression_cppm_docs.md)


## T

### `ToString`

```

    std::string ToString() const override;

```

[↑ Back to docs](value_expression_cppm_docs.md)

### `Type`

```
public:
    explicit ValueExpression(Value value) : BaseExpression(ExpressionType::kValue, {}), value_(std::move(value)) {}

```

[↑ Back to docs](value_expression_cppm_docs.md)

### `the`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](value_expression_cppm_docs.md)

### `this`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](value_expression_cppm_docs.md)

### `type`

```
import :column_vector;
import :expression_type;
import :value;
```

[↑ Back to docs](value_expression_cppm_docs.md)


## U

### `Unless`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](value_expression_cppm_docs.md)

### `u64`

```

    u64 Hash() const override;

```

[↑ Back to docs](value_expression_cppm_docs.md)

### `under`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](value_expression_cppm_docs.md)

### `use`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](value_expression_cppm_docs.md)


## V

### `Value`

```

export class ValueExpression : public BaseExpression {
public:
```

[↑ Back to docs](value_expression_cppm_docs.md)

### `ValueExpression`

```

export class ValueExpression : public BaseExpression {
public:
```

[↑ Back to docs](value_expression_cppm_docs.md)

### `Version`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](value_expression_cppm_docs.md)

### `value`

```

export module infinity_core:value_expression;

```

[↑ Back to docs](value_expression_cppm_docs.md)

### `value_`

```

export module infinity_core:value_expression;

```

[↑ Back to docs](value_expression_cppm_docs.md)

### `value_expression`

```

export module infinity_core:value_expression;

```

[↑ Back to docs](value_expression_cppm_docs.md)

### `void`

```

    inline void AppendToChunk(std::shared_ptr<ColumnVector> &column_vector) { column_vector->AppendValue(value_); }

```

[↑ Back to docs](value_expression_cppm_docs.md)


## W

### `WARRANTIES`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](value_expression_cppm_docs.md)

### `WITHOUT`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](value_expression_cppm_docs.md)

### `with`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](value_expression_cppm_docs.md)

### `writing`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](value_expression_cppm_docs.md)

### `www`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](value_expression_cppm_docs.md)


## Y

### `You`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](value_expression_cppm_docs.md)

### `you`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](value_expression_cppm_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
