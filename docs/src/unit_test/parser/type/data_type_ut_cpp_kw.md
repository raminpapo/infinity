# Keywords Index: data_type_ut.cpp

**Source:** `src/unit_test/parser/type/data_type_ut.cpp`
**Total Keywords:** 220

---


## A

### `ANY`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](data_type_ut_cpp_docs.md)

### `All`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](data_type_ut_cpp_docs.md)

### `Apache`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](data_type_ut_cpp_docs.md)

### `Array`

```
    EXPECT_EQ(interval_type.ToString(), "Interval");
    DataType array_type(LogicalType::kArray);
    EXPECT_EQ(array_type.ToString(), "Array");
```

[↑ Back to docs](data_type_ut_cpp_docs.md)

### `ArrayT`

```
    //    EXPECT_STREQ(DataType::TypeToString<IntervalT>().c_str(), "Interval");
    //    EXPECT_STREQ(DataType::TypeToString<ArrayT>().c_str(), "Arr...
```

[↑ Back to docs](data_type_ut_cpp_docs.md)

### `agreed`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](data_type_ut_cpp_docs.md)

### `and`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](data_type_ut_cpp_docs.md)

### `apache`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](data_type_ut_cpp_docs.md)

### `applicable`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](data_type_ut_cpp_docs.md)

### `array_type`

```
    EXPECT_EQ(interval_type.ToString(), "Interval");
    DataType array_type(LogicalType::kArray);
    EXPECT_EQ(array_type.ToString(), "Array");
```

[↑ Back to docs](data_type_ut_cpp_docs.md)


## B

### `BASIS`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](data_type_ut_cpp_docs.md)

### `BaseTest`

```
using namespace infinity;
class DataTypeTest : public BaseTest {};

```

[↑ Back to docs](data_type_ut_cpp_docs.md)

### `BigInt`

```
    EXPECT_EQ(integer_type.ToString(), "Integer");
    DataType bigint_type(LogicalType::kBigInt);
    EXPECT_EQ(bigint_type.ToString(), "BigInt");
```

[↑ Back to docs](data_type_ut_cpp_docs.md)

### `BigIntT`

```
    //    EXPECT_STREQ(DataType::TypeToString<IntegerT>().c_str(), "Integer");
    //    EXPECT_STREQ(DataType::TypeToString<BigIntT>().c_str(), "BigI...
```

[↑ Back to docs](data_type_ut_cpp_docs.md)

### `Bitmap`

```
    EXPECT_EQ(circle_type.ToString(), "Circle");
    //    DataType bitmap_type(LogicalType::kBitmap);
    //    EXPECT_EQ(bitmap_type.ToString(), "Bi...
```

[↑ Back to docs](data_type_ut_cpp_docs.md)

### `BitmapInfo`

```

    std::shared_ptr<TypeInfo> type_info_bitmap = BitmapInfo::Make(1024);
    std::shared_ptr<TypeInfo> type_info_decimal = DecimalInfo::Make(i64(38),...
```

[↑ Back to docs](data_type_ut_cpp_docs.md)

### `BitmapT`

```
    //    EXPECT_STREQ(DataType::TypeToString<CircleT>().c_str(), "Circle");
    //    EXPECT_STREQ(DataType::TypeToString<BitmapT>().c_str(), "Bitmap...
```

[↑ Back to docs](data_type_ut_cpp_docs.md)

### `Blob`

```
    EXPECT_EQ(uuid_type.ToString(), "UUID");
    //    DataType blob_type(LogicalType::kBlob);
    //    EXPECT_EQ(blob_type.ToString(), "Blob");
```

[↑ Back to docs](data_type_ut_cpp_docs.md)

### `BlobT`

```
    //    EXPECT_STREQ(DataType::TypeToString<UuidT>().c_str(), "UUID");
    //    EXPECT_STREQ(DataType::TypeToString<BlobT>().c_str(), "Blob");
    ...
```

[↑ Back to docs](data_type_ut_cpp_docs.md)

### `Boolean`

```

    DataType bool_type(LogicalType::kBoolean);
    EXPECT_EQ(bool_type.ToString(), "Boolean");
```

[↑ Back to docs](data_type_ut_cpp_docs.md)

### `BooleanT`

```
    //
    //    EXPECT_STREQ(DataType::TypeToString<BooleanT>().c_str(), "Boolean");
    //    EXPECT_STREQ(DataType::TypeToString<TinyIntT>().c_str(...
```

[↑ Back to docs](data_type_ut_cpp_docs.md)

### `Box`

```
    EXPECT_EQ(line_seg_type.ToString(), "LineSegment");
    DataType box_type(LogicalType::kBox);
    EXPECT_EQ(box_type.ToString(), "Box");
```

[↑ Back to docs](data_type_ut_cpp_docs.md)

### `BoxT`

```
    //    EXPECT_STREQ(DataType::TypeToString<LineSegT>().c_str(), "LineSegment");
    //    EXPECT_STREQ(DataType::TypeToString<BoxT>().c_str(), "Box...
```

[↑ Back to docs](data_type_ut_cpp_docs.md)

### `base_test`

```

import :ut.base_test;
import :infinity_exception;
```

[↑ Back to docs](data_type_ut_cpp_docs.md)

### `bigint_type`

```
    EXPECT_EQ(integer_type.ToString(), "Integer");
    DataType bigint_type(LogicalType::kBigInt);
    EXPECT_EQ(bigint_type.ToString(), "BigInt");
```

[↑ Back to docs](data_type_ut_cpp_docs.md)

### `bitmap_info`

```
import type_info;
import bitmap_info;
import decimal_info;
```

[↑ Back to docs](data_type_ut_cpp_docs.md)

### `bitmap_type`

```
    EXPECT_EQ(circle_type.ToString(), "Circle");
    //    DataType bitmap_type(LogicalType::kBitmap);
    //    EXPECT_EQ(bitmap_type.ToString(), "Bi...
```

