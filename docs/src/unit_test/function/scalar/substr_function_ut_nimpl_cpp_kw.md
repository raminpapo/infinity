# Keywords Index: substr_function_ut_nimpl.cpp

**Source:** `src/unit_test/function/scalar/substr_function_ut_nimpl.cpp`
**Total Keywords:** 187

---


## A

### `ANY`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](substr_function_ut_nimpl_cpp_docs.md)

### `All`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](substr_function_ut_nimpl_cpp_docs.md)

### `Apache`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](substr_function_ut_nimpl_cpp_docs.md)

### `AppendToChunk`

```
        col1->Initialize(ColumnVectorType::kConstant);
        pos_value_expr->AppendToChunk(col1);
        std::shared_ptr<ColumnVector> col2 = Colum...
```

[↑ Back to docs](substr_function_ut_nimpl_cpp_docs.md)

### `AppendValue`

```
            Value v = Value::MakeVarchar(varchar_value);
            col0->AppendValue(v);
            Value vx = col0->GetValue(idx);
```

[↑ Back to docs](substr_function_ut_nimpl_cpp_docs.md)

### `agreed`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](substr_function_ut_nimpl_cpp_docs.md)

### `and`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](substr_function_ut_nimpl_cpp_docs.md)

### `apache`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](substr_function_ut_nimpl_cpp_docs.md)

### `applicable`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](substr_function_ut_nimpl_cpp_docs.md)


## B

### `BASIS`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](substr_function_ut_nimpl_cpp_docs.md)

### `BaseExpression`

```

        Vector<std::shared_ptr<BaseExpression>> inputs;

```

[↑ Back to docs](substr_function_ut_nimpl_cpp_docs.md)

### `BaseTest`

```
using namespace infinity;
class SubstrFunctionTest : public BaseTest {};

```

[↑ Back to docs](substr_function_ut_nimpl_cpp_docs.md)

### `BigInt`

```

        Value v1 = Value::MakeBigInt(1);
        std::shared_ptr<ValueExpression> pos_value_expr = std::make_shared<ValueExpression>(v1);
```

[↑ Back to docs](substr_function_ut_nimpl_cpp_docs.md)

### `base_expression`

```
import :data_block;
import :base_expression;
import :column_vector;
```

[↑ Back to docs](substr_function_ut_nimpl_cpp_docs.md)

### `base_test`

```

import :ut.base_test;
import :infinity_exception;
```

[↑ Back to docs](substr_function_ut_nimpl_cpp_docs.md)

### `bigint_type`

```

        std::shared_ptr<DataType> bigint_type = std::make_shared<DataType>(LogicalType::kBigInt);
        std::shared_ptr<ColumnVector> col1 = Column...
```

[↑ Back to docs](substr_function_ut_nimpl_cpp_docs.md)


## C

### `CONDITIONS`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](substr_function_ut_nimpl_cpp_docs.md)

### `CatalogDir`

```
std::unique_ptr<KVStore> kv_store_ptr = std::make_unique<KVStore>();
status = kv_store_ptr->Init(config_ptr->CatalogDir());
EXPECT_TRUE(status.ok());
```

[↑ Back to docs](substr_function_ut_nimpl_cpp_docs.md)

### `ColumnExpression`

```
        std::shared_ptr<DataType> data_type0 = std::make_shared<DataType>(LogicalType::kVarchar);
        std::shared_ptr<ColumnExpression> col0_expr_...
```

[↑ Back to docs](substr_function_ut_nimpl_cpp_docs.md)

### `ColumnVector`

```

        std::shared_ptr<ColumnVector> col0 = ColumnVector::Make(data_type0);
        col0->Initialize(ColumnVectorType::kFlat);
```

[↑ Back to docs](substr_function_ut_nimpl_cpp_docs.md)

### `ColumnVectorType`

```
        std::shared_ptr<ColumnVector> col0 = ColumnVector::Make(data_type0);
        col0->Initialize(ColumnVectorType::kFlat);

```

[↑ Back to docs](substr_function_ut_nimpl_cpp_docs.md)

### `Config`

```

std::unique_ptr<Config> config_ptr = std::make_unique<Config>();
Status status = config_ptr->Init(nullptr, nullptr);
```

[↑ Back to docs](substr_function_ut_nimpl_cpp_docs.md)

### `Copyright`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](substr_function_ut_nimpl_cpp_docs.md)

### `c_str`

