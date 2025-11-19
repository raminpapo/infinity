# Keywords Index: hugeint_cast_ut.cpp

**Source:** `src/unit_test/function/cast/integer_cast/hugeint_cast_ut.cpp`
**Total Keywords:** 171

---


## A

### `ANY`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](hugeint_cast_ut_cpp_docs.md)

### `All`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](hugeint_cast_ut_cpp_docs.md)

### `Apache`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](hugeint_cast_ut_cpp_docs.md)

### `AppendValue`

```
        Value v = Value::MakeHugeInt(HugeIntT(i, i));
        col_source->AppendValue(v);
        Value vx = col_source->GetValueByIndex(i);
```

[↑ Back to docs](hugeint_cast_ut_cpp_docs.md)

### `aggregate_function`

```
import :function_set;
import :aggregate_function_set;
import :aggregate_function;
```

[↑ Back to docs](hugeint_cast_ut_cpp_docs.md)

### `aggregate_function_set`

```
import :function_set;
import :aggregate_function_set;
import :aggregate_function;
```

[↑ Back to docs](hugeint_cast_ut_cpp_docs.md)

### `agreed`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](hugeint_cast_ut_cpp_docs.md)

### `and`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](hugeint_cast_ut_cpp_docs.md)

### `apache`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](hugeint_cast_ut_cpp_docs.md)

### `applicable`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](hugeint_cast_ut_cpp_docs.md)

### `auto`

```
        std::shared_ptr<DataType> target_type = std::make_shared<DataType>(LogicalType::kTinyInt);
        auto hugeint2tiny_ptr = BindIntegerCast<Hug...
```

[↑ Back to docs](hugeint_cast_ut_cpp_docs.md)


## B

### `BASIS`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](hugeint_cast_ut_cpp_docs.md)

### `BaseTest`

```
using namespace infinity;
class HugeIntCastTest : public BaseTest {};

```

[↑ Back to docs](hugeint_cast_ut_cpp_docs.md)

### `BigIntT`

```
        HugeIntT source(std::numeric_limits<i64>::max(), std::numeric_limits<i64>::max());
        BigIntT target;
        EXPECT_THROW_WITHOUT_STACKT...
```

[↑ Back to docs](hugeint_cast_ut_cpp_docs.md)

### `BindIntegerCast`

```
        std::shared_ptr<DataType> target_type = std::make_shared<DataType>(LogicalType::kTinyInt);
        auto hugeint2tiny_ptr = BindIntegerCast<Hug...
```

[↑ Back to docs](hugeint_cast_ut_cpp_docs.md)

### `base_test`

```

import :ut.base_test;
import :infinity_exception;
```

[↑ Back to docs](hugeint_cast_ut_cpp_docs.md)

### `big`

```

    // cast big int column vector to int column vector
    {
```

[↑ Back to docs](hugeint_cast_ut_cpp_docs.md)

### `big2decimal_ptr`

```
        std::shared_ptr<DataType> target_type = std::make_shared<DataType>(LogicalType::kDecimal);
        auto big2decimal_ptr = BindIntegerCast<BigI...
```

[↑ Back to docs](hugeint_cast_ut_cpp_docs.md)

### `bound_cast_func`

```
import :integer_cast;
import :bound_cast_func;

```

[↑ Back to docs](hugeint_cast_ut_cpp_docs.md)


## C

### `CONDITIONS`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](hugeint_cast_ut_cpp_docs.md)

### `CastParameters`

```

        CastParameters cast_parameters;
        EXPECT_THROW_WITHOUT_STACKTRACE(hugeint2tiny_ptr.function(col_source, col_target, DEFAULT_VECTOR_SIZE...
```

[↑ Back to docs](hugeint_cast_ut_cpp_docs.md)

### `ColumnVector`

```
        std::shared_ptr<DataType> data_type = std::make_shared<DataType>(LogicalType::kVarchar);
        std::shared_ptr<ColumnVector> col_varchar_ptr...
```

[↑ Back to docs](hugeint_cast_ut_cpp_docs.md)

### `Copyright`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](hugeint_cast_ut_cpp_docs.md)

### `cast`

```

module infinity_core:ut.hugeint_cast;

```

[↑ Back to docs](hugeint_cast_ut_cpp_docs.md)

