# Keywords Index: base_expression.cppm

**Source:** `src/expression/base_expression.cppm`
**Total Keywords:** 119

---


## A

### `ANY`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](base_expression_cppm_docs.md)

### `All`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](base_expression_cppm_docs.md)

### `Apache`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](base_expression_cppm_docs.md)

### `agreed`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](base_expression_cppm_docs.md)

### `alias`

```

    explicit BaseExpression(ExpressionType type, std::vector<std::shared_ptr<BaseExpression>> arguments, std::string alias)
        : alias_(std::mov...
```

[↑ Back to docs](base_expression_cppm_docs.md)

### `alias_`

```
    explicit BaseExpression(ExpressionType type, std::vector<std::shared_ptr<BaseExpression>> arguments, std::string alias)
        : alias_(std::move...
```

[↑ Back to docs](base_expression_cppm_docs.md)

### `and`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](base_expression_cppm_docs.md)

### `apache`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](base_expression_cppm_docs.md)

### `applicable`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](base_expression_cppm_docs.md)

### `arguments`

```
public:
    explicit BaseExpression(ExpressionType type, std::vector<std::shared_ptr<BaseExpression>> arguments)
        : type_(type), arguments_(std...
```

[↑ Back to docs](base_expression_cppm_docs.md)

### `arguments_`

```
    explicit BaseExpression(ExpressionType type, std::vector<std::shared_ptr<BaseExpression>> arguments)
        : type_(type), arguments_(std::move(a...
```

[↑ Back to docs](base_expression_cppm_docs.md)


## B

### `BASIS`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](base_expression_cppm_docs.md)

### `BaseExpression`

```

export class BaseExpression : public std::enable_shared_from_this<BaseExpression> {
public:
```

[↑ Back to docs](base_expression_cppm_docs.md)

### `base_expression`

```

export module infinity_core:base_expression;

```

[↑ Back to docs](base_expression_cppm_docs.md)

### `bind_context_id`

```

    explicit SourcePosition(u64 bind_context_id, ExprSourceType source_type) : bind_context_id_(bind_context_id), source_type_(source_type) {}

```

[↑ Back to docs](base_expression_cppm_docs.md)

### `bind_context_id_`

```

    explicit SourcePosition(u64 bind_context_id, ExprSourceType source_type) : bind_context_id_(bind_context_id), source_type_(source_type) {}

```

[↑ Back to docs](base_expression_cppm_docs.md)

### `binding_name_`

```
    ExprSourceType source_type_{ExprSourceType::kInvalid};
    std::string binding_name_{};
};
```

[↑ Back to docs](base_expression_cppm_docs.md)

### `bool`

```

    virtual bool Eq(const BaseExpression &other) const {
        UnrecoverableError(fmt::format("Not implemented {}'s Eq", int(type_)));
```

[↑ Back to docs](base_expression_cppm_docs.md)


## C

### `CONDITIONS`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](base_expression_cppm_docs.md)

### `Copyright`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](base_expression_cppm_docs.md)

### `class`

```

export enum class ExprSourceType {
    kInvalid,
```

[↑ Back to docs](base_expression_cppm_docs.md)

### `compliance`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](base_expression_cppm_docs.md)

### `const`

```

    inline std::string Name() const {
        if (alias_.empty()) {
```

[↑ Back to docs](base_expression_cppm_docs.md)

### `copy`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](base_expression_cppm_docs.md)


## D

### `DataType`

```

    virtual DataType Type() const = 0;

```

[↑ Back to docs](base_expression_cppm_docs.md)

### `data_type`

```

import data_type;
import internal_types;
```

[↑ Back to docs](base_expression_cppm_docs.md)

### `default`

```
export struct SourcePosition {
    SourcePosition() = default;

```

[↑ Back to docs](base_expression_cppm_docs.md)

### `distributed`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](base_expression_cppm_docs.md)


## E

### `ExprSourceType`

```

export enum class ExprSourceType {
    kInvalid,
```

[↑ Back to docs](base_expression_cppm_docs.md)

### `ExpressionType`

```
public:
    explicit BaseExpression(ExpressionType type, std::vector<std::shared_ptr<BaseExpression>> arguments)
        : type_(type), arguments_(std...
```

[↑ Back to docs](base_expression_cppm_docs.md)

### `either`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](base_expression_cppm_docs.md)

### `else`

```
            return ToString();
        } else {
            return alias_;
```

[↑ Back to docs](base_expression_cppm_docs.md)

### `empty`

```
    inline std::string Name() const {
        if (alias_.empty()) {
            return ToString();
```

[↑ Back to docs](base_expression_cppm_docs.md)

### `enable_shared_from_this`

```

export class BaseExpression : public std::enable_shared_from_this<BaseExpression> {
public:
```

[↑ Back to docs](base_expression_cppm_docs.md)

### `enum`

```

export enum class ExprSourceType {
    kInvalid,
```

[↑ Back to docs](base_expression_cppm_docs.md)

### `except`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](base_expression_cppm_docs.md)

### `explicit`

