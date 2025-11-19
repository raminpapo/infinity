# Keywords Index: reference_expression.cppm

**Source:** `src/expression/reference_expression.cppm`
**Total Keywords:** 101

---


## A

### `ANY`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](reference_expression_cppm_docs.md)

### `All`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](reference_expression_cppm_docs.md)

### `Apache`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](reference_expression_cppm_docs.md)

### `agreed`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](reference_expression_cppm_docs.md)

### `alias`

```
    static inline std::shared_ptr<ReferenceExpression>
    Make(DataType data_type, std::string table_name, std::string column_name, std::string alias...
```

[↑ Back to docs](reference_expression_cppm_docs.md)

### `and`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](reference_expression_cppm_docs.md)

### `apache`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](reference_expression_cppm_docs.md)

### `applicable`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](reference_expression_cppm_docs.md)


## B

### `BASIS`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](reference_expression_cppm_docs.md)

### `BaseExpression`

```

export class ReferenceExpression : public BaseExpression {
public:
```

[↑ Back to docs](reference_expression_cppm_docs.md)

### `base_expression`

```
import :expression_type;
import :base_expression;

```

[↑ Back to docs](reference_expression_cppm_docs.md)

### `bool`

```

    bool Eq(const BaseExpression &other) const override;

```

[↑ Back to docs](reference_expression_cppm_docs.md)


## C

### `CONDITIONS`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](reference_expression_cppm_docs.md)

### `Copyright`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](reference_expression_cppm_docs.md)

### `class`

```

export class ReferenceExpression : public BaseExpression {
public:
```

[↑ Back to docs](reference_expression_cppm_docs.md)

### `column_idx`

```
    static inline std::shared_ptr<ReferenceExpression>
    Make(DataType data_type, std::string table_name, std::string column_name, std::string alias...
```

[↑ Back to docs](reference_expression_cppm_docs.md)

### `column_index`

```
        : BaseExpression(ExpressionType::kReference, {}, std::move(alias)), data_type_(std::move(data_type)), table_name_(std::move(table_name)),
    ...
```

[↑ Back to docs](reference_expression_cppm_docs.md)

### `column_index_`

```
        : BaseExpression(ExpressionType::kReference, {}, std::move(alias)), data_type_(std::move(data_type)), table_name_(std::move(table_name)),
    ...
```

[↑ Back to docs](reference_expression_cppm_docs.md)

### `column_name`

```
    static inline std::shared_ptr<ReferenceExpression>
    Make(DataType data_type, std::string table_name, std::string column_name, std::string alias...
```

[↑ Back to docs](reference_expression_cppm_docs.md)

### `column_name_`

```
        : BaseExpression(ExpressionType::kReference, {}, std::move(alias)), data_type_(std::move(data_type)), table_name_(std::move(table_name)),
    ...
```

[↑ Back to docs](reference_expression_cppm_docs.md)

### `compliance`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](reference_expression_cppm_docs.md)

### `const`

```

    inline size_t column_index() const { return column_index_; }

```

[↑ Back to docs](reference_expression_cppm_docs.md)

### `copy`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](reference_expression_cppm_docs.md)


## D

### `DataType`

```
    static inline std::shared_ptr<ReferenceExpression>
    Make(DataType data_type, std::string table_name, std::string column_name, std::string alias...
```

[↑ Back to docs](reference_expression_cppm_docs.md)

### `data_type`

```

import data_type;
import internal_types;
```

[↑ Back to docs](reference_expression_cppm_docs.md)

### `data_type_`

```
    explicit ReferenceExpression(DataType data_type, std::string table_name, std::string column_name, std::string alias, size_t column_idx)
        : ...
```

[↑ Back to docs](reference_expression_cppm_docs.md)

### `distributed`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](reference_expression_cppm_docs.md)


## E

### `ExpressionType`

```
    explicit ReferenceExpression(DataType data_type, std::string table_name, std::string column_name, std::string alias, size_t column_idx)
        : ...
```

[↑ Back to docs](reference_expression_cppm_docs.md)

