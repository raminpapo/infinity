# Keywords Index: substring_impl.cpp

**Source:** `src/function/scalar/substring_impl.cpp`
**Total Keywords:** 135

---


## A

### `ANY`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](substring_impl_cpp_docs.md)

### `AddFunction`

```
                                  &ScalarFunction::TernaryFunctionVarlenToVarlenWithFailure<VarcharT, BigIntT, BigIntT, VarcharT, SubstrFunction>);
  ...
```

[↑ Back to docs](substring_impl_cpp_docs.md)

### `AddFunctionSet`

```

    NewCatalog::AddFunctionSet(catalog_ptr, function_set_ptr);
}
```

[↑ Back to docs](substring_impl_cpp_docs.md)

### `All`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](substring_impl_cpp_docs.md)

### `Apache`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](substring_impl_cpp_docs.md)

### `AppendVarcharInner`

```
        std::span<const char> substr_span = std::span<const char>(first_v.data(), 0);
        result_ptr->AppendVarcharInner(substr_span, result);
   ...
```

[↑ Back to docs](substring_impl_cpp_docs.md)

### `agreed`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](substring_impl_cpp_docs.md)

### `and`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](substring_impl_cpp_docs.md)

### `apache`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](substring_impl_cpp_docs.md)

### `applicable`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](substring_impl_cpp_docs.md)


## B

### `BASIS`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](substring_impl_cpp_docs.md)

### `BigIntT`

```
inline bool
SubstrFunction::Run(VarcharT &first, BigIntT &second, BigIntT &third, VarcharT &result, ColumnVector *first_ptr, ColumnVector *result_ptr)...
```

[↑ Back to docs](substring_impl_cpp_docs.md)

### `bool`

```
    template <typename TA, typename TB, typename TC, typename TD>
    static inline bool Run(TA &first, TB &second, TC &third, TD &result, ColumnVecto...
```

[↑ Back to docs](substring_impl_cpp_docs.md)


## C

### `CONDITIONS`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](substring_impl_cpp_docs.md)

### `ColumnVector`

```
    template <typename TA, typename TB, typename TC, typename TD>
    static inline bool Run(TA &first, TB &second, TC &third, TD &result, ColumnVecto...
```

[↑ Back to docs](substring_impl_cpp_docs.md)

### `Construct`

```
    if (third == 0) {
        // Construct empty varchar value;
        std::span<const char> substr_span = std::span<const char>(first_v.data(), 0);
```

[↑ Back to docs](substring_impl_cpp_docs.md)

### `Copyright`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](substring_impl_cpp_docs.md)

### `catalog_ptr`

```

void RegisterSubstringFunction(NewCatalog *catalog_ptr) {
    std::string func_name = "substring";
```

[↑ Back to docs](substring_impl_cpp_docs.md)

### `char`

```
inline bool
SubstrFunction::Run(VarcharT &first, BigIntT &second, BigIntT &third, VarcharT &result, ColumnVector *first_ptr, ColumnVector *result_ptr)...
```

[↑ Back to docs](substring_impl_cpp_docs.md)

### `column_vector`

```
import :scalar_function_set;
import :column_vector;

```

[↑ Back to docs](substring_impl_cpp_docs.md)

### `compliance`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](substring_impl_cpp_docs.md)

### `const`

```

    std::span<const char> first_v = first_ptr->GetVarcharInner(first);
    if (third == 0) {
```

[↑ Back to docs](substring_impl_cpp_docs.md)

### `copy`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](substring_impl_cpp_docs.md)

### `currently`

```
    if (second < 0) {
        UnrecoverableError(fmt::format("substring start offset should >= 0, currently it is {}", second));
    }
```

[↑ Back to docs](substring_impl_cpp_docs.md)


## D

### `DataType`

```
    ScalarFunction varchar_substr(func_name,
                                  {DataType(LogicalType::kVarchar), DataType(LogicalType::kBigInt), DataT...
```

[↑ Back to docs](substring_impl_cpp_docs.md)

### `data`

```
import internal_types;
import data_type;
import logical_type;
```

