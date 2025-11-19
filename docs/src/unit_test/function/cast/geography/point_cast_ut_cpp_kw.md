# Keywords Index: point_cast_ut.cpp

**Source:** `src/unit_test/function/cast/geography/point_cast_ut.cpp`
**Total Keywords:** 143

---


## A

### `ANY`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](point_cast_ut_cpp_docs.md)

### `All`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](point_cast_ut_cpp_docs.md)

### `Apache`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](point_cast_ut_cpp_docs.md)

### `AppendValue`

```
        Value v = Value::MakePoint(PointT(static_cast<f64>(i), static_cast<f64>(i)));
        col_source->AppendValue(v);
        Value vx = col_sourc...
```

[↑ Back to docs](point_cast_ut_cpp_docs.md)

### `aggregate_function`

```
import :function_set;
import :aggregate_function_set;
import :aggregate_function;
```

[↑ Back to docs](point_cast_ut_cpp_docs.md)

### `aggregate_function_set`

```
import :function_set;
import :aggregate_function_set;
import :aggregate_function;
```

[↑ Back to docs](point_cast_ut_cpp_docs.md)

### `agreed`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](point_cast_ut_cpp_docs.md)

### `and`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](point_cast_ut_cpp_docs.md)

### `apache`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](point_cast_ut_cpp_docs.md)

### `applicable`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](point_cast_ut_cpp_docs.md)

### `auto`

```
        std::shared_ptr<DataType> target_type = std::make_shared<DataType>(LogicalType::kVarchar);
        auto source2target_ptr = BindGeographyCast<...
```

[↑ Back to docs](point_cast_ut_cpp_docs.md)


## B

### `BASIS`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](point_cast_ut_cpp_docs.md)

### `BaseTest`

```

class PointCastTest : public BaseTest {};

```

[↑ Back to docs](point_cast_ut_cpp_docs.md)

### `BindGeographyCast`

```

    // Call BindGeographyCast with wrong type of parameters
    {
```

[↑ Back to docs](point_cast_ut_cpp_docs.md)

### `base_test`

```

import :ut.base_test;
import third_party;
```

[↑ Back to docs](point_cast_ut_cpp_docs.md)

### `bound_cast_func`

```
import :geography_cast;
import :bound_cast_func;

```

[↑ Back to docs](point_cast_ut_cpp_docs.md)


## C

### `CONDITIONS`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](point_cast_ut_cpp_docs.md)

### `Call`

```

    // Call BindGeographyCast with wrong type of parameters
    {
```

[↑ Back to docs](point_cast_ut_cpp_docs.md)

### `CastParameters`

```

        CastParameters cast_parameters;
        EXPECT_THROW_WITHOUT_STACKTRACE(source2target_ptr.function(col_source, col_target, DEFAULT_VECTOR_SIZ...
```

[↑ Back to docs](point_cast_ut_cpp_docs.md)

### `ColumnVector`

```
        std::shared_ptr<DataType> data_type = std::make_shared<DataType>(LogicalType::kVarchar);
        std::shared_ptr<ColumnVector> col_varchar_ptr...
```

[↑ Back to docs](point_cast_ut_cpp_docs.md)

### `Copyright`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](point_cast_ut_cpp_docs.md)

### `cast`

```

module infinity_core:ut.point_cast;

```

[↑ Back to docs](point_cast_ut_cpp_docs.md)

### `cast_parameters`

```

        CastParameters cast_parameters;
        EXPECT_THROW_WITHOUT_STACKTRACE(source2target_ptr.function(col_source, col_target, DEFAULT_VECTOR_SIZ...
```

[↑ Back to docs](point_cast_ut_cpp_docs.md)

### `cast_table`

```
import :data_block;
import :cast_table;
import :column_vector;
```

[↑ Back to docs](point_cast_ut_cpp_docs.md)

### `class`

```

class PointCastTest : public BaseTest {};

```

[↑ Back to docs](point_cast_ut_cpp_docs.md)

### `col_source`

```
    std::shared_ptr<DataType> source_type = std::make_shared<DataType>(LogicalType::kPoint);
    std::shared_ptr<ColumnVector> col_source = std::make_...
```

[↑ Back to docs](point_cast_ut_cpp_docs.md)

### `col_target`

```

        std::shared_ptr<ColumnVector> col_target = std::make_shared<ColumnVector>(target_type);
        col_target->Initialize();
```

[↑ Back to docs](point_cast_ut_cpp_docs.md)