```
        ScalarFunction func = scalar_function_set->GetMostMatchFunction(inputs);
        EXPECT_STREQ("substring(Varchar, BigInt, BigInt)->Varchar", f...
```

[↑ Back to docs](substr_function_ut_nimpl_cpp_docs.md)

### `catalog_ptr`

```
EXPECT_TRUE(status.ok());
std::unique_ptr<NewCatalog> catalog_ptr = std::make_unique<NewCatalog>(kv_store_ptr.get());

```

[↑ Back to docs](substr_function_ut_nimpl_cpp_docs.md)

### `class`

```
using namespace infinity;
class SubstrFunctionTest : public BaseTest {};

```

[↑ Back to docs](substr_function_ut_nimpl_cpp_docs.md)

### `col0`

```
        std::shared_ptr<DataType> data_type0 = std::make_shared<DataType>(LogicalType::kVarchar);
        std::shared_ptr<ColumnExpression> col0_expr_...
```

[↑ Back to docs](substr_function_ut_nimpl_cpp_docs.md)

### `col0_expr_ptr`

```
        std::shared_ptr<DataType> data_type0 = std::make_shared<DataType>(LogicalType::kVarchar);
        std::shared_ptr<ColumnExpression> col0_expr_...
```

[↑ Back to docs](substr_function_ut_nimpl_cpp_docs.md)

### `col1`

```
        std::shared_ptr<DataType> bigint_type = std::make_shared<DataType>(LogicalType::kBigInt);
        std::shared_ptr<ColumnVector> col1 = ColumnV...
```

[↑ Back to docs](substr_function_ut_nimpl_cpp_docs.md)

### `col2`

```
        pos_value_expr->AppendToChunk(col1);
        std::shared_ptr<ColumnVector> col2 = ColumnVector::Make(bigint_type);
        col2->Initialize(Co...
```

[↑ Back to docs](substr_function_ut_nimpl_cpp_docs.md)

### `column_expression`

```
import :function;
import :column_expression;
import :value;
```

[↑ Back to docs](substr_function_ut_nimpl_cpp_docs.md)

### `column_types`

```

        Vector<std::shared_ptr<DataType>> column_types;
        column_types.emplace_back(data_type0);
```

[↑ Back to docs](substr_function_ut_nimpl_cpp_docs.md)

### `column_vector`

```
import :base_expression;
import :column_vector;
import :value_expression;
```

[↑ Back to docs](substr_function_ut_nimpl_cpp_docs.md)

### `compliance`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](substr_function_ut_nimpl_cpp_docs.md)

### `config`

```
import :substring;
import :config;
import :status;
```

[↑ Back to docs](substr_function_ut_nimpl_cpp_docs.md)

### `config_ptr`

```

std::unique_ptr<Config> config_ptr = std::make_unique<Config>();
Status status = config_ptr->Init(nullptr, nullptr);
```

[↑ Back to docs](substr_function_ut_nimpl_cpp_docs.md)

### `copy`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](substr_function_ut_nimpl_cpp_docs.md)


## D

### `DEFAULT_VECTOR_SIZE`

```

        size_t row_count = DEFAULT_VECTOR_SIZE;

```

[↑ Back to docs](substr_function_ut_nimpl_cpp_docs.md)

### `DataBlock`

```

        DataBlock data_block;
        data_block.Init({col0, col1, col2});
```

[↑ Back to docs](substr_function_ut_nimpl_cpp_docs.md)

### `DataType`

```

        std::shared_ptr<DataType> data_type0 = std::make_shared<DataType>(LogicalType::kVarchar);
        std::shared_ptr<ColumnExpression> col0_expr...
```

[↑ Back to docs](substr_function_ut_nimpl_cpp_docs.md)

### `data_`

```
import :default_values;
import :data_block;
import :base_expression;
```

[↑ Back to docs](substr_function_ut_nimpl_cpp_docs.md)

### `data_block`

```
import :default_values;
import :data_block;
import :base_expression;
```

[↑ Back to docs](substr_function_ut_nimpl_cpp_docs.md)

### `data_type`

```
import internal_types;
import data_type;

```

[↑ Back to docs](substr_function_ut_nimpl_cpp_docs.md)

### `data_type0`

```

        std::shared_ptr<DataType> data_type0 = std::make_shared<DataType>(LogicalType::kVarchar);
        std::shared_ptr<ColumnExpression> col0_expr...
```

[↑ Back to docs](substr_function_ut_nimpl_cpp_docs.md)

### `default_values`

