# Keywords Index: fixed_dimensional_encoding_impl.cpp

**Source:** `src/function/scalar/fixed_dimensional_encoding_impl.cpp`
**Total Keywords:** 415

---


## A

### `AMS_SKETCH`

```
    std::optional<SparseProjector> projector = std::nullopt;
    if (config_.projection_type == FixedDimensionalEncodingConfig::ProjectionType::AMS_SK...
```

[↑ Back to docs](fixed_dimensional_encoding_impl_cpp_docs.md)

### `ANY`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](fixed_dimensional_encoding_impl_cpp_docs.md)

### `API`

```

// Public API functions
std::optional<std::vector<float>> GenerateFixedDimensionalEncoding(const std::vector<float> &tensor_data,
```

[↑ Back to docs](fixed_dimensional_encoding_impl_cpp_docs.md)

### `AVERAGE`

```
    // Setup accumulator
    bool use_averaging = (config_.encoding_type == FixedDimensionalEncodingConfig::EncodingType::AVERAGE);
    EncodingAccumu...
```

[↑ Back to docs](fixed_dimensional_encoding_impl_cpp_docs.md)

### `Add`

```

void EncodingAccumulator::AddToPartition(i32 partition_start, const std::vector<float> &values) {
    for (i32 i = 0; i < static_cast<i32>(values.siz...
```

[↑ Back to docs](fixed_dimensional_encoding_impl_cpp_docs.md)

### `AddFunction`

```
    ScalarFunction fde_array_function(func_name, {array_type, DataType(LogicalType::kBigInt)}, result_type, &FDEFunction);
    function_set_ptr->AddFu...
```

[↑ Back to docs](fixed_dimensional_encoding_impl_cpp_docs.md)

### `AddFunctionSet`

```

    NewCatalog::AddFunctionSet(catalog_ptr, function_set_ptr);
}
```

[↑ Back to docs](fixed_dimensional_encoding_impl_cpp_docs.md)

### `AddToPartition`

```

void EncodingAccumulator::AddToPartition(i32 partition_start, const std::vector<float> &values) {
    for (i32 i = 0; i < static_cast<i32>(values.siz...
```

[↑ Back to docs](fixed_dimensional_encoding_impl_cpp_docs.md)

### `All`

```
// Copyright(C) 2025 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](fixed_dimensional_encoding_impl_cpp_docs.md)

### `Apache`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](fixed_dimensional_encoding_impl_cpp_docs.md)

### `AppendValue`

```
        Value result_embedding = Value::MakeEmbedding(reinterpret_cast<const char *>(result_vector.data()), target_embedding_info);
        output->Ap...
