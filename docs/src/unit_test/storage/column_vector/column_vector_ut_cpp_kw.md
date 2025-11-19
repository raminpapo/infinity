# Keywords Index: column_vector_ut.cpp

**Source:** `src/unit_test/storage/column_vector/column_vector_ut.cpp`
**Total Keywords:** 145

---


## A

### `ANY`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](column_vector_ut_cpp_docs.md)

### `All`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](column_vector_ut_cpp_docs.md)

### `Apache`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](column_vector_ut_cpp_docs.md)

### `AppendValue`

```
            Value v = Value::MakeBool(bool(i % 2));
            column->AppendValue(v);
        }
```

[↑ Back to docs](column_vector_ut_cpp_docs.md)

### `act_size`

```
        int32_t exp_size = columns[i]->GetSizeInBytes();
        int32_t act_size;
        std::vector<char> buf(exp_size);
```

[↑ Back to docs](column_vector_ut_cpp_docs.md)

### `agreed`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](column_vector_ut_cpp_docs.md)

### `and`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](column_vector_ut_cpp_docs.md)

### `apache`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](column_vector_ut_cpp_docs.md)

### `applicable`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](column_vector_ut_cpp_docs.md)

### `are`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](column_vector_ut_cpp_docs.md)


## B

### `BASIS`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](column_vector_ut_cpp_docs.md)

### `BaseTest`

```
using namespace infinity;
class ColumnVectorTest : public BaseTest {};

```

[↑ Back to docs](column_vector_ut_cpp_docs.md)

### `BitmapInfo`

```
                ColumnVector::Make(std::make_shared<DataType>(LogicalType::kBitmap,
       BitmapInfo::Make(1024))); column->Initialize(); for (size_t...
```

[↑ Back to docs](column_vector_ut_cpp_docs.md)

### `BitmapT`

```
       BitmapInfo::Make(1024))); column->Initialize(); for (size_t i = 0; i <
       vector_size; ++i) { BitmapT bitmap; bitmap.Initialize(i + 10); fo...
```

[↑ Back to docs](column_vector_ut_cpp_docs.md)

### `base_test`

```

import :ut.base_test;
import :infinity_exception;
```

[↑ Back to docs](column_vector_ut_cpp_docs.md)

### `bitmap`

```
       BitmapInfo::Make(1024))); column->Initialize(); for (size_t i = 0; i <
       vector_size; ++i) { BitmapT bitmap; bitmap.Initialize(i + 10); fo...
```

[↑ Back to docs](column_vector_ut_cpp_docs.md)

### `bool`

```
        for (size_t i = 0; i < vector_size; ++i) {
            Value v = Value::MakeBool(bool(i % 2));
            column->AppendValue(v);
```

[↑ Back to docs](column_vector_ut_cpp_docs.md)

### `buf`

```
        int32_t act_size;
        std::vector<char> buf(exp_size);
        char *ptr = buf.data();
```

[↑ Back to docs](column_vector_ut_cpp_docs.md)


## C

### `CONDITIONS`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](column_vector_ut_cpp_docs.md)

### `ColumnVector`

```
using namespace infinity;
class ColumnVectorTest : public BaseTest {};

```

[↑ Back to docs](column_vector_ut_cpp_docs.md)

### `ColumnVectorTest`

```
using namespace infinity;
class ColumnVectorTest : public BaseTest {};

```

[↑ Back to docs](column_vector_ut_cpp_docs.md)

### `Copyright`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](column_vector_ut_cpp_docs.md)

### `char`

```
    {
        std::shared_ptr<ColumnVector> column = ColumnVector::Make(std::make_shared<DataType>(LogicalType::kVarchar));
        column->Initialize...
```

[↑ Back to docs](column_vector_ut_cpp_docs.md)

### `class`

```
using namespace infinity;
class ColumnVectorTest : public BaseTest {};

```

[↑ Back to docs](column_vector_ut_cpp_docs.md)

