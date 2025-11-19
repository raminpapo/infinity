# Keywords Index: ivf_index_data_in_mem_impl.cpp

**Source:** `src/storage/knn_index/knn_ivf/ivf_index_data_in_mem_impl.cpp`
**Total Keywords:** 292

---


## A

### `ANY`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](ivf_index_data_in_mem_impl_cpp_docs.md)

### `AddEmbeddingBatch`

```
                const auto *column_embedding_ptr = reinterpret_cast<const ColumnEmbeddingElementT *>(column_vector.data());
                ivf_index_...
```

[↑ Back to docs](ivf_index_data_in_mem_impl_cpp_docs.md)

### `AddMultiVector`

```
                    auto [raw_data, embedding_num] = column_vector.GetMultiVectorRaw(row_offset + i);
                    ivf_index_storage_->AddMulti...
```

[↑ Back to docs](ivf_index_data_in_mem_impl_cpp_docs.md)

### `All`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](ivf_index_data_in_mem_impl_cpp_docs.md)

### `Already`

```
        if (have_ivf_index_.test(std::memory_order_acquire)) {
            UnrecoverableError("Already have index");
        }
```

[↑ Back to docs](ivf_index_data_in_mem_impl_cpp_docs.md)

### `Apache`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](ivf_index_data_in_mem_impl_cpp_docs.md)

### `add_result_func`

```
                          const std::function<bool(SegmentOffset)> &satisfy_filter_func,
                          const std::function<void(f32, Segme...
```

[↑ Back to docs](ivf_index_data_in_mem_impl_cpp_docs.md)

### `agreed`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](ivf_index_data_in_mem_impl_cpp_docs.md)

### `and`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](ivf_index_data_in_mem_impl_cpp_docs.md)

### `apache`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](ivf_index_data_in_mem_impl_cpp_docs.md)

### `applicable`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](ivf_index_data_in_mem_impl_cpp_docs.md)

### `apply`

```
    }
    UnrecoverableError("IVFIndex can only apply to Embedding and multi-vector column");
    return {};
```

[↑ Back to docs](ivf_index_data_in_mem_impl_cpp_docs.md)

### `auto`

```
    MemIndexTracerInfo GetInfo() const override {
        const auto mem = MemoryUsed();
        return MemIndexTracerInfo(std::make_shared<std::strin...
```

[↑ Back to docs](ivf_index_data_in_mem_impl_cpp_docs.md)


## B

### `BASIS`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](ivf_index_data_in_mem_impl_cpp_docs.md)

### `BFloat16T`

```
        auto ReturnT = [&]<EmbeddingDataType query_element_type> {
            if constexpr ((query_element_type == EmbeddingDataType::kElemFloat && I...
```

[↑ Back to docs](ivf_index_data_in_mem_impl_cpp_docs.md)

### `BlockOffset`

```
    void
    InsertBlockData(const SegmentOffset block_offset, const ColumnVector &column_vector, BlockOffset row_offset, BlockOffset row_count) overr...
```

[↑ Back to docs](ivf_index_data_in_mem_impl_cpp_docs.md)

### `BufferHandle`

```
        }
        BufferHandle handle = buffer_obj->Load();
        auto *data_ptr = static_cast<IVFIndexInChunk *>(handle.GetDataMut());
```

[↑ Back to docs](ivf_index_data_in_mem_impl_cpp_docs.md)

### `BufferObj`

```

    void Dump(BufferObj *buffer_obj, size_t *p_dump_size) override {
        std::unique_lock lock(rw_mutex_);
```

[↑ Back to docs](ivf_index_data_in_mem_impl_cpp_docs.md)

### `BuildIndex`

```
            if (input_embedding_count_ >= build_index_bar_embedding_num_) {
                BuildIndex();
            }
```

[↑ Back to docs](ivf_index_data_in_mem_impl_cpp_docs.md)

### `base_memindex`

```
import :ivf_index_util_func;
import :base_memindex;
import :memindex_tracer;
```

[↑ Back to docs](ivf_index_data_in_mem_impl_cpp_docs.md)

### `begin`

```

IVFIndexInMem::IVFIndexInMem(const RowID begin_row_id,
                             const IndexIVFOption &ivf_option,
```

[↑ Back to docs](ivf_index_data_in_mem_impl_cpp_docs.md)

### `begin_row_id`

```

IVFIndexInMem::IVFIndexInMem(const RowID begin_row_id,
                             const IndexIVFOption &ivf_option,
```

[↑ Back to docs](ivf_index_data_in_mem_impl_cpp_docs.md)

### `begin_row_id_`

```
                             const u32 embedding_dimension)
    : begin_row_id_{begin_row_id},
      ivf_index_storage_{new IVF_Index_Storage(ivf_opti...
```

[↑ Back to docs](ivf_index_data_in_mem_impl_cpp_docs.md)

### `block_offset`

```
    void
    InsertBlockData(const SegmentOffset block_offset, const ColumnVector &column_vector, BlockOffset row_offset, BlockOffset row_count) overr...
```

[↑ Back to docs](ivf_index_data_in_mem_impl_cpp_docs.md)

### `bool`

```
                          const EmbeddingDataType query_element_type,
                          const std::function<bool(SegmentOffset)> &satisfy_filt...
```

[↑ Back to docs](ivf_index_data_in_mem_impl_cpp_docs.md)

### `buffer_handle`

```
import :ivf_index_data;
import :buffer_handle;
import :knn_scan_data;
```

[↑ Back to docs](ivf_index_data_in_mem_impl_cpp_docs.md)

### `buffer_manager`

```
import :ivf_index_storage;
import :buffer_manager;
import :index_base;
```

[↑ Back to docs](ivf_index_data_in_mem_impl_cpp_docs.md)

### `buffer_obj`

```
import :infinity_context;
import :buffer_obj;

```

[↑ Back to docs](ivf_index_data_in_mem_impl_cpp_docs.md)

### `build_index_bar_embedding_num_`

```
    InMemStorage<column_logical_type, embedding_data_type> in_mem_storage_;
    u32 build_index_bar_embedding_num_ = 0;

```

[↑ Back to docs](ivf_index_data_in_mem_impl_cpp_docs.md)


## C

### `CONDITIONS`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](ivf_index_data_in_mem_impl_cpp_docs.md)

### `Calculate`

```
                auto [calc_ptr, _] = GetSearchCalcPtr<QueryDataType>(mv_ptr, mv_num * embedding_dimension());
                auto dists = knn_distanc...
```

[↑ Back to docs](ivf_index_data_in_mem_impl_cpp_docs.md)

### `ChunkIndexMetaInfo`

```

const ChunkIndexMetaInfo IVFIndexInMem::GetChunkIndexMetaInfo() const { return ChunkIndexMetaInfo{"", begin_row_id_, input_row_count_, 0, 0}; }

```

[↑ Back to docs](ivf_index_data_in_mem_impl_cpp_docs.md)

### `ColumnDef`

```

std::shared_ptr<IVFIndexInMem> IVFIndexInMem::NewIVFIndexInMem(const ColumnDef *column_def, const IndexBase *index_base, const RowID begin_row_id) {
...
```

[↑ Back to docs](ivf_index_data_in_mem_impl_cpp_docs.md)

### `ColumnEmbeddingElementT`

```
struct InMemStorage<LogicalType::kEmbedding, embedding_data_type> {
    using ColumnEmbeddingElementT = EmbeddingDataTypeToCppTypeT<embedding_data_typ...
```

[↑ Back to docs](ivf_index_data_in_mem_impl_cpp_docs.md)

### `ColumnVector`

```
    void
    InsertBlockData(const SegmentOffset block_offset, const ColumnVector &column_vector, BlockOffset row_offset, BlockOffset row_count) overr...
```

[↑ Back to docs](ivf_index_data_in_mem_impl_cpp_docs.md)

### `Copyright`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](ivf_index_data_in_mem_impl_cpp_docs.md)

### `calc_ptr`

