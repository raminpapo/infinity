# Keywords Index: varchar_cast_ut.cpp

**Source:** `src/unit_test/function/cast/varchar_cast_ut.cpp`
**Total Keywords:** 147

---


## A

### `ANY`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](varchar_cast_ut_cpp_docs.md)

### `All`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](varchar_cast_ut_cpp_docs.md)

### `Apache`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](varchar_cast_ut_cpp_docs.md)

### `AppendValue`

```
        Value v = Value::MakeVarchar(s1);
        input_column_vector->AppendValue(v);

```

[↑ Back to docs](varchar_cast_ut_cpp_docs.md)

### `abc`

```

        s1 = "abc";
        {
```

[↑ Back to docs](varchar_cast_ut_cpp_docs.md)

### `aggregate_function`

```
import :function_set;
import :aggregate_function_set;
import :aggregate_function;
```

[↑ Back to docs](varchar_cast_ut_cpp_docs.md)

### `aggregate_function_set`

```
import :function_set;
import :aggregate_function_set;
import :aggregate_function;
```

[↑ Back to docs](varchar_cast_ut_cpp_docs.md)

### `agreed`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](varchar_cast_ut_cpp_docs.md)

### `and`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](varchar_cast_ut_cpp_docs.md)

### `apache`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](varchar_cast_ut_cpp_docs.md)

### `applicable`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](varchar_cast_ut_cpp_docs.md)


## B

### `BASIS`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](varchar_cast_ut_cpp_docs.md)

### `BaseTest`

```
using namespace infinity;
class VarcharCastTest : public BaseTest {};

```

[↑ Back to docs](varchar_cast_ut_cpp_docs.md)

### `BigIntT`

```

        BigIntT target{0};
        bool result = TryCastVarcharVector::Run(varchar_ptr[0], input_column_vector.get(), target);
```

[↑ Back to docs](varchar_cast_ut_cpp_docs.md)

### `BooleanT`

```

            BooleanT target{false};
            bool result = TryCastVarchar::Run(v1, target);
```

[↑ Back to docs](varchar_cast_ut_cpp_docs.md)

### `base_test`

```

import :ut.base_test;
import :infinity_exception;
```

[↑ Back to docs](varchar_cast_ut_cpp_docs.md)

### `bool`

```
            BooleanT target{false};
            bool result = TryCastVarchar::Run(v1, target);
            EXPECT_TRUE(target);
```

[↑ Back to docs](varchar_cast_ut_cpp_docs.md)

### `buffer_`

```

        VarcharT *varchar_ptr = (VarcharT *)(input_column_vector->buffer_.get()->GetDataMut());

```

[↑ Back to docs](varchar_cast_ut_cpp_docs.md)


## C

### `CONDITIONS`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](varchar_cast_ut_cpp_docs.md)

### `Case`

```

        // Case 1
        std::string s1 = "100";
```

[↑ Back to docs](varchar_cast_ut_cpp_docs.md)

### `ColumnVector`

```
        std::shared_ptr<DataType> source_type = std::make_shared<DataType>(LogicalType::kVarchar);
        std::shared_ptr<ColumnVector> input_column_...
```

[↑ Back to docs](varchar_cast_ut_cpp_docs.md)

### `Copyright`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](varchar_cast_ut_cpp_docs.md)

### `class`

```
using namespace infinity;
class VarcharCastTest : public BaseTest {};

```

[↑ Back to docs](varchar_cast_ut_cpp_docs.md)

### `column_expression`

```
import :function;
import :column_expression;
import :value;
```

[↑ Back to docs](varchar_cast_ut_cpp_docs.md)

### `column_vector`

```
import :infinity_exception;
import :column_vector;
import :function_set;
```

[↑ Back to docs](varchar_cast_ut_cpp_docs.md)

### `compliance`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](varchar_cast_ut_cpp_docs.md)

### `const`

```

void InitVarcharAsInline(VarcharT &varchar, const std::string_view sv) {
    varchar.length_ = sv.size();
```

[↑ Back to docs](varchar_cast_ut_cpp_docs.md)

### `copy`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](varchar_cast_ut_cpp_docs.md)


## D

### `DataType`

```

        DataType source_type(LogicalType::kVarchar);
        std::string s1 = "true";
```

[↑ Back to docs](varchar_cast_ut_cpp_docs.md)

### `DoubleT`

```

        DoubleT target{0};
        bool result = TryCastVarcharVector::Run(varchar_ptr[0], input_column_vector.get(), target);
```

