# Keywords Index: index_ivf.cppm

**Source:** `src/storage/definition/index_ivf.cppm`
**Total Keywords:** 154

---


## A

### `ANY`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](index_ivf_cppm_docs.md)

### `All`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](index_ivf_cppm_docs.md)

### `Apache`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](index_ivf_cppm_docs.md)

### `agreed`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](index_ivf_cppm_docs.md)

### `always`

```

// always use float for centroids
export struct IndexIVFCentroidOption {
```

[↑ Back to docs](index_ivf_cppm_docs.md)

### `and`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](index_ivf_cppm_docs.md)

### `apache`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](index_ivf_cppm_docs.md)

### `applicable`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](index_ivf_cppm_docs.md)


## B

### `BASIS`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](index_ivf_cppm_docs.md)

### `BaseTableRef`

```

    void ValidateColumnDataType(const std::shared_ptr<BaseTableRef> &base_table_ref, const std::string &column_name);

```

[↑ Back to docs](index_ivf_cppm_docs.md)

### `BuildOtherParamsString`

```

    std::string BuildOtherParamsString() const override;

```

[↑ Back to docs](index_ivf_cppm_docs.md)

### `base_table_ref`

```
import :index_base;
import :base_table_ref;

```

[↑ Back to docs](index_ivf_cppm_docs.md)

### `bfloat16`

```
    // kPlain
    EmbeddingDataType plain_storage_data_type_ = EmbeddingDataType::kElemInvalid; // float32, float16, bfloat16, int8 or uint8
    // kS...
```

[↑ Back to docs](index_ivf_cppm_docs.md)

### `bool`

```
    u32 max_points_per_centroid_ = 256; // for training centroids
    bool operator==(const IndexIVFCentroidOption &other) const = default;
    std::s...
```

[↑ Back to docs](index_ivf_cppm_docs.md)


## C

### `CONDITIONS`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](index_ivf_cppm_docs.md)

### `Copyright`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](index_ivf_cppm_docs.md)

### `centroid`

```

// always use float for centroids
export struct IndexIVFCentroidOption {
```

[↑ Back to docs](index_ivf_cppm_docs.md)

### `centroid_num`

```
export struct IndexIVFCentroidOption {
    float centroids_num_ratio_ = 1.0f;  // centroid_num = ratio * sqrt(embedding_num)
    u32 min_points_per_ce...
```

[↑ Back to docs](index_ivf_cppm_docs.md)

### `centroid_option_`

```
    MetricType metric_ = MetricType::kInvalid;
    IndexIVFCentroidOption centroid_option_;
    IndexIVFStorageOption storage_option_;
```

[↑ Back to docs](index_ivf_cppm_docs.md)

### `centroids`

```

// always use float for centroids
export struct IndexIVFCentroidOption {
```

[↑ Back to docs](index_ivf_cppm_docs.md)

### `centroids_num_ratio_`

```
export struct IndexIVFCentroidOption {
    float centroids_num_ratio_ = 1.0f;  // centroid_num = ratio * sqrt(embedding_num)
    u32 min_points_per_ce...
```

[↑ Back to docs](index_ivf_cppm_docs.md)

### `char`

```

    void WriteAdv(char *&ptr) const override;

```

[↑ Back to docs](index_ivf_cppm_docs.md)

### `class`

```
export struct IndexIVFStorageOption {
    enum class Type : i8 {
        kPlain,               // for floating-point, i8, u8
```

[↑ Back to docs](index_ivf_cppm_docs.md)

### `column_name`

```
                                          const std::string &file_name,
                                          std::vector<std::string> column_name...
```

[↑ Back to docs](index_ivf_cppm_docs.md)

### `column_names`

```
                                          const std::string &file_name,
                                          std::vector<std::string> column_name...
```

[↑ Back to docs](index_ivf_cppm_docs.md)

### `compliance`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](index_ivf_cppm_docs.md)

### `const`

```
    u32 max_points_per_centroid_ = 256; // for training centroids
    bool operator==(const IndexIVFCentroidOption &other) const = default;
    std::s...
```