```
                auto v_ptr = in_mem_storage_.raw_source_data_.data() + i * embedding_dimension();
                auto [calc_ptr, _] = GetSearchCalcPt...
```

[↑ Back to docs](ivf_index_data_in_mem_impl_cpp_docs.md)

### `can`

```
import :buffer_handle;
import :knn_scan_data;
import :ivf_index_util_func;
```

[↑ Back to docs](ivf_index_data_in_mem_impl_cpp_docs.md)

### `case`

```
        switch (query_element_type) {
            case EmbeddingDataType::kElemFloat: {
                return ReturnT.template operator()<EmbeddingDa...
```

[↑ Back to docs](ivf_index_data_in_mem_impl_cpp_docs.md)

### `ceil`

```
        const auto mid = this->ivf_option().centroid_option_.centroids_num_ratio_ * this->ivf_option().centroid_option_.min_points_per_centroid_;
    ...
```

[↑ Back to docs](ivf_index_data_in_mem_impl_cpp_docs.md)

### `centroid_option_`

```
        : IVFIndexInMem(begin_row_id, ivf_option, column_logical_type, embedding_data_type, embedding_dimension) {
        const auto mid = this->ivf_...
```

[↑ Back to docs](ivf_index_data_in_mem_impl_cpp_docs.md)

### `centroids_num_ratio_`

```
        : IVFIndexInMem(begin_row_id, ivf_option, column_logical_type, embedding_data_type, embedding_dimension) {
        const auto mid = this->ivf_...
```

[↑ Back to docs](ivf_index_data_in_mem_impl_cpp_docs.md)

### `class`

```
template <LogicalType column_logical_type, EmbeddingDataType embedding_data_type>
class IVFIndexInMemT final : public IVFIndexInMem {
    using Column...
```

[↑ Back to docs](ivf_index_data_in_mem_impl_cpp_docs.md)

### `column`

```
import :search_top_1;
import :column_vector;
import :ivf_index_data;
```

[↑ Back to docs](ivf_index_data_in_mem_impl_cpp_docs.md)

### `column_data_type`

```
std::shared_ptr<IVFIndexInMem>
GetNewIVFIndexInMem(const DataType *column_data_type, const RowID begin_row_id, const IndexIVFOption &index_ivf_option)...
```

[↑ Back to docs](ivf_index_data_in_mem_impl_cpp_docs.md)

### `column_def`

```
import data_type;
import column_def;
import internal_types;
```

[↑ Back to docs](ivf_index_data_in_mem_impl_cpp_docs.md)

### `column_embedding_ptr`

```
            if constexpr (column_logical_type == LogicalType::kEmbedding) {
                const auto *column_embedding_ptr = reinterpret_cast<const ...
```

[↑ Back to docs](ivf_index_data_in_mem_impl_cpp_docs.md)

### `column_logical_type`

```
                             const IndexIVFOption &ivf_option,
                             const LogicalType column_logical_type,
                   ...
```

[↑ Back to docs](ivf_index_data_in_mem_impl_cpp_docs.md)

### `column_vector`

```
import :search_top_1;
import :column_vector;
import :ivf_index_data;
```

[↑ Back to docs](ivf_index_data_in_mem_impl_cpp_docs.md)

### `compliance`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](ivf_index_data_in_mem_impl_cpp_docs.md)

### `const`

```

IVFIndexInMem::IVFIndexInMem(const RowID begin_row_id,
                             const IndexIVFOption &ivf_option,
```

[↑ Back to docs](ivf_index_data_in_mem_impl_cpp_docs.md)

### `constexpr`

```
        if (have_ivf_index_.test(std::memory_order_acquire)) {
            if constexpr (column_logical_type == LogicalType::kEmbedding) {
           ...
```

[↑ Back to docs](ivf_index_data_in_mem_impl_cpp_docs.md)

### `continue`

```
                if (!satisfy_filter_func(segment_offset)) {
                    continue;
                }
```

[↑ Back to docs](ivf_index_data_in_mem_impl_cpp_docs.md)

### `copy`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](ivf_index_data_in_mem_impl_cpp_docs.md)


## D

### `DataType`

```
                             const LogicalType column_logical_type,
                             const EmbeddingDataType embedding_data_type,
        ...
```

[↑ Back to docs](ivf_index_data_in_mem_impl_cpp_docs.md)

### `DecreaseMemoryUsageBase`

```
        size_t mem_used = MemoryUsed();
        DecreaseMemoryUsageBase(mem_used);
    }
```

[↑ Back to docs](ivf_index_data_in_mem_impl_cpp_docs.md)

### `Dimension`

```
                                                                                          index_ivf_option,
                                          ...
```

[↑ Back to docs](ivf_index_data_in_mem_impl_cpp_docs.md)

### `Dump`

```

    void Dump(BufferObj *buffer_obj, size_t *p_dump_size) override {
        std::unique_lock lock(rw_mutex_);
```

[↑ Back to docs](ivf_index_data_in_mem_impl_cpp_docs.md)

### `data`

```

module infinity_core:ivf_index_data_in_mem.impl;

```

[↑ Back to docs](ivf_index_data_in_mem_impl_cpp_docs.md)

### `data_ptr`

```
        BufferHandle handle = buffer_obj->Load();
        auto *data_ptr = static_cast<IVFIndexInChunk *>(handle.GetDataMut());
        data_ptr->GetM...
```

[↑ Back to docs](ivf_index_data_in_mem_impl_cpp_docs.md)

### `data_type`

```
import logical_type;
import data_type;
import column_def;
```

[↑ Back to docs](ivf_index_data_in_mem_impl_cpp_docs.md)

### `db_name_`

```
                                  std::make_shared<std::string>(table_name_),
                                  std::make_shared<std::string>(db_name_...
```

[↑ Back to docs](ivf_index_data_in_mem_impl_cpp_docs.md)

### `default`

```
            }
            default: {
                UnrecoverableError("Invalid EmbeddingDataType");
```

[↑ Back to docs](ivf_index_data_in_mem_impl_cpp_docs.md)

### `delete`

```
    if (own_ivf_index_storage_) {
        delete ivf_index_storage_;
    }
```

[↑ Back to docs](ivf_index_data_in_mem_impl_cpp_docs.md)

### `dist_func`

```
        if constexpr (column_logical_type == LogicalType::kEmbedding) {
            auto dist_func = knn_distance_1->dist_func_;
            for (u32 ...
```

[↑ Back to docs](ivf_index_data_in_mem_impl_cpp_docs.md)

### `dist_func_`

```
        if constexpr (column_logical_type == LogicalType::kEmbedding) {
            auto dist_func = knn_distance_1->dist_func_;
            for (u32 ...
```

[↑ Back to docs](ivf_index_data_in_mem_impl_cpp_docs.md)

### `distributed`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](ivf_index_data_in_mem_impl_cpp_docs.md)

### `dists`

```
                auto [calc_ptr, _] = GetSearchCalcPtr<QueryDataType>(mv_ptr, mv_num * embedding_dimension());
                auto dists = knn_distanc...
```

[↑ Back to docs](ivf_index_data_in_mem_impl_cpp_docs.md)

### `dump_handle_`

```
        own_ivf_index_storage_ = false;
        dump_handle_ = std::move(handle);
    }
```

[↑ Back to docs](ivf_index_data_in_mem_impl_cpp_docs.md)

### `dump_size`

```

    void Dump(BufferObj *buffer_obj, size_t *p_dump_size) override {
        std::unique_lock lock(rw_mutex_);
```

[↑ Back to docs](ivf_index_data_in_mem_impl_cpp_docs.md)

### `dynamic_cast`

```
        using QueryDataType = EmbeddingDataTypeToCppTypeT<query_element_type>;
        auto knn_distance_1 = dynamic_cast<const KnnDistance1<QueryData...
```

[↑ Back to docs](ivf_index_data_in_mem_impl_cpp_docs.md)


## E

### `Embedding`

```
                             const LogicalType column_logical_type,
                             const EmbeddingDataType embedding_data_type,
        ...
```

[↑ Back to docs](ivf_index_data_in_mem_impl_cpp_docs.md)