```
import :value;
import :default_values;
import :data_block;
```

[↑ Back to docs](substr_function_ut_nimpl_cpp_docs.md)

### `distributed`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](substr_function_ut_nimpl_cpp_docs.md)


## E

### `EXPECT_EQ`

```
        std::shared_ptr<FunctionSet> function_set = NewCatalog::GetFunctionSetByName(catalog_ptr.get(), op);
        EXPECT_EQ(function_set->type_, Fu...
```

[↑ Back to docs](substr_function_ut_nimpl_cpp_docs.md)

### `EXPECT_FALSE`

```
            EXPECT_EQ(vx.type().type(), LogicalType::kVarchar);
            EXPECT_FALSE(vx.value_.varchar.IsInlined());
            if (vx.value_.var...
```

[↑ Back to docs](substr_function_ut_nimpl_cpp_docs.md)

### `EXPECT_STREQ`

```
        ScalarFunction func = scalar_function_set->GetMostMatchFunction(inputs);
        EXPECT_STREQ("substring(Varchar, BigInt, BigInt)->Varchar", f...
```

[↑ Back to docs](substr_function_ut_nimpl_cpp_docs.md)

### `EXPECT_TRUE`

```
Status status = config_ptr->Init(nullptr, nullptr);
EXPECT_TRUE(status.ok());
std::unique_ptr<KVStore> kv_store_ptr = std::make_unique<KVStore>();
```

[↑ Back to docs](substr_function_ut_nimpl_cpp_docs.md)

### `either`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](substr_function_ut_nimpl_cpp_docs.md)

### `ell`

```
        for (size_t idx = 0; idx < row_count; ++idx) {
            String s = "hello" + std::to_string(idx);
            VarcharT varchar_value;
```

[↑ Back to docs](substr_function_ut_nimpl_cpp_docs.md)

### `else`

```
                EXPECT_STREQ(prefix.c_str(), s.c_str());
            } else {
                EXPECT_TRUE(vx.value_.varchar.IsValue());
```

[↑ Back to docs](substr_function_ut_nimpl_cpp_docs.md)

### `emplace_back`

```

        inputs.emplace_back(col0_expr_ptr);
        inputs.emplace_back(pos_value_expr);
```

[↑ Back to docs](substr_function_ut_nimpl_cpp_docs.md)

### `endif`

```
}
#endif

```

[↑ Back to docs](substr_function_ut_nimpl_cpp_docs.md)

### `except`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](substr_function_ut_nimpl_cpp_docs.md)

### `express`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](substr_function_ut_nimpl_cpp_docs.md)


## F

### `FunctionSet`

```
        String op = "substring";
        std::shared_ptr<FunctionSet> function_set = NewCatalog::GetFunctionSetByName(catalog_ptr.get(), op);
        ...
```

[↑ Back to docs](substr_function_ut_nimpl_cpp_docs.md)

### `FunctionType`

```
        std::shared_ptr<FunctionSet> function_set = NewCatalog::GetFunctionSetByName(catalog_ptr.get(), op);
        EXPECT_EQ(function_set->type_, Fu...
```

[↑ Back to docs](substr_function_ut_nimpl_cpp_docs.md)

### `file`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](substr_function_ut_nimpl_cpp_docs.md)

### `for`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](substr_function_ut_nimpl_cpp_docs.md)

### `func`

```

module infinity_core:ut.substr_function;

```

[↑ Back to docs](substr_function_ut_nimpl_cpp_docs.md)

### `function`

```

module infinity_core:ut.substr_function;

```

[↑ Back to docs](substr_function_ut_nimpl_cpp_docs.md)

### `function_`

```
import :scalar_function;
import :scalar_function_set;
import :function_set;
```

[↑ Back to docs](substr_function_ut_nimpl_cpp_docs.md)

### `function_set`

```
import :scalar_function;
import :scalar_function_set;
import :function_set;
```

[↑ Back to docs](substr_function_ut_nimpl_cpp_docs.md)


## G

### `GetFunctionSetByName`

```
        String op = "substring";
        std::shared_ptr<FunctionSet> function_set = NewCatalog::GetFunctionSetByName(catalog_ptr.get(), op);
        ...
```

[↑ Back to docs](substr_function_ut_nimpl_cpp_docs.md)

### `GetMostMatchFunction`

```
        inputs.emplace_back(len_value_expr);
        ScalarFunction func = scalar_function_set->GetMostMatchFunction(inputs);
        EXPECT_STREQ("su...
```

