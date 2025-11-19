# Keywords Index: avg_functions_ut.cpp

**Source:** `src/unit_test/function/aggregate/avg_functions_ut.cpp`
**Total Keywords:** 187

---


## A

### `ANY`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](avg_functions_ut_cpp_docs.md)

### `AVG`

```
        AggregateFunction func = aggregate_function_set->GetMostMatchFunction(col_expr_ptr);
        EXPECT_STREQ("AVG(TinyInt)->Double", func.ToStrin...
```

[↑ Back to docs](avg_functions_ut_cpp_docs.md)

### `AggregateFunction`

```
    EXPECT_EQ(function_set->type_, FunctionType::kAggregate);
    std::shared_ptr<AggregateFunctionSet> aggregate_function_set = std::static_pointer_c...
```

[↑ Back to docs](avg_functions_ut_cpp_docs.md)

### `AggregateFunctionSet`

```
    EXPECT_EQ(function_set->type_, FunctionType::kAggregate);
    std::shared_ptr<AggregateFunctionSet> aggregate_function_set = std::static_pointer_c...
```

[↑ Back to docs](avg_functions_ut_cpp_docs.md)

### `All`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](avg_functions_ut_cpp_docs.md)

### `Apache`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](avg_functions_ut_cpp_docs.md)

### `AppendValue`

```
            if (i % 2 == 0) {
                data_block.AppendValue(0, Value::MakeTinyInt(50));
                sum += 50;
```

[↑ Back to docs](avg_functions_ut_cpp_docs.md)

### `AvgFunctionTest`

```

class AvgFunctionTest : public BaseTest {};

```

[↑ Back to docs](avg_functions_ut_cpp_docs.md)

### `aggregate_function`

```
import :function_set;
import :aggregate_function_set;
import :aggregate_function;
```

[↑ Back to docs](avg_functions_ut_cpp_docs.md)

### `aggregate_function_set`

```
import :function_set;
import :aggregate_function_set;
import :aggregate_function;
```

[↑ Back to docs](avg_functions_ut_cpp_docs.md)

### `agreed`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](avg_functions_ut_cpp_docs.md)

### `and`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](avg_functions_ut_cpp_docs.md)

### `apache`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](avg_functions_ut_cpp_docs.md)

### `applicable`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](avg_functions_ut_cpp_docs.md)

### `auto`

```

        auto data_state = func.InitState();
        func.init_func_(data_state.get());
```

[↑ Back to docs](avg_functions_ut_cpp_docs.md)

### `avg`

```

module infinity_core:ut.avg_functions;

```

[↑ Back to docs](avg_functions_ut_cpp_docs.md)

### `avg_func`

```

module infinity_core:ut.avg_functions;

```

[↑ Back to docs](avg_functions_ut_cpp_docs.md)

### `avg_functions`

```

module infinity_core:ut.avg_functions;

```

[↑ Back to docs](avg_functions_ut_cpp_docs.md)


## B

### `BASIS`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](avg_functions_ut_cpp_docs.md)

### `BaseTest`

```

class AvgFunctionTest : public BaseTest {};

```

[↑ Back to docs](avg_functions_ut_cpp_docs.md)

### `BigInt`

```
    {
        std::shared_ptr<DataType> data_type = std::make_shared<DataType>(LogicalType::kBigInt);
        std::shared_ptr<ColumnExpression> col_ex...
```

[↑ Back to docs](avg_functions_ut_cpp_docs.md)

### `BigIntT`

```
        for (size_t i = 0; i < row_count; ++i) {
            data_block.AppendValue(0, Value::MakeBigInt(static_cast<BigIntT>(2 * i)));
            su...
```

[↑ Back to docs](avg_functions_ut_cpp_docs.md)

### `base_test`

```

import :ut.base_test;
import :infinity_exception;
```

[↑ Back to docs](avg_functions_ut_cpp_docs.md)

### `big_int`

```
            EXPECT_EQ(v.type_.type(), LogicalType::kBigInt);
            EXPECT_EQ(v.value_.big_int, static_cast<BigIntT>(2 * i));
        }
```

[↑ Back to docs](avg_functions_ut_cpp_docs.md)


## C

### `CONDITIONS`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](avg_functions_ut_cpp_docs.md)

