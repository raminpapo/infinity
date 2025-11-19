# Keywords Index: bool_cast_ut.cpp

**Source:** `src/unit_test/function/cast/bool_cast_ut.cpp`
**Total Keywords:** 158

---


## A

### `ANY`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](bool_cast_ut_cpp_docs.md)

### `All`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](bool_cast_ut_cpp_docs.md)

### `Apache`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](bool_cast_ut_cpp_docs.md)

### `AppendValue`

```
        Value v = Value::MakeBool(i % 2 == 0);
        col_bool->AppendValue(v);
        Value vx = col_bool->GetValueByIndex(i);
```

[↑ Back to docs](bool_cast_ut_cpp_docs.md)

### `aggregate_function`

```
import :function_set;
import :aggregate_function_set;
import :aggregate_function;
```

[↑ Back to docs](bool_cast_ut_cpp_docs.md)

### `aggregate_function_set`

```
import :function_set;
import :aggregate_function_set;
import :aggregate_function;
```

[↑ Back to docs](bool_cast_ut_cpp_docs.md)

### `agreed`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](bool_cast_ut_cpp_docs.md)

### `and`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](bool_cast_ut_cpp_docs.md)

### `apache`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](bool_cast_ut_cpp_docs.md)

### `applicable`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](bool_cast_ut_cpp_docs.md)

### `auto`

```
    //        std::shared_ptr<DataType> varchar_type = std::make_shared<DataType>(LogicalType::kVarchar);
    //        auto bool2varchar_ptr = BindBo...
```

[↑ Back to docs](bool_cast_ut_cpp_docs.md)


## B

### `BASIS`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](bool_cast_ut_cpp_docs.md)

### `BaseTest`

```
using namespace infinity;
class BoolCastTest : public BaseTest {
    void SetUp() override {
```

[↑ Back to docs](bool_cast_ut_cpp_docs.md)

### `BindBoolCast`

```
    //        std::shared_ptr<DataType> varchar_type = std::make_shared<DataType>(LogicalType::kVarchar);
    //        auto bool2varchar_ptr = BindBo...
```

[↑ Back to docs](bool_cast_ut_cpp_docs.md)

### `BoolCastTest`

```
using namespace infinity;
class BoolCastTest : public BaseTest {
    void SetUp() override {
```

[↑ Back to docs](bool_cast_ut_cpp_docs.md)

### `BooleanT`

```

    // BooleanT to BooleanT, throw exception
    {
```

[↑ Back to docs](bool_cast_ut_cpp_docs.md)

### `base_test`

```

import :ut.base_test;
import :infinity_exception;
```

[↑ Back to docs](bool_cast_ut_cpp_docs.md)

### `bool`

```

module infinity_core:ut.bool_cast;

```

[↑ Back to docs](bool_cast_ut_cpp_docs.md)

### `bool2varchar_ptr`

```
    //        std::shared_ptr<DataType> varchar_type = std::make_shared<DataType>(LogicalType::kVarchar);
    //        auto bool2varchar_ptr = BindBo...
```

[↑ Back to docs](bool_cast_ut_cpp_docs.md)

### `bool_cast`

```

module infinity_core:ut.bool_cast;

```

[↑ Back to docs](bool_cast_ut_cpp_docs.md)

### `bool_cast0`

```

TEST_F(BoolCastTest, bool_cast0) {
    using namespace infinity;
```

[↑ Back to docs](bool_cast_ut_cpp_docs.md)

### `bool_cast1`

```

TEST_F(BoolCastTest, bool_cast1) {
    using namespace infinity;
```

[↑ Back to docs](bool_cast_ut_cpp_docs.md)

### `bool_type`

```

    std::shared_ptr<DataType> bool_type = std::make_shared<DataType>(LogicalType::kBoolean);

```

[↑ Back to docs](bool_cast_ut_cpp_docs.md)

### `boolean`

```
        EXPECT_EQ(vx.type().type(), LogicalType::kBoolean);
        EXPECT_EQ(vx.value_.boolean, i % 2 == 0);
    }
```

[↑ Back to docs](bool_cast_ut_cpp_docs.md)

### `bound_cast_func`

