# Keywords Index: first_functions_ut_nimpl.cpp

**Source:** `src/unit_test/function/aggregate/first_functions_ut_nimpl.cpp`
**Total Keywords:** 231

---


## A

### `ANY`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](first_functions_ut_nimpl_cpp_docs.md)

### `AggregateFunction`

```
    EXPECT_EQ(function_set->type_, FunctionType::kAggregate);
    std::shared_ptr<AggregateFunctionSet> aggregate_function_set = std::static_pointer_c...
```

[↑ Back to docs](first_functions_ut_nimpl_cpp_docs.md)

### `AggregateFunctionSet`

```
    EXPECT_EQ(function_set->type_, FunctionType::kAggregate);
    std::shared_ptr<AggregateFunctionSet> aggregate_function_set = std::static_pointer_c...
```

[↑ Back to docs](first_functions_ut_nimpl_cpp_docs.md)

### `All`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](first_functions_ut_nimpl_cpp_docs.md)

### `Apache`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](first_functions_ut_nimpl_cpp_docs.md)

### `AppendValue`

```
        for (size_t i = 0; i < row_count; ++i) {
            data_block.AppendValue(0, Value::MakeBool(i % 2 == 0));
        }
```

[↑ Back to docs](first_functions_ut_nimpl_cpp_docs.md)

### `aggregate_function`

```
import :function_set;
import :aggregate_function_set;
import :aggregate_function;
```

[↑ Back to docs](first_functions_ut_nimpl_cpp_docs.md)

### `aggregate_function_set`

```
import :function_set;
import :aggregate_function_set;
import :aggregate_function;
```

[↑ Back to docs](first_functions_ut_nimpl_cpp_docs.md)

### `agreed`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](first_functions_ut_nimpl_cpp_docs.md)

### `and`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](first_functions_ut_nimpl_cpp_docs.md)

### `apache`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](first_functions_ut_nimpl_cpp_docs.md)

### `applicable`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](first_functions_ut_nimpl_cpp_docs.md)


## B

### `BASIS`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](first_functions_ut_nimpl_cpp_docs.md)

### `BaseTestParamStr`

```
using namespace infinity;
class FirstFunctionTest : public BaseTestParamStr {};

```

[↑ Back to docs](first_functions_ut_nimpl_cpp_docs.md)

### `BigInt`

```
    {
        std::shared_ptr<DataType> data_type = std::make_shared<DataType>(LogicalType::kBigInt);
        std::shared_ptr<ColumnExpression> col_ex...
```

[↑ Back to docs](first_functions_ut_nimpl_cpp_docs.md)

### `BigIntT`

```
        for (size_t i = 0; i < row_count; ++i) {
            data_block.AppendValue(0, Value::MakeBigInt(static_cast<BigIntT>(i)));
        }
```

[↑ Back to docs](first_functions_ut_nimpl_cpp_docs.md)

### `Boolean`

```
    {
        std::shared_ptr<DataType> data_type = std::make_shared<DataType>(LogicalType::kBoolean);
        std::shared_ptr<ColumnExpression> col_e...
```

[↑ Back to docs](first_functions_ut_nimpl_cpp_docs.md)

### `BooleanT`

```
        func.update_func_(func.GetState(), data_block.column_vectors[0]);
        BooleanT result;
        result = *(BooleanT *)func.finalize_func_(f...
```

[↑ Back to docs](first_functions_ut_nimpl_cpp_docs.md)

### `Box`

```
    {
        std::shared_ptr<DataType> data_type = std::make_shared<DataType>(LogicalType::kBox);
        std::shared_ptr<ColumnExpression> col_expr_...
```

[↑ Back to docs](first_functions_ut_nimpl_cpp_docs.md)

### `BoxT`

```
            PointT p2(static_cast<f64>(i + 1), static_cast<f64>(i + 1));
            data_block.AppendValue(0, Value::MakeBox(BoxT(p1, p2)));
        ...
```

[↑ Back to docs](first_functions_ut_nimpl_cpp_docs.md)

### `base_test`

```

import :ut.base_test;
import :infinity_exception;
```

[↑ Back to docs](first_functions_ut_nimpl_cpp_docs.md)


## C

### `CONDITIONS`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](first_functions_ut_nimpl_cpp_docs.md)

### `CatalogDir`

```
    std::unique_ptr<KVStore> kv_store_ptr = std::make_unique<KVStore>();
    status = kv_store_ptr->Init(config_ptr->CatalogDir());
    EXPECT_TRUE(st...
```

[↑ Back to docs](first_functions_ut_nimpl_cpp_docs.md)

### `Circle`

```
    {
        std::shared_ptr<DataType> data_type = std::make_shared<DataType>(LogicalType::kCircle);
        std::shared_ptr<ColumnExpression> col_ex...
```

[↑ Back to docs](first_functions_ut_nimpl_cpp_docs.md)

### `CircleT`

```
            f64 d1 = static_cast<f64>(i);
            data_block.AppendValue(0, Value::MakeCircle(CircleT(p1, d1)));
        }
```

[↑ Back to docs](first_functions_ut_nimpl_cpp_docs.md)

### `ColumnExpression`

```
        std::shared_ptr<DataType> data_type = std::make_shared<DataType>(LogicalType::kBoolean);
        std::shared_ptr<ColumnExpression> col_expr_pt...
```

[↑ Back to docs](first_functions_ut_nimpl_cpp_docs.md)

### `Config`

```

    std::unique_ptr<Config> config_ptr = std::make_unique<Config>();
    Status status = config_ptr->Init(nullptr, nullptr);
```

[↑ Back to docs](first_functions_ut_nimpl_cpp_docs.md)

### `Copyright`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](first_functions_ut_nimpl_cpp_docs.md)

### `c_str`

```
        AggregateFunction func = aggregate_function_set->GetMostMatchFunction(col_expr_ptr);
        EXPECT_STREQ("FIRST(Boolean)->Boolean", func.ToSt...
```

