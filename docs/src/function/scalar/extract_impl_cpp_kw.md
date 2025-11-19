# Keywords Index: extract_impl.cpp

**Source:** `src/function/scalar/extract_impl.cpp`
**Total Keywords:** 146

---


## A

### `ANY`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](extract_impl_cpp_docs.md)

### `AddFunction`

```
                                              &ScalarFunction::UnaryFunction<DateT, BigIntT, ExtractYearFunction>);
        function_set_ptr->AddFunct...
```

[↑ Back to docs](extract_impl_cpp_docs.md)

### `AddFunctionSet`

```
        function_set_ptr->AddFunction(extract_year_from_timestamp);
        NewCatalog::AddFunctionSet(catalog_ptr, function_set_ptr);
    }
```

[↑ Back to docs](extract_impl_cpp_docs.md)

### `All`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](extract_impl_cpp_docs.md)

### `Apache`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](extract_impl_cpp_docs.md)

### `agreed`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](extract_impl_cpp_docs.md)

### `and`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](extract_impl_cpp_docs.md)

### `apache`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](extract_impl_cpp_docs.md)

### `applicable`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](extract_impl_cpp_docs.md)


## B

### `BASIS`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](extract_impl_cpp_docs.md)

### `BigIntT`

```
template <>
inline void ExtractYearFunction::Run(DateT left, BigIntT &result) {
    result = DateT::GetDatePart(left, TimeUnit::kYear);
```

[↑ Back to docs](extract_impl_cpp_docs.md)


## C

### `CONDITIONS`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](extract_impl_cpp_docs.md)

### `Copyright`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](extract_impl_cpp_docs.md)

### `catalog_ptr`

```

void RegisterExtractFunction(NewCatalog *catalog_ptr) {
    {
```

[↑ Back to docs](extract_impl_cpp_docs.md)

### `compliance`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](extract_impl_cpp_docs.md)

### `copy`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](extract_impl_cpp_docs.md)


## D

### `DataType`

```
        ScalarFunction extract_year_from_date(func_name,
                                              {DataType(LogicalType::kDate)},
               ...
```

[↑ Back to docs](extract_impl_cpp_docs.md)

### `DateT`

```
template <>
inline void ExtractYearFunction::Run(DateT left, BigIntT &result) {
    result = DateT::GetDatePart(left, TimeUnit::kYear);
```

[↑ Back to docs](extract_impl_cpp_docs.md)

### `DateTimeT`

```
template <>
inline void ExtractYearFunction::Run(DateTimeT left, BigIntT &result) {
    result = DateTimeT::GetDateTimePart(left, TimeUnit::kYear);
```

[↑ Back to docs](extract_impl_cpp_docs.md)

### `data_type`

```
import internal_types;
import data_type;

```

[↑ Back to docs](extract_impl_cpp_docs.md)

### `distributed`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](extract_impl_cpp_docs.md)


## E

### `ExtractDay`

```

struct ExtractDayFunction {
    template <typename TA, typename TB>
```

[↑ Back to docs](extract_impl_cpp_docs.md)

### `ExtractDayFunction`

```

struct ExtractDayFunction {
    template <typename TA, typename TB>
```

[↑ Back to docs](extract_impl_cpp_docs.md)

### `ExtractHour`

```

struct ExtractHourFunction {
    template <typename TA, typename TB>
```

[↑ Back to docs](extract_impl_cpp_docs.md)

### `ExtractHourFunction`

```

struct ExtractHourFunction {
    template <typename TA, typename TB>
```

[↑ Back to docs](extract_impl_cpp_docs.md)

### `ExtractMinute`

```

struct ExtractMinuteFunction {
    template <typename TA, typename TB>
```

[↑ Back to docs](extract_impl_cpp_docs.md)

### `ExtractMinuteFunction`

```

struct ExtractMinuteFunction {
    template <typename TA, typename TB>
```

[↑ Back to docs](extract_impl_cpp_docs.md)