[↑ Back to docs](substr_function_ut_nimpl_cpp_docs.md)

### `GetValue`

```
            col0->AppendValue(v);
            Value vx = col0->GetValue(idx);
            EXPECT_EQ(vx.type().type(), LogicalType::kVarchar);
```

[↑ Back to docs](substr_function_ut_nimpl_cpp_docs.md)

### `get`

```
EXPECT_TRUE(status.ok());
std::unique_ptr<NewCatalog> catalog_ptr = std::make_unique<NewCatalog>(kv_store_ptr.get());

```

[↑ Back to docs](substr_function_ut_nimpl_cpp_docs.md)

### `global_resource_usage`

```

import global_resource_usage;
import logical_type;
```

[↑ Back to docs](substr_function_ut_nimpl_cpp_docs.md)

### `governing`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](substr_function_ut_nimpl_cpp_docs.md)

### `gtest_expand`

```

#include "unit_test/gtest_expand.h"

```

[↑ Back to docs](substr_function_ut_nimpl_cpp_docs.md)


## H

### `hell`

```
        for (size_t idx = 0; idx < row_count; ++idx) {
            String s = "hello" + std::to_string(idx);
            VarcharT varchar_value;
```

[↑ Back to docs](substr_function_ut_nimpl_cpp_docs.md)

### `hello`

```
        for (size_t idx = 0; idx < row_count; ++idx) {
            String s = "hello" + std::to_string(idx);
            VarcharT varchar_value;
```

[↑ Back to docs](substr_function_ut_nimpl_cpp_docs.md)

### `hellohellohellohello`

```
        for (size_t idx = 0; idx < row_count; ++idx) {
            String s = "hellohellohellohello" + std::to_string(idx);
            VarcharT varch...
```

[↑ Back to docs](substr_function_ut_nimpl_cpp_docs.md)

### `https`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](substr_function_ut_nimpl_cpp_docs.md)


## I

### `Inc`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](substr_function_ut_nimpl_cpp_docs.md)

### `InfiniFlow`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](substr_function_ut_nimpl_cpp_docs.md)

### `Init`

```
std::unique_ptr<Config> config_ptr = std::make_unique<Config>();
Status status = config_ptr->Init(nullptr, nullptr);
EXPECT_TRUE(status.ok());
```

[↑ Back to docs](substr_function_ut_nimpl_cpp_docs.md)

### `InitAsValue`

```
            VarcharT varchar_value;
            varchar_value.InitAsValue(s);
            Value v = Value::MakeVarchar(varchar_value);
```

[↑ Back to docs](substr_function_ut_nimpl_cpp_docs.md)

### `Initialize`

```
        std::shared_ptr<ColumnVector> col0 = ColumnVector::Make(data_type0);
        col0->Initialize(ColumnVectorType::kFlat);

```

[↑ Back to docs](substr_function_ut_nimpl_cpp_docs.md)

### `IsInlined`

```
            EXPECT_EQ(vx.type().type(), LogicalType::kVarchar);
            EXPECT_TRUE(vx.value_.varchar.IsInlined());
            if (vx.value_.varc...
```

[↑ Back to docs](substr_function_ut_nimpl_cpp_docs.md)

### `IsValue`

```
            } else {
                EXPECT_TRUE(vx.value_.varchar.IsValue());
                String whole_str = String(vx.value_.varchar.value_.ptr_...
```

[↑ Back to docs](substr_function_ut_nimpl_cpp_docs.md)

### `idx`

```

        for (size_t idx = 0; idx < row_count; ++idx) {
            String s = "hello" + std::to_string(idx);
```

[↑ Back to docs](substr_function_ut_nimpl_cpp_docs.md)

### `implied`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](substr_function_ut_nimpl_cpp_docs.md)

### `import`

```

import :ut.base_test;
import :infinity_exception;
```

[↑ Back to docs](substr_function_ut_nimpl_cpp_docs.md)

### `include`

```

#include "unit_test/gtest_expand.h"

```

[↑ Back to docs](substr_function_ut_nimpl_cpp_docs.md)

### `infinity`

```

module infinity_core:ut.substr_function;

```

[↑ Back to docs](substr_function_ut_nimpl_cpp_docs.md)

### `infinity_context`

```

import :infinity_context;
import :scalar_function;
```

[↑ Back to docs](substr_function_ut_nimpl_cpp_docs.md)

### `infinity_core`

```

module infinity_core:ut.substr_function;

```

