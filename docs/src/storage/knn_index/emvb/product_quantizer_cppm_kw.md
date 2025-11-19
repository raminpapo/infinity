# Keywords Index: product_quantizer.cppm

**Source:** `src/storage/knn_index/emvb/product_quantizer.cppm`
**Total Keywords:** 146

---


## A

### `ANY`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](product_quantizer_cppm_docs.md)

### `AddEmbeddings`

```
    virtual void Train(const f32 *embedding_data, u32 embedding_num, u32 iter_cnt) = 0;
    virtual void AddEmbeddings(const f32 *embedding_data, u32 ...
```

[↑ Back to docs](product_quantizer_cppm_docs.md)

### `All`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](product_quantizer_cppm_docs.md)

### `Apache`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](product_quantizer_cppm_docs.md)

### `agreed`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](product_quantizer_cppm_docs.md)

### `and`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](product_quantizer_cppm_docs.md)

### `apache`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](product_quantizer_cppm_docs.md)

### `applicable`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](product_quantizer_cppm_docs.md)

### `array`

```
    const u32 dimension_ = SUBSPACE_NUM * subspace_dimension_; // dimension of each embedding
    std::array<std::vector<f32>, SUBSPACE_NUM> subspace_...
```

[↑ Back to docs](product_quantizer_cppm_docs.md)

### `auto`

```

    void EncodeEmbedding(const f32 *embedding_data, u32 embedding_num, auto output_iter) const;

```

[↑ Back to docs](product_quantizer_cppm_docs.md)


## B

### `BASIS`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](product_quantizer_cppm_docs.md)


## C

### `CONDITIONS`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](product_quantizer_cppm_docs.md)

### `Copyright`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](product_quantizer_cppm_docs.md)

### `centroid`

```
protected:
    static constexpr u32 subspace_centroid_num_ = std::numeric_limits<SUBSPACE_CENTROID_TAG>::max() + 1;
    const u32 subspace_dimension_;...
```

[↑ Back to docs](product_quantizer_cppm_docs.md)

### `centroids`

```
    const u32 dimension_ = SUBSPACE_NUM * subspace_dimension_; // dimension of each embedding
    std::array<std::vector<f32>, SUBSPACE_NUM> subspace_...
```

[↑ Back to docs](product_quantizer_cppm_docs.md)

### `class`

```
namespace infinity {
class LocalFileHandle;

```

[↑ Back to docs](product_quantizer_cppm_docs.md)

### `compliance`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](product_quantizer_cppm_docs.md)

### `const`

```
    virtual ~EMVBProductQuantizer() = default;
    virtual void Train(const f32 *embedding_data, u32 embedding_num, u32 iter_cnt) = 0;
    virtual voi...
```

[↑ Back to docs](product_quantizer_cppm_docs.md)

### `constexpr`

```
protected:
    static constexpr u32 subspace_centroid_num_ = std::numeric_limits<SUBSPACE_CENTROID_TAG>::max() + 1;
    const u32 subspace_dimension_;...
```

[↑ Back to docs](product_quantizer_cppm_docs.md)

### `copy`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](product_quantizer_cppm_docs.md)


## D

### `DecodeEmbedding`

```

    std::unique_ptr<f32[]> DecodeEmbedding(auto input_iter_begin, u32 embedding_num) const;
};
```

[↑ Back to docs](product_quantizer_cppm_docs.md)

### `data`

```
    virtual ~EMVBProductQuantizer() = default;
    virtual void Train(const f32 *embedding_data, u32 embedding_num, u32 iter_cnt) = 0;
    virtual voi...
```

[↑ Back to docs](product_quantizer_cppm_docs.md)

### `default`

```
public:
    virtual ~EMVBProductQuantizer() = default;
    virtual void Train(const f32 *embedding_data, u32 embedding_num, u32 iter_cnt) = 0;
```

[↑ Back to docs](product_quantizer_cppm_docs.md)

### `deque`

```
        {}; // (-0.5 * norm) for each centroid, size: subspace_centroid_num_
    std::deque<std::array<SUBSPACE_CENTROID_TAG, SUBSPACE_NUM>> encoded_e...
```

[↑ Back to docs](product_quantizer_cppm_docs.md)

### `dimension`

```
    static constexpr u32 subspace_centroid_num_ = std::numeric_limits<SUBSPACE_CENTROID_TAG>::max() + 1;
    const u32 subspace_dimension_;           ...
```

[↑ Back to docs](product_quantizer_cppm_docs.md)

### `dimension_`

