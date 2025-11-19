# Keywords Index: ivf_index_storage.cppm

**Source:** `src/storage/knn_index/knn_ivf/ivf_index_storage.cppm`
**Total Keywords:** 181

---


## A

### `ANY`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](ivf_index_storage_cppm_docs.md)

### `AddEmbedding`

```
    void Train(u32 training_embedding_num, const f32 *training_data, u32 expect_centroid_num = 0);
    void AddEmbedding(SegmentOffset segment_offset,...
```

[↑ Back to docs](ivf_index_storage_cppm_docs.md)

### `AddEmbeddingBatch`

```
    void AddEmbedding(SegmentOffset segment_offset, const void *embedding_ptr);
    void AddEmbeddingBatch(SegmentOffset start_segment_offset, const v...
```

[↑ Back to docs](ivf_index_storage_cppm_docs.md)

### `AddEmbeddingBatchT`

```
    void
    AddEmbeddingBatchT(SegmentOffset start_segment_offset, const EmbeddingDataTypeToCppTypeT<embedding_data_type> *embedding_ptr, u32 embeddi...
```

[↑ Back to docs](ivf_index_storage_cppm_docs.md)

### `AddEmbeddingT`

```
    template <EmbeddingDataType embedding_data_type>
    void AddEmbeddingT(SegmentOffset segment_offset, const EmbeddingDataTypeToCppTypeT<embedding_...
```

[↑ Back to docs](ivf_index_storage_cppm_docs.md)

### `AddMultiVector`

```
    void AddEmbeddingBatch(const SegmentOffset *segment_offset_ptr, const void *embedding_ptr, u32 embedding_num);
    void AddMultiVector(SegmentOffs...
```

[↑ Back to docs](ivf_index_storage_cppm_docs.md)

### `AddMultiVectorT`

```
    template <EmbeddingDataType embedding_data_type>
    void AddMultiVectorT(SegmentOffset segment_offset, const EmbeddingDataTypeToCppTypeT<embeddin...
```

[↑ Back to docs](ivf_index_storage_cppm_docs.md)

### `All`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](ivf_index_storage_cppm_docs.md)

### `Apache`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](ivf_index_storage_cppm_docs.md)

### `AppendOneEmbedding`

```
    virtual void
    AppendOneEmbedding(u32 part_id, const void *embedding_ptr, SegmentOffset segment_offset, const IVF_Centroids_Storage *ivf_centroi...
```

[↑ Back to docs](ivf_index_storage_cppm_docs.md)

### `AppendOneEmbeddingWithStat`

```
    virtual void Train(u32 training_embedding_num, const f32 *training_data, const IVF_Centroids_Storage *ivf_centroids_storage) = 0;
    void AppendO...
```

[↑ Back to docs](ivf_index_storage_cppm_docs.md)

### `ApplyEmbeddingDataTypeToFunc`

```

inline auto ApplyEmbeddingDataTypeToFunc(const EmbeddingDataType embedding_data_type, auto func, auto default_f) {
    switch (embedding_data_type) {
```

[↑ Back to docs](ivf_index_storage_cppm_docs.md)

### `add_result_func`

```
                             const std::function<bool(SegmentOffset)> &satisfy_filter_func,
                             const std::function<void(f32,...
```

[↑ Back to docs](ivf_index_storage_cppm_docs.md)

### `agreed`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](ivf_index_storage_cppm_docs.md)

### `always`

```

// always use float for centroids
class IVF_Centroids_Storage {
```

[↑ Back to docs](ivf_index_storage_cppm_docs.md)

### `and`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](ivf_index_storage_cppm_docs.md)

### `apache`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](ivf_index_storage_cppm_docs.md)

### `applicable`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](ivf_index_storage_cppm_docs.md)

### `auto`

```

inline auto ApplyEmbeddingDataTypeToFunc(const EmbeddingDataType embedding_data_type, auto func, auto default_f) {
    switch (embedding_data_type) {
```

[↑ Back to docs](ivf_index_storage_cppm_docs.md)


## B

### `BASIS`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](ivf_index_storage_cppm_docs.md)

### `bool`

```
                             EmbeddingDataType query_element_type,
                             const std::function<bool(SegmentOffset)> &satisfy_filt...
```

[↑ Back to docs](ivf_index_storage_cppm_docs.md)


## C

### `CONDITIONS`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](ivf_index_storage_cppm_docs.md)

