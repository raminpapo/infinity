# Keywords Index: builtin_functions_impl.cpp

**Source:** `src/function/builtin_functions_impl.cpp`
**Total Keywords:** 260

---


## A

### `ANY`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](builtin_functions_impl_cpp_docs.md)

### `AddSpecialFunction`

```
        std::make_shared<SpecialFunction>("ROW_ID", DataType(LogicalType::kBigInt), 1, SpecialType::kRowID);
    NewCatalog::AddSpecialFunction(catalo...
```

[↑ Back to docs](builtin_functions_impl_cpp_docs.md)

### `All`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](builtin_functions_impl_cpp_docs.md)

### `Apache`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](builtin_functions_impl_cpp_docs.md)

### `AppendRegisterMinusFunction`

```
    RegisterSubtractFunction(catalog_ptr_);
    AppendRegisterMinusFunction(catalog_ptr_);
    RegisterMulFunction(catalog_ptr_);
```

[↑ Back to docs](builtin_functions_impl_cpp_docs.md)

### `AppendRegisterPlusFunction`

```
    RegisterAddFunction(catalog_ptr_);
    AppendRegisterPlusFunction(catalog_ptr_);
    RegisterSubtractFunction(catalog_ptr_);
```

[↑ Back to docs](builtin_functions_impl_cpp_docs.md)

### `Arithmetic`

```

    // Arithmetic functions
    RegisterAddFunction(catalog_ptr_);
```

[↑ Back to docs](builtin_functions_impl_cpp_docs.md)

### `abs`

```
import :add;
import :abs;
import :sqrt;
```

[↑ Back to docs](builtin_functions_impl_cpp_docs.md)

### `add`

```
import :sum;
import :add;
import :abs;
```

[↑ Back to docs](builtin_functions_impl_cpp_docs.md)

### `agreed`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](builtin_functions_impl_cpp_docs.md)

### `and`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](builtin_functions_impl_cpp_docs.md)

### `and_func`

```
import :isfinite;
import :and_func;
import :divide;
```

[↑ Back to docs](builtin_functions_impl_cpp_docs.md)

### `apache`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](builtin_functions_impl_cpp_docs.md)

### `applicable`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](builtin_functions_impl_cpp_docs.md)

### `auto`

```

    auto createts_function =
        std::make_shared<SpecialFunction>("CREATE_TIMESTAMP", DataType(LogicalType::kBigInt), COLUMN_IDENTIFIER_CREATE, ...
```

[↑ Back to docs](builtin_functions_impl_cpp_docs.md)

### `avg`

```
import :new_catalog;
import :avg;
import :count;
```

[↑ Back to docs](builtin_functions_impl_cpp_docs.md)


## B

### `BASIS`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](builtin_functions_impl_cpp_docs.md)

### `BuiltinFunctions`

```

BuiltinFunctions::BuiltinFunctions(NewCatalog *catalog_ptr) : catalog_ptr_(catalog_ptr) {}

```

[↑ Back to docs](builtin_functions_impl_cpp_docs.md)

### `builtin_functions`

```

module infinity_core:builtin_functions.impl;

```

[↑ Back to docs](builtin_functions_impl_cpp_docs.md)


## C

### `COLUMN_IDENTIFIER_CREATE`

```
    auto createts_function =
        std::make_shared<SpecialFunction>("CREATE_TIMESTAMP", DataType(LogicalType::kBigInt), COLUMN_IDENTIFIER_CREATE, S...
```

[↑ Back to docs](builtin_functions_impl_cpp_docs.md)

### `COLUMN_IDENTIFIER_DELETE`

```
    auto deletets_function =
        std::make_shared<SpecialFunction>("DELETE_TIMESTAMP", DataType(LogicalType::kBigInt), COLUMN_IDENTIFIER_DELETE, S...
```

[↑ Back to docs](builtin_functions_impl_cpp_docs.md)

### `CONDITIONS`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](builtin_functions_impl_cpp_docs.md)

### `CREATE_TIMESTAMP`

```
    auto createts_function =
        std::make_shared<SpecialFunction>("CREATE_TIMESTAMP", DataType(LogicalType::kBigInt), COLUMN_IDENTIFIER_CREATE, S...
```

[↑ Back to docs](builtin_functions_impl_cpp_docs.md)

### `Copyright`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](builtin_functions_impl_cpp_docs.md)

### `catalog`

```
import :builtin_functions;
import :new_catalog;
import :avg;
```

[↑ Back to docs](builtin_functions_impl_cpp_docs.md)

### `catalog_ptr`

```

BuiltinFunctions::BuiltinFunctions(NewCatalog *catalog_ptr) : catalog_ptr_(catalog_ptr) {}

```

[↑ Back to docs](builtin_functions_impl_cpp_docs.md)

### `catalog_ptr_`

```

BuiltinFunctions::BuiltinFunctions(NewCatalog *catalog_ptr) : catalog_ptr_(catalog_ptr) {}

```

[↑ Back to docs](builtin_functions_impl_cpp_docs.md)

### `ceil`

```
import :round;
import :ceil;
import :floor;
```

[↑ Back to docs](builtin_functions_impl_cpp_docs.md)

### `century`

```
import :current_timestamp;
import :century;
import :year;
```

[↑ Back to docs](builtin_functions_impl_cpp_docs.md)

### `char_length`

```
import :subtract;
import :char_length;
import :md5;
```

[↑ Back to docs](builtin_functions_impl_cpp_docs.md)

### `comparison`

```
    RegisterTruncFunction(catalog_ptr_);
    // register comparison operator
    RegisterEqualsFunction(catalog_ptr_);
```

[↑ Back to docs](builtin_functions_impl_cpp_docs.md)

### `compliance`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](builtin_functions_impl_cpp_docs.md)

### `copy`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](builtin_functions_impl_cpp_docs.md)

### `count`

```
import :avg;
import :count;
import :first;
```

[↑ Back to docs](builtin_functions_impl_cpp_docs.md)

### `createts_function`

```

    auto createts_function =
        std::make_shared<SpecialFunction>("CREATE_TIMESTAMP", DataType(LogicalType::kBigInt), COLUMN_IDENTIFIER_CREATE, ...
```