### `CatalogDir`

```
    std::unique_ptr<KVStore> kv_store_ptr = std::make_unique<KVStore>();
    status = kv_store_ptr->Init(config_ptr->CatalogDir());
    EXPECT_TRUE(st...
```

[↑ Back to docs](avg_functions_ut_cpp_docs.md)

### `ColumnExpression`

```
        std::shared_ptr<DataType> data_type = std::make_shared<DataType>(LogicalType::kTinyInt);
        std::shared_ptr<ColumnExpression> col_expr_pt...
```

[↑ Back to docs](avg_functions_ut_cpp_docs.md)

### `Config`

```

    std::unique_ptr<Config> config_ptr = std::make_unique<Config>();
    Status status = config_ptr->Init(nullptr, nullptr);
```

[↑ Back to docs](avg_functions_ut_cpp_docs.md)

### `Copyright`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](avg_functions_ut_cpp_docs.md)

### `c_str`

```
        AggregateFunction func = aggregate_function_set->GetMostMatchFunction(col_expr_ptr);
        EXPECT_STREQ("AVG(TinyInt)->Double", func.ToStrin...
```

[↑ Back to docs](avg_functions_ut_cpp_docs.md)

### `cast`

```
    EXPECT_EQ(function_set->type_, FunctionType::kAggregate);
    std::shared_ptr<AggregateFunctionSet> aggregate_function_set = std::static_pointer_c...
```

[↑ Back to docs](avg_functions_ut_cpp_docs.md)

### `catalog_ptr`

```
    EXPECT_TRUE(status.ok());
    std::unique_ptr<NewCatalog> catalog_ptr = std::make_unique<NewCatalog>(kv_store_ptr.get());

```

[↑ Back to docs](avg_functions_ut_cpp_docs.md)

### `class`

```

class AvgFunctionTest : public BaseTest {};

```

[↑ Back to docs](avg_functions_ut_cpp_docs.md)

### `col_expr_ptr`

```
        std::shared_ptr<DataType> data_type = std::make_shared<DataType>(LogicalType::kTinyInt);
        std::shared_ptr<ColumnExpression> col_expr_pt...
```

[↑ Back to docs](avg_functions_ut_cpp_docs.md)

### `column_expression`

```
import :function;
import :column_expression;
import :value;
```

[↑ Back to docs](avg_functions_ut_cpp_docs.md)

### `column_types`

```

        std::vector<std::shared_ptr<DataType>> column_types;
        column_types.emplace_back(data_type);
```

[↑ Back to docs](avg_functions_ut_cpp_docs.md)

### `column_vectors`

```
        func.init_func_(data_state.get());
        func.update_func_(data_state.get(), data_block.column_vectors[0]);
        DoubleT result;
```

[↑ Back to docs](avg_functions_ut_cpp_docs.md)

### `compliance`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](avg_functions_ut_cpp_docs.md)

### `config`

```
import :data_block;
import :config;
import :status;
```

[↑ Back to docs](avg_functions_ut_cpp_docs.md)

### `config_ptr`

```

    std::unique_ptr<Config> config_ptr = std::make_unique<Config>();
    Status status = config_ptr->Init(nullptr, nullptr);
```

[↑ Back to docs](avg_functions_ut_cpp_docs.md)

### `copy`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](avg_functions_ut_cpp_docs.md)


## D

### `DEFAULT_VECTOR_SIZE`

```

        size_t row_count = DEFAULT_VECTOR_SIZE;

```

[↑ Back to docs](avg_functions_ut_cpp_docs.md)

### `DataBlock`

```

        DataBlock data_block;
        data_block.Init(column_types);
```

[↑ Back to docs](avg_functions_ut_cpp_docs.md)

### `DataType`

```
    {
        std::shared_ptr<DataType> data_type = std::make_shared<DataType>(LogicalType::kTinyInt);
        std::shared_ptr<ColumnExpression> col_e...
```

[↑ Back to docs](avg_functions_ut_cpp_docs.md)

### `Double`

```
        AggregateFunction func = aggregate_function_set->GetMostMatchFunction(col_expr_ptr);
        EXPECT_STREQ("AVG(TinyInt)->Double", func.ToStrin...
```

[↑ Back to docs](avg_functions_ut_cpp_docs.md)