### `Copyright`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](ivf_index_storage_cppm_docs.md)

### `case`

```
    switch (embedding_data_type) {
        case EmbeddingDataType::kElemUInt8: {
            return func.template operator()<EmbeddingDataType::kElemU...
```

[↑ Back to docs](ivf_index_storage_cppm_docs.md)

### `centroids`

```

// always use float for centroids
class IVF_Centroids_Storage {
```

[↑ Back to docs](ivf_index_storage_cppm_docs.md)

### `centroids_data`

```
    u32 centroids_num_ = 0;
    std::vector<f32> centroids_data_ = {};
    mutable std::vector<f32> normalized_centroids_data_cache_ = {};
```

[↑ Back to docs](ivf_index_storage_cppm_docs.md)

### `centroids_data_`

```
    u32 centroids_num_ = 0;
    std::vector<f32> centroids_data_ = {};
    mutable std::vector<f32> normalized_centroids_data_cache_ = {};
```

[↑ Back to docs](ivf_index_storage_cppm_docs.md)

### `centroids_num`

```
    u32 embedding_dimension_ = 0;
    u32 centroids_num_ = 0;
    std::vector<f32> centroids_data_ = {};
```

[↑ Back to docs](ivf_index_storage_cppm_docs.md)

### `centroids_num_`

```
    u32 embedding_dimension_ = 0;
    u32 centroids_num_ = 0;
    std::vector<f32> centroids_data_ = {};
```

[↑ Back to docs](ivf_index_storage_cppm_docs.md)

### `class`

```

class LocalFileHandle;
class KnnDistanceBase1;
```

[↑ Back to docs](ivf_index_storage_cppm_docs.md)

### `column_logical_type`

```
    const IndexIVFOption ivf_option_ = {};
    const LogicalType column_logical_type_ = LogicalType::kInvalid;
    const EmbeddingDataType embedding_d...
```

[↑ Back to docs](ivf_index_storage_cppm_docs.md)

### `column_logical_type_`

```
    const IndexIVFOption ivf_option_ = {};
    const LogicalType column_logical_type_ = LogicalType::kInvalid;
    const EmbeddingDataType embedding_d...
```

[↑ Back to docs](ivf_index_storage_cppm_docs.md)

### `compliance`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](ivf_index_storage_cppm_docs.md)

### `const`

```
    IVF_Centroids_Storage(u32 embedding_dimension, u32 centroids_num, std::vector<f32> &&centroids_data);
    const f32 *data() const { return centroi...
```

[↑ Back to docs](ivf_index_storage_cppm_docs.md)

### `copy`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](ivf_index_storage_cppm_docs.md)


## D

### `DecMemUsed`

```
    void IncreaseMemoryUsage(size_t mem_usage) { memory_used_ += mem_usage; }
    void DecMemUsed(size_t mem_decreased) { memory_used_ -= mem_decrease...
```

[↑ Back to docs](ivf_index_storage_cppm_docs.md)

### `data`

```
import logical_type;
import data_type;

```

[↑ Back to docs](ivf_index_storage_cppm_docs.md)

### `data_type`

```
import logical_type;
import data_type;

```

[↑ Back to docs](ivf_index_storage_cppm_docs.md)

### `default`

```
public:
    IVF_Centroids_Storage() = default;
    IVF_Centroids_Storage(u32 embedding_dimension, u32 centroids_num, std::vector<f32> &&centroids_data...
```

[↑ Back to docs](ivf_index_storage_cppm_docs.md)

### `default_f`

```

inline auto ApplyEmbeddingDataTypeToFunc(const EmbeddingDataType embedding_data_type, auto func, auto default_f) {
    switch (embedding_data_type) {
```

[↑ Back to docs](ivf_index_storage_cppm_docs.md)

### `distributed`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](ivf_index_storage_cppm_docs.md)


## E

### `EmbeddingDataType`

```
    static std::unique_ptr<IVF_Parts_Storage>
    Make(u32 embedding_dimension, u32 centroids_num, EmbeddingDataType embedding_data_type, const IndexI...
```

[↑ Back to docs](ivf_index_storage_cppm_docs.md)

### `EmbeddingDataTypeToCppTypeT`

```
    template <EmbeddingDataType embedding_data_type>
    void AddEmbeddingT(SegmentOffset segment_offset, const EmbeddingDataTypeToCppTypeT<embedding_...
```

