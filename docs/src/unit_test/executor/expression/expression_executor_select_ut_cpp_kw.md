# Keywords Index: expression_executor_select_ut.cpp

**Source:** `src/unit_test/executor/expression/expression_executor_select_ut.cpp`
**Total Keywords:** 123

---


## A

### `ANY`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](expression_executor_select_ut_cpp_docs.md)

### `All`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](expression_executor_select_ut_cpp_docs.md)

### `Apache`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](expression_executor_select_ut_cpp_docs.md)

### `AppendValue`

```
        Value v = Value::MakeBool(static_cast<BooleanT>(i % 2 == 0));
        column_vector.AppendValue(v);
        Value vx = column_vector.GetValueB...
```

[↑ Back to docs](expression_executor_select_ut_cpp_docs.md)

### `agreed`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](expression_executor_select_ut_cpp_docs.md)

### `and`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](expression_executor_select_ut_cpp_docs.md)

### `apache`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](expression_executor_select_ut_cpp_docs.md)

### `applicable`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](expression_executor_select_ut_cpp_docs.md)

### `auto`

```

    auto data_type = std::make_shared<DataType>(LogicalType::kBoolean);
    ColumnVector column_vector(data_type);
```

[↑ Back to docs](expression_executor_select_ut_cpp_docs.md)


## B

### `BASIS`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](expression_executor_select_ut_cpp_docs.md)

### `BaseTest`

```
using namespace infinity;
class ExpressionExecutorSelectTest : public BaseTest {};

```

[↑ Back to docs](expression_executor_select_ut_cpp_docs.md)

### `BooleanT`

```
    for (i64 i = 0; i < DEFAULT_VECTOR_SIZE; ++i) {
        Value v = Value::MakeBool(static_cast<BooleanT>(i % 2 == 0));
        column_vector.Append...
```

[↑ Back to docs](expression_executor_select_ut_cpp_docs.md)

### `base_test`

```

import :ut.base_test;
import :infinity_exception;
```

[↑ Back to docs](expression_executor_select_ut_cpp_docs.md)

### `boolean`

```
        EXPECT_EQ(vx.type().type(), LogicalType::kBoolean);
        EXPECT_EQ(vx.value_.boolean, static_cast<BooleanT>(i % 2 == 0));
    }
```

[↑ Back to docs](expression_executor_select_ut_cpp_docs.md)


## C

### `CONDITIONS`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](expression_executor_select_ut_cpp_docs.md)

### `ColumnVector`

```
    auto data_type = std::make_shared<DataType>(LogicalType::kBoolean);
    ColumnVector column_vector(data_type);
    column_vector.Initialize();
```

[↑ Back to docs](expression_executor_select_ut_cpp_docs.md)

### `Copyright`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](expression_executor_select_ut_cpp_docs.md)

### `class`

```
using namespace infinity;
class ExpressionExecutorSelectTest : public BaseTest {};

```

[↑ Back to docs](expression_executor_select_ut_cpp_docs.md)

### `column_vector`

```
    auto data_type = std::make_shared<DataType>(LogicalType::kBoolean);
    ColumnVector column_vector(data_type);
    column_vector.Initialize();
```

[↑ Back to docs](expression_executor_select_ut_cpp_docs.md)

### `compliance`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](expression_executor_select_ut_cpp_docs.md)

### `const`

```
#if 0
    ExpressionSelector::Select((const u8 *)(column_vector.data()),
                               column_vector.nulls_ptr_,
```

[↑ Back to docs](expression_executor_select_ut_cpp_docs.md)

### `copy`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](expression_executor_select_ut_cpp_docs.md)


## D

### `DEFAULT_VECTOR_SIZE`

```

    for (i64 i = 0; i < DEFAULT_VECTOR_SIZE; ++i) {
        Value v = Value::MakeBool(static_cast<BooleanT>(i % 2 == 0));
```

[↑ Back to docs](expression_executor_select_ut_cpp_docs.md)

