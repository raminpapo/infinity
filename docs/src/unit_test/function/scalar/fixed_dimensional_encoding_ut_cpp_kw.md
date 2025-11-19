# Keywords Index: fixed_dimensional_encoding_ut.cpp

**Source:** `src/unit_test/function/scalar/fixed_dimensional_encoding_ut.cpp`
**Total Keywords:** 252

---


## A

### `AMS`

```
TEST_F(FixedDimensionalEncodingTest, ams_projection_test) {
    // Test encoding with AMS sketch projection
    FixedDimensionalEncodingConfig config;
```

[↑ Back to docs](fixed_dimensional_encoding_ut_cpp_docs.md)

### `AMS_SKETCH`

```
    config.num_simhash_projections = 0;
    config.projection_type = FixedDimensionalEncodingConfig::ProjectionType::AMS_SKETCH;
    config.projection...
```

[↑ Back to docs](fixed_dimensional_encoding_ut_cpp_docs.md)

### `ANY`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](fixed_dimensional_encoding_ut_cpp_docs.md)

### `AVERAGE`

```
TEST_F(FixedDimensionalEncodingTest, document_encoding_test) {
    // Test document encoding (AVERAGE type)
    FixedDimensionalEncodingConfig config;
```

[↑ Back to docs](fixed_dimensional_encoding_ut_cpp_docs.md)

### `All`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](fixed_dimensional_encoding_ut_cpp_docs.md)

### `Allow`

```
    // With fill_empty_partitions enabled, we expect fewer zero partitions
    EXPECT_LE(zero_partitions, 6); // Allow some zero partitions but not al...
```

[↑ Back to docs](fixed_dimensional_encoding_ut_cpp_docs.md)

### `Apache`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](fixed_dimensional_encoding_ut_cpp_docs.md)

### `ApplyCountSketchToVector`

```

    // Test ApplyCountSketchToVector
    std::vector<float> input = {1.0f, 2.0f, 3.0f, 4.0f, 5.0f};
```

[↑ Back to docs](fixed_dimensional_encoding_ut_cpp_docs.md)

### `abs`

```
    for (float val : result) {
        if (std::abs(val) > 1e-6f) {
            has_non_zero = true;
```

[↑ Back to docs](fixed_dimensional_encoding_ut_cpp_docs.md)

### `agreed`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](fixed_dimensional_encoding_ut_cpp_docs.md)

### `all`

```
    // With fill_empty_partitions enabled, we expect fewer zero partitions
    EXPECT_LE(zero_partitions, 6); // Allow some zero partitions but not al...
```

[↑ Back to docs](fixed_dimensional_encoding_ut_cpp_docs.md)

### `ams_projection_test`

```

TEST_F(FixedDimensionalEncodingTest, ams_projection_test) {
    // Test encoding with AMS sketch projection
```

[↑ Back to docs](fixed_dimensional_encoding_ut_cpp_docs.md)

### `and`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](fixed_dimensional_encoding_ut_cpp_docs.md)

### `apache`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](fixed_dimensional_encoding_ut_cpp_docs.md)

### `applicable`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](fixed_dimensional_encoding_ut_cpp_docs.md)

### `auto`

```

    auto result = GenerateFixedDimensionalEncoding(tensor_data, config);
    EXPECT_TRUE(result.has_value());
```

[↑ Back to docs](fixed_dimensional_encoding_ut_cpp_docs.md)

### `average`

```

    // Should be average of the two points: [(2+6)/2, (4+8)/2] = [4, 6]
    EXPECT_FLOAT_EQ(encoding[0], 4.0f);
```

[↑ Back to docs](fixed_dimensional_encoding_ut_cpp_docs.md)


## B

### `BASIS`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](fixed_dimensional_encoding_ut_cpp_docs.md)

### `BaseTest`

```

class FixedDimensionalEncodingTest : public BaseTest {};

```

[↑ Back to docs](fixed_dimensional_encoding_ut_cpp_docs.md)

### `base_test`

```

import :ut.base_test;
import :fixed_dimensional_encoding;
```

[↑ Back to docs](fixed_dimensional_encoding_ut_cpp_docs.md)

### `basic`

```
TEST_F(FixedDimensionalEncodingTest, tensor_test) {
    // Test Tensor basic operations
    std::vector<float> data = {1.0f, 2.0f, 3.0f, 4.0f, 5.0f, 6...
```

[↑ Back to docs](fixed_dimensional_encoding_ut_cpp_docs.md)

### `behavior`

```
TEST_F(FixedDimensionalEncodingTest, random_generator_test) {
    // Test RandomGenerator deterministic behavior
    RandomGenerator rng1(42);
```

[↑ Back to docs](fixed_dimensional_encoding_ut_cpp_docs.md)

### `bits`

```
    RandomGenerator rng(123);
    HashPartitioner partitioner(3, 2, rng); // 3D points, 2 bits = 4 partitions

```

[↑ Back to docs](fixed_dimensional_encoding_ut_cpp_docs.md)

### `bool`

```
    // Count-Sketch should produce a non-zero result for non-zero input
    bool has_non_zero = false;
    for (float val : result) {
```

[↑ Back to docs](fixed_dimensional_encoding_ut_cpp_docs.md)

### `break`

```
            has_non_zero = true;
            break;
        }
```

[↑ Back to docs](fixed_dimensional_encoding_ut_cpp_docs.md)

### `but`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](fixed_dimensional_encoding_ut_cpp_docs.md)


## C

### `CONDITIONS`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](fixed_dimensional_encoding_ut_cpp_docs.md)

### `ComputeDistance`

```
    // Distance to own partition should be 0
    EXPECT_EQ(partitioner.ComputeDistance(point1, partition1), 0u);
    EXPECT_EQ(partitioner.ComputeDist...
```

[↑ Back to docs](fixed_dimensional_encoding_ut_cpp_docs.md)

### `ComputePartition`

```

    u32 partition1 = partitioner.ComputePartition(point1);
    u32 partition2 = partitioner.ComputePartition(point2);
```

[↑ Back to docs](fixed_dimensional_encoding_ut_cpp_docs.md)

### `Copyright`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](fixed_dimensional_encoding_ut_cpp_docs.md)

### `Count`

```

    EXPECT_EQ(tensor.GetPointCount(), 2);
    EXPECT_EQ(tensor.GetDimension(), 3);
```

[↑ Back to docs](fixed_dimensional_encoding_ut_cpp_docs.md)

### `class`

```

class FixedDimensionalEncodingTest : public BaseTest {};

```

[↑ Back to docs](fixed_dimensional_encoding_ut_cpp_docs.md)

### `compliance`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](fixed_dimensional_encoding_ut_cpp_docs.md)

### `config`

```

TEST_F(FixedDimensionalEncodingTest, config_test) {
    // Test default configuration
```

[↑ Back to docs](fixed_dimensional_encoding_ut_cpp_docs.md)

### `config_test`

```

TEST_F(FixedDimensionalEncodingTest, config_test) {
    // Test default configuration
```