[↑ Back to docs](ivf_index_storage_cppm_docs.md)

### `either`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](ivf_index_storage_cppm_docs.md)

### `embedding`

```
class IVF_Centroids_Storage {
    u32 embedding_dimension_ = 0;
    u32 centroids_num_ = 0;
```

[↑ Back to docs](ivf_index_storage_cppm_docs.md)

### `embedding_count_`

```
    u32 row_count_ = 0;
    u32 embedding_count_ = 0;
    IVF_Centroids_Storage ivf_centroids_storage_ = {};
```

[↑ Back to docs](ivf_index_storage_cppm_docs.md)

### `embedding_data_type`

```
    static std::unique_ptr<IVF_Parts_Storage>
    Make(u32 embedding_dimension, u32 centroids_num, EmbeddingDataType embedding_data_type, const IndexI...
```

[↑ Back to docs](ivf_index_storage_cppm_docs.md)

### `embedding_data_type_`

```
    const LogicalType column_logical_type_ = LogicalType::kInvalid;
    const EmbeddingDataType embedding_data_type_ = EmbeddingDataType::kElemInvalid...
```

[↑ Back to docs](ivf_index_storage_cppm_docs.md)

### `embedding_dimension`

```
class IVF_Centroids_Storage {
    u32 embedding_dimension_ = 0;
    u32 centroids_num_ = 0;
```

[↑ Back to docs](ivf_index_storage_cppm_docs.md)

### `embedding_dimension_`

```
class IVF_Centroids_Storage {
    u32 embedding_dimension_ = 0;
    u32 centroids_num_ = 0;
```

[↑ Back to docs](ivf_index_storage_cppm_docs.md)

### `embedding_num`

```

    virtual void Train(u32 training_embedding_num, const f32 *training_data, const IVF_Centroids_Storage *ivf_centroids_storage) = 0;
    void Append...
```

[↑ Back to docs](ivf_index_storage_cppm_docs.md)

### `embedding_ptr`

```
    virtual void
    AppendOneEmbedding(u32 part_id, const void *embedding_ptr, SegmentOffset segment_offset, const IVF_Centroids_Storage *ivf_centroi...
```

[↑ Back to docs](ivf_index_storage_cppm_docs.md)

### `except`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](ivf_index_storage_cppm_docs.md)

### `expect_centroid_num`

```

    void Train(u32 training_embedding_num, const f32 *training_data, u32 expect_centroid_num = 0);
    void AddEmbedding(SegmentOffset segment_offset...
```

[↑ Back to docs](ivf_index_storage_cppm_docs.md)

### `explicit`

```
    size_t row_memory_cost_ = 0;
    explicit IVF_Parts_Storage(const u32 embedding_dimension, const u32 centroids_num)
        : embedding_dimension_...
```

[↑ Back to docs](ivf_index_storage_cppm_docs.md)

### `export`

```

export module infinity_core:ivf_index_storage;

```

[↑ Back to docs](ivf_index_storage_cppm_docs.md)

### `express`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](ivf_index_storage_cppm_docs.md)


## F

### `f32`

```
    u32 centroids_num_ = 0;
    std::vector<f32> centroids_data_ = {};
    mutable std::vector<f32> normalized_centroids_data_cache_ = {};
```

[↑ Back to docs](ivf_index_storage_cppm_docs.md)

### `file`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](ivf_index_storage_cppm_docs.md)

### `file_handle`

```
    u32 centroids_num() const { return centroids_num_; }
    void Save(LocalFileHandle &file_handle) const;
    void Load(LocalFileHandle &file_handle...
```

[↑ Back to docs](ivf_index_storage_cppm_docs.md)

### `float`

```

// always use float for centroids
class IVF_Centroids_Storage {
```

[↑ Back to docs](ivf_index_storage_cppm_docs.md)

### `for`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](ivf_index_storage_cppm_docs.md)

### `func`

```
import :index_ivf;
import :ivf_index_util_func;
import :infinity_exception;
```

[↑ Back to docs](ivf_index_storage_cppm_docs.md)

### `function`

```
                             EmbeddingDataType query_element_type,
                             const std::function<bool(SegmentOffset)> &satisfy_filt...
```

[↑ Back to docs](ivf_index_storage_cppm_docs.md)


## G

### `GetCentroidDataForMetric`

