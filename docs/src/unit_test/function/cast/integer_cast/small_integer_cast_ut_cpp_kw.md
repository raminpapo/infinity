# Keywords Index: small_integer_cast_ut.cpp

**Source:** `src/unit_test/function/cast/integer_cast/small_integer_cast_ut.cpp`
**Total Keywords:** 212

---


## A

### `ANY`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](small_integer_cast_ut_cpp_docs.md)

### `All`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](small_integer_cast_ut_cpp_docs.md)

### `Apache`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](small_integer_cast_ut_cpp_docs.md)

### `AppendValue`

```
        Value v = Value::MakeSmallInt(static_cast<SmallIntT>(i));
        col_source->AppendValue(v);
        Value vx = col_source->GetValueByIndex(i...
```

[↑ Back to docs](small_integer_cast_ut_cpp_docs.md)

### `aggregate_function`

```
import :function_set;
import :aggregate_function_set;
import :aggregate_function;
```

[↑ Back to docs](small_integer_cast_ut_cpp_docs.md)

### `aggregate_function_set`

```
import :function_set;
import :aggregate_function_set;
import :aggregate_function;
```

[↑ Back to docs](small_integer_cast_ut_cpp_docs.md)

### `agreed`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](small_integer_cast_ut_cpp_docs.md)

### `all`

```

module infinity_core:ut.small_integer_cast;

```

[↑ Back to docs](small_integer_cast_ut_cpp_docs.md)

### `and`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](small_integer_cast_ut_cpp_docs.md)

### `apache`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](small_integer_cast_ut_cpp_docs.md)

### `applicable`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](small_integer_cast_ut_cpp_docs.md)

### `are`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](small_integer_cast_ut_cpp_docs.md)

### `auto`

```
        std::shared_ptr<DataType> target_type = std::make_shared<DataType>(LogicalType::kTinyInt);
        auto small2tiny_ptr = BindIntegerCast<Small...
```

[↑ Back to docs](small_integer_cast_ut_cpp_docs.md)


## B

### `BASIS`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](small_integer_cast_ut_cpp_docs.md)

### `BaseTest`

```
using namespace infinity;
class SmallIntegerCastTest : public BaseTest {};

```

[↑ Back to docs](small_integer_cast_ut_cpp_docs.md)

### `BigInt`

```
    }
    // SmallInt to BigInt
    {
```

[↑ Back to docs](small_integer_cast_ut_cpp_docs.md)

### `BigIntT`

```
        SmallIntT source = std::numeric_limits<SmallIntT>::min();
        BigIntT target;
        EXPECT_TRUE(IntegerTryCastToFixlen::Run(source, targ...
```

[↑ Back to docs](small_integer_cast_ut_cpp_docs.md)

### `BindIntegerCast`

```
        std::shared_ptr<DataType> target_type = std::make_shared<DataType>(LogicalType::kTinyInt);
        auto small2tiny_ptr = BindIntegerCast<Small...
```

[↑ Back to docs](small_integer_cast_ut_cpp_docs.md)

### `base_test`

```

import :ut.base_test;
import :infinity_exception;
```

[↑ Back to docs](small_integer_cast_ut_cpp_docs.md)

### `big`

```
    }
    // cast small int column vector to big int column vector
    {
```

[↑ Back to docs](small_integer_cast_ut_cpp_docs.md)

### `big_int`

```
            i16 check_value = static_cast<i16>(i);
            EXPECT_EQ(vx.value_.big_int, static_cast<BigIntT>(check_value));
        }
```

[↑ Back to docs](small_integer_cast_ut_cpp_docs.md)

### `bool`

```
        CastParameters cast_parameters;
        bool result = small2tiny_ptr.function(col_source, col_target, DEFAULT_VECTOR_SIZE, cast_parameters);
 ...
```

[↑ Back to docs](small_integer_cast_ut_cpp_docs.md)

### `bound_cast_func`

```
import :integer_cast;
import :bound_cast_func;

```

[↑ Back to docs](small_integer_cast_ut_cpp_docs.md)


## C

### `CONDITIONS`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](small_integer_cast_ut_cpp_docs.md)

### `Cast`

```
using namespace infinity;
class SmallIntegerCastTest : public BaseTest {};

```

[↑ Back to docs](small_integer_cast_ut_cpp_docs.md)

### `CastParameters`

```

        CastParameters cast_parameters;
        bool result = small2tiny_ptr.function(col_source, col_target, DEFAULT_VECTOR_SIZE, cast_parameters);
```

[↑ Back to docs](small_integer_cast_ut_cpp_docs.md)

### `ColumnVector`

```
        std::shared_ptr<DataType> data_type = std::make_shared<DataType>(LogicalType::kVarchar);
        std::shared_ptr<ColumnVector> col_varchar_ptr...
```

[↑ Back to docs](small_integer_cast_ut_cpp_docs.md)

