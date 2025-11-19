# Keywords Index: aggregate_function_set_impl.cpp

**Source:** `src/function/aggregate_function_set_impl.cpp`
**Total Keywords:** 131

---


## A

### `ANY`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](aggregate_function_set_impl_cpp_docs.md)

### `AddFunction`

```

void AggregateFunctionSet::AddFunction(const AggregateFunction &func) { functions_.emplace_back(func); }

```

[↑ Back to docs](aggregate_function_set_impl_cpp_docs.md)

### `AggregateFunction`

```

AggregateFunctionSet::~AggregateFunctionSet() { functions_.clear(); }

```

[↑ Back to docs](aggregate_function_set_impl_cpp_docs.md)

### `AggregateFunctionSet`

```

AggregateFunctionSet::~AggregateFunctionSet() { functions_.clear(); }

```

[↑ Back to docs](aggregate_function_set_impl_cpp_docs.md)

### `AggregateFunctionWithEmptyArgs`

```
    if (argument.get() == nullptr) {
        Status status = Status::AggregateFunctionWithEmptyArgs();
        RecoverableError(status);
```

[↑ Back to docs](aggregate_function_set_impl_cpp_docs.md)

### `All`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](aggregate_function_set_impl_cpp_docs.md)

### `Apache`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](aggregate_function_set_impl_cpp_docs.md)

### `aggregate_function`

```

module infinity_core:aggregate_function_set.impl;

```

[↑ Back to docs](aggregate_function_set_impl_cpp_docs.md)

### `aggregate_function_set`

```

module infinity_core:aggregate_function_set.impl;

```

[↑ Back to docs](aggregate_function_set_impl_cpp_docs.md)

### `agreed`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](aggregate_function_set_impl_cpp_docs.md)

### `and`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](aggregate_function_set_impl_cpp_docs.md)

### `apache`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](aggregate_function_set_impl_cpp_docs.md)

### `applicable`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](aggregate_function_set_impl_cpp_docs.md)

### `argument`

```

AggregateFunction AggregateFunctionSet::GetMostMatchFunction(const std::shared_ptr<BaseExpression> &input_argument) {
    i64 lowest_cost = std::nume...
```

[↑ Back to docs](aggregate_function_set_impl_cpp_docs.md)

### `argument_type_`

```

    i64 cost = CastTable::instance().GetCastCost(argument->Type().type(), func.argument_type_.type());

```

[↑ Back to docs](aggregate_function_set_impl_cpp_docs.md)

### `auto`

```
        ss << "Candidate functions: " << std::endl;
        for (auto &function : functions_) {
            ss << function.ToString() << std::endl;
```

[↑ Back to docs](aggregate_function_set_impl_cpp_docs.md)


## B

### `BASIS`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](aggregate_function_set_impl_cpp_docs.md)

### `BaseExpression`

```

AggregateFunction AggregateFunctionSet::GetMostMatchFunction(const std::shared_ptr<BaseExpression> &input_argument) {
    i64 lowest_cost = std::nume...
```

[↑ Back to docs](aggregate_function_set_impl_cpp_docs.md)

### `base_expression`

```
import :aggregate_function_set;
import :base_expression;
import :aggregate_function;
```

[↑ Back to docs](aggregate_function_set_impl_cpp_docs.md)


## C

### `CONDITIONS`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](aggregate_function_set_impl_cpp_docs.md)

### `Can`

```
        std::string function_str = FunctionSet::ToString(name_, {input_argument});
        ss << "Can't find matched function for " << function_str <<...
```

[↑ Back to docs](aggregate_function_set_impl_cpp_docs.md)

### `Candidate`

```
        ss << "Can't find matched function for " << function_str << std::endl;
        ss << "Candidate functions: " << std::endl;
        for (auto &...
```

[↑ Back to docs](aggregate_function_set_impl_cpp_docs.md)

### `CastTable`

```

    i64 cost = CastTable::instance().GetCastCost(argument->Type().type(), func.argument_type_.type());

```

[↑ Back to docs](aggregate_function_set_impl_cpp_docs.md)

### `Copyright`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](aggregate_function_set_impl_cpp_docs.md)

### `candidate`