[↑ Back to docs](substr_function_ut_nimpl_cpp_docs.md)

### `infinity_exception`

```
import :ut.base_test;
import :infinity_exception;
import third_party;
```

[↑ Back to docs](substr_function_ut_nimpl_cpp_docs.md)

### `inputs`

```

        Vector<std::shared_ptr<BaseExpression>> inputs;

```

[↑ Back to docs](substr_function_ut_nimpl_cpp_docs.md)

### `internal_types`

```
import logical_type;
import internal_types;
import data_type;
```

[↑ Back to docs](substr_function_ut_nimpl_cpp_docs.md)


## K

### `KIND`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](substr_function_ut_nimpl_cpp_docs.md)

### `KVStore`

```
EXPECT_TRUE(status.ok());
std::unique_ptr<KVStore> kv_store_ptr = std::make_unique<KVStore>();
status = kv_store_ptr->Init(config_ptr->CatalogDir());
```

[↑ Back to docs](substr_function_ut_nimpl_cpp_docs.md)

### `kv_store`

```
import :status;
import :kv_store;

```

[↑ Back to docs](substr_function_ut_nimpl_cpp_docs.md)

### `kv_store_ptr`

```
EXPECT_TRUE(status.ok());
std::unique_ptr<KVStore> kv_store_ptr = std::make_unique<KVStore>();
status = kv_store_ptr->Init(config_ptr->CatalogDir());
```

[↑ Back to docs](substr_function_ut_nimpl_cpp_docs.md)


## L

### `LICENSE`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](substr_function_ut_nimpl_cpp_docs.md)

### `License`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](substr_function_ut_nimpl_cpp_docs.md)

### `Licensed`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](substr_function_ut_nimpl_cpp_docs.md)

### `LogicalType`

```

        std::shared_ptr<DataType> data_type0 = std::make_shared<DataType>(LogicalType::kVarchar);
        std::shared_ptr<ColumnExpression> col0_expr...
```

[↑ Back to docs](substr_function_ut_nimpl_cpp_docs.md)

### `language`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](substr_function_ut_nimpl_cpp_docs.md)

### `law`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](substr_function_ut_nimpl_cpp_docs.md)

### `len_value_expr`

```
        Value v2 = Value::MakeBigInt(3);
        std::shared_ptr<ValueExpression> len_value_expr = std::make_shared<ValueExpression>(v2);

```

[↑ Back to docs](substr_function_ut_nimpl_cpp_docs.md)

### `length_`

```
            if (vx.value_.varchar.IsInlined()) {
                String prefix = String(vx.value_.varchar.short_.data_, vx.value_.varchar.length_);
  ...
```

[↑ Back to docs](substr_function_ut_nimpl_cpp_docs.md)

### `licenses`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](substr_function_ut_nimpl_cpp_docs.md)

### `limitations`

```
// See the License for the specific language governing permissions and
// limitations under the License.

```

[↑ Back to docs](substr_function_ut_nimpl_cpp_docs.md)

### `logger`

```
import third_party;
import :logger;

```

[↑ Back to docs](substr_function_ut_nimpl_cpp_docs.md)

### `logical_type`

```
import global_resource_usage;
import logical_type;
import internal_types;
```

[↑ Back to docs](substr_function_ut_nimpl_cpp_docs.md)


## M

### `Make`

```

        Value v1 = Value::MakeBigInt(1);
        std::shared_ptr<ValueExpression> pos_value_expr = std::make_shared<ValueExpression>(v1);
```

[↑ Back to docs](substr_function_ut_nimpl_cpp_docs.md)

### `MakeBigInt`

```

        Value v1 = Value::MakeBigInt(1);
        std::shared_ptr<ValueExpression> pos_value_expr = std::make_shared<ValueExpression>(v1);
```

[↑ Back to docs](substr_function_ut_nimpl_cpp_docs.md)

### `MakeVarchar`

```
            varchar_value.InitAsValue(s);
            Value v = Value::MakeVarchar(varchar_value);
            col0->AppendValue(v);
```

[↑ Back to docs](substr_function_ut_nimpl_cpp_docs.md)

### `make_shared`

```

        std::shared_ptr<DataType> data_type0 = std::make_shared<DataType>(LogicalType::kVarchar);
        std::shared_ptr<ColumnExpression> col0_expr...
```

[↑ Back to docs](substr_function_ut_nimpl_cpp_docs.md)

### `make_unique`