### `EmbeddingDataType`

```
                             const LogicalType column_logical_type,
                             const EmbeddingDataType embedding_data_type,
        ...
```

[↑ Back to docs](ivf_index_data_in_mem_impl_cpp_docs.md)

### `EmbeddingDataTypeToCppTypeT`

```
struct InMemStorage<LogicalType::kEmbedding, embedding_data_type> {
    using ColumnEmbeddingElementT = EmbeddingDataTypeToCppTypeT<embedding_data_typ...
```

[↑ Back to docs](ivf_index_data_in_mem_impl_cpp_docs.md)

### `EmbeddingInfo`

```
GetNewIVFIndexInMem(const DataType *column_data_type, const RowID begin_row_id, const IndexIVFOption &index_ivf_option) {
    const auto *embedding_in...
```

[↑ Back to docs](ivf_index_data_in_mem_impl_cpp_docs.md)

### `either`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](ivf_index_data_in_mem_impl_cpp_docs.md)

### `element`

```
                          const void *query_ptr,
                          const EmbeddingDataType query_element_type,
                          const...
```

[↑ Back to docs](ivf_index_data_in_mem_impl_cpp_docs.md)

### `else`

```
            return ivf_index_storage_->MemoryUsed();
        } else {
            return in_mem_storage_.MemoryUsed();
```

[↑ Back to docs](ivf_index_data_in_mem_impl_cpp_docs.md)

### `embedding`

```

import embedding_info;
import logical_type;
```

[↑ Back to docs](ivf_index_data_in_mem_impl_cpp_docs.md)

### `embedding_data_type`

```
                             const LogicalType column_logical_type,
                             const EmbeddingDataType embedding_data_type,
        ...
```

[↑ Back to docs](ivf_index_data_in_mem_impl_cpp_docs.md)

### `embedding_dimension`

```
                             const EmbeddingDataType embedding_data_type,
                             const u32 embedding_dimension)
    : begin_row_...
```

[↑ Back to docs](ivf_index_data_in_mem_impl_cpp_docs.md)

### `embedding_info`

```

import embedding_info;
import logical_type;
```

[↑ Back to docs](ivf_index_data_in_mem_impl_cpp_docs.md)

### `embedding_info_ptr`

```
GetNewIVFIndexInMem(const DataType *column_data_type, const RowID begin_row_id, const IndexIVFOption &index_ivf_option) {
    const auto *embedding_in...
```

[↑ Back to docs](ivf_index_data_in_mem_impl_cpp_docs.md)

### `embedding_num`

```
    std::vector<u32> multi_vector_data_start_pos_{};
    std::vector<u32> multi_vector_embedding_num_{};
    size_t MemoryUsed() const {
```

[↑ Back to docs](ivf_index_data_in_mem_impl_cpp_docs.md)

### `end`

```
                const auto *column_embedding_ptr = reinterpret_cast<const ColumnEmbeddingElementT *>(column_vector.data());
                in_mem_sto...
```

[↑ Back to docs](ivf_index_data_in_mem_impl_cpp_docs.md)

### `except`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](ivf_index_data_in_mem_impl_cpp_docs.md)

### `express`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](ivf_index_data_in_mem_impl_cpp_docs.md)


## F

### `Float16T`

```
        auto ReturnT = [&]<EmbeddingDataType query_element_type> {
            if constexpr ((query_element_type == EmbeddingDataType::kElemFloat && I...
```

[↑ Back to docs](ivf_index_data_in_mem_impl_cpp_docs.md)

### `f32`

```
        {
            // train by f32
            const auto [train_ptr, _] = GetF32Ptr(in_mem_storage_.raw_source_data_.data(), in_mem_storage_.raw_s...
```

[↑ Back to docs](ivf_index_data_in_mem_impl_cpp_docs.md)

### `f64`

```
        auto ReturnT = [&]<EmbeddingDataType query_element_type> {
            if constexpr ((query_element_type == EmbeddingDataType::kElemFloat && I...
```

[↑ Back to docs](ivf_index_data_in_mem_impl_cpp_docs.md)

### `false`

```
            } else {
                static_assert(false);
            }
```

[↑ Back to docs](ivf_index_data_in_mem_impl_cpp_docs.md)

### `file`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](ivf_index_data_in_mem_impl_cpp_docs.md)

### `fin`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](ivf_index_data_in_mem_impl_cpp_docs.md)

### `final`

```
template <LogicalType column_logical_type, EmbeddingDataType embedding_data_type>
class IVFIndexInMemT final : public IVFIndexInMem {
    using Column...
```

[↑ Back to docs](ivf_index_data_in_mem_impl_cpp_docs.md)

### `fmt`

```
        size_t mem2 = MemoryUsed();
        LOG_TRACE(fmt::format("ivf mem usage {} -> {}", mem1, mem2));
        IncreaseMemoryUsageBase(mem2 > mem1 ...
```

[↑ Back to docs](ivf_index_data_in_mem_impl_cpp_docs.md)

### `for`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](ivf_index_data_in_mem_impl_cpp_docs.md)

### `format`

```
        size_t mem2 = MemoryUsed();
        LOG_TRACE(fmt::format("ivf mem usage {} -> {}", mem1, mem2));
        IncreaseMemoryUsageBase(mem2 > mem1 ...
```

[↑ Back to docs](ivf_index_data_in_mem_impl_cpp_docs.md)

### `function`

```
                          const EmbeddingDataType query_element_type,
                          const std::function<bool(SegmentOffset)> &satisfy_filt...
```

[↑ Back to docs](ivf_index_data_in_mem_impl_cpp_docs.md)


## G

### `GetBeginRowID`

```

    RowID GetBeginRowID() const override { return begin_row_id_; }

```

[↑ Back to docs](ivf_index_data_in_mem_impl_cpp_docs.md)

### `GetChunkIndexMetaInfo`

```

const ChunkIndexMetaInfo IVFIndexInMem::GetChunkIndexMetaInfo() const { return ChunkIndexMetaInfo{"", begin_row_id_, input_row_count_, 0, 0}; }

```

[↑ Back to docs](ivf_index_data_in_mem_impl_cpp_docs.md)

### `GetDataMut`

```
        BufferHandle handle = buffer_obj->Load();
        auto *data_ptr = static_cast<IVFIndexInChunk *>(handle.GetDataMut());
        data_ptr->GetM...
```

[↑ Back to docs](ivf_index_data_in_mem_impl_cpp_docs.md)

### `GetF32Ptr`

```
            // train by f32
            const auto [train_ptr, _] = GetF32Ptr(in_mem_storage_.raw_source_data_.data(), in_mem_storage_.raw_source_data...
```

[↑ Back to docs](ivf_index_data_in_mem_impl_cpp_docs.md)

### `GetIVFIndexStoragePtr`

```
        delete ivf_index_storage_;
        ivf_index_storage_ = data_ptr->GetIVFIndexStoragePtr();
        own_ivf_index_storage_ = false;
```

[↑ Back to docs](ivf_index_data_in_mem_impl_cpp_docs.md)

### `GetInfo`

```

    MemIndexTracerInfo GetInfo() const override {
        const auto mem = MemoryUsed();
```

[↑ Back to docs](ivf_index_data_in_mem_impl_cpp_docs.md)

### `GetInputRowCount`

```

u32 IVFIndexInMem::GetInputRowCount() const {
    std::shared_lock lock(rw_mutex_);
```

[↑ Back to docs](ivf_index_data_in_mem_impl_cpp_docs.md)

### `GetMemData`

```
        auto *data_ptr = static_cast<IVFIndexInChunk *>(handle.GetDataMut());
        data_ptr->GetMemData(std::move(*ivf_index_storage_));
        de...
```

[↑ Back to docs](ivf_index_data_in_mem_impl_cpp_docs.md)

### `GetMultiVectorRaw`

```
                for (u32 i = 0; i < row_count; ++i) {
                    auto [raw_data, embedding_num] = column_vector.GetMultiVectorRaw(row_offset ...
```

