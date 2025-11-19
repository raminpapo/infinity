# Keywords Index: column_vector_date_time_ut.cpp

**Source:** `src/unit_test/storage/column_vector/column_vector_date_time_ut.cpp`
**Total Keywords:** 186

---


## A

### `ANY`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](column_vector_date_time_ut_cpp_docs.md)

### `All`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](column_vector_date_time_ut_cpp_docs.md)

### `Apache`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](column_vector_date_time_ut_cpp_docs.md)

### `Append`

```
        auto v = Value::MakeDate(date);
        column_vector.AppendValue(v);
        auto vx = column_vector.GetValueByIndex(i);
```

[↑ Back to docs](column_vector_date_time_ut_cpp_docs.md)

### `AppendByPtr`

```
        DateT date(static_cast<i32>(i));
        column_vector.AppendByPtr((char *)(&date));
        auto vx = column_vector.GetValueByIndex(i);
```

[↑ Back to docs](column_vector_date_time_ut_cpp_docs.md)

### `AppendValue`

```
        auto v = Value::MakeDate(date);
        column_vector.AppendValue(v);
        auto vx = column_vector.GetValueByIndex(i);
```

[↑ Back to docs](column_vector_date_time_ut_cpp_docs.md)

### `agreed`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](column_vector_date_time_ut_cpp_docs.md)

### `and`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](column_vector_date_time_ut_cpp_docs.md)

### `apache`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](column_vector_date_time_ut_cpp_docs.md)

### `applicable`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](column_vector_date_time_ut_cpp_docs.md)

### `auto`

```

    auto data_type = std::make_shared<DataType>(LogicalType::kDate);
    ColumnVector column_vector(data_type);
```

[↑ Back to docs](column_vector_date_time_ut_cpp_docs.md)


## B

### `BASIS`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](column_vector_date_time_ut_cpp_docs.md)

### `BaseTest`

```

class ColumnVectorDateTimeTest : public BaseTest {
    void SetUp() override {
```

[↑ Back to docs](column_vector_date_time_ut_cpp_docs.md)

### `base_test`

```

import :ut.base_test;
import :infinity_exception;
```

[↑ Back to docs](column_vector_date_time_ut_cpp_docs.md)

### `buffer_`

```
    EXPECT_EQ(column_vector.data_type(), data_type);
    EXPECT_EQ(column_vector.buffer_->buffer_type_, VectorBufferType::kStandard);

```

[↑ Back to docs](column_vector_date_time_ut_cpp_docs.md)

### `buffer_type_`

```
    EXPECT_EQ(column_vector.data_type(), data_type);
    EXPECT_EQ(column_vector.buffer_->buffer_type_, VectorBufferType::kStandard);

```

[↑ Back to docs](column_vector_date_time_ut_cpp_docs.md)


## C

### `CONDITIONS`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](column_vector_date_time_ut_cpp_docs.md)

### `ColumnVector`

```

class ColumnVectorDateTimeTest : public BaseTest {
    void SetUp() override {
```

[↑ Back to docs](column_vector_date_time_ut_cpp_docs.md)

### `ColumnVectorDateTimeTest`

```

class ColumnVectorDateTimeTest : public BaseTest {
    void SetUp() override {
```

[↑ Back to docs](column_vector_date_time_ut_cpp_docs.md)

### `ColumnVectorType`

```

    EXPECT_THROW_WITHOUT_STACKTRACE(column_vector.SetVectorType(ColumnVectorType::kFlat), UnrecoverableException);

```

[↑ Back to docs](column_vector_date_time_ut_cpp_docs.md)

### `Copyright`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](column_vector_date_time_ut_cpp_docs.md)

### `capacity`

```

    EXPECT_EQ(column_vector.capacity(), u64(DEFAULT_VECTOR_SIZE));
    EXPECT_EQ(column_vector.Size(), 0u);
```

[↑ Back to docs](column_vector_date_time_ut_cpp_docs.md)

### `char`

```
        DateT date(static_cast<i32>(i));
        column_vector.AppendByPtr((char *)(&date));
        auto vx = column_vector.GetValueByIndex(i);
```

[↑ Back to docs](column_vector_date_time_ut_cpp_docs.md)

### `class`

```

class ColumnVectorDateTimeTest : public BaseTest {
    void SetUp() override {
```