### `DataType`

```

    auto data_type = std::make_shared<DataType>(LogicalType::kBoolean);
    ColumnVector column_vector(data_type);
```

[↑ Back to docs](expression_executor_select_ut_cpp_docs.md)

### `data`

```
import internal_types;
import data_type;

```

[↑ Back to docs](expression_executor_select_ut_cpp_docs.md)

### `data_type`

```
import internal_types;
import data_type;

```

[↑ Back to docs](expression_executor_select_ut_cpp_docs.md)

### `default_values`

```
import :infinity_context;
import :default_values;
import :value;
```

[↑ Back to docs](expression_executor_select_ut_cpp_docs.md)

### `distributed`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](expression_executor_select_ut_cpp_docs.md)


## E

### `EXPECT_EQ`

```
        Value vx = column_vector.GetValueByIndex(i);
        EXPECT_EQ(vx.type().type(), LogicalType::kBoolean);
        EXPECT_EQ(vx.value_.boolean, ...
```

[↑ Back to docs](expression_executor_select_ut_cpp_docs.md)

### `EXPECT_THROW_WITHOUT_STACKTRACE`

```
    EXPECT_EQ(output_true_select->Size(), 0u);
    EXPECT_THROW_WITHOUT_STACKTRACE((*output_true_select)[0], UnrecoverableException);
}
```

[↑ Back to docs](expression_executor_select_ut_cpp_docs.md)

### `ExpressionExecutor`

```
using namespace infinity;
class ExpressionExecutorSelectTest : public BaseTest {};

```

[↑ Back to docs](expression_executor_select_ut_cpp_docs.md)

### `ExpressionExecutorSelectTest`

```
using namespace infinity;
class ExpressionExecutorSelectTest : public BaseTest {};

```

[↑ Back to docs](expression_executor_select_ut_cpp_docs.md)

### `ExpressionSelector`

```
#if 0
    ExpressionSelector::Select((const u8 *)(column_vector.data()),
                               column_vector.nulls_ptr_,
```

[↑ Back to docs](expression_executor_select_ut_cpp_docs.md)

### `either`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](expression_executor_select_ut_cpp_docs.md)

### `endif`

```
                               true);
#endif
    //    EXPECT_EQ(output_true_select->Size(), DEFAULT_VECTOR_SIZE / 2);
```

[↑ Back to docs](expression_executor_select_ut_cpp_docs.md)

### `except`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](expression_executor_select_ut_cpp_docs.md)

### `express`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](expression_executor_select_ut_cpp_docs.md)

### `expression_executor_select`

```

module infinity_core:ut.expression_executor_select;

```

[↑ Back to docs](expression_executor_select_ut_cpp_docs.md)


## F

### `false`

```
    for (i64 i = 0; i < DEFAULT_VECTOR_SIZE; ++i) {
        Value v = Value::MakeBool(false);
        column_vector.AppendValue(v);
```

[↑ Back to docs](expression_executor_select_ut_cpp_docs.md)

### `file`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](expression_executor_select_ut_cpp_docs.md)

### `for`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](expression_executor_select_ut_cpp_docs.md)


## G

### `GetValueByIndex`

```
        column_vector.AppendValue(v);
        Value vx = column_vector.GetValueByIndex(i);
    }
```

[↑ Back to docs](expression_executor_select_ut_cpp_docs.md)

### `global_resource_usage`

```

import global_resource_usage;
import logical_type;
```

[↑ Back to docs](expression_executor_select_ut_cpp_docs.md)

### `governing`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](expression_executor_select_ut_cpp_docs.md)

### `gtest_expand`

```

#include "unit_test/gtest_expand.h"

```

[↑ Back to docs](expression_executor_select_ut_cpp_docs.md)


## H

### `https`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](expression_executor_select_ut_cpp_docs.md)


## I

### `Inc`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](expression_executor_select_ut_cpp_docs.md)