[↑ Back to docs](data_type_ut_cpp_docs.md)

### `blob_type`

```
    EXPECT_EQ(uuid_type.ToString(), "UUID");
    //    DataType blob_type(LogicalType::kBlob);
    //    EXPECT_EQ(blob_type.ToString(), "Blob");
```

[↑ Back to docs](data_type_ut_cpp_docs.md)

### `bool_type`

```

    DataType bool_type(LogicalType::kBoolean);
    EXPECT_EQ(bool_type.ToString(), "Boolean");
```

[↑ Back to docs](data_type_ut_cpp_docs.md)

### `bool_type_str`

```
    DataType bool_type(LogicalType::kBoolean);
    std::string bool_type_str = bool_type.Serialize().dump();
    std::cout << bool_type_str << std::en...
```

[↑ Back to docs](data_type_ut_cpp_docs.md)

### `box_type`

```
    EXPECT_EQ(line_seg_type.ToString(), "LineSegment");
    DataType box_type(LogicalType::kBox);
    EXPECT_EQ(box_type.ToString(), "Box");
```

[↑ Back to docs](data_type_ut_cpp_docs.md)

### `buf`

```
        int32_t exp_size = data_type->GetSizeInBytes();
        std::vector<char> buf(exp_size);
        char *buf_beg = buf.data();
```

[↑ Back to docs](data_type_ut_cpp_docs.md)

### `buf_beg`

```
        std::vector<char> buf(exp_size);
        char *buf_beg = buf.data();
        char *ptr = buf_beg;
```

[↑ Back to docs](data_type_ut_cpp_docs.md)


## C

### `CONDITIONS`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](data_type_ut_cpp_docs.md)

### `Circle`

```
    //    EXPECT_EQ(polygon.ToString(), "Polygon");
    DataType circle_type(LogicalType::kCircle);
    EXPECT_EQ(circle_type.ToString(), "Circle");
```

[↑ Back to docs](data_type_ut_cpp_docs.md)

### `CircleT`

```
    //    EXPECT_STREQ(DataType::TypeToString<PolygonT>().c_str(), "Polygon");
    //    EXPECT_STREQ(DataType::TypeToString<CircleT>().c_str(), "Circ...
```

[↑ Back to docs](data_type_ut_cpp_docs.md)

### `Copyright`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](data_type_ut_cpp_docs.md)

### `c_str`

```
    //
    //    EXPECT_STREQ(DataType::TypeToString<BooleanT>().c_str(), "Boolean");
    //    EXPECT_STREQ(DataType::TypeToString<TinyIntT>().c_str(...
```

[↑ Back to docs](data_type_ut_cpp_docs.md)

### `char`

```
    EXPECT_EQ(decimal128_type.ToString(), "Decimal");
    DataType varchar_type(LogicalType::kVarchar);
    EXPECT_EQ(varchar_type.ToString(), "Varcha...
```

[↑ Back to docs](data_type_ut_cpp_docs.md)

### `circle_type`

```
    //    EXPECT_EQ(polygon.ToString(), "Polygon");
    DataType circle_type(LogicalType::kCircle);
    EXPECT_EQ(circle_type.ToString(), "Circle");
```

[↑ Back to docs](data_type_ut_cpp_docs.md)

### `class`

```
using namespace infinity;
class DataTypeTest : public BaseTest {};

```

[↑ Back to docs](data_type_ut_cpp_docs.md)

### `compliance`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](data_type_ut_cpp_docs.md)

### `const`

```

        const char *ptr_r = buf_beg;
        std::shared_ptr<DataType> data_type2 = DataType::ReadAdv(ptr_r, exp_size);
```

[↑ Back to docs](data_type_ut_cpp_docs.md)

### `copy`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](data_type_ut_cpp_docs.md)

### `cout`

```
    std::string bool_type_str = bool_type.Serialize().dump();
    std::cout << bool_type_str << std::endl;
}
```

[↑ Back to docs](data_type_ut_cpp_docs.md)


## D

### `DataType`

```
using namespace infinity;
class DataTypeTest : public BaseTest {};

```

[↑ Back to docs](data_type_ut_cpp_docs.md)

### `DataTypeTest`

```
using namespace infinity;
class DataTypeTest : public BaseTest {};

```

[↑ Back to docs](data_type_ut_cpp_docs.md)

### `Date`

```
    EXPECT_EQ(varchar_type.ToString(), "Varchar");
    DataType date_type(LogicalType::kDate);
    EXPECT_EQ(date_type.ToString(), "Date");
```

[↑ Back to docs](data_type_ut_cpp_docs.md)

### `DateT`

```
    EXPECT_EQ(time_type.ToString(), "Time");
    DataType datetime_type(LogicalType::kDateTime);
    EXPECT_EQ(datetime_type.ToString(), "DateTime");
```

[↑ Back to docs](data_type_ut_cpp_docs.md)

### `DateTime`

```
    EXPECT_EQ(time_type.ToString(), "Time");
    DataType datetime_type(LogicalType::kDateTime);
    EXPECT_EQ(datetime_type.ToString(), "DateTime");
```

[↑ Back to docs](data_type_ut_cpp_docs.md)

### `DateTimeT`

```
    //    EXPECT_STREQ(DataType::TypeToString<TimeT>().c_str(), "Time");
    //    EXPECT_STREQ(DataType::TypeToString<DateTimeT>().c_str(), "DateTime...
```

[↑ Back to docs](data_type_ut_cpp_docs.md)

### `Decimal`

```
    EXPECT_EQ(double_type.ToString(), "Double");
    DataType decimal128_type(LogicalType::kDecimal);
    EXPECT_EQ(decimal128_type.ToString(), "Decim...
```

[↑ Back to docs](data_type_ut_cpp_docs.md)

### `DecimalInfo`