[↑ Back to docs](first_functions_ut_nimpl_cpp_docs.md)

### `catalog_ptr`

```
    EXPECT_TRUE(status.ok());
    std::unique_ptr<NewCatalog> catalog_ptr = std::make_unique<NewCatalog>(kv_store_ptr.get());

```

[↑ Back to docs](first_functions_ut_nimpl_cpp_docs.md)

### `center`

```

        EXPECT_FLOAT_EQ(result.center.x, 0);
        EXPECT_FLOAT_EQ(result.center.y, 0);
```

[↑ Back to docs](first_functions_ut_nimpl_cpp_docs.md)

### `class`

```
using namespace infinity;
class FirstFunctionTest : public BaseTestParamStr {};

```

[↑ Back to docs](first_functions_ut_nimpl_cpp_docs.md)

### `col_expr_ptr`

```
        std::shared_ptr<DataType> data_type = std::make_shared<DataType>(LogicalType::kBoolean);
        std::shared_ptr<ColumnExpression> col_expr_pt...
```

[↑ Back to docs](first_functions_ut_nimpl_cpp_docs.md)

### `column_expression`

```
import :function;
import :column_expression;
import :value;
```

[↑ Back to docs](first_functions_ut_nimpl_cpp_docs.md)

### `column_types`

```

        Vector<std::shared_ptr<DataType>> column_types;
        column_types.emplace_back(data_type);
```

[↑ Back to docs](first_functions_ut_nimpl_cpp_docs.md)

### `column_vectors`

```
        func.init_func_(func.GetState());
        func.update_func_(func.GetState(), data_block.column_vectors[0]);
        BooleanT result;
```

[↑ Back to docs](first_functions_ut_nimpl_cpp_docs.md)

### `compliance`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](first_functions_ut_nimpl_cpp_docs.md)

### `config`

```
import :data_block;
import :config;
import :status;
```

[↑ Back to docs](first_functions_ut_nimpl_cpp_docs.md)

### `config_ptr`

```

    std::unique_ptr<Config> config_ptr = std::make_unique<Config>();
    Status status = config_ptr->Init(nullptr, nullptr);
```

[↑ Back to docs](first_functions_ut_nimpl_cpp_docs.md)

### `copy`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](first_functions_ut_nimpl_cpp_docs.md)


## D

### `DEFAULT_VECTOR_SIZE`

```

        size_t row_count = DEFAULT_VECTOR_SIZE;

```

[↑ Back to docs](first_functions_ut_nimpl_cpp_docs.md)

### `DataBlock`

```

        DataBlock data_block;
        data_block.Init(column_types);
```

[↑ Back to docs](first_functions_ut_nimpl_cpp_docs.md)

### `DataType`

```
    {
        std::shared_ptr<DataType> data_type = std::make_shared<DataType>(LogicalType::kBoolean);
        std::shared_ptr<ColumnExpression> col_e...
```

[↑ Back to docs](first_functions_ut_nimpl_cpp_docs.md)

### `Date`

```
    {
        std::shared_ptr<DataType> data_type = std::make_shared<DataType>(LogicalType::kDate);
        std::shared_ptr<ColumnExpression> col_expr...
```

[↑ Back to docs](first_functions_ut_nimpl_cpp_docs.md)

### `DateT`

```
        for (size_t i = 0; i < row_count; ++i) {
            data_block.AppendValue(0, Value::MakeDate(static_cast<DateT>(2 * i)));
        }
```

[↑ Back to docs](first_functions_ut_nimpl_cpp_docs.md)

### `DateTime`

```
    {
        std::shared_ptr<DataType> data_type = std::make_shared<DataType>(LogicalType::kDateTime);
        std::shared_ptr<ColumnExpression> col_...
```

[↑ Back to docs](first_functions_ut_nimpl_cpp_docs.md)

### `DateTimeT`

```
        for (size_t i = 0; i < row_count; ++i) {
            data_block.AppendValue(0, Value::MakeDateTime(DateTimeT(i, i)));
        }
```

[↑ Back to docs](first_functions_ut_nimpl_cpp_docs.md)

### `Double`

```
    {
        std::shared_ptr<DataType> data_type = std::make_shared<DataType>(LogicalType::kDouble);
        std::shared_ptr<ColumnExpression> col_ex...
```

[↑ Back to docs](first_functions_ut_nimpl_cpp_docs.md)

### `DoubleT`

```
        for (size_t i = 0; i < row_count; ++i) {
            data_block.AppendValue(0, Value::MakeDouble(static_cast<DoubleT>(2 * i)));
        }
```

[↑ Back to docs](first_functions_ut_nimpl_cpp_docs.md)

### `data_block`

```
import :default_values;
import :data_block;
import :config;
```

[↑ Back to docs](first_functions_ut_nimpl_cpp_docs.md)

### `data_type`

```
    {
        std::shared_ptr<DataType> data_type = std::make_shared<DataType>(LogicalType::kBoolean);
        std::shared_ptr<ColumnExpression> col_e...
```

[↑ Back to docs](first_functions_ut_nimpl_cpp_docs.md)

### `date`

```
        func.init_func_(func.GetState());
        func.update_func_(func.GetState(), data_block.column_vectors[0]);
        BooleanT result;
```

[↑ Back to docs](first_functions_ut_nimpl_cpp_docs.md)

### `default_values`

```
import :value;
import :default_values;
import :data_block;
```

[↑ Back to docs](first_functions_ut_nimpl_cpp_docs.md)

### `distributed`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](first_functions_ut_nimpl_cpp_docs.md)


## E

### `EXPECT_EQ`

```
    std::shared_ptr<FunctionSet> function_set = NewCatalog::GetFunctionSetByName(catalog_ptr.get(), op);
    EXPECT_EQ(function_set->type_, FunctionTy...
```

[↑ Back to docs](first_functions_ut_nimpl_cpp_docs.md)

### `EXPECT_FLOAT_EQ`

```

        EXPECT_FLOAT_EQ(result, 0);
    }
```

