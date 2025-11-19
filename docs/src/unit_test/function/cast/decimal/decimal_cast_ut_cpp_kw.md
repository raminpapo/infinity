# Keywords Index: decimal_cast_ut.cpp

**Source:** `src/unit_test/function/cast/decimal/decimal_cast_ut.cpp`
**Total Keywords:** 131

---


## A

### `ANY`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](decimal_cast_ut_cpp_docs.md)

### `All`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](decimal_cast_ut_cpp_docs.md)

### `Apache`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](decimal_cast_ut_cpp_docs.md)

### `aggregate_function`

```
import :function_set;
import :aggregate_function_set;
import :aggregate_function;
```

[↑ Back to docs](decimal_cast_ut_cpp_docs.md)

### `aggregate_function_set`

```
import :function_set;
import :aggregate_function_set;
import :aggregate_function;
```

[↑ Back to docs](decimal_cast_ut_cpp_docs.md)

### `agreed`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](decimal_cast_ut_cpp_docs.md)

### `and`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](decimal_cast_ut_cpp_docs.md)

### `apache`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](decimal_cast_ut_cpp_docs.md)

### `applicable`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](decimal_cast_ut_cpp_docs.md)


## B

### `BASIS`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](decimal_cast_ut_cpp_docs.md)

### `BaseTest`

```

class DecimalCastTest : public BaseTest {};

```

[↑ Back to docs](decimal_cast_ut_cpp_docs.md)

### `BigIntT`

```

    // DecimalT to BigIntT, throw exception
    {
```

[↑ Back to docs](decimal_cast_ut_cpp_docs.md)

### `BindDecimalCast`

```
        DataType target_type(LogicalType::kTinyInt);
        EXPECT_THROW_WITHOUT_STACKTRACE(BindDecimalCast<DecimalT>(source_type, target_type), Unre...
```

[↑ Back to docs](decimal_cast_ut_cpp_docs.md)

### `base_test`

```

import :ut.base_test;
import :infinity_exception;
```

[↑ Back to docs](decimal_cast_ut_cpp_docs.md)

### `bigint`

```
    }
    // cast decimal column vector to bigint column vector
    {
```

[↑ Back to docs](decimal_cast_ut_cpp_docs.md)

### `bound_cast_func`

```
import :decimal_cast;
import :bound_cast_func;

```

[↑ Back to docs](decimal_cast_ut_cpp_docs.md)


## C

### `CONDITIONS`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](decimal_cast_ut_cpp_docs.md)

### `Copyright`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](decimal_cast_ut_cpp_docs.md)

### `cast`

```

module infinity_core:ut.decimal_cast;

```

[↑ Back to docs](decimal_cast_ut_cpp_docs.md)

### `cast_table`

```
import :data_block;
import :cast_table;
import :column_vector;
```

[↑ Back to docs](decimal_cast_ut_cpp_docs.md)

### `class`

```

class DecimalCastTest : public BaseTest {};

```

[↑ Back to docs](decimal_cast_ut_cpp_docs.md)

### `column`

```
import :function;
import :column_expression;
import :value;
```

[↑ Back to docs](decimal_cast_ut_cpp_docs.md)

### `column_expression`

```
import :function;
import :column_expression;
import :value;
```

[↑ Back to docs](decimal_cast_ut_cpp_docs.md)

### `column_vector`

```
import :cast_table;
import :column_vector;
import :decimal_cast;
```

[↑ Back to docs](decimal_cast_ut_cpp_docs.md)

### `compliance`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](decimal_cast_ut_cpp_docs.md)

### `copy`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](decimal_cast_ut_cpp_docs.md)


## D

### `DataType`

```
    {
        DataType source_type(LogicalType::kDecimal);
        DataType target_type(LogicalType::kTinyInt);
```

[↑ Back to docs](decimal_cast_ut_cpp_docs.md)

### `DecimalCastTest`

```

class DecimalCastTest : public BaseTest {};

```

[↑ Back to docs](decimal_cast_ut_cpp_docs.md)

### `DecimalT`

```

    // DecimalT to TinyIntT, throw exception
    {
```

[↑ Back to docs](decimal_cast_ut_cpp_docs.md)

### `DecimalTryCastToFixlen`

```
        TinyIntT target;
        EXPECT_THROW_WITHOUT_STACKTRACE(DecimalTryCastToFixlen::Run(source, target), UnrecoverableException);
    }
```

[↑ Back to docs](decimal_cast_ut_cpp_docs.md)