[↑ Back to docs](fixed_dimensional_encoding_ut_cpp_docs.md)

### `configuration`

```
TEST_F(FixedDimensionalEncodingTest, config_test) {
    // Test default configuration
    FixedDimensionalEncodingConfig config;
```

[↑ Back to docs](fixed_dimensional_encoding_ut_cpp_docs.md)

### `const`

```
    std::vector<float> input = {1.0f, 2.0f, 3.0f, 4.0f, 5.0f};
    std::vector<float> result = internal::ApplyCountSketchToVector(std::span<const floa...
```

[↑ Back to docs](fixed_dimensional_encoding_ut_cpp_docs.md)

### `copy`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](fixed_dimensional_encoding_ut_cpp_docs.md)


## D

### `DEFAULT_IDENTITY`

```
    EXPECT_EQ(config.projection_dimension, 0);
    EXPECT_EQ(config.projection_type, FixedDimensionalEncodingConfig::ProjectionType::DEFAULT_IDENTITY)...
```

[↑ Back to docs](fixed_dimensional_encoding_ut_cpp_docs.md)

### `DEFAULT_SUM`

```
    EXPECT_EQ(config.seed, 1);
    EXPECT_EQ(config.encoding_type, FixedDimensionalEncodingConfig::EncodingType::DEFAULT_SUM);
    EXPECT_EQ(config.pr...
```

[↑ Back to docs](fixed_dimensional_encoding_ut_cpp_docs.md)

### `Distance`

```

    // Distance to own partition should be 0
    EXPECT_EQ(partitioner.ComputeDistance(point1, partition1), 0u);
```

[↑ Back to docs](fixed_dimensional_encoding_ut_cpp_docs.md)

### `DistanceToSimHashPartition`

```

    // Test DistanceToSimHashPartition
    u32 distance = internal::DistanceToSimHashPartition(vec, partition_index);
```

[↑ Back to docs](fixed_dimensional_encoding_ut_cpp_docs.md)

### `data`

```
    // Test Tensor basic operations
    std::vector<float> data = {1.0f, 2.0f, 3.0f, 4.0f, 5.0f, 6.0f};
    Tensor tensor(data, 3); // 2 points of dim...
```

[↑ Back to docs](fixed_dimensional_encoding_ut_cpp_docs.md)

### `default`

```
TEST_F(FixedDimensionalEncodingTest, config_test) {
    // Test default configuration
    FixedDimensionalEncodingConfig config;
```

[↑ Back to docs](fixed_dimensional_encoding_ut_cpp_docs.md)

### `deterministic`

```
TEST_F(FixedDimensionalEncodingTest, random_generator_test) {
    // Test RandomGenerator deterministic behavior
    RandomGenerator rng1(42);
```

[↑ Back to docs](fixed_dimensional_encoding_ut_cpp_docs.md)

### `dimension`

```

module infinity_core:ut.fixed_dimensional_encoding;

```

[↑ Back to docs](fixed_dimensional_encoding_ut_cpp_docs.md)

### `distance`

```
    // Test DistanceToSimHashPartition
    u32 distance = internal::DistanceToSimHashPartition(vec, partition_index);
    EXPECT_EQ(distance, 0u); // ...
```

[↑ Back to docs](fixed_dimensional_encoding_ut_cpp_docs.md)

### `distributed`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](fixed_dimensional_encoding_ut_cpp_docs.md)

### `document`

```

TEST_F(FixedDimensionalEncodingTest, document_encoding_test) {
    // Test document encoding (AVERAGE type)
```

[↑ Back to docs](fixed_dimensional_encoding_ut_cpp_docs.md)

### `document_encoding_test`

```

TEST_F(FixedDimensionalEncodingTest, document_encoding_test) {
    // Test document encoding (AVERAGE type)
```

[↑ Back to docs](fixed_dimensional_encoding_ut_cpp_docs.md)


## E

### `EXPECT_EQ`

```
    FixedDimensionalEncodingConfig config;
    EXPECT_EQ(config.dimension, 0);
    EXPECT_EQ(config.num_repetitions, 1);
```

[↑ Back to docs](fixed_dimensional_encoding_ut_cpp_docs.md)

### `EXPECT_FALSE`

```
    EXPECT_EQ(config.projection_type, FixedDimensionalEncodingConfig::ProjectionType::DEFAULT_IDENTITY);
    EXPECT_FALSE(config.fill_empty_partitions...
```

[↑ Back to docs](fixed_dimensional_encoding_ut_cpp_docs.md)

### `EXPECT_FLOAT_EQ`

```
    EXPECT_EQ(point0.size(), 3u);
    EXPECT_FLOAT_EQ(point0[0], 1.0f);
    EXPECT_FLOAT_EQ(point0[1], 2.0f);
```

[↑ Back to docs](fixed_dimensional_encoding_ut_cpp_docs.md)

### `EXPECT_GE`

```

    EXPECT_GE(partition1, 0u);
    EXPECT_LT(partition1, 4u); // 2^2 = 4 partitions
```

[↑ Back to docs](fixed_dimensional_encoding_ut_cpp_docs.md)

### `EXPECT_LE`

```
    // With fill_empty_partitions enabled, we expect fewer zero partitions
    EXPECT_LE(zero_partitions, 6); // Allow some zero partitions but not al...
```

[↑ Back to docs](fixed_dimensional_encoding_ut_cpp_docs.md)

### `EXPECT_LT`

```
    EXPECT_GE(partition1, 0u);
    EXPECT_LT(partition1, 4u); // 2^2 = 4 partitions
    EXPECT_GE(partition2, 0u);
```

[↑ Back to docs](fixed_dimensional_encoding_ut_cpp_docs.md)

### `EXPECT_TRUE`

```
    config.final_projection_dimension = 128;
    EXPECT_TRUE(config.has_final_projection_dimension());
    EXPECT_EQ(config.final_projection_dimension...
```

[↑ Back to docs](fixed_dimensional_encoding_ut_cpp_docs.md)

### `Each`

```

    // Each repetition should have some non-zero values
    for (i32 rep = 0; rep < 3; ++rep) {
```

[↑ Back to docs](fixed_dimensional_encoding_ut_cpp_docs.md)

### `EncodingType`

```
    EXPECT_EQ(config.seed, 1);
    EXPECT_EQ(config.encoding_type, FixedDimensionalEncodingConfig::EncodingType::DEFAULT_SUM);
    EXPECT_EQ(config.pr...
```

[↑ Back to docs](fixed_dimensional_encoding_ut_cpp_docs.md)

### `either`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](fixed_dimensional_encoding_ut_cpp_docs.md)

### `empty`

```
    EXPECT_EQ(config.projection_type, FixedDimensionalEncodingConfig::ProjectionType::DEFAULT_IDENTITY);
    EXPECT_FALSE(config.fill_empty_partitions...
```

[↑ Back to docs](fixed_dimensional_encoding_ut_cpp_docs.md)

### `enabled`

