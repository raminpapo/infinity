# Keywords Index: embedding_cast_ut.cpp

**Source:** `src/unit_test/function/cast/embedding_cast_ut.cpp`
**Total Keywords:** 143

---


## A

### `ANY`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](embedding_cast_ut_cpp_docs.md)

### `All`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](embedding_cast_ut_cpp_docs.md)

### `Apache`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](embedding_cast_ut_cpp_docs.md)

### `AppendValue`

```
        Value v = Value::MakeEmbedding(data);
        col_source->AppendValue(v);
    }
```

[↑ Back to docs](embedding_cast_ut_cpp_docs.md)

### `aggregate_function`

```
import :function_set;
import :aggregate_function_set;
import :aggregate_function;
```

[↑ Back to docs](embedding_cast_ut_cpp_docs.md)

### `aggregate_function_set`

```
import :function_set;
import :aggregate_function_set;
import :aggregate_function;
```

[↑ Back to docs](embedding_cast_ut_cpp_docs.md)

### `agreed`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](embedding_cast_ut_cpp_docs.md)

### `and`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](embedding_cast_ut_cpp_docs.md)

### `apache`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](embedding_cast_ut_cpp_docs.md)

### `applicable`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](embedding_cast_ut_cpp_docs.md)

### `auto`

```

    auto embedding_info = EmbeddingInfo::Make(EmbeddingDataType::kElemFloat, 16);
    std::shared_ptr<DataType> source_type = std::make_shared<DataTy...
```

[↑ Back to docs](embedding_cast_ut_cpp_docs.md)


## B

### `BASIS`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](embedding_cast_ut_cpp_docs.md)

### `BaseTest`

```
using namespace infinity;
class EmbeddingCastTest : public BaseTest {
    void SetUp() override { BaseTest::SetUp(); }
```

[↑ Back to docs](embedding_cast_ut_cpp_docs.md)

### `BindEmbeddingCast`

```

    // Call BindEmbeddingCast with wrong type of parameters
    {
```

[↑ Back to docs](embedding_cast_ut_cpp_docs.md)

### `base_test`

```

import :ut.base_test;
import :infinity_exception;
```

[↑ Back to docs](embedding_cast_ut_cpp_docs.md)

### `bound_cast_func`

```
import :column_vector;
import :bound_cast_func;

```

[↑ Back to docs](embedding_cast_ut_cpp_docs.md)


## C

### `CONDITIONS`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](embedding_cast_ut_cpp_docs.md)

### `Call`

```

    // Call BindEmbeddingCast with wrong type of parameters
    {
```

[↑ Back to docs](embedding_cast_ut_cpp_docs.md)

### `CastParameters`

```

        CastParameters cast_parameters;
        EXPECT_TRUE(source2target_ptr.function(col_source, col_target, DEFAULT_VECTOR_SIZE, cast_parameters))...
```

[↑ Back to docs](embedding_cast_ut_cpp_docs.md)

### `ColumnVector`

```
    std::shared_ptr<DataType> source_type = std::make_shared<DataType>(LogicalType::kEmbedding, embedding_info);
    auto col_source = std::make_share...
```

[↑ Back to docs](embedding_cast_ut_cpp_docs.md)

### `Copyright`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](embedding_cast_ut_cpp_docs.md)

### `cast`

```

module infinity_core:ut.embedding_cast;

```

[↑ Back to docs](embedding_cast_ut_cpp_docs.md)

### `cast_parameters`

```

        CastParameters cast_parameters;
        EXPECT_TRUE(source2target_ptr.function(col_source, col_target, DEFAULT_VECTOR_SIZE, cast_parameters))...
```

[↑ Back to docs](embedding_cast_ut_cpp_docs.md)

### `class`

```
using namespace infinity;
class EmbeddingCastTest : public BaseTest {
    void SetUp() override { BaseTest::SetUp(); }
```

[↑ Back to docs](embedding_cast_ut_cpp_docs.md)

### `col_source`

```
    std::shared_ptr<DataType> source_type = std::make_shared<DataType>(LogicalType::kEmbedding, embedding_info);
    auto col_source = std::make_share...
```

[↑ Back to docs](embedding_cast_ut_cpp_docs.md)

### `col_target`

```

        auto col_target = std::make_shared<ColumnVector>(target_type);
        col_target->Initialize();
```

[↑ Back to docs](embedding_cast_ut_cpp_docs.md)

### `column`

```
import :function;
import :column_expression;
import :value;
```

[↑ Back to docs](embedding_cast_ut_cpp_docs.md)