### `DecimalTryCastToVarlen`

```
        VarcharT target;
        EXPECT_THROW_WITHOUT_STACKTRACE(DecimalTryCastToVarlen::Run(source, target, nullptr), UnrecoverableException);
    }
```

[↑ Back to docs](decimal_cast_ut_cpp_docs.md)

### `DoubleT`

```

    // DecimalT to DoubleT, throw exception
    {
```

[↑ Back to docs](decimal_cast_ut_cpp_docs.md)

### `data_block`

```
import :default_values;
import :data_block;
import :cast_table;
```

[↑ Back to docs](decimal_cast_ut_cpp_docs.md)

### `data_type`

```
import logical_type;
import data_type;

```

[↑ Back to docs](decimal_cast_ut_cpp_docs.md)

### `decimal`

```

module infinity_core:ut.decimal_cast;

```

[↑ Back to docs](decimal_cast_ut_cpp_docs.md)

### `decimal_cast`

```

module infinity_core:ut.decimal_cast;

```

[↑ Back to docs](decimal_cast_ut_cpp_docs.md)

### `decimal_cast0`

```

TEST_F(DecimalCastTest, decimal_cast0) {
    using namespace infinity;
```

[↑ Back to docs](decimal_cast_ut_cpp_docs.md)

### `decimal_cast1`

```

TEST_F(DecimalCastTest, decimal_cast1) {
    using namespace infinity;
```

[↑ Back to docs](decimal_cast_ut_cpp_docs.md)

### `default_values`

```
import :value;
import :default_values;
import :data_block;
```

[↑ Back to docs](decimal_cast_ut_cpp_docs.md)

### `distributed`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](decimal_cast_ut_cpp_docs.md)

### `double`

```
    }
    // cast decimal column vector to double column vector
    {
```

[↑ Back to docs](decimal_cast_ut_cpp_docs.md)


## E

### `EXPECT_THROW_WITHOUT_STACKTRACE`

```
        TinyIntT target;
        EXPECT_THROW_WITHOUT_STACKTRACE(DecimalTryCastToFixlen::Run(source, target), UnrecoverableException);
    }
```

[↑ Back to docs](decimal_cast_ut_cpp_docs.md)

### `either`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](decimal_cast_ut_cpp_docs.md)

### `except`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](decimal_cast_ut_cpp_docs.md)

### `exception`

```
import :ut.base_test;
import :infinity_exception;
import third_party;
```

[↑ Back to docs](decimal_cast_ut_cpp_docs.md)

### `express`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](decimal_cast_ut_cpp_docs.md)


## F

### `FloatT`

```

    // DecimalT to FloatT, throw exception
    {
```

[↑ Back to docs](decimal_cast_ut_cpp_docs.md)

### `file`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](decimal_cast_ut_cpp_docs.md)

### `float`

```
    }
    // cast decimal column vector to float column vector
    {
```

[↑ Back to docs](decimal_cast_ut_cpp_docs.md)

### `for`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](decimal_cast_ut_cpp_docs.md)

### `function`

```
import :infinity_context;
import :function_set;
import :aggregate_function_set;
```

[↑ Back to docs](decimal_cast_ut_cpp_docs.md)

### `function_set`

```
import :infinity_context;
import :function_set;
import :aggregate_function_set;
```

[↑ Back to docs](decimal_cast_ut_cpp_docs.md)


## G

### `global_resource_usage`

```

import global_resource_usage;
import internal_types;
```

[↑ Back to docs](decimal_cast_ut_cpp_docs.md)

### `governing`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](decimal_cast_ut_cpp_docs.md)

### `gtest_expand`

```

#include "unit_test/gtest_expand.h"

```

[↑ Back to docs](decimal_cast_ut_cpp_docs.md)


## H

### `HugeIntT`

```

    // DecimalT to HugeIntT, throw exception
    {
```

[↑ Back to docs](decimal_cast_ut_cpp_docs.md)

### `https`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](decimal_cast_ut_cpp_docs.md)

### `hugeint`

```
    }
    // cast decimal column vector to hugeint column vector
    {
```

[↑ Back to docs](decimal_cast_ut_cpp_docs.md)


## I

### `Inc`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](decimal_cast_ut_cpp_docs.md)

### `InfiniFlow`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](decimal_cast_ut_cpp_docs.md)

### `IntegerT`

```

    // DecimalT to IntegerT, throw exception
    {
```

[↑ Back to docs](decimal_cast_ut_cpp_docs.md)