[↑ Back to docs](column_vector_date_time_ut_cpp_docs.md)

### `clone_column_vector`

```

    ColumnVector clone_column_vector(data_type);
    clone_column_vector.ShallowCopy(column_vector);
```

[↑ Back to docs](column_vector_date_time_ut_cpp_docs.md)

### `col_tinyint`

```
    EXPECT_EQ(column_vector.Size(), 0u);
    //    EXPECT_EQ(col_tinyint.data_type_size_, 0);
    EXPECT_NE(column_vector.buffer_, nullptr);
```

[↑ Back to docs](column_vector_date_time_ut_cpp_docs.md)

### `column_constant`

```

    ColumnVector column_constant(data_type);
    for (i64 i = 0; i < DEFAULT_VECTOR_SIZE; ++i) {
```

[↑ Back to docs](column_vector_date_time_ut_cpp_docs.md)

### `column_vector`

```

module infinity_core:ut.column_vector_date_time;

```

[↑ Back to docs](column_vector_date_time_ut_cpp_docs.md)

### `column_vector_date_time`

```

module infinity_core:ut.column_vector_date_time;

```

[↑ Back to docs](column_vector_date_time_ut_cpp_docs.md)

### `compilation_config`

```
import data_type;
import compilation_config;

```

[↑ Back to docs](column_vector_date_time_ut_cpp_docs.md)

### `compliance`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](column_vector_date_time_ut_cpp_docs.md)

### `contant_date`

```

TEST_F(ColumnVectorDateTimeTest, contant_date) {

```

[↑ Back to docs](column_vector_date_time_ut_cpp_docs.md)

### `contant_datetime`

```

TEST_F(ColumnVectorDateTimeTest, contant_datetime) {

```

[↑ Back to docs](column_vector_date_time_ut_cpp_docs.md)

### `contant_flat`

```

TEST_F(ColumnVectorDateTimeTest, contant_flat) {

```

[↑ Back to docs](column_vector_date_time_ut_cpp_docs.md)

### `contant_time`

```

TEST_F(ColumnVectorDateTimeTest, contant_time) {

```

[↑ Back to docs](column_vector_date_time_ut_cpp_docs.md)

### `contant_timestamp`

```

TEST_F(ColumnVectorDateTimeTest, contant_timestamp) {

```

[↑ Back to docs](column_vector_date_time_ut_cpp_docs.md)

### `copy`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](column_vector_date_time_ut_cpp_docs.md)

### `count`

```
    i64 end_idx = 3 * DEFAULT_VECTOR_SIZE / 4;
    i64 count = end_idx - start_idx;
    target_column_vector.Initialize(column_vector, start_idx, end_...
```

[↑ Back to docs](column_vector_date_time_ut_cpp_docs.md)


## D

### `DEFAULT_VECTOR_SIZE`

```

    EXPECT_EQ(column_vector.capacity(), u64(DEFAULT_VECTOR_SIZE));
    EXPECT_EQ(column_vector.Size(), 0u);
```

[↑ Back to docs](column_vector_date_time_ut_cpp_docs.md)

### `DataType`

```

    auto data_type = std::make_shared<DataType>(LogicalType::kDate);
    ColumnVector column_vector(data_type);
```

[↑ Back to docs](column_vector_date_time_ut_cpp_docs.md)

### `DateT`

```

class ColumnVectorDateTimeTest : public BaseTest {
    void SetUp() override {
```

[↑ Back to docs](column_vector_date_time_ut_cpp_docs.md)

### `DateTimeT`

```

class ColumnVectorDateTimeTest : public BaseTest {
    void SetUp() override {
```

[↑ Back to docs](column_vector_date_time_ut_cpp_docs.md)

### `data`

```
import logical_type;
import data_type;
import compilation_config;
```

[↑ Back to docs](column_vector_date_time_ut_cpp_docs.md)

### `data_type`

```
import logical_type;
import data_type;
import compilation_config;
```

[↑ Back to docs](column_vector_date_time_ut_cpp_docs.md)

### `data_type_size_`

```
    EXPECT_THROW_WITHOUT_STACKTRACE(column_vector.GetValueByIndex(0), UnrecoverableException);
    EXPECT_EQ(column_vector.data_type_size_, 4u);
    E...
```

[↑ Back to docs](column_vector_date_time_ut_cpp_docs.md)