### `DoubleT`

```
        func.update_func_(data_state.get(), data_block.column_vectors[0]);
        DoubleT result;
        result = *(DoubleT *)func.finalize_func_(da...
```

[↑ Back to docs](avg_functions_ut_cpp_docs.md)

### `data_block`

```
import :default_values;
import :data_block;
import :config;
```

[↑ Back to docs](avg_functions_ut_cpp_docs.md)

### `data_state`

```

        auto data_state = func.InitState();
        func.init_func_(data_state.get());
```

[↑ Back to docs](avg_functions_ut_cpp_docs.md)

### `data_type`

```
import logical_type;
import data_type;

```

[↑ Back to docs](avg_functions_ut_cpp_docs.md)

### `default_values`

```
import :value;
import :default_values;
import :data_block;
```

[↑ Back to docs](avg_functions_ut_cpp_docs.md)

### `distributed`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](avg_functions_ut_cpp_docs.md)

### `double`

```

        double sum = 0;
        for (size_t i = 0; i < row_count; ++i) {
```

[↑ Back to docs](avg_functions_ut_cpp_docs.md)


## E

### `EXPECT_EQ`

```
    std::shared_ptr<FunctionSet> function_set = NewCatalog::GetFunctionSetByName(catalog_ptr.get(), op);
    EXPECT_EQ(function_set->type_, FunctionTy...
```

[↑ Back to docs](avg_functions_ut_cpp_docs.md)

### `EXPECT_FLOAT_EQ`

```

        EXPECT_FLOAT_EQ(result, sum / row_count);
    }
```

[↑ Back to docs](avg_functions_ut_cpp_docs.md)

### `EXPECT_STREQ`

```
        AggregateFunction func = aggregate_function_set->GetMostMatchFunction(col_expr_ptr);
        EXPECT_STREQ("AVG(TinyInt)->Double", func.ToStrin...
```

[↑ Back to docs](avg_functions_ut_cpp_docs.md)

### `EXPECT_STRNE`

```
        // Need to recheck how to cast the type.
        EXPECT_STRNE("AVG(HugeInt)->Double", func.ToString().c_str());
    }
```

[↑ Back to docs](avg_functions_ut_cpp_docs.md)

### `EXPECT_THROW_WITHOUT_STACKTRACE`

```

        EXPECT_THROW_WITHOUT_STACKTRACE(aggregate_function_set->GetMostMatchFunction(col_expr_ptr), RecoverableException);
    }
```

[↑ Back to docs](avg_functions_ut_cpp_docs.md)

### `EXPECT_TRUE`

```
    Status status = config_ptr->Init(nullptr, nullptr);
    EXPECT_TRUE(status.ok());
    std::unique_ptr<KVStore> kv_store_ptr = std::make_unique<KVS...
```

[↑ Back to docs](avg_functions_ut_cpp_docs.md)

### `either`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](avg_functions_ut_cpp_docs.md)

### `else`

```
                sum += 50;
            } else {
                data_block.AppendValue(0, Value::MakeTinyInt(100));
```

[↑ Back to docs](avg_functions_ut_cpp_docs.md)

### `emplace_back`

```
        std::vector<std::shared_ptr<DataType>> column_types;
        column_types.emplace_back(data_type);

```

[↑ Back to docs](avg_functions_ut_cpp_docs.md)

### `except`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](avg_functions_ut_cpp_docs.md)

### `express`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](avg_functions_ut_cpp_docs.md)


## F

### `Finalize`

```
        }
        data_block.Finalize();

```

[↑ Back to docs](avg_functions_ut_cpp_docs.md)

### `Float`

```
    {
        std::shared_ptr<DataType> data_type = std::make_shared<DataType>(LogicalType::kFloat);
        std::shared_ptr<ColumnExpression> col_exp...
```

[↑ Back to docs](avg_functions_ut_cpp_docs.md)

### `FloatT`

```
        for (size_t i = 0; i < row_count; ++i) {
            data_block.AppendValue(0, Value::MakeFloat(static_cast<FloatT>(2 * i)));
            sum ...
```

[↑ Back to docs](avg_functions_ut_cpp_docs.md)

### `FunctionSet`