[↑ Back to docs](first_functions_ut_nimpl_cpp_docs.md)

### `EXPECT_STREQ`

```
        AggregateFunction func = aggregate_function_set->GetMostMatchFunction(col_expr_ptr);
        EXPECT_STREQ("FIRST(Boolean)->Boolean", func.ToSt...
```

[↑ Back to docs](first_functions_ut_nimpl_cpp_docs.md)

### `EXPECT_TRUE`

```
    Status status = config_ptr->Init(nullptr, nullptr);
    EXPECT_TRUE(status.ok());
    std::unique_ptr<KVStore> kv_store_ptr = std::make_unique<KVS...
```

[↑ Back to docs](first_functions_ut_nimpl_cpp_docs.md)

### `either`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](first_functions_ut_nimpl_cpp_docs.md)

### `emplace_back`

```
        Vector<std::shared_ptr<DataType>> column_types;
        column_types.emplace_back(data_type);

```

[↑ Back to docs](first_functions_ut_nimpl_cpp_docs.md)

### `endif`

```
}
#endif

```

[↑ Back to docs](first_functions_ut_nimpl_cpp_docs.md)

### `except`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](first_functions_ut_nimpl_cpp_docs.md)

### `express`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](first_functions_ut_nimpl_cpp_docs.md)


## F

### `FIRST`

```
        AggregateFunction func = aggregate_function_set->GetMostMatchFunction(col_expr_ptr);
        EXPECT_STREQ("FIRST(Boolean)->Boolean", func.ToSt...
```

[↑ Back to docs](first_functions_ut_nimpl_cpp_docs.md)

### `Finalize`

```
        }
        data_block.Finalize();

```

[↑ Back to docs](first_functions_ut_nimpl_cpp_docs.md)

### `FirstFunctionTest`

```
using namespace infinity;
class FirstFunctionTest : public BaseTestParamStr {};

```

[↑ Back to docs](first_functions_ut_nimpl_cpp_docs.md)

### `Float`

```
    {
        std::shared_ptr<DataType> data_type = std::make_shared<DataType>(LogicalType::kFloat);
        std::shared_ptr<ColumnExpression> col_exp...
```

[↑ Back to docs](first_functions_ut_nimpl_cpp_docs.md)

### `FloatT`

```
        for (size_t i = 0; i < row_count; ++i) {
            data_block.AppendValue(0, Value::MakeFloat(static_cast<FloatT>(2 * i)));
        }
```

[↑ Back to docs](first_functions_ut_nimpl_cpp_docs.md)

### `FunctionSet`

```
    String op = "first";
    std::shared_ptr<FunctionSet> function_set = NewCatalog::GetFunctionSetByName(catalog_ptr.get(), op);
    EXPECT_EQ(functi...
```

[↑ Back to docs](first_functions_ut_nimpl_cpp_docs.md)

### `FunctionType`

```
    std::shared_ptr<FunctionSet> function_set = NewCatalog::GetFunctionSetByName(catalog_ptr.get(), op);
    EXPECT_EQ(function_set->type_, FunctionTy...
```

[↑ Back to docs](first_functions_ut_nimpl_cpp_docs.md)

### `f64`

```
        for (size_t i = 0; i < row_count; ++i) {
            PointT p1(static_cast<f64>(i), static_cast<f64>(i));
            PointT p2(static_cast<f6...
```

[↑ Back to docs](first_functions_ut_nimpl_cpp_docs.md)

### `file`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](first_functions_ut_nimpl_cpp_docs.md)

### `finalize_func_`

```
        BooleanT result;
        result = *(BooleanT *)func.finalize_func_(func.GetState());

```

[↑ Back to docs](first_functions_ut_nimpl_cpp_docs.md)

### `first`

```
import :infinity_context;
import :first;
import :function_set;
```

[↑ Back to docs](first_functions_ut_nimpl_cpp_docs.md)

### `first_func`

```

TEST_F(FirstFunctionTest, first_func) {
    using namespace infinity;
```

[↑ Back to docs](first_functions_ut_nimpl_cpp_docs.md)

### `fisrt_functions`

```

module infinity_core:ut.fisrt_functions;

```

[↑ Back to docs](first_functions_ut_nimpl_cpp_docs.md)

### `float`

```
        for (size_t i = 0; i < row_count; ++i) {
            data_block.AppendValue(0, Value::MakePoint(PointT(static_cast<float>(i), static_cast<floa...
```

[↑ Back to docs](first_functions_ut_nimpl_cpp_docs.md)

### `for`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](first_functions_ut_nimpl_cpp_docs.md)

### `func`

```

module infinity_core:ut.fisrt_functions;

```

[↑ Back to docs](first_functions_ut_nimpl_cpp_docs.md)

### `function`

```

module infinity_core:ut.fisrt_functions;

```

[↑ Back to docs](first_functions_ut_nimpl_cpp_docs.md)

### `function_set`

```
import :first;
import :function_set;
import :aggregate_function_set;
```

[↑ Back to docs](first_functions_ut_nimpl_cpp_docs.md)


## G

### `GetDataPtr`

```

        EXPECT_STREQ(result.GetDataPtr(), "hello0");
    }
```

[↑ Back to docs](first_functions_ut_nimpl_cpp_docs.md)

### `GetFunctionSetByName`

```
    String op = "first";
    std::shared_ptr<FunctionSet> function_set = NewCatalog::GetFunctionSetByName(catalog_ptr.get(), op);
    EXPECT_EQ(functi...
```

[↑ Back to docs](first_functions_ut_nimpl_cpp_docs.md)

### `GetMostMatchFunction`

```

        AggregateFunction func = aggregate_function_set->GetMostMatchFunction(col_expr_ptr);
        EXPECT_STREQ("FIRST(Boolean)->Boolean", func.ToS...
```

[↑ Back to docs](first_functions_ut_nimpl_cpp_docs.md)

### `GetState`