```
    size_t function_count = functions_.size();
    std::vector<i64> candidates_index;

```

[↑ Back to docs](aggregate_function_set_impl_cpp_docs.md)

### `candidates_index`

```
    size_t function_count = functions_.size();
    std::vector<i64> candidates_index;

```

[↑ Back to docs](aggregate_function_set_impl_cpp_docs.md)

### `cast_table`

```
import :aggregate_function;
import :cast_table;
import :status;
```

[↑ Back to docs](aggregate_function_set_impl_cpp_docs.md)

### `clear`

```

AggregateFunctionSet::~AggregateFunctionSet() { functions_.clear(); }

```

[↑ Back to docs](aggregate_function_set_impl_cpp_docs.md)

### `compliance`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](aggregate_function_set_impl_cpp_docs.md)

### `const`

```

void AggregateFunctionSet::AddFunction(const AggregateFunction &func) { functions_.emplace_back(func); }

```

[↑ Back to docs](aggregate_function_set_impl_cpp_docs.md)

### `continue`

```
                candidates_index.emplace_back(i);
                continue;
            }
```

[↑ Back to docs](aggregate_function_set_impl_cpp_docs.md)

### `copy`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](aggregate_function_set_impl_cpp_docs.md)

### `cost`

```
AggregateFunction AggregateFunctionSet::GetMostMatchFunction(const std::shared_ptr<BaseExpression> &input_argument) {
    i64 lowest_cost = std::numer...
```

[↑ Back to docs](aggregate_function_set_impl_cpp_docs.md)


## D

### `distributed`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](aggregate_function_set_impl_cpp_docs.md)


## E

### `either`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](aggregate_function_set_impl_cpp_docs.md)

### `emplace_back`

```

void AggregateFunctionSet::AddFunction(const AggregateFunction &func) { functions_.emplace_back(func); }

```

[↑ Back to docs](aggregate_function_set_impl_cpp_docs.md)

### `empty`

```

    if (candidates_index.empty()) {
        // No matched function
```

[↑ Back to docs](aggregate_function_set_impl_cpp_docs.md)

### `endl`

```
        std::string function_str = FunctionSet::ToString(name_, {input_argument});
        ss << "Can't find matched function for " << function_str <<...
```

[↑ Back to docs](aggregate_function_set_impl_cpp_docs.md)

### `except`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](aggregate_function_set_impl_cpp_docs.md)

### `express`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](aggregate_function_set_impl_cpp_docs.md)


## F

### `FunctionNotFound`

```
        LOG_ERROR(ss.str());
        Status status = Status::FunctionNotFound(function_str);
        RecoverableError(status);
```

[↑ Back to docs](aggregate_function_set_impl_cpp_docs.md)

### `FunctionSet`

```

AggregateFunctionSet::~AggregateFunctionSet() { functions_.clear(); }

```

[↑ Back to docs](aggregate_function_set_impl_cpp_docs.md)

### `file`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](aggregate_function_set_impl_cpp_docs.md)

### `find`

```
        std::string function_str = FunctionSet::ToString(name_, {input_argument});
        ss << "Can't find matched function for " << function_str <<...
```

[↑ Back to docs](aggregate_function_set_impl_cpp_docs.md)

### `for`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](aggregate_function_set_impl_cpp_docs.md)

### `func`

```

module infinity_core:aggregate_function_set.impl;

```

[↑ Back to docs](aggregate_function_set_impl_cpp_docs.md)

### `function`

```

module infinity_core:aggregate_function_set.impl;

```

[↑ Back to docs](aggregate_function_set_impl_cpp_docs.md)

### `function_count`

```
    i64 lowest_cost = std::numeric_limits<i64>::max();
    size_t function_count = functions_.size();
    std::vector<i64> candidates_index;
```

[↑ Back to docs](aggregate_function_set_impl_cpp_docs.md)

### `function_str`

```
        std::stringstream ss;
        std::string function_str = FunctionSet::ToString(name_, {input_argument});
        ss << "Can't find matched fun...
```

[↑ Back to docs](aggregate_function_set_impl_cpp_docs.md)

### `functions`

```

AggregateFunctionSet::~AggregateFunctionSet() { functions_.clear(); }

```