### `date`

```

module infinity_core:ut.column_vector_date_time;

```

[↑ Back to docs](column_vector_date_time_ut_cpp_docs.md)

### `date_column_slice_init`

```

TEST_F(ColumnVectorDateTimeTest, date_column_slice_init) {
    using namespace infinity;
```

[↑ Back to docs](column_vector_date_time_ut_cpp_docs.md)

### `date_column_vector_select`

```

TEST_F(ColumnVectorDateTimeTest, date_column_vector_select) {
    using namespace infinity;
```

[↑ Back to docs](column_vector_date_time_ut_cpp_docs.md)

### `datetime`

```

TEST_F(ColumnVectorDateTimeTest, flat_datetime) {
    using namespace infinity;
```

[↑ Back to docs](column_vector_date_time_ut_cpp_docs.md)

### `datetime_column_slice_init`

```

TEST_F(ColumnVectorDateTimeTest, datetime_column_slice_init) {
    using namespace infinity;
```

[↑ Back to docs](column_vector_date_time_ut_cpp_docs.md)

### `datetime_column_vector_select`

```

TEST_F(ColumnVectorDateTimeTest, datetime_column_vector_select) {
    using namespace infinity;
```

[↑ Back to docs](column_vector_date_time_ut_cpp_docs.md)

### `default_values`

```
import :value;
import :default_values;
import third_party;
```

[↑ Back to docs](column_vector_date_time_ut_cpp_docs.md)

### `distributed`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](column_vector_date_time_ut_cpp_docs.md)


## E

### `EXPECT_EQ`

```

    EXPECT_EQ(column_vector.capacity(), u64(DEFAULT_VECTOR_SIZE));
    EXPECT_EQ(column_vector.Size(), 0u);
```

[↑ Back to docs](column_vector_date_time_ut_cpp_docs.md)

### `EXPECT_NE`

```
    EXPECT_EQ(column_vector.data_type_size_, 4u);
    EXPECT_NE(column_vector.data(), nullptr);
    EXPECT_EQ(column_vector.vector_type(), ColumnVecto...
```

[↑ Back to docs](column_vector_date_time_ut_cpp_docs.md)

### `EXPECT_THROW_WITHOUT_STACKTRACE`

```

    EXPECT_THROW_WITHOUT_STACKTRACE(column_vector.SetVectorType(ColumnVectorType::kFlat), UnrecoverableException);

```

[↑ Back to docs](column_vector_date_time_ut_cpp_docs.md)

### `EXPECT_TRUE`

```
    EXPECT_NE(column_vector.nulls_ptr_, nullptr);
    EXPECT_TRUE(column_vector.initialized);

```

[↑ Back to docs](column_vector_date_time_ut_cpp_docs.md)

### `either`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](column_vector_date_time_ut_cpp_docs.md)

### `end_idx`

```
    i64 start_idx = DEFAULT_VECTOR_SIZE / 4;
    i64 end_idx = 3 * DEFAULT_VECTOR_SIZE / 4;
    i64 count = end_idx - start_idx;
```

[↑ Back to docs](column_vector_date_time_ut_cpp_docs.md)

### `except`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](column_vector_date_time_ut_cpp_docs.md)

### `express`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](column_vector_date_time_ut_cpp_docs.md)


## F

### `Finalize`

```
        column_constant.SetValueByIndex(0, column_vector.GetValueByIndex(i));
        column_constant.Finalize(1);
        auto vx = column_constant.G...
```

[↑ Back to docs](column_vector_date_time_ut_cpp_docs.md)

### `false`

```
    EXPECT_NE(column_vector.data(), nullptr);
    EXPECT_EQ(column_vector.initialized, false);

```

[↑ Back to docs](column_vector_date_time_ut_cpp_docs.md)

### `file`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](column_vector_date_time_ut_cpp_docs.md)

### `flat_date`

```

TEST_F(ColumnVectorDateTimeTest, flat_date) {
    using namespace infinity;
```

[↑ Back to docs](column_vector_date_time_ut_cpp_docs.md)

### `flat_datetime`

```

TEST_F(ColumnVectorDateTimeTest, flat_datetime) {
    using namespace infinity;
```

[↑ Back to docs](column_vector_date_time_ut_cpp_docs.md)

### `flat_interval`