### `column_expression`

```
import :function;
import :column_expression;
import :value;
```

[↑ Back to docs](embedding_cast_ut_cpp_docs.md)

### `column_vector`

```
import :embedding_cast;
import :column_vector;
import :bound_cast_func;
```

[↑ Back to docs](embedding_cast_ut_cpp_docs.md)

### `compliance`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](embedding_cast_ut_cpp_docs.md)

### `copy`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](embedding_cast_ut_cpp_docs.md)


## D

### `DEFAULT_VECTOR_SIZE`

```
    std::vector<float> data(embedding_info->Dimension());
    for (i64 i = 0; i < DEFAULT_VECTOR_SIZE; ++i) {
        for (size_t j = 0; j < embedding...
```

[↑ Back to docs](embedding_cast_ut_cpp_docs.md)

### `DataType`

```
    {
        DataType source_type(LogicalType::kDecimal);
        DataType target_type(LogicalType::kDecimal);
```

[↑ Back to docs](embedding_cast_ut_cpp_docs.md)

### `Dimension`

```
    col_source->Initialize();
    std::vector<float> data(embedding_info->Dimension());
    for (i64 i = 0; i < DEFAULT_VECTOR_SIZE; ++i) {
```

[↑ Back to docs](embedding_cast_ut_cpp_docs.md)

### `data`

```
import :default_values;
import :data_block;
import :embedding_cast;
```

[↑ Back to docs](embedding_cast_ut_cpp_docs.md)

### `data2`

```

        std::vector<double> data2(embedding_info->Dimension());
        for (i64 i = 0; i < 1; ++i) {
```

[↑ Back to docs](embedding_cast_ut_cpp_docs.md)

### `data_block`

```
import :default_values;
import :data_block;
import :embedding_cast;
```

[↑ Back to docs](embedding_cast_ut_cpp_docs.md)

### `data_type`

```
import knn_expr;
import data_type;

```

[↑ Back to docs](embedding_cast_ut_cpp_docs.md)

### `default_values`

```
import :value;
import :default_values;
import :data_block;
```

[↑ Back to docs](embedding_cast_ut_cpp_docs.md)

### `distributed`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](embedding_cast_ut_cpp_docs.md)

### `double`

```

    // cast embedding float column vector to embedding double column vector
    {
```

[↑ Back to docs](embedding_cast_ut_cpp_docs.md)


## E

### `EXPECT_EQ`

```
        Value vx = col_source->GetValueByIndex(i);
        EXPECT_EQ(v == vx, true);
    }
```

[↑ Back to docs](embedding_cast_ut_cpp_docs.md)

### `EXPECT_NE`

```
        auto source2target_ptr = BindEmbeddingCast(*source_type, *target_type);
        EXPECT_NE(source2target_ptr.function, nullptr);

```

[↑ Back to docs](embedding_cast_ut_cpp_docs.md)

### `EXPECT_THROW_WITHOUT_STACKTRACE`

```
        DataType target_type(LogicalType::kDecimal);
        EXPECT_THROW_WITHOUT_STACKTRACE(BindEmbeddingCast(source_type, target_type), RecoverableE...
```

[↑ Back to docs](embedding_cast_ut_cpp_docs.md)

### `EXPECT_TRUE`

```
        CastParameters cast_parameters;
        EXPECT_TRUE(source2target_ptr.function(col_source, col_target, DEFAULT_VECTOR_SIZE, cast_parameters));...
```

[↑ Back to docs](embedding_cast_ut_cpp_docs.md)

### `EmbeddingCastTest`

```
using namespace infinity;
class EmbeddingCastTest : public BaseTest {
    void SetUp() override { BaseTest::SetUp(); }
```

[↑ Back to docs](embedding_cast_ut_cpp_docs.md)

### `EmbeddingDataType`

```

    auto embedding_info = EmbeddingInfo::Make(EmbeddingDataType::kElemFloat, 16);
    std::shared_ptr<DataType> source_type = std::make_shared<DataTy...
```

[↑ Back to docs](embedding_cast_ut_cpp_docs.md)

### `EmbeddingInfo`

```

    auto embedding_info = EmbeddingInfo::Make(EmbeddingDataType::kElemFloat, 16);
    std::shared_ptr<DataType> source_type = std::make_shared<DataTy...
```

[↑ Back to docs](embedding_cast_ut_cpp_docs.md)

### `either`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](embedding_cast_ut_cpp_docs.md)

### `embedding`

```

module infinity_core:ut.embedding_cast;

```

[↑ Back to docs](embedding_cast_ut_cpp_docs.md)