[↑ Back to docs](ivf_index_data_in_mem_impl_cpp_docs.md)

### `GetNewIVFIndexInMem`

```
std::shared_ptr<IVFIndexInMem>
GetNewIVFIndexInMem(const DataType *column_data_type, const RowID begin_row_id, const IndexIVFOption &index_ivf_option)...
```

[↑ Back to docs](ivf_index_data_in_mem_impl_cpp_docs.md)

### `GetResult`

```
    const auto *embedding_info_ptr = static_cast<const EmbeddingInfo *>(column_data_type->type_info().get());
    auto GetResult = [&]<EmbeddingDataTy...
```

[↑ Back to docs](ivf_index_data_in_mem_impl_cpp_docs.md)

### `GetRowCount`

```

    u32 GetRowCount() const override { return input_row_count_; }

```

[↑ Back to docs](ivf_index_data_in_mem_impl_cpp_docs.md)

### `GetSearchCalcPtr`

```
                auto v_ptr = in_mem_storage_.raw_source_data_.data() + i * embedding_dimension();
                auto [calc_ptr, _] = GetSearchCalcPt...
```

[↑ Back to docs](ivf_index_data_in_mem_impl_cpp_docs.md)

### `get`

```
GetNewIVFIndexInMem(const DataType *column_data_type, const RowID begin_row_id, const IndexIVFOption &index_ivf_option) {
    const auto *embedding_in...
```

[↑ Back to docs](ivf_index_data_in_mem_impl_cpp_docs.md)

### `governing`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](ivf_index_data_in_mem_impl_cpp_docs.md)


## H

### `handle`

```
import :ivf_index_data;
import :buffer_handle;
import :knn_scan_data;
```

[↑ Back to docs](ivf_index_data_in_mem_impl_cpp_docs.md)

### `have`

```
    size_t MemoryUsed() const override {
        if (have_ivf_index_.test(std::memory_order_acquire)) {
            return ivf_index_storage_->MemoryU...
```

[↑ Back to docs](ivf_index_data_in_mem_impl_cpp_docs.md)

### `have_ivf_index_`

```
    size_t MemoryUsed() const override {
        if (have_ivf_index_.test(std::memory_order_acquire)) {
            return ivf_index_storage_->MemoryU...
```

[↑ Back to docs](ivf_index_data_in_mem_impl_cpp_docs.md)

### `https`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](ivf_index_data_in_mem_impl_cpp_docs.md)


## I

### `IVF`

```

IVFIndexInMem::IVFIndexInMem(const RowID begin_row_id,
                             const IndexIVFOption &ivf_option,
```

[↑ Back to docs](ivf_index_data_in_mem_impl_cpp_docs.md)

### `IVFIndex`

```

IVFIndexInMem::IVFIndexInMem(const RowID begin_row_id,
                             const IndexIVFOption &ivf_option,
```

[↑ Back to docs](ivf_index_data_in_mem_impl_cpp_docs.md)

### `IVFIndexInChunk`

```
        BufferHandle handle = buffer_obj->Load();
        auto *data_ptr = static_cast<IVFIndexInChunk *>(handle.GetDataMut());
        data_ptr->GetM...
```

[↑ Back to docs](ivf_index_data_in_mem_impl_cpp_docs.md)

### `IVFIndexInMem`

```

IVFIndexInMem::IVFIndexInMem(const RowID begin_row_id,
                             const IndexIVFOption &ivf_option,
```

[↑ Back to docs](ivf_index_data_in_mem_impl_cpp_docs.md)

### `IVFIndexInMemT`

```
template <LogicalType column_logical_type, EmbeddingDataType embedding_data_type>
class IVFIndexInMemT final : public IVFIndexInMem {
    using Column...
```

[↑ Back to docs](ivf_index_data_in_mem_impl_cpp_docs.md)

### `IVF_Index_Storage`

```
    : begin_row_id_{begin_row_id},
      ivf_index_storage_{new IVF_Index_Storage(ivf_option, column_logical_type, embedding_data_type, embedding_dime...
```

[↑ Back to docs](ivf_index_data_in_mem_impl_cpp_docs.md)

### `InMemStorage`

```
template <LogicalType column_logical_type, EmbeddingDataType embedding_data_type>
struct InMemStorage;

```

[↑ Back to docs](ivf_index_data_in_mem_impl_cpp_docs.md)

### `Inc`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](ivf_index_data_in_mem_impl_cpp_docs.md)

### `IncreaseMemoryUsageBase`

```
        LOG_TRACE(fmt::format("ivf mem usage {} -> {}", mem1, mem2));
        IncreaseMemoryUsageBase(mem2 > mem1 ? mem2 - mem1 : 0);
    }
```

[↑ Back to docs](ivf_index_data_in_mem_impl_cpp_docs.md)

### `IndexBase`

```

std::shared_ptr<IVFIndexInMem> IVFIndexInMem::NewIVFIndexInMem(const ColumnDef *column_def, const IndexBase *index_base, const RowID begin_row_id) {
...
```

[↑ Back to docs](ivf_index_data_in_mem_impl_cpp_docs.md)

### `IndexIVF`

```
IVFIndexInMem::IVFIndexInMem(const RowID begin_row_id,
                             const IndexIVFOption &ivf_option,
                             con...
```

[↑ Back to docs](ivf_index_data_in_mem_impl_cpp_docs.md)

### `IndexIVFOption`

```
IVFIndexInMem::IVFIndexInMem(const RowID begin_row_id,
                             const IndexIVFOption &ivf_option,
                             con...
```

[↑ Back to docs](ivf_index_data_in_mem_impl_cpp_docs.md)

### `InfiniFlow`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](ivf_index_data_in_mem_impl_cpp_docs.md)

### `InsertBlockData`

```
    void
    InsertBlockData(const SegmentOffset block_offset, const ColumnVector &column_vector, BlockOffset row_offset, BlockOffset row_count) overr...
```

[↑ Back to docs](ivf_index_data_in_mem_impl_cpp_docs.md)

### `Invalid`

```
            } else {
                UnrecoverableError("Invalid Query EmbeddingDataType");
            }
```

[↑ Back to docs](ivf_index_data_in_mem_impl_cpp_docs.md)

### `IsAnyOf`

```
        auto ReturnT = [&]<EmbeddingDataType query_element_type> {
            if constexpr ((query_element_type == EmbeddingDataType::kElemFloat && I...
```

[↑ Back to docs](ivf_index_data_in_mem_impl_cpp_docs.md)

### `impl`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](ivf_index_data_in_mem_impl_cpp_docs.md)

### `implied`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](ivf_index_data_in_mem_impl_cpp_docs.md)

### `import`

```

import :ivf_index_data_in_mem;
import :ivf_index_storage;
```

[↑ Back to docs](ivf_index_data_in_mem_impl_cpp_docs.md)

### `in_mem_storage_`

```
    using ColumnEmbeddingElementT = EmbeddingDataTypeToCppTypeT<embedding_data_type>;
    InMemStorage<column_logical_type, embedding_data_type> in_me...
```

[↑ Back to docs](ivf_index_data_in_mem_impl_cpp_docs.md)

### `index`

```

module infinity_core:ivf_index_data_in_mem.impl;

```

[↑ Back to docs](ivf_index_data_in_mem_impl_cpp_docs.md)

### `index_base`

```
import :buffer_manager;
import :index_base;
import :index_ivf;
```

[↑ Back to docs](ivf_index_data_in_mem_impl_cpp_docs.md)

### `index_ivf`

```
import :index_base;
import :index_ivf;
import :infinity_exception;
```

[↑ Back to docs](ivf_index_data_in_mem_impl_cpp_docs.md)

### `index_ivf_option`

```
std::shared_ptr<IVFIndexInMem>
GetNewIVFIndexInMem(const DataType *column_data_type, const RowID begin_row_id, const IndexIVFOption &index_ivf_option)...
```

[↑ Back to docs](ivf_index_data_in_mem_impl_cpp_docs.md)

### `index_ivf_ptr`