[↑ Back to docs](builtin_functions_impl_cpp_docs.md)

### `current_date`

```
import :multiply;
import :current_date;
import :current_time;
```

[↑ Back to docs](builtin_functions_impl_cpp_docs.md)

### `current_time`

```
import :current_date;
import :current_time;
import :current_timestamp;
```

[↑ Back to docs](builtin_functions_impl_cpp_docs.md)

### `current_timestamp`

```
import :current_time;
import :current_timestamp;
import :century;
```

[↑ Back to docs](builtin_functions_impl_cpp_docs.md)


## D

### `DELETE_TIMESTAMP`

```
    auto deletets_function =
        std::make_shared<SpecialFunction>("DELETE_TIMESTAMP", DataType(LogicalType::kBigInt), COLUMN_IDENTIFIER_DELETE, S...
```

[↑ Back to docs](builtin_functions_impl_cpp_docs.md)

### `DISTANCE`

```
    std::shared_ptr<SpecialFunction> distance_function =
        std::make_shared<SpecialFunction>("DISTANCE", DataType(LogicalType::kFloat), 2, Speci...
```

[↑ Back to docs](builtin_functions_impl_cpp_docs.md)

### `DISTANCE_FACTORS`

```
    std::shared_ptr<SpecialFunction> distance_factors_function =
        std::make_shared<SpecialFunction>("DISTANCE_FACTORS", DataType(LogicalType::k...
```

[↑ Back to docs](builtin_functions_impl_cpp_docs.md)

### `DataType`

```
    std::shared_ptr<SpecialFunction> row_function =
        std::make_shared<SpecialFunction>("ROW_ID", DataType(LogicalType::kBigInt), 1, SpecialType...
```

[↑ Back to docs](builtin_functions_impl_cpp_docs.md)

### `data_type`

```
import internal_types;
import data_type;

```

[↑ Back to docs](builtin_functions_impl_cpp_docs.md)

### `date`

```
import :multiply;
import :current_date;
import :current_time;
```

[↑ Back to docs](builtin_functions_impl_cpp_docs.md)

### `date_part`

```
import :second;
import :date_part;
import :day_of_month;
```

[↑ Back to docs](builtin_functions_impl_cpp_docs.md)

### `day`

```
import :month;
import :day;
import :hour;
```

[↑ Back to docs](builtin_functions_impl_cpp_docs.md)

### `day_of_month`

```
import :date_part;
import :day_of_month;
import :day_of_week;
```

[↑ Back to docs](builtin_functions_impl_cpp_docs.md)

### `day_of_week`

```
import :day_of_month;
import :day_of_week;
import :day_of_year;
```

[↑ Back to docs](builtin_functions_impl_cpp_docs.md)

### `day_of_year`

```
import :day_of_week;
import :day_of_year;
import :era;
```

[↑ Back to docs](builtin_functions_impl_cpp_docs.md)

### `default_values`

```
import :position;
import :default_values;
import :special_function;
```

[↑ Back to docs](builtin_functions_impl_cpp_docs.md)

### `deletets_function`

```

    auto deletets_function =
        std::make_shared<SpecialFunction>("DELETE_TIMESTAMP", DataType(LogicalType::kBigInt), COLUMN_IDENTIFIER_DELETE, ...
```

[↑ Back to docs](builtin_functions_impl_cpp_docs.md)

### `distance_factors_function`

```

    std::shared_ptr<SpecialFunction> distance_factors_function =
        std::make_shared<SpecialFunction>("DISTANCE_FACTORS", DataType(LogicalType::...
```

[↑ Back to docs](builtin_functions_impl_cpp_docs.md)

### `distance_function`

```

    std::shared_ptr<SpecialFunction> distance_function =
        std::make_shared<SpecialFunction>("DISTANCE", DataType(LogicalType::kFloat), 2, Spec...
```

[↑ Back to docs](builtin_functions_impl_cpp_docs.md)

### `distributed`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](builtin_functions_impl_cpp_docs.md)

### `divide`

```
import :and_func;
import :divide;
import :equals;
```

[↑ Back to docs](builtin_functions_impl_cpp_docs.md)


## E

### `either`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](builtin_functions_impl_cpp_docs.md)

### `epoch`

```
import :era;
import :epoch;
import :weekday;
```

[↑ Back to docs](builtin_functions_impl_cpp_docs.md)

### `equals`

```
import :divide;
import :equals;
import :extract;
```

[↑ Back to docs](builtin_functions_impl_cpp_docs.md)

### `era`

```
import :day_of_year;
import :era;
import :epoch;
```

[↑ Back to docs](builtin_functions_impl_cpp_docs.md)

### `except`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](builtin_functions_impl_cpp_docs.md)

### `express`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](builtin_functions_impl_cpp_docs.md)

### `extract`

```
import :equals;
import :extract;
import :greater;
```

[↑ Back to docs](builtin_functions_impl_cpp_docs.md)


## F

### `FILTER_FULLTEXT`

```
        catalog_ptr_,
        std::make_shared<SpecialFunction>("FILTER_FULLTEXT", DataType(LogicalType::kBoolean), 0, SpecialType::kFilterFullText));...
```

[↑ Back to docs](builtin_functions_impl_cpp_docs.md)

### `FILTER_TEXT`

```
        catalog_ptr_,
        std::make_shared<SpecialFunction>("FILTER_TEXT", DataType(LogicalType::kBoolean), 0, SpecialType::kFilterFullText));
}
```

[↑ Back to docs](builtin_functions_impl_cpp_docs.md)

### `file`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](builtin_functions_impl_cpp_docs.md)

### `first`

```
import :count;
import :first;
import :max;
```

[↑ Back to docs](builtin_functions_impl_cpp_docs.md)

### `fixed_dimensional_encoding`

```
import :trunc;
import :fixed_dimensional_encoding;

```

[↑ Back to docs](builtin_functions_impl_cpp_docs.md)

### `floor`

```
import :ceil;
import :floor;
import :log;
```

[↑ Back to docs](builtin_functions_impl_cpp_docs.md)

### `for`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](builtin_functions_impl_cpp_docs.md)

### `function`

```

module infinity_core:builtin_functions.impl;

```