[↑ Back to docs](substring_impl_cpp_docs.md)

### `data_type`

```
import internal_types;
import data_type;
import logical_type;
```

[↑ Back to docs](substring_impl_cpp_docs.md)

### `distributed`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](substring_impl_cpp_docs.md)


## E

### `either`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](substring_impl_cpp_docs.md)

### `else`

```
        end_offset = source_len;
    } else {
        end_offset = start_offset + third;
```

[↑ Back to docs](substring_impl_cpp_docs.md)

### `empty`

```
    if (third == 0) {
        // Construct empty varchar value;
        std::span<const char> substr_span = std::span<const char>(first_v.data(), 0);
```

[↑ Back to docs](substring_impl_cpp_docs.md)

### `end_offset`

```
    size_t start_offset = second;
    size_t end_offset = 0;
    if (start_offset + third >= source_len) {
```

[↑ Back to docs](substring_impl_cpp_docs.md)

### `except`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](substring_impl_cpp_docs.md)

### `express`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](substring_impl_cpp_docs.md)


## F

### `file`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](substring_impl_cpp_docs.md)

### `first`

```
    template <typename TA, typename TB, typename TC, typename TD>
    static inline bool Run(TA &first, TB &second, TC &third, TD &result, ColumnVecto...
```

[↑ Back to docs](substring_impl_cpp_docs.md)

### `first_ptr`

```
    template <typename TA, typename TB, typename TC, typename TD>
    static inline bool Run(TA &first, TB &second, TC &third, TD &result, ColumnVecto...
```

[↑ Back to docs](substring_impl_cpp_docs.md)

### `first_v`

```

    std::span<const char> first_v = first_ptr->GetVarcharInner(first);
    if (third == 0) {
```

[↑ Back to docs](substring_impl_cpp_docs.md)

### `fmt`

```
    if (second < 0) {
        UnrecoverableError(fmt::format("substring start offset should >= 0, currently it is {}", second));
    }
```

[↑ Back to docs](substring_impl_cpp_docs.md)

### `for`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](substring_impl_cpp_docs.md)

### `format`

```
    if (second < 0) {
        UnrecoverableError(fmt::format("substring start offset should >= 0, currently it is {}", second));
    }
```

[↑ Back to docs](substring_impl_cpp_docs.md)

### `func_name`

```
void RegisterSubstringFunction(NewCatalog *catalog_ptr) {
    std::string func_name = "substring";

```

[↑ Back to docs](substring_impl_cpp_docs.md)

### `function_set_ptr`

```

    std::shared_ptr<ScalarFunctionSet> function_set_ptr = std::make_shared<ScalarFunctionSet>(func_name);

```

[↑ Back to docs](substring_impl_cpp_docs.md)


## G

### `GetVarcharInner`

```

    std::span<const char> first_v = first_ptr->GetVarcharInner(first);
    if (third == 0) {
```

[↑ Back to docs](substring_impl_cpp_docs.md)

### `governing`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](substring_impl_cpp_docs.md)


## H

### `https`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](substring_impl_cpp_docs.md)


## I

### `Inc`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](substring_impl_cpp_docs.md)

### `InfiniFlow`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](substring_impl_cpp_docs.md)

### `impl`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](substring_impl_cpp_docs.md)

### `implement`

```
    static inline bool Run(TA &first, TB &second, TC &third, TD &result, ColumnVector *first_ptr, ColumnVector *result_ptr) {
        UnrecoverableErr...
```

[↑ Back to docs](substring_impl_cpp_docs.md)

### `implied`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](substring_impl_cpp_docs.md)

### `import`

```

import :substring;
import :new_catalog;
```

[↑ Back to docs](substring_impl_cpp_docs.md)

### `infinity`

```

module infinity_core:substring.impl;

```

[↑ Back to docs](substring_impl_cpp_docs.md)

### `infinity_core`

```

module infinity_core:substring.impl;

```

[↑ Back to docs](substring_impl_cpp_docs.md)

### `infinity_exception`

