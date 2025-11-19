# Keywords Index: cast_expression_impl.cpp

**Source:** `src/expression/cast_expression_impl.cpp`
**Total Keywords:** 125

---


## A

### `ANY`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](cast_expression_impl_cpp_docs.md)

### `AddCastToType`

```

std::shared_ptr<BaseExpression> CastExpression::AddCastToType(const std::shared_ptr<BaseExpression> &source_expr_ptr, const DataType &target_type) {
...
```

[↑ Back to docs](cast_expression_impl_cpp_docs.md)

### `All`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](cast_expression_impl_cpp_docs.md)

### `Apache`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](cast_expression_impl_cpp_docs.md)

### `agreed`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](cast_expression_impl_cpp_docs.md)

### `and`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](cast_expression_impl_cpp_docs.md)

### `apache`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](cast_expression_impl_cpp_docs.md)

### `applicable`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](cast_expression_impl_cpp_docs.md)

### `arguments_`

```

std::string CastExpression::ToString() const { return fmt::format("Cast({} AS {})", arguments_[0]->Name(), target_type_.ToString()); }

```

[↑ Back to docs](cast_expression_impl_cpp_docs.md)

### `auto`

```
    }
    const auto &other = static_cast<const CastExpression &>(other_base);
    return func_.function == other.func_.function && arguments_[0]->Eq(...
```

[↑ Back to docs](cast_expression_impl_cpp_docs.md)


## B

### `BASIS`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](cast_expression_impl_cpp_docs.md)

### `BaseExpression`

```

std::shared_ptr<BaseExpression> CastExpression::AddCastToType(const std::shared_ptr<BaseExpression> &source_expr_ptr, const DataType &target_type) {
...
```

[↑ Back to docs](cast_expression_impl_cpp_docs.md)

### `BoundCastFunc`

```
    if (CastExpression::CanCast(source_expr_ptr->Type(), target_type)) {
        BoundCastFunc cast = CastFunction::GetBoundFunc(source_expr_ptr->Type...
```

[↑ Back to docs](cast_expression_impl_cpp_docs.md)

### `base_expression`

```
import :cast_expression;
import :base_expression;
import :infinity_exception;
```

[↑ Back to docs](cast_expression_impl_cpp_docs.md)

### `bool`

```

bool CastExpression::CanCast(const DataType &source, const DataType &target) {
    switch (target.type()) {
```

[↑ Back to docs](cast_expression_impl_cpp_docs.md)

### `bound_cast_func`

```
import :infinity_exception;
import :bound_cast_func;

```

[↑ Back to docs](cast_expression_impl_cpp_docs.md)


## C

### `CONDITIONS`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](cast_expression_impl_cpp_docs.md)

### `CanCast`

```

    if (CastExpression::CanCast(source_expr_ptr->Type(), target_type)) {
        BoundCastFunc cast = CastFunction::GetBoundFunc(source_expr_ptr->Typ...
```

[↑ Back to docs](cast_expression_impl_cpp_docs.md)

### `Cast`

```

std::shared_ptr<BaseExpression> CastExpression::AddCastToType(const std::shared_ptr<BaseExpression> &source_expr_ptr, const DataType &target_type) {
...
```

[↑ Back to docs](cast_expression_impl_cpp_docs.md)

### `CastExpression`

```

std::shared_ptr<BaseExpression> CastExpression::AddCastToType(const std::shared_ptr<BaseExpression> &source_expr_ptr, const DataType &target_type) {
...
```

[↑ Back to docs](cast_expression_impl_cpp_docs.md)

### `CastFunction`

```
    if (CastExpression::CanCast(source_expr_ptr->Type(), target_type)) {
        BoundCastFunc cast = CastFunction::GetBoundFunc(source_expr_ptr->Type...
```

[↑ Back to docs](cast_expression_impl_cpp_docs.md)

### `Copyright`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](cast_expression_impl_cpp_docs.md)

### `case`

```
    switch (target.type()) {
        case LogicalType::kNull:
        case LogicalType::kInvalid: {
```

[↑ Back to docs](cast_expression_impl_cpp_docs.md)

### `cast`

```

module infinity_core:cast_expression.impl;

```

[↑ Back to docs](cast_expression_impl_cpp_docs.md)

### `cast_expression`

```

module infinity_core:cast_expression.impl;

```

[↑ Back to docs](cast_expression_impl_cpp_docs.md)

### `cast_function`

```

import :cast_function;
import :status;
```

[↑ Back to docs](cast_expression_impl_cpp_docs.md)

### `compliance`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](cast_expression_impl_cpp_docs.md)

### `const`

```

std::shared_ptr<BaseExpression> CastExpression::AddCastToType(const std::shared_ptr<BaseExpression> &source_expr_ptr, const DataType &target_type) {
...
```