[↑ Back to docs](builtin_functions_impl_cpp_docs.md)

### `functions`

```

module infinity_core:builtin_functions.impl;

```

[↑ Back to docs](builtin_functions_impl_cpp_docs.md)


## G

### `governing`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](builtin_functions_impl_cpp_docs.md)

### `greater`

```
import :extract;
import :greater;
import :greater_equals;
```

[↑ Back to docs](builtin_functions_impl_cpp_docs.md)

### `greater_equals`

```
import :greater;
import :greater_equals;
import :inequals;
```

[↑ Back to docs](builtin_functions_impl_cpp_docs.md)


## H

### `hour`

```
import :day;
import :hour;
import :minute;
```

[↑ Back to docs](builtin_functions_impl_cpp_docs.md)

### `https`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](builtin_functions_impl_cpp_docs.md)


## I

### `Inc`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](builtin_functions_impl_cpp_docs.md)

### `InfiniFlow`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](builtin_functions_impl_cpp_docs.md)

### `Init`

```

void BuiltinFunctions::Init() {
    RegisterAggregateFunction();
```

[↑ Back to docs](builtin_functions_impl_cpp_docs.md)

### `Insert`

```
void BuiltinFunctions::RegisterScalarFunction() {
    // Insert the function set into catalog

```

[↑ Back to docs](builtin_functions_impl_cpp_docs.md)

### `impl`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](builtin_functions_impl_cpp_docs.md)

### `implied`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](builtin_functions_impl_cpp_docs.md)

### `import`

```

import :builtin_functions;
import :new_catalog;
```

[↑ Back to docs](builtin_functions_impl_cpp_docs.md)

### `inequals`

```
import :greater_equals;
import :inequals;
import :less;
```

[↑ Back to docs](builtin_functions_impl_cpp_docs.md)

### `infinity`

```

module infinity_core:builtin_functions.impl;

```

[↑ Back to docs](builtin_functions_impl_cpp_docs.md)

### `infinity_core`

```

module infinity_core:builtin_functions.impl;

```

[↑ Back to docs](builtin_functions_impl_cpp_docs.md)

### `internal_types`

```
import logical_type;
import internal_types;
import data_type;
```

[↑ Back to docs](builtin_functions_impl_cpp_docs.md)

### `into`

```
void BuiltinFunctions::RegisterScalarFunction() {
    // Insert the function set into catalog

```

[↑ Back to docs](builtin_functions_impl_cpp_docs.md)

### `isfinite`

```
import :isinf;
import :isfinite;
import :and_func;
```

[↑ Back to docs](builtin_functions_impl_cpp_docs.md)

### `isinf`

```
import :isnan;
import :isinf;
import :isfinite;
```

[↑ Back to docs](builtin_functions_impl_cpp_docs.md)

### `isnan`

```
import :log;
import :isnan;
import :isinf;
```

[↑ Back to docs](builtin_functions_impl_cpp_docs.md)


## K

### `KIND`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](builtin_functions_impl_cpp_docs.md)


## L

### `LICENSE`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](builtin_functions_impl_cpp_docs.md)

### `License`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](builtin_functions_impl_cpp_docs.md)

### `Licensed`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](builtin_functions_impl_cpp_docs.md)

### `Logic`

```

    // Logic functions
    RegisterAndFunction(catalog_ptr_);
```

[↑ Back to docs](builtin_functions_impl_cpp_docs.md)

### `LogicalType`

```
    std::shared_ptr<SpecialFunction> row_function =
        std::make_shared<SpecialFunction>("ROW_ID", DataType(LogicalType::kBigInt), 1, SpecialType...
```

[↑ Back to docs](builtin_functions_impl_cpp_docs.md)

### `language`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](builtin_functions_impl_cpp_docs.md)

### `law`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](builtin_functions_impl_cpp_docs.md)

### `learning`

```

    // Machine learning functions
    RegisterFDEFunction(catalog_ptr_);
```

[↑ Back to docs](builtin_functions_impl_cpp_docs.md)

### `less`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](builtin_functions_impl_cpp_docs.md)

### `less_equals`

```
import :less;
import :less_equals;
import :like;
```

[↑ Back to docs](builtin_functions_impl_cpp_docs.md)

### `licenses`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](builtin_functions_impl_cpp_docs.md)

### `like`

```
import :less_equals;
import :like;
import :minus;
```

[↑ Back to docs](builtin_functions_impl_cpp_docs.md)

### `limitations`

```
// See the License for the specific language governing permissions and
// limitations under the License.

```

[↑ Back to docs](builtin_functions_impl_cpp_docs.md)

### `log`

```
import :builtin_functions;
import :new_catalog;
import :avg;
```

[↑ Back to docs](builtin_functions_impl_cpp_docs.md)

### `logical_type`

```

import logical_type;
import internal_types;
```

[↑ Back to docs](builtin_functions_impl_cpp_docs.md)

### `lower`

```
import :md5;
import :lower;
import :upper;
```

[↑ Back to docs](builtin_functions_impl_cpp_docs.md)

### `ltrim`

```
import :reverse;
import :ltrim;
import :rtrim;
```

[↑ Back to docs](builtin_functions_impl_cpp_docs.md)


## M

### `Machine`

```

    // Machine learning functions
    RegisterFDEFunction(catalog_ptr_);
```

[↑ Back to docs](builtin_functions_impl_cpp_docs.md)

### `Math`

```

    // Math functions
    RegisterAbsFunction(catalog_ptr_);
```

[↑ Back to docs](builtin_functions_impl_cpp_docs.md)

### `make_shared`

```
    std::shared_ptr<SpecialFunction> row_function =
        std::make_shared<SpecialFunction>("ROW_ID", DataType(LogicalType::kBigInt), 1, SpecialType...
```

[↑ Back to docs](builtin_functions_impl_cpp_docs.md)

### `max`

```
import :first;
import :max;
import :min;
```

[↑ Back to docs](builtin_functions_impl_cpp_docs.md)

### `may`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](builtin_functions_impl_cpp_docs.md)

### `md5`

```
import :char_length;
import :md5;
import :lower;
```

[↑ Back to docs](builtin_functions_impl_cpp_docs.md)

### `min`