```
    std::shared_ptr<TypeInfo> type_info_bitmap = BitmapInfo::Make(1024);
    std::shared_ptr<TypeInfo> type_info_decimal = DecimalInfo::Make(i64(38), ...
```

[↑ Back to docs](data_type_ut_cpp_docs.md)

### `DecimalT`

```
    //    EXPECT_STREQ(DataType::TypeToString<DoubleT>().c_str(), "Double");
    //    EXPECT_STREQ(DataType::TypeToString<DecimalT>().c_str(), "Decim...
```

[↑ Back to docs](data_type_ut_cpp_docs.md)

### `Double`

```
    EXPECT_EQ(float_type.ToString(), "Float");
    DataType double_type(LogicalType::kDouble);
    EXPECT_EQ(double_type.ToString(), "Double");
```

[↑ Back to docs](data_type_ut_cpp_docs.md)

### `DoubleT`

```
    //    EXPECT_STREQ(DataType::TypeToString<FloatT>().c_str(), "Float");
    //    EXPECT_STREQ(DataType::TypeToString<DoubleT>().c_str(), "Double")...
```

[↑ Back to docs](data_type_ut_cpp_docs.md)

### `data`

```

module infinity_core:ut.data_type;

```

[↑ Back to docs](data_type_ut_cpp_docs.md)

### `data_type`

```

module infinity_core:ut.data_type;

```

[↑ Back to docs](data_type_ut_cpp_docs.md)

### `data_type2`

```
        const char *ptr_r = buf_beg;
        std::shared_ptr<DataType> data_type2 = DataType::ReadAdv(ptr_r, exp_size);
        EXPECT_NE(data_type2, ...
```

[↑ Back to docs](data_type_ut_cpp_docs.md)

### `data_types`

```

    std::vector<std::shared_ptr<DataType>> data_types = {
        std::make_shared<DataType>(LogicalType::kTinyInt),
```

[↑ Back to docs](data_type_ut_cpp_docs.md)

### `date_type`

```
    EXPECT_EQ(varchar_type.ToString(), "Varchar");
    DataType date_type(LogicalType::kDate);
    EXPECT_EQ(date_type.ToString(), "Date");
```

[↑ Back to docs](data_type_ut_cpp_docs.md)

### `datetime_type`

```
    EXPECT_EQ(time_type.ToString(), "Time");
    DataType datetime_type(LogicalType::kDateTime);
    EXPECT_EQ(datetime_type.ToString(), "DateTime");
```

[↑ Back to docs](data_type_ut_cpp_docs.md)

### `decimal128_type`

```
    EXPECT_EQ(double_type.ToString(), "Double");
    DataType decimal128_type(LogicalType::kDecimal);
    EXPECT_EQ(decimal128_type.ToString(), "Decim...
```

[↑ Back to docs](data_type_ut_cpp_docs.md)

### `decimal_info`

```
import bitmap_info;
import decimal_info;
import embedding_info;
```

[↑ Back to docs](data_type_ut_cpp_docs.md)

### `distributed`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](data_type_ut_cpp_docs.md)

### `double_type`

```
    EXPECT_EQ(float_type.ToString(), "Float");
    DataType double_type(LogicalType::kDouble);
    EXPECT_EQ(double_type.ToString(), "Double");
```

[↑ Back to docs](data_type_ut_cpp_docs.md)

### `dump`

```
    DataType bool_type(LogicalType::kBoolean);
    std::string bool_type_str = bool_type.Serialize().dump();
    std::cout << bool_type_str << std::en...
```

[↑ Back to docs](data_type_ut_cpp_docs.md)


## E

### `EXPECT_EQ`

```
    DataType bool_type(LogicalType::kBoolean);
    EXPECT_EQ(bool_type.ToString(), "Boolean");
    DataType tinyint_type(LogicalType::kTinyInt);
```

[↑ Back to docs](data_type_ut_cpp_docs.md)

### `EXPECT_NE`

```
    std::shared_ptr<TypeInfo> type_info_embedding = EmbeddingInfo::Make(EmbeddingDataType::kElemFloat, 256);
    EXPECT_NE(type_info_bitmap, nullptr);...
```

[↑ Back to docs](data_type_ut_cpp_docs.md)

### `EXPECT_STREQ`

```
    //
    //    EXPECT_STREQ(DataType::TypeToString<BooleanT>().c_str(), "Boolean");
    //    EXPECT_STREQ(DataType::TypeToString<TinyIntT>().c_str(...
```

[↑ Back to docs](data_type_ut_cpp_docs.md)

### `Embedding`

```
    //    EXPECT_EQ(blob_type.ToString(), "Blob");
    DataType vector_type(LogicalType::kEmbedding);
    EXPECT_EQ(vector_type.ToString(), "Embedding...
```

[↑ Back to docs](data_type_ut_cpp_docs.md)

### `EmbeddingDataType`

```
    std::shared_ptr<TypeInfo> type_info_decimal = DecimalInfo::Make(i64(38), i64(3));
    std::shared_ptr<TypeInfo> type_info_embedding = EmbeddingInf...
```

[↑ Back to docs](data_type_ut_cpp_docs.md)

### `EmbeddingInfo`

```
    std::shared_ptr<TypeInfo> type_info_decimal = DecimalInfo::Make(i64(38), i64(3));
    std::shared_ptr<TypeInfo> type_info_embedding = EmbeddingInf...
```

[↑ Back to docs](data_type_ut_cpp_docs.md)

### `EmbeddingT`

```
    //    EXPECT_STREQ(DataType::TypeToString<BlobT>().c_str(), "Blob");
    //    EXPECT_STREQ(DataType::TypeToString<EmbeddingT>().c_str(), "Embeddi...
```

[↑ Back to docs](data_type_ut_cpp_docs.md)

### `either`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](data_type_ut_cpp_docs.md)

### `embedding_info`

```
import decimal_info;
import embedding_info;
import knn_expr;
```