### `Copyright`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](small_integer_cast_ut_cpp_docs.md)

### `c_str`

```
        VarcharT target;
        std::string src_str, tgt_str;

```

[↑ Back to docs](small_integer_cast_ut_cpp_docs.md)

### `cast`

```

module infinity_core:ut.small_integer_cast;

```

[↑ Back to docs](small_integer_cast_ut_cpp_docs.md)

### `cast_parameters`

```

        CastParameters cast_parameters;
        bool result = small2tiny_ptr.function(col_source, col_target, DEFAULT_VECTOR_SIZE, cast_parameters);
```

[↑ Back to docs](small_integer_cast_ut_cpp_docs.md)

### `cast_table`

```
import :data_block;
import :cast_table;
import :column_vector;
```

[↑ Back to docs](small_integer_cast_ut_cpp_docs.md)

### `check_str`

```
            i16 check_value = static_cast<i16>(i);
            std::string check_str(std::to_string(check_value));
            Value vx = col_target->...
```

[↑ Back to docs](small_integer_cast_ut_cpp_docs.md)

### `check_value`

```
            EXPECT_EQ(vx.type().type(), LogicalType::kTinyInt);
            i32 check_value = 0;
            if (i >= std::numeric_limits<i8>::min() &...
```

[↑ Back to docs](small_integer_cast_ut_cpp_docs.md)

### `class`

```
using namespace infinity;
class SmallIntegerCastTest : public BaseTest {};

```

[↑ Back to docs](small_integer_cast_ut_cpp_docs.md)

### `col_source`

```
    std::shared_ptr<DataType> source_type = std::make_shared<DataType>(LogicalType::kSmallInt);
    std::shared_ptr<ColumnVector> col_source = std::ma...
```

[↑ Back to docs](small_integer_cast_ut_cpp_docs.md)

### `col_target`

```

        std::shared_ptr<ColumnVector> col_target = std::make_shared<ColumnVector>(target_type);
        col_target->Initialize();
```

[↑ Back to docs](small_integer_cast_ut_cpp_docs.md)

### `col_varchar_ptr`

```
        std::shared_ptr<DataType> data_type = std::make_shared<DataType>(LogicalType::kVarchar);
        std::shared_ptr<ColumnVector> col_varchar_ptr...
```

[↑ Back to docs](small_integer_cast_ut_cpp_docs.md)

### `column`

```
import :function;
import :column_expression;
import :value;
```

[↑ Back to docs](small_integer_cast_ut_cpp_docs.md)

### `column_expression`

```
import :function;
import :column_expression;
import :value;
```

[↑ Back to docs](small_integer_cast_ut_cpp_docs.md)

### `column_vector`

```
import :cast_table;
import :column_vector;
import :integer_cast;
```

[↑ Back to docs](small_integer_cast_ut_cpp_docs.md)

### `compliance`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](small_integer_cast_ut_cpp_docs.md)

### `const`

```
            Value vx = col_target->GetValueByIndex(i);
            const std::string &s2 = vx.GetVarchar();
            EXPECT_STREQ(s2.c_str(), check...
```

[↑ Back to docs](small_integer_cast_ut_cpp_docs.md)

### `copy`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](small_integer_cast_ut_cpp_docs.md)


## D

### `DEFAULT_VECTOR_SIZE`

```

    for (i64 i = 0; i < DEFAULT_VECTOR_SIZE; ++i) {
        Value v = Value::MakeSmallInt(static_cast<SmallIntT>(i));
```

[↑ Back to docs](small_integer_cast_ut_cpp_docs.md)

### `DataType`

```

        std::shared_ptr<DataType> data_type = std::make_shared<DataType>(LogicalType::kVarchar);
        std::shared_ptr<ColumnVector> col_varchar_pt...
```

[↑ Back to docs](small_integer_cast_ut_cpp_docs.md)

### `DecimalT`

```
        SmallIntT source = std::numeric_limits<SmallIntT>::lowest();
        DecimalT target;
        EXPECT_THROW_WITHOUT_STACKTRACE(IntegerTryCastTo...
```

[↑ Back to docs](small_integer_cast_ut_cpp_docs.md)

### `Double`

```
    }
    // SmallInt to Double
    {
```

[↑ Back to docs](small_integer_cast_ut_cpp_docs.md)

### `DoubleT`

```
        SmallIntT source = std::numeric_limits<SmallIntT>::min();
        DoubleT target;
        EXPECT_TRUE(IntegerTryCastToFixlen::Run(source, targ...
```

[↑ Back to docs](small_integer_cast_ut_cpp_docs.md)

### `data_block`

```
import :default_values;
import :data_block;
import :cast_table;
```

[↑ Back to docs](small_integer_cast_ut_cpp_docs.md)

### `data_type`

```
import logical_type;
import data_type;

```

[↑ Back to docs](small_integer_cast_ut_cpp_docs.md)

