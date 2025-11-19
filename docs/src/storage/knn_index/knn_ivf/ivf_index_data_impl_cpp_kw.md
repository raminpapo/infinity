# Keywords Index: ivf_index_data_impl.cpp

**Source:** `src/storage/knn_index/knn_ivf/ivf_index_data_impl.cpp`
**Total Keywords:** 269

---


## A

### `ANY`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](ivf_index_data_impl_cpp_docs.md)

### `AddEmbedding`

```
                    const auto *raw_data = reinterpret_cast<const EmbeddingElementT *>(data_accessor->GetEmbedding(current_segment_offset + i));
     ...
```

[↑ Back to docs](ivf_index_data_impl_cpp_docs.md)

### `AddEmbeddingBatch`

```
                }
                // AddEmbeddingBatch(current_segment_offset, column_vector.data(), block_row_to_read);
            } else if constex...
```

[↑ Back to docs](ivf_index_data_impl_cpp_docs.md)

### `AddMultiVector`

```
                    auto [raw_data, embedding_num] = data_accessor->GetMultiVector(current_segment_offset + i);
                    AddMultiVector(cur...
```

[↑ Back to docs](ivf_index_data_impl_cpp_docs.md)

### `All`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](ivf_index_data_impl_cpp_docs.md)

### `Apache`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](ivf_index_data_impl_cpp_docs.md)

### `add`

```
    Train(training_embedding_num, training_data.get(), centroid_count);
    // add data
    {
```

[↑ Back to docs](ivf_index_data_impl_cpp_docs.md)

### `agreed`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](ivf_index_data_impl_cpp_docs.md)

### `all_embedding_pos`

```
    u64 embedding_count = 0;
    std::deque<std::pair<u32, u32>> all_embedding_pos;
    if constexpr (column_t == LogicalType::kEmbedding) {
```

[↑ Back to docs](ivf_index_data_impl_cpp_docs.md)

### `all_pos`

```
    if constexpr (column_t == LogicalType::kEmbedding) {
        std::vector<SegmentOffset> all_pos(row_count);
        std::iota(all_pos.begin(), all...
```

[↑ Back to docs](ivf_index_data_impl_cpp_docs.md)

### `and`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](ivf_index_data_impl_cpp_docs.md)

### `apache`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](ivf_index_data_impl_cpp_docs.md)

### `applicable`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](ivf_index_data_impl_cpp_docs.md)

### `assert`

```

#include <cassert>

```

[↑ Back to docs](ivf_index_data_impl_cpp_docs.md)

### `auto`

```
            BlockMeta block_meta(block_id, segment_meta_);
            // auto [row_cnt, status] = block_meta.GetRowCnt();
            auto [row_cnt, ...
```

[↑ Back to docs](ivf_index_data_impl_cpp_docs.md)


## B

### `BASIS`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](ivf_index_data_impl_cpp_docs.md)

### `BlockID`

```
        size_t block_offset = offset % DEFAULT_BLOCK_CAPACITY;
        BlockID block_id = offset / DEFAULT_BLOCK_CAPACITY;
        if (block_id != las...
```

[↑ Back to docs](ivf_index_data_impl_cpp_docs.md)

### `BlockMeta`

```
            last_block_id_ = block_id;
            BlockMeta block_meta(block_id, segment_meta_);
            // auto [row_cnt, status] = block_meta.G...
```

[↑ Back to docs](ivf_index_data_impl_cpp_docs.md)

### `BlockOffset`

```
        [[maybe_unused]] BlockID block_id = start_segment_offset / DEFAULT_BLOCK_CAPACITY;
        BlockOffset block_offset = start_segment_offset % D...
```

[↑ Back to docs](ivf_index_data_impl_cpp_docs.md)

### `BuildIVFIndex`

```

void IVFIndexInChunk::BuildIVFIndex(SegmentMeta &segment_meta, u32 row_count, std::shared_ptr<ColumnDef> column_def) {
    RowID base_rowid(segment_m...
```

[↑ Back to docs](ivf_index_data_impl_cpp_docs.md)

### `BuildIVFIndexT`

```
        auto CallT = [&]<EmbeddingDataType embedding_t> {
            return BuildIVFIndexT<column_t, embedding_t>(base_rowid, row_count, data_accesso...
```

[↑ Back to docs](ivf_index_data_impl_cpp_docs.md)

### `back_inserter`

```
        std::mt19937 gen(rd());
        std::ranges::sample(all_pos, std::back_inserter(sample_result), training_embedding_num, gen);
        std::sor...
```

[↑ Back to docs](ivf_index_data_impl_cpp_docs.md)

### `base_rowid`

```
void IVFIndexInChunk::BuildIVFIndex(SegmentMeta &segment_meta, u32 row_count, std::shared_ptr<ColumnDef> column_def) {
    RowID base_rowid(segment_me...
```

[↑ Back to docs](ivf_index_data_impl_cpp_docs.md)

### `begin`

```
        std::vector<SegmentOffset> all_pos(row_count);
        std::iota(all_pos.begin(), all_pos.end(), start_segment_offset);
        std::vector<Se...
```

[↑ Back to docs](ivf_index_data_impl_cpp_docs.md)

### `block_id`

```
        size_t block_offset = offset % DEFAULT_BLOCK_CAPACITY;
        BlockID block_id = offset / DEFAULT_BLOCK_CAPACITY;
        if (block_id != las...
```

[↑ Back to docs](ivf_index_data_impl_cpp_docs.md)

### `block_meta`

```
import :column_meta;
import :block_meta;
import :segment_meta;
```

[↑ Back to docs](ivf_index_data_impl_cpp_docs.md)

### `block_offset`

```
    const char *GetEmbedding(size_t offset) override {
        size_t block_offset = UpdateColumnVector(offset);
        return cur_column_vector_.dat...
```

[↑ Back to docs](ivf_index_data_impl_cpp_docs.md)

### `block_row_to_read`

```
        while (segment_row_to_read) {
            const auto block_row_to_read = std::min<u32>(segment_row_to_read, DEFAULT_BLOCK_CAPACITY - block_off...
```

[↑ Back to docs](ivf_index_data_impl_cpp_docs.md)

### `buffer_manager`

```
import :index_base;
import :buffer_manager;
import :infinity_exception;
```

[↑ Back to docs](ivf_index_data_impl_cpp_docs.md)

### `build`

```
    }
    // build centroids
    Train(training_embedding_num, training_data.get(), centroid_count);
```

[↑ Back to docs](ivf_index_data_impl_cpp_docs.md)


## C

### `CONDITIONS`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](ivf_index_data_impl_cpp_docs.md)

### `Call`

```
                                    const std::shared_ptr<ColumnDef> &column_def) {
    auto Call = [&]<LogicalType column_t> {
        static_assert(...
```

[↑ Back to docs](ivf_index_data_impl_cpp_docs.md)

### `CallT`