```
import :new_catalog;
import :infinity_exception;
import :scalar_function;
```

[↑ Back to docs](substring_impl_cpp_docs.md)

### `inline`

```
    template <typename TA, typename TB, typename TC, typename TD>
    static inline bool Run(TA &first, TB &second, TC &third, TD &result, ColumnVecto...
```

[↑ Back to docs](substring_impl_cpp_docs.md)

### `internal_types`

```

import internal_types;
import data_type;
```

[↑ Back to docs](substring_impl_cpp_docs.md)


## K

### `KIND`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](substring_impl_cpp_docs.md)


## L

### `LICENSE`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](substring_impl_cpp_docs.md)

### `License`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](substring_impl_cpp_docs.md)

### `Licensed`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](substring_impl_cpp_docs.md)

### `LogicalType`

```
    ScalarFunction varchar_substr(func_name,
                                  {DataType(LogicalType::kVarchar), DataType(LogicalType::kBigInt), DataT...
```

[↑ Back to docs](substring_impl_cpp_docs.md)

### `language`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](substring_impl_cpp_docs.md)

### `law`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](substring_impl_cpp_docs.md)

### `length`

```
    if (third < 0) {
        UnrecoverableError(fmt::format("substring length should >= 0, currently it is {}", second));
    }
```

[↑ Back to docs](substring_impl_cpp_docs.md)

### `licenses`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](substring_impl_cpp_docs.md)

### `limitations`

```
// See the License for the specific language governing permissions and
// limitations under the License.

```

[↑ Back to docs](substring_impl_cpp_docs.md)

### `logical_type`

```
import data_type;
import logical_type;

```

[↑ Back to docs](substring_impl_cpp_docs.md)


## M

### `make_shared`

```

    std::shared_ptr<ScalarFunctionSet> function_set_ptr = std::make_shared<ScalarFunctionSet>(func_name);

```

[↑ Back to docs](substring_impl_cpp_docs.md)

### `may`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](substring_impl_cpp_docs.md)

### `module`

```

module infinity_core:substring.impl;

```

[↑ Back to docs](substring_impl_cpp_docs.md)


## N

### `NewCatalog`

```

void RegisterSubstringFunction(NewCatalog *catalog_ptr) {
    std::string func_name = "substring";
```

[↑ Back to docs](substring_impl_cpp_docs.md)

### `Not`

```
    static inline bool Run(TA &first, TB &second, TC &third, TD &result, ColumnVector *first_ptr, ColumnVector *result_ptr) {
        UnrecoverableErr...
```

[↑ Back to docs](substring_impl_cpp_docs.md)

### `namespace`

```

namespace infinity {

```

[↑ Back to docs](substring_impl_cpp_docs.md)

### `new_catalog`

```
import :substring;
import :new_catalog;
import :infinity_exception;
```

[↑ Back to docs](substring_impl_cpp_docs.md)

### `not`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](substring_impl_cpp_docs.md)


## O

### `obtain`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](substring_impl_cpp_docs.md)

### `offset`

```
    if (second < 0) {
        UnrecoverableError(fmt::format("substring start offset should >= 0, currently it is {}", second));
    }
```

[↑ Back to docs](substring_impl_cpp_docs.md)

### `org`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](substring_impl_cpp_docs.md)


## P

### `permissions`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](substring_impl_cpp_docs.md)


## R

### `RegisterSubstringFunction`

```

void RegisterSubstringFunction(NewCatalog *catalog_ptr) {
    std::string func_name = "substring";
```

[↑ Back to docs](substring_impl_cpp_docs.md)

### `Run`

```
    template <typename TA, typename TB, typename TC, typename TD>
    static inline bool Run(TA &first, TB &second, TC &third, TD &result, ColumnVecto...
```

[↑ Back to docs](substring_impl_cpp_docs.md)

### `required`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](substring_impl_cpp_docs.md)

### `reserved`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](substring_impl_cpp_docs.md)

### `result`

```
    template <typename TA, typename TB, typename TC, typename TD>
    static inline bool Run(TA &first, TB &second, TC &third, TD &result, ColumnVecto...
```