```
import :bool_cast;
import :bound_cast_func;

```

[↑ Back to docs](bool_cast_ut_cpp_docs.md)


## C

### `CONDITIONS`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](bool_cast_ut_cpp_docs.md)

### `CastParameters`

```
    //
    //        CastParameters cast_parameters;
    //        bool result = bool2varchar_ptr.function(col_bool, col_varchar_ptr, DEFAULT_VECTOR_S...
```

[↑ Back to docs](bool_cast_ut_cpp_docs.md)

### `ColumnVector`

```

    std::shared_ptr<ColumnVector> col_bool = std::make_shared<ColumnVector>(bool_type);
    col_bool->Initialize();
```

[↑ Back to docs](bool_cast_ut_cpp_docs.md)

### `Copyright`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](bool_cast_ut_cpp_docs.md)

### `c_str`

```
    //        String result = String(target.short_.data_, 4);
    //        EXPECT_STREQ("true", result.c_str());
    //
```

[↑ Back to docs](bool_cast_ut_cpp_docs.md)

### `cast`

```

module infinity_core:ut.bool_cast;

```

[↑ Back to docs](bool_cast_ut_cpp_docs.md)

### `cast_parameters`

```
    //
    //        CastParameters cast_parameters;
    //        bool result = bool2varchar_ptr.function(col_bool, col_varchar_ptr, DEFAULT_VECTOR_S...
```

[↑ Back to docs](bool_cast_ut_cpp_docs.md)

### `cast_table`

```
import :data_block;
import :cast_table;
import :column_vector;
```

[↑ Back to docs](bool_cast_ut_cpp_docs.md)

### `class`

```
using namespace infinity;
class BoolCastTest : public BaseTest {
    void SetUp() override {
```

[↑ Back to docs](bool_cast_ut_cpp_docs.md)

### `col_bool`

```

    std::shared_ptr<ColumnVector> col_bool = std::make_shared<ColumnVector>(bool_type);
    col_bool->Initialize();
```

[↑ Back to docs](bool_cast_ut_cpp_docs.md)

### `col_varchar_ptr`

```
    //
    //        std::shared_ptr<ColumnVector> col_varchar_ptr = std::make_shared<ColumnVector>(varchar_type);
    //        col_varchar_ptr->Init...
```

[↑ Back to docs](bool_cast_ut_cpp_docs.md)

### `column`

```
import :function;
import :column_expression;
import :value;
```

[↑ Back to docs](bool_cast_ut_cpp_docs.md)

### `column_expression`

```
import :function;
import :column_expression;
import :value;
```

[↑ Back to docs](bool_cast_ut_cpp_docs.md)

### `column_vector`

```
import :cast_table;
import :column_vector;
import :bool_cast;
```

[↑ Back to docs](bool_cast_ut_cpp_docs.md)

### `compliance`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](bool_cast_ut_cpp_docs.md)

### `copy`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](bool_cast_ut_cpp_docs.md)


## D

### `DEFAULT_VECTOR_SIZE`

```

    for (i64 i = 0; i < DEFAULT_VECTOR_SIZE; ++i) {
        Value v = Value::MakeBool(i % 2 == 0);
```

[↑ Back to docs](bool_cast_ut_cpp_docs.md)

### `DataType`

```

    std::shared_ptr<DataType> bool_type = std::make_shared<DataType>(LogicalType::kBoolean);

```

[↑ Back to docs](bool_cast_ut_cpp_docs.md)

### `data_`

```
import :default_values;
import :data_block;
import :cast_table;
```

[↑ Back to docs](bool_cast_ut_cpp_docs.md)

### `data_block`

```
import :default_values;
import :data_block;
import :cast_table;
```

[↑ Back to docs](bool_cast_ut_cpp_docs.md)

### `data_type`

```
import logical_type;
import data_type;

```

[↑ Back to docs](bool_cast_ut_cpp_docs.md)

### `default_values`

```
import :value;
import :default_values;
import :data_block;
```

[↑ Back to docs](bool_cast_ut_cpp_docs.md)

### `distributed`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](bool_cast_ut_cpp_docs.md)


## E

### `EXPECT_EQ`