```
        static_assert(column_t == LogicalType::kEmbedding || column_t == LogicalType::kMultiVector);
        auto CallT = [&]<EmbeddingDataType embedd...
```

[↑ Back to docs](ivf_index_data_impl_cpp_docs.md)

### `ColumnDef`

```

void IVFIndexInChunk::BuildIVFIndex(SegmentMeta &segment_meta, u32 row_count, std::shared_ptr<ColumnDef> column_def) {
    RowID base_rowid(segment_m...
```

[↑ Back to docs](ivf_index_data_impl_cpp_docs.md)

### `ColumnID`

```
public:
    NewIVFDataAccessor(SegmentMeta &segment_meta, ColumnID column_id) : segment_meta_(segment_meta), column_id_(column_id) {}

```

[↑ Back to docs](ivf_index_data_impl_cpp_docs.md)

### `ColumnMeta`

```

            ColumnMeta column_meta(column_id_, block_meta);
            status = NewCatalog::GetColumnVector(column_meta, column_meta.get_column_def(...
```

[↑ Back to docs](ivf_index_data_impl_cpp_docs.md)

### `ColumnVector`

```
    const char *GetEmbedding(size_t offset) override {
        size_t block_offset = UpdateColumnVector(offset);
        return cur_column_vector_.dat...
```

[↑ Back to docs](ivf_index_data_impl_cpp_docs.md)

### `ColumnVectorMode`

```
            ColumnMeta column_meta(column_id_, block_meta);
            status = NewCatalog::GetColumnVector(column_meta, column_meta.get_column_def()...
```

[↑ Back to docs](ivf_index_data_impl_cpp_docs.md)

### `Copyright`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](ivf_index_data_impl_cpp_docs.md)

### `case`

```
        switch (static_cast<const EmbeddingInfo *>(column_def->type()->type_info().get())->Type()) {
            case EmbeddingDataType::kElemUInt8: {...
```

[↑ Back to docs](ivf_index_data_impl_cpp_docs.md)

### `cassert`

```

#include <cassert>

```

[↑ Back to docs](ivf_index_data_impl_cpp_docs.md)

### `centroid`

```
    }
    // prepare centroid count
    u64 centroid_count = std::min<u64>(std::sqrt(embedding_count) * ivf_option().centroid_option_.centroids_num_ra...
```

[↑ Back to docs](ivf_index_data_impl_cpp_docs.md)

### `centroid_count`

```
    // prepare centroid count
    u64 centroid_count = std::min<u64>(std::sqrt(embedding_count) * ivf_option().centroid_option_.centroids_num_ratio_,
...
```

[↑ Back to docs](ivf_index_data_impl_cpp_docs.md)

### `centroid_option_`

```
    // prepare centroid count
    u64 centroid_count = std::min<u64>(std::sqrt(embedding_count) * ivf_option().centroid_option_.centroids_num_ratio_,
...
```

[↑ Back to docs](ivf_index_data_impl_cpp_docs.md)

### `centroids`

```
    // prepare centroid count
    u64 centroid_count = std::min<u64>(std::sqrt(embedding_count) * ivf_option().centroid_option_.centroids_num_ratio_,
...
```

[↑ Back to docs](ivf_index_data_impl_cpp_docs.md)

### `centroids_num_ratio_`

```
    // prepare centroid count
    u64 centroid_count = std::min<u64>(std::sqrt(embedding_count) * ivf_option().centroid_option_.centroids_num_ratio_,
...
```

[↑ Back to docs](ivf_index_data_impl_cpp_docs.md)

### `change`

```
    if (centroid_count == 0) {
        LOG_WARN(std::format("{}: centroid_count is 0. Now change it to 1.", __func__));
        centroid_count = 1;
```

[↑ Back to docs](ivf_index_data_impl_cpp_docs.md)

### `char`

```

    const char *GetEmbedding(size_t offset) override {
        size_t block_offset = UpdateColumnVector(offset);
```

[↑ Back to docs](ivf_index_data_impl_cpp_docs.md)

### `class`

```

class NewIVFDataAccessor : public IVFDataAccessorBase {
public:
```

[↑ Back to docs](ivf_index_data_impl_cpp_docs.md)

### `column`

```
import :default_values;
import :column_vector;
import :logger;
```

[↑ Back to docs](ivf_index_data_impl_cpp_docs.md)

### `column_def`

```
import internal_types;
import column_def;

```

[↑ Back to docs](ivf_index_data_impl_cpp_docs.md)

### `column_id`

```
public:
    NewIVFDataAccessor(SegmentMeta &segment_meta, ColumnID column_id) : segment_meta_(segment_meta), column_id_(column_id) {}

```

[↑ Back to docs](ivf_index_data_impl_cpp_docs.md)

### `column_id_`

```
public:
    NewIVFDataAccessor(SegmentMeta &segment_meta, ColumnID column_id) : segment_meta_(segment_meta), column_id_(column_id) {}

```

[↑ Back to docs](ivf_index_data_impl_cpp_docs.md)

### `column_meta`

```
import :ivf_index_util_func;
import :column_meta;
import :block_meta;
```

[↑ Back to docs](ivf_index_data_impl_cpp_docs.md)

### `column_t`

```
                                    const std::shared_ptr<ColumnDef> &column_def) {
    auto Call = [&]<LogicalType column_t> {
        static_assert(...
```

[↑ Back to docs](ivf_index_data_impl_cpp_docs.md)

### `column_vector`

```
import :default_values;
import :column_vector;
import :logger;
```

[↑ Back to docs](ivf_index_data_impl_cpp_docs.md)

### `compliance`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](ivf_index_data_impl_cpp_docs.md)

### `const`

```

    const char *GetEmbedding(size_t offset) override {
        size_t block_offset = UpdateColumnVector(offset);
```

[↑ Back to docs](ivf_index_data_impl_cpp_docs.md)

### `constexpr`

```
    std::deque<std::pair<u32, u32>> all_embedding_pos;
    if constexpr (column_t == LogicalType::kEmbedding) {
        embedding_count = row_count;
```

[↑ Back to docs](ivf_index_data_impl_cpp_docs.md)

### `copy`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](ivf_index_data_impl_cpp_docs.md)

### `copy_n`

```
            if constexpr (std::is_same_v<EmbeddingElementT, f32>) {
                std::copy_n(raw_data, embedding_dimension(), training_data.get() +...
```

[↑ Back to docs](ivf_index_data_impl_cpp_docs.md)

### `count`

```
            if (!status.ok()) {
                UnrecoverableError("Get row count failed");
            }
```

[↑ Back to docs](ivf_index_data_impl_cpp_docs.md)

### `cur_column_vector_`

```
        size_t block_offset = UpdateColumnVector(offset);
        return cur_column_vector_.data() + block_offset * cur_column_vector_.data_type_size_...
```

[↑ Back to docs](ivf_index_data_impl_cpp_docs.md)

### `current_segment_offset`