### `col_varchar_ptr`

```
        std::shared_ptr<DataType> data_type = std::make_shared<DataType>(LogicalType::kVarchar);
        std::shared_ptr<ColumnVector> col_varchar_ptr...
```

[↑ Back to docs](point_cast_ut_cpp_docs.md)

### `column`

```
import :function;
import :column_expression;
import :value;
```

[↑ Back to docs](point_cast_ut_cpp_docs.md)

### `column_expression`

```
import :function;
import :column_expression;
import :value;
```

[↑ Back to docs](point_cast_ut_cpp_docs.md)

### `column_vector`

```
import :cast_table;
import :column_vector;
import :geography_cast;
```

[↑ Back to docs](point_cast_ut_cpp_docs.md)

### `compliance`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](point_cast_ut_cpp_docs.md)

### `copy`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](point_cast_ut_cpp_docs.md)


## D

### `DEFAULT_VECTOR_SIZE`

```
    col_source->Initialize();
    for (i64 i = 0; i < DEFAULT_VECTOR_SIZE; ++i) {
        Value v = Value::MakePoint(PointT(static_cast<f64>(i), stati...
```

[↑ Back to docs](point_cast_ut_cpp_docs.md)

### `DataType`

```

        std::shared_ptr<DataType> data_type = std::make_shared<DataType>(LogicalType::kVarchar);
        std::shared_ptr<ColumnVector> col_varchar_pt...
```

[↑ Back to docs](point_cast_ut_cpp_docs.md)

### `data_block`

```
import :default_values;
import :data_block;
import :cast_table;
```

[↑ Back to docs](point_cast_ut_cpp_docs.md)

### `data_type`

```
import logical_type;
import data_type;

```

[↑ Back to docs](point_cast_ut_cpp_docs.md)

### `default_values`

```
import :value;
import :default_values;
import :data_block;
```

[↑ Back to docs](point_cast_ut_cpp_docs.md)

### `distributed`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](point_cast_ut_cpp_docs.md)


## E

### `EXPECT_EQ`

```
        Value vx = col_source->GetValueByIndex(i);
        EXPECT_EQ(vx.type().type(), LogicalType::kPoint);
        EXPECT_FLOAT_EQ(vx.value_.point.x...
```

[↑ Back to docs](point_cast_ut_cpp_docs.md)

### `EXPECT_FLOAT_EQ`

```
        EXPECT_EQ(vx.type().type(), LogicalType::kPoint);
        EXPECT_FLOAT_EQ(vx.value_.point.x, static_cast<f64>(i));
        EXPECT_FLOAT_EQ(vx....
```

[↑ Back to docs](point_cast_ut_cpp_docs.md)

### `EXPECT_NE`

```
        auto source2target_ptr = BindGeographyCast<PointT>(*source_type, *target_type);
        EXPECT_NE(source2target_ptr.function, nullptr);

```

[↑ Back to docs](point_cast_ut_cpp_docs.md)

### `EXPECT_THROW_WITHOUT_STACKTRACE`

```
        TinyIntT target;
        EXPECT_THROW_WITHOUT_STACKTRACE(GeographyTryCastToVarlen::Run(source, target, nullptr), UnrecoverableException);
    ...
```

[↑ Back to docs](point_cast_ut_cpp_docs.md)

### `either`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](point_cast_ut_cpp_docs.md)

### `except`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](point_cast_ut_cpp_docs.md)

### `express`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](point_cast_ut_cpp_docs.md)


## F

### `f64`

```
    for (i64 i = 0; i < DEFAULT_VECTOR_SIZE; ++i) {
        Value v = Value::MakePoint(PointT(static_cast<f64>(i), static_cast<f64>(i)));
        col_...
```

[↑ Back to docs](point_cast_ut_cpp_docs.md)

### `file`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](point_cast_ut_cpp_docs.md)

### `for`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](point_cast_ut_cpp_docs.md)

### `function`

```
import :infinity_context;
import :function_set;
import :aggregate_function_set;
```

[↑ Back to docs](point_cast_ut_cpp_docs.md)

### `function_set`

```
import :infinity_context;
import :function_set;
import :aggregate_function_set;
```

[↑ Back to docs](point_cast_ut_cpp_docs.md)


## G

### `GeographyTryCastToVarlen`

```
        TinyIntT target;
        EXPECT_THROW_WITHOUT_STACKTRACE(GeographyTryCastToVarlen::Run(source, target, nullptr), UnrecoverableException);
    ...
```