```

std::unique_ptr<Config> config_ptr = std::make_unique<Config>();
Status status = config_ptr->Init(nullptr, nullptr);
```

[↑ Back to docs](substr_function_ut_nimpl_cpp_docs.md)

### `may`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](substr_function_ut_nimpl_cpp_docs.md)

### `module`

```

module;

```

[↑ Back to docs](substr_function_ut_nimpl_cpp_docs.md)


## N

### `NewCatalog`

```
EXPECT_TRUE(status.ok());
std::unique_ptr<NewCatalog> catalog_ptr = std::make_unique<NewCatalog>(kv_store_ptr.get());

```

[↑ Back to docs](substr_function_ut_nimpl_cpp_docs.md)

### `namespace`

```

using namespace infinity;
class SubstrFunctionTest : public BaseTest {};
```

[↑ Back to docs](substr_function_ut_nimpl_cpp_docs.md)

### `not`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](substr_function_ut_nimpl_cpp_docs.md)

### `nullptr`

```
std::unique_ptr<Config> config_ptr = std::make_unique<Config>();
Status status = config_ptr->Init(nullptr, nullptr);
EXPECT_TRUE(status.ok());
```

[↑ Back to docs](substr_function_ut_nimpl_cpp_docs.md)


## O

### `obtain`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](substr_function_ut_nimpl_cpp_docs.md)

### `org`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](substr_function_ut_nimpl_cpp_docs.md)


## P

### `permissions`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](substr_function_ut_nimpl_cpp_docs.md)

### `pos_value_expr`

```
        Value v1 = Value::MakeBigInt(1);
        std::shared_ptr<ValueExpression> pos_value_expr = std::make_shared<ValueExpression>(v1);

```

[↑ Back to docs](substr_function_ut_nimpl_cpp_docs.md)

### `prefix`

```
            if (vx.value_.varchar.IsInlined()) {
                String prefix = String(vx.value_.varchar.short_.data_, vx.value_.varchar.length_);
  ...
```

[↑ Back to docs](substr_function_ut_nimpl_cpp_docs.md)

### `ptr_`

```
                EXPECT_TRUE(vx.value_.varchar.IsValue());
                String whole_str = String(vx.value_.varchar.value_.ptr_, vx.value_.varchar.l...
```

[↑ Back to docs](substr_function_ut_nimpl_cpp_docs.md)

### `public`

```
using namespace infinity;
class SubstrFunctionTest : public BaseTest {};

```

[↑ Back to docs](substr_function_ut_nimpl_cpp_docs.md)


## R

### `RegisterSubstringFunction`

```

    RegisterSubstringFunction(catalog_ptr.get());

```

[↑ Back to docs](substr_function_ut_nimpl_cpp_docs.md)

### `required`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](substr_function_ut_nimpl_cpp_docs.md)

### `reserved`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](substr_function_ut_nimpl_cpp_docs.md)

### `result`

```
        data_block.Init({col0, col1, col2});
        std::shared_ptr<DataType> result_type = std::make_shared<DataType>(LogicalType::kVarchar);
      ...
```

[↑ Back to docs](substr_function_ut_nimpl_cpp_docs.md)

### `result_type`

```
        data_block.Init({col0, col1, col2});
        std::shared_ptr<DataType> result_type = std::make_shared<DataType>(LogicalType::kVarchar);
      ...
```

[↑ Back to docs](substr_function_ut_nimpl_cpp_docs.md)

### `rights`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](substr_function_ut_nimpl_cpp_docs.md)

### `row_count`

```

        size_t row_count = DEFAULT_VECTOR_SIZE;

```

[↑ Back to docs](substr_function_ut_nimpl_cpp_docs.md)


## S

### `ScalarFunction`

```
        EXPECT_EQ(function_set->type_, FunctionType::kScalar);
        std::shared_ptr<ScalarFunctionSet> scalar_function_set = std::static_pointer_ca...
```

[↑ Back to docs](substr_function_ut_nimpl_cpp_docs.md)

### `ScalarFunctionSet`

```
        EXPECT_EQ(function_set->type_, FunctionType::kScalar);
        std::shared_ptr<ScalarFunctionSet> scalar_function_set = std::static_pointer_ca...
```

[↑ Back to docs](substr_function_ut_nimpl_cpp_docs.md)

### `See`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](substr_function_ut_nimpl_cpp_docs.md)

### `Status`