```

TEST_F(ColumnVectorDateTimeTest, flat_interval) {
    using namespace infinity;
```

[↑ Back to docs](column_vector_date_time_ut_cpp_docs.md)

### `flat_time`

```

TEST_F(ColumnVectorDateTimeTest, flat_time) {
    using namespace infinity;
```

[↑ Back to docs](column_vector_date_time_ut_cpp_docs.md)

### `flat_timestamp`

```

TEST_F(ColumnVectorDateTimeTest, flat_timestamp) {
    using namespace infinity;
```

[↑ Back to docs](column_vector_date_time_ut_cpp_docs.md)

### `for`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](column_vector_date_time_ut_cpp_docs.md)


## G

### `GetValueByIndex`

```

    EXPECT_THROW_WITHOUT_STACKTRACE(column_vector.GetValueByIndex(0), UnrecoverableException);
    EXPECT_EQ(column_vector.data_type_size_, 4u);
```

[↑ Back to docs](column_vector_date_time_ut_cpp_docs.md)

### `global_resource_usage`

```

import global_resource_usage;
import internal_types;
```

[↑ Back to docs](column_vector_date_time_ut_cpp_docs.md)

### `governing`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](column_vector_date_time_ut_cpp_docs.md)

### `gtest_expand`

```

#include "unit_test/gtest_expand.h"

```

[↑ Back to docs](column_vector_date_time_ut_cpp_docs.md)


## H

### `https`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](column_vector_date_time_ut_cpp_docs.md)


## I

### `Inc`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](column_vector_date_time_ut_cpp_docs.md)

### `InfiniFlow`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](column_vector_date_time_ut_cpp_docs.md)

### `Initialize`

```
        logger_config.log_level_ = LogLevel::kOff;
        Logger::Initialize(logger_config);
    }
```

[↑ Back to docs](column_vector_date_time_ut_cpp_docs.md)

### `IntervalT`

```
    for (i64 i = 0; i < DEFAULT_VECTOR_SIZE; ++i) {
        IntervalT interval;
        interval.value = static_cast<i32>(i);
```

[↑ Back to docs](column_vector_date_time_ut_cpp_docs.md)

### `i32`

```
    for (i64 i = 0; i < DEFAULT_VECTOR_SIZE; ++i) {
        DateT date(static_cast<i32>(i));
        auto v = Value::MakeDate(date);
```

[↑ Back to docs](column_vector_date_time_ut_cpp_docs.md)

### `i64`

```

    for (i64 i = 0; i < DEFAULT_VECTOR_SIZE; ++i) {
        DateT date(static_cast<i32>(i));
```

[↑ Back to docs](column_vector_date_time_ut_cpp_docs.md)

### `idx`

```
    input_select.Initialize(DEFAULT_VECTOR_SIZE / 2);
    for (size_t idx = 0; idx < DEFAULT_VECTOR_SIZE / 2; ++idx) {
        input_select.Append(idx...
```

[↑ Back to docs](column_vector_date_time_ut_cpp_docs.md)

### `implied`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](column_vector_date_time_ut_cpp_docs.md)

### `import`

```

import :ut.base_test;
import :infinity_exception;
```

[↑ Back to docs](column_vector_date_time_ut_cpp_docs.md)

### `include`

```

#include "unit_test/gtest_expand.h"

```

[↑ Back to docs](column_vector_date_time_ut_cpp_docs.md)

### `infinity`

```

module infinity_core:ut.column_vector_date_time;

```

[↑ Back to docs](column_vector_date_time_ut_cpp_docs.md)

### `infinity_context`

```
import :vector_buffer;
import :infinity_context;

```

[↑ Back to docs](column_vector_date_time_ut_cpp_docs.md)

### `infinity_core`

```

module infinity_core:ut.column_vector_date_time;

```

[↑ Back to docs](column_vector_date_time_ut_cpp_docs.md)

### `infinity_exception`

```
import :ut.base_test;
import :infinity_exception;
import :logger;
```

[↑ Back to docs](column_vector_date_time_ut_cpp_docs.md)

### `initialized`

```
    EXPECT_NE(column_vector.nulls_ptr_, nullptr);
    EXPECT_TRUE(column_vector.initialized);

```

[↑ Back to docs](column_vector_date_time_ut_cpp_docs.md)

### `input_select`

