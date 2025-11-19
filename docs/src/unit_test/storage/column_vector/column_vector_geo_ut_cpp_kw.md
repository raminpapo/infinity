# Keywords Index: column_vector_geo_ut.cpp

**Source:** `src/unit_test/storage/column_vector/column_vector_geo_ut.cpp`
**Total Keywords:** 219

---


## A

### `ANY`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](column_vector_geo_ut_cpp_docs.md)

### `All`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](column_vector_geo_ut_cpp_docs.md)

### `Apache`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](column_vector_geo_ut_cpp_docs.md)

### `Append`

```
        Value v = Value::MakePoint(point);
        column_vector.AppendValue(v);
        Value vx = column_vector.GetValueByIndex(i);
```

[↑ Back to docs](column_vector_geo_ut_cpp_docs.md)

### `AppendByPtr`

```
        PointT point(static_cast<f64>(i) + 0.5f, static_cast<f64>(i) - 0.8f);
        column_vector.AppendByPtr((char *)(&point));
        Value vx = ...
```

[↑ Back to docs](column_vector_geo_ut_cpp_docs.md)

### `AppendValue`

```
        Value v = Value::MakePoint(point);
        column_vector.AppendValue(v);
        Value vx = column_vector.GetValueByIndex(i);
```

[↑ Back to docs](column_vector_geo_ut_cpp_docs.md)

### `agreed`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](column_vector_geo_ut_cpp_docs.md)

### `and`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](column_vector_geo_ut_cpp_docs.md)

### `apache`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](column_vector_geo_ut_cpp_docs.md)

### `applicable`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](column_vector_geo_ut_cpp_docs.md)

### `are`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](column_vector_geo_ut_cpp_docs.md)

### `auto`

```
    column_vector.Reserve(DEFAULT_VECTOR_SIZE - 1);
    auto tmp_ptr = column_vector.data();
    EXPECT_EQ(column_vector.capacity(), (u64)DEFAULT_VECT...
```

[↑ Back to docs](column_vector_geo_ut_cpp_docs.md)


## B

### `BASIS`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](column_vector_geo_ut_cpp_docs.md)

### `BaseTest`

```

class ColumnVectorGeoTest : public BaseTest {
    void SetUp() override {
```

[↑ Back to docs](column_vector_geo_ut_cpp_docs.md)

### `BoxT`

```
        PointT p2(static_cast<f64>(i) - 5.3f, static_cast<f64>(i) + 7.9f);
        BoxT box(p1, p2);
        Value v = Value::MakeBox(box);
```

[↑ Back to docs](column_vector_geo_ut_cpp_docs.md)

### `base_test`

```

import :ut.base_test;
import :infinity_exception;
```

[↑ Back to docs](column_vector_geo_ut_cpp_docs.md)

### `bounding_box`

```
        Value vx = column_vector.GetValueByIndex(i);
        BoxT bounding_box(PointT(static_cast<f64>(i) + 0.1f, static_cast<f64>(i) - 0.3f),
       ...
```

[↑ Back to docs](column_vector_geo_ut_cpp_docs.md)

### `box`

```

TEST_F(ColumnVectorGeoTest, flat_box) {
    using namespace infinity;
```

[↑ Back to docs](column_vector_geo_ut_cpp_docs.md)

### `box_column_slice_init`

```

TEST_F(ColumnVectorGeoTest, box_column_slice_init) {
    using namespace infinity;
```

[↑ Back to docs](column_vector_geo_ut_cpp_docs.md)

### `box_column_vector_select`

```

TEST_F(ColumnVectorGeoTest, box_column_vector_select) {
    using namespace infinity;
```

[↑ Back to docs](column_vector_geo_ut_cpp_docs.md)

### `buffer_`

```
    EXPECT_EQ(column_vector.data_type(), data_type);
    EXPECT_EQ(column_vector.buffer_->buffer_type_, VectorBufferType::kStandard);

```

[↑ Back to docs](column_vector_geo_ut_cpp_docs.md)

### `buffer_type_`

```
    EXPECT_EQ(column_vector.data_type(), data_type);
    EXPECT_EQ(column_vector.buffer_->buffer_type_, VectorBufferType::kStandard);

```

[↑ Back to docs](column_vector_geo_ut_cpp_docs.md)


## C

### `CONDITIONS`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](column_vector_geo_ut_cpp_docs.md)

### `CircleT`

```
        f64 r = static_cast<f64>(i) + 7.9f;
        CircleT circle(p1, r);
        Value v = Value::MakeCircle(circle);
```

[↑ Back to docs](column_vector_geo_ut_cpp_docs.md)

### `ColumnVector`

```

class ColumnVectorGeoTest : public BaseTest {
    void SetUp() override {
```

[↑ Back to docs](column_vector_geo_ut_cpp_docs.md)

### `ColumnVectorGeoTest`

```

class ColumnVectorGeoTest : public BaseTest {
    void SetUp() override {
```

[↑ Back to docs](column_vector_geo_ut_cpp_docs.md)

### `ColumnVectorType`

```

    EXPECT_THROW_WITHOUT_STACKTRACE(column_vector.SetVectorType(ColumnVectorType::kFlat), UnrecoverableException);

```

[↑ Back to docs](column_vector_geo_ut_cpp_docs.md)

### `Copyright`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](column_vector_geo_ut_cpp_docs.md)

### `capacity`