```
import :max;
import :min;
import :sum;
```

[↑ Back to docs](builtin_functions_impl_cpp_docs.md)

### `minus`

```
import :like;
import :minus;
import :modulo;
```

[↑ Back to docs](builtin_functions_impl_cpp_docs.md)

### `minute`

```
import :hour;
import :minute;
import :second;
```

[↑ Back to docs](builtin_functions_impl_cpp_docs.md)

### `module`

```

module infinity_core:builtin_functions.impl;

```

[↑ Back to docs](builtin_functions_impl_cpp_docs.md)

### `modulo`

```
import :minus;
import :modulo;
import :multiply;
```

[↑ Back to docs](builtin_functions_impl_cpp_docs.md)

### `month`

```
import :year;
import :month;
import :day;
```

[↑ Back to docs](builtin_functions_impl_cpp_docs.md)

### `multiply`

```
import :modulo;
import :multiply;
import :current_date;
```

[↑ Back to docs](builtin_functions_impl_cpp_docs.md)


## N

### `NewCatalog`

```

BuiltinFunctions::BuiltinFunctions(NewCatalog *catalog_ptr) : catalog_ptr_(catalog_ptr) {}

```

[↑ Back to docs](builtin_functions_impl_cpp_docs.md)

### `namespace`

```

namespace infinity {

```

[↑ Back to docs](builtin_functions_impl_cpp_docs.md)

### `new_catalog`

```
import :builtin_functions;
import :new_catalog;
import :avg;
```

[↑ Back to docs](builtin_functions_impl_cpp_docs.md)

### `not`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](builtin_functions_impl_cpp_docs.md)

### `not_func`

```
import :quarter;
import :not_func;
import :or_func;
```

[↑ Back to docs](builtin_functions_impl_cpp_docs.md)


## O

### `obtain`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](builtin_functions_impl_cpp_docs.md)

### `operator`

```
    RegisterTruncFunction(catalog_ptr_);
    // register comparison operator
    RegisterEqualsFunction(catalog_ptr_);
```

[↑ Back to docs](builtin_functions_impl_cpp_docs.md)

### `or_func`

```
import :not_func;
import :or_func;
import :plus;
```

[↑ Back to docs](builtin_functions_impl_cpp_docs.md)

### `org`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](builtin_functions_impl_cpp_docs.md)


## P

### `permissions`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](builtin_functions_impl_cpp_docs.md)

### `plus`

```
import :or_func;
import :plus;
import :pow;
```

[↑ Back to docs](builtin_functions_impl_cpp_docs.md)

### `position`

```
import :trim;
import :position;
import :default_values;
```

[↑ Back to docs](builtin_functions_impl_cpp_docs.md)

### `pow`

```
import :plus;
import :pow;
import :substring;
```

[↑ Back to docs](builtin_functions_impl_cpp_docs.md)


## Q

### `quarter`

```
import :week_of_year;
import :quarter;
import :not_func;
```

[↑ Back to docs](builtin_functions_impl_cpp_docs.md)


## R

### `ROW_ID`

```
    std::shared_ptr<SpecialFunction> row_function =
        std::make_shared<SpecialFunction>("ROW_ID", DataType(LogicalType::kBigInt), 1, SpecialType...
```

[↑ Back to docs](builtin_functions_impl_cpp_docs.md)

### `RegisterAbsFunction`

```
    // Math functions
    RegisterAbsFunction(catalog_ptr_);
    RegisterPowFunction(catalog_ptr_);
```

[↑ Back to docs](builtin_functions_impl_cpp_docs.md)

### `RegisterAddFunction`

```
    // Arithmetic functions
    RegisterAddFunction(catalog_ptr_);
    AppendRegisterPlusFunction(catalog_ptr_);
```

[↑ Back to docs](builtin_functions_impl_cpp_docs.md)

### `RegisterAggregateFunction`

```
void BuiltinFunctions::Init() {
    RegisterAggregateFunction();
    RegisterScalarFunction();
```

[↑ Back to docs](builtin_functions_impl_cpp_docs.md)

### `RegisterAndFunction`

```
    // Logic functions
    RegisterAndFunction(catalog_ptr_);
    RegisterOrFunction(catalog_ptr_);
```

[↑ Back to docs](builtin_functions_impl_cpp_docs.md)

### `RegisterAvgFunction`

```
void BuiltinFunctions::RegisterAggregateFunction() {
    RegisterAvgFunction(catalog_ptr_);
    RegisterCountFunction(catalog_ptr_);
```

[↑ Back to docs](builtin_functions_impl_cpp_docs.md)

### `RegisterCeilFunction`

```
    RegisterRoundFunction(catalog_ptr_);
    RegisterCeilFunction(catalog_ptr_);
    RegisterFloorFunction(catalog_ptr_);
```

[↑ Back to docs](builtin_functions_impl_cpp_docs.md)

### `RegisterCenturyFunction`

```
    RegisterCurrentTimestampFunction(catalog_ptr_);
    RegisterCenturyFunction(catalog_ptr_);
    RegisterYearFunction(catalog_ptr_);
```

[↑ Back to docs](builtin_functions_impl_cpp_docs.md)

### `RegisterCharLengthFunction`

```
    RegisterSubstringFunction(catalog_ptr_);
    RegisterCharLengthFunction(catalog_ptr_);
    RegisterMd5Function(catalog_ptr_);
```

[↑ Back to docs](builtin_functions_impl_cpp_docs.md)

### `RegisterCountFunction`

```
    RegisterAvgFunction(catalog_ptr_);
    RegisterCountFunction(catalog_ptr_);
    RegisterFirstFunction(catalog_ptr_);
```

[↑ Back to docs](builtin_functions_impl_cpp_docs.md)

### `RegisterCurrentDateFunction`

```
    // date and time functions
    RegisterCurrentDateFunction(catalog_ptr_);
    RegisterCurrentTimeFunction(catalog_ptr_);
```

[↑ Back to docs](builtin_functions_impl_cpp_docs.md)

### `RegisterCurrentTimeFunction`

```
    RegisterCurrentDateFunction(catalog_ptr_);
    RegisterCurrentTimeFunction(catalog_ptr_);
    RegisterCurrentTimestampFunction(catalog_ptr_);
```