[↑ Back to docs](aggregate_function_set_impl_cpp_docs.md)

### `functions_`

```

AggregateFunctionSet::~AggregateFunctionSet() { functions_.clear(); }

```

[↑ Back to docs](aggregate_function_set_impl_cpp_docs.md)


## G

### `GetCastCost`

```

    i64 cost = CastTable::instance().GetCastCost(argument->Type().type(), func.argument_type_.type());

```

[↑ Back to docs](aggregate_function_set_impl_cpp_docs.md)

### `GetMostMatchFunction`

```

AggregateFunction AggregateFunctionSet::GetMostMatchFunction(const std::shared_ptr<BaseExpression> &input_argument) {
    i64 lowest_cost = std::nume...
```

[↑ Back to docs](aggregate_function_set_impl_cpp_docs.md)

### `get`

```
i64 AggregateFunctionSet::MatchFunctionCost(const AggregateFunction &func, const std::shared_ptr<BaseExpression> &argument) {
    if (argument.get() =...
```

[↑ Back to docs](aggregate_function_set_impl_cpp_docs.md)

### `governing`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](aggregate_function_set_impl_cpp_docs.md)


## H

### `Have`

```
        if (cost >= 0 && cost <= lowest_cost) {
            // Have matched function and may be one of the candidate
            if (cost == lowest_co...
```

[↑ Back to docs](aggregate_function_set_impl_cpp_docs.md)

### `https`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](aggregate_function_set_impl_cpp_docs.md)


## I

### `Inc`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](aggregate_function_set_impl_cpp_docs.md)

### `InfiniFlow`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](aggregate_function_set_impl_cpp_docs.md)

### `i64`

```
AggregateFunction AggregateFunctionSet::GetMostMatchFunction(const std::shared_ptr<BaseExpression> &input_argument) {
    i64 lowest_cost = std::numer...
```

[↑ Back to docs](aggregate_function_set_impl_cpp_docs.md)

### `impl`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](aggregate_function_set_impl_cpp_docs.md)

### `implied`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](aggregate_function_set_impl_cpp_docs.md)

### `import`

```

import :aggregate_function_set;
import :base_expression;
```

[↑ Back to docs](aggregate_function_set_impl_cpp_docs.md)

### `index`

```
    size_t function_count = functions_.size();
    std::vector<i64> candidates_index;

```

[↑ Back to docs](aggregate_function_set_impl_cpp_docs.md)

### `infinity`

```

module infinity_core:aggregate_function_set.impl;

```

[↑ Back to docs](aggregate_function_set_impl_cpp_docs.md)

### `infinity_core`

```

module infinity_core:aggregate_function_set.impl;

```

[↑ Back to docs](aggregate_function_set_impl_cpp_docs.md)

### `infinity_exception`

```
import :status;
import :infinity_exception;

```

[↑ Back to docs](aggregate_function_set_impl_cpp_docs.md)

### `input_argument`

```

AggregateFunction AggregateFunctionSet::GetMostMatchFunction(const std::shared_ptr<BaseExpression> &input_argument) {
    i64 lowest_cost = std::nume...
```

[↑ Back to docs](aggregate_function_set_impl_cpp_docs.md)

### `instance`

```

    i64 cost = CastTable::instance().GetCastCost(argument->Type().type(), func.argument_type_.type());

```

[↑ Back to docs](aggregate_function_set_impl_cpp_docs.md)


## K

### `KIND`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](aggregate_function_set_impl_cpp_docs.md)


## L

### `LICENSE`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](aggregate_function_set_impl_cpp_docs.md)

### `LOG_ERROR`

```
        }
        LOG_ERROR(ss.str());
        Status status = Status::FunctionNotFound(function_str);
```

[↑ Back to docs](aggregate_function_set_impl_cpp_docs.md)

### `License`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](aggregate_function_set_impl_cpp_docs.md)

### `Licensed`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](aggregate_function_set_impl_cpp_docs.md)

### `language`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](aggregate_function_set_impl_cpp_docs.md)

### `law`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](aggregate_function_set_impl_cpp_docs.md)

### `licenses`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](aggregate_function_set_impl_cpp_docs.md)

### `limitations`