[↑ Back to docs](data_type_ut_cpp_docs.md)

### `endl`

```
    std::string bool_type_str = bool_type.Serialize().dump();
    std::cout << bool_type_str << std::endl;
}
```

[↑ Back to docs](data_type_ut_cpp_docs.md)

### `except`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](data_type_ut_cpp_docs.md)

### `exp_size`

```
        std::shared_ptr<DataType> &data_type = data_types[i];
        int32_t exp_size = data_type->GetSizeInBytes();
        std::vector<char> buf(ex...
```

[↑ Back to docs](data_type_ut_cpp_docs.md)

### `express`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](data_type_ut_cpp_docs.md)


## F

### `Float`

```
    EXPECT_EQ(hugeint_type.ToString(), "HugeInt");
    DataType float_type(LogicalType::kFloat);
    EXPECT_EQ(float_type.ToString(), "Float");
```

[↑ Back to docs](data_type_ut_cpp_docs.md)

### `FloatT`

```
    //    EXPECT_STREQ(DataType::TypeToString<HugeIntT>().c_str(), "HugeInt");
    //    EXPECT_STREQ(DataType::TypeToString<FloatT>().c_str(), "Float...
```

[↑ Back to docs](data_type_ut_cpp_docs.md)

### `file`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](data_type_ut_cpp_docs.md)

### `float_type`

```
    EXPECT_EQ(hugeint_type.ToString(), "HugeInt");
    DataType float_type(LogicalType::kFloat);
    EXPECT_EQ(float_type.ToString(), "Float");
```

[↑ Back to docs](data_type_ut_cpp_docs.md)

### `for`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](data_type_ut_cpp_docs.md)


## G

### `GetSizeInBytes`

```
        std::shared_ptr<DataType> &data_type = data_types[i];
        int32_t exp_size = data_type->GetSizeInBytes();
        std::vector<char> buf(ex...
```

[↑ Back to docs](data_type_ut_cpp_docs.md)

### `GetTypeName`

```

TEST_F(DataTypeTest, GetTypeName) {
    using namespace infinity;
```

[↑ Back to docs](data_type_ut_cpp_docs.md)

### `global_resource_usage`

```

import global_resource_usage;
import internal_types;
```

[↑ Back to docs](data_type_ut_cpp_docs.md)

### `governing`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](data_type_ut_cpp_docs.md)

### `gtest_expand`

```

#include "unit_test/gtest_expand.h"

```

[↑ Back to docs](data_type_ut_cpp_docs.md)


## H

### `HugeInt`

```
    EXPECT_EQ(bigint_type.ToString(), "BigInt");
    DataType hugeint_type(LogicalType::kHugeInt);
    EXPECT_EQ(hugeint_type.ToString(), "HugeInt");
```

[↑ Back to docs](data_type_ut_cpp_docs.md)

### `HugeIntT`

```
    //    EXPECT_STREQ(DataType::TypeToString<BigIntT>().c_str(), "BigInt");
    //    EXPECT_STREQ(DataType::TypeToString<HugeIntT>().c_str(), "HugeI...
```

[↑ Back to docs](data_type_ut_cpp_docs.md)

### `https`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](data_type_ut_cpp_docs.md)

### `hugeint_type`

```
    EXPECT_EQ(bigint_type.ToString(), "BigInt");
    DataType hugeint_type(LogicalType::kHugeInt);
    EXPECT_EQ(hugeint_type.ToString(), "HugeInt");
```

[↑ Back to docs](data_type_ut_cpp_docs.md)


## I

### `Inc`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](data_type_ut_cpp_docs.md)

### `InfiniFlow`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](data_type_ut_cpp_docs.md)

### `Integer`

```
    EXPECT_EQ(smallint_type.ToString(), "SmallInt");
    DataType integer_type(LogicalType::kInteger);
    EXPECT_EQ(integer_type.ToString(), "Integer...
```

[↑ Back to docs](data_type_ut_cpp_docs.md)

### `IntegerT`

```
    //    EXPECT_STREQ(DataType::TypeToString<SmallIntT>().c_str(), "SmallInt");
    //    EXPECT_STREQ(DataType::TypeToString<IntegerT>().c_str(), "I...
```

[↑ Back to docs](data_type_ut_cpp_docs.md)

### `Interval`

```
    EXPECT_EQ(timestamp_type.ToString(), "Timestamp");
    DataType interval_type(LogicalType::kInterval);
    EXPECT_EQ(interval_type.ToString(), "In...
```

[↑ Back to docs](data_type_ut_cpp_docs.md)

### `IntervalT`

```
    //    EXPECT_STREQ(DataType::TypeToString<TimestampT>().c_str(), "Timestamp");
    //    EXPECT_STREQ(DataType::TypeToString<IntervalT>().c_str(),...
```

[↑ Back to docs](data_type_ut_cpp_docs.md)

### `i64`

```
    std::shared_ptr<TypeInfo> type_info_bitmap = BitmapInfo::Make(1024);
    std::shared_ptr<TypeInfo> type_info_decimal = DecimalInfo::Make(i64(38), ...
```

[↑ Back to docs](data_type_ut_cpp_docs.md)

### `implied`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](data_type_ut_cpp_docs.md)

### `import`

```

import :ut.base_test;
import :infinity_exception;
```

[↑ Back to docs](data_type_ut_cpp_docs.md)

### `include`

```

#include "unit_test/gtest_expand.h"

```

[↑ Back to docs](data_type_ut_cpp_docs.md)

### `infinity`

```

module infinity_core:ut.data_type;

```

[↑ Back to docs](data_type_ut_cpp_docs.md)

### `infinity_context`

```
import :logger;
import :infinity_context;

```

[↑ Back to docs](data_type_ut_cpp_docs.md)

### `infinity_core`

```

module infinity_core:ut.data_type;

```

[↑ Back to docs](data_type_ut_cpp_docs.md)

