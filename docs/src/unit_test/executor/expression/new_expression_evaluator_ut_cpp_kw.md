# Keywords Index: new_expression_evaluator_ut.cpp

**Source:** `src/unit_test/executor/expression/new_expression_evaluator_ut.cpp`
**Total Keywords:** 190

---


## A

### `ANY`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](new_expression_evaluator_ut_cpp_docs.md)

### `All`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](new_expression_evaluator_ut_cpp_docs.md)

### `Apache`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](new_expression_evaluator_ut_cpp_docs.md)

### `AppendValue`

```
            Value value = Value::MakeBigInt(static_cast<BigIntT>(i));
            column_ptr->AppendValue(value);
        }
```

[↑ Back to docs](new_expression_evaluator_ut_cpp_docs.md)

### `add`

```
import :scalar_function;
import :add;
import :subtract;
```

[↑ Back to docs](new_expression_evaluator_ut_cpp_docs.md)

### `add_bigint_constant_1`

```

TEST_F(ExpressionEvaluatorTest, add_bigint_constant_1) {
    auto config_ptr = std::make_unique<Config>();
```

[↑ Back to docs](new_expression_evaluator_ut_cpp_docs.md)

### `agreed`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](new_expression_evaluator_ut_cpp_docs.md)

### `and`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](new_expression_evaluator_ut_cpp_docs.md)

### `apache`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](new_expression_evaluator_ut_cpp_docs.md)

### `applicable`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](new_expression_evaluator_ut_cpp_docs.md)

### `auto`

```
TEST_F(ExpressionEvaluatorTest, add_bigint_constant_1) {
    auto config_ptr = std::make_unique<Config>();
    auto status = config_ptr->Init(nullptr,...
```

[↑ Back to docs](new_expression_evaluator_ut_cpp_docs.md)


## B

### `BASIS`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](new_expression_evaluator_ut_cpp_docs.md)

### `BaseExpression`

```
    // Input expressions
    std::vector<std::shared_ptr<BaseExpression>> exprs;
    // Column expression
```

[↑ Back to docs](new_expression_evaluator_ut_cpp_docs.md)

### `BaseTest`

```

class ExpressionEvaluatorTest : public BaseTest {};

```

[↑ Back to docs](new_expression_evaluator_ut_cpp_docs.md)

### `BigInt`

```
    // Column expression
    auto col_expr = ReferenceExpression::Make(DataType(LogicalType::kBigInt), "t1", "c1", std::string(), 0);
    // Value exp...
```

[↑ Back to docs](new_expression_evaluator_ut_cpp_docs.md)

### `BigIntT`

```
        for (size_t i = 0; i < row_count; ++i) {
            Value value = Value::MakeBigInt(static_cast<BigIntT>(i));
            column_ptr->AppendV...
```

[↑ Back to docs](new_expression_evaluator_ut_cpp_docs.md)

### `base_expression`

```
import :function;
import :base_expression;
import :value_expression;
```

[↑ Back to docs](new_expression_evaluator_ut_cpp_docs.md)

### `base_test`

```

import :ut.base_test;
import :infinity_exception;
```

[↑ Back to docs](new_expression_evaluator_ut_cpp_docs.md)

### `big_int`

```
            EXPECT_EQ(value.type().type(), LogicalType::kBigInt);
            EXPECT_EQ(value.value_.big_int, static_cast<i64>(i));
        }
```

[↑ Back to docs](new_expression_evaluator_ut_cpp_docs.md)

### `blocks_column`

```
        output_column_vector->Initialize();
        //        Vector<std::shared_ptr<ColumnVector>> blocks_column;
        //        blocks_column.emp...
```

[↑ Back to docs](new_expression_evaluator_ut_cpp_docs.md)


## C

### `CONDITIONS`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](new_expression_evaluator_ut_cpp_docs.md)

### `CatalogDir`

```
    auto kv_store_ptr = std::make_unique<KVStore>();
    status = kv_store_ptr->Init(config_ptr->CatalogDir());
    EXPECT_TRUE(status.ok());
```

[↑ Back to docs](new_expression_evaluator_ut_cpp_docs.md)

### `Column`

```
    std::vector<std::shared_ptr<BaseExpression>> exprs;
    // Column expression
    auto col_expr = ReferenceExpression::Make(DataType(LogicalType::k...
```

[↑ Back to docs](new_expression_evaluator_ut_cpp_docs.md)

### `ColumnVector`