### `embedding_cast`

```

module infinity_core:ut.embedding_cast;

```

[↑ Back to docs](embedding_cast_ut_cpp_docs.md)

### `embedding_cast1`

```

TEST_F(EmbeddingCastTest, embedding_cast1) {
    using namespace infinity;
```

[↑ Back to docs](embedding_cast_ut_cpp_docs.md)

### `embedding_info`

```
import logical_type;
import embedding_info;
import knn_expr;
```

[↑ Back to docs](embedding_cast_ut_cpp_docs.md)

### `except`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](embedding_cast_ut_cpp_docs.md)

### `express`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](embedding_cast_ut_cpp_docs.md)


## F

### `file`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](embedding_cast_ut_cpp_docs.md)

### `float`

```
    col_source->Initialize();
    std::vector<float> data(embedding_info->Dimension());
    for (i64 i = 0; i < DEFAULT_VECTOR_SIZE; ++i) {
```

[↑ Back to docs](embedding_cast_ut_cpp_docs.md)

### `for`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](embedding_cast_ut_cpp_docs.md)

### `function`

```
import :infinity_context;
import :function_set;
import :aggregate_function_set;
```

[↑ Back to docs](embedding_cast_ut_cpp_docs.md)

### `function_set`

```
import :infinity_context;
import :function_set;
import :aggregate_function_set;
```

[↑ Back to docs](embedding_cast_ut_cpp_docs.md)


## G

### `GetValueByIndex`

```
        Value v = Value::MakeEmbedding(data);
        Value vx = col_source->GetValueByIndex(i);
        EXPECT_EQ(v == vx, true);
```

[↑ Back to docs](embedding_cast_ut_cpp_docs.md)

### `global_resource_usage`

```

import global_resource_usage;
import internal_types;
```

[↑ Back to docs](embedding_cast_ut_cpp_docs.md)

### `governing`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](embedding_cast_ut_cpp_docs.md)

### `gtest_expand`

```

#include "unit_test/gtest_expand.h"

```

[↑ Back to docs](embedding_cast_ut_cpp_docs.md)


## H

### `https`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](embedding_cast_ut_cpp_docs.md)


## I

### `Inc`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](embedding_cast_ut_cpp_docs.md)

### `InfiniFlow`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](embedding_cast_ut_cpp_docs.md)

### `Initialize`

```
    auto col_source = std::make_shared<ColumnVector>(source_type);
    col_source->Initialize();
    std::vector<float> data(embedding_info->Dimension...
```

[↑ Back to docs](embedding_cast_ut_cpp_docs.md)

### `i64`

```
    std::vector<float> data(embedding_info->Dimension());
    for (i64 i = 0; i < DEFAULT_VECTOR_SIZE; ++i) {
        for (size_t j = 0; j < embedding...
```

[↑ Back to docs](embedding_cast_ut_cpp_docs.md)

### `implied`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](embedding_cast_ut_cpp_docs.md)

### `import`

```

import :ut.base_test;
import :infinity_exception;
```

[↑ Back to docs](embedding_cast_ut_cpp_docs.md)

### `include`

```

#include "unit_test/gtest_expand.h"

```

[↑ Back to docs](embedding_cast_ut_cpp_docs.md)

### `infinity`

```

module infinity_core:ut.embedding_cast;

```

[↑ Back to docs](embedding_cast_ut_cpp_docs.md)

### `infinity_context`

```
import :logger;
import :infinity_context;
import :function_set;
```

[↑ Back to docs](embedding_cast_ut_cpp_docs.md)

### `infinity_core`

```

module infinity_core:ut.embedding_cast;

```

[↑ Back to docs](embedding_cast_ut_cpp_docs.md)

### `infinity_exception`

```
import :ut.base_test;
import :infinity_exception;
import third_party;
```

[↑ Back to docs](embedding_cast_ut_cpp_docs.md)

### `internal_types`

```
import global_resource_usage;
import internal_types;
import logical_type;
```

[↑ Back to docs](embedding_cast_ut_cpp_docs.md)


## K

### `KIND`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](embedding_cast_ut_cpp_docs.md)

### `knn_expr`

```
import embedding_info;
import knn_expr;
import data_type;
```

[↑ Back to docs](embedding_cast_ut_cpp_docs.md)


## L

### `LICENSE`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](embedding_cast_ut_cpp_docs.md)

### `License`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](embedding_cast_ut_cpp_docs.md)

### `Licensed`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](embedding_cast_ut_cpp_docs.md)

### `LogicalType`