### `ExtractMonth`

```

struct ExtractMonthFunction {
    template <typename TA, typename TB>
```

[↑ Back to docs](extract_impl_cpp_docs.md)

### `ExtractMonthFunction`

```

struct ExtractMonthFunction {
    template <typename TA, typename TB>
```

[↑ Back to docs](extract_impl_cpp_docs.md)

### `ExtractSecond`

```

struct ExtractSecondFunction {
    template <typename TA, typename TB>
```

[↑ Back to docs](extract_impl_cpp_docs.md)

### `ExtractSecondFunction`

```

struct ExtractSecondFunction {
    template <typename TA, typename TB>
```

[↑ Back to docs](extract_impl_cpp_docs.md)

### `ExtractYear`

```

struct ExtractYearFunction {
    template <typename TA, typename TB>
```

[↑ Back to docs](extract_impl_cpp_docs.md)

### `ExtractYearFunction`

```

struct ExtractYearFunction {
    template <typename TA, typename TB>
```

[↑ Back to docs](extract_impl_cpp_docs.md)

### `either`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](extract_impl_cpp_docs.md)

### `except`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](extract_impl_cpp_docs.md)

### `express`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](extract_impl_cpp_docs.md)

### `extract`

```

module infinity_core:extract.impl;

```

[↑ Back to docs](extract_impl_cpp_docs.md)

### `extract_day`

```
    {
        std::string func_name = "extract_day";
        std::shared_ptr<ScalarFunctionSet> function_set_ptr = std::make_shared<ScalarFunctionSet>...
```

[↑ Back to docs](extract_impl_cpp_docs.md)

### `extract_day_from_date`

```
        std::shared_ptr<ScalarFunctionSet> function_set_ptr = std::make_shared<ScalarFunctionSet>(func_name);
        ScalarFunction extract_day_from_...
```

[↑ Back to docs](extract_impl_cpp_docs.md)

### `extract_day_from_datetime`

```
        function_set_ptr->AddFunction(extract_day_from_date);
        ScalarFunction extract_day_from_datetime(func_name,
                            ...
```

[↑ Back to docs](extract_impl_cpp_docs.md)

### `extract_day_from_timestamp`

```
        function_set_ptr->AddFunction(extract_day_from_datetime);
        ScalarFunction extract_day_from_timestamp(func_name,
                       ...
```

[↑ Back to docs](extract_impl_cpp_docs.md)

### `extract_hour`

```
    {
        std::string func_name = "extract_hour";
        std::shared_ptr<ScalarFunctionSet> function_set_ptr = std::make_shared<ScalarFunctionSet...
```

[↑ Back to docs](extract_impl_cpp_docs.md)

### `extract_hour_from_datetime`

```
        std::shared_ptr<ScalarFunctionSet> function_set_ptr = std::make_shared<ScalarFunctionSet>(func_name);
        ScalarFunction extract_hour_from...
```

[↑ Back to docs](extract_impl_cpp_docs.md)

### `extract_hour_from_time`

```
        function_set_ptr->AddFunction(extract_hour_from_datetime);
        ScalarFunction extract_hour_from_timestamp(func_name,
                     ...
```

[↑ Back to docs](extract_impl_cpp_docs.md)

### `extract_hour_from_timestamp`

```
        function_set_ptr->AddFunction(extract_hour_from_datetime);
        ScalarFunction extract_hour_from_timestamp(func_name,
                     ...
```

[↑ Back to docs](extract_impl_cpp_docs.md)

### `extract_minute`

```
    {
        std::string func_name = "extract_minute";
        std::shared_ptr<ScalarFunctionSet> function_set_ptr = std::make_shared<ScalarFunctionS...
```

[↑ Back to docs](extract_impl_cpp_docs.md)

### `extract_minute_from_datetime`

```
        std::shared_ptr<ScalarFunctionSet> function_set_ptr = std::make_shared<ScalarFunctionSet>(func_name);
        ScalarFunction extract_minute_fr...
```