```

    EXPECT_EQ(column_vector.capacity(), u64(DEFAULT_VECTOR_SIZE));
    EXPECT_EQ(column_vector.Size(), 0u);
```

[↑ Back to docs](column_vector_geo_ut_cpp_docs.md)

### `center`

```
        EXPECT_EQ(vx.type().type(), LogicalType::kCircle);
        EXPECT_FLOAT_EQ(vx.value_.circle.center.x, static_cast<f64>(i) + 0.5f);
        EXP...
```

[↑ Back to docs](column_vector_geo_ut_cpp_docs.md)

### `char`

```
        PointT point(static_cast<f64>(i) + 0.5f, static_cast<f64>(i) - 0.8f);
        column_vector.AppendByPtr((char *)(&point));
        Value vx = ...
```

[↑ Back to docs](column_vector_geo_ut_cpp_docs.md)

### `circle`

```

TEST_F(ColumnVectorGeoTest, flat_circle) {
    using namespace infinity;
```

[↑ Back to docs](column_vector_geo_ut_cpp_docs.md)

### `circle_column_slice_init`

```

TEST_F(ColumnVectorGeoTest, circle_column_slice_init) {
    using namespace infinity;
```

[↑ Back to docs](column_vector_geo_ut_cpp_docs.md)

### `circle_column_vector_select`

```

TEST_F(ColumnVectorGeoTest, circle_column_vector_select) {
    using namespace infinity;
```

[↑ Back to docs](column_vector_geo_ut_cpp_docs.md)

### `class`

```

class ColumnVectorGeoTest : public BaseTest {
    void SetUp() override {
```

[↑ Back to docs](column_vector_geo_ut_cpp_docs.md)

### `clone_column_vector`

```

    ColumnVector clone_column_vector(data_type);
    clone_column_vector.ShallowCopy(column_vector);
```

[↑ Back to docs](column_vector_geo_ut_cpp_docs.md)

### `closed`

```
        EXPECT_EQ(vx.value_.path.point_count, 4);
        EXPECT_EQ(vx.value_.path.closed, 0);
        EXPECT_EQ(*((PointT *)(vx.value_.path.ptr)), p1...
```

[↑ Back to docs](column_vector_geo_ut_cpp_docs.md)

### `column_constant`

```

    ColumnVector column_constant(data_type);
    for (i64 i = 0; i < DEFAULT_VECTOR_SIZE; ++i) {
```

[↑ Back to docs](column_vector_geo_ut_cpp_docs.md)

### `column_vector`

```

module infinity_core:ut.column_vector_geo;

```

[↑ Back to docs](column_vector_geo_ut_cpp_docs.md)

### `column_vector_geo`

```

module infinity_core:ut.column_vector_geo;

```

[↑ Back to docs](column_vector_geo_ut_cpp_docs.md)

### `compilation_config`

```
import data_type;
import compilation_config;

```

[↑ Back to docs](column_vector_geo_ut_cpp_docs.md)

### `compliance`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](column_vector_geo_ut_cpp_docs.md)

### `contant_box`

```

TEST_F(ColumnVectorGeoTest, contant_box) {

```

[↑ Back to docs](column_vector_geo_ut_cpp_docs.md)

### `contant_circle`

```

TEST_F(ColumnVectorGeoTest, contant_circle) {

```

[↑ Back to docs](column_vector_geo_ut_cpp_docs.md)

### `contant_line`

```

TEST_F(ColumnVectorGeoTest, contant_line) {

```

[↑ Back to docs](column_vector_geo_ut_cpp_docs.md)

### `contant_line_seg`

```

TEST_F(ColumnVectorGeoTest, contant_line_seg) {

```

[↑ Back to docs](column_vector_geo_ut_cpp_docs.md)

### `contant_path`

```

TEST_F(ColumnVectorGeoTest, contant_path) {

```

[↑ Back to docs](column_vector_geo_ut_cpp_docs.md)

### `contant_point`

```

TEST_F(ColumnVectorGeoTest, contant_point) {

```

[↑ Back to docs](column_vector_geo_ut_cpp_docs.md)

### `contant_polygon`

```

TEST_F(ColumnVectorGeoTest, contant_polygon) {

```

[↑ Back to docs](column_vector_geo_ut_cpp_docs.md)

### `copy`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](column_vector_geo_ut_cpp_docs.md)

### `count`

```
    i64 end_idx = 3 * DEFAULT_VECTOR_SIZE / 4;
    i64 count = end_idx - start_idx;
    target_column_vector.Initialize(column_vector, start_idx, end_...
```

[↑ Back to docs](column_vector_geo_ut_cpp_docs.md)


## D

### `DEFAULT_VECTOR_SIZE`

```

    EXPECT_EQ(column_vector.capacity(), u64(DEFAULT_VECTOR_SIZE));
    EXPECT_EQ(column_vector.Size(), 0u);
```

[↑ Back to docs](column_vector_geo_ut_cpp_docs.md)

### `DataType`

```

    std::shared_ptr<DataType> data_type = std::make_shared<DataType>(LogicalType::kPoint);
    ColumnVector column_vector(data_type);
```

[↑ Back to docs](column_vector_geo_ut_cpp_docs.md)

### `data`

```
import logical_type;
import data_type;
import compilation_config;
```

[↑ Back to docs](column_vector_geo_ut_cpp_docs.md)

### `data_type`