```
    // Initialize result column vector
    ColumnVector result(std::make_shared<DataType>(func.return_type()));
    result.Initialize();
```

[↑ Back to docs](new_expression_evaluator_ut_cpp_docs.md)

### `ColumnVectorType`

```
        size_t row_count = DEFAULT_VECTOR_SIZE;
        column_ptr->Initialize(ColumnVectorType::kFlat, row_count);
        for (size_t i = 0; i < row...
```

[↑ Back to docs](new_expression_evaluator_ut_cpp_docs.md)

### `Config`

```
TEST_F(ExpressionEvaluatorTest, add_bigint_constant_1) {
    auto config_ptr = std::make_unique<Config>();
    auto status = config_ptr->Init(nullptr,...
```

[↑ Back to docs](new_expression_evaluator_ut_cpp_docs.md)

### `Copyright`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](new_expression_evaluator_ut_cpp_docs.md)

### `CreateState`

```
    auto func_expr = std::make_shared<FunctionExpression>(func, exprs);
    auto expr_state = ExpressionState::CreateState(func_expr);

```

[↑ Back to docs](new_expression_evaluator_ut_cpp_docs.md)

### `c_str`

```
    ScalarFunction func = scalar_function_set->GetMostMatchFunction(exprs);
    EXPECT_STREQ("+(BigInt, BigInt)->BigInt", func.ToString().c_str());

```

[↑ Back to docs](new_expression_evaluator_ut_cpp_docs.md)

### `catalog_ptr`

```
    EXPECT_TRUE(status.ok());
    auto catalog_ptr = std::make_unique<NewCatalog>(kv_store_ptr.get());
    RegisterAddFunction(catalog_ptr.get());
```

[↑ Back to docs](new_expression_evaluator_ut_cpp_docs.md)

### `class`

```

class ExpressionEvaluatorTest : public BaseTest {};

```

[↑ Back to docs](new_expression_evaluator_ut_cpp_docs.md)

### `col_expr`

```
    // Column expression
    auto col_expr = ReferenceExpression::Make(DataType(LogicalType::kBigInt), "t1", "c1", std::string(), 0);
    // Value exp...
```

[↑ Back to docs](new_expression_evaluator_ut_cpp_docs.md)

### `column`

```
import :function_expression;
import :column_vector;
import :expression_state;
```

[↑ Back to docs](new_expression_evaluator_ut_cpp_docs.md)

### `column_def`

```
import internal_types;
import column_def;
import data_type;
```

[↑ Back to docs](new_expression_evaluator_ut_cpp_docs.md)

### `column_ptr`

```

        auto column_ptr = std::make_shared<ColumnVector>(data_type);
        size_t row_count = DEFAULT_VECTOR_SIZE;
```

[↑ Back to docs](new_expression_evaluator_ut_cpp_docs.md)

### `column_vector`

```
import :function_expression;
import :column_vector;
import :expression_state;
```

[↑ Back to docs](new_expression_evaluator_ut_cpp_docs.md)

### `compliance`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](new_expression_evaluator_ut_cpp_docs.md)

### `config`

```
import :default_values;
import :config;
import :status;
```

[↑ Back to docs](new_expression_evaluator_ut_cpp_docs.md)

### `config_ptr`

```
TEST_F(ExpressionEvaluatorTest, add_bigint_constant_1) {
    auto config_ptr = std::make_unique<Config>();
    auto status = config_ptr->Init(nullptr,...
```

[↑ Back to docs](new_expression_evaluator_ut_cpp_docs.md)

### `copy`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](new_expression_evaluator_ut_cpp_docs.md)


## D

### `DEFAULT_VECTOR_SIZE`

```
        auto column_ptr = std::make_shared<ColumnVector>(data_type);
        size_t row_count = DEFAULT_VECTOR_SIZE;
        column_ptr->Initialize(Co...
```

[↑ Back to docs](new_expression_evaluator_ut_cpp_docs.md)

### `DataBlock`

```
    {
        auto input_data_block = DataBlock::Make();

```

[↑ Back to docs](new_expression_evaluator_ut_cpp_docs.md)

### `DataType`

```
    // Column expression
    auto col_expr = ReferenceExpression::Make(DataType(LogicalType::kBigInt), "t1", "c1", std::string(), 0);
    // Value exp...
```

[↑ Back to docs](new_expression_evaluator_ut_cpp_docs.md)

### `data_block`