### `decimal`

```
    // TODO:
    // Cast to decimal
    {
```

[↑ Back to docs](small_integer_cast_ut_cpp_docs.md)

### `default_values`

```
import :value;
import :default_values;
import :data_block;
```

[↑ Back to docs](small_integer_cast_ut_cpp_docs.md)

### `distributed`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](small_integer_cast_ut_cpp_docs.md)

### `double`

```

    // cast small int column vector to double column vector
    {
```

[↑ Back to docs](small_integer_cast_ut_cpp_docs.md)


## E

### `EXPECT_EQ`

```
        EXPECT_TRUE(IntegerTryCastToFixlen::Run(source, target));
        EXPECT_EQ(source, target);

```

[↑ Back to docs](small_integer_cast_ut_cpp_docs.md)

### `EXPECT_FALSE`

```
        TinyIntT target;
        EXPECT_FALSE(IntegerTryCastToFixlen::Run(source, target));

```

[↑ Back to docs](small_integer_cast_ut_cpp_docs.md)

### `EXPECT_FLOAT_EQ`

```
        EXPECT_TRUE(IntegerTryCastToFixlen::Run(source, target));
        EXPECT_FLOAT_EQ(source, target);

```

[↑ Back to docs](small_integer_cast_ut_cpp_docs.md)

### `EXPECT_NE`

```
        auto small2tiny_ptr = BindIntegerCast<SmallIntT>(*source_type, *target_type);
        EXPECT_NE(small2tiny_ptr.function, nullptr);

```

[↑ Back to docs](small_integer_cast_ut_cpp_docs.md)

### `EXPECT_STREQ`

```
        EXPECT_EQ(src_str.size(), 6u);
        EXPECT_STREQ(src_str.c_str(), target.ToString().c_str());

```

[↑ Back to docs](small_integer_cast_ut_cpp_docs.md)

### `EXPECT_THROW_WITHOUT_STACKTRACE`

```
        SmallIntT target;
        EXPECT_THROW_WITHOUT_STACKTRACE(IntegerTryCastToFixlen::Run(source, target), UnrecoverableException);
    }
```

[↑ Back to docs](small_integer_cast_ut_cpp_docs.md)

### `EXPECT_TRUE`

```
        source = std::numeric_limits<TinyIntT>::max();
        EXPECT_TRUE(IntegerTryCastToFixlen::Run(source, target));
        EXPECT_EQ(source, tar...
```

[↑ Back to docs](small_integer_cast_ut_cpp_docs.md)

### `either`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](small_integer_cast_ut_cpp_docs.md)

### `except`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](small_integer_cast_ut_cpp_docs.md)

### `exception`

```
import :ut.base_test;
import :infinity_exception;
import third_party;
```

[↑ Back to docs](small_integer_cast_ut_cpp_docs.md)

### `express`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](small_integer_cast_ut_cpp_docs.md)


## F

### `Float`

```
    }
    // SmallInt to Float
    {
```

[↑ Back to docs](small_integer_cast_ut_cpp_docs.md)

### `FloatT`

```
        SmallIntT source = std::numeric_limits<SmallIntT>::min();
        FloatT target;
        EXPECT_TRUE(IntegerTryCastToFixlen::Run(source, targe...
```

[↑ Back to docs](small_integer_cast_ut_cpp_docs.md)

### `false`

```
        bool result = small2varchar_ptr.function(col_source, col_target, DEFAULT_VECTOR_SIZE, cast_parameters);
        // Not all values are cast, th...
```

[↑ Back to docs](small_integer_cast_ut_cpp_docs.md)

### `file`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](small_integer_cast_ut_cpp_docs.md)

### `float`

```

    // cast small int column vector to float column vector
    {
```

[↑ Back to docs](small_integer_cast_ut_cpp_docs.md)

### `float32`

```
            i16 check_value = static_cast<i16>(i);
            EXPECT_FLOAT_EQ(vx.value_.float32, static_cast<FloatT>(check_value));
        }
```

[↑ Back to docs](small_integer_cast_ut_cpp_docs.md)

### `float64`

```
            i16 check_value = static_cast<i16>(i);
            EXPECT_FLOAT_EQ(vx.value_.float64, static_cast<DoubleT>(check_value));
        }
```

[↑ Back to docs](small_integer_cast_ut_cpp_docs.md)

### `for`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](small_integer_cast_ut_cpp_docs.md)

### `function`

```
import :infinity_context;
import :function_set;
import :aggregate_function_set;
```

[↑ Back to docs](small_integer_cast_ut_cpp_docs.md)

### `function_set`

```
import :infinity_context;
import :function_set;
import :aggregate_function_set;
```

[↑ Back to docs](small_integer_cast_ut_cpp_docs.md)


## G

### `GetValueByIndex`

```
        col_source->AppendValue(v);
        Value vx = col_source->GetValueByIndex(i);
    }
```