[↑ Back to docs](point_cast_ut_cpp_docs.md)

### `GetValueByIndex`

```
        col_source->AppendValue(v);
        Value vx = col_source->GetValueByIndex(i);
    }
```

[↑ Back to docs](point_cast_ut_cpp_docs.md)

### `geography_cast`

```
import :column_vector;
import :geography_cast;
import :bound_cast_func;
```

[↑ Back to docs](point_cast_ut_cpp_docs.md)

### `get`

```
        PointT source;
        TinyIntT target;
        EXPECT_THROW_WITHOUT_STACKTRACE(GeographyTryCastToVarlen::Run(source, target, nullptr), Unreco...
```

[↑ Back to docs](point_cast_ut_cpp_docs.md)

### `global_resource_usage`

```

import global_resource_usage;
import internal_types;
```

[↑ Back to docs](point_cast_ut_cpp_docs.md)

### `governing`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](point_cast_ut_cpp_docs.md)

### `gtest_expand`

```

#include "unit_test/gtest_expand.h"

```

[↑ Back to docs](point_cast_ut_cpp_docs.md)


## H

### `https`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](point_cast_ut_cpp_docs.md)


## I

### `Inc`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](point_cast_ut_cpp_docs.md)

### `InfiniFlow`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](point_cast_ut_cpp_docs.md)

### `Initialize`

```
        std::shared_ptr<ColumnVector> col_varchar_ptr = std::make_shared<ColumnVector>(data_type);
        col_varchar_ptr->Initialize();

```

[↑ Back to docs](point_cast_ut_cpp_docs.md)

### `i64`

```
    col_source->Initialize();
    for (i64 i = 0; i < DEFAULT_VECTOR_SIZE; ++i) {
        Value v = Value::MakePoint(PointT(static_cast<f64>(i), stati...
```

[↑ Back to docs](point_cast_ut_cpp_docs.md)

### `implied`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](point_cast_ut_cpp_docs.md)

### `import`

```

import :ut.base_test;
import third_party;
```

[↑ Back to docs](point_cast_ut_cpp_docs.md)

### `include`

```

#include "unit_test/gtest_expand.h"

```

[↑ Back to docs](point_cast_ut_cpp_docs.md)

### `infinity`

```

module infinity_core:ut.point_cast;

```

[↑ Back to docs](point_cast_ut_cpp_docs.md)

### `infinity_context`

```
import :logger;
import :infinity_context;
import :function_set;
```

[↑ Back to docs](point_cast_ut_cpp_docs.md)

### `infinity_core`

```

module infinity_core:ut.point_cast;

```

[↑ Back to docs](point_cast_ut_cpp_docs.md)

### `internal_types`

```
import global_resource_usage;
import internal_types;
import logical_type;
```

[↑ Back to docs](point_cast_ut_cpp_docs.md)


## K

### `KIND`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](point_cast_ut_cpp_docs.md)


## L

### `LICENSE`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](point_cast_ut_cpp_docs.md)

### `License`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](point_cast_ut_cpp_docs.md)

### `Licensed`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](point_cast_ut_cpp_docs.md)

### `LogicalType`

```

        std::shared_ptr<DataType> data_type = std::make_shared<DataType>(LogicalType::kVarchar);
        std::shared_ptr<ColumnVector> col_varchar_pt...
```

[↑ Back to docs](point_cast_ut_cpp_docs.md)

### `language`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](point_cast_ut_cpp_docs.md)

### `law`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](point_cast_ut_cpp_docs.md)

### `licenses`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](point_cast_ut_cpp_docs.md)

### `limitations`

```
// See the License for the specific language governing permissions and
// limitations under the License.

```

[↑ Back to docs](point_cast_ut_cpp_docs.md)

### `logger`

```
import third_party;
import :logger;
import :infinity_context;
```

[↑ Back to docs](point_cast_ut_cpp_docs.md)

### `logical_type`

```
import internal_types;
import logical_type;
import data_type;
```

[↑ Back to docs](point_cast_ut_cpp_docs.md)


## M

### `MakePoint`

```
    for (i64 i = 0; i < DEFAULT_VECTOR_SIZE; ++i) {
        Value v = Value::MakePoint(PointT(static_cast<f64>(i), static_cast<f64>(i)));
        col_...
```

[↑ Back to docs](point_cast_ut_cpp_docs.md)

### `make_shared`

```

        std::shared_ptr<DataType> data_type = std::make_shared<DataType>(LogicalType::kVarchar);
        std::shared_ptr<ColumnVector> col_varchar_pt...
```