### `cast_parameters`

```

        CastParameters cast_parameters;
        EXPECT_THROW_WITHOUT_STACKTRACE(hugeint2tiny_ptr.function(col_source, col_target, DEFAULT_VECTOR_SIZE...
```

[↑ Back to docs](hugeint_cast_ut_cpp_docs.md)

### `cast_table`

```
import :data_block;
import :cast_table;
import :column_vector;
```

[↑ Back to docs](hugeint_cast_ut_cpp_docs.md)

### `class`

```
using namespace infinity;
class HugeIntCastTest : public BaseTest {};

```

[↑ Back to docs](hugeint_cast_ut_cpp_docs.md)

### `col_source`

```

    std::shared_ptr<ColumnVector> col_source = std::make_shared<ColumnVector>(source_type);
    col_source->Initialize();
```

[↑ Back to docs](hugeint_cast_ut_cpp_docs.md)

### `col_target`

```

        std::shared_ptr<ColumnVector> col_target = std::make_shared<ColumnVector>(target_type);
        col_target->Initialize();
```

[↑ Back to docs](hugeint_cast_ut_cpp_docs.md)

### `col_varchar_ptr`

```
        std::shared_ptr<DataType> data_type = std::make_shared<DataType>(LogicalType::kVarchar);
        std::shared_ptr<ColumnVector> col_varchar_ptr...
```

[↑ Back to docs](hugeint_cast_ut_cpp_docs.md)

### `column`

```
import :function;
import :column_expression;
import :value;
```

[↑ Back to docs](hugeint_cast_ut_cpp_docs.md)

### `column_expression`

```
import :function;
import :column_expression;
import :value;
```

[↑ Back to docs](hugeint_cast_ut_cpp_docs.md)

### `column_vector`

```
import :cast_table;
import :column_vector;
import :integer_cast;
```

[↑ Back to docs](hugeint_cast_ut_cpp_docs.md)

### `compliance`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](hugeint_cast_ut_cpp_docs.md)

### `copy`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](hugeint_cast_ut_cpp_docs.md)


## D

### `DEFAULT_VECTOR_SIZE`

```

    for (i64 i = 0; i < DEFAULT_VECTOR_SIZE; ++i) {
        Value v = Value::MakeHugeInt(HugeIntT(i, i));
```

[↑ Back to docs](hugeint_cast_ut_cpp_docs.md)

### `DataType`

```

        std::shared_ptr<DataType> data_type = std::make_shared<DataType>(LogicalType::kVarchar);
        std::shared_ptr<ColumnVector> col_varchar_pt...
```

[↑ Back to docs](hugeint_cast_ut_cpp_docs.md)

### `Date`

```
    }
    // HugeInt to Date, throw exception
    {
```

[↑ Back to docs](hugeint_cast_ut_cpp_docs.md)

### `DateT`

```
        HugeIntT source{0, 0};
        DateT target{0};

```

[↑ Back to docs](hugeint_cast_ut_cpp_docs.md)

### `DecimalT`

```
        HugeIntT source(std::numeric_limits<i64>::max(), std::numeric_limits<i64>::max());
        DecimalT target;
        EXPECT_THROW_WITHOUT_STACK...
```

[↑ Back to docs](hugeint_cast_ut_cpp_docs.md)

### `DoubleT`

```
        HugeIntT source(std::numeric_limits<i64>::max(), std::numeric_limits<i64>::max());
        DoubleT target;
        EXPECT_THROW_WITHOUT_STACKT...
```

[↑ Back to docs](hugeint_cast_ut_cpp_docs.md)

### `data_block`

```
import :default_values;
import :data_block;
import :cast_table;
```

[↑ Back to docs](hugeint_cast_ut_cpp_docs.md)

### `data_type`

```
import logical_type;
import data_type;

```

[↑ Back to docs](hugeint_cast_ut_cpp_docs.md)

### `decimal`

```

    // cast big int column vector to decimal column vector
    {
```

[↑ Back to docs](hugeint_cast_ut_cpp_docs.md)

### `default_values`

```
import :value;
import :default_values;
import :data_block;
```

[↑ Back to docs](hugeint_cast_ut_cpp_docs.md)

### `distributed`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](hugeint_cast_ut_cpp_docs.md)