```
    std::string op = "avg";
    std::shared_ptr<FunctionSet> function_set = NewCatalog::GetFunctionSetByName(catalog_ptr.get(), op);
    EXPECT_EQ(fun...
```

[↑ Back to docs](avg_functions_ut_cpp_docs.md)

### `FunctionType`

```
    std::shared_ptr<FunctionSet> function_set = NewCatalog::GetFunctionSetByName(catalog_ptr.get(), op);
    EXPECT_EQ(function_set->type_, FunctionTy...
```

[↑ Back to docs](avg_functions_ut_cpp_docs.md)

### `file`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](avg_functions_ut_cpp_docs.md)

### `finalize_func_`

```
        DoubleT result;
        result = *(DoubleT *)func.finalize_func_(data_state.get());

```

[↑ Back to docs](avg_functions_ut_cpp_docs.md)

### `float32`

```
            EXPECT_EQ(v.type_.type(), LogicalType::kFloat);
            EXPECT_FLOAT_EQ(v.value_.float32, static_cast<FloatT>(2 * i));
        }
```

[↑ Back to docs](avg_functions_ut_cpp_docs.md)

### `float64`

```
            EXPECT_EQ(v.type_.type(), LogicalType::kDouble);
            EXPECT_FLOAT_EQ(v.value_.float64, static_cast<DoubleT>(2 * i));
        }
```

[↑ Back to docs](avg_functions_ut_cpp_docs.md)

### `for`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](avg_functions_ut_cpp_docs.md)

### `func`

```

module infinity_core:ut.avg_functions;

```

[↑ Back to docs](avg_functions_ut_cpp_docs.md)

### `function`

```

module infinity_core:ut.avg_functions;

```

[↑ Back to docs](avg_functions_ut_cpp_docs.md)

### `function_set`

```
import :avg;
import :function_set;
import :aggregate_function_set;
```

[↑ Back to docs](avg_functions_ut_cpp_docs.md)


## G

### `GetFunctionSetByName`

```
    std::string op = "avg";
    std::shared_ptr<FunctionSet> function_set = NewCatalog::GetFunctionSetByName(catalog_ptr.get(), op);
    EXPECT_EQ(fun...
```

[↑ Back to docs](avg_functions_ut_cpp_docs.md)

### `GetMostMatchFunction`

```

        AggregateFunction func = aggregate_function_set->GetMostMatchFunction(col_expr_ptr);
        EXPECT_STREQ("AVG(TinyInt)->Double", func.ToStri...
```

[↑ Back to docs](avg_functions_ut_cpp_docs.md)

### `GetValue`

```
        for (size_t i = 0; i < row_count; ++i) {
            Value v = data_block.GetValue(0, i);
            EXPECT_EQ(v.type_.type(), LogicalType::k...
```

[↑ Back to docs](avg_functions_ut_cpp_docs.md)

### `get`

```
    EXPECT_TRUE(status.ok());
    std::unique_ptr<NewCatalog> catalog_ptr = std::make_unique<NewCatalog>(kv_store_ptr.get());

```

[↑ Back to docs](avg_functions_ut_cpp_docs.md)

### `global_resource_usage`

```

import global_resource_usage;
import internal_types;
```

[↑ Back to docs](avg_functions_ut_cpp_docs.md)

### `governing`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](avg_functions_ut_cpp_docs.md)

### `gtest_expand`

```

#include "unit_test/gtest_expand.h"

```

[↑ Back to docs](avg_functions_ut_cpp_docs.md)


## H

### `HugeInt`

```
    {
        DataType data_type(LogicalType::kHugeInt);
        std::shared_ptr<ColumnExpression> col_expr_ptr = std::make_shared<ColumnExpression>(d...
```

[↑ Back to docs](avg_functions_ut_cpp_docs.md)

### `how`

```

        // Need to recheck how to cast the type.
        EXPECT_STRNE("AVG(HugeInt)->Double", func.ToString().c_str());
```

[↑ Back to docs](avg_functions_ut_cpp_docs.md)

### `https`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](avg_functions_ut_cpp_docs.md)


## I

### `Inc`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](avg_functions_ut_cpp_docs.md)

### `InfiniFlow`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](avg_functions_ut_cpp_docs.md)

### `Init`

