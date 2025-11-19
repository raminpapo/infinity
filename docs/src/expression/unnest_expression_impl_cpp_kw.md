# Keywords Index: unnest_expression_impl.cpp

**Source:** `src/expression/unnest_expression_impl.cpp`
**Total Keywords:** 102

---


## A

### `ANY`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](unnest_expression_impl_cpp_docs.md)

### `All`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](unnest_expression_impl_cpp_docs.md)

### `Apache`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](unnest_expression_impl_cpp_docs.md)

### `ArrayInfo`

```
    }
    auto *array_info = static_cast<const ArrayInfo *>(column_type.type_info().get());
    return array_info->ElemType();
```

[↑ Back to docs](unnest_expression_impl_cpp_docs.md)

### `agreed`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](unnest_expression_impl_cpp_docs.md)

### `and`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](unnest_expression_impl_cpp_docs.md)

### `apache`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](unnest_expression_impl_cpp_docs.md)

### `applicable`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](unnest_expression_impl_cpp_docs.md)

### `applied`

```
    if (column_type.type() != LogicalType::kArray) {
        UnrecoverableError("Unnest expression must be applied to an array column.");
    }
```

[↑ Back to docs](unnest_expression_impl_cpp_docs.md)

### `arguments_`

```
DataType UnnestExpression::Type() const {
    const auto &expr = arguments_[0];
    const DataType &column_type = expr->Type();
```

[↑ Back to docs](unnest_expression_impl_cpp_docs.md)

### `array`

```
import internal_types;
import array_info;
import data_type;
```

[↑ Back to docs](unnest_expression_impl_cpp_docs.md)

### `array_info`

```
import internal_types;
import array_info;
import data_type;
```

[↑ Back to docs](unnest_expression_impl_cpp_docs.md)

### `auto`

```
DataType UnnestExpression::Type() const {
    const auto &expr = arguments_[0];
    const DataType &column_type = expr->Type();
```

[↑ Back to docs](unnest_expression_impl_cpp_docs.md)


## B

### `BASIS`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](unnest_expression_impl_cpp_docs.md)

### `BaseExpression`

```

UnnestExpression::UnnestExpression(std::shared_ptr<BaseExpression> column_expression)
    : BaseExpression(ExpressionType::kUnnest, {column_expressio...
```

[↑ Back to docs](unnest_expression_impl_cpp_docs.md)


## C

### `CONDITIONS`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](unnest_expression_impl_cpp_docs.md)

### `Copyright`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](unnest_expression_impl_cpp_docs.md)

### `column`

```
import :unnest_expression;
import :column_expression;
import :expression_type;
```

[↑ Back to docs](unnest_expression_impl_cpp_docs.md)

### `column_expression`

```
import :unnest_expression;
import :column_expression;
import :expression_type;
```

[↑ Back to docs](unnest_expression_impl_cpp_docs.md)

### `column_type`

```
    const auto &expr = arguments_[0];
    const DataType &column_type = expr->Type();
    if (column_type.type() != LogicalType::kArray) {
```

[↑ Back to docs](unnest_expression_impl_cpp_docs.md)

### `compliance`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](unnest_expression_impl_cpp_docs.md)

### `const`

```

DataType UnnestExpression::Type() const {
    const auto &expr = arguments_[0];
```

[↑ Back to docs](unnest_expression_impl_cpp_docs.md)

### `copy`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](unnest_expression_impl_cpp_docs.md)


## D

### `DataType`

```

DataType UnnestExpression::Type() const {
    const auto &expr = arguments_[0];
```

[↑ Back to docs](unnest_expression_impl_cpp_docs.md)

### `data_type`

```
import array_info;
import data_type;

```

[↑ Back to docs](unnest_expression_impl_cpp_docs.md)

### `distributed`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](unnest_expression_impl_cpp_docs.md)


## E

### `ElemType`

```
    auto *array_info = static_cast<const ArrayInfo *>(column_type.type_info().get());
    return array_info->ElemType();
}
```

[↑ Back to docs](unnest_expression_impl_cpp_docs.md)

### `ExpressionType`

```
UnnestExpression::UnnestExpression(std::shared_ptr<BaseExpression> column_expression)
    : BaseExpression(ExpressionType::kUnnest, {column_expression...
```

[↑ Back to docs](unnest_expression_impl_cpp_docs.md)

### `either`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](unnest_expression_impl_cpp_docs.md)