```
        u32 segment_row_to_read = row_count;
        SegmentOffset current_segment_offset = start_segment_offset;
        while (segment_row_to_read) ...
```

[↑ Back to docs](ivf_index_data_impl_cpp_docs.md)


## D

### `DEFAULT_BLOCK_CAPACITY`

```
    size_t UpdateColumnVector(size_t offset) {
        size_t block_offset = offset % DEFAULT_BLOCK_CAPACITY;
        BlockID block_id = offset / DEFA...
```

[↑ Back to docs](ivf_index_data_impl_cpp_docs.md)

### `DataType`

```
        static_assert(column_t == LogicalType::kEmbedding || column_t == LogicalType::kMultiVector);
        auto CallT = [&]<EmbeddingDataType embedd...
```

[↑ Back to docs](ivf_index_data_impl_cpp_docs.md)

### `Dimension`

```
    const auto *embedding_info_ptr = static_cast<const EmbeddingInfo *>(data_type->type_info().get());
    return new IVFIndexInChunk(ivf_index_ptr->i...
```

[↑ Back to docs](ivf_index_data_impl_cpp_docs.md)

### `data`

```

module infinity_core:ivf_index_data.impl;

```

[↑ Back to docs](ivf_index_data_impl_cpp_docs.md)

### `data_accessor`

```
    RowID base_rowid(segment_meta.segment_id(), 0);
    NewIVFDataAccessor data_accessor(segment_meta, column_def->id());
    BuildIVFIndex(base_rowid...
```

[↑ Back to docs](ivf_index_data_impl_cpp_docs.md)

### `data_type`

```
import logical_type;
import data_type;
import embedding_info;
```

[↑ Back to docs](ivf_index_data_impl_cpp_docs.md)

### `data_type_size_`

```
        size_t block_offset = UpdateColumnVector(offset);
        return cur_column_vector_.data() + block_offset * cur_column_vector_.data_type_size_...
```

[↑ Back to docs](ivf_index_data_impl_cpp_docs.md)

### `default`

```
import :status;
import :default_values;
import :column_vector;
```

[↑ Back to docs](ivf_index_data_impl_cpp_docs.md)

### `default_values`

```
import :status;
import :default_values;
import :column_vector;
```

[↑ Back to docs](ivf_index_data_impl_cpp_docs.md)

### `deque`

```
    u64 embedding_count = 0;
    std::deque<std::pair<u32, u32>> all_embedding_pos;
    if constexpr (column_t == LogicalType::kEmbedding) {
```

[↑ Back to docs](ivf_index_data_impl_cpp_docs.md)

### `distributed`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](ivf_index_data_impl_cpp_docs.md)


## E

### `EmbeddingDataType`

```
        static_assert(column_t == LogicalType::kEmbedding || column_t == LogicalType::kMultiVector);
        auto CallT = [&]<EmbeddingDataType embedd...
```

[↑ Back to docs](ivf_index_data_impl_cpp_docs.md)

### `EmbeddingDataTypeToCppTypeT`

```
    }
    using EmbeddingElementT = EmbeddingDataTypeToCppTypeT<embedding_t>;
    const SegmentOffset start_segment_offset = base_rowid.segment_offset...
```

[↑ Back to docs](ivf_index_data_impl_cpp_docs.md)

### `EmbeddingElementT`

```
    }
    using EmbeddingElementT = EmbeddingDataTypeToCppTypeT<embedding_t>;
    const SegmentOffset start_segment_offset = base_rowid.segment_offset...
```

[↑ Back to docs](ivf_index_data_impl_cpp_docs.md)

### `EmbeddingInfo`

```
        };
        switch (static_cast<const EmbeddingInfo *>(column_def->type()->type_info().get())->Type()) {
            case EmbeddingDataType::kE...
```

[↑ Back to docs](ivf_index_data_impl_cpp_docs.md)

### `Empty`

```
    if (row_count <= 0) [[unlikely]] {
        UnrecoverableError("Empty input row count");
    }
```

[↑ Back to docs](ivf_index_data_impl_cpp_docs.md)

### `either`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](ivf_index_data_impl_cpp_docs.md)

### `else`

```
        embedding_count = row_count;
    } else {
        static_assert(column_t == LogicalType::kMultiVector);
```

[↑ Back to docs](ivf_index_data_impl_cpp_docs.md)

### `embedding`

```
import data_type;
import embedding_info;
import internal_types;
```

[↑ Back to docs](ivf_index_data_impl_cpp_docs.md)

### `embedding_count`

```
    const SegmentOffset start_segment_offset = base_rowid.segment_offset_;
    u64 embedding_count = 0;
    std::deque<std::pair<u32, u32>> all_embedd...
```

[↑ Back to docs](ivf_index_data_impl_cpp_docs.md)

### `embedding_dimension`

```
    const auto training_embedding_num = std::min<u32>(centroid_count * ivf_option().centroid_option_.min_points_per_centroid_, embedding_count);
    c...
```

[↑ Back to docs](ivf_index_data_impl_cpp_docs.md)

### `embedding_info`

```
import data_type;
import embedding_info;
import internal_types;
```

[↑ Back to docs](ivf_index_data_impl_cpp_docs.md)

### `embedding_info_ptr`

```
    }
    const auto *embedding_info_ptr = static_cast<const EmbeddingInfo *>(data_type->type_info().get());
    return new IVFIndexInChunk(ivf_index_...
```

[↑ Back to docs](ivf_index_data_impl_cpp_docs.md)

### `embedding_num`

```
        for (u32 i = 0; i < row_count; ++i) {
            auto [raw_data, embedding_num] = data_accessor->GetMultiVector(i);
            embedding_cou...
```

[↑ Back to docs](ivf_index_data_impl_cpp_docs.md)

### `embedding_t`

```
        static_assert(column_t == LogicalType::kEmbedding || column_t == LogicalType::kMultiVector);
        auto CallT = [&]<EmbeddingDataType embedd...
```

[↑ Back to docs](ivf_index_data_impl_cpp_docs.md)

### `emplace_back`

```
            for (u32 j = 0; j < embedding_num; ++j) {
                all_embedding_pos.emplace_back(i, j);
            }
```

[↑ Back to docs](ivf_index_data_impl_cpp_docs.md)

### `end`

```
        std::vector<SegmentOffset> all_pos(row_count);
        std::iota(all_pos.begin(), all_pos.end(), start_segment_offset);
        std::vector<Se...
```

[↑ Back to docs](ivf_index_data_impl_cpp_docs.md)

### `exceeds`

```
    if (centroid_count > std::numeric_limits<u32>::max()) {
        UnrecoverableError(std::format("{}: centroid_count exceeds u32 limit!", __func__))...
```

[↑ Back to docs](ivf_index_data_impl_cpp_docs.md)

### `except`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](ivf_index_data_impl_cpp_docs.md)

### `express`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](ivf_index_data_impl_cpp_docs.md)


## F