[↑ Back to docs](varchar_cast_ut_cpp_docs.md)

### `data`

```
import :default_values;
import :data_block;
import :varchar_cast;
```

[↑ Back to docs](varchar_cast_ut_cpp_docs.md)

### `data_`

```
import :default_values;
import :data_block;
import :varchar_cast;
```

[↑ Back to docs](varchar_cast_ut_cpp_docs.md)

### `data_block`

```
import :default_values;
import :data_block;
import :varchar_cast;
```

[↑ Back to docs](varchar_cast_ut_cpp_docs.md)

### `data_type`

```
import logical_type;
import data_type;
import logical_type;
```

[↑ Back to docs](varchar_cast_ut_cpp_docs.md)

### `default_values`

```
import :value;
import :default_values;
import :data_block;
```

[↑ Back to docs](varchar_cast_ut_cpp_docs.md)

### `distributed`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](varchar_cast_ut_cpp_docs.md)


## E

### `EXPECT_EQ`

```
            InitVarcharAsInline(v1, s1);
            EXPECT_EQ(v1.length_, s1.length());
            EXPECT_EQ(v1.ToString(), s1);
```

[↑ Back to docs](varchar_cast_ut_cpp_docs.md)

### `EXPECT_FALSE`

```
            bool result = TryCastVarchar::Run(v1, target);
            EXPECT_FALSE(target);
            EXPECT_TRUE(result);
```

[↑ Back to docs](varchar_cast_ut_cpp_docs.md)

### `EXPECT_FLOAT_EQ`

```
        EXPECT_TRUE(result);
        EXPECT_FLOAT_EQ(target, 100.01);

```

[↑ Back to docs](varchar_cast_ut_cpp_docs.md)

### `EXPECT_TRUE`

```
            bool result = TryCastVarchar::Run(v1, target);
            EXPECT_TRUE(target);
            EXPECT_TRUE(result);
```

[↑ Back to docs](varchar_cast_ut_cpp_docs.md)

### `either`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](varchar_cast_ut_cpp_docs.md)

### `else`

```
        std::memcpy(varchar.short_.data_, sv.data(), sv.size());
    } else {
        UnrecoverableError("Varchar length is too long");
```

[↑ Back to docs](varchar_cast_ut_cpp_docs.md)

### `except`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](varchar_cast_ut_cpp_docs.md)

### `express`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](varchar_cast_ut_cpp_docs.md)


## F

### `FloatT`

```

        FloatT target{0};
        bool result = TryCastVarcharVector::Run(varchar_ptr[0], input_column_vector.get(), target);
```

[↑ Back to docs](varchar_cast_ut_cpp_docs.md)

### `false`

```

            BooleanT target{false};
            bool result = TryCastVarchar::Run(v1, target);
```

[↑ Back to docs](varchar_cast_ut_cpp_docs.md)

### `falsk`

```

        s1 = "falsk";
        {
```

[↑ Back to docs](varchar_cast_ut_cpp_docs.md)

### `file`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](varchar_cast_ut_cpp_docs.md)

### `for`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](varchar_cast_ut_cpp_docs.md)

### `function`

```
import :column_vector;
import :function_set;
import :aggregate_function_set;
```

[↑ Back to docs](varchar_cast_ut_cpp_docs.md)

### `function_set`

```
import :column_vector;
import :function_set;
import :aggregate_function_set;
```

[↑ Back to docs](varchar_cast_ut_cpp_docs.md)


## G

### `GetDataMut`

```

        VarcharT *varchar_ptr = (VarcharT *)(input_column_vector->buffer_.get()->GetDataMut());

```

[↑ Back to docs](varchar_cast_ut_cpp_docs.md)

### `get`

```

            BooleanT target{false};
            bool result = TryCastVarchar::Run(v1, target);
```

[↑ Back to docs](varchar_cast_ut_cpp_docs.md)

### `global_resource_usage`

```

import global_resource_usage;
import internal_types;
```

[↑ Back to docs](varchar_cast_ut_cpp_docs.md)

### `governing`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](varchar_cast_ut_cpp_docs.md)

### `gtest_expand`

```

#include "unit_test/gtest_expand.h"

```

[↑ Back to docs](varchar_cast_ut_cpp_docs.md)


## H

### `https`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](varchar_cast_ut_cpp_docs.md)


## I

### `Inc`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](varchar_cast_ut_cpp_docs.md)

### `InfiniFlow`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](varchar_cast_ut_cpp_docs.md)

### `InitVarcharAsInline`