[↑ Back to docs](small_integer_cast_ut_cpp_docs.md)

### `GetVarchar`

```
            Value vx = col_target->GetValueByIndex(i);
            const std::string &s2 = vx.GetVarchar();
            EXPECT_STREQ(s2.c_str(), check...
```

[↑ Back to docs](small_integer_cast_ut_cpp_docs.md)

### `get`

```
        SmallIntT source = 0;
        SmallIntT target;
        EXPECT_THROW_WITHOUT_STACKTRACE(IntegerTryCastToFixlen::Run(source, target), Unrecover...
```

[↑ Back to docs](small_integer_cast_ut_cpp_docs.md)

### `global_resource_usage`

```

import global_resource_usage;
import internal_types;
```

[↑ Back to docs](small_integer_cast_ut_cpp_docs.md)

### `governing`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](small_integer_cast_ut_cpp_docs.md)

### `gtest_expand`

```

#include "unit_test/gtest_expand.h"

```

[↑ Back to docs](small_integer_cast_ut_cpp_docs.md)


## H

### `HugeInt`

```
    }
    // SmallInt to HugeInt
    {
```

[↑ Back to docs](small_integer_cast_ut_cpp_docs.md)

### `HugeIntT`

```
        SmallIntT source = std::numeric_limits<SmallIntT>::min();
        HugeIntT target;
        EXPECT_TRUE(IntegerTryCastToFixlen::Run(source, tar...
```

[↑ Back to docs](small_integer_cast_ut_cpp_docs.md)

### `https`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](small_integer_cast_ut_cpp_docs.md)

### `huge`

```

    // cast small int column vector to huge int column vector
    {
```

[↑ Back to docs](small_integer_cast_ut_cpp_docs.md)

### `huge_int`

```
            HugeIntT check_value((static_cast<i16>(i) < 0) * -1, static_cast<i16>(i));
            EXPECT_EQ(vx.value_.huge_int, check_value);
       ...
```

[↑ Back to docs](small_integer_cast_ut_cpp_docs.md)


## I

### `Inc`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](small_integer_cast_ut_cpp_docs.md)

### `InfiniFlow`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](small_integer_cast_ut_cpp_docs.md)

### `Initialize`

```
        std::shared_ptr<ColumnVector> col_varchar_ptr = std::make_shared<ColumnVector>(data_type);
        col_varchar_ptr->Initialize();

```

[↑ Back to docs](small_integer_cast_ut_cpp_docs.md)

### `Integer`

```
using namespace infinity;
class SmallIntegerCastTest : public BaseTest {};

```

[↑ Back to docs](small_integer_cast_ut_cpp_docs.md)

### `IntegerT`

```
        SmallIntT target;
        EXPECT_THROW_WITHOUT_STACKTRACE(IntegerTryCastToFixlen::Run(source, target), UnrecoverableException);
    }
```

[↑ Back to docs](small_integer_cast_ut_cpp_docs.md)

### `IntegerTryCastToFixlen`

```
        SmallIntT target;
        EXPECT_THROW_WITHOUT_STACKTRACE(IntegerTryCastToFixlen::Run(source, target), UnrecoverableException);
    }
```

[↑ Back to docs](small_integer_cast_ut_cpp_docs.md)

### `IntegerTryCastToVarlen`

```
        source = std::numeric_limits<SmallIntT>::min();
        EXPECT_TRUE(IntegerTryCastToVarlen::Run(source, target, col_varchar_ptr.get()));
     ...
```

[↑ Back to docs](small_integer_cast_ut_cpp_docs.md)

### `i16`

```
        EXPECT_EQ(source, target.lower);
        EXPECT_EQ((static_cast<i16>(source) < 0) * -1, target.upper);

```

[↑ Back to docs](small_integer_cast_ut_cpp_docs.md)

### `i32`

```
            EXPECT_EQ(vx.type().type(), LogicalType::kTinyInt);
            i32 check_value = 0;
            if (i >= std::numeric_limits<i8>::min() &...
```

[↑ Back to docs](small_integer_cast_ut_cpp_docs.md)

### `i64`

```

    for (i64 i = 0; i < DEFAULT_VECTOR_SIZE; ++i) {
        Value v = Value::MakeSmallInt(static_cast<SmallIntT>(i));
```

[↑ Back to docs](small_integer_cast_ut_cpp_docs.md)

### `implied`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](small_integer_cast_ut_cpp_docs.md)

### `import`

```

import :ut.base_test;
import :infinity_exception;
```

[↑ Back to docs](small_integer_cast_ut_cpp_docs.md)

### `include`

```

#include "unit_test/gtest_expand.h"

```

[↑ Back to docs](small_integer_cast_ut_cpp_docs.md)

### `infinity`

```

module infinity_core:ut.small_integer_cast;

```

[↑ Back to docs](small_integer_cast_ut_cpp_docs.md)