```

    Selection input_select;
    input_select.Initialize(DEFAULT_VECTOR_SIZE / 2);
```

[↑ Back to docs](column_vector_date_time_ut_cpp_docs.md)

### `internal_types`

```
import global_resource_usage;
import internal_types;
import logical_type;
```

[↑ Back to docs](column_vector_date_time_ut_cpp_docs.md)

### `interval`

```

TEST_F(ColumnVectorDateTimeTest, flat_interval) {
    using namespace infinity;
```

[↑ Back to docs](column_vector_date_time_ut_cpp_docs.md)

### `interval_column_slice_init`

```

TEST_F(ColumnVectorDateTimeTest, interval_column_slice_init) {
    using namespace infinity;
```

[↑ Back to docs](column_vector_date_time_ut_cpp_docs.md)

### `interval_column_vector_select`

```

TEST_F(ColumnVectorDateTimeTest, interval_column_vector_select) {
    using namespace infinity;
```

[↑ Back to docs](column_vector_date_time_ut_cpp_docs.md)


## K

### `KIND`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](column_vector_date_time_ut_cpp_docs.md)


## L

### `LICENSE`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](column_vector_date_time_ut_cpp_docs.md)

### `License`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](column_vector_date_time_ut_cpp_docs.md)

### `Licensed`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](column_vector_date_time_ut_cpp_docs.md)

### `LogLevel`

```
        LoggerConfig logger_config;
        logger_config.log_level_ = LogLevel::kOff;
        Logger::Initialize(logger_config);
```

[↑ Back to docs](column_vector_date_time_ut_cpp_docs.md)

### `Logger`

```

        LoggerConfig logger_config;
        logger_config.log_level_ = LogLevel::kOff;
```

[↑ Back to docs](column_vector_date_time_ut_cpp_docs.md)

### `LoggerConfig`

```

        LoggerConfig logger_config;
        logger_config.log_level_ = LogLevel::kOff;
```

[↑ Back to docs](column_vector_date_time_ut_cpp_docs.md)

### `LogicalType`

```

    auto data_type = std::make_shared<DataType>(LogicalType::kDate);
    ColumnVector column_vector(data_type);
```

[↑ Back to docs](column_vector_date_time_ut_cpp_docs.md)

### `language`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](column_vector_date_time_ut_cpp_docs.md)

### `law`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](column_vector_date_time_ut_cpp_docs.md)

### `licenses`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](column_vector_date_time_ut_cpp_docs.md)

### `limitations`

```
// See the License for the specific language governing permissions and
// limitations under the License.

```

[↑ Back to docs](column_vector_date_time_ut_cpp_docs.md)

### `log_level_`

```
        LoggerConfig logger_config;
        logger_config.log_level_ = LogLevel::kOff;
        Logger::Initialize(logger_config);
```

[↑ Back to docs](column_vector_date_time_ut_cpp_docs.md)

### `logger`

```
import :infinity_exception;
import :logger;
import :column_vector;
```

[↑ Back to docs](column_vector_date_time_ut_cpp_docs.md)

### `logger_config`

```

        LoggerConfig logger_config;
        logger_config.log_level_ = LogLevel::kOff;
```

[↑ Back to docs](column_vector_date_time_ut_cpp_docs.md)

### `logical_type`

```
import internal_types;
import logical_type;
import data_type;
```

[↑ Back to docs](column_vector_date_time_ut_cpp_docs.md)


## M

### `MakeDate`

```
        DateT date(static_cast<i32>(i));
        auto v = Value::MakeDate(date);
        column_vector.AppendValue(v);
```

[↑ Back to docs](column_vector_date_time_ut_cpp_docs.md)

### `MakeDateTime`

```
        DateTimeT datetime(static_cast<i32>(i), static_cast<i32>(i));
        Value v = Value::MakeDateTime(datetime);
        column_vector.AppendVal...
```

[↑ Back to docs](column_vector_date_time_ut_cpp_docs.md)

### `MakeInterval`

```
        interval.value = static_cast<i32>(i);
        Value v = Value::MakeInterval(interval);
        column_vector.AppendValue(v);
```

[↑ Back to docs](column_vector_date_time_ut_cpp_docs.md)

### `MakeTime`

```
        TimeT time(static_cast<i32>(i));
        auto v = Value::MakeTime(time);
        column_vector.AppendValue(v);
```