```
    }
    // With fill_empty_partitions enabled, we expect fewer zero partitions
    EXPECT_LE(zero_partitions, 6); // Allow some zero partitions but ...
```

[↑ Back to docs](fixed_dimensional_encoding_ut_cpp_docs.md)

### `encoding`

```

module infinity_core:ut.fixed_dimensional_encoding;

```

[↑ Back to docs](fixed_dimensional_encoding_ut_cpp_docs.md)

### `encoding_type`

```
    EXPECT_EQ(config.seed, 1);
    EXPECT_EQ(config.encoding_type, FixedDimensionalEncodingConfig::EncodingType::DEFAULT_SUM);
    EXPECT_EQ(config.pr...
```

[↑ Back to docs](fixed_dimensional_encoding_ut_cpp_docs.md)

### `except`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](fixed_dimensional_encoding_ut_cpp_docs.md)

### `expect`

```
    }
    // With fill_empty_partitions enabled, we expect fewer zero partitions
    EXPECT_LE(zero_partitions, 6); // Allow some zero partitions but ...
```

[↑ Back to docs](fixed_dimensional_encoding_ut_cpp_docs.md)

### `express`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](fixed_dimensional_encoding_ut_cpp_docs.md)

### `extraction`

```

    // Test point extraction
    std::vector<float> point0 = tensor.GetPoint(0);
```

[↑ Back to docs](fixed_dimensional_encoding_ut_cpp_docs.md)


## F

### `FixedDimensionalEncodingConfig`

```
    // Test default configuration
    FixedDimensionalEncodingConfig config;
    EXPECT_EQ(config.dimension, 0);
```

[↑ Back to docs](fixed_dimensional_encoding_ut_cpp_docs.md)

### `FixedDimensionalEncodingTest`

```

class FixedDimensionalEncodingTest : public BaseTest {};

```

[↑ Back to docs](fixed_dimensional_encoding_ut_cpp_docs.md)

### `false`

```
    // Count-Sketch should produce a non-zero result for non-zero input
    bool has_non_zero = false;
    for (float val : result) {
```

[↑ Back to docs](fixed_dimensional_encoding_ut_cpp_docs.md)

### `fewer`

```
    }
    // With fill_empty_partitions enabled, we expect fewer zero partitions
    EXPECT_LE(zero_partitions, 6); // Allow some zero partitions but ...
```

[↑ Back to docs](fixed_dimensional_encoding_ut_cpp_docs.md)

### `file`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](fixed_dimensional_encoding_ut_cpp_docs.md)

### `fill_empty_partitions`

```
    EXPECT_EQ(config.projection_type, FixedDimensionalEncodingConfig::ProjectionType::DEFAULT_IDENTITY);
    EXPECT_FALSE(config.fill_empty_partitions...
```

[↑ Back to docs](fixed_dimensional_encoding_ut_cpp_docs.md)

### `fill_empty_partitions_test`

```

TEST_F(FixedDimensionalEncodingTest, fill_empty_partitions_test) {
    // Test document encoding with fill_empty_partitions
```

[↑ Back to docs](fixed_dimensional_encoding_ut_cpp_docs.md)

### `final`

```
    EXPECT_FALSE(config.fill_empty_partitions);
    EXPECT_FALSE(config.has_final_projection_dimension());

```

[↑ Back to docs](fixed_dimensional_encoding_ut_cpp_docs.md)

### `final_projection_dimension`

```
    EXPECT_FALSE(config.fill_empty_partitions);
    EXPECT_FALSE(config.has_final_projection_dimension());

```

[↑ Back to docs](fixed_dimensional_encoding_ut_cpp_docs.md)

### `final_projection_test`

```

TEST_F(FixedDimensionalEncodingTest, final_projection_test) {
    // Test encoding with final Count-Sketch projection
```

[↑ Back to docs](fixed_dimensional_encoding_ut_cpp_docs.md)

### `fixed_dimensional_encoding`

```

module infinity_core:ut.fixed_dimensional_encoding;

```

[↑ Back to docs](fixed_dimensional_encoding_ut_cpp_docs.md)

### `float`

```
    // Test Tensor basic operations
    std::vector<float> data = {1.0f, 2.0f, 3.0f, 4.0f, 5.0f, 6.0f};
    Tensor tensor(data, 3); // 2 points of dim...
```

[↑ Back to docs](fixed_dimensional_encoding_ut_cpp_docs.md)

### `for`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](fixed_dimensional_encoding_ut_cpp_docs.md)

### `from`

```
    config.projection_type = FixedDimensionalEncodingConfig::ProjectionType::AMS_SKETCH;
    config.projection_dimension = 2; // Project from 4D to 2D...
```

[↑ Back to docs](fixed_dimensional_encoding_ut_cpp_docs.md)


## G

### `GenerateBernoulli`

```
        EXPECT_FLOAT_EQ(rng1.GenerateGaussian(), rng2.GenerateGaussian());
        EXPECT_EQ(rng1.GenerateBernoulli(), rng2.GenerateBernoulli());
    ...
```

[↑ Back to docs](fixed_dimensional_encoding_ut_cpp_docs.md)

### `GenerateDocumentFixedDimensionalEncoding`

```

    auto result = GenerateDocumentFixedDimensionalEncoding(tensor_data, config);
    EXPECT_TRUE(result.has_value());
```

[↑ Back to docs](fixed_dimensional_encoding_ut_cpp_docs.md)

### `GenerateFixedDimensionalEncoding`

```

    auto result = GenerateFixedDimensionalEncoding(tensor_data, config);
    EXPECT_TRUE(result.has_value());
```

[↑ Back to docs](fixed_dimensional_encoding_ut_cpp_docs.md)

### `GenerateGaussian`

```
    for (i32 i = 0; i < 10; ++i) {
        EXPECT_FLOAT_EQ(rng1.GenerateGaussian(), rng2.GenerateGaussian());
        EXPECT_EQ(rng1.GenerateBernoulli...
```

[↑ Back to docs](fixed_dimensional_encoding_ut_cpp_docs.md)

### `GenerateQueryFixedDimensionalEncoding`

```
    config.encoding_type = FixedDimensionalEncodingConfig::EncodingType::DEFAULT_SUM;
    result = GenerateQueryFixedDimensionalEncoding(valid_point_c...
```

[↑ Back to docs](fixed_dimensional_encoding_ut_cpp_docs.md)

### `GenerateUniform`

```
        EXPECT_EQ(rng1.GenerateBernoulli(), rng2.GenerateBernoulli());
        EXPECT_EQ(rng1.GenerateUniform(100), rng2.GenerateUniform(100));
    }
```

[↑ Back to docs](fixed_dimensional_encoding_ut_cpp_docs.md)

### `GetDimension`

```
    EXPECT_EQ(tensor.GetPointCount(), 2);
    EXPECT_EQ(tensor.GetDimension(), 3);
    EXPECT_EQ(tensor.GetTotalSize(), 6u);
```

[↑ Back to docs](fixed_dimensional_encoding_ut_cpp_docs.md)

### `GetPoint`