```
import logical_type;
import data_type;
import compilation_config;
```

[↑ Back to docs](column_vector_geo_ut_cpp_docs.md)

### `data_type_size_`

```
    EXPECT_THROW_WITHOUT_STACKTRACE(column_vector.GetValueByIndex(0), UnrecoverableException);
    EXPECT_EQ(column_vector.data_type_size_, 16u);
    ...
```

[↑ Back to docs](column_vector_geo_ut_cpp_docs.md)

### `default_values`

```
import :value;
import :default_values;
import third_party;
```

[↑ Back to docs](column_vector_geo_ut_cpp_docs.md)

### `distributed`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](column_vector_geo_ut_cpp_docs.md)


## E

### `EXPECT_DOUBLE_EQ`

```
        EXPECT_EQ(*((PointT *)(vx.value_.polygon.ptr) + 3), p4);
        EXPECT_DOUBLE_EQ(vx.value_.polygon.bounding_box.upper_left.x, bounding_box.up...
```

[↑ Back to docs](column_vector_geo_ut_cpp_docs.md)

### `EXPECT_EQ`

```

    EXPECT_EQ(column_vector.capacity(), u64(DEFAULT_VECTOR_SIZE));
    EXPECT_EQ(column_vector.Size(), 0u);
```

[↑ Back to docs](column_vector_geo_ut_cpp_docs.md)

### `EXPECT_FLOAT_EQ`

```
        EXPECT_EQ(vx.type().type(), LogicalType::kPoint);
        EXPECT_FLOAT_EQ(vx.value_.point.x, static_cast<f64>(i) + 0.5f);
        EXPECT_FLOAT...
```

[↑ Back to docs](column_vector_geo_ut_cpp_docs.md)

### `EXPECT_NE`

```
    EXPECT_EQ(column_vector.data_type_size_, 16u);
    EXPECT_NE(column_vector.data(), nullptr);
    EXPECT_EQ(column_vector.vector_type(), ColumnVect...
```

[↑ Back to docs](column_vector_geo_ut_cpp_docs.md)

### `EXPECT_THROW_WITHOUT_STACKTRACE`

```

    EXPECT_THROW_WITHOUT_STACKTRACE(column_vector.SetVectorType(ColumnVectorType::kFlat), UnrecoverableException);

```

[↑ Back to docs](column_vector_geo_ut_cpp_docs.md)

### `EXPECT_TRUE`

```
    EXPECT_NE(column_vector.nulls_ptr_, nullptr);
    EXPECT_TRUE(column_vector.initialized);

```

[↑ Back to docs](column_vector_geo_ut_cpp_docs.md)

### `either`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](column_vector_geo_ut_cpp_docs.md)

### `end_idx`

```
    i64 start_idx = DEFAULT_VECTOR_SIZE / 4;
    i64 end_idx = 3 * DEFAULT_VECTOR_SIZE / 4;
    i64 count = end_idx - start_idx;
```

[↑ Back to docs](column_vector_geo_ut_cpp_docs.md)

### `endif`

```
}
#endif

```

[↑ Back to docs](column_vector_geo_ut_cpp_docs.md)

### `except`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](column_vector_geo_ut_cpp_docs.md)

### `express`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](column_vector_geo_ut_cpp_docs.md)


## F

### `Finalize`

```
        column_constant.SetValueByIndex(0, column_vector.GetValueByIndex(i));
        column_constant.Finalize(1);

```

[↑ Back to docs](column_vector_geo_ut_cpp_docs.md)

### `f64`

```
    for (i64 i = 0; i < DEFAULT_VECTOR_SIZE; ++i) {
        PointT point(static_cast<f64>(i) + 0.5f, static_cast<f64>(i) - 0.8f);
        Value v = Va...
```

[↑ Back to docs](column_vector_geo_ut_cpp_docs.md)

### `false`

```
    EXPECT_NE(column_vector.data(), nullptr);
    EXPECT_EQ(column_vector.initialized, false);

```

[↑ Back to docs](column_vector_geo_ut_cpp_docs.md)

### `file`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](column_vector_geo_ut_cpp_docs.md)

### `flat_box`

```

TEST_F(ColumnVectorGeoTest, flat_box) {
    using namespace infinity;
```

[↑ Back to docs](column_vector_geo_ut_cpp_docs.md)

### `flat_circle`

```

TEST_F(ColumnVectorGeoTest, flat_circle) {
    using namespace infinity;
```

[↑ Back to docs](column_vector_geo_ut_cpp_docs.md)

### `flat_line`

```

TEST_F(ColumnVectorGeoTest, flat_line) {
    using namespace infinity;
```

[↑ Back to docs](column_vector_geo_ut_cpp_docs.md)

### `flat_line_seg`

```

TEST_F(ColumnVectorGeoTest, flat_line_seg) {
    using namespace infinity;
```

[↑ Back to docs](column_vector_geo_ut_cpp_docs.md)

### `flat_path`

```
#if 0
TEST_F(ColumnVectorGeoTest, flat_path) {

```

[↑ Back to docs](column_vector_geo_ut_cpp_docs.md)

### `flat_point`

```

TEST_F(ColumnVectorGeoTest, flat_point) {
    using namespace infinity;
```

[↑ Back to docs](column_vector_geo_ut_cpp_docs.md)

### `flat_polygon`

```

TEST_F(ColumnVectorGeoTest, flat_polygon) {

```