```
    static constexpr u32 subspace_centroid_num_ = std::numeric_limits<SUBSPACE_CENTROID_TAG>::max() + 1;
    const u32 subspace_dimension_;           ...
```

[↑ Back to docs](product_quantizer_cppm_docs.md)

### `distributed`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](product_quantizer_cppm_docs.md)


## E

### `EMVBProductQuantizer`

```

export class EMVBProductQuantizer {
public:
```

[↑ Back to docs](product_quantizer_cppm_docs.md)

### `EncodeEmbedding`

```

    void EncodeEmbedding(const f32 *embedding_data, u32 embedding_num, auto output_iter) const;

```

[↑ Back to docs](product_quantizer_cppm_docs.md)

### `each`

```
    static constexpr u32 subspace_centroid_num_ = std::numeric_limits<SUBSPACE_CENTROID_TAG>::max() + 1;
    const u32 subspace_dimension_;           ...
```

[↑ Back to docs](product_quantizer_cppm_docs.md)

### `either`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](product_quantizer_cppm_docs.md)

### `embedding`

```
    virtual ~EMVBProductQuantizer() = default;
    virtual void Train(const f32 *embedding_data, u32 embedding_num, u32 iter_cnt) = 0;
    virtual voi...
```

[↑ Back to docs](product_quantizer_cppm_docs.md)

### `embedding_data`

```
    virtual ~EMVBProductQuantizer() = default;
    virtual void Train(const f32 *embedding_data, u32 embedding_num, u32 iter_cnt) = 0;
    virtual voi...
```

[↑ Back to docs](product_quantizer_cppm_docs.md)

### `embedding_dimension`

```

export std::unique_ptr<EMVBProductQuantizer> GetEMVBOPQ(u32 pq_subspace_num, u32 pq_subspace_bits, u32 embedding_dimension);

```

[↑ Back to docs](product_quantizer_cppm_docs.md)

### `embedding_id`

```
    virtual std::unique_ptr<f32[]> GetIPDistanceTable(const f32 *query_data, u32 query_num) const = 0;
    virtual f32 GetSingleIPDistance(u32 embeddi...
```

[↑ Back to docs](product_quantizer_cppm_docs.md)

### `embedding_num`

```
    virtual ~EMVBProductQuantizer() = default;
    virtual void Train(const f32 *embedding_data, u32 embedding_num, u32 iter_cnt) = 0;
    virtual voi...
```

[↑ Back to docs](product_quantizer_cppm_docs.md)

### `embedding_offset`

```
    virtual void
    GetMultipleIPDistance(u32 embedding_offset, u32 embedding_num, u32 query_id, u32 query_num, const f32 *ip_table, f32 *output_ptr)...
```

[↑ Back to docs](product_quantizer_cppm_docs.md)

### `emvb_product_quantization`

```

export module infinity_core:emvb_product_quantization;

```

[↑ Back to docs](product_quantizer_cppm_docs.md)

### `encoded_embedding_data_`

```
        {}; // (-0.5 * norm) for each centroid, size: subspace_centroid_num_
    std::deque<std::array<SUBSPACE_CENTROID_TAG, SUBSPACE_NUM>> encoded_e...
```

[↑ Back to docs](product_quantizer_cppm_docs.md)

### `except`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](product_quantizer_cppm_docs.md)

### `explicit`

```

    explicit PQ(u32 subspace_dimension);

```

[↑ Back to docs](product_quantizer_cppm_docs.md)

### `export`

```

export module infinity_core:emvb_product_quantization;

```

[↑ Back to docs](product_quantizer_cppm_docs.md)

### `express`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](product_quantizer_cppm_docs.md)


## F

### `f32`

```
    virtual ~EMVBProductQuantizer() = default;
    virtual void Train(const f32 *embedding_data, u32 embedding_num, u32 iter_cnt) = 0;
    virtual voi...
```

[↑ Back to docs](product_quantizer_cppm_docs.md)

### `file`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](product_quantizer_cppm_docs.md)

### `file_handle`

```
    GetMultipleIPDistance(u32 embedding_offset, u32 embedding_num, u32 query_id, u32 query_num, const f32 *ip_table, f32 *output_ptr) const = 0;
    v...
```

[↑ Back to docs](product_quantizer_cppm_docs.md)

### `final`

```
export template <std::unsigned_integral SUBSPACE_CENTROID_TAG, u32 SUBSPACE_NUM>
class OPQ final : public PQ<SUBSPACE_CENTROID_TAG, SUBSPACE_NUM> {
  ...
```