```

        func.init_func_(func.GetState());
        func.update_func_(func.GetState(), data_block.column_vectors[0]);
```

[↑ Back to docs](first_functions_ut_nimpl_cpp_docs.md)

### `get`

```
    EXPECT_TRUE(status.ok());
    std::unique_ptr<NewCatalog> catalog_ptr = std::make_unique<NewCatalog>(kv_store_ptr.get());

```

[↑ Back to docs](first_functions_ut_nimpl_cpp_docs.md)

### `global_resource_usage`

```

import global_resource_usage;
import internal_types;
```

[↑ Back to docs](first_functions_ut_nimpl_cpp_docs.md)

### `governing`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](first_functions_ut_nimpl_cpp_docs.md)

### `gtest_expand`

```

#include "unit_test/gtest_expand.h"

```

[↑ Back to docs](first_functions_ut_nimpl_cpp_docs.md)


## H

### `HugeInt`

```
    {
        std::shared_ptr<DataType> data_type = std::make_shared<DataType>(LogicalType::kHugeInt);
        std::shared_ptr<ColumnExpression> col_e...
```

[↑ Back to docs](first_functions_ut_nimpl_cpp_docs.md)

### `HugeIntT`

```
        for (size_t i = 0; i < row_count; ++i) {
            data_block.AppendValue(0, Value::MakeHugeInt(HugeIntT(i, i)));
        }
```

[↑ Back to docs](first_functions_ut_nimpl_cpp_docs.md)

### `hello`

```
        for (size_t idx = 0; idx < row_count; ++idx) {
            String s = "hello" + std::to_string(idx);
            VarcharT varchar_value;
```

[↑ Back to docs](first_functions_ut_nimpl_cpp_docs.md)

### `hello0`

```

        EXPECT_STREQ(result.GetDataPtr(), "hello0");
    }
```

[↑ Back to docs](first_functions_ut_nimpl_cpp_docs.md)

### `https`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](first_functions_ut_nimpl_cpp_docs.md)


## I

### `INSTANTIATE_TEST_SUITE_P`

```

INSTANTIATE_TEST_SUITE_P(TestWithDifferentParams,
                         FirstFunctionTest,
```

[↑ Back to docs](first_functions_ut_nimpl_cpp_docs.md)

### `Inc`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](first_functions_ut_nimpl_cpp_docs.md)

### `InfiniFlow`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](first_functions_ut_nimpl_cpp_docs.md)

### `Init`

```
    std::unique_ptr<Config> config_ptr = std::make_unique<Config>();
    Status status = config_ptr->Init(nullptr, nullptr);
    EXPECT_TRUE(status.ok...
```

[↑ Back to docs](first_functions_ut_nimpl_cpp_docs.md)

### `InitAsValue`

```
            VarcharT varchar_value;
            varchar_value.InitAsValue(s);
            Value v = Value::MakeVarchar(varchar_value);
```

[↑ Back to docs](first_functions_ut_nimpl_cpp_docs.md)

### `Integer`

```
    {
        std::shared_ptr<DataType> data_type = std::make_shared<DataType>(LogicalType::kInteger);
        std::shared_ptr<ColumnExpression> col_e...
```

[↑ Back to docs](first_functions_ut_nimpl_cpp_docs.md)

### `IntegerT`

```
        for (size_t i = 0; i < row_count; ++i) {
            data_block.AppendValue(0, Value::MakeInt(static_cast<IntegerT>(i)));
        }
```

[↑ Back to docs](first_functions_ut_nimpl_cpp_docs.md)

### `Interval`

```
    {
        std::shared_ptr<DataType> data_type = std::make_shared<DataType>(LogicalType::kInterval);
        std::shared_ptr<ColumnExpression> col_...
```

[↑ Back to docs](first_functions_ut_nimpl_cpp_docs.md)

### `IntervalT`

```
        for (size_t i = 0; i < row_count; ++i) {
            IntervalT interval(i);
            interval.unit = TimeUnit::kDay;
```

[↑ Back to docs](first_functions_ut_nimpl_cpp_docs.md)

### `idx`

```

        for (size_t idx = 0; idx < row_count; ++idx) {
            String s = "hello" + std::to_string(idx);
```

[↑ Back to docs](first_functions_ut_nimpl_cpp_docs.md)

### `implied`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](first_functions_ut_nimpl_cpp_docs.md)

### `import`

```

import :ut.base_test;
import :infinity_exception;
```

[↑ Back to docs](first_functions_ut_nimpl_cpp_docs.md)

### `include`

```

#include "unit_test/gtest_expand.h"

```

[↑ Back to docs](first_functions_ut_nimpl_cpp_docs.md)

### `infinity`

```

module infinity_core:ut.fisrt_functions;

```

[↑ Back to docs](first_functions_ut_nimpl_cpp_docs.md)

### `infinity_context`

```

import :infinity_context;
import :first;
```

[↑ Back to docs](first_functions_ut_nimpl_cpp_docs.md)

### `infinity_core`

```

module infinity_core:ut.fisrt_functions;

```

[↑ Back to docs](first_functions_ut_nimpl_cpp_docs.md)

### `infinity_exception`

```
import :ut.base_test;
import :infinity_exception;
import third_party;
```

[↑ Back to docs](first_functions_ut_nimpl_cpp_docs.md)

### `init_func_`

```

        func.init_func_(func.GetState());
        func.update_func_(func.GetState(), data_block.column_vectors[0]);
```

[↑ Back to docs](first_functions_ut_nimpl_cpp_docs.md)

### `internal_types`

```
import global_resource_usage;
import internal_types;
import logical_type;
```

[↑ Back to docs](first_functions_ut_nimpl_cpp_docs.md)

### `interval`

```
        for (size_t i = 0; i < row_count; ++i) {
            IntervalT interval(i);
            interval.unit = TimeUnit::kDay;
```

[↑ Back to docs](first_functions_ut_nimpl_cpp_docs.md)


## K

### `KIND`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](first_functions_ut_nimpl_cpp_docs.md)