```

void InitVarcharAsInline(VarcharT &varchar, const std::string_view sv) {
    varchar.length_ = sv.size();
```

[↑ Back to docs](varchar_cast_ut_cpp_docs.md)

### `Initialize`

```
        std::shared_ptr<ColumnVector> input_column_vector = std::make_shared<ColumnVector>(source_type);
        input_column_vector->Initialize();

```

[↑ Back to docs](varchar_cast_ut_cpp_docs.md)

### `implied`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](varchar_cast_ut_cpp_docs.md)

### `import`

```

import :ut.base_test;
import :infinity_exception;
```

[↑ Back to docs](varchar_cast_ut_cpp_docs.md)

### `include`

```

#include "unit_test/gtest_expand.h"

```

[↑ Back to docs](varchar_cast_ut_cpp_docs.md)

### `infinity`

```

module infinity_core:ut.varchar_cast;

```

[↑ Back to docs](varchar_cast_ut_cpp_docs.md)

### `infinity_context`

```
import :logger;
import :infinity_context;
import :infinity_exception;
```

[↑ Back to docs](varchar_cast_ut_cpp_docs.md)

### `infinity_core`

```

module infinity_core:ut.varchar_cast;

```

[↑ Back to docs](varchar_cast_ut_cpp_docs.md)

### `infinity_exception`

```
import :ut.base_test;
import :infinity_exception;
import third_party;
```

[↑ Back to docs](varchar_cast_ut_cpp_docs.md)

### `input_column_vector`

```
        std::shared_ptr<DataType> source_type = std::make_shared<DataType>(LogicalType::kVarchar);
        std::shared_ptr<ColumnVector> input_column_...
```

[↑ Back to docs](varchar_cast_ut_cpp_docs.md)

### `internal_types`

```
import global_resource_usage;
import internal_types;
import logical_type;
```

[↑ Back to docs](varchar_cast_ut_cpp_docs.md)


## K

### `KIND`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](varchar_cast_ut_cpp_docs.md)


## L

### `LICENSE`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](varchar_cast_ut_cpp_docs.md)

### `License`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](varchar_cast_ut_cpp_docs.md)

### `Licensed`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](varchar_cast_ut_cpp_docs.md)

### `LogicalType`

```

        DataType source_type(LogicalType::kVarchar);
        std::string s1 = "true";
```

[↑ Back to docs](varchar_cast_ut_cpp_docs.md)

### `language`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](varchar_cast_ut_cpp_docs.md)

### `law`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](varchar_cast_ut_cpp_docs.md)

### `length`

```
void InitVarcharAsInline(VarcharT &varchar, const std::string_view sv) {
    varchar.length_ = sv.size();
    if (sv.size() <= VARCHAR_INLINE_LEN) {
```

[↑ Back to docs](varchar_cast_ut_cpp_docs.md)

### `length_`

```
void InitVarcharAsInline(VarcharT &varchar, const std::string_view sv) {
    varchar.length_ = sv.size();
    if (sv.size() <= VARCHAR_INLINE_LEN) {
```

[↑ Back to docs](varchar_cast_ut_cpp_docs.md)

### `licenses`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](varchar_cast_ut_cpp_docs.md)

### `limitations`

```
// See the License for the specific language governing permissions and
// limitations under the License.

```

[↑ Back to docs](varchar_cast_ut_cpp_docs.md)

### `logger`

```
import third_party;
import :logger;
import :infinity_context;
```

[↑ Back to docs](varchar_cast_ut_cpp_docs.md)

### `logical_type`

```
import internal_types;
import logical_type;
import data_type;
```

[↑ Back to docs](varchar_cast_ut_cpp_docs.md)

### `long`

```
    } else {
        UnrecoverableError("Varchar length is too long");
    }
```

[↑ Back to docs](varchar_cast_ut_cpp_docs.md)


## M

### `MakeVarchar`

```
        std::string s1 = "100";
        Value v = Value::MakeVarchar(s1);
        input_column_vector->AppendValue(v);
```

[↑ Back to docs](varchar_cast_ut_cpp_docs.md)

### `make_shared`

```
    {
        std::shared_ptr<DataType> source_type = std::make_shared<DataType>(LogicalType::kVarchar);
        std::shared_ptr<ColumnVector> input_c...
```

[↑ Back to docs](varchar_cast_ut_cpp_docs.md)

### `may`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](varchar_cast_ut_cpp_docs.md)

### `memcpy`

```
    if (sv.size() <= VARCHAR_INLINE_LEN) {
        std::memcpy(varchar.short_.data_, sv.data(), sv.size());
    } else {
```