[↑ Back to docs](builtin_functions_impl_cpp_docs.md)

### `RegisterCurrentTimestampFunction`

```
    RegisterCurrentTimeFunction(catalog_ptr_);
    RegisterCurrentTimestampFunction(catalog_ptr_);
    RegisterCenturyFunction(catalog_ptr_);
```

[↑ Back to docs](builtin_functions_impl_cpp_docs.md)

### `RegisterDatePartFunction`

```
    RegisterSecondFunction(catalog_ptr_);
    RegisterDatePartFunction(catalog_ptr_);
    RegisterDayOfYearFunction(catalog_ptr_);
```

[↑ Back to docs](builtin_functions_impl_cpp_docs.md)

### `RegisterDayFunction`

```
    RegisterMonthFunction(catalog_ptr_);
    RegisterDayFunction(catalog_ptr_);
    RegisterHourFunction(catalog_ptr_);
```

[↑ Back to docs](builtin_functions_impl_cpp_docs.md)

### `RegisterDayOfMonthFunction`

```
    RegisterDayOfYearFunction(catalog_ptr_);
    RegisterDayOfMonthFunction(catalog_ptr_);
    RegisterDayOfWeekFunction(catalog_ptr_);
```

[↑ Back to docs](builtin_functions_impl_cpp_docs.md)

### `RegisterDayOfWeekFunction`

```
    RegisterDayOfMonthFunction(catalog_ptr_);
    RegisterDayOfWeekFunction(catalog_ptr_);
    RegisterEraFunction(catalog_ptr_);
```

[↑ Back to docs](builtin_functions_impl_cpp_docs.md)

### `RegisterDayOfYearFunction`

```
    RegisterDatePartFunction(catalog_ptr_);
    RegisterDayOfYearFunction(catalog_ptr_);
    RegisterDayOfMonthFunction(catalog_ptr_);
```

[↑ Back to docs](builtin_functions_impl_cpp_docs.md)

### `RegisterDivFunction`

```
    RegisterMulFunction(catalog_ptr_);
    RegisterDivFunction(catalog_ptr_);
    RegisterModuloFunction(catalog_ptr_);
```

[↑ Back to docs](builtin_functions_impl_cpp_docs.md)

### `RegisterEpochFunction`

```
    RegisterEraFunction(catalog_ptr_);
    RegisterEpochFunction(catalog_ptr_);
    RegisterQuarterFunction(catalog_ptr_);
```

[↑ Back to docs](builtin_functions_impl_cpp_docs.md)

### `RegisterEqualsFunction`

```
    // register comparison operator
    RegisterEqualsFunction(catalog_ptr_);
    RegisterInEqualFunction(catalog_ptr_);
```

[↑ Back to docs](builtin_functions_impl_cpp_docs.md)

### `RegisterEraFunction`

```
    RegisterDayOfWeekFunction(catalog_ptr_);
    RegisterEraFunction(catalog_ptr_);
    RegisterEpochFunction(catalog_ptr_);
```

[↑ Back to docs](builtin_functions_impl_cpp_docs.md)

### `RegisterExtractFunction`

```
    // extract function
    RegisterExtractFunction(catalog_ptr_);

```

[↑ Back to docs](builtin_functions_impl_cpp_docs.md)

### `RegisterFDEFunction`

```
    // Machine learning functions
    RegisterFDEFunction(catalog_ptr_);
}
```

[↑ Back to docs](builtin_functions_impl_cpp_docs.md)

### `RegisterFirstFunction`

```
    RegisterCountFunction(catalog_ptr_);
    RegisterFirstFunction(catalog_ptr_);
    RegisterMaxFunction(catalog_ptr_);
```

[↑ Back to docs](builtin_functions_impl_cpp_docs.md)

### `RegisterFloorFunction`

```
    RegisterCeilFunction(catalog_ptr_);
    RegisterFloorFunction(catalog_ptr_);
    RegisterLogFunction(catalog_ptr_);
```

[↑ Back to docs](builtin_functions_impl_cpp_docs.md)

### `RegisterGreaterEqualsFunction`

```
    RegisterGreaterFunction(catalog_ptr_);
    RegisterGreaterEqualsFunction(catalog_ptr_);

```

[↑ Back to docs](builtin_functions_impl_cpp_docs.md)

### `RegisterGreaterFunction`

```
    RegisterLessEqualsFunction(catalog_ptr_);
    RegisterGreaterFunction(catalog_ptr_);
    RegisterGreaterEqualsFunction(catalog_ptr_);
```

[↑ Back to docs](builtin_functions_impl_cpp_docs.md)

### `RegisterHourFunction`

```
    RegisterDayFunction(catalog_ptr_);
    RegisterHourFunction(catalog_ptr_);
    RegisterMinuteFunction(catalog_ptr_);
```

[↑ Back to docs](builtin_functions_impl_cpp_docs.md)

### `RegisterInEqualAliasFunction`

```
    RegisterInEqualFunction(catalog_ptr_);
    RegisterInEqualAliasFunction(catalog_ptr_);
    RegisterLessFunction(catalog_ptr_);
```

[↑ Back to docs](builtin_functions_impl_cpp_docs.md)

### `RegisterInEqualFunction`

```
    RegisterEqualsFunction(catalog_ptr_);
    RegisterInEqualFunction(catalog_ptr_);
    RegisterInEqualAliasFunction(catalog_ptr_);
```

[↑ Back to docs](builtin_functions_impl_cpp_docs.md)

### `RegisterIsfiniteFunction`

```
    RegisterIsinfFunction(catalog_ptr_);
    RegisterIsfiniteFunction(catalog_ptr_);
    RegisterTruncFunction(catalog_ptr_);
```

[↑ Back to docs](builtin_functions_impl_cpp_docs.md)

### `RegisterIsinfFunction`

```
    RegisterIsnanFunction(catalog_ptr_);
    RegisterIsinfFunction(catalog_ptr_);
    RegisterIsfiniteFunction(catalog_ptr_);
```

[↑ Back to docs](builtin_functions_impl_cpp_docs.md)

### `RegisterIsnanFunction`