### `InfiniFlow`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](expression_executor_select_ut_cpp_docs.md)

### `Initialize`

```
    ColumnVector column_vector(data_type);
    column_vector.Initialize();

```

[↑ Back to docs](expression_executor_select_ut_cpp_docs.md)

### `i64`

```

    for (i64 i = 0; i < DEFAULT_VECTOR_SIZE; ++i) {
        Value v = Value::MakeBool(static_cast<BooleanT>(i % 2 == 0));
```

[↑ Back to docs](expression_executor_select_ut_cpp_docs.md)

### `idx`

```
    //    EXPECT_EQ(output_true_select->Size(), DEFAULT_VECTOR_SIZE / 2);
    //    for(size_t idx = 0; idx < DEFAULT_VECTOR_SIZE / 2; ++ idx) {
    /...
```

[↑ Back to docs](expression_executor_select_ut_cpp_docs.md)

### `implied`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](expression_executor_select_ut_cpp_docs.md)

### `import`

```

import :ut.base_test;
import :infinity_exception;
```

[↑ Back to docs](expression_executor_select_ut_cpp_docs.md)

### `include`

```

#include "unit_test/gtest_expand.h"

```

[↑ Back to docs](expression_executor_select_ut_cpp_docs.md)

### `infinity`

```

module infinity_core:ut.expression_executor_select;

```

[↑ Back to docs](expression_executor_select_ut_cpp_docs.md)

### `infinity_context`

```
import :logger;
import :infinity_context;
import :default_values;
```

[↑ Back to docs](expression_executor_select_ut_cpp_docs.md)

### `infinity_core`

```

module infinity_core:ut.expression_executor_select;

```

[↑ Back to docs](expression_executor_select_ut_cpp_docs.md)

### `infinity_exception`

```
import :ut.base_test;
import :infinity_exception;
import third_party;
```

[↑ Back to docs](expression_executor_select_ut_cpp_docs.md)

### `internal_types`

```
import logical_type;
import internal_types;
import data_type;
```

[↑ Back to docs](expression_executor_select_ut_cpp_docs.md)


## K

### `KIND`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](expression_executor_select_ut_cpp_docs.md)


## L

### `LICENSE`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](expression_executor_select_ut_cpp_docs.md)

### `License`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](expression_executor_select_ut_cpp_docs.md)

### `Licensed`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](expression_executor_select_ut_cpp_docs.md)

### `LogicalType`

```

    auto data_type = std::make_shared<DataType>(LogicalType::kBoolean);
    ColumnVector column_vector(data_type);
```

[↑ Back to docs](expression_executor_select_ut_cpp_docs.md)

### `language`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](expression_executor_select_ut_cpp_docs.md)

### `law`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](expression_executor_select_ut_cpp_docs.md)

### `licenses`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](expression_executor_select_ut_cpp_docs.md)

### `limitations`

```
// See the License for the specific language governing permissions and
// limitations under the License.

```

[↑ Back to docs](expression_executor_select_ut_cpp_docs.md)

### `logger`

```
import third_party;
import :logger;
import :infinity_context;
```

[↑ Back to docs](expression_executor_select_ut_cpp_docs.md)

### `logical_type`

```
import global_resource_usage;
import logical_type;
import internal_types;
```

[↑ Back to docs](expression_executor_select_ut_cpp_docs.md)


## M

### `MakeBool`

```
    for (i64 i = 0; i < DEFAULT_VECTOR_SIZE; ++i) {
        Value v = Value::MakeBool(static_cast<BooleanT>(i % 2 == 0));
        column_vector.Append...
```

[↑ Back to docs](expression_executor_select_ut_cpp_docs.md)

### `make_shared`

```

    auto data_type = std::make_shared<DataType>(LogicalType::kBoolean);
    ColumnVector column_vector(data_type);
```

[↑ Back to docs](expression_executor_select_ut_cpp_docs.md)

### `may`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](expression_executor_select_ut_cpp_docs.md)

