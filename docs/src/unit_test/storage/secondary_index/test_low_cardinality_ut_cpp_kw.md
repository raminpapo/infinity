# Keywords Index: test_low_cardinality_ut.cpp

**Source:** `src/unit_test/storage/secondary_index/test_low_cardinality_ut.cpp`
**Total Keywords:** 188

---


## A

### `ANY`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](test_low_cardinality_ut_cpp_docs.md)

### `ASSERT_NE`

```
    auto *index = GetSecondaryIndexDataWithCardinality<LowCardinalityTag>(data_type, chunk_row_count, true);
    ASSERT_NE(index, nullptr);

```

[↑ Back to docs](test_low_cardinality_ut_cpp_docs.md)

### `All`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](test_low_cardinality_ut_cpp_docs.md)

### `Apache`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](test_low_cardinality_ut_cpp_docs.md)

### `actual`

```

        // Count actual offsets in bitmap
        u32 actual_count = 0;
```

[↑ Back to docs](test_low_cardinality_ut_cpp_docs.md)

### `actual_count`

```
        // Count actual offsets in bitmap
        u32 actual_count = 0;
        bitmap->RoaringBitmapApplyFunc([&actual_count](u32 offset) -> bool {
```

[↑ Back to docs](test_low_cardinality_ut_cpp_docs.md)

### `actual_offsets`

```
        // Verify offsets for this key
        std::vector<u32> actual_offsets;
        bitmap->RoaringBitmapApplyFunc([&actual_offsets](u32 offset) -...
```

[↑ Back to docs](test_low_cardinality_ut_cpp_docs.md)

### `agreed`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](test_low_cardinality_ut_cpp_docs.md)

### `and`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](test_low_cardinality_ut_cpp_docs.md)

### `apache`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](test_low_cardinality_ut_cpp_docs.md)

### `applicable`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](test_low_cardinality_ut_cpp_docs.md)

### `are`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](test_low_cardinality_ut_cpp_docs.md)

### `auto`

```
    // Create test data
    auto test_data = CreateLowCardinalityData<i32>(chunk_row_count, unique_values);

```

[↑ Back to docs](test_low_cardinality_ut_cpp_docs.md)


## B

### `BASIS`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](test_low_cardinality_ut_cpp_docs.md)

### `BaseTest`

```

class LowCardinalitySecondaryIndexTest : public BaseTest {
public:
```

[↑ Back to docs](test_low_cardinality_ut_cpp_docs.md)

### `Bitmap`

```
        i32 key = static_cast<i32>(i);
        const auto *bitmap = static_cast<const Bitmap *>(index->GetOffsetsForKeyPtr(&key));
        ASSERT_NE(b...
```

[↑ Back to docs](test_low_cardinality_ut_cpp_docs.md)

### `base_test`

```

import :ut.base_test;

```

[↑ Back to docs](test_low_cardinality_ut_cpp_docs.md)

### `begin`

```

        std::sort(actual_offsets.begin(), actual_offsets.end());
        std::sort(expected_offsets.begin(), expected_offsets.end());
```

[↑ Back to docs](test_low_cardinality_ut_cpp_docs.md)

### `bitmap`

```
import :secondary_index_data;
import :roaring_bitmap;

```

[↑ Back to docs](test_low_cardinality_ut_cpp_docs.md)

### `bool`

```
        u32 actual_count = 0;
        bitmap->RoaringBitmapApplyFunc([&actual_count](u32 offset) -> bool {
            actual_count++;
```

[↑ Back to docs](test_low_cardinality_ut_cpp_docs.md)

### `both`

```

    // Create both high and low cardinality indexes
    auto data_type = std::make_shared<DataType>(LogicalType::kInteger);
```

[↑ Back to docs](test_low_cardinality_ut_cpp_docs.md)


## C

### `CONDITIONS`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](test_low_cardinality_ut_cpp_docs.md)

### `Copyright`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](test_low_cardinality_ut_cpp_docs.md)

### `Count`

```
    // Verify unique key count
    EXPECT_EQ(index->GetUniqueKeyCount(), unique_values);

```

[↑ Back to docs](test_low_cardinality_ut_cpp_docs.md)

### `Create`