[↑ Back to docs](point_cast_ut_cpp_docs.md)

### `may`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](point_cast_ut_cpp_docs.md)

### `module`

```

module;

```

[↑ Back to docs](point_cast_ut_cpp_docs.md)


## N

### `namespace`

```

using namespace infinity;

```

[↑ Back to docs](point_cast_ut_cpp_docs.md)

### `not`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](point_cast_ut_cpp_docs.md)

### `nullptr`

```
        TinyIntT target;
        EXPECT_THROW_WITHOUT_STACKTRACE(GeographyTryCastToVarlen::Run(source, target, nullptr), UnrecoverableException);
    ...
```

[↑ Back to docs](point_cast_ut_cpp_docs.md)


## O

### `obtain`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](point_cast_ut_cpp_docs.md)

### `org`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](point_cast_ut_cpp_docs.md)


## P

### `PointCastTest`

```

class PointCastTest : public BaseTest {};

```

[↑ Back to docs](point_cast_ut_cpp_docs.md)

### `PointT`

```
    {
        PointT source;
        TinyIntT target;
```

[↑ Back to docs](point_cast_ut_cpp_docs.md)

### `parameters`

```

    // Call BindGeographyCast with wrong type of parameters
    {
```

[↑ Back to docs](point_cast_ut_cpp_docs.md)

### `permissions`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](point_cast_ut_cpp_docs.md)

### `point`

```

module infinity_core:ut.point_cast;

```

[↑ Back to docs](point_cast_ut_cpp_docs.md)

### `point_cast`

```

module infinity_core:ut.point_cast;

```

[↑ Back to docs](point_cast_ut_cpp_docs.md)

### `point_cast0`

```

TEST_F(PointCastTest, point_cast0) {
    using namespace infinity;
```

[↑ Back to docs](point_cast_ut_cpp_docs.md)

### `point_cast1`

```

TEST_F(PointCastTest, point_cast1) {
    using namespace infinity;
```

[↑ Back to docs](point_cast_ut_cpp_docs.md)

### `public`

```

class PointCastTest : public BaseTest {};

```

[↑ Back to docs](point_cast_ut_cpp_docs.md)


## R

### `Run`

```
        TinyIntT target;
        EXPECT_THROW_WITHOUT_STACKTRACE(GeographyTryCastToVarlen::Run(source, target, nullptr), UnrecoverableException);
    ...
```

[↑ Back to docs](point_cast_ut_cpp_docs.md)

### `required`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](point_cast_ut_cpp_docs.md)

### `reserved`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](point_cast_ut_cpp_docs.md)

### `rights`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](point_cast_ut_cpp_docs.md)


## S

### `See`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](point_cast_ut_cpp_docs.md)

### `shared_ptr`

```

        std::shared_ptr<DataType> data_type = std::make_shared<DataType>(LogicalType::kVarchar);
        std::shared_ptr<ColumnVector> col_varchar_pt...
```

[↑ Back to docs](point_cast_ut_cpp_docs.md)

### `software`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](point_cast_ut_cpp_docs.md)

### `source`

```

import global_resource_usage;
import internal_types;
```

[↑ Back to docs](point_cast_ut_cpp_docs.md)

### `source2target_ptr`

```
        std::shared_ptr<DataType> target_type = std::make_shared<DataType>(LogicalType::kVarchar);
        auto source2target_ptr = BindGeographyCast<...
```

[↑ Back to docs](point_cast_ut_cpp_docs.md)

### `source_type`

```
    {
        DataType source_type(LogicalType::kPoint);
        DataType target_type(LogicalType::kDecimal);
```

[↑ Back to docs](point_cast_ut_cpp_docs.md)

### `specific`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](point_cast_ut_cpp_docs.md)

### `static_cast`

```
    for (i64 i = 0; i < DEFAULT_VECTOR_SIZE; ++i) {
        Value v = Value::MakePoint(PointT(static_cast<f64>(i), static_cast<f64>(i)));
        col_...
```

[↑ Back to docs](point_cast_ut_cpp_docs.md)

### `std`

```

        std::shared_ptr<DataType> data_type = std::make_shared<DataType>(LogicalType::kVarchar);
        std::shared_ptr<ColumnVector> col_varchar_pt...
```

[↑ Back to docs](point_cast_ut_cpp_docs.md)


## T

### `TEST_F`

```

TEST_F(PointCastTest, point_cast0) {
    using namespace infinity;
```