```
    RegisterLogFunction(catalog_ptr_);
    RegisterIsnanFunction(catalog_ptr_);
    RegisterIsinfFunction(catalog_ptr_);
```

[↑ Back to docs](builtin_functions_impl_cpp_docs.md)

### `RegisterLessEqualsFunction`

```
    RegisterLessFunction(catalog_ptr_);
    RegisterLessEqualsFunction(catalog_ptr_);
    RegisterGreaterFunction(catalog_ptr_);
```

[↑ Back to docs](builtin_functions_impl_cpp_docs.md)

### `RegisterLessFunction`

```
    RegisterInEqualAliasFunction(catalog_ptr_);
    RegisterLessFunction(catalog_ptr_);
    RegisterLessEqualsFunction(catalog_ptr_);
```

[↑ Back to docs](builtin_functions_impl_cpp_docs.md)

### `RegisterLikeFunction`

```
    // like function
    RegisterLikeFunction(catalog_ptr_);
    RegisterNotLikeFunction(catalog_ptr_);
```

[↑ Back to docs](builtin_functions_impl_cpp_docs.md)

### `RegisterLogFunction`

```
    RegisterFloorFunction(catalog_ptr_);
    RegisterLogFunction(catalog_ptr_);
    RegisterIsnanFunction(catalog_ptr_);
```

[↑ Back to docs](builtin_functions_impl_cpp_docs.md)

### `RegisterLowerFunction`

```
    RegisterMd5Function(catalog_ptr_);
    RegisterLowerFunction(catalog_ptr_);
    RegisterUpperFunction(catalog_ptr_);
```

[↑ Back to docs](builtin_functions_impl_cpp_docs.md)

### `RegisterLtrimFunction`

```
    RegisterReverseFunction(catalog_ptr_);
    RegisterLtrimFunction(catalog_ptr_);
    RegisterRtrimFunction(catalog_ptr_);
```

[↑ Back to docs](builtin_functions_impl_cpp_docs.md)

### `RegisterMaxFunction`

```
    RegisterFirstFunction(catalog_ptr_);
    RegisterMaxFunction(catalog_ptr_);
    RegisterMinFunction(catalog_ptr_);
```

[↑ Back to docs](builtin_functions_impl_cpp_docs.md)

### `RegisterMd5Function`

```
    RegisterCharLengthFunction(catalog_ptr_);
    RegisterMd5Function(catalog_ptr_);
    RegisterLowerFunction(catalog_ptr_);
```

[↑ Back to docs](builtin_functions_impl_cpp_docs.md)

### `RegisterMinFunction`

```
    RegisterMaxFunction(catalog_ptr_);
    RegisterMinFunction(catalog_ptr_);
    RegisterSumFunction(catalog_ptr_);
```

[↑ Back to docs](builtin_functions_impl_cpp_docs.md)

### `RegisterMinuteFunction`

```
    RegisterHourFunction(catalog_ptr_);
    RegisterMinuteFunction(catalog_ptr_);
    RegisterSecondFunction(catalog_ptr_);
```

[↑ Back to docs](builtin_functions_impl_cpp_docs.md)

### `RegisterModuloFunction`

```
    RegisterDivFunction(catalog_ptr_);
    RegisterModuloFunction(catalog_ptr_);

```

[↑ Back to docs](builtin_functions_impl_cpp_docs.md)

### `RegisterMonthFunction`

```
    RegisterYearFunction(catalog_ptr_);
    RegisterMonthFunction(catalog_ptr_);
    RegisterDayFunction(catalog_ptr_);
```

[↑ Back to docs](builtin_functions_impl_cpp_docs.md)

### `RegisterMulFunction`

```
    AppendRegisterMinusFunction(catalog_ptr_);
    RegisterMulFunction(catalog_ptr_);
    RegisterDivFunction(catalog_ptr_);
```

[↑ Back to docs](builtin_functions_impl_cpp_docs.md)

### `RegisterNotFunction`

```
    RegisterOrFunction(catalog_ptr_);
    RegisterNotFunction(catalog_ptr_);

```

[↑ Back to docs](builtin_functions_impl_cpp_docs.md)

### `RegisterNotLikeFunction`

```
    RegisterLikeFunction(catalog_ptr_);
    RegisterNotLikeFunction(catalog_ptr_);

```

[↑ Back to docs](builtin_functions_impl_cpp_docs.md)

### `RegisterOrFunction`

```
    RegisterAndFunction(catalog_ptr_);
    RegisterOrFunction(catalog_ptr_);
    RegisterNotFunction(catalog_ptr_);
```

[↑ Back to docs](builtin_functions_impl_cpp_docs.md)

### `RegisterPositionFunction`

```
    RegisterTrimFunction(catalog_ptr_);
    RegisterPositionFunction(catalog_ptr_);

```

[↑ Back to docs](builtin_functions_impl_cpp_docs.md)

### `RegisterPowFunction`

```
    RegisterAbsFunction(catalog_ptr_);
    RegisterPowFunction(catalog_ptr_);
    RegisterSqrtFunction(catalog_ptr_);
```

[↑ Back to docs](builtin_functions_impl_cpp_docs.md)

### `RegisterQuarterFunction`

```
    RegisterEpochFunction(catalog_ptr_);
    RegisterQuarterFunction(catalog_ptr_);
    RegisterWeekdayFunction(catalog_ptr_);
```

[↑ Back to docs](builtin_functions_impl_cpp_docs.md)

### `RegisterRegexFunction`

```
    RegisterUpperFunction(catalog_ptr_);
    RegisterRegexFunction(catalog_ptr_);
    RegisterReverseFunction(catalog_ptr_);
```

[↑ Back to docs](builtin_functions_impl_cpp_docs.md)

### `RegisterReverseFunction`

```
    RegisterRegexFunction(catalog_ptr_);
    RegisterReverseFunction(catalog_ptr_);
    RegisterLtrimFunction(catalog_ptr_);
```

[↑ Back to docs](builtin_functions_impl_cpp_docs.md)

### `RegisterRoundFunction`

```
    RegisterSqrtFunction(catalog_ptr_);
    RegisterRoundFunction(catalog_ptr_);
    RegisterCeilFunction(catalog_ptr_);
```

