# Keywords Index: in_expression.cppm

**Source:** `src/expression/in_expression.cppm`
**Total Keywords:** 148

---


## A

### `ANY`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](in_expression_cppm_docs.md)

### `All`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](in_expression_cppm_docs.md)

### `Apache`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](in_expression_cppm_docs.md)

### `agreed`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](in_expression_cppm_docs.md)

### `and`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](in_expression_cppm_docs.md)

### `apache`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](in_expression_cppm_docs.md)

### `applicable`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](in_expression_cppm_docs.md)

### `arguments`

```
public:
    InExpression(InType in_type, std::shared_ptr<BaseExpression> left_operand, std::vector<std::shared_ptr<BaseExpression>> arguments);

```

[↑ Back to docs](in_expression_cppm_docs.md)


## B

### `BASIS`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](in_expression_cppm_docs.md)

### `BaseExpression`

```

export class InExpression : public BaseExpression {
public:
```

[↑ Back to docs](in_expression_cppm_docs.md)

### `BigIntT`

```
                case LogicalType::kBigInt:
                    return std::hash<BigIntT>{}(val.GetValue<BigIntT>());
                case LogicalType:...
```

[↑ Back to docs](in_expression_cppm_docs.md)

### `BooleanT`

```
                case LogicalType::kBoolean:
                    return std::hash<BooleanT>{}(val.GetValue<BooleanT>());
                case LogicalTy...
```

[↑ Back to docs](in_expression_cppm_docs.md)

### `base_expression`

```
import :infinity_exception;
import :base_expression;

```

[↑ Back to docs](in_expression_cppm_docs.md)

### `bool`

```

    inline bool Exist(const Value &val) const { return set_.contains(val); }
    inline DataType Type() const { return data_type_; }
```

[↑ Back to docs](in_expression_cppm_docs.md)

### `break`

```
            case LogicalType::kBoolean:
                break;
            case LogicalType::kTinyInt:
```

[↑ Back to docs](in_expression_cppm_docs.md)


## C

### `CONDITIONS`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](in_expression_cppm_docs.md)

### `Copyright`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](in_expression_cppm_docs.md)

### `case`

```
        switch (logical_type) {
            case LogicalType::kBoolean:
                break;
```

[↑ Back to docs](in_expression_cppm_docs.md)

### `class`

```

class ValueSet {
public:
```

[↑ Back to docs](in_expression_cppm_docs.md)

### `compliance`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](in_expression_cppm_docs.md)

### `const`

```

    inline bool Exist(const Value &val) const { return set_.contains(val); }
    inline DataType Type() const { return data_type_; }
```

[↑ Back to docs](in_expression_cppm_docs.md)

### `constructor`

```

    // constructor will throw when illegal type is passed
    ValueSet(LogicalType logical_type) : data_type_(logical_type) {
```

[↑ Back to docs](in_expression_cppm_docs.md)

### `contains`

```

    inline bool Exist(const Value &val) const { return set_.contains(val); }
    inline DataType Type() const { return data_type_; }
```

[↑ Back to docs](in_expression_cppm_docs.md)

### `copy`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](in_expression_cppm_docs.md)


## D

### `DataType`

```
    inline bool Exist(const Value &val) const { return set_.contains(val); }
    inline DataType Type() const { return data_type_; }

```

[↑ Back to docs](in_expression_cppm_docs.md)

### `DecimalT`

```
                case LogicalType::kDecimal:
                    return val.GetValue<DecimalT>().GetHash();
                case LogicalType::kFloat:
```

[↑ Back to docs](in_expression_cppm_docs.md)

### `DoubleT`

```
                case LogicalType::kDouble:
                    return std::hash<DoubleT>{}(val.GetValue<DoubleT>());
                case LogicalType:...
```

[↑ Back to docs](in_expression_cppm_docs.md)

### `data_type`

```

import data_type;
import logical_type;
```

[↑ Back to docs](in_expression_cppm_docs.md)

### `data_type_`

```
    void TryPut(Value &&val) {
        if (val.type().type() != data_type_.type()) {
            UnrecoverableError(fmt::format("Mismatched type in Va...
```

[↑ Back to docs](in_expression_cppm_docs.md)

