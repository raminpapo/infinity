# Keywords Index: current_timestamp_impl.cpp

**Source:** `src/function/scalar/current_timestamp_impl.cpp`
**Total Keywords:** 128

---


## A

### `ANY`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](current_timestamp_impl_cpp_docs.md)

### `AddFunction`

```
                                              &ScalarFunction::NullaryFunction<TimestampT, CurrentTimestampFunction>);
    function_set_ptr->AddFuncti...
```

[↑ Back to docs](current_timestamp_impl_cpp_docs.md)

### `AddFunctionSet`

```

    NewCatalog::AddFunctionSet(catalog_ptr, function_set_ptr);
}
```

[↑ Back to docs](current_timestamp_impl_cpp_docs.md)

### `All`

```
// Copyright(C) 2025 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](current_timestamp_impl_cpp_docs.md)

### `Apache`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](current_timestamp_impl_cpp_docs.md)

### `agreed`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](current_timestamp_impl_cpp_docs.md)

### `and`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](current_timestamp_impl_cpp_docs.md)

### `apache`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](current_timestamp_impl_cpp_docs.md)

### `applicable`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](current_timestamp_impl_cpp_docs.md)

### `auto`

```
    Config *config = infinityContext.config();
    auto now = system_clock::now() + config->hour_offset_;
    auto sys_days = std::chrono::floor<std::...
```

[↑ Back to docs](current_timestamp_impl_cpp_docs.md)


## B

### `BASIS`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](current_timestamp_impl_cpp_docs.md)


## C

### `CONDITIONS`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](current_timestamp_impl_cpp_docs.md)

### `Config`

```
    InfinityContext &infinityContext = InfinityContext::instance();
    Config *config = infinityContext.config();
    auto now = system_clock::now() ...
```

[↑ Back to docs](current_timestamp_impl_cpp_docs.md)

### `Copyright`

```
// Copyright(C) 2025 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](current_timestamp_impl_cpp_docs.md)

### `CurrentTimestampFunction`

```
using namespace std::chrono;
struct CurrentTimestampFunction {
    template <typename TB>
```

[↑ Back to docs](current_timestamp_impl_cpp_docs.md)

### `catalog_ptr`

```

void RegisterCurrentTimestampFunction(NewCatalog *catalog_ptr) {
    std::string func_name = "current_timestamp";
```

[↑ Back to docs](current_timestamp_impl_cpp_docs.md)

### `chrono`

```
namespace infinity {
using namespace std::chrono;
struct CurrentTimestampFunction {
```

[↑ Back to docs](current_timestamp_impl_cpp_docs.md)

### `column_vector`

```
import :scalar_function_set;
import :column_vector;
import :query_context;
```

[↑ Back to docs](current_timestamp_impl_cpp_docs.md)

### `compliance`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](current_timestamp_impl_cpp_docs.md)

### `config`

```
import :current_timestamp;
import :config;
import :new_catalog;
```

[↑ Back to docs](current_timestamp_impl_cpp_docs.md)

### `copy`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](current_timestamp_impl_cpp_docs.md)

### `count`

```
    auto seconds_per_day = 24 * 60 * 60;
    result.time.value = static_cast<i32>(sys_secs.time_since_epoch().count() - (seconds_per_day * sys_days.ti...
```

[↑ Back to docs](current_timestamp_impl_cpp_docs.md)

### `current_timestamp`

```

module infinity_core:current_timestamp.impl;

```

[↑ Back to docs](current_timestamp_impl_cpp_docs.md)

### `current_timestamp_function`

```

    ScalarFunction current_timestamp_function(func_name,
                                              {},
```

[↑ Back to docs](current_timestamp_impl_cpp_docs.md)


## D

### `DataType`

```
                                              {},
                                              DataType(LogicalType::kTimestamp),
                   ...
```

[↑ Back to docs](current_timestamp_impl_cpp_docs.md)

### `data_type`

```
import internal_types;
import data_type;
import logical_type;
```

[↑ Back to docs](current_timestamp_impl_cpp_docs.md)