[↑ Back to docs](point_cast_ut_cpp_docs.md)

### `TinyIntT`

```
        PointT source;
        TinyIntT target;
        EXPECT_THROW_WITHOUT_STACKTRACE(GeographyTryCastToVarlen::Run(source, target, nullptr), Unreco...
```

[↑ Back to docs](point_cast_ut_cpp_docs.md)

### `Try`

```

    // Try to cast time type to wrong type.
    {
```

[↑ Back to docs](point_cast_ut_cpp_docs.md)

### `target`

```
        PointT source;
        TinyIntT target;
        EXPECT_THROW_WITHOUT_STACKTRACE(GeographyTryCastToVarlen::Run(source, target, nullptr), Unreco...
```

[↑ Back to docs](point_cast_ut_cpp_docs.md)

### `target_type`

```
        DataType source_type(LogicalType::kPoint);
        DataType target_type(LogicalType::kDecimal);
        EXPECT_THROW_WITHOUT_STACKTRACE(BindGe...
```

[↑ Back to docs](point_cast_ut_cpp_docs.md)

### `the`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](point_cast_ut_cpp_docs.md)

### `third_party`

```
import :ut.base_test;
import third_party;
import :logger;
```

[↑ Back to docs](point_cast_ut_cpp_docs.md)

### `this`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](point_cast_ut_cpp_docs.md)

### `time`

```

    // Try to cast time type to wrong type.
    {
```

[↑ Back to docs](point_cast_ut_cpp_docs.md)

### `type`

```
import global_resource_usage;
import internal_types;
import logical_type;
```

[↑ Back to docs](point_cast_ut_cpp_docs.md)


## U

### `Unless`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](point_cast_ut_cpp_docs.md)

### `UnrecoverableException`

```
        TinyIntT target;
        EXPECT_THROW_WITHOUT_STACKTRACE(GeographyTryCastToVarlen::Run(source, target, nullptr), UnrecoverableException);
    ...
```

[↑ Back to docs](point_cast_ut_cpp_docs.md)

### `under`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](point_cast_ut_cpp_docs.md)

### `unit_test`

```

#include "unit_test/gtest_expand.h"

```

[↑ Back to docs](point_cast_ut_cpp_docs.md)

### `use`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](point_cast_ut_cpp_docs.md)

### `using`

```

using namespace infinity;

```

[↑ Back to docs](point_cast_ut_cpp_docs.md)


## V

### `Value`

```
    for (i64 i = 0; i < DEFAULT_VECTOR_SIZE; ++i) {
        Value v = Value::MakePoint(PointT(static_cast<f64>(i), static_cast<f64>(i)));
        col_...
```

[↑ Back to docs](point_cast_ut_cpp_docs.md)

### `VarcharT`

```
        PointT source;
        VarcharT target;

```

[↑ Back to docs](point_cast_ut_cpp_docs.md)

### `Version`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](point_cast_ut_cpp_docs.md)

### `value`

```
import :column_expression;
import :value;
import :default_values;
```

[↑ Back to docs](point_cast_ut_cpp_docs.md)

### `value_`

```
        EXPECT_EQ(vx.type().type(), LogicalType::kPoint);
        EXPECT_FLOAT_EQ(vx.value_.point.x, static_cast<f64>(i));
        EXPECT_FLOAT_EQ(vx....
```

[↑ Back to docs](point_cast_ut_cpp_docs.md)

### `varchar`

```
        std::shared_ptr<DataType> data_type = std::make_shared<DataType>(LogicalType::kVarchar);
        std::shared_ptr<ColumnVector> col_varchar_ptr...
```

[↑ Back to docs](point_cast_ut_cpp_docs.md)

### `vector`

```
import :cast_table;
import :column_vector;
import :geography_cast;
```

[↑ Back to docs](point_cast_ut_cpp_docs.md)


## W

### `WARRANTIES`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](point_cast_ut_cpp_docs.md)

### `WITHOUT`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](point_cast_ut_cpp_docs.md)

### `with`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](point_cast_ut_cpp_docs.md)

### `writing`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](point_cast_ut_cpp_docs.md)

### `wrong`

```

    // Try to cast time type to wrong type.
    {
```

[↑ Back to docs](point_cast_ut_cpp_docs.md)

### `www`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](point_cast_ut_cpp_docs.md)


## Y

### `You`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](point_cast_ut_cpp_docs.md)

### `you`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](point_cast_ut_cpp_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