### `column`

```

module infinity_core:ut.column_vector;

```

[↑ Back to docs](column_vector_ut_cpp_docs.md)

### `column2`

```
        const char *ptr_r = buf.data();
        std::shared_ptr<ColumnVector> column2 = ColumnVector::ReadAdv(ptr_r, exp_size);
        act_size = ptr...
```

[↑ Back to docs](column_vector_ut_cpp_docs.md)

### `column_vector`

```

module infinity_core:ut.column_vector;

```

[↑ Back to docs](column_vector_ut_cpp_docs.md)

### `columns`

```

    std::vector<std::shared_ptr<ColumnVector>> columns;
    size_t vector_size = DEFAULT_VECTOR_SIZE / 3;
```

[↑ Back to docs](column_vector_ut_cpp_docs.md)

### `compliance`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](column_vector_ut_cpp_docs.md)

### `const`

```

        const char *ptr_r = buf.data();
        std::shared_ptr<ColumnVector> column2 = ColumnVector::ReadAdv(ptr_r, exp_size);
```

[↑ Back to docs](column_vector_ut_cpp_docs.md)

### `copy`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](column_vector_ut_cpp_docs.md)


## D

### `DEFAULT_VECTOR_SIZE`

```
    std::vector<std::shared_ptr<ColumnVector>> columns;
    size_t vector_size = DEFAULT_VECTOR_SIZE / 3;
    {
```

[↑ Back to docs](column_vector_ut_cpp_docs.md)

### `DataType`

```
    {
        std::shared_ptr<ColumnVector> column = ColumnVector::Make(std::make_shared<DataType>(LogicalType::kBoolean));
        column->Initialize...
```

[↑ Back to docs](column_vector_ut_cpp_docs.md)

### `data`

```
import logical_type;
import data_type;

```

[↑ Back to docs](column_vector_ut_cpp_docs.md)

### `data_type`

```
import logical_type;
import data_type;

```

[↑ Back to docs](column_vector_ut_cpp_docs.md)

### `default_values`

```
import :value;
import :default_values;
import :infinity_context;
```

[↑ Back to docs](column_vector_ut_cpp_docs.md)

### `distributed`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](column_vector_ut_cpp_docs.md)

### `double`

```
        for (size_t i = 0; i < vector_size; ++i) {
            Value v = Value::MakeDouble(double(i) + 0.5f);
            column->AppendValue(v);
```

[↑ Back to docs](column_vector_ut_cpp_docs.md)


## E

### `EXPECT_EQ`

```
        act_size = ptr - buf.data();
        EXPECT_EQ(act_size, exp_size);

```

[↑ Back to docs](column_vector_ut_cpp_docs.md)

### `EXPECT_NE`

```
        EXPECT_EQ(act_size, exp_size);
        EXPECT_NE(column2, nullptr);
        EXPECT_EQ(*columns[i] == *column2, true);
```

[↑ Back to docs](column_vector_ut_cpp_docs.md)

### `either`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](column_vector_ut_cpp_docs.md)

### `else`

```
       vector_size; ++i) { BitmapT bitmap; bitmap.Initialize(i + 10); for (i64 j
       = 0; j <= i; ++j) { if (j % 2 == 0) { bitmap.SetBit(j, true); ...
```

[↑ Back to docs](column_vector_ut_cpp_docs.md)

### `endif`

```
    }
#endif
    {
```

[↑ Back to docs](column_vector_ut_cpp_docs.md)

### `except`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](column_vector_ut_cpp_docs.md)

### `exp_size`

```
    for (size_t i = 0; i < columns.size(); i++) {
        int32_t exp_size = columns[i]->GetSizeInBytes();
        int32_t act_size;
```

[↑ Back to docs](column_vector_ut_cpp_docs.md)

### `express`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](column_vector_ut_cpp_docs.md)


## F

### `false`