```
import :table_def;
import :data_block;
import :default_values;
```

[↑ Back to docs](new_expression_evaluator_ut_cpp_docs.md)

### `data_table`

```
import :expression_evaluator;
import :data_table;
import :table_def;
```

[↑ Back to docs](new_expression_evaluator_ut_cpp_docs.md)

### `data_type`

```
import column_def;
import data_type;

```

[↑ Back to docs](new_expression_evaluator_ut_cpp_docs.md)

### `default_values`

```
import :data_block;
import :default_values;
import :config;
```

[↑ Back to docs](new_expression_evaluator_ut_cpp_docs.md)

### `distributed`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](new_expression_evaluator_ut_cpp_docs.md)


## E

### `EXPECT_EQ`

```
    auto function_set = NewCatalog::GetFunctionSetByName(catalog_ptr.get(), op);
    EXPECT_EQ(function_set->type_, FunctionType::kScalar);
    auto s...
```

[↑ Back to docs](new_expression_evaluator_ut_cpp_docs.md)

### `EXPECT_STREQ`

```
    ScalarFunction func = scalar_function_set->GetMostMatchFunction(exprs);
    EXPECT_STREQ("+(BigInt, BigInt)->BigInt", func.ToString().c_str());

```

[↑ Back to docs](new_expression_evaluator_ut_cpp_docs.md)

### `EXPECT_TRUE`

```
    auto status = config_ptr->Init(nullptr, nullptr);
    EXPECT_TRUE(status.ok());
    auto kv_store_ptr = std::make_unique<KVStore>();
```

[↑ Back to docs](new_expression_evaluator_ut_cpp_docs.md)

### `Execute`

```
        expr_evaluator.Init(input_data_block.get());
        expr_evaluator.Execute(func_expr, expr_state, output_column_vector);
        // blocks_co...
```

[↑ Back to docs](new_expression_evaluator_ut_cpp_docs.md)

### `ExpressionEvaluator`

```

class ExpressionEvaluatorTest : public BaseTest {};

```

[↑ Back to docs](new_expression_evaluator_ut_cpp_docs.md)

### `ExpressionEvaluatorTest`

```

class ExpressionEvaluatorTest : public BaseTest {};

```

[↑ Back to docs](new_expression_evaluator_ut_cpp_docs.md)

### `ExpressionState`

```
    auto func_expr = std::make_shared<FunctionExpression>(func, exprs);
    auto expr_state = ExpressionState::CreateState(func_expr);

```

[↑ Back to docs](new_expression_evaluator_ut_cpp_docs.md)

### `either`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](new_expression_evaluator_ut_cpp_docs.md)

### `emplace_back`

```

    exprs.emplace_back(col_expr);
    exprs.emplace_back(value_expr);
```

[↑ Back to docs](new_expression_evaluator_ut_cpp_docs.md)

### `except`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](new_expression_evaluator_ut_cpp_docs.md)

### `expr_evaluator`

```

    ExpressionEvaluator expr_evaluator;

```

[↑ Back to docs](new_expression_evaluator_ut_cpp_docs.md)

### `expr_state`

```
    auto func_expr = std::make_shared<FunctionExpression>(func, exprs);
    auto expr_state = ExpressionState::CreateState(func_expr);

```

[↑ Back to docs](new_expression_evaluator_ut_cpp_docs.md)

### `express`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](new_expression_evaluator_ut_cpp_docs.md)

### `expression`

```

module infinity_core:ut.new_expression_evaluator;

```

[↑ Back to docs](new_expression_evaluator_ut_cpp_docs.md)

### `expression_evaluator`

```

module infinity_core:ut.new_expression_evaluator;

```

[↑ Back to docs](new_expression_evaluator_ut_cpp_docs.md)

### `expression_state`

```
import :column_vector;
import :expression_state;
import :value;
```

[↑ Back to docs](new_expression_evaluator_ut_cpp_docs.md)

### `expressions`

```

    // Input expressions
    std::vector<std::shared_ptr<BaseExpression>> exprs;
```

[↑ Back to docs](new_expression_evaluator_ut_cpp_docs.md)

### `exprs`

```
    // Input expressions
    std::vector<std::shared_ptr<BaseExpression>> exprs;
    // Column expression
```

[↑ Back to docs](new_expression_evaluator_ut_cpp_docs.md)


## F

### `FunctionExpression`

```

    auto func_expr = std::make_shared<FunctionExpression>(func, exprs);
    auto expr_state = ExpressionState::CreateState(func_expr);
```