### `double`

```

    // cast hugeint column vector to double column vector
    {
```

[↑ Back to docs](hugeint_cast_ut_cpp_docs.md)


## E

### `EXPECT_EQ`

```
        Value vx = col_source->GetValueByIndex(i);
        EXPECT_EQ(vx.type().type(), LogicalType::kHugeInt);
        EXPECT_EQ(vx.value_.huge_int, H...
```

[↑ Back to docs](hugeint_cast_ut_cpp_docs.md)

### `EXPECT_NE`

```
        auto hugeint2tiny_ptr = BindIntegerCast<HugeIntT>(*source_type, *target_type);
        EXPECT_NE(hugeint2tiny_ptr.function, nullptr);

```

[↑ Back to docs](hugeint_cast_ut_cpp_docs.md)

### `EXPECT_THROW_WITHOUT_STACKTRACE`

```

        EXPECT_THROW_WITHOUT_STACKTRACE(IntegerTryCastToFixlen::Run(source, target), UnrecoverableException);
    }
```

[↑ Back to docs](hugeint_cast_ut_cpp_docs.md)

### `either`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](hugeint_cast_ut_cpp_docs.md)

### `except`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](hugeint_cast_ut_cpp_docs.md)

### `exception`

```
import :ut.base_test;
import :infinity_exception;
import third_party;
```

[↑ Back to docs](hugeint_cast_ut_cpp_docs.md)

### `express`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](hugeint_cast_ut_cpp_docs.md)


## F

### `FloatT`

```
        HugeIntT source(std::numeric_limits<i64>::max(), std::numeric_limits<i64>::max());
        FloatT target;
        EXPECT_THROW_WITHOUT_STACKTR...
```

[↑ Back to docs](hugeint_cast_ut_cpp_docs.md)

### `file`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](hugeint_cast_ut_cpp_docs.md)

### `float`

```

    // cast hugeint column vector to float column vector
    {
```

[↑ Back to docs](hugeint_cast_ut_cpp_docs.md)

### `for`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](hugeint_cast_ut_cpp_docs.md)

### `function`

```
import :infinity_context;
import :function_set;
import :aggregate_function_set;
```

[↑ Back to docs](hugeint_cast_ut_cpp_docs.md)

### `function_set`

```
import :infinity_context;
import :function_set;
import :aggregate_function_set;
```

[↑ Back to docs](hugeint_cast_ut_cpp_docs.md)


## G

### `GetValueByIndex`

```
        col_source->AppendValue(v);
        Value vx = col_source->GetValueByIndex(i);
    }
```

[↑ Back to docs](hugeint_cast_ut_cpp_docs.md)

### `get`

```
        HugeIntT source{0, 0};
        HugeIntT target{0, 0};

```

[↑ Back to docs](hugeint_cast_ut_cpp_docs.md)

### `global_resource_usage`

```

import global_resource_usage;
import internal_types;
```

[↑ Back to docs](hugeint_cast_ut_cpp_docs.md)

### `governing`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](hugeint_cast_ut_cpp_docs.md)

### `gtest_expand`

```

#include "unit_test/gtest_expand.h"

```

[↑ Back to docs](hugeint_cast_ut_cpp_docs.md)


## H

### `HugeInt`

```
using namespace infinity;
class HugeIntCastTest : public BaseTest {};

```

[↑ Back to docs](hugeint_cast_ut_cpp_docs.md)

### `HugeIntCastTest`

```
using namespace infinity;
class HugeIntCastTest : public BaseTest {};

```

[↑ Back to docs](hugeint_cast_ut_cpp_docs.md)

### `HugeIntT`

```
    {
        HugeIntT source{0, 0};
        HugeIntT target{0, 0};
```

[↑ Back to docs](hugeint_cast_ut_cpp_docs.md)

### `https`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](hugeint_cast_ut_cpp_docs.md)

### `huge_int`

```
        EXPECT_EQ(vx.type().type(), LogicalType::kHugeInt);
        EXPECT_EQ(vx.value_.huge_int, HugeIntT(i, i));
    }
```

[↑ Back to docs](hugeint_cast_ut_cpp_docs.md)

### `hugeint`

```

module infinity_core:ut.hugeint_cast;

```

