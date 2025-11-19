# Keywords Index: fixed_dimensional_encoding.cppm

**Source:** `src/function/scalar/fixed_dimensional_encoding.cppm`
**Total Keywords:** 273

---


## A

### `AMS_SKETCH`

```
    // The ProjectionType sets how the original embeddings are projected
    enum class ProjectionType { DEFAULT_IDENTITY = 0, AMS_SKETCH = 1 };
    P...
```

[↑ Back to docs](fixed_dimensional_encoding_cppm_docs.md)

### `ANY`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](fixed_dimensional_encoding_cppm_docs.md)

### `API`

```

// Public API functions
export std::optional<std::vector<float>> GenerateFixedDimensionalEncoding(const std::vector<float> &tensor_data,
```

[↑ Back to docs](fixed_dimensional_encoding_cppm_docs.md)

### `AVERAGE`

```
    // How embeddings are added to the FDE
    enum class EncodingType { DEFAULT_SUM = 0, AVERAGE = 1 };
    EncodingType encoding_type = EncodingType...
```

[↑ Back to docs](fixed_dimensional_encoding_cppm_docs.md)

### `AddToPartition`

```
    EncodingAccumulator(i32 size, bool use_averaging);
    void AddToPartition(i32 partition_start, const std::vector<float> &values);
    void FillEm...
```

[↑ Back to docs](fixed_dimensional_encoding_cppm_docs.md)

### `All`