```
    void Load(LocalFileHandle &file_handle);
    std::pair<u32, const f32 *> GetCentroidDataForMetric(const KnnDistanceBase1 *knn_distance) const;
   ...
```

[↑ Back to docs](ivf_index_storage_cppm_docs.md)

### `GetMemData`

```

    void GetMemData(IVF_Index_Storage &&mem_data);
    void Save(LocalFileHandle &file_handle) const;
```

[↑ Back to docs](ivf_index_storage_cppm_docs.md)

### `governing`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](ivf_index_storage_cppm_docs.md)


## H

### `https`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](ivf_index_storage_cppm_docs.md)


## I

### `IVF_Centroids_Storage`

```
// always use float for centroids
class IVF_Centroids_Storage {
    u32 embedding_dimension_ = 0;
```

[↑ Back to docs](ivf_index_storage_cppm_docs.md)

### `IVF_Index_Storage`

```

export class IVF_Index_Storage;

```

[↑ Back to docs](ivf_index_storage_cppm_docs.md)

### `IVF_Parts_Storage`

```

class IVF_Parts_Storage {
    const u32 embedding_dimension_ = 0;
```

[↑ Back to docs](ivf_index_storage_cppm_docs.md)

### `Inc`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](ivf_index_storage_cppm_docs.md)

### `IncreaseMemoryUsage`

```
protected:
    void IncreaseMemoryUsage(size_t mem_usage) { memory_used_ += mem_usage; }
    void DecMemUsed(size_t mem_decreased) { memory_used_ -= m...
```

[↑ Back to docs](ivf_index_storage_cppm_docs.md)

### `IndexIVFOption`

```
class IVF_Index_Storage {
    const IndexIVFOption ivf_option_ = {};
    const LogicalType column_logical_type_ = LogicalType::kInvalid;
```

[↑ Back to docs](ivf_index_storage_cppm_docs.md)

### `IndexIVFStorageOption`

```
    static std::unique_ptr<IVF_Parts_Storage>
    Make(u32 embedding_dimension, u32 centroids_num, EmbeddingDataType embedding_data_type, const IndexI...
```

[↑ Back to docs](ivf_index_storage_cppm_docs.md)

### `InfiniFlow`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](ivf_index_storage_cppm_docs.md)

### `implied`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](ivf_index_storage_cppm_docs.md)

### `import`

```

import :index_ivf;
import :ivf_index_util_func;
```

[↑ Back to docs](ivf_index_storage_cppm_docs.md)

### `index_ivf`

```

import :index_ivf;
import :ivf_index_util_func;
```

[↑ Back to docs](ivf_index_storage_cppm_docs.md)

### `infinity`

```

export module infinity_core:ivf_index_storage;

```

[↑ Back to docs](ivf_index_storage_cppm_docs.md)

### `infinity_core`

```

export module infinity_core:ivf_index_storage;

```

[↑ Back to docs](ivf_index_storage_cppm_docs.md)

### `infinity_exception`

```
import :ivf_index_util_func;
import :infinity_exception;

```

[↑ Back to docs](ivf_index_storage_cppm_docs.md)

### `inline`

```
    std::pair<u32, const f32 *> GetCentroidDataForMetric(const KnnDistanceBase1 *knn_distance) const;
    inline size_t MemoryUsed() const { return si...
```

[↑ Back to docs](ivf_index_storage_cppm_docs.md)

### `internal_types`

```

import internal_types;
import logical_type;
```

[↑ Back to docs](ivf_index_storage_cppm_docs.md)

### `ivf_centroids_storage`

```
    virtual void
    AppendOneEmbedding(u32 part_id, const void *embedding_ptr, SegmentOffset segment_offset, const IVF_Centroids_Storage *ivf_centroi...
```

[↑ Back to docs](ivf_index_storage_cppm_docs.md)

### `ivf_centroids_storage_`

```
    u32 embedding_count_ = 0;
    IVF_Centroids_Storage ivf_centroids_storage_ = {};
    std::unique_ptr<IVF_Parts_Storage> ivf_parts_storage_ = {};
```

[↑ Back to docs](ivf_index_storage_cppm_docs.md)

### `ivf_index_storage`

```

export module infinity_core:ivf_index_storage;

```

[↑ Back to docs](ivf_index_storage_cppm_docs.md)

### `ivf_index_util_func`

```
import :index_ivf;
import :ivf_index_util_func;
import :infinity_exception;
```