[↑ Back to docs](column_vector_geo_ut_cpp_docs.md)

### `for`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](column_vector_geo_ut_cpp_docs.md)


## G

### `GetValueByIndex`

```

    EXPECT_THROW_WITHOUT_STACKTRACE(column_vector.GetValueByIndex(0), UnrecoverableException);
    EXPECT_EQ(column_vector.data_type_size_, 16u);
```

[↑ Back to docs](column_vector_geo_ut_cpp_docs.md)

### `global_resource_usage`

```

import global_resource_usage;
import internal_types;
```

[↑ Back to docs](column_vector_geo_ut_cpp_docs.md)

### `governing`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](column_vector_geo_ut_cpp_docs.md)

### `gtest_expand`

```

#include "unit_test/gtest_expand.h"

```

[↑ Back to docs](column_vector_geo_ut_cpp_docs.md)


## H

### `https`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](column_vector_geo_ut_cpp_docs.md)


## I

### `Inc`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](column_vector_geo_ut_cpp_docs.md)

### `InfiniFlow`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](column_vector_geo_ut_cpp_docs.md)

### `Initialize`

```
        logger_config.log_level_ = LogLevel::kOff;
        Logger::Initialize(logger_config);
    }
```

[↑ Back to docs](column_vector_geo_ut_cpp_docs.md)

### `i64`

```

    for (i64 i = 0; i < DEFAULT_VECTOR_SIZE; ++i) {
        PointT point(static_cast<f64>(i) + 0.5f, static_cast<f64>(i) - 0.8f);
```

[↑ Back to docs](column_vector_geo_ut_cpp_docs.md)

### `idx`

```
    input_select.Initialize(DEFAULT_VECTOR_SIZE / 2);
    for (size_t idx = 0; idx < DEFAULT_VECTOR_SIZE / 2; ++idx) {
        input_select.Append(idx...
```

[↑ Back to docs](column_vector_geo_ut_cpp_docs.md)

### `implemented`

```

// TODO: LogicalType::kPath and LogicalType::kPolygon are not implemented
#if 0
```

[↑ Back to docs](column_vector_geo_ut_cpp_docs.md)

### `implied`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](column_vector_geo_ut_cpp_docs.md)

### `import`

```

import :ut.base_test;
import :infinity_exception;
```

[↑ Back to docs](column_vector_geo_ut_cpp_docs.md)

### `include`

```

#include "unit_test/gtest_expand.h"

```

[↑ Back to docs](column_vector_geo_ut_cpp_docs.md)

### `infinity`

```

module infinity_core:ut.column_vector_geo;

```

[↑ Back to docs](column_vector_geo_ut_cpp_docs.md)

### `infinity_context`

```
import third_party;
import :infinity_context;
import :selection;
```

[↑ Back to docs](column_vector_geo_ut_cpp_docs.md)

### `infinity_core`

```

module infinity_core:ut.column_vector_geo;

```

[↑ Back to docs](column_vector_geo_ut_cpp_docs.md)

### `infinity_exception`

```
import :ut.base_test;
import :infinity_exception;
import :logger;
```

[↑ Back to docs](column_vector_geo_ut_cpp_docs.md)

### `initialized`

```
    EXPECT_NE(column_vector.nulls_ptr_, nullptr);
    EXPECT_TRUE(column_vector.initialized);

```

[↑ Back to docs](column_vector_geo_ut_cpp_docs.md)

### `input_select`

```

    Selection input_select;
    input_select.Initialize(DEFAULT_VECTOR_SIZE / 2);
```

[↑ Back to docs](column_vector_geo_ut_cpp_docs.md)

### `internal_types`

```
import global_resource_usage;
import internal_types;
import logical_type;
```

[↑ Back to docs](column_vector_geo_ut_cpp_docs.md)


## K

### `KIND`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](column_vector_geo_ut_cpp_docs.md)


## L

### `LICENSE`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](column_vector_geo_ut_cpp_docs.md)

### `License`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](column_vector_geo_ut_cpp_docs.md)

### `Licensed`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](column_vector_geo_ut_cpp_docs.md)

### `LineSegT`

```
        PointT p2(static_cast<f64>(i) - 5.3f, static_cast<f64>(i) + 7.9f);
        LineSegT line_seg(p1, p2);
        column_vector.AppendByPtr((char ...
```

[↑ Back to docs](column_vector_geo_ut_cpp_docs.md)

### `LineT`

```
    for (i64 i = 0; i < DEFAULT_VECTOR_SIZE; ++i) {
        LineT line(static_cast<f64>(i) + 0.5f, static_cast<f64>(i) - 0.8f, static_cast<f64>(i) - 5...
```

[↑ Back to docs](column_vector_geo_ut_cpp_docs.md)

### `LogLevel`

```
        LoggerConfig logger_config;
        logger_config.log_level_ = LogLevel::kOff;
        Logger::Initialize(logger_config);
```

[↑ Back to docs](column_vector_geo_ut_cpp_docs.md)

### `Logger`

```

        LoggerConfig logger_config;
        logger_config.log_level_ = LogLevel::kOff;
```

[↑ Back to docs](column_vector_geo_ut_cpp_docs.md)

### `LoggerConfig`

```

        LoggerConfig logger_config;
        logger_config.log_level_ = LogLevel::kOff;
```