```
    std::unique_ptr<Config> config_ptr = std::make_unique<Config>();
    Status status = config_ptr->Init(nullptr, nullptr);
    EXPECT_TRUE(status.ok...
```

[↑ Back to docs](avg_functions_ut_cpp_docs.md)

### `InitState`

```

        auto data_state = func.InitState();
        func.init_func_(data_state.get());
```

[↑ Back to docs](avg_functions_ut_cpp_docs.md)

### `Integer`

```
    {
        std::shared_ptr<DataType> data_type = std::make_shared<DataType>(LogicalType::kInteger);
        std::shared_ptr<ColumnExpression> col_e...
```

[↑ Back to docs](avg_functions_ut_cpp_docs.md)

### `IntegerT`

```
        for (size_t i = 0; i < row_count; ++i) {
            data_block.AppendValue(0, Value::MakeInt(static_cast<IntegerT>(2 * i)));
            sum ...
```

[↑ Back to docs](avg_functions_ut_cpp_docs.md)

### `implied`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](avg_functions_ut_cpp_docs.md)

### `import`

```

import :ut.base_test;
import :infinity_exception;
```

[↑ Back to docs](avg_functions_ut_cpp_docs.md)

### `include`

```

#include "unit_test/gtest_expand.h"

```

[↑ Back to docs](avg_functions_ut_cpp_docs.md)

### `infinity`

```

module infinity_core:ut.avg_functions;

```

[↑ Back to docs](avg_functions_ut_cpp_docs.md)

### `infinity_context`

```

import :infinity_context;
import :new_catalog;
```

[↑ Back to docs](avg_functions_ut_cpp_docs.md)

### `infinity_core`

```

module infinity_core:ut.avg_functions;

```

[↑ Back to docs](avg_functions_ut_cpp_docs.md)

### `infinity_exception`

```
import :ut.base_test;
import :infinity_exception;
import third_party;
```

[↑ Back to docs](avg_functions_ut_cpp_docs.md)

### `init_func_`

```
        auto data_state = func.InitState();
        func.init_func_(data_state.get());
        func.update_func_(data_state.get(), data_block.column_v...
```

[↑ Back to docs](avg_functions_ut_cpp_docs.md)

### `integer`

```
            EXPECT_EQ(v.type_.type(), LogicalType::kInteger);
            EXPECT_EQ(v.value_.integer, static_cast<IntegerT>(2 * i));
        }
```

[↑ Back to docs](avg_functions_ut_cpp_docs.md)

### `internal_types`

```
import global_resource_usage;
import internal_types;
import logical_type;
```

[↑ Back to docs](avg_functions_ut_cpp_docs.md)


## K

### `KIND`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](avg_functions_ut_cpp_docs.md)

### `KVStore`

```
    EXPECT_TRUE(status.ok());
    std::unique_ptr<KVStore> kv_store_ptr = std::make_unique<KVStore>();
    status = kv_store_ptr->Init(config_ptr->Cat...
```

[↑ Back to docs](avg_functions_ut_cpp_docs.md)

### `kv_store`

```
import :status;
import :kv_store;

```

[↑ Back to docs](avg_functions_ut_cpp_docs.md)

### `kv_store_ptr`

```
    EXPECT_TRUE(status.ok());
    std::unique_ptr<KVStore> kv_store_ptr = std::make_unique<KVStore>();
    status = kv_store_ptr->Init(config_ptr->Cat...
```

[↑ Back to docs](avg_functions_ut_cpp_docs.md)


## L

### `LICENSE`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](avg_functions_ut_cpp_docs.md)

### `License`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](avg_functions_ut_cpp_docs.md)

### `Licensed`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](avg_functions_ut_cpp_docs.md)

### `LogicalType`

```
    {
        std::shared_ptr<DataType> data_type = std::make_shared<DataType>(LogicalType::kTinyInt);
        std::shared_ptr<ColumnExpression> col_e...
```

[↑ Back to docs](avg_functions_ut_cpp_docs.md)

### `language`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](avg_functions_ut_cpp_docs.md)

### `law`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](avg_functions_ut_cpp_docs.md)

### `licenses`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](avg_functions_ut_cpp_docs.md)

### `limitations`

```
// See the License for the specific language governing permissions and
// limitations under the License.

```

