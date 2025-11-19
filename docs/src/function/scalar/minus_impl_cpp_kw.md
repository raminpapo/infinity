# Keywords Index: minus_impl.cpp

**Source:** `src/function/scalar/minus_impl.cpp`
**Total Keywords:** 151

---


## A

### `ANY`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](minus_impl_cpp_docs.md)

### `AddFunction`

```
                              &ScalarFunction::UnaryFunctionWithFailure<TinyIntT, TinyIntT, MinusFunction>);
    function_set_ptr->AddFunction(minus_i...
```

[↑ Back to docs](minus_impl_cpp_docs.md)

### `AddFunctionSet`

```
    auto function_set_ptr = GetMinusFunctionSet();
    NewCatalog::AddFunctionSet(catalog_ptr, std::move(function_set_ptr));
}
```

[↑ Back to docs](minus_impl_cpp_docs.md)

### `All`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](minus_impl_cpp_docs.md)

### `Apache`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](minus_impl_cpp_docs.md)

### `AppendRegisterMinusFunction`

```

void AppendRegisterMinusFunction(NewCatalog *catalog_ptr) {
    auto function_set_ptr = GetMinusFunctionSet();
```

[↑ Back to docs](minus_impl_cpp_docs.md)

### `AppendToScalarFunctionSet`

```
    auto function_set_ptr = GetMinusFunctionSet();
    NewCatalog::AppendToScalarFunctionSet(catalog_ptr, std::move(function_set_ptr));
}
```

[↑ Back to docs](minus_impl_cpp_docs.md)

### `agreed`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](minus_impl_cpp_docs.md)

### `and`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](minus_impl_cpp_docs.md)

### `apache`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](minus_impl_cpp_docs.md)

### `applicable`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](minus_impl_cpp_docs.md)

### `auto`

```
    result = -value;
    if (const auto f = static_cast<float>(result); std::isinf(f) || std::isnan(f)) {
        return false;
```

[↑ Back to docs](minus_impl_cpp_docs.md)


## B

### `BASIS`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](minus_impl_cpp_docs.md)

### `BFloat16T`

```
template <>
inline bool MinusFunction::Run(BFloat16T value, BFloat16T &result) {
    result = -value;
```

[↑ Back to docs](minus_impl_cpp_docs.md)

### `BigIntT`

```
                               DataType(LogicalType::kBigInt),
                               &ScalarFunction::UnaryFunctionWithFailure<BigIntT, BigIn...
```

[↑ Back to docs](minus_impl_cpp_docs.md)

### `bool`

```
    template <typename TA, typename TB>
    static inline bool Run(TA value, TB &result) {
        if (value == std::numeric_limits<TA>::min())
```

[↑ Back to docs](minus_impl_cpp_docs.md)


## C

### `CONDITIONS`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](minus_impl_cpp_docs.md)

### `Copyright`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](minus_impl_cpp_docs.md)

### `case`

```
    switch (value.type) {
        case MixedValueType::kInteger: {
            auto int_value_ptr = (IntegerMixedType *)(&value);
```

[↑ Back to docs](minus_impl_cpp_docs.md)

### `catalog_ptr`

```

void RegisterMinusFunction(NewCatalog *catalog_ptr) {
    auto function_set_ptr = GetMinusFunctionSet();
```

[↑ Back to docs](minus_impl_cpp_docs.md)

### `compliance`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](minus_impl_cpp_docs.md)

### `const`

```
    result = -value;
    if (const auto f = static_cast<float>(result); std::isinf(f) || std::isnan(f)) {
        return false;
```

[↑ Back to docs](minus_impl_cpp_docs.md)

### `copy`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](minus_impl_cpp_docs.md)


## D

### `DataType`

```
    ScalarFunction minus_int8(func_name,
                              {DataType(LogicalType::kTinyInt)},
                              DataType(Logic...
```

[↑ Back to docs](minus_impl_cpp_docs.md)