[↑ Back to docs](column_vector_date_time_ut_cpp_docs.md)

### `MakeTimestamp`

```
        TimestampT timestamp(static_cast<i32>(i), static_cast<i32>(i));
        Value v = Value::MakeTimestamp(timestamp);
        column_vector.Appen...
```

[↑ Back to docs](column_vector_date_time_ut_cpp_docs.md)

### `make_shared`

```

    auto data_type = std::make_shared<DataType>(LogicalType::kDate);
    ColumnVector column_vector(data_type);
```

[↑ Back to docs](column_vector_date_time_ut_cpp_docs.md)

### `may`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](column_vector_date_time_ut_cpp_docs.md)

### `module`

```

module;

```

[↑ Back to docs](column_vector_date_time_ut_cpp_docs.md)


## N

### `namespace`

```

using namespace infinity;

```

[↑ Back to docs](column_vector_date_time_ut_cpp_docs.md)

### `not`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](column_vector_date_time_ut_cpp_docs.md)

### `nullptr`

```
    EXPECT_EQ(column_vector.data_type_size_, 4u);
    EXPECT_NE(column_vector.data(), nullptr);
    EXPECT_EQ(column_vector.vector_type(), ColumnVecto...
```

[↑ Back to docs](column_vector_date_time_ut_cpp_docs.md)

### `nulls_ptr_`

```
    EXPECT_NE(column_vector.buffer_, nullptr);
    EXPECT_NE(column_vector.nulls_ptr_, nullptr);
    EXPECT_TRUE(column_vector.initialized);
```

[↑ Back to docs](column_vector_date_time_ut_cpp_docs.md)


## O

### `obtain`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](column_vector_date_time_ut_cpp_docs.md)

### `org`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](column_vector_date_time_ut_cpp_docs.md)

### `override`

```
class ColumnVectorDateTimeTest : public BaseTest {
    void SetUp() override {
        using namespace infinity;
```

[↑ Back to docs](column_vector_date_time_ut_cpp_docs.md)


## P

### `permissions`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](column_vector_date_time_ut_cpp_docs.md)

### `public`

```

class ColumnVectorDateTimeTest : public BaseTest {
    void SetUp() override {
```

[↑ Back to docs](column_vector_date_time_ut_cpp_docs.md)


## R

### `Reset`

```

    column_vector.Reset();
    EXPECT_EQ(column_vector.capacity(), 0u);
```

[↑ Back to docs](column_vector_date_time_ut_cpp_docs.md)

### `required`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](column_vector_date_time_ut_cpp_docs.md)

### `reserved`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](column_vector_date_time_ut_cpp_docs.md)

### `rights`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](column_vector_date_time_ut_cpp_docs.md)


## S

### `See`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](column_vector_date_time_ut_cpp_docs.md)

### `Selection`

```

    Selection input_select;
    input_select.Initialize(DEFAULT_VECTOR_SIZE / 2);
```

[↑ Back to docs](column_vector_date_time_ut_cpp_docs.md)

### `SetUp`

```
class ColumnVectorDateTimeTest : public BaseTest {
    void SetUp() override {
        using namespace infinity;
```

[↑ Back to docs](column_vector_date_time_ut_cpp_docs.md)

### `SetValueByIndex`

```
        column_constant.Initialize(ColumnVectorType::kConstant, DEFAULT_VECTOR_SIZE);
        column_constant.SetValueByIndex(0, column_vector.GetValu...
```

[↑ Back to docs](column_vector_date_time_ut_cpp_docs.md)

### `SetVectorType`

```

    EXPECT_THROW_WITHOUT_STACKTRACE(column_vector.SetVectorType(ColumnVectorType::kFlat), UnrecoverableException);

```

[↑ Back to docs](column_vector_date_time_ut_cpp_docs.md)

### `ShallowCopy`

```
    ColumnVector clone_column_vector(data_type);
    clone_column_vector.ShallowCopy(column_vector);
    EXPECT_EQ(column_vector.Size(), clone_column_...
```

[↑ Back to docs](column_vector_date_time_ut_cpp_docs.md)

### `Shutdown`

```

        Logger::Shutdown();
    }
```

[↑ Back to docs](column_vector_date_time_ut_cpp_docs.md)

### `Size`