```
// See the License for the specific language governing permissions and
// limitations under the License.

```

[↑ Back to docs](aggregate_function_set_impl_cpp_docs.md)

### `lowest_cost`

```
AggregateFunction AggregateFunctionSet::GetMostMatchFunction(const std::shared_ptr<BaseExpression> &input_argument) {
    i64 lowest_cost = std::numer...
```

[↑ Back to docs](aggregate_function_set_impl_cpp_docs.md)


## M

### `MatchFunctionCost`

```
        AggregateFunction &function = functions_[i];
        i64 cost = MatchFunctionCost(function, input_argument);
        if (cost >= 0 && cost <= ...
```

[↑ Back to docs](aggregate_function_set_impl_cpp_docs.md)

### `Matched`

```
        ss << "Multiple matched functions of " << function_str << std::endl;
        ss << "Matched candidate functions: " << std::endl;
        for (...
```

[↑ Back to docs](aggregate_function_set_impl_cpp_docs.md)

### `Multiple`

```
        std::string function_str = FunctionSet::ToString(name_, {input_argument});
        ss << "Multiple matched functions of " << function_str << s...
```

[↑ Back to docs](aggregate_function_set_impl_cpp_docs.md)

### `matched`

```
        if (cost >= 0 && cost <= lowest_cost) {
            // Have matched function and may be one of the candidate
            if (cost == lowest_co...
```

[↑ Back to docs](aggregate_function_set_impl_cpp_docs.md)

### `max`

```
AggregateFunction AggregateFunctionSet::GetMostMatchFunction(const std::shared_ptr<BaseExpression> &input_argument) {
    i64 lowest_cost = std::numer...
```

[↑ Back to docs](aggregate_function_set_impl_cpp_docs.md)

### `may`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](aggregate_function_set_impl_cpp_docs.md)

### `module`

```

module infinity_core:aggregate_function_set.impl;

```

[↑ Back to docs](aggregate_function_set_impl_cpp_docs.md)

### `multiple`

```
    if (candidates_index.size() > 1) {
        // multiple functions matched
        std::stringstream ss;
```

[↑ Back to docs](aggregate_function_set_impl_cpp_docs.md)


## N

### `name_`

```
        std::stringstream ss;
        std::string function_str = FunctionSet::ToString(name_, {input_argument});
        ss << "Can't find matched fun...
```

[↑ Back to docs](aggregate_function_set_impl_cpp_docs.md)

### `namespace`

```

namespace infinity {

```

[↑ Back to docs](aggregate_function_set_impl_cpp_docs.md)

### `not`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](aggregate_function_set_impl_cpp_docs.md)

### `nullptr`

```
i64 AggregateFunctionSet::MatchFunctionCost(const AggregateFunction &func, const std::shared_ptr<BaseExpression> &argument) {
    if (argument.get() =...
```

[↑ Back to docs](aggregate_function_set_impl_cpp_docs.md)

### `numeric_limits`

```
AggregateFunction AggregateFunctionSet::GetMostMatchFunction(const std::shared_ptr<BaseExpression> &input_argument) {
    i64 lowest_cost = std::numer...
```

[↑ Back to docs](aggregate_function_set_impl_cpp_docs.md)


## O

### `obtain`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](aggregate_function_set_impl_cpp_docs.md)

### `one`

```
        if (cost >= 0 && cost <= lowest_cost) {
            // Have matched function and may be one of the candidate
            if (cost == lowest_co...
```

[↑ Back to docs](aggregate_function_set_impl_cpp_docs.md)

### `org`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](aggregate_function_set_impl_cpp_docs.md)


## P

### `permissions`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](aggregate_function_set_impl_cpp_docs.md)


## R

### `RecoverableError`

```
        Status status = Status::FunctionNotFound(function_str);
        RecoverableError(status);
    }
```

[↑ Back to docs](aggregate_function_set_impl_cpp_docs.md)

### `required`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](aggregate_function_set_impl_cpp_docs.md)

### `reserved`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](aggregate_function_set_impl_cpp_docs.md)

### `return`

```

    return functions_[candidates_index[0]];
}
```

[↑ Back to docs](aggregate_function_set_impl_cpp_docs.md)