[↑ Back to docs](varchar_cast_ut_cpp_docs.md)

### `module`

```

module;

```

[↑ Back to docs](varchar_cast_ut_cpp_docs.md)


## N

### `namespace`

```

using namespace infinity;
class VarcharCastTest : public BaseTest {};
```

[↑ Back to docs](varchar_cast_ut_cpp_docs.md)

### `not`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](varchar_cast_ut_cpp_docs.md)


## O

### `obtain`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](varchar_cast_ut_cpp_docs.md)

### `org`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](varchar_cast_ut_cpp_docs.md)


## P

### `permissions`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](varchar_cast_ut_cpp_docs.md)

### `public`

```
using namespace infinity;
class VarcharCastTest : public BaseTest {};

```

[↑ Back to docs](varchar_cast_ut_cpp_docs.md)


## R

### `Run`

```
            BooleanT target{false};
            bool result = TryCastVarchar::Run(v1, target);
            EXPECT_TRUE(target);
```

[↑ Back to docs](varchar_cast_ut_cpp_docs.md)

### `required`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](varchar_cast_ut_cpp_docs.md)

### `reserved`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](varchar_cast_ut_cpp_docs.md)

### `result`

```
            BooleanT target{false};
            bool result = TryCastVarchar::Run(v1, target);
            EXPECT_TRUE(target);
```

[↑ Back to docs](varchar_cast_ut_cpp_docs.md)

### `rights`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](varchar_cast_ut_cpp_docs.md)


## S

### `See`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](varchar_cast_ut_cpp_docs.md)

### `shared_ptr`

```
    {
        std::shared_ptr<DataType> source_type = std::make_shared<DataType>(LogicalType::kVarchar);
        std::shared_ptr<ColumnVector> input_c...
```

[↑ Back to docs](varchar_cast_ut_cpp_docs.md)

### `short_`

```
    if (sv.size() <= VARCHAR_INLINE_LEN) {
        std::memcpy(varchar.short_.data_, sv.data(), sv.size());
    } else {
```

[↑ Back to docs](varchar_cast_ut_cpp_docs.md)

### `size`

```
void InitVarcharAsInline(VarcharT &varchar, const std::string_view sv) {
    varchar.length_ = sv.size();
    if (sv.size() <= VARCHAR_INLINE_LEN) {
```

[↑ Back to docs](varchar_cast_ut_cpp_docs.md)

### `software`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](varchar_cast_ut_cpp_docs.md)

### `source_type`

```

        DataType source_type(LogicalType::kVarchar);
        std::string s1 = "true";
```

[↑ Back to docs](varchar_cast_ut_cpp_docs.md)

### `specific`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](varchar_cast_ut_cpp_docs.md)

### `std`

```

void InitVarcharAsInline(VarcharT &varchar, const std::string_view sv) {
    varchar.length_ = sv.size();
```

[↑ Back to docs](varchar_cast_ut_cpp_docs.md)

### `string`

```

void InitVarcharAsInline(VarcharT &varchar, const std::string_view sv) {
    varchar.length_ = sv.size();
```

[↑ Back to docs](varchar_cast_ut_cpp_docs.md)

### `string_view`

```

void InitVarcharAsInline(VarcharT &varchar, const std::string_view sv) {
    varchar.length_ = sv.size();
```

[↑ Back to docs](varchar_cast_ut_cpp_docs.md)


## T

### `TEST_F`

```

TEST_F(VarcharCastTest, varchar_cast0) {
    {
```

[↑ Back to docs](varchar_cast_ut_cpp_docs.md)

### `TinyIntT`

```

            TinyIntT target{0};
            bool result = TryCastVarchar::Run(v1, target);
```

[↑ Back to docs](varchar_cast_ut_cpp_docs.md)

### `ToString`

```
            EXPECT_EQ(v1.length_, s1.length());
            EXPECT_EQ(v1.ToString(), s1);

```

[↑ Back to docs](varchar_cast_ut_cpp_docs.md)

### `TryCastVarchar`

```
            BooleanT target{false};
            bool result = TryCastVarchar::Run(v1, target);
            EXPECT_TRUE(target);
```

[↑ Back to docs](varchar_cast_ut_cpp_docs.md)

### `TryCastVarcharVector`

```
        BigIntT target{0};
        bool result = TryCastVarcharVector::Run(varchar_ptr[0], input_column_vector.get(), target);
        EXPECT_TRUE(res...
```

[↑ Back to docs](varchar_cast_ut_cpp_docs.md)

### `target`