```
    EXPECT_EQ(column_vector.capacity(), u64(DEFAULT_VECTOR_SIZE));
    EXPECT_EQ(column_vector.Size(), 0u);

```

[↑ Back to docs](column_vector_date_time_ut_cpp_docs.md)

### `selection`

```
import third_party;
import :selection;
import :vector_buffer;
```

[↑ Back to docs](column_vector_date_time_ut_cpp_docs.md)

### `shared_ptr`

```

    std::shared_ptr<DataType> data_type = std::make_shared<DataType>(LogicalType::kTime);
    ColumnVector column_vector(data_type);
```

[↑ Back to docs](column_vector_date_time_ut_cpp_docs.md)

### `size_t`

```
    input_select.Initialize(DEFAULT_VECTOR_SIZE / 2);
    for (size_t idx = 0; idx < DEFAULT_VECTOR_SIZE / 2; ++idx) {
        input_select.Append(idx...
```

[↑ Back to docs](column_vector_date_time_ut_cpp_docs.md)

### `software`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](column_vector_date_time_ut_cpp_docs.md)

### `specific`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](column_vector_date_time_ut_cpp_docs.md)

### `src_idx`

```
    for (i64 i = 0; i < count; ++i) {
        i64 src_idx = start_idx + i;
        Value vx = target_column_vector.GetValueByIndex(i);
```

[↑ Back to docs](column_vector_date_time_ut_cpp_docs.md)

### `start_idx`

```
    ColumnVector target_column_vector(data_type);
    i64 start_idx = DEFAULT_VECTOR_SIZE / 4;
    i64 end_idx = 3 * DEFAULT_VECTOR_SIZE / 4;
```

[↑ Back to docs](column_vector_date_time_ut_cpp_docs.md)

### `static_cast`

```
    for (i64 i = 0; i < DEFAULT_VECTOR_SIZE; ++i) {
        DateT date(static_cast<i32>(i));
        auto v = Value::MakeDate(date);
```

[↑ Back to docs](column_vector_date_time_ut_cpp_docs.md)

### `std`

```

    auto data_type = std::make_shared<DataType>(LogicalType::kDate);
    ColumnVector column_vector(data_type);
```

[↑ Back to docs](column_vector_date_time_ut_cpp_docs.md)


## T

### `TEST_F`

```

TEST_F(ColumnVectorDateTimeTest, flat_date) {
    using namespace infinity;
```

[↑ Back to docs](column_vector_date_time_ut_cpp_docs.md)

### `TearDown`

```

    void TearDown() override {
        using namespace infinity;
```

[↑ Back to docs](column_vector_date_time_ut_cpp_docs.md)

### `TimeT`

```

class ColumnVectorDateTimeTest : public BaseTest {
    void SetUp() override {
```

[↑ Back to docs](column_vector_date_time_ut_cpp_docs.md)

### `TimestampT`

```
    for (i64 i = 0; i < DEFAULT_VECTOR_SIZE; ++i) {
        TimestampT timestamp(static_cast<i32>(i), static_cast<i32>(i));
        Value v = Value::M...
```

[↑ Back to docs](column_vector_date_time_ut_cpp_docs.md)

### `target_column_vector`

```

    ColumnVector target_column_vector(data_type);
    target_column_vector.Initialize(column_vector, input_select);
```

[↑ Back to docs](column_vector_date_time_ut_cpp_docs.md)

### `the`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](column_vector_date_time_ut_cpp_docs.md)

### `third_party`

```
import :default_values;
import third_party;
import :selection;
```

[↑ Back to docs](column_vector_date_time_ut_cpp_docs.md)

### `this`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](column_vector_date_time_ut_cpp_docs.md)

### `time`

```

module infinity_core:ut.column_vector_date_time;

```

[↑ Back to docs](column_vector_date_time_ut_cpp_docs.md)

### `time_column_slice_init`

```

TEST_F(ColumnVectorDateTimeTest, time_column_slice_init) {
    using namespace infinity;
```

[↑ Back to docs](column_vector_date_time_ut_cpp_docs.md)

### `time_column_vector_select`

```

TEST_F(ColumnVectorDateTimeTest, time_column_vector_select) {
    using namespace infinity;
```

[↑ Back to docs](column_vector_date_time_ut_cpp_docs.md)

### `timestamp`