[↑ Back to docs](product_quantizer_cppm_docs.md)

### `for`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](product_quantizer_cppm_docs.md)


## G

### `GetEMVBOPQ`

```

export std::unique_ptr<EMVBProductQuantizer> GetEMVBOPQ(u32 pq_subspace_num, u32 pq_subspace_bits, u32 embedding_dimension);

```

[↑ Back to docs](product_quantizer_cppm_docs.md)

### `GetIPDistanceTable`

```
    virtual void AddEmbeddings(const f32 *embedding_data, u32 embedding_num) = 0;
    virtual std::unique_ptr<f32[]> GetIPDistanceTable(const f32 *que...
```

[↑ Back to docs](product_quantizer_cppm_docs.md)

### `GetMultipleIPDistance`

```
    virtual void
    GetMultipleIPDistance(u32 embedding_offset, u32 embedding_num, u32 query_id, u32 query_num, const f32 *ip_table, f32 *output_ptr)...
```

[↑ Back to docs](product_quantizer_cppm_docs.md)

### `GetSingleIPDistance`

```
    virtual std::unique_ptr<f32[]> GetIPDistanceTable(const f32 *query_data, u32 query_num) const = 0;
    virtual f32 GetSingleIPDistance(u32 embeddi...
```

[↑ Back to docs](product_quantizer_cppm_docs.md)

### `governing`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](product_quantizer_cppm_docs.md)


## H

### `https`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](product_quantizer_cppm_docs.md)


## I

### `Inc`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](product_quantizer_cppm_docs.md)

### `InfiniFlow`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](product_quantizer_cppm_docs.md)

### `implied`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](product_quantizer_cppm_docs.md)

### `import`

```

import :infinity_type;

```

[↑ Back to docs](product_quantizer_cppm_docs.md)

### `infinity`

```

export module infinity_core:emvb_product_quantization;

```

[↑ Back to docs](product_quantizer_cppm_docs.md)

### `infinity_core`

```

export module infinity_core:emvb_product_quantization;

```

[↑ Back to docs](product_quantizer_cppm_docs.md)

### `infinity_type`

```

import :infinity_type;

```

[↑ Back to docs](product_quantizer_cppm_docs.md)

### `input_iter_begin`

```

    std::unique_ptr<f32[]> DecodeEmbedding(auto input_iter_begin, u32 embedding_num) const;
};
```

[↑ Back to docs](product_quantizer_cppm_docs.md)

### `ip_table`

```
    virtual std::unique_ptr<f32[]> GetIPDistanceTable(const f32 *query_data, u32 query_num) const = 0;
    virtual f32 GetSingleIPDistance(u32 embeddi...
```

[↑ Back to docs](product_quantizer_cppm_docs.md)

### `iter_cnt`

```
    virtual ~EMVBProductQuantizer() = default;
    virtual void Train(const f32 *embedding_data, u32 embedding_num, u32 iter_cnt) = 0;
    virtual voi...
```

[↑ Back to docs](product_quantizer_cppm_docs.md)


## K

### `KIND`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](product_quantizer_cppm_docs.md)


## L

### `LICENSE`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](product_quantizer_cppm_docs.md)

### `License`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](product_quantizer_cppm_docs.md)

### `Licensed`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](product_quantizer_cppm_docs.md)

### `Load`

```
    virtual void Save(LocalFileHandle &file_handle) = 0;
    virtual void Load(LocalFileHandle &file_handle) = 0;
};
```

[↑ Back to docs](product_quantizer_cppm_docs.md)

### `LocalFileHandle`

```
namespace infinity {
class LocalFileHandle;

```

[↑ Back to docs](product_quantizer_cppm_docs.md)

### `language`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](product_quantizer_cppm_docs.md)

### `law`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](product_quantizer_cppm_docs.md)

### `licenses`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](product_quantizer_cppm_docs.md)

### `limitations`

```
// See the License for the specific language governing permissions and
// limitations under the License.

```

[↑ Back to docs](product_quantizer_cppm_docs.md)


## M

### `matrix`

```
    using PQ_BASE = PQ<SUBSPACE_CENTROID_TAG, SUBSPACE_NUM>;
    std::unique_ptr<f32[]> matrix_R_; // matrix R for OPQ, size: dimension_ * dimension_

```

[↑ Back to docs](product_quantizer_cppm_docs.md)

### `max`

```
protected:
    static constexpr u32 subspace_centroid_num_ = std::numeric_limits<SUBSPACE_CENTROID_TAG>::max() + 1;
    const u32 subspace_dimension_;...
```