```

    explicit SourcePosition(u64 bind_context_id, ExprSourceType source_type) : bind_context_id_(bind_context_id), source_type_(source_type) {}

```

[↑ Back to docs](base_expression_cppm_docs.md)

### `export`

```

export module infinity_core:base_expression;

```

[↑ Back to docs](base_expression_cppm_docs.md)

### `express`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](base_expression_cppm_docs.md)

### `expression_type`

```

import :expression_type;
import :infinity_exception;
```

[↑ Back to docs](base_expression_cppm_docs.md)


## F

### `false`

```
        UnrecoverableError(fmt::format("Not implemented {}'s Eq", int(type_)));
        return false;
    }
```

[↑ Back to docs](base_expression_cppm_docs.md)

### `file`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](base_expression_cppm_docs.md)

### `fmt`

```
    virtual u64 Hash() const {
        UnrecoverableError(fmt::format("Not implemented {}'s Hash", int(type_)));
        return 0;
```

[↑ Back to docs](base_expression_cppm_docs.md)

### `for`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](base_expression_cppm_docs.md)

### `format`

```
    virtual u64 Hash() const {
        UnrecoverableError(fmt::format("Not implemented {}'s Hash", int(type_)));
        return 0;
```

[↑ Back to docs](base_expression_cppm_docs.md)


## G

### `governing`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](base_expression_cppm_docs.md)


## H

### `Hash`

```

    virtual u64 Hash() const {
        UnrecoverableError(fmt::format("Not implemented {}'s Hash", int(type_)));
```

[↑ Back to docs](base_expression_cppm_docs.md)

### `https`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](base_expression_cppm_docs.md)


## I

### `Inc`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](base_expression_cppm_docs.md)

### `InfiniFlow`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](base_expression_cppm_docs.md)

### `implemented`

```
    virtual u64 Hash() const {
        UnrecoverableError(fmt::format("Not implemented {}'s Hash", int(type_)));
        return 0;
```

[↑ Back to docs](base_expression_cppm_docs.md)

### `implied`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](base_expression_cppm_docs.md)

### `import`

```

import :expression_type;
import :infinity_exception;
```

[↑ Back to docs](base_expression_cppm_docs.md)

### `infinity`

```

export module infinity_core:base_expression;

```

[↑ Back to docs](base_expression_cppm_docs.md)

### `infinity_core`

```

export module infinity_core:base_expression;

```

[↑ Back to docs](base_expression_cppm_docs.md)

### `infinity_exception`

```
import :expression_type;
import :infinity_exception;

```

[↑ Back to docs](base_expression_cppm_docs.md)

### `inline`

```

    inline std::string Name() const {
        if (alias_.empty()) {
```

[↑ Back to docs](base_expression_cppm_docs.md)

### `int`

```
import data_type;
import internal_types;

```

[↑ Back to docs](base_expression_cppm_docs.md)

### `internal_types`

```
import data_type;
import internal_types;

```

[↑ Back to docs](base_expression_cppm_docs.md)


## K

### `KIND`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](base_expression_cppm_docs.md)


## L

### `LICENSE`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](base_expression_cppm_docs.md)

### `License`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](base_expression_cppm_docs.md)

### `Licensed`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](base_expression_cppm_docs.md)

### `language`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](base_expression_cppm_docs.md)

### `law`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](base_expression_cppm_docs.md)

### `licenses`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](base_expression_cppm_docs.md)

### `limitations`

```
// See the License for the specific language governing permissions and
// limitations under the License.

```

[↑ Back to docs](base_expression_cppm_docs.md)


## M

### `max`

```

    u64 bind_context_id_{std::numeric_limits<u64>::max()};
    ExprSourceType source_type_{ExprSourceType::kInvalid};
```

[↑ Back to docs](base_expression_cppm_docs.md)

### `may`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](base_expression_cppm_docs.md)

### `module`

```

export module infinity_core:base_expression;

```

[↑ Back to docs](base_expression_cppm_docs.md)

### `move`

```
    explicit BaseExpression(ExpressionType type, std::vector<std::shared_ptr<BaseExpression>> arguments)
        : type_(type), arguments_(std::move(a...
```

[↑ Back to docs](base_expression_cppm_docs.md)


## N

### `Name`

```

    inline std::string Name() const {
        if (alias_.empty()) {
```

[↑ Back to docs](base_expression_cppm_docs.md)

### `Not`

```
    virtual u64 Hash() const {
        UnrecoverableError(fmt::format("Not implemented {}'s Hash", int(type_)));
        return 0;
```

[↑ Back to docs](base_expression_cppm_docs.md)

### `namespace`

```

namespace infinity {

```

[↑ Back to docs](base_expression_cppm_docs.md)

### `nodiscard`

```

    [[nodiscard]] inline ExpressionType type() const { return type_; }

```

[↑ Back to docs](base_expression_cppm_docs.md)

### `not`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](base_expression_cppm_docs.md)

### `numeric_limits`

```

    u64 bind_context_id_{std::numeric_limits<u64>::max()};
    ExprSourceType source_type_{ExprSourceType::kInvalid};
```

[↑ Back to docs](base_expression_cppm_docs.md)


## O