### `KVStore`

```
    EXPECT_TRUE(status.ok());
    std::unique_ptr<KVStore> kv_store_ptr = std::make_unique<KVStore>();
    status = kv_store_ptr->Init(config_ptr->Cat...
```

[↑ Back to docs](first_functions_ut_nimpl_cpp_docs.md)

### `kv_store`

```
import :status;
import :kv_store;

```

[↑ Back to docs](first_functions_ut_nimpl_cpp_docs.md)

### `kv_store_ptr`

```
    EXPECT_TRUE(status.ok());
    std::unique_ptr<KVStore> kv_store_ptr = std::make_unique<KVStore>();
    status = kv_store_ptr->Init(config_ptr->Cat...
```

[↑ Back to docs](first_functions_ut_nimpl_cpp_docs.md)


## L

### `LICENSE`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](first_functions_ut_nimpl_cpp_docs.md)

### `License`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](first_functions_ut_nimpl_cpp_docs.md)

### `Licensed`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](first_functions_ut_nimpl_cpp_docs.md)

### `Line`

```
    {
        std::shared_ptr<DataType> data_type = std::make_shared<DataType>(LogicalType::kLine);
        std::shared_ptr<ColumnExpression> col_expr...
```

[↑ Back to docs](first_functions_ut_nimpl_cpp_docs.md)

### `LineSegT`

```
            PointT p2(static_cast<f64>(i + 1), static_cast<f64>(i + 1));
            data_block.AppendValue(0, Value::MakeLineSegment(LineSegT(p1, p2)...
```

[↑ Back to docs](first_functions_ut_nimpl_cpp_docs.md)

### `LineSegment`

```
        AggregateFunction func = aggregate_function_set->GetMostMatchFunction(col_expr_ptr);
        EXPECT_STREQ("FIRST(LineSegment)->LineSegment", f...
```

[↑ Back to docs](first_functions_ut_nimpl_cpp_docs.md)

### `LineT`

```
        for (size_t i = 0; i < row_count; ++i) {
            data_block.AppendValue(0, Value::MakeLine(LineT(static_cast<float>(i), static_cast<float>...
```

[↑ Back to docs](first_functions_ut_nimpl_cpp_docs.md)

### `LogicalType`

```
    {
        std::shared_ptr<DataType> data_type = std::make_shared<DataType>(LogicalType::kBoolean);
        std::shared_ptr<ColumnExpression> col_e...
```

[↑ Back to docs](first_functions_ut_nimpl_cpp_docs.md)

### `language`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](first_functions_ut_nimpl_cpp_docs.md)

### `law`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](first_functions_ut_nimpl_cpp_docs.md)

### `licenses`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](first_functions_ut_nimpl_cpp_docs.md)

### `limitations`

```
// See the License for the specific language governing permissions and
// limitations under the License.

```

[↑ Back to docs](first_functions_ut_nimpl_cpp_docs.md)

### `logger`

```
import third_party;
import :logger;

```

[↑ Back to docs](first_functions_ut_nimpl_cpp_docs.md)

### `logical_type`

```
import internal_types;
import logical_type;

```

[↑ Back to docs](first_functions_ut_nimpl_cpp_docs.md)

### `lower`

```

        EXPECT_EQ(result.lower, 0);
        EXPECT_EQ(result.upper, 0);
```

[↑ Back to docs](first_functions_ut_nimpl_cpp_docs.md)


## M

### `MakeBigInt`

```
        for (size_t i = 0; i < row_count; ++i) {
            data_block.AppendValue(0, Value::MakeBigInt(static_cast<BigIntT>(i)));
        }
```

[↑ Back to docs](first_functions_ut_nimpl_cpp_docs.md)

### `MakeBool`

```
        for (size_t i = 0; i < row_count; ++i) {
            data_block.AppendValue(0, Value::MakeBool(i % 2 == 0));
        }
```

[↑ Back to docs](first_functions_ut_nimpl_cpp_docs.md)

### `MakeBox`

```
            PointT p2(static_cast<f64>(i + 1), static_cast<f64>(i + 1));
            data_block.AppendValue(0, Value::MakeBox(BoxT(p1, p2)));
        ...
```

[↑ Back to docs](first_functions_ut_nimpl_cpp_docs.md)

### `MakeCircle`

```
            f64 d1 = static_cast<f64>(i);
            data_block.AppendValue(0, Value::MakeCircle(CircleT(p1, d1)));
        }
```

[↑ Back to docs](first_functions_ut_nimpl_cpp_docs.md)

### `MakeDate`

```
        for (size_t i = 0; i < row_count; ++i) {
            data_block.AppendValue(0, Value::MakeDate(static_cast<DateT>(2 * i)));
        }
```

[↑ Back to docs](first_functions_ut_nimpl_cpp_docs.md)

### `MakeDateTime`

```
        for (size_t i = 0; i < row_count; ++i) {
            data_block.AppendValue(0, Value::MakeDateTime(DateTimeT(i, i)));
        }
```

[↑ Back to docs](first_functions_ut_nimpl_cpp_docs.md)

### `MakeDouble`

```
        for (size_t i = 0; i < row_count; ++i) {
            data_block.AppendValue(0, Value::MakeDouble(static_cast<DoubleT>(2 * i)));
        }
```

[↑ Back to docs](first_functions_ut_nimpl_cpp_docs.md)

### `MakeFloat`

```
        for (size_t i = 0; i < row_count; ++i) {
            data_block.AppendValue(0, Value::MakeFloat(static_cast<FloatT>(2 * i)));
        }
```

[↑ Back to docs](first_functions_ut_nimpl_cpp_docs.md)

### `MakeHugeInt`

```
        for (size_t i = 0; i < row_count; ++i) {
            data_block.AppendValue(0, Value::MakeHugeInt(HugeIntT(i, i)));
        }
```

[↑ Back to docs](first_functions_ut_nimpl_cpp_docs.md)

### `MakeInt`