```
    template <typename T>
    std::multimap<T, u32> CreateLowCardinalityData(u32 chunk_row_count, u32 unique_values = 5) {
        std::multimap<T, u3...
```

[↑ Back to docs](test_low_cardinality_ut_cpp_docs.md)

### `CreateLowCardinalityData`

```
    template <typename T>
    std::multimap<T, u32> CreateLowCardinalityData(u32 chunk_row_count, u32 unique_values = 5) {
        std::multimap<T, u3...
```

[↑ Back to docs](test_low_cardinality_ut_cpp_docs.md)

### `cardinality`

```

module infinity_core:ut.test_low_cardinality;

```

[↑ Back to docs](test_low_cardinality_ut_cpp_docs.md)

### `chunk_row_count`

```
    template <typename T>
    std::multimap<T, u32> CreateLowCardinalityData(u32 chunk_row_count, u32 unique_values = 5) {
        std::multimap<T, u3...
```

[↑ Back to docs](test_low_cardinality_ut_cpp_docs.md)

### `class`

```

class LowCardinalitySecondaryIndexTest : public BaseTest {
public:
```

[↑ Back to docs](test_low_cardinality_ut_cpp_docs.md)

### `compliance`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](test_low_cardinality_ut_cpp_docs.md)

### `const`

```
TEST_F(LowCardinalitySecondaryIndexTest, TestIntegerLowCardinality) {
    const u32 chunk_row_count = 100;
    const u32 unique_values = 5;
```

[↑ Back to docs](test_low_cardinality_ut_cpp_docs.md)

### `copy`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](test_low_cardinality_ut_cpp_docs.md)

### `correct`

```

    // Verify low cardinality index has correct data
    for (u32 i = 0; i < unique_values; ++i) {
```

[↑ Back to docs](test_low_cardinality_ut_cpp_docs.md)

### `count`

```
    template <typename T>
    std::multimap<T, u32> CreateLowCardinalityData(u32 chunk_row_count, u32 unique_values = 5) {
        std::multimap<T, u3...
```

[↑ Back to docs](test_low_cardinality_ut_cpp_docs.md)

### `create`

```
protected:
    // Helper function to create test data with low cardinality
    template <typename T>
```

[↑ Back to docs](test_low_cardinality_ut_cpp_docs.md)


## D

### `DataType`

```
    // Create low cardinality secondary index
    auto data_type = std::make_shared<DataType>(LogicalType::kInteger);
    auto *index = GetSecondaryIn...
```

[↑ Back to docs](test_low_cardinality_ut_cpp_docs.md)

### `data`

```
import third_party;
import :secondary_index_data;
import :roaring_bitmap;
```

[↑ Back to docs](test_low_cardinality_ut_cpp_docs.md)

### `data_key`

```
        u32 expected_count = 0;
        for (const auto &[data_key, offset] : test_data) {
            if (data_key == key) {
```

[↑ Back to docs](test_low_cardinality_ut_cpp_docs.md)

### `data_type`

```

import data_type;
import logical_type;
```

[↑ Back to docs](test_low_cardinality_ut_cpp_docs.md)

### `default`

```
public:
    LowCardinalitySecondaryIndexTest() = default;
    ~LowCardinalitySecondaryIndexTest() = default;
```

[↑ Back to docs](test_low_cardinality_ut_cpp_docs.md)

### `delete`

```

    delete index;
}
```

[↑ Back to docs](test_low_cardinality_ut_cpp_docs.md)

### `distinct`

```
        for (u32 i = 0; i < chunk_row_count; ++i) {
            T key = static_cast<T>(i % unique_values); // Only 'unique_values' distinct keys
     ...
```

[↑ Back to docs](test_low_cardinality_ut_cpp_docs.md)

### `distributed`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](test_low_cardinality_ut_cpp_docs.md)


## E

### `EXPECT_EQ`

```
    // Verify unique key count
    EXPECT_EQ(index->GetUniqueKeyCount(), unique_values);

```

[↑ Back to docs](test_low_cardinality_ut_cpp_docs.md)

### `EXPECT_LT`

```
    for (u32 i = 1; i < unique_values; ++i) {
        EXPECT_LT(unique_keys[i - 1], unique_keys[i]);
    }
```

[↑ Back to docs](test_low_cardinality_ut_cpp_docs.md)

### `EXPECT_NE`

