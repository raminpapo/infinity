# Keywords Index: date_part_functions_ut.cpp

**Source:** `src/unit_test/function/scalar/date_part_functions_ut.cpp`
**Total Keywords:** 170

---


## A

### `ANY`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](date_part_functions_ut_cpp_docs.md)

### `All`

```
// Copyright(C) 2025 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](date_part_functions_ut_cpp_docs.md)

### `Apache`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](date_part_functions_ut_cpp_docs.md)

### `AppendValue`

```
            std::string str = "year";
            data_block.AppendValue(0, Value::MakeVarchar(str));
            data_block.AppendValue(1, Value::Mak...
```

[↑ Back to docs](date_part_functions_ut_cpp_docs.md)

### `agreed`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](date_part_functions_ut_cpp_docs.md)

### `and`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](date_part_functions_ut_cpp_docs.md)

### `apache`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](date_part_functions_ut_cpp_docs.md)

### `applicable`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](date_part_functions_ut_cpp_docs.md)


## B

### `BASIS`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](date_part_functions_ut_cpp_docs.md)

### `BaseExpression`

```
    {
        std::vector<std::shared_ptr<BaseExpression>> inputs;

```

[↑ Back to docs](date_part_functions_ut_cpp_docs.md)

### `BaseTest`

```

class DatePartFunctionsTest : public BaseTest {};

```

[↑ Back to docs](date_part_functions_ut_cpp_docs.md)

### `BigInt`

```
        DataType data_type2(LogicalType::kDate);
        std::shared_ptr<DataType> result_type = std::make_shared<DataType>(LogicalType::kBigInt);
   ...
```

[↑ Back to docs](date_part_functions_ut_cpp_docs.md)

### `base_expression`

```
import :value;
import :base_expression;
import :column_expression;
```

[↑ Back to docs](date_part_functions_ut_cpp_docs.md)

### `base_test`

```

import :ut.base_test;

```

[↑ Back to docs](date_part_functions_ut_cpp_docs.md)


## C

### `CONDITIONS`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](date_part_functions_ut_cpp_docs.md)

### `CatalogDir`

```
    std::unique_ptr<KVStore> kv_store_ptr = std::make_unique<KVStore>();
    status = kv_store_ptr->Init(config_ptr->CatalogDir());
    EXPECT_TRUE(st...
```

[↑ Back to docs](date_part_functions_ut_cpp_docs.md)

### `ColumnExpression`

```
        std::shared_ptr<DataType> result_type = std::make_shared<DataType>(LogicalType::kBigInt);
        std::shared_ptr<ColumnExpression> col1_expr_...
```

[↑ Back to docs](date_part_functions_ut_cpp_docs.md)

### `ColumnVector`

```

        std::shared_ptr<ColumnVector> result = std::make_shared<ColumnVector>(result_type);
        result->Initialize();
```

[↑ Back to docs](date_part_functions_ut_cpp_docs.md)

### `Config`

```

    std::unique_ptr<Config> config_ptr = std::make_unique<Config>();
    Status status = config_ptr->Init(nullptr, nullptr);
```

[↑ Back to docs](date_part_functions_ut_cpp_docs.md)

### `Copyright`

```
// Copyright(C) 2025 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](date_part_functions_ut_cpp_docs.md)

### `c_str`

```
        ScalarFunction func = scalar_function_set->GetMostMatchFunction(inputs);
        EXPECT_STREQ("datepart(Varchar, Date)->BigInt", func.ToString...
```

[↑ Back to docs](date_part_functions_ut_cpp_docs.md)

### `catalog_ptr`

```
    EXPECT_TRUE(status.ok());
    std::unique_ptr<NewCatalog> catalog_ptr = std::make_unique<NewCatalog>(kv_store_ptr.get());

```

[↑ Back to docs](date_part_functions_ut_cpp_docs.md)

### `class`

```

class DatePartFunctionsTest : public BaseTest {};

```

[↑ Back to docs](date_part_functions_ut_cpp_docs.md)

### `col1_expr_ptr`

```
        std::shared_ptr<DataType> result_type = std::make_shared<DataType>(LogicalType::kBigInt);
        std::shared_ptr<ColumnExpression> col1_expr_...
```

[↑ Back to docs](date_part_functions_ut_cpp_docs.md)

### `col2_expr_ptr`

```
        std::shared_ptr<ColumnExpression> col1_expr_ptr = std::make_shared<ColumnExpression>(data_type1, "t1", 1, "c1", 0, 0);
        std::shared_ptr...
```

[↑ Back to docs](date_part_functions_ut_cpp_docs.md)

### `column_expression`

```
import :base_expression;
import :column_expression;
import :column_vector;
```

[↑ Back to docs](date_part_functions_ut_cpp_docs.md)

### `column_types`

```

        std::vector<std::shared_ptr<DataType>> column_types;
        column_types.emplace_back(std::make_shared<DataType>(data_type1));
```

[↑ Back to docs](date_part_functions_ut_cpp_docs.md)

### `column_vector`

```
import :column_expression;
import :column_vector;
import :data_block;
```

[↑ Back to docs](date_part_functions_ut_cpp_docs.md)

### `compliance`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](date_part_functions_ut_cpp_docs.md)

### `config`

```
import third_party;
import :config;
import :status;
```

[↑ Back to docs](date_part_functions_ut_cpp_docs.md)

### `config_ptr`

```

    std::unique_ptr<Config> config_ptr = std::make_unique<Config>();
    Status status = config_ptr->Init(nullptr, nullptr);
```

[↑ Back to docs](date_part_functions_ut_cpp_docs.md)

### `copy`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](date_part_functions_ut_cpp_docs.md)


## D

### `DEFAULT_VECTOR_SIZE`

```

        size_t row_count = DEFAULT_VECTOR_SIZE;

```

[↑ Back to docs](date_part_functions_ut_cpp_docs.md)

### `DataBlock`

```

        DataBlock data_block;
        data_block.Init(column_types);
```

[↑ Back to docs](date_part_functions_ut_cpp_docs.md)

### `DataType`

```

        DataType data_type1(LogicalType::kVarchar);
        DataType data_type2(LogicalType::kDate);
```

[↑ Back to docs](date_part_functions_ut_cpp_docs.md)

### `Date`

```

class DatePartFunctionsTest : public BaseTest {};

```

[↑ Back to docs](date_part_functions_ut_cpp_docs.md)

### `DatePartFunctionsTest`

```

class DatePartFunctionsTest : public BaseTest {};

```

[↑ Back to docs](date_part_functions_ut_cpp_docs.md)

### `DateT`

```
            data_block.AppendValue(0, Value::MakeVarchar(str));
            data_block.AppendValue(1, Value::MakeDate(static_cast<DateT>(2 * i)));
   ...
```

[↑ Back to docs](date_part_functions_ut_cpp_docs.md)

### `DateTime`

```
        DataType data_type1(LogicalType::kVarchar);
        DataType data_type2(LogicalType::kDateTime);
        std::shared_ptr<DataType> result_type...
```

[↑ Back to docs](date_part_functions_ut_cpp_docs.md)

### `DateTimeT`

```
            data_block.AppendValue(0, Value::MakeVarchar(str));
            data_block.AppendValue(1, Value::MakeDateTime(DateTimeT(i, i)));
        }
```

[↑ Back to docs](date_part_functions_ut_cpp_docs.md)

### `data_block`

```
import :column_vector;
import :data_block;
import :function_set;
```

[↑ Back to docs](date_part_functions_ut_cpp_docs.md)

### `data_type`

```
import global_resource_usage;
import data_type;
import internal_types;
```

[↑ Back to docs](date_part_functions_ut_cpp_docs.md)

### `data_type1`

```

        DataType data_type1(LogicalType::kVarchar);
        DataType data_type2(LogicalType::kDate);
```

[↑ Back to docs](date_part_functions_ut_cpp_docs.md)

### `data_type2`

```
        DataType data_type1(LogicalType::kVarchar);
        DataType data_type2(LogicalType::kDate);
        std::shared_ptr<DataType> result_type = s...
```

[↑ Back to docs](date_part_functions_ut_cpp_docs.md)

### `date_part`

```

module infinity_core:ut.date_part_functions;

```

[↑ Back to docs](date_part_functions_ut_cpp_docs.md)

### `date_part_functions`

```

module infinity_core:ut.date_part_functions;

```

[↑ Back to docs](date_part_functions_ut_cpp_docs.md)

### `datepart`

```

TEST_F(DatePartFunctionsTest, datepart_func) {
    using namespace infinity;
```

[↑ Back to docs](date_part_functions_ut_cpp_docs.md)

### `datepart_func`

```

TEST_F(DatePartFunctionsTest, datepart_func) {
    using namespace infinity;
```

[↑ Back to docs](date_part_functions_ut_cpp_docs.md)

### `default_values`

```
import :logger;
import :default_values;
import :value;
```

[↑ Back to docs](date_part_functions_ut_cpp_docs.md)

### `distributed`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](date_part_functions_ut_cpp_docs.md)


## E

### `EXPECT_EQ`

```
    std::shared_ptr<FunctionSet> function_set = NewCatalog::GetFunctionSetByName(catalog_ptr.get(), op);
    EXPECT_EQ(function_set->type_, FunctionTy...
```

[↑ Back to docs](date_part_functions_ut_cpp_docs.md)

### `EXPECT_STREQ`

```
        ScalarFunction func = scalar_function_set->GetMostMatchFunction(inputs);
        EXPECT_STREQ("datepart(Varchar, Date)->BigInt", func.ToString...
```

[↑ Back to docs](date_part_functions_ut_cpp_docs.md)

### `EXPECT_TRUE`

```
    Status status = config_ptr->Init(nullptr, nullptr);
    EXPECT_TRUE(status.ok());
    std::unique_ptr<KVStore> kv_store_ptr = std::make_unique<KVS...
```

[↑ Back to docs](date_part_functions_ut_cpp_docs.md)

### `either`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](date_part_functions_ut_cpp_docs.md)

### `emplace_back`

```

        inputs.emplace_back(col1_expr_ptr);
        inputs.emplace_back(col2_expr_ptr);
```

[↑ Back to docs](date_part_functions_ut_cpp_docs.md)

### `except`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](date_part_functions_ut_cpp_docs.md)

### `express`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](date_part_functions_ut_cpp_docs.md)


## F

### `Finalize`

```
        }
        data_block.Finalize();
        for (size_t i = 0; i < row_count; ++i) {
```

[↑ Back to docs](date_part_functions_ut_cpp_docs.md)

### `FunctionSet`

```

    std::shared_ptr<FunctionSet> function_set = NewCatalog::GetFunctionSetByName(catalog_ptr.get(), op);
    EXPECT_EQ(function_set->type_, FunctionT...
```

[↑ Back to docs](date_part_functions_ut_cpp_docs.md)

### `FunctionType`

```
    std::shared_ptr<FunctionSet> function_set = NewCatalog::GetFunctionSetByName(catalog_ptr.get(), op);
    EXPECT_EQ(function_set->type_, FunctionTy...
```

[↑ Back to docs](date_part_functions_ut_cpp_docs.md)

### `file`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](date_part_functions_ut_cpp_docs.md)

### `for`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](date_part_functions_ut_cpp_docs.md)

### `func`

```

module infinity_core:ut.date_part_functions;

```

[↑ Back to docs](date_part_functions_ut_cpp_docs.md)

### `function`

```

module infinity_core:ut.date_part_functions;

```

[↑ Back to docs](date_part_functions_ut_cpp_docs.md)

### `function_`

```
import :data_block;
import :function_set;
import :function;
```

[↑ Back to docs](date_part_functions_ut_cpp_docs.md)

### `function_set`

```
import :data_block;
import :function_set;
import :function;
```

[↑ Back to docs](date_part_functions_ut_cpp_docs.md)


## G

### `GetFunctionSetByName`

```

    std::shared_ptr<FunctionSet> function_set = NewCatalog::GetFunctionSetByName(catalog_ptr.get(), op);
    EXPECT_EQ(function_set->type_, FunctionT...
```

[↑ Back to docs](date_part_functions_ut_cpp_docs.md)

### `GetMostMatchFunction`

```

        ScalarFunction func = scalar_function_set->GetMostMatchFunction(inputs);
        EXPECT_STREQ("datepart(Varchar, Date)->BigInt", func.ToStrin...
```

[↑ Back to docs](date_part_functions_ut_cpp_docs.md)

### `GetValue`

```
        for (size_t i = 0; i < row_count; ++i) {
            Value v1 = data_block.GetValue(0, i);
            Value v2 = data_block.GetValue(1, i);
```

[↑ Back to docs](date_part_functions_ut_cpp_docs.md)

### `GetValueByIndex`

```
        for (size_t i = 0; i < row_count; ++i) {
            Value v = result->GetValueByIndex(i);
            EXPECT_EQ(v.type_.type(), LogicalType::...
```

[↑ Back to docs](date_part_functions_ut_cpp_docs.md)

### `get`

```
    EXPECT_TRUE(status.ok());
    std::unique_ptr<NewCatalog> catalog_ptr = std::make_unique<NewCatalog>(kv_store_ptr.get());

```

[↑ Back to docs](date_part_functions_ut_cpp_docs.md)

### `global_resource_usage`

```

import global_resource_usage;
import data_type;
```

[↑ Back to docs](date_part_functions_ut_cpp_docs.md)

### `governing`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](date_part_functions_ut_cpp_docs.md)

### `gtest_expand`

```

#include "unit_test/gtest_expand.h"

```

[↑ Back to docs](date_part_functions_ut_cpp_docs.md)


## H

### `https`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](date_part_functions_ut_cpp_docs.md)


## I

### `Inc`

```
// Copyright(C) 2025 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](date_part_functions_ut_cpp_docs.md)

### `InfiniFlow`

```
// Copyright(C) 2025 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](date_part_functions_ut_cpp_docs.md)

### `Init`

```
    std::unique_ptr<Config> config_ptr = std::make_unique<Config>();
    Status status = config_ptr->Init(nullptr, nullptr);
    EXPECT_TRUE(status.ok...
```

[↑ Back to docs](date_part_functions_ut_cpp_docs.md)

### `Initialize`

```
        std::shared_ptr<ColumnVector> result = std::make_shared<ColumnVector>(result_type);
        result->Initialize();
        func.function_(data_...
```

[↑ Back to docs](date_part_functions_ut_cpp_docs.md)

### `implied`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](date_part_functions_ut_cpp_docs.md)

### `import`

```

import :ut.base_test;

```

[↑ Back to docs](date_part_functions_ut_cpp_docs.md)

### `include`

```

#include "unit_test/gtest_expand.h"

```

[↑ Back to docs](date_part_functions_ut_cpp_docs.md)

### `infinity`

```

module infinity_core:ut.date_part_functions;

```

[↑ Back to docs](date_part_functions_ut_cpp_docs.md)

### `infinity_context`

```
import :infinity_exception;
import :infinity_context;
import :new_catalog;
```

[↑ Back to docs](date_part_functions_ut_cpp_docs.md)

### `infinity_core`

```

module infinity_core:ut.date_part_functions;

```

[↑ Back to docs](date_part_functions_ut_cpp_docs.md)

### `infinity_exception`

```

import :infinity_exception;
import :infinity_context;
```

[↑ Back to docs](date_part_functions_ut_cpp_docs.md)

### `inputs`

```
    {
        std::vector<std::shared_ptr<BaseExpression>> inputs;

```

[↑ Back to docs](date_part_functions_ut_cpp_docs.md)

### `internal_types`

```
import data_type;
import internal_types;
import logical_type;
```

[↑ Back to docs](date_part_functions_ut_cpp_docs.md)


## K

### `KIND`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](date_part_functions_ut_cpp_docs.md)

### `KVStore`

```
    EXPECT_TRUE(status.ok());
    std::unique_ptr<KVStore> kv_store_ptr = std::make_unique<KVStore>();
    status = kv_store_ptr->Init(config_ptr->Cat...
```

[↑ Back to docs](date_part_functions_ut_cpp_docs.md)

### `kv_store`

```
import :status;
import :kv_store;

```

[↑ Back to docs](date_part_functions_ut_cpp_docs.md)

### `kv_store_ptr`

```
    EXPECT_TRUE(status.ok());
    std::unique_ptr<KVStore> kv_store_ptr = std::make_unique<KVStore>();
    status = kv_store_ptr->Init(config_ptr->Cat...
```

[↑ Back to docs](date_part_functions_ut_cpp_docs.md)


## L

### `LICENSE`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](date_part_functions_ut_cpp_docs.md)

### `License`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](date_part_functions_ut_cpp_docs.md)

### `Licensed`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](date_part_functions_ut_cpp_docs.md)

### `LogicalType`

```

        DataType data_type1(LogicalType::kVarchar);
        DataType data_type2(LogicalType::kDate);
```

[↑ Back to docs](date_part_functions_ut_cpp_docs.md)

### `language`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](date_part_functions_ut_cpp_docs.md)

### `law`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](date_part_functions_ut_cpp_docs.md)

### `licenses`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](date_part_functions_ut_cpp_docs.md)

### `limitations`

```
// See the License for the specific language governing permissions and
// limitations under the License.

```

[↑ Back to docs](date_part_functions_ut_cpp_docs.md)

### `logger`

```
import :new_catalog;
import :logger;
import :default_values;
```

[↑ Back to docs](date_part_functions_ut_cpp_docs.md)

### `logical_type`

```
import internal_types;
import logical_type;

```

[↑ Back to docs](date_part_functions_ut_cpp_docs.md)


## M

### `MakeDate`

```
            data_block.AppendValue(0, Value::MakeVarchar(str));
            data_block.AppendValue(1, Value::MakeDate(static_cast<DateT>(2 * i)));
   ...
```

[↑ Back to docs](date_part_functions_ut_cpp_docs.md)

### `MakeDateTime`

```
            data_block.AppendValue(0, Value::MakeVarchar(str));
            data_block.AppendValue(1, Value::MakeDateTime(DateTimeT(i, i)));
        }
```

[↑ Back to docs](date_part_functions_ut_cpp_docs.md)

### `MakeTimestamp`

```
            data_block.AppendValue(0, Value::MakeVarchar(str));
            data_block.AppendValue(1, Value::MakeTimestamp(TimestampT(i, i)));
       ...
```

[↑ Back to docs](date_part_functions_ut_cpp_docs.md)

### `MakeVarchar`

```
            std::string str = "year";
            data_block.AppendValue(0, Value::MakeVarchar(str));
            data_block.AppendValue(1, Value::Mak...
```

[↑ Back to docs](date_part_functions_ut_cpp_docs.md)

### `make_shared`

```
        DataType data_type2(LogicalType::kDate);
        std::shared_ptr<DataType> result_type = std::make_shared<DataType>(LogicalType::kBigInt);
   ...
```

[↑ Back to docs](date_part_functions_ut_cpp_docs.md)

### `make_unique`

```

    std::unique_ptr<Config> config_ptr = std::make_unique<Config>();
    Status status = config_ptr->Init(nullptr, nullptr);
```

[↑ Back to docs](date_part_functions_ut_cpp_docs.md)

### `may`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](date_part_functions_ut_cpp_docs.md)

### `module`

```

module;

```

[↑ Back to docs](date_part_functions_ut_cpp_docs.md)


## N

### `NewCatalog`

```
    EXPECT_TRUE(status.ok());
    std::unique_ptr<NewCatalog> catalog_ptr = std::make_unique<NewCatalog>(kv_store_ptr.get());

```

[↑ Back to docs](date_part_functions_ut_cpp_docs.md)

### `namespace`

```

using namespace infinity;

```

[↑ Back to docs](date_part_functions_ut_cpp_docs.md)

### `new_catalog`

```
import :infinity_context;
import :new_catalog;
import :logger;
```

[↑ Back to docs](date_part_functions_ut_cpp_docs.md)

### `not`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](date_part_functions_ut_cpp_docs.md)

### `nullptr`

```
    std::unique_ptr<Config> config_ptr = std::make_unique<Config>();
    Status status = config_ptr->Init(nullptr, nullptr);
    EXPECT_TRUE(status.ok...
```

[↑ Back to docs](date_part_functions_ut_cpp_docs.md)


## O

### `obtain`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](date_part_functions_ut_cpp_docs.md)

### `org`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](date_part_functions_ut_cpp_docs.md)


## P

### `permissions`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](date_part_functions_ut_cpp_docs.md)

### `public`

```

class DatePartFunctionsTest : public BaseTest {};

```

[↑ Back to docs](date_part_functions_ut_cpp_docs.md)


## R

### `RegisterDatePartFunction`

```

    RegisterDatePartFunction(catalog_ptr.get());

```

[↑ Back to docs](date_part_functions_ut_cpp_docs.md)

### `required`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](date_part_functions_ut_cpp_docs.md)

### `reserved`

```
// Copyright(C) 2025 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](date_part_functions_ut_cpp_docs.md)

### `result`

```
        DataType data_type2(LogicalType::kDate);
        std::shared_ptr<DataType> result_type = std::make_shared<DataType>(LogicalType::kBigInt);
   ...
```

[↑ Back to docs](date_part_functions_ut_cpp_docs.md)

### `result_type`

```
        DataType data_type2(LogicalType::kDate);
        std::shared_ptr<DataType> result_type = std::make_shared<DataType>(LogicalType::kBigInt);
   ...
```

[↑ Back to docs](date_part_functions_ut_cpp_docs.md)

### `rights`

```
// Copyright(C) 2025 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](date_part_functions_ut_cpp_docs.md)

### `row_count`

```

        size_t row_count = DEFAULT_VECTOR_SIZE;

```

[↑ Back to docs](date_part_functions_ut_cpp_docs.md)


## S

### `ScalarFunction`

```
    EXPECT_EQ(function_set->type_, FunctionType::kScalar);
    std::shared_ptr<ScalarFunctionSet> scalar_function_set = std::static_pointer_cast<Scala...
```

[↑ Back to docs](date_part_functions_ut_cpp_docs.md)

### `ScalarFunctionSet`

```
    EXPECT_EQ(function_set->type_, FunctionType::kScalar);
    std::shared_ptr<ScalarFunctionSet> scalar_function_set = std::static_pointer_cast<Scala...
```

[↑ Back to docs](date_part_functions_ut_cpp_docs.md)

### `See`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](date_part_functions_ut_cpp_docs.md)

### `Status`

```
    std::unique_ptr<Config> config_ptr = std::make_unique<Config>();
    Status status = config_ptr->Init(nullptr, nullptr);
    EXPECT_TRUE(status.ok...
```

[↑ Back to docs](date_part_functions_ut_cpp_docs.md)

### `scalar_function`

```
import :function;
import :scalar_function;
import :scalar_function_set;
```

[↑ Back to docs](date_part_functions_ut_cpp_docs.md)

### `scalar_function_set`

```
import :scalar_function;
import :scalar_function_set;
import :date_part;
```

[↑ Back to docs](date_part_functions_ut_cpp_docs.md)

### `shared_ptr`

```

    std::shared_ptr<FunctionSet> function_set = NewCatalog::GetFunctionSetByName(catalog_ptr.get(), op);
    EXPECT_EQ(function_set->type_, FunctionT...
```

[↑ Back to docs](date_part_functions_ut_cpp_docs.md)

### `size_t`

```

        size_t row_count = DEFAULT_VECTOR_SIZE;

```

[↑ Back to docs](date_part_functions_ut_cpp_docs.md)

### `software`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](date_part_functions_ut_cpp_docs.md)

### `specific`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](date_part_functions_ut_cpp_docs.md)

### `static_cast`

```
            data_block.AppendValue(0, Value::MakeVarchar(str));
            data_block.AppendValue(1, Value::MakeDate(static_cast<DateT>(2 * i)));
   ...
```

[↑ Back to docs](date_part_functions_ut_cpp_docs.md)

### `static_pointer_cast`

```
    EXPECT_EQ(function_set->type_, FunctionType::kScalar);
    std::shared_ptr<ScalarFunctionSet> scalar_function_set = std::static_pointer_cast<Scala...
```

[↑ Back to docs](date_part_functions_ut_cpp_docs.md)

### `status`

```
import :config;
import :status;
import :kv_store;
```

[↑ Back to docs](date_part_functions_ut_cpp_docs.md)

### `std`

```

    std::unique_ptr<Config> config_ptr = std::make_unique<Config>();
    Status status = config_ptr->Init(nullptr, nullptr);
```

[↑ Back to docs](date_part_functions_ut_cpp_docs.md)

### `str`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](date_part_functions_ut_cpp_docs.md)

### `string`

```

    std::string op = "datepart";

```

[↑ Back to docs](date_part_functions_ut_cpp_docs.md)


## T

### `TEST_F`

```

TEST_F(DatePartFunctionsTest, datepart_func) {
    using namespace infinity;
```

[↑ Back to docs](date_part_functions_ut_cpp_docs.md)

### `Timestamp`

```
        DataType data_type1(LogicalType::kVarchar);
        DataType data_type2(LogicalType::kTimestamp);
        std::shared_ptr<DataType> result_typ...
```

[↑ Back to docs](date_part_functions_ut_cpp_docs.md)

### `TimestampT`

```
            data_block.AppendValue(0, Value::MakeVarchar(str));
            data_block.AppendValue(1, Value::MakeTimestamp(TimestampT(i, i)));
       ...
```

[↑ Back to docs](date_part_functions_ut_cpp_docs.md)

### `ToString`

```
        ScalarFunction func = scalar_function_set->GetMostMatchFunction(inputs);
        EXPECT_STREQ("datepart(Varchar, Date)->BigInt", func.ToString...
```

[↑ Back to docs](date_part_functions_ut_cpp_docs.md)

### `the`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](date_part_functions_ut_cpp_docs.md)

### `third_party`

```
import :date_part;
import third_party;
import :config;
```

[↑ Back to docs](date_part_functions_ut_cpp_docs.md)

### `this`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](date_part_functions_ut_cpp_docs.md)

### `type`

```
import global_resource_usage;
import data_type;
import internal_types;
```

[↑ Back to docs](date_part_functions_ut_cpp_docs.md)

### `type_`

```
    std::shared_ptr<FunctionSet> function_set = NewCatalog::GetFunctionSetByName(catalog_ptr.get(), op);
    EXPECT_EQ(function_set->type_, FunctionTy...
```

[↑ Back to docs](date_part_functions_ut_cpp_docs.md)


## U

### `Unless`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](date_part_functions_ut_cpp_docs.md)

### `under`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](date_part_functions_ut_cpp_docs.md)

### `unique_ptr`

```

    std::unique_ptr<Config> config_ptr = std::make_unique<Config>();
    Status status = config_ptr->Init(nullptr, nullptr);
```

[↑ Back to docs](date_part_functions_ut_cpp_docs.md)

### `unit_test`

```

#include "unit_test/gtest_expand.h"

```

[↑ Back to docs](date_part_functions_ut_cpp_docs.md)

### `use`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](date_part_functions_ut_cpp_docs.md)

### `using`

```

using namespace infinity;

```

[↑ Back to docs](date_part_functions_ut_cpp_docs.md)


## V

### `Value`

```
            std::string str = "year";
            data_block.AppendValue(0, Value::MakeVarchar(str));
            data_block.AppendValue(1, Value::Mak...
```

[↑ Back to docs](date_part_functions_ut_cpp_docs.md)

### `Varchar`

```

        DataType data_type1(LogicalType::kVarchar);
        DataType data_type2(LogicalType::kDate);
```

[↑ Back to docs](date_part_functions_ut_cpp_docs.md)

### `Version`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](date_part_functions_ut_cpp_docs.md)

### `value`

```
import :logger;
import :default_values;
import :value;
```

[↑ Back to docs](date_part_functions_ut_cpp_docs.md)

### `vector`

```
import :column_expression;
import :column_vector;
import :data_block;
```

[↑ Back to docs](date_part_functions_ut_cpp_docs.md)


## W

### `WARRANTIES`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](date_part_functions_ut_cpp_docs.md)

### `WITHOUT`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](date_part_functions_ut_cpp_docs.md)

### `with`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](date_part_functions_ut_cpp_docs.md)

### `writing`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](date_part_functions_ut_cpp_docs.md)

### `www`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](date_part_functions_ut_cpp_docs.md)


## Y

### `You`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](date_part_functions_ut_cpp_docs.md)

### `year`

```
        for (size_t i = 0; i < row_count; ++i) {
            std::string str = "year";
            data_block.AppendValue(0, Value::MakeVarchar(str));
```

[↑ Back to docs](date_part_functions_ut_cpp_docs.md)

### `you`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](date_part_functions_ut_cpp_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