```
std::shared_ptr<IVFIndexInMem> IVFIndexInMem::NewIVFIndexInMem(const ColumnDef *column_def, const IndexBase *index_base, const RowID begin_row_id) {
 ...
```

[↑ Back to docs](ivf_index_data_in_mem_impl_cpp_docs.md)

### `index_name_`

```
        const auto mem = MemoryUsed();
        return MemIndexTracerInfo(std::make_shared<std::string>(index_name_),
                                 ...
```

[↑ Back to docs](ivf_index_data_in_mem_impl_cpp_docs.md)

### `infinity`

```

module infinity_core:ivf_index_data_in_mem.impl;

```

[↑ Back to docs](ivf_index_data_in_mem_impl_cpp_docs.md)

### `infinity_context`

```
import :memindex_tracer;
import :infinity_context;
import :buffer_obj;
```

[↑ Back to docs](ivf_index_data_in_mem_impl_cpp_docs.md)

### `infinity_core`

```

module infinity_core:ivf_index_data_in_mem.impl;

```

[↑ Back to docs](ivf_index_data_in_mem_impl_cpp_docs.md)

### `infinity_exception`

```
import :index_ivf;
import :infinity_exception;
import :status;
```

[↑ Back to docs](ivf_index_data_in_mem_impl_cpp_docs.md)

### `input_embedding_count_`

```
                                                      row_count);
                input_embedding_count_ += row_count;
            } else if constexpr...
```

[↑ Back to docs](ivf_index_data_in_mem_impl_cpp_docs.md)

### `input_row_count_`

```
    std::shared_lock lock(rw_mutex_);
    return input_row_count_;
}
```

[↑ Back to docs](ivf_index_data_in_mem_impl_cpp_docs.md)

### `insert`

```
                const auto *column_embedding_ptr = reinterpret_cast<const ColumnEmbeddingElementT *>(column_vector.data());
                in_mem_sto...
```

[↑ Back to docs](ivf_index_data_in_mem_impl_cpp_docs.md)

### `internal_types`

```
import column_def;
import internal_types;

```

[↑ Back to docs](ivf_index_data_in_mem_impl_cpp_docs.md)

### `iota`

```
                in_mem_storage_.source_offsets_.resize(old_size + row_count);
                std::iota(in_mem_storage_.source_offsets_.begin() + old_...
```

[↑ Back to docs](ivf_index_data_in_mem_impl_cpp_docs.md)

### `ivf`

```

module infinity_core:ivf_index_data_in_mem.impl;

```

[↑ Back to docs](ivf_index_data_in_mem_impl_cpp_docs.md)

### `ivf_index_data`

```

module infinity_core:ivf_index_data_in_mem.impl;

```

[↑ Back to docs](ivf_index_data_in_mem_impl_cpp_docs.md)

### `ivf_index_data_in_mem`

```

module infinity_core:ivf_index_data_in_mem.impl;

```

[↑ Back to docs](ivf_index_data_in_mem_impl_cpp_docs.md)

### `ivf_index_storage`

```
import :ivf_index_data_in_mem;
import :ivf_index_storage;
import :buffer_manager;
```

[↑ Back to docs](ivf_index_data_in_mem_impl_cpp_docs.md)

### `ivf_index_storage_`

```
    : begin_row_id_{begin_row_id},
      ivf_index_storage_{new IVF_Index_Storage(ivf_option, column_logical_type, embedding_data_type, embedding_dime...
```

[↑ Back to docs](ivf_index_data_in_mem_impl_cpp_docs.md)

### `ivf_index_util_func`

```
import :knn_scan_data;
import :ivf_index_util_func;
import :base_memindex;
```

[↑ Back to docs](ivf_index_data_in_mem_impl_cpp_docs.md)

### `ivf_option`

```
IVFIndexInMem::IVFIndexInMem(const RowID begin_row_id,
                             const IndexIVFOption &ivf_option,
                             con...
```

[↑ Back to docs](ivf_index_data_in_mem_impl_cpp_docs.md)

### `ivf_option_`

```
    auto *index_ivf_ptr = static_cast<const IndexIVF *>(index_base);
    const auto &index_ivf_option = index_ivf_ptr->ivf_option_;
    const auto *co...
```

[↑ Back to docs](ivf_index_data_in_mem_impl_cpp_docs.md)


## K

### `KIND`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](ivf_index_data_in_mem_impl_cpp_docs.md)

### `KnnDistance1`

```
        using QueryDataType = EmbeddingDataTypeToCppTypeT<query_element_type>;
        auto knn_distance_1 = dynamic_cast<const KnnDistance1<QueryData...
```

[↑ Back to docs](ivf_index_data_in_mem_impl_cpp_docs.md)

### `KnnDistanceBase1`

```

    void SearchIndexInMem(const KnnDistanceBase1 *knn_distance,
                          const void *query_ptr,
```

[↑ Back to docs](ivf_index_data_in_mem_impl_cpp_docs.md)

### `kmeans_partition`

```
import :logger;
import :kmeans_partition;
import :search_top_1;
```

[↑ Back to docs](ivf_index_data_in_mem_impl_cpp_docs.md)

### `knn_distance`

```

    void SearchIndexInMem(const KnnDistanceBase1 *knn_distance,
                          const void *query_ptr,
```

[↑ Back to docs](ivf_index_data_in_mem_impl_cpp_docs.md)

### `knn_distance_1`

```
        using QueryDataType = EmbeddingDataTypeToCppTypeT<query_element_type>;
        auto knn_distance_1 = dynamic_cast<const KnnDistance1<QueryData...
```

[↑ Back to docs](ivf_index_data_in_mem_impl_cpp_docs.md)

### `knn_scan_data`

```
import :buffer_handle;
import :knn_scan_data;
import :ivf_index_util_func;
```

[↑ Back to docs](ivf_index_data_in_mem_impl_cpp_docs.md)


## L

### `LICENSE`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](ivf_index_data_in_mem_impl_cpp_docs.md)

### `LOG_TRACE`

```
        size_t mem2 = MemoryUsed();
        LOG_TRACE(fmt::format("ivf mem usage {} -> {}", mem1, mem2));
        IncreaseMemoryUsageBase(mem2 > mem1 ...
```

[↑ Back to docs](ivf_index_data_in_mem_impl_cpp_docs.md)

### `License`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](ivf_index_data_in_mem_impl_cpp_docs.md)

### `Licensed`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](ivf_index_data_in_mem_impl_cpp_docs.md)

### `Load`

```
        }
        BufferHandle handle = buffer_obj->Load();
        auto *data_ptr = static_cast<IVFIndexInChunk *>(handle.GetDataMut());
```

[↑ Back to docs](ivf_index_data_in_mem_impl_cpp_docs.md)

### `LogicalType`

```
                             const IndexIVFOption &ivf_option,
                             const LogicalType column_logical_type,
                   ...
```

[↑ Back to docs](ivf_index_data_in_mem_impl_cpp_docs.md)

### `language`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](ivf_index_data_in_mem_impl_cpp_docs.md)

### `law`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](ivf_index_data_in_mem_impl_cpp_docs.md)

### `licenses`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](ivf_index_data_in_mem_impl_cpp_docs.md)

### `limitations`

```
// See the License for the specific language governing permissions and
// limitations under the License.

```

[↑ Back to docs](ivf_index_data_in_mem_impl_cpp_docs.md)

### `lock`

```
u32 IVFIndexInMem::GetInputRowCount() const {
    std::shared_lock lock(rw_mutex_);
    return input_row_count_;
```

[↑ Back to docs](ivf_index_data_in_mem_impl_cpp_docs.md)

### `logger`

```
import :status;
import :logger;
import :kmeans_partition;
```

[↑ Back to docs](ivf_index_data_in_mem_impl_cpp_docs.md)

### `logical_type`

```
import embedding_info;
import logical_type;
import data_type;
```

[↑ Back to docs](ivf_index_data_in_mem_impl_cpp_docs.md)


## M

### `MemIndexTracerInfo`