### `implied`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](decimal_cast_ut_cpp_docs.md)

### `import`

```

import :ut.base_test;
import :infinity_exception;
```

[↑ Back to docs](decimal_cast_ut_cpp_docs.md)

### `include`

```

#include "unit_test/gtest_expand.h"

```

[↑ Back to docs](decimal_cast_ut_cpp_docs.md)

### `infinity`

```

module infinity_core:ut.decimal_cast;

```

[↑ Back to docs](decimal_cast_ut_cpp_docs.md)

### `infinity_context`

```
import :logger;
import :infinity_context;
import :function_set;
```

[↑ Back to docs](decimal_cast_ut_cpp_docs.md)

### `infinity_core`

```

module infinity_core:ut.decimal_cast;

```

[↑ Back to docs](decimal_cast_ut_cpp_docs.md)

### `infinity_exception`

```
import :ut.base_test;
import :infinity_exception;
import third_party;
```

[↑ Back to docs](decimal_cast_ut_cpp_docs.md)

### `int`

```
import global_resource_usage;
import internal_types;
import logical_type;
```

[↑ Back to docs](decimal_cast_ut_cpp_docs.md)

### `integer`

```
    }
    // cast decimal column vector to integer column vector
    {
```

[↑ Back to docs](decimal_cast_ut_cpp_docs.md)

### `internal_types`

```
import global_resource_usage;
import internal_types;
import logical_type;
```

[↑ Back to docs](decimal_cast_ut_cpp_docs.md)


## K

### `KIND`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](decimal_cast_ut_cpp_docs.md)


## L

### `LICENSE`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](decimal_cast_ut_cpp_docs.md)

### `License`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](decimal_cast_ut_cpp_docs.md)

### `Licensed`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](decimal_cast_ut_cpp_docs.md)

### `LogicalType`

```
    {
        DataType source_type(LogicalType::kDecimal);
        DataType target_type(LogicalType::kTinyInt);
```

[↑ Back to docs](decimal_cast_ut_cpp_docs.md)

### `language`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](decimal_cast_ut_cpp_docs.md)

### `law`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](decimal_cast_ut_cpp_docs.md)

### `licenses`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](decimal_cast_ut_cpp_docs.md)

### `limitations`

```
// See the License for the specific language governing permissions and
// limitations under the License.

```

[↑ Back to docs](decimal_cast_ut_cpp_docs.md)

### `logger`

```
import third_party;
import :logger;
import :infinity_context;
```

[↑ Back to docs](decimal_cast_ut_cpp_docs.md)

### `logical_type`

```
import internal_types;
import logical_type;
import data_type;
```

[↑ Back to docs](decimal_cast_ut_cpp_docs.md)


## M

### `may`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](decimal_cast_ut_cpp_docs.md)

### `module`

```

module;

```

[↑ Back to docs](decimal_cast_ut_cpp_docs.md)


## N

### `namespace`

```

using namespace infinity;

```

[↑ Back to docs](decimal_cast_ut_cpp_docs.md)

### `not`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](decimal_cast_ut_cpp_docs.md)

### `nullptr`

```
        VarcharT target;
        EXPECT_THROW_WITHOUT_STACKTRACE(DecimalTryCastToVarlen::Run(source, target, nullptr), UnrecoverableException);
    }
```

[↑ Back to docs](decimal_cast_ut_cpp_docs.md)


## O

### `obtain`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](decimal_cast_ut_cpp_docs.md)

### `org`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](decimal_cast_ut_cpp_docs.md)

### `other`

```

    // cast decimal column vector to other type column vector
    {
```

[↑ Back to docs](decimal_cast_ut_cpp_docs.md)


## P

### `permissions`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](decimal_cast_ut_cpp_docs.md)

### `public`

```

class DecimalCastTest : public BaseTest {};

```

[↑ Back to docs](decimal_cast_ut_cpp_docs.md)


## R

### `Run`

```
        TinyIntT target;
        EXPECT_THROW_WITHOUT_STACKTRACE(DecimalTryCastToFixlen::Run(source, target), UnrecoverableException);
    }
```

[↑ Back to docs](decimal_cast_ut_cpp_docs.md)

### `required`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](decimal_cast_ut_cpp_docs.md)

### `reserved`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](decimal_cast_ut_cpp_docs.md)

### `rights`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](decimal_cast_ut_cpp_docs.md)


## S

### `See`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](decimal_cast_ut_cpp_docs.md)

### `SmallIntT`