```
        Value vx = col_bool->GetValueByIndex(i);
        EXPECT_EQ(vx.type().type(), LogicalType::kBoolean);
        EXPECT_EQ(vx.value_.boolean, i % ...
```

[↑ Back to docs](bool_cast_ut_cpp_docs.md)

### `EXPECT_NE`

```
    //        auto bool2varchar_ptr = BindBoolCast(*bool_type, *varchar_type);
    //        EXPECT_NE(bool2varchar_ptr.function, nullptr);
    //
```

[↑ Back to docs](bool_cast_ut_cpp_docs.md)

### `EXPECT_STREQ`

```
    //        String result = String(target.short_.data_, 4);
    //        EXPECT_STREQ("true", result.c_str());
    //
```

[↑ Back to docs](bool_cast_ut_cpp_docs.md)

### `EXPECT_THROW_WITHOUT_STACKTRACE`

```
        BooleanT target;
        EXPECT_THROW_WITHOUT_STACKTRACE(TryCastBoolean::Run(source, target), RecoverableException);
    }
```

[↑ Back to docs](bool_cast_ut_cpp_docs.md)

### `EXPECT_TRUE`

```
    //        VarcharT target;
    //        EXPECT_TRUE(TryCastBoolean::Run(source, target));
    //        String result = String(target.short_.data...
```

[↑ Back to docs](bool_cast_ut_cpp_docs.md)

### `either`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](bool_cast_ut_cpp_docs.md)

### `else`

```
    //                EXPECT_STREQ(res.c_str(), "true");
    //            } else {
    //                EXPECT_STREQ(res.c_str(), "false");
```

[↑ Back to docs](bool_cast_ut_cpp_docs.md)

### `endif`

```
        infinity::GlobalResourceUsage::Init();
#endif
        SetPrintStacktrace(false);
```

[↑ Back to docs](bool_cast_ut_cpp_docs.md)

### `except`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](bool_cast_ut_cpp_docs.md)

### `exception`

```
import :ut.base_test;
import :infinity_exception;
import third_party;
```

[↑ Back to docs](bool_cast_ut_cpp_docs.md)

### `express`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](bool_cast_ut_cpp_docs.md)


## F

### `false`

```
#endif
        SetPrintStacktrace(false);
    }
```

[↑ Back to docs](bool_cast_ut_cpp_docs.md)

### `file`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](bool_cast_ut_cpp_docs.md)

### `for`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](bool_cast_ut_cpp_docs.md)

### `func_ptr`

```
    //        DataType target(LogicalType::kVarchar);
    //        auto func_ptr = BindBoolCast(source, target);
    //        EXPECT_NE(func_ptr.fun...
```

[↑ Back to docs](bool_cast_ut_cpp_docs.md)

### `function`

```
import :infinity_context;
import :function_set;
import :aggregate_function_set;
```

[↑ Back to docs](bool_cast_ut_cpp_docs.md)

### `function_set`

```
import :infinity_context;
import :function_set;
import :aggregate_function_set;
```

[↑ Back to docs](bool_cast_ut_cpp_docs.md)


## G

### `GetValueByIndex`

```
        col_bool->AppendValue(v);
        Value vx = col_bool->GetValueByIndex(i);
    }
```

[↑ Back to docs](bool_cast_ut_cpp_docs.md)

### `GlobalResourceUsage`

```
#ifdef INFINITY_DEBUG
        infinity::GlobalResourceUsage::Init();
#endif
```

[↑ Back to docs](bool_cast_ut_cpp_docs.md)

### `global_resource_usage`

```

import global_resource_usage;
import internal_types;
```

[↑ Back to docs](bool_cast_ut_cpp_docs.md)

### `governing`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](bool_cast_ut_cpp_docs.md)

### `gtest_expand`

```

#include "unit_test/gtest_expand.h"

```

[↑ Back to docs](bool_cast_ut_cpp_docs.md)


## H

### `https`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](bool_cast_ut_cpp_docs.md)


## I

### `INFINITY_DEBUG`

```
    void SetUp() override {
#ifdef INFINITY_DEBUG
        infinity::GlobalResourceUsage::Init();
```

[↑ Back to docs](bool_cast_ut_cpp_docs.md)