[↑ Back to docs](ivf_index_storage_cppm_docs.md)

### `ivf_option`

```
class IVF_Index_Storage {
    const IndexIVFOption ivf_option_ = {};
    const LogicalType column_logical_type_ = LogicalType::kInvalid;
```

[↑ Back to docs](ivf_index_storage_cppm_docs.md)

### `ivf_option_`

```
class IVF_Index_Storage {
    const IndexIVFOption ivf_option_ = {};
    const LogicalType column_logical_type_ = LogicalType::kInvalid;
```

[↑ Back to docs](ivf_index_storage_cppm_docs.md)

### `ivf_parts_storage`

```
    IVF_Centroids_Storage ivf_centroids_storage_ = {};
    std::unique_ptr<IVF_Parts_Storage> ivf_parts_storage_ = {};

```

[↑ Back to docs](ivf_index_storage_cppm_docs.md)

### `ivf_parts_storage_`

```
    IVF_Centroids_Storage ivf_centroids_storage_ = {};
    std::unique_ptr<IVF_Parts_Storage> ivf_parts_storage_ = {};

```

[↑ Back to docs](ivf_index_storage_cppm_docs.md)

### `ivf_storage_option`

```
    static std::unique_ptr<IVF_Parts_Storage>
    Make(u32 embedding_dimension, u32 centroids_num, EmbeddingDataType embedding_data_type, const IndexI...
```

[↑ Back to docs](ivf_index_storage_cppm_docs.md)


## K

### `KIND`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](ivf_index_storage_cppm_docs.md)

### `KnnDistanceBase1`

```
class LocalFileHandle;
class KnnDistanceBase1;

```

[↑ Back to docs](ivf_index_storage_cppm_docs.md)

### `knn_distance`

```
    void Load(LocalFileHandle &file_handle);
    std::pair<u32, const f32 *> GetCentroidDataForMetric(const KnnDistanceBase1 *knn_distance) const;
   ...
```

[↑ Back to docs](ivf_index_storage_cppm_docs.md)


## L

### `LICENSE`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](ivf_index_storage_cppm_docs.md)

### `License`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](ivf_index_storage_cppm_docs.md)

### `Licensed`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](ivf_index_storage_cppm_docs.md)

### `Load`

```
    void Save(LocalFileHandle &file_handle) const;
    void Load(LocalFileHandle &file_handle);
    std::pair<u32, const f32 *> GetCentroidDataForMetr...
```

[↑ Back to docs](ivf_index_storage_cppm_docs.md)

### `LocalFileHandle`

```

class LocalFileHandle;
class KnnDistanceBase1;
```

[↑ Back to docs](ivf_index_storage_cppm_docs.md)

### `LogicalType`

```
    const IndexIVFOption ivf_option_ = {};
    const LogicalType column_logical_type_ = LogicalType::kInvalid;
    const EmbeddingDataType embedding_d...
```

[↑ Back to docs](ivf_index_storage_cppm_docs.md)

### `language`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](ivf_index_storage_cppm_docs.md)

### `law`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](ivf_index_storage_cppm_docs.md)

### `licenses`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](ivf_index_storage_cppm_docs.md)

### `limitations`

```
// See the License for the specific language governing permissions and
// limitations under the License.

```

[↑ Back to docs](ivf_index_storage_cppm_docs.md)

### `logical_type`

```
import internal_types;
import logical_type;
import data_type;
```

[↑ Back to docs](ivf_index_storage_cppm_docs.md)


## M

### `Make`

```
    static std::unique_ptr<IVF_Parts_Storage>
    Make(u32 embedding_dimension, u32 centroids_num, EmbeddingDataType embedding_data_type, const IndexI...
```

[↑ Back to docs](ivf_index_storage_cppm_docs.md)

### `MemoryUsed`

```
    std::pair<u32, const f32 *> GetCentroidDataForMetric(const KnnDistanceBase1 *knn_distance) const;
    inline size_t MemoryUsed() const { return si...
```

[↑ Back to docs](ivf_index_storage_cppm_docs.md)

### `may`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](ivf_index_storage_cppm_docs.md)

### `mem_data`

```

    void GetMemData(IVF_Index_Storage &&mem_data);
    void Save(LocalFileHandle &file_handle) const;
```

[↑ Back to docs](ivf_index_storage_cppm_docs.md)