[↑ Back to docs](column_vector_geo_ut_cpp_docs.md)

### `LogicalType`

```

    std::shared_ptr<DataType> data_type = std::make_shared<DataType>(LogicalType::kPoint);
    ColumnVector column_vector(data_type);
```

[↑ Back to docs](column_vector_geo_ut_cpp_docs.md)

### `language`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](column_vector_geo_ut_cpp_docs.md)

### `law`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](column_vector_geo_ut_cpp_docs.md)

### `licenses`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](column_vector_geo_ut_cpp_docs.md)

### `limitations`

```
// See the License for the specific language governing permissions and
// limitations under the License.

```

[↑ Back to docs](column_vector_geo_ut_cpp_docs.md)

### `line`

```

TEST_F(ColumnVectorGeoTest, flat_line) {
    using namespace infinity;
```

[↑ Back to docs](column_vector_geo_ut_cpp_docs.md)

### `line_column_slice_init`

```

TEST_F(ColumnVectorGeoTest, line_column_slice_init) {
    using namespace infinity;
```

[↑ Back to docs](column_vector_geo_ut_cpp_docs.md)

### `line_column_vector_select`

```

TEST_F(ColumnVectorGeoTest, line_column_vector_select) {
    using namespace infinity;
```

[↑ Back to docs](column_vector_geo_ut_cpp_docs.md)

### `line_seg`

```

TEST_F(ColumnVectorGeoTest, flat_line_seg) {
    using namespace infinity;
```

[↑ Back to docs](column_vector_geo_ut_cpp_docs.md)

### `line_seg_column_slice_init`

```

TEST_F(ColumnVectorGeoTest, line_seg_column_slice_init) {
    using namespace infinity;
```

[↑ Back to docs](column_vector_geo_ut_cpp_docs.md)

### `line_seg_column_vector_select`

```

TEST_F(ColumnVectorGeoTest, line_seg_column_vector_select) {
    using namespace infinity;
```

[↑ Back to docs](column_vector_geo_ut_cpp_docs.md)

### `line_segment`

```
        EXPECT_EQ(vx.type().type(), LogicalType::kLineSeg);
        EXPECT_FLOAT_EQ(vx.value_.line_segment.point1.x, static_cast<f64>(i) + 0.5f);
    ...
```

[↑ Back to docs](column_vector_geo_ut_cpp_docs.md)

### `log_level_`

```
        LoggerConfig logger_config;
        logger_config.log_level_ = LogLevel::kOff;
        Logger::Initialize(logger_config);
```

[↑ Back to docs](column_vector_geo_ut_cpp_docs.md)

### `logger`

```
import :infinity_exception;
import :logger;
import :column_vector;
```

[↑ Back to docs](column_vector_geo_ut_cpp_docs.md)

### `logger_config`

```

        LoggerConfig logger_config;
        logger_config.log_level_ = LogLevel::kOff;
```

[↑ Back to docs](column_vector_geo_ut_cpp_docs.md)

### `logical_type`

```
import internal_types;
import logical_type;
import data_type;
```

[↑ Back to docs](column_vector_geo_ut_cpp_docs.md)

### `lower_right`

```
        EXPECT_FLOAT_EQ(vx.value_.box.upper_left.y, static_cast<f64>(i) - 0.8f);
        EXPECT_FLOAT_EQ(vx.value_.box.lower_right.x, static_cast<f64>...
```

[↑ Back to docs](column_vector_geo_ut_cpp_docs.md)


## M

### `MakeBox`

```
        BoxT box(p1, p2);
        Value v = Value::MakeBox(box);
        column_vector.AppendValue(v);
```

[↑ Back to docs](column_vector_geo_ut_cpp_docs.md)

### `MakeCircle`

```
        CircleT circle(p1, r);
        Value v = Value::MakeCircle(circle);
        column_vector.AppendValue(v);
```

[↑ Back to docs](column_vector_geo_ut_cpp_docs.md)

### `MakeLine`

```
        LineT line(static_cast<f64>(i) + 0.5f, static_cast<f64>(i) - 0.8f, static_cast<f64>(i) - 5.3f);
        Value v = Value::MakeLine(line);
     ...
```

[↑ Back to docs](column_vector_geo_ut_cpp_docs.md)

### `MakeLineSegment`

```
        LineSegT line_seg(p1, p2);
        Value v = Value::MakeLineSegment(line_seg);
        column_vector.AppendValue(v);
```

[↑ Back to docs](column_vector_geo_ut_cpp_docs.md)

### `MakePath`

```
        path.SetPoint(3, p4);
        Value v = Value::MakePath(path);
        column_vector.AppendValue(v);
```

[↑ Back to docs](column_vector_geo_ut_cpp_docs.md)

### `MakePoint`

```
        PointT point(static_cast<f64>(i) + 0.5f, static_cast<f64>(i) - 0.8f);
        Value v = Value::MakePoint(point);
        column_vector.AppendV...
```

[↑ Back to docs](column_vector_geo_ut_cpp_docs.md)

### `MakePolygon`

```
        polygon.SetPoint(3, p4);
        Value v = Value::MakePolygon(polygon);
        column_vector.AppendValue(v);
```

[↑ Back to docs](column_vector_geo_ut_cpp_docs.md)

### `make_shared`

```

    std::shared_ptr<DataType> data_type = std::make_shared<DataType>(LogicalType::kPoint);
    ColumnVector column_vector(data_type);
```

