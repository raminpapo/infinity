# Keywords Index: quarter_impl.cpp

**Source:** `src/function/scalar/quarter_impl.cpp`
**Total Keywords:** 128

---


## A

### `ANY`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](quarter_impl_cpp_docs.md)

### `AddFunction`

```
                                         &ScalarFunction::UnaryFunctionWithFailure<DateT, BigIntT, QuarterFunction>);
    function_set_ptr->AddFunctio...
```

[↑ Back to docs](quarter_impl_cpp_docs.md)

### `AddFunctionSet`

```

    NewCatalog::AddFunctionSet(catalog_ptr, function_set_ptr);
}
```

[↑ Back to docs](quarter_impl_cpp_docs.md)

### `All`

```
// Copyright(C) 2025 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](quarter_impl_cpp_docs.md)

### `Apache`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](quarter_impl_cpp_docs.md)

### `agreed`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](quarter_impl_cpp_docs.md)

### `and`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](quarter_impl_cpp_docs.md)

### `apache`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](quarter_impl_cpp_docs.md)

### `applicable`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](quarter_impl_cpp_docs.md)

### `auto`

```
inline bool QuarterFunction::Run(DateT left, BigIntT &result) {
    auto month = DateT::GetDatePart(left, TimeUnit::kMonth);
    switch (month) {
```

[↑ Back to docs](quarter_impl_cpp_docs.md)


## B

### `BASIS`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](quarter_impl_cpp_docs.md)

### `BigIntT`

```
template <>
inline bool QuarterFunction::Run(DateT left, BigIntT &result) {
    auto month = DateT::GetDatePart(left, TimeUnit::kMonth);
```

[↑ Back to docs](quarter_impl_cpp_docs.md)

### `bool`

```
    template <typename TA, typename TB>
    static inline bool Run(TA left, TB &result) {
        Status status = Status::NotSupport("Not implemented"...
```

[↑ Back to docs](quarter_impl_cpp_docs.md)

### `break`

```
            result = 1;
            break;
        case 4:
```

[↑ Back to docs](quarter_impl_cpp_docs.md)


## C

### `CONDITIONS`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](quarter_impl_cpp_docs.md)

### `Copyright`

```
// Copyright(C) 2025 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](quarter_impl_cpp_docs.md)

### `case`

```
    switch (month) {
        case 1:
        case 2:
```

[↑ Back to docs](quarter_impl_cpp_docs.md)

### `catalog_ptr`

```

void RegisterQuarterFunction(NewCatalog *catalog_ptr) {
    std::string func_name = "quarter";
```

[↑ Back to docs](quarter_impl_cpp_docs.md)

### `column_vector`

```
import :status;
import :column_vector;
import :infinity_exception;
```

[↑ Back to docs](quarter_impl_cpp_docs.md)

### `compliance`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](quarter_impl_cpp_docs.md)

### `copy`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](quarter_impl_cpp_docs.md)


## D

### `DataType`

```
    ScalarFunction quarter_date_function(func_name,
                                         {DataType(LogicalType::kDate)},
                         ...
```

[↑ Back to docs](quarter_impl_cpp_docs.md)

### `Date`

```
template <>
inline bool QuarterFunction::Run(DateT left, BigIntT &result) {
    auto month = DateT::GetDatePart(left, TimeUnit::kMonth);
```

[↑ Back to docs](quarter_impl_cpp_docs.md)

### `DateT`

```
template <>
inline bool QuarterFunction::Run(DateT left, BigIntT &result) {
    auto month = DateT::GetDatePart(left, TimeUnit::kMonth);
```

[↑ Back to docs](quarter_impl_cpp_docs.md)

### `DateTimeT`

```
template <>
inline bool QuarterFunction::Run(DateTimeT left, BigIntT &result) {
    auto month = DateTimeT::GetDateTimePart(left, TimeUnit::kMonth);
```

[↑ Back to docs](quarter_impl_cpp_docs.md)

### `Datetime`

```
        default:
            Status status = Status::InvalidParameterValue("Datetime", "month", "Your month is invalid");
            RecoverableError...
```

[↑ Back to docs](quarter_impl_cpp_docs.md)

### `data_type`

```
import internal_types;
import data_type;
import logical_type;
```

[↑ Back to docs](quarter_impl_cpp_docs.md)

### `default`

```
            break;
        default:
            Status status = Status::InvalidParameterValue("Date", "month", "Your month is invalid");
```

[↑ Back to docs](quarter_impl_cpp_docs.md)

### `distributed`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](quarter_impl_cpp_docs.md)


## E

### `either`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](quarter_impl_cpp_docs.md)

### `except`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](quarter_impl_cpp_docs.md)

### `express`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](quarter_impl_cpp_docs.md)


## F

### `false`

```
        RecoverableError(status);
        return false;
    }
```

[↑ Back to docs](quarter_impl_cpp_docs.md)

### `file`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](quarter_impl_cpp_docs.md)

### `for`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](quarter_impl_cpp_docs.md)

### `func_name`

```
void RegisterQuarterFunction(NewCatalog *catalog_ptr) {
    std::string func_name = "quarter";

```

[↑ Back to docs](quarter_impl_cpp_docs.md)

### `function_set_ptr`

```

    std::shared_ptr<ScalarFunctionSet> function_set_ptr = std::make_shared<ScalarFunctionSet>(func_name);

```

[↑ Back to docs](quarter_impl_cpp_docs.md)


## G

### `GetDatePart`

```
inline bool QuarterFunction::Run(DateT left, BigIntT &result) {
    auto month = DateT::GetDatePart(left, TimeUnit::kMonth);
    switch (month) {
```

[↑ Back to docs](quarter_impl_cpp_docs.md)

### `GetDateTimePart`

```
inline bool QuarterFunction::Run(DateTimeT left, BigIntT &result) {
    auto month = DateTimeT::GetDateTimePart(left, TimeUnit::kMonth);
    switch (m...
```

[↑ Back to docs](quarter_impl_cpp_docs.md)

### `governing`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](quarter_impl_cpp_docs.md)


## H

### `https`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](quarter_impl_cpp_docs.md)


## I

### `Inc`

```
// Copyright(C) 2025 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](quarter_impl_cpp_docs.md)

### `InfiniFlow`

```
// Copyright(C) 2025 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](quarter_impl_cpp_docs.md)

### `InvalidParameterValue`

```
        default:
            Status status = Status::InvalidParameterValue("Date", "month", "Your month is invalid");
            RecoverableError(sta...
```

[↑ Back to docs](quarter_impl_cpp_docs.md)

### `impl`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](quarter_impl_cpp_docs.md)

### `implemented`

```
    static inline bool Run(TA left, TB &result) {
        Status status = Status::NotSupport("Not implemented");
        RecoverableError(status);
```

[↑ Back to docs](quarter_impl_cpp_docs.md)

### `implied`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](quarter_impl_cpp_docs.md)

### `import`

```

import :quarter;
import :new_catalog;
```

[↑ Back to docs](quarter_impl_cpp_docs.md)

### `infinity`

```

module infinity_core:quarter.impl;

```

[↑ Back to docs](quarter_impl_cpp_docs.md)

### `infinity_core`

```

module infinity_core:quarter.impl;

```

[↑ Back to docs](quarter_impl_cpp_docs.md)

### `infinity_exception`

```
import :column_vector;
import :infinity_exception;
import :scalar_function;
```

[↑ Back to docs](quarter_impl_cpp_docs.md)

### `inline`

```
    template <typename TA, typename TB>
    static inline bool Run(TA left, TB &result) {
        Status status = Status::NotSupport("Not implemented"...
```

[↑ Back to docs](quarter_impl_cpp_docs.md)

### `internal_types`

```

import internal_types;
import data_type;
```

[↑ Back to docs](quarter_impl_cpp_docs.md)

### `invalid`

```
        default:
            Status status = Status::InvalidParameterValue("Date", "month", "Your month is invalid");
            RecoverableError(sta...
```

[↑ Back to docs](quarter_impl_cpp_docs.md)


## K

### `KIND`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](quarter_impl_cpp_docs.md)


## L

### `LICENSE`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](quarter_impl_cpp_docs.md)

### `License`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](quarter_impl_cpp_docs.md)

### `Licensed`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](quarter_impl_cpp_docs.md)

### `LogicalType`

```
    ScalarFunction quarter_date_function(func_name,
                                         {DataType(LogicalType::kDate)},
                         ...
```

[↑ Back to docs](quarter_impl_cpp_docs.md)

### `language`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](quarter_impl_cpp_docs.md)

### `law`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](quarter_impl_cpp_docs.md)

### `left`

```
    template <typename TA, typename TB>
    static inline bool Run(TA left, TB &result) {
        Status status = Status::NotSupport("Not implemented"...
```

[↑ Back to docs](quarter_impl_cpp_docs.md)

### `licenses`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](quarter_impl_cpp_docs.md)

### `limitations`

```
// See the License for the specific language governing permissions and
// limitations under the License.

```

[↑ Back to docs](quarter_impl_cpp_docs.md)

### `logical_type`

```
import data_type;
import logical_type;

```

[↑ Back to docs](quarter_impl_cpp_docs.md)


## M

### `make_shared`

```

    std::shared_ptr<ScalarFunctionSet> function_set_ptr = std::make_shared<ScalarFunctionSet>(func_name);

```

[↑ Back to docs](quarter_impl_cpp_docs.md)

### `may`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](quarter_impl_cpp_docs.md)

### `module`

```

module infinity_core:quarter.impl;

```

[↑ Back to docs](quarter_impl_cpp_docs.md)

### `month`

```
inline bool QuarterFunction::Run(DateT left, BigIntT &result) {
    auto month = DateT::GetDatePart(left, TimeUnit::kMonth);
    switch (month) {
```

[↑ Back to docs](quarter_impl_cpp_docs.md)


## N

### `NewCatalog`

```

void RegisterQuarterFunction(NewCatalog *catalog_ptr) {
    std::string func_name = "quarter";
```

[↑ Back to docs](quarter_impl_cpp_docs.md)

### `Not`

```
    static inline bool Run(TA left, TB &result) {
        Status status = Status::NotSupport("Not implemented");
        RecoverableError(status);
```

[↑ Back to docs](quarter_impl_cpp_docs.md)

### `NotSupport`

```
    static inline bool Run(TA left, TB &result) {
        Status status = Status::NotSupport("Not implemented");
        RecoverableError(status);
```

[↑ Back to docs](quarter_impl_cpp_docs.md)

### `namespace`

```

namespace infinity {

```

[↑ Back to docs](quarter_impl_cpp_docs.md)

### `new_catalog`

```
import :quarter;
import :new_catalog;
import :status;
```

[↑ Back to docs](quarter_impl_cpp_docs.md)

### `not`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](quarter_impl_cpp_docs.md)


## O

### `obtain`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](quarter_impl_cpp_docs.md)

### `org`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](quarter_impl_cpp_docs.md)


## P

### `permissions`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](quarter_impl_cpp_docs.md)


## Q

### `QuarterFunction`

```

struct QuarterFunction {
    template <typename TA, typename TB>
```

[↑ Back to docs](quarter_impl_cpp_docs.md)

### `quarter`

```

module infinity_core:quarter.impl;

```

[↑ Back to docs](quarter_impl_cpp_docs.md)

### `quarter_date_function`

```

    ScalarFunction quarter_date_function(func_name,
                                         {DataType(LogicalType::kDate)},
```

[↑ Back to docs](quarter_impl_cpp_docs.md)

### `quarter_datetime_function`

```

    ScalarFunction quarter_datetime_function(func_name,
                                             {DataType(LogicalType::kDateTime)},
```

[↑ Back to docs](quarter_impl_cpp_docs.md)

### `quarter_timestamp_function`

```

    ScalarFunction quarter_timestamp_function(func_name,
                                              {DataType(LogicalType::kTimestamp)},
```

[↑ Back to docs](quarter_impl_cpp_docs.md)


## R

### `RecoverableError`

```
        Status status = Status::NotSupport("Not implemented");
        RecoverableError(status);
        return false;
```

[↑ Back to docs](quarter_impl_cpp_docs.md)

### `RegisterQuarterFunction`

```

void RegisterQuarterFunction(NewCatalog *catalog_ptr) {
    std::string func_name = "quarter";
```

[↑ Back to docs](quarter_impl_cpp_docs.md)

### `Run`

```
    template <typename TA, typename TB>
    static inline bool Run(TA left, TB &result) {
        Status status = Status::NotSupport("Not implemented"...
```

[↑ Back to docs](quarter_impl_cpp_docs.md)

### `required`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](quarter_impl_cpp_docs.md)

### `reserved`

```
// Copyright(C) 2025 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](quarter_impl_cpp_docs.md)

### `result`

```
    template <typename TA, typename TB>
    static inline bool Run(TA left, TB &result) {
        Status status = Status::NotSupport("Not implemented"...
```

[↑ Back to docs](quarter_impl_cpp_docs.md)

### `return`

```
        RecoverableError(status);
        return false;
    }
```

[↑ Back to docs](quarter_impl_cpp_docs.md)

### `rights`

```
// Copyright(C) 2025 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](quarter_impl_cpp_docs.md)


## S

### `ScalarFunction`

```

    std::shared_ptr<ScalarFunctionSet> function_set_ptr = std::make_shared<ScalarFunctionSet>(func_name);

```

[↑ Back to docs](quarter_impl_cpp_docs.md)

### `ScalarFunctionSet`

```

    std::shared_ptr<ScalarFunctionSet> function_set_ptr = std::make_shared<ScalarFunctionSet>(func_name);

```

[↑ Back to docs](quarter_impl_cpp_docs.md)

### `See`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](quarter_impl_cpp_docs.md)

### `Status`

```
    static inline bool Run(TA left, TB &result) {
        Status status = Status::NotSupport("Not implemented");
        RecoverableError(status);
```

[↑ Back to docs](quarter_impl_cpp_docs.md)

### `scalar_function`

```
import :infinity_exception;
import :scalar_function;
import :scalar_function_set;
```

[↑ Back to docs](quarter_impl_cpp_docs.md)

### `scalar_function_set`

```
import :scalar_function;
import :scalar_function_set;

```

[↑ Back to docs](quarter_impl_cpp_docs.md)

### `shared_ptr`

```

    std::shared_ptr<ScalarFunctionSet> function_set_ptr = std::make_shared<ScalarFunctionSet>(func_name);

```

[↑ Back to docs](quarter_impl_cpp_docs.md)

### `software`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](quarter_impl_cpp_docs.md)

### `specific`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](quarter_impl_cpp_docs.md)

### `static`

```
    template <typename TA, typename TB>
    static inline bool Run(TA left, TB &result) {
        Status status = Status::NotSupport("Not implemented"...
```

[↑ Back to docs](quarter_impl_cpp_docs.md)

### `status`

```
import :new_catalog;
import :status;
import :column_vector;
```

[↑ Back to docs](quarter_impl_cpp_docs.md)

### `std`

```
void RegisterQuarterFunction(NewCatalog *catalog_ptr) {
    std::string func_name = "quarter";

```

[↑ Back to docs](quarter_impl_cpp_docs.md)

### `string`

```
void RegisterQuarterFunction(NewCatalog *catalog_ptr) {
    std::string func_name = "quarter";

```

[↑ Back to docs](quarter_impl_cpp_docs.md)

### `struct`

```

struct QuarterFunction {
    template <typename TA, typename TB>
```

[↑ Back to docs](quarter_impl_cpp_docs.md)

### `switch`

```
    auto month = DateT::GetDatePart(left, TimeUnit::kMonth);
    switch (month) {
        case 1:
```

[↑ Back to docs](quarter_impl_cpp_docs.md)


## T

### `TimeStamp`

```
        default:
            Status status = Status::InvalidParameterValue("TimeStamp", "month", "Your month is invalid");
            RecoverableErro...
```

[↑ Back to docs](quarter_impl_cpp_docs.md)

### `TimeUnit`

```
inline bool QuarterFunction::Run(DateT left, BigIntT &result) {
    auto month = DateT::GetDatePart(left, TimeUnit::kMonth);
    switch (month) {
```

[↑ Back to docs](quarter_impl_cpp_docs.md)

### `TimestampT`

```
template <>
inline bool QuarterFunction::Run(TimestampT left, BigIntT &result) {
    auto month = TimestampT::GetDateTimePart(left, TimeUnit::kMonth);
```

[↑ Back to docs](quarter_impl_cpp_docs.md)

### `template`

```
struct QuarterFunction {
    template <typename TA, typename TB>
    static inline bool Run(TA left, TB &result) {
```

[↑ Back to docs](quarter_impl_cpp_docs.md)

### `the`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](quarter_impl_cpp_docs.md)

### `this`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](quarter_impl_cpp_docs.md)

### `true`

```
    }
    return true;
}
```

[↑ Back to docs](quarter_impl_cpp_docs.md)

### `typename`

```
struct QuarterFunction {
    template <typename TA, typename TB>
    static inline bool Run(TA left, TB &result) {
```

[↑ Back to docs](quarter_impl_cpp_docs.md)


## U

### `UnaryFunctionWithFailure`

```
                                         {DataType(LogicalType::kBigInt)},
                                         &ScalarFunction::UnaryFunctionWith...
```

[↑ Back to docs](quarter_impl_cpp_docs.md)

### `Unless`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](quarter_impl_cpp_docs.md)

### `under`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](quarter_impl_cpp_docs.md)

### `use`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](quarter_impl_cpp_docs.md)


## V

### `Version`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](quarter_impl_cpp_docs.md)

### `void`

```

void RegisterQuarterFunction(NewCatalog *catalog_ptr) {
    std::string func_name = "quarter";
```

[↑ Back to docs](quarter_impl_cpp_docs.md)


## W

### `WARRANTIES`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](quarter_impl_cpp_docs.md)

### `WITHOUT`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](quarter_impl_cpp_docs.md)

### `with`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](quarter_impl_cpp_docs.md)

### `writing`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](quarter_impl_cpp_docs.md)

### `www`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](quarter_impl_cpp_docs.md)


## Y

### `You`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](quarter_impl_cpp_docs.md)

### `Your`

```
        default:
            Status status = Status::InvalidParameterValue("Date", "month", "Your month is invalid");
            RecoverableError(sta...
```

[↑ Back to docs](quarter_impl_cpp_docs.md)

### `you`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](quarter_impl_cpp_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