[↑ Back to docs](avg_functions_ut_cpp_docs.md)

### `logger`

```
import third_party;
import :logger;

```

[↑ Back to docs](avg_functions_ut_cpp_docs.md)

### `logical_type`

```
import internal_types;
import logical_type;
import data_type;
```

[↑ Back to docs](avg_functions_ut_cpp_docs.md)


## M

### `MakeBigInt`

```
        for (size_t i = 0; i < row_count; ++i) {
            data_block.AppendValue(0, Value::MakeBigInt(static_cast<BigIntT>(2 * i)));
            su...
```

[↑ Back to docs](avg_functions_ut_cpp_docs.md)

### `MakeDouble`

```
        for (size_t i = 0; i < row_count; ++i) {
            data_block.AppendValue(0, Value::MakeDouble(static_cast<DoubleT>(2 * i)));
            su...
```

[↑ Back to docs](avg_functions_ut_cpp_docs.md)

### `MakeFloat`

```
        for (size_t i = 0; i < row_count; ++i) {
            data_block.AppendValue(0, Value::MakeFloat(static_cast<FloatT>(2 * i)));
            sum ...
```

[↑ Back to docs](avg_functions_ut_cpp_docs.md)

### `MakeInt`

```
        for (size_t i = 0; i < row_count; ++i) {
            data_block.AppendValue(0, Value::MakeInt(static_cast<IntegerT>(2 * i)));
            sum ...
```

[↑ Back to docs](avg_functions_ut_cpp_docs.md)

### `MakeSmallInt`

```
        for (size_t i = 0; i < row_count; ++i) {
            data_block.AppendValue(0, Value::MakeSmallInt(static_cast<SmallIntT>(i)));
            su...
```

[↑ Back to docs](avg_functions_ut_cpp_docs.md)

### `MakeTinyInt`

```
            if (i % 2 == 0) {
                data_block.AppendValue(0, Value::MakeTinyInt(50));
                sum += 50;
```

[↑ Back to docs](avg_functions_ut_cpp_docs.md)

### `make_shared`

```
    {
        std::shared_ptr<DataType> data_type = std::make_shared<DataType>(LogicalType::kTinyInt);
        std::shared_ptr<ColumnExpression> col_e...
```

[↑ Back to docs](avg_functions_ut_cpp_docs.md)

### `make_unique`

```

    std::unique_ptr<Config> config_ptr = std::make_unique<Config>();
    Status status = config_ptr->Init(nullptr, nullptr);
```

[↑ Back to docs](avg_functions_ut_cpp_docs.md)

### `may`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](avg_functions_ut_cpp_docs.md)

### `module`

```

module;

```

[↑ Back to docs](avg_functions_ut_cpp_docs.md)


## N

### `Need`

```

        // Need to recheck how to cast the type.
        EXPECT_STRNE("AVG(HugeInt)->Double", func.ToString().c_str());
```

[↑ Back to docs](avg_functions_ut_cpp_docs.md)

### `NewCatalog`

```
    EXPECT_TRUE(status.ok());
    std::unique_ptr<NewCatalog> catalog_ptr = std::make_unique<NewCatalog>(kv_store_ptr.get());

```

[↑ Back to docs](avg_functions_ut_cpp_docs.md)

### `namespace`

```

using namespace infinity;

```

[↑ Back to docs](avg_functions_ut_cpp_docs.md)

### `new_catalog`

```
import :infinity_context;
import :new_catalog;
import :avg;
```

[↑ Back to docs](avg_functions_ut_cpp_docs.md)

### `not`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](avg_functions_ut_cpp_docs.md)

### `nullptr`

```
    std::unique_ptr<Config> config_ptr = std::make_unique<Config>();
    Status status = config_ptr->Init(nullptr, nullptr);
    EXPECT_TRUE(status.ok...
```

[↑ Back to docs](avg_functions_ut_cpp_docs.md)


## O

### `obtain`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](avg_functions_ut_cpp_docs.md)

### `org`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](avg_functions_ut_cpp_docs.md)


## P

### `permissions`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](avg_functions_ut_cpp_docs.md)

### `public`

```

class AvgFunctionTest : public BaseTest {};

```

[↑ Back to docs](avg_functions_ut_cpp_docs.md)


## R

### `RecoverableException`

