# Keywords Index: weekday_impl.cpp

**Source:** `src/function/scalar/weekday_impl.cpp`
**Total Keywords:** 123

---


## A

### `ANY`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](weekday_impl_cpp_docs.md)

### `AddFunction`

```
                                         &ScalarFunction::UnaryFunctionWithFailure<DateT, BigIntT, WeekdayFunction>);
    function_set_ptr->AddFunctio...
```

[↑ Back to docs](weekday_impl_cpp_docs.md)

### `AddFunctionSet`

```

    NewCatalog::AddFunctionSet(catalog_ptr, function_set_ptr);
}
```

[↑ Back to docs](weekday_impl_cpp_docs.md)

### `All`

```
// Copyright(C) 2025 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](weekday_impl_cpp_docs.md)

### `Apache`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](weekday_impl_cpp_docs.md)

### `agreed`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](weekday_impl_cpp_docs.md)

### `and`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](weekday_impl_cpp_docs.md)

### `apache`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](weekday_impl_cpp_docs.md)

### `applicable`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](weekday_impl_cpp_docs.md)


## B

### `BASIS`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](weekday_impl_cpp_docs.md)

### `BigIntT`

```
template <>
inline bool WeekdayFunction::Run(DateT left, BigIntT &result) {
    year_month_day ymd;
```

[↑ Back to docs](weekday_impl_cpp_docs.md)

### `bool`

```
    template <typename TA, typename TB>
    static inline bool Run(TA left, TB &result) {
        Status status = Status::NotSupport("Not implemented"...
```

[↑ Back to docs](weekday_impl_cpp_docs.md)


## C

### `CONDITIONS`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](weekday_impl_cpp_docs.md)

### `Copyright`

```
// Copyright(C) 2025 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](weekday_impl_cpp_docs.md)

### `c_encoding`

```
    DateT::OuterDate2YMD(left, ymd);
    result = static_cast<i64>(weekday{ymd}.c_encoding());
    return true;
```

[↑ Back to docs](weekday_impl_cpp_docs.md)

### `catalog_ptr`

```

void RegisterWeekdayFunction(NewCatalog *catalog_ptr) {
    std::string func_name = "weekday";
```

[↑ Back to docs](weekday_impl_cpp_docs.md)

### `chrono`

```

using namespace std::chrono;

```

[↑ Back to docs](weekday_impl_cpp_docs.md)

### `column_vector`

```
import :scalar_function_set;
import :column_vector;

```

[↑ Back to docs](weekday_impl_cpp_docs.md)

### `compliance`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](weekday_impl_cpp_docs.md)

### `copy`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](weekday_impl_cpp_docs.md)


## D

### `DataType`

```
    ScalarFunction weekday_date_function(func_name,
                                         {DataType(LogicalType::kDate)},
                         ...
```

[↑ Back to docs](weekday_impl_cpp_docs.md)

### `DateT`

```
template <>
inline bool WeekdayFunction::Run(DateT left, BigIntT &result) {
    year_month_day ymd;
```

[↑ Back to docs](weekday_impl_cpp_docs.md)

### `DateTimeT`

```
template <>
inline bool WeekdayFunction::Run(DateTimeT left, BigIntT &result) {
    year_month_day ymd;
```

[↑ Back to docs](weekday_impl_cpp_docs.md)

### `data_type`

```
import internal_types;
import data_type;
import logical_type;
```

[↑ Back to docs](weekday_impl_cpp_docs.md)

### `date`

```
    year_month_day ymd;
    DateTimeT::OuterDateTime2YMD(left.date, ymd);
    result = static_cast<i64>(weekday{ymd}.c_encoding());
```

[↑ Back to docs](weekday_impl_cpp_docs.md)

### `distributed`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](weekday_impl_cpp_docs.md)


## E

### `either`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](weekday_impl_cpp_docs.md)

### `except`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](weekday_impl_cpp_docs.md)

### `express`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](weekday_impl_cpp_docs.md)


## F

### `false`

```
        RecoverableError(status);
        return false;
    }
```

[↑ Back to docs](weekday_impl_cpp_docs.md)

### `file`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](weekday_impl_cpp_docs.md)

### `for`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](weekday_impl_cpp_docs.md)

### `func_name`

```
void RegisterWeekdayFunction(NewCatalog *catalog_ptr) {
    std::string func_name = "weekday";

```

[↑ Back to docs](weekday_impl_cpp_docs.md)

### `function_set_ptr`

```

    std::shared_ptr<ScalarFunctionSet> function_set_ptr = std::make_shared<ScalarFunctionSet>(func_name);

```

[↑ Back to docs](weekday_impl_cpp_docs.md)


## G

### `governing`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](weekday_impl_cpp_docs.md)


## H

### `https`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](weekday_impl_cpp_docs.md)


## I

### `Inc`

```
// Copyright(C) 2025 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](weekday_impl_cpp_docs.md)

### `InfiniFlow`

```
// Copyright(C) 2025 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](weekday_impl_cpp_docs.md)

### `i64`

```
    DateT::OuterDate2YMD(left, ymd);
    result = static_cast<i64>(weekday{ymd}.c_encoding());
    return true;
```

[↑ Back to docs](weekday_impl_cpp_docs.md)

### `impl`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](weekday_impl_cpp_docs.md)

### `implemented`

```
    static inline bool Run(TA left, TB &result) {
        Status status = Status::NotSupport("Not implemented");
        RecoverableError(status);
```

[↑ Back to docs](weekday_impl_cpp_docs.md)

### `implied`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](weekday_impl_cpp_docs.md)

### `import`

```

import :weekday;
import :new_catalog;
```

[↑ Back to docs](weekday_impl_cpp_docs.md)

### `infinity`

```

module infinity_core:weekday.impl;

```

[↑ Back to docs](weekday_impl_cpp_docs.md)

### `infinity_core`

```

module infinity_core:weekday.impl;

```

[↑ Back to docs](weekday_impl_cpp_docs.md)

### `infinity_exception`

```
import :status;
import :infinity_exception;
import :scalar_function;
```

[↑ Back to docs](weekday_impl_cpp_docs.md)

### `inline`

```
    template <typename TA, typename TB>
    static inline bool Run(TA left, TB &result) {
        Status status = Status::NotSupport("Not implemented"...
```

[↑ Back to docs](weekday_impl_cpp_docs.md)

### `internal_types`

```

import internal_types;
import data_type;
```

[↑ Back to docs](weekday_impl_cpp_docs.md)


## K

### `KIND`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](weekday_impl_cpp_docs.md)


## L

### `LICENSE`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](weekday_impl_cpp_docs.md)

### `License`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](weekday_impl_cpp_docs.md)

### `Licensed`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](weekday_impl_cpp_docs.md)

### `LogicalType`

```
    ScalarFunction weekday_date_function(func_name,
                                         {DataType(LogicalType::kDate)},
                         ...
```

[↑ Back to docs](weekday_impl_cpp_docs.md)

### `language`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](weekday_impl_cpp_docs.md)

### `law`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](weekday_impl_cpp_docs.md)

### `left`

```
    template <typename TA, typename TB>
    static inline bool Run(TA left, TB &result) {
        Status status = Status::NotSupport("Not implemented"...
```

[↑ Back to docs](weekday_impl_cpp_docs.md)

### `licenses`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](weekday_impl_cpp_docs.md)

### `limitations`

```
// See the License for the specific language governing permissions and
// limitations under the License.

```

[↑ Back to docs](weekday_impl_cpp_docs.md)

### `logical_type`

```
import data_type;
import logical_type;

```

[↑ Back to docs](weekday_impl_cpp_docs.md)


## M

### `make_shared`

```

    std::shared_ptr<ScalarFunctionSet> function_set_ptr = std::make_shared<ScalarFunctionSet>(func_name);

```

[↑ Back to docs](weekday_impl_cpp_docs.md)

### `may`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](weekday_impl_cpp_docs.md)

### `module`

```

module infinity_core:weekday.impl;

```

[↑ Back to docs](weekday_impl_cpp_docs.md)


## N

### `NewCatalog`

```

void RegisterWeekdayFunction(NewCatalog *catalog_ptr) {
    std::string func_name = "weekday";
```

[↑ Back to docs](weekday_impl_cpp_docs.md)

### `Not`

```
    static inline bool Run(TA left, TB &result) {
        Status status = Status::NotSupport("Not implemented");
        RecoverableError(status);
```

[↑ Back to docs](weekday_impl_cpp_docs.md)

### `NotSupport`

```
    static inline bool Run(TA left, TB &result) {
        Status status = Status::NotSupport("Not implemented");
        RecoverableError(status);
```

[↑ Back to docs](weekday_impl_cpp_docs.md)

### `namespace`

```

namespace infinity {

```

[↑ Back to docs](weekday_impl_cpp_docs.md)

### `new_catalog`

```
import :weekday;
import :new_catalog;
import :status;
```

[↑ Back to docs](weekday_impl_cpp_docs.md)

### `not`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](weekday_impl_cpp_docs.md)


## O

### `OuterDate2YMD`

```
    year_month_day ymd;
    DateT::OuterDate2YMD(left, ymd);
    result = static_cast<i64>(weekday{ymd}.c_encoding());
```

[↑ Back to docs](weekday_impl_cpp_docs.md)

### `OuterDateTime2YMD`

```
    year_month_day ymd;
    DateTimeT::OuterDateTime2YMD(left.date, ymd);
    result = static_cast<i64>(weekday{ymd}.c_encoding());
```

[↑ Back to docs](weekday_impl_cpp_docs.md)

### `obtain`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](weekday_impl_cpp_docs.md)

### `org`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](weekday_impl_cpp_docs.md)


## P

### `permissions`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](weekday_impl_cpp_docs.md)


## R

### `RecoverableError`

```
        Status status = Status::NotSupport("Not implemented");
        RecoverableError(status);
        return false;
```

[↑ Back to docs](weekday_impl_cpp_docs.md)

### `RegisterWeekdayFunction`

```

void RegisterWeekdayFunction(NewCatalog *catalog_ptr) {
    std::string func_name = "weekday";
```

[↑ Back to docs](weekday_impl_cpp_docs.md)

### `Run`

```
    template <typename TA, typename TB>
    static inline bool Run(TA left, TB &result) {
        Status status = Status::NotSupport("Not implemented"...
```

[↑ Back to docs](weekday_impl_cpp_docs.md)

### `required`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](weekday_impl_cpp_docs.md)

### `reserved`

```
// Copyright(C) 2025 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](weekday_impl_cpp_docs.md)

### `result`

```
    template <typename TA, typename TB>
    static inline bool Run(TA left, TB &result) {
        Status status = Status::NotSupport("Not implemented"...
```

[↑ Back to docs](weekday_impl_cpp_docs.md)

### `return`

```
        RecoverableError(status);
        return false;
    }
```

[↑ Back to docs](weekday_impl_cpp_docs.md)

### `rights`

```
// Copyright(C) 2025 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](weekday_impl_cpp_docs.md)


## S

### `ScalarFunction`

```

    std::shared_ptr<ScalarFunctionSet> function_set_ptr = std::make_shared<ScalarFunctionSet>(func_name);

```

[↑ Back to docs](weekday_impl_cpp_docs.md)

### `ScalarFunctionSet`

```

    std::shared_ptr<ScalarFunctionSet> function_set_ptr = std::make_shared<ScalarFunctionSet>(func_name);

```

[↑ Back to docs](weekday_impl_cpp_docs.md)

### `See`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](weekday_impl_cpp_docs.md)

### `Status`

```
    static inline bool Run(TA left, TB &result) {
        Status status = Status::NotSupport("Not implemented");
        RecoverableError(status);
```

[↑ Back to docs](weekday_impl_cpp_docs.md)

### `scalar_function`

```
import :infinity_exception;
import :scalar_function;
import :scalar_function_set;
```

[↑ Back to docs](weekday_impl_cpp_docs.md)

### `scalar_function_set`

```
import :scalar_function;
import :scalar_function_set;
import :column_vector;
```

[↑ Back to docs](weekday_impl_cpp_docs.md)

### `shared_ptr`

```

    std::shared_ptr<ScalarFunctionSet> function_set_ptr = std::make_shared<ScalarFunctionSet>(func_name);

```

[↑ Back to docs](weekday_impl_cpp_docs.md)

### `software`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](weekday_impl_cpp_docs.md)

### `specific`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](weekday_impl_cpp_docs.md)

### `static`

```
    template <typename TA, typename TB>
    static inline bool Run(TA left, TB &result) {
        Status status = Status::NotSupport("Not implemented"...
```

[↑ Back to docs](weekday_impl_cpp_docs.md)

### `static_cast`

```
    DateT::OuterDate2YMD(left, ymd);
    result = static_cast<i64>(weekday{ymd}.c_encoding());
    return true;
```

[↑ Back to docs](weekday_impl_cpp_docs.md)

### `status`

```
import :new_catalog;
import :status;
import :infinity_exception;
```

[↑ Back to docs](weekday_impl_cpp_docs.md)

### `std`

```

import std;

```

[↑ Back to docs](weekday_impl_cpp_docs.md)

### `string`

```
void RegisterWeekdayFunction(NewCatalog *catalog_ptr) {
    std::string func_name = "weekday";

```

[↑ Back to docs](weekday_impl_cpp_docs.md)

### `struct`

```

struct WeekdayFunction {
    template <typename TA, typename TB>
```

[↑ Back to docs](weekday_impl_cpp_docs.md)


## T

### `TimestampT`

```
template <>
inline bool WeekdayFunction::Run(TimestampT left, BigIntT &result) {
    year_month_day ymd;
```

[↑ Back to docs](weekday_impl_cpp_docs.md)

### `template`

```
struct WeekdayFunction {
    template <typename TA, typename TB>
    static inline bool Run(TA left, TB &result) {
```

[↑ Back to docs](weekday_impl_cpp_docs.md)

### `the`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](weekday_impl_cpp_docs.md)

### `this`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](weekday_impl_cpp_docs.md)

### `true`

```
    result = static_cast<i64>(weekday{ymd}.c_encoding());
    return true;
}
```

[↑ Back to docs](weekday_impl_cpp_docs.md)

### `typename`

```
struct WeekdayFunction {
    template <typename TA, typename TB>
    static inline bool Run(TA left, TB &result) {
```

[↑ Back to docs](weekday_impl_cpp_docs.md)


## U

### `UnaryFunctionWithFailure`

```
                                         {DataType(LogicalType::kBigInt)},
                                         &ScalarFunction::UnaryFunctionWith...
```

[↑ Back to docs](weekday_impl_cpp_docs.md)

### `Unless`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](weekday_impl_cpp_docs.md)

### `under`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](weekday_impl_cpp_docs.md)

### `use`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](weekday_impl_cpp_docs.md)

### `using`

```

using namespace std::chrono;

```

[↑ Back to docs](weekday_impl_cpp_docs.md)


## V

### `Version`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](weekday_impl_cpp_docs.md)

### `void`

```

void RegisterWeekdayFunction(NewCatalog *catalog_ptr) {
    std::string func_name = "weekday";
```

[↑ Back to docs](weekday_impl_cpp_docs.md)


## W

### `WARRANTIES`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](weekday_impl_cpp_docs.md)

### `WITHOUT`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](weekday_impl_cpp_docs.md)

### `WeekdayFunction`

```

struct WeekdayFunction {
    template <typename TA, typename TB>
```

[↑ Back to docs](weekday_impl_cpp_docs.md)

### `weekday`

```

module infinity_core:weekday.impl;

```

[↑ Back to docs](weekday_impl_cpp_docs.md)

### `weekday_date_function`

```

    ScalarFunction weekday_date_function(func_name,
                                         {DataType(LogicalType::kDate)},
```

[↑ Back to docs](weekday_impl_cpp_docs.md)

### `weekday_datetime_function`

```

    ScalarFunction weekday_datetime_function(func_name,
                                             {DataType(LogicalType::kDateTime)},
```

[↑ Back to docs](weekday_impl_cpp_docs.md)

### `weekday_timestamp_function`

```

    ScalarFunction weekday_timestamp_function(func_name,
                                              {DataType(LogicalType::kTimestamp)},
```

[↑ Back to docs](weekday_impl_cpp_docs.md)

### `with`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](weekday_impl_cpp_docs.md)

### `writing`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](weekday_impl_cpp_docs.md)

### `www`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](weekday_impl_cpp_docs.md)


## Y

### `You`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](weekday_impl_cpp_docs.md)

### `year_month_day`

```
inline bool WeekdayFunction::Run(DateT left, BigIntT &result) {
    year_month_day ymd;
    DateT::OuterDate2YMD(left, ymd);
```

[↑ Back to docs](weekday_impl_cpp_docs.md)

### `ymd`

```
inline bool WeekdayFunction::Run(DateT left, BigIntT &result) {
    year_month_day ymd;
    DateT::OuterDate2YMD(left, ymd);
```

[↑ Back to docs](weekday_impl_cpp_docs.md)

### `you`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](weekday_impl_cpp_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