```
    {
        DataType source_type(LogicalType::kDecimal);
        DataType target_type(LogicalType::kDecimal);
```

[↑ Back to docs](embedding_cast_ut_cpp_docs.md)

### `language`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](embedding_cast_ut_cpp_docs.md)

### `law`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](embedding_cast_ut_cpp_docs.md)

### `licenses`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](embedding_cast_ut_cpp_docs.md)

### `limitations`

```
// See the License for the specific language governing permissions and
// limitations under the License.

```

[↑ Back to docs](embedding_cast_ut_cpp_docs.md)

### `logger`

```
import third_party;
import :logger;
import :infinity_context;
```

[↑ Back to docs](embedding_cast_ut_cpp_docs.md)

### `logical_type`

```
import internal_types;
import logical_type;
import embedding_info;
```

[↑ Back to docs](embedding_cast_ut_cpp_docs.md)


## M

### `Make`

```

    auto embedding_info = EmbeddingInfo::Make(EmbeddingDataType::kElemFloat, 16);
    std::shared_ptr<DataType> source_type = std::make_shared<DataTy...
```

[↑ Back to docs](embedding_cast_ut_cpp_docs.md)

### `MakeEmbedding`

```
        }
        Value v = Value::MakeEmbedding(data);
        col_source->AppendValue(v);
```

[↑ Back to docs](embedding_cast_ut_cpp_docs.md)

### `make_shared`

```
    auto embedding_info = EmbeddingInfo::Make(EmbeddingDataType::kElemFloat, 16);
    std::shared_ptr<DataType> source_type = std::make_shared<DataTyp...
```

[↑ Back to docs](embedding_cast_ut_cpp_docs.md)

### `may`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](embedding_cast_ut_cpp_docs.md)

### `module`

```

module;

```

[↑ Back to docs](embedding_cast_ut_cpp_docs.md)


## N

### `namespace`

```

using namespace infinity;
class EmbeddingCastTest : public BaseTest {
```

[↑ Back to docs](embedding_cast_ut_cpp_docs.md)

### `not`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](embedding_cast_ut_cpp_docs.md)

### `nullptr`

```
        auto source2target_ptr = BindEmbeddingCast(*source_type, *target_type);
        EXPECT_NE(source2target_ptr.function, nullptr);

```

[↑ Back to docs](embedding_cast_ut_cpp_docs.md)


## O

### `obtain`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](embedding_cast_ut_cpp_docs.md)

### `org`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](embedding_cast_ut_cpp_docs.md)

### `override`

```
class EmbeddingCastTest : public BaseTest {
    void SetUp() override { BaseTest::SetUp(); }

```

[↑ Back to docs](embedding_cast_ut_cpp_docs.md)


## P

### `parameters`

```

    // Call BindEmbeddingCast with wrong type of parameters
    {
```

[↑ Back to docs](embedding_cast_ut_cpp_docs.md)

### `permissions`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](embedding_cast_ut_cpp_docs.md)

### `public`

```
using namespace infinity;
class EmbeddingCastTest : public BaseTest {
    void SetUp() override { BaseTest::SetUp(); }
```

[↑ Back to docs](embedding_cast_ut_cpp_docs.md)


## R

### `RecoverableException`

```
        DataType target_type(LogicalType::kDecimal);
        EXPECT_THROW_WITHOUT_STACKTRACE(BindEmbeddingCast(source_type, target_type), RecoverableE...
```

[↑ Back to docs](embedding_cast_ut_cpp_docs.md)

### `required`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](embedding_cast_ut_cpp_docs.md)

### `reserved`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](embedding_cast_ut_cpp_docs.md)

### `rights`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](embedding_cast_ut_cpp_docs.md)


## S

### `See`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](embedding_cast_ut_cpp_docs.md)

### `SetUp`

```
class EmbeddingCastTest : public BaseTest {
    void SetUp() override { BaseTest::SetUp(); }

```

[↑ Back to docs](embedding_cast_ut_cpp_docs.md)

### `shared_ptr`

```
    auto embedding_info = EmbeddingInfo::Make(EmbeddingDataType::kElemFloat, 16);
    std::shared_ptr<DataType> source_type = std::make_shared<DataTyp...
```

[↑ Back to docs](embedding_cast_ut_cpp_docs.md)

### `size_t`

```
    for (i64 i = 0; i < DEFAULT_VECTOR_SIZE; ++i) {
        for (size_t j = 0; j < embedding_info->Dimension(); ++j) {
            data[j] = static_ca...
```

[↑ Back to docs](embedding_cast_ut_cpp_docs.md)