### `DecimalT`

```
template <>
inline bool MinusFunction::Run(DecimalT, DecimalT &) {
    UnrecoverableError("Not implement: MinusFunction::Run");
```

[↑ Back to docs](minus_impl_cpp_docs.md)

### `DoubleT`

```
template <>
inline bool MinusFunction::Run(DoubleT value, DoubleT &result) {
    if (std::isinf(value) || std::isnan(value))
```

[↑ Back to docs](minus_impl_cpp_docs.md)

### `data_type`

```
import internal_types;
import data_type;

```

[↑ Back to docs](minus_impl_cpp_docs.md)

### `default`

```
        }
        default: {
            result.type = MixedValueType::kNull;
```

[↑ Back to docs](minus_impl_cpp_docs.md)

### `distributed`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](minus_impl_cpp_docs.md)


## E

### `either`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](minus_impl_cpp_docs.md)

### `except`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](minus_impl_cpp_docs.md)

### `express`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](minus_impl_cpp_docs.md)


## F

### `Float16T`

```
template <>
inline bool MinusFunction::Run(Float16T value, Float16T &result) {
    result = -value;
```

[↑ Back to docs](minus_impl_cpp_docs.md)

### `FloatMixedType`

```
        case MixedValueType::kFloat: {
            auto float_value_ptr = (FloatMixedType *)(&value);
            auto float_result_ptr = (FloatMixedT...
```

[↑ Back to docs](minus_impl_cpp_docs.md)

### `FloatT`

```
template <>
inline bool MinusFunction::Run(FloatT value, FloatT &result) {
    if (std::isinf(value) || std::isnan(value))
```

[↑ Back to docs](minus_impl_cpp_docs.md)

### `false`

```
        if (value == std::numeric_limits<TA>::min())
            return false;
        result = -value;
```

[↑ Back to docs](minus_impl_cpp_docs.md)

### `file`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](minus_impl_cpp_docs.md)

### `float`

```
    result = -value;
    if (const auto f = static_cast<float>(result); std::isinf(f) || std::isnan(f)) {
        return false;
```

[↑ Back to docs](minus_impl_cpp_docs.md)

### `float_result_ptr`

```
            auto float_value_ptr = (FloatMixedType *)(&value);
            auto float_result_ptr = (FloatMixedType *)(&result);
            float_resu...
```

[↑ Back to docs](minus_impl_cpp_docs.md)

### `float_value_ptr`

```
        case MixedValueType::kFloat: {
            auto float_value_ptr = (FloatMixedType *)(&value);
            auto float_result_ptr = (FloatMixedT...
```

[↑ Back to docs](minus_impl_cpp_docs.md)

### `for`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](minus_impl_cpp_docs.md)

### `func_name`

```
std::shared_ptr<ScalarFunctionSet> GetMinusFunctionSet() {
    std::string func_name = "-";

```

[↑ Back to docs](minus_impl_cpp_docs.md)

### `function_set_ptr`

```

    std::shared_ptr<ScalarFunctionSet> function_set_ptr = std::make_shared<ScalarFunctionSet>(func_name);

```

[↑ Back to docs](minus_impl_cpp_docs.md)


## G

### `GetMinusFunctionSet`

```

std::shared_ptr<ScalarFunctionSet> GetMinusFunctionSet() {
    std::string func_name = "-";
```

[↑ Back to docs](minus_impl_cpp_docs.md)

### `governing`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](minus_impl_cpp_docs.md)


## H

### `HugeIntT`

```
template <>
inline bool MinusFunction::Run(HugeIntT, HugeIntT &) {
    UnrecoverableError("Not implement: MinusFunction::Run");
```

[↑ Back to docs](minus_impl_cpp_docs.md)

### `https`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](minus_impl_cpp_docs.md)


## I

### `Inc`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](minus_impl_cpp_docs.md)

### `InfiniFlow`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](minus_impl_cpp_docs.md)