```

    EXPECT_EQ(tensor.GetPointCount(), 2);
    EXPECT_EQ(tensor.GetDimension(), 3);
```

[↑ Back to docs](fixed_dimensional_encoding_ut_cpp_docs.md)

### `GetPointCount`

```

    EXPECT_EQ(tensor.GetPointCount(), 2);
    EXPECT_EQ(tensor.GetDimension(), 3);
```

[↑ Back to docs](fixed_dimensional_encoding_ut_cpp_docs.md)

### `GetTotalSize`

```
    EXPECT_EQ(tensor.GetDimension(), 3);
    EXPECT_EQ(tensor.GetTotalSize(), 6u);

```

[↑ Back to docs](fixed_dimensional_encoding_ut_cpp_docs.md)

### `governing`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](fixed_dimensional_encoding_ut_cpp_docs.md)

### `gtest_expand`

```

#include "unit_test/gtest_expand.h"

```

[↑ Back to docs](fixed_dimensional_encoding_ut_cpp_docs.md)


## H

### `HashPartitioner`

```
TEST_F(FixedDimensionalEncodingTest, hash_partitioner_test) {
    // Test HashPartitioner
    RandomGenerator rng(123);
```

[↑ Back to docs](fixed_dimensional_encoding_ut_cpp_docs.md)

### `has_final_projection_dimension`

```
    EXPECT_FALSE(config.fill_empty_partitions);
    EXPECT_FALSE(config.has_final_projection_dimension());

```

[↑ Back to docs](fixed_dimensional_encoding_ut_cpp_docs.md)

### `has_non_zero`

```
    // Count-Sketch should produce a non-zero result for non-zero input
    bool has_non_zero = false;
    for (float val : result) {
```

[↑ Back to docs](fixed_dimensional_encoding_ut_cpp_docs.md)

### `has_value`

```
    auto result = GenerateFixedDimensionalEncoding(tensor_data, config);
    EXPECT_TRUE(result.has_value());

```

[↑ Back to docs](fixed_dimensional_encoding_ut_cpp_docs.md)

### `hash_partitioner_test`

```

TEST_F(FixedDimensionalEncodingTest, hash_partitioner_test) {
    // Test HashPartitioner
```

[↑ Back to docs](fixed_dimensional_encoding_ut_cpp_docs.md)

### `have`

```

    // Each repetition should have some non-zero values
    for (i32 rep = 0; rep < 3; ++rep) {
```

[↑ Back to docs](fixed_dimensional_encoding_ut_cpp_docs.md)

### `https`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](fixed_dimensional_encoding_ut_cpp_docs.md)


## I

### `Inc`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](fixed_dimensional_encoding_ut_cpp_docs.md)

### `InfiniFlow`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](fixed_dimensional_encoding_ut_cpp_docs.md)

### `i32`

```
    // Same seed should produce same sequence
    for (i32 i = 0; i < 10; ++i) {
        EXPECT_FLOAT_EQ(rng1.GenerateGaussian(), rng2.GenerateGaussia...
```

[↑ Back to docs](fixed_dimensional_encoding_ut_cpp_docs.md)

### `identity`

```
TEST_F(FixedDimensionalEncodingTest, simple_encoding_test) {
    // Test simple encoding with identity projection
    FixedDimensionalEncodingConfig c...
```

[↑ Back to docs](fixed_dimensional_encoding_ut_cpp_docs.md)

### `implied`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](fixed_dimensional_encoding_ut_cpp_docs.md)

### `import`

```

import :ut.base_test;
import :fixed_dimensional_encoding;
```

[↑ Back to docs](fixed_dimensional_encoding_ut_cpp_docs.md)

### `include`

```

#include "unit_test/gtest_expand.h"

```

[↑ Back to docs](fixed_dimensional_encoding_ut_cpp_docs.md)

### `infinity`

```

module infinity_core:ut.fixed_dimensional_encoding;

```

[↑ Back to docs](fixed_dimensional_encoding_ut_cpp_docs.md)

### `infinity_core`

```

module infinity_core:ut.fixed_dimensional_encoding;

```

[↑ Back to docs](fixed_dimensional_encoding_ut_cpp_docs.md)

### `input`

```

    std::vector<float> input = {1.0f, 2.0f, 3.0f, 4.0f, 5.0f};
    std::vector<float> output = projector.Project(input);
```

[↑ Back to docs](fixed_dimensional_encoding_ut_cpp_docs.md)

### `internal`

```

TEST_F(FixedDimensionalEncodingTest, internal_functions_test) {
    // Test SimHashPartitionIndex
```

[↑ Back to docs](fixed_dimensional_encoding_ut_cpp_docs.md)

### `internal_functions_test`

```

TEST_F(FixedDimensionalEncodingTest, internal_functions_test) {
    // Test SimHashPartitionIndex
```

[↑ Back to docs](fixed_dimensional_encoding_ut_cpp_docs.md)

### `invalid_input_test`

```

TEST_F(FixedDimensionalEncodingTest, invalid_input_test) {
    FixedDimensionalEncodingConfig config;
```

[↑ Back to docs](fixed_dimensional_encoding_ut_cpp_docs.md)

### `invalid_point_cloud`

```
    // Test mismatched tensor data size
    std::vector<float> invalid_point_cloud = {1.0f, 2.0f}; // Size 2, but dimension is 3
    auto result = Gen...
```

[↑ Back to docs](fixed_dimensional_encoding_ut_cpp_docs.md)

### `its`

```
    RandomGenerator rng(123);
    HashPartitioner partitioner(3, 2, rng); // 3D points, 2 bits = 4 partitions

```

[↑ Back to docs](fixed_dimensional_encoding_ut_cpp_docs.md)


## K

### `KIND`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](fixed_dimensional_encoding_ut_cpp_docs.md)


## L

### `LICENSE`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](fixed_dimensional_encoding_ut_cpp_docs.md)

### `License`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](fixed_dimensional_encoding_ut_cpp_docs.md)

### `Licensed`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](fixed_dimensional_encoding_ut_cpp_docs.md)

### `language`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](fixed_dimensional_encoding_ut_cpp_docs.md)

### `law`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](fixed_dimensional_encoding_ut_cpp_docs.md)

### `licenses`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](fixed_dimensional_encoding_ut_cpp_docs.md)

### `likely`

```
    config.num_repetitions = 1;
    config.num_simhash_projections = 3; // 8 partitions, likely to have empty ones
    config.encoding_type = FixedDim...
```

[↑ Back to docs](fixed_dimensional_encoding_ut_cpp_docs.md)

### `limitations`

```
// See the License for the specific language governing permissions and
// limitations under the License.

```

[↑ Back to docs](fixed_dimensional_encoding_ut_cpp_docs.md)


## M

### `many`

```

    // Test too many simhash projections
    config.num_simhash_projections = 31;
```

[↑ Back to docs](fixed_dimensional_encoding_ut_cpp_docs.md)

### `may`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](fixed_dimensional_encoding_ut_cpp_docs.md)

### `mismatched`