```
    EXPECT_EQ(low_card_index->GetUniqueKeyCount(), unique_values);
    EXPECT_NE(low_card_index->GetUniqueKeysPtr(), nullptr);

```

[↑ Back to docs](test_low_cardinality_ut_cpp_docs.md)

### `Expected`

```

        // Expected offsets for this key
        std::vector<u32> expected_offsets;
```

[↑ Back to docs](test_low_cardinality_ut_cpp_docs.md)

### `either`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](test_low_cardinality_ut_cpp_docs.md)

### `emplace`

```
            T key = static_cast<T>(i % unique_values); // Only 'unique_values' distinct keys
            test_data.emplace(key, i);
        }
```

[↑ Back to docs](test_low_cardinality_ut_cpp_docs.md)

### `empty`

```

    // Create empty test data
    std::multimap<i32, u32> test_data;
```

[↑ Back to docs](test_low_cardinality_ut_cpp_docs.md)

### `end`

```

        std::sort(actual_offsets.begin(), actual_offsets.end());
        std::sort(expected_offsets.begin(), expected_offsets.end());
```

[↑ Back to docs](test_low_cardinality_ut_cpp_docs.md)

### `except`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](test_low_cardinality_ut_cpp_docs.md)

### `expected`

```

        // Count expected offsets for this key
        u32 expected_count = 0;
```

[↑ Back to docs](test_low_cardinality_ut_cpp_docs.md)

### `expected_count`

```
        // Count expected offsets for this key
        u32 expected_count = 0;
        for (const auto &[data_key, offset] : test_data) {
```

[↑ Back to docs](test_low_cardinality_ut_cpp_docs.md)

### `expected_offsets`

```
        // Expected offsets for this key
        std::vector<u32> expected_offsets;
        for (const auto &[data_key, offset] : test_data) {
```

[↑ Back to docs](test_low_cardinality_ut_cpp_docs.md)

### `express`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](test_low_cardinality_ut_cpp_docs.md)


## F

### `file`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](test_low_cardinality_ut_cpp_docs.md)

### `float`

```

    // Create test data with float keys
    std::multimap<float, u32> test_data;
```

[↑ Back to docs](test_low_cardinality_ut_cpp_docs.md)

### `for`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](test_low_cardinality_ut_cpp_docs.md)

### `function`

```
protected:
    // Helper function to create test data with low cardinality
    template <typename T>
```

[↑ Back to docs](test_low_cardinality_ut_cpp_docs.md)


## G

### `GetOffsetsForKeyPtr`

```
        i32 key = static_cast<i32>(i);
        const auto *bitmap = static_cast<const Bitmap *>(index->GetOffsetsForKeyPtr(&key));
        ASSERT_NE(b...
```

[↑ Back to docs](test_low_cardinality_ut_cpp_docs.md)

### `GetSecondaryIndexDataWithCardinality`

```
    auto data_type = std::make_shared<DataType>(LogicalType::kInteger);
    auto *index = GetSecondaryIndexDataWithCardinality<LowCardinalityTag>(data...
```

[↑ Back to docs](test_low_cardinality_ut_cpp_docs.md)

### `GetUniqueKeyCount`

```
    // Verify unique key count
    EXPECT_EQ(index->GetUniqueKeyCount(), unique_values);

```

[↑ Back to docs](test_low_cardinality_ut_cpp_docs.md)

### `GetUniqueKeysPtr`

```
    // Test range queries
    const i32 *unique_keys = static_cast<const i32 *>(index->GetUniqueKeysPtr());
    ASSERT_NE(unique_keys, nullptr);
```

[↑ Back to docs](test_low_cardinality_ut_cpp_docs.md)

### `getting`

```

    // Test getting offsets for specific keys
    for (u32 i = 0; i < unique_values; ++i) {
```

[↑ Back to docs](test_low_cardinality_ut_cpp_docs.md)

### `governing`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](test_low_cardinality_ut_cpp_docs.md)

### `gtest_expand`

```

#include "unit_test/gtest_expand.h"

```

[↑ Back to docs](test_low_cardinality_ut_cpp_docs.md)


## H

### `Helper`

```
protected:
    // Helper function to create test data with low cardinality
    template <typename T>
```

[↑ Back to docs](test_low_cardinality_ut_cpp_docs.md)