[↑ Back to docs](cast_expression_impl_cpp_docs.md)

### `copy`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](cast_expression_impl_cpp_docs.md)


## D

### `DataType`

```

std::shared_ptr<BaseExpression> CastExpression::AddCastToType(const std::shared_ptr<BaseExpression> &source_expr_ptr, const DataType &target_type) {
...
```

[↑ Back to docs](cast_expression_impl_cpp_docs.md)

### `data`

```

import data_type;
import logical_type;
```

[↑ Back to docs](cast_expression_impl_cpp_docs.md)

### `data_type`

```

import data_type;
import logical_type;
```

[↑ Back to docs](cast_expression_impl_cpp_docs.md)

### `default`

```
        }
        default:;
    }
```

[↑ Back to docs](cast_expression_impl_cpp_docs.md)

### `distributed`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](cast_expression_impl_cpp_docs.md)


## E

### `ExpressionType`

```
bool CastExpression::Eq(const BaseExpression &other_base) const {
    if (other_base.type() != ExpressionType::kCast) {
        return false;
```

[↑ Back to docs](cast_expression_impl_cpp_docs.md)

### `either`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](cast_expression_impl_cpp_docs.md)

### `else`

```
        return std::make_shared<CastExpression>(cast, source_expr_ptr, target_type);
    } else {
        RecoverableError(Status::NotSupportedTypeCon...
```

[↑ Back to docs](cast_expression_impl_cpp_docs.md)

### `except`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](cast_expression_impl_cpp_docs.md)

### `express`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](cast_expression_impl_cpp_docs.md)


## F

### `false`

```
                default:
                    return false;
            }
```

[↑ Back to docs](cast_expression_impl_cpp_docs.md)

### `file`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](cast_expression_impl_cpp_docs.md)

### `fmt`

```
        default: {
            UnrecoverableError(fmt::format("Invalid cast from {} to {}", source.ToString(), target.ToString()));
        }
```

[↑ Back to docs](cast_expression_impl_cpp_docs.md)

### `for`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](cast_expression_impl_cpp_docs.md)

### `format`

```
        default: {
            UnrecoverableError(fmt::format("Invalid cast from {} to {}", source.ToString(), target.ToString()));
        }
```

[↑ Back to docs](cast_expression_impl_cpp_docs.md)

### `from`

```
        default: {
            UnrecoverableError(fmt::format("Invalid cast from {} to {}", source.ToString(), target.ToString()));
        }
```

[↑ Back to docs](cast_expression_impl_cpp_docs.md)

### `func_`

```
    u64 h = 0;
    h ^= std::hash<size_t>()(reinterpret_cast<size_t>(func_.function));
    h ^= arguments_[0]->Hash();
```

[↑ Back to docs](cast_expression_impl_cpp_docs.md)

### `function`

```

import :cast_function;
import :status;
```

[↑ Back to docs](cast_expression_impl_cpp_docs.md)


## G

### `GetBoundFunc`

```
    if (CastExpression::CanCast(source_expr_ptr->Type(), target_type)) {
        BoundCastFunc cast = CastFunction::GetBoundFunc(source_expr_ptr->Type...
```

[↑ Back to docs](cast_expression_impl_cpp_docs.md)

### `governing`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](cast_expression_impl_cpp_docs.md)


## H

### `Hash`

```

u64 CastExpression::Hash() const {
    u64 h = 0;
```

[↑ Back to docs](cast_expression_impl_cpp_docs.md)

### `hash`

```
    u64 h = 0;
    h ^= std::hash<size_t>()(reinterpret_cast<size_t>(func_.function));
    h ^= arguments_[0]->Hash();
```

[↑ Back to docs](cast_expression_impl_cpp_docs.md)

### `https`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](cast_expression_impl_cpp_docs.md)


## I

### `Inc`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](cast_expression_impl_cpp_docs.md)

### `InfiniFlow`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](cast_expression_impl_cpp_docs.md)

### `Invalid`

```
        case LogicalType::kNull:
        case LogicalType::kInvalid: {
            UnrecoverableError("Invalid data type");
```

[↑ Back to docs](cast_expression_impl_cpp_docs.md)

### `impl`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](cast_expression_impl_cpp_docs.md)

### `implied`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](cast_expression_impl_cpp_docs.md)

### `import`

```

import :cast_expression;
import :base_expression;
```

[↑ Back to docs](cast_expression_impl_cpp_docs.md)

### `infinity`

```

module infinity_core:cast_expression.impl;

```

[↑ Back to docs](cast_expression_impl_cpp_docs.md)

### `infinity_core`

```

module infinity_core:cast_expression.impl;

```

[↑ Back to docs](cast_expression_impl_cpp_docs.md)

### `infinity_exception`