[↑ Back to docs](product_quantizer_cppm_docs.md)

### `may`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](product_quantizer_cppm_docs.md)

### `module`

```

export module infinity_core:emvb_product_quantization;

```

[↑ Back to docs](product_quantizer_cppm_docs.md)

### `mutable`

```
    u32 next_embedding_id_ = 0;
    mutable std::shared_mutex rw_mutex_;

```

[↑ Back to docs](product_quantizer_cppm_docs.md)


## N

### `namespace`

```

namespace infinity {
class LocalFileHandle;
```

[↑ Back to docs](product_quantizer_cppm_docs.md)

### `next_embedding_id_`

```
    std::deque<std::array<SUBSPACE_CENTROID_TAG, SUBSPACE_NUM>> encoded_embedding_data_;
    u32 next_embedding_id_ = 0;
    mutable std::shared_mutex...
```

[↑ Back to docs](product_quantizer_cppm_docs.md)

### `norm`

```
        {}; // centroids for each subspace, size: subspace_centroid_num_ * subspace_dimension_
    std::array<std::array<f32, subspace_centroid_num_>,...
```

[↑ Back to docs](product_quantizer_cppm_docs.md)

### `not`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](product_quantizer_cppm_docs.md)

### `numeric_limits`

```
protected:
    static constexpr u32 subspace_centroid_num_ = std::numeric_limits<SUBSPACE_CENTROID_TAG>::max() + 1;
    const u32 subspace_dimension_;...
```

[↑ Back to docs](product_quantizer_cppm_docs.md)


## O

### `OPQ`

```
export template <std::unsigned_integral SUBSPACE_CENTROID_TAG, u32 SUBSPACE_NUM>
class OPQ final : public PQ<SUBSPACE_CENTROID_TAG, SUBSPACE_NUM> {
  ...
```

[↑ Back to docs](product_quantizer_cppm_docs.md)

### `Optimized`

```

// Optimized Product Quantization
// embedding data type: f32
```

[↑ Back to docs](product_quantizer_cppm_docs.md)

### `obtain`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](product_quantizer_cppm_docs.md)

### `org`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](product_quantizer_cppm_docs.md)

### `output_iter`

```

    void EncodeEmbedding(const f32 *embedding_data, u32 embedding_num, auto output_iter) const;

```

[↑ Back to docs](product_quantizer_cppm_docs.md)

### `output_ptr`

```
    virtual void
    GetMultipleIPDistance(u32 embedding_offset, u32 embedding_num, u32 query_id, u32 query_num, const f32 *ip_table, f32 *output_ptr)...
```

[↑ Back to docs](product_quantizer_cppm_docs.md)

### `override`

```

    void Train(const f32 *embedding_data, u32 embedding_num, u32 iter_cnt) override;

```

[↑ Back to docs](product_quantizer_cppm_docs.md)


## P

### `PQ`

```
export template <std::unsigned_integral SUBSPACE_CENTROID_TAG, u32 SUBSPACE_NUM>
class PQ : public EMVBProductQuantizer {
protected:
```

[↑ Back to docs](product_quantizer_cppm_docs.md)

### `PQ_BASE`

```
class OPQ final : public PQ<SUBSPACE_CENTROID_TAG, SUBSPACE_NUM> {
    using PQ_BASE = PQ<SUBSPACE_CENTROID_TAG, SUBSPACE_NUM>;
    std::unique_ptr<f3...
```

[↑ Back to docs](product_quantizer_cppm_docs.md)

### `Product`

```

export class EMVBProductQuantizer {
public:
```

[↑ Back to docs](product_quantizer_cppm_docs.md)

### `permissions`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](product_quantizer_cppm_docs.md)

### `pq_subspace_bits`

```

export std::unique_ptr<EMVBProductQuantizer> GetEMVBOPQ(u32 pq_subspace_num, u32 pq_subspace_bits, u32 embedding_dimension);

```

[↑ Back to docs](product_quantizer_cppm_docs.md)

### `pq_subspace_num`

```

export std::unique_ptr<EMVBProductQuantizer> GetEMVBOPQ(u32 pq_subspace_num, u32 pq_subspace_bits, u32 embedding_dimension);

```

[↑ Back to docs](product_quantizer_cppm_docs.md)

### `protected`

```
class PQ : public EMVBProductQuantizer {
protected:
    static constexpr u32 subspace_centroid_num_ = std::numeric_limits<SUBSPACE_CENTROID_TAG>::max(...
```