### `f32`

```
    const auto training_embedding_num = std::min<u32>(centroid_count * ivf_option().centroid_option_.min_points_per_centroid_, embedding_count);
    c...
```

[↑ Back to docs](ivf_index_data_impl_cpp_docs.md)

### `f64`

```
                for (u32 j = 0; j < embedding_dimension(); ++j) {
                    if constexpr (std::is_same_v<EmbeddingElementT, f64>) {
        ...
```

[↑ Back to docs](ivf_index_data_impl_cpp_docs.md)

### `failed`

```
            if (!status.ok()) {
                UnrecoverableError("Get row count failed");
            }
```

[↑ Back to docs](ivf_index_data_impl_cpp_docs.md)

### `false`

```
    } else {
        static_assert(false);
    }
```

[↑ Back to docs](ivf_index_data_impl_cpp_docs.md)

### `file`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](ivf_index_data_impl_cpp_docs.md)

### `file_handle`

```

void IVFIndexInChunk::SaveIndexInner(LocalFileHandle &file_handle) const { IVF_Index_Storage::Save(file_handle); }

```

[↑ Back to docs](ivf_index_data_impl_cpp_docs.md)

### `for`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](ivf_index_data_impl_cpp_docs.md)

### `format`

```
            default: {
                UnrecoverableError(std::format("Invalid embedding data type {} for IVF index", column_def->type()->ToString()))...
```

[↑ Back to docs](ivf_index_data_impl_cpp_docs.md)


## G

### `Get`

```

    const char *GetEmbedding(size_t offset) override {
        size_t block_offset = UpdateColumnVector(offset);
```

[↑ Back to docs](ivf_index_data_impl_cpp_docs.md)

### `GetColumnVector`

```
            ColumnMeta column_meta(column_id_, block_meta);
            status = NewCatalog::GetColumnVector(column_meta, column_meta.get_column_def()...
```

[↑ Back to docs](ivf_index_data_impl_cpp_docs.md)

### `GetEmbedding`

```

    const char *GetEmbedding(size_t offset) override {
        size_t block_offset = UpdateColumnVector(offset);
```

[↑ Back to docs](ivf_index_data_impl_cpp_docs.md)

### `GetMultiVector`

```

    std::pair<std::span<const char>, size_t> GetMultiVector(size_t offset) override {
        size_t block_offset = UpdateColumnVector(offset);
```

[↑ Back to docs](ivf_index_data_impl_cpp_docs.md)

### `GetMultiVectorRaw`

```
        size_t block_offset = UpdateColumnVector(offset);
        return cur_column_vector_.GetMultiVectorRaw(block_offset);
    }
```

[↑ Back to docs](ivf_index_data_impl_cpp_docs.md)

### `GetNewIVFIndexInChunk`

```

IVFIndexInChunk *IVFIndexInChunk::GetNewIVFIndexInChunk(const IndexBase *ivf_index, const ColumnDef *column_def) {
    const auto *ivf_index_ptr = st...
```

[↑ Back to docs](ivf_index_data_impl_cpp_docs.md)

### `GetRowCnt`

```
            BlockMeta block_meta(block_id, segment_meta_);
            // auto [row_cnt, status] = block_meta.GetRowCnt();
            auto [row_cnt, ...
```

[↑ Back to docs](ivf_index_data_impl_cpp_docs.md)

### `GetRowCnt1`

```
            // auto [row_cnt, status] = block_meta.GetRowCnt();
            auto [row_cnt, status] = block_meta.GetRowCnt1();
            if (!status....
```

[↑ Back to docs](ivf_index_data_impl_cpp_docs.md)

### `gen`

```
        std::random_device rd;
        std::mt19937 gen(rd());
        std::ranges::sample(all_pos, std::back_inserter(sample_result), training_embedd...
```

[↑ Back to docs](ivf_index_data_impl_cpp_docs.md)

### `get`

```
            ColumnMeta column_meta(column_id_, block_meta);
            status = NewCatalog::GetColumnVector(column_meta, column_meta.get_column_def()...
```

[↑ Back to docs](ivf_index_data_impl_cpp_docs.md)

### `get_column_def`

```
            ColumnMeta column_meta(column_id_, block_meta);
            status = NewCatalog::GetColumnVector(column_meta, column_meta.get_column_def()...
```

[↑ Back to docs](ivf_index_data_impl_cpp_docs.md)

### `governing`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](ivf_index_data_impl_cpp_docs.md)


## H

### `https`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](ivf_index_data_impl_cpp_docs.md)


## I

### `IVF`

```

class NewIVFDataAccessor : public IVFDataAccessorBase {
public:
```

[↑ Back to docs](ivf_index_data_impl_cpp_docs.md)

### `IVFDataAccessorBase`

```

class NewIVFDataAccessor : public IVFDataAccessorBase {
public:
```

[↑ Back to docs](ivf_index_data_impl_cpp_docs.md)

### `IVFIndexInChunk`

```

void IVFIndexInChunk::BuildIVFIndex(SegmentMeta &segment_meta, u32 row_count, std::shared_ptr<ColumnDef> column_def) {
    RowID base_rowid(segment_m...
```

[↑ Back to docs](ivf_index_data_impl_cpp_docs.md)

### `IVF_Index_Storage`

```

void IVFIndexInChunk::SaveIndexInner(LocalFileHandle &file_handle) const { IVF_Index_Storage::Save(file_handle); }

```

[↑ Back to docs](ivf_index_data_impl_cpp_docs.md)

### `Inc`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](ivf_index_data_impl_cpp_docs.md)

### `IndexBase`

```

IVFIndexInChunk *IVFIndexInChunk::GetNewIVFIndexInChunk(const IndexBase *ivf_index, const ColumnDef *column_def) {
    const auto *ivf_index_ptr = st...
```

[↑ Back to docs](ivf_index_data_impl_cpp_docs.md)

### `IndexIVF`

```
IVFIndexInChunk *IVFIndexInChunk::GetNewIVFIndexInChunk(const IndexBase *ivf_index, const ColumnDef *column_def) {
    const auto *ivf_index_ptr = sta...
```

[↑ Back to docs](ivf_index_data_impl_cpp_docs.md)

### `InfiniFlow`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](ivf_index_data_impl_cpp_docs.md)

### `Invalid`

```
            default: {
                UnrecoverableError(std::format("Invalid embedding data type {} for IVF index", column_def->type()->ToString()))...
```

[↑ Back to docs](ivf_index_data_impl_cpp_docs.md)

### `impl`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](ivf_index_data_impl_cpp_docs.md)

### `implied`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](ivf_index_data_impl_cpp_docs.md)

### `import`

```

import :ivf_index_data;
import :index_ivf;
```

[↑ Back to docs](ivf_index_data_impl_cpp_docs.md)

### `include`

```

#include <cassert>

```

[↑ Back to docs](ivf_index_data_impl_cpp_docs.md)

### `index`