### `IntegerMixedType`

```
        case MixedValueType::kInteger: {
            auto int_value_ptr = (IntegerMixedType *)(&value);
            auto int_result_ptr = (IntegerMixe...
```

[↑ Back to docs](minus_impl_cpp_docs.md)

### `IntegerT`

```
                               DataType(LogicalType::kInteger),
                               &ScalarFunction::UnaryFunctionWithFailure<IntegerT, Int...
```

[↑ Back to docs](minus_impl_cpp_docs.md)

### `impl`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](minus_impl_cpp_docs.md)

### `implement`

```
inline bool MinusFunction::Run(HugeIntT, HugeIntT &) {
    UnrecoverableError("Not implement: MinusFunction::Run");
    return false;
```

[↑ Back to docs](minus_impl_cpp_docs.md)

### `implied`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](minus_impl_cpp_docs.md)

### `import`

```

import :minus;
import :new_catalog;
```

[↑ Back to docs](minus_impl_cpp_docs.md)

### `infinity`

```

module infinity_core:minus.impl;

```

[↑ Back to docs](minus_impl_cpp_docs.md)

### `infinity_core`

```

module infinity_core:minus.impl;

```

[↑ Back to docs](minus_impl_cpp_docs.md)

### `infinity_exception`

```
import :new_catalog;
import :infinity_exception;
import :scalar_function;
```

[↑ Back to docs](minus_impl_cpp_docs.md)

### `inline`

```
    template <typename TA, typename TB>
    static inline bool Run(TA value, TB &result) {
        if (value == std::numeric_limits<TA>::min())
```

[↑ Back to docs](minus_impl_cpp_docs.md)

### `int_result_ptr`

```
            auto int_value_ptr = (IntegerMixedType *)(&value);
            auto int_result_ptr = (IntegerMixedType *)(&result);
            int_result...
```

[↑ Back to docs](minus_impl_cpp_docs.md)

### `int_value_ptr`

```
        case MixedValueType::kInteger: {
            auto int_value_ptr = (IntegerMixedType *)(&value);
            auto int_result_ptr = (IntegerMixe...
```

[↑ Back to docs](minus_impl_cpp_docs.md)

### `internal_types`

```
import logical_type;
import internal_types;
import data_type;
```

[↑ Back to docs](minus_impl_cpp_docs.md)

### `isinf`

```
    result = -value;
    if (const auto f = static_cast<float>(result); std::isinf(f) || std::isnan(f)) {
        return false;
```

[↑ Back to docs](minus_impl_cpp_docs.md)

### `isnan`

```
    result = -value;
    if (const auto f = static_cast<float>(result); std::isinf(f) || std::isnan(f)) {
        return false;
```

[↑ Back to docs](minus_impl_cpp_docs.md)


## K

### `KIND`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](minus_impl_cpp_docs.md)


## L

### `LICENSE`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](minus_impl_cpp_docs.md)

### `License`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](minus_impl_cpp_docs.md)

### `Licensed`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](minus_impl_cpp_docs.md)

### `LogicalType`

```
    ScalarFunction minus_int8(func_name,
                              {DataType(LogicalType::kTinyInt)},
                              DataType(Logic...
```

[↑ Back to docs](minus_impl_cpp_docs.md)

### `language`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](minus_impl_cpp_docs.md)

### `law`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](minus_impl_cpp_docs.md)

### `licenses`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](minus_impl_cpp_docs.md)

### `limitations`

```
// See the License for the specific language governing permissions and
// limitations under the License.

```

[↑ Back to docs](minus_impl_cpp_docs.md)

### `logger`

```
import :scalar_function_set;
import :logger;

```

[↑ Back to docs](minus_impl_cpp_docs.md)

### `logical_type`

```

import logical_type;
import internal_types;
```

[↑ Back to docs](minus_impl_cpp_docs.md)


## M

### `Minus`

```

struct MinusFunction {
    template <typename TA, typename TB>
```