### `obtain`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](base_expression_cppm_docs.md)

### `org`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](base_expression_cppm_docs.md)

### `other`

```

    virtual bool Eq(const BaseExpression &other) const {
        UnrecoverableError(fmt::format("Not implemented {}'s Eq", int(type_)));
```

[↑ Back to docs](base_expression_cppm_docs.md)


## P

### `permissions`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](base_expression_cppm_docs.md)

### `protected`

```

protected:
    ExpressionType type_{};
```

[↑ Back to docs](base_expression_cppm_docs.md)

### `public`

```

export class BaseExpression : public std::enable_shared_from_this<BaseExpression> {
public:
```

[↑ Back to docs](base_expression_cppm_docs.md)


## R

### `required`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](base_expression_cppm_docs.md)

### `reserved`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](base_expression_cppm_docs.md)

### `return`

```
        if (alias_.empty()) {
            return ToString();
        } else {
```

[↑ Back to docs](base_expression_cppm_docs.md)

### `rights`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](base_expression_cppm_docs.md)


## S

### `See`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](base_expression_cppm_docs.md)

### `SourcePosition`

```

export struct SourcePosition {
    SourcePosition() = default;
```

[↑ Back to docs](base_expression_cppm_docs.md)

### `shared_ptr`

```
public:
    explicit BaseExpression(ExpressionType type, std::vector<std::shared_ptr<BaseExpression>> arguments)
        : type_(type), arguments_(std...
```

[↑ Back to docs](base_expression_cppm_docs.md)

### `software`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](base_expression_cppm_docs.md)

### `source_position_`

```

    SourcePosition source_position_{};
    std::string alias_{};
```

[↑ Back to docs](base_expression_cppm_docs.md)

### `source_type`

```

    explicit SourcePosition(u64 bind_context_id, ExprSourceType source_type) : bind_context_id_(bind_context_id), source_type_(source_type) {}

```

[↑ Back to docs](base_expression_cppm_docs.md)

### `source_type_`

```

    explicit SourcePosition(u64 bind_context_id, ExprSourceType source_type) : bind_context_id_(bind_context_id), source_type_(source_type) {}

```

[↑ Back to docs](base_expression_cppm_docs.md)

### `specific`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](base_expression_cppm_docs.md)

### `std`

```

    u64 bind_context_id_{std::numeric_limits<u64>::max()};
    ExprSourceType source_type_{ExprSourceType::kInvalid};
```

[↑ Back to docs](base_expression_cppm_docs.md)

### `string`

```
    ExprSourceType source_type_{ExprSourceType::kInvalid};
    std::string binding_name_{};
};
```

[↑ Back to docs](base_expression_cppm_docs.md)

### `struct`

```

export struct SourcePosition {
    SourcePosition() = default;
```

[↑ Back to docs](base_expression_cppm_docs.md)


## T

### `ToString`

```
        if (alias_.empty()) {
            return ToString();
        } else {
```

[↑ Back to docs](base_expression_cppm_docs.md)

### `Type`

```

export enum class ExprSourceType {
    kInvalid,
```

[↑ Back to docs](base_expression_cppm_docs.md)

### `the`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](base_expression_cppm_docs.md)

### `this`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](base_expression_cppm_docs.md)

### `type`

```

import :expression_type;
import :infinity_exception;
```

[↑ Back to docs](base_expression_cppm_docs.md)

### `type_`

```

    explicit SourcePosition(u64 bind_context_id, ExprSourceType source_type) : bind_context_id_(bind_context_id), source_type_(source_type) {}

```

[↑ Back to docs](base_expression_cppm_docs.md)


## U

### `Unless`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](base_expression_cppm_docs.md)

### `UnrecoverableError`

```
    virtual u64 Hash() const {
        UnrecoverableError(fmt::format("Not implemented {}'s Hash", int(type_)));
        return 0;
```

[↑ Back to docs](base_expression_cppm_docs.md)

### `u64`

```

    explicit SourcePosition(u64 bind_context_id, ExprSourceType source_type) : bind_context_id_(bind_context_id), source_type_(source_type) {}

```

[↑ Back to docs](base_expression_cppm_docs.md)

### `under`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](base_expression_cppm_docs.md)

### `use`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](base_expression_cppm_docs.md)


## V

### `Version`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](base_expression_cppm_docs.md)

### `vector`

```
public:
    explicit BaseExpression(ExpressionType type, std::vector<std::shared_ptr<BaseExpression>> arguments)
        : type_(type), arguments_(std...
```

[↑ Back to docs](base_expression_cppm_docs.md)

### `virtual`

```

    virtual ~BaseExpression() = default;

```

[↑ Back to docs](base_expression_cppm_docs.md)


## W

### `WARRANTIES`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](base_expression_cppm_docs.md)

### `WITHOUT`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](base_expression_cppm_docs.md)

### `with`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](base_expression_cppm_docs.md)

### `writing`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](base_expression_cppm_docs.md)

### `www`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](base_expression_cppm_docs.md)


## Y

### `You`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](base_expression_cppm_docs.md)

### `you`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](base_expression_cppm_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