[↑ Back to docs](hugeint_cast_ut_cpp_docs.md)

### `hugeint2bigint_ptr`

```
        std::shared_ptr<DataType> target_type = std::make_shared<DataType>(LogicalType::kBigInt);
        auto hugeint2bigint_ptr = BindIntegerCast<Hu...
```

[↑ Back to docs](hugeint_cast_ut_cpp_docs.md)

### `hugeint2double_ptr`

```
        std::shared_ptr<DataType> target_type = std::make_shared<DataType>(LogicalType::kDouble);
        auto hugeint2double_ptr = BindIntegerCast<Hu...
```

[↑ Back to docs](hugeint_cast_ut_cpp_docs.md)

### `hugeint2float_ptr`

```
        std::shared_ptr<DataType> target_type = std::make_shared<DataType>(LogicalType::kFloat);
        auto hugeint2float_ptr = BindIntegerCast<Huge...
```

[↑ Back to docs](hugeint_cast_ut_cpp_docs.md)

### `hugeint2int_ptr`

```
        std::shared_ptr<DataType> target_type = std::make_shared<DataType>(LogicalType::kInteger);
        auto hugeint2int_ptr = BindIntegerCast<Huge...
```

[↑ Back to docs](hugeint_cast_ut_cpp_docs.md)

### `hugeint2small_ptr`

```
        std::shared_ptr<DataType> target_type = std::make_shared<DataType>(LogicalType::kSmallInt);
        auto hugeint2small_ptr = BindIntegerCast<H...
```

[↑ Back to docs](hugeint_cast_ut_cpp_docs.md)

### `hugeint2tiny_ptr`

```
        std::shared_ptr<DataType> target_type = std::make_shared<DataType>(LogicalType::kTinyInt);
        auto hugeint2tiny_ptr = BindIntegerCast<Hug...
```

[↑ Back to docs](hugeint_cast_ut_cpp_docs.md)

### `hugeint2varchar_ptr`

```
        std::shared_ptr<DataType> target_type = std::make_shared<DataType>(LogicalType::kVarchar);
        auto hugeint2varchar_ptr = BindIntegerCast<...
```

[↑ Back to docs](hugeint_cast_ut_cpp_docs.md)

### `hugeint_cast`

```

module infinity_core:ut.hugeint_cast;

```

[↑ Back to docs](hugeint_cast_ut_cpp_docs.md)

### `hugeint_cast0`

```

TEST_F(HugeIntCastTest, hugeint_cast0) {
    using namespace infinity;
```

[↑ Back to docs](hugeint_cast_ut_cpp_docs.md)

### `hugeint_cast1`

```

TEST_F(HugeIntCastTest, hugeint_cast1) {
    using namespace infinity;
```

[↑ Back to docs](hugeint_cast_ut_cpp_docs.md)


## I

### `Inc`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](hugeint_cast_ut_cpp_docs.md)

### `InfiniFlow`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](hugeint_cast_ut_cpp_docs.md)

### `Initialize`

```
        std::shared_ptr<ColumnVector> col_varchar_ptr = std::make_shared<ColumnVector>(data_type);
        col_varchar_ptr->Initialize();

```

[↑ Back to docs](hugeint_cast_ut_cpp_docs.md)

### `IntegerT`

```

        EXPECT_THROW_WITHOUT_STACKTRACE(IntegerTryCastToFixlen::Run(source, target), UnrecoverableException);
    }
```

[↑ Back to docs](hugeint_cast_ut_cpp_docs.md)

### `IntegerTryCastToFixlen`

```

        EXPECT_THROW_WITHOUT_STACKTRACE(IntegerTryCastToFixlen::Run(source, target), UnrecoverableException);
    }
```

[↑ Back to docs](hugeint_cast_ut_cpp_docs.md)

### `IntegerTryCastToVarlen`

```

        EXPECT_THROW_WITHOUT_STACKTRACE(IntegerTryCastToVarlen::Run(source, target, col_varchar_ptr.get()), UnrecoverableException);
    }
```

[↑ Back to docs](hugeint_cast_ut_cpp_docs.md)

### `i64`

```
    {
        HugeIntT source(std::numeric_limits<i64>::max(), std::numeric_limits<i64>::max());
        TinyIntT target;
```