### `High`

```

TEST_F(LowCardinalitySecondaryIndexTest, TestComparisonWithHighCardinality) {
    const u32 chunk_row_count = 100;
```

[↑ Back to docs](test_low_cardinality_ut_cpp_docs.md)

### `HighCardinalityTag`

```
    auto data_type = std::make_shared<DataType>(LogicalType::kInteger);
    auto *high_card_index = GetSecondaryIndexDataWithCardinality<HighCardinali...
```

[↑ Back to docs](test_low_cardinality_ut_cpp_docs.md)

### `has`

```

    // Verify low cardinality index has correct data
    for (u32 i = 0; i < unique_values; ++i) {
```

[↑ Back to docs](test_low_cardinality_ut_cpp_docs.md)

### `have`

```

    // High cardinality should have 0 unique keys (default implementation)
    EXPECT_EQ(high_card_index->GetUniqueKeyCount(), 0);
```

[↑ Back to docs](test_low_cardinality_ut_cpp_docs.md)

### `high`

```

    // Create both high and low cardinality indexes
    auto data_type = std::make_shared<DataType>(LogicalType::kInteger);
```

[↑ Back to docs](test_low_cardinality_ut_cpp_docs.md)

### `high_card_index`

```
    auto data_type = std::make_shared<DataType>(LogicalType::kInteger);
    auto *high_card_index = GetSecondaryIndexDataWithCardinality<HighCardinali...
```

[↑ Back to docs](test_low_cardinality_ut_cpp_docs.md)

### `https`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](test_low_cardinality_ut_cpp_docs.md)


## I

### `Inc`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](test_low_cardinality_ut_cpp_docs.md)

### `InfiniFlow`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](test_low_cardinality_ut_cpp_docs.md)

### `Insert`

```

    // Insert data
    index->InsertData(&test_data);
```

[↑ Back to docs](test_low_cardinality_ut_cpp_docs.md)

### `InsertData`

```
    // Insert data
    index->InsertData(&test_data);

```

[↑ Back to docs](test_low_cardinality_ut_cpp_docs.md)

### `i16`

```
    // Create test data with only one unique value
    auto test_data = CreateLowCardinalityData<i16>(chunk_row_count, unique_values);

```

[↑ Back to docs](test_low_cardinality_ut_cpp_docs.md)

### `i32`

```
    // Create test data
    auto test_data = CreateLowCardinalityData<i32>(chunk_row_count, unique_values);

```

[↑ Back to docs](test_low_cardinality_ut_cpp_docs.md)

### `implementation`

```

    // High cardinality should have 0 unique keys (default implementation)
    EXPECT_EQ(high_card_index->GetUniqueKeyCount(), 0);
```

[↑ Back to docs](test_low_cardinality_ut_cpp_docs.md)

### `implied`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](test_low_cardinality_ut_cpp_docs.md)

### `import`

```

import :ut.base_test;

```

[↑ Back to docs](test_low_cardinality_ut_cpp_docs.md)

### `include`

```

#include "unit_test/gtest_expand.h"

```

[↑ Back to docs](test_low_cardinality_ut_cpp_docs.md)

### `index`

```
import third_party;
import :secondary_index_data;
import :roaring_bitmap;
```

[↑ Back to docs](test_low_cardinality_ut_cpp_docs.md)

### `indexes`

```

    // Create both high and low cardinality indexes
    auto data_type = std::make_shared<DataType>(LogicalType::kInteger);
```

[↑ Back to docs](test_low_cardinality_ut_cpp_docs.md)

### `infinity`

```

module infinity_core:ut.test_low_cardinality;

```

[↑ Back to docs](test_low_cardinality_ut_cpp_docs.md)

### `infinity_core`

```

module infinity_core:ut.test_low_cardinality;

```

[↑ Back to docs](test_low_cardinality_ut_cpp_docs.md)

### `into`

```

    // Insert same data into both
    high_card_index->InsertData(&test_data);
```

[↑ Back to docs](test_low_cardinality_ut_cpp_docs.md)


## K

### `KIND`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](test_low_cardinality_ut_cpp_docs.md)

### `key`

```

        // Create low cardinality data - many rows with same key values
        for (u32 i = 0; i < chunk_row_count; ++i) {
```