```

TEST_F(ColumnVectorDateTimeTest, flat_timestamp) {
    using namespace infinity;
```

[↑ Back to docs](column_vector_date_time_ut_cpp_docs.md)

### `timestamp_column_slice_init`

```

TEST_F(ColumnVectorDateTimeTest, timestamp_column_slice_init) {
    using namespace infinity;
```

[↑ Back to docs](column_vector_date_time_ut_cpp_docs.md)

### `timestamp_column_vector_select`

```

TEST_F(ColumnVectorDateTimeTest, timestamp_column_vector_select) {
    using namespace infinity;
```

[↑ Back to docs](column_vector_date_time_ut_cpp_docs.md)

### `type`

```
import global_resource_usage;
import internal_types;
import logical_type;
```

[↑ Back to docs](column_vector_date_time_ut_cpp_docs.md)


## U

### `Unless`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](column_vector_date_time_ut_cpp_docs.md)

### `UnrecoverableException`

```

    EXPECT_THROW_WITHOUT_STACKTRACE(column_vector.SetVectorType(ColumnVectorType::kFlat), UnrecoverableException);

```

[↑ Back to docs](column_vector_date_time_ut_cpp_docs.md)

### `u64`

```

    EXPECT_EQ(column_vector.capacity(), u64(DEFAULT_VECTOR_SIZE));
    EXPECT_EQ(column_vector.Size(), 0u);
```

[↑ Back to docs](column_vector_date_time_ut_cpp_docs.md)

### `under`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](column_vector_date_time_ut_cpp_docs.md)

### `unit_test`

```

#include "unit_test/gtest_expand.h"

```

[↑ Back to docs](column_vector_date_time_ut_cpp_docs.md)

### `use`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](column_vector_date_time_ut_cpp_docs.md)

### `using`

```

using namespace infinity;

```

[↑ Back to docs](column_vector_date_time_ut_cpp_docs.md)


## V

### `Value`

```

    EXPECT_THROW_WITHOUT_STACKTRACE(column_vector.GetValueByIndex(0), UnrecoverableException);
    EXPECT_EQ(column_vector.data_type_size_, 4u);
```

[↑ Back to docs](column_vector_date_time_ut_cpp_docs.md)

### `VectorBufferType`

```
    EXPECT_EQ(column_vector.data_type(), data_type);
    EXPECT_EQ(column_vector.buffer_->buffer_type_, VectorBufferType::kStandard);

```

[↑ Back to docs](column_vector_date_time_ut_cpp_docs.md)

### `Version`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](column_vector_date_time_ut_cpp_docs.md)

### `value`

```
import :column_vector;
import :value;
import :default_values;
```

[↑ Back to docs](column_vector_date_time_ut_cpp_docs.md)

### `value_`

```
        EXPECT_EQ(vx.type().type(), LogicalType::kDate);
        EXPECT_EQ(vx.value_.date.value, static_cast<i32>(i));
        EXPECT_THROW_WITHOUT_ST...
```

[↑ Back to docs](column_vector_date_time_ut_cpp_docs.md)

### `vector_buffer`

```
import :selection;
import :vector_buffer;
import :infinity_context;
```

[↑ Back to docs](column_vector_date_time_ut_cpp_docs.md)

### `vector_type`

```
    EXPECT_NE(column_vector.data(), nullptr);
    EXPECT_EQ(column_vector.vector_type(), ColumnVectorType::kFlat);
    EXPECT_EQ(column_vector.data_ty...
```

[↑ Back to docs](column_vector_date_time_ut_cpp_docs.md)

### `void`

```
class ColumnVectorDateTimeTest : public BaseTest {
    void SetUp() override {
        using namespace infinity;
```

[↑ Back to docs](column_vector_date_time_ut_cpp_docs.md)


## W

### `WARRANTIES`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](column_vector_date_time_ut_cpp_docs.md)

### `WITHOUT`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](column_vector_date_time_ut_cpp_docs.md)

### `with`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](column_vector_date_time_ut_cpp_docs.md)

### `writing`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](column_vector_date_time_ut_cpp_docs.md)

### `www`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](column_vector_date_time_ut_cpp_docs.md)


## Y

### `You`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](column_vector_date_time_ut_cpp_docs.md)

### `you`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](column_vector_date_time_ut_cpp_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