### `mem_decreased`

```
    void IncreaseMemoryUsage(size_t mem_usage) { memory_used_ += mem_usage; }
    void DecMemUsed(size_t mem_decreased) { memory_used_ -= mem_decrease...
```

[↑ Back to docs](ivf_index_storage_cppm_docs.md)

### `mem_usage`

```
protected:
    void IncreaseMemoryUsage(size_t mem_usage) { memory_used_ += mem_usage; }
    void DecMemUsed(size_t mem_decreased) { memory_used_ -= m...
```

[↑ Back to docs](ivf_index_storage_cppm_docs.md)

### `memory_used_`

```
    const u32 centroids_num_ = 0;
    size_t memory_used_ = 0;

```

[↑ Back to docs](ivf_index_storage_cppm_docs.md)

### `module`

```

export module infinity_core:ivf_index_storage;

```

[↑ Back to docs](ivf_index_storage_cppm_docs.md)

### `multi_vector_ptr`

```
    void AddEmbeddingBatch(const SegmentOffset *segment_offset_ptr, const void *embedding_ptr, u32 embedding_num);
    void AddMultiVector(SegmentOffs...
```

[↑ Back to docs](ivf_index_storage_cppm_docs.md)

### `mutable`

```
    std::vector<f32> centroids_data_ = {};
    mutable std::vector<f32> normalized_centroids_data_cache_ = {};

```

[↑ Back to docs](ivf_index_storage_cppm_docs.md)


## N

### `namespace`

```

namespace infinity {

```

[↑ Back to docs](ivf_index_storage_cppm_docs.md)

### `nodiscard`

```
    Make(u32 embedding_dimension, u32 centroids_num, EmbeddingDataType embedding_data_type, const IndexIVFStorageOption &ivf_storage_option);
    [[no...
```

[↑ Back to docs](ivf_index_storage_cppm_docs.md)

### `normalized_centroids_data_cache_`

```
    std::vector<f32> centroids_data_ = {};
    mutable std::vector<f32> normalized_centroids_data_cache_ = {};

```

[↑ Back to docs](ivf_index_storage_cppm_docs.md)

### `not`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](ivf_index_storage_cppm_docs.md)

### `nprobe`

```
                     EmbeddingDataType query_element_type,
                     u32 nprobe,
                     const std::function<bool(SegmentOffse...
```

[↑ Back to docs](ivf_index_storage_cppm_docs.md)


## O

### `obtain`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](ivf_index_storage_cppm_docs.md)

### `operator`

```
        case EmbeddingDataType::kElemUInt8: {
            return func.template operator()<EmbeddingDataType::kElemUInt8>();
        }
```

[↑ Back to docs](ivf_index_storage_cppm_docs.md)

### `org`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](ivf_index_storage_cppm_docs.md)


## P

### `pair`

```
    void Load(LocalFileHandle &file_handle);
    std::pair<u32, const f32 *> GetCentroidDataForMetric(const KnnDistanceBase1 *knn_distance) const;
   ...
```

[↑ Back to docs](ivf_index_storage_cppm_docs.md)

### `part_id`

```
    virtual void
    AppendOneEmbedding(u32 part_id, const void *embedding_ptr, SegmentOffset segment_offset, const IVF_Centroids_Storage *ivf_centroi...
```

[↑ Back to docs](ivf_index_storage_cppm_docs.md)

### `part_ids`

```

    virtual void SearchIndex(const std::vector<u32> &part_ids,
                             const IVF_Index_Storage *ivf_index_storage,
```

[↑ Back to docs](ivf_index_storage_cppm_docs.md)

### `permissions`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](ivf_index_storage_cppm_docs.md)

### `private`

```

private:
    template <EmbeddingDataType embedding_data_type>
```

[↑ Back to docs](ivf_index_storage_cppm_docs.md)

### `protected`

```

protected:
    void IncreaseMemoryUsage(size_t mem_usage) { memory_used_ += mem_usage; }
```

[↑ Back to docs](ivf_index_storage_cppm_docs.md)

### `public`

```

public:
    IVF_Centroids_Storage() = default;
```

[↑ Back to docs](ivf_index_storage_cppm_docs.md)


## Q

### `query_element_type`

```
                             const void *query_ptr,
                             EmbeddingDataType query_element_type,
                             co...
```

[↑ Back to docs](ivf_index_storage_cppm_docs.md)