```
       = 0; j <= i; ++j) { if (j % 2 == 0) { bitmap.SetBit(j, true); } else {
                        bitmap.SetBit(j, false);
                    }
```

[↑ Back to docs](column_vector_ut_cpp_docs.md)

### `file`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](column_vector_ut_cpp_docs.md)

### `float`

```
        for (size_t i = 0; i < vector_size; ++i) {
            Value v = Value::MakeFloat(float(i) + 0.5f);
            column->AppendValue(v);
```

[↑ Back to docs](column_vector_ut_cpp_docs.md)

### `for`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](column_vector_ut_cpp_docs.md)


## G

### `GetSizeInBytes`

```
    for (size_t i = 0; i < columns.size(); i++) {
        int32_t exp_size = columns[i]->GetSizeInBytes();
        int32_t act_size;
```

[↑ Back to docs](column_vector_ut_cpp_docs.md)

### `global_resource_usage`

```
import third_party;
import global_resource_usage;
import internal_types;
```

[↑ Back to docs](column_vector_ut_cpp_docs.md)

### `governing`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](column_vector_ut_cpp_docs.md)

### `gtest_expand`

```

#include "unit_test/gtest_expand.h"

```

[↑ Back to docs](column_vector_ut_cpp_docs.md)


## H

### `HugeIntT`

```
        for (size_t i = 0; i < vector_size; ++i) {
            Value v = Value::MakeHugeInt(HugeIntT(i, i));
            column->AppendValue(v);
```

[↑ Back to docs](column_vector_ut_cpp_docs.md)

### `https`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](column_vector_ut_cpp_docs.md)


## I

### `Inc`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](column_vector_ut_cpp_docs.md)

### `InfiniFlow`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](column_vector_ut_cpp_docs.md)

### `Initialize`

```
        std::shared_ptr<ColumnVector> column = ColumnVector::Make(std::make_shared<DataType>(LogicalType::kBoolean));
        column->Initialize();
  ...
```

[↑ Back to docs](column_vector_ut_cpp_docs.md)

### `i16`

```
        for (size_t i = 0; i < vector_size; ++i) {
            Value v = Value::MakeSmallInt(i16(i));
            column->AppendValue(v);
```

[↑ Back to docs](column_vector_ut_cpp_docs.md)

### `i32`

```
        for (size_t i = 0; i < vector_size; ++i) {
            Value v = Value::MakeInt(i32(i));
            column->AppendValue(v);
```

[↑ Back to docs](column_vector_ut_cpp_docs.md)

### `i64`

```
        for (size_t i = 0; i < vector_size; ++i) {
            Value v = Value::MakeBigInt(i64(i));
            column->AppendValue(v);
```

[↑ Back to docs](column_vector_ut_cpp_docs.md)

### `implemented`

```

    // TODO: LogicalType::kBitmap, Value::MakeBitmap are not implemented
    /*
```

[↑ Back to docs](column_vector_ut_cpp_docs.md)

### `implied`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](column_vector_ut_cpp_docs.md)

### `import`

```

import :ut.base_test;
import :infinity_exception;
```

[↑ Back to docs](column_vector_ut_cpp_docs.md)

### `include`

```

#include "unit_test/gtest_expand.h"

```

[↑ Back to docs](column_vector_ut_cpp_docs.md)

### `infinity`

```

module infinity_core:ut.column_vector;

```

[↑ Back to docs](column_vector_ut_cpp_docs.md)

### `infinity_context`

```
import :default_values;
import :infinity_context;

```

[↑ Back to docs](column_vector_ut_cpp_docs.md)

### `infinity_core`

```

module infinity_core:ut.column_vector;

```

[↑ Back to docs](column_vector_ut_cpp_docs.md)

### `infinity_exception`

```
import :ut.base_test;
import :infinity_exception;
import :logger;
```

[↑ Back to docs](column_vector_ut_cpp_docs.md)

### `int32_t`