### `Inc`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](bool_cast_ut_cpp_docs.md)

### `InfiniFlow`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](bool_cast_ut_cpp_docs.md)

### `Init`

```
#ifdef INFINITY_DEBUG
        infinity::GlobalResourceUsage::Init();
#endif
```

[↑ Back to docs](bool_cast_ut_cpp_docs.md)

### `Initialize`

```
    std::shared_ptr<ColumnVector> col_bool = std::make_shared<ColumnVector>(bool_type);
    col_bool->Initialize();

```

[↑ Back to docs](bool_cast_ut_cpp_docs.md)

### `i64`

```

    for (i64 i = 0; i < DEFAULT_VECTOR_SIZE; ++i) {
        Value v = Value::MakeBool(i % 2 == 0);
```

[↑ Back to docs](bool_cast_ut_cpp_docs.md)

### `ifdef`

```
    void SetUp() override {
#ifdef INFINITY_DEBUG
        infinity::GlobalResourceUsage::Init();
```

[↑ Back to docs](bool_cast_ut_cpp_docs.md)

### `implied`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](bool_cast_ut_cpp_docs.md)

### `import`

```

import :ut.base_test;
import :infinity_exception;
```

[↑ Back to docs](bool_cast_ut_cpp_docs.md)

### `include`

```

#include "unit_test/gtest_expand.h"

```

[↑ Back to docs](bool_cast_ut_cpp_docs.md)

### `infinity`

```

module infinity_core:ut.bool_cast;

```

[↑ Back to docs](bool_cast_ut_cpp_docs.md)

### `infinity_context`

```
import :logger;
import :infinity_context;
import :function_set;
```

[↑ Back to docs](bool_cast_ut_cpp_docs.md)

### `infinity_core`

```

module infinity_core:ut.bool_cast;

```

[↑ Back to docs](bool_cast_ut_cpp_docs.md)

### `infinity_exception`

```
import :ut.base_test;
import :infinity_exception;
import third_party;
```

[↑ Back to docs](bool_cast_ut_cpp_docs.md)

### `internal_types`

```
import global_resource_usage;
import internal_types;
import logical_type;
```

[↑ Back to docs](bool_cast_ut_cpp_docs.md)


## K

### `KIND`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](bool_cast_ut_cpp_docs.md)


## L

### `LICENSE`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](bool_cast_ut_cpp_docs.md)

### `License`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](bool_cast_ut_cpp_docs.md)

### `Licensed`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](bool_cast_ut_cpp_docs.md)

### `LogicalType`

```

    std::shared_ptr<DataType> bool_type = std::make_shared<DataType>(LogicalType::kBoolean);

```

[↑ Back to docs](bool_cast_ut_cpp_docs.md)

### `language`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](bool_cast_ut_cpp_docs.md)

### `law`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](bool_cast_ut_cpp_docs.md)

### `length_`

```
    //            EXPECT_EQ(vx.type().type(), LogicalType::kVarchar);
    //            String res = String(vx.value_.varchar.short_.data_, vx.value_....
```

[↑ Back to docs](bool_cast_ut_cpp_docs.md)

### `licenses`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](bool_cast_ut_cpp_docs.md)

### `limitations`

```
// See the License for the specific language governing permissions and
// limitations under the License.

```

[↑ Back to docs](bool_cast_ut_cpp_docs.md)

### `logger`

```
import third_party;
import :logger;
import :infinity_context;
```

[↑ Back to docs](bool_cast_ut_cpp_docs.md)

### `logical_type`

```
import internal_types;
import logical_type;
import data_type;
```

[↑ Back to docs](bool_cast_ut_cpp_docs.md)


## M

### `MakeBool`

```
    for (i64 i = 0; i < DEFAULT_VECTOR_SIZE; ++i) {
        Value v = Value::MakeBool(i % 2 == 0);
        col_bool->AppendValue(v);
```

[↑ Back to docs](bool_cast_ut_cpp_docs.md)

### `make_shared`

```

    std::shared_ptr<DataType> bool_type = std::make_shared<DataType>(LogicalType::kBoolean);

```

[↑ Back to docs](bool_cast_ut_cpp_docs.md)