### `date`

```
    result.time.value = static_cast<i32>(sys_secs.time_since_epoch().count() - (seconds_per_day * sys_days.time_since_epoch().count()));
    result.da...
```

[↑ Back to docs](current_timestamp_impl_cpp_docs.md)

### `days`

```
    auto now = system_clock::now() + config->hour_offset_;
    auto sys_days = std::chrono::floor<std::chrono::days>(now);
    auto sys_secs = std::ch...
```

[↑ Back to docs](current_timestamp_impl_cpp_docs.md)

### `distributed`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](current_timestamp_impl_cpp_docs.md)


## E

### `either`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](current_timestamp_impl_cpp_docs.md)

### `except`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](current_timestamp_impl_cpp_docs.md)

### `express`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](current_timestamp_impl_cpp_docs.md)


## F

### `file`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](current_timestamp_impl_cpp_docs.md)

### `floor`

```
    auto now = system_clock::now() + config->hour_offset_;
    auto sys_days = std::chrono::floor<std::chrono::days>(now);
    auto sys_secs = std::ch...
```

[↑ Back to docs](current_timestamp_impl_cpp_docs.md)

### `for`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](current_timestamp_impl_cpp_docs.md)

### `func_name`

```
void RegisterCurrentTimestampFunction(NewCatalog *catalog_ptr) {
    std::string func_name = "current_timestamp";

```

[↑ Back to docs](current_timestamp_impl_cpp_docs.md)

### `function_set_ptr`

```

    std::shared_ptr<ScalarFunctionSet> function_set_ptr = std::make_shared<ScalarFunctionSet>(func_name);

```

[↑ Back to docs](current_timestamp_impl_cpp_docs.md)


## G

### `governing`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](current_timestamp_impl_cpp_docs.md)


## H

### `hour_offset_`

```
    Config *config = infinityContext.config();
    auto now = system_clock::now() + config->hour_offset_;
    auto sys_days = std::chrono::floor<std::...
```

[↑ Back to docs](current_timestamp_impl_cpp_docs.md)

### `https`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](current_timestamp_impl_cpp_docs.md)


## I

### `Inc`

```
// Copyright(C) 2025 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](current_timestamp_impl_cpp_docs.md)

### `InfiniFlow`

```
// Copyright(C) 2025 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](current_timestamp_impl_cpp_docs.md)

### `InfinityContext`

```
inline void CurrentTimestampFunction::Run(TimestampT &result) {
    InfinityContext &infinityContext = InfinityContext::instance();
    Config *config...
```

[↑ Back to docs](current_timestamp_impl_cpp_docs.md)

### `i32`

```
    auto seconds_per_day = 24 * 60 * 60;
    result.time.value = static_cast<i32>(sys_secs.time_since_epoch().count() - (seconds_per_day * sys_days.ti...
```

[↑ Back to docs](current_timestamp_impl_cpp_docs.md)

### `impl`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](current_timestamp_impl_cpp_docs.md)

### `implemented`

```
    static inline void Run(TB &result) {
        Status status = Status::NotSupport("Not implemented");
        RecoverableError(status);
```

[↑ Back to docs](current_timestamp_impl_cpp_docs.md)

### `implied`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](current_timestamp_impl_cpp_docs.md)

### `import`

```

import :current_timestamp;
import :config;
```

[↑ Back to docs](current_timestamp_impl_cpp_docs.md)

### `infinity`

```

module infinity_core:current_timestamp.impl;

```

[↑ Back to docs](current_timestamp_impl_cpp_docs.md)

### `infinity_context`

```
import :status;
import :infinity_context;
import :infinity_exception;
```

[↑ Back to docs](current_timestamp_impl_cpp_docs.md)

### `infinity_core`

```

module infinity_core:current_timestamp.impl;

```

[↑ Back to docs](current_timestamp_impl_cpp_docs.md)

### `infinity_exception`

```
import :infinity_context;
import :infinity_exception;
import :scalar_function;
```