```

    // Test mismatched tensor data size
    std::vector<float> invalid_point_cloud = {1.0f, 2.0f}; // Size 2, but dimension is 3
```

[↑ Back to docs](fixed_dimensional_encoding_ut_cpp_docs.md)

### `module`

```

module;

```

[↑ Back to docs](fixed_dimensional_encoding_ut_cpp_docs.md)

### `multiple`

```

TEST_F(FixedDimensionalEncodingTest, multiple_repetitions_test) {
    // Test encoding with multiple repetitions
```

[↑ Back to docs](fixed_dimensional_encoding_ut_cpp_docs.md)

### `multiple_repetitions_test`

```

TEST_F(FixedDimensionalEncodingTest, multiple_repetitions_test) {
    // Test encoding with multiple repetitions
```

[↑ Back to docs](fixed_dimensional_encoding_ut_cpp_docs.md)


## N

### `namespace`

```

using namespace infinity;

```

[↑ Back to docs](fixed_dimensional_encoding_ut_cpp_docs.md)

### `negative`

```
    // Test SimHashPartitionIndex
    std::vector<float> vec = {1.0f, -2.0f, 3.0f, -4.0f}; // positive, negative, positive, negative

```

[↑ Back to docs](fixed_dimensional_encoding_ut_cpp_docs.md)

### `non`

```

    // Count-Sketch should produce a non-zero result for non-zero input
    bool has_non_zero = false;
```

[↑ Back to docs](fixed_dimensional_encoding_ut_cpp_docs.md)

### `not`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](fixed_dimensional_encoding_ut_cpp_docs.md)

### `num_partitions`

```
    std::vector<float> encoding = result.value();
    EXPECT_EQ(encoding.size(), 2u); // dimension * num_partitions * num_repetitions = 2 * 1 * 1

```

[↑ Back to docs](fixed_dimensional_encoding_ut_cpp_docs.md)

### `num_repetitions`

```
    EXPECT_EQ(config.dimension, 0);
    EXPECT_EQ(config.num_repetitions, 1);
    EXPECT_EQ(config.num_simhash_projections, 0);
```

[↑ Back to docs](fixed_dimensional_encoding_ut_cpp_docs.md)

### `num_simhash_projections`

```
    EXPECT_EQ(config.num_repetitions, 1);
    EXPECT_EQ(config.num_simhash_projections, 0);
    EXPECT_EQ(config.seed, 1);
```

[↑ Back to docs](fixed_dimensional_encoding_ut_cpp_docs.md)


## O

### `obtain`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](fixed_dimensional_encoding_ut_cpp_docs.md)

### `ones`

```
    config.num_repetitions = 1;
    config.num_simhash_projections = 3; // 8 partitions, likely to have empty ones
    config.encoding_type = FixedDim...
```

[↑ Back to docs](fixed_dimensional_encoding_ut_cpp_docs.md)

### `operations`

```
TEST_F(FixedDimensionalEncodingTest, tensor_test) {
    // Test Tensor basic operations
    std::vector<float> data = {1.0f, 2.0f, 3.0f, 4.0f, 5.0f, 6...
```

[↑ Back to docs](fixed_dimensional_encoding_ut_cpp_docs.md)

### `org`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](fixed_dimensional_encoding_ut_cpp_docs.md)

### `output`

```
    std::vector<float> input = {1.0f, 2.0f, 3.0f, 4.0f, 5.0f};
    std::vector<float> output = projector.Project(input);

```

[↑ Back to docs](fixed_dimensional_encoding_ut_cpp_docs.md)

### `output2`

```
    // Test deterministic behavior
    std::vector<float> output2 = projector.Project(input);
    EXPECT_EQ(output.size(), output2.size());
```

[↑ Back to docs](fixed_dimensional_encoding_ut_cpp_docs.md)

### `own`

```

    // Distance to own partition should be 0
    EXPECT_EQ(partitioner.ComputeDistance(point1, partition1), 0u);
```

[↑ Back to docs](fixed_dimensional_encoding_ut_cpp_docs.md)


## P

### `Project`

```
    EXPECT_EQ(config.projection_dimension, 0);
    EXPECT_EQ(config.projection_type, FixedDimensionalEncodingConfig::ProjectionType::DEFAULT_IDENTITY)...
```

[↑ Back to docs](fixed_dimensional_encoding_ut_cpp_docs.md)

### `ProjectionType`

```
    EXPECT_EQ(config.projection_dimension, 0);
    EXPECT_EQ(config.projection_type, FixedDimensionalEncodingConfig::ProjectionType::DEFAULT_IDENTITY)...
```

[↑ Back to docs](fixed_dimensional_encoding_ut_cpp_docs.md)

### `partition`

```
    EXPECT_EQ(config.projection_type, FixedDimensionalEncodingConfig::ProjectionType::DEFAULT_IDENTITY);
    EXPECT_FALSE(config.fill_empty_partitions...
```

[↑ Back to docs](fixed_dimensional_encoding_ut_cpp_docs.md)

### `partition1`

```

    u32 partition1 = partitioner.ComputePartition(point1);
    u32 partition2 = partitioner.ComputePartition(point2);
```

[↑ Back to docs](fixed_dimensional_encoding_ut_cpp_docs.md)

### `partition2`

```
    u32 partition1 = partitioner.ComputePartition(point1);
    u32 partition2 = partitioner.ComputePartition(point2);

```

[↑ Back to docs](fixed_dimensional_encoding_ut_cpp_docs.md)

### `partition_index`

```

    u32 partition_index = internal::SimHashPartitionIndex(vec);
    EXPECT_GE(partition_index, 0u);
```

[↑ Back to docs](fixed_dimensional_encoding_ut_cpp_docs.md)

### `partition_is_zero`

```
    for (i32 p = 0; p < 8; ++p) {
        bool partition_is_zero = true;
        for (i32 d = 0; d < 2; ++d) {
```

[↑ Back to docs](fixed_dimensional_encoding_ut_cpp_docs.md)

### `partitioner`

```

TEST_F(FixedDimensionalEncodingTest, hash_partitioner_test) {
    // Test HashPartitioner
```

[↑ Back to docs](fixed_dimensional_encoding_ut_cpp_docs.md)

### `partitioning`

```
    config.num_repetitions = 1;
    config.num_simhash_projections = 0; // No partitioning
    config.projection_type = FixedDimensionalEncodingConfig...
```

[↑ Back to docs](fixed_dimensional_encoding_ut_cpp_docs.md)

### `partitions`

```
    EXPECT_EQ(config.projection_type, FixedDimensionalEncodingConfig::ProjectionType::DEFAULT_IDENTITY);
    EXPECT_FALSE(config.fill_empty_partitions...
```

[↑ Back to docs](fixed_dimensional_encoding_ut_cpp_docs.md)

### `permissions`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](fixed_dimensional_encoding_ut_cpp_docs.md)

### `point`

```
    std::vector<float> data = {1.0f, 2.0f, 3.0f, 4.0f, 5.0f, 6.0f};
    Tensor tensor(data, 3); // 2 points of dimension 3

```