### `default`

```
                break;
            default:
                UnrecoverableError(fmt::format("Not supported type in ValueSet for InExpression: {}", Logi...
```

[↑ Back to docs](in_expression_cppm_docs.md)

### `distributed`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](in_expression_cppm_docs.md)


## E

### `Exist`

```

    inline bool Exist(const Value &val) const { return set_.contains(val); }
    inline DataType Type() const { return data_type_; }
```

[↑ Back to docs](in_expression_cppm_docs.md)

### `Exists`

```

    inline bool Exists(const Value &val) const { return set_.Exist(val); }

```

[↑ Back to docs](in_expression_cppm_docs.md)

### `either`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](in_expression_cppm_docs.md)

### `emplace`

```
        }
        set_.emplace(std::move(val));
    }
```

[↑ Back to docs](in_expression_cppm_docs.md)

### `enum`

```

export enum class InType {
    kInvalid,
```

[↑ Back to docs](in_expression_cppm_docs.md)

### `except`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](in_expression_cppm_docs.md)

### `export`

```

export module infinity_core:in_expression;

```

[↑ Back to docs](in_expression_cppm_docs.md)

### `express`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](in_expression_cppm_docs.md)


## F

### `FloatT`

```
                case LogicalType::kFloat:
                    return std::hash<FloatT>{}(val.GetValue<FloatT>());
                case LogicalType::kD...
```

[↑ Back to docs](in_expression_cppm_docs.md)

### `file`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](in_expression_cppm_docs.md)

### `fmt`

```
        if (val.type().type() != data_type_.type()) {
            UnrecoverableError(fmt::format("Mismatched type in ValueSet : {}, {}", val.type().To...
```

[↑ Back to docs](in_expression_cppm_docs.md)

### `for`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](in_expression_cppm_docs.md)

### `format`

```
        if (val.type().type() != data_type_.type()) {
            UnrecoverableError(fmt::format("Mismatched type in ValueSet : {}, {}", val.type().To...
```

[↑ Back to docs](in_expression_cppm_docs.md)


## G

### `GetHash`

```
                case LogicalType::kHugeInt:
                    return val.GetValue<HugeIntT>().GetHash();
                case LogicalType::kDecimal:
```

[↑ Back to docs](in_expression_cppm_docs.md)

### `GetValue`

```
                case LogicalType::kBoolean:
                    return std::hash<BooleanT>{}(val.GetValue<BooleanT>());
                case LogicalTy...
```

[↑ Back to docs](in_expression_cppm_docs.md)

### `GetVarchar`

```
                case LogicalType::kVarchar:
                    return std::hash<std::string>{}(val.GetVarchar());
                default:
```

[↑ Back to docs](in_expression_cppm_docs.md)

### `governing`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](in_expression_cppm_docs.md)


## H

### `Hash`

```

    struct ValueHasher {
        u64 operator()(const Value &val) const {
```

[↑ Back to docs](in_expression_cppm_docs.md)

### `HugeIntT`

```
                case LogicalType::kHugeInt:
                    return val.GetValue<HugeIntT>().GetHash();
                case LogicalType::kDecimal:
```

[↑ Back to docs](in_expression_cppm_docs.md)

### `hash`

```
                case LogicalType::kBoolean:
                    return std::hash<BooleanT>{}(val.GetValue<BooleanT>());
                case LogicalTy...
```

[↑ Back to docs](in_expression_cppm_docs.md)

### `https`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](in_expression_cppm_docs.md)


## I

### `InExpression`

```
            default:
                UnrecoverableError(fmt::format("Not supported type in ValueSet for InExpression: {}", LogicalType2Str(logical_typ...
```

[↑ Back to docs](in_expression_cppm_docs.md)

### `InType`

```

export enum class InType {
    kInvalid,
```

[↑ Back to docs](in_expression_cppm_docs.md)

### `Inc`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](in_expression_cppm_docs.md)

### `InfiniFlow`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](in_expression_cppm_docs.md)

### `IntegerT`

```
                case LogicalType::kInteger:
                    return std::hash<IntegerT>{}(val.GetValue<IntegerT>());
                case LogicalTy...
```

[↑ Back to docs](in_expression_cppm_docs.md)