[↑ Back to docs](hugeint_cast_ut_cpp_docs.md)

### `implied`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](hugeint_cast_ut_cpp_docs.md)

### `import`

```

import :ut.base_test;
import :infinity_exception;
```

[↑ Back to docs](hugeint_cast_ut_cpp_docs.md)

### `include`

```

#include "unit_test/gtest_expand.h"

```

[↑ Back to docs](hugeint_cast_ut_cpp_docs.md)

### `infinity`

```

module infinity_core:ut.hugeint_cast;

```

[↑ Back to docs](hugeint_cast_ut_cpp_docs.md)

### `infinity_context`

```
import :logger;
import :infinity_context;
import :function_set;
```

[↑ Back to docs](hugeint_cast_ut_cpp_docs.md)

### `infinity_core`

```

module infinity_core:ut.hugeint_cast;

```

[↑ Back to docs](hugeint_cast_ut_cpp_docs.md)

### `infinity_exception`

```
import :ut.base_test;
import :infinity_exception;
import third_party;
```

[↑ Back to docs](hugeint_cast_ut_cpp_docs.md)

### `int`

```

module infinity_core:ut.hugeint_cast;

```

[↑ Back to docs](hugeint_cast_ut_cpp_docs.md)

### `integer`

```
import :column_vector;
import :integer_cast;
import :bound_cast_func;
```

[↑ Back to docs](hugeint_cast_ut_cpp_docs.md)

### `integer_cast`

```
import :column_vector;
import :integer_cast;
import :bound_cast_func;
```

[↑ Back to docs](hugeint_cast_ut_cpp_docs.md)

### `internal_types`

```
import global_resource_usage;
import internal_types;
import logical_type;
```

[↑ Back to docs](hugeint_cast_ut_cpp_docs.md)


## K

### `KIND`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](hugeint_cast_ut_cpp_docs.md)


## L

### `LICENSE`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](hugeint_cast_ut_cpp_docs.md)

### `License`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](hugeint_cast_ut_cpp_docs.md)

### `Licensed`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](hugeint_cast_ut_cpp_docs.md)

### `LogicalType`

```

        std::shared_ptr<DataType> data_type = std::make_shared<DataType>(LogicalType::kVarchar);
        std::shared_ptr<ColumnVector> col_varchar_pt...
```

[↑ Back to docs](hugeint_cast_ut_cpp_docs.md)

### `language`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](hugeint_cast_ut_cpp_docs.md)

### `law`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](hugeint_cast_ut_cpp_docs.md)

### `licenses`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](hugeint_cast_ut_cpp_docs.md)

### `limitations`

```
// See the License for the specific language governing permissions and
// limitations under the License.

```

[↑ Back to docs](hugeint_cast_ut_cpp_docs.md)

### `logger`

```
import third_party;
import :logger;
import :infinity_context;
```

[↑ Back to docs](hugeint_cast_ut_cpp_docs.md)

### `logical_type`

```
import internal_types;
import logical_type;
import data_type;
```

[↑ Back to docs](hugeint_cast_ut_cpp_docs.md)


## M

### `MakeHugeInt`

```
    for (i64 i = 0; i < DEFAULT_VECTOR_SIZE; ++i) {
        Value v = Value::MakeHugeInt(HugeIntT(i, i));
        col_source->AppendValue(v);
```

[↑ Back to docs](hugeint_cast_ut_cpp_docs.md)

### `make_shared`

```

        std::shared_ptr<DataType> data_type = std::make_shared<DataType>(LogicalType::kVarchar);
        std::shared_ptr<ColumnVector> col_varchar_pt...
```

[↑ Back to docs](hugeint_cast_ut_cpp_docs.md)

### `max`

```
    {
        HugeIntT source(std::numeric_limits<i64>::max(), std::numeric_limits<i64>::max());
        TinyIntT target;
```

[↑ Back to docs](hugeint_cast_ut_cpp_docs.md)

### `may`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](hugeint_cast_ut_cpp_docs.md)

### `module`

```

module;

```

[↑ Back to docs](hugeint_cast_ut_cpp_docs.md)


## N

### `namespace`

```

using namespace infinity;
class HugeIntCastTest : public BaseTest {};
```

[↑ Back to docs](hugeint_cast_ut_cpp_docs.md)