[↑ Back to docs](current_timestamp_impl_cpp_docs.md)

### `inline`

```
    template <typename TB>
    static inline void Run(TB &result) {
        Status status = Status::NotSupport("Not implemented");
```

[↑ Back to docs](current_timestamp_impl_cpp_docs.md)

### `instance`

```
inline void CurrentTimestampFunction::Run(TimestampT &result) {
    InfinityContext &infinityContext = InfinityContext::instance();
    Config *config...
```

[↑ Back to docs](current_timestamp_impl_cpp_docs.md)

### `internal_types`

```

import internal_types;
import data_type;
```

[↑ Back to docs](current_timestamp_impl_cpp_docs.md)


## K

### `KIND`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](current_timestamp_impl_cpp_docs.md)


## L

### `LICENSE`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](current_timestamp_impl_cpp_docs.md)

### `License`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](current_timestamp_impl_cpp_docs.md)

### `Licensed`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](current_timestamp_impl_cpp_docs.md)

### `LogicalType`

```
                                              {},
                                              DataType(LogicalType::kTimestamp),
                   ...
```

[↑ Back to docs](current_timestamp_impl_cpp_docs.md)

### `language`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](current_timestamp_impl_cpp_docs.md)

### `law`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](current_timestamp_impl_cpp_docs.md)

### `licenses`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](current_timestamp_impl_cpp_docs.md)

### `limitations`

```
// See the License for the specific language governing permissions and
// limitations under the License.

```

[↑ Back to docs](current_timestamp_impl_cpp_docs.md)

### `logical_type`

```
import data_type;
import logical_type;

```

[↑ Back to docs](current_timestamp_impl_cpp_docs.md)


## M

### `make_shared`

```

    std::shared_ptr<ScalarFunctionSet> function_set_ptr = std::make_shared<ScalarFunctionSet>(func_name);

```

[↑ Back to docs](current_timestamp_impl_cpp_docs.md)

### `may`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](current_timestamp_impl_cpp_docs.md)

### `module`

```

module infinity_core:current_timestamp.impl;

```

[↑ Back to docs](current_timestamp_impl_cpp_docs.md)


## N

### `NewCatalog`

```

void RegisterCurrentTimestampFunction(NewCatalog *catalog_ptr) {
    std::string func_name = "current_timestamp";
```

[↑ Back to docs](current_timestamp_impl_cpp_docs.md)

### `Not`

```
    static inline void Run(TB &result) {
        Status status = Status::NotSupport("Not implemented");
        RecoverableError(status);
```

[↑ Back to docs](current_timestamp_impl_cpp_docs.md)

### `NotSupport`

```
    static inline void Run(TB &result) {
        Status status = Status::NotSupport("Not implemented");
        RecoverableError(status);
```

[↑ Back to docs](current_timestamp_impl_cpp_docs.md)

### `NullaryFunction`

```
                                              DataType(LogicalType::kTimestamp),
                                              &ScalarFunction::Nullar...
```

[↑ Back to docs](current_timestamp_impl_cpp_docs.md)

### `namespace`

```

namespace infinity {
using namespace std::chrono;
```

[↑ Back to docs](current_timestamp_impl_cpp_docs.md)

### `new_catalog`

```
import :config;
import :new_catalog;
import :status;
```

[↑ Back to docs](current_timestamp_impl_cpp_docs.md)

### `not`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](current_timestamp_impl_cpp_docs.md)

### `now`

```
    Config *config = infinityContext.config();
    auto now = system_clock::now() + config->hour_offset_;
    auto sys_days = std::chrono::floor<std::...
```

[↑ Back to docs](current_timestamp_impl_cpp_docs.md)


## O

### `obtain`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](current_timestamp_impl_cpp_docs.md)

### `org`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](current_timestamp_impl_cpp_docs.md)


## P

### `permissions`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](current_timestamp_impl_cpp_docs.md)


## Q

### `query_context`

```
import :column_vector;
import :query_context;

```

[↑ Back to docs](current_timestamp_impl_cpp_docs.md)