```

module infinity_core:ivf_index_data.impl;

```

[↑ Back to docs](ivf_index_data_impl_cpp_docs.md)

### `index_base`

```
import :ivf_index_storage;
import :index_base;
import :buffer_manager;
```

[↑ Back to docs](ivf_index_data_impl_cpp_docs.md)

### `index_ivf`

```
import :ivf_index_data;
import :index_ivf;
import :ivf_index_storage;
```

[↑ Back to docs](ivf_index_data_impl_cpp_docs.md)

### `infinity`

```

module infinity_core:ivf_index_data.impl;

```

[↑ Back to docs](ivf_index_data_impl_cpp_docs.md)

### `infinity_core`

```

module infinity_core:ivf_index_data.impl;

```

[↑ Back to docs](ivf_index_data_impl_cpp_docs.md)

### `infinity_exception`

```
import :buffer_manager;
import :infinity_exception;
import :status;
```

[↑ Back to docs](ivf_index_data_impl_cpp_docs.md)

### `input`

```
    if (row_count <= 0) [[unlikely]] {
        UnrecoverableError("Empty input row count");
    }
```

[↑ Back to docs](ivf_index_data_impl_cpp_docs.md)

### `internal_types`

```
import embedding_info;
import internal_types;
import column_def;
```

[↑ Back to docs](ivf_index_data_impl_cpp_docs.md)

### `iota`

```
        std::vector<SegmentOffset> all_pos(row_count);
        std::iota(all_pos.begin(), all_pos.end(), start_segment_offset);
        std::vector<Se...
```

[↑ Back to docs](ivf_index_data_impl_cpp_docs.md)

### `is_same_v`

```
            const auto *raw_data = reinterpret_cast<const EmbeddingElementT *>(data_accessor->GetEmbedding(sample_offset));
            if constexpr (...
```

[↑ Back to docs](ivf_index_data_impl_cpp_docs.md)

### `ivf_index`

```

module infinity_core:ivf_index_data.impl;

```

[↑ Back to docs](ivf_index_data_impl_cpp_docs.md)

### `ivf_index_data`

```

module infinity_core:ivf_index_data.impl;

```

[↑ Back to docs](ivf_index_data_impl_cpp_docs.md)

### `ivf_index_ptr`

```
IVFIndexInChunk *IVFIndexInChunk::GetNewIVFIndexInChunk(const IndexBase *ivf_index, const ColumnDef *column_def) {
    const auto *ivf_index_ptr = sta...
```

[↑ Back to docs](ivf_index_data_impl_cpp_docs.md)

### `ivf_index_storage`

```
import :index_ivf;
import :ivf_index_storage;
import :index_base;
```

[↑ Back to docs](ivf_index_data_impl_cpp_docs.md)

### `ivf_index_util_func`

```
import :kmeans_partition;
import :ivf_index_util_func;
import :column_meta;
```

[↑ Back to docs](ivf_index_data_impl_cpp_docs.md)

### `ivf_option`

```
    // prepare centroid count
    u64 centroid_count = std::min<u64>(std::sqrt(embedding_count) * ivf_option().centroid_option_.centroids_num_ratio_,
...
```

[↑ Back to docs](ivf_index_data_impl_cpp_docs.md)

### `ivf_option_`

```
    const auto *embedding_info_ptr = static_cast<const EmbeddingInfo *>(data_type->type_info().get());
    return new IVFIndexInChunk(ivf_index_ptr->i...
```

[↑ Back to docs](ivf_index_data_impl_cpp_docs.md)


## K

### `KIND`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](ivf_index_data_impl_cpp_docs.md)

### `kmeans_partition`

```
import :logger;
import :kmeans_partition;
import :ivf_index_util_func;
```

[↑ Back to docs](ivf_index_data_impl_cpp_docs.md)

### `kv_store`

```
import :new_catalog;
import :kv_store;

```

[↑ Back to docs](ivf_index_data_impl_cpp_docs.md)


## L

### `LICENSE`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](ivf_index_data_impl_cpp_docs.md)

### `LOG_WARN`

```
    if (centroid_count == 0) {
        LOG_WARN(std::format("{}: centroid_count is 0. Now change it to 1.", __func__));
        centroid_count = 1;
```

[↑ Back to docs](ivf_index_data_impl_cpp_docs.md)

### `License`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](ivf_index_data_impl_cpp_docs.md)

### `Licensed`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](ivf_index_data_impl_cpp_docs.md)

### `Load`

```

void IVFIndexInChunk::ReadIndexInner(LocalFileHandle &file_handle) { IVF_Index_Storage::Load(file_handle); }

```

[↑ Back to docs](ivf_index_data_impl_cpp_docs.md)

### `LocalFileHandle`

```

void IVFIndexInChunk::SaveIndexInner(LocalFileHandle &file_handle) const { IVF_Index_Storage::Save(file_handle); }

```

[↑ Back to docs](ivf_index_data_impl_cpp_docs.md)

### `LogicalType`

```
                                    const std::shared_ptr<ColumnDef> &column_def) {
    auto Call = [&]<LogicalType column_t> {
        static_assert(...
```

[↑ Back to docs](ivf_index_data_impl_cpp_docs.md)

### `language`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](ivf_index_data_impl_cpp_docs.md)

### `last_block_id_`

```
        BlockID block_id = offset / DEFAULT_BLOCK_CAPACITY;
        if (block_id != last_block_id_) {
            last_block_id_ = block_id;
```

[↑ Back to docs](ivf_index_data_impl_cpp_docs.md)

### `law`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](ivf_index_data_impl_cpp_docs.md)

### `licenses`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](ivf_index_data_impl_cpp_docs.md)

### `limit`

```
// See the License for the specific language governing permissions and
// limitations under the License.

```

[↑ Back to docs](ivf_index_data_impl_cpp_docs.md)

### `limitations`

```
// See the License for the specific language governing permissions and
// limitations under the License.

```

[↑ Back to docs](ivf_index_data_impl_cpp_docs.md)

### `logger`

```
import :column_vector;
import :logger;
import :kmeans_partition;
```

[↑ Back to docs](ivf_index_data_impl_cpp_docs.md)

### `logical_type`

```

import logical_type;
import data_type;
```

[↑ Back to docs](ivf_index_data_impl_cpp_docs.md)


## M

### `make_unique_for_overwrite`

```
    const auto training_embedding_num = std::min<u32>(centroid_count * ivf_option().centroid_option_.min_points_per_centroid_, embedding_count);
    c...
```

[↑ Back to docs](ivf_index_data_impl_cpp_docs.md)

### `max`

```

    BlockID last_block_id_ = std::numeric_limits<BlockID>::max();
    ColumnVector cur_column_vector_;
```

[↑ Back to docs](ivf_index_data_impl_cpp_docs.md)

### `may`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](ivf_index_data_impl_cpp_docs.md)

### `maybe_unused`