### `software`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](embedding_cast_ut_cpp_docs.md)

### `source2target_ptr`

```
        std::shared_ptr<DataType> target_type = std::make_shared<DataType>(LogicalType::kEmbedding, embedding_info);
        auto source2target_ptr = ...
```

[↑ Back to docs](embedding_cast_ut_cpp_docs.md)

### `source_type`

```
    {
        DataType source_type(LogicalType::kDecimal);
        DataType target_type(LogicalType::kDecimal);
```

[↑ Back to docs](embedding_cast_ut_cpp_docs.md)

### `specific`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](embedding_cast_ut_cpp_docs.md)

### `static_cast`

```
        for (size_t j = 0; j < embedding_info->Dimension(); ++j) {
            data[j] = static_cast<float>(i) + static_cast<float>(j) + 0.5f;
       ...
```

[↑ Back to docs](embedding_cast_ut_cpp_docs.md)

### `std`

```
    auto embedding_info = EmbeddingInfo::Make(EmbeddingDataType::kElemFloat, 16);
    std::shared_ptr<DataType> source_type = std::make_shared<DataTyp...
```

[↑ Back to docs](embedding_cast_ut_cpp_docs.md)


## T

### `TEST_F`

```

TEST_F(EmbeddingCastTest, embedding_cast1) {
    using namespace infinity;
```

[↑ Back to docs](embedding_cast_ut_cpp_docs.md)

### `TearDown`

```

    void TearDown() override { BaseTest::TearDown(); }
};
```

[↑ Back to docs](embedding_cast_ut_cpp_docs.md)

### `target_type`

```
        DataType source_type(LogicalType::kDecimal);
        DataType target_type(LogicalType::kDecimal);
        EXPECT_THROW_WITHOUT_STACKTRACE(Bind...
```

[↑ Back to docs](embedding_cast_ut_cpp_docs.md)

### `the`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](embedding_cast_ut_cpp_docs.md)

### `third_party`

```
import :infinity_exception;
import third_party;
import :logger;
```

[↑ Back to docs](embedding_cast_ut_cpp_docs.md)

### `this`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](embedding_cast_ut_cpp_docs.md)

### `true`

```
        Value vx = col_source->GetValueByIndex(i);
        EXPECT_EQ(v == vx, true);
    }
```

[↑ Back to docs](embedding_cast_ut_cpp_docs.md)

### `type`

```
import global_resource_usage;
import internal_types;
import logical_type;
```

[↑ Back to docs](embedding_cast_ut_cpp_docs.md)


## U

### `Unless`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](embedding_cast_ut_cpp_docs.md)

### `under`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](embedding_cast_ut_cpp_docs.md)

### `unit_test`

```

#include "unit_test/gtest_expand.h"

```

[↑ Back to docs](embedding_cast_ut_cpp_docs.md)

### `use`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](embedding_cast_ut_cpp_docs.md)

### `using`

```

using namespace infinity;
class EmbeddingCastTest : public BaseTest {
```

[↑ Back to docs](embedding_cast_ut_cpp_docs.md)


## V

### `Value`

```
        }
        Value v = Value::MakeEmbedding(data);
        col_source->AppendValue(v);
```

[↑ Back to docs](embedding_cast_ut_cpp_docs.md)

### `Version`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](embedding_cast_ut_cpp_docs.md)

### `value`

```
import :column_expression;
import :value;
import :default_values;
```

[↑ Back to docs](embedding_cast_ut_cpp_docs.md)

### `vector`

```
import :embedding_cast;
import :column_vector;
import :bound_cast_func;
```

[↑ Back to docs](embedding_cast_ut_cpp_docs.md)

### `void`

```
class EmbeddingCastTest : public BaseTest {
    void SetUp() override { BaseTest::SetUp(); }

```

[↑ Back to docs](embedding_cast_ut_cpp_docs.md)


## W

### `WARRANTIES`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](embedding_cast_ut_cpp_docs.md)

### `WITHOUT`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](embedding_cast_ut_cpp_docs.md)

### `with`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](embedding_cast_ut_cpp_docs.md)

### `writing`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](embedding_cast_ut_cpp_docs.md)

### `wrong`

```

    // Call BindEmbeddingCast with wrong type of parameters
    {
```

[↑ Back to docs](embedding_cast_ut_cpp_docs.md)

### `www`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](embedding_cast_ut_cpp_docs.md)


## Y

### `You`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](embedding_cast_ut_cpp_docs.md)

### `you`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](embedding_cast_ut_cpp_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