[↑ Back to docs](extract_impl_cpp_docs.md)

### `extract_minute_from_time`

```
        function_set_ptr->AddFunction(extract_minute_from_datetime);
        ScalarFunction extract_minute_from_timestamp(func_name,
                 ...
```

[↑ Back to docs](extract_impl_cpp_docs.md)

### `extract_minute_from_timestamp`

```
        function_set_ptr->AddFunction(extract_minute_from_datetime);
        ScalarFunction extract_minute_from_timestamp(func_name,
                 ...
```

[↑ Back to docs](extract_impl_cpp_docs.md)

### `extract_month`

```
    {
        std::string func_name = "extract_month";
        std::shared_ptr<ScalarFunctionSet> function_set_ptr = std::make_shared<ScalarFunctionSe...
```

[↑ Back to docs](extract_impl_cpp_docs.md)

### `extract_month_from_date`

```
        std::shared_ptr<ScalarFunctionSet> function_set_ptr = std::make_shared<ScalarFunctionSet>(func_name);
        ScalarFunction extract_month_fro...
```

[↑ Back to docs](extract_impl_cpp_docs.md)

### `extract_month_from_datetime`

```
        function_set_ptr->AddFunction(extract_month_from_date);
        ScalarFunction extract_month_from_datetime(func_name,
                        ...
```

[↑ Back to docs](extract_impl_cpp_docs.md)

### `extract_month_from_timestamp`

```
        function_set_ptr->AddFunction(extract_month_from_datetime);
        ScalarFunction extract_month_from_timestamp(func_name,
                   ...
```

[↑ Back to docs](extract_impl_cpp_docs.md)

### `extract_second`

```
    {
        std::string func_name = "extract_second";
        std::shared_ptr<ScalarFunctionSet> function_set_ptr = std::make_shared<ScalarFunctionS...
```

[↑ Back to docs](extract_impl_cpp_docs.md)

### `extract_second_from_datetime`

```
        std::shared_ptr<ScalarFunctionSet> function_set_ptr = std::make_shared<ScalarFunctionSet>(func_name);
        ScalarFunction extract_second_fr...
```

[↑ Back to docs](extract_impl_cpp_docs.md)

### `extract_second_from_time`

```
        function_set_ptr->AddFunction(extract_second_from_datetime);
        ScalarFunction extract_second_from_timestamp(func_name,
                 ...
```

[↑ Back to docs](extract_impl_cpp_docs.md)

### `extract_second_from_timestamp`

```
        function_set_ptr->AddFunction(extract_second_from_datetime);
        ScalarFunction extract_second_from_timestamp(func_name,
                 ...
```

[↑ Back to docs](extract_impl_cpp_docs.md)

### `extract_year`

```
    {
        std::string func_name = "extract_year";
        std::shared_ptr<ScalarFunctionSet> function_set_ptr = std::make_shared<ScalarFunctionSet...
```

[↑ Back to docs](extract_impl_cpp_docs.md)

### `extract_year_from_date`

```
        std::shared_ptr<ScalarFunctionSet> function_set_ptr = std::make_shared<ScalarFunctionSet>(func_name);
        ScalarFunction extract_year_from...
```

[↑ Back to docs](extract_impl_cpp_docs.md)

### `extract_year_from_datetime`

```
        function_set_ptr->AddFunction(extract_year_from_date);
        ScalarFunction extract_year_from_datetime(func_name,
                          ...
```

[↑ Back to docs](extract_impl_cpp_docs.md)

### `extract_year_from_timestamp`

```
        function_set_ptr->AddFunction(extract_year_from_datetime);
        ScalarFunction extract_year_from_timestamp(func_name,
                     ...
```

[↑ Back to docs](extract_impl_cpp_docs.md)


## F

### `file`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](extract_impl_cpp_docs.md)

### `for`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](extract_impl_cpp_docs.md)

### `func_name`