### `query_ptr`

```
                             const KnnDistanceBase1 *knn_distance,
                             const void *query_ptr,
                             Em...
```

[↑ Back to docs](ivf_index_storage_cppm_docs.md)


## R

### `required`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](ivf_index_storage_cppm_docs.md)

### `reserved`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](ivf_index_storage_cppm_docs.md)

### `return`

```
    IVF_Centroids_Storage(u32 embedding_dimension, u32 centroids_num, std::vector<f32> &&centroids_data);
    const f32 *data() const { return centroi...
```

[↑ Back to docs](ivf_index_storage_cppm_docs.md)

### `rights`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](ivf_index_storage_cppm_docs.md)

### `row_count_`

```
    const u32 embedding_dimension_ = 0;
    u32 row_count_ = 0;
    u32 embedding_count_ = 0;
```

[↑ Back to docs](ivf_index_storage_cppm_docs.md)

### `row_memory_cost_`

```
    void DecMemUsed(size_t mem_decreased) { memory_used_ -= mem_decreased; }
    size_t row_memory_cost_ = 0;
    explicit IVF_Parts_Storage(const u32...
```

[↑ Back to docs](ivf_index_storage_cppm_docs.md)


## S

### `Save`

```
    u32 centroids_num() const { return centroids_num_; }
    void Save(LocalFileHandle &file_handle) const;
    void Load(LocalFileHandle &file_handle...
```

[↑ Back to docs](ivf_index_storage_cppm_docs.md)

### `SearchIndex`

```

    virtual void SearchIndex(const std::vector<u32> &part_ids,
                             const IVF_Index_Storage *ivf_index_storage,
```

[↑ Back to docs](ivf_index_storage_cppm_docs.md)

### `See`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](ivf_index_storage_cppm_docs.md)

### `SegmentOffset`

```
    virtual void
    AppendOneEmbedding(u32 part_id, const void *embedding_ptr, SegmentOffset segment_offset, const IVF_Centroids_Storage *ivf_centroi...
```

[↑ Back to docs](ivf_index_storage_cppm_docs.md)

### `satisfy_filter_func`

```
                             EmbeddingDataType query_element_type,
                             const std::function<bool(SegmentOffset)> &satisfy_filt...
```

[↑ Back to docs](ivf_index_storage_cppm_docs.md)

### `segment_offset`

```
    virtual void
    AppendOneEmbedding(u32 part_id, const void *embedding_ptr, SegmentOffset segment_offset, const IVF_Centroids_Storage *ivf_centroi...
```

[↑ Back to docs](ivf_index_storage_cppm_docs.md)

### `segment_offset_ptr`

```
    void AddEmbeddingBatch(SegmentOffset start_segment_offset, const void *embedding_ptr, u32 embedding_num);
    void AddEmbeddingBatch(const Segment...
```

[↑ Back to docs](ivf_index_storage_cppm_docs.md)

### `size`

```
    std::pair<u32, const f32 *> GetCentroidDataForMetric(const KnnDistanceBase1 *knn_distance) const;
    inline size_t MemoryUsed() const { return si...
```

[↑ Back to docs](ivf_index_storage_cppm_docs.md)

### `size_t`

```
    std::pair<u32, const f32 *> GetCentroidDataForMetric(const KnnDistanceBase1 *knn_distance) const;
    inline size_t MemoryUsed() const { return si...
```

[↑ Back to docs](ivf_index_storage_cppm_docs.md)

### `sizeof`

```
    std::pair<u32, const f32 *> GetCentroidDataForMetric(const KnnDistanceBase1 *knn_distance) const;
    inline size_t MemoryUsed() const { return si...
```

[↑ Back to docs](ivf_index_storage_cppm_docs.md)

### `software`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](ivf_index_storage_cppm_docs.md)

### `specific`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](ivf_index_storage_cppm_docs.md)

### `start_segment_offset`

```
    void AddEmbedding(SegmentOffset segment_offset, const void *embedding_ptr);
    void AddEmbeddingBatch(SegmentOffset start_segment_offset, const v...
```

[↑ Back to docs](ivf_index_storage_cppm_docs.md)

### `static`

```
    virtual ~IVF_Parts_Storage() = default;
    static std::unique_ptr<IVF_Parts_Storage>
    Make(u32 embedding_dimension, u32 centroids_num, Embeddi...
```