```

            BooleanT target{false};
            bool result = TryCastVarchar::Run(v1, target);
```

[↑ Back to docs](varchar_cast_ut_cpp_docs.md)

### `the`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](varchar_cast_ut_cpp_docs.md)

### `third_party`

```
import :infinity_exception;
import third_party;
import :logger;
```

[↑ Back to docs](varchar_cast_ut_cpp_docs.md)

### `this`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](varchar_cast_ut_cpp_docs.md)

### `too`

```
    } else {
        UnrecoverableError("Varchar length is too long");
    }
```

[↑ Back to docs](varchar_cast_ut_cpp_docs.md)

### `true`

```
        DataType source_type(LogicalType::kVarchar);
        std::string s1 = "true";

```

[↑ Back to docs](varchar_cast_ut_cpp_docs.md)


## U

### `Unless`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](varchar_cast_ut_cpp_docs.md)

### `UnrecoverableError`

```
    } else {
        UnrecoverableError("Varchar length is too long");
    }
```

[↑ Back to docs](varchar_cast_ut_cpp_docs.md)

### `under`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](varchar_cast_ut_cpp_docs.md)

### `unit_test`

```

#include "unit_test/gtest_expand.h"

```

[↑ Back to docs](varchar_cast_ut_cpp_docs.md)

### `use`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](varchar_cast_ut_cpp_docs.md)

### `using`

```

using namespace infinity;
class VarcharCastTest : public BaseTest {};
```

[↑ Back to docs](varchar_cast_ut_cpp_docs.md)


## V

### `VARCHAR_INLINE_LEN`

```
    varchar.length_ = sv.size();
    if (sv.size() <= VARCHAR_INLINE_LEN) {
        std::memcpy(varchar.short_.data_, sv.data(), sv.size());
```

[↑ Back to docs](varchar_cast_ut_cpp_docs.md)

### `Value`

```
        std::string s1 = "100";
        Value v = Value::MakeVarchar(s1);
        input_column_vector->AppendValue(v);
```

[↑ Back to docs](varchar_cast_ut_cpp_docs.md)

### `Varchar`

```
using namespace infinity;
class VarcharCastTest : public BaseTest {};

```

[↑ Back to docs](varchar_cast_ut_cpp_docs.md)

### `VarcharCastTest`

```
using namespace infinity;
class VarcharCastTest : public BaseTest {};

```

[↑ Back to docs](varchar_cast_ut_cpp_docs.md)

### `VarcharT`

```

void InitVarcharAsInline(VarcharT &varchar, const std::string_view sv) {
    varchar.length_ = sv.size();
```

[↑ Back to docs](varchar_cast_ut_cpp_docs.md)

### `Version`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](varchar_cast_ut_cpp_docs.md)

### `value`

```
import :column_expression;
import :value;
import :default_values;
```

[↑ Back to docs](varchar_cast_ut_cpp_docs.md)

### `varchar`

```

module infinity_core:ut.varchar_cast;

```

[↑ Back to docs](varchar_cast_ut_cpp_docs.md)

### `varchar_cast`

```

module infinity_core:ut.varchar_cast;

```

[↑ Back to docs](varchar_cast_ut_cpp_docs.md)

### `varchar_cast0`

```

TEST_F(VarcharCastTest, varchar_cast0) {
    {
```

[↑ Back to docs](varchar_cast_ut_cpp_docs.md)

### `varchar_cast1`

```

TEST_F(VarcharCastTest, varchar_cast1) {
    using namespace infinity;
```

[↑ Back to docs](varchar_cast_ut_cpp_docs.md)

### `varchar_ptr`

```

        VarcharT *varchar_ptr = (VarcharT *)(input_column_vector->buffer_.get()->GetDataMut());

```

[↑ Back to docs](varchar_cast_ut_cpp_docs.md)

### `void`

```

void InitVarcharAsInline(VarcharT &varchar, const std::string_view sv) {
    varchar.length_ = sv.size();
```

[↑ Back to docs](varchar_cast_ut_cpp_docs.md)


## W

### `WARRANTIES`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](varchar_cast_ut_cpp_docs.md)

### `WITHOUT`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](varchar_cast_ut_cpp_docs.md)

### `with`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](varchar_cast_ut_cpp_docs.md)

### `writing`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](varchar_cast_ut_cpp_docs.md)

### `www`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](varchar_cast_ut_cpp_docs.md)


## Y

### `You`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](varchar_cast_ut_cpp_docs.md)

### `you`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](varchar_cast_ut_cpp_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