[↑ Back to docs](minus_impl_cpp_docs.md)

### `MinusFunction`

```

struct MinusFunction {
    template <typename TA, typename TB>
```

[↑ Back to docs](minus_impl_cpp_docs.md)

### `MixedT`

```
template <>
inline bool MinusFunction::Run(MixedT value, MixedT &result) {
    switch (value.type) {
```

[↑ Back to docs](minus_impl_cpp_docs.md)

### `MixedValueType`

```
    switch (value.type) {
        case MixedValueType::kInteger: {
            auto int_value_ptr = (IntegerMixedType *)(&value);
```

[↑ Back to docs](minus_impl_cpp_docs.md)

### `make_shared`

```

    std::shared_ptr<ScalarFunctionSet> function_set_ptr = std::make_shared<ScalarFunctionSet>(func_name);

```

[↑ Back to docs](minus_impl_cpp_docs.md)

### `may`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](minus_impl_cpp_docs.md)

### `min`

```

module infinity_core:minus.impl;

```

[↑ Back to docs](minus_impl_cpp_docs.md)

### `minus`

```

module infinity_core:minus.impl;

```

[↑ Back to docs](minus_impl_cpp_docs.md)

### `minus_bfloat16`

```

    ScalarFunction minus_bfloat16(func_name,
                                  {DataType(LogicalType::kBFloat16)},
```

[↑ Back to docs](minus_impl_cpp_docs.md)

### `minus_decimal`

```

    ScalarFunction minus_decimal(func_name,
                                 {DataType(LogicalType::kDecimal)},
```

[↑ Back to docs](minus_impl_cpp_docs.md)

### `minus_double`

```

    ScalarFunction minus_double(func_name,
                                {DataType(LogicalType::kDouble)},
```

[↑ Back to docs](minus_impl_cpp_docs.md)

### `minus_float`

```

    ScalarFunction minus_float16(func_name,
                                 {DataType(LogicalType::kFloat16)},
```

[↑ Back to docs](minus_impl_cpp_docs.md)

### `minus_float16`

```

    ScalarFunction minus_float16(func_name,
                                 {DataType(LogicalType::kFloat16)},
```

[↑ Back to docs](minus_impl_cpp_docs.md)

### `minus_int128`

```

    ScalarFunction minus_int128(func_name,
                                {DataType(LogicalType::kHugeInt)},
```

[↑ Back to docs](minus_impl_cpp_docs.md)

### `minus_int16`

```

    ScalarFunction minus_int16(func_name,
                               {DataType(LogicalType::kSmallInt)},
```

[↑ Back to docs](minus_impl_cpp_docs.md)

### `minus_int32`

```

    ScalarFunction minus_int32(func_name,
                               {DataType(LogicalType::kInteger)},
```

[↑ Back to docs](minus_impl_cpp_docs.md)

### `minus_int64`

```

    ScalarFunction minus_int64(func_name,
                               {DataType(LogicalType::kBigInt)},
```

[↑ Back to docs](minus_impl_cpp_docs.md)

### `minus_int8`

```
    // Minus operator
    ScalarFunction minus_int8(func_name,
                              {DataType(LogicalType::kTinyInt)},
```

[↑ Back to docs](minus_impl_cpp_docs.md)

### `minus_mixed`

```

    ScalarFunction minus_mixed(func_name,
                               {DataType(LogicalType::kMixed)},
```

[↑ Back to docs](minus_impl_cpp_docs.md)

### `module`

```

module infinity_core:minus.impl;

```

[↑ Back to docs](minus_impl_cpp_docs.md)

### `move`

```
    auto function_set_ptr = GetMinusFunctionSet();
    NewCatalog::AddFunctionSet(catalog_ptr, std::move(function_set_ptr));
}
```

[↑ Back to docs](minus_impl_cpp_docs.md)


## N

### `NewCatalog`