### `module`

```

module;

```

[↑ Back to docs](expression_executor_select_ut_cpp_docs.md)


## N

### `namespace`

```

using namespace infinity;
class ExpressionExecutorSelectTest : public BaseTest {};
```

[↑ Back to docs](expression_executor_select_ut_cpp_docs.md)

### `not`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](expression_executor_select_ut_cpp_docs.md)

### `nulls_ptr_`

```
    ExpressionSelector::Select((const u8 *)(column_vector.data()),
                               column_vector.nulls_ptr_,
                          ...
```

[↑ Back to docs](expression_executor_select_ut_cpp_docs.md)


## O

### `obtain`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](expression_executor_select_ut_cpp_docs.md)

### `org`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](expression_executor_select_ut_cpp_docs.md)

### `output_true_select`

```

    std::shared_ptr<Selection> output_true_select = std::make_shared<Selection>();
    output_true_select->Initialize(DEFAULT_VECTOR_SIZE);
```

[↑ Back to docs](expression_executor_select_ut_cpp_docs.md)


## P

### `permissions`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](expression_executor_select_ut_cpp_docs.md)

### `public`

```
using namespace infinity;
class ExpressionExecutorSelectTest : public BaseTest {};

```

[↑ Back to docs](expression_executor_select_ut_cpp_docs.md)


## R

### `required`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](expression_executor_select_ut_cpp_docs.md)

### `reserved`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](expression_executor_select_ut_cpp_docs.md)

### `rights`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](expression_executor_select_ut_cpp_docs.md)


## S

### `See`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](expression_executor_select_ut_cpp_docs.md)

### `Select`

```
using namespace infinity;
class ExpressionExecutorSelectTest : public BaseTest {};

```

[↑ Back to docs](expression_executor_select_ut_cpp_docs.md)

### `Selection`

```

    std::shared_ptr<Selection> output_true_select = std::make_shared<Selection>();
    output_true_select->Initialize(DEFAULT_VECTOR_SIZE);
```

[↑ Back to docs](expression_executor_select_ut_cpp_docs.md)

### `Size`

```
#endif
    //    EXPECT_EQ(output_true_select->Size(), DEFAULT_VECTOR_SIZE / 2);
    //    for(size_t idx = 0; idx < DEFAULT_VECTOR_SIZE / 2; ++ idx) ...
```

[↑ Back to docs](expression_executor_select_ut_cpp_docs.md)

### `selection`

```
import :logger;
import :selection;

```

[↑ Back to docs](expression_executor_select_ut_cpp_docs.md)

### `shared_ptr`

```

    std::shared_ptr<Selection> output_true_select = std::make_shared<Selection>();
    output_true_select->Initialize(DEFAULT_VECTOR_SIZE);
```

[↑ Back to docs](expression_executor_select_ut_cpp_docs.md)

### `size_t`

```
    //    EXPECT_EQ(output_true_select->Size(), DEFAULT_VECTOR_SIZE / 2);
    //    for(size_t idx = 0; idx < DEFAULT_VECTOR_SIZE / 2; ++ idx) {
    /...
```

[↑ Back to docs](expression_executor_select_ut_cpp_docs.md)

### `software`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](expression_executor_select_ut_cpp_docs.md)

### `specific`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](expression_executor_select_ut_cpp_docs.md)

### `static_cast`

```
    for (i64 i = 0; i < DEFAULT_VECTOR_SIZE; ++i) {
        Value v = Value::MakeBool(static_cast<BooleanT>(i % 2 == 0));
        column_vector.Append...
```

[↑ Back to docs](expression_executor_select_ut_cpp_docs.md)

### `std`

```

    auto data_type = std::make_shared<DataType>(LogicalType::kBoolean);
    ColumnVector column_vector(data_type);
```

[↑ Back to docs](expression_executor_select_ut_cpp_docs.md)


## T

### `TEST_F`