### `either`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](reference_expression_cppm_docs.md)

### `except`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](reference_expression_cppm_docs.md)

### `explicit`

```
public:
    explicit ReferenceExpression(DataType data_type, std::string table_name, std::string column_name, std::string alias, size_t column_idx)
  ...
```

[↑ Back to docs](reference_expression_cppm_docs.md)

### `export`

```

export module infinity_core:reference_expression;

```

[↑ Back to docs](reference_expression_cppm_docs.md)

### `express`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](reference_expression_cppm_docs.md)

### `expression_type`

```

import :expression_type;
import :base_expression;
```

[↑ Back to docs](reference_expression_cppm_docs.md)


## F

### `file`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](reference_expression_cppm_docs.md)

### `for`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](reference_expression_cppm_docs.md)


## G

### `governing`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](reference_expression_cppm_docs.md)


## H

### `Hash`

```

    u64 Hash() const override;

```

[↑ Back to docs](reference_expression_cppm_docs.md)

### `https`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](reference_expression_cppm_docs.md)


## I

### `Inc`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](reference_expression_cppm_docs.md)

### `InfiniFlow`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](reference_expression_cppm_docs.md)

### `implied`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](reference_expression_cppm_docs.md)

### `import`

```

import :expression_type;
import :base_expression;
```

[↑ Back to docs](reference_expression_cppm_docs.md)

### `infinity`

```

export module infinity_core:reference_expression;

```

[↑ Back to docs](reference_expression_cppm_docs.md)

### `infinity_core`

```

export module infinity_core:reference_expression;

```

[↑ Back to docs](reference_expression_cppm_docs.md)

### `inline`

```
public:
    static inline std::shared_ptr<ReferenceExpression>
    Make(DataType data_type, std::string table_name, std::string column_name, std::stri...
```

[↑ Back to docs](reference_expression_cppm_docs.md)

### `internal_types`

```
import data_type;
import internal_types;

```

[↑ Back to docs](reference_expression_cppm_docs.md)


## K

### `KIND`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](reference_expression_cppm_docs.md)


## L

### `LICENSE`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](reference_expression_cppm_docs.md)

### `License`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](reference_expression_cppm_docs.md)

### `Licensed`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](reference_expression_cppm_docs.md)

### `language`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](reference_expression_cppm_docs.md)

### `law`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](reference_expression_cppm_docs.md)

### `licenses`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](reference_expression_cppm_docs.md)

### `limitations`

```
// See the License for the specific language governing permissions and
// limitations under the License.

```

[↑ Back to docs](reference_expression_cppm_docs.md)


## M

### `Make`

```
    static inline std::shared_ptr<ReferenceExpression>
    Make(DataType data_type, std::string table_name, std::string column_name, std::string alias...
```

[↑ Back to docs](reference_expression_cppm_docs.md)

### `make_shared`

```
    Make(DataType data_type, std::string table_name, std::string column_name, std::string alias, size_t column_idx) {
        return std::make_shared<...
```

[↑ Back to docs](reference_expression_cppm_docs.md)

### `may`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](reference_expression_cppm_docs.md)

### `module`

```

module;

```

[↑ Back to docs](reference_expression_cppm_docs.md)

### `move`

```
    Make(DataType data_type, std::string table_name, std::string column_name, std::string alias, size_t column_idx) {
        return std::make_shared<...
```

[↑ Back to docs](reference_expression_cppm_docs.md)


## N

### `namespace`

```

namespace infinity {

```

[↑ Back to docs](reference_expression_cppm_docs.md)

### `not`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](reference_expression_cppm_docs.md)


## O

### `obtain`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](reference_expression_cppm_docs.md)

### `org`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](reference_expression_cppm_docs.md)

### `other`

```

    bool Eq(const BaseExpression &other) const override;

```

[↑ Back to docs](reference_expression_cppm_docs.md)

### `override`

```

    inline DataType Type() const override { return data_type_; };

```

[↑ Back to docs](reference_expression_cppm_docs.md)


## P

### `permissions`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](reference_expression_cppm_docs.md)