### `infinity_exception`

```
import :ut.base_test;
import :infinity_exception;
import third_party;
```

[↑ Back to docs](data_type_ut_cpp_docs.md)

### `int32_t`

```
        std::shared_ptr<DataType> &data_type = data_types[i];
        int32_t exp_size = data_type->GetSizeInBytes();
        std::vector<char> buf(ex...
```

[↑ Back to docs](data_type_ut_cpp_docs.md)

### `integer_type`

```
    EXPECT_EQ(smallint_type.ToString(), "SmallInt");
    DataType integer_type(LogicalType::kInteger);
    EXPECT_EQ(integer_type.ToString(), "Integer...
```

[↑ Back to docs](data_type_ut_cpp_docs.md)

### `internal_types`

```
import global_resource_usage;
import internal_types;
import logical_type;
```

[↑ Back to docs](data_type_ut_cpp_docs.md)

### `interval_type`

```
    EXPECT_EQ(timestamp_type.ToString(), "Timestamp");
    DataType interval_type(LogicalType::kInterval);
    EXPECT_EQ(interval_type.ToString(), "In...
```

[↑ Back to docs](data_type_ut_cpp_docs.md)


## K

### `KIND`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](data_type_ut_cpp_docs.md)

### `knn_expr`

```
import embedding_info;
import knn_expr;
import internal_types;
```

[↑ Back to docs](data_type_ut_cpp_docs.md)


## L

### `LICENSE`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](data_type_ut_cpp_docs.md)

### `License`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](data_type_ut_cpp_docs.md)

### `Licensed`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](data_type_ut_cpp_docs.md)

### `Line`

```
    EXPECT_EQ(point_type.ToString(), "Point");
    DataType line_type(LogicalType::kLine);
    EXPECT_EQ(line_type.ToString(), "Line");
```

[↑ Back to docs](data_type_ut_cpp_docs.md)

### `LineSegT`

```
    //    EXPECT_STREQ(DataType::TypeToString<LineT>().c_str(), "Line");
    //    EXPECT_STREQ(DataType::TypeToString<LineSegT>().c_str(), "LineSegme...
```

[↑ Back to docs](data_type_ut_cpp_docs.md)

### `LineSegment`

```
    DataType line_seg_type(LogicalType::kLineSeg);
    EXPECT_EQ(line_seg_type.ToString(), "LineSegment");
    DataType box_type(LogicalType::kBox);
```

[↑ Back to docs](data_type_ut_cpp_docs.md)

### `LineT`

```
    //    EXPECT_STREQ(DataType::TypeToString<PointT>().c_str(), "Point");
    //    EXPECT_STREQ(DataType::TypeToString<LineT>().c_str(), "Line");
  ...
```

[↑ Back to docs](data_type_ut_cpp_docs.md)

### `LogicalType`

```

    DataType bool_type(LogicalType::kBoolean);
    EXPECT_EQ(bool_type.ToString(), "Boolean");
```

[↑ Back to docs](data_type_ut_cpp_docs.md)

### `language`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](data_type_ut_cpp_docs.md)

### `law`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](data_type_ut_cpp_docs.md)

### `licenses`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](data_type_ut_cpp_docs.md)

### `limitations`

```
// See the License for the specific language governing permissions and
// limitations under the License.

```

[↑ Back to docs](data_type_ut_cpp_docs.md)

### `line_seg_type`

```
    EXPECT_EQ(line_type.ToString(), "Line");
    DataType line_seg_type(LogicalType::kLineSeg);
    EXPECT_EQ(line_seg_type.ToString(), "LineSegment")...
```

[↑ Back to docs](data_type_ut_cpp_docs.md)

### `line_type`

```
    EXPECT_EQ(point_type.ToString(), "Point");
    DataType line_type(LogicalType::kLine);
    EXPECT_EQ(line_type.ToString(), "Line");
```

[↑ Back to docs](data_type_ut_cpp_docs.md)

### `logger`

```
import third_party;
import :logger;
import :infinity_context;
```

[↑ Back to docs](data_type_ut_cpp_docs.md)

### `logical_type`

```
import internal_types;
import logical_type;
import type_info;
```

[↑ Back to docs](data_type_ut_cpp_docs.md)


## M

### `Make`

```

    std::shared_ptr<TypeInfo> type_info_bitmap = BitmapInfo::Make(1024);
    std::shared_ptr<TypeInfo> type_info_decimal = DecimalInfo::Make(i64(38),...
```

[↑ Back to docs](data_type_ut_cpp_docs.md)

### `Missing`

```
    EXPECT_EQ(null_type.ToString(), "Null");
    DataType missing_type(LogicalType::kMissing);
    EXPECT_EQ(missing_type.ToString(), "Missing");
```

[↑ Back to docs](data_type_ut_cpp_docs.md)

### `make_shared`

```
    std::vector<std::shared_ptr<DataType>> data_types = {
        std::make_shared<DataType>(LogicalType::kTinyInt),
        std::make_shared<DataType...
```

[↑ Back to docs](data_type_ut_cpp_docs.md)

### `may`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](data_type_ut_cpp_docs.md)

### `missing_type`

```
    EXPECT_EQ(null_type.ToString(), "Null");
    DataType missing_type(LogicalType::kMissing);
    EXPECT_EQ(missing_type.ToString(), "Missing");
```

[↑ Back to docs](data_type_ut_cpp_docs.md)

### `module`

```

module;

```

[↑ Back to docs](data_type_ut_cpp_docs.md)


## N

### `Null`

```
    EXPECT_EQ(row_id_type.ToString(), "RowID");
    DataType null_type(LogicalType::kNull);
    EXPECT_EQ(null_type.ToString(), "Null");
```

[↑ Back to docs](data_type_ut_cpp_docs.md)

### `namespace`

```

using namespace infinity;
class DataTypeTest : public BaseTest {};
```