[↑ Back to docs](new_expression_evaluator_ut_cpp_docs.md)

### `FunctionType`

```
    auto function_set = NewCatalog::GetFunctionSetByName(catalog_ptr.get(), op);
    EXPECT_EQ(function_set->type_, FunctionType::kScalar);
    auto s...
```

[↑ Back to docs](new_expression_evaluator_ut_cpp_docs.md)

### `file`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](new_expression_evaluator_ut_cpp_docs.md)

### `for`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](new_expression_evaluator_ut_cpp_docs.md)

### `func`

```
import :new_catalog;
import :scalar_function;
import :add;
```

[↑ Back to docs](new_expression_evaluator_ut_cpp_docs.md)

### `func_expr`

```

    auto func_expr = std::make_shared<FunctionExpression>(func, exprs);
    auto expr_state = ExpressionState::CreateState(func_expr);
```

[↑ Back to docs](new_expression_evaluator_ut_cpp_docs.md)

### `function`

```
import :new_catalog;
import :scalar_function;
import :add;
```

[↑ Back to docs](new_expression_evaluator_ut_cpp_docs.md)

### `function_expression`

```
import :reference_expression;
import :function_expression;
import :column_vector;
```

[↑ Back to docs](new_expression_evaluator_ut_cpp_docs.md)

### `function_set`

```
import :subtract;
import :function_set;
import :scalar_function_set;
```

[↑ Back to docs](new_expression_evaluator_ut_cpp_docs.md)


## G

### `GetFunctionSetByName`

```
    std::string op = "+";
    auto function_set = NewCatalog::GetFunctionSetByName(catalog_ptr.get(), op);
    EXPECT_EQ(function_set->type_, Function...
```

[↑ Back to docs](new_expression_evaluator_ut_cpp_docs.md)

### `GetMostMatchFunction`

```

    ScalarFunction func = scalar_function_set->GetMostMatchFunction(exprs);
    EXPECT_STREQ("+(BigInt, BigInt)->BigInt", func.ToString().c_str());
```

[↑ Back to docs](new_expression_evaluator_ut_cpp_docs.md)

### `GetValue`

```
        for (size_t i = 0; i < row_count; ++i) {
            Value value = input_data_block->GetValue(0, i);
            EXPECT_EQ(value.type().type()...
```

[↑ Back to docs](new_expression_evaluator_ut_cpp_docs.md)

### `GetValueByIndex`

```
        for (size_t row_id = 0; row_id < row_count; ++row_id) {
            Value value = output_column_vector->GetValueByIndex(row_id);
            E...
```

[↑ Back to docs](new_expression_evaluator_ut_cpp_docs.md)

### `get`

```
    EXPECT_TRUE(status.ok());
    auto catalog_ptr = std::make_unique<NewCatalog>(kv_store_ptr.get());
    RegisterAddFunction(catalog_ptr.get());
```

[↑ Back to docs](new_expression_evaluator_ut_cpp_docs.md)

### `global_resource_usage`

```

import global_resource_usage;
import logical_type;
```

[↑ Back to docs](new_expression_evaluator_ut_cpp_docs.md)

### `governing`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](new_expression_evaluator_ut_cpp_docs.md)

### `gtest_expand`

```

#include "unit_test/gtest_expand.h"

```

[↑ Back to docs](new_expression_evaluator_ut_cpp_docs.md)


## H

### `https`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](new_expression_evaluator_ut_cpp_docs.md)


## I

### `Inc`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](new_expression_evaluator_ut_cpp_docs.md)

### `InfiniFlow`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](new_expression_evaluator_ut_cpp_docs.md)

### `Init`

```
    auto config_ptr = std::make_unique<Config>();
    auto status = config_ptr->Init(nullptr, nullptr);
    EXPECT_TRUE(status.ok());
```

[↑ Back to docs](new_expression_evaluator_ut_cpp_docs.md)

### `Initialize`

```

    // Initialize result column vector
    ColumnVector result(std::make_shared<DataType>(func.return_type()));
```

[↑ Back to docs](new_expression_evaluator_ut_cpp_docs.md)

### `Input`

```

    // Input expressions
    std::vector<std::shared_ptr<BaseExpression>> exprs;
```

[↑ Back to docs](new_expression_evaluator_ut_cpp_docs.md)

### `i64`