```

    // DecimalT to SmallIntT, throw exception
    {
```

[↑ Back to docs](decimal_cast_ut_cpp_docs.md)

### `small`

```
    }
    // cast decimal column vector to small int column vector
    {
```

[↑ Back to docs](decimal_cast_ut_cpp_docs.md)

### `software`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](decimal_cast_ut_cpp_docs.md)

### `source`

```

import global_resource_usage;
import internal_types;
```

[↑ Back to docs](decimal_cast_ut_cpp_docs.md)

### `source_type`

```
    {
        DataType source_type(LogicalType::kDecimal);
        DataType target_type(LogicalType::kTinyInt);
```

[↑ Back to docs](decimal_cast_ut_cpp_docs.md)

### `specific`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](decimal_cast_ut_cpp_docs.md)


## T

### `TEST_F`

```

TEST_F(DecimalCastTest, decimal_cast0) {
    using namespace infinity;
```

[↑ Back to docs](decimal_cast_ut_cpp_docs.md)

### `TinyIntT`

```

    // DecimalT to TinyIntT, throw exception
    {
```

[↑ Back to docs](decimal_cast_ut_cpp_docs.md)

### `target`

```
        DecimalT source;
        TinyIntT target;
        EXPECT_THROW_WITHOUT_STACKTRACE(DecimalTryCastToFixlen::Run(source, target), UnrecoverableEx...
```

[↑ Back to docs](decimal_cast_ut_cpp_docs.md)

### `target_type`

```
        DataType source_type(LogicalType::kDecimal);
        DataType target_type(LogicalType::kTinyInt);
        EXPECT_THROW_WITHOUT_STACKTRACE(Bind...
```

[↑ Back to docs](decimal_cast_ut_cpp_docs.md)

### `the`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](decimal_cast_ut_cpp_docs.md)

### `third_party`

```
import :infinity_exception;
import third_party;
import :logger;
```

[↑ Back to docs](decimal_cast_ut_cpp_docs.md)

### `this`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](decimal_cast_ut_cpp_docs.md)

### `throw`

```

    // DecimalT to TinyIntT, throw exception
    {
```

[↑ Back to docs](decimal_cast_ut_cpp_docs.md)

### `tiny`

```

    // cast decimal column vector to tiny int column vector
    {
```

[↑ Back to docs](decimal_cast_ut_cpp_docs.md)

### `type`

```
import global_resource_usage;
import internal_types;
import logical_type;
```

[↑ Back to docs](decimal_cast_ut_cpp_docs.md)


## U

### `Unless`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](decimal_cast_ut_cpp_docs.md)

### `UnrecoverableException`

```
        TinyIntT target;
        EXPECT_THROW_WITHOUT_STACKTRACE(DecimalTryCastToFixlen::Run(source, target), UnrecoverableException);
    }
```

[↑ Back to docs](decimal_cast_ut_cpp_docs.md)

### `under`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](decimal_cast_ut_cpp_docs.md)

### `unit_test`

```

#include "unit_test/gtest_expand.h"

```

[↑ Back to docs](decimal_cast_ut_cpp_docs.md)

### `use`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](decimal_cast_ut_cpp_docs.md)

### `using`

```

using namespace infinity;

```

[↑ Back to docs](decimal_cast_ut_cpp_docs.md)


## V

### `VarcharT`

```

    // DecimalT to VarcharT, throw exception
    {
```

[↑ Back to docs](decimal_cast_ut_cpp_docs.md)

### `Version`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](decimal_cast_ut_cpp_docs.md)

### `value`

```
import :column_expression;
import :value;
import :default_values;
```

[↑ Back to docs](decimal_cast_ut_cpp_docs.md)

### `varchar`

```
    }
    // cast decimal column vector to varchar column vector
    {
```

[↑ Back to docs](decimal_cast_ut_cpp_docs.md)

### `vector`

```
import :cast_table;
import :column_vector;
import :decimal_cast;
```

[↑ Back to docs](decimal_cast_ut_cpp_docs.md)


## W

### `WARRANTIES`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](decimal_cast_ut_cpp_docs.md)

### `WITHOUT`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](decimal_cast_ut_cpp_docs.md)

### `with`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](decimal_cast_ut_cpp_docs.md)

### `writing`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](decimal_cast_ut_cpp_docs.md)

### `www`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](decimal_cast_ut_cpp_docs.md)


## Y

### `You`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](decimal_cast_ut_cpp_docs.md)

### `you`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](decimal_cast_ut_cpp_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