```

        EXPECT_THROW_WITHOUT_STACKTRACE(aggregate_function_set->GetMostMatchFunction(col_expr_ptr), RecoverableException);
    }
```

[↑ Back to docs](avg_functions_ut_cpp_docs.md)

### `RegisterAvgFunction`

```

    RegisterAvgFunction(catalog_ptr.get());

```

[↑ Back to docs](avg_functions_ut_cpp_docs.md)

### `recheck`

```

        // Need to recheck how to cast the type.
        EXPECT_STRNE("AVG(HugeInt)->Double", func.ToString().c_str());
```

[↑ Back to docs](avg_functions_ut_cpp_docs.md)

### `required`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](avg_functions_ut_cpp_docs.md)

### `reserved`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](avg_functions_ut_cpp_docs.md)

### `result`

```
        func.update_func_(data_state.get(), data_block.column_vectors[0]);
        DoubleT result;
        result = *(DoubleT *)func.finalize_func_(da...
```

[↑ Back to docs](avg_functions_ut_cpp_docs.md)

### `rights`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](avg_functions_ut_cpp_docs.md)

### `row_count`

```

        size_t row_count = DEFAULT_VECTOR_SIZE;

```

[↑ Back to docs](avg_functions_ut_cpp_docs.md)


## S

### `See`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](avg_functions_ut_cpp_docs.md)

### `SmallInt`

```
    {
        std::shared_ptr<DataType> data_type = std::make_shared<DataType>(LogicalType::kSmallInt);
        std::shared_ptr<ColumnExpression> col_...
```

[↑ Back to docs](avg_functions_ut_cpp_docs.md)

### `SmallIntT`

```
        for (size_t i = 0; i < row_count; ++i) {
            data_block.AppendValue(0, Value::MakeSmallInt(static_cast<SmallIntT>(i)));
            su...
```

[↑ Back to docs](avg_functions_ut_cpp_docs.md)

### `Status`

```
    std::unique_ptr<Config> config_ptr = std::make_unique<Config>();
    Status status = config_ptr->Init(nullptr, nullptr);
    EXPECT_TRUE(status.ok...
```

[↑ Back to docs](avg_functions_ut_cpp_docs.md)

### `shared_ptr`

```
    std::string op = "avg";
    std::shared_ptr<FunctionSet> function_set = NewCatalog::GetFunctionSetByName(catalog_ptr.get(), op);
    EXPECT_EQ(fun...
```

[↑ Back to docs](avg_functions_ut_cpp_docs.md)

### `size_t`

```

        size_t row_count = DEFAULT_VECTOR_SIZE;

```

[↑ Back to docs](avg_functions_ut_cpp_docs.md)

### `small_int`

```
            EXPECT_EQ(v.type_.type(), LogicalType::kSmallInt);
            EXPECT_EQ(v.value_.small_int, static_cast<SmallIntT>(i));
        }
```

[↑ Back to docs](avg_functions_ut_cpp_docs.md)

### `software`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](avg_functions_ut_cpp_docs.md)

### `specific`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](avg_functions_ut_cpp_docs.md)

### `static_cast`

```
            if (i % 2 == 0) {
                EXPECT_EQ(v.value_.tiny_int, static_cast<i8>(50));
            } else {
```

[↑ Back to docs](avg_functions_ut_cpp_docs.md)

### `static_pointer_cast`

```
    EXPECT_EQ(function_set->type_, FunctionType::kAggregate);
    std::shared_ptr<AggregateFunctionSet> aggregate_function_set = std::static_pointer_c...
```

[↑ Back to docs](avg_functions_ut_cpp_docs.md)

### `status`

```
import :config;
import :status;
import :kv_store;
```

[↑ Back to docs](avg_functions_ut_cpp_docs.md)

### `std`

```

    std::unique_ptr<Config> config_ptr = std::make_unique<Config>();
    Status status = config_ptr->Init(nullptr, nullptr);
```

[↑ Back to docs](avg_functions_ut_cpp_docs.md)

### `string`

```

    std::string op = "avg";
    std::shared_ptr<FunctionSet> function_set = NewCatalog::GetFunctionSetByName(catalog_ptr.get(), op);
```

[↑ Back to docs](avg_functions_ut_cpp_docs.md)