```
import :base_expression;
import :infinity_exception;
import :bound_cast_func;
```

[↑ Back to docs](cast_expression_impl_cpp_docs.md)


## K

### `KIND`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](cast_expression_impl_cpp_docs.md)


## L

### `LICENSE`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](cast_expression_impl_cpp_docs.md)

### `License`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](cast_expression_impl_cpp_docs.md)

### `Licensed`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](cast_expression_impl_cpp_docs.md)

### `LogicalType`

```
    switch (target.type()) {
        case LogicalType::kNull:
        case LogicalType::kInvalid: {
```

[↑ Back to docs](cast_expression_impl_cpp_docs.md)

### `language`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](cast_expression_impl_cpp_docs.md)

### `law`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](cast_expression_impl_cpp_docs.md)

### `licenses`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](cast_expression_impl_cpp_docs.md)

### `limitations`

```
// See the License for the specific language governing permissions and
// limitations under the License.

```

[↑ Back to docs](cast_expression_impl_cpp_docs.md)

### `logical_type`

```
import data_type;
import logical_type;

```

[↑ Back to docs](cast_expression_impl_cpp_docs.md)


## M

### `make_shared`

```
        BoundCastFunc cast = CastFunction::GetBoundFunc(source_expr_ptr->Type(), target_type);
        return std::make_shared<CastExpression>(cast, s...
```

[↑ Back to docs](cast_expression_impl_cpp_docs.md)

### `may`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](cast_expression_impl_cpp_docs.md)

### `module`

```

module;

```

[↑ Back to docs](cast_expression_impl_cpp_docs.md)


## N

### `Name`

```

std::string CastExpression::ToString() const { return fmt::format("Cast({} AS {})", arguments_[0]->Name(), target_type_.ToString()); }

```

[↑ Back to docs](cast_expression_impl_cpp_docs.md)

### `NotSupportedTypeConversion`

```
    } else {
        RecoverableError(Status::NotSupportedTypeConversion(source_expr_ptr->Type().ToString(), target_type.ToString()));
    }
```

[↑ Back to docs](cast_expression_impl_cpp_docs.md)

### `namespace`

```

namespace infinity {

```

[↑ Back to docs](cast_expression_impl_cpp_docs.md)

### `not`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](cast_expression_impl_cpp_docs.md)

### `nullptr`

```
    }
    return nullptr;
}
```

[↑ Back to docs](cast_expression_impl_cpp_docs.md)


## O

### `obtain`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](cast_expression_impl_cpp_docs.md)

### `org`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](cast_expression_impl_cpp_docs.md)

### `other`

```

bool CastExpression::Eq(const BaseExpression &other_base) const {
    if (other_base.type() != ExpressionType::kCast) {
```

[↑ Back to docs](cast_expression_impl_cpp_docs.md)

### `other_base`

```

bool CastExpression::Eq(const BaseExpression &other_base) const {
    if (other_base.type() != ExpressionType::kCast) {
```

[↑ Back to docs](cast_expression_impl_cpp_docs.md)


## P

### `permissions`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](cast_expression_impl_cpp_docs.md)


## R

### `RecoverableError`

```
    } else {
        RecoverableError(Status::NotSupportedTypeConversion(source_expr_ptr->Type().ToString(), target_type.ToString()));
    }
```

[↑ Back to docs](cast_expression_impl_cpp_docs.md)

### `reinterpret_cast`

```
    u64 h = 0;
    h ^= std::hash<size_t>()(reinterpret_cast<size_t>(func_.function));
    h ^= arguments_[0]->Hash();
```

[↑ Back to docs](cast_expression_impl_cpp_docs.md)

### `required`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](cast_expression_impl_cpp_docs.md)

### `reserved`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](cast_expression_impl_cpp_docs.md)

### `return`

```
    if (source_expr_ptr->Type() == target_type) {
        return source_expr_ptr;
    }
```

[↑ Back to docs](cast_expression_impl_cpp_docs.md)

### `rights`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](cast_expression_impl_cpp_docs.md)


## S

### `See`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](cast_expression_impl_cpp_docs.md)

### `Status`

```
    } else {
        RecoverableError(Status::NotSupportedTypeConversion(source_expr_ptr->Type().ToString(), target_type.ToString()));
    }
```

[↑ Back to docs](cast_expression_impl_cpp_docs.md)

### `shared_ptr`

```

std::shared_ptr<BaseExpression> CastExpression::AddCastToType(const std::shared_ptr<BaseExpression> &source_expr_ptr, const DataType &target_type) {
...
```

[↑ Back to docs](cast_expression_impl_cpp_docs.md)

### `size_t`

```
    u64 h = 0;
    h ^= std::hash<size_t>()(reinterpret_cast<size_t>(func_.function));
    h ^= arguments_[0]->Hash();
```