### `except`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](unnest_expression_impl_cpp_docs.md)

### `expr`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](unnest_expression_impl_cpp_docs.md)

### `express`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](unnest_expression_impl_cpp_docs.md)

### `expression`

```

module infinity_core:unnest_expression.impl;

```

[↑ Back to docs](unnest_expression_impl_cpp_docs.md)

### `expression_type`

```
import :column_expression;
import :expression_type;
import :infinity_exception;
```

[↑ Back to docs](unnest_expression_impl_cpp_docs.md)


## F

### `file`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](unnest_expression_impl_cpp_docs.md)

### `for`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](unnest_expression_impl_cpp_docs.md)


## G

### `get`

```
    }
    auto *array_info = static_cast<const ArrayInfo *>(column_type.type_info().get());
    return array_info->ElemType();
```

[↑ Back to docs](unnest_expression_impl_cpp_docs.md)

### `governing`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](unnest_expression_impl_cpp_docs.md)


## H

### `https`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](unnest_expression_impl_cpp_docs.md)


## I

### `Inc`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](unnest_expression_impl_cpp_docs.md)

### `InfiniFlow`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](unnest_expression_impl_cpp_docs.md)

### `impl`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](unnest_expression_impl_cpp_docs.md)

### `implied`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](unnest_expression_impl_cpp_docs.md)

### `import`

```

import :unnest_expression;
import :column_expression;
```

[↑ Back to docs](unnest_expression_impl_cpp_docs.md)

### `infinity`

```

module infinity_core:unnest_expression.impl;

```

[↑ Back to docs](unnest_expression_impl_cpp_docs.md)

### `infinity_core`

```

module infinity_core:unnest_expression.impl;

```

[↑ Back to docs](unnest_expression_impl_cpp_docs.md)

### `infinity_exception`

```
import :expression_type;
import :infinity_exception;

```

[↑ Back to docs](unnest_expression_impl_cpp_docs.md)

### `internal_types`

```
import logical_type;
import internal_types;
import array_info;
```

[↑ Back to docs](unnest_expression_impl_cpp_docs.md)


## K

### `KIND`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](unnest_expression_impl_cpp_docs.md)


## L

### `LICENSE`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](unnest_expression_impl_cpp_docs.md)

### `License`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](unnest_expression_impl_cpp_docs.md)

### `Licensed`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](unnest_expression_impl_cpp_docs.md)

### `LogicalType`

```
    const DataType &column_type = expr->Type();
    if (column_type.type() != LogicalType::kArray) {
        UnrecoverableError("Unnest expression mus...
```

[↑ Back to docs](unnest_expression_impl_cpp_docs.md)

### `language`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](unnest_expression_impl_cpp_docs.md)

### `law`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](unnest_expression_impl_cpp_docs.md)

### `licenses`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](unnest_expression_impl_cpp_docs.md)

### `limitations`

```
// See the License for the specific language governing permissions and
// limitations under the License.

```

[↑ Back to docs](unnest_expression_impl_cpp_docs.md)

### `logical_type`

```

import logical_type;
import internal_types;
```

[↑ Back to docs](unnest_expression_impl_cpp_docs.md)


## M

### `may`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](unnest_expression_impl_cpp_docs.md)

### `module`

```

module;

```

[↑ Back to docs](unnest_expression_impl_cpp_docs.md)

### `move`

```
    ss << "Unnest(" << expr->ToString() << ")";
    return std::move(ss).str();
}
```

[↑ Back to docs](unnest_expression_impl_cpp_docs.md)

### `must`

```
    if (column_type.type() != LogicalType::kArray) {
        UnrecoverableError("Unnest expression must be applied to an array column.");
    }
```

[↑ Back to docs](unnest_expression_impl_cpp_docs.md)


## N

### `namespace`

```

namespace infinity {

```

[↑ Back to docs](unnest_expression_impl_cpp_docs.md)

### `not`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](unnest_expression_impl_cpp_docs.md)


## O

### `obtain`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](unnest_expression_impl_cpp_docs.md)

### `org`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](unnest_expression_impl_cpp_docs.md)


## P

### `permissions`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](unnest_expression_impl_cpp_docs.md)


## R

### `required`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](unnest_expression_impl_cpp_docs.md)

### `reserved`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](unnest_expression_impl_cpp_docs.md)

### `return`

```
    auto *array_info = static_cast<const ArrayInfo *>(column_type.type_info().get());
    return array_info->ElemType();
}
```