```

void RegisterMinusFunction(NewCatalog *catalog_ptr) {
    auto function_set_ptr = GetMinusFunctionSet();
```

[↑ Back to docs](minus_impl_cpp_docs.md)

### `Not`

```
inline bool MinusFunction::Run(HugeIntT, HugeIntT &) {
    UnrecoverableError("Not implement: MinusFunction::Run");
    return false;
```

[↑ Back to docs](minus_impl_cpp_docs.md)

### `namespace`

```

namespace infinity {

```

[↑ Back to docs](minus_impl_cpp_docs.md)

### `new_catalog`

```
import :minus;
import :new_catalog;
import :infinity_exception;
```

[↑ Back to docs](minus_impl_cpp_docs.md)

### `not`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](minus_impl_cpp_docs.md)

### `numeric_limits`

```
    static inline bool Run(TA value, TB &result) {
        if (value == std::numeric_limits<TA>::min())
            return false;
```

[↑ Back to docs](minus_impl_cpp_docs.md)


## O

### `obtain`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](minus_impl_cpp_docs.md)

### `operator`

```

    // Minus operator
    ScalarFunction minus_int8(func_name,
```

[↑ Back to docs](minus_impl_cpp_docs.md)

### `org`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](minus_impl_cpp_docs.md)


## P

### `permissions`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](minus_impl_cpp_docs.md)


## R

### `RegisterMinusFunction`

```

void RegisterMinusFunction(NewCatalog *catalog_ptr) {
    auto function_set_ptr = GetMinusFunctionSet();
```

[↑ Back to docs](minus_impl_cpp_docs.md)

### `Run`

```
    template <typename TA, typename TB>
    static inline bool Run(TA value, TB &result) {
        if (value == std::numeric_limits<TA>::min())
```

[↑ Back to docs](minus_impl_cpp_docs.md)

### `required`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](minus_impl_cpp_docs.md)

### `reserved`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](minus_impl_cpp_docs.md)

### `result`

```
    template <typename TA, typename TB>
    static inline bool Run(TA value, TB &result) {
        if (value == std::numeric_limits<TA>::min())
```

[↑ Back to docs](minus_impl_cpp_docs.md)

### `return`

```
        if (value == std::numeric_limits<TA>::min())
            return false;
        result = -value;
```

[↑ Back to docs](minus_impl_cpp_docs.md)

### `rights`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](minus_impl_cpp_docs.md)


## S

### `ScalarFunction`

```

std::shared_ptr<ScalarFunctionSet> GetMinusFunctionSet() {
    std::string func_name = "-";
```

[↑ Back to docs](minus_impl_cpp_docs.md)

### `ScalarFunctionSet`

```

std::shared_ptr<ScalarFunctionSet> GetMinusFunctionSet() {
    std::string func_name = "-";
```

[↑ Back to docs](minus_impl_cpp_docs.md)

### `See`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](minus_impl_cpp_docs.md)

### `SmallIntT`

```
                               DataType(LogicalType::kSmallInt),
                               &ScalarFunction::UnaryFunctionWithFailure<SmallIntT, S...
```

[↑ Back to docs](minus_impl_cpp_docs.md)

### `scalar_function`

```
import :infinity_exception;
import :scalar_function;
import :scalar_function_set;
```

[↑ Back to docs](minus_impl_cpp_docs.md)

### `scalar_function_set`

```
import :scalar_function;
import :scalar_function_set;
import :logger;
```

[↑ Back to docs](minus_impl_cpp_docs.md)

### `shared_ptr`

```

std::shared_ptr<ScalarFunctionSet> GetMinusFunctionSet() {
    std::string func_name = "-";
```

[↑ Back to docs](minus_impl_cpp_docs.md)

### `software`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](minus_impl_cpp_docs.md)

### `specific`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](minus_impl_cpp_docs.md)

### `static`

```
    template <typename TA, typename TB>
    static inline bool Run(TA value, TB &result) {
        if (value == std::numeric_limits<TA>::min())
```