```
            EXPECT_EQ(value.type().type(), LogicalType::kBigInt);
            EXPECT_EQ(value.value_.big_int, static_cast<i64>(i));
        }
```

[↑ Back to docs](new_expression_evaluator_ut_cpp_docs.md)

### `implied`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](new_expression_evaluator_ut_cpp_docs.md)

### `import`

```

import :ut.base_test;
import :infinity_exception;
```

[↑ Back to docs](new_expression_evaluator_ut_cpp_docs.md)

### `include`

```

#include "unit_test/gtest_expand.h"

```

[↑ Back to docs](new_expression_evaluator_ut_cpp_docs.md)

### `infinity`

```

module infinity_core:ut.new_expression_evaluator;

```

[↑ Back to docs](new_expression_evaluator_ut_cpp_docs.md)

### `infinity_context`

```
import :logger;
import :infinity_context;
import :new_catalog;
```

[↑ Back to docs](new_expression_evaluator_ut_cpp_docs.md)

### `infinity_core`

```

module infinity_core:ut.new_expression_evaluator;

```

[↑ Back to docs](new_expression_evaluator_ut_cpp_docs.md)

### `infinity_exception`

```
import :ut.base_test;
import :infinity_exception;
import third_party;
```

[↑ Back to docs](new_expression_evaluator_ut_cpp_docs.md)

### `input_blocks`

```
        input_data_block->Init({data_type});
        //        Vector<std::shared_ptr<DataBlock>> input_blocks;
        //        input_blocks.emplace...
```

[↑ Back to docs](new_expression_evaluator_ut_cpp_docs.md)

### `input_data_block`

```
    {
        auto input_data_block = DataBlock::Make();

```

[↑ Back to docs](new_expression_evaluator_ut_cpp_docs.md)

### `internal_types`

```
import logical_type;
import internal_types;
import column_def;
```

[↑ Back to docs](new_expression_evaluator_ut_cpp_docs.md)


## K

### `KIND`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](new_expression_evaluator_ut_cpp_docs.md)

### `KVStore`

```
    EXPECT_TRUE(status.ok());
    auto kv_store_ptr = std::make_unique<KVStore>();
    status = kv_store_ptr->Init(config_ptr->CatalogDir());
```

[↑ Back to docs](new_expression_evaluator_ut_cpp_docs.md)

### `kv_store`

```
import :status;
import :kv_store;

```

[↑ Back to docs](new_expression_evaluator_ut_cpp_docs.md)

### `kv_store_ptr`

```
    EXPECT_TRUE(status.ok());
    auto kv_store_ptr = std::make_unique<KVStore>();
    status = kv_store_ptr->Init(config_ptr->CatalogDir());
```

[↑ Back to docs](new_expression_evaluator_ut_cpp_docs.md)


## L

### `LICENSE`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](new_expression_evaluator_ut_cpp_docs.md)

### `License`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](new_expression_evaluator_ut_cpp_docs.md)

### `Licensed`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](new_expression_evaluator_ut_cpp_docs.md)

### `LogicalType`

```
    // Column expression
    auto col_expr = ReferenceExpression::Make(DataType(LogicalType::kBigInt), "t1", "c1", std::string(), 0);
    // Value exp...
```

[↑ Back to docs](new_expression_evaluator_ut_cpp_docs.md)

### `language`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](new_expression_evaluator_ut_cpp_docs.md)

### `law`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](new_expression_evaluator_ut_cpp_docs.md)

### `licenses`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](new_expression_evaluator_ut_cpp_docs.md)

### `limitations`

```
// See the License for the specific language governing permissions and
// limitations under the License.

```

[↑ Back to docs](new_expression_evaluator_ut_cpp_docs.md)

### `logger`

```
import third_party;
import :logger;
import :infinity_context;
```

[↑ Back to docs](new_expression_evaluator_ut_cpp_docs.md)

### `logical_type`

```
import global_resource_usage;
import logical_type;
import internal_types;
```

[↑ Back to docs](new_expression_evaluator_ut_cpp_docs.md)


## M

### `Make`

```
    // Column expression
    auto col_expr = ReferenceExpression::Make(DataType(LogicalType::kBigInt), "t1", "c1", std::string(), 0);
    // Value exp...
```

[↑ Back to docs](new_expression_evaluator_ut_cpp_docs.md)

### `MakeBigInt`

```
    // Value expression
    Value v = Value::MakeBigInt(1);
    auto value_expr = std::make_shared<ValueExpression>(v);
```