[↑ Back to docs](fixed_dimensional_encoding_ut_cpp_docs.md)

### `point0`

```
    // Test point extraction
    std::vector<float> point0 = tensor.GetPoint(0);
    EXPECT_EQ(point0.size(), 3u);
```

[↑ Back to docs](fixed_dimensional_encoding_ut_cpp_docs.md)

### `point1`

```

    std::vector<float> point1 = tensor.GetPoint(1);
    EXPECT_EQ(point1.size(), 3u);
```

[↑ Back to docs](fixed_dimensional_encoding_ut_cpp_docs.md)

### `point2`

```
    std::vector<float> point1 = {1.0f, 2.0f, 3.0f};
    std::vector<float> point2 = {-1.0f, -2.0f, -3.0f};

```

[↑ Back to docs](fixed_dimensional_encoding_ut_cpp_docs.md)

### `points`

```
    std::vector<float> data = {1.0f, 2.0f, 3.0f, 4.0f, 5.0f, 6.0f};
    Tensor tensor(data, 3); // 2 points of dimension 3

```

[↑ Back to docs](fixed_dimensional_encoding_ut_cpp_docs.md)

### `positive`

```
    // Test SimHashPartitionIndex
    std::vector<float> vec = {1.0f, -2.0f, 3.0f, -4.0f}; // positive, negative, positive, negative

```

[↑ Back to docs](fixed_dimensional_encoding_ut_cpp_docs.md)

### `produce`

```

    // Same seed should produce same sequence
    for (i32 i = 0; i < 10; ++i) {
```

[↑ Back to docs](fixed_dimensional_encoding_ut_cpp_docs.md)

### `projection`

```
    EXPECT_EQ(config.num_repetitions, 1);
    EXPECT_EQ(config.num_simhash_projections, 0);
    EXPECT_EQ(config.seed, 1);
```

[↑ Back to docs](fixed_dimensional_encoding_ut_cpp_docs.md)

### `projection_dimension`

```
    EXPECT_EQ(config.encoding_type, FixedDimensionalEncodingConfig::EncodingType::DEFAULT_SUM);
    EXPECT_EQ(config.projection_dimension, 0);
    EXP...
```

[↑ Back to docs](fixed_dimensional_encoding_ut_cpp_docs.md)

### `projection_type`

```
    EXPECT_EQ(config.projection_dimension, 0);
    EXPECT_EQ(config.projection_type, FixedDimensionalEncodingConfig::ProjectionType::DEFAULT_IDENTITY)...
```

[↑ Back to docs](fixed_dimensional_encoding_ut_cpp_docs.md)

### `projections`

```
    EXPECT_EQ(config.num_repetitions, 1);
    EXPECT_EQ(config.num_simhash_projections, 0);
    EXPECT_EQ(config.seed, 1);
```

[↑ Back to docs](fixed_dimensional_encoding_ut_cpp_docs.md)

### `projector`

```

TEST_F(FixedDimensionalEncodingTest, sparse_projector_test) {
    // Test SparseProjector
```

[↑ Back to docs](fixed_dimensional_encoding_ut_cpp_docs.md)

### `public`

```

class FixedDimensionalEncodingTest : public BaseTest {};

```

[↑ Back to docs](fixed_dimensional_encoding_ut_cpp_docs.md)


## Q

### `query`

```

    // Test query encoding with fill_empty_partitions
    config.num_simhash_projections = 2;
```

[↑ Back to docs](fixed_dimensional_encoding_ut_cpp_docs.md)


## R

### `RandomGenerator`

```
TEST_F(FixedDimensionalEncodingTest, random_generator_test) {
    // Test RandomGenerator deterministic behavior
    RandomGenerator rng1(42);
```

[↑ Back to docs](fixed_dimensional_encoding_ut_cpp_docs.md)

### `random`

```

TEST_F(FixedDimensionalEncodingTest, random_generator_test) {
    // Test RandomGenerator deterministic behavior
```

[↑ Back to docs](fixed_dimensional_encoding_ut_cpp_docs.md)

### `random_generator_test`

```

TEST_F(FixedDimensionalEncodingTest, random_generator_test) {
    // Test RandomGenerator deterministic behavior
```

[↑ Back to docs](fixed_dimensional_encoding_ut_cpp_docs.md)

### `rep`

```
    EXPECT_EQ(config.dimension, 0);
    EXPECT_EQ(config.num_repetitions, 1);
    EXPECT_EQ(config.num_simhash_projections, 0);
```

[↑ Back to docs](fixed_dimensional_encoding_ut_cpp_docs.md)

### `rep_has_non_zero`

```
    for (i32 rep = 0; rep < 3; ++rep) {
        bool rep_has_non_zero = false;
        for (i32 i = rep * 4; i < (rep + 1) * 4; ++i) {
```

[↑ Back to docs](fixed_dimensional_encoding_ut_cpp_docs.md)

### `repetition`

```
    EXPECT_EQ(config.dimension, 0);
    EXPECT_EQ(config.num_repetitions, 1);
    EXPECT_EQ(config.num_simhash_projections, 0);
```

[↑ Back to docs](fixed_dimensional_encoding_ut_cpp_docs.md)

### `repetitions`

```
    EXPECT_EQ(config.dimension, 0);
    EXPECT_EQ(config.num_repetitions, 1);
    EXPECT_EQ(config.num_simhash_projections, 0);
```

[↑ Back to docs](fixed_dimensional_encoding_ut_cpp_docs.md)

### `required`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](fixed_dimensional_encoding_ut_cpp_docs.md)

### `reserved`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](fixed_dimensional_encoding_ut_cpp_docs.md)

### `result`

```
    std::vector<float> input = {1.0f, 2.0f, 3.0f, 4.0f, 5.0f};
    std::vector<float> result = internal::ApplyCountSketchToVector(std::span<const floa...
```

[↑ Back to docs](fixed_dimensional_encoding_ut_cpp_docs.md)

### `result2`

```
    // Test deterministic behavior - same input and seed should produce same output
    std::vector<float> result2 = internal::ApplyCountSketchToVecto...
```

[↑ Back to docs](fixed_dimensional_encoding_ut_cpp_docs.md)

### `rights`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](fixed_dimensional_encoding_ut_cpp_docs.md)

### `rng`

```
    // Test RandomGenerator deterministic behavior
    RandomGenerator rng1(42);
    RandomGenerator rng2(42);
```

[↑ Back to docs](fixed_dimensional_encoding_ut_cpp_docs.md)

### `rng1`

```
    // Test RandomGenerator deterministic behavior
    RandomGenerator rng1(42);
    RandomGenerator rng2(42);
```

[↑ Back to docs](fixed_dimensional_encoding_ut_cpp_docs.md)

### `rng2`

```
    RandomGenerator rng1(42);
    RandomGenerator rng2(42);

```

[↑ Back to docs](fixed_dimensional_encoding_ut_cpp_docs.md)


## S

### `Same`