```
    {
        std::string func_name = "extract_year";
        std::shared_ptr<ScalarFunctionSet> function_set_ptr = std::make_shared<ScalarFunctionSet...
```

[↑ Back to docs](extract_impl_cpp_docs.md)

### `function`

```
import :infinity_exception;
import :scalar_function;
import :scalar_function_set;
```

[↑ Back to docs](extract_impl_cpp_docs.md)

### `function_set_ptr`

```
        std::string func_name = "extract_year";
        std::shared_ptr<ScalarFunctionSet> function_set_ptr = std::make_shared<ScalarFunctionSet>(func...
```

[↑ Back to docs](extract_impl_cpp_docs.md)


## G

### `GetDatePart`

```
inline void ExtractYearFunction::Run(DateT left, BigIntT &result) {
    result = DateT::GetDatePart(left, TimeUnit::kYear);
}
```

[↑ Back to docs](extract_impl_cpp_docs.md)

### `GetDateTimePart`

```
inline void ExtractYearFunction::Run(DateTimeT left, BigIntT &result) {
    result = DateTimeT::GetDateTimePart(left, TimeUnit::kYear);
}
```

[↑ Back to docs](extract_impl_cpp_docs.md)

### `GetTimePart`

```
inline void ExtractHourFunction::Run(TimeT left, BigIntT &result) {
    result = TimeT::GetTimePart(left, TimeUnit::kHour);
}
```

[↑ Back to docs](extract_impl_cpp_docs.md)

### `governing`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](extract_impl_cpp_docs.md)


## H

### `https`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](extract_impl_cpp_docs.md)


## I

### `Inc`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](extract_impl_cpp_docs.md)

### `InfiniFlow`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](extract_impl_cpp_docs.md)

### `impl`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](extract_impl_cpp_docs.md)

### `implemented`

```
    static inline void Run(TA, TB &) {
        Status status = Status::NotSupport("ExtractYear function isn't implemented");
        RecoverableError(...
```

[↑ Back to docs](extract_impl_cpp_docs.md)

### `implied`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](extract_impl_cpp_docs.md)

### `import`

```

import :extract;
import :new_catalog;
```

[↑ Back to docs](extract_impl_cpp_docs.md)

### `infinity`

```

module infinity_core:extract.impl;

```

[↑ Back to docs](extract_impl_cpp_docs.md)

### `infinity_core`

```

module infinity_core:extract.impl;

```

[↑ Back to docs](extract_impl_cpp_docs.md)

### `infinity_exception`

```
import :status;
import :infinity_exception;
import :scalar_function;
```

[↑ Back to docs](extract_impl_cpp_docs.md)

### `inline`

```
    template <typename TA, typename TB>
    static inline void Run(TA, TB &) {
        Status status = Status::NotSupport("ExtractYear function isn't ...
```

[↑ Back to docs](extract_impl_cpp_docs.md)

### `internal_types`

```
import logical_type;
import internal_types;
import data_type;
```

[↑ Back to docs](extract_impl_cpp_docs.md)

### `isn`

```
    static inline void Run(TA, TB &) {
        Status status = Status::NotSupport("ExtractYear function isn't implemented");
        RecoverableError(...
```

[↑ Back to docs](extract_impl_cpp_docs.md)


## K

### `KIND`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](extract_impl_cpp_docs.md)


## L

### `LICENSE`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](extract_impl_cpp_docs.md)

### `License`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](extract_impl_cpp_docs.md)

### `Licensed`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](extract_impl_cpp_docs.md)

### `LogicalType`

```
        ScalarFunction extract_year_from_date(func_name,
                                              {DataType(LogicalType::kDate)},
               ...
```

[↑ Back to docs](extract_impl_cpp_docs.md)

### `language`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](extract_impl_cpp_docs.md)

### `law`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](extract_impl_cpp_docs.md)

### `left`

```
template <>
inline void ExtractYearFunction::Run(DateT left, BigIntT &result) {
    result = DateT::GetDatePart(left, TimeUnit::kYear);
```