[↑ Back to docs](column_vector_geo_ut_cpp_docs.md)

### `may`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](column_vector_geo_ut_cpp_docs.md)

### `module`

```

module;

```

[↑ Back to docs](column_vector_geo_ut_cpp_docs.md)


## N

### `namespace`

```

using namespace infinity;

```

[↑ Back to docs](column_vector_geo_ut_cpp_docs.md)

### `not`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](column_vector_geo_ut_cpp_docs.md)

### `nullptr`

```
    EXPECT_EQ(column_vector.data_type_size_, 16u);
    EXPECT_NE(column_vector.data(), nullptr);
    EXPECT_EQ(column_vector.vector_type(), ColumnVect...
```

[↑ Back to docs](column_vector_geo_ut_cpp_docs.md)

### `nulls_ptr_`

```
    EXPECT_NE(column_vector.buffer_, nullptr);
    EXPECT_NE(column_vector.nulls_ptr_, nullptr);
    EXPECT_TRUE(column_vector.initialized);
```

[↑ Back to docs](column_vector_geo_ut_cpp_docs.md)


## O

### `obtain`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](column_vector_geo_ut_cpp_docs.md)

### `org`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](column_vector_geo_ut_cpp_docs.md)

### `override`

```
class ColumnVectorGeoTest : public BaseTest {
    void SetUp() override {
        using namespace infinity;
```

[↑ Back to docs](column_vector_geo_ut_cpp_docs.md)


## P

### `PathT`

```
        PointT p4(static_cast<f64>(i) + 0.6f, static_cast<f64>(i) - 0.8f);
        PathT path;
        path.Initialize(4, 0);
```

[↑ Back to docs](column_vector_geo_ut_cpp_docs.md)

### `PointT`

```
    for (i64 i = 0; i < DEFAULT_VECTOR_SIZE; ++i) {
        PointT point(static_cast<f64>(i) + 0.5f, static_cast<f64>(i) - 0.8f);
        Value v = Va...
```

[↑ Back to docs](column_vector_geo_ut_cpp_docs.md)

### `PolygonT`

```
        PointT p4(static_cast<f64>(i) + 0.6f, static_cast<f64>(i) - 0.8f);
        PolygonT polygon;
        polygon.Initialize(4);
```

[↑ Back to docs](column_vector_geo_ut_cpp_docs.md)

### `path`

```
#if 0
TEST_F(ColumnVectorGeoTest, flat_path) {

```

[↑ Back to docs](column_vector_geo_ut_cpp_docs.md)

### `path_column_slice_init`

```

TEST_F(ColumnVectorGeoTest, path_column_slice_init) {
    using namespace infinity;
```

[↑ Back to docs](column_vector_geo_ut_cpp_docs.md)

### `path_column_vector_select`

```

TEST_F(ColumnVectorGeoTest, path_column_vector_select) {
    using namespace infinity;
```

[↑ Back to docs](column_vector_geo_ut_cpp_docs.md)

### `permissions`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](column_vector_geo_ut_cpp_docs.md)

### `point`

```

TEST_F(ColumnVectorGeoTest, flat_point) {
    using namespace infinity;
```

[↑ Back to docs](column_vector_geo_ut_cpp_docs.md)

### `point1`

```
        EXPECT_EQ(vx.type().type(), LogicalType::kLineSeg);
        EXPECT_FLOAT_EQ(vx.value_.line_segment.point1.x, static_cast<f64>(i) + 0.5f);
    ...
```

[↑ Back to docs](column_vector_geo_ut_cpp_docs.md)

### `point2`

```
        EXPECT_FLOAT_EQ(vx.value_.line_segment.point1.y, static_cast<f64>(i) - 0.8f);
        EXPECT_FLOAT_EQ(vx.value_.line_segment.point2.x, static_...
```

[↑ Back to docs](column_vector_geo_ut_cpp_docs.md)

### `point_column_slice_init`

```

TEST_F(ColumnVectorGeoTest, point_column_slice_init) {
    using namespace infinity;
```

[↑ Back to docs](column_vector_geo_ut_cpp_docs.md)

### `point_column_vector_select`

```

TEST_F(ColumnVectorGeoTest, point_column_vector_select) {
    using namespace infinity;
```

[↑ Back to docs](column_vector_geo_ut_cpp_docs.md)

### `point_count`

```
        EXPECT_EQ(vx.type().type(), LogicalType::kPath);
        EXPECT_EQ(vx.value_.path.point_count, 4);
        EXPECT_EQ(vx.value_.path.closed, 0)...
```

[↑ Back to docs](column_vector_geo_ut_cpp_docs.md)

### `polygon`

```

TEST_F(ColumnVectorGeoTest, flat_polygon) {

```

[↑ Back to docs](column_vector_geo_ut_cpp_docs.md)

### `polygon_column_slice_init`

```

TEST_F(ColumnVectorGeoTest, polygon_column_slice_init) {
    using namespace infinity;
```

[↑ Back to docs](column_vector_geo_ut_cpp_docs.md)

### `polygon_column_vector_select`

```

TEST_F(ColumnVectorGeoTest, polygon_column_vector_select) {
    using namespace infinity;
```

[↑ Back to docs](column_vector_geo_ut_cpp_docs.md)

### `ptr`