### `private`

```

private:
    DataType data_type_;
```

[↑ Back to docs](reference_expression_cppm_docs.md)

### `public`

```

export class ReferenceExpression : public BaseExpression {
public:
```

[↑ Back to docs](reference_expression_cppm_docs.md)


## R

### `ReferenceExpression`

```

export class ReferenceExpression : public BaseExpression {
public:
```

[↑ Back to docs](reference_expression_cppm_docs.md)

### `reference_expression`

```

export module infinity_core:reference_expression;

```

[↑ Back to docs](reference_expression_cppm_docs.md)

### `required`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](reference_expression_cppm_docs.md)

### `reserved`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](reference_expression_cppm_docs.md)

### `return`

```
    Make(DataType data_type, std::string table_name, std::string column_name, std::string alias, size_t column_idx) {
        return std::make_shared<...
```

[↑ Back to docs](reference_expression_cppm_docs.md)

### `rights`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](reference_expression_cppm_docs.md)


## S

### `See`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](reference_expression_cppm_docs.md)

### `shared_ptr`

```
public:
    static inline std::shared_ptr<ReferenceExpression>
    Make(DataType data_type, std::string table_name, std::string column_name, std::stri...
```

[↑ Back to docs](reference_expression_cppm_docs.md)

### `size_t`

```
    static inline std::shared_ptr<ReferenceExpression>
    Make(DataType data_type, std::string table_name, std::string column_name, std::string alias...
```

[↑ Back to docs](reference_expression_cppm_docs.md)

### `software`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](reference_expression_cppm_docs.md)

### `specific`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](reference_expression_cppm_docs.md)

### `static`

```
public:
    static inline std::shared_ptr<ReferenceExpression>
    Make(DataType data_type, std::string table_name, std::string column_name, std::stri...
```

[↑ Back to docs](reference_expression_cppm_docs.md)

### `std`

```
public:
    static inline std::shared_ptr<ReferenceExpression>
    Make(DataType data_type, std::string table_name, std::string column_name, std::stri...
```

[↑ Back to docs](reference_expression_cppm_docs.md)

### `string`

```
    static inline std::shared_ptr<ReferenceExpression>
    Make(DataType data_type, std::string table_name, std::string column_name, std::string alias...
```

[↑ Back to docs](reference_expression_cppm_docs.md)


## T

### `ToString`

```

    std::string ToString() const override;

```

[↑ Back to docs](reference_expression_cppm_docs.md)

### `Type`

```
    static inline std::shared_ptr<ReferenceExpression>
    Make(DataType data_type, std::string table_name, std::string column_name, std::string alias...
```

[↑ Back to docs](reference_expression_cppm_docs.md)

### `table_name`

```
    static inline std::shared_ptr<ReferenceExpression>
    Make(DataType data_type, std::string table_name, std::string column_name, std::string alias...
```

[↑ Back to docs](reference_expression_cppm_docs.md)

### `table_name_`

```
    explicit ReferenceExpression(DataType data_type, std::string table_name, std::string column_name, std::string alias, size_t column_idx)
        : ...
```

[↑ Back to docs](reference_expression_cppm_docs.md)

### `the`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](reference_expression_cppm_docs.md)

### `this`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](reference_expression_cppm_docs.md)


## U

### `Unless`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](reference_expression_cppm_docs.md)

### `u64`

```

    u64 Hash() const override;

```

[↑ Back to docs](reference_expression_cppm_docs.md)

### `under`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](reference_expression_cppm_docs.md)

### `use`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](reference_expression_cppm_docs.md)


## V

### `Version`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](reference_expression_cppm_docs.md)


## W

### `WARRANTIES`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](reference_expression_cppm_docs.md)

### `WITHOUT`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](reference_expression_cppm_docs.md)

### `with`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](reference_expression_cppm_docs.md)

### `writing`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](reference_expression_cppm_docs.md)

### `www`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](reference_expression_cppm_docs.md)


## Y

### `You`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](reference_expression_cppm_docs.md)

### `you`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](reference_expression_cppm_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