### `may`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](bool_cast_ut_cpp_docs.md)

### `module`

```

module;

```

[↑ Back to docs](bool_cast_ut_cpp_docs.md)


## N

### `namespace`

```

using namespace infinity;
class BoolCastTest : public BaseTest {
```

[↑ Back to docs](bool_cast_ut_cpp_docs.md)

### `not`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](bool_cast_ut_cpp_docs.md)

### `nullptr`

```
    //        auto bool2varchar_ptr = BindBoolCast(*bool_type, *varchar_type);
    //        EXPECT_NE(bool2varchar_ptr.function, nullptr);
    //
```

[↑ Back to docs](bool_cast_ut_cpp_docs.md)


## O

### `obtain`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](bool_cast_ut_cpp_docs.md)

### `org`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](bool_cast_ut_cpp_docs.md)

### `override`

```
class BoolCastTest : public BaseTest {
    void SetUp() override {
#ifdef INFINITY_DEBUG
```

[↑ Back to docs](bool_cast_ut_cpp_docs.md)


## P

### `permissions`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](bool_cast_ut_cpp_docs.md)

### `public`

```
using namespace infinity;
class BoolCastTest : public BaseTest {
    void SetUp() override {
```

[↑ Back to docs](bool_cast_ut_cpp_docs.md)


## R

### `RecoverableException`

```
        BooleanT target;
        EXPECT_THROW_WITHOUT_STACKTRACE(TryCastBoolean::Run(source, target), RecoverableException);
    }
```

[↑ Back to docs](bool_cast_ut_cpp_docs.md)

### `Run`

```
        BooleanT target;
        EXPECT_THROW_WITHOUT_STACKTRACE(TryCastBoolean::Run(source, target), RecoverableException);
    }
```

[↑ Back to docs](bool_cast_ut_cpp_docs.md)

### `required`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](bool_cast_ut_cpp_docs.md)

### `res`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](bool_cast_ut_cpp_docs.md)

### `reserved`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](bool_cast_ut_cpp_docs.md)

### `result`

```
    //        EXPECT_TRUE(TryCastBoolean::Run(source, target));
    //        String result = String(target.short_.data_, 4);
    //        EXPECT_STR...
```

[↑ Back to docs](bool_cast_ut_cpp_docs.md)

### `rights`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](bool_cast_ut_cpp_docs.md)


## S

### `See`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](bool_cast_ut_cpp_docs.md)

### `SetPrintStacktrace`

```
#endif
        SetPrintStacktrace(false);
    }
```

[↑ Back to docs](bool_cast_ut_cpp_docs.md)

### `SetUp`

```
class BoolCastTest : public BaseTest {
    void SetUp() override {
#ifdef INFINITY_DEBUG
```

[↑ Back to docs](bool_cast_ut_cpp_docs.md)

### `String`

```
    //        EXPECT_TRUE(TryCastBoolean::Run(source, target));
    //        String result = String(target.short_.data_, 4);
    //        EXPECT_STR...
```

[↑ Back to docs](bool_cast_ut_cpp_docs.md)

### `shared_ptr`

```

    std::shared_ptr<DataType> bool_type = std::make_shared<DataType>(LogicalType::kBoolean);

```

[↑ Back to docs](bool_cast_ut_cpp_docs.md)

### `short_`

```
    //        EXPECT_TRUE(TryCastBoolean::Run(source, target));
    //        String result = String(target.short_.data_, 4);
    //        EXPECT_STR...
```

[↑ Back to docs](bool_cast_ut_cpp_docs.md)

### `software`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](bool_cast_ut_cpp_docs.md)

### `source`

```

import global_resource_usage;
import internal_types;
```

[↑ Back to docs](bool_cast_ut_cpp_docs.md)

### `specific`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](bool_cast_ut_cpp_docs.md)

### `std`

```

    std::shared_ptr<DataType> bool_type = std::make_shared<DataType>(LogicalType::kBoolean);

```

[↑ Back to docs](bool_cast_ut_cpp_docs.md)


## T

### `TEST_F`

```

TEST_F(BoolCastTest, bool_cast0) {
    using namespace infinity;
```

[↑ Back to docs](bool_cast_ut_cpp_docs.md)