```
        for (size_t i = 0; i < row_count; ++i) {
            data_block.AppendValue(0, Value::MakeInt(static_cast<IntegerT>(i)));
        }
```

[↑ Back to docs](first_functions_ut_nimpl_cpp_docs.md)

### `MakeInterval`

```
            interval.unit = TimeUnit::kDay;
            data_block.AppendValue(0, Value::MakeInterval(interval));
        }
```

[↑ Back to docs](first_functions_ut_nimpl_cpp_docs.md)

### `MakeLine`

```
        for (size_t i = 0; i < row_count; ++i) {
            data_block.AppendValue(0, Value::MakeLine(LineT(static_cast<float>(i), static_cast<float>...
```

[↑ Back to docs](first_functions_ut_nimpl_cpp_docs.md)

### `MakeLineSegment`

```
            PointT p2(static_cast<f64>(i + 1), static_cast<f64>(i + 1));
            data_block.AppendValue(0, Value::MakeLineSegment(LineSegT(p1, p2)...
```

[↑ Back to docs](first_functions_ut_nimpl_cpp_docs.md)

### `MakePoint`

```
        for (size_t i = 0; i < row_count; ++i) {
            data_block.AppendValue(0, Value::MakePoint(PointT(static_cast<float>(i), static_cast<floa...
```

[↑ Back to docs](first_functions_ut_nimpl_cpp_docs.md)

### `MakeSmallInt`

```
        for (size_t i = 0; i < row_count; ++i) {
            data_block.AppendValue(0, Value::MakeSmallInt(static_cast<SmallIntT>(i)));
        }
```

[↑ Back to docs](first_functions_ut_nimpl_cpp_docs.md)

### `MakeTime`

```
        for (size_t i = 0; i < row_count; ++i) {
            data_block.AppendValue(0, Value::MakeTime(static_cast<TimeT>(2 * i)));
        }
```

[↑ Back to docs](first_functions_ut_nimpl_cpp_docs.md)

### `MakeTimestamp`

```
        for (size_t i = 0; i < row_count; ++i) {
            data_block.AppendValue(0, Value::MakeTimestamp(TimestampT(i, i)));
        }
```

[↑ Back to docs](first_functions_ut_nimpl_cpp_docs.md)

### `MakeTinyInt`

```
        for (size_t i = 0; i < row_count; ++i) {
            data_block.AppendValue(0, Value::MakeTinyInt(static_cast<TinyIntT>(i)));
        }
```

[↑ Back to docs](first_functions_ut_nimpl_cpp_docs.md)

### `MakeVarchar`

```
            varchar_value.InitAsValue(s);
            Value v = Value::MakeVarchar(varchar_value);
            data_block.AppendValue(0, v);
```

[↑ Back to docs](first_functions_ut_nimpl_cpp_docs.md)

### `make_shared`

```
    {
        std::shared_ptr<DataType> data_type = std::make_shared<DataType>(LogicalType::kBoolean);
        std::shared_ptr<ColumnExpression> col_e...
```

[↑ Back to docs](first_functions_ut_nimpl_cpp_docs.md)

### `make_unique`

```

    std::unique_ptr<Config> config_ptr = std::make_unique<Config>();
    Status status = config_ptr->Init(nullptr, nullptr);
```

[↑ Back to docs](first_functions_ut_nimpl_cpp_docs.md)

### `may`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](first_functions_ut_nimpl_cpp_docs.md)

### `module`

```

module;

```

[↑ Back to docs](first_functions_ut_nimpl_cpp_docs.md)


## N

### `NULL_CONFIG_PATH`

```
                         FirstFunctionTest,
                         ::testing::Values(BaseTestParamStr::NULL_CONFIG_PATH));

```

[↑ Back to docs](first_functions_ut_nimpl_cpp_docs.md)

### `NewCatalog`

```
    EXPECT_TRUE(status.ok());
    std::unique_ptr<NewCatalog> catalog_ptr = std::make_unique<NewCatalog>(kv_store_ptr.get());

```

[↑ Back to docs](first_functions_ut_nimpl_cpp_docs.md)

### `namespace`

```
#if 0
using namespace infinity;
class FirstFunctionTest : public BaseTestParamStr {};
```

[↑ Back to docs](first_functions_ut_nimpl_cpp_docs.md)

### `not`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](first_functions_ut_nimpl_cpp_docs.md)

### `nullptr`

```
    std::unique_ptr<Config> config_ptr = std::make_unique<Config>();
    Status status = config_ptr->Init(nullptr, nullptr);
    EXPECT_TRUE(status.ok...
```

[↑ Back to docs](first_functions_ut_nimpl_cpp_docs.md)


## O

### `obtain`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](first_functions_ut_nimpl_cpp_docs.md)

### `org`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](first_functions_ut_nimpl_cpp_docs.md)


## P

### `Point`

```
    {
        std::shared_ptr<DataType> data_type = std::make_shared<DataType>(LogicalType::kPoint);
        std::shared_ptr<ColumnExpression> col_exp...
```

[↑ Back to docs](first_functions_ut_nimpl_cpp_docs.md)

### `PointT`

```
        for (size_t i = 0; i < row_count; ++i) {
            data_block.AppendValue(0, Value::MakePoint(PointT(static_cast<float>(i), static_cast<floa...
```

[↑ Back to docs](first_functions_ut_nimpl_cpp_docs.md)

### `permissions`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](first_functions_ut_nimpl_cpp_docs.md)

### `point1`

```

        EXPECT_FLOAT_EQ(result.point1.x, 0);
        EXPECT_FLOAT_EQ(result.point1.y, 0);
```

[↑ Back to docs](first_functions_ut_nimpl_cpp_docs.md)

### `point2`

```
        EXPECT_FLOAT_EQ(result.point1.y, 0);
        EXPECT_FLOAT_EQ(result.point2.x, 1);
        EXPECT_FLOAT_EQ(result.point2.y, 1);
```

[↑ Back to docs](first_functions_ut_nimpl_cpp_docs.md)