[↑ Back to docs](ivf_index_storage_cppm_docs.md)

### `std`

```
    u32 centroids_num_ = 0;
    std::vector<f32> centroids_data_ = {};
    mutable std::vector<f32> normalized_centroids_data_cache_ = {};
```

[↑ Back to docs](ivf_index_storage_cppm_docs.md)

### `switch`

```
inline auto ApplyEmbeddingDataTypeToFunc(const EmbeddingDataType embedding_data_type, auto func, auto default_f) {
    switch (embedding_data_type) {
...
```

[↑ Back to docs](ivf_index_storage_cppm_docs.md)


## T

### `Train`

```

    virtual void Train(u32 training_embedding_num, const f32 *training_data, const IVF_Centroids_Storage *ivf_centroids_storage) = 0;
    void Append...
```

[↑ Back to docs](ivf_index_storage_cppm_docs.md)

### `template`

```
private:
    template <EmbeddingDataType embedding_data_type>
    void AddEmbeddingT(SegmentOffset segment_offset, const EmbeddingDataTypeToCppTypeT<e...
```

[↑ Back to docs](ivf_index_storage_cppm_docs.md)

### `the`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](ivf_index_storage_cppm_docs.md)

### `this`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](ivf_index_storage_cppm_docs.md)

### `training_data`

```

    virtual void Train(u32 training_embedding_num, const f32 *training_data, const IVF_Centroids_Storage *ivf_centroids_storage) = 0;
    void Append...
```

[↑ Back to docs](ivf_index_storage_cppm_docs.md)

### `training_embedding_num`

```

    virtual void Train(u32 training_embedding_num, const f32 *training_data, const IVF_Centroids_Storage *ivf_centroids_storage) = 0;
    void Append...
```

[↑ Back to docs](ivf_index_storage_cppm_docs.md)

### `type`

```

import internal_types;
import logical_type;
```

[↑ Back to docs](ivf_index_storage_cppm_docs.md)


## U

### `Unless`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](ivf_index_storage_cppm_docs.md)

### `UnrecoverableError`

```
        default: {
            UnrecoverableError("Unsupported embedding data type");
            return default_f();
```

[↑ Back to docs](ivf_index_storage_cppm_docs.md)

### `Unsupported`

```
        default: {
            UnrecoverableError("Unsupported embedding data type");
            return default_f();
```

[↑ Back to docs](ivf_index_storage_cppm_docs.md)

### `u32`

```
class IVF_Centroids_Storage {
    u32 embedding_dimension_ = 0;
    u32 centroids_num_ = 0;
```

[↑ Back to docs](ivf_index_storage_cppm_docs.md)

### `under`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](ivf_index_storage_cppm_docs.md)

### `unique_ptr`

```
    virtual ~IVF_Parts_Storage() = default;
    static std::unique_ptr<IVF_Parts_Storage>
    Make(u32 embedding_dimension, u32 centroids_num, Embeddi...
```

[↑ Back to docs](ivf_index_storage_cppm_docs.md)

### `use`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](ivf_index_storage_cppm_docs.md)


## V

### `Version`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](ivf_index_storage_cppm_docs.md)

### `vector`

```
    u32 centroids_num_ = 0;
    std::vector<f32> centroids_data_ = {};
    mutable std::vector<f32> normalized_centroids_data_cache_ = {};
```

[↑ Back to docs](ivf_index_storage_cppm_docs.md)

### `virtual`

```
        : embedding_dimension_(embedding_dimension), centroids_num_(centroids_num) {}
    virtual void
    AppendOneEmbedding(u32 part_id, const void ...
```

[↑ Back to docs](ivf_index_storage_cppm_docs.md)

### `void`

```
    u32 centroids_num() const { return centroids_num_; }
    void Save(LocalFileHandle &file_handle) const;
    void Load(LocalFileHandle &file_handle...
```

[↑ Back to docs](ivf_index_storage_cppm_docs.md)


## W

### `WARRANTIES`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](ivf_index_storage_cppm_docs.md)

### `WITHOUT`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](ivf_index_storage_cppm_docs.md)

### `with`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](ivf_index_storage_cppm_docs.md)

### `writing`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](ivf_index_storage_cppm_docs.md)

### `www`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](ivf_index_storage_cppm_docs.md)


## Y

### `You`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](ivf_index_storage_cppm_docs.md)

### `you`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](ivf_index_storage_cppm_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