[↑ Back to docs](substring_impl_cpp_docs.md)

### `result_ptr`

```
    template <typename TA, typename TB, typename TC, typename TD>
    static inline bool Run(TA &first, TB &second, TC &third, TD &result, ColumnVecto...
```

[↑ Back to docs](substring_impl_cpp_docs.md)

### `return`

```
        result_ptr->AppendVarcharInner(substr_span, result);
        return true;
    }
```

[↑ Back to docs](substring_impl_cpp_docs.md)

### `rights`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](substring_impl_cpp_docs.md)


## S

### `ScalarFunction`

```

    std::shared_ptr<ScalarFunctionSet> function_set_ptr = std::make_shared<ScalarFunctionSet>(func_name);

```

[↑ Back to docs](substring_impl_cpp_docs.md)

### `ScalarFunctionSet`

```

    std::shared_ptr<ScalarFunctionSet> function_set_ptr = std::make_shared<ScalarFunctionSet>(func_name);

```

[↑ Back to docs](substring_impl_cpp_docs.md)

### `See`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](substring_impl_cpp_docs.md)

### `SubstrFunction`

```

struct SubstrFunction {
    template <typename TA, typename TB, typename TC, typename TD>
```

[↑ Back to docs](substring_impl_cpp_docs.md)

### `scalar_function`

```
import :infinity_exception;
import :scalar_function;
import :scalar_function_set;
```

[↑ Back to docs](substring_impl_cpp_docs.md)

### `scalar_function_set`

```
import :scalar_function;
import :scalar_function_set;
import :column_vector;
```

[↑ Back to docs](substring_impl_cpp_docs.md)

### `second`

```
    template <typename TA, typename TB, typename TC, typename TD>
    static inline bool Run(TA &first, TB &second, TC &third, TD &result, ColumnVecto...
```

[↑ Back to docs](substring_impl_cpp_docs.md)

### `shared_ptr`

```

    std::shared_ptr<ScalarFunctionSet> function_set_ptr = std::make_shared<ScalarFunctionSet>(func_name);

```

[↑ Back to docs](substring_impl_cpp_docs.md)

### `should`

```
    if (second < 0) {
        UnrecoverableError(fmt::format("substring start offset should >= 0, currently it is {}", second));
    }
```

[↑ Back to docs](substring_impl_cpp_docs.md)

### `size`

```

    size_t source_len = first_v.size();
    if ((size_t)second >= source_len) {
```

[↑ Back to docs](substring_impl_cpp_docs.md)

### `size_t`

```

    size_t source_len = first_v.size();
    if ((size_t)second >= source_len) {
```

[↑ Back to docs](substring_impl_cpp_docs.md)

### `software`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](substring_impl_cpp_docs.md)

### `source_len`

```

    size_t source_len = first_v.size();
    if ((size_t)second >= source_len) {
```

[↑ Back to docs](substring_impl_cpp_docs.md)

### `span`

```

    std::span<const char> first_v = first_ptr->GetVarcharInner(first);
    if (third == 0) {
```

[↑ Back to docs](substring_impl_cpp_docs.md)

### `specific`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](substring_impl_cpp_docs.md)

### `start`

```
    if (second < 0) {
        UnrecoverableError(fmt::format("substring start offset should >= 0, currently it is {}", second));
    }
```

[↑ Back to docs](substring_impl_cpp_docs.md)

### `start_offset`

```

    size_t start_offset = second;
    size_t end_offset = 0;
```

[↑ Back to docs](substring_impl_cpp_docs.md)

### `static`

```
    template <typename TA, typename TB, typename TC, typename TD>
    static inline bool Run(TA &first, TB &second, TC &third, TD &result, ColumnVecto...
```

[↑ Back to docs](substring_impl_cpp_docs.md)

### `std`

```

    std::span<const char> first_v = first_ptr->GetVarcharInner(first);
    if (third == 0) {
```

[↑ Back to docs](substring_impl_cpp_docs.md)

### `string`

```

module infinity_core:substring.impl;

```