### `public`

```
using namespace infinity;
class FirstFunctionTest : public BaseTestParamStr {};

```

[↑ Back to docs](first_functions_ut_nimpl_cpp_docs.md)


## R

### `RegisterFirstFunction`

```

    RegisterFirstFunction(catalog_ptr.get());

```

[↑ Back to docs](first_functions_ut_nimpl_cpp_docs.md)

### `radius`

```
        EXPECT_FLOAT_EQ(result.center.y, 0);
        EXPECT_FLOAT_EQ(result.radius, 0);
    }
```

[↑ Back to docs](first_functions_ut_nimpl_cpp_docs.md)

### `required`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](first_functions_ut_nimpl_cpp_docs.md)

### `reserved`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](first_functions_ut_nimpl_cpp_docs.md)

### `result`

```
        func.update_func_(func.GetState(), data_block.column_vectors[0]);
        BooleanT result;
        result = *(BooleanT *)func.finalize_func_(f...
```

[↑ Back to docs](first_functions_ut_nimpl_cpp_docs.md)

### `rights`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](first_functions_ut_nimpl_cpp_docs.md)

### `row_count`

```

        size_t row_count = DEFAULT_VECTOR_SIZE;

```

[↑ Back to docs](first_functions_ut_nimpl_cpp_docs.md)


## S

### `See`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](first_functions_ut_nimpl_cpp_docs.md)

### `SmallInt`

```
    {
        std::shared_ptr<DataType> data_type = std::make_shared<DataType>(LogicalType::kSmallInt);
        std::shared_ptr<ColumnExpression> col_...
```

[↑ Back to docs](first_functions_ut_nimpl_cpp_docs.md)

### `SmallIntT`

```
        for (size_t i = 0; i < row_count; ++i) {
            data_block.AppendValue(0, Value::MakeSmallInt(static_cast<SmallIntT>(i)));
        }
```

[↑ Back to docs](first_functions_ut_nimpl_cpp_docs.md)

### `Status`

```
    std::unique_ptr<Config> config_ptr = std::make_unique<Config>();
    Status status = config_ptr->Init(nullptr, nullptr);
    EXPECT_TRUE(status.ok...
```

[↑ Back to docs](first_functions_ut_nimpl_cpp_docs.md)

### `String`

```

    String op = "first";
    std::shared_ptr<FunctionSet> function_set = NewCatalog::GetFunctionSetByName(catalog_ptr.get(), op);
```

[↑ Back to docs](first_functions_ut_nimpl_cpp_docs.md)

### `shared_ptr`

```
    String op = "first";
    std::shared_ptr<FunctionSet> function_set = NewCatalog::GetFunctionSetByName(catalog_ptr.get(), op);
    EXPECT_EQ(functi...
```

[↑ Back to docs](first_functions_ut_nimpl_cpp_docs.md)

### `size_t`

```

        size_t row_count = DEFAULT_VECTOR_SIZE;

```

[↑ Back to docs](first_functions_ut_nimpl_cpp_docs.md)

### `software`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](first_functions_ut_nimpl_cpp_docs.md)

### `specific`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](first_functions_ut_nimpl_cpp_docs.md)

### `static_cast`

```
        for (size_t i = 0; i < row_count; ++i) {
            data_block.AppendValue(0, Value::MakeTinyInt(static_cast<TinyIntT>(i)));
        }
```

[↑ Back to docs](first_functions_ut_nimpl_cpp_docs.md)

### `static_pointer_cast`

```
    EXPECT_EQ(function_set->type_, FunctionType::kAggregate);
    std::shared_ptr<AggregateFunctionSet> aggregate_function_set = std::static_pointer_c...
```

[↑ Back to docs](first_functions_ut_nimpl_cpp_docs.md)

### `status`

```
import :config;
import :status;
import :kv_store;
```

[↑ Back to docs](first_functions_ut_nimpl_cpp_docs.md)

### `std`

```

    std::unique_ptr<Config> config_ptr = std::make_unique<Config>();
    Status status = config_ptr->Init(nullptr, nullptr);
```

[↑ Back to docs](first_functions_ut_nimpl_cpp_docs.md)


## T

### `TEST_F`

```

TEST_F(FirstFunctionTest, first_func) {
    using namespace infinity;
```

[↑ Back to docs](first_functions_ut_nimpl_cpp_docs.md)

### `TestWithDifferentParams`

```

INSTANTIATE_TEST_SUITE_P(TestWithDifferentParams,
                         FirstFunctionTest,
```

[↑ Back to docs](first_functions_ut_nimpl_cpp_docs.md)

### `Time`

```
    {
        std::shared_ptr<DataType> data_type = std::make_shared<DataType>(LogicalType::kTime);
        std::shared_ptr<ColumnExpression> col_expr...
```

[↑ Back to docs](first_functions_ut_nimpl_cpp_docs.md)

### `TimeT`

```
        for (size_t i = 0; i < row_count; ++i) {
            data_block.AppendValue(0, Value::MakeTime(static_cast<TimeT>(2 * i)));
        }
```

[↑ Back to docs](first_functions_ut_nimpl_cpp_docs.md)

### `TimeUnit`

```
            IntervalT interval(i);
            interval.unit = TimeUnit::kDay;
            data_block.AppendValue(0, Value::MakeInterval(interval));
```

[↑ Back to docs](first_functions_ut_nimpl_cpp_docs.md)

### `Timestamp`

```
    {
        std::shared_ptr<DataType> data_type = std::make_shared<DataType>(LogicalType::kTimestamp);
        std::shared_ptr<ColumnExpression> col...
```

[↑ Back to docs](first_functions_ut_nimpl_cpp_docs.md)

### `TimestampT`

```
        for (size_t i = 0; i < row_count; ++i) {
            data_block.AppendValue(0, Value::MakeTimestamp(TimestampT(i, i)));
        }
```

[↑ Back to docs](first_functions_ut_nimpl_cpp_docs.md)

### `TinyInt`