```
    {
        [[maybe_unused]] BlockID block_id = start_segment_offset / DEFAULT_BLOCK_CAPACITY;
        BlockOffset block_offset = start_segment_offs...
```

[↑ Back to docs](ivf_index_data_impl_cpp_docs.md)

### `min`

```
    // prepare centroid count
    u64 centroid_count = std::min<u64>(std::sqrt(embedding_count) * ivf_option().centroid_option_.centroids_num_ratio_,
...
```

[↑ Back to docs](ivf_index_data_impl_cpp_docs.md)

### `min_points_per_centroid_`

```
    u64 centroid_count = std::min<u64>(std::sqrt(embedding_count) * ivf_option().centroid_option_.centroids_num_ratio_,
                              ...
```

[↑ Back to docs](ivf_index_data_impl_cpp_docs.md)

### `module`

```

module;

```

[↑ Back to docs](ivf_index_data_impl_cpp_docs.md)

### `mt19937`

```
        std::random_device rd;
        std::mt19937 gen(rd());
        std::ranges::sample(all_pos, std::back_inserter(sample_result), training_embedd...
```

[↑ Back to docs](ivf_index_data_impl_cpp_docs.md)


## N

### `NewCatalog`

```
            ColumnMeta column_meta(column_id_, block_meta);
            status = NewCatalog::GetColumnVector(column_meta, column_meta.get_column_def()...
```

[↑ Back to docs](ivf_index_data_impl_cpp_docs.md)

### `NewIVFDataAccessor`

```

class NewIVFDataAccessor : public IVFDataAccessorBase {
public:
```

[↑ Back to docs](ivf_index_data_impl_cpp_docs.md)

### `Now`

```
    if (centroid_count == 0) {
        LOG_WARN(std::format("{}: centroid_count is 0. Now change it to 1.", __func__));
        centroid_count = 1;
```

[↑ Back to docs](ivf_index_data_impl_cpp_docs.md)

### `namespace`

```

namespace infinity {

```

[↑ Back to docs](ivf_index_data_impl_cpp_docs.md)

### `new`

```
import :segment_meta;
import :new_catalog;
import :kv_store;
```

[↑ Back to docs](ivf_index_data_impl_cpp_docs.md)

### `new_catalog`

```
import :segment_meta;
import :new_catalog;
import :kv_store;
```

[↑ Back to docs](ivf_index_data_impl_cpp_docs.md)

### `not`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](ivf_index_data_impl_cpp_docs.md)

### `numeric_limits`

```

    BlockID last_block_id_ = std::numeric_limits<BlockID>::max();
    ColumnVector cur_column_vector_;
```

[↑ Back to docs](ivf_index_data_impl_cpp_docs.md)


## O

### `obtain`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](ivf_index_data_impl_cpp_docs.md)

### `offset`

```

    const char *GetEmbedding(size_t offset) override {
        size_t block_offset = UpdateColumnVector(offset);
```

[↑ Back to docs](ivf_index_data_impl_cpp_docs.md)

### `operator`

```
            case EmbeddingDataType::kElemUInt8: {
                return CallT.template operator()<EmbeddingDataType::kElemUInt8>();
            }
```

[↑ Back to docs](ivf_index_data_impl_cpp_docs.md)

### `org`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](ivf_index_data_impl_cpp_docs.md)

### `override`

```

    const char *GetEmbedding(size_t offset) override {
        size_t block_offset = UpdateColumnVector(offset);
```

[↑ Back to docs](ivf_index_data_impl_cpp_docs.md)


## P

### `pair`

```

    std::pair<std::span<const char>, size_t> GetMultiVector(size_t offset) override {
        size_t block_offset = UpdateColumnVector(offset);
```

[↑ Back to docs](ivf_index_data_impl_cpp_docs.md)

### `permissions`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](ivf_index_data_impl_cpp_docs.md)

### `prepare`

```
    }
    // prepare centroid count
    u64 centroid_count = std::min<u64>(std::sqrt(embedding_count) * ivf_option().centroid_option_.centroids_num_ra...
```

[↑ Back to docs](ivf_index_data_impl_cpp_docs.md)

### `private`

```

private:
    size_t UpdateColumnVector(size_t offset) {
```

[↑ Back to docs](ivf_index_data_impl_cpp_docs.md)

### `public`

```

class NewIVFDataAccessor : public IVFDataAccessorBase {
public:
```

[↑ Back to docs](ivf_index_data_impl_cpp_docs.md)


## R

### `ReadIndexInner`

```

void IVFIndexInChunk::ReadIndexInner(LocalFileHandle &file_handle) { IVF_Index_Storage::Load(file_handle); }

```

[↑ Back to docs](ivf_index_data_impl_cpp_docs.md)

### `RowID`

```
void IVFIndexInChunk::BuildIVFIndex(SegmentMeta &segment_meta, u32 row_count, std::shared_ptr<ColumnDef> column_def) {
    RowID base_rowid(segment_me...
```

[↑ Back to docs](ivf_index_data_impl_cpp_docs.md)

### `random_device`

```
        sample_result.reserve(training_embedding_num);
        std::random_device rd;
        std::mt19937 gen(rd());
```

[↑ Back to docs](ivf_index_data_impl_cpp_docs.md)

### `ranges`

```
        std::mt19937 gen(rd());
        std::ranges::sample(all_pos, std::back_inserter(sample_result), training_embedding_num, gen);
        std::sor...
```

[↑ Back to docs](ivf_index_data_impl_cpp_docs.md)

### `raw_data`

```
        for (u32 i = 0; i < row_count; ++i) {
            auto [raw_data, embedding_num] = data_accessor->GetMultiVector(i);
            embedding_cou...
```

[↑ Back to docs](ivf_index_data_impl_cpp_docs.md)

### `read`

```
        static_assert(column_t == LogicalType::kMultiVector);
        // read the segment to get total embedding count
        for (u32 i = 0; i < row...
```

[↑ Back to docs](ivf_index_data_impl_cpp_docs.md)

### `reinterpret_cast`

```
            const auto sample_offset = sample_result[i];
            const auto *raw_data = reinterpret_cast<const EmbeddingElementT *>(data_accessor-...
```

[↑ Back to docs](ivf_index_data_impl_cpp_docs.md)

### `required`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](ivf_index_data_impl_cpp_docs.md)

### `reserve`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](ivf_index_data_impl_cpp_docs.md)

### `reserved`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](ivf_index_data_impl_cpp_docs.md)

### `return`

```
        size_t block_offset = UpdateColumnVector(offset);
        return cur_column_vector_.data() + block_offset * cur_column_vector_.data_type_size_...
```

[↑ Back to docs](ivf_index_data_impl_cpp_docs.md)

### `rights`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](ivf_index_data_impl_cpp_docs.md)

### `row`

```
            BlockMeta block_meta(block_id, segment_meta_);
            // auto [row_cnt, status] = block_meta.GetRowCnt();
            auto [row_cnt, ...
```