[↑ Back to docs](index_ivf_cppm_docs.md)

### `copy`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](index_ivf_cppm_docs.md)


## D

### `DeserializeIndexIVFOption`

```

    static IndexIVFOption DeserializeIndexIVFOption(std::string_view ivf_option_str);

```

[↑ Back to docs](index_ivf_cppm_docs.md)

### `default`

```
    u32 max_points_per_centroid_ = 256; // for training centroids
    bool operator==(const IndexIVFCentroidOption &other) const = default;
    std::s...
```

[↑ Back to docs](index_ivf_cppm_docs.md)

### `dimension`

```
        kPlain,               // for floating-point, i8, u8
        kScalarQuantization,  // for floating-point, quantization for every dimension
    ...
```

[↑ Back to docs](index_ivf_cppm_docs.md)

### `distributed`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](index_ivf_cppm_docs.md)

### `divisor`

```
    // kProductQuantization
    u32 product_quantization_subspace_num_ = 0;  // divisor of embedding dimension
    u32 product_quantization_subspace_b...
```

[↑ Back to docs](index_ivf_cppm_docs.md)


## E

### `EmbeddingDataType`

```
    // kPlain
    EmbeddingDataType plain_storage_data_type_ = EmbeddingDataType::kElemInvalid; // float32, float16, bfloat16, int8 or uint8
    // kS...
```

[↑ Back to docs](index_ivf_cppm_docs.md)

### `either`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](index_ivf_cppm_docs.md)

### `embedding`

```
export struct IndexIVFCentroidOption {
    float centroids_num_ratio_ = 1.0f;  // centroid_num = ratio * sqrt(embedding_num)
    u32 min_points_per_ce...
```

[↑ Back to docs](index_ivf_cppm_docs.md)

### `embedding_num`

```
export struct IndexIVFCentroidOption {
    float centroids_num_ratio_ = 1.0f;  // centroid_num = ratio * sqrt(embedding_num)
    u32 min_points_per_ce...
```

[↑ Back to docs](index_ivf_cppm_docs.md)

### `enum`

```
export struct IndexIVFStorageOption {
    enum class Type : i8 {
        kPlain,               // for floating-point, i8, u8
```

[↑ Back to docs](index_ivf_cppm_docs.md)

### `every`

```
        kPlain,               // for floating-point, i8, u8
        kScalarQuantization,  // for floating-point, quantization for every dimension
    ...
```

[↑ Back to docs](index_ivf_cppm_docs.md)

### `except`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](index_ivf_cppm_docs.md)

### `export`

```

export module infinity_core:index_ivf;

```

[↑ Back to docs](index_ivf_cppm_docs.md)

### `express`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](index_ivf_cppm_docs.md)


## F

### `file`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](index_ivf_cppm_docs.md)

### `file_name`

```
                                          std::shared_ptr<std::string> index_comment,
                                          const std::string &fil...
```

[↑ Back to docs](index_ivf_cppm_docs.md)

### `final`

```

export class IndexIVF final : public IndexBase {
public:
```

[↑ Back to docs](index_ivf_cppm_docs.md)

### `float`

```

// always use float for centroids
export struct IndexIVFCentroidOption {
```

[↑ Back to docs](index_ivf_cppm_docs.md)

### `float16`

```
    // kPlain
    EmbeddingDataType plain_storage_data_type_ = EmbeddingDataType::kElemInvalid; // float32, float16, bfloat16, int8 or uint8
    // kS...
```

[↑ Back to docs](index_ivf_cppm_docs.md)

### `float32`

```
    // kPlain
    EmbeddingDataType plain_storage_data_type_ = EmbeddingDataType::kElemInvalid; // float32, float16, bfloat16, int8 or uint8
    // kS...
```

[↑ Back to docs](index_ivf_cppm_docs.md)

### `floating`

```
    enum class Type : i8 {
        kPlain,               // for floating-point, i8, u8
        kScalarQuantization,  // for floating-point, quantizati...
```

[↑ Back to docs](index_ivf_cppm_docs.md)