[↑ Back to docs](unnest_expression_impl_cpp_docs.md)

### `rights`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](unnest_expression_impl_cpp_docs.md)


## S

### `See`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](unnest_expression_impl_cpp_docs.md)

### `shared_ptr`

```

UnnestExpression::UnnestExpression(std::shared_ptr<BaseExpression> column_expression)
    : BaseExpression(ExpressionType::kUnnest, {column_expressio...
```

[↑ Back to docs](unnest_expression_impl_cpp_docs.md)

### `software`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](unnest_expression_impl_cpp_docs.md)

### `specific`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](unnest_expression_impl_cpp_docs.md)

### `static_cast`

```
    }
    auto *array_info = static_cast<const ArrayInfo *>(column_type.type_info().get());
    return array_info->ElemType();
```

[↑ Back to docs](unnest_expression_impl_cpp_docs.md)

### `std`

```

import std;
import third_party;
```

[↑ Back to docs](unnest_expression_impl_cpp_docs.md)

### `str`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](unnest_expression_impl_cpp_docs.md)

### `string`

```

std::string UnnestExpression::ToString() const {
    const auto &expr = arguments_[0];
```

[↑ Back to docs](unnest_expression_impl_cpp_docs.md)

### `stringstream`

```
    const auto &expr = arguments_[0];
    std::stringstream ss;
    ss << "Unnest(" << expr->ToString() << ")";
```

[↑ Back to docs](unnest_expression_impl_cpp_docs.md)


## T

### `ToString`

```

std::string UnnestExpression::ToString() const {
    const auto &expr = arguments_[0];
```

[↑ Back to docs](unnest_expression_impl_cpp_docs.md)

### `Type`

```
UnnestExpression::UnnestExpression(std::shared_ptr<BaseExpression> column_expression)
    : BaseExpression(ExpressionType::kUnnest, {column_expression...
```

[↑ Back to docs](unnest_expression_impl_cpp_docs.md)

### `the`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](unnest_expression_impl_cpp_docs.md)

### `third_party`

```
import std;
import third_party;

```

[↑ Back to docs](unnest_expression_impl_cpp_docs.md)

### `this`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](unnest_expression_impl_cpp_docs.md)

### `type`

```
import :column_expression;
import :expression_type;
import :infinity_exception;
```

[↑ Back to docs](unnest_expression_impl_cpp_docs.md)

### `type_info`

```
    }
    auto *array_info = static_cast<const ArrayInfo *>(column_type.type_info().get());
    return array_info->ElemType();
```

[↑ Back to docs](unnest_expression_impl_cpp_docs.md)


## U

### `Unless`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](unnest_expression_impl_cpp_docs.md)

### `Unnest`

```

UnnestExpression::UnnestExpression(std::shared_ptr<BaseExpression> column_expression)
    : BaseExpression(ExpressionType::kUnnest, {column_expressio...
```

[↑ Back to docs](unnest_expression_impl_cpp_docs.md)

### `UnnestExpression`

```

UnnestExpression::UnnestExpression(std::shared_ptr<BaseExpression> column_expression)
    : BaseExpression(ExpressionType::kUnnest, {column_expressio...
```

[↑ Back to docs](unnest_expression_impl_cpp_docs.md)

### `UnrecoverableError`

```
    if (column_type.type() != LogicalType::kArray) {
        UnrecoverableError("Unnest expression must be applied to an array column.");
    }
```

[↑ Back to docs](unnest_expression_impl_cpp_docs.md)

### `under`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](unnest_expression_impl_cpp_docs.md)

### `unnest_expression`

```

module infinity_core:unnest_expression.impl;

```

[↑ Back to docs](unnest_expression_impl_cpp_docs.md)

### `use`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](unnest_expression_impl_cpp_docs.md)


## V

### `Version`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](unnest_expression_impl_cpp_docs.md)


## W

### `WARRANTIES`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](unnest_expression_impl_cpp_docs.md)

### `WITHOUT`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](unnest_expression_impl_cpp_docs.md)

### `with`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](unnest_expression_impl_cpp_docs.md)

### `writing`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](unnest_expression_impl_cpp_docs.md)

### `www`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](unnest_expression_impl_cpp_docs.md)


## Y

### `You`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](unnest_expression_impl_cpp_docs.md)

### `you`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](unnest_expression_impl_cpp_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