```
std::unique_ptr<Config> config_ptr = std::make_unique<Config>();
Status status = config_ptr->Init(nullptr, nullptr);
EXPECT_TRUE(status.ok());
```

[↑ Back to docs](substr_function_ut_nimpl_cpp_docs.md)

### `String`

```
    {
        String op = "substring";
        std::shared_ptr<FunctionSet> function_set = NewCatalog::GetFunctionSetByName(catalog_ptr.get(), op);
```

[↑ Back to docs](substr_function_ut_nimpl_cpp_docs.md)

### `SubstrFunctionTest`

```
using namespace infinity;
class SubstrFunctionTest : public BaseTest {};

```

[↑ Back to docs](substr_function_ut_nimpl_cpp_docs.md)

### `scalar_function`

```
import :infinity_context;
import :scalar_function;
import :scalar_function_set;
```

[↑ Back to docs](substr_function_ut_nimpl_cpp_docs.md)

### `scalar_function_set`

```
import :scalar_function;
import :scalar_function_set;
import :function_set;
```

[↑ Back to docs](substr_function_ut_nimpl_cpp_docs.md)

### `shared_ptr`

```
        String op = "substring";
        std::shared_ptr<FunctionSet> function_set = NewCatalog::GetFunctionSetByName(catalog_ptr.get(), op);
        ...
```

[↑ Back to docs](substr_function_ut_nimpl_cpp_docs.md)

### `short_`

```
            if (vx.value_.varchar.IsInlined()) {
                String prefix = String(vx.value_.varchar.short_.data_, vx.value_.varchar.length_);
  ...
```

[↑ Back to docs](substr_function_ut_nimpl_cpp_docs.md)

### `size_t`

```

        size_t row_count = DEFAULT_VECTOR_SIZE;

```

[↑ Back to docs](substr_function_ut_nimpl_cpp_docs.md)

### `software`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](substr_function_ut_nimpl_cpp_docs.md)

### `specific`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](substr_function_ut_nimpl_cpp_docs.md)

### `static_pointer_cast`

```
        EXPECT_EQ(function_set->type_, FunctionType::kScalar);
        std::shared_ptr<ScalarFunctionSet> scalar_function_set = std::static_pointer_ca...
```

[↑ Back to docs](substr_function_ut_nimpl_cpp_docs.md)

### `status`

```
import :config;
import :status;
import :kv_store;
```

[↑ Back to docs](substr_function_ut_nimpl_cpp_docs.md)

### `std`

```

std::unique_ptr<Config> config_ptr = std::make_unique<Config>();
Status status = config_ptr->Init(nullptr, nullptr);
```

[↑ Back to docs](substr_function_ut_nimpl_cpp_docs.md)

### `substr_function`

```

module infinity_core:ut.substr_function;

```

[↑ Back to docs](substr_function_ut_nimpl_cpp_docs.md)

### `substring`

```
import :value_expression;
import :substring;
import :config;
```

[↑ Back to docs](substr_function_ut_nimpl_cpp_docs.md)


## T

### `TEST_F`

```

TEST_F(SubstrFunctionTest, varchar_substr) {
    using namespace infinity;
```

[↑ Back to docs](substr_function_ut_nimpl_cpp_docs.md)

### `ToString`

```
        ScalarFunction func = scalar_function_set->GetMostMatchFunction(inputs);
        EXPECT_STREQ("substring(Varchar, BigInt, BigInt)->Varchar", f...
```

[↑ Back to docs](substr_function_ut_nimpl_cpp_docs.md)

### `Type`

```
        std::shared_ptr<FunctionSet> function_set = NewCatalog::GetFunctionSetByName(catalog_ptr.get(), op);
        EXPECT_EQ(function_set->type_, Fu...
```

[↑ Back to docs](substr_function_ut_nimpl_cpp_docs.md)

### `the`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](substr_function_ut_nimpl_cpp_docs.md)

### `third_party`

```
import :infinity_exception;
import third_party;
import :logger;
```

[↑ Back to docs](substr_function_ut_nimpl_cpp_docs.md)

### `this`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](substr_function_ut_nimpl_cpp_docs.md)

### `to_string`

```
        for (size_t idx = 0; idx < row_count; ++idx) {
            String s = "hello" + std::to_string(idx);
            VarcharT varchar_value;
```

[↑ Back to docs](substr_function_ut_nimpl_cpp_docs.md)

### `type`

```
import global_resource_usage;
import logical_type;
import internal_types;
```

[↑ Back to docs](substr_function_ut_nimpl_cpp_docs.md)