[↑ Back to docs](new_expression_evaluator_ut_cpp_docs.md)

### `make_shared`

```
    Value v = Value::MakeBigInt(1);
    auto value_expr = std::make_shared<ValueExpression>(v);

```

[↑ Back to docs](new_expression_evaluator_ut_cpp_docs.md)

### `make_unique`

```
TEST_F(ExpressionEvaluatorTest, add_bigint_constant_1) {
    auto config_ptr = std::make_unique<Config>();
    auto status = config_ptr->Init(nullptr,...
```

[↑ Back to docs](new_expression_evaluator_ut_cpp_docs.md)

### `may`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](new_expression_evaluator_ut_cpp_docs.md)

### `module`

```

module;

```

[↑ Back to docs](new_expression_evaluator_ut_cpp_docs.md)


## N

### `NewCatalog`

```
    EXPECT_TRUE(status.ok());
    auto catalog_ptr = std::make_unique<NewCatalog>(kv_store_ptr.get());
    RegisterAddFunction(catalog_ptr.get());
```

[↑ Back to docs](new_expression_evaluator_ut_cpp_docs.md)

### `namespace`

```

using namespace infinity;

```

[↑ Back to docs](new_expression_evaluator_ut_cpp_docs.md)

### `new_catalog`

```
import :infinity_context;
import :new_catalog;
import :scalar_function;
```

[↑ Back to docs](new_expression_evaluator_ut_cpp_docs.md)

### `new_expression_evaluator`

```

module infinity_core:ut.new_expression_evaluator;

```

[↑ Back to docs](new_expression_evaluator_ut_cpp_docs.md)

### `not`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](new_expression_evaluator_ut_cpp_docs.md)

### `nullptr`

```
    auto config_ptr = std::make_unique<Config>();
    auto status = config_ptr->Init(nullptr, nullptr);
    EXPECT_TRUE(status.ok());
```

[↑ Back to docs](new_expression_evaluator_ut_cpp_docs.md)


## O

### `obtain`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](new_expression_evaluator_ut_cpp_docs.md)

### `org`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](new_expression_evaluator_ut_cpp_docs.md)

### `output_column_vector`

```

        auto output_column_vector = ColumnVector::Make(std::make_shared<DataType>(func_expr->Type()));

```

[↑ Back to docs](new_expression_evaluator_ut_cpp_docs.md)


## P

### `permissions`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](new_expression_evaluator_ut_cpp_docs.md)

### `public`

```

class ExpressionEvaluatorTest : public BaseTest {};

```

[↑ Back to docs](new_expression_evaluator_ut_cpp_docs.md)


## R

### `ReferenceExpression`

```
    // Column expression
    auto col_expr = ReferenceExpression::Make(DataType(LogicalType::kBigInt), "t1", "c1", std::string(), 0);
    // Value exp...
```

[↑ Back to docs](new_expression_evaluator_ut_cpp_docs.md)

### `RegisterAddFunction`

```
    auto catalog_ptr = std::make_unique<NewCatalog>(kv_store_ptr.get());
    RegisterAddFunction(catalog_ptr.get());

```

[↑ Back to docs](new_expression_evaluator_ut_cpp_docs.md)

### `RegisterSubtractFunction`

```
    auto catalog_ptr = std::make_unique<NewCatalog>(kv_store_ptr.get());
    RegisterSubtractFunction(catalog_ptr.get());

```

[↑ Back to docs](new_expression_evaluator_ut_cpp_docs.md)

### `reference_expression`

```
import :value_expression;
import :reference_expression;
import :function_expression;
```

[↑ Back to docs](new_expression_evaluator_ut_cpp_docs.md)

### `required`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](new_expression_evaluator_ut_cpp_docs.md)

### `reserved`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](new_expression_evaluator_ut_cpp_docs.md)

### `result`

```

    // Initialize result column vector
    ColumnVector result(std::make_shared<DataType>(func.return_type()));
```

[↑ Back to docs](new_expression_evaluator_ut_cpp_docs.md)

### `return_type`

```
    // Initialize result column vector
    ColumnVector result(std::make_shared<DataType>(func.return_type()));
    result.Initialize();
```

[↑ Back to docs](new_expression_evaluator_ut_cpp_docs.md)

### `rights`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](new_expression_evaluator_ut_cpp_docs.md)

### `row_count`

```
        auto column_ptr = std::make_shared<ColumnVector>(data_type);
        size_t row_count = DEFAULT_VECTOR_SIZE;
        column_ptr->Initialize(Co...
```