```
    for (size_t i = 0; i < columns.size(); i++) {
        int32_t exp_size = columns[i]->GetSizeInBytes();
        int32_t act_size;
```

[↑ Back to docs](column_vector_ut_cpp_docs.md)

### `internal_types`

```
import global_resource_usage;
import internal_types;
import logical_type;
```

[↑ Back to docs](column_vector_ut_cpp_docs.md)


## K

### `KIND`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](column_vector_ut_cpp_docs.md)


## L

### `LICENSE`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](column_vector_ut_cpp_docs.md)

### `License`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](column_vector_ut_cpp_docs.md)

### `Licensed`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](column_vector_ut_cpp_docs.md)

### `LogicalType`

```
    {
        std::shared_ptr<ColumnVector> column = ColumnVector::Make(std::make_shared<DataType>(LogicalType::kBoolean));
        column->Initialize...
```

[↑ Back to docs](column_vector_ut_cpp_docs.md)

### `language`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](column_vector_ut_cpp_docs.md)

### `law`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](column_vector_ut_cpp_docs.md)

### `licenses`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](column_vector_ut_cpp_docs.md)

### `limitations`

```
// See the License for the specific language governing permissions and
// limitations under the License.

```

[↑ Back to docs](column_vector_ut_cpp_docs.md)

### `logger`

```
import :infinity_exception;
import :logger;
import :column_vector;
```

[↑ Back to docs](column_vector_ut_cpp_docs.md)

### `logical_type`

```
import internal_types;
import logical_type;
import data_type;
```

[↑ Back to docs](column_vector_ut_cpp_docs.md)


## M

### `Make`

```
    {
        std::shared_ptr<ColumnVector> column = ColumnVector::Make(std::make_shared<DataType>(LogicalType::kBoolean));
        column->Initialize...
```

[↑ Back to docs](column_vector_ut_cpp_docs.md)

### `MakeBigInt`

```
        for (size_t i = 0; i < vector_size; ++i) {
            Value v = Value::MakeBigInt(i64(i));
            column->AppendValue(v);
```

[↑ Back to docs](column_vector_ut_cpp_docs.md)

### `MakeBitmap`

```

    // TODO: LogicalType::kBitmap, Value::MakeBitmap are not implemented
    /*
```

[↑ Back to docs](column_vector_ut_cpp_docs.md)

### `MakeBool`

```
        for (size_t i = 0; i < vector_size; ++i) {
            Value v = Value::MakeBool(bool(i % 2));
            column->AppendValue(v);
```

[↑ Back to docs](column_vector_ut_cpp_docs.md)

### `MakeDouble`

```
        for (size_t i = 0; i < vector_size; ++i) {
            Value v = Value::MakeDouble(double(i) + 0.5f);
            column->AppendValue(v);
```

[↑ Back to docs](column_vector_ut_cpp_docs.md)

### `MakeFloat`

```
        for (size_t i = 0; i < vector_size; ++i) {
            Value v = Value::MakeFloat(float(i) + 0.5f);
            column->AppendValue(v);
```

[↑ Back to docs](column_vector_ut_cpp_docs.md)

### `MakeHugeInt`

```
        for (size_t i = 0; i < vector_size; ++i) {
            Value v = Value::MakeHugeInt(HugeIntT(i, i));
            column->AppendValue(v);
```

[↑ Back to docs](column_vector_ut_cpp_docs.md)

### `MakeInt`

```
        for (size_t i = 0; i < vector_size; ++i) {
            Value v = Value::MakeInt(i32(i));
            column->AppendValue(v);
```

[↑ Back to docs](column_vector_ut_cpp_docs.md)

### `MakeSmallInt`

```
        for (size_t i = 0; i < vector_size; ++i) {
            Value v = Value::MakeSmallInt(i16(i));
            column->AppendValue(v);
```

[↑ Back to docs](column_vector_ut_cpp_docs.md)

### `MakeTinyInt`