### `for`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](index_ivf_cppm_docs.md)


## G

### `GetSizeInBytes`

```

    i32 GetSizeInBytes() const override;

```

[↑ Back to docs](index_ivf_cppm_docs.md)

### `governing`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](index_ivf_cppm_docs.md)


## H

### `https`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](index_ivf_cppm_docs.md)


## I

### `Inc`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](index_ivf_cppm_docs.md)

### `IndexBase`

```

export class IndexIVF final : public IndexBase {
public:
```

[↑ Back to docs](index_ivf_cppm_docs.md)

### `IndexIVF`

```
// always use float for centroids
export struct IndexIVFCentroidOption {
    float centroids_num_ratio_ = 1.0f;  // centroid_num = ratio * sqrt(embedd...
```

[↑ Back to docs](index_ivf_cppm_docs.md)

### `IndexIVFCentroidOption`

```
// always use float for centroids
export struct IndexIVFCentroidOption {
    float centroids_num_ratio_ = 1.0f;  // centroid_num = ratio * sqrt(embedd...
```

[↑ Back to docs](index_ivf_cppm_docs.md)

### `IndexIVFOption`

```

export struct IndexIVFOption {
    MetricType metric_ = MetricType::kInvalid;
```

[↑ Back to docs](index_ivf_cppm_docs.md)

### `IndexIVFStorageOption`

```

export struct IndexIVFStorageOption {
    enum class Type : i8 {
```

[↑ Back to docs](index_ivf_cppm_docs.md)

### `InfiniFlow`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](index_ivf_cppm_docs.md)

### `InitParameter`

```
                                          std::vector<std::string> column_names,
                                          const std::vector<InitParam...
```

[↑ Back to docs](index_ivf_cppm_docs.md)

### `i32`

```

    i32 GetSizeInBytes() const override;

```

[↑ Back to docs](index_ivf_cppm_docs.md)

### `implied`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](index_ivf_cppm_docs.md)

### `import`

```

import :index_base;
import :base_table_ref;
```

[↑ Back to docs](index_ivf_cppm_docs.md)

### `index_base`

```

import :index_base;
import :base_table_ref;
```

[↑ Back to docs](index_ivf_cppm_docs.md)

### `index_comment`

```
    static std::shared_ptr<IndexIVF> Make(std::shared_ptr<std::string> index_name,
                                          std::shared_ptr<std::stri...
```

[↑ Back to docs](index_ivf_cppm_docs.md)

### `index_ivf`

```

export module infinity_core:index_ivf;

```

[↑ Back to docs](index_ivf_cppm_docs.md)

### `index_name`

```
public:
    static std::shared_ptr<IndexIVF> Make(std::shared_ptr<std::string> index_name,
                                          std::shared_ptr<s...
```

[↑ Back to docs](index_ivf_cppm_docs.md)

### `index_param_list`

```
                                          std::vector<std::string> column_names,
                                          const std::vector<InitParam...
```

[↑ Back to docs](index_ivf_cppm_docs.md)

### `infinity`

```

export module infinity_core:index_ivf;

```

[↑ Back to docs](index_ivf_cppm_docs.md)

### `infinity_core`

```

export module infinity_core:index_ivf;

```

[↑ Back to docs](index_ivf_cppm_docs.md)

### `int8`

```
    // kPlain
    EmbeddingDataType plain_storage_data_type_ = EmbeddingDataType::kElemInvalid; // float32, float16, bfloat16, int8 or uint8
    // kS...
```

[↑ Back to docs](index_ivf_cppm_docs.md)

### `internal_types`

```
import statement_common;
import internal_types;

```

[↑ Back to docs](index_ivf_cppm_docs.md)

### `ivf_option`

```
             std::vector<std::string> column_names,
             const IndexIVFOption &ivf_option);

```

[↑ Back to docs](index_ivf_cppm_docs.md)

### `ivf_option_`

```

    static IndexIVFOption DeserializeIndexIVFOption(std::string_view ivf_option_str);

```

