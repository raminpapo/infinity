# Keywords Index: date_part_impl.cpp

**Source:** `src/function/scalar/date_part_impl.cpp`
**Total Keywords:** 159

---


## A

### `ANY`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](date_part_impl_cpp_docs.md)

### `AddFunction`

```
                                           &ScalarFunction::BinaryFunctionWithFailure<VarcharT, DateT, BigIntT, DatePartFunction>);
    function_set_p...
```

[↑ Back to docs](date_part_impl_cpp_docs.md)

### `AddFunctionSet`

```

    NewCatalog::AddFunctionSet(catalog_ptr, function_set_ptr);
}
```

[↑ Back to docs](date_part_impl_cpp_docs.md)

### `All`

```
// Copyright(C) 2025 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](date_part_impl_cpp_docs.md)

### `Apache`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](date_part_impl_cpp_docs.md)

### `agreed`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](date_part_impl_cpp_docs.md)

### `and`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](date_part_impl_cpp_docs.md)

### `apache`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](date_part_impl_cpp_docs.md)

### `applicable`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](date_part_impl_cpp_docs.md)

### `auto`

```
inline bool DatePartFunction::Run(VarcharT &left, DateT right, BigIntT &result) {
    auto input = left.ToString();
    auto it = time_unit_map.find(i...
```

[↑ Back to docs](date_part_impl_cpp_docs.md)


## B

### `BASIS`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](date_part_impl_cpp_docs.md)

### `BigIntT`

```
template <>
inline bool DatePartFunction::Run(VarcharT &left, DateT right, BigIntT &result) {
    auto input = left.ToString();
```

[↑ Back to docs](date_part_impl_cpp_docs.md)

### `BinaryFunctionWithFailure`

```
                                           {DataType(LogicalType::kBigInt)},
                                           &ScalarFunction::BinaryFunctio...
```

[↑ Back to docs](date_part_impl_cpp_docs.md)

### `bool`

```
    template <typename TA, typename TB, typename TC>
    static inline bool Run(TA &left, TB right, TC &result) {
        Status status = Status::NotS...
```

[↑ Back to docs](date_part_impl_cpp_docs.md)

### `break`

```
            result = DateT::GetDatePart(right, TimeUnit::kYear);
            break;
        case TimeUnit::kMonth:
```

[↑ Back to docs](date_part_impl_cpp_docs.md)


## C

### `CONDITIONS`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](date_part_impl_cpp_docs.md)

### `Copyright`

```
// Copyright(C) 2025 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](date_part_impl_cpp_docs.md)

### `case`

```
    switch (it->second) {
        case TimeUnit::kYear:
            result = DateT::GetDatePart(right, TimeUnit::kYear);
```

[↑ Back to docs](date_part_impl_cpp_docs.md)

### `catalog_ptr`

```

void RegisterDatePartFunction(NewCatalog *catalog_ptr) {
    std::string func_name = "datepart";
```

[↑ Back to docs](date_part_impl_cpp_docs.md)

### `column_vector`

```
import :scalar_function_set;
import :column_vector;

```

[↑ Back to docs](date_part_impl_cpp_docs.md)

### `compliance`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](date_part_impl_cpp_docs.md)

### `copy`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](date_part_impl_cpp_docs.md)


## D

### `DataType`

```
    ScalarFunction date_part_date_function(func_name,
                                           {DataType(LogicalType::kVarchar), DataType(LogicalTyp...
```

[↑ Back to docs](date_part_impl_cpp_docs.md)

### `DatePartFunction`

```

struct DatePartFunction {
    static std::unordered_map<std::string, TimeUnit> time_unit_map;
```

[↑ Back to docs](date_part_impl_cpp_docs.md)

### `DateT`

```
template <>
inline bool DatePartFunction::Run(VarcharT &left, DateT right, BigIntT &result) {
    auto input = left.ToString();
```

[↑ Back to docs](date_part_impl_cpp_docs.md)

### `DateTimeT`

```
template <>
inline bool DatePartFunction::Run(VarcharT &left, DateTimeT right, BigIntT &result) {
    auto input = left.ToString();
```

[↑ Back to docs](date_part_impl_cpp_docs.md)

### `data_type`

```
import internal_types;
import data_type;

```

[↑ Back to docs](date_part_impl_cpp_docs.md)

### `date_part`

```

module infinity_core:date_part.impl;

```

[↑ Back to docs](date_part_impl_cpp_docs.md)

### `date_part_date_function`

```

    ScalarFunction date_part_date_function(func_name,
                                           {DataType(LogicalType::kVarchar), DataType(LogicalTy...
```

[↑ Back to docs](date_part_impl_cpp_docs.md)

### `date_part_datetime_function`

```

    ScalarFunction date_part_datetime_function(func_name,
                                               {DataType(LogicalType::kVarchar), DataType(L...
```

[↑ Back to docs](date_part_impl_cpp_docs.md)

### `date_part_timestamp_function`

```

    ScalarFunction date_part_timestamp_function(func_name,
                                                {DataType(LogicalType::kVarchar), DataType...
```

[↑ Back to docs](date_part_impl_cpp_docs.md)

### `datepart`

```
void RegisterDatePartFunction(NewCatalog *catalog_ptr) {
    std::string func_name = "datepart";
    DatePartFunction::InitDatePartFunction();
```

[↑ Back to docs](date_part_impl_cpp_docs.md)

### `day`

```

    time_unit_map["day"] = TimeUnit::kDay;
    time_unit_map["days"] = TimeUnit::kDay;
```

[↑ Back to docs](date_part_impl_cpp_docs.md)

### `dayofmonth`

```
    time_unit_map["d"] = TimeUnit::kDay;
    time_unit_map["dayofmonth"] = TimeUnit::kDay;

```

[↑ Back to docs](date_part_impl_cpp_docs.md)

### `days`

```
    time_unit_map["day"] = TimeUnit::kDay;
    time_unit_map["days"] = TimeUnit::kDay;
    time_unit_map["d"] = TimeUnit::kDay;
```

[↑ Back to docs](date_part_impl_cpp_docs.md)

### `default`

```
            break;
        default:
            Status status = Status::InvalidParameterValue("Time Unit", input, "Time Unit is invalid.");
```

[↑ Back to docs](date_part_impl_cpp_docs.md)

### `distributed`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](date_part_impl_cpp_docs.md)


## E

### `either`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](date_part_impl_cpp_docs.md)

### `end`

```
    auto it = time_unit_map.find(input);
    if (it == time_unit_map.end()) {
        Status status = Status::InvalidParameterValue("Time Unit", input...
```

[↑ Back to docs](date_part_impl_cpp_docs.md)

### `except`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](date_part_impl_cpp_docs.md)

### `express`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](date_part_impl_cpp_docs.md)


## F

### `false`

```
        RecoverableError(status);
        return false;
    }
```

[↑ Back to docs](date_part_impl_cpp_docs.md)

### `file`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](date_part_impl_cpp_docs.md)

### `find`

```
    auto input = left.ToString();
    auto it = time_unit_map.find(input);
    if (it == time_unit_map.end()) {
```

[↑ Back to docs](date_part_impl_cpp_docs.md)

### `for`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](date_part_impl_cpp_docs.md)

### `format`

```
    if (it == time_unit_map.end()) {
        Status status = Status::InvalidParameterValue("Time Unit", input, "The format is invalid.");
        Reco...
```

[↑ Back to docs](date_part_impl_cpp_docs.md)

### `func_name`

```
void RegisterDatePartFunction(NewCatalog *catalog_ptr) {
    std::string func_name = "datepart";
    DatePartFunction::InitDatePartFunction();
```

[↑ Back to docs](date_part_impl_cpp_docs.md)

### `function_set_ptr`

```
    DatePartFunction::InitDatePartFunction();
    std::shared_ptr<ScalarFunctionSet> function_set_ptr = std::make_shared<ScalarFunctionSet>(func_name)...
```

[↑ Back to docs](date_part_impl_cpp_docs.md)


## G

### `GetDatePart`

```
        case TimeUnit::kYear:
            result = DateT::GetDatePart(right, TimeUnit::kYear);
            break;
```

[↑ Back to docs](date_part_impl_cpp_docs.md)

### `GetDateTimePart`

```
        case TimeUnit::kYear:
            result = DateTimeT::GetDateTimePart(right, TimeUnit::kYear);
            break;
```

[↑ Back to docs](date_part_impl_cpp_docs.md)

### `governing`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](date_part_impl_cpp_docs.md)


## H

### `hour`

```
    time_unit_map["hrs"] = TimeUnit::kHour;
    time_unit_map["hour"] = TimeUnit::kHour;
    time_unit_map["hours"] = TimeUnit::kHour;
```

[↑ Back to docs](date_part_impl_cpp_docs.md)

### `hours`

```
    time_unit_map["hour"] = TimeUnit::kHour;
    time_unit_map["hours"] = TimeUnit::kHour;

```

[↑ Back to docs](date_part_impl_cpp_docs.md)

### `hrs`

```
    time_unit_map["hr"] = TimeUnit::kHour;
    time_unit_map["hrs"] = TimeUnit::kHour;
    time_unit_map["hour"] = TimeUnit::kHour;
```

[↑ Back to docs](date_part_impl_cpp_docs.md)

### `https`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](date_part_impl_cpp_docs.md)


## I

### `Inc`

```
// Copyright(C) 2025 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](date_part_impl_cpp_docs.md)

### `InfiniFlow`

```
// Copyright(C) 2025 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](date_part_impl_cpp_docs.md)

### `InitDatePartFunction`

```
    }
    static inline void InitDatePartFunction();
};
```

[↑ Back to docs](date_part_impl_cpp_docs.md)

### `InvalidParameterValue`

```
    if (it == time_unit_map.end()) {
        Status status = Status::InvalidParameterValue("Time Unit", input, "The format is invalid.");
        Reco...
```

[↑ Back to docs](date_part_impl_cpp_docs.md)

### `impl`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](date_part_impl_cpp_docs.md)

### `implemented`

```
    static inline bool Run(TA &left, TB right, TC &result) {
        Status status = Status::NotSupport("Not implemented");
        RecoverableError(s...
```

[↑ Back to docs](date_part_impl_cpp_docs.md)

### `implied`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](date_part_impl_cpp_docs.md)

### `import`

```

import :date_part;
import :new_catalog;
```

[↑ Back to docs](date_part_impl_cpp_docs.md)

### `infinity`

```

module infinity_core:date_part.impl;

```

[↑ Back to docs](date_part_impl_cpp_docs.md)

### `infinity_core`

```

module infinity_core:date_part.impl;

```

[↑ Back to docs](date_part_impl_cpp_docs.md)

### `infinity_exception`

```
import :status;
import :infinity_exception;
import :scalar_function;
```

[↑ Back to docs](date_part_impl_cpp_docs.md)

### `inline`

```
    template <typename TA, typename TB, typename TC>
    static inline bool Run(TA &left, TB right, TC &result) {
        Status status = Status::NotS...
```

[↑ Back to docs](date_part_impl_cpp_docs.md)

### `input`

```
inline bool DatePartFunction::Run(VarcharT &left, DateT right, BigIntT &result) {
    auto input = left.ToString();
    auto it = time_unit_map.find(i...
```

[↑ Back to docs](date_part_impl_cpp_docs.md)

### `internal_types`

```
import logical_type;
import internal_types;
import data_type;
```

[↑ Back to docs](date_part_impl_cpp_docs.md)

### `invalid`

```
    if (it == time_unit_map.end()) {
        Status status = Status::InvalidParameterValue("Time Unit", input, "The format is invalid.");
        Reco...
```

[↑ Back to docs](date_part_impl_cpp_docs.md)


## K

### `KIND`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](date_part_impl_cpp_docs.md)


## L

### `LICENSE`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](date_part_impl_cpp_docs.md)

### `License`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](date_part_impl_cpp_docs.md)

### `Licensed`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](date_part_impl_cpp_docs.md)

### `LogicalType`

```
    ScalarFunction date_part_date_function(func_name,
                                           {DataType(LogicalType::kVarchar), DataType(LogicalTyp...
```

[↑ Back to docs](date_part_impl_cpp_docs.md)

### `language`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](date_part_impl_cpp_docs.md)

### `law`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](date_part_impl_cpp_docs.md)

### `left`

```
    template <typename TA, typename TB, typename TC>
    static inline bool Run(TA &left, TB right, TC &result) {
        Status status = Status::NotS...
```

[↑ Back to docs](date_part_impl_cpp_docs.md)

### `licenses`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](date_part_impl_cpp_docs.md)

### `limitations`

```
// See the License for the specific language governing permissions and
// limitations under the License.

```

[↑ Back to docs](date_part_impl_cpp_docs.md)

### `logical_type`

```

import logical_type;
import internal_types;
```

[↑ Back to docs](date_part_impl_cpp_docs.md)


## M

### `make_shared`

```
    DatePartFunction::InitDatePartFunction();
    std::shared_ptr<ScalarFunctionSet> function_set_ptr = std::make_shared<ScalarFunctionSet>(func_name)...
```

[↑ Back to docs](date_part_impl_cpp_docs.md)

### `may`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](date_part_impl_cpp_docs.md)

### `min`

```
    time_unit_map["m"] = TimeUnit::kMinute;
    time_unit_map["min"] = TimeUnit::kMinute;
    time_unit_map["mins"] = TimeUnit::kMinute;
```

[↑ Back to docs](date_part_impl_cpp_docs.md)

### `mins`

```
    time_unit_map["min"] = TimeUnit::kMinute;
    time_unit_map["mins"] = TimeUnit::kMinute;
    time_unit_map["minute"] = TimeUnit::kMinute;
```

[↑ Back to docs](date_part_impl_cpp_docs.md)

### `minute`

```
    time_unit_map["mins"] = TimeUnit::kMinute;
    time_unit_map["minute"] = TimeUnit::kMinute;
    time_unit_map["minutes"] = TimeUnit::kMinute;
```

[↑ Back to docs](date_part_impl_cpp_docs.md)

### `minutes`

```
    time_unit_map["minute"] = TimeUnit::kMinute;
    time_unit_map["minutes"] = TimeUnit::kMinute;

```

[↑ Back to docs](date_part_impl_cpp_docs.md)

### `module`

```

module infinity_core:date_part.impl;

```

[↑ Back to docs](date_part_impl_cpp_docs.md)

### `mon`

```

    time_unit_map["month"] = TimeUnit::kMonth;
    time_unit_map["months"] = TimeUnit::kMonth;
```

[↑ Back to docs](date_part_impl_cpp_docs.md)

### `mons`

```
    time_unit_map["months"] = TimeUnit::kMonth;
    time_unit_map["mons"] = TimeUnit::kMonth;
    time_unit_map["mon"] = TimeUnit::kMonth;
```

[↑ Back to docs](date_part_impl_cpp_docs.md)

### `month`

```

    time_unit_map["month"] = TimeUnit::kMonth;
    time_unit_map["months"] = TimeUnit::kMonth;
```

[↑ Back to docs](date_part_impl_cpp_docs.md)

### `months`

```
    time_unit_map["month"] = TimeUnit::kMonth;
    time_unit_map["months"] = TimeUnit::kMonth;
    time_unit_map["mons"] = TimeUnit::kMonth;
```

[↑ Back to docs](date_part_impl_cpp_docs.md)


## N

### `NewCatalog`

```

void RegisterDatePartFunction(NewCatalog *catalog_ptr) {
    std::string func_name = "datepart";
```

[↑ Back to docs](date_part_impl_cpp_docs.md)

### `Not`

```
    static inline bool Run(TA &left, TB right, TC &result) {
        Status status = Status::NotSupport("Not implemented");
        RecoverableError(s...
```

[↑ Back to docs](date_part_impl_cpp_docs.md)

### `NotSupport`

```
    static inline bool Run(TA &left, TB right, TC &result) {
        Status status = Status::NotSupport("Not implemented");
        RecoverableError(s...
```

[↑ Back to docs](date_part_impl_cpp_docs.md)

### `namespace`

```

namespace infinity {

```

[↑ Back to docs](date_part_impl_cpp_docs.md)

### `new_catalog`

```
import :date_part;
import :new_catalog;
import :status;
```

[↑ Back to docs](date_part_impl_cpp_docs.md)

### `not`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](date_part_impl_cpp_docs.md)


## O

### `obtain`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](date_part_impl_cpp_docs.md)

### `org`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](date_part_impl_cpp_docs.md)


## P

### `permissions`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](date_part_impl_cpp_docs.md)


## R

### `RecoverableError`

```
        Status status = Status::NotSupport("Not implemented");
        RecoverableError(status);
        return false;
```

[↑ Back to docs](date_part_impl_cpp_docs.md)

### `RegisterDatePartFunction`

```

void RegisterDatePartFunction(NewCatalog *catalog_ptr) {
    std::string func_name = "datepart";
```

[↑ Back to docs](date_part_impl_cpp_docs.md)

### `Run`

```
    template <typename TA, typename TB, typename TC>
    static inline bool Run(TA &left, TB right, TC &result) {
        Status status = Status::NotS...
```

[↑ Back to docs](date_part_impl_cpp_docs.md)

### `required`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](date_part_impl_cpp_docs.md)

### `reserved`

```
// Copyright(C) 2025 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](date_part_impl_cpp_docs.md)

### `result`

```
    template <typename TA, typename TB, typename TC>
    static inline bool Run(TA &left, TB right, TC &result) {
        Status status = Status::NotS...
```

[↑ Back to docs](date_part_impl_cpp_docs.md)

### `return`

```
        RecoverableError(status);
        return false;
    }
```

[↑ Back to docs](date_part_impl_cpp_docs.md)

### `right`

```
// Copyright(C) 2025 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](date_part_impl_cpp_docs.md)

### `rights`

```
// Copyright(C) 2025 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](date_part_impl_cpp_docs.md)


## S

### `ScalarFunction`

```
    DatePartFunction::InitDatePartFunction();
    std::shared_ptr<ScalarFunctionSet> function_set_ptr = std::make_shared<ScalarFunctionSet>(func_name)...
```

[↑ Back to docs](date_part_impl_cpp_docs.md)

### `ScalarFunctionSet`

```
    DatePartFunction::InitDatePartFunction();
    std::shared_ptr<ScalarFunctionSet> function_set_ptr = std::make_shared<ScalarFunctionSet>(func_name)...
```

[↑ Back to docs](date_part_impl_cpp_docs.md)

### `See`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](date_part_impl_cpp_docs.md)

### `Status`

```
    static inline bool Run(TA &left, TB right, TC &result) {
        Status status = Status::NotSupport("Not implemented");
        RecoverableError(s...
```

[↑ Back to docs](date_part_impl_cpp_docs.md)

### `scalar_function`

```
import :infinity_exception;
import :scalar_function;
import :scalar_function_set;
```

[↑ Back to docs](date_part_impl_cpp_docs.md)

### `scalar_function_set`

```
import :scalar_function;
import :scalar_function_set;
import :column_vector;
```

[↑ Back to docs](date_part_impl_cpp_docs.md)

### `sec`

```
    time_unit_map["s"] = TimeUnit::kSecond;
    time_unit_map["sec"] = TimeUnit::kSecond;
    time_unit_map["secs"] = TimeUnit::kSecond;
```

[↑ Back to docs](date_part_impl_cpp_docs.md)

### `second`

```
    time_unit_map["secs"] = TimeUnit::kSecond;
    time_unit_map["second"] = TimeUnit::kSecond;
    time_unit_map["seconds"] = TimeUnit::kSecond;
```

[↑ Back to docs](date_part_impl_cpp_docs.md)

### `seconds`

```
    time_unit_map["second"] = TimeUnit::kSecond;
    time_unit_map["seconds"] = TimeUnit::kSecond;
}
```

[↑ Back to docs](date_part_impl_cpp_docs.md)

### `secs`

```
    time_unit_map["sec"] = TimeUnit::kSecond;
    time_unit_map["secs"] = TimeUnit::kSecond;
    time_unit_map["second"] = TimeUnit::kSecond;
```

[↑ Back to docs](date_part_impl_cpp_docs.md)

### `shared_ptr`

```
    DatePartFunction::InitDatePartFunction();
    std::shared_ptr<ScalarFunctionSet> function_set_ptr = std::make_shared<ScalarFunctionSet>(func_name)...
```

[↑ Back to docs](date_part_impl_cpp_docs.md)

### `software`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](date_part_impl_cpp_docs.md)

### `specific`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](date_part_impl_cpp_docs.md)

### `static`

```
struct DatePartFunction {
    static std::unordered_map<std::string, TimeUnit> time_unit_map;
    template <typename TA, typename TB, typename TC>
```

[↑ Back to docs](date_part_impl_cpp_docs.md)

### `status`

```
import :new_catalog;
import :status;
import :infinity_exception;
```

[↑ Back to docs](date_part_impl_cpp_docs.md)

### `std`

```

import std;

```

[↑ Back to docs](date_part_impl_cpp_docs.md)

### `string`

```
struct DatePartFunction {
    static std::unordered_map<std::string, TimeUnit> time_unit_map;
    template <typename TA, typename TB, typename TC>
```

[↑ Back to docs](date_part_impl_cpp_docs.md)

### `struct`

```

struct DatePartFunction {
    static std::unordered_map<std::string, TimeUnit> time_unit_map;
```

[↑ Back to docs](date_part_impl_cpp_docs.md)

### `switch`

```

    switch (it->second) {
        case TimeUnit::kYear:
```

[↑ Back to docs](date_part_impl_cpp_docs.md)


## T

### `The`

```
    if (it == time_unit_map.end()) {
        Status status = Status::InvalidParameterValue("Time Unit", input, "The format is invalid.");
        Reco...
```

[↑ Back to docs](date_part_impl_cpp_docs.md)

### `Time`

```
struct DatePartFunction {
    static std::unordered_map<std::string, TimeUnit> time_unit_map;
    template <typename TA, typename TB, typename TC>
```

[↑ Back to docs](date_part_impl_cpp_docs.md)

### `TimeUnit`

```
struct DatePartFunction {
    static std::unordered_map<std::string, TimeUnit> time_unit_map;
    template <typename TA, typename TB, typename TC>
```

[↑ Back to docs](date_part_impl_cpp_docs.md)

### `TimestampT`

```
template <>
inline bool DatePartFunction::Run(VarcharT &left, TimestampT right, BigIntT &result) {
    auto input = left.ToString();
```

[↑ Back to docs](date_part_impl_cpp_docs.md)

### `ToString`

```
inline bool DatePartFunction::Run(VarcharT &left, DateT right, BigIntT &result) {
    auto input = left.ToString();
    auto it = time_unit_map.find(i...
```

[↑ Back to docs](date_part_impl_cpp_docs.md)

### `template`

```
    static std::unordered_map<std::string, TimeUnit> time_unit_map;
    template <typename TA, typename TB, typename TC>
    static inline bool Run(TA...
```

[↑ Back to docs](date_part_impl_cpp_docs.md)

### `the`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](date_part_impl_cpp_docs.md)

### `this`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](date_part_impl_cpp_docs.md)

### `time_unit_map`

```
struct DatePartFunction {
    static std::unordered_map<std::string, TimeUnit> time_unit_map;
    template <typename TA, typename TB, typename TC>
```

[↑ Back to docs](date_part_impl_cpp_docs.md)

### `true`

```
    }
    return true;
}
```

[↑ Back to docs](date_part_impl_cpp_docs.md)

### `typename`

```
    static std::unordered_map<std::string, TimeUnit> time_unit_map;
    template <typename TA, typename TB, typename TC>
    static inline bool Run(TA...
```

[↑ Back to docs](date_part_impl_cpp_docs.md)


## U

### `Unit`

```
struct DatePartFunction {
    static std::unordered_map<std::string, TimeUnit> time_unit_map;
    template <typename TA, typename TB, typename TC>
```

[↑ Back to docs](date_part_impl_cpp_docs.md)

### `Unless`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](date_part_impl_cpp_docs.md)

### `under`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](date_part_impl_cpp_docs.md)

### `unordered_map`

```
struct DatePartFunction {
    static std::unordered_map<std::string, TimeUnit> time_unit_map;
    template <typename TA, typename TB, typename TC>
```

[↑ Back to docs](date_part_impl_cpp_docs.md)

### `use`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](date_part_impl_cpp_docs.md)


## V

### `Value`

```
    if (it == time_unit_map.end()) {
        Status status = Status::InvalidParameterValue("Time Unit", input, "The format is invalid.");
        Reco...
```

[↑ Back to docs](date_part_impl_cpp_docs.md)

### `VarcharT`

```
template <>
inline bool DatePartFunction::Run(VarcharT &left, DateT right, BigIntT &result) {
    auto input = left.ToString();
```

[↑ Back to docs](date_part_impl_cpp_docs.md)

### `Version`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](date_part_impl_cpp_docs.md)

### `void`

```
    }
    static inline void InitDatePartFunction();
};
```

[↑ Back to docs](date_part_impl_cpp_docs.md)


## W

### `WARRANTIES`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](date_part_impl_cpp_docs.md)

### `WITHOUT`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](date_part_impl_cpp_docs.md)

### `with`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](date_part_impl_cpp_docs.md)

### `writing`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](date_part_impl_cpp_docs.md)

### `www`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](date_part_impl_cpp_docs.md)


## Y

### `You`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](date_part_impl_cpp_docs.md)

### `year`

```

    time_unit_map["year"] = TimeUnit::kYear;
    time_unit_map["years"] = TimeUnit::kYear;
```

[↑ Back to docs](date_part_impl_cpp_docs.md)

### `years`

```
    time_unit_map["year"] = TimeUnit::kYear;
    time_unit_map["years"] = TimeUnit::kYear;
    time_unit_map["y"] = TimeUnit::kYear;
```

[↑ Back to docs](date_part_impl_cpp_docs.md)

### `you`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](date_part_impl_cpp_docs.md)

### `yrs`

```
    time_unit_map["yr"] = TimeUnit::kYear;
    time_unit_map["yrs"] = TimeUnit::kYear;

```

[↑ Back to docs](date_part_impl_cpp_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