### `not`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](hugeint_cast_ut_cpp_docs.md)

### `nullptr`

```
        auto hugeint2tiny_ptr = BindIntegerCast<HugeIntT>(*source_type, *target_type);
        EXPECT_NE(hugeint2tiny_ptr.function, nullptr);

```

[↑ Back to docs](hugeint_cast_ut_cpp_docs.md)

### `numeric_limits`

```
    {
        HugeIntT source(std::numeric_limits<i64>::max(), std::numeric_limits<i64>::max());
        TinyIntT target;
```

[↑ Back to docs](hugeint_cast_ut_cpp_docs.md)


## O

### `obtain`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](hugeint_cast_ut_cpp_docs.md)

### `org`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](hugeint_cast_ut_cpp_docs.md)

### `other`

```

    // Throw exception when cast int to other types.
    {
```

[↑ Back to docs](hugeint_cast_ut_cpp_docs.md)


## P

### `permissions`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](hugeint_cast_ut_cpp_docs.md)

### `public`

```
using namespace infinity;
class HugeIntCastTest : public BaseTest {};

```

[↑ Back to docs](hugeint_cast_ut_cpp_docs.md)


## R

### `RecoverableException`

```
        DataType target(LogicalType::kTimestamp);
        EXPECT_THROW_WITHOUT_STACKTRACE(BindIntegerCast<IntegerT>(source, target), RecoverableExcept...
```

[↑ Back to docs](hugeint_cast_ut_cpp_docs.md)

### `Run`

```

        EXPECT_THROW_WITHOUT_STACKTRACE(IntegerTryCastToFixlen::Run(source, target), UnrecoverableException);
    }
```

[↑ Back to docs](hugeint_cast_ut_cpp_docs.md)

### `required`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](hugeint_cast_ut_cpp_docs.md)

### `reserved`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](hugeint_cast_ut_cpp_docs.md)

### `rights`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](hugeint_cast_ut_cpp_docs.md)


## S

### `See`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](hugeint_cast_ut_cpp_docs.md)

### `SmallIntT`

```
        HugeIntT source(std::numeric_limits<i64>::max(), std::numeric_limits<i64>::max());
        SmallIntT target;
        EXPECT_THROW_WITHOUT_STAC...
```

[↑ Back to docs](hugeint_cast_ut_cpp_docs.md)

### `shared_ptr`

```

        std::shared_ptr<DataType> data_type = std::make_shared<DataType>(LogicalType::kVarchar);
        std::shared_ptr<ColumnVector> col_varchar_pt...
```

[↑ Back to docs](hugeint_cast_ut_cpp_docs.md)

### `small`

```

    // cast hugeint column vector to small integer column vector
    {
```

[↑ Back to docs](hugeint_cast_ut_cpp_docs.md)

### `software`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](hugeint_cast_ut_cpp_docs.md)

### `source`

```

import global_resource_usage;
import internal_types;
```

[↑ Back to docs](hugeint_cast_ut_cpp_docs.md)

### `source_type`

```

    std::shared_ptr<DataType> source_type = std::make_shared<DataType>(LogicalType::kHugeInt);

```

[↑ Back to docs](hugeint_cast_ut_cpp_docs.md)

### `specific`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](hugeint_cast_ut_cpp_docs.md)

### `std`

```
    {
        HugeIntT source(std::numeric_limits<i64>::max(), std::numeric_limits<i64>::max());
        TinyIntT target;
```

[↑ Back to docs](hugeint_cast_ut_cpp_docs.md)


## T

### `TEST_F`

```

TEST_F(HugeIntCastTest, hugeint_cast0) {
    using namespace infinity;
```

[↑ Back to docs](hugeint_cast_ut_cpp_docs.md)

### `Throw`

```

    // Throw exception when cast int to other types.
    {
```

[↑ Back to docs](hugeint_cast_ut_cpp_docs.md)

### `TinyIntT`

```
        HugeIntT source(std::numeric_limits<i64>::max(), std::numeric_limits<i64>::max());
        TinyIntT target;
        EXPECT_THROW_WITHOUT_STACK...
```

[↑ Back to docs](hugeint_cast_ut_cpp_docs.md)

### `target`

```
        HugeIntT source{0, 0};
        HugeIntT target{0, 0};

```