[↑ Back to docs](index_ivf_cppm_docs.md)

### `ivf_option_str`

```

    static IndexIVFOption DeserializeIndexIVFOption(std::string_view ivf_option_str);

```

[↑ Back to docs](index_ivf_cppm_docs.md)


## J

### `json`

```

    nlohmann::json Serialize() const override;

```

[↑ Back to docs](index_ivf_cppm_docs.md)


## K

### `KIND`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](index_ivf_cppm_docs.md)


## L

### `LICENSE`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](index_ivf_cppm_docs.md)

### `License`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](index_ivf_cppm_docs.md)

### `Licensed`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](index_ivf_cppm_docs.md)

### `language`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](index_ivf_cppm_docs.md)

### `law`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](index_ivf_cppm_docs.md)

### `licenses`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](index_ivf_cppm_docs.md)

### `limitations`

```
// See the License for the specific language governing permissions and
// limitations under the License.

```

[↑ Back to docs](index_ivf_cppm_docs.md)


## M

### `Make`

```
public:
    static std::shared_ptr<IndexIVF> Make(std::shared_ptr<std::string> index_name,
                                          std::shared_ptr<s...
```

[↑ Back to docs](index_ivf_cppm_docs.md)

### `MetricType`

```
export struct IndexIVFOption {
    MetricType metric_ = MetricType::kInvalid;
    IndexIVFCentroidOption centroid_option_;
```

[↑ Back to docs](index_ivf_cppm_docs.md)

### `max_points_per_centroid_`

```
    u32 min_points_per_centroid_ = 32;  // for training centroids
    u32 max_points_per_centroid_ = 256; // for training centroids
    bool operator=...
```

[↑ Back to docs](index_ivf_cppm_docs.md)

### `may`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](index_ivf_cppm_docs.md)

### `metric_`

```
export struct IndexIVFOption {
    MetricType metric_ = MetricType::kInvalid;
    IndexIVFCentroidOption centroid_option_;
```

[↑ Back to docs](index_ivf_cppm_docs.md)

### `min_points_per_centroid_`

```
    float centroids_num_ratio_ = 1.0f;  // centroid_num = ratio * sqrt(embedding_num)
    u32 min_points_per_centroid_ = 32;  // for training centroid...
```

[↑ Back to docs](index_ivf_cppm_docs.md)

### `module`

```

module;

```

[↑ Back to docs](index_ivf_cppm_docs.md)


## N

### `namespace`

```

namespace infinity {

```

[↑ Back to docs](index_ivf_cppm_docs.md)

### `nlohmann`

```

    nlohmann::json Serialize() const override;

```

[↑ Back to docs](index_ivf_cppm_docs.md)

### `not`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](index_ivf_cppm_docs.md)


## O

### `obtain`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](index_ivf_cppm_docs.md)

### `operator`

```
    u32 max_points_per_centroid_ = 256; // for training centroids
    bool operator==(const IndexIVFCentroidOption &other) const = default;
    std::s...
```

[↑ Back to docs](index_ivf_cppm_docs.md)

### `org`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](index_ivf_cppm_docs.md)

### `other`

```
    u32 max_points_per_centroid_ = 256; // for training centroids
    bool operator==(const IndexIVFCentroidOption &other) const = default;
    std::s...
```

[↑ Back to docs](index_ivf_cppm_docs.md)

### `override`

```

    ~IndexIVF() override = default;

```

[↑ Back to docs](index_ivf_cppm_docs.md)


## P

### `permissions`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](index_ivf_cppm_docs.md)

### `plain_storage_data_type_`

```
    // kPlain
    EmbeddingDataType plain_storage_data_type_ = EmbeddingDataType::kElemInvalid; // float32, float16, bfloat16, int8 or uint8
    // kS...
```

[↑ Back to docs](index_ivf_cppm_docs.md)

### `point`

```
    float centroids_num_ratio_ = 1.0f;  // centroid_num = ratio * sqrt(embedding_num)
    u32 min_points_per_centroid_ = 32;  // for training centroid...
```

[↑ Back to docs](index_ivf_cppm_docs.md)