```
        for (size_t i = 0; i < vector_size; ++i) {
            Value v = Value::MakeTinyInt(i8(i));
            column->AppendValue(v);
```

[↑ Back to docs](column_vector_ut_cpp_docs.md)

### `MakeVarchar`

```
        for (size_t i = 0; i < vector_size; ++i) {
            Value v = Value::MakeVarchar(std::string(i, 'a' + i % 26));
            column->AppendV...
```

[↑ Back to docs](column_vector_ut_cpp_docs.md)

### `make_shared`

```
    {
        std::shared_ptr<ColumnVector> column = ColumnVector::Make(std::make_shared<DataType>(LogicalType::kBoolean));
        column->Initialize...
```

[↑ Back to docs](column_vector_ut_cpp_docs.md)

### `may`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](column_vector_ut_cpp_docs.md)

### `module`

```

module;

```

[↑ Back to docs](column_vector_ut_cpp_docs.md)


## N

### `namespace`

```

using namespace infinity;
class ColumnVectorTest : public BaseTest {};
```

[↑ Back to docs](column_vector_ut_cpp_docs.md)

### `not`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](column_vector_ut_cpp_docs.md)

### `nullptr`

```
        EXPECT_EQ(act_size, exp_size);
        EXPECT_NE(column2, nullptr);
        EXPECT_EQ(*columns[i] == *column2, true);
```

[↑ Back to docs](column_vector_ut_cpp_docs.md)


## O

### `obtain`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](column_vector_ut_cpp_docs.md)

### `org`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](column_vector_ut_cpp_docs.md)


## P

### `permissions`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](column_vector_ut_cpp_docs.md)

### `ptr`

```

    std::vector<std::shared_ptr<ColumnVector>> columns;
    size_t vector_size = DEFAULT_VECTOR_SIZE / 3;
```

[↑ Back to docs](column_vector_ut_cpp_docs.md)

### `ptr_r`

```

        const char *ptr_r = buf.data();
        std::shared_ptr<ColumnVector> column2 = ColumnVector::ReadAdv(ptr_r, exp_size);
```

[↑ Back to docs](column_vector_ut_cpp_docs.md)

### `public`

```
using namespace infinity;
class ColumnVectorTest : public BaseTest {};

```

[↑ Back to docs](column_vector_ut_cpp_docs.md)

### `push_back`

```
        }
        columns.push_back(column);
    }
```

[↑ Back to docs](column_vector_ut_cpp_docs.md)


## R

### `ReadAdv`

```
        const char *ptr_r = buf.data();
        std::shared_ptr<ColumnVector> column2 = ColumnVector::ReadAdv(ptr_r, exp_size);
        act_size = ptr...
```

[↑ Back to docs](column_vector_ut_cpp_docs.md)

### `ReadWrite`

```

TEST_F(ColumnVectorTest, ReadWrite) {
    using namespace infinity;
```

[↑ Back to docs](column_vector_ut_cpp_docs.md)

### `required`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](column_vector_ut_cpp_docs.md)

### `reserved`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](column_vector_ut_cpp_docs.md)

### `rights`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](column_vector_ut_cpp_docs.md)


## S

### `See`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](column_vector_ut_cpp_docs.md)

### `SetBit`

```
       vector_size; ++i) { BitmapT bitmap; bitmap.Initialize(i + 10); for (i64 j
       = 0; j <= i; ++j) { if (j % 2 == 0) { bitmap.SetBit(j, true); ...
```

[↑ Back to docs](column_vector_ut_cpp_docs.md)

### `shared_ptr`

```

    std::vector<std::shared_ptr<ColumnVector>> columns;
    size_t vector_size = DEFAULT_VECTOR_SIZE / 3;
```

[↑ Back to docs](column_vector_ut_cpp_docs.md)

### `size`

```
    std::vector<std::shared_ptr<ColumnVector>> columns;
    size_t vector_size = DEFAULT_VECTOR_SIZE / 3;
    {
```