### `illegal`

```

    // constructor will throw when illegal type is passed
    ValueSet(LogicalType logical_type) : data_type_(logical_type) {
```

[↑ Back to docs](in_expression_cppm_docs.md)

### `implied`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](in_expression_cppm_docs.md)

### `import`

```

import :value;
import :infinity_exception;
```

[↑ Back to docs](in_expression_cppm_docs.md)

### `in_expression`

```

export module infinity_core:in_expression;

```

[↑ Back to docs](in_expression_cppm_docs.md)

### `in_type`

```
public:
    InExpression(InType in_type, std::shared_ptr<BaseExpression> left_operand, std::vector<std::shared_ptr<BaseExpression>> arguments);

```

[↑ Back to docs](in_expression_cppm_docs.md)

### `in_type_`

```

    inline InType in_type() const { return in_type_; }

```

[↑ Back to docs](in_expression_cppm_docs.md)

### `infinity`

```

export module infinity_core:in_expression;

```

[↑ Back to docs](in_expression_cppm_docs.md)

### `infinity_core`

```

export module infinity_core:in_expression;

```

[↑ Back to docs](in_expression_cppm_docs.md)

### `infinity_exception`

```
import :value;
import :infinity_exception;
import :base_expression;
```

[↑ Back to docs](in_expression_cppm_docs.md)

### `inline`

```

    inline bool Exist(const Value &val) const { return set_.contains(val); }
    inline DataType Type() const { return data_type_; }
```

[↑ Back to docs](in_expression_cppm_docs.md)

### `internal_types`

```
import logical_type;
import internal_types;

```

[↑ Back to docs](in_expression_cppm_docs.md)


## K

### `KIND`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](in_expression_cppm_docs.md)


## L

### `LICENSE`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](in_expression_cppm_docs.md)

### `License`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](in_expression_cppm_docs.md)

### `Licensed`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](in_expression_cppm_docs.md)

### `LogicalType`

```
    // constructor will throw when illegal type is passed
    ValueSet(LogicalType logical_type) : data_type_(logical_type) {
        switch (logical_...
```

[↑ Back to docs](in_expression_cppm_docs.md)

### `LogicalType2Str`

```
            default:
                UnrecoverableError(fmt::format("Not supported type in ValueSet for InExpression: {}", LogicalType2Str(logical_typ...
```

[↑ Back to docs](in_expression_cppm_docs.md)

### `language`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](in_expression_cppm_docs.md)

### `law`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](in_expression_cppm_docs.md)

### `left_operand`

```
public:
    InExpression(InType in_type, std::shared_ptr<BaseExpression> left_operand, std::vector<std::shared_ptr<BaseExpression>> arguments);

```

[↑ Back to docs](in_expression_cppm_docs.md)

### `left_operand_ptr_`

```

    inline const std::shared_ptr<BaseExpression> &left_operand() const { return left_operand_ptr_; }

```

[↑ Back to docs](in_expression_cppm_docs.md)

### `lhs`

```
    struct ValueComparator {
        bool operator()(const Value &lhs, const Value &rhs) const { return lhs == rhs; }
    };
```

[↑ Back to docs](in_expression_cppm_docs.md)

### `licenses`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](in_expression_cppm_docs.md)

### `limitations`

```
// See the License for the specific language governing permissions and
// limitations under the License.

```

[↑ Back to docs](in_expression_cppm_docs.md)

### `logical_type`

```
import data_type;
import logical_type;
import internal_types;
```

[↑ Back to docs](in_expression_cppm_docs.md)


## M

### `Mismatched`

```
        if (val.type().type() != data_type_.type()) {
            UnrecoverableError(fmt::format("Mismatched type in ValueSet : {}, {}", val.type().To...
```

[↑ Back to docs](in_expression_cppm_docs.md)

### `may`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](in_expression_cppm_docs.md)

### `module`

```

module;

```

[↑ Back to docs](in_expression_cppm_docs.md)

### `move`

```
        }
        set_.emplace(std::move(val));
    }
```

[↑ Back to docs](in_expression_cppm_docs.md)


## N

### `Not`

```
            default:
                UnrecoverableError(fmt::format("Not supported type in ValueSet for InExpression: {}", LogicalType2Str(logical_typ...
```