[↑ Back to docs](data_type_ut_cpp_docs.md)

### `not`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](data_type_ut_cpp_docs.md)

### `null_type`

```
    EXPECT_EQ(row_id_type.ToString(), "RowID");
    DataType null_type(LogicalType::kNull);
    EXPECT_EQ(null_type.ToString(), "Null");
```

[↑ Back to docs](data_type_ut_cpp_docs.md)

### `nullptr`

```
    std::shared_ptr<TypeInfo> type_info_embedding = EmbeddingInfo::Make(EmbeddingDataType::kElemFloat, 256);
    EXPECT_NE(type_info_bitmap, nullptr);...
```

[↑ Back to docs](data_type_ut_cpp_docs.md)


## O

### `object_type`

```
    EXPECT_EQ(array_type.ToString(), "Array");
    DataType object_type(LogicalType::kTuple);
    EXPECT_EQ(object_type.ToString(), "Tuple");
```

[↑ Back to docs](data_type_ut_cpp_docs.md)

### `obtain`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](data_type_ut_cpp_docs.md)

### `org`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](data_type_ut_cpp_docs.md)


## P

### `Path`

```
    EXPECT_EQ(box_type.ToString(), "Box");
    //    DataType path_type(LogicalType::kPath);
    //    EXPECT_EQ(path_type.ToString(), "Path");
```

[↑ Back to docs](data_type_ut_cpp_docs.md)

### `PathT`

```
    //    EXPECT_STREQ(DataType::TypeToString<BoxT>().c_str(), "Box");
    //    EXPECT_STREQ(DataType::TypeToString<PathT>().c_str(), "Path");
    //...
```

[↑ Back to docs](data_type_ut_cpp_docs.md)

### `Point`

```
    EXPECT_EQ(object_type.ToString(), "Tuple");
    DataType point_type(LogicalType::kPoint);
    EXPECT_EQ(point_type.ToString(), "Point");
```

[↑ Back to docs](data_type_ut_cpp_docs.md)

### `PointT`

```
    //    //    EXPECT_EQ(DataType::TypeToString<TupleT>().c_str(), "Tuple");
    //    EXPECT_STREQ(DataType::TypeToString<PointT>().c_str(), "Point"...
```

[↑ Back to docs](data_type_ut_cpp_docs.md)

### `Polygon`

```
    //    EXPECT_EQ(path_type.ToString(), "Path");
    //    DataType polygon(LogicalType::kPolygon);
    //    EXPECT_EQ(polygon.ToString(), "Polygon...
```

[↑ Back to docs](data_type_ut_cpp_docs.md)

### `PolygonT`

```
    //    EXPECT_STREQ(DataType::TypeToString<PathT>().c_str(), "Path");
    //    EXPECT_STREQ(DataType::TypeToString<PolygonT>().c_str(), "Polygon")...
```

[↑ Back to docs](data_type_ut_cpp_docs.md)

### `path_type`

```
    EXPECT_EQ(box_type.ToString(), "Box");
    //    DataType path_type(LogicalType::kPath);
    //    EXPECT_EQ(path_type.ToString(), "Path");
```

[↑ Back to docs](data_type_ut_cpp_docs.md)

### `permissions`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](data_type_ut_cpp_docs.md)

### `point_type`

```
    EXPECT_EQ(object_type.ToString(), "Tuple");
    DataType point_type(LogicalType::kPoint);
    EXPECT_EQ(point_type.ToString(), "Point");
```

[↑ Back to docs](data_type_ut_cpp_docs.md)

### `polygon`

```
    //    EXPECT_EQ(path_type.ToString(), "Path");
    //    DataType polygon(LogicalType::kPolygon);
    //    EXPECT_EQ(polygon.ToString(), "Polygon...
```

[↑ Back to docs](data_type_ut_cpp_docs.md)

### `ptr`

```

    std::shared_ptr<TypeInfo> type_info_bitmap = BitmapInfo::Make(1024);
    std::shared_ptr<TypeInfo> type_info_decimal = DecimalInfo::Make(i64(38),...
```

[↑ Back to docs](data_type_ut_cpp_docs.md)

### `ptr_r`

```

        const char *ptr_r = buf_beg;
        std::shared_ptr<DataType> data_type2 = DataType::ReadAdv(ptr_r, exp_size);
```

[↑ Back to docs](data_type_ut_cpp_docs.md)

### `public`

```
using namespace infinity;
class DataTypeTest : public BaseTest {};

```

[↑ Back to docs](data_type_ut_cpp_docs.md)


## R

### `ReadAdv`

```
        const char *ptr_r = buf_beg;
        std::shared_ptr<DataType> data_type2 = DataType::ReadAdv(ptr_r, exp_size);
        EXPECT_NE(data_type2, ...
```

[↑ Back to docs](data_type_ut_cpp_docs.md)

### `ReadWrite`

```

TEST_F(DataTypeTest, ReadWrite) {
    using namespace infinity;
```

[↑ Back to docs](data_type_ut_cpp_docs.md)

### `RowID`

```
    EXPECT_EQ(vector_type.ToString(), "Embedding");
    DataType row_id_type(LogicalType::kRowID);
    EXPECT_EQ(row_id_type.ToString(), "RowID");
```

[↑ Back to docs](data_type_ut_cpp_docs.md)

### `required`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](data_type_ut_cpp_docs.md)

### `reserved`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](data_type_ut_cpp_docs.md)

### `rights`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](data_type_ut_cpp_docs.md)

### `row_id_type`

```
    EXPECT_EQ(vector_type.ToString(), "Embedding");
    DataType row_id_type(LogicalType::kRowID);
    EXPECT_EQ(row_id_type.ToString(), "RowID");
```

[↑ Back to docs](data_type_ut_cpp_docs.md)


## S

### `See`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](data_type_ut_cpp_docs.md)

### `Serialize`