[↑ Back to docs](minus_impl_cpp_docs.md)

### `static_cast`

```
    result = -value;
    if (const auto f = static_cast<float>(result); std::isinf(f) || std::isnan(f)) {
        return false;
```

[↑ Back to docs](minus_impl_cpp_docs.md)

### `std`

```
    static inline bool Run(TA value, TB &result) {
        if (value == std::numeric_limits<TA>::min())
            return false;
```

[↑ Back to docs](minus_impl_cpp_docs.md)

### `string`

```
std::shared_ptr<ScalarFunctionSet> GetMinusFunctionSet() {
    std::string func_name = "-";

```

[↑ Back to docs](minus_impl_cpp_docs.md)

### `struct`

```

struct MinusFunction {
    template <typename TA, typename TB>
```

[↑ Back to docs](minus_impl_cpp_docs.md)

### `switch`

```
inline bool MinusFunction::Run(MixedT value, MixedT &result) {
    switch (value.type) {
        case MixedValueType::kInteger: {
```

[↑ Back to docs](minus_impl_cpp_docs.md)


## T

### `TinyIntT`

```
                              DataType(LogicalType::kTinyInt),
                              &ScalarFunction::UnaryFunctionWithFailure<TinyIntT, TinyI...
```

[↑ Back to docs](minus_impl_cpp_docs.md)

### `template`

```
struct MinusFunction {
    template <typename TA, typename TB>
    static inline bool Run(TA value, TB &result) {
```

[↑ Back to docs](minus_impl_cpp_docs.md)

### `the`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](minus_impl_cpp_docs.md)

### `third_party`

```

import third_party;

```

[↑ Back to docs](minus_impl_cpp_docs.md)

### `this`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](minus_impl_cpp_docs.md)

### `true`

```
        result = -value;
        return true;
    }
```

[↑ Back to docs](minus_impl_cpp_docs.md)

### `type`

```

import logical_type;
import internal_types;
```

[↑ Back to docs](minus_impl_cpp_docs.md)

### `typename`

```
struct MinusFunction {
    template <typename TA, typename TB>
    static inline bool Run(TA value, TB &result) {
```

[↑ Back to docs](minus_impl_cpp_docs.md)


## U

### `UnaryFunctionWithFailure`

```
                              DataType(LogicalType::kTinyInt),
                              &ScalarFunction::UnaryFunctionWithFailure<TinyIntT, TinyI...
```

[↑ Back to docs](minus_impl_cpp_docs.md)

### `Unless`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](minus_impl_cpp_docs.md)

### `UnrecoverableError`

```
inline bool MinusFunction::Run(HugeIntT, HugeIntT &) {
    UnrecoverableError("Not implement: MinusFunction::Run");
    return false;
```

[↑ Back to docs](minus_impl_cpp_docs.md)

### `under`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](minus_impl_cpp_docs.md)

### `use`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](minus_impl_cpp_docs.md)


## V

### `Version`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](minus_impl_cpp_docs.md)

### `value`

```
    template <typename TA, typename TB>
    static inline bool Run(TA value, TB &result) {
        if (value == std::numeric_limits<TA>::min())
```

[↑ Back to docs](minus_impl_cpp_docs.md)

### `void`

```

void RegisterMinusFunction(NewCatalog *catalog_ptr) {
    auto function_set_ptr = GetMinusFunctionSet();
```

[↑ Back to docs](minus_impl_cpp_docs.md)


## W

### `WARRANTIES`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](minus_impl_cpp_docs.md)

### `WITHOUT`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](minus_impl_cpp_docs.md)

### `with`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](minus_impl_cpp_docs.md)

### `writing`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](minus_impl_cpp_docs.md)

### `www`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](minus_impl_cpp_docs.md)


## Y

### `You`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](minus_impl_cpp_docs.md)

### `you`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](minus_impl_cpp_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