```
// Copyright(C) 2025 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](fixed_dimensional_encoding_cppm_docs.md)

### `Apache`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](fixed_dimensional_encoding_cppm_docs.md)

### `ApplyCountSketchToVector`

```
u32 DistanceToSimHashPartition(const std::vector<float> &input_vector, u32 index);
std::vector<float> ApplyCountSketchToVector(std::span<const float> ...
```

[↑ Back to docs](fixed_dimensional_encoding_cppm_docs.md)

### `abs`

```
// FDE approximates the similarity between the original query Tensor and document Tensor.
// See https://arxiv.org/abs/2405.19504 for further details....
```

[↑ Back to docs](fixed_dimensional_encoding_cppm_docs.md)

### `accumulator`

```

// Encoding accumulator for different aggregation strategies
export class EncodingAccumulator {
```

[↑ Back to docs](fixed_dimensional_encoding_cppm_docs.md)

### `accumulator_`

```
private:
    std::vector<float> accumulator_;
    std::vector<i32> counts_;
```

[↑ Back to docs](fixed_dimensional_encoding_cppm_docs.md)

### `added`

```

    // How embeddings are added to the FDE
    enum class EncodingType { DEFAULT_SUM = 0, AVERAGE = 1 };
```

[↑ Back to docs](fixed_dimensional_encoding_cppm_docs.md)

### `aggregation`

```

// Encoding accumulator for different aggregation strategies
export class EncodingAccumulator {
```

[↑ Back to docs](fixed_dimensional_encoding_cppm_docs.md)

### `agreed`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](fixed_dimensional_encoding_cppm_docs.md)

### `and`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](fixed_dimensional_encoding_cppm_docs.md)

### `apache`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](fixed_dimensional_encoding_cppm_docs.md)

### `applicable`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](fixed_dimensional_encoding_cppm_docs.md)

### `approximates`

```
// and output a single vector (the FDE), such that the dot product between a query FDE and a document
// FDE approximates the similarity between the o...
```

[↑ Back to docs](fixed_dimensional_encoding_cppm_docs.md)

### `are`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](fixed_dimensional_encoding_cppm_docs.md)

### `arxiv`

```
// FDE approximates the similarity between the original query Tensor and document Tensor.
// See https://arxiv.org/abs/2405.19504 for further details....
```

[↑ Back to docs](fixed_dimensional_encoding_cppm_docs.md)


## B

### `BASIS`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](fixed_dimensional_encoding_cppm_docs.md)

### `based`

```

// Hash-based partitioning system
export class HashPartitioner {
```

[↑ Back to docs](fixed_dimensional_encoding_cppm_docs.md)

### `bernoulli_dist_`

```
    std::normal_distribution<float> gaussian_dist_;
    std::bernoulli_distribution bernoulli_dist_;

```

[↑ Back to docs](fixed_dimensional_encoding_cppm_docs.md)

### `bernoulli_distribution`

```
    std::normal_distribution<float> gaussian_dist_;
    std::bernoulli_distribution bernoulli_dist_;

```

[↑ Back to docs](fixed_dimensional_encoding_cppm_docs.md)

### `between`

```
// Fixed Dimensional Encoding , "Fixed Dimensional Encoding" , this function take a tensor as input
// and output a single vector (the FDE), such that...
```

[↑ Back to docs](fixed_dimensional_encoding_cppm_docs.md)

### `bool`

```
    // If true, fill empty partitions with nearest point coordinates
    bool fill_empty_partitions = false;

```

[↑ Back to docs](fixed_dimensional_encoding_cppm_docs.md)

### `buffer_`

```
private:
    std::vector<float> buffer_;
    i32 point_count_;
```

[↑ Back to docs](fixed_dimensional_encoding_cppm_docs.md)


## C

### `CONDITIONS`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](fixed_dimensional_encoding_cppm_docs.md)

### `ColumnVector`

```
export void RegisterFDEFunction(NewCatalog *catalog_ptr);
export void FDEFunction(const DataBlock &input, std::shared_ptr<ColumnVector> &output);

```

[↑ Back to docs](fixed_dimensional_encoding_cppm_docs.md)

### `ComputeDistance`

```
    u32 ComputePartition(const std::vector<float> &point) const;
    u32 ComputeDistance(const std::vector<float> &point, u32 target_partition) const;...
```

[↑ Back to docs](fixed_dimensional_encoding_cppm_docs.md)

### `ComputePartition`

```
    HashPartitioner(i32 dimension, i32 num_bits, RandomGenerator &rng);
    u32 ComputePartition(const std::vector<float> &point) const;
    u32 Compu...
```

[↑ Back to docs](fixed_dimensional_encoding_cppm_docs.md)

### `Copyright`

```
// Copyright(C) 2025 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](fixed_dimensional_encoding_cppm_docs.md)

### `Count`

```

    // Final projection dimension using Count-Sketch
    std::optional<i32> final_projection_dimension = std::nullopt;
```

[↑ Back to docs](fixed_dimensional_encoding_cppm_docs.md)

### `catalog_ptr`

```
// SQL Function API
export void RegisterFDEFunction(NewCatalog *catalog_ptr);
export void FDEFunction(const DataBlock &input, std::shared_ptr<ColumnVe...
```

[↑ Back to docs](fixed_dimensional_encoding_cppm_docs.md)

### `class`

```
    // How embeddings are added to the FDE
    enum class EncodingType { DEFAULT_SUM = 0, AVERAGE = 1 };
    EncodingType encoding_type = EncodingType...
```

[↑ Back to docs](fixed_dimensional_encoding_cppm_docs.md)

### `column_vector`

```
import :data_block;
import :column_vector;

```

[↑ Back to docs](fixed_dimensional_encoding_cppm_docs.md)

### `compatibility`

```

// Legacy compatibility functions for testing
export namespace internal {
```

[↑ Back to docs](fixed_dimensional_encoding_cppm_docs.md)

### `compliance`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](fixed_dimensional_encoding_cppm_docs.md)

### `config`

```
private:
    const FixedDimensionalEncodingConfig &config_;

```

[↑ Back to docs](fixed_dimensional_encoding_cppm_docs.md)

### `config_`

```
private:
    const FixedDimensionalEncodingConfig &config_;

```

[↑ Back to docs](fixed_dimensional_encoding_cppm_docs.md)

### `const`

```

    bool has_final_projection_dimension() const { return final_projection_dimension.has_value(); }
};
```

[↑ Back to docs](fixed_dimensional_encoding_cppm_docs.md)

### `coordinates`

```

    // If true, fill empty partitions with nearest point coordinates
    bool fill_empty_partitions = false;
```

[↑ Back to docs](fixed_dimensional_encoding_cppm_docs.md)

### `copy`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](fixed_dimensional_encoding_cppm_docs.md)

### `counts_`

```
    std::vector<float> accumulator_;
    std::vector<i32> counts_;
    bool use_averaging_;
```

[↑ Back to docs](fixed_dimensional_encoding_cppm_docs.md)


## D

### `DEFAULT_IDENTITY`

```
    // The ProjectionType sets how the original embeddings are projected
    enum class ProjectionType { DEFAULT_IDENTITY = 0, AMS_SKETCH = 1 };
    P...
```

[↑ Back to docs](fixed_dimensional_encoding_cppm_docs.md)

### `DEFAULT_SUM`

```
    // How embeddings are added to the FDE
    enum class EncodingType { DEFAULT_SUM = 0, AVERAGE = 1 };
    EncodingType encoding_type = EncodingType...
```

[↑ Back to docs](fixed_dimensional_encoding_cppm_docs.md)

### `DataBlock`

```
export void RegisterFDEFunction(NewCatalog *catalog_ptr);
export void FDEFunction(const DataBlock &input, std::shared_ptr<ColumnVector> &output);

```

[↑ Back to docs](fixed_dimensional_encoding_cppm_docs.md)

### `Dimension`

```

// Fixed Dimensional Encoding , "Fixed Dimensional Encoding" , this function take a tensor as input
// and output a single vector (the FDE), such tha...
```

[↑ Back to docs](fixed_dimensional_encoding_cppm_docs.md)

### `Dimensional`

```

// Fixed Dimensional Encoding , "Fixed Dimensional Encoding" , this function take a tensor as input
// and output a single vector (the FDE), such tha...
```

[↑ Back to docs](fixed_dimensional_encoding_cppm_docs.md)

### `Dimensionality`

```

// Dimensionality reduction through sparse random projections
export class SparseProjector {
```

[↑ Back to docs](fixed_dimensional_encoding_cppm_docs.md)

### `DistanceToSimHashPartition`

```
u32 SimHashPartitionIndex(const std::vector<float> &input_vector);
u32 DistanceToSimHashPartition(const std::vector<float> &input_vector, u32 index);
...
```

[↑ Back to docs](fixed_dimensional_encoding_cppm_docs.md)

### `data`

```
import :new_catalog;
import :data_block;
import :column_vector;
```

[↑ Back to docs](fixed_dimensional_encoding_cppm_docs.md)

### `data_block`

```
import :new_catalog;
import :data_block;
import :column_vector;
```

[↑ Back to docs](fixed_dimensional_encoding_cppm_docs.md)

### `details`

```
// FDE approximates the similarity between the original query Tensor and document Tensor.
// See https://arxiv.org/abs/2405.19504 for further details....
```

[↑ Back to docs](fixed_dimensional_encoding_cppm_docs.md)

### `different`

```

// Encoding accumulator for different aggregation strategies
export class EncodingAccumulator {
```

[↑ Back to docs](fixed_dimensional_encoding_cppm_docs.md)

### `dimension`

```

export module infinity_core:fixed_dimensional_encoding;

```

[↑ Back to docs](fixed_dimensional_encoding_cppm_docs.md)

### `dimension_`

```
    i32 point_count_;
    i32 dimension_;

```

[↑ Back to docs](fixed_dimensional_encoding_cppm_docs.md)

### `dimensional`

```

export module infinity_core:fixed_dimensional_encoding;

```

[↑ Back to docs](fixed_dimensional_encoding_cppm_docs.md)

### `distributed`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](fixed_dimensional_encoding_cppm_docs.md)

### `document`

```
// Fixed Dimensional Encoding , "Fixed Dimensional Encoding" , this function take a tensor as input
// and output a single vector (the FDE), such that...
```

[↑ Back to docs](fixed_dimensional_encoding_cppm_docs.md)

### `dot`

```
// Fixed Dimensional Encoding , "Fixed Dimensional Encoding" , this function take a tensor as input
// and output a single vector (the FDE), such that...
```

[↑ Back to docs](fixed_dimensional_encoding_cppm_docs.md)


## E

### `Encoding`

```

// Fixed Dimensional Encoding , "Fixed Dimensional Encoding" , this function take a tensor as input
// and output a single vector (the FDE), such tha...
```

[↑ Back to docs](fixed_dimensional_encoding_cppm_docs.md)

### `EncodingAccumulator`

```
// Encoding accumulator for different aggregation strategies
export class EncodingAccumulator {
private:
```

[↑ Back to docs](fixed_dimensional_encoding_cppm_docs.md)

### `EncodingPipeline`

```
// Main encoding pipeline orchestrator
export class EncodingPipeline {
private:
```

[↑ Back to docs](fixed_dimensional_encoding_cppm_docs.md)

### `EncodingType`

```
    // How embeddings are added to the FDE
    enum class EncodingType { DEFAULT_SUM = 0, AVERAGE = 1 };
    EncodingType encoding_type = EncodingType...
```

[↑ Back to docs](fixed_dimensional_encoding_cppm_docs.md)

### `Execute`

```
    explicit EncodingPipeline(const FixedDimensionalEncodingConfig &config) : config_(config) {}
    std::optional<std::vector<float>> Execute(const T...
```

[↑ Back to docs](fixed_dimensional_encoding_cppm_docs.md)

### `each`

```

    // Number of SimHash projections used to partition space in each repetition
    i32 num_simhash_projections = 0;
```

[↑ Back to docs](fixed_dimensional_encoding_cppm_docs.md)

### `either`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](fixed_dimensional_encoding_cppm_docs.md)

### `embeddings`

```
export struct FixedDimensionalEncodingConfig {
    // Dimension of the input embeddings
    i32 dimension = 0;
```

[↑ Back to docs](fixed_dimensional_encoding_cppm_docs.md)

### `empty`

```

    // If true, fill empty partitions with nearest point coordinates
    bool fill_empty_partitions = false;
```

[↑ Back to docs](fixed_dimensional_encoding_cppm_docs.md)

### `encoding`

```

export module infinity_core:fixed_dimensional_encoding;

```

[↑ Back to docs](fixed_dimensional_encoding_cppm_docs.md)

### `encoding_type`

```
    enum class EncodingType { DEFAULT_SUM = 0, AVERAGE = 1 };
    EncodingType encoding_type = EncodingType::DEFAULT_SUM;

```

[↑ Back to docs](fixed_dimensional_encoding_cppm_docs.md)

### `engine_`

```
private:
    std::mt19937 engine_;
    std::normal_distribution<float> gaussian_dist_;
```

[↑ Back to docs](fixed_dimensional_encoding_cppm_docs.md)

### `enum`

```
    // How embeddings are added to the FDE
    enum class EncodingType { DEFAULT_SUM = 0, AVERAGE = 1 };
    EncodingType encoding_type = EncodingType...
```

[↑ Back to docs](fixed_dimensional_encoding_cppm_docs.md)

### `except`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](fixed_dimensional_encoding_cppm_docs.md)

### `explicit`

```
public:
    explicit RandomGenerator(u32 seed) : engine_(seed), gaussian_dist_(0.0f, 1.0f), bernoulli_dist_(0.5) {}

```

[↑ Back to docs](fixed_dimensional_encoding_cppm_docs.md)

### `export`

```

export module infinity_core:fixed_dimensional_encoding;

```

[↑ Back to docs](fixed_dimensional_encoding_cppm_docs.md)

### `express`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](fixed_dimensional_encoding_cppm_docs.md)


## F

### `FDE`

```
// Fixed Dimensional Encoding , "Fixed Dimensional Encoding" , this function take a tensor as input
// and output a single vector (the FDE), such that...
```

[↑ Back to docs](fixed_dimensional_encoding_cppm_docs.md)

### `FDEFunction`

```
// SQL Function API
export void RegisterFDEFunction(NewCatalog *catalog_ptr);
export void FDEFunction(const DataBlock &input, std::shared_ptr<ColumnVe...
```

[↑ Back to docs](fixed_dimensional_encoding_cppm_docs.md)

### `FillEmptyPartition`

```
    void AddToPartition(i32 partition_start, const std::vector<float> &values);
    void FillEmptyPartition(i32 partition_start, const std::vector<flo...
```

[↑ Back to docs](fixed_dimensional_encoding_cppm_docs.md)

### `Final`

```

    // Final projection dimension using Count-Sketch
    std::optional<i32> final_projection_dimension = std::nullopt;
```

[↑ Back to docs](fixed_dimensional_encoding_cppm_docs.md)

### `Finalize`

```
    void FillEmptyPartition(i32 partition_start, const std::vector<float> &values);
    std::vector<float> Finalize() const;
};
```

[↑ Back to docs](fixed_dimensional_encoding_cppm_docs.md)

### `Fixed`

```

// Fixed Dimensional Encoding , "Fixed Dimensional Encoding" , this function take a tensor as input
// and output a single vector (the FDE), such tha...
```

[↑ Back to docs](fixed_dimensional_encoding_cppm_docs.md)

### `FixedDimensionalEncodingConfig`

```

export struct FixedDimensionalEncodingConfig {
    // Dimension of the input embeddings
```

[↑ Back to docs](fixed_dimensional_encoding_cppm_docs.md)

### `Function`

```

// SQL Function API
export void RegisterFDEFunction(NewCatalog *catalog_ptr);
```

[↑ Back to docs](fixed_dimensional_encoding_cppm_docs.md)

### `false`

```
    // If true, fill empty partitions with nearest point coordinates
    bool fill_empty_partitions = false;

```

[↑ Back to docs](fixed_dimensional_encoding_cppm_docs.md)

### `file`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](fixed_dimensional_encoding_cppm_docs.md)

### `fill`

```

    // If true, fill empty partitions with nearest point coordinates
    bool fill_empty_partitions = false;
```

[↑ Back to docs](fixed_dimensional_encoding_cppm_docs.md)

### `fill_empty_partitions`

```
    // If true, fill empty partitions with nearest point coordinates
    bool fill_empty_partitions = false;

```

[↑ Back to docs](fixed_dimensional_encoding_cppm_docs.md)

### `final_dimension`

```
u32 DistanceToSimHashPartition(const std::vector<float> &input_vector, u32 index);
std::vector<float> ApplyCountSketchToVector(std::span<const float> ...
```

[↑ Back to docs](fixed_dimensional_encoding_cppm_docs.md)

### `final_projection_dimension`

```
    // Final projection dimension using Count-Sketch
    std::optional<i32> final_projection_dimension = std::nullopt;

```

[↑ Back to docs](fixed_dimensional_encoding_cppm_docs.md)

### `fixed_dimensional_encoding`

```

export module infinity_core:fixed_dimensional_encoding;

```

[↑ Back to docs](fixed_dimensional_encoding_cppm_docs.md)

### `float`

```
private:
    std::vector<float> buffer_;
    i32 point_count_;
```

[↑ Back to docs](fixed_dimensional_encoding_cppm_docs.md)

### `for`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](fixed_dimensional_encoding_cppm_docs.md)

### `function`

```

// Fixed Dimensional Encoding , "Fixed Dimensional Encoding" , this function take a tensor as input
// and output a single vector (the FDE), such tha...
```

[↑ Back to docs](fixed_dimensional_encoding_cppm_docs.md)

### `functions`

```

// Public API functions
export std::optional<std::vector<float>> GenerateFixedDimensionalEncoding(const std::vector<float> &tensor_data,
```

[↑ Back to docs](fixed_dimensional_encoding_cppm_docs.md)

### `further`

```
// FDE approximates the similarity between the original query Tensor and document Tensor.
// See https://arxiv.org/abs/2405.19504 for further details....
```

[↑ Back to docs](fixed_dimensional_encoding_cppm_docs.md)


## G

### `GenerateBernoulli`

```
    float GenerateGaussian();
    bool GenerateBernoulli();
    u32 GenerateUniform(u32 max_val);
```

[↑ Back to docs](fixed_dimensional_encoding_cppm_docs.md)

### `GenerateDocumentFixedDimensionalEncoding`

```

export std::optional<std::vector<float>> GenerateDocumentFixedDimensionalEncoding(const std::vector<float> &tensor_data,
                            ...
```

[↑ Back to docs](fixed_dimensional_encoding_cppm_docs.md)

### `GenerateFixedDimensionalEncoding`

```
// Public API functions
export std::optional<std::vector<float>> GenerateFixedDimensionalEncoding(const std::vector<float> &tensor_data,
             ...
```

[↑ Back to docs](fixed_dimensional_encoding_cppm_docs.md)

### `GenerateGaussian`

```

    float GenerateGaussian();
    bool GenerateBernoulli();
```

[↑ Back to docs](fixed_dimensional_encoding_cppm_docs.md)

### `GenerateQueryFixedDimensionalEncoding`

```

export std::optional<std::vector<float>> GenerateQueryFixedDimensionalEncoding(const std::vector<float> &tensor_data,
                               ...
```

[↑ Back to docs](fixed_dimensional_encoding_cppm_docs.md)

### `GenerateUniform`

```
    bool GenerateBernoulli();
    u32 GenerateUniform(u32 max_val);
};
```

[↑ Back to docs](fixed_dimensional_encoding_cppm_docs.md)

### `GetDimension`

```
    i32 GetPointCount() const { return point_count_; }
    i32 GetDimension() const { return dimension_; }

```

[↑ Back to docs](fixed_dimensional_encoding_cppm_docs.md)

### `GetPoint`

```

    i32 GetPointCount() const { return point_count_; }
    i32 GetDimension() const { return dimension_; }
```

[↑ Back to docs](fixed_dimensional_encoding_cppm_docs.md)

### `GetPointCount`

```

    i32 GetPointCount() const { return point_count_; }
    i32 GetDimension() const { return dimension_; }
```

[↑ Back to docs](fixed_dimensional_encoding_cppm_docs.md)

### `GetRawData`

```

    const float *GetRawData() const { return buffer_.data(); }
    size_t GetTotalSize() const { return buffer_.size(); }
```

[↑ Back to docs](fixed_dimensional_encoding_cppm_docs.md)

### `GetTotalSize`

```
    const float *GetRawData() const { return buffer_.data(); }
    size_t GetTotalSize() const { return buffer_.size(); }
};
```

[↑ Back to docs](fixed_dimensional_encoding_cppm_docs.md)

### `gaussian_dist_`

```
    std::mt19937 engine_;
    std::normal_distribution<float> gaussian_dist_;
    std::bernoulli_distribution bernoulli_dist_;
```

[↑ Back to docs](fixed_dimensional_encoding_cppm_docs.md)

### `generation`

```

    // Number of independent repetitions for FDE generation
    i32 num_repetitions = 1;
```

[↑ Back to docs](fixed_dimensional_encoding_cppm_docs.md)

### `generator`

```

// Random number generator wrapper for reproducible results
export class RandomGenerator {
```

[↑ Back to docs](fixed_dimensional_encoding_cppm_docs.md)

### `governing`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](fixed_dimensional_encoding_cppm_docs.md)


## H

### `Hash`

```

    // Number of SimHash projections used to partition space in each repetition
    i32 num_simhash_projections = 0;
```

[↑ Back to docs](fixed_dimensional_encoding_cppm_docs.md)

### `HashPartitioner`

```
// Hash-based partitioning system
export class HashPartitioner {
private:
```

[↑ Back to docs](fixed_dimensional_encoding_cppm_docs.md)

### `How`

```

    // How embeddings are added to the FDE
    enum class EncodingType { DEFAULT_SUM = 0, AVERAGE = 1 };
```

[↑ Back to docs](fixed_dimensional_encoding_cppm_docs.md)

### `has_final_projection_dimension`

```

    bool has_final_projection_dimension() const { return final_projection_dimension.has_value(); }
};
```

[↑ Back to docs](fixed_dimensional_encoding_cppm_docs.md)

### `has_value`

```

    bool has_final_projection_dimension() const { return final_projection_dimension.has_value(); }
};
```

[↑ Back to docs](fixed_dimensional_encoding_cppm_docs.md)

### `how`

```

    // The ProjectionType sets how the original embeddings are projected
    enum class ProjectionType { DEFAULT_IDENTITY = 0, AMS_SKETCH = 1 };
```

[↑ Back to docs](fixed_dimensional_encoding_cppm_docs.md)

### `https`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](fixed_dimensional_encoding_cppm_docs.md)


## I

### `Inc`

```
// Copyright(C) 2025 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](fixed_dimensional_encoding_cppm_docs.md)

### `InfiniFlow`

```
// Copyright(C) 2025 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](fixed_dimensional_encoding_cppm_docs.md)

### `i32`

```
    // Dimension of the input embeddings
    i32 dimension = 0;

```

[↑ Back to docs](fixed_dimensional_encoding_cppm_docs.md)

### `implied`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](fixed_dimensional_encoding_cppm_docs.md)

### `import`

```

import :new_catalog;
import :data_block;
```

[↑ Back to docs](fixed_dimensional_encoding_cppm_docs.md)

### `independent`

```

    // Number of independent repetitions for FDE generation
    i32 num_repetitions = 1;
```

[↑ Back to docs](fixed_dimensional_encoding_cppm_docs.md)

### `index`

```

    std::vector<float> GetPoint(i32 index) const {
        std::vector<float> point(dimension_);
```

[↑ Back to docs](fixed_dimensional_encoding_cppm_docs.md)

### `infinity`

```

export module infinity_core:fixed_dimensional_encoding;

```

[↑ Back to docs](fixed_dimensional_encoding_cppm_docs.md)

### `infinity_core`

```

export module infinity_core:fixed_dimensional_encoding;

```

[↑ Back to docs](fixed_dimensional_encoding_cppm_docs.md)

### `input`

```

// Fixed Dimensional Encoding , "Fixed Dimensional Encoding" , this function take a tensor as input
// and output a single vector (the FDE), such tha...
```

[↑ Back to docs](fixed_dimensional_encoding_cppm_docs.md)

### `input_dim`

```
    std::vector<std::pair<u32, float>> projection_map_;
    i32 input_dim_;
    i32 output_dim_;
```

[↑ Back to docs](fixed_dimensional_encoding_cppm_docs.md)

### `input_dim_`

```
    std::vector<std::pair<u32, float>> projection_map_;
    i32 input_dim_;
    i32 output_dim_;
```

[↑ Back to docs](fixed_dimensional_encoding_cppm_docs.md)

### `input_vector`

```
export namespace internal {
u32 SimHashPartitionIndex(const std::vector<float> &input_vector);
u32 DistanceToSimHashPartition(const std::vector<float>...
```

[↑ Back to docs](fixed_dimensional_encoding_cppm_docs.md)

### `internal`

```
// Legacy compatibility functions for testing
export namespace internal {
u32 SimHashPartitionIndex(const std::vector<float> &input_vector);
```

[↑ Back to docs](fixed_dimensional_encoding_cppm_docs.md)


## K

### `KIND`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](fixed_dimensional_encoding_cppm_docs.md)


## L

### `LICENSE`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](fixed_dimensional_encoding_cppm_docs.md)

### `Legacy`

```

// Legacy compatibility functions for testing
export namespace internal {
```

[↑ Back to docs](fixed_dimensional_encoding_cppm_docs.md)

### `License`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](fixed_dimensional_encoding_cppm_docs.md)

### `Licensed`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](fixed_dimensional_encoding_cppm_docs.md)

### `language`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](fixed_dimensional_encoding_cppm_docs.md)

### `law`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](fixed_dimensional_encoding_cppm_docs.md)

### `licenses`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](fixed_dimensional_encoding_cppm_docs.md)

### `limitations`

```
// See the License for the specific language governing permissions and
// limitations under the License.

```

[↑ Back to docs](fixed_dimensional_encoding_cppm_docs.md)


## M

### `Main`

```

// Main encoding pipeline orchestrator
export class EncodingPipeline {
```

[↑ Back to docs](fixed_dimensional_encoding_cppm_docs.md)

### `max_val`

```
    bool GenerateBernoulli();
    u32 GenerateUniform(u32 max_val);
};
```

[↑ Back to docs](fixed_dimensional_encoding_cppm_docs.md)

### `may`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](fixed_dimensional_encoding_cppm_docs.md)

### `module`

```

export module infinity_core:fixed_dimensional_encoding;

```

[↑ Back to docs](fixed_dimensional_encoding_cppm_docs.md)

### `mt19937`

```
private:
    std::mt19937 engine_;
    std::normal_distribution<float> gaussian_dist_;
```

[↑ Back to docs](fixed_dimensional_encoding_cppm_docs.md)

### `multi`

```

// Tensor representation for multi-dimensional data
export class Tensor {
```

[↑ Back to docs](fixed_dimensional_encoding_cppm_docs.md)


## N

### `NewCatalog`

```
// SQL Function API
export void RegisterFDEFunction(NewCatalog *catalog_ptr);
export void FDEFunction(const DataBlock &input, std::shared_ptr<ColumnVe...
```

[↑ Back to docs](fixed_dimensional_encoding_cppm_docs.md)

### `Number`

```

    // Number of independent repetitions for FDE generation
    i32 num_repetitions = 1;
```

[↑ Back to docs](fixed_dimensional_encoding_cppm_docs.md)

### `namespace`

```

namespace infinity {

```

[↑ Back to docs](fixed_dimensional_encoding_cppm_docs.md)

### `nearest`

```

    // If true, fill empty partitions with nearest point coordinates
    bool fill_empty_partitions = false;
```

[↑ Back to docs](fixed_dimensional_encoding_cppm_docs.md)

### `new_catalog`

```

import :new_catalog;
import :data_block;
```

[↑ Back to docs](fixed_dimensional_encoding_cppm_docs.md)

### `normal_distribution`

```
    std::mt19937 engine_;
    std::normal_distribution<float> gaussian_dist_;
    std::bernoulli_distribution bernoulli_dist_;
```

[↑ Back to docs](fixed_dimensional_encoding_cppm_docs.md)

### `not`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](fixed_dimensional_encoding_cppm_docs.md)

### `nullopt`

```
    // Final projection dimension using Count-Sketch
    std::optional<i32> final_projection_dimension = std::nullopt;

```

[↑ Back to docs](fixed_dimensional_encoding_cppm_docs.md)

### `num_bits`

```
    std::vector<std::vector<float>> projection_vectors_;
    i32 num_bits_;

```

[↑ Back to docs](fixed_dimensional_encoding_cppm_docs.md)

### `num_bits_`

```
    std::vector<std::vector<float>> projection_vectors_;
    i32 num_bits_;

```

[↑ Back to docs](fixed_dimensional_encoding_cppm_docs.md)

### `num_repetitions`

```
    // Number of independent repetitions for FDE generation
    i32 num_repetitions = 1;

```

[↑ Back to docs](fixed_dimensional_encoding_cppm_docs.md)

### `num_simhash_projections`

```
    // Number of SimHash projections used to partition space in each repetition
    i32 num_simhash_projections = 0;

```

[↑ Back to docs](fixed_dimensional_encoding_cppm_docs.md)

### `number`

```

// Random number generator wrapper for reproducible results
export class RandomGenerator {
```

[↑ Back to docs](fixed_dimensional_encoding_cppm_docs.md)


## O

### `obtain`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](fixed_dimensional_encoding_cppm_docs.md)

### `optional`

```
    // Final projection dimension using Count-Sketch
    std::optional<i32> final_projection_dimension = std::nullopt;

```

[↑ Back to docs](fixed_dimensional_encoding_cppm_docs.md)

### `orchestrator`

```

// Main encoding pipeline orchestrator
export class EncodingPipeline {
```

[↑ Back to docs](fixed_dimensional_encoding_cppm_docs.md)

### `org`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](fixed_dimensional_encoding_cppm_docs.md)

### `original`

```
// and output a single vector (the FDE), such that the dot product between a query FDE and a document
// FDE approximates the similarity between the o...
```

[↑ Back to docs](fixed_dimensional_encoding_cppm_docs.md)

### `output`

```
// Fixed Dimensional Encoding , "Fixed Dimensional Encoding" , this function take a tensor as input
// and output a single vector (the FDE), such that...
```

[↑ Back to docs](fixed_dimensional_encoding_cppm_docs.md)

### `output_dim`

```
    i32 input_dim_;
    i32 output_dim_;

```

[↑ Back to docs](fixed_dimensional_encoding_cppm_docs.md)

### `output_dim_`

```
    i32 input_dim_;
    i32 output_dim_;

```

[↑ Back to docs](fixed_dimensional_encoding_cppm_docs.md)


## P

### `ProcessSingleRepetition`

```
    bool ValidateInput(const Tensor &tensor) const;
    std::vector<float> ProcessSingleRepetition(const Tensor &tensor, i32 rep_index) const;

```

[↑ Back to docs](fixed_dimensional_encoding_cppm_docs.md)

### `Project`

```

    // The ProjectionType sets how the original embeddings are projected
    enum class ProjectionType { DEFAULT_IDENTITY = 0, AMS_SKETCH = 1 };
```

[↑ Back to docs](fixed_dimensional_encoding_cppm_docs.md)

### `ProjectionType`

```

    // The ProjectionType sets how the original embeddings are projected
    enum class ProjectionType { DEFAULT_IDENTITY = 0, AMS_SKETCH = 1 };
```

[↑ Back to docs](fixed_dimensional_encoding_cppm_docs.md)

### `Public`

```

// Public API functions
export std::optional<std::vector<float>> GenerateFixedDimensionalEncoding(const std::vector<float> &tensor_data,
```

[↑ Back to docs](fixed_dimensional_encoding_cppm_docs.md)

### `pair`

```
private:
    std::vector<std::pair<u32, float>> projection_map_;
    i32 input_dim_;
```

[↑ Back to docs](fixed_dimensional_encoding_cppm_docs.md)

### `partition`

```

    // Number of SimHash projections used to partition space in each repetition
    i32 num_simhash_projections = 0;
```

[↑ Back to docs](fixed_dimensional_encoding_cppm_docs.md)

### `partition_start`

```
    EncodingAccumulator(i32 size, bool use_averaging);
    void AddToPartition(i32 partition_start, const std::vector<float> &values);
    void FillEm...
```

[↑ Back to docs](fixed_dimensional_encoding_cppm_docs.md)

### `partitioning`

```

// Hash-based partitioning system
export class HashPartitioner {
```

[↑ Back to docs](fixed_dimensional_encoding_cppm_docs.md)

### `partitions`

```

    // If true, fill empty partitions with nearest point coordinates
    bool fill_empty_partitions = false;
```

[↑ Back to docs](fixed_dimensional_encoding_cppm_docs.md)

### `permissions`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](fixed_dimensional_encoding_cppm_docs.md)

### `pipeline`

```

// Main encoding pipeline orchestrator
export class EncodingPipeline {
```

[↑ Back to docs](fixed_dimensional_encoding_cppm_docs.md)

### `point`

```

    // Dimension to which points are reduced via random projections
    i32 projection_dimension = 0;
```

[↑ Back to docs](fixed_dimensional_encoding_cppm_docs.md)

### `point_count_`

```
    std::vector<float> buffer_;
    i32 point_count_;
    i32 dimension_;
```

[↑ Back to docs](fixed_dimensional_encoding_cppm_docs.md)

### `points`

```

    // Dimension to which points are reduced via random projections
    i32 projection_dimension = 0;
```

[↑ Back to docs](fixed_dimensional_encoding_cppm_docs.md)

### `private`

```
export class Tensor {
private:
    std::vector<float> buffer_;
```

[↑ Back to docs](fixed_dimensional_encoding_cppm_docs.md)

### `process`

```

    // Seed for the FDE generation process
    i32 seed = 1;
```

[↑ Back to docs](fixed_dimensional_encoding_cppm_docs.md)

### `product`

```
// Fixed Dimensional Encoding , "Fixed Dimensional Encoding" , this function take a tensor as input
// and output a single vector (the FDE), such that...
```

[↑ Back to docs](fixed_dimensional_encoding_cppm_docs.md)

### `projected`

```

    // The ProjectionType sets how the original embeddings are projected
    enum class ProjectionType { DEFAULT_IDENTITY = 0, AMS_SKETCH = 1 };
```

[↑ Back to docs](fixed_dimensional_encoding_cppm_docs.md)

### `projection`

```

    // Number of SimHash projections used to partition space in each repetition
    i32 num_simhash_projections = 0;
```

[↑ Back to docs](fixed_dimensional_encoding_cppm_docs.md)

### `projection_dimension`

```
    // Dimension to which points are reduced via random projections
    i32 projection_dimension = 0;

```

[↑ Back to docs](fixed_dimensional_encoding_cppm_docs.md)

### `projection_map_`

```
private:
    std::vector<std::pair<u32, float>> projection_map_;
    i32 input_dim_;
```

[↑ Back to docs](fixed_dimensional_encoding_cppm_docs.md)

### `projection_type`

```
    enum class ProjectionType { DEFAULT_IDENTITY = 0, AMS_SKETCH = 1 };
    ProjectionType projection_type = ProjectionType::DEFAULT_IDENTITY;

```

[↑ Back to docs](fixed_dimensional_encoding_cppm_docs.md)

### `projection_vectors_`

```
private:
    std::vector<std::vector<float>> projection_vectors_;
    i32 num_bits_;
```

[↑ Back to docs](fixed_dimensional_encoding_cppm_docs.md)

### `projections`

```

    // Number of SimHash projections used to partition space in each repetition
    i32 num_simhash_projections = 0;
```

[↑ Back to docs](fixed_dimensional_encoding_cppm_docs.md)

### `public`

```

public:
    Tensor(const std::vector<float> &data, i32 dimension) : buffer_(data), dimension_(dimension) {
```

[↑ Back to docs](fixed_dimensional_encoding_cppm_docs.md)


## Q

### `query`

```
// Fixed Dimensional Encoding , "Fixed Dimensional Encoding" , this function take a tensor as input
// and output a single vector (the FDE), such that...
```

[↑ Back to docs](fixed_dimensional_encoding_cppm_docs.md)


## R

### `Random`

```

// Random number generator wrapper for reproducible results
export class RandomGenerator {
```

[↑ Back to docs](fixed_dimensional_encoding_cppm_docs.md)

### `RandomGenerator`

```
// Random number generator wrapper for reproducible results
export class RandomGenerator {
private:
```

[↑ Back to docs](fixed_dimensional_encoding_cppm_docs.md)

### `RegisterFDEFunction`

```
// SQL Function API
export void RegisterFDEFunction(NewCatalog *catalog_ptr);
export void FDEFunction(const DataBlock &input, std::shared_ptr<ColumnVe...
```

[↑ Back to docs](fixed_dimensional_encoding_cppm_docs.md)

### `random`

```

    // Dimension to which points are reduced via random projections
    i32 projection_dimension = 0;
```

[↑ Back to docs](fixed_dimensional_encoding_cppm_docs.md)

### `reduced`

```

    // Dimension to which points are reduced via random projections
    i32 projection_dimension = 0;
```

[↑ Back to docs](fixed_dimensional_encoding_cppm_docs.md)

### `reduction`

```

// Dimensionality reduction through sparse random projections
export class SparseProjector {
```

[↑ Back to docs](fixed_dimensional_encoding_cppm_docs.md)

### `rep_index`

```
    bool ValidateInput(const Tensor &tensor) const;
    std::vector<float> ProcessSingleRepetition(const Tensor &tensor, i32 rep_index) const;

```

[↑ Back to docs](fixed_dimensional_encoding_cppm_docs.md)

### `repetition`

```

    // Number of independent repetitions for FDE generation
    i32 num_repetitions = 1;
```

[↑ Back to docs](fixed_dimensional_encoding_cppm_docs.md)

### `repetitions`

```

    // Number of independent repetitions for FDE generation
    i32 num_repetitions = 1;
```

[↑ Back to docs](fixed_dimensional_encoding_cppm_docs.md)

### `representation`

```

// Tensor representation for multi-dimensional data
export class Tensor {
```

[↑ Back to docs](fixed_dimensional_encoding_cppm_docs.md)

### `reproducible`

```

// Random number generator wrapper for reproducible results
export class RandomGenerator {
```

[↑ Back to docs](fixed_dimensional_encoding_cppm_docs.md)

### `required`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](fixed_dimensional_encoding_cppm_docs.md)

### `reserved`

```
// Copyright(C) 2025 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](fixed_dimensional_encoding_cppm_docs.md)

### `results`

```

// Random number generator wrapper for reproducible results
export class RandomGenerator {
```

[↑ Back to docs](fixed_dimensional_encoding_cppm_docs.md)

### `return`

```

    bool has_final_projection_dimension() const { return final_projection_dimension.has_value(); }
};
```

[↑ Back to docs](fixed_dimensional_encoding_cppm_docs.md)

### `rights`

```
// Copyright(C) 2025 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](fixed_dimensional_encoding_cppm_docs.md)

### `rng`

```
public:
    HashPartitioner(i32 dimension, i32 num_bits, RandomGenerator &rng);
    u32 ComputePartition(const std::vector<float> &point) const;
```

[↑ Back to docs](fixed_dimensional_encoding_cppm_docs.md)


## S

### `SQL`

```

// SQL Function API
export void RegisterFDEFunction(NewCatalog *catalog_ptr);
```

[↑ Back to docs](fixed_dimensional_encoding_cppm_docs.md)

### `See`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](fixed_dimensional_encoding_cppm_docs.md)

### `Seed`

```

    // Seed for the FDE generation process
    i32 seed = 1;
```

[↑ Back to docs](fixed_dimensional_encoding_cppm_docs.md)

### `SimHash`

```

    // Number of SimHash projections used to partition space in each repetition
    i32 num_simhash_projections = 0;
```

[↑ Back to docs](fixed_dimensional_encoding_cppm_docs.md)

### `SimHashPartitionIndex`

```
export namespace internal {
u32 SimHashPartitionIndex(const std::vector<float> &input_vector);
u32 DistanceToSimHashPartition(const std::vector<float>...
```

[↑ Back to docs](fixed_dimensional_encoding_cppm_docs.md)

### `Sketch`

```

    // Final projection dimension using Count-Sketch
    std::optional<i32> final_projection_dimension = std::nullopt;
```

[↑ Back to docs](fixed_dimensional_encoding_cppm_docs.md)

### `SparseProjector`

```
// Dimensionality reduction through sparse random projections
export class SparseProjector {
private:
```

[↑ Back to docs](fixed_dimensional_encoding_cppm_docs.md)

### `seed`

```
    // Seed for the FDE generation process
    i32 seed = 1;

```

[↑ Back to docs](fixed_dimensional_encoding_cppm_docs.md)

### `sets`

```

    // The ProjectionType sets how the original embeddings are projected
    enum class ProjectionType { DEFAULT_IDENTITY = 0, AMS_SKETCH = 1 };
```

[↑ Back to docs](fixed_dimensional_encoding_cppm_docs.md)

### `shared_ptr`

```
export void RegisterFDEFunction(NewCatalog *catalog_ptr);
export void FDEFunction(const DataBlock &input, std::shared_ptr<ColumnVector> &output);

```

[↑ Back to docs](fixed_dimensional_encoding_cppm_docs.md)

### `similarity`

```
// and output a single vector (the FDE), such that the dot product between a query FDE and a document
// FDE approximates the similarity between the o...
```

[↑ Back to docs](fixed_dimensional_encoding_cppm_docs.md)

### `single`

```
// Fixed Dimensional Encoding , "Fixed Dimensional Encoding" , this function take a tensor as input
// and output a single vector (the FDE), such that...
```

[↑ Back to docs](fixed_dimensional_encoding_cppm_docs.md)

### `size`

```
    Tensor(const std::vector<float> &data, i32 dimension) : buffer_(data), dimension_(dimension) {
        point_count_ = static_cast<i32>(data.size()...
```

[↑ Back to docs](fixed_dimensional_encoding_cppm_docs.md)

### `size_t`

```
    const float *GetRawData() const { return buffer_.data(); }
    size_t GetTotalSize() const { return buffer_.size(); }
};
```

[↑ Back to docs](fixed_dimensional_encoding_cppm_docs.md)

### `software`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](fixed_dimensional_encoding_cppm_docs.md)

### `space`

```

namespace infinity {

```

[↑ Back to docs](fixed_dimensional_encoding_cppm_docs.md)

### `span`

```
u32 DistanceToSimHashPartition(const std::vector<float> &input_vector, u32 index);
std::vector<float> ApplyCountSketchToVector(std::span<const float> ...
```

[↑ Back to docs](fixed_dimensional_encoding_cppm_docs.md)

### `sparse`

```

// Dimensionality reduction through sparse random projections
export class SparseProjector {
```

[↑ Back to docs](fixed_dimensional_encoding_cppm_docs.md)

### `specific`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](fixed_dimensional_encoding_cppm_docs.md)

### `static_cast`

```
    Tensor(const std::vector<float> &data, i32 dimension) : buffer_(data), dimension_(dimension) {
        point_count_ = static_cast<i32>(data.size()...
```

[↑ Back to docs](fixed_dimensional_encoding_cppm_docs.md)

### `std`

```

import std;

```

[↑ Back to docs](fixed_dimensional_encoding_cppm_docs.md)

### `strategies`

```

// Encoding accumulator for different aggregation strategies
export class EncodingAccumulator {
```

[↑ Back to docs](fixed_dimensional_encoding_cppm_docs.md)

### `struct`

```

export struct FixedDimensionalEncodingConfig {
    // Dimension of the input embeddings
```

[↑ Back to docs](fixed_dimensional_encoding_cppm_docs.md)

### `such`

```
// Fixed Dimensional Encoding , "Fixed Dimensional Encoding" , this function take a tensor as input
// and output a single vector (the FDE), such that...
```

[↑ Back to docs](fixed_dimensional_encoding_cppm_docs.md)

### `system`

```

// Hash-based partitioning system
export class HashPartitioner {
```

[↑ Back to docs](fixed_dimensional_encoding_cppm_docs.md)


## T

### `Tensor`

```
// and output a single vector (the FDE), such that the dot product between a query FDE and a document
// FDE approximates the similarity between the o...
```

[↑ Back to docs](fixed_dimensional_encoding_cppm_docs.md)

### `The`

```

    // The ProjectionType sets how the original embeddings are projected
    enum class ProjectionType { DEFAULT_IDENTITY = 0, AMS_SKETCH = 1 };
```

[↑ Back to docs](fixed_dimensional_encoding_cppm_docs.md)

### `take`

```

// Fixed Dimensional Encoding , "Fixed Dimensional Encoding" , this function take a tensor as input
// and output a single vector (the FDE), such tha...
```

[↑ Back to docs](fixed_dimensional_encoding_cppm_docs.md)

### `target_partition`

```
    u32 ComputePartition(const std::vector<float> &point) const;
    u32 ComputeDistance(const std::vector<float> &point, u32 target_partition) const;...
```

[↑ Back to docs](fixed_dimensional_encoding_cppm_docs.md)

### `tensor`

```

// Fixed Dimensional Encoding , "Fixed Dimensional Encoding" , this function take a tensor as input
// and output a single vector (the FDE), such tha...
```

[↑ Back to docs](fixed_dimensional_encoding_cppm_docs.md)

### `tensor_data`

```
// Public API functions
export std::optional<std::vector<float>> GenerateFixedDimensionalEncoding(const std::vector<float> &tensor_data,
             ...
```

[↑ Back to docs](fixed_dimensional_encoding_cppm_docs.md)

### `testing`

```

// Legacy compatibility functions for testing
export namespace internal {
```

[↑ Back to docs](fixed_dimensional_encoding_cppm_docs.md)

### `that`

```
// Fixed Dimensional Encoding , "Fixed Dimensional Encoding" , this function take a tensor as input
// and output a single vector (the FDE), such that...
```

[↑ Back to docs](fixed_dimensional_encoding_cppm_docs.md)

### `the`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](fixed_dimensional_encoding_cppm_docs.md)

### `this`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](fixed_dimensional_encoding_cppm_docs.md)

### `through`

```

// Dimensionality reduction through sparse random projections
export class SparseProjector {
```

[↑ Back to docs](fixed_dimensional_encoding_cppm_docs.md)

### `true`

```

    // If true, fill empty partitions with nearest point coordinates
    bool fill_empty_partitions = false;
```

[↑ Back to docs](fixed_dimensional_encoding_cppm_docs.md)


## U

### `Unless`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](fixed_dimensional_encoding_cppm_docs.md)

### `u32`

```
public:
    explicit RandomGenerator(u32 seed) : engine_(seed), gaussian_dist_(0.0f, 1.0f), bernoulli_dist_(0.5) {}

```

[↑ Back to docs](fixed_dimensional_encoding_cppm_docs.md)

### `under`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](fixed_dimensional_encoding_cppm_docs.md)

### `use`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](fixed_dimensional_encoding_cppm_docs.md)

### `use_averaging`

```
    std::vector<i32> counts_;
    bool use_averaging_;

```

[↑ Back to docs](fixed_dimensional_encoding_cppm_docs.md)

### `use_averaging_`

```
    std::vector<i32> counts_;
    bool use_averaging_;

```

[↑ Back to docs](fixed_dimensional_encoding_cppm_docs.md)

### `used`

```

    // Number of SimHash projections used to partition space in each repetition
    i32 num_simhash_projections = 0;
```

[↑ Back to docs](fixed_dimensional_encoding_cppm_docs.md)

### `using`

```

    // Final projection dimension using Count-Sketch
    std::optional<i32> final_projection_dimension = std::nullopt;
```

[↑ Back to docs](fixed_dimensional_encoding_cppm_docs.md)


## V

### `ValidateInput`

```

    bool ValidateInput(const Tensor &tensor) const;
    std::vector<float> ProcessSingleRepetition(const Tensor &tensor, i32 rep_index) const;
```

[↑ Back to docs](fixed_dimensional_encoding_cppm_docs.md)

### `Version`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](fixed_dimensional_encoding_cppm_docs.md)

### `values`

```
    EncodingAccumulator(i32 size, bool use_averaging);
    void AddToPartition(i32 partition_start, const std::vector<float> &values);
    void FillEm...
```

[↑ Back to docs](fixed_dimensional_encoding_cppm_docs.md)

### `vector`

```
import :data_block;
import :column_vector;

```

[↑ Back to docs](fixed_dimensional_encoding_cppm_docs.md)

### `via`

```

    // Dimension to which points are reduced via random projections
    i32 projection_dimension = 0;
```

[↑ Back to docs](fixed_dimensional_encoding_cppm_docs.md)

### `void`

```
    EncodingAccumulator(i32 size, bool use_averaging);
    void AddToPartition(i32 partition_start, const std::vector<float> &values);
    void FillEm...
```

[↑ Back to docs](fixed_dimensional_encoding_cppm_docs.md)


## W

### `WARRANTIES`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](fixed_dimensional_encoding_cppm_docs.md)

### `WITHOUT`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](fixed_dimensional_encoding_cppm_docs.md)

### `which`

```

    // Dimension to which points are reduced via random projections
    i32 projection_dimension = 0;
```

[↑ Back to docs](fixed_dimensional_encoding_cppm_docs.md)

### `with`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](fixed_dimensional_encoding_cppm_docs.md)

### `wrapper`

```

// Random number generator wrapper for reproducible results
export class RandomGenerator {
```

[↑ Back to docs](fixed_dimensional_encoding_cppm_docs.md)

### `writing`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](fixed_dimensional_encoding_cppm_docs.md)

### `www`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](fixed_dimensional_encoding_cppm_docs.md)


## Y

### `You`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](fixed_dimensional_encoding_cppm_docs.md)

### `you`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](fixed_dimensional_encoding_cppm_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