### `sum`

```

        double sum = 0;
        for (size_t i = 0; i < row_count; ++i) {
```

[↑ Back to docs](avg_functions_ut_cpp_docs.md)


## T

### `TEST_F`

```

TEST_F(AvgFunctionTest, avg_func) {
    using namespace infinity;
```

[↑ Back to docs](avg_functions_ut_cpp_docs.md)

### `TinyInt`

```
    {
        std::shared_ptr<DataType> data_type = std::make_shared<DataType>(LogicalType::kTinyInt);
        std::shared_ptr<ColumnExpression> col_e...
```

[↑ Back to docs](avg_functions_ut_cpp_docs.md)

### `ToString`

```
        AggregateFunction func = aggregate_function_set->GetMostMatchFunction(col_expr_ptr);
        EXPECT_STREQ("AVG(TinyInt)->Double", func.ToStrin...
```

[↑ Back to docs](avg_functions_ut_cpp_docs.md)

### `the`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](avg_functions_ut_cpp_docs.md)

### `third_party`

```
import :infinity_exception;
import third_party;
import :logger;
```

[↑ Back to docs](avg_functions_ut_cpp_docs.md)

### `this`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](avg_functions_ut_cpp_docs.md)

### `tiny_int`

```
            if (i % 2 == 0) {
                EXPECT_EQ(v.value_.tiny_int, static_cast<i8>(50));
            } else {
```

[↑ Back to docs](avg_functions_ut_cpp_docs.md)

### `type`

```
import global_resource_usage;
import internal_types;
import logical_type;
```

[↑ Back to docs](avg_functions_ut_cpp_docs.md)

### `type_`

```
    std::shared_ptr<FunctionSet> function_set = NewCatalog::GetFunctionSetByName(catalog_ptr.get(), op);
    EXPECT_EQ(function_set->type_, FunctionTy...
```

[↑ Back to docs](avg_functions_ut_cpp_docs.md)


## U

### `Unless`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](avg_functions_ut_cpp_docs.md)

### `under`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](avg_functions_ut_cpp_docs.md)

### `unique_ptr`

```

    std::unique_ptr<Config> config_ptr = std::make_unique<Config>();
    Status status = config_ptr->Init(nullptr, nullptr);
```

[↑ Back to docs](avg_functions_ut_cpp_docs.md)

### `unit_test`

```

#include "unit_test/gtest_expand.h"

```

[↑ Back to docs](avg_functions_ut_cpp_docs.md)

### `update_func_`

```
        func.init_func_(data_state.get());
        func.update_func_(data_state.get(), data_block.column_vectors[0]);
        DoubleT result;
```

[↑ Back to docs](avg_functions_ut_cpp_docs.md)

### `use`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](avg_functions_ut_cpp_docs.md)

### `using`

```

using namespace infinity;

```

[↑ Back to docs](avg_functions_ut_cpp_docs.md)


## V

### `Value`

```
            if (i % 2 == 0) {
                data_block.AppendValue(0, Value::MakeTinyInt(50));
                sum += 50;
```

[↑ Back to docs](avg_functions_ut_cpp_docs.md)

### `Version`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](avg_functions_ut_cpp_docs.md)

### `value`

```
import :column_expression;
import :value;
import :default_values;
```

[↑ Back to docs](avg_functions_ut_cpp_docs.md)

### `value_`

```
            if (i % 2 == 0) {
                EXPECT_EQ(v.value_.tiny_int, static_cast<i8>(50));
            } else {
```

[↑ Back to docs](avg_functions_ut_cpp_docs.md)

### `vector`

```

        std::vector<std::shared_ptr<DataType>> column_types;
        column_types.emplace_back(data_type);
```

[↑ Back to docs](avg_functions_ut_cpp_docs.md)


## W

### `WARRANTIES`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](avg_functions_ut_cpp_docs.md)

### `WITHOUT`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](avg_functions_ut_cpp_docs.md)

### `with`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](avg_functions_ut_cpp_docs.md)

### `writing`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](avg_functions_ut_cpp_docs.md)

### `www`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](avg_functions_ut_cpp_docs.md)


## Y

### `You`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](avg_functions_ut_cpp_docs.md)

### `you`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](avg_functions_ut_cpp_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