```

    std::shared_ptr<DataType> data_type = std::make_shared<DataType>(LogicalType::kPoint);
    ColumnVector column_vector(data_type);
```

[↑ Back to docs](column_vector_geo_ut_cpp_docs.md)

### `public`

```

class ColumnVectorGeoTest : public BaseTest {
    void SetUp() override {
```

[↑ Back to docs](column_vector_geo_ut_cpp_docs.md)


## R

### `Reserve`

```
    EXPECT_TRUE(column_vector.initialized);
    column_vector.Reserve(DEFAULT_VECTOR_SIZE - 1);
    auto tmp_ptr = column_vector.data();
```

[↑ Back to docs](column_vector_geo_ut_cpp_docs.md)

### `Reset`

```

    column_vector.Reset();
    EXPECT_EQ(column_vector.capacity(), 0u);
```

[↑ Back to docs](column_vector_geo_ut_cpp_docs.md)

### `radius`

```
        EXPECT_FLOAT_EQ(vx.value_.circle.center.y, static_cast<f64>(i) - 0.8f);
        EXPECT_FLOAT_EQ(vx.value_.circle.radius, static_cast<f64>(i) +...
```

[↑ Back to docs](column_vector_geo_ut_cpp_docs.md)

### `required`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](column_vector_geo_ut_cpp_docs.md)

### `reserved`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](column_vector_geo_ut_cpp_docs.md)

### `rights`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](column_vector_geo_ut_cpp_docs.md)


## S

### `See`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](column_vector_geo_ut_cpp_docs.md)

### `Selection`

```

    Selection input_select;
    input_select.Initialize(DEFAULT_VECTOR_SIZE / 2);
```

[↑ Back to docs](column_vector_geo_ut_cpp_docs.md)

### `SetPoint`

```
        path.Initialize(4, 0);
        path.SetPoint(0, p1);
        path.SetPoint(1, p2);
```

[↑ Back to docs](column_vector_geo_ut_cpp_docs.md)

### `SetUp`

```
class ColumnVectorGeoTest : public BaseTest {
    void SetUp() override {
        using namespace infinity;
```

[↑ Back to docs](column_vector_geo_ut_cpp_docs.md)

### `SetValueByIndex`

```
        column_constant.Initialize(ColumnVectorType::kConstant, DEFAULT_VECTOR_SIZE);
        column_constant.SetValueByIndex(0, column_vector.GetValu...
```

[↑ Back to docs](column_vector_geo_ut_cpp_docs.md)

### `SetVectorType`

```

    EXPECT_THROW_WITHOUT_STACKTRACE(column_vector.SetVectorType(ColumnVectorType::kFlat), UnrecoverableException);

```

[↑ Back to docs](column_vector_geo_ut_cpp_docs.md)

### `ShallowCopy`

```
    ColumnVector clone_column_vector(data_type);
    clone_column_vector.ShallowCopy(column_vector);
    EXPECT_EQ(column_vector.Size(), clone_column_...
```

[↑ Back to docs](column_vector_geo_ut_cpp_docs.md)

### `Shutdown`

```

        Logger::Shutdown();
    }
```

[↑ Back to docs](column_vector_geo_ut_cpp_docs.md)

### `Size`

```
    EXPECT_EQ(column_vector.capacity(), u64(DEFAULT_VECTOR_SIZE));
    EXPECT_EQ(column_vector.Size(), 0u);

```

[↑ Back to docs](column_vector_geo_ut_cpp_docs.md)

### `selection`

```
import :infinity_context;
import :selection;
import :vector_buffer;
```

[↑ Back to docs](column_vector_geo_ut_cpp_docs.md)

### `shared_ptr`

```

    std::shared_ptr<DataType> data_type = std::make_shared<DataType>(LogicalType::kPoint);
    ColumnVector column_vector(data_type);
```

[↑ Back to docs](column_vector_geo_ut_cpp_docs.md)

### `size_t`

```
    input_select.Initialize(DEFAULT_VECTOR_SIZE / 2);
    for (size_t idx = 0; idx < DEFAULT_VECTOR_SIZE / 2; ++idx) {
        input_select.Append(idx...
```

[↑ Back to docs](column_vector_geo_ut_cpp_docs.md)

### `software`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](column_vector_geo_ut_cpp_docs.md)

### `specific`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](column_vector_geo_ut_cpp_docs.md)

### `src_idx`

```
    for (i64 i = 0; i < count; ++i) {
        i64 src_idx = start_idx + i;
        Value vx = target_column_vector.GetValueByIndex(i);
```

[↑ Back to docs](column_vector_geo_ut_cpp_docs.md)

### `start_idx`

```
    ColumnVector target_column_vector(data_type);
    i64 start_idx = DEFAULT_VECTOR_SIZE / 4;
    i64 end_idx = 3 * DEFAULT_VECTOR_SIZE / 4;
```

[↑ Back to docs](column_vector_geo_ut_cpp_docs.md)

### `static_cast`

```
    for (i64 i = 0; i < DEFAULT_VECTOR_SIZE; ++i) {
        PointT point(static_cast<f64>(i) + 0.5f, static_cast<f64>(i) - 0.8f);
        Value v = Va...
```

[↑ Back to docs](column_vector_geo_ut_cpp_docs.md)

### `std`

```

    std::shared_ptr<DataType> data_type = std::make_shared<DataType>(LogicalType::kPoint);
    ColumnVector column_vector(data_type);
```