[↑ Back to docs](new_expression_evaluator_ut_cpp_docs.md)

### `row_id`

```

        for (size_t row_id = 0; row_id < row_count; ++row_id) {
            Value value = output_column_vector->GetValueByIndex(row_id);
```

[↑ Back to docs](new_expression_evaluator_ut_cpp_docs.md)


## S

### `ScalarFunction`

```
    EXPECT_EQ(function_set->type_, FunctionType::kScalar);
    auto scalar_function_set = std::static_pointer_cast<ScalarFunctionSet>(function_set);

```

[↑ Back to docs](new_expression_evaluator_ut_cpp_docs.md)

### `ScalarFunctionSet`

```
    EXPECT_EQ(function_set->type_, FunctionType::kScalar);
    auto scalar_function_set = std::static_pointer_cast<ScalarFunctionSet>(function_set);

```

[↑ Back to docs](new_expression_evaluator_ut_cpp_docs.md)

### `See`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](new_expression_evaluator_ut_cpp_docs.md)

### `Size`

```
        // blocks_column[0] == output_column_vector
        EXPECT_EQ(output_column_vector->Size(), 0u);
    }
```

[↑ Back to docs](new_expression_evaluator_ut_cpp_docs.md)

### `scalar_function`

```
import :new_catalog;
import :scalar_function;
import :add;
```

[↑ Back to docs](new_expression_evaluator_ut_cpp_docs.md)

### `scalar_function_set`

```
import :function_set;
import :scalar_function_set;
import :function;
```

[↑ Back to docs](new_expression_evaluator_ut_cpp_docs.md)

### `shared_ptr`

```
    // Input expressions
    std::vector<std::shared_ptr<BaseExpression>> exprs;
    // Column expression
```

[↑ Back to docs](new_expression_evaluator_ut_cpp_docs.md)

### `size_t`

```
        auto column_ptr = std::make_shared<ColumnVector>(data_type);
        size_t row_count = DEFAULT_VECTOR_SIZE;
        column_ptr->Initialize(Co...
```

[↑ Back to docs](new_expression_evaluator_ut_cpp_docs.md)

### `software`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](new_expression_evaluator_ut_cpp_docs.md)

### `specific`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](new_expression_evaluator_ut_cpp_docs.md)

### `static_cast`

```
        for (size_t i = 0; i < row_count; ++i) {
            Value value = Value::MakeBigInt(static_cast<BigIntT>(i));
            column_ptr->AppendV...
```

[↑ Back to docs](new_expression_evaluator_ut_cpp_docs.md)

### `static_pointer_cast`

```
    EXPECT_EQ(function_set->type_, FunctionType::kScalar);
    auto scalar_function_set = std::static_pointer_cast<ScalarFunctionSet>(function_set);

```

[↑ Back to docs](new_expression_evaluator_ut_cpp_docs.md)

### `status`

```
import :config;
import :status;
import :kv_store;
```

[↑ Back to docs](new_expression_evaluator_ut_cpp_docs.md)

### `std`

```
TEST_F(ExpressionEvaluatorTest, add_bigint_constant_1) {
    auto config_ptr = std::make_unique<Config>();
    auto status = config_ptr->Init(nullptr,...
```

[↑ Back to docs](new_expression_evaluator_ut_cpp_docs.md)

### `string`

```

    std::string op = "+";
    auto function_set = NewCatalog::GetFunctionSetByName(catalog_ptr.get(), op);
```

[↑ Back to docs](new_expression_evaluator_ut_cpp_docs.md)

### `subtract`

```
import :add;
import :subtract;
import :function_set;
```

[↑ Back to docs](new_expression_evaluator_ut_cpp_docs.md)

### `subtract_constant_8192_bigint`

```

TEST_F(ExpressionEvaluatorTest, subtract_constant_8192_bigint) {
    auto config_ptr = std::make_unique<Config>();
```

[↑ Back to docs](new_expression_evaluator_ut_cpp_docs.md)


## T

### `TEST_F`

```

TEST_F(ExpressionEvaluatorTest, add_bigint_constant_1) {
    auto config_ptr = std::make_unique<Config>();
```

[↑ Back to docs](new_expression_evaluator_ut_cpp_docs.md)

### `ToString`

```
    ScalarFunction func = scalar_function_set->GetMostMatchFunction(exprs);
    EXPECT_STREQ("+(BigInt, BigInt)->BigInt", func.ToString().c_str());

```