### `infinity_context`

```

import :infinity_context;
import :function_set;
```

[↑ Back to docs](small_integer_cast_ut_cpp_docs.md)

### `infinity_core`

```

module infinity_core:ut.small_integer_cast;

```

[↑ Back to docs](small_integer_cast_ut_cpp_docs.md)

### `infinity_exception`

```
import :ut.base_test;
import :infinity_exception;
import third_party;
```

[↑ Back to docs](small_integer_cast_ut_cpp_docs.md)

### `int`

```

module infinity_core:ut.small_integer_cast;

```

[↑ Back to docs](small_integer_cast_ut_cpp_docs.md)

### `integer`

```

module infinity_core:ut.small_integer_cast;

```

[↑ Back to docs](small_integer_cast_ut_cpp_docs.md)

### `integer_cast`

```

module infinity_core:ut.small_integer_cast;

```

[↑ Back to docs](small_integer_cast_ut_cpp_docs.md)

### `internal_types`

```
import global_resource_usage;
import internal_types;
import logical_type;
```

[↑ Back to docs](small_integer_cast_ut_cpp_docs.md)


## K

### `KIND`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](small_integer_cast_ut_cpp_docs.md)


## L

### `LICENSE`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](small_integer_cast_ut_cpp_docs.md)

### `License`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](small_integer_cast_ut_cpp_docs.md)

### `Licensed`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](small_integer_cast_ut_cpp_docs.md)

### `LogicalType`

```

        std::shared_ptr<DataType> data_type = std::make_shared<DataType>(LogicalType::kVarchar);
        std::shared_ptr<ColumnVector> col_varchar_pt...
```

[↑ Back to docs](small_integer_cast_ut_cpp_docs.md)

### `language`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](small_integer_cast_ut_cpp_docs.md)

### `law`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](small_integer_cast_ut_cpp_docs.md)

### `licenses`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](small_integer_cast_ut_cpp_docs.md)

### `limitations`

```
// See the License for the specific language governing permissions and
// limitations under the License.

```

[↑ Back to docs](small_integer_cast_ut_cpp_docs.md)

### `logger`

```
import third_party;
import :logger;

```

[↑ Back to docs](small_integer_cast_ut_cpp_docs.md)

### `logical_type`

```
import internal_types;
import logical_type;
import data_type;
```

[↑ Back to docs](small_integer_cast_ut_cpp_docs.md)

### `lower`

```
        EXPECT_TRUE(IntegerTryCastToFixlen::Run(source, target));
        EXPECT_EQ(source, target.lower);
        EXPECT_EQ((static_cast<i16>(source)...
```

[↑ Back to docs](small_integer_cast_ut_cpp_docs.md)

### `lowest`

```
    {
        SmallIntT source = std::numeric_limits<SmallIntT>::lowest();
        DecimalT target;
```

[↑ Back to docs](small_integer_cast_ut_cpp_docs.md)


## M

### `MakeSmallInt`

```
    for (i64 i = 0; i < DEFAULT_VECTOR_SIZE; ++i) {
        Value v = Value::MakeSmallInt(static_cast<SmallIntT>(i));
        col_source->AppendValue(...
```

[↑ Back to docs](small_integer_cast_ut_cpp_docs.md)

### `make_shared`

```

        std::shared_ptr<DataType> data_type = std::make_shared<DataType>(LogicalType::kVarchar);
        std::shared_ptr<ColumnVector> col_varchar_pt...
```

[↑ Back to docs](small_integer_cast_ut_cpp_docs.md)

### `max`

```

        source = std::numeric_limits<SmallIntT>::max();
        EXPECT_FALSE(IntegerTryCastToFixlen::Run(source, target));
```

[↑ Back to docs](small_integer_cast_ut_cpp_docs.md)

### `may`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](small_integer_cast_ut_cpp_docs.md)

### `min`

```
    {
        SmallIntT source = std::numeric_limits<SmallIntT>::min();
        TinyIntT target;
```

[↑ Back to docs](small_integer_cast_ut_cpp_docs.md)

### `module`

```

module;

```

[↑ Back to docs](small_integer_cast_ut_cpp_docs.md)


## N

### `Not`

```
        bool result = small2varchar_ptr.function(col_source, col_target, DEFAULT_VECTOR_SIZE, cast_parameters);
        // Not all values are cast, th...
```

[↑ Back to docs](small_integer_cast_ut_cpp_docs.md)

### `namespace`

```

using namespace infinity;
class SmallIntegerCastTest : public BaseTest {};
```

[↑ Back to docs](small_integer_cast_ut_cpp_docs.md)

### `not`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](small_integer_cast_ut_cpp_docs.md)

### `nullptr`

```
        auto small2tiny_ptr = BindIntegerCast<SmallIntT>(*source_type, *target_type);
        EXPECT_NE(small2tiny_ptr.function, nullptr);

```