[↑ Back to docs](column_vector_geo_ut_cpp_docs.md)


## T

### `TEST_F`

```

TEST_F(ColumnVectorGeoTest, flat_point) {
    using namespace infinity;
```

[↑ Back to docs](column_vector_geo_ut_cpp_docs.md)

### `TODO`

```

// TODO: LogicalType::kPath and LogicalType::kPolygon are not implemented
#if 0
```

[↑ Back to docs](column_vector_geo_ut_cpp_docs.md)

### `TearDown`

```

    void TearDown() override {
        using namespace infinity;
```

[↑ Back to docs](column_vector_geo_ut_cpp_docs.md)

### `target_column_vector`

```

    ColumnVector target_column_vector(data_type);
    target_column_vector.Initialize(column_vector, input_select);
```

[↑ Back to docs](column_vector_geo_ut_cpp_docs.md)

### `the`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](column_vector_geo_ut_cpp_docs.md)

### `third_party`

```
import :default_values;
import third_party;
import :infinity_context;
```

[↑ Back to docs](column_vector_geo_ut_cpp_docs.md)

### `this`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](column_vector_geo_ut_cpp_docs.md)

### `tmp_ptr`

```
    column_vector.Reserve(DEFAULT_VECTOR_SIZE - 1);
    auto tmp_ptr = column_vector.data();
    EXPECT_EQ(column_vector.capacity(), (u64)DEFAULT_VECT...
```

[↑ Back to docs](column_vector_geo_ut_cpp_docs.md)

### `type`

```
import global_resource_usage;
import internal_types;
import logical_type;
```

[↑ Back to docs](column_vector_geo_ut_cpp_docs.md)


## U

### `Unless`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](column_vector_geo_ut_cpp_docs.md)

### `UnrecoverableException`

```

    EXPECT_THROW_WITHOUT_STACKTRACE(column_vector.SetVectorType(ColumnVectorType::kFlat), UnrecoverableException);

```

[↑ Back to docs](column_vector_geo_ut_cpp_docs.md)

### `u64`

```

    EXPECT_EQ(column_vector.capacity(), u64(DEFAULT_VECTOR_SIZE));
    EXPECT_EQ(column_vector.Size(), 0u);
```

[↑ Back to docs](column_vector_geo_ut_cpp_docs.md)

### `under`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](column_vector_geo_ut_cpp_docs.md)

### `unit_test`

```

#include "unit_test/gtest_expand.h"

```

[↑ Back to docs](column_vector_geo_ut_cpp_docs.md)

### `upper_left`

```
        EXPECT_EQ(vx.type().type(), LogicalType::kBox);
        EXPECT_FLOAT_EQ(vx.value_.box.upper_left.x, static_cast<f64>(i) + 0.5f);
        EXPEC...
```

[↑ Back to docs](column_vector_geo_ut_cpp_docs.md)

### `use`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](column_vector_geo_ut_cpp_docs.md)

### `using`

```

using namespace infinity;

```

[↑ Back to docs](column_vector_geo_ut_cpp_docs.md)


## V

### `Value`

```

    EXPECT_THROW_WITHOUT_STACKTRACE(column_vector.GetValueByIndex(0), UnrecoverableException);
    EXPECT_EQ(column_vector.data_type_size_, 16u);
```

[↑ Back to docs](column_vector_geo_ut_cpp_docs.md)

### `VectorBufferType`

```
    EXPECT_EQ(column_vector.data_type(), data_type);
    EXPECT_EQ(column_vector.buffer_->buffer_type_, VectorBufferType::kStandard);

```

[↑ Back to docs](column_vector_geo_ut_cpp_docs.md)

### `Version`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](column_vector_geo_ut_cpp_docs.md)

### `value`

```
import :column_vector;
import :value;
import :default_values;
```

[↑ Back to docs](column_vector_geo_ut_cpp_docs.md)

### `value_`

```
        EXPECT_EQ(vx.type().type(), LogicalType::kPoint);
        EXPECT_FLOAT_EQ(vx.value_.point.x, static_cast<f64>(i) + 0.5f);
        EXPECT_FLOAT...
```

[↑ Back to docs](column_vector_geo_ut_cpp_docs.md)

### `vector_buffer`

```
import :selection;
import :vector_buffer;

```

[↑ Back to docs](column_vector_geo_ut_cpp_docs.md)

### `vector_type`

```
    EXPECT_NE(column_vector.data(), nullptr);
    EXPECT_EQ(column_vector.vector_type(), ColumnVectorType::kFlat);
    EXPECT_EQ(column_vector.data_ty...
```

[↑ Back to docs](column_vector_geo_ut_cpp_docs.md)

### `void`

```
class ColumnVectorGeoTest : public BaseTest {
    void SetUp() override {
        using namespace infinity;
```

[↑ Back to docs](column_vector_geo_ut_cpp_docs.md)


## W

### `WARRANTIES`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](column_vector_geo_ut_cpp_docs.md)

### `WITHOUT`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](column_vector_geo_ut_cpp_docs.md)

### `with`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](column_vector_geo_ut_cpp_docs.md)

### `writing`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](column_vector_geo_ut_cpp_docs.md)

### `www`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](column_vector_geo_ut_cpp_docs.md)


## Y

### `You`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](column_vector_geo_ut_cpp_docs.md)

### `you`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](column_vector_geo_ut_cpp_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