[↑ Back to docs](cast_expression_impl_cpp_docs.md)

### `software`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](cast_expression_impl_cpp_docs.md)

### `source`

```

std::shared_ptr<BaseExpression> CastExpression::AddCastToType(const std::shared_ptr<BaseExpression> &source_expr_ptr, const DataType &target_type) {
...
```

[↑ Back to docs](cast_expression_impl_cpp_docs.md)

### `source_expr_ptr`

```

std::shared_ptr<BaseExpression> CastExpression::AddCastToType(const std::shared_ptr<BaseExpression> &source_expr_ptr, const DataType &target_type) {
...
```

[↑ Back to docs](cast_expression_impl_cpp_docs.md)

### `specific`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](cast_expression_impl_cpp_docs.md)

### `static_cast`

```
    }
    const auto &other = static_cast<const CastExpression &>(other_base);
    return func_.function == other.func_.function && arguments_[0]->Eq(...
```

[↑ Back to docs](cast_expression_impl_cpp_docs.md)

### `status`

```
import :cast_function;
import :status;

```

[↑ Back to docs](cast_expression_impl_cpp_docs.md)

### `std`

```

std::shared_ptr<BaseExpression> CastExpression::AddCastToType(const std::shared_ptr<BaseExpression> &source_expr_ptr, const DataType &target_type) {
...
```

[↑ Back to docs](cast_expression_impl_cpp_docs.md)

### `string`

```

std::string CastExpression::ToString() const { return fmt::format("Cast({} AS {})", arguments_[0]->Name(), target_type_.ToString()); }

```

[↑ Back to docs](cast_expression_impl_cpp_docs.md)

### `switch`

```
bool CastExpression::CanCast(const DataType &source, const DataType &target) {
    switch (target.type()) {
        case LogicalType::kNull:
```

[↑ Back to docs](cast_expression_impl_cpp_docs.md)


## T

### `ToString`

```
    } else {
        RecoverableError(Status::NotSupportedTypeConversion(source_expr_ptr->Type().ToString(), target_type.ToString()));
    }
```

[↑ Back to docs](cast_expression_impl_cpp_docs.md)

### `Type`

```

std::shared_ptr<BaseExpression> CastExpression::AddCastToType(const std::shared_ptr<BaseExpression> &source_expr_ptr, const DataType &target_type) {
...
```

[↑ Back to docs](cast_expression_impl_cpp_docs.md)

### `target`

```

std::shared_ptr<BaseExpression> CastExpression::AddCastToType(const std::shared_ptr<BaseExpression> &source_expr_ptr, const DataType &target_type) {
...
```

[↑ Back to docs](cast_expression_impl_cpp_docs.md)

### `target_type`

```

std::shared_ptr<BaseExpression> CastExpression::AddCastToType(const std::shared_ptr<BaseExpression> &source_expr_ptr, const DataType &target_type) {
...
```

[↑ Back to docs](cast_expression_impl_cpp_docs.md)

### `target_type_`

```

std::string CastExpression::ToString() const { return fmt::format("Cast({} AS {})", arguments_[0]->Name(), target_type_.ToString()); }

```

[↑ Back to docs](cast_expression_impl_cpp_docs.md)

### `the`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](cast_expression_impl_cpp_docs.md)

### `this`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](cast_expression_impl_cpp_docs.md)

### `true`

```
                case LogicalType::kVarchar:
                    return true;
                default:
```

[↑ Back to docs](cast_expression_impl_cpp_docs.md)

### `type`

```

import data_type;
import logical_type;
```

[↑ Back to docs](cast_expression_impl_cpp_docs.md)


## U

### `Unless`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](cast_expression_impl_cpp_docs.md)

### `UnrecoverableError`

```
        case LogicalType::kInvalid: {
            UnrecoverableError("Invalid data type");
        }
```

[↑ Back to docs](cast_expression_impl_cpp_docs.md)

### `u64`

```

u64 CastExpression::Hash() const {
    u64 h = 0;
```

[↑ Back to docs](cast_expression_impl_cpp_docs.md)

### `under`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](cast_expression_impl_cpp_docs.md)

### `use`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](cast_expression_impl_cpp_docs.md)


## V

### `Version`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](cast_expression_impl_cpp_docs.md)


## W

### `WARRANTIES`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](cast_expression_impl_cpp_docs.md)

### `WITHOUT`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](cast_expression_impl_cpp_docs.md)

### `with`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](cast_expression_impl_cpp_docs.md)

### `writing`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](cast_expression_impl_cpp_docs.md)

### `www`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](cast_expression_impl_cpp_docs.md)


## Y

### `You`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](cast_expression_impl_cpp_docs.md)

### `you`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](cast_expression_impl_cpp_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