[↑ Back to docs](small_integer_cast_ut_cpp_docs.md)

### `numeric_limits`

```
    {
        SmallIntT source = std::numeric_limits<SmallIntT>::min();
        TinyIntT target;
```

[↑ Back to docs](small_integer_cast_ut_cpp_docs.md)


## O

### `obtain`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](small_integer_cast_ut_cpp_docs.md)

### `org`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](small_integer_cast_ut_cpp_docs.md)

### `other`

```

    // Throw exception when cast small int to other types.
    {
```

[↑ Back to docs](small_integer_cast_ut_cpp_docs.md)


## P

### `permissions`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](small_integer_cast_ut_cpp_docs.md)

### `public`

```
using namespace infinity;
class SmallIntegerCastTest : public BaseTest {};

```

[↑ Back to docs](small_integer_cast_ut_cpp_docs.md)


## R

### `RecoverableException`

```
        DataType target(LogicalType::kTimestamp);
        EXPECT_THROW_WITHOUT_STACKTRACE(BindIntegerCast<SmallIntT>(source, target), RecoverableExcep...
```

[↑ Back to docs](small_integer_cast_ut_cpp_docs.md)

### `Run`

```
        SmallIntT target;
        EXPECT_THROW_WITHOUT_STACKTRACE(IntegerTryCastToFixlen::Run(source, target), UnrecoverableException);
    }
```

[↑ Back to docs](small_integer_cast_ut_cpp_docs.md)

### `required`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](small_integer_cast_ut_cpp_docs.md)

### `reserved`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](small_integer_cast_ut_cpp_docs.md)

### `result`

```
        CastParameters cast_parameters;
        bool result = small2tiny_ptr.function(col_source, col_target, DEFAULT_VECTOR_SIZE, cast_parameters);
 ...
```

[↑ Back to docs](small_integer_cast_ut_cpp_docs.md)

### `rights`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](small_integer_cast_ut_cpp_docs.md)


## S

### `See`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](small_integer_cast_ut_cpp_docs.md)

### `SmallInt`

```
using namespace infinity;
class SmallIntegerCastTest : public BaseTest {};

```

[↑ Back to docs](small_integer_cast_ut_cpp_docs.md)

### `SmallIntT`

```
    {
        SmallIntT source = 0;
        SmallIntT target;
```

[↑ Back to docs](small_integer_cast_ut_cpp_docs.md)

### `SmallIntegerCastTest`

```
using namespace infinity;
class SmallIntegerCastTest : public BaseTest {};

```

[↑ Back to docs](small_integer_cast_ut_cpp_docs.md)

### `shared_ptr`

```

        std::shared_ptr<DataType> data_type = std::make_shared<DataType>(LogicalType::kVarchar);
        std::shared_ptr<ColumnVector> col_varchar_pt...
```

[↑ Back to docs](small_integer_cast_ut_cpp_docs.md)

### `size`

```
        src_str = std::to_string(source);
        EXPECT_EQ(src_str.size(), 6u);
        EXPECT_STREQ(src_str.c_str(), target.ToString().c_str());
```

[↑ Back to docs](small_integer_cast_ut_cpp_docs.md)

### `small`

```

module infinity_core:ut.small_integer_cast;

```

[↑ Back to docs](small_integer_cast_ut_cpp_docs.md)

### `small2bigint_ptr`

```
        std::shared_ptr<DataType> target_type = std::make_shared<DataType>(LogicalType::kBigInt);
        auto small2bigint_ptr = BindIntegerCast<Smal...
```

[↑ Back to docs](small_integer_cast_ut_cpp_docs.md)

### `small2decimal_ptr`

```
        std::shared_ptr<DataType> target_type = std::make_shared<DataType>(LogicalType::kDecimal);
        auto small2decimal_ptr = BindIntegerCast<Sm...
```

[↑ Back to docs](small_integer_cast_ut_cpp_docs.md)

### `small2double_ptr`

```
        std::shared_ptr<DataType> target_type = std::make_shared<DataType>(LogicalType::kDouble);
        auto small2double_ptr = BindIntegerCast<Smal...
```

[↑ Back to docs](small_integer_cast_ut_cpp_docs.md)

### `small2float_ptr`

```
        std::shared_ptr<DataType> target_type = std::make_shared<DataType>(LogicalType::kFloat);
        auto small2float_ptr = BindIntegerCast<SmallI...
```

[↑ Back to docs](small_integer_cast_ut_cpp_docs.md)

### `small2hugeint_ptr`

```
        std::shared_ptr<DataType> target_type = std::make_shared<DataType>(LogicalType::kHugeInt);
        auto small2hugeint_ptr = BindIntegerCast<Sm...
```

[↑ Back to docs](small_integer_cast_ut_cpp_docs.md)

### `small2integer_ptr`

```
        std::shared_ptr<DataType> target_type = std::make_shared<DataType>(LogicalType::kInteger);
        auto small2integer_ptr = BindIntegerCast<Sm...
```