[↑ Back to docs](builtin_functions_impl_cpp_docs.md)

### `RegisterRtrimFunction`

```
    RegisterLtrimFunction(catalog_ptr_);
    RegisterRtrimFunction(catalog_ptr_);
    RegisterTrimFunction(catalog_ptr_);
```

[↑ Back to docs](builtin_functions_impl_cpp_docs.md)

### `RegisterScalarFunction`

```
    RegisterAggregateFunction();
    RegisterScalarFunction();
    RegisterTableFunction();
```

[↑ Back to docs](builtin_functions_impl_cpp_docs.md)

### `RegisterSecondFunction`

```
    RegisterMinuteFunction(catalog_ptr_);
    RegisterSecondFunction(catalog_ptr_);
    RegisterDatePartFunction(catalog_ptr_);
```

[↑ Back to docs](builtin_functions_impl_cpp_docs.md)

### `RegisterSpecialFunction`

```
    RegisterTableFunction();
    RegisterSpecialFunction();
}
```

[↑ Back to docs](builtin_functions_impl_cpp_docs.md)

### `RegisterSqrtFunction`

```
    RegisterPowFunction(catalog_ptr_);
    RegisterSqrtFunction(catalog_ptr_);
    RegisterRoundFunction(catalog_ptr_);
```

[↑ Back to docs](builtin_functions_impl_cpp_docs.md)

### `RegisterSubstringFunction`

```
    // string functions
    RegisterSubstringFunction(catalog_ptr_);
    RegisterCharLengthFunction(catalog_ptr_);
```

[↑ Back to docs](builtin_functions_impl_cpp_docs.md)

### `RegisterSubtractFunction`

```
    AppendRegisterPlusFunction(catalog_ptr_);
    RegisterSubtractFunction(catalog_ptr_);
    AppendRegisterMinusFunction(catalog_ptr_);
```

[↑ Back to docs](builtin_functions_impl_cpp_docs.md)

### `RegisterSumFunction`

```
    RegisterMinFunction(catalog_ptr_);
    RegisterSumFunction(catalog_ptr_);
}
```

[↑ Back to docs](builtin_functions_impl_cpp_docs.md)

### `RegisterTableFunction`

```
    RegisterScalarFunction();
    RegisterTableFunction();
    RegisterSpecialFunction();
```

[↑ Back to docs](builtin_functions_impl_cpp_docs.md)

### `RegisterTrimFunction`

```
    RegisterRtrimFunction(catalog_ptr_);
    RegisterTrimFunction(catalog_ptr_);
    RegisterPositionFunction(catalog_ptr_);
```

[↑ Back to docs](builtin_functions_impl_cpp_docs.md)

### `RegisterTruncFunction`

```
    RegisterIsfiniteFunction(catalog_ptr_);
    RegisterTruncFunction(catalog_ptr_);
    // register comparison operator
```

[↑ Back to docs](builtin_functions_impl_cpp_docs.md)

### `RegisterUpperFunction`

```
    RegisterLowerFunction(catalog_ptr_);
    RegisterUpperFunction(catalog_ptr_);
    RegisterRegexFunction(catalog_ptr_);
```

[↑ Back to docs](builtin_functions_impl_cpp_docs.md)

### `RegisterWeekOfYearFunction`

```
    RegisterWeekdayFunction(catalog_ptr_);
    RegisterWeekOfYearFunction(catalog_ptr_);

```

[↑ Back to docs](builtin_functions_impl_cpp_docs.md)

### `RegisterWeekdayFunction`

```
    RegisterQuarterFunction(catalog_ptr_);
    RegisterWeekdayFunction(catalog_ptr_);
    RegisterWeekOfYearFunction(catalog_ptr_);
```

[↑ Back to docs](builtin_functions_impl_cpp_docs.md)

### `RegisterYearFunction`

```
    RegisterCenturyFunction(catalog_ptr_);
    RegisterYearFunction(catalog_ptr_);
    RegisterMonthFunction(catalog_ptr_);
```

[↑ Back to docs](builtin_functions_impl_cpp_docs.md)

### `regex`

```
import :upper;
import :regex;
import :reverse;
```

[↑ Back to docs](builtin_functions_impl_cpp_docs.md)

### `register`

```
    RegisterTruncFunction(catalog_ptr_);
    // register comparison operator
    RegisterEqualsFunction(catalog_ptr_);
```

[↑ Back to docs](builtin_functions_impl_cpp_docs.md)

### `required`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](builtin_functions_impl_cpp_docs.md)

### `reserved`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](builtin_functions_impl_cpp_docs.md)

### `reverse`

```
import :regex;
import :reverse;
import :ltrim;
```

[↑ Back to docs](builtin_functions_impl_cpp_docs.md)

### `rights`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](builtin_functions_impl_cpp_docs.md)

### `round`

```
import :sqrt;
import :round;
import :ceil;
```

[↑ Back to docs](builtin_functions_impl_cpp_docs.md)

### `row_function`

```

    std::shared_ptr<SpecialFunction> row_function =
        std::make_shared<SpecialFunction>("ROW_ID", DataType(LogicalType::kBigInt), 1, SpecialTyp...
```

[↑ Back to docs](builtin_functions_impl_cpp_docs.md)

### `rtrim`

```
import :ltrim;
import :rtrim;
import :trim;
```

[↑ Back to docs](builtin_functions_impl_cpp_docs.md)


## S

### `SCORE`

```
    std::shared_ptr<SpecialFunction> score_function =
        std::make_shared<SpecialFunction>("SCORE", DataType(LogicalType::kFloat), 4, SpecialType...
```

[↑ Back to docs](builtin_functions_impl_cpp_docs.md)

### `SCORE_FACTORS`

```
    std::shared_ptr<SpecialFunction> score_factors_function =
        std::make_shared<SpecialFunction>("SCORE_FACTORS", DataType(LogicalType::kVarcha...
```

[↑ Back to docs](builtin_functions_impl_cpp_docs.md)

### `SIMILARITY`

```
    std::shared_ptr<SpecialFunction> similarity_function =
        std::make_shared<SpecialFunction>("SIMILARITY", DataType(LogicalType::kFloat), 3, S...
```