### `product_quantization_subspace_bits_`

```
    u32 product_quantization_subspace_num_ = 0;  // divisor of embedding dimension
    u32 product_quantization_subspace_bits_ = 0; // in range [4, 16...
```

[↑ Back to docs](index_ivf_cppm_docs.md)

### `product_quantization_subspace_num_`

```
    // kProductQuantization
    u32 product_quantization_subspace_num_ = 0;  // divisor of embedding dimension
    u32 product_quantization_subspace_b...
```

[↑ Back to docs](index_ivf_cppm_docs.md)

### `ptr`

```
public:
    static std::shared_ptr<IndexIVF> Make(std::shared_ptr<std::string> index_name,
                                          std::shared_ptr<s...
```

[↑ Back to docs](index_ivf_cppm_docs.md)

### `public`

```

export class IndexIVF final : public IndexBase {
public:
```

[↑ Back to docs](index_ivf_cppm_docs.md)


## Q

### `quantization`

```
        kPlain,               // for floating-point, i8, u8
        kScalarQuantization,  // for floating-point, quantization for every dimension
    ...
```

[↑ Back to docs](index_ivf_cppm_docs.md)


## R

### `range`

```
    u32 product_quantization_subspace_num_ = 0;  // divisor of embedding dimension
    u32 product_quantization_subspace_bits_ = 0; // in range [4, 16...
```

[↑ Back to docs](index_ivf_cppm_docs.md)

### `ratio`

```
export struct IndexIVFCentroidOption {
    float centroids_num_ratio_ = 1.0f;  // centroid_num = ratio * sqrt(embedding_num)
    u32 min_points_per_ce...
```

[↑ Back to docs](index_ivf_cppm_docs.md)

### `required`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](index_ivf_cppm_docs.md)

### `reserved`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](index_ivf_cppm_docs.md)

### `rights`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](index_ivf_cppm_docs.md)


## S

### `See`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](index_ivf_cppm_docs.md)

### `Serialize`

```

    nlohmann::json Serialize() const override;

```

[↑ Back to docs](index_ivf_cppm_docs.md)

### `scalar_quantization_bits_`

```
    // kScalarQuantization
    u32 scalar_quantization_bits_ = 0; // 4 or 8
    // kProductQuantization
```

[↑ Back to docs](index_ivf_cppm_docs.md)

### `several`

```
        kScalarQuantization,  // for floating-point, quantization for every dimension
        kProductQuantization, // for floating-point, centroid ta...
```

[↑ Back to docs](index_ivf_cppm_docs.md)

### `shared_ptr`

```
public:
    static std::shared_ptr<IndexIVF> Make(std::shared_ptr<std::string> index_name,
                                          std::shared_ptr<s...
```

[↑ Back to docs](index_ivf_cppm_docs.md)

### `software`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](index_ivf_cppm_docs.md)

### `specific`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](index_ivf_cppm_docs.md)

### `sqrt`

```
export struct IndexIVFCentroidOption {
    float centroids_num_ratio_ = 1.0f;  // centroid_num = ratio * sqrt(embedding_num)
    u32 min_points_per_ce...
```

[↑ Back to docs](index_ivf_cppm_docs.md)

### `statement_common`

```

import statement_common;
import internal_types;
```

[↑ Back to docs](index_ivf_cppm_docs.md)

### `static`

```
public:
    static std::shared_ptr<IndexIVF> Make(std::shared_ptr<std::string> index_name,
                                          std::shared_ptr<s...
```

[↑ Back to docs](index_ivf_cppm_docs.md)

### `std`

```
    bool operator==(const IndexIVFCentroidOption &other) const = default;
    std::string ToString() const;
};
```

[↑ Back to docs](index_ivf_cppm_docs.md)

### `storage_option_`

```
    IndexIVFCentroidOption centroid_option_;
    IndexIVFStorageOption storage_option_;
    bool operator==(const IndexIVFOption &) const = default;
```

[↑ Back to docs](index_ivf_cppm_docs.md)

### `string`