```

    MemIndexTracerInfo GetInfo() const override {
        const auto mem = MemoryUsed();
```

[↑ Back to docs](ivf_index_data_in_mem_impl_cpp_docs.md)

### `MemoryUsed`

```
    std::vector<SegmentOffset> source_offsets_{};
    size_t MemoryUsed() const { return sizeof(ColumnEmbeddingElementT) * raw_source_data_.size() + s...
```

[↑ Back to docs](ivf_index_data_in_mem_impl_cpp_docs.md)

### `make_shared`

```
        const auto mem = MemoryUsed();
        return MemIndexTracerInfo(std::make_shared<std::string>(index_name_),
                                 ...
```

[↑ Back to docs](ivf_index_data_in_mem_impl_cpp_docs.md)

### `may`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](ivf_index_data_in_mem_impl_cpp_docs.md)

### `mem`

```

module infinity_core:ivf_index_data_in_mem.impl;

```

[↑ Back to docs](ivf_index_data_in_mem_impl_cpp_docs.md)

### `mem1`

```
        std::unique_lock lock(rw_mutex_);
        size_t mem1 = MemoryUsed();
        if (have_ivf_index_.test(std::memory_order_acquire)) {
```

[↑ Back to docs](ivf_index_data_in_mem_impl_cpp_docs.md)

### `mem2`

```
        }
        size_t mem2 = MemoryUsed();
        LOG_TRACE(fmt::format("ivf mem usage {} -> {}", mem1, mem2));
```

[↑ Back to docs](ivf_index_data_in_mem_impl_cpp_docs.md)

### `mem_used`

```
    ~IVFIndexInMemT() override {
        size_t mem_used = MemoryUsed();
        DecreaseMemoryUsageBase(mem_used);
```

[↑ Back to docs](ivf_index_data_in_mem_impl_cpp_docs.md)

### `memindex_tracer`

```
import :base_memindex;
import :memindex_tracer;
import :infinity_context;
```

[↑ Back to docs](ivf_index_data_in_mem_impl_cpp_docs.md)

### `memory_order_acquire`

```
    size_t MemoryUsed() const override {
        if (have_ivf_index_.test(std::memory_order_acquire)) {
            return ivf_index_storage_->MemoryU...
```

[↑ Back to docs](ivf_index_data_in_mem_impl_cpp_docs.md)

### `memory_order_release`

```
        // fin
        have_ivf_index_.test_and_set(std::memory_order_release);
        size_t mem2 = MemoryUsed();
```

[↑ Back to docs](ivf_index_data_in_mem_impl_cpp_docs.md)

### `mid`

```
        : IVFIndexInMem(begin_row_id, ivf_option, column_logical_type, embedding_data_type, embedding_dimension) {
        const auto mid = this->ivf_...
```

[↑ Back to docs](ivf_index_data_in_mem_impl_cpp_docs.md)

### `min_points_per_centroid_`

```
        : IVFIndexInMem(begin_row_id, ivf_option, column_logical_type, embedding_data_type, embedding_dimension) {
        const auto mid = this->ivf_...
```

[↑ Back to docs](ivf_index_data_in_mem_impl_cpp_docs.md)

### `module`

```

module infinity_core:ivf_index_data_in_mem.impl;

```

[↑ Back to docs](ivf_index_data_in_mem_impl_cpp_docs.md)

### `move`

```
        auto *data_ptr = static_cast<IVFIndexInChunk *>(handle.GetDataMut());
        data_ptr->GetMemData(std::move(*ivf_index_storage_));
        de...
```

[↑ Back to docs](ivf_index_data_in_mem_impl_cpp_docs.md)

### `multi`

```
    std::vector<SegmentOffset> source_offsets_{};
    std::vector<u32> multi_vector_data_start_pos_{};
    std::vector<u32> multi_vector_embedding_num...
```

[↑ Back to docs](ivf_index_data_in_mem_impl_cpp_docs.md)

### `multi_vector_data_start_pos_`

```
    std::vector<SegmentOffset> source_offsets_{};
    std::vector<u32> multi_vector_data_start_pos_{};
    std::vector<u32> multi_vector_embedding_num...
```

[↑ Back to docs](ivf_index_data_in_mem_impl_cpp_docs.md)

### `multi_vector_embedding_num_`

```
    std::vector<u32> multi_vector_data_start_pos_{};
    std::vector<u32> multi_vector_embedding_num_{};
    size_t MemoryUsed() const {
```

[↑ Back to docs](ivf_index_data_in_mem_impl_cpp_docs.md)

### `mv_num`

```
                auto mv_ptr = in_mem_storage_.raw_source_data_.data() + in_mem_storage_.multi_vector_data_start_pos_[i];
                auto mv_num =...
```

[↑ Back to docs](ivf_index_data_in_mem_impl_cpp_docs.md)

### `mv_ptr`

```
                    auto [raw_data, embedding_num] = column_vector.GetMultiVectorRaw(row_offset + i);
                    const auto *mv_ptr = reinter...
```

[↑ Back to docs](ivf_index_data_in_mem_impl_cpp_docs.md)


## N

### `NewIVFIndexInMem`

```
std::shared_ptr<IVFIndexInMem>
GetNewIVFIndexInMem(const DataType *column_data_type, const RowID begin_row_id, const IndexIVFOption &index_ivf_option)...
```

[↑ Back to docs](ivf_index_data_in_mem_impl_cpp_docs.md)

### `namespace`

```

namespace infinity {

```

[↑ Back to docs](ivf_index_data_in_mem_impl_cpp_docs.md)

### `new`

```
    : begin_row_id_{begin_row_id},
      ivf_index_storage_{new IVF_Index_Storage(ivf_option, column_logical_type, embedding_data_type, embedding_dime...
```

[↑ Back to docs](ivf_index_data_in_mem_impl_cpp_docs.md)

### `not`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](ivf_index_data_in_mem_impl_cpp_docs.md)

### `now`

```
        } else {
            // no index now
            if constexpr (column_logical_type == LogicalType::kEmbedding) {
```

[↑ Back to docs](ivf_index_data_in_mem_impl_cpp_docs.md)

### `nprobe`

```
                                const EmbeddingDataType query_element_type,
                                const u32 nprobe,
                        ...
```

[↑ Back to docs](ivf_index_data_in_mem_impl_cpp_docs.md)

### `nullptr`

```
    }
    ivf_index_storage_ = nullptr;
}
```

[↑ Back to docs](ivf_index_data_in_mem_impl_cpp_docs.md)


## O

### `obtain`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](ivf_index_data_in_mem_impl_cpp_docs.md)

### `old_size`

```
                                                        column_embedding_ptr + (row_offset + row_count) * embedding_dimension());
                cons...
```

[↑ Back to docs](ivf_index_data_in_mem_impl_cpp_docs.md)

### `only`

```
    }
    UnrecoverableError("IVFIndex can only apply to Embedding and multi-vector column");
    return {};
```

[↑ Back to docs](ivf_index_data_in_mem_impl_cpp_docs.md)

### `operator`

```
            case EmbeddingDataType::kElemFloat: {
                return ReturnT.template operator()<EmbeddingDataType::kElemFloat>();
            }
```

[↑ Back to docs](ivf_index_data_in_mem_impl_cpp_docs.md)

### `org`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](ivf_index_data_in_mem_impl_cpp_docs.md)

### `override`

```
public:
    size_t MemoryUsed() const override {
        if (have_ivf_index_.test(std::memory_order_acquire)) {
```

[↑ Back to docs](ivf_index_data_in_mem_impl_cpp_docs.md)

### `own_ivf_index_storage_`

```
IVFIndexInMem::~IVFIndexInMem() {
    if (own_ivf_index_storage_) {
        delete ivf_index_storage_;
```

[↑ Back to docs](ivf_index_data_in_mem_impl_cpp_docs.md)


## P

### `p_dump_size`

```

    void Dump(BufferObj *buffer_obj, size_t *p_dump_size) override {
        std::unique_lock lock(rw_mutex_);
```

[↑ Back to docs](ivf_index_data_in_mem_impl_cpp_docs.md)