```
    {
        std::shared_ptr<DataType> data_type = std::make_shared<DataType>(LogicalType::kTinyInt);
        std::shared_ptr<ColumnExpression> col_e...
```

[↑ Back to docs](first_functions_ut_nimpl_cpp_docs.md)

### `TinyIntT`

```
        for (size_t i = 0; i < row_count; ++i) {
            data_block.AppendValue(0, Value::MakeTinyInt(static_cast<TinyIntT>(i)));
        }
```

[↑ Back to docs](first_functions_ut_nimpl_cpp_docs.md)

### `ToString`

```
        AggregateFunction func = aggregate_function_set->GetMostMatchFunction(col_expr_ptr);
        EXPECT_STREQ("FIRST(Boolean)->Boolean", func.ToSt...
```

[↑ Back to docs](first_functions_ut_nimpl_cpp_docs.md)

### `testing`

```
                         FirstFunctionTest,
                         ::testing::Values(BaseTestParamStr::NULL_CONFIG_PATH));

```

[↑ Back to docs](first_functions_ut_nimpl_cpp_docs.md)

### `the`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](first_functions_ut_nimpl_cpp_docs.md)

### `third_party`

```
import :infinity_exception;
import third_party;
import :logger;
```

[↑ Back to docs](first_functions_ut_nimpl_cpp_docs.md)

### `this`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](first_functions_ut_nimpl_cpp_docs.md)

### `time`

```

        EXPECT_EQ(result.time, 0);
        EXPECT_EQ(result.date, 0);
```

[↑ Back to docs](first_functions_ut_nimpl_cpp_docs.md)

### `to_string`

```
        for (size_t idx = 0; idx < row_count; ++idx) {
            String s = "hello" + std::to_string(idx);
            VarcharT varchar_value;
```

[↑ Back to docs](first_functions_ut_nimpl_cpp_docs.md)

### `true`

```

        EXPECT_EQ(result, true);
    }
```

[↑ Back to docs](first_functions_ut_nimpl_cpp_docs.md)

### `type_`

```
    std::shared_ptr<FunctionSet> function_set = NewCatalog::GetFunctionSetByName(catalog_ptr.get(), op);
    EXPECT_EQ(function_set->type_, FunctionTy...
```

[↑ Back to docs](first_functions_ut_nimpl_cpp_docs.md)


## U

### `Unless`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](first_functions_ut_nimpl_cpp_docs.md)

### `under`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](first_functions_ut_nimpl_cpp_docs.md)

### `unique_ptr`

```

    std::unique_ptr<Config> config_ptr = std::make_unique<Config>();
    Status status = config_ptr->Init(nullptr, nullptr);
```

[↑ Back to docs](first_functions_ut_nimpl_cpp_docs.md)

### `unit`

```

#include "unit_test/gtest_expand.h"

```

[↑ Back to docs](first_functions_ut_nimpl_cpp_docs.md)

### `unit_test`

```

#include "unit_test/gtest_expand.h"

```

[↑ Back to docs](first_functions_ut_nimpl_cpp_docs.md)

### `update_func_`

```
        func.init_func_(func.GetState());
        func.update_func_(func.GetState(), data_block.column_vectors[0]);
        BooleanT result;
```

[↑ Back to docs](first_functions_ut_nimpl_cpp_docs.md)

### `upper`

```
        EXPECT_EQ(result.lower, 0);
        EXPECT_EQ(result.upper, 0);
    }
```

[↑ Back to docs](first_functions_ut_nimpl_cpp_docs.md)

### `use`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](first_functions_ut_nimpl_cpp_docs.md)

### `using`

```
#if 0
using namespace infinity;
class FirstFunctionTest : public BaseTestParamStr {};
```

[↑ Back to docs](first_functions_ut_nimpl_cpp_docs.md)


## V

### `Value`

```
                         FirstFunctionTest,
                         ::testing::Values(BaseTestParamStr::NULL_CONFIG_PATH));

```

[↑ Back to docs](first_functions_ut_nimpl_cpp_docs.md)

### `Values`

```
                         FirstFunctionTest,
                         ::testing::Values(BaseTestParamStr::NULL_CONFIG_PATH));

```

[↑ Back to docs](first_functions_ut_nimpl_cpp_docs.md)

### `Varchar`

```
    {
        std::shared_ptr<DataType> data_type = std::make_shared<DataType>(LogicalType::kVarchar);
        std::shared_ptr<ColumnExpression> col_e...
```

[↑ Back to docs](first_functions_ut_nimpl_cpp_docs.md)

### `VarcharT`

```
            String s = "hello" + std::to_string(idx);
            VarcharT varchar_value;
            varchar_value.InitAsValue(s);
```

[↑ Back to docs](first_functions_ut_nimpl_cpp_docs.md)

### `Vector`

```

        Vector<std::shared_ptr<DataType>> column_types;
        column_types.emplace_back(data_type);
```

[↑ Back to docs](first_functions_ut_nimpl_cpp_docs.md)

### `Version`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](first_functions_ut_nimpl_cpp_docs.md)

### `value`

```
import :column_expression;
import :value;
import :default_values;
```

[↑ Back to docs](first_functions_ut_nimpl_cpp_docs.md)

### `varchar_value`

```
            String s = "hello" + std::to_string(idx);
            VarcharT varchar_value;
            varchar_value.InitAsValue(s);
```

[↑ Back to docs](first_functions_ut_nimpl_cpp_docs.md)


## W

### `WARRANTIES`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](first_functions_ut_nimpl_cpp_docs.md)

### `WITHOUT`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](first_functions_ut_nimpl_cpp_docs.md)

### `with`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](first_functions_ut_nimpl_cpp_docs.md)

### `writing`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](first_functions_ut_nimpl_cpp_docs.md)

### `www`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](first_functions_ut_nimpl_cpp_docs.md)


## Y

### `You`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](first_functions_ut_nimpl_cpp_docs.md)

### `you`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](first_functions_ut_nimpl_cpp_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