### `rights`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](aggregate_function_set_impl_cpp_docs.md)


## S

### `See`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](aggregate_function_set_impl_cpp_docs.md)

### `Status`

```
        LOG_ERROR(ss.str());
        Status status = Status::FunctionNotFound(function_str);
        RecoverableError(status);
```

[↑ Back to docs](aggregate_function_set_impl_cpp_docs.md)

### `shared_ptr`

```

AggregateFunction AggregateFunctionSet::GetMostMatchFunction(const std::shared_ptr<BaseExpression> &input_argument) {
    i64 lowest_cost = std::nume...
```

[↑ Back to docs](aggregate_function_set_impl_cpp_docs.md)

### `size`

```
    i64 lowest_cost = std::numeric_limits<i64>::max();
    size_t function_count = functions_.size();
    std::vector<i64> candidates_index;
```

[↑ Back to docs](aggregate_function_set_impl_cpp_docs.md)

### `size_t`

```
    i64 lowest_cost = std::numeric_limits<i64>::max();
    size_t function_count = functions_.size();
    std::vector<i64> candidates_index;
```

[↑ Back to docs](aggregate_function_set_impl_cpp_docs.md)

### `software`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](aggregate_function_set_impl_cpp_docs.md)

### `specific`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](aggregate_function_set_impl_cpp_docs.md)

### `status`

```
import :cast_table;
import :status;
import :infinity_exception;
```

[↑ Back to docs](aggregate_function_set_impl_cpp_docs.md)

### `std`

```

import std;

```

[↑ Back to docs](aggregate_function_set_impl_cpp_docs.md)

### `str`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](aggregate_function_set_impl_cpp_docs.md)

### `string`

```
        // No matched function
        std::stringstream ss;
        std::string function_str = FunctionSet::ToString(name_, {input_argument});
```

[↑ Back to docs](aggregate_function_set_impl_cpp_docs.md)

### `stringstream`

```
        // No matched function
        std::stringstream ss;
        std::string function_str = FunctionSet::ToString(name_, {input_argument});
```

[↑ Back to docs](aggregate_function_set_impl_cpp_docs.md)


## T

### `ToString`

```
        std::stringstream ss;
        std::string function_str = FunctionSet::ToString(name_, {input_argument});
        ss << "Can't find matched fun...
```

[↑ Back to docs](aggregate_function_set_impl_cpp_docs.md)

### `Type`

```

    i64 cost = CastTable::instance().GetCastCost(argument->Type().type(), func.argument_type_.type());

```

[↑ Back to docs](aggregate_function_set_impl_cpp_docs.md)

### `the`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](aggregate_function_set_impl_cpp_docs.md)

### `this`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](aggregate_function_set_impl_cpp_docs.md)

### `type`

```

    i64 cost = CastTable::instance().GetCastCost(argument->Type().type(), func.argument_type_.type());

```

[↑ Back to docs](aggregate_function_set_impl_cpp_docs.md)


## U

### `Unless`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](aggregate_function_set_impl_cpp_docs.md)

### `under`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](aggregate_function_set_impl_cpp_docs.md)

### `use`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](aggregate_function_set_impl_cpp_docs.md)


## V

### `Version`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](aggregate_function_set_impl_cpp_docs.md)

### `vector`

```
    size_t function_count = functions_.size();
    std::vector<i64> candidates_index;

```

[↑ Back to docs](aggregate_function_set_impl_cpp_docs.md)

### `void`

```

void AggregateFunctionSet::AddFunction(const AggregateFunction &func) { functions_.emplace_back(func); }

```

[↑ Back to docs](aggregate_function_set_impl_cpp_docs.md)


## W

### `WARRANTIES`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](aggregate_function_set_impl_cpp_docs.md)

### `WITHOUT`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](aggregate_function_set_impl_cpp_docs.md)

### `with`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](aggregate_function_set_impl_cpp_docs.md)

### `writing`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](aggregate_function_set_impl_cpp_docs.md)

### `www`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](aggregate_function_set_impl_cpp_docs.md)


## Y

### `You`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](aggregate_function_set_impl_cpp_docs.md)

### `you`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](aggregate_function_set_impl_cpp_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