[↑ Back to docs](small_integer_cast_ut_cpp_docs.md)

### `small2tiny_ptr`

```
        std::shared_ptr<DataType> target_type = std::make_shared<DataType>(LogicalType::kTinyInt);
        auto small2tiny_ptr = BindIntegerCast<Small...
```

[↑ Back to docs](small_integer_cast_ut_cpp_docs.md)

### `small2varchar_ptr`

```
        std::shared_ptr<DataType> target_type = std::make_shared<DataType>(LogicalType::kVarchar);
        auto small2varchar_ptr = BindIntegerCast<Sm...
```

[↑ Back to docs](small_integer_cast_ut_cpp_docs.md)

### `small_int`

```

module infinity_core:ut.small_integer_cast;

```

[↑ Back to docs](small_integer_cast_ut_cpp_docs.md)

### `small_integer_cast`

```

module infinity_core:ut.small_integer_cast;

```

[↑ Back to docs](small_integer_cast_ut_cpp_docs.md)

### `small_integer_cast0`

```

TEST_F(SmallIntegerCastTest, small_integer_cast0) {
    using namespace infinity;
```

[↑ Back to docs](small_integer_cast_ut_cpp_docs.md)

### `small_integer_cast1`

```

TEST_F(SmallIntegerCastTest, small_integer_cast1) {
    using namespace infinity;
```

[↑ Back to docs](small_integer_cast_ut_cpp_docs.md)

### `software`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](small_integer_cast_ut_cpp_docs.md)

### `source`

```

import global_resource_usage;
import internal_types;
```

[↑ Back to docs](small_integer_cast_ut_cpp_docs.md)

### `source_type`

```

    std::shared_ptr<DataType> source_type = std::make_shared<DataType>(LogicalType::kSmallInt);
    std::shared_ptr<ColumnVector> col_source = std::m...
```

[↑ Back to docs](small_integer_cast_ut_cpp_docs.md)

### `specific`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](small_integer_cast_ut_cpp_docs.md)

### `src_str`

```
        VarcharT target;
        std::string src_str, tgt_str;

```

[↑ Back to docs](small_integer_cast_ut_cpp_docs.md)

### `static_cast`

```
        EXPECT_EQ(source, target.lower);
        EXPECT_EQ((static_cast<i16>(source) < 0) * -1, target.upper);

```

[↑ Back to docs](small_integer_cast_ut_cpp_docs.md)

### `std`

```
    {
        SmallIntT source = std::numeric_limits<SmallIntT>::min();
        TinyIntT target;
```

[↑ Back to docs](small_integer_cast_ut_cpp_docs.md)

### `string`

```
        VarcharT target;
        std::string src_str, tgt_str;

```

[↑ Back to docs](small_integer_cast_ut_cpp_docs.md)


## T

### `TEST_F`

```

TEST_F(SmallIntegerCastTest, small_integer_cast0) {
    using namespace infinity;
```

[↑ Back to docs](small_integer_cast_ut_cpp_docs.md)

### `TODO`

```
    }
    // TODO:
    // Cast to decimal
```

[↑ Back to docs](small_integer_cast_ut_cpp_docs.md)

### `Throw`

```

    // Throw exception when cast small int to other types.
    {
```

[↑ Back to docs](small_integer_cast_ut_cpp_docs.md)

### `TinyInt`

```

    // TinyInt to SmallInt, throw exception
    {
```

[↑ Back to docs](small_integer_cast_ut_cpp_docs.md)

### `TinyIntT`

```
        SmallIntT source = std::numeric_limits<SmallIntT>::min();
        TinyIntT target;
        EXPECT_FALSE(IntegerTryCastToFixlen::Run(source, ta...
```

[↑ Back to docs](small_integer_cast_ut_cpp_docs.md)

### `ToString`

```
        EXPECT_EQ(src_str.size(), 6u);
        EXPECT_STREQ(src_str.c_str(), target.ToString().c_str());

```

[↑ Back to docs](small_integer_cast_ut_cpp_docs.md)

### `target`

```
        SmallIntT source = 0;
        SmallIntT target;
        EXPECT_THROW_WITHOUT_STACKTRACE(IntegerTryCastToFixlen::Run(source, target), Unrecover...
```

[↑ Back to docs](small_integer_cast_ut_cpp_docs.md)

### `target_type`

```
    {
        std::shared_ptr<DataType> target_type = std::make_shared<DataType>(LogicalType::kTinyInt);
        auto small2tiny_ptr = BindIntegerCast...
```

[↑ Back to docs](small_integer_cast_ut_cpp_docs.md)

### `tgt_str`

```
        VarcharT target;
        std::string src_str, tgt_str;

```

[↑ Back to docs](small_integer_cast_ut_cpp_docs.md)

### `the`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](small_integer_cast_ut_cpp_docs.md)