[↑ Back to docs](hugeint_cast_ut_cpp_docs.md)

### `target_type`

```
    {
        std::shared_ptr<DataType> target_type = std::make_shared<DataType>(LogicalType::kTinyInt);
        auto hugeint2tiny_ptr = BindIntegerCa...
```

[↑ Back to docs](hugeint_cast_ut_cpp_docs.md)

### `the`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](hugeint_cast_ut_cpp_docs.md)

### `third_party`

```
import :infinity_exception;
import third_party;
import :logger;
```

[↑ Back to docs](hugeint_cast_ut_cpp_docs.md)

### `this`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](hugeint_cast_ut_cpp_docs.md)

### `throw`

```

    // HugeInt to HugeInt, throw exception
    {
```

[↑ Back to docs](hugeint_cast_ut_cpp_docs.md)

### `tiny`

```

    // cast hugeint column vector to tiny int column vector
    {
```

[↑ Back to docs](hugeint_cast_ut_cpp_docs.md)

### `type`

```
import global_resource_usage;
import internal_types;
import logical_type;
```

[↑ Back to docs](hugeint_cast_ut_cpp_docs.md)

### `types`

```
import global_resource_usage;
import internal_types;
import logical_type;
```

[↑ Back to docs](hugeint_cast_ut_cpp_docs.md)


## U

### `Unless`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](hugeint_cast_ut_cpp_docs.md)

### `UnrecoverableException`

```

        EXPECT_THROW_WITHOUT_STACKTRACE(IntegerTryCastToFixlen::Run(source, target), UnrecoverableException);
    }
```

[↑ Back to docs](hugeint_cast_ut_cpp_docs.md)

### `under`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](hugeint_cast_ut_cpp_docs.md)

### `unit_test`

```

#include "unit_test/gtest_expand.h"

```

[↑ Back to docs](hugeint_cast_ut_cpp_docs.md)

### `use`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](hugeint_cast_ut_cpp_docs.md)

### `using`

```

using namespace infinity;
class HugeIntCastTest : public BaseTest {};
```

[↑ Back to docs](hugeint_cast_ut_cpp_docs.md)


## V

### `Value`

```
    for (i64 i = 0; i < DEFAULT_VECTOR_SIZE; ++i) {
        Value v = Value::MakeHugeInt(HugeIntT(i, i));
        col_source->AppendValue(v);
```

[↑ Back to docs](hugeint_cast_ut_cpp_docs.md)

### `Varchar`

```
        HugeIntT source(std::numeric_limits<i64>::max(), std::numeric_limits<i64>::max());
        VarcharT target;

```

[↑ Back to docs](hugeint_cast_ut_cpp_docs.md)

### `VarcharT`

```
        HugeIntT source(std::numeric_limits<i64>::max(), std::numeric_limits<i64>::max());
        VarcharT target;

```

[↑ Back to docs](hugeint_cast_ut_cpp_docs.md)

### `Version`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](hugeint_cast_ut_cpp_docs.md)

### `value`

```
import :column_expression;
import :value;
import :default_values;
```

[↑ Back to docs](hugeint_cast_ut_cpp_docs.md)

### `value_`

```
        EXPECT_EQ(vx.type().type(), LogicalType::kHugeInt);
        EXPECT_EQ(vx.value_.huge_int, HugeIntT(i, i));
    }
```

[↑ Back to docs](hugeint_cast_ut_cpp_docs.md)

### `vector`

```
import :cast_table;
import :column_vector;
import :integer_cast;
```

[↑ Back to docs](hugeint_cast_ut_cpp_docs.md)


## W

### `WARRANTIES`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](hugeint_cast_ut_cpp_docs.md)

### `WITHOUT`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](hugeint_cast_ut_cpp_docs.md)

### `when`

```

    // Throw exception when cast int to other types.
    {
```

[↑ Back to docs](hugeint_cast_ut_cpp_docs.md)

### `with`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](hugeint_cast_ut_cpp_docs.md)

### `writing`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](hugeint_cast_ut_cpp_docs.md)

### `www`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](hugeint_cast_ut_cpp_docs.md)


## Y

### `You`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](hugeint_cast_ut_cpp_docs.md)

### `you`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](hugeint_cast_ut_cpp_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