[↑ Back to docs](ivf_index_data_impl_cpp_docs.md)

### `row_cnt`

```
            BlockMeta block_meta(block_id, segment_meta_);
            // auto [row_cnt, status] = block_meta.GetRowCnt();
            auto [row_cnt, ...
```

[↑ Back to docs](ivf_index_data_impl_cpp_docs.md)

### `row_count`

```

void IVFIndexInChunk::BuildIVFIndex(SegmentMeta &segment_meta, u32 row_count, std::shared_ptr<ColumnDef> column_def) {
    RowID base_rowid(segment_m...
```

[↑ Back to docs](ivf_index_data_impl_cpp_docs.md)


## S

### `Save`

```

void IVFIndexInChunk::SaveIndexInner(LocalFileHandle &file_handle) const { IVF_Index_Storage::Save(file_handle); }

```

[↑ Back to docs](ivf_index_data_impl_cpp_docs.md)

### `SaveIndexInner`

```

void IVFIndexInChunk::SaveIndexInner(LocalFileHandle &file_handle) const { IVF_Index_Storage::Save(file_handle); }

```

[↑ Back to docs](ivf_index_data_impl_cpp_docs.md)

### `See`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](ivf_index_data_impl_cpp_docs.md)

### `SegmentMeta`

```
public:
    NewIVFDataAccessor(SegmentMeta &segment_meta, ColumnID column_id) : segment_meta_(segment_meta), column_id_(column_id) {}

```

[↑ Back to docs](ivf_index_data_impl_cpp_docs.md)

### `SegmentOffset`

```
    using EmbeddingElementT = EmbeddingDataTypeToCppTypeT<embedding_t>;
    const SegmentOffset start_segment_offset = base_rowid.segment_offset_;
   ...
```

[↑ Back to docs](ivf_index_data_impl_cpp_docs.md)

### `sample`

```
        std::iota(all_pos.begin(), all_pos.end(), start_segment_offset);
        std::vector<SegmentOffset> sample_result;
        sample_result.reser...
```

[↑ Back to docs](ivf_index_data_impl_cpp_docs.md)

### `sample_id`

```
        for (u64 i = 0; i < training_embedding_num; ++i) {
            const auto [sample_row, sample_id] = sample_result[i];
            auto [raw_da...
```

[↑ Back to docs](ivf_index_data_impl_cpp_docs.md)

### `sample_offset`

```
        for (u64 i = 0; i < training_embedding_num; ++i) {
            const auto sample_offset = sample_result[i];
            const auto *raw_data =...
```

[↑ Back to docs](ivf_index_data_impl_cpp_docs.md)

### `sample_result`

```
        std::iota(all_pos.begin(), all_pos.end(), start_segment_offset);
        std::vector<SegmentOffset> sample_result;
        sample_result.reser...
```

[↑ Back to docs](ivf_index_data_impl_cpp_docs.md)

### `sample_row`

```
        for (u64 i = 0; i < training_embedding_num; ++i) {
            const auto [sample_row, sample_id] = sample_result[i];
            auto [raw_da...
```

[↑ Back to docs](ivf_index_data_impl_cpp_docs.md)

### `samples`

```
        if (sample_result.size() != training_embedding_num) {
            UnrecoverableError(std::format("{}: sample failed to get {} samples.", __fun...
```

[↑ Back to docs](ivf_index_data_impl_cpp_docs.md)

### `segment`

```
import :block_meta;
import :segment_meta;
import :new_catalog;
```

[↑ Back to docs](ivf_index_data_impl_cpp_docs.md)

### `segment_id`

```
void IVFIndexInChunk::BuildIVFIndex(SegmentMeta &segment_meta, u32 row_count, std::shared_ptr<ColumnDef> column_def) {
    RowID base_rowid(segment_me...
```

[↑ Back to docs](ivf_index_data_impl_cpp_docs.md)

### `segment_meta`

```
import :block_meta;
import :segment_meta;
import :new_catalog;
```

[↑ Back to docs](ivf_index_data_impl_cpp_docs.md)

### `segment_meta_`

```
public:
    NewIVFDataAccessor(SegmentMeta &segment_meta, ColumnID column_id) : segment_meta_(segment_meta), column_id_(column_id) {}

```

[↑ Back to docs](ivf_index_data_impl_cpp_docs.md)

### `segment_offset_`

```
    using EmbeddingElementT = EmbeddingDataTypeToCppTypeT<embedding_t>;
    const SegmentOffset start_segment_offset = base_rowid.segment_offset_;
   ...
```

[↑ Back to docs](ivf_index_data_impl_cpp_docs.md)

### `segment_row_to_read`

```
        BlockOffset block_offset = start_segment_offset % DEFAULT_BLOCK_CAPACITY;
        u32 segment_row_to_read = row_count;
        SegmentOffset c...
```

[↑ Back to docs](ivf_index_data_impl_cpp_docs.md)

### `shared_ptr`

```

void IVFIndexInChunk::BuildIVFIndex(SegmentMeta &segment_meta, u32 row_count, std::shared_ptr<ColumnDef> column_def) {
    RowID base_rowid(segment_m...
```

[↑ Back to docs](ivf_index_data_impl_cpp_docs.md)

### `size`

```

    const char *GetEmbedding(size_t offset) override {
        size_t block_offset = UpdateColumnVector(offset);
```

[↑ Back to docs](ivf_index_data_impl_cpp_docs.md)

### `size_t`

```

    const char *GetEmbedding(size_t offset) override {
        size_t block_offset = UpdateColumnVector(offset);
```

[↑ Back to docs](ivf_index_data_impl_cpp_docs.md)

### `software`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](ivf_index_data_impl_cpp_docs.md)

### `sort`

```
        std::ranges::sample(all_pos, std::back_inserter(sample_result), training_embedding_num, gen);
        std::sort(sample_result.begin(), sample_...
```

[↑ Back to docs](ivf_index_data_impl_cpp_docs.md)

### `span`

```

    std::pair<std::span<const char>, size_t> GetMultiVector(size_t offset) override {
        size_t block_offset = UpdateColumnVector(offset);
```

[↑ Back to docs](ivf_index_data_impl_cpp_docs.md)

### `specific`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](ivf_index_data_impl_cpp_docs.md)

### `sqrt`

```
    // prepare centroid count
    u64 centroid_count = std::min<u64>(std::sqrt(embedding_count) * ivf_option().centroid_option_.centroids_num_ratio_,
...
```

[↑ Back to docs](ivf_index_data_impl_cpp_docs.md)

### `src_ptr`

```
            } else {
                const auto *src_ptr = raw_data;
                auto *target_ptr = training_data.get() + i * embedding_dimension(...
```

[↑ Back to docs](ivf_index_data_impl_cpp_docs.md)

### `start_segment_offset`

```
    using EmbeddingElementT = EmbeddingDataTypeToCppTypeT<embedding_t>;
    const SegmentOffset start_segment_offset = base_rowid.segment_offset_;
   ...
```