```

    // Same seed should produce same sequence
    for (i32 i = 0; i < 10; ++i) {
```

[↑ Back to docs](fixed_dimensional_encoding_ut_cpp_docs.md)

### `See`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](fixed_dimensional_encoding_ut_cpp_docs.md)

### `Should`

```

    // Should be sum of the two points: [1+3, 2+4] = [4, 6]
    EXPECT_FLOAT_EQ(encoding[0], 4.0f);
```

[↑ Back to docs](fixed_dimensional_encoding_ut_cpp_docs.md)

### `SimHash`

```
TEST_F(FixedDimensionalEncodingTest, internal_functions_test) {
    // Test SimHashPartitionIndex
    std::vector<float> vec = {1.0f, -2.0f, 3.0f, -4....
```

[↑ Back to docs](fixed_dimensional_encoding_ut_cpp_docs.md)

### `SimHashPartitionIndex`

```
TEST_F(FixedDimensionalEncodingTest, internal_functions_test) {
    // Test SimHashPartitionIndex
    std::vector<float> vec = {1.0f, -2.0f, 3.0f, -4....
```

[↑ Back to docs](fixed_dimensional_encoding_ut_cpp_docs.md)

### `Size`

```
    EXPECT_EQ(tensor.GetDimension(), 3);
    EXPECT_EQ(tensor.GetTotalSize(), 6u);

```

[↑ Back to docs](fixed_dimensional_encoding_ut_cpp_docs.md)

### `Sketch`

```

    // Test ApplyCountSketchToVector
    std::vector<float> input = {1.0f, 2.0f, 3.0f, 4.0f, 5.0f};
```

[↑ Back to docs](fixed_dimensional_encoding_ut_cpp_docs.md)

### `SparseProjector`

```
TEST_F(FixedDimensionalEncodingTest, sparse_projector_test) {
    // Test SparseProjector
    RandomGenerator rng(456);
```

[↑ Back to docs](fixed_dimensional_encoding_ut_cpp_docs.md)

### `same`

```

    // Same seed should produce same sequence
    for (i32 i = 0; i < 10; ++i) {
```

[↑ Back to docs](fixed_dimensional_encoding_ut_cpp_docs.md)

### `seed`

```
    EXPECT_EQ(config.num_simhash_projections, 0);
    EXPECT_EQ(config.seed, 1);
    EXPECT_EQ(config.encoding_type, FixedDimensionalEncodingConfig::E...
```

[↑ Back to docs](fixed_dimensional_encoding_ut_cpp_docs.md)

### `sequence`

```

    // Same seed should produce same sequence
    for (i32 i = 0; i < 10; ++i) {
```

[↑ Back to docs](fixed_dimensional_encoding_ut_cpp_docs.md)

### `setting`

```

    // Test setting final projection dimension
    config.final_projection_dimension = 128;
```

[↑ Back to docs](fixed_dimensional_encoding_ut_cpp_docs.md)

### `should`

```

    // Same seed should produce same sequence
    for (i32 i = 0; i < 10; ++i) {
```

[↑ Back to docs](fixed_dimensional_encoding_ut_cpp_docs.md)

### `simhash`

```
    EXPECT_EQ(config.num_repetitions, 1);
    EXPECT_EQ(config.num_simhash_projections, 0);
    EXPECT_EQ(config.seed, 1);
```

[↑ Back to docs](fixed_dimensional_encoding_ut_cpp_docs.md)

### `simhash_partitioning_test`

```

TEST_F(FixedDimensionalEncodingTest, simhash_partitioning_test) {
    // Test encoding with SimHash partitioning
```

[↑ Back to docs](fixed_dimensional_encoding_ut_cpp_docs.md)

### `similar`

```

    std::vector<float> tensor_data = {1.0f, 1.0f, 1.1f, 1.1f}; // Two very similar points

```

[↑ Back to docs](fixed_dimensional_encoding_ut_cpp_docs.md)

### `simple`

```

TEST_F(FixedDimensionalEncodingTest, simple_encoding_test) {
    // Test simple encoding with identity projection
```

[↑ Back to docs](fixed_dimensional_encoding_ut_cpp_docs.md)

### `simple_encoding_test`

```

TEST_F(FixedDimensionalEncodingTest, simple_encoding_test) {
    // Test simple encoding with identity projection
```

[↑ Back to docs](fixed_dimensional_encoding_ut_cpp_docs.md)

### `size`

```
    std::vector<float> point0 = tensor.GetPoint(0);
    EXPECT_EQ(point0.size(), 3u);
    EXPECT_FLOAT_EQ(point0[0], 1.0f);
```

[↑ Back to docs](fixed_dimensional_encoding_ut_cpp_docs.md)

### `size_t`

```
    EXPECT_EQ(output.size(), output2.size());
    for (size_t i = 0; i < output.size(); ++i) {
        EXPECT_FLOAT_EQ(output[i], output2[i]);
```

[↑ Back to docs](fixed_dimensional_encoding_ut_cpp_docs.md)

### `sketch`

```
TEST_F(FixedDimensionalEncodingTest, ams_projection_test) {
    // Test encoding with AMS sketch projection
    FixedDimensionalEncodingConfig config;
```

[↑ Back to docs](fixed_dimensional_encoding_ut_cpp_docs.md)

### `software`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](fixed_dimensional_encoding_ut_cpp_docs.md)

### `some`

```

    // Each repetition should have some non-zero values
    for (i32 rep = 0; rep < 3; ++rep) {
```

[↑ Back to docs](fixed_dimensional_encoding_ut_cpp_docs.md)

### `span`

```
    std::vector<float> input = {1.0f, 2.0f, 3.0f, 4.0f, 5.0f};
    std::vector<float> result = internal::ApplyCountSketchToVector(std::span<const floa...
```

[↑ Back to docs](fixed_dimensional_encoding_ut_cpp_docs.md)

### `sparse_projector_test`

```

TEST_F(FixedDimensionalEncodingTest, sparse_projector_test) {
    // Test SparseProjector
```

[↑ Back to docs](fixed_dimensional_encoding_ut_cpp_docs.md)

### `specific`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](fixed_dimensional_encoding_ut_cpp_docs.md)

### `std`

```
    // Test Tensor basic operations
    std::vector<float> data = {1.0f, 2.0f, 3.0f, 4.0f, 5.0f, 6.0f};
    Tensor tensor(data, 3); // 2 points of dim...
```

[↑ Back to docs](fixed_dimensional_encoding_ut_cpp_docs.md)

### `sum`

```

    // Should be sum of the two points: [1+3, 2+4] = [4, 6]
    EXPECT_FLOAT_EQ(encoding[0], 4.0f);
```

[↑ Back to docs](fixed_dimensional_encoding_ut_cpp_docs.md)


## T

### `TEST_F`

```

TEST_F(FixedDimensionalEncodingTest, config_test) {
    // Test default configuration
```

[↑ Back to docs](fixed_dimensional_encoding_ut_cpp_docs.md)

### `Tensor`