### `type_`

```
        std::shared_ptr<FunctionSet> function_set = NewCatalog::GetFunctionSetByName(catalog_ptr.get(), op);
        EXPECT_EQ(function_set->type_, Fu...
```

[↑ Back to docs](substr_function_ut_nimpl_cpp_docs.md)


## U

### `Unless`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](substr_function_ut_nimpl_cpp_docs.md)

### `under`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](substr_function_ut_nimpl_cpp_docs.md)

### `unique_ptr`

```

std::unique_ptr<Config> config_ptr = std::make_unique<Config>();
Status status = config_ptr->Init(nullptr, nullptr);
```

[↑ Back to docs](substr_function_ut_nimpl_cpp_docs.md)

### `unit_test`

```

#include "unit_test/gtest_expand.h"

```

[↑ Back to docs](substr_function_ut_nimpl_cpp_docs.md)

### `use`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](substr_function_ut_nimpl_cpp_docs.md)

### `using`

```

using namespace infinity;
class SubstrFunctionTest : public BaseTest {};
```

[↑ Back to docs](substr_function_ut_nimpl_cpp_docs.md)


## V

### `Value`

```

        Value v1 = Value::MakeBigInt(1);
        std::shared_ptr<ValueExpression> pos_value_expr = std::make_shared<ValueExpression>(v1);
```

[↑ Back to docs](substr_function_ut_nimpl_cpp_docs.md)

### `ValueExpression`

```
        Value v1 = Value::MakeBigInt(1);
        std::shared_ptr<ValueExpression> pos_value_expr = std::make_shared<ValueExpression>(v1);

```

[↑ Back to docs](substr_function_ut_nimpl_cpp_docs.md)

### `Varchar`

```

        std::shared_ptr<DataType> data_type0 = std::make_shared<DataType>(LogicalType::kVarchar);
        std::shared_ptr<ColumnExpression> col0_expr...
```

[↑ Back to docs](substr_function_ut_nimpl_cpp_docs.md)

### `VarcharT`

```
            String s = "hello" + std::to_string(idx);
            VarcharT varchar_value;
            varchar_value.InitAsValue(s);
```

[↑ Back to docs](substr_function_ut_nimpl_cpp_docs.md)

### `Vector`

```

        Vector<std::shared_ptr<BaseExpression>> inputs;

```

[↑ Back to docs](substr_function_ut_nimpl_cpp_docs.md)

### `Version`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](substr_function_ut_nimpl_cpp_docs.md)

### `value`

```
import :column_expression;
import :value;
import :default_values;
```

[↑ Back to docs](substr_function_ut_nimpl_cpp_docs.md)

### `value_`

```
import :column_vector;
import :value_expression;
import :substring;
```

[↑ Back to docs](substr_function_ut_nimpl_cpp_docs.md)

### `value_expression`

```
import :column_vector;
import :value_expression;
import :substring;
```

[↑ Back to docs](substr_function_ut_nimpl_cpp_docs.md)

### `varchar`

```

TEST_F(SubstrFunctionTest, varchar_substr) {
    using namespace infinity;
```

[↑ Back to docs](substr_function_ut_nimpl_cpp_docs.md)

### `varchar_substr`

```

TEST_F(SubstrFunctionTest, varchar_substr) {
    using namespace infinity;
```

[↑ Back to docs](substr_function_ut_nimpl_cpp_docs.md)

### `varchar_value`

```
            String s = "hello" + std::to_string(idx);
            VarcharT varchar_value;
            varchar_value.InitAsValue(s);
```

[↑ Back to docs](substr_function_ut_nimpl_cpp_docs.md)


## W

### `WARRANTIES`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](substr_function_ut_nimpl_cpp_docs.md)

### `WITHOUT`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](substr_function_ut_nimpl_cpp_docs.md)

### `whole_str`

```
                EXPECT_TRUE(vx.value_.varchar.IsValue());
                String whole_str = String(vx.value_.varchar.value_.ptr_, vx.value_.varchar.l...
```

[↑ Back to docs](substr_function_ut_nimpl_cpp_docs.md)

### `with`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](substr_function_ut_nimpl_cpp_docs.md)

### `writing`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](substr_function_ut_nimpl_cpp_docs.md)

### `www`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](substr_function_ut_nimpl_cpp_docs.md)


## Y

### `You`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](substr_function_ut_nimpl_cpp_docs.md)

### `you`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](substr_function_ut_nimpl_cpp_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