### `then`

```
        bool result = small2varchar_ptr.function(col_source, col_target, DEFAULT_VECTOR_SIZE, cast_parameters);
        // Not all values are cast, th...
```

[↑ Back to docs](small_integer_cast_ut_cpp_docs.md)

### `third_party`

```
import :infinity_exception;
import third_party;
import :logger;
```

[↑ Back to docs](small_integer_cast_ut_cpp_docs.md)

### `this`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](small_integer_cast_ut_cpp_docs.md)

### `throw`

```

    // TinyInt to SmallInt, throw exception
    {
```

[↑ Back to docs](small_integer_cast_ut_cpp_docs.md)

### `tiny`

```

    // cast small int column vector to tiny int column vector
    {
```

[↑ Back to docs](small_integer_cast_ut_cpp_docs.md)

### `tiny_int`

```
            }
            EXPECT_EQ(vx.value_.tiny_int, static_cast<TinyIntT>(check_value));
        }
```

[↑ Back to docs](small_integer_cast_ut_cpp_docs.md)

### `to_string`

```
        EXPECT_TRUE(IntegerTryCastToVarlen::Run(source, target, col_varchar_ptr.get()));
        src_str = std::to_string(source);
        EXPECT_EQ(s...
```

[↑ Back to docs](small_integer_cast_ut_cpp_docs.md)

### `type`

```
import global_resource_usage;
import internal_types;
import logical_type;
```

[↑ Back to docs](small_integer_cast_ut_cpp_docs.md)

### `types`

```
import global_resource_usage;
import internal_types;
import logical_type;
```

[↑ Back to docs](small_integer_cast_ut_cpp_docs.md)


## U

### `Unless`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](small_integer_cast_ut_cpp_docs.md)

### `UnrecoverableException`

```
        SmallIntT target;
        EXPECT_THROW_WITHOUT_STACKTRACE(IntegerTryCastToFixlen::Run(source, target), UnrecoverableException);
    }
```

[↑ Back to docs](small_integer_cast_ut_cpp_docs.md)

### `under`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](small_integer_cast_ut_cpp_docs.md)

### `unit_test`

```

#include "unit_test/gtest_expand.h"

```

[↑ Back to docs](small_integer_cast_ut_cpp_docs.md)

### `upper`

```
        EXPECT_EQ(source, target.lower);
        EXPECT_EQ((static_cast<i16>(source) < 0) * -1, target.upper);

```

[↑ Back to docs](small_integer_cast_ut_cpp_docs.md)

### `use`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](small_integer_cast_ut_cpp_docs.md)

### `using`

```

using namespace infinity;
class SmallIntegerCastTest : public BaseTest {};
```

[↑ Back to docs](small_integer_cast_ut_cpp_docs.md)


## V

### `Value`

```
    for (i64 i = 0; i < DEFAULT_VECTOR_SIZE; ++i) {
        Value v = Value::MakeSmallInt(static_cast<SmallIntT>(i));
        col_source->AppendValue(...
```

[↑ Back to docs](small_integer_cast_ut_cpp_docs.md)

### `Varchar`

```

    // SmallInt to VarcharT
    {
```

[↑ Back to docs](small_integer_cast_ut_cpp_docs.md)

### `VarcharT`

```

    // SmallInt to VarcharT
    {
```

[↑ Back to docs](small_integer_cast_ut_cpp_docs.md)

### `Version`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](small_integer_cast_ut_cpp_docs.md)

### `value`

```
import :column_expression;
import :value;
import :default_values;
```

[↑ Back to docs](small_integer_cast_ut_cpp_docs.md)

### `value_`

```
        EXPECT_EQ(vx.type().type(), LogicalType::kSmallInt);
        EXPECT_EQ(vx.value_.small_int, static_cast<SmallIntT>(i));
    }
```

[↑ Back to docs](small_integer_cast_ut_cpp_docs.md)

### `values`

```
import :value;
import :default_values;
import :data_block;
```

[↑ Back to docs](small_integer_cast_ut_cpp_docs.md)

### `vector`

```
import :cast_table;
import :column_vector;
import :integer_cast;
```

[↑ Back to docs](small_integer_cast_ut_cpp_docs.md)


## W

### `WARRANTIES`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](small_integer_cast_ut_cpp_docs.md)

### `WITHOUT`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](small_integer_cast_ut_cpp_docs.md)

### `when`

```

    // Throw exception when cast small int to other types.
    {
```

[↑ Back to docs](small_integer_cast_ut_cpp_docs.md)

### `with`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](small_integer_cast_ut_cpp_docs.md)

### `writing`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](small_integer_cast_ut_cpp_docs.md)

### `www`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](small_integer_cast_ut_cpp_docs.md)


## Y

### `You`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](small_integer_cast_ut_cpp_docs.md)

### `you`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](small_integer_cast_ut_cpp_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