### `permissions`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](ivf_index_data_in_mem_impl_cpp_docs.md)

### `public`

```
template <LogicalType column_logical_type, EmbeddingDataType embedding_data_type>
class IVFIndexInMemT final : public IVFIndexInMem {
    using Column...
```

[↑ Back to docs](ivf_index_data_in_mem_impl_cpp_docs.md)

### `push_back`

```
                    const auto *mv_ptr = reinterpret_cast<const ColumnEmbeddingElementT *>(raw_data.data());
                    in_mem_storage_.multi...
```

[↑ Back to docs](ivf_index_data_in_mem_impl_cpp_docs.md)


## Q

### `Query`

```
            } else {
                UnrecoverableError("Invalid Query EmbeddingDataType");
            }
```

[↑ Back to docs](ivf_index_data_in_mem_impl_cpp_docs.md)

### `QueryDataType`

```
                           const std::function<void(f32, SegmentOffset)> &add_result_func) const {
        using QueryDataType = EmbeddingDataTypeToCp...
```

[↑ Back to docs](ivf_index_data_in_mem_impl_cpp_docs.md)

### `query_element_type`

```
                          const void *query_ptr,
                          const EmbeddingDataType query_element_type,
                          const...
```

[↑ Back to docs](ivf_index_data_in_mem_impl_cpp_docs.md)

### `query_ptr`

```
    void SearchIndexInMem(const KnnDistanceBase1 *knn_distance,
                          const void *query_ptr,
                          const Embed...
```

[↑ Back to docs](ivf_index_data_in_mem_impl_cpp_docs.md)


## R

### `ReturnT`

```
                          const std::function<void(f32, SegmentOffset)> &add_result_func) const override {
        auto ReturnT = [&]<EmbeddingDataTyp...
```

[↑ Back to docs](ivf_index_data_in_mem_impl_cpp_docs.md)

### `RowID`

```

IVFIndexInMem::IVFIndexInMem(const RowID begin_row_id,
                             const IndexIVFOption &ivf_option,
```

[↑ Back to docs](ivf_index_data_in_mem_impl_cpp_docs.md)

### `raw_data`

```
                for (u32 i = 0; i < row_count; ++i) {
                    auto [raw_data, embedding_num] = column_vector.GetMultiVectorRaw(row_offset ...
```

[↑ Back to docs](ivf_index_data_in_mem_impl_cpp_docs.md)

### `raw_source_data_`

```
    using ColumnEmbeddingElementT = EmbeddingDataTypeToCppTypeT<embedding_data_type>;
    std::vector<ColumnEmbeddingElementT> raw_source_data_{};
   ...
```

[↑ Back to docs](ivf_index_data_in_mem_impl_cpp_docs.md)

### `reinterpret_cast`

```
            if constexpr (column_logical_type == LogicalType::kEmbedding) {
                const auto *column_embedding_ptr = reinterpret_cast<const ...
```

[↑ Back to docs](ivf_index_data_in_mem_impl_cpp_docs.md)

### `required`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](ivf_index_data_in_mem_impl_cpp_docs.md)

### `reserved`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](ivf_index_data_in_mem_impl_cpp_docs.md)

### `resize`

```
                const auto old_size = in_mem_storage_.source_offsets_.size();
                in_mem_storage_.source_offsets_.resize(old_size + row_co...
```

[↑ Back to docs](ivf_index_data_in_mem_impl_cpp_docs.md)

### `return`

```
    std::shared_lock lock(rw_mutex_);
    return input_row_count_;
}
```

[↑ Back to docs](ivf_index_data_in_mem_impl_cpp_docs.md)

### `rights`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](ivf_index_data_in_mem_impl_cpp_docs.md)

### `row_count`

```
    std::shared_lock lock(rw_mutex_);
    return input_row_count_;
}
```

[↑ Back to docs](ivf_index_data_in_mem_impl_cpp_docs.md)

### `row_offset`

```
    void
    InsertBlockData(const SegmentOffset block_offset, const ColumnVector &column_vector, BlockOffset row_offset, BlockOffset row_count) overr...
```

[↑ Back to docs](ivf_index_data_in_mem_impl_cpp_docs.md)

### `rw_mutex_`

```
u32 IVFIndexInMem::GetInputRowCount() const {
    std::shared_lock lock(rw_mutex_);
    return input_row_count_;
```

[↑ Back to docs](ivf_index_data_in_mem_impl_cpp_docs.md)


## S

### `SearchIndex`

```

    void SearchIndexInMem(const KnnDistanceBase1 *knn_distance,
                          const void *query_ptr,
```

[↑ Back to docs](ivf_index_data_in_mem_impl_cpp_docs.md)

### `SearchIndexInMem`

```

    void SearchIndexInMem(const KnnDistanceBase1 *knn_distance,
                          const void *query_ptr,
```

[↑ Back to docs](ivf_index_data_in_mem_impl_cpp_docs.md)

### `SearchIndexInMemT`

```
                           (query_element_type == EmbeddingDataType::kElemInt8 || query_element_type == EmbeddingDataType::kElemUInt8))) {
           ...
```

[↑ Back to docs](ivf_index_data_in_mem_impl_cpp_docs.md)

### `See`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](ivf_index_data_in_mem_impl_cpp_docs.md)

### `SegmentOffset`

```
    std::vector<ColumnEmbeddingElementT> raw_source_data_{};
    std::vector<SegmentOffset> source_offsets_{};
    size_t MemoryUsed() const { return ...
```

[↑ Back to docs](ivf_index_data_in_mem_impl_cpp_docs.md)

### `satisfy_filter_func`

```
                          const EmbeddingDataType query_element_type,
                          const std::function<bool(SegmentOffset)> &satisfy_filt...
```

[↑ Back to docs](ivf_index_data_in_mem_impl_cpp_docs.md)

### `search_top_1`

```
import :kmeans_partition;
import :search_top_1;
import :column_vector;
```

[↑ Back to docs](ivf_index_data_in_mem_impl_cpp_docs.md)

### `segment_offset`

```
            for (u32 i = 0; i < in_mem_storage_.source_offsets_.size(); ++i) {
                const auto segment_offset = in_mem_storage_.source_offs...
```

[↑ Back to docs](ivf_index_data_in_mem_impl_cpp_docs.md)

### `shared_lock`

```
u32 IVFIndexInMem::GetInputRowCount() const {
    std::shared_lock lock(rw_mutex_);
    return input_row_count_;
```

[↑ Back to docs](ivf_index_data_in_mem_impl_cpp_docs.md)

### `shared_ptr`

```
template <LogicalType column_logical_type>
std::shared_ptr<IVFIndexInMem>
GetNewIVFIndexInMem(const DataType *column_data_type, const RowID begin_row_...
```

[↑ Back to docs](ivf_index_data_in_mem_impl_cpp_docs.md)

### `size`

```
    std::vector<SegmentOffset> source_offsets_{};
    size_t MemoryUsed() const { return sizeof(ColumnEmbeddingElementT) * raw_source_data_.size() + s...
```

[↑ Back to docs](ivf_index_data_in_mem_impl_cpp_docs.md)

### `size_t`

```
    std::vector<SegmentOffset> source_offsets_{};
    size_t MemoryUsed() const { return sizeof(ColumnEmbeddingElementT) * raw_source_data_.size() + s...
```

[↑ Back to docs](ivf_index_data_in_mem_impl_cpp_docs.md)

### `sizeof`

```
    std::vector<SegmentOffset> source_offsets_{};
    size_t MemoryUsed() const { return sizeof(ColumnEmbeddingElementT) * raw_source_data_.size() + s...
```

[↑ Back to docs](ivf_index_data_in_mem_impl_cpp_docs.md)

### `software`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](ivf_index_data_in_mem_impl_cpp_docs.md)

### `source_offsets_`

```
    std::vector<ColumnEmbeddingElementT> raw_source_data_{};
    std::vector<SegmentOffset> source_offsets_{};
    size_t MemoryUsed() const { return ...
```