### `TearDown`

```

    void TearDown() override {}
};
```

[↑ Back to docs](bool_cast_ut_cpp_docs.md)

### `TryCastBoolean`

```
        BooleanT target;
        EXPECT_THROW_WITHOUT_STACKTRACE(TryCastBoolean::Run(source, target), RecoverableException);
    }
```

[↑ Back to docs](bool_cast_ut_cpp_docs.md)

### `target`

```
        BooleanT source = true;
        BooleanT target;
        EXPECT_THROW_WITHOUT_STACKTRACE(TryCastBoolean::Run(source, target), RecoverableExcep...
```

[↑ Back to docs](bool_cast_ut_cpp_docs.md)

### `the`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](bool_cast_ut_cpp_docs.md)

### `third_party`

```
import :infinity_exception;
import third_party;
import :logger;
```

[↑ Back to docs](bool_cast_ut_cpp_docs.md)

### `this`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](bool_cast_ut_cpp_docs.md)

### `throw`

```

    // BooleanT to BooleanT, throw exception
    {
```

[↑ Back to docs](bool_cast_ut_cpp_docs.md)

### `true`

```
    {
        BooleanT source = true;
        BooleanT target;
```

[↑ Back to docs](bool_cast_ut_cpp_docs.md)

### `type`

```
import global_resource_usage;
import internal_types;
import logical_type;
```

[↑ Back to docs](bool_cast_ut_cpp_docs.md)


## U

### `Unless`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](bool_cast_ut_cpp_docs.md)

### `under`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](bool_cast_ut_cpp_docs.md)

### `unit_test`

```

#include "unit_test/gtest_expand.h"

```

[↑ Back to docs](bool_cast_ut_cpp_docs.md)

### `use`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](bool_cast_ut_cpp_docs.md)

### `using`

```

using namespace infinity;
class BoolCastTest : public BaseTest {
```

[↑ Back to docs](bool_cast_ut_cpp_docs.md)


## V

### `Value`

```
    for (i64 i = 0; i < DEFAULT_VECTOR_SIZE; ++i) {
        Value v = Value::MakeBool(i % 2 == 0);
        col_bool->AppendValue(v);
```

[↑ Back to docs](bool_cast_ut_cpp_docs.md)

### `VarcharT`

```
    }
    // BooleanT to VarcharT
    //    {
```

[↑ Back to docs](bool_cast_ut_cpp_docs.md)

### `Version`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](bool_cast_ut_cpp_docs.md)

### `value`

```
import :column_expression;
import :value;
import :default_values;
```

[↑ Back to docs](bool_cast_ut_cpp_docs.md)

### `value_`

```
        EXPECT_EQ(vx.type().type(), LogicalType::kBoolean);
        EXPECT_EQ(vx.value_.boolean, i % 2 == 0);
    }
```

[↑ Back to docs](bool_cast_ut_cpp_docs.md)

### `varchar`

```

    // cast bool column vector to varchar column vector
    //    {
```

[↑ Back to docs](bool_cast_ut_cpp_docs.md)

### `varchar_type`

```
    //    {
    //        std::shared_ptr<DataType> varchar_type = std::make_shared<DataType>(LogicalType::kVarchar);
    //        auto bool2varchar_...
```

[↑ Back to docs](bool_cast_ut_cpp_docs.md)

### `vector`

```
import :cast_table;
import :column_vector;
import :bool_cast;
```

[↑ Back to docs](bool_cast_ut_cpp_docs.md)

### `void`

```
class BoolCastTest : public BaseTest {
    void SetUp() override {
#ifdef INFINITY_DEBUG
```

[↑ Back to docs](bool_cast_ut_cpp_docs.md)


## W

### `WARRANTIES`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](bool_cast_ut_cpp_docs.md)

### `WITHOUT`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](bool_cast_ut_cpp_docs.md)

### `with`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](bool_cast_ut_cpp_docs.md)

### `writing`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](bool_cast_ut_cpp_docs.md)

### `www`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](bool_cast_ut_cpp_docs.md)


## Y

### `You`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](bool_cast_ut_cpp_docs.md)

### `you`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](bool_cast_ut_cpp_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