[↑ Back to docs](test_low_cardinality_ut_cpp_docs.md)

### `keys`

```
        for (u32 i = 0; i < chunk_row_count; ++i) {
            T key = static_cast<T>(i % unique_values); // Only 'unique_values' distinct keys
     ...
```

[↑ Back to docs](test_low_cardinality_ut_cpp_docs.md)


## L

### `LICENSE`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](test_low_cardinality_ut_cpp_docs.md)

### `License`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](test_low_cardinality_ut_cpp_docs.md)

### `Licensed`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](test_low_cardinality_ut_cpp_docs.md)

### `LogicalType`

```
    // Create low cardinality secondary index
    auto data_type = std::make_shared<DataType>(LogicalType::kInteger);
    auto *index = GetSecondaryIn...
```

[↑ Back to docs](test_low_cardinality_ut_cpp_docs.md)

### `Low`

```

class LowCardinalitySecondaryIndexTest : public BaseTest {
public:
```

[↑ Back to docs](test_low_cardinality_ut_cpp_docs.md)

### `LowCardinalitySecondaryIndexTest`

```

class LowCardinalitySecondaryIndexTest : public BaseTest {
public:
```

[↑ Back to docs](test_low_cardinality_ut_cpp_docs.md)

### `LowCardinalityTag`

```
    auto data_type = std::make_shared<DataType>(LogicalType::kInteger);
    auto *index = GetSecondaryIndexDataWithCardinality<LowCardinalityTag>(data...
```

[↑ Back to docs](test_low_cardinality_ut_cpp_docs.md)

### `language`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](test_low_cardinality_ut_cpp_docs.md)

### `law`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](test_low_cardinality_ut_cpp_docs.md)

### `licenses`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](test_low_cardinality_ut_cpp_docs.md)

### `limitations`

```
// See the License for the specific language governing permissions and
// limitations under the License.

```

[↑ Back to docs](test_low_cardinality_ut_cpp_docs.md)

### `logical_type`

```
import data_type;
import logical_type;

```

[↑ Back to docs](test_low_cardinality_ut_cpp_docs.md)

### `lookup`

```

    // Test specific key lookup
    for (u32 i = 0; i < unique_values; ++i) {
```

[↑ Back to docs](test_low_cardinality_ut_cpp_docs.md)

### `low`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](test_low_cardinality_ut_cpp_docs.md)

### `low_card_index`

```
    auto *high_card_index = GetSecondaryIndexDataWithCardinality<HighCardinalityTag>(data_type, chunk_row_count, true);
    auto *low_card_index = Get...
```

[↑ Back to docs](test_low_cardinality_ut_cpp_docs.md)


## M

### `make_shared`

```
    // Create low cardinality secondary index
    auto data_type = std::make_shared<DataType>(LogicalType::kInteger);
    auto *index = GetSecondaryIn...
```

[↑ Back to docs](test_low_cardinality_ut_cpp_docs.md)

### `many`

```

        // Create low cardinality data - many rows with same key values
        for (u32 i = 0; i < chunk_row_count; ++i) {
```

[↑ Back to docs](test_low_cardinality_ut_cpp_docs.md)

### `may`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](test_low_cardinality_ut_cpp_docs.md)

### `module`

```

module;

```

[↑ Back to docs](test_low_cardinality_ut_cpp_docs.md)

### `multimap`

```
    template <typename T>
    std::multimap<T, u32> CreateLowCardinalityData(u32 chunk_row_count, u32 unique_values = 5) {
        std::multimap<T, u3...
```

[↑ Back to docs](test_low_cardinality_ut_cpp_docs.md)


## N

### `namespace`

```

using namespace infinity;

```

[↑ Back to docs](test_low_cardinality_ut_cpp_docs.md)

### `not`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](test_low_cardinality_ut_cpp_docs.md)

### `nullptr`

```
    auto *index = GetSecondaryIndexDataWithCardinality<LowCardinalityTag>(data_type, chunk_row_count, true);
    ASSERT_NE(index, nullptr);

```

[↑ Back to docs](test_low_cardinality_ut_cpp_docs.md)


## O

### `Only`

```
        for (u32 i = 0; i < chunk_row_count; ++i) {
            T key = static_cast<T>(i % unique_values); // Only 'unique_values' distinct keys
     ...
```

