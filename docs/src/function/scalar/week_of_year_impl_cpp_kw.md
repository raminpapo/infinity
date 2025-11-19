# Keywords Index: week_of_year_impl.cpp

**Source:** `src/function/scalar/week_of_year_impl.cpp`
**Total Keywords:** 131

---


## A

### `ANY`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](week_of_year_impl_cpp_docs.md)

### `AddFunction`

```
                                              &ScalarFunction::UnaryFunctionWithFailure<DateT, BigIntT, WeekOfYearFunction>);
    function_set_ptr->Ad...
```

[↑ Back to docs](week_of_year_impl_cpp_docs.md)

### `AddFunctionSet`

```

    NewCatalog::AddFunctionSet(catalog_ptr, function_set_ptr);
}
```

[↑ Back to docs](week_of_year_impl_cpp_docs.md)

### `All`

```
// Copyright(C) 2025 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](week_of_year_impl_cpp_docs.md)

### `Apache`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](week_of_year_impl_cpp_docs.md)

### `agreed`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](week_of_year_impl_cpp_docs.md)

### `and`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](week_of_year_impl_cpp_docs.md)

### `apache`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](week_of_year_impl_cpp_docs.md)

### `applicable`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](week_of_year_impl_cpp_docs.md)


## B

### `BASIS`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](week_of_year_impl_cpp_docs.md)

### `BigIntT`

```
template <>
inline bool WeekOfYearFunction::Run(DateT left, BigIntT &result) {
    year_month_day ymd;
```

[↑ Back to docs](week_of_year_impl_cpp_docs.md)

### `bool`

```
    template <typename TA, typename TB>
    static inline bool Run(TA left, TB &result) {
        Status status = Status::NotSupport("Not implemented"...
```

[↑ Back to docs](week_of_year_impl_cpp_docs.md)


## C

### `CONDITIONS`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](week_of_year_impl_cpp_docs.md)

### `Copyright`

```
// Copyright(C) 2025 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](week_of_year_impl_cpp_docs.md)

### `catalog_ptr`

```

void RegisterWeekOfYearFunction(NewCatalog *catalog_ptr) {
    std::string func_name = "weekofyear";
```

[↑ Back to docs](week_of_year_impl_cpp_docs.md)

### `chrono`

```

using namespace std::chrono;

```

[↑ Back to docs](week_of_year_impl_cpp_docs.md)

### `column_vector`

```
import :scalar_function_set;
import :column_vector;

```

[↑ Back to docs](week_of_year_impl_cpp_docs.md)

### `compliance`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](week_of_year_impl_cpp_docs.md)

### `copy`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](week_of_year_impl_cpp_docs.md)

### `count`

```
    days days_diff = target_day - first_day;
    result = (days_diff.count() / 7) + 1;

```

[↑ Back to docs](week_of_year_impl_cpp_docs.md)


## D

### `DataType`

```
    ScalarFunction week_of_year_date_function(func_name,
                                              {DataType(LogicalType::kDate)},
               ...
```

[↑ Back to docs](week_of_year_impl_cpp_docs.md)

### `DateT`

```
template <>
inline bool WeekOfYearFunction::Run(DateT left, BigIntT &result) {
    year_month_day ymd;
```

[↑ Back to docs](week_of_year_impl_cpp_docs.md)

### `DateTimeT`

```
template <>
inline bool WeekOfYearFunction::Run(DateTimeT left, BigIntT &result) {
    year_month_day ymd;
```

[↑ Back to docs](week_of_year_impl_cpp_docs.md)

### `data_type`

```
import internal_types;
import data_type;
import logical_type;
```

[↑ Back to docs](week_of_year_impl_cpp_docs.md)

### `date`

```
    year_month_day ymd;
    DateTimeT::OuterDateTime2YMD(left.date, ymd);
    year_month_day ymd_first{ymd.year(), month(1), day(1)};
```

[↑ Back to docs](week_of_year_impl_cpp_docs.md)

### `day`

```
inline bool WeekOfYearFunction::Run(DateT left, BigIntT &result) {
    year_month_day ymd;
    DateT::OuterDate2YMD(left, ymd);
```

[↑ Back to docs](week_of_year_impl_cpp_docs.md)

### `days`

```
    year_month_day ymd_first{ymd.year(), month(1), day(1)};
    sys_days target_day = sys_days{ymd};
    sys_days first_day = sys_days{ymd_first};
```

[↑ Back to docs](week_of_year_impl_cpp_docs.md)

### `days_diff`

```
    sys_days first_day = sys_days{ymd_first};
    days days_diff = target_day - first_day;
    result = (days_diff.count() / 7) + 1;
```

[↑ Back to docs](week_of_year_impl_cpp_docs.md)

### `distributed`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](week_of_year_impl_cpp_docs.md)


## E

### `either`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](week_of_year_impl_cpp_docs.md)

### `except`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](week_of_year_impl_cpp_docs.md)

### `express`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](week_of_year_impl_cpp_docs.md)


## F

### `false`

```
        RecoverableError(status);
        return false;
    }
```

[↑ Back to docs](week_of_year_impl_cpp_docs.md)

### `file`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](week_of_year_impl_cpp_docs.md)

### `first_day`

```
    sys_days target_day = sys_days{ymd};
    sys_days first_day = sys_days{ymd_first};
    days days_diff = target_day - first_day;
```

[↑ Back to docs](week_of_year_impl_cpp_docs.md)

### `for`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](week_of_year_impl_cpp_docs.md)

### `func_name`

```
void RegisterWeekOfYearFunction(NewCatalog *catalog_ptr) {
    std::string func_name = "weekofyear";

```

[↑ Back to docs](week_of_year_impl_cpp_docs.md)

### `function_set_ptr`

```

    std::shared_ptr<ScalarFunctionSet> function_set_ptr = std::make_shared<ScalarFunctionSet>(func_name);

```

[↑ Back to docs](week_of_year_impl_cpp_docs.md)


## G

### `governing`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](week_of_year_impl_cpp_docs.md)


## H

### `https`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](week_of_year_impl_cpp_docs.md)


## I

### `Inc`

```
// Copyright(C) 2025 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](week_of_year_impl_cpp_docs.md)

### `InfiniFlow`

```
// Copyright(C) 2025 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](week_of_year_impl_cpp_docs.md)

### `impl`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](week_of_year_impl_cpp_docs.md)

### `implemented`

```
    static inline bool Run(TA left, TB &result) {
        Status status = Status::NotSupport("Not implemented");
        RecoverableError(status);
```

[↑ Back to docs](week_of_year_impl_cpp_docs.md)

### `implied`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](week_of_year_impl_cpp_docs.md)

### `import`

```

import :week_of_year;
import :new_catalog;
```

[↑ Back to docs](week_of_year_impl_cpp_docs.md)

### `infinity`

```

module infinity_core:week_of_year.impl;

```

[↑ Back to docs](week_of_year_impl_cpp_docs.md)

### `infinity_core`

```

module infinity_core:week_of_year.impl;

```

[↑ Back to docs](week_of_year_impl_cpp_docs.md)

### `infinity_exception`

```
import :status;
import :infinity_exception;
import :scalar_function;
```

[↑ Back to docs](week_of_year_impl_cpp_docs.md)

### `inline`

```
    template <typename TA, typename TB>
    static inline bool Run(TA left, TB &result) {
        Status status = Status::NotSupport("Not implemented"...
```

[↑ Back to docs](week_of_year_impl_cpp_docs.md)

### `internal_types`

```

import internal_types;
import data_type;
```

[↑ Back to docs](week_of_year_impl_cpp_docs.md)


## K

### `KIND`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](week_of_year_impl_cpp_docs.md)


## L

### `LICENSE`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](week_of_year_impl_cpp_docs.md)

### `License`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](week_of_year_impl_cpp_docs.md)

### `Licensed`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](week_of_year_impl_cpp_docs.md)

### `LogicalType`

```
    ScalarFunction week_of_year_date_function(func_name,
                                              {DataType(LogicalType::kDate)},
               ...
```

[↑ Back to docs](week_of_year_impl_cpp_docs.md)

### `language`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](week_of_year_impl_cpp_docs.md)

### `law`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](week_of_year_impl_cpp_docs.md)

### `left`

```
    template <typename TA, typename TB>
    static inline bool Run(TA left, TB &result) {
        Status status = Status::NotSupport("Not implemented"...
```

[↑ Back to docs](week_of_year_impl_cpp_docs.md)

### `licenses`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](week_of_year_impl_cpp_docs.md)

### `limitations`

```
// See the License for the specific language governing permissions and
// limitations under the License.

```

[↑ Back to docs](week_of_year_impl_cpp_docs.md)

### `logical_type`

```
import data_type;
import logical_type;

```

[↑ Back to docs](week_of_year_impl_cpp_docs.md)


## M

### `make_shared`

```

    std::shared_ptr<ScalarFunctionSet> function_set_ptr = std::make_shared<ScalarFunctionSet>(func_name);

```

[↑ Back to docs](week_of_year_impl_cpp_docs.md)

### `may`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](week_of_year_impl_cpp_docs.md)

### `module`

```

module infinity_core:week_of_year.impl;

```

[↑ Back to docs](week_of_year_impl_cpp_docs.md)

### `month`

```
inline bool WeekOfYearFunction::Run(DateT left, BigIntT &result) {
    year_month_day ymd;
    DateT::OuterDate2YMD(left, ymd);
```

[↑ Back to docs](week_of_year_impl_cpp_docs.md)


## N

### `NewCatalog`

```

void RegisterWeekOfYearFunction(NewCatalog *catalog_ptr) {
    std::string func_name = "weekofyear";
```

[↑ Back to docs](week_of_year_impl_cpp_docs.md)

### `Not`

```
    static inline bool Run(TA left, TB &result) {
        Status status = Status::NotSupport("Not implemented");
        RecoverableError(status);
```

[↑ Back to docs](week_of_year_impl_cpp_docs.md)

### `NotSupport`

```
    static inline bool Run(TA left, TB &result) {
        Status status = Status::NotSupport("Not implemented");
        RecoverableError(status);
```

[↑ Back to docs](week_of_year_impl_cpp_docs.md)

### `namespace`

```

namespace infinity {

```

[↑ Back to docs](week_of_year_impl_cpp_docs.md)

### `new_catalog`

```
import :week_of_year;
import :new_catalog;
import :status;
```

[↑ Back to docs](week_of_year_impl_cpp_docs.md)

### `not`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](week_of_year_impl_cpp_docs.md)


## O

### `OuterDate2YMD`

```
    year_month_day ymd;
    DateT::OuterDate2YMD(left, ymd);
    year_month_day ymd_first{ymd.year(), month(1), day(1)};
```

[↑ Back to docs](week_of_year_impl_cpp_docs.md)

### `OuterDateTime2YMD`

```
    year_month_day ymd;
    DateTimeT::OuterDateTime2YMD(left.date, ymd);
    year_month_day ymd_first{ymd.year(), month(1), day(1)};
```

[↑ Back to docs](week_of_year_impl_cpp_docs.md)

### `obtain`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](week_of_year_impl_cpp_docs.md)

### `org`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](week_of_year_impl_cpp_docs.md)


## P

### `permissions`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](week_of_year_impl_cpp_docs.md)


## R

### `RecoverableError`

```
        Status status = Status::NotSupport("Not implemented");
        RecoverableError(status);
        return false;
```

[↑ Back to docs](week_of_year_impl_cpp_docs.md)

### `RegisterWeekOfYearFunction`

```

void RegisterWeekOfYearFunction(NewCatalog *catalog_ptr) {
    std::string func_name = "weekofyear";
```

[↑ Back to docs](week_of_year_impl_cpp_docs.md)

### `Run`

```
    template <typename TA, typename TB>
    static inline bool Run(TA left, TB &result) {
        Status status = Status::NotSupport("Not implemented"...
```

[↑ Back to docs](week_of_year_impl_cpp_docs.md)

### `required`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](week_of_year_impl_cpp_docs.md)

### `reserved`

```
// Copyright(C) 2025 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](week_of_year_impl_cpp_docs.md)

### `result`

```
    template <typename TA, typename TB>
    static inline bool Run(TA left, TB &result) {
        Status status = Status::NotSupport("Not implemented"...
```

[↑ Back to docs](week_of_year_impl_cpp_docs.md)

### `return`

```
        RecoverableError(status);
        return false;
    }
```

[↑ Back to docs](week_of_year_impl_cpp_docs.md)

### `rights`

```
// Copyright(C) 2025 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](week_of_year_impl_cpp_docs.md)


## S

### `ScalarFunction`

```

    std::shared_ptr<ScalarFunctionSet> function_set_ptr = std::make_shared<ScalarFunctionSet>(func_name);

```

[↑ Back to docs](week_of_year_impl_cpp_docs.md)

### `ScalarFunctionSet`

```

    std::shared_ptr<ScalarFunctionSet> function_set_ptr = std::make_shared<ScalarFunctionSet>(func_name);

```

[↑ Back to docs](week_of_year_impl_cpp_docs.md)

### `See`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](week_of_year_impl_cpp_docs.md)

### `Status`

```
    static inline bool Run(TA left, TB &result) {
        Status status = Status::NotSupport("Not implemented");
        RecoverableError(status);
```

[↑ Back to docs](week_of_year_impl_cpp_docs.md)

### `scalar_function`

```
import :infinity_exception;
import :scalar_function;
import :scalar_function_set;
```

[↑ Back to docs](week_of_year_impl_cpp_docs.md)

### `scalar_function_set`

```
import :scalar_function;
import :scalar_function_set;
import :column_vector;
```

[↑ Back to docs](week_of_year_impl_cpp_docs.md)

### `shared_ptr`

```

    std::shared_ptr<ScalarFunctionSet> function_set_ptr = std::make_shared<ScalarFunctionSet>(func_name);

```

[↑ Back to docs](week_of_year_impl_cpp_docs.md)

### `software`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](week_of_year_impl_cpp_docs.md)

### `specific`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](week_of_year_impl_cpp_docs.md)

### `static`

```
    template <typename TA, typename TB>
    static inline bool Run(TA left, TB &result) {
        Status status = Status::NotSupport("Not implemented"...
```

[↑ Back to docs](week_of_year_impl_cpp_docs.md)

### `status`

```
import :new_catalog;
import :status;
import :infinity_exception;
```

[↑ Back to docs](week_of_year_impl_cpp_docs.md)

### `std`

```

import std;

```

[↑ Back to docs](week_of_year_impl_cpp_docs.md)

### `string`

```
void RegisterWeekOfYearFunction(NewCatalog *catalog_ptr) {
    std::string func_name = "weekofyear";

```

[↑ Back to docs](week_of_year_impl_cpp_docs.md)

### `struct`

```

struct WeekOfYearFunction {
    template <typename TA, typename TB>
```

[↑ Back to docs](week_of_year_impl_cpp_docs.md)

### `sys_days`

```
    year_month_day ymd_first{ymd.year(), month(1), day(1)};
    sys_days target_day = sys_days{ymd};
    sys_days first_day = sys_days{ymd_first};
```

[↑ Back to docs](week_of_year_impl_cpp_docs.md)


## T

### `TimestampT`

```
template <>
inline bool WeekOfYearFunction::Run(TimestampT left, BigIntT &result) {
    year_month_day ymd;
```

[↑ Back to docs](week_of_year_impl_cpp_docs.md)

### `target_day`

```
    year_month_day ymd_first{ymd.year(), month(1), day(1)};
    sys_days target_day = sys_days{ymd};
    sys_days first_day = sys_days{ymd_first};
```

[↑ Back to docs](week_of_year_impl_cpp_docs.md)

### `template`

```
struct WeekOfYearFunction {
    template <typename TA, typename TB>
    static inline bool Run(TA left, TB &result) {
```

[↑ Back to docs](week_of_year_impl_cpp_docs.md)

### `the`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](week_of_year_impl_cpp_docs.md)

### `this`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](week_of_year_impl_cpp_docs.md)

### `true`

```

    return true;
}
```

[↑ Back to docs](week_of_year_impl_cpp_docs.md)

### `typename`

```
struct WeekOfYearFunction {
    template <typename TA, typename TB>
    static inline bool Run(TA left, TB &result) {
```

[↑ Back to docs](week_of_year_impl_cpp_docs.md)


## U

### `UnaryFunctionWithFailure`

```
                                              {DataType(LogicalType::kBigInt)},
                                              &ScalarFunction::UnaryFu...
```

[↑ Back to docs](week_of_year_impl_cpp_docs.md)

### `Unless`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](week_of_year_impl_cpp_docs.md)

### `under`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](week_of_year_impl_cpp_docs.md)

### `use`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](week_of_year_impl_cpp_docs.md)

### `using`

```

using namespace std::chrono;

```

[↑ Back to docs](week_of_year_impl_cpp_docs.md)


## V

### `Version`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](week_of_year_impl_cpp_docs.md)

### `void`

```

void RegisterWeekOfYearFunction(NewCatalog *catalog_ptr) {
    std::string func_name = "weekofyear";
```

[↑ Back to docs](week_of_year_impl_cpp_docs.md)


## W

### `WARRANTIES`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](week_of_year_impl_cpp_docs.md)

### `WITHOUT`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](week_of_year_impl_cpp_docs.md)

### `WeekOfYearFunction`

```

struct WeekOfYearFunction {
    template <typename TA, typename TB>
```

[↑ Back to docs](week_of_year_impl_cpp_docs.md)

### `week_of_year`

```

module infinity_core:week_of_year.impl;

```

[↑ Back to docs](week_of_year_impl_cpp_docs.md)

### `week_of_year_date_function`

```

    ScalarFunction week_of_year_date_function(func_name,
                                              {DataType(LogicalType::kDate)},
```

[↑ Back to docs](week_of_year_impl_cpp_docs.md)

### `week_of_year_datetime_function`

```

    ScalarFunction week_of_year_datetime_function(func_name,
                                                  {DataType(LogicalType::kDateTime)},
```

[↑ Back to docs](week_of_year_impl_cpp_docs.md)

### `week_of_year_timestamp_function`

```

    ScalarFunction week_of_year_timestamp_function(func_name,
                                                   {DataType(LogicalType::kTimestamp)},
```

[↑ Back to docs](week_of_year_impl_cpp_docs.md)

### `weekofyear`

```
void RegisterWeekOfYearFunction(NewCatalog *catalog_ptr) {
    std::string func_name = "weekofyear";

```

[↑ Back to docs](week_of_year_impl_cpp_docs.md)

### `with`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](week_of_year_impl_cpp_docs.md)

### `writing`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](week_of_year_impl_cpp_docs.md)

### `www`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](week_of_year_impl_cpp_docs.md)


## Y

### `You`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](week_of_year_impl_cpp_docs.md)

### `year`

```

module infinity_core:week_of_year.impl;

```

[↑ Back to docs](week_of_year_impl_cpp_docs.md)

### `year_month_day`

```
inline bool WeekOfYearFunction::Run(DateT left, BigIntT &result) {
    year_month_day ymd;
    DateT::OuterDate2YMD(left, ymd);
```

[↑ Back to docs](week_of_year_impl_cpp_docs.md)

### `ymd`

```
inline bool WeekOfYearFunction::Run(DateT left, BigIntT &result) {
    year_month_day ymd;
    DateT::OuterDate2YMD(left, ymd);
```

[↑ Back to docs](week_of_year_impl_cpp_docs.md)

### `ymd_first`

```
    DateT::OuterDate2YMD(left, ymd);
    year_month_day ymd_first{ymd.year(), month(1), day(1)};
    sys_days target_day = sys_days{ymd};
```

[↑ Back to docs](week_of_year_impl_cpp_docs.md)

### `you`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](week_of_year_impl_cpp_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