```

TEST_F(DataTypeTest, Serialize) {
    using namespace infinity;
```

[↑ Back to docs](data_type_ut_cpp_docs.md)

### `SmallInt`

```
    EXPECT_EQ(tinyint_type.ToString(), "TinyInt");
    DataType smallint_type(LogicalType::kSmallInt);
    EXPECT_EQ(smallint_type.ToString(), "SmallI...
```

[↑ Back to docs](data_type_ut_cpp_docs.md)

### `SmallIntT`

```
    //    EXPECT_STREQ(DataType::TypeToString<TinyIntT>().c_str(), "TinyInt");
    //    EXPECT_STREQ(DataType::TypeToString<SmallIntT>().c_str(), "Sm...
```

[↑ Back to docs](data_type_ut_cpp_docs.md)

### `shared_ptr`

```

    std::shared_ptr<TypeInfo> type_info_bitmap = BitmapInfo::Make(1024);
    std::shared_ptr<TypeInfo> type_info_decimal = DecimalInfo::Make(i64(38),...
```

[↑ Back to docs](data_type_ut_cpp_docs.md)

### `size`

```

    for (size_t i = 0; i < data_types.size(); i++) {
        std::shared_ptr<DataType> &data_type = data_types[i];
```

[↑ Back to docs](data_type_ut_cpp_docs.md)

### `size_t`

```

    for (size_t i = 0; i < data_types.size(); i++) {
        std::shared_ptr<DataType> &data_type = data_types[i];
```

[↑ Back to docs](data_type_ut_cpp_docs.md)

### `smallint_type`

```
    EXPECT_EQ(tinyint_type.ToString(), "TinyInt");
    DataType smallint_type(LogicalType::kSmallInt);
    EXPECT_EQ(smallint_type.ToString(), "SmallI...
```

[↑ Back to docs](data_type_ut_cpp_docs.md)

### `software`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](data_type_ut_cpp_docs.md)

### `specific`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](data_type_ut_cpp_docs.md)

### `std`

```
    DataType bool_type(LogicalType::kBoolean);
    std::string bool_type_str = bool_type.Serialize().dump();
    std::cout << bool_type_str << std::en...
```

[↑ Back to docs](data_type_ut_cpp_docs.md)

### `string`

```
    DataType bool_type(LogicalType::kBoolean);
    std::string bool_type_str = bool_type.Serialize().dump();
    std::cout << bool_type_str << std::en...
```

[↑ Back to docs](data_type_ut_cpp_docs.md)


## T

### `TEST_F`

```

TEST_F(DataTypeTest, GetTypeName) {
    using namespace infinity;
```

[↑ Back to docs](data_type_ut_cpp_docs.md)

### `Time`

```
    EXPECT_EQ(date_type.ToString(), "Date");
    DataType time_type(LogicalType::kTime);
    EXPECT_EQ(time_type.ToString(), "Time");
```

[↑ Back to docs](data_type_ut_cpp_docs.md)

### `TimeT`

```
    //    EXPECT_STREQ(DataType::TypeToString<DateT>().c_str(), "Date");
    //    EXPECT_STREQ(DataType::TypeToString<TimeT>().c_str(), "Time");
    ...
```

[↑ Back to docs](data_type_ut_cpp_docs.md)

### `Timestamp`

```
    EXPECT_EQ(datetime_type.ToString(), "DateTime");
    DataType timestamp_type(LogicalType::kTimestamp);
    EXPECT_EQ(timestamp_type.ToString(), "T...
```

[↑ Back to docs](data_type_ut_cpp_docs.md)

### `TimestampT`

```
    //    EXPECT_STREQ(DataType::TypeToString<DateTimeT>().c_str(), "DateTime");
    //    EXPECT_STREQ(DataType::TypeToString<TimestampT>().c_str(), ...
```

[↑ Back to docs](data_type_ut_cpp_docs.md)

### `TinyInt`

```
    EXPECT_EQ(bool_type.ToString(), "Boolean");
    DataType tinyint_type(LogicalType::kTinyInt);
    EXPECT_EQ(tinyint_type.ToString(), "TinyInt");
```

[↑ Back to docs](data_type_ut_cpp_docs.md)

### `TinyIntT`

```
    //    EXPECT_STREQ(DataType::TypeToString<BooleanT>().c_str(), "Boolean");
    //    EXPECT_STREQ(DataType::TypeToString<TinyIntT>().c_str(), "Tin...
```

[↑ Back to docs](data_type_ut_cpp_docs.md)

### `ToString`

```
    DataType bool_type(LogicalType::kBoolean);
    EXPECT_EQ(bool_type.ToString(), "Boolean");
    DataType tinyint_type(LogicalType::kTinyInt);
```

[↑ Back to docs](data_type_ut_cpp_docs.md)

### `Tuple`

```
    EXPECT_EQ(array_type.ToString(), "Array");
    DataType object_type(LogicalType::kTuple);
    EXPECT_EQ(object_type.ToString(), "Tuple");
```

[↑ Back to docs](data_type_ut_cpp_docs.md)

### `TupleT`

```
    //    EXPECT_STREQ(DataType::TypeToString<ArrayT>().c_str(), "Array");
    //    //    EXPECT_EQ(DataType::TypeToString<TupleT>().c_str(), "Tuple"...
```

[↑ Back to docs](data_type_ut_cpp_docs.md)

### `TypeInfo`

```

    std::shared_ptr<TypeInfo> type_info_bitmap = BitmapInfo::Make(1024);
    std::shared_ptr<TypeInfo> type_info_decimal = DecimalInfo::Make(i64(38),...
```

[↑ Back to docs](data_type_ut_cpp_docs.md)

### `TypeToString`

```

TEST_F(DataTypeTest, TypeToString) {
    //    using namespace infinity;
```

[↑ Back to docs](data_type_ut_cpp_docs.md)

### `the`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](data_type_ut_cpp_docs.md)