```

TEST_F(ExpressionExecutorSelectTest, test1) {
    using namespace infinity;
```

[↑ Back to docs](expression_executor_select_ut_cpp_docs.md)

### `test1`

```

TEST_F(ExpressionExecutorSelectTest, test1) {
    using namespace infinity;
```

[↑ Back to docs](expression_executor_select_ut_cpp_docs.md)

### `test2`

```

TEST_F(ExpressionExecutorSelectTest, test2) {
    using namespace infinity;
```

[↑ Back to docs](expression_executor_select_ut_cpp_docs.md)

### `test3`

```

TEST_F(ExpressionExecutorSelectTest, test3) {
    using namespace infinity;
```

[↑ Back to docs](expression_executor_select_ut_cpp_docs.md)

### `the`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](expression_executor_select_ut_cpp_docs.md)

### `third_party`

```
import :infinity_exception;
import third_party;
import :logger;
```

[↑ Back to docs](expression_executor_select_ut_cpp_docs.md)

### `this`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](expression_executor_select_ut_cpp_docs.md)

### `true`

```

    std::shared_ptr<Selection> output_true_select = std::make_shared<Selection>();
    output_true_select->Initialize(DEFAULT_VECTOR_SIZE);
```

[↑ Back to docs](expression_executor_select_ut_cpp_docs.md)

### `type`

```
import global_resource_usage;
import logical_type;
import internal_types;
```

[↑ Back to docs](expression_executor_select_ut_cpp_docs.md)


## U

### `Unless`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](expression_executor_select_ut_cpp_docs.md)

### `UnrecoverableException`

```
    EXPECT_EQ(output_true_select->Size(), 0u);
    EXPECT_THROW_WITHOUT_STACKTRACE((*output_true_select)[0], UnrecoverableException);
}
```

[↑ Back to docs](expression_executor_select_ut_cpp_docs.md)

### `u8`

```
#if 0
    ExpressionSelector::Select((const u8 *)(column_vector.data()),
                               column_vector.nulls_ptr_,
```

[↑ Back to docs](expression_executor_select_ut_cpp_docs.md)

### `under`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](expression_executor_select_ut_cpp_docs.md)

### `unit_test`

```

#include "unit_test/gtest_expand.h"

```

[↑ Back to docs](expression_executor_select_ut_cpp_docs.md)

### `use`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](expression_executor_select_ut_cpp_docs.md)

### `using`

```

using namespace infinity;
class ExpressionExecutorSelectTest : public BaseTest {};
```

[↑ Back to docs](expression_executor_select_ut_cpp_docs.md)


## V

### `Value`

```
    for (i64 i = 0; i < DEFAULT_VECTOR_SIZE; ++i) {
        Value v = Value::MakeBool(static_cast<BooleanT>(i % 2 == 0));
        column_vector.Append...
```

[↑ Back to docs](expression_executor_select_ut_cpp_docs.md)

### `Version`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](expression_executor_select_ut_cpp_docs.md)

### `value`

```
import :infinity_context;
import :default_values;
import :value;
```

[↑ Back to docs](expression_executor_select_ut_cpp_docs.md)

### `value_`

```
        EXPECT_EQ(vx.type().type(), LogicalType::kBoolean);
        EXPECT_EQ(vx.value_.boolean, static_cast<BooleanT>(i % 2 == 0));
    }
```

[↑ Back to docs](expression_executor_select_ut_cpp_docs.md)


## W

### `WARRANTIES`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](expression_executor_select_ut_cpp_docs.md)

### `WITHOUT`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](expression_executor_select_ut_cpp_docs.md)

### `with`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](expression_executor_select_ut_cpp_docs.md)

### `writing`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](expression_executor_select_ut_cpp_docs.md)

### `www`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](expression_executor_select_ut_cpp_docs.md)


## Y

### `You`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](expression_executor_select_ut_cpp_docs.md)

### `you`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](expression_executor_select_ut_cpp_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