```
TEST_F(FixedDimensionalEncodingTest, tensor_test) {
    // Test Tensor basic operations
    std::vector<float> data = {1.0f, 2.0f, 3.0f, 4.0f, 5.0f, 6...
```

[↑ Back to docs](fixed_dimensional_encoding_ut_cpp_docs.md)

### `Test`

```

class FixedDimensionalEncodingTest : public BaseTest {};

```

[↑ Back to docs](fixed_dimensional_encoding_ut_cpp_docs.md)

### `The`

```

    // The result should be non-zero (random projection of non-zero input)
    bool has_non_zero = false;
```

[↑ Back to docs](fixed_dimensional_encoding_ut_cpp_docs.md)

### `Two`

```

    std::vector<float> tensor_data = {2.0f, 4.0f, 6.0f, 8.0f}; // Two points: [2,4] and [6,8]

```

[↑ Back to docs](fixed_dimensional_encoding_ut_cpp_docs.md)

### `tensor`

```

TEST_F(FixedDimensionalEncodingTest, tensor_test) {
    // Test Tensor basic operations
```

[↑ Back to docs](fixed_dimensional_encoding_ut_cpp_docs.md)

### `tensor_data`

```

    std::vector<float> tensor_data = {1.0f, 2.0f, 3.0f, 4.0f};

```

[↑ Back to docs](fixed_dimensional_encoding_ut_cpp_docs.md)

### `tensor_test`

```

TEST_F(FixedDimensionalEncodingTest, tensor_test) {
    // Test Tensor basic operations
```

[↑ Back to docs](fixed_dimensional_encoding_ut_cpp_docs.md)

### `the`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](fixed_dimensional_encoding_ut_cpp_docs.md)

### `there`

```

    // With fill_empty_partitions, there should be no zero partitions
    i32 zero_partitions = 0;
```

[↑ Back to docs](fixed_dimensional_encoding_ut_cpp_docs.md)

### `this`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](fixed_dimensional_encoding_ut_cpp_docs.md)

### `too`

```

    // Test too many simhash projections
    config.num_simhash_projections = 31;
```

[↑ Back to docs](fixed_dimensional_encoding_ut_cpp_docs.md)

### `true`

```
        if (std::abs(val) > 1e-6f) {
            has_non_zero = true;
            break;
```

[↑ Back to docs](fixed_dimensional_encoding_ut_cpp_docs.md)

### `two`

```

    // Should be sum of the two points: [1+3, 2+4] = [4, 6]
    EXPECT_FLOAT_EQ(encoding[0], 4.0f);
```

[↑ Back to docs](fixed_dimensional_encoding_ut_cpp_docs.md)

### `type`

```
    EXPECT_EQ(config.seed, 1);
    EXPECT_EQ(config.encoding_type, FixedDimensionalEncodingConfig::EncodingType::DEFAULT_SUM);
    EXPECT_EQ(config.pr...
```

[↑ Back to docs](fixed_dimensional_encoding_ut_cpp_docs.md)


## U

### `Unless`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](fixed_dimensional_encoding_ut_cpp_docs.md)

### `u32`

```

    u32 partition1 = partitioner.ComputePartition(point1);
    u32 partition2 = partitioner.ComputePartition(point2);
```

[↑ Back to docs](fixed_dimensional_encoding_ut_cpp_docs.md)

### `under`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](fixed_dimensional_encoding_ut_cpp_docs.md)

### `unit_test`

```

#include "unit_test/gtest_expand.h"

```

[↑ Back to docs](fixed_dimensional_encoding_ut_cpp_docs.md)

### `use`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](fixed_dimensional_encoding_ut_cpp_docs.md)

### `using`

```

using namespace infinity;

```

[↑ Back to docs](fixed_dimensional_encoding_ut_cpp_docs.md)


## V

### `Version`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](fixed_dimensional_encoding_ut_cpp_docs.md)

### `val`

```
    EXPECT_TRUE(config.has_final_projection_dimension());
    EXPECT_EQ(config.final_projection_dimension.value(), 128);
}
```

[↑ Back to docs](fixed_dimensional_encoding_ut_cpp_docs.md)

### `valid_point_cloud`

```
    // Test mismatched tensor data size
    std::vector<float> invalid_point_cloud = {1.0f, 2.0f}; // Size 2, but dimension is 3
    auto result = Gen...
```

[↑ Back to docs](fixed_dimensional_encoding_ut_cpp_docs.md)

### `value`

```
    EXPECT_TRUE(config.has_final_projection_dimension());
    EXPECT_EQ(config.final_projection_dimension.value(), 128);
}
```

[↑ Back to docs](fixed_dimensional_encoding_ut_cpp_docs.md)

### `values`

```

    // Each repetition should have some non-zero values
    for (i32 rep = 0; rep < 3; ++rep) {
```

[↑ Back to docs](fixed_dimensional_encoding_ut_cpp_docs.md)

### `vec`

```
    // Test Tensor basic operations
    std::vector<float> data = {1.0f, 2.0f, 3.0f, 4.0f, 5.0f, 6.0f};
    Tensor tensor(data, 3); // 2 points of dim...
```

[↑ Back to docs](fixed_dimensional_encoding_ut_cpp_docs.md)

### `vector`

```
    // Test Tensor basic operations
    std::vector<float> data = {1.0f, 2.0f, 3.0f, 4.0f, 5.0f, 6.0f};
    Tensor tensor(data, 3); // 2 points of dim...
```

[↑ Back to docs](fixed_dimensional_encoding_ut_cpp_docs.md)

### `very`

```

    std::vector<float> tensor_data = {1.0f, 1.0f, 1.1f, 1.1f}; // Two very similar points

```

[↑ Back to docs](fixed_dimensional_encoding_ut_cpp_docs.md)


## W

### `WARRANTIES`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](fixed_dimensional_encoding_ut_cpp_docs.md)

### `WITHOUT`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](fixed_dimensional_encoding_ut_cpp_docs.md)

### `With`

```

    // With fill_empty_partitions, there should be no zero partitions
    i32 zero_partitions = 0;
```

[↑ Back to docs](fixed_dimensional_encoding_ut_cpp_docs.md)

### `with`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](fixed_dimensional_encoding_ut_cpp_docs.md)

### `writing`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](fixed_dimensional_encoding_ut_cpp_docs.md)

### `www`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](fixed_dimensional_encoding_ut_cpp_docs.md)


## Y

### `You`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](fixed_dimensional_encoding_ut_cpp_docs.md)

### `you`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](fixed_dimensional_encoding_ut_cpp_docs.md)


## Z

### `zero`

```

    // Count-Sketch should produce a non-zero result for non-zero input
    bool has_non_zero = false;
```

[↑ Back to docs](fixed_dimensional_encoding_ut_cpp_docs.md)

### `zero_partitions`

```
    // With fill_empty_partitions, there should be no zero partitions
    i32 zero_partitions = 0;
    for (i32 p = 0; p < 8; ++p) {
```

[↑ Back to docs](fixed_dimensional_encoding_ut_cpp_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