[↑ Back to docs](extract_impl_cpp_docs.md)

### `licenses`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](extract_impl_cpp_docs.md)

### `limitations`

```
// See the License for the specific language governing permissions and
// limitations under the License.

```

[↑ Back to docs](extract_impl_cpp_docs.md)

### `logical_type`

```

import logical_type;
import internal_types;
```

[↑ Back to docs](extract_impl_cpp_docs.md)


## M

### `make_shared`

```
        std::string func_name = "extract_year";
        std::shared_ptr<ScalarFunctionSet> function_set_ptr = std::make_shared<ScalarFunctionSet>(func...
```

[↑ Back to docs](extract_impl_cpp_docs.md)

### `may`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](extract_impl_cpp_docs.md)

### `module`

```

module infinity_core:extract.impl;

```

[↑ Back to docs](extract_impl_cpp_docs.md)


## N

### `NewCatalog`

```

void RegisterExtractFunction(NewCatalog *catalog_ptr) {
    {
```

[↑ Back to docs](extract_impl_cpp_docs.md)

### `NotSupport`

```
    static inline void Run(TA, TB &) {
        Status status = Status::NotSupport("ExtractYear function isn't implemented");
        RecoverableError(...
```

[↑ Back to docs](extract_impl_cpp_docs.md)

### `namespace`

```

namespace infinity {

```

[↑ Back to docs](extract_impl_cpp_docs.md)

### `new_catalog`

```
import :extract;
import :new_catalog;
import :status;
```

[↑ Back to docs](extract_impl_cpp_docs.md)

### `not`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](extract_impl_cpp_docs.md)


## O

### `obtain`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](extract_impl_cpp_docs.md)

### `org`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](extract_impl_cpp_docs.md)


## P

### `permissions`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](extract_impl_cpp_docs.md)


## R

### `RecoverableError`

```
        Status status = Status::NotSupport("ExtractYear function isn't implemented");
        RecoverableError(status);
    }
```

[↑ Back to docs](extract_impl_cpp_docs.md)

### `RegisterExtractFunction`

```

void RegisterExtractFunction(NewCatalog *catalog_ptr) {
    {
```

[↑ Back to docs](extract_impl_cpp_docs.md)

### `Run`

```
    template <typename TA, typename TB>
    static inline void Run(TA, TB &) {
        Status status = Status::NotSupport("ExtractYear function isn't ...
```

[↑ Back to docs](extract_impl_cpp_docs.md)

### `required`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](extract_impl_cpp_docs.md)

### `reserved`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](extract_impl_cpp_docs.md)

### `result`

```
template <>
inline void ExtractYearFunction::Run(DateT left, BigIntT &result) {
    result = DateT::GetDatePart(left, TimeUnit::kYear);
```

[↑ Back to docs](extract_impl_cpp_docs.md)

### `rights`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](extract_impl_cpp_docs.md)


## S

### `ScalarFunction`

```
        std::string func_name = "extract_year";
        std::shared_ptr<ScalarFunctionSet> function_set_ptr = std::make_shared<ScalarFunctionSet>(func...
```

[↑ Back to docs](extract_impl_cpp_docs.md)

### `ScalarFunctionSet`

```
        std::string func_name = "extract_year";
        std::shared_ptr<ScalarFunctionSet> function_set_ptr = std::make_shared<ScalarFunctionSet>(func...
```

[↑ Back to docs](extract_impl_cpp_docs.md)

### `See`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](extract_impl_cpp_docs.md)

### `Status`

```
    static inline void Run(TA, TB &) {
        Status status = Status::NotSupport("ExtractYear function isn't implemented");
        RecoverableError(...
```

[↑ Back to docs](extract_impl_cpp_docs.md)

### `scalar_function`

```
import :infinity_exception;
import :scalar_function;
import :scalar_function_set;
```

[↑ Back to docs](extract_impl_cpp_docs.md)

### `scalar_function_set`

```
import :scalar_function;
import :scalar_function_set;

```