[↑ Back to docs](ivf_index_data_in_mem_impl_cpp_docs.md)

### `specific`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](ivf_index_data_in_mem_impl_cpp_docs.md)

### `static_assert`

```
            } else {
                static_assert(false);
            }
```

[↑ Back to docs](ivf_index_data_in_mem_impl_cpp_docs.md)

### `static_cast`

```
        BufferHandle handle = buffer_obj->Load();
        auto *data_ptr = static_cast<IVFIndexInChunk *>(handle.GetDataMut());
        data_ptr->GetM...
```

[↑ Back to docs](ivf_index_data_in_mem_impl_cpp_docs.md)

### `status`

```
import :infinity_exception;
import :status;
import :logger;
```

[↑ Back to docs](ivf_index_data_in_mem_impl_cpp_docs.md)

### `std`

```

import std;
import third_party;
```

[↑ Back to docs](ivf_index_data_in_mem_impl_cpp_docs.md)

### `string`

```
        const auto mem = MemoryUsed();
        return MemIndexTracerInfo(std::make_shared<std::string>(index_name_),
                                 ...
```

[↑ Back to docs](ivf_index_data_in_mem_impl_cpp_docs.md)

### `struct`

```
template <LogicalType column_logical_type, EmbeddingDataType embedding_data_type>
struct InMemStorage;

```

[↑ Back to docs](ivf_index_data_in_mem_impl_cpp_docs.md)

### `switch`

```
        };
        switch (query_element_type) {
            case EmbeddingDataType::kElemFloat: {
```

[↑ Back to docs](ivf_index_data_in_mem_impl_cpp_docs.md)


## T

### `Train`

```
            const auto [train_ptr, _] = GetF32Ptr(in_mem_storage_.raw_source_data_.data(), in_mem_storage_.raw_source_data_.size());
            ivf_i...
```

[↑ Back to docs](ivf_index_data_in_mem_impl_cpp_docs.md)

### `Type`

```
                             const IndexIVFOption &ivf_option,
                             const LogicalType column_logical_type,
                   ...
```

[↑ Back to docs](ivf_index_data_in_mem_impl_cpp_docs.md)

### `table_name_`

```
        return MemIndexTracerInfo(std::make_shared<std::string>(index_name_),
                                  std::make_shared<std::string>(table_na...
```

[↑ Back to docs](ivf_index_data_in_mem_impl_cpp_docs.md)

### `template`

```

template <LogicalType column_logical_type, EmbeddingDataType embedding_data_type>
struct InMemStorage;
```

[↑ Back to docs](ivf_index_data_in_mem_impl_cpp_docs.md)

### `test`

```
    size_t MemoryUsed() const override {
        if (have_ivf_index_.test(std::memory_order_acquire)) {
            return ivf_index_storage_->MemoryU...
```

[↑ Back to docs](ivf_index_data_in_mem_impl_cpp_docs.md)

### `test_and_set`

```
        // fin
        have_ivf_index_.test_and_set(std::memory_order_release);
        size_t mem2 = MemoryUsed();
```

[↑ Back to docs](ivf_index_data_in_mem_impl_cpp_docs.md)

### `the`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](ivf_index_data_in_mem_impl_cpp_docs.md)

### `third_party`

```
import std;
import third_party;

```

[↑ Back to docs](ivf_index_data_in_mem_impl_cpp_docs.md)

### `this`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](ivf_index_data_in_mem_impl_cpp_docs.md)

### `train`

```
        {
            // train by f32
            const auto [train_ptr, _] = GetF32Ptr(in_mem_storage_.raw_source_data_.data(), in_mem_storage_.raw_s...
```

[↑ Back to docs](ivf_index_data_in_mem_impl_cpp_docs.md)

### `train_ptr`

```
            // train by f32
            const auto [train_ptr, _] = GetF32Ptr(in_mem_storage_.raw_source_data_.data(), in_mem_storage_.raw_source_data...
```

[↑ Back to docs](ivf_index_data_in_mem_impl_cpp_docs.md)

### `type`

```
import embedding_info;
import logical_type;
import data_type;
```

[↑ Back to docs](ivf_index_data_in_mem_impl_cpp_docs.md)

### `type_info`

```
GetNewIVFIndexInMem(const DataType *column_data_type, const RowID begin_row_id, const IndexIVFOption &index_ivf_option) {
    const auto *embedding_in...
```

[↑ Back to docs](ivf_index_data_in_mem_impl_cpp_docs.md)


## U

### `Unless`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](ivf_index_data_in_mem_impl_cpp_docs.md)

### `UnrecoverableError`

```
        if (have_ivf_index_.test(std::memory_order_acquire)) {
            UnrecoverableError("Already have index");
        }
```

[↑ Back to docs](ivf_index_data_in_mem_impl_cpp_docs.md)

### `Unsupported`

```
        case EmbeddingDataType::kElemInvalid: {
            UnrecoverableError("Unsupported embedding element type for IVF");
            return {};
```

[↑ Back to docs](ivf_index_data_in_mem_impl_cpp_docs.md)

### `u32`

```
                             const EmbeddingDataType embedding_data_type,
                             const u32 embedding_dimension)
    : begin_row_...
```

[↑ Back to docs](ivf_index_data_in_mem_impl_cpp_docs.md)

### `under`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](ivf_index_data_in_mem_impl_cpp_docs.md)

### `unique_lock`

```
    InsertBlockData(const SegmentOffset block_offset, const ColumnVector &column_vector, BlockOffset row_offset, BlockOffset row_count) override {
   ...
```

[↑ Back to docs](ivf_index_data_in_mem_impl_cpp_docs.md)

### `unlikely`

```
        auto knn_distance_1 = dynamic_cast<const KnnDistance1<QueryDataType, f32> *>(knn_distance);
        if (!knn_distance_1) [[unlikely]] {
      ...
```

[↑ Back to docs](ivf_index_data_in_mem_impl_cpp_docs.md)

### `usage`

```
        size_t mem2 = MemoryUsed();
        LOG_TRACE(fmt::format("ivf mem usage {} -> {}", mem1, mem2));
        IncreaseMemoryUsageBase(mem2 > mem1 ...
```

[↑ Back to docs](ivf_index_data_in_mem_impl_cpp_docs.md)

### `use`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](ivf_index_data_in_mem_impl_cpp_docs.md)

### `using`

```
struct InMemStorage<LogicalType::kEmbedding, embedding_data_type> {
    using ColumnEmbeddingElementT = EmbeddingDataTypeToCppTypeT<embedding_data_typ...
```

[↑ Back to docs](ivf_index_data_in_mem_impl_cpp_docs.md)


## V

### `Version`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](ivf_index_data_in_mem_impl_cpp_docs.md)

### `v_ptr`

```
                    auto [raw_data, embedding_num] = column_vector.GetMultiVectorRaw(row_offset + i);
                    const auto *mv_ptr = reinter...
```

[↑ Back to docs](ivf_index_data_in_mem_impl_cpp_docs.md)

### `vector`

```
import :search_top_1;
import :column_vector;
import :ivf_index_data;
```

[↑ Back to docs](ivf_index_data_in_mem_impl_cpp_docs.md)

### `void`

```

    void
    InsertBlockData(const SegmentOffset block_offset, const ColumnVector &column_vector, BlockOffset row_offset, BlockOffset row_count) over...
```

[↑ Back to docs](ivf_index_data_in_mem_impl_cpp_docs.md)


## W

### `WARRANTIES`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](ivf_index_data_in_mem_impl_cpp_docs.md)

### `WITHOUT`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](ivf_index_data_in_mem_impl_cpp_docs.md)

### `with`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](ivf_index_data_in_mem_impl_cpp_docs.md)

### `writing`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](ivf_index_data_in_mem_impl_cpp_docs.md)

### `www`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](ivf_index_data_in_mem_impl_cpp_docs.md)


## Y

### `You`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](ivf_index_data_in_mem_impl_cpp_docs.md)

### `you`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](ivf_index_data_in_mem_impl_cpp_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