[↑ Back to docs](new_expression_evaluator_ut_cpp_docs.md)

### `Type`

```
    auto function_set = NewCatalog::GetFunctionSetByName(catalog_ptr.get(), op);
    EXPECT_EQ(function_set->type_, FunctionType::kScalar);
    auto s...
```

[↑ Back to docs](new_expression_evaluator_ut_cpp_docs.md)

### `table_def`

```
import :data_table;
import :table_def;
import :data_block;
```

[↑ Back to docs](new_expression_evaluator_ut_cpp_docs.md)

### `the`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](new_expression_evaluator_ut_cpp_docs.md)

### `third_party`

```
import :infinity_exception;
import third_party;
import :logger;
```

[↑ Back to docs](new_expression_evaluator_ut_cpp_docs.md)

### `this`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](new_expression_evaluator_ut_cpp_docs.md)

### `type`

```
import global_resource_usage;
import logical_type;
import internal_types;
```

[↑ Back to docs](new_expression_evaluator_ut_cpp_docs.md)

### `type_`

```
    auto function_set = NewCatalog::GetFunctionSetByName(catalog_ptr.get(), op);
    EXPECT_EQ(function_set->type_, FunctionType::kScalar);
    auto s...
```

[↑ Back to docs](new_expression_evaluator_ut_cpp_docs.md)


## U

### `Unless`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](new_expression_evaluator_ut_cpp_docs.md)

### `u64`

```
            Value value = output_column_vector->GetValueByIndex(row_id);
            EXPECT_EQ(static_cast<u64>(value.value_.big_int), row_count - row...
```

[↑ Back to docs](new_expression_evaluator_ut_cpp_docs.md)

### `under`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](new_expression_evaluator_ut_cpp_docs.md)

### `unit_test`

```

#include "unit_test/gtest_expand.h"

```

[↑ Back to docs](new_expression_evaluator_ut_cpp_docs.md)

### `use`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](new_expression_evaluator_ut_cpp_docs.md)

### `using`

```

using namespace infinity;

```

[↑ Back to docs](new_expression_evaluator_ut_cpp_docs.md)


## V

### `Value`

```
    auto col_expr = ReferenceExpression::Make(DataType(LogicalType::kBigInt), "t1", "c1", std::string(), 0);
    // Value expression
    Value v = Val...
```

[↑ Back to docs](new_expression_evaluator_ut_cpp_docs.md)

### `ValueExpression`

```
    Value v = Value::MakeBigInt(1);
    auto value_expr = std::make_shared<ValueExpression>(v);

```

[↑ Back to docs](new_expression_evaluator_ut_cpp_docs.md)

### `Vector`

```
    // Initialize result column vector
    ColumnVector result(std::make_shared<DataType>(func.return_type()));
    result.Initialize();
```

[↑ Back to docs](new_expression_evaluator_ut_cpp_docs.md)

### `Version`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](new_expression_evaluator_ut_cpp_docs.md)

### `value`

```
import :base_expression;
import :value_expression;
import :reference_expression;
```

[↑ Back to docs](new_expression_evaluator_ut_cpp_docs.md)

### `value_`

```
import :base_expression;
import :value_expression;
import :reference_expression;
```

[↑ Back to docs](new_expression_evaluator_ut_cpp_docs.md)

### `value_expr`

```
import :base_expression;
import :value_expression;
import :reference_expression;
```

[↑ Back to docs](new_expression_evaluator_ut_cpp_docs.md)

### `value_expression`

```
import :base_expression;
import :value_expression;
import :reference_expression;
```

[↑ Back to docs](new_expression_evaluator_ut_cpp_docs.md)

### `vector`

```
import :function_expression;
import :column_vector;
import :expression_state;
```

[↑ Back to docs](new_expression_evaluator_ut_cpp_docs.md)


## W

### `WARRANTIES`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](new_expression_evaluator_ut_cpp_docs.md)

### `WITHOUT`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](new_expression_evaluator_ut_cpp_docs.md)

### `with`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](new_expression_evaluator_ut_cpp_docs.md)

### `writing`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](new_expression_evaluator_ut_cpp_docs.md)

### `www`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](new_expression_evaluator_ut_cpp_docs.md)


## Y

### `You`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](new_expression_evaluator_ut_cpp_docs.md)

### `you`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](new_expression_evaluator_ut_cpp_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