[↑ Back to docs](test_low_cardinality_ut_cpp_docs.md)

### `obtain`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](test_low_cardinality_ut_cpp_docs.md)

### `offset`

```

    // Test getting offsets for specific keys
    for (u32 i = 0; i < unique_values; ++i) {
```

[↑ Back to docs](test_low_cardinality_ut_cpp_docs.md)

### `offset_count`

```
    // All offsets should be in this single bitmap
    u32 offset_count = 0;
    bitmap->RoaringBitmapApplyFunc([&offset_count](u32 offset) -> bool {
```

[↑ Back to docs](test_low_cardinality_ut_cpp_docs.md)

### `offsets`

```

    // Test getting offsets for specific keys
    for (u32 i = 0; i < unique_values; ++i) {
```

[↑ Back to docs](test_low_cardinality_ut_cpp_docs.md)

### `one`

```

    // Create test data with only one unique value
    auto test_data = CreateLowCardinalityData<i16>(chunk_row_count, unique_values);
```

[↑ Back to docs](test_low_cardinality_ut_cpp_docs.md)

### `only`

```

    // Create test data with only one unique value
    auto test_data = CreateLowCardinalityData<i16>(chunk_row_count, unique_values);
```

[↑ Back to docs](test_low_cardinality_ut_cpp_docs.md)

### `org`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](test_low_cardinality_ut_cpp_docs.md)


## P

### `permissions`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](test_low_cardinality_ut_cpp_docs.md)

### `protected`

```

protected:
    // Helper function to create test data with low cardinality
```

[↑ Back to docs](test_low_cardinality_ut_cpp_docs.md)

### `public`

```

class LowCardinalitySecondaryIndexTest : public BaseTest {
public:
```

[↑ Back to docs](test_low_cardinality_ut_cpp_docs.md)

### `push_back`

```
        bitmap->RoaringBitmapApplyFunc([&actual_offsets](u32 offset) -> bool {
            actual_offsets.push_back(offset);
            return true;
```

[↑ Back to docs](test_low_cardinality_ut_cpp_docs.md)


## Q

### `queries`

```

    // Test range queries
    const i32 *unique_keys = static_cast<const i32 *>(index->GetUniqueKeysPtr());
```

[↑ Back to docs](test_low_cardinality_ut_cpp_docs.md)


## R

### `RoaringBitmapApplyFunc`

```
        u32 actual_count = 0;
        bitmap->RoaringBitmapApplyFunc([&actual_count](u32 offset) -> bool {
            actual_count++;
```

[↑ Back to docs](test_low_cardinality_ut_cpp_docs.md)

### `range`

```

    // Test range queries
    const i32 *unique_keys = static_cast<const i32 *>(index->GetUniqueKeysPtr());
```

[↑ Back to docs](test_low_cardinality_ut_cpp_docs.md)

### `required`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](test_low_cardinality_ut_cpp_docs.md)

### `reserved`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](test_low_cardinality_ut_cpp_docs.md)

### `return`

```

        return test_data;
    }
```

[↑ Back to docs](test_low_cardinality_ut_cpp_docs.md)

### `rights`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](test_low_cardinality_ut_cpp_docs.md)

### `roaring_bitmap`

```
import :secondary_index_data;
import :roaring_bitmap;

```

[↑ Back to docs](test_low_cardinality_ut_cpp_docs.md)

### `rows`

```

        // Create low cardinality data - many rows with same key values
        for (u32 i = 0; i < chunk_row_count; ++i) {
```

[↑ Back to docs](test_low_cardinality_ut_cpp_docs.md)


## S

### `See`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](test_low_cardinality_ut_cpp_docs.md)

### `same`

```

        // Create low cardinality data - many rows with same key values
        for (u32 i = 0; i < chunk_row_count; ++i) {
```

[↑ Back to docs](test_low_cardinality_ut_cpp_docs.md)

### `secondary`

```
import third_party;
import :secondary_index_data;
import :roaring_bitmap;
```

[↑ Back to docs](test_low_cardinality_ut_cpp_docs.md)

### `secondary_index_data`

```
import third_party;
import :secondary_index_data;
import :roaring_bitmap;
```

[↑ Back to docs](test_low_cardinality_ut_cpp_docs.md)

### `should`