[↑ Back to docs](product_quantizer_cppm_docs.md)

### `public`

```
export class EMVBProductQuantizer {
public:
    virtual ~EMVBProductQuantizer() = default;
```

[↑ Back to docs](product_quantizer_cppm_docs.md)


## Q

### `Quantization`

```

// Optimized Product Quantization
// embedding data type: f32
```

[↑ Back to docs](product_quantizer_cppm_docs.md)

### `query_data`

```
    virtual void AddEmbeddings(const f32 *embedding_data, u32 embedding_num) = 0;
    virtual std::unique_ptr<f32[]> GetIPDistanceTable(const f32 *que...
```

[↑ Back to docs](product_quantizer_cppm_docs.md)

### `query_id`

```
    virtual std::unique_ptr<f32[]> GetIPDistanceTable(const f32 *query_data, u32 query_num) const = 0;
    virtual f32 GetSingleIPDistance(u32 embeddi...
```

[↑ Back to docs](product_quantizer_cppm_docs.md)

### `query_num`

```
    virtual void AddEmbeddings(const f32 *embedding_data, u32 embedding_num) = 0;
    virtual std::unique_ptr<f32[]> GetIPDistanceTable(const f32 *que...
```

[↑ Back to docs](product_quantizer_cppm_docs.md)


## R

### `required`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](product_quantizer_cppm_docs.md)

### `reserved`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](product_quantizer_cppm_docs.md)

### `rights`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](product_quantizer_cppm_docs.md)

### `rw_mutex_`

```
    u32 next_embedding_id_ = 0;
    mutable std::shared_mutex rw_mutex_;

```

[↑ Back to docs](product_quantizer_cppm_docs.md)


## S

### `SUBSPACE_CENTROID_TAG`

```

export template <std::unsigned_integral SUBSPACE_CENTROID_TAG, u32 SUBSPACE_NUM>
class PQ : public EMVBProductQuantizer {
```

[↑ Back to docs](product_quantizer_cppm_docs.md)

### `SUBSPACE_NUM`

```

export template <std::unsigned_integral SUBSPACE_CENTROID_TAG, u32 SUBSPACE_NUM>
class PQ : public EMVBProductQuantizer {
```

[↑ Back to docs](product_quantizer_cppm_docs.md)

### `Save`

```
    GetMultipleIPDistance(u32 embedding_offset, u32 embedding_num, u32 query_id, u32 query_num, const f32 *ip_table, f32 *output_ptr) const = 0;
    v...
```

[↑ Back to docs](product_quantizer_cppm_docs.md)

### `See`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](product_quantizer_cppm_docs.md)

### `shared_mutex`

```
    u32 next_embedding_id_ = 0;
    mutable std::shared_mutex rw_mutex_;

```

[↑ Back to docs](product_quantizer_cppm_docs.md)

### `size`

```
    std::array<std::vector<f32>, SUBSPACE_NUM> subspace_centroids_ =
        {}; // centroids for each subspace, size: subspace_centroid_num_ * subspa...
```

[↑ Back to docs](product_quantizer_cppm_docs.md)

### `software`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](product_quantizer_cppm_docs.md)

### `specific`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](product_quantizer_cppm_docs.md)

### `static`

```
protected:
    static constexpr u32 subspace_centroid_num_ = std::numeric_limits<SUBSPACE_CENTROID_TAG>::max() + 1;
    const u32 subspace_dimension_;...
```

[↑ Back to docs](product_quantizer_cppm_docs.md)

### `std`

```
    virtual void AddEmbeddings(const f32 *embedding_data, u32 embedding_num) = 0;
    virtual std::unique_ptr<f32[]> GetIPDistanceTable(const f32 *que...
```

[↑ Back to docs](product_quantizer_cppm_docs.md)

### `subspace`

```
protected:
    static constexpr u32 subspace_centroid_num_ = std::numeric_limits<SUBSPACE_CENTROID_TAG>::max() + 1;
    const u32 subspace_dimension_;...
```

[↑ Back to docs](product_quantizer_cppm_docs.md)

### `subspace_centroid_norms_neg_half`

```
        {}; // centroids for each subspace, size: subspace_centroid_num_ * subspace_dimension_
    std::array<std::array<f32, subspace_centroid_num_>,...
```

[↑ Back to docs](product_quantizer_cppm_docs.md)

### `subspace_centroid_num_`

```
protected:
    static constexpr u32 subspace_centroid_num_ = std::numeric_limits<SUBSPACE_CENTROID_TAG>::max() + 1;
    const u32 subspace_dimension_;...
```