[↑ Back to docs](builtin_functions_impl_cpp_docs.md)

### `SIMILARITY_FACTORS`

```
    std::shared_ptr<SpecialFunction> similarity_factors_function =
        std::make_shared<SpecialFunction>("SIMILARITY_FACTORS", DataType(LogicalTyp...
```

[↑ Back to docs](builtin_functions_impl_cpp_docs.md)

### `See`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](builtin_functions_impl_cpp_docs.md)

### `SpecialFunction`

```
    RegisterTableFunction();
    RegisterSpecialFunction();
}
```

[↑ Back to docs](builtin_functions_impl_cpp_docs.md)

### `SpecialType`

```
    std::shared_ptr<SpecialFunction> row_function =
        std::make_shared<SpecialFunction>("ROW_ID", DataType(LogicalType::kBigInt), 1, SpecialType...
```

[↑ Back to docs](builtin_functions_impl_cpp_docs.md)

### `score_factors_function`

```

    std::shared_ptr<SpecialFunction> score_factors_function =
        std::make_shared<SpecialFunction>("SCORE_FACTORS", DataType(LogicalType::kVarch...
```

[↑ Back to docs](builtin_functions_impl_cpp_docs.md)

### `score_function`

```

    std::shared_ptr<SpecialFunction> score_function =
        std::make_shared<SpecialFunction>("SCORE", DataType(LogicalType::kFloat), 4, SpecialTyp...
```

[↑ Back to docs](builtin_functions_impl_cpp_docs.md)

### `second`

```
import :minute;
import :second;
import :date_part;
```

[↑ Back to docs](builtin_functions_impl_cpp_docs.md)

### `set`

```
void BuiltinFunctions::RegisterScalarFunction() {
    // Insert the function set into catalog

```

[↑ Back to docs](builtin_functions_impl_cpp_docs.md)

### `shared_ptr`

```

    std::shared_ptr<SpecialFunction> row_function =
        std::make_shared<SpecialFunction>("ROW_ID", DataType(LogicalType::kBigInt), 1, SpecialTyp...
```

[↑ Back to docs](builtin_functions_impl_cpp_docs.md)

### `similarity_factors_function`

```

    std::shared_ptr<SpecialFunction> similarity_factors_function =
        std::make_shared<SpecialFunction>("SIMILARITY_FACTORS", DataType(LogicalTy...
```

[↑ Back to docs](builtin_functions_impl_cpp_docs.md)

### `similarity_function`

```

    std::shared_ptr<SpecialFunction> similarity_function =
        std::make_shared<SpecialFunction>("SIMILARITY", DataType(LogicalType::kFloat), 3, ...
```

[↑ Back to docs](builtin_functions_impl_cpp_docs.md)

### `software`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](builtin_functions_impl_cpp_docs.md)

### `special_function`

```
import :default_values;
import :special_function;
import :trunc;
```

[↑ Back to docs](builtin_functions_impl_cpp_docs.md)

### `specific`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](builtin_functions_impl_cpp_docs.md)

### `sqrt`

```
import :abs;
import :sqrt;
import :round;
```

[↑ Back to docs](builtin_functions_impl_cpp_docs.md)

### `std`

```

    std::shared_ptr<SpecialFunction> row_function =
        std::make_shared<SpecialFunction>("ROW_ID", DataType(LogicalType::kBigInt), 1, SpecialTyp...
```

[↑ Back to docs](builtin_functions_impl_cpp_docs.md)

### `string`

```
import :pow;
import :substring;
import :subtract;
```

[↑ Back to docs](builtin_functions_impl_cpp_docs.md)

### `substring`

```
import :pow;
import :substring;
import :subtract;
```

[↑ Back to docs](builtin_functions_impl_cpp_docs.md)

### `subtract`

```
import :substring;
import :subtract;
import :char_length;
```

[↑ Back to docs](builtin_functions_impl_cpp_docs.md)

### `sum`

```
import :min;
import :sum;
import :add;
```

[↑ Back to docs](builtin_functions_impl_cpp_docs.md)


## T

### `the`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](builtin_functions_impl_cpp_docs.md)

### `this`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](builtin_functions_impl_cpp_docs.md)

### `time`

```
import :current_date;
import :current_time;
import :current_timestamp;
```

[↑ Back to docs](builtin_functions_impl_cpp_docs.md)

### `trim`

```
import :reverse;
import :ltrim;
import :rtrim;
```

[↑ Back to docs](builtin_functions_impl_cpp_docs.md)

### `trunc`

```
import :special_function;
import :trunc;
import :fixed_dimensional_encoding;
```

[↑ Back to docs](builtin_functions_impl_cpp_docs.md)


## U

### `Unless`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](builtin_functions_impl_cpp_docs.md)

### `under`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](builtin_functions_impl_cpp_docs.md)

### `upper`

```
import :lower;
import :upper;
import :regex;
```

[↑ Back to docs](builtin_functions_impl_cpp_docs.md)

### `use`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](builtin_functions_impl_cpp_docs.md)


## V

### `Version`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](builtin_functions_impl_cpp_docs.md)

### `void`

```

void BuiltinFunctions::Init() {
    RegisterAggregateFunction();
```

[↑ Back to docs](builtin_functions_impl_cpp_docs.md)


## W

### `WARRANTIES`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](builtin_functions_impl_cpp_docs.md)

### `WITHOUT`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](builtin_functions_impl_cpp_docs.md)

### `week_of_year`

```
import :weekday;
import :week_of_year;
import :quarter;
```

[↑ Back to docs](builtin_functions_impl_cpp_docs.md)

### `weekday`

```
import :epoch;
import :weekday;
import :week_of_year;
```

[↑ Back to docs](builtin_functions_impl_cpp_docs.md)

### `with`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](builtin_functions_impl_cpp_docs.md)

### `writing`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](builtin_functions_impl_cpp_docs.md)

### `www`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](builtin_functions_impl_cpp_docs.md)


## Y

### `You`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](builtin_functions_impl_cpp_docs.md)

### `year`

```
import :century;
import :year;
import :month;
```

[↑ Back to docs](builtin_functions_impl_cpp_docs.md)

### `you`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](builtin_functions_impl_cpp_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