```

    // All offsets should be in this single bitmap
    u32 offset_count = 0;
```

[↑ Back to docs](test_low_cardinality_ut_cpp_docs.md)

### `single`

```

    // Verify single unique key
    EXPECT_EQ(index->GetUniqueKeyCount(), 1);
```

[↑ Back to docs](test_low_cardinality_ut_cpp_docs.md)

### `software`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](test_low_cardinality_ut_cpp_docs.md)

### `sort`

```

    // Verify unique keys are sorted
    for (u32 i = 1; i < unique_values; ++i) {
```

[↑ Back to docs](test_low_cardinality_ut_cpp_docs.md)

### `sorted`

```

    // Verify unique keys are sorted
    for (u32 i = 1; i < unique_values; ++i) {
```

[↑ Back to docs](test_low_cardinality_ut_cpp_docs.md)

### `specific`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](test_low_cardinality_ut_cpp_docs.md)

### `static_cast`

```
        for (u32 i = 0; i < chunk_row_count; ++i) {
            T key = static_cast<T>(i % unique_values); // Only 'unique_values' distinct keys
     ...
```

[↑ Back to docs](test_low_cardinality_ut_cpp_docs.md)

### `std`

```
    template <typename T>
    std::multimap<T, u32> CreateLowCardinalityData(u32 chunk_row_count, u32 unique_values = 5) {
        std::multimap<T, u3...
```

[↑ Back to docs](test_low_cardinality_ut_cpp_docs.md)


## T

### `TEST_F`

```

TEST_F(LowCardinalitySecondaryIndexTest, TestIntegerLowCardinality) {
    const u32 chunk_row_count = 100;
```

[↑ Back to docs](test_low_cardinality_ut_cpp_docs.md)

### `Test`

```

class LowCardinalitySecondaryIndexTest : public BaseTest {
public:
```

[↑ Back to docs](test_low_cardinality_ut_cpp_docs.md)

### `TestComparisonWithHighCardinality`

```

TEST_F(LowCardinalitySecondaryIndexTest, TestComparisonWithHighCardinality) {
    const u32 chunk_row_count = 100;
```

[↑ Back to docs](test_low_cardinality_ut_cpp_docs.md)

### `TestEmptyIndex`

```

TEST_F(LowCardinalitySecondaryIndexTest, TestEmptyIndex) {
    const u32 chunk_row_count = 0;
```

[↑ Back to docs](test_low_cardinality_ut_cpp_docs.md)

### `TestFloatLowCardinality`

```

TEST_F(LowCardinalitySecondaryIndexTest, TestFloatLowCardinality) {
    const u32 chunk_row_count = 80;
```

[↑ Back to docs](test_low_cardinality_ut_cpp_docs.md)

### `TestIntegerLowCardinality`

```

TEST_F(LowCardinalitySecondaryIndexTest, TestIntegerLowCardinality) {
    const u32 chunk_row_count = 100;
```

[↑ Back to docs](test_low_cardinality_ut_cpp_docs.md)

### `TestSingleValueCardinality`

```

TEST_F(LowCardinalitySecondaryIndexTest, TestSingleValueCardinality) {
    const u32 chunk_row_count = 50;
```

[↑ Back to docs](test_low_cardinality_ut_cpp_docs.md)

### `template`

```
    // Helper function to create test data with low cardinality
    template <typename T>
    std::multimap<T, u32> CreateLowCardinalityData(u32 chunk...
```

[↑ Back to docs](test_low_cardinality_ut_cpp_docs.md)

### `test`

```

#include "unit_test/gtest_expand.h"

```

[↑ Back to docs](test_low_cardinality_ut_cpp_docs.md)

### `test_data`

```
    std::multimap<T, u32> CreateLowCardinalityData(u32 chunk_row_count, u32 unique_values = 5) {
        std::multimap<T, u32> test_data;

```

[↑ Back to docs](test_low_cardinality_ut_cpp_docs.md)

### `test_low_cardinality`

```

module infinity_core:ut.test_low_cardinality;

```

[↑ Back to docs](test_low_cardinality_ut_cpp_docs.md)

### `the`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](test_low_cardinality_ut_cpp_docs.md)

### `third_party`

```

import third_party;
import :secondary_index_data;
```