[↑ Back to docs](ivf_index_data_impl_cpp_docs.md)

### `static_assert`

```
    auto Call = [&]<LogicalType column_t> {
        static_assert(column_t == LogicalType::kEmbedding || column_t == LogicalType::kMultiVector);
     ...
```

[↑ Back to docs](ivf_index_data_impl_cpp_docs.md)

### `static_cast`

```
        };
        switch (static_cast<const EmbeddingInfo *>(column_def->type()->type_info().get())->Type()) {
            case EmbeddingDataType::kE...
```

[↑ Back to docs](ivf_index_data_impl_cpp_docs.md)

### `status`

```
import :infinity_exception;
import :status;
import :default_values;
```

[↑ Back to docs](ivf_index_data_impl_cpp_docs.md)

### `std`

```

import std;

```

[↑ Back to docs](ivf_index_data_impl_cpp_docs.md)

### `switch`

```
        };
        switch (static_cast<const EmbeddingInfo *>(column_def->type()->type_info().get())->Type()) {
            case EmbeddingDataType::kE...
```

[↑ Back to docs](ivf_index_data_impl_cpp_docs.md)


## T

### `ToString`

```
            default: {
                UnrecoverableError(std::format("Invalid embedding data type {} for IVF index", column_def->type()->ToString()))...
```

[↑ Back to docs](ivf_index_data_impl_cpp_docs.md)

### `Train`

```
    // build centroids
    Train(training_embedding_num, training_data.get(), centroid_count);
    // add data
```

[↑ Back to docs](ivf_index_data_impl_cpp_docs.md)

### `Type`

```
                                    const std::shared_ptr<ColumnDef> &column_def) {
    auto Call = [&]<LogicalType column_t> {
        static_assert(...
```

[↑ Back to docs](ivf_index_data_impl_cpp_docs.md)

### `target_ptr`

```
                const auto *src_ptr = raw_data;
                auto *target_ptr = training_data.get() + i * embedding_dimension();
                fo...
```

[↑ Back to docs](ivf_index_data_impl_cpp_docs.md)

### `template`

```
            case EmbeddingDataType::kElemUInt8: {
                return CallT.template operator()<EmbeddingDataType::kElemUInt8>();
            }
```

[↑ Back to docs](ivf_index_data_impl_cpp_docs.md)

### `the`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](ivf_index_data_impl_cpp_docs.md)

### `this`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](ivf_index_data_impl_cpp_docs.md)

### `total`

```
        static_assert(column_t == LogicalType::kMultiVector);
        // read the segment to get total embedding count
        for (u32 i = 0; i < row...
```

[↑ Back to docs](ivf_index_data_impl_cpp_docs.md)

### `training`

```
    }
    // prepare training data
    if (centroid_count > std::numeric_limits<u32>::max()) {
```

[↑ Back to docs](ivf_index_data_impl_cpp_docs.md)

### `training_data`

```
    const auto training_embedding_num = std::min<u32>(centroid_count * ivf_option().centroid_option_.min_points_per_centroid_, embedding_count);
    c...
```

[↑ Back to docs](ivf_index_data_impl_cpp_docs.md)

### `training_embedding_num`

```
    }
    const auto training_embedding_num = std::min<u32>(centroid_count * ivf_option().centroid_option_.min_points_per_centroid_, embedding_count);...
```

[↑ Back to docs](ivf_index_data_impl_cpp_docs.md)

### `type`

```

import logical_type;
import data_type;
```

[↑ Back to docs](ivf_index_data_impl_cpp_docs.md)

### `type_info`

```
        };
        switch (static_cast<const EmbeddingInfo *>(column_def->type()->type_info().get())->Type()) {
            case EmbeddingDataType::kE...
```

[↑ Back to docs](ivf_index_data_impl_cpp_docs.md)


## U

### `Unless`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](ivf_index_data_impl_cpp_docs.md)

### `UnrecoverableError`

```
            if (!status.ok()) {
                UnrecoverableError("Get row count failed");
            }
```

[↑ Back to docs](ivf_index_data_impl_cpp_docs.md)

### `UpdateColumnVector`

```
    const char *GetEmbedding(size_t offset) override {
        size_t block_offset = UpdateColumnVector(offset);
        return cur_column_vector_.dat...
```

[↑ Back to docs](ivf_index_data_impl_cpp_docs.md)

### `u32`

```

void IVFIndexInChunk::BuildIVFIndex(SegmentMeta &segment_meta, u32 row_count, std::shared_ptr<ColumnDef> column_def) {
    RowID base_rowid(segment_m...
```

[↑ Back to docs](ivf_index_data_impl_cpp_docs.md)

### `u64`

```
    const SegmentOffset start_segment_offset = base_rowid.segment_offset_;
    u64 embedding_count = 0;
    std::deque<std::pair<u32, u32>> all_embedd...
```

[↑ Back to docs](ivf_index_data_impl_cpp_docs.md)

### `under`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](ivf_index_data_impl_cpp_docs.md)

### `unlikely`

```
                                     const std::shared_ptr<ColumnDef> &column_def) {
    if (row_count <= 0) [[unlikely]] {
        UnrecoverableError...
```

[↑ Back to docs](ivf_index_data_impl_cpp_docs.md)

### `use`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](ivf_index_data_impl_cpp_docs.md)

### `using`

```
    }
    using EmbeddingElementT = EmbeddingDataTypeToCppTypeT<embedding_t>;
    const SegmentOffset start_segment_offset = base_rowid.segment_offset...
```

[↑ Back to docs](ivf_index_data_impl_cpp_docs.md)


## V

### `Version`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](ivf_index_data_impl_cpp_docs.md)

### `vector`

```
import :default_values;
import :column_vector;
import :logger;
```

[↑ Back to docs](ivf_index_data_impl_cpp_docs.md)

### `void`

```

void IVFIndexInChunk::BuildIVFIndex(SegmentMeta &segment_meta, u32 row_count, std::shared_ptr<ColumnDef> column_def) {
    RowID base_rowid(segment_m...
```

[↑ Back to docs](ivf_index_data_impl_cpp_docs.md)


## W

### `WARRANTIES`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](ivf_index_data_impl_cpp_docs.md)

### `WITHOUT`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](ivf_index_data_impl_cpp_docs.md)

### `while`

```
        SegmentOffset current_segment_offset = start_segment_offset;
        while (segment_row_to_read) {
            const auto block_row_to_read = ...
```

[↑ Back to docs](ivf_index_data_impl_cpp_docs.md)

### `with`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](ivf_index_data_impl_cpp_docs.md)

### `writing`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](ivf_index_data_impl_cpp_docs.md)

### `www`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](ivf_index_data_impl_cpp_docs.md)


## Y

### `You`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](ivf_index_data_impl_cpp_docs.md)

### `you`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](ivf_index_data_impl_cpp_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
