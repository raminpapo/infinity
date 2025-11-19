# Keywords Index: century_impl.cpp

**Source:** `src/function/scalar/century_impl.cpp`
**Total Keywords:** 131

---


## A

### `ANY`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](century_impl_cpp_docs.md)

### `AddFunction`

```
                                         &ScalarFunction::UnaryFunctionWithFailure<DateT, BigIntT, CenturyFunction>);
    function_set_ptr->AddFunctio...
```

[↑ Back to docs](century_impl_cpp_docs.md)

### `AddFunctionSet`

```

    NewCatalog::AddFunctionSet(catalog_ptr, function_set_ptr);
}
```

[↑ Back to docs](century_impl_cpp_docs.md)

### `All`

```
// Copyright(C) 2025 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](century_impl_cpp_docs.md)

### `Apache`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](century_impl_cpp_docs.md)

### `agreed`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](century_impl_cpp_docs.md)

### `and`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](century_impl_cpp_docs.md)

### `apache`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](century_impl_cpp_docs.md)

### `applicable`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](century_impl_cpp_docs.md)

### `auto`

```
inline bool CenturyFunction::Run(DateT left, BigIntT &result) {
    auto year = DateT::GetDatePart(left, TimeUnit::kYear);
    if (year > 0) {
```

[↑ Back to docs](century_impl_cpp_docs.md)


## B

### `BASIS`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](century_impl_cpp_docs.md)

### `BigIntT`

```
template <>
inline bool CenturyFunction::Run(DateT left, BigIntT &result) {
    auto year = DateT::GetDatePart(left, TimeUnit::kYear);
```

[↑ Back to docs](century_impl_cpp_docs.md)

### `bool`

```
    template <typename TA, typename TB>
    static inline bool Run(TA left, TB &result) {
        Status status = Status::NotSupport("Not implemented"...
```

[↑ Back to docs](century_impl_cpp_docs.md)


## C

### `CONDITIONS`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](century_impl_cpp_docs.md)

### `CenturyFunction`

```

struct CenturyFunction {
    template <typename TA, typename TB>
```

[↑ Back to docs](century_impl_cpp_docs.md)

### `Copyright`

```
// Copyright(C) 2025 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](century_impl_cpp_docs.md)

### `catalog_ptr`

```

void RegisterCenturyFunction(NewCatalog *catalog_ptr) {
    std::string func_name = "century";
```

[↑ Back to docs](century_impl_cpp_docs.md)

### `ceil`

```
    if (year > 0) {
        result = static_cast<i64>(ceil(year / 100.0));
    } else if (year < 0) {
```

[↑ Back to docs](century_impl_cpp_docs.md)

### `century`

```

module infinity_core:century.impl;

```

[↑ Back to docs](century_impl_cpp_docs.md)

### `century_date_function`

```

    ScalarFunction century_date_function(func_name,
                                         {DataType(LogicalType::kDate)},
```

[↑ Back to docs](century_impl_cpp_docs.md)

### `century_datetime_function`

```

    ScalarFunction century_datetime_function(func_name,
                                             {DataType(LogicalType::kDateTime)},
```

[↑ Back to docs](century_impl_cpp_docs.md)

### `century_timestamp_function`

```

    ScalarFunction century_timestamp_function(func_name,
                                              {DataType(LogicalType::kTimestamp)},
```

[↑ Back to docs](century_impl_cpp_docs.md)

### `column_vector`

```
import :scalar_function_set;
import :column_vector;

```

[↑ Back to docs](century_impl_cpp_docs.md)

### `compat`

```

import std.compat;

```

[↑ Back to docs](century_impl_cpp_docs.md)

### `compliance`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](century_impl_cpp_docs.md)

### `copy`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](century_impl_cpp_docs.md)


## D

### `DataType`

```
    ScalarFunction century_date_function(func_name,
                                         {DataType(LogicalType::kDate)},
                         ...
```

[↑ Back to docs](century_impl_cpp_docs.md)

### `Date`

```
template <>
inline bool CenturyFunction::Run(DateT left, BigIntT &result) {
    auto year = DateT::GetDatePart(left, TimeUnit::kYear);
```

[↑ Back to docs](century_impl_cpp_docs.md)

### `DateT`

```
template <>
inline bool CenturyFunction::Run(DateT left, BigIntT &result) {
    auto year = DateT::GetDatePart(left, TimeUnit::kYear);
```

[↑ Back to docs](century_impl_cpp_docs.md)

### `DateTime`

```
template <>
inline bool CenturyFunction::Run(DateTimeT left, BigIntT &result) {
    auto year = DateTimeT::GetDateTimePart(left, TimeUnit::kYear);
```

[↑ Back to docs](century_impl_cpp_docs.md)

### `DateTimeT`

```
template <>
inline bool CenturyFunction::Run(DateTimeT left, BigIntT &result) {
    auto year = DateTimeT::GetDateTimePart(left, TimeUnit::kYear);
```

[↑ Back to docs](century_impl_cpp_docs.md)

### `data_type`

```
import internal_types;
import data_type;
import logical_type;
```

[↑ Back to docs](century_impl_cpp_docs.md)

### `dating`

```
    } else {
        Status status = Status::InvalidParameterValue("Date", "0", "There is no year 0 in the AD/BC dating system.");
        Recoverable...
```

[↑ Back to docs](century_impl_cpp_docs.md)

### `distributed`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](century_impl_cpp_docs.md)


## E

### `either`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](century_impl_cpp_docs.md)

### `else`

```
        result = static_cast<i64>(ceil(year / 100.0));
    } else if (year < 0) {
        result = static_cast<i64>(floor(year / 100.0));
```

[↑ Back to docs](century_impl_cpp_docs.md)

### `except`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](century_impl_cpp_docs.md)

### `express`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](century_impl_cpp_docs.md)


## F

### `false`

```
        RecoverableError(status);
        return false;
    }
```

[↑ Back to docs](century_impl_cpp_docs.md)

### `file`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](century_impl_cpp_docs.md)

### `floor`

```
    } else if (year < 0) {
        result = static_cast<i64>(floor(year / 100.0));
    } else {
```

[↑ Back to docs](century_impl_cpp_docs.md)

### `for`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](century_impl_cpp_docs.md)

### `func_name`

```
void RegisterCenturyFunction(NewCatalog *catalog_ptr) {
    std::string func_name = "century";

```

[↑ Back to docs](century_impl_cpp_docs.md)

### `function_set_ptr`

```

    std::shared_ptr<ScalarFunctionSet> function_set_ptr = std::make_shared<ScalarFunctionSet>(func_name);

```

[↑ Back to docs](century_impl_cpp_docs.md)


## G

### `GetDatePart`

```
inline bool CenturyFunction::Run(DateT left, BigIntT &result) {
    auto year = DateT::GetDatePart(left, TimeUnit::kYear);
    if (year > 0) {
```

[↑ Back to docs](century_impl_cpp_docs.md)

### `GetDateTimePart`

```
inline bool CenturyFunction::Run(DateTimeT left, BigIntT &result) {
    auto year = DateTimeT::GetDateTimePart(left, TimeUnit::kYear);
    if (year > ...
```

[↑ Back to docs](century_impl_cpp_docs.md)

### `governing`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](century_impl_cpp_docs.md)


## H

### `https`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](century_impl_cpp_docs.md)


## I

### `Inc`

```
// Copyright(C) 2025 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](century_impl_cpp_docs.md)

### `InfiniFlow`

```
// Copyright(C) 2025 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](century_impl_cpp_docs.md)

### `InvalidParameterValue`

```
    } else {
        Status status = Status::InvalidParameterValue("Date", "0", "There is no year 0 in the AD/BC dating system.");
        Recoverable...
```

[↑ Back to docs](century_impl_cpp_docs.md)

### `i64`

```
    if (year > 0) {
        result = static_cast<i64>(ceil(year / 100.0));
    } else if (year < 0) {
```

[↑ Back to docs](century_impl_cpp_docs.md)

### `impl`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](century_impl_cpp_docs.md)

### `implemented`

```
    static inline bool Run(TA left, TB &result) {
        Status status = Status::NotSupport("Not implemented");
        RecoverableError(status);
```

[↑ Back to docs](century_impl_cpp_docs.md)

### `implied`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](century_impl_cpp_docs.md)

### `import`

```

import :century;
import :new_catalog;
```

[↑ Back to docs](century_impl_cpp_docs.md)

### `infinity`

```

module infinity_core:century.impl;

```

[↑ Back to docs](century_impl_cpp_docs.md)

### `infinity_core`

```

module infinity_core:century.impl;

```

[↑ Back to docs](century_impl_cpp_docs.md)

### `infinity_exception`

```
import :status;
import :infinity_exception;
import :scalar_function;
```

[↑ Back to docs](century_impl_cpp_docs.md)

### `inline`

```
    template <typename TA, typename TB>
    static inline bool Run(TA left, TB &result) {
        Status status = Status::NotSupport("Not implemented"...
```

[↑ Back to docs](century_impl_cpp_docs.md)

### `internal_types`

```

import internal_types;
import data_type;
```

[↑ Back to docs](century_impl_cpp_docs.md)


## K

### `KIND`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](century_impl_cpp_docs.md)


## L

### `LICENSE`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](century_impl_cpp_docs.md)

### `License`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](century_impl_cpp_docs.md)

### `Licensed`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](century_impl_cpp_docs.md)

### `LogicalType`

```
    ScalarFunction century_date_function(func_name,
                                         {DataType(LogicalType::kDate)},
                         ...
```

[↑ Back to docs](century_impl_cpp_docs.md)

### `language`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](century_impl_cpp_docs.md)

### `law`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](century_impl_cpp_docs.md)

### `left`

```
    template <typename TA, typename TB>
    static inline bool Run(TA left, TB &result) {
        Status status = Status::NotSupport("Not implemented"...
```

[↑ Back to docs](century_impl_cpp_docs.md)

### `licenses`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](century_impl_cpp_docs.md)

### `limitations`

```
// See the License for the specific language governing permissions and
// limitations under the License.

```

[↑ Back to docs](century_impl_cpp_docs.md)

### `logical_type`

```
import data_type;
import logical_type;

```

[↑ Back to docs](century_impl_cpp_docs.md)


## M

### `make_shared`

```

    std::shared_ptr<ScalarFunctionSet> function_set_ptr = std::make_shared<ScalarFunctionSet>(func_name);

```

[↑ Back to docs](century_impl_cpp_docs.md)

### `may`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](century_impl_cpp_docs.md)

### `module`

```

module infinity_core:century.impl;

```

[↑ Back to docs](century_impl_cpp_docs.md)


## N

### `NewCatalog`

```

void RegisterCenturyFunction(NewCatalog *catalog_ptr) {
    std::string func_name = "century";
```

[↑ Back to docs](century_impl_cpp_docs.md)

### `Not`

```
    static inline bool Run(TA left, TB &result) {
        Status status = Status::NotSupport("Not implemented");
        RecoverableError(status);
```

[↑ Back to docs](century_impl_cpp_docs.md)

### `NotSupport`

```
    static inline bool Run(TA left, TB &result) {
        Status status = Status::NotSupport("Not implemented");
        RecoverableError(status);
```

[↑ Back to docs](century_impl_cpp_docs.md)

### `namespace`

```

namespace infinity {

```

[↑ Back to docs](century_impl_cpp_docs.md)

### `new_catalog`

```
import :century;
import :new_catalog;
import :status;
```

[↑ Back to docs](century_impl_cpp_docs.md)

### `not`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](century_impl_cpp_docs.md)


## O

### `obtain`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](century_impl_cpp_docs.md)

### `org`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](century_impl_cpp_docs.md)


## P

### `permissions`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](century_impl_cpp_docs.md)


## R

### `RecoverableError`

```
        Status status = Status::NotSupport("Not implemented");
        RecoverableError(status);
        return false;
```

[↑ Back to docs](century_impl_cpp_docs.md)

### `RegisterCenturyFunction`

```

void RegisterCenturyFunction(NewCatalog *catalog_ptr) {
    std::string func_name = "century";
```

[↑ Back to docs](century_impl_cpp_docs.md)

### `Run`

```
    template <typename TA, typename TB>
    static inline bool Run(TA left, TB &result) {
        Status status = Status::NotSupport("Not implemented"...
```

[↑ Back to docs](century_impl_cpp_docs.md)

### `required`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](century_impl_cpp_docs.md)

### `reserved`

```
// Copyright(C) 2025 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](century_impl_cpp_docs.md)

### `result`

```
    template <typename TA, typename TB>
    static inline bool Run(TA left, TB &result) {
        Status status = Status::NotSupport("Not implemented"...
```

[↑ Back to docs](century_impl_cpp_docs.md)

### `return`

```
        RecoverableError(status);
        return false;
    }
```

[↑ Back to docs](century_impl_cpp_docs.md)

### `rights`

```
// Copyright(C) 2025 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](century_impl_cpp_docs.md)


## S

### `ScalarFunction`

```

    std::shared_ptr<ScalarFunctionSet> function_set_ptr = std::make_shared<ScalarFunctionSet>(func_name);

```

[↑ Back to docs](century_impl_cpp_docs.md)

### `ScalarFunctionSet`

```

    std::shared_ptr<ScalarFunctionSet> function_set_ptr = std::make_shared<ScalarFunctionSet>(func_name);

```

[↑ Back to docs](century_impl_cpp_docs.md)

### `See`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](century_impl_cpp_docs.md)

### `Status`

```
    static inline bool Run(TA left, TB &result) {
        Status status = Status::NotSupport("Not implemented");
        RecoverableError(status);
```

[↑ Back to docs](century_impl_cpp_docs.md)

### `scalar_function`

```
import :infinity_exception;
import :scalar_function;
import :scalar_function_set;
```

[↑ Back to docs](century_impl_cpp_docs.md)

### `scalar_function_set`

```
import :scalar_function;
import :scalar_function_set;
import :column_vector;
```

[↑ Back to docs](century_impl_cpp_docs.md)

### `shared_ptr`

```

    std::shared_ptr<ScalarFunctionSet> function_set_ptr = std::make_shared<ScalarFunctionSet>(func_name);

```

[↑ Back to docs](century_impl_cpp_docs.md)

### `software`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](century_impl_cpp_docs.md)

### `specific`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](century_impl_cpp_docs.md)

### `static`

```
    template <typename TA, typename TB>
    static inline bool Run(TA left, TB &result) {
        Status status = Status::NotSupport("Not implemented"...
```

[↑ Back to docs](century_impl_cpp_docs.md)

### `static_cast`

```
    if (year > 0) {
        result = static_cast<i64>(ceil(year / 100.0));
    } else if (year < 0) {
```

[↑ Back to docs](century_impl_cpp_docs.md)

### `status`

```
import :new_catalog;
import :status;
import :infinity_exception;
```

[↑ Back to docs](century_impl_cpp_docs.md)

### `std`

```

import std.compat;

```

[↑ Back to docs](century_impl_cpp_docs.md)

### `string`

```
void RegisterCenturyFunction(NewCatalog *catalog_ptr) {
    std::string func_name = "century";

```

[↑ Back to docs](century_impl_cpp_docs.md)

### `struct`

```

struct CenturyFunction {
    template <typename TA, typename TB>
```

[↑ Back to docs](century_impl_cpp_docs.md)

### `system`

```
    } else {
        Status status = Status::InvalidParameterValue("Date", "0", "There is no year 0 in the AD/BC dating system.");
        Recoverable...
```

[↑ Back to docs](century_impl_cpp_docs.md)


## T

### `There`

```
    } else {
        Status status = Status::InvalidParameterValue("Date", "0", "There is no year 0 in the AD/BC dating system.");
        Recoverable...
```

[↑ Back to docs](century_impl_cpp_docs.md)

### `TimeStamp`

```
    } else {
        Status status = Status::InvalidParameterValue("TimeStamp", "0", "There is no year 0 in the AD/BC dating system.");
        Recove...
```

[↑ Back to docs](century_impl_cpp_docs.md)

### `TimeUnit`

```
inline bool CenturyFunction::Run(DateT left, BigIntT &result) {
    auto year = DateT::GetDatePart(left, TimeUnit::kYear);
    if (year > 0) {
```

[↑ Back to docs](century_impl_cpp_docs.md)

### `TimestampT`

```
template <>
inline bool CenturyFunction::Run(TimestampT left, BigIntT &result) {
    auto year = TimestampT::GetDateTimePart(left, TimeUnit::kYear);
```

[↑ Back to docs](century_impl_cpp_docs.md)

### `template`

```
struct CenturyFunction {
    template <typename TA, typename TB>
    static inline bool Run(TA left, TB &result) {
```

[↑ Back to docs](century_impl_cpp_docs.md)

### `the`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](century_impl_cpp_docs.md)

### `this`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](century_impl_cpp_docs.md)

### `true`

```
    }
    return true;
}
```

[↑ Back to docs](century_impl_cpp_docs.md)

### `typename`

```
struct CenturyFunction {
    template <typename TA, typename TB>
    static inline bool Run(TA left, TB &result) {
```

[↑ Back to docs](century_impl_cpp_docs.md)


## U

### `UnaryFunctionWithFailure`

```
                                         {DataType(LogicalType::kBigInt)},
                                         &ScalarFunction::UnaryFunctionWith...
```

[↑ Back to docs](century_impl_cpp_docs.md)

### `Unless`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](century_impl_cpp_docs.md)

### `under`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](century_impl_cpp_docs.md)

### `use`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](century_impl_cpp_docs.md)


## V

### `Version`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](century_impl_cpp_docs.md)

### `void`

```

void RegisterCenturyFunction(NewCatalog *catalog_ptr) {
    std::string func_name = "century";
```

[↑ Back to docs](century_impl_cpp_docs.md)


## W

### `WARRANTIES`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](century_impl_cpp_docs.md)

### `WITHOUT`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](century_impl_cpp_docs.md)

### `with`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](century_impl_cpp_docs.md)

### `writing`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](century_impl_cpp_docs.md)

### `www`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](century_impl_cpp_docs.md)


## Y

### `You`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](century_impl_cpp_docs.md)

### `year`

```
inline bool CenturyFunction::Run(DateT left, BigIntT &result) {
    auto year = DateT::GetDatePart(left, TimeUnit::kYear);
    if (year > 0) {
```

[↑ Back to docs](century_impl_cpp_docs.md)

### `you`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](century_impl_cpp_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