[↑ Back to docs](extract_impl_cpp_docs.md)

### `shared_ptr`

```
        std::string func_name = "extract_year";
        std::shared_ptr<ScalarFunctionSet> function_set_ptr = std::make_shared<ScalarFunctionSet>(func...
```

[↑ Back to docs](extract_impl_cpp_docs.md)

### `software`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](extract_impl_cpp_docs.md)

### `specific`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](extract_impl_cpp_docs.md)

### `static`

```
    template <typename TA, typename TB>
    static inline void Run(TA, TB &) {
        Status status = Status::NotSupport("ExtractYear function isn't ...
```

[↑ Back to docs](extract_impl_cpp_docs.md)

### `status`

```
import :new_catalog;
import :status;
import :infinity_exception;
```

[↑ Back to docs](extract_impl_cpp_docs.md)

### `std`

```
    {
        std::string func_name = "extract_year";
        std::shared_ptr<ScalarFunctionSet> function_set_ptr = std::make_shared<ScalarFunctionSet...
```

[↑ Back to docs](extract_impl_cpp_docs.md)

### `string`

```
    {
        std::string func_name = "extract_year";
        std::shared_ptr<ScalarFunctionSet> function_set_ptr = std::make_shared<ScalarFunctionSet...
```

[↑ Back to docs](extract_impl_cpp_docs.md)

### `struct`

```

struct ExtractYearFunction {
    template <typename TA, typename TB>
```

[↑ Back to docs](extract_impl_cpp_docs.md)


## T

### `TimeT`

```
template <>
inline void ExtractYearFunction::Run(DateTimeT left, BigIntT &result) {
    result = DateTimeT::GetDateTimePart(left, TimeUnit::kYear);
```

[↑ Back to docs](extract_impl_cpp_docs.md)

### `TimeUnit`

```
inline void ExtractYearFunction::Run(DateT left, BigIntT &result) {
    result = DateT::GetDatePart(left, TimeUnit::kYear);
}
```

[↑ Back to docs](extract_impl_cpp_docs.md)

### `TimestampT`

```
template <>
inline void ExtractYearFunction::Run(TimestampT left, BigIntT &result) {
    result = TimestampT::GetDateTimePart(left, TimeUnit::kYear);
```

[↑ Back to docs](extract_impl_cpp_docs.md)

### `template`

```
struct ExtractYearFunction {
    template <typename TA, typename TB>
    static inline void Run(TA, TB &) {
```

[↑ Back to docs](extract_impl_cpp_docs.md)

### `the`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](extract_impl_cpp_docs.md)

### `this`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](extract_impl_cpp_docs.md)

### `typename`

```
struct ExtractYearFunction {
    template <typename TA, typename TB>
    static inline void Run(TA, TB &) {
```

[↑ Back to docs](extract_impl_cpp_docs.md)


## U

### `UnaryFunction`

```
                                              DataType(LogicalType::kBigInt),
                                              &ScalarFunction::UnaryFunc...
```

[↑ Back to docs](extract_impl_cpp_docs.md)

### `Unless`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](extract_impl_cpp_docs.md)

### `under`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](extract_impl_cpp_docs.md)

### `use`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](extract_impl_cpp_docs.md)


## V

### `Version`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](extract_impl_cpp_docs.md)

### `void`

```
    template <typename TA, typename TB>
    static inline void Run(TA, TB &) {
        Status status = Status::NotSupport("ExtractYear function isn't ...
```

[↑ Back to docs](extract_impl_cpp_docs.md)


## W

### `WARRANTIES`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](extract_impl_cpp_docs.md)

### `WITHOUT`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](extract_impl_cpp_docs.md)

### `with`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](extract_impl_cpp_docs.md)

### `writing`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](extract_impl_cpp_docs.md)

### `www`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](extract_impl_cpp_docs.md)


## Y

### `You`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](extract_impl_cpp_docs.md)

### `you`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](extract_impl_cpp_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