[↑ Back to docs](substring_impl_cpp_docs.md)

### `struct`

```

struct SubstrFunction {
    template <typename TA, typename TB, typename TC, typename TD>
```

[↑ Back to docs](substring_impl_cpp_docs.md)

### `substr_span`

```
        // Construct empty varchar value;
        std::span<const char> substr_span = std::span<const char>(first_v.data(), 0);
        result_ptr->Ap...
```

[↑ Back to docs](substring_impl_cpp_docs.md)

### `substring`

```

module infinity_core:substring.impl;

```

[↑ Back to docs](substring_impl_cpp_docs.md)


## T

### `TernaryFunctionVarlenToVarlenWithFailure`

```
                                  {DataType(LogicalType::kVarchar)},
                                  &ScalarFunction::TernaryFunctionVarlenToVarlenW...
```

[↑ Back to docs](substring_impl_cpp_docs.md)

### `template`

```
struct SubstrFunction {
    template <typename TA, typename TB, typename TC, typename TD>
    static inline bool Run(TA &first, TB &second, TC &third,...
```

[↑ Back to docs](substring_impl_cpp_docs.md)

### `the`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](substring_impl_cpp_docs.md)

### `third`

```
    template <typename TA, typename TB, typename TC, typename TD>
    static inline bool Run(TA &first, TB &second, TC &third, TD &result, ColumnVecto...
```

[↑ Back to docs](substring_impl_cpp_docs.md)

### `this`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](substring_impl_cpp_docs.md)

### `true`

```
        result_ptr->AppendVarcharInner(substr_span, result);
        return true;
    }
```

[↑ Back to docs](substring_impl_cpp_docs.md)

### `typename`

```
struct SubstrFunction {
    template <typename TA, typename TB, typename TC, typename TD>
    static inline bool Run(TA &first, TB &second, TC &third,...
```

[↑ Back to docs](substring_impl_cpp_docs.md)


## U

### `Unless`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](substring_impl_cpp_docs.md)

### `UnrecoverableError`

```
    static inline bool Run(TA &first, TB &second, TC &third, TD &result, ColumnVector *first_ptr, ColumnVector *result_ptr) {
        UnrecoverableErr...
```

[↑ Back to docs](substring_impl_cpp_docs.md)

### `under`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](substring_impl_cpp_docs.md)

### `use`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](substring_impl_cpp_docs.md)


## V

### `VarcharT`

```
inline bool
SubstrFunction::Run(VarcharT &first, BigIntT &second, BigIntT &third, VarcharT &result, ColumnVector *first_ptr, ColumnVector *result_ptr)...
```

[↑ Back to docs](substring_impl_cpp_docs.md)

### `Version`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](substring_impl_cpp_docs.md)

### `value`

```
    if (third == 0) {
        // Construct empty varchar value;
        std::span<const char> substr_span = std::span<const char>(first_v.data(), 0);
```

[↑ Back to docs](substring_impl_cpp_docs.md)

### `varchar`

```
    if (third == 0) {
        // Construct empty varchar value;
        std::span<const char> substr_span = std::span<const char>(first_v.data(), 0);
```

[↑ Back to docs](substring_impl_cpp_docs.md)

### `varchar_substr`

```

    ScalarFunction varchar_substr(func_name,
                                  {DataType(LogicalType::kVarchar), DataType(LogicalType::kBigInt), Data...
```

[↑ Back to docs](substring_impl_cpp_docs.md)

### `void`

```

void RegisterSubstringFunction(NewCatalog *catalog_ptr) {
    std::string func_name = "substring";
```

[↑ Back to docs](substring_impl_cpp_docs.md)


## W

### `WARRANTIES`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](substring_impl_cpp_docs.md)

### `WITHOUT`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](substring_impl_cpp_docs.md)

### `with`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](substring_impl_cpp_docs.md)

### `writing`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](substring_impl_cpp_docs.md)

### `www`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](substring_impl_cpp_docs.md)


## Y

### `You`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](substring_impl_cpp_docs.md)

### `you`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](substring_impl_cpp_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