[↑ Back to docs](test_low_cardinality_ut_cpp_docs.md)

### `this`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](test_low_cardinality_ut_cpp_docs.md)

### `to`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](test_low_cardinality_ut_cpp_docs.md)

### `true`

```
    auto data_type = std::make_shared<DataType>(LogicalType::kInteger);
    auto *index = GetSecondaryIndexDataWithCardinality<LowCardinalityTag>(data...
```

[↑ Back to docs](test_low_cardinality_ut_cpp_docs.md)

### `typename`

```
    // Helper function to create test data with low cardinality
    template <typename T>
    std::multimap<T, u32> CreateLowCardinalityData(u32 chunk...
```

[↑ Back to docs](test_low_cardinality_ut_cpp_docs.md)


## U

### `Unless`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](test_low_cardinality_ut_cpp_docs.md)

### `u32`

```
    template <typename T>
    std::multimap<T, u32> CreateLowCardinalityData(u32 chunk_row_count, u32 unique_values = 5) {
        std::multimap<T, u3...
```

[↑ Back to docs](test_low_cardinality_ut_cpp_docs.md)

### `under`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](test_low_cardinality_ut_cpp_docs.md)

### `unique`

```
    template <typename T>
    std::multimap<T, u32> CreateLowCardinalityData(u32 chunk_row_count, u32 unique_values = 5) {
        std::multimap<T, u3...
```

[↑ Back to docs](test_low_cardinality_ut_cpp_docs.md)

### `unique_float_keys`

```
    std::multimap<float, u32> test_data;
    std::vector<float> unique_float_keys = {1.5f, 2.5f, 3.5f, 4.5f};

```

[↑ Back to docs](test_low_cardinality_ut_cpp_docs.md)

### `unique_keys`

```
    // Test range queries
    const i32 *unique_keys = static_cast<const i32 *>(index->GetUniqueKeysPtr());
    ASSERT_NE(unique_keys, nullptr);
```

[↑ Back to docs](test_low_cardinality_ut_cpp_docs.md)

### `unique_values`

```
    template <typename T>
    std::multimap<T, u32> CreateLowCardinalityData(u32 chunk_row_count, u32 unique_values = 5) {
        std::multimap<T, u3...
```

[↑ Back to docs](test_low_cardinality_ut_cpp_docs.md)

### `unit_test`

```

#include "unit_test/gtest_expand.h"

```

[↑ Back to docs](test_low_cardinality_ut_cpp_docs.md)

### `use`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](test_low_cardinality_ut_cpp_docs.md)

### `using`

```

using namespace infinity;

```

[↑ Back to docs](test_low_cardinality_ut_cpp_docs.md)


## V

### `Verify`

```

    // Verify unique key count
    EXPECT_EQ(index->GetUniqueKeyCount(), unique_values);
```

[↑ Back to docs](test_low_cardinality_ut_cpp_docs.md)

### `Version`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](test_low_cardinality_ut_cpp_docs.md)

### `value`

```
    template <typename T>
    std::multimap<T, u32> CreateLowCardinalityData(u32 chunk_row_count, u32 unique_values = 5) {
        std::multimap<T, u3...
```

[↑ Back to docs](test_low_cardinality_ut_cpp_docs.md)

### `values`

```
    template <typename T>
    std::multimap<T, u32> CreateLowCardinalityData(u32 chunk_row_count, u32 unique_values = 5) {
        std::multimap<T, u3...
```

[↑ Back to docs](test_low_cardinality_ut_cpp_docs.md)

### `vector`

```
    std::multimap<float, u32> test_data;
    std::vector<float> unique_float_keys = {1.5f, 2.5f, 3.5f, 4.5f};

```

[↑ Back to docs](test_low_cardinality_ut_cpp_docs.md)


## W

### `WARRANTIES`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](test_low_cardinality_ut_cpp_docs.md)

### `WITHOUT`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](test_low_cardinality_ut_cpp_docs.md)

### `with`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](test_low_cardinality_ut_cpp_docs.md)

### `writing`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](test_low_cardinality_ut_cpp_docs.md)

### `www`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](test_low_cardinality_ut_cpp_docs.md)


## Y

### `You`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](test_low_cardinality_ut_cpp_docs.md)

### `you`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](test_low_cardinality_ut_cpp_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