```
    bool operator==(const IndexIVFCentroidOption &other) const = default;
    std::string ToString() const;
};
```

[↑ Back to docs](index_ivf_cppm_docs.md)

### `string_view`

```

    static IndexIVFOption DeserializeIndexIVFOption(std::string_view ivf_option_str);

```

[↑ Back to docs](index_ivf_cppm_docs.md)

### `struct`

```
// always use float for centroids
export struct IndexIVFCentroidOption {
    float centroids_num_ratio_ = 1.0f;  // centroid_num = ratio * sqrt(embedd...
```

[↑ Back to docs](index_ivf_cppm_docs.md)

### `subspaces`

```
        kScalarQuantization,  // for floating-point, quantization for every dimension
        kProductQuantization, // for floating-point, centroid ta...
```

[↑ Back to docs](index_ivf_cppm_docs.md)


## T

### `ToString`

```
    bool operator==(const IndexIVFCentroidOption &other) const = default;
    std::string ToString() const;
};
```

[↑ Back to docs](index_ivf_cppm_docs.md)

### `Type`

```
export struct IndexIVFStorageOption {
    enum class Type : i8 {
        kPlain,               // for floating-point, i8, u8
```

[↑ Back to docs](index_ivf_cppm_docs.md)

### `tag`

```
        kScalarQuantization,  // for floating-point, quantization for every dimension
        kProductQuantization, // for floating-point, centroid ta...
```

[↑ Back to docs](index_ivf_cppm_docs.md)

### `the`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](index_ivf_cppm_docs.md)

### `third_party`

```

import third_party;

```

[↑ Back to docs](index_ivf_cppm_docs.md)

### `this`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](index_ivf_cppm_docs.md)

### `training`

```
    float centroids_num_ratio_ = 1.0f;  // centroid_num = ratio * sqrt(embedding_num)
    u32 min_points_per_centroid_ = 32;  // for training centroid...
```

[↑ Back to docs](index_ivf_cppm_docs.md)

### `type_`

```
    };
    Type type_ = Type::kPlain;
    // kPlain
```

[↑ Back to docs](index_ivf_cppm_docs.md)


## U

### `Unless`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](index_ivf_cppm_docs.md)

### `u32`

```
    float centroids_num_ratio_ = 1.0f;  // centroid_num = ratio * sqrt(embedding_num)
    u32 min_points_per_centroid_ = 32;  // for training centroid...
```

[↑ Back to docs](index_ivf_cppm_docs.md)

### `uint8`

```
    // kPlain
    EmbeddingDataType plain_storage_data_type_ = EmbeddingDataType::kElemInvalid; // float32, float16, bfloat16, int8 or uint8
    // kS...
```

[↑ Back to docs](index_ivf_cppm_docs.md)

### `under`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](index_ivf_cppm_docs.md)

### `use`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](index_ivf_cppm_docs.md)


## V

### `ValidateColumnDataType`

```

    void ValidateColumnDataType(const std::shared_ptr<BaseTableRef> &base_table_ref, const std::string &column_name);

```

[↑ Back to docs](index_ivf_cppm_docs.md)

### `Version`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](index_ivf_cppm_docs.md)

### `vector`

```
                                          const std::string &file_name,
                                          std::vector<std::string> column_name...
```

[↑ Back to docs](index_ivf_cppm_docs.md)

### `void`

```

    void WriteAdv(char *&ptr) const override;

```

[↑ Back to docs](index_ivf_cppm_docs.md)


## W

### `WARRANTIES`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](index_ivf_cppm_docs.md)

### `WITHOUT`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](index_ivf_cppm_docs.md)

### `WriteAdv`

```

    void WriteAdv(char *&ptr) const override;

```

[↑ Back to docs](index_ivf_cppm_docs.md)

### `with`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](index_ivf_cppm_docs.md)

### `writing`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](index_ivf_cppm_docs.md)

### `www`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](index_ivf_cppm_docs.md)


## Y

### `You`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](index_ivf_cppm_docs.md)

### `you`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](index_ivf_cppm_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