[↑ Back to docs](product_quantizer_cppm_docs.md)

### `subspace_centroids_`

```
    const u32 dimension_ = SUBSPACE_NUM * subspace_dimension_; // dimension of each embedding
    std::array<std::vector<f32>, SUBSPACE_NUM> subspace_...
```

[↑ Back to docs](product_quantizer_cppm_docs.md)

### `subspace_dimension`

```
    static constexpr u32 subspace_centroid_num_ = std::numeric_limits<SUBSPACE_CENTROID_TAG>::max() + 1;
    const u32 subspace_dimension_;           ...
```

[↑ Back to docs](product_quantizer_cppm_docs.md)

### `subspace_dimension_`

```
    static constexpr u32 subspace_centroid_num_ = std::numeric_limits<SUBSPACE_CENTROID_TAG>::max() + 1;
    const u32 subspace_dimension_;           ...
```

[↑ Back to docs](product_quantizer_cppm_docs.md)


## T

### `Train`

```
    virtual ~EMVBProductQuantizer() = default;
    virtual void Train(const f32 *embedding_data, u32 embedding_num, u32 iter_cnt) = 0;
    virtual voi...
```

[↑ Back to docs](product_quantizer_cppm_docs.md)

### `template`

```

export template <std::unsigned_integral SUBSPACE_CENTROID_TAG, u32 SUBSPACE_NUM>
class PQ : public EMVBProductQuantizer {
```

[↑ Back to docs](product_quantizer_cppm_docs.md)

### `the`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](product_quantizer_cppm_docs.md)

### `this`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](product_quantizer_cppm_docs.md)

### `type`

```

import :infinity_type;

```

[↑ Back to docs](product_quantizer_cppm_docs.md)


## U

### `Unless`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](product_quantizer_cppm_docs.md)

### `u32`

```
    virtual ~EMVBProductQuantizer() = default;
    virtual void Train(const f32 *embedding_data, u32 embedding_num, u32 iter_cnt) = 0;
    virtual voi...
```

[↑ Back to docs](product_quantizer_cppm_docs.md)

### `under`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](product_quantizer_cppm_docs.md)

### `unique_ptr`

```
    virtual void AddEmbeddings(const f32 *embedding_data, u32 embedding_num) = 0;
    virtual std::unique_ptr<f32[]> GetIPDistanceTable(const f32 *que...
```

[↑ Back to docs](product_quantizer_cppm_docs.md)

### `unsigned_integral`

```

export template <std::unsigned_integral SUBSPACE_CENTROID_TAG, u32 SUBSPACE_NUM>
class PQ : public EMVBProductQuantizer {
```

[↑ Back to docs](product_quantizer_cppm_docs.md)

### `use`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](product_quantizer_cppm_docs.md)

### `using`

```
class OPQ final : public PQ<SUBSPACE_CENTROID_TAG, SUBSPACE_NUM> {
    using PQ_BASE = PQ<SUBSPACE_CENTROID_TAG, SUBSPACE_NUM>;
    std::unique_ptr<f3...
```

[↑ Back to docs](product_quantizer_cppm_docs.md)


## V

### `Version`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](product_quantizer_cppm_docs.md)

### `vector`

```
    const u32 dimension_ = SUBSPACE_NUM * subspace_dimension_; // dimension of each embedding
    std::array<std::vector<f32>, SUBSPACE_NUM> subspace_...
```

[↑ Back to docs](product_quantizer_cppm_docs.md)

### `virtual`

```
public:
    virtual ~EMVBProductQuantizer() = default;
    virtual void Train(const f32 *embedding_data, u32 embedding_num, u32 iter_cnt) = 0;
```

[↑ Back to docs](product_quantizer_cppm_docs.md)

### `void`

```
    virtual ~EMVBProductQuantizer() = default;
    virtual void Train(const f32 *embedding_data, u32 embedding_num, u32 iter_cnt) = 0;
    virtual voi...
```

[↑ Back to docs](product_quantizer_cppm_docs.md)


## W

### `WARRANTIES`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](product_quantizer_cppm_docs.md)

### `WITHOUT`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](product_quantizer_cppm_docs.md)

### `with`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](product_quantizer_cppm_docs.md)

### `writing`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](product_quantizer_cppm_docs.md)

### `www`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](product_quantizer_cppm_docs.md)


## Y

### `You`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](product_quantizer_cppm_docs.md)

### `you`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](product_quantizer_cppm_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