### `third_party`

```
import :infinity_exception;
import third_party;
import :logger;
```

[↑ Back to docs](data_type_ut_cpp_docs.md)

### `this`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](data_type_ut_cpp_docs.md)

### `time_type`

```
    EXPECT_EQ(date_type.ToString(), "Date");
    DataType time_type(LogicalType::kTime);
    EXPECT_EQ(time_type.ToString(), "Time");
```

[↑ Back to docs](data_type_ut_cpp_docs.md)

### `timestamp_type`

```
    EXPECT_EQ(datetime_type.ToString(), "DateTime");
    DataType timestamp_type(LogicalType::kTimestamp);
    EXPECT_EQ(timestamp_type.ToString(), "T...
```

[↑ Back to docs](data_type_ut_cpp_docs.md)

### `tinyint_type`

```
    EXPECT_EQ(bool_type.ToString(), "Boolean");
    DataType tinyint_type(LogicalType::kTinyInt);
    EXPECT_EQ(tinyint_type.ToString(), "TinyInt");
```

[↑ Back to docs](data_type_ut_cpp_docs.md)

### `type_info`

```
import logical_type;
import type_info;
import bitmap_info;
```

[↑ Back to docs](data_type_ut_cpp_docs.md)

### `type_info_bitmap`

```

    std::shared_ptr<TypeInfo> type_info_bitmap = BitmapInfo::Make(1024);
    std::shared_ptr<TypeInfo> type_info_decimal = DecimalInfo::Make(i64(38),...
```

[↑ Back to docs](data_type_ut_cpp_docs.md)

### `type_info_decimal`

```
    std::shared_ptr<TypeInfo> type_info_bitmap = BitmapInfo::Make(1024);
    std::shared_ptr<TypeInfo> type_info_decimal = DecimalInfo::Make(i64(38), ...
```

[↑ Back to docs](data_type_ut_cpp_docs.md)

### `type_info_embedding`

```
    std::shared_ptr<TypeInfo> type_info_decimal = DecimalInfo::Make(i64(38), i64(3));
    std::shared_ptr<TypeInfo> type_info_embedding = EmbeddingInf...
```

[↑ Back to docs](data_type_ut_cpp_docs.md)


## U

### `UUID`

```
    DataType uuid_type(LogicalType::kUuid);
    EXPECT_EQ(uuid_type.ToString(), "UUID");
    //    DataType blob_type(LogicalType::kBlob);
```

[↑ Back to docs](data_type_ut_cpp_docs.md)

### `Unless`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](data_type_ut_cpp_docs.md)

### `UuidT`

```
    //    EXPECT_STREQ(DataType::TypeToString<BitmapT>().c_str(), "Bitmap");
    //    EXPECT_STREQ(DataType::TypeToString<UuidT>().c_str(), "UUID");
...
```

[↑ Back to docs](data_type_ut_cpp_docs.md)

### `under`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](data_type_ut_cpp_docs.md)

### `unit_test`

```

#include "unit_test/gtest_expand.h"

```

[↑ Back to docs](data_type_ut_cpp_docs.md)

### `use`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](data_type_ut_cpp_docs.md)

### `using`

```

using namespace infinity;
class DataTypeTest : public BaseTest {};
```

[↑ Back to docs](data_type_ut_cpp_docs.md)

### `uuid_type`

```
    //    EXPECT_EQ(bitmap_type.ToString(), "Bitmap");
    DataType uuid_type(LogicalType::kUuid);
    EXPECT_EQ(uuid_type.ToString(), "UUID");
```

[↑ Back to docs](data_type_ut_cpp_docs.md)


## V

### `Varchar`

```
    EXPECT_EQ(decimal128_type.ToString(), "Decimal");
    DataType varchar_type(LogicalType::kVarchar);
    EXPECT_EQ(varchar_type.ToString(), "Varcha...
```

[↑ Back to docs](data_type_ut_cpp_docs.md)

### `VarcharT`

```
    //    EXPECT_STREQ(DataType::TypeToString<DecimalT>().c_str(), "Decimal");
    //    EXPECT_STREQ(DataType::TypeToString<VarcharT>().c_str(), "Var...
```

[↑ Back to docs](data_type_ut_cpp_docs.md)

### `Version`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](data_type_ut_cpp_docs.md)

### `varchar_type`

```
    EXPECT_EQ(decimal128_type.ToString(), "Decimal");
    DataType varchar_type(LogicalType::kVarchar);
    EXPECT_EQ(varchar_type.ToString(), "Varcha...
```

[↑ Back to docs](data_type_ut_cpp_docs.md)

### `vector`

```
    //    EXPECT_EQ(blob_type.ToString(), "Blob");
    DataType vector_type(LogicalType::kEmbedding);
    EXPECT_EQ(vector_type.ToString(), "Embedding...
```

[↑ Back to docs](data_type_ut_cpp_docs.md)

### `vector_type`

```
    //    EXPECT_EQ(blob_type.ToString(), "Blob");
    DataType vector_type(LogicalType::kEmbedding);
    EXPECT_EQ(vector_type.ToString(), "Embedding...
```

[↑ Back to docs](data_type_ut_cpp_docs.md)


## W

### `WARRANTIES`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](data_type_ut_cpp_docs.md)

### `WITHOUT`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](data_type_ut_cpp_docs.md)

### `WriteAdv`

```
        char *ptr = buf_beg;
        data_type->WriteAdv(ptr);
        EXPECT_EQ(ptr - buf_beg, exp_size);
```

[↑ Back to docs](data_type_ut_cpp_docs.md)

### `with`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](data_type_ut_cpp_docs.md)

### `writing`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](data_type_ut_cpp_docs.md)

### `www`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](data_type_ut_cpp_docs.md)


## Y

### `You`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](data_type_ut_cpp_docs.md)

### `you`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](data_type_ut_cpp_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