[↑ Back to docs](in_expression_cppm_docs.md)

### `namespace`

```

namespace infinity {

```

[↑ Back to docs](in_expression_cppm_docs.md)

### `not`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](in_expression_cppm_docs.md)


## O

### `obtain`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](in_expression_cppm_docs.md)

### `operator`

```
    struct ValueComparator {
        bool operator()(const Value &lhs, const Value &rhs) const { return lhs == rhs; }
    };
```

[↑ Back to docs](in_expression_cppm_docs.md)

### `org`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](in_expression_cppm_docs.md)

### `other`

```

    bool Eq(const BaseExpression &other) const override;

```

[↑ Back to docs](in_expression_cppm_docs.md)

### `override`

```

    std::string ToString() const override;

```

[↑ Back to docs](in_expression_cppm_docs.md)


## P

### `passed`

```

    // constructor will throw when illegal type is passed
    ValueSet(LogicalType logical_type) : data_type_(logical_type) {
```

[↑ Back to docs](in_expression_cppm_docs.md)

### `permissions`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](in_expression_cppm_docs.md)

### `private`

```

private:
    struct ValueComparator {
```

[↑ Back to docs](in_expression_cppm_docs.md)

### `public`

```
class ValueSet {
public:
    void TryPut(Value &&val) {
```

[↑ Back to docs](in_expression_cppm_docs.md)


## R

### `required`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](in_expression_cppm_docs.md)

### `reserved`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](in_expression_cppm_docs.md)

### `return`

```
            UnrecoverableError(fmt::format("Mismatched type in ValueSet : {}, {}", val.type().ToString(), data_type_.ToString()));
            return;...
```

[↑ Back to docs](in_expression_cppm_docs.md)

### `rhs`

```
    struct ValueComparator {
        bool operator()(const Value &lhs, const Value &rhs) const { return lhs == rhs; }
    };
```

[↑ Back to docs](in_expression_cppm_docs.md)

### `rights`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](in_expression_cppm_docs.md)


## S

### `See`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](in_expression_cppm_docs.md)

### `SmallIntT`

```
                case LogicalType::kSmallInt:
                    return std::hash<SmallIntT>{}(val.GetValue<SmallIntT>());
                case Logica...
```

[↑ Back to docs](in_expression_cppm_docs.md)

### `set_`

```
        }
        set_.emplace(std::move(val));
    }
```

[↑ Back to docs](in_expression_cppm_docs.md)

### `shared_ptr`

```
public:
    InExpression(InType in_type, std::shared_ptr<BaseExpression> left_operand, std::vector<std::shared_ptr<BaseExpression>> arguments);

```

[↑ Back to docs](in_expression_cppm_docs.md)

### `software`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](in_expression_cppm_docs.md)

### `specific`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](in_expression_cppm_docs.md)

### `std`

```
        }
        set_.emplace(std::move(val));
    }
```

[↑ Back to docs](in_expression_cppm_docs.md)

### `string`

```
                case LogicalType::kVarchar:
                    return std::hash<std::string>{}(val.GetVarchar());
                default:
```

[↑ Back to docs](in_expression_cppm_docs.md)

### `struct`

```

    // constructor will throw when illegal type is passed
    ValueSet(LogicalType logical_type) : data_type_(logical_type) {
```

[↑ Back to docs](in_expression_cppm_docs.md)

### `supported`

```

// in_expression supported types
// kBoolean = 0,
```

[↑ Back to docs](in_expression_cppm_docs.md)

### `switch`

```
    ValueSet(LogicalType logical_type) : data_type_(logical_type) {
        switch (logical_type) {
            case LogicalType::kBoolean:
```

[↑ Back to docs](in_expression_cppm_docs.md)


## T

### `TinyIntT`

```
                case LogicalType::kTinyInt:
                    return std::hash<TinyIntT>{}(val.GetValue<TinyIntT>());
                case LogicalTy...
```

[↑ Back to docs](in_expression_cppm_docs.md)

### `ToString`

```
        if (val.type().type() != data_type_.type()) {
            UnrecoverableError(fmt::format("Mismatched type in ValueSet : {}, {}", val.type().To...
```