[↑ Back to docs](column_vector_ut_cpp_docs.md)

### `size_t`

```
    std::vector<std::shared_ptr<ColumnVector>> columns;
    size_t vector_size = DEFAULT_VECTOR_SIZE / 3;
    {
```

[↑ Back to docs](column_vector_ut_cpp_docs.md)

### `software`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](column_vector_ut_cpp_docs.md)

### `specific`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](column_vector_ut_cpp_docs.md)

### `std`

```

    std::vector<std::shared_ptr<ColumnVector>> columns;
    size_t vector_size = DEFAULT_VECTOR_SIZE / 3;
```

[↑ Back to docs](column_vector_ut_cpp_docs.md)

### `string`

```
        for (size_t i = 0; i < vector_size; ++i) {
            Value v = Value::MakeVarchar(std::string(i, 'a' + i % 26));
            column->AppendV...
```

[↑ Back to docs](column_vector_ut_cpp_docs.md)


## T

### `TEST_F`

```

TEST_F(ColumnVectorTest, ReadWrite) {
    using namespace infinity;
```

[↑ Back to docs](column_vector_ut_cpp_docs.md)

### `TODO`

```

    // TODO: LogicalType::kBitmap, Value::MakeBitmap are not implemented
    /*
```

[↑ Back to docs](column_vector_ut_cpp_docs.md)

### `the`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](column_vector_ut_cpp_docs.md)

### `third_party`

```

import third_party;
import global_resource_usage;
```

[↑ Back to docs](column_vector_ut_cpp_docs.md)

### `this`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](column_vector_ut_cpp_docs.md)

### `true`

```
       vector_size; ++i) { BitmapT bitmap; bitmap.Initialize(i + 10); for (i64 j
       = 0; j <= i; ++j) { if (j % 2 == 0) { bitmap.SetBit(j, true); ...
```

[↑ Back to docs](column_vector_ut_cpp_docs.md)


## U

### `Unless`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](column_vector_ut_cpp_docs.md)

### `under`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](column_vector_ut_cpp_docs.md)

### `unit_test`

```

#include "unit_test/gtest_expand.h"

```

[↑ Back to docs](column_vector_ut_cpp_docs.md)

### `use`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](column_vector_ut_cpp_docs.md)

### `using`

```

using namespace infinity;
class ColumnVectorTest : public BaseTest {};
```

[↑ Back to docs](column_vector_ut_cpp_docs.md)


## V

### `Value`

```
        for (size_t i = 0; i < vector_size; ++i) {
            Value v = Value::MakeBool(bool(i % 2));
            column->AppendValue(v);
```

[↑ Back to docs](column_vector_ut_cpp_docs.md)

### `Version`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](column_vector_ut_cpp_docs.md)

### `value`

```
import :column_vector;
import :value;
import :default_values;
```

[↑ Back to docs](column_vector_ut_cpp_docs.md)

### `vector`

```

module infinity_core:ut.column_vector;

```

[↑ Back to docs](column_vector_ut_cpp_docs.md)

### `vector_size`

```
    std::vector<std::shared_ptr<ColumnVector>> columns;
    size_t vector_size = DEFAULT_VECTOR_SIZE / 3;
    {
```

[↑ Back to docs](column_vector_ut_cpp_docs.md)


## W

### `WARRANTIES`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](column_vector_ut_cpp_docs.md)

### `WITHOUT`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](column_vector_ut_cpp_docs.md)

### `WriteAdv`

```

        columns[i]->WriteAdv(ptr);
        act_size = ptr - buf.data();
```

[↑ Back to docs](column_vector_ut_cpp_docs.md)

### `with`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](column_vector_ut_cpp_docs.md)

### `writing`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](column_vector_ut_cpp_docs.md)

### `www`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](column_vector_ut_cpp_docs.md)


## Y

### `You`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](column_vector_ut_cpp_docs.md)

### `you`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](column_vector_ut_cpp_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