```

[↑ Back to docs](fixed_dimensional_encoding_impl_cpp_docs.md)

### `Apply`

```
        }
        // Apply Gray code transformation
        if (bit > 0) {
```

[↑ Back to docs](fixed_dimensional_encoding_impl_cpp_docs.md)

### `ApplyCountSketchToVector`

```

std::vector<float> ApplyCountSketchToVector(std::span<const float> input_vector, u32 final_dimension, u32 seed) {
    RandomGenerator rng(seed);
```

[↑ Back to docs](fixed_dimensional_encoding_impl_cpp_docs.md)

### `Array`

```
            }
        } else if (tensor_value.type().type() == LogicalType::kArray) {
            // Handle Array input (including SubArrayArray from ...
```

[↑ Back to docs](fixed_dimensional_encoding_impl_cpp_docs.md)

### `accumulator`

```
// EncodingAccumulator implementation
EncodingAccumulator::EncodingAccumulator(i32 size, bool use_averaging) : accumulator_(size, 0.0f), counts_(size,...
```

[↑ Back to docs](fixed_dimensional_encoding_impl_cpp_docs.md)

### `accumulator_`

```
// EncodingAccumulator implementation
EncodingAccumulator::EncodingAccumulator(i32 size, bool use_averaging) : accumulator_(size, 0.0f), counts_(size,...
```

[↑ Back to docs](fixed_dimensional_encoding_impl_cpp_docs.md)

### `actual`

```
u32 HashPartitioner::ComputeDistance(const std::vector<float> &point, u32 target_partition) const {
    u32 actual_partition = ComputePartition(point)...
```

[↑ Back to docs](fixed_dimensional_encoding_impl_cpp_docs.md)

### `actual_partition`

```
u32 HashPartitioner::ComputeDistance(const std::vector<float> &point, u32 target_partition) const {
    u32 actual_partition = ComputePartition(point)...
```

[↑ Back to docs](fixed_dimensional_encoding_impl_cpp_docs.md)

### `agreed`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](fixed_dimensional_encoding_impl_cpp_docs.md)

### `all`

```

    // Concatenate all repetitions
    std::vector<float> final_result;
```

[↑ Back to docs](fixed_dimensional_encoding_impl_cpp_docs.md)

### `allocate`

```
                // Flatten nested arrays
                tensor_data.reserve(array_elements.size() * sub_array_size); // Pre-allocate memory
         ...
```

[↑ Back to docs](fixed_dimensional_encoding_impl_cpp_docs.md)

### `and`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](fixed_dimensional_encoding_impl_cpp_docs.md)

### `any`

```

        // Extract the result and make an explicit copy to avoid any reference issues
        std::vector<float> result_vector;
```

[↑ Back to docs](fixed_dimensional_encoding_impl_cpp_docs.md)

### `apache`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](fixed_dimensional_encoding_impl_cpp_docs.md)

### `applicable`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](fixed_dimensional_encoding_impl_cpp_docs.md)

### `array`

```
import embedding_info;
import array_info;
import logical_type;
```

[↑ Back to docs](fixed_dimensional_encoding_impl_cpp_docs.md)

### `array_elements`

```
            // Handle Array input (including SubArrayArray from [[0.0, -10.0], [9.2, 45.6]] syntax)
            const std::vector<Value> &array_elemen...
```

[↑ Back to docs](fixed_dimensional_encoding_impl_cpp_docs.md)

### `array_info`

```
import embedding_info;
import array_info;
import logical_type;
```

[↑ Back to docs](fixed_dimensional_encoding_impl_cpp_docs.md)

### `array_type`

```
    // Register for arrays (multi-dimensional arrays like [[0.0, -10.0], [9.2, 45.6]])
    auto array_type = DataType(LogicalType::kArray);
    Scalar...
```

[↑ Back to docs](fixed_dimensional_encoding_impl_cpp_docs.md)

### `arrays`

```

                // Validate all sub-arrays have the same size
                for (size_t i = 1; i < array_elements.size(); ++i) {
```

[↑ Back to docs](fixed_dimensional_encoding_impl_cpp_docs.md)

### `auto`

```
    for (i32 i = 0; i < static_cast<i32>(input.size()); ++i) {
        const auto &[target_idx, sign] = projection_map_[i];
        output[target_idx]...
```

[↑ Back to docs](fixed_dimensional_encoding_impl_cpp_docs.md)

### `avoid`

```

        // Extract the result and make an explicit copy to avoid any reference issues
        std::vector<float> result_vector;
```

[↑ Back to docs](fixed_dimensional_encoding_impl_cpp_docs.md)


## B

### `BASIS`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](fixed_dimensional_encoding_impl_cpp_docs.md)

### `BigIntT`

```
        Value dimension_value = input.GetValue(1, row_idx);
        BigIntT target_dimension = dimension_value.GetValue<BigIntT>();

```

[↑ Back to docs](fixed_dimensional_encoding_impl_cpp_docs.md)

### `base_expression`

```
import :function_set;
import :base_expression;
import :function;
```

[↑ Back to docs](fixed_dimensional_encoding_impl_cpp_docs.md)

### `based`

```

        // Extract tensor data based on the tensor type
        std::vector<float> tensor_data;
```

[↑ Back to docs](fixed_dimensional_encoding_impl_cpp_docs.md)

### `begin`

```
    for (const auto &rep_result : repetition_results) {
        final_result.insert(final_result.end(), rep_result.begin(), rep_result.end());
    }
```

[↑ Back to docs](fixed_dimensional_encoding_impl_cpp_docs.md)

### `bernoulli_dist_`

```

bool RandomGenerator::GenerateBernoulli() { return bernoulli_dist_(engine_); }

```

[↑ Back to docs](fixed_dimensional_encoding_impl_cpp_docs.md)

### `best_point`

```
            // Find nearest point for empty partitions
            i32 best_point_idx = -1;
            u32 min_distance = std::numeric_limits<u32>::m...
```

[↑ Back to docs](fixed_dimensional_encoding_impl_cpp_docs.md)

### `best_point_idx`

```
            // Find nearest point for empty partitions
            i32 best_point_idx = -1;
            u32 min_distance = std::numeric_limits<u32>::m...
```

[↑ Back to docs](fixed_dimensional_encoding_impl_cpp_docs.md)

### `bit`

```
// HashPartitioner implementation
HashPartitioner::HashPartitioner(i32 dimension, i32 num_bits, RandomGenerator &rng) : num_bits_(num_bits) {
    proj...
```

[↑ Back to docs](fixed_dimensional_encoding_impl_cpp_docs.md)

### `bool`

```

bool RandomGenerator::GenerateBernoulli() { return bernoulli_dist_(engine_); }

```

[↑ Back to docs](fixed_dimensional_encoding_impl_cpp_docs.md)


## C

### `CONDITIONS`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](fixed_dimensional_encoding_impl_cpp_docs.md)

### `Calculate`

```

            // Calculate total elements based on raw data size and element size
            size_t element_size = 0;
```

[↑ Back to docs](fixed_dimensional_encoding_impl_cpp_docs.md)

### `Check`

```

            // Check if this is a nested array (SubArrayArray)
            if (!array_elements.empty() && array_elements[0].type().type() == LogicalT...
```

[↑ Back to docs](fixed_dimensional_encoding_impl_cpp_docs.md)

### `ColumnVector`

```
// FDE Scalar Function Implementation
void FDEFunction(const DataBlock &input, std::shared_ptr<ColumnVector> &output) {
    if (input.column_count() !...
```

[↑ Back to docs](fixed_dimensional_encoding_impl_cpp_docs.md)

### `ComputeDistance`

```

u32 HashPartitioner::ComputeDistance(const std::vector<float> &point, u32 target_partition) const {
    u32 actual_partition = ComputePartition(point...
```

[↑ Back to docs](fixed_dimensional_encoding_impl_cpp_docs.md)

### `ComputePartition`

```

u32 HashPartitioner::ComputePartition(const std::vector<float> &point) const {
    u32 hash_code = 0;
```

[↑ Back to docs](fixed_dimensional_encoding_impl_cpp_docs.md)

### `Concatenate`

```

    // Concatenate all repetitions
    std::vector<float> final_result;
```

[↑ Back to docs](fixed_dimensional_encoding_impl_cpp_docs.md)

### `Convert`

```

            // Convert raw data to float vector
            if (embedding_info->Type() == EmbeddingDataType::kElemFloat) {
```

[↑ Back to docs](fixed_dimensional_encoding_impl_cpp_docs.md)

### `Copyright`

```
// Copyright(C) 2025 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](fixed_dimensional_encoding_impl_cpp_docs.md)

### `Create`

```

        // Create FDE configuration for simple dimensionality reduction
        FixedDimensionalEncodingConfig config;
```

[↑ Back to docs](fixed_dimensional_encoding_impl_cpp_docs.md)

### `case`

```
            if (!array_elements.empty() && array_elements[0].type().type() == LogicalType::kArray) {
                // Nested array case: [[1.0, 2.0]...
```

[↑ Back to docs](fixed_dimensional_encoding_impl_cpp_docs.md)

### `catalog_ptr`

```

void RegisterFDEFunction(NewCatalog *catalog_ptr) {
    std::string func_name = "FDE";
```

[↑ Back to docs](fixed_dimensional_encoding_impl_cpp_docs.md)

### `char`

```
            // Get tensor data from the value - for tensor values, the data is stored as embedding data
            std::span<char> raw_data = tensor_...
```

[↑ Back to docs](fixed_dimensional_encoding_impl_cpp_docs.md)

### `code`

```
u32 HashPartitioner::ComputePartition(const std::vector<float> &point) const {
    u32 hash_code = 0;
    for (i32 bit = 0; bit < num_bits_; ++bit) {
```

[↑ Back to docs](fixed_dimensional_encoding_impl_cpp_docs.md)

### `column`

```
import :function;
import :column_vector;
import :data_block;
```

[↑ Back to docs](fixed_dimensional_encoding_impl_cpp_docs.md)

### `column_count`

```
void FDEFunction(const DataBlock &input, std::shared_ptr<ColumnVector> &output) {
    if (input.column_count() != 2) {
        UnrecoverableError(fmt:...
```

[↑ Back to docs](fixed_dimensional_encoding_impl_cpp_docs.md)

### `column_vector`

```
import :function;
import :column_vector;
import :data_block;
```

[↑ Back to docs](fixed_dimensional_encoding_impl_cpp_docs.md)

### `compat`

```

import std.compat;

```

[↑ Back to docs](fixed_dimensional_encoding_impl_cpp_docs.md)

### `compatibility`

```

// Legacy compatibility functions for testing
namespace internal {
```

[↑ Back to docs](fixed_dimensional_encoding_impl_cpp_docs.md)

### `compliance`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](fixed_dimensional_encoding_impl_cpp_docs.md)

### `config`

```
bool EncodingPipeline::ValidateInput(const Tensor &tensor) const {
    if (tensor.GetTotalSize() % config_.dimension != 0)
        return false;
```

[↑ Back to docs](fixed_dimensional_encoding_impl_cpp_docs.md)

### `config_`

```
bool EncodingPipeline::ValidateInput(const Tensor &tensor) const {
    if (tensor.GetTotalSize() % config_.dimension != 0)
        return false;
```

[↑ Back to docs](fixed_dimensional_encoding_impl_cpp_docs.md)

### `configuration`

```

        // Create FDE configuration for simple dimensionality reduction
        FixedDimensionalEncodingConfig config;
```

[↑ Back to docs](fixed_dimensional_encoding_impl_cpp_docs.md)

### `const`

```

u32 HashPartitioner::ComputePartition(const std::vector<float> &point) const {
    u32 hash_code = 0;
```

[↑ Back to docs](fixed_dimensional_encoding_impl_cpp_docs.md)

### `copy`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](fixed_dimensional_encoding_impl_cpp_docs.md)

### `count`

```
    u32 actual_partition = ComputePartition(point);
    return __builtin_popcount(actual_partition ^ target_partition);
}
```

[↑ Back to docs](fixed_dimensional_encoding_impl_cpp_docs.md)

### `counts_`

```
// EncodingAccumulator implementation
EncodingAccumulator::EncodingAccumulator(i32 size, bool use_averaging) : accumulator_(size, 0.0f), counts_(size,...
```

[↑ Back to docs](fixed_dimensional_encoding_impl_cpp_docs.md)


## D

### `DEFAULT_IDENTITY`

```
    // Setup projection
    i32 proj_dim = (config_.projection_type == FixedDimensionalEncodingConfig::ProjectionType::DEFAULT_IDENTITY) ? config_.dim...
```

[↑ Back to docs](fixed_dimensional_encoding_impl_cpp_docs.md)

### `DEFAULT_SUM`

```
    // Special validation for query encoding
    if (config_.encoding_type == FixedDimensionalEncodingConfig::EncodingType::DEFAULT_SUM && config_.fil...
```

[↑ Back to docs](fixed_dimensional_encoding_impl_cpp_docs.md)

### `DataBlock`

```
// FDE Scalar Function Implementation
void FDEFunction(const DataBlock &input, std::shared_ptr<ColumnVector> &output) {
    if (input.column_count() !...
```

[↑ Back to docs](fixed_dimensional_encoding_impl_cpp_docs.md)

### `DataType`

```
            size_t element_size = 0;
            if (embedding_info->Type() == EmbeddingDataType::kElemFloat) {
                element_size = sizeof(...
```

[↑ Back to docs](fixed_dimensional_encoding_impl_cpp_docs.md)

### `Default`

```
        config.dimension = static_cast<i32>(tensor_data.size()); // Use actual data size
        config.seed = 42;                                    ...
```

[↑ Back to docs](fixed_dimensional_encoding_impl_cpp_docs.md)

### `Determine`

```

        // Determine partition
        u32 partition_idx = (config_.num_simhash_projections > 0) ? partitioner.ComputePartition(point) : 0;
```

[↑ Back to docs](fixed_dimensional_encoding_impl_cpp_docs.md)

### `DistanceToSimHashPartition`

```

u32 DistanceToSimHashPartition(const std::vector<float> &input_vector, u32 index) {
    RandomGenerator rng(1);
```

[↑ Back to docs](fixed_dimensional_encoding_impl_cpp_docs.md)

### `DoubleT`

```
                        } else if (element_value.type().type() == LogicalType::kDouble) {
                            tensor_data.push_back(static_cas...
```

[↑ Back to docs](fixed_dimensional_encoding_impl_cpp_docs.md)

### `data`

```
import :column_vector;
import :data_block;
import :value;
```

[↑ Back to docs](fixed_dimensional_encoding_impl_cpp_docs.md)

### `data_block`

```
import :column_vector;
import :data_block;
import :value;
```

[↑ Back to docs](fixed_dimensional_encoding_impl_cpp_docs.md)

### `data_type`

```
import internal_types;
import data_type;

```

[↑ Back to docs](fixed_dimensional_encoding_impl_cpp_docs.md)

### `data_types`

```
    // Register representative functions for embedding and tensor types
    std::vector<EmbeddingDataType> data_types = {EmbeddingDataType::kElemFloat...
```

[↑ Back to docs](fixed_dimensional_encoding_impl_cpp_docs.md)

### `default`

```
u32 SimHashPartitionIndex(const std::vector<float> &input_vector) {
    RandomGenerator rng(1); // Use default seed
    HashPartitioner partitioner(in...
```

[↑ Back to docs](fixed_dimensional_encoding_impl_cpp_docs.md)

### `determined`

```
    // Use a generic output type that will be resolved at runtime
    // We'll register with dimension 1 as a placeholder - the actual dimension will ...
```

[↑ Back to docs](fixed_dimensional_encoding_impl_cpp_docs.md)

### `dim`

```

module infinity_core:fixed_dimensional_encoding.impl;

```

[↑ Back to docs](fixed_dimensional_encoding_impl_cpp_docs.md)

### `dimension`

```

module infinity_core:fixed_dimensional_encoding.impl;

```

[↑ Back to docs](fixed_dimensional_encoding_impl_cpp_docs.md)

### `dimension_value`

```
        // Get the dimension parameter
        Value dimension_value = input.GetValue(1, row_idx);
        BigIntT target_dimension = dimension_value....
```

[↑ Back to docs](fixed_dimensional_encoding_impl_cpp_docs.md)

### `dimensional`

```

module infinity_core:fixed_dimensional_encoding.impl;

```

[↑ Back to docs](fixed_dimensional_encoding_impl_cpp_docs.md)

### `dimensionality`

```

        // Create FDE configuration for simple dimensionality reduction
        FixedDimensionalEncodingConfig config;
```

[↑ Back to docs](fixed_dimensional_encoding_impl_cpp_docs.md)

### `dimensions`

```

        // Validate input dimensions
        if (tensor_data.empty()) {
```

[↑ Back to docs](fixed_dimensional_encoding_impl_cpp_docs.md)

### `direct`

```
        config.num_repetitions = 1;
        config.num_simhash_projections = 0; // No partitioning - direct projection
        config.projection_type ...
```

[↑ Back to docs](fixed_dimensional_encoding_impl_cpp_docs.md)

### `dist`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](fixed_dimensional_encoding_impl_cpp_docs.md)

### `distance`

```
            i32 best_point_idx = -1;
            u32 min_distance = std::numeric_limits<u32>::max();

```

[↑ Back to docs](fixed_dimensional_encoding_impl_cpp_docs.md)

### `distributed`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](fixed_dimensional_encoding_impl_cpp_docs.md)

### `document`

```

    // Handle empty partitions for document encoding
    if (use_averaging && config_.fill_empty_partitions && config_.num_simhash_projections > 0) {
```

[↑ Back to docs](fixed_dimensional_encoding_impl_cpp_docs.md)

### `dot_product`

```
    for (i32 bit = 0; bit < num_bits_; ++bit) {
        float dot_product = 0.0f;
        for (i32 dim = 0; dim < static_cast<i32>(point.size()); ++di...
```

[↑ Back to docs](fixed_dimensional_encoding_impl_cpp_docs.md)

### `double`

```
            } else if (embedding_info->Type() == EmbeddingDataType::kElemDouble) {
                element_size = sizeof(double);
            } else {
```

[↑ Back to docs](fixed_dimensional_encoding_impl_cpp_docs.md)

### `double_ptr`

```
            } else if (embedding_info->Type() == EmbeddingDataType::kElemDouble) {
                const double *double_ptr = reinterpret_cast<const d...
```

[↑ Back to docs](fixed_dimensional_encoding_impl_cpp_docs.md)


## E

### `EmbeddingDataType`

```
            size_t element_size = 0;
            if (embedding_info->Type() == EmbeddingDataType::kElemFloat) {
                element_size = sizeof(...
```

[↑ Back to docs](fixed_dimensional_encoding_impl_cpp_docs.md)

### `EmbeddingDataTypeToString`

```
                UnrecoverableError(
                    fmt::format("FDE function: unsupported tensor data type: {}", EmbeddingInfo::EmbeddingDataType...
```

[↑ Back to docs](fixed_dimensional_encoding_impl_cpp_docs.md)

### `EmbeddingInfo`

```
        if (tensor_value.type().type() == LogicalType::kTensor || tensor_value.type().type() == LogicalType::kEmbedding) {
            const auto *emb...
```

[↑ Back to docs](fixed_dimensional_encoding_impl_cpp_docs.md)

### `EncodingAccumulator`

```

// EncodingAccumulator implementation
EncodingAccumulator::EncodingAccumulator(i32 size, bool use_averaging) : accumulator_(size, 0.0f), counts_(size...
```

[↑ Back to docs](fixed_dimensional_encoding_impl_cpp_docs.md)

### `EncodingPipeline`

```

// EncodingPipeline implementation
bool EncodingPipeline::ValidateInput(const Tensor &tensor) const {
```

[↑ Back to docs](fixed_dimensional_encoding_impl_cpp_docs.md)

### `EncodingType`

```
    // Setup accumulator
    bool use_averaging = (config_.encoding_type == FixedDimensionalEncodingConfig::EncodingType::AVERAGE);
    EncodingAccumu...
```

[↑ Back to docs](fixed_dimensional_encoding_impl_cpp_docs.md)

### `Execute`

```

std::optional<std::vector<float>> EncodingPipeline::Execute(const Tensor &tensor) const {
    if (!ValidateInput(tensor))
```

[↑ Back to docs](fixed_dimensional_encoding_impl_cpp_docs.md)

### `Extract`

```

        // Extract tensor data based on the tensor type
        std::vector<float> tensor_data;
```

[↑ Back to docs](fixed_dimensional_encoding_impl_cpp_docs.md)

### `each`

```

    // Process each point
    for (i32 point_idx = 0; point_idx < tensor.GetPointCount(); ++point_idx) {
```

[↑ Back to docs](fixed_dimensional_encoding_impl_cpp_docs.md)

### `either`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](fixed_dimensional_encoding_impl_cpp_docs.md)

### `element`

```

            // Calculate total elements based on raw data size and element size
            size_t element_size = 0;
```

[↑ Back to docs](fixed_dimensional_encoding_impl_cpp_docs.md)

### `element_size`

```
            // Calculate total elements based on raw data size and element size
            size_t element_size = 0;
            if (embedding_info->T...
```

[↑ Back to docs](fixed_dimensional_encoding_impl_cpp_docs.md)

### `element_value`

```
                    for (size_t j = 0; j < sub_array.size(); ++j) {
                        const Value &element_value = sub_array[j];
               ...
```

[↑ Back to docs](fixed_dimensional_encoding_impl_cpp_docs.md)

### `elements`

```

            // Calculate total elements based on raw data size and element size
            size_t element_size = 0;
```

[↑ Back to docs](fixed_dimensional_encoding_impl_cpp_docs.md)

### `else`

```
            hash_code = (hash_code << 1) | 1;
        } else {
            hash_code = hash_code << 1;
```

[↑ Back to docs](fixed_dimensional_encoding_impl_cpp_docs.md)

### `embedding`

```

import embedding_info;
import array_info;
```

[↑ Back to docs](fixed_dimensional_encoding_impl_cpp_docs.md)

### `embedding_info`

```

import embedding_info;
import array_info;
```

[↑ Back to docs](fixed_dimensional_encoding_impl_cpp_docs.md)

### `embedding_type`

```
        // Register for embedding types
        auto embedding_type = DataType(LogicalType::kEmbedding, tensor_embedding_info);
        ScalarFunction...
```

[↑ Back to docs](fixed_dimensional_encoding_impl_cpp_docs.md)

### `emplace_back`

```
        float sign = rng.GenerateBernoulli() ? 1.0f : -1.0f;
        projection_map_.emplace_back(target_idx, sign);
    }
```

[↑ Back to docs](fixed_dimensional_encoding_impl_cpp_docs.md)

### `empty`

```

    // Handle empty partitions for document encoding
    if (use_averaging && config_.fill_empty_partitions && config_.num_simhash_projections > 0) {
```

[↑ Back to docs](fixed_dimensional_encoding_impl_cpp_docs.md)

### `encoding`

```

module infinity_core:fixed_dimensional_encoding.impl;

```

[↑ Back to docs](fixed_dimensional_encoding_impl_cpp_docs.md)

### `encoding_type`

```
    // Setup accumulator
    bool use_averaging = (config_.encoding_type == FixedDimensionalEncodingConfig::EncodingType::AVERAGE);
    EncodingAccumu...
```

[↑ Back to docs](fixed_dimensional_encoding_impl_cpp_docs.md)

### `end`

```
    for (const auto &rep_result : repetition_results) {
        final_result.insert(final_result.end(), rep_result.begin(), rep_result.end());
    }
```

[↑ Back to docs](fixed_dimensional_encoding_impl_cpp_docs.md)

### `engine_`

```
// RandomGenerator implementation
float RandomGenerator::GenerateGaussian() { return gaussian_dist_(engine_); }

```

[↑ Back to docs](fixed_dimensional_encoding_impl_cpp_docs.md)

### `except`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](fixed_dimensional_encoding_impl_cpp_docs.md)

### `expected`

```
    if (input.column_count() != 2) {
        UnrecoverableError(fmt::format("FDE function: input column count is {}, expected 2.", input.column_count(...
```

[↑ Back to docs](fixed_dimensional_encoding_impl_cpp_docs.md)

### `explicit`

```

        // Extract the result and make an explicit copy to avoid any reference issues
        std::vector<float> result_vector;
```

[↑ Back to docs](fixed_dimensional_encoding_impl_cpp_docs.md)

### `express`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](fixed_dimensional_encoding_impl_cpp_docs.md)


## F

### `FDE`

```

// FDE Scalar Function Implementation
void FDEFunction(const DataBlock &input, std::shared_ptr<ColumnVector> &output) {
```

[↑ Back to docs](fixed_dimensional_encoding_impl_cpp_docs.md)

### `FDEFunction`

```
// FDE Scalar Function Implementation
void FDEFunction(const DataBlock &input, std::shared_ptr<ColumnVector> &output) {
    if (input.column_count() !...
```

[↑ Back to docs](fixed_dimensional_encoding_impl_cpp_docs.md)

### `FillEmptyPartition`

```

void EncodingAccumulator::FillEmptyPartition(i32 partition_start, const std::vector<float> &values) {
    for (i32 i = 0; i < static_cast<i32>(values...
```

[↑ Back to docs](fixed_dimensional_encoding_impl_cpp_docs.md)

### `Finalize`

```

std::vector<float> EncodingAccumulator::Finalize() const {
    std::vector<float> result = accumulator_;
```

[↑ Back to docs](fixed_dimensional_encoding_impl_cpp_docs.md)

### `Find`

```

            // Find nearest point for empty partitions
            i32 best_point_idx = -1;
```

[↑ Back to docs](fixed_dimensional_encoding_impl_cpp_docs.md)

### `FixedDimensionalEncodingConfig`

```
    // Setup projection
    i32 proj_dim = (config_.projection_type == FixedDimensionalEncodingConfig::ProjectionType::DEFAULT_IDENTITY) ? config_.dim...
```

[↑ Back to docs](fixed_dimensional_encoding_impl_cpp_docs.md)

### `Flatten`

```

                // Flatten nested arrays
                tensor_data.reserve(array_elements.size() * sub_array_size); // Pre-allocate memory
```

[↑ Back to docs](fixed_dimensional_encoding_impl_cpp_docs.md)

### `FloatT`

```
                        if (element_value.type().type() == LogicalType::kFloat) {
                            tensor_data.push_back(element_value.GetV...
```

[↑ Back to docs](fixed_dimensional_encoding_impl_cpp_docs.md)

### `Function`

```

// FDE Scalar Function Implementation
void FDEFunction(const DataBlock &input, std::shared_ptr<ColumnVector> &output) {
```

[↑ Back to docs](fixed_dimensional_encoding_impl_cpp_docs.md)

### `failed`

```
        if (!result.has_value()) {
            UnrecoverableError("FDE function: encoding failed");
        }
```

[↑ Back to docs](fixed_dimensional_encoding_impl_cpp_docs.md)

### `false`

```
    if (tensor.GetTotalSize() % config_.dimension != 0)
        return false;
    if (config_.num_simhash_projections >= 31 || config_.num_simhash_pro...
```

[↑ Back to docs](fixed_dimensional_encoding_impl_cpp_docs.md)

### `fde_array_function`

```
    auto array_type = DataType(LogicalType::kArray);
    ScalarFunction fde_array_function(func_name, {array_type, DataType(LogicalType::kBigInt)}, re...
```

[↑ Back to docs](fixed_dimensional_encoding_impl_cpp_docs.md)

### `fde_embedding_function`

```
        auto embedding_type = DataType(LogicalType::kEmbedding, tensor_embedding_info);
        ScalarFunction fde_embedding_function(func_name, {embe...
```

[↑ Back to docs](fixed_dimensional_encoding_impl_cpp_docs.md)

### `fde_tensor_function`

```
        auto tensor_type = DataType(LogicalType::kTensor, tensor_embedding_info);
        ScalarFunction fde_tensor_function(func_name, {tensor_type, ...
```

[↑ Back to docs](fixed_dimensional_encoding_impl_cpp_docs.md)

### `file`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](fixed_dimensional_encoding_impl_cpp_docs.md)

### `fill_empty_partitions`

```
    // Handle empty partitions for document encoding
    if (use_averaging && config_.fill_empty_partitions && config_.num_simhash_projections > 0) {
...
```

[↑ Back to docs](fixed_dimensional_encoding_impl_cpp_docs.md)

### `final`

```
    // Concatenate all repetitions
    std::vector<float> final_result;
    for (const auto &rep_result : repetition_results) {
```

[↑ Back to docs](fixed_dimensional_encoding_impl_cpp_docs.md)

### `final_dimension`

```

std::vector<float> ApplyCountSketchToVector(std::span<const float> input_vector, u32 final_dimension, u32 seed) {
    RandomGenerator rng(seed);
```

[↑ Back to docs](fixed_dimensional_encoding_impl_cpp_docs.md)

### `final_projection_dimension`

```
    // Apply final projection if specified
    if (config_.has_final_projection_dimension()) {
        RandomGenerator final_rng(config_.seed);
```

[↑ Back to docs](fixed_dimensional_encoding_impl_cpp_docs.md)

### `final_projector`

```
        RandomGenerator final_rng(config_.seed);
        SparseProjector final_projector(final_result.size(), config_.final_projection_dimension.value...
```

[↑ Back to docs](fixed_dimensional_encoding_impl_cpp_docs.md)

### `final_result`

```
    // Concatenate all repetitions
    std::vector<float> final_result;
    for (const auto &rep_result : repetition_results) {
```

[↑ Back to docs](fixed_dimensional_encoding_impl_cpp_docs.md)

### `final_rng`

```
    if (config_.has_final_projection_dimension()) {
        RandomGenerator final_rng(config_.seed);
        SparseProjector final_projector(final_res...
```

[↑ Back to docs](fixed_dimensional_encoding_impl_cpp_docs.md)

### `first_sub_array`

```
                // Nested array case: [[1.0, 2.0], [3.0, 4.0]]
                const std::vector<Value> &first_sub_array = array_elements[0].GetArray(...
```

[↑ Back to docs](fixed_dimensional_encoding_impl_cpp_docs.md)

### `fixed_dimensional_encoding`

```

module infinity_core:fixed_dimensional_encoding.impl;

```

[↑ Back to docs](fixed_dimensional_encoding_impl_cpp_docs.md)

### `float`

```
// RandomGenerator implementation
float RandomGenerator::GenerateGaussian() { return gaussian_dist_(engine_); }

```

[↑ Back to docs](fixed_dimensional_encoding_impl_cpp_docs.md)

### `float_ptr`

```
            if (embedding_info->Type() == EmbeddingDataType::kElemFloat) {
                const float *float_ptr = reinterpret_cast<const float *>(ra...
```

[↑ Back to docs](fixed_dimensional_encoding_impl_cpp_docs.md)

### `fmt`

```
    if (input.column_count() != 2) {
        UnrecoverableError(fmt::format("FDE function: input column count is {}, expected 2.", input.column_count(...
```

[↑ Back to docs](fixed_dimensional_encoding_impl_cpp_docs.md)

### `for`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](fixed_dimensional_encoding_impl_cpp_docs.md)

### `format`

```
        }
        // Apply Gray code transformation
        if (bit > 0) {
```

[↑ Back to docs](fixed_dimensional_encoding_impl_cpp_docs.md)

### `from`

```

            // Get tensor data from the value - for tensor values, the data is stored as embedding data
            std::span<char> raw_data = tensor...
```

[↑ Back to docs](fixed_dimensional_encoding_impl_cpp_docs.md)

### `func_name`

```
void RegisterFDEFunction(NewCatalog *catalog_ptr) {
    std::string func_name = "FDE";

```

[↑ Back to docs](fixed_dimensional_encoding_impl_cpp_docs.md)

### `function`

```
import :infinity_exception;
import :scalar_function;
import :scalar_function_set;
```

[↑ Back to docs](fixed_dimensional_encoding_impl_cpp_docs.md)

### `function_set`

```
import :scalar_function;
import :scalar_function_set;
import :function_set;
```

[↑ Back to docs](fixed_dimensional_encoding_impl_cpp_docs.md)

### `function_set_ptr`

```

    std::shared_ptr<ScalarFunctionSet> function_set_ptr = std::make_shared<ScalarFunctionSet>(func_name);

```

[↑ Back to docs](fixed_dimensional_encoding_impl_cpp_docs.md)

### `functions`

```

// Public API functions
std::optional<std::vector<float>> GenerateFixedDimensionalEncoding(const std::vector<float> &tensor_data,
```

[↑ Back to docs](fixed_dimensional_encoding_impl_cpp_docs.md)


## G

### `GenerateBernoulli`

```

bool RandomGenerator::GenerateBernoulli() { return bernoulli_dist_(engine_); }

```

[↑ Back to docs](fixed_dimensional_encoding_impl_cpp_docs.md)

### `GenerateDocumentFixedDimensionalEncoding`

```

std::optional<std::vector<float>> GenerateDocumentFixedDimensionalEncoding(const std::vector<float> &tensor_data,
                                   ...
```

[↑ Back to docs](fixed_dimensional_encoding_impl_cpp_docs.md)

### `GenerateFixedDimensionalEncoding`

```
// Public API functions
std::optional<std::vector<float>> GenerateFixedDimensionalEncoding(const std::vector<float> &tensor_data,
                    ...
```

[↑ Back to docs](fixed_dimensional_encoding_impl_cpp_docs.md)

### `GenerateGaussian`

```
// RandomGenerator implementation
float RandomGenerator::GenerateGaussian() { return gaussian_dist_(engine_); }

```

[↑ Back to docs](fixed_dimensional_encoding_impl_cpp_docs.md)

### `GenerateQueryFixedDimensionalEncoding`

```

std::optional<std::vector<float>> GenerateQueryFixedDimensionalEncoding(const std::vector<float> &tensor_data,
                                      ...
```

[↑ Back to docs](fixed_dimensional_encoding_impl_cpp_docs.md)

### `GenerateUniform`

```

u32 RandomGenerator::GenerateUniform(u32 max_val) {
    std::uniform_int_distribution<u32> dist(0, max_val - 1);
```

[↑ Back to docs](fixed_dimensional_encoding_impl_cpp_docs.md)

### `Get`

```
bool EncodingPipeline::ValidateInput(const Tensor &tensor) const {
    if (tensor.GetTotalSize() % config_.dimension != 0)
        return false;
```

[↑ Back to docs](fixed_dimensional_encoding_impl_cpp_docs.md)

### `GetArray`

```
            // Handle Array input (including SubArrayArray from [[0.0, -10.0], [9.2, 45.6]] syntax)
            const std::vector<Value> &array_elemen...
```

[↑ Back to docs](fixed_dimensional_encoding_impl_cpp_docs.md)

### `GetEmbedding`

```
            // Get tensor data from the value - for tensor values, the data is stored as embedding data
            std::span<char> raw_data = tensor_...
```

[↑ Back to docs](fixed_dimensional_encoding_impl_cpp_docs.md)

### `GetPoint`

```
    // Process each point
    for (i32 point_idx = 0; point_idx < tensor.GetPointCount(); ++point_idx) {
        std::vector<float> point = tensor.Get...
```

[↑ Back to docs](fixed_dimensional_encoding_impl_cpp_docs.md)

### `GetPointCount`

```
    // Process each point
    for (i32 point_idx = 0; point_idx < tensor.GetPointCount(); ++point_idx) {
        std::vector<float> point = tensor.Get...
```

[↑ Back to docs](fixed_dimensional_encoding_impl_cpp_docs.md)

### `GetTotalSize`

```
bool EncodingPipeline::ValidateInput(const Tensor &tensor) const {
    if (tensor.GetTotalSize() % config_.dimension != 0)
        return false;
```

[↑ Back to docs](fixed_dimensional_encoding_impl_cpp_docs.md)

### `GetValue`

```
        // Get the dimension parameter
        Value dimension_value = input.GetValue(1, row_idx);
        BigIntT target_dimension = dimension_value....
```

[↑ Back to docs](fixed_dimensional_encoding_impl_cpp_docs.md)

### `Gray`

```
        }
        // Apply Gray code transformation
        if (bit > 0) {
```

[↑ Back to docs](fixed_dimensional_encoding_impl_cpp_docs.md)

### `gaussian_dist_`

```
// RandomGenerator implementation
float RandomGenerator::GenerateGaussian() { return gaussian_dist_(engine_); }

```

[↑ Back to docs](fixed_dimensional_encoding_impl_cpp_docs.md)

### `generic`

```

    // Use a generic output type that will be resolved at runtime
    // We'll register with dimension 1 as a placeholder - the actual dimension will...
```

[↑ Back to docs](fixed_dimensional_encoding_impl_cpp_docs.md)

### `get`

```

u32 HashPartitioner::ComputeDistance(const std::vector<float> &point, u32 target_partition) const {
    u32 actual_partition = ComputePartition(point...
```

[↑ Back to docs](fixed_dimensional_encoding_impl_cpp_docs.md)

### `got`

```
        } else {
            UnrecoverableError(fmt::format("FDE function: expected tensor, embedding, or array input, got: {}", tensor_value.type().T...
```

[↑ Back to docs](fixed_dimensional_encoding_impl_cpp_docs.md)

### `governing`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](fixed_dimensional_encoding_impl_cpp_docs.md)


## H

### `Handle`

```

    // Handle empty partitions for document encoding
    if (use_averaging && config_.fill_empty_partitions && config_.num_simhash_projections > 0) {
```

[↑ Back to docs](fixed_dimensional_encoding_impl_cpp_docs.md)

### `HashPartitioner`

```

// HashPartitioner implementation
HashPartitioner::HashPartitioner(i32 dimension, i32 num_bits, RandomGenerator &rng) : num_bits_(num_bits) {
```

[↑ Back to docs](fixed_dimensional_encoding_impl_cpp_docs.md)

### `handle`

```
    for (auto data_type : data_types) {
        // Register one representative function per data type - the matching logic will handle any dimension
 ...
```

[↑ Back to docs](fixed_dimensional_encoding_impl_cpp_docs.md)

### `has`

```
u32 HashPartitioner::ComputePartition(const std::vector<float> &point) const {
    u32 hash_code = 0;
    for (i32 bit = 0; bit < num_bits_; ++bit) {
```

[↑ Back to docs](fixed_dimensional_encoding_impl_cpp_docs.md)

### `has_final_projection_dimension`

```
    // Apply final projection if specified
    if (config_.has_final_projection_dimension()) {
        RandomGenerator final_rng(config_.seed);
```

[↑ Back to docs](fixed_dimensional_encoding_impl_cpp_docs.md)

### `has_value`

```
        // Apply projection if needed
        std::vector<float> projected_point = projector.has_value() ? projector->Project(point) : point;

```

[↑ Back to docs](fixed_dimensional_encoding_impl_cpp_docs.md)

### `hash_code`

```
u32 HashPartitioner::ComputePartition(const std::vector<float> &point) const {
    u32 hash_code = 0;
    for (i32 bit = 0; bit < num_bits_; ++bit) {
```

[↑ Back to docs](fixed_dimensional_encoding_impl_cpp_docs.md)

### `have`

```

                // Validate all sub-arrays have the same size
                for (size_t i = 1; i < array_elements.size(); ++i) {
```

[↑ Back to docs](fixed_dimensional_encoding_impl_cpp_docs.md)

### `https`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](fixed_dimensional_encoding_impl_cpp_docs.md)


## I

### `Implementation`

```

// FDE Scalar Function Implementation
void FDEFunction(const DataBlock &input, std::shared_ptr<ColumnVector> &output) {
```

[↑ Back to docs](fixed_dimensional_encoding_impl_cpp_docs.md)

### `Inc`

```
// Copyright(C) 2025 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](fixed_dimensional_encoding_impl_cpp_docs.md)

### `InfiniFlow`

```
// Copyright(C) 2025 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](fixed_dimensional_encoding_impl_cpp_docs.md)

### `IntegerT`

```
                        } else if (element_value.type().type() == LogicalType::kInteger) {
                            tensor_data.push_back(static_ca...
```

[↑ Back to docs](fixed_dimensional_encoding_impl_cpp_docs.md)

### `i32`

```
// HashPartitioner implementation
HashPartitioner::HashPartitioner(i32 dimension, i32 num_bits, RandomGenerator &rng) : num_bits_(num_bits) {
    proj...
```

[↑ Back to docs](fixed_dimensional_encoding_impl_cpp_docs.md)

### `impl`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](fixed_dimensional_encoding_impl_cpp_docs.md)

### `implementation`

```

// RandomGenerator implementation
float RandomGenerator::GenerateGaussian() { return gaussian_dist_(engine_); }
```

[↑ Back to docs](fixed_dimensional_encoding_impl_cpp_docs.md)

### `implied`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](fixed_dimensional_encoding_impl_cpp_docs.md)

### `import`

```

import :fixed_dimensional_encoding;

```

[↑ Back to docs](fixed_dimensional_encoding_impl_cpp_docs.md)

### `including`

```
        } else if (tensor_value.type().type() == LogicalType::kArray) {
            // Handle Array input (including SubArrayArray from [[0.0, -10.0],...
```

[↑ Back to docs](fixed_dimensional_encoding_impl_cpp_docs.md)

### `index`

```

std::vector<float> EncodingPipeline::ProcessSingleRepetition(const Tensor &tensor, i32 rep_index) const {
    RandomGenerator rng(config_.seed + rep_...
```

[↑ Back to docs](fixed_dimensional_encoding_impl_cpp_docs.md)

### `infinity`

```

module infinity_core:fixed_dimensional_encoding.impl;

```

[↑ Back to docs](fixed_dimensional_encoding_impl_cpp_docs.md)

### `infinity_core`

```

module infinity_core:fixed_dimensional_encoding.impl;

```

[↑ Back to docs](fixed_dimensional_encoding_impl_cpp_docs.md)

### `infinity_exception`

```
import :new_catalog;
import :infinity_exception;
import :scalar_function;
```

[↑ Back to docs](fixed_dimensional_encoding_impl_cpp_docs.md)

### `input`

```
// SparseProjector implementation
SparseProjector::SparseProjector(i32 input_dim, i32 output_dim, RandomGenerator &rng) : input_dim_(input_dim), outpu...
```

[↑ Back to docs](fixed_dimensional_encoding_impl_cpp_docs.md)

### `input_dim`

```
// SparseProjector implementation
SparseProjector::SparseProjector(i32 input_dim, i32 output_dim, RandomGenerator &rng) : input_dim_(input_dim), outpu...
```

[↑ Back to docs](fixed_dimensional_encoding_impl_cpp_docs.md)

### `input_dim_`

```
// SparseProjector implementation
SparseProjector::SparseProjector(i32 input_dim, i32 output_dim, RandomGenerator &rng) : input_dim_(input_dim), outpu...
```

[↑ Back to docs](fixed_dimensional_encoding_impl_cpp_docs.md)

### `input_vec`

```
namespace internal {
u32 SimHashPartitionIndex(const std::vector<float> &input_vector) {
    RandomGenerator rng(1); // Use default seed
```

[↑ Back to docs](fixed_dimensional_encoding_impl_cpp_docs.md)

### `input_vector`

```
namespace internal {
u32 SimHashPartitionIndex(const std::vector<float> &input_vector) {
    RandomGenerator rng(1); // Use default seed
```

[↑ Back to docs](fixed_dimensional_encoding_impl_cpp_docs.md)

### `insert`

```
    for (const auto &rep_result : repetition_results) {
        final_result.insert(final_result.end(), rep_result.begin(), rep_result.end());
    }
```

[↑ Back to docs](fixed_dimensional_encoding_impl_cpp_docs.md)

### `internal`

```
import logical_type;
import internal_types;
import data_type;
```

[↑ Back to docs](fixed_dimensional_encoding_impl_cpp_docs.md)

### `internal_types`

```
import logical_type;
import internal_types;
import data_type;
```

[↑ Back to docs](fixed_dimensional_encoding_impl_cpp_docs.md)

### `invalid`

```
        if (target_dimension <= 0 || target_dimension > 65536) {
            UnrecoverableError(fmt::format("FDE function: target dimension {} is inva...
```

[↑ Back to docs](fixed_dimensional_encoding_impl_cpp_docs.md)

### `issues`

```

        // Extract the result and make an explicit copy to avoid any reference issues
        std::vector<float> result_vector;
```

[↑ Back to docs](fixed_dimensional_encoding_impl_cpp_docs.md)


## K

### `KIND`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](fixed_dimensional_encoding_impl_cpp_docs.md)


## L

### `LICENSE`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](fixed_dimensional_encoding_impl_cpp_docs.md)

### `Legacy`

```

// Legacy compatibility functions for testing
namespace internal {
```

[↑ Back to docs](fixed_dimensional_encoding_impl_cpp_docs.md)

### `License`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](fixed_dimensional_encoding_impl_cpp_docs.md)

### `Licensed`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](fixed_dimensional_encoding_impl_cpp_docs.md)

### `LogicalType`

```

        if (tensor_value.type().type() == LogicalType::kTensor || tensor_value.type().type() == LogicalType::kEmbedding) {
            const auto *em...
```

[↑ Back to docs](fixed_dimensional_encoding_impl_cpp_docs.md)

### `language`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](fixed_dimensional_encoding_impl_cpp_docs.md)

### `large`

```
        if (tensor_data.size() > 100000) {
            UnrecoverableError(fmt::format("FDE function: input dimension {} is too large (max 100000)", te...
```

[↑ Back to docs](fixed_dimensional_encoding_impl_cpp_docs.md)

### `law`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](fixed_dimensional_encoding_impl_cpp_docs.md)

### `level`

```
            } else {
                // Single-level array case: [1.0, 2.0, 3.0, 4.0]
                for (size_t i = 0; i < array_elements.size(); ++...
```

[↑ Back to docs](fixed_dimensional_encoding_impl_cpp_docs.md)

### `licenses`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](fixed_dimensional_encoding_impl_cpp_docs.md)

### `like`

```

    // Register for arrays (multi-dimensional arrays like [[0.0, -10.0], [9.2, 45.6]])
    auto array_type = DataType(LogicalType::kArray);
```

[↑ Back to docs](fixed_dimensional_encoding_impl_cpp_docs.md)

### `limitations`

```
// See the License for the specific language governing permissions and
// limitations under the License.

```

[↑ Back to docs](fixed_dimensional_encoding_impl_cpp_docs.md)

### `logic`

```
import array_info;
import logical_type;
import internal_types;
```

[↑ Back to docs](fixed_dimensional_encoding_impl_cpp_docs.md)

### `logical_type`

```
import array_info;
import logical_type;
import internal_types;
```

[↑ Back to docs](fixed_dimensional_encoding_impl_cpp_docs.md)


## M

### `Make`

```
        // Create embedding value with the actual target dimension
        auto target_embedding_info = EmbeddingInfo::Make(EmbeddingDataType::kElemFl...
```

[↑ Back to docs](fixed_dimensional_encoding_impl_cpp_docs.md)

### `MakeEmbedding`

```
        auto target_embedding_info = EmbeddingInfo::Make(EmbeddingDataType::kElemFloat, target_dimension);
        Value result_embedding = Value::Mak...
```

[↑ Back to docs](fixed_dimensional_encoding_impl_cpp_docs.md)

### `make`

```

        // Extract the result and make an explicit copy to avoid any reference issues
        std::vector<float> result_vector;
```

[↑ Back to docs](fixed_dimensional_encoding_impl_cpp_docs.md)

### `make_shared`

```

    std::shared_ptr<ScalarFunctionSet> function_set_ptr = std::make_shared<ScalarFunctionSet>(func_name);

```

[↑ Back to docs](fixed_dimensional_encoding_impl_cpp_docs.md)

### `matching`

```
    for (auto data_type : data_types) {
        // Register one representative function per data type - the matching logic will handle any dimension
 ...
```

[↑ Back to docs](fixed_dimensional_encoding_impl_cpp_docs.md)

### `max`

```

u32 RandomGenerator::GenerateUniform(u32 max_val) {
    std::uniform_int_distribution<u32> dist(0, max_val - 1);
```

[↑ Back to docs](fixed_dimensional_encoding_impl_cpp_docs.md)

### `max_val`

```

u32 RandomGenerator::GenerateUniform(u32 max_val) {
    std::uniform_int_distribution<u32> dist(0, max_val - 1);
```

[↑ Back to docs](fixed_dimensional_encoding_impl_cpp_docs.md)

### `may`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](fixed_dimensional_encoding_impl_cpp_docs.md)

### `memory`

```
                // Flatten nested arrays
                tensor_data.reserve(array_elements.size() * sub_array_size); // Pre-allocate memory
         ...
```

[↑ Back to docs](fixed_dimensional_encoding_impl_cpp_docs.md)

### `min`

```

        // Determine partition
        u32 partition_idx = (config_.num_simhash_projections > 0) ? partitioner.ComputePartition(point) : 0;
```

[↑ Back to docs](fixed_dimensional_encoding_impl_cpp_docs.md)

### `min_distance`

```
            i32 best_point_idx = -1;
            u32 min_distance = std::numeric_limits<u32>::max();

```

[↑ Back to docs](fixed_dimensional_encoding_impl_cpp_docs.md)

### `mixed`

```
                    if (array_elements[i].type().type() != LogicalType::kArray) {
                        UnrecoverableError("FDE function: mixed arra...
```

[↑ Back to docs](fixed_dimensional_encoding_impl_cpp_docs.md)

### `modified_config`

```
                                                                        const FixedDimensionalEncodingConfig &config) {
    auto modified_config = con...
```

[↑ Back to docs](fixed_dimensional_encoding_impl_cpp_docs.md)

### `module`

```

module infinity_core:fixed_dimensional_encoding.impl;

```

[↑ Back to docs](fixed_dimensional_encoding_impl_cpp_docs.md)

### `move`

```
            return std::nullopt;
        repetition_results.push_back(std::move(rep_result));
    }
```

[↑ Back to docs](fixed_dimensional_encoding_impl_cpp_docs.md)

### `multi`

```

    // Register for arrays (multi-dimensional arrays like [[0.0, -10.0], [9.2, 45.6]])
    auto array_type = DataType(LogicalType::kArray);
```

[↑ Back to docs](fixed_dimensional_encoding_impl_cpp_docs.md)

### `must`

```
                    if (sub_array.size() != sub_array_size) {
                        UnrecoverableError("FDE function: all sub-arrays must have the s...
```

[↑ Back to docs](fixed_dimensional_encoding_impl_cpp_docs.md)


## N

### `Nested`

```
            if (!array_elements.empty() && array_elements[0].type().type() == LogicalType::kArray) {
                // Nested array case: [[1.0, 2.0]...
```

[↑ Back to docs](fixed_dimensional_encoding_impl_cpp_docs.md)

### `NewCatalog`

```

void RegisterFDEFunction(NewCatalog *catalog_ptr) {
    std::string func_name = "FDE";
```

[↑ Back to docs](fixed_dimensional_encoding_impl_cpp_docs.md)

### `namespace`

```

namespace infinity {

```

[↑ Back to docs](fixed_dimensional_encoding_impl_cpp_docs.md)

### `nearest`

```

            // Find nearest point for empty partitions
            i32 best_point_idx = -1;
```

[↑ Back to docs](fixed_dimensional_encoding_impl_cpp_docs.md)

### `needed`

```

        // Apply projection if needed
        std::vector<float> projected_point = projector.has_value() ? projector->Project(point) : point;
```

[↑ Back to docs](fixed_dimensional_encoding_impl_cpp_docs.md)

### `nested`

```

            // Check if this is a nested array (SubArrayArray)
            if (!array_elements.empty() && array_elements[0].type().type() == LogicalT...
```

[↑ Back to docs](fixed_dimensional_encoding_impl_cpp_docs.md)

### `new_catalog`

```

import :new_catalog;
import :infinity_exception;
```

[↑ Back to docs](fixed_dimensional_encoding_impl_cpp_docs.md)

### `not`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](fixed_dimensional_encoding_impl_cpp_docs.md)

### `nullopt`

```

    std::optional<SparseProjector> projector = std::nullopt;
    if (config_.projection_type == FixedDimensionalEncodingConfig::ProjectionType::AMS_S...
```

[↑ Back to docs](fixed_dimensional_encoding_impl_cpp_docs.md)

### `num_bits`

```
// HashPartitioner implementation
HashPartitioner::HashPartitioner(i32 dimension, i32 num_bits, RandomGenerator &rng) : num_bits_(num_bits) {
    proj...
```

[↑ Back to docs](fixed_dimensional_encoding_impl_cpp_docs.md)

### `num_bits_`

```
// HashPartitioner implementation
HashPartitioner::HashPartitioner(i32 dimension, i32 num_bits, RandomGenerator &rng) : num_bits_(num_bits) {
    proj...
```

[↑ Back to docs](fixed_dimensional_encoding_impl_cpp_docs.md)

### `num_partitions`

```
    HashPartitioner partitioner(config_.dimension, config_.num_simhash_projections, rng);
    i32 num_partitions = 1 << config_.num_simhash_projection...
```

[↑ Back to docs](fixed_dimensional_encoding_impl_cpp_docs.md)

### `num_repetitions`

```
    std::vector<std::vector<float>> repetition_results;
    repetition_results.reserve(config_.num_repetitions);

```

[↑ Back to docs](fixed_dimensional_encoding_impl_cpp_docs.md)

### `num_simhash_projections`

```
        return false;
    if (config_.num_simhash_projections >= 31 || config_.num_simhash_projections < 0)
        return false;
```

[↑ Back to docs](fixed_dimensional_encoding_impl_cpp_docs.md)

### `numeric_limits`

```
            i32 best_point_idx = -1;
            u32 min_distance = std::numeric_limits<u32>::max();

```

[↑ Back to docs](fixed_dimensional_encoding_impl_cpp_docs.md)


## O

### `obtain`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](fixed_dimensional_encoding_impl_cpp_docs.md)

### `one`

```

// HashPartitioner implementation
HashPartitioner::HashPartitioner(i32 dimension, i32 num_bits, RandomGenerator &rng) : num_bits_(num_bits) {
```

[↑ Back to docs](fixed_dimensional_encoding_impl_cpp_docs.md)

### `optional`

```

    std::optional<SparseProjector> projector = std::nullopt;
    if (config_.projection_type == FixedDimensionalEncodingConfig::ProjectionType::AMS_S...
```

[↑ Back to docs](fixed_dimensional_encoding_impl_cpp_docs.md)

### `org`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](fixed_dimensional_encoding_impl_cpp_docs.md)

### `output`

```
// SparseProjector implementation
SparseProjector::SparseProjector(i32 input_dim, i32 output_dim, RandomGenerator &rng) : input_dim_(input_dim), outpu...
```

[↑ Back to docs](fixed_dimensional_encoding_impl_cpp_docs.md)

### `output_dim`

```
// SparseProjector implementation
SparseProjector::SparseProjector(i32 input_dim, i32 output_dim, RandomGenerator &rng) : input_dim_(input_dim), outpu...
```

[↑ Back to docs](fixed_dimensional_encoding_impl_cpp_docs.md)

### `output_dim_`

```
// SparseProjector implementation
SparseProjector::SparseProjector(i32 input_dim, i32 output_dim, RandomGenerator &rng) : input_dim_(input_dim), outpu...
```

[↑ Back to docs](fixed_dimensional_encoding_impl_cpp_docs.md)


## P

### `Placeholder`

```
    // We'll register with dimension 1 as a placeholder - the actual dimension will be determined by the target_dimension parameter
    auto result_in...
```

[↑ Back to docs](fixed_dimensional_encoding_impl_cpp_docs.md)

### `Pre`

```
                // Flatten nested arrays
                tensor_data.reserve(array_elements.size() * sub_array_size); // Pre-allocate memory
         ...
```

[↑ Back to docs](fixed_dimensional_encoding_impl_cpp_docs.md)

### `Process`

```

std::vector<float> EncodingPipeline::ProcessSingleRepetition(const Tensor &tensor, i32 rep_index) const {
    RandomGenerator rng(config_.seed + rep_...
```

[↑ Back to docs](fixed_dimensional_encoding_impl_cpp_docs.md)

### `ProcessSingleRepetition`

```

std::vector<float> EncodingPipeline::ProcessSingleRepetition(const Tensor &tensor, i32 rep_index) const {
    RandomGenerator rng(config_.seed + rep_...
```

[↑ Back to docs](fixed_dimensional_encoding_impl_cpp_docs.md)

### `Project`

```

// SparseProjector implementation
SparseProjector::SparseProjector(i32 input_dim, i32 output_dim, RandomGenerator &rng) : input_dim_(input_dim), outp...
```

[↑ Back to docs](fixed_dimensional_encoding_impl_cpp_docs.md)

### `ProjectionType`

```
    // Setup projection
    i32 proj_dim = (config_.projection_type == FixedDimensionalEncodingConfig::ProjectionType::DEFAULT_IDENTITY) ? config_.dim...
```

[↑ Back to docs](fixed_dimensional_encoding_impl_cpp_docs.md)

### `Public`

```

// Public API functions
std::optional<std::vector<float>> GenerateFixedDimensionalEncoding(const std::vector<float> &tensor_data,
```

[↑ Back to docs](fixed_dimensional_encoding_impl_cpp_docs.md)

### `parameter`

```
    for (size_t row_idx = 0; row_idx < row_count; ++row_idx) {
        // Get the dimension parameter
        Value dimension_value = input.GetValue(1...
```

[↑ Back to docs](fixed_dimensional_encoding_impl_cpp_docs.md)

### `partition`

```

u32 HashPartitioner::ComputeDistance(const std::vector<float> &point, u32 target_partition) const {
    u32 actual_partition = ComputePartition(point...
```

[↑ Back to docs](fixed_dimensional_encoding_impl_cpp_docs.md)

### `partition_idx`

```
        // Determine partition
        u32 partition_idx = (config_.num_simhash_projections > 0) ? partitioner.ComputePartition(point) : 0;
        i3...
```

[↑ Back to docs](fixed_dimensional_encoding_impl_cpp_docs.md)

### `partition_start`

```

void EncodingAccumulator::AddToPartition(i32 partition_start, const std::vector<float> &values) {
    for (i32 i = 0; i < static_cast<i32>(values.siz...
```

[↑ Back to docs](fixed_dimensional_encoding_impl_cpp_docs.md)

### `partitioner`

```
    // Setup partitioning
    HashPartitioner partitioner(config_.dimension, config_.num_simhash_projections, rng);
    i32 num_partitions = 1 << conf...
```

[↑ Back to docs](fixed_dimensional_encoding_impl_cpp_docs.md)

### `partitioning`

```

    // Setup partitioning
    HashPartitioner partitioner(config_.dimension, config_.num_simhash_projections, rng);
```

[↑ Back to docs](fixed_dimensional_encoding_impl_cpp_docs.md)

### `partitions`

```
    HashPartitioner partitioner(config_.dimension, config_.num_simhash_projections, rng);
    i32 num_partitions = 1 << config_.num_simhash_projection...
```

[↑ Back to docs](fixed_dimensional_encoding_impl_cpp_docs.md)

### `per`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](fixed_dimensional_encoding_impl_cpp_docs.md)

### `permissions`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](fixed_dimensional_encoding_impl_cpp_docs.md)

### `pipeline`

```
    Tensor tensor(tensor_data, config.dimension);
    EncodingPipeline pipeline(config);
    return pipeline.Execute(tensor);
```

[↑ Back to docs](fixed_dimensional_encoding_impl_cpp_docs.md)

### `placeholder`

```
    // Use a generic output type that will be resolved at runtime
    // We'll register with dimension 1 as a placeholder - the actual dimension will ...
```

[↑ Back to docs](fixed_dimensional_encoding_impl_cpp_docs.md)

### `point`

```

u32 HashPartitioner::ComputePartition(const std::vector<float> &point) const {
    u32 hash_code = 0;
```

[↑ Back to docs](fixed_dimensional_encoding_impl_cpp_docs.md)

### `point_idx`

```
    // Process each point
    for (i32 point_idx = 0; point_idx < tensor.GetPointCount(); ++point_idx) {
        std::vector<float> point = tensor.Get...
```

[↑ Back to docs](fixed_dimensional_encoding_impl_cpp_docs.md)

### `proj_dim`

```
    // Setup projection
    i32 proj_dim = (config_.projection_type == FixedDimensionalEncodingConfig::ProjectionType::DEFAULT_IDENTITY) ? config_.dim...
```

[↑ Back to docs](fixed_dimensional_encoding_impl_cpp_docs.md)

### `projected_best`

```
                std::vector<float> best_point = tensor.GetPoint(best_point_idx);
                std::vector<float> projected_best = projector.has_val...
```

[↑ Back to docs](fixed_dimensional_encoding_impl_cpp_docs.md)

### `projected_point`

```
        // Apply projection if needed
        std::vector<float> projected_point = projector.has_value() ? projector->Project(point) : point;

```

[↑ Back to docs](fixed_dimensional_encoding_impl_cpp_docs.md)

### `projection`

```
HashPartitioner::HashPartitioner(i32 dimension, i32 num_bits, RandomGenerator &rng) : num_bits_(num_bits) {
    projection_vectors_.resize(num_bits);
...
```

[↑ Back to docs](fixed_dimensional_encoding_impl_cpp_docs.md)

### `projection_dimension`

```
    i32 proj_dim = (config_.projection_type == FixedDimensionalEncodingConfig::ProjectionType::DEFAULT_IDENTITY) ? config_.dimension
                 ...
```

[↑ Back to docs](fixed_dimensional_encoding_impl_cpp_docs.md)

### `projection_map_`

```
        float sign = rng.GenerateBernoulli() ? 1.0f : -1.0f;
        projection_map_.emplace_back(target_idx, sign);
    }
```

[↑ Back to docs](fixed_dimensional_encoding_impl_cpp_docs.md)

### `projection_type`

```
    // Setup projection
    i32 proj_dim = (config_.projection_type == FixedDimensionalEncodingConfig::ProjectionType::DEFAULT_IDENTITY) ? config_.dim...
```

[↑ Back to docs](fixed_dimensional_encoding_impl_cpp_docs.md)

### `projection_vectors_`

```
HashPartitioner::HashPartitioner(i32 dimension, i32 num_bits, RandomGenerator &rng) : num_bits_(num_bits) {
    projection_vectors_.resize(num_bits);
...
```

[↑ Back to docs](fixed_dimensional_encoding_impl_cpp_docs.md)

### `projector`

```

    std::optional<SparseProjector> projector = std::nullopt;
    if (config_.projection_type == FixedDimensionalEncodingConfig::ProjectionType::AMS_S...
```

[↑ Back to docs](fixed_dimensional_encoding_impl_cpp_docs.md)

### `push_back`

```
            return std::nullopt;
        repetition_results.push_back(std::move(rep_result));
    }
```

[↑ Back to docs](fixed_dimensional_encoding_impl_cpp_docs.md)


## Q

### `query`

```

    // Special validation for query encoding
    if (config_.encoding_type == FixedDimensionalEncodingConfig::EncodingType::DEFAULT_SUM && config_.fi...
```

[↑ Back to docs](fixed_dimensional_encoding_impl_cpp_docs.md)


## R

### `RandomGenerator`

```

// RandomGenerator implementation
float RandomGenerator::GenerateGaussian() { return gaussian_dist_(engine_); }
```

[↑ Back to docs](fixed_dimensional_encoding_impl_cpp_docs.md)

### `Register`

```

void RegisterFDEFunction(NewCatalog *catalog_ptr) {
    std::string func_name = "FDE";
```

[↑ Back to docs](fixed_dimensional_encoding_impl_cpp_docs.md)

### `RegisterFDEFunction`

```

void RegisterFDEFunction(NewCatalog *catalog_ptr) {
    std::string func_name = "FDE";
```

[↑ Back to docs](fixed_dimensional_encoding_impl_cpp_docs.md)

### `raw`

```
            // Get tensor data from the value - for tensor values, the data is stored as embedding data
            std::span<char> raw_data = tensor_...
```

[↑ Back to docs](fixed_dimensional_encoding_impl_cpp_docs.md)

### `raw_data`

```
            // Get tensor data from the value - for tensor values, the data is stored as embedding data
            std::span<char> raw_data = tensor_...
```

[↑ Back to docs](fixed_dimensional_encoding_impl_cpp_docs.md)

### `reduction`

```

        // Create FDE configuration for simple dimensionality reduction
        FixedDimensionalEncodingConfig config;
```

[↑ Back to docs](fixed_dimensional_encoding_impl_cpp_docs.md)

### `reference`

```

        // Extract the result and make an explicit copy to avoid any reference issues
        std::vector<float> result_vector;
```

[↑ Back to docs](fixed_dimensional_encoding_impl_cpp_docs.md)

### `register`

```
    // Use a generic output type that will be resolved at runtime
    // We'll register with dimension 1 as a placeholder - the actual dimension will ...
```

[↑ Back to docs](fixed_dimensional_encoding_impl_cpp_docs.md)

### `reinterpret_cast`

```
            if (embedding_info->Type() == EmbeddingDataType::kElemFloat) {
                const float *float_ptr = reinterpret_cast<const float *>(ra...
```

[↑ Back to docs](fixed_dimensional_encoding_impl_cpp_docs.md)

### `rep`

```

std::vector<float> EncodingPipeline::ProcessSingleRepetition(const Tensor &tensor, i32 rep_index) const {
    RandomGenerator rng(config_.seed + rep_...
```

[↑ Back to docs](fixed_dimensional_encoding_impl_cpp_docs.md)

### `rep_index`

```

std::vector<float> EncodingPipeline::ProcessSingleRepetition(const Tensor &tensor, i32 rep_index) const {
    RandomGenerator rng(config_.seed + rep_...
```

[↑ Back to docs](fixed_dimensional_encoding_impl_cpp_docs.md)

### `rep_result`

```
    for (i32 rep = 0; rep < config_.num_repetitions; ++rep) {
        std::vector<float> rep_result = ProcessSingleRepetition(tensor, rep);
        if...
```

[↑ Back to docs](fixed_dimensional_encoding_impl_cpp_docs.md)

### `repetition`

```

    std::vector<std::vector<float>> repetition_results;
    repetition_results.reserve(config_.num_repetitions);
```

[↑ Back to docs](fixed_dimensional_encoding_impl_cpp_docs.md)

### `repetition_results`

```

    std::vector<std::vector<float>> repetition_results;
    repetition_results.reserve(config_.num_repetitions);
```

[↑ Back to docs](fixed_dimensional_encoding_impl_cpp_docs.md)

### `repetitions`

```
    std::vector<std::vector<float>> repetition_results;
    repetition_results.reserve(config_.num_repetitions);

```

[↑ Back to docs](fixed_dimensional_encoding_impl_cpp_docs.md)

### `representative`

```

    // Register representative functions for embedding and tensor types
    std::vector<EmbeddingDataType> data_types = {EmbeddingDataType::kElemFloa...
```

[↑ Back to docs](fixed_dimensional_encoding_impl_cpp_docs.md)

### `required`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](fixed_dimensional_encoding_impl_cpp_docs.md)

### `reserve`

```
// Copyright(C) 2025 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](fixed_dimensional_encoding_impl_cpp_docs.md)

### `reserved`

```
// Copyright(C) 2025 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](fixed_dimensional_encoding_impl_cpp_docs.md)

### `resize`

```
HashPartitioner::HashPartitioner(i32 dimension, i32 num_bits, RandomGenerator &rng) : num_bits_(num_bits) {
    projection_vectors_.resize(num_bits);
...
```

[↑ Back to docs](fixed_dimensional_encoding_impl_cpp_docs.md)

### `resolved`

```

    // Use a generic output type that will be resolved at runtime
    // We'll register with dimension 1 as a placeholder - the actual dimension will...
```

[↑ Back to docs](fixed_dimensional_encoding_impl_cpp_docs.md)

### `result`

```
std::vector<float> EncodingAccumulator::Finalize() const {
    std::vector<float> result = accumulator_;
    if (use_averaging_) {
```

[↑ Back to docs](fixed_dimensional_encoding_impl_cpp_docs.md)

### `result_embedding`

```
        auto target_embedding_info = EmbeddingInfo::Make(EmbeddingDataType::kElemFloat, target_dimension);
        Value result_embedding = Value::Mak...
```

[↑ Back to docs](fixed_dimensional_encoding_impl_cpp_docs.md)

### `result_info`

```
    // We'll register with dimension 1 as a placeholder - the actual dimension will be determined by the target_dimension parameter
    auto result_in...
```

[↑ Back to docs](fixed_dimensional_encoding_impl_cpp_docs.md)

### `result_type`

```
    auto result_info = EmbeddingInfo::Make(EmbeddingDataType::kElemFloat, 1); // Placeholder dimension
    auto result_type = DataType(LogicalType::kE...
```

[↑ Back to docs](fixed_dimensional_encoding_impl_cpp_docs.md)

### `result_vector`

```
        // Extract the result and make an explicit copy to avoid any reference issues
        std::vector<float> result_vector;
        result_vector....
```

[↑ Back to docs](fixed_dimensional_encoding_impl_cpp_docs.md)

### `return`

```
// RandomGenerator implementation
float RandomGenerator::GenerateGaussian() { return gaussian_dist_(engine_); }

```

[↑ Back to docs](fixed_dimensional_encoding_impl_cpp_docs.md)

### `rights`

```
// Copyright(C) 2025 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](fixed_dimensional_encoding_impl_cpp_docs.md)

### `rng`

```
// HashPartitioner implementation
HashPartitioner::HashPartitioner(i32 dimension, i32 num_bits, RandomGenerator &rng) : num_bits_(num_bits) {
    proj...
```

[↑ Back to docs](fixed_dimensional_encoding_impl_cpp_docs.md)

### `row_count`

```

    size_t row_count = input.row_count();

```

[↑ Back to docs](fixed_dimensional_encoding_impl_cpp_docs.md)

### `row_idx`

```

    for (size_t row_idx = 0; row_idx < row_count; ++row_idx) {
        // Get the dimension parameter
```

[↑ Back to docs](fixed_dimensional_encoding_impl_cpp_docs.md)

### `runtime`

```

    // Use a generic output type that will be resolved at runtime
    // We'll register with dimension 1 as a placeholder - the actual dimension will...
```

[↑ Back to docs](fixed_dimensional_encoding_impl_cpp_docs.md)


## S

### `Scalar`

```

// FDE Scalar Function Implementation
void FDEFunction(const DataBlock &input, std::shared_ptr<ColumnVector> &output) {
```

[↑ Back to docs](fixed_dimensional_encoding_impl_cpp_docs.md)

### `ScalarFunction`

```

    std::shared_ptr<ScalarFunctionSet> function_set_ptr = std::make_shared<ScalarFunctionSet>(func_name);

```

[↑ Back to docs](fixed_dimensional_encoding_impl_cpp_docs.md)

### `ScalarFunctionSet`

```

    std::shared_ptr<ScalarFunctionSet> function_set_ptr = std::make_shared<ScalarFunctionSet>(func_name);

```

[↑ Back to docs](fixed_dimensional_encoding_impl_cpp_docs.md)

### `See`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](fixed_dimensional_encoding_impl_cpp_docs.md)

### `Setup`

```

    // Setup partitioning
    HashPartitioner partitioner(config_.dimension, config_.num_simhash_projections, rng);
```

[↑ Back to docs](fixed_dimensional_encoding_impl_cpp_docs.md)

### `SimHashPartitionIndex`

```
namespace internal {
u32 SimHashPartitionIndex(const std::vector<float> &input_vector) {
    RandomGenerator rng(1); // Use default seed
```

[↑ Back to docs](fixed_dimensional_encoding_impl_cpp_docs.md)

### `Single`

```

std::vector<float> EncodingPipeline::ProcessSingleRepetition(const Tensor &tensor, i32 rep_index) const {
    RandomGenerator rng(config_.seed + rep_...
```

[↑ Back to docs](fixed_dimensional_encoding_impl_cpp_docs.md)

### `SparseProjector`

```

// SparseProjector implementation
SparseProjector::SparseProjector(i32 input_dim, i32 output_dim, RandomGenerator &rng) : input_dim_(input_dim), outp...
```

[↑ Back to docs](fixed_dimensional_encoding_impl_cpp_docs.md)

### `Special`

```

    // Special validation for query encoding
    if (config_.encoding_type == FixedDimensionalEncodingConfig::EncodingType::DEFAULT_SUM && config_.fi...
```

[↑ Back to docs](fixed_dimensional_encoding_impl_cpp_docs.md)

### `SubArrayArray`

```
        } else if (tensor_value.type().type() == LogicalType::kArray) {
            // Handle Array input (including SubArrayArray from [[0.0, -10.0],...
```

[↑ Back to docs](fixed_dimensional_encoding_impl_cpp_docs.md)

### `same`

```

                // Validate all sub-arrays have the same size
                for (size_t i = 1; i < array_elements.size(); ++i) {
```

[↑ Back to docs](fixed_dimensional_encoding_impl_cpp_docs.md)

### `scalar_function`

```
import :infinity_exception;
import :scalar_function;
import :scalar_function_set;
```

[↑ Back to docs](fixed_dimensional_encoding_impl_cpp_docs.md)

### `scalar_function_set`

```
import :scalar_function;
import :scalar_function_set;
import :function_set;
```

[↑ Back to docs](fixed_dimensional_encoding_impl_cpp_docs.md)

### `seed`

```
std::vector<float> EncodingPipeline::ProcessSingleRepetition(const Tensor &tensor, i32 rep_index) const {
    RandomGenerator rng(config_.seed + rep_i...
```

[↑ Back to docs](fixed_dimensional_encoding_impl_cpp_docs.md)

### `shared_ptr`

```
// FDE Scalar Function Implementation
void FDEFunction(const DataBlock &input, std::shared_ptr<ColumnVector> &output) {
    if (input.column_count() !...
```

[↑ Back to docs](fixed_dimensional_encoding_impl_cpp_docs.md)

### `sign`

```
        u32 target_idx = rng.GenerateUniform(output_dim);
        float sign = rng.GenerateBernoulli() ? 1.0f : -1.0f;
        projection_map_.emplace...
```

[↑ Back to docs](fixed_dimensional_encoding_impl_cpp_docs.md)

### `simple`

```

        // Create FDE configuration for simple dimensionality reduction
        FixedDimensionalEncodingConfig config;
```

[↑ Back to docs](fixed_dimensional_encoding_impl_cpp_docs.md)

### `size`

```
HashPartitioner::HashPartitioner(i32 dimension, i32 num_bits, RandomGenerator &rng) : num_bits_(num_bits) {
    projection_vectors_.resize(num_bits);
...
```

[↑ Back to docs](fixed_dimensional_encoding_impl_cpp_docs.md)

### `size_t`

```

    size_t row_count = input.row_count();

```

[↑ Back to docs](fixed_dimensional_encoding_impl_cpp_docs.md)

### `sizeof`

```
            if (embedding_info->Type() == EmbeddingDataType::kElemFloat) {
                element_size = sizeof(float);
            } else if (embedd...
```

[↑ Back to docs](fixed_dimensional_encoding_impl_cpp_docs.md)

### `software`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](fixed_dimensional_encoding_impl_cpp_docs.md)

### `span`

```

std::vector<float> ApplyCountSketchToVector(std::span<const float> input_vector, u32 final_dimension, u32 seed) {
    RandomGenerator rng(seed);
```

[↑ Back to docs](fixed_dimensional_encoding_impl_cpp_docs.md)

### `specific`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](fixed_dimensional_encoding_impl_cpp_docs.md)

### `specified`

```

    // Apply final projection if specified
    if (config_.has_final_projection_dimension()) {
```

[↑ Back to docs](fixed_dimensional_encoding_impl_cpp_docs.md)

### `static_cast`

```
        float dot_product = 0.0f;
        for (i32 dim = 0; dim < static_cast<i32>(point.size()); ++dim) {
            dot_product += point[dim] * pro...
```

[↑ Back to docs](fixed_dimensional_encoding_impl_cpp_docs.md)

### `std`

```

import std.compat;

```

[↑ Back to docs](fixed_dimensional_encoding_impl_cpp_docs.md)

### `stored`

```

            // Get tensor data from the value - for tensor values, the data is stored as embedding data
            std::span<char> raw_data = tensor...
```

[↑ Back to docs](fixed_dimensional_encoding_impl_cpp_docs.md)

### `string`

```
void RegisterFDEFunction(NewCatalog *catalog_ptr) {
    std::string func_name = "FDE";

```

[↑ Back to docs](fixed_dimensional_encoding_impl_cpp_docs.md)

### `sub`

```
                // Nested array case: [[1.0, 2.0], [3.0, 4.0]]
                const std::vector<Value> &first_sub_array = array_elements[0].GetArray(...
```

[↑ Back to docs](fixed_dimensional_encoding_impl_cpp_docs.md)

### `sub_array`

```
                // Nested array case: [[1.0, 2.0], [3.0, 4.0]]
                const std::vector<Value> &first_sub_array = array_elements[0].GetArray(...
```

[↑ Back to docs](fixed_dimensional_encoding_impl_cpp_docs.md)

### `sub_array_size`

```
                const std::vector<Value> &first_sub_array = array_elements[0].GetArray();
                size_t sub_array_size = first_sub_array.size...
```

[↑ Back to docs](fixed_dimensional_encoding_impl_cpp_docs.md)

### `supported`

```
                UnrecoverableError(
                    fmt::format("FDE function: unsupported tensor data type: {}", EmbeddingInfo::EmbeddingDataType...
```

[↑ Back to docs](fixed_dimensional_encoding_impl_cpp_docs.md)

### `syntax`

```
        } else if (tensor_value.type().type() == LogicalType::kArray) {
            // Handle Array input (including SubArrayArray from [[0.0, -10.0],...
```

[↑ Back to docs](fixed_dimensional_encoding_impl_cpp_docs.md)


## T

### `Tensor`

```
// EncodingPipeline implementation
bool EncodingPipeline::ValidateInput(const Tensor &tensor) const {
    if (tensor.GetTotalSize() % config_.dimensio...
```

[↑ Back to docs](fixed_dimensional_encoding_impl_cpp_docs.md)

### `ToString`

```
                UnrecoverableError(
                    fmt::format("FDE function: unsupported tensor data type: {}", EmbeddingInfo::EmbeddingDataType...
```

[↑ Back to docs](fixed_dimensional_encoding_impl_cpp_docs.md)

### `Type`

```
    // Setup projection
    i32 proj_dim = (config_.projection_type == FixedDimensionalEncodingConfig::ProjectionType::DEFAULT_IDENTITY) ? config_.dim...
```

[↑ Back to docs](fixed_dimensional_encoding_impl_cpp_docs.md)

### `target`

```

u32 HashPartitioner::ComputeDistance(const std::vector<float> &point, u32 target_partition) const {
    u32 actual_partition = ComputePartition(point...
```

[↑ Back to docs](fixed_dimensional_encoding_impl_cpp_docs.md)

### `target_dimension`

```
        Value dimension_value = input.GetValue(1, row_idx);
        BigIntT target_dimension = dimension_value.GetValue<BigIntT>();

```

[↑ Back to docs](fixed_dimensional_encoding_impl_cpp_docs.md)

### `target_embedding_info`

```
        // Create embedding value with the actual target dimension
        auto target_embedding_info = EmbeddingInfo::Make(EmbeddingDataType::kElemFl...
```

[↑ Back to docs](fixed_dimensional_encoding_impl_cpp_docs.md)

### `target_idx`

```
    for (i32 i = 0; i < input_dim; ++i) {
        u32 target_idx = rng.GenerateUniform(output_dim);
        float sign = rng.GenerateBernoulli() ? 1.0...
```

[↑ Back to docs](fixed_dimensional_encoding_impl_cpp_docs.md)

### `target_partition`

```

u32 HashPartitioner::ComputeDistance(const std::vector<float> &point, u32 target_partition) const {
    u32 actual_partition = ComputePartition(point...
```

[↑ Back to docs](fixed_dimensional_encoding_impl_cpp_docs.md)

### `tensor`

```
// EncodingPipeline implementation
bool EncodingPipeline::ValidateInput(const Tensor &tensor) const {
    if (tensor.GetTotalSize() % config_.dimensio...
```

[↑ Back to docs](fixed_dimensional_encoding_impl_cpp_docs.md)

### `tensor_data`

```
// Public API functions
std::optional<std::vector<float>> GenerateFixedDimensionalEncoding(const std::vector<float> &tensor_data,
                    ...
```

[↑ Back to docs](fixed_dimensional_encoding_impl_cpp_docs.md)

### `tensor_embedding_info`

```
        // Register one representative function per data type - the matching logic will handle any dimension
        auto tensor_embedding_info = Embe...
```

[↑ Back to docs](fixed_dimensional_encoding_impl_cpp_docs.md)

### `tensor_type`

```
        auto tensor_embedding_info = EmbeddingInfo::Make(data_type, 1); // Use dimension 1 as representative
        auto tensor_type = DataType(Logic...
```

[↑ Back to docs](fixed_dimensional_encoding_impl_cpp_docs.md)

### `tensor_value`

```
        // Get the tensor data
        Value tensor_value = input.GetValue(0, row_idx);

```

[↑ Back to docs](fixed_dimensional_encoding_impl_cpp_docs.md)

### `testing`

```

// Legacy compatibility functions for testing
namespace internal {
```

[↑ Back to docs](fixed_dimensional_encoding_impl_cpp_docs.md)

### `that`

```

    // Use a generic output type that will be resolved at runtime
    // We'll register with dimension 1 as a placeholder - the actual dimension will...
```

[↑ Back to docs](fixed_dimensional_encoding_impl_cpp_docs.md)

### `the`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](fixed_dimensional_encoding_impl_cpp_docs.md)

### `this`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](fixed_dimensional_encoding_impl_cpp_docs.md)

### `too`

```
        if (tensor_data.size() > 100000) {
            UnrecoverableError(fmt::format("FDE function: input dimension {} is too large (max 100000)", te...
```

[↑ Back to docs](fixed_dimensional_encoding_impl_cpp_docs.md)

### `total`

```

            // Calculate total elements based on raw data size and element size
            size_t element_size = 0;
```

[↑ Back to docs](fixed_dimensional_encoding_impl_cpp_docs.md)

### `total_elements`

```

            size_t total_elements = raw_data.size() / element_size;
            tensor_data.reserve(total_elements);
```

[↑ Back to docs](fixed_dimensional_encoding_impl_cpp_docs.md)

### `transformation`

```
        }
        // Apply Gray code transformation
        if (bit > 0) {
```

[↑ Back to docs](fixed_dimensional_encoding_impl_cpp_docs.md)

### `true`

```
        return false;
    return true;
}
```

[↑ Back to docs](fixed_dimensional_encoding_impl_cpp_docs.md)

### `type`

```
import array_info;
import logical_type;
import internal_types;
```

[↑ Back to docs](fixed_dimensional_encoding_impl_cpp_docs.md)

### `type_info`

```
        if (tensor_value.type().type() == LogicalType::kTensor || tensor_value.type().type() == LogicalType::kEmbedding) {
            const auto *emb...
```

[↑ Back to docs](fixed_dimensional_encoding_impl_cpp_docs.md)

### `types`

```
import logical_type;
import internal_types;
import data_type;
```

[↑ Back to docs](fixed_dimensional_encoding_impl_cpp_docs.md)


## U

### `Unless`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](fixed_dimensional_encoding_impl_cpp_docs.md)

### `UnrecoverableError`

```
    if (input.column_count() != 2) {
        UnrecoverableError(fmt::format("FDE function: input column count is {}, expected 2.", input.column_count(...
```

[↑ Back to docs](fixed_dimensional_encoding_impl_cpp_docs.md)

### `Use`

```
u32 SimHashPartitionIndex(const std::vector<float> &input_vector) {
    RandomGenerator rng(1); // Use default seed
    HashPartitioner partitioner(in...
```

[↑ Back to docs](fixed_dimensional_encoding_impl_cpp_docs.md)

### `u32`

```

u32 RandomGenerator::GenerateUniform(u32 max_val) {
    std::uniform_int_distribution<u32> dist(0, max_val - 1);
```

[↑ Back to docs](fixed_dimensional_encoding_impl_cpp_docs.md)

### `under`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](fixed_dimensional_encoding_impl_cpp_docs.md)

### `uniform_int_distribution`

```
u32 RandomGenerator::GenerateUniform(u32 max_val) {
    std::uniform_int_distribution<u32> dist(0, max_val - 1);
    return dist(engine_);
```

[↑ Back to docs](fixed_dimensional_encoding_impl_cpp_docs.md)

### `unsupported`

```
                UnrecoverableError(
                    fmt::format("FDE function: unsupported tensor data type: {}", EmbeddingInfo::EmbeddingDataType...
```

[↑ Back to docs](fixed_dimensional_encoding_impl_cpp_docs.md)

### `use`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](fixed_dimensional_encoding_impl_cpp_docs.md)

### `use_averaging`

```
// EncodingAccumulator implementation
EncodingAccumulator::EncodingAccumulator(i32 size, bool use_averaging) : accumulator_(size, 0.0f), counts_(size,...
```

[↑ Back to docs](fixed_dimensional_encoding_impl_cpp_docs.md)

### `use_averaging_`

```
// EncodingAccumulator implementation
EncodingAccumulator::EncodingAccumulator(i32 size, bool use_averaging) : accumulator_(size, 0.0f), counts_(size,...
```

[↑ Back to docs](fixed_dimensional_encoding_impl_cpp_docs.md)


## V

### `Validate`

```
// EncodingPipeline implementation
bool EncodingPipeline::ValidateInput(const Tensor &tensor) const {
    if (tensor.GetTotalSize() % config_.dimensio...
```

[↑ Back to docs](fixed_dimensional_encoding_impl_cpp_docs.md)

### `ValidateInput`

```
// EncodingPipeline implementation
bool EncodingPipeline::ValidateInput(const Tensor &tensor) const {
    if (tensor.GetTotalSize() % config_.dimensio...
```

[↑ Back to docs](fixed_dimensional_encoding_impl_cpp_docs.md)

### `Value`

```
        // Get the dimension parameter
        Value dimension_value = input.GetValue(1, row_idx);
        BigIntT target_dimension = dimension_value....
```

[↑ Back to docs](fixed_dimensional_encoding_impl_cpp_docs.md)

### `Version`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](fixed_dimensional_encoding_impl_cpp_docs.md)

### `val`

```
import :data_block;
import :value;

```

[↑ Back to docs](fixed_dimensional_encoding_impl_cpp_docs.md)

### `validation`

```

    // Special validation for query encoding
    if (config_.encoding_type == FixedDimensionalEncodingConfig::EncodingType::DEFAULT_SUM && config_.fi...
```

[↑ Back to docs](fixed_dimensional_encoding_impl_cpp_docs.md)

### `value`

```
import :data_block;
import :value;

```

[↑ Back to docs](fixed_dimensional_encoding_impl_cpp_docs.md)

### `values`

```

void EncodingAccumulator::AddToPartition(i32 partition_start, const std::vector<float> &values) {
    for (i32 i = 0; i < static_cast<i32>(values.siz...
```

[↑ Back to docs](fixed_dimensional_encoding_impl_cpp_docs.md)

### `vector`

```
import :function;
import :column_vector;
import :data_block;
```

[↑ Back to docs](fixed_dimensional_encoding_impl_cpp_docs.md)

### `void`

```

void EncodingAccumulator::AddToPartition(i32 partition_start, const std::vector<float> &values) {
    for (i32 i = 0; i < static_cast<i32>(values.siz...
```

[↑ Back to docs](fixed_dimensional_encoding_impl_cpp_docs.md)


## W

### `WARRANTIES`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](fixed_dimensional_encoding_impl_cpp_docs.md)

### `WITHOUT`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](fixed_dimensional_encoding_impl_cpp_docs.md)

### `will`

```

    // Use a generic output type that will be resolved at runtime
    // We'll register with dimension 1 as a placeholder - the actual dimension will...
```

[↑ Back to docs](fixed_dimensional_encoding_impl_cpp_docs.md)

### `with`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](fixed_dimensional_encoding_impl_cpp_docs.md)

### `writing`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](fixed_dimensional_encoding_impl_cpp_docs.md)

### `www`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](fixed_dimensional_encoding_impl_cpp_docs.md)


## Y

### `You`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](fixed_dimensional_encoding_impl_cpp_docs.md)

### `you`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](fixed_dimensional_encoding_impl_cpp_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