[↑ Back to docs](in_expression_cppm_docs.md)

### `TryPut`

```
public:
    void TryPut(Value &&val) {
        if (val.type().type() != data_type_.type()) {
```

[↑ Back to docs](in_expression_cppm_docs.md)

### `Type`

```
    inline bool Exist(const Value &val) const { return set_.contains(val); }
    inline DataType Type() const { return data_type_; }

```

[↑ Back to docs](in_expression_cppm_docs.md)

### `TypeOfArguments`

```

    inline DataType TypeOfArguments() const { return set_.Type(); }

```

[↑ Back to docs](in_expression_cppm_docs.md)

### `the`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](in_expression_cppm_docs.md)

### `this`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](in_expression_cppm_docs.md)

### `throw`

```

    // constructor will throw when illegal type is passed
    ValueSet(LogicalType logical_type) : data_type_(logical_type) {
```

[↑ Back to docs](in_expression_cppm_docs.md)

### `type`

```

import data_type;
import logical_type;
```

[↑ Back to docs](in_expression_cppm_docs.md)

### `types`

```
import logical_type;
import internal_types;

```

[↑ Back to docs](in_expression_cppm_docs.md)


## U

### `Unless`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](in_expression_cppm_docs.md)

### `UnrecoverableError`

```
        if (val.type().type() != data_type_.type()) {
            UnrecoverableError(fmt::format("Mismatched type in ValueSet : {}, {}", val.type().To...
```

[↑ Back to docs](in_expression_cppm_docs.md)

### `u64`

```
    struct ValueHasher {
        u64 operator()(const Value &val) const {
            switch (val.type().type()) {
```

[↑ Back to docs](in_expression_cppm_docs.md)

### `under`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](in_expression_cppm_docs.md)

### `unordered_set`

```
    DataType data_type_;
    std::unordered_set<Value, ValueHasher, ValueComparator> set_;
};
```

[↑ Back to docs](in_expression_cppm_docs.md)

### `use`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](in_expression_cppm_docs.md)


## V

### `Value`

```

class ValueSet {
public:
```

[↑ Back to docs](in_expression_cppm_docs.md)

### `ValueComparator`

```
private:
    struct ValueComparator {
        bool operator()(const Value &lhs, const Value &rhs) const { return lhs == rhs; }
```

[↑ Back to docs](in_expression_cppm_docs.md)

### `ValueHasher`

```

    struct ValueHasher {
        u64 operator()(const Value &val) const {
```

[↑ Back to docs](in_expression_cppm_docs.md)

### `ValueSet`

```

class ValueSet {
public:
```

[↑ Back to docs](in_expression_cppm_docs.md)

### `Version`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](in_expression_cppm_docs.md)

### `val`

```

import :value;
import :infinity_exception;
```

[↑ Back to docs](in_expression_cppm_docs.md)

### `value`

```

import :value;
import :infinity_exception;
```

[↑ Back to docs](in_expression_cppm_docs.md)

### `vector`

```
public:
    InExpression(InType in_type, std::shared_ptr<BaseExpression> left_operand, std::vector<std::shared_ptr<BaseExpression>> arguments);

```

[↑ Back to docs](in_expression_cppm_docs.md)

### `void`

```
public:
    void TryPut(Value &&val) {
        if (val.type().type() != data_type_.type()) {
```

[↑ Back to docs](in_expression_cppm_docs.md)


## W

### `WARRANTIES`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](in_expression_cppm_docs.md)

### `WITHOUT`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](in_expression_cppm_docs.md)

### `when`

```

    // constructor will throw when illegal type is passed
    ValueSet(LogicalType logical_type) : data_type_(logical_type) {
```

[↑ Back to docs](in_expression_cppm_docs.md)

### `will`

```

    // constructor will throw when illegal type is passed
    ValueSet(LogicalType logical_type) : data_type_(logical_type) {
```

[↑ Back to docs](in_expression_cppm_docs.md)

### `with`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](in_expression_cppm_docs.md)

### `writing`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](in_expression_cppm_docs.md)

### `www`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](in_expression_cppm_docs.md)


## Y

### `You`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](in_expression_cppm_docs.md)

### `you`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](in_expression_cppm_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