## R

### `RecoverableError`

```
        Status status = Status::NotSupport("Not implemented");
        RecoverableError(status);
    }
```

[↑ Back to docs](current_timestamp_impl_cpp_docs.md)

### `RegisterCurrentTimestampFunction`

```

void RegisterCurrentTimestampFunction(NewCatalog *catalog_ptr) {
    std::string func_name = "current_timestamp";
```

[↑ Back to docs](current_timestamp_impl_cpp_docs.md)

### `Run`

```
    template <typename TB>
    static inline void Run(TB &result) {
        Status status = Status::NotSupport("Not implemented");
```

[↑ Back to docs](current_timestamp_impl_cpp_docs.md)

### `required`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](current_timestamp_impl_cpp_docs.md)

### `reserved`

```
// Copyright(C) 2025 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](current_timestamp_impl_cpp_docs.md)

### `result`

```
    template <typename TB>
    static inline void Run(TB &result) {
        Status status = Status::NotSupport("Not implemented");
```

[↑ Back to docs](current_timestamp_impl_cpp_docs.md)

### `rights`

```
// Copyright(C) 2025 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](current_timestamp_impl_cpp_docs.md)


## S

### `ScalarFunction`

```

    std::shared_ptr<ScalarFunctionSet> function_set_ptr = std::make_shared<ScalarFunctionSet>(func_name);

```

[↑ Back to docs](current_timestamp_impl_cpp_docs.md)

### `ScalarFunctionSet`

```

    std::shared_ptr<ScalarFunctionSet> function_set_ptr = std::make_shared<ScalarFunctionSet>(func_name);

```

[↑ Back to docs](current_timestamp_impl_cpp_docs.md)

### `See`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](current_timestamp_impl_cpp_docs.md)

### `Status`

```
    static inline void Run(TB &result) {
        Status status = Status::NotSupport("Not implemented");
        RecoverableError(status);
```

[↑ Back to docs](current_timestamp_impl_cpp_docs.md)

### `scalar_function`

```
import :infinity_exception;
import :scalar_function;
import :scalar_function_set;
```

[↑ Back to docs](current_timestamp_impl_cpp_docs.md)

### `scalar_function_set`

```
import :scalar_function;
import :scalar_function_set;
import :column_vector;
```

[↑ Back to docs](current_timestamp_impl_cpp_docs.md)

### `seconds`

```
    auto sys_days = std::chrono::floor<std::chrono::days>(now);
    auto sys_secs = std::chrono::floor<std::chrono::seconds>(now);
    auto seconds_pe...
```

[↑ Back to docs](current_timestamp_impl_cpp_docs.md)

### `seconds_per_day`

```
    auto sys_secs = std::chrono::floor<std::chrono::seconds>(now);
    auto seconds_per_day = 24 * 60 * 60;
    result.time.value = static_cast<i32>(s...
```

[↑ Back to docs](current_timestamp_impl_cpp_docs.md)

### `shared_ptr`

```

    std::shared_ptr<ScalarFunctionSet> function_set_ptr = std::make_shared<ScalarFunctionSet>(func_name);

```

[↑ Back to docs](current_timestamp_impl_cpp_docs.md)

### `software`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](current_timestamp_impl_cpp_docs.md)

### `specific`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](current_timestamp_impl_cpp_docs.md)

### `static`

```
    template <typename TB>
    static inline void Run(TB &result) {
        Status status = Status::NotSupport("Not implemented");
```

[↑ Back to docs](current_timestamp_impl_cpp_docs.md)

### `static_cast`

```
    auto seconds_per_day = 24 * 60 * 60;
    result.time.value = static_cast<i32>(sys_secs.time_since_epoch().count() - (seconds_per_day * sys_days.ti...
```

[↑ Back to docs](current_timestamp_impl_cpp_docs.md)

### `status`

```
import :new_catalog;
import :status;
import :infinity_context;
```

[↑ Back to docs](current_timestamp_impl_cpp_docs.md)

### `std`

```

import std;

```

[↑ Back to docs](current_timestamp_impl_cpp_docs.md)

### `string`

```
void RegisterCurrentTimestampFunction(NewCatalog *catalog_ptr) {
    std::string func_name = "current_timestamp";

```

[↑ Back to docs](current_timestamp_impl_cpp_docs.md)

### `struct`

```
using namespace std::chrono;
struct CurrentTimestampFunction {
    template <typename TB>
```

[↑ Back to docs](current_timestamp_impl_cpp_docs.md)

### `sys_days`

```
    auto now = system_clock::now() + config->hour_offset_;
    auto sys_days = std::chrono::floor<std::chrono::days>(now);
    auto sys_secs = std::ch...
```

[↑ Back to docs](current_timestamp_impl_cpp_docs.md)

### `sys_secs`

```
    auto sys_days = std::chrono::floor<std::chrono::days>(now);
    auto sys_secs = std::chrono::floor<std::chrono::seconds>(now);
    auto seconds_pe...
```

[↑ Back to docs](current_timestamp_impl_cpp_docs.md)

### `system_clock`

```
    Config *config = infinityContext.config();
    auto now = system_clock::now() + config->hour_offset_;
    auto sys_days = std::chrono::floor<std::...
```

[↑ Back to docs](current_timestamp_impl_cpp_docs.md)


## T

### `TimestampT`

```
template <>
inline void CurrentTimestampFunction::Run(TimestampT &result) {
    InfinityContext &infinityContext = InfinityContext::instance();
```

[↑ Back to docs](current_timestamp_impl_cpp_docs.md)

### `template`

```
struct CurrentTimestampFunction {
    template <typename TB>
    static inline void Run(TB &result) {
```

[↑ Back to docs](current_timestamp_impl_cpp_docs.md)

### `the`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](current_timestamp_impl_cpp_docs.md)

### `this`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](current_timestamp_impl_cpp_docs.md)

### `time`

```

module infinity_core:current_timestamp.impl;

```

[↑ Back to docs](current_timestamp_impl_cpp_docs.md)

### `time_since_epoch`

```
    auto seconds_per_day = 24 * 60 * 60;
    result.time.value = static_cast<i32>(sys_secs.time_since_epoch().count() - (seconds_per_day * sys_days.ti...
```

[↑ Back to docs](current_timestamp_impl_cpp_docs.md)

### `typename`

```
struct CurrentTimestampFunction {
    template <typename TB>
    static inline void Run(TB &result) {
```

[↑ Back to docs](current_timestamp_impl_cpp_docs.md)


## U

### `Unless`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](current_timestamp_impl_cpp_docs.md)

### `under`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](current_timestamp_impl_cpp_docs.md)

### `use`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](current_timestamp_impl_cpp_docs.md)

### `using`

```
namespace infinity {
using namespace std::chrono;
struct CurrentTimestampFunction {
```

[↑ Back to docs](current_timestamp_impl_cpp_docs.md)


## V

### `Version`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](current_timestamp_impl_cpp_docs.md)

### `value`

```
    auto seconds_per_day = 24 * 60 * 60;
    result.time.value = static_cast<i32>(sys_secs.time_since_epoch().count() - (seconds_per_day * sys_days.ti...
```

[↑ Back to docs](current_timestamp_impl_cpp_docs.md)

### `void`

```
    template <typename TB>
    static inline void Run(TB &result) {
        Status status = Status::NotSupport("Not implemented");
```

[↑ Back to docs](current_timestamp_impl_cpp_docs.md)


## W

### `WARRANTIES`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](current_timestamp_impl_cpp_docs.md)

### `WITHOUT`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](current_timestamp_impl_cpp_docs.md)

### `with`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](current_timestamp_impl_cpp_docs.md)

### `writing`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](current_timestamp_impl_cpp_docs.md)

### `www`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](current_timestamp_impl_cpp_docs.md)


## Y

### `You`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](current_timestamp_impl_cpp_docs.md)

### `you`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](current_timestamp_impl_cpp_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
