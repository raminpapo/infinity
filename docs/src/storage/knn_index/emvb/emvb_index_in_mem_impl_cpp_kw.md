# Keywords Index: emvb_index_in_mem_impl.cpp

**Source:** `src/storage/knn_index/emvb/emvb_index_in_mem_impl.cpp`
**Total Keywords:** 221

---


## A

### `ANY`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](emvb_index_in_mem_impl_cpp_docs.md)

### `AddOneDocEmbeddings`

```
            auto [raw_data, embedding_num] = column_vector.GetTensorRaw(row_offset + i);
            emvb_index_->AddOneDocEmbeddings(reinterpret_cast...
```

[↑ Back to docs](emvb_index_in_mem_impl_cpp_docs.md)

### `All`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](emvb_index_in_mem_impl_cpp_docs.md)

### `Apache`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](emvb_index_in_mem_impl_cpp_docs.md)

### `agreed`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](emvb_index_in_mem_impl_cpp_docs.md)

### `and`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](emvb_index_in_mem_impl_cpp_docs.md)

### `apache`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](emvb_index_in_mem_impl_cpp_docs.md)

### `applicable`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](emvb_index_in_mem_impl_cpp_docs.md)

### `auto`

```
        for (u32 i = 0; i < row_count; ++i) {
            auto [raw_data, embedding_num] = column_vector.GetTensorRaw(row_offset + i);
            emv...
```

[↑ Back to docs](emvb_index_in_mem_impl_cpp_docs.md)


## B

### `BASIS`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](emvb_index_in_mem_impl_cpp_docs.md)

### `Bitmask`

```
// return id: offset in the segment
std::variant<std::pair<u32, u32>, EMVBInMemQueryResultType> EMVBIndexInMem::SearchWithBitmask(const f32 *query_ptr...
```

[↑ Back to docs](emvb_index_in_mem_impl_cpp_docs.md)

### `BlockIndex`

```
                                                                                              Bitmask &bitmask,
                                      ...
```

[↑ Back to docs](emvb_index_in_mem_impl_cpp_docs.md)

### `BufferHandle`

```

    BufferHandle handle = buffer_obj->Load();
    auto data_ptr = static_cast<EMVBIndex *>(handle.GetDataMut());
```

[↑ Back to docs](emvb_index_in_mem_impl_cpp_docs.md)

### `BufferObj`

```

void EMVBIndexInMem::Dump(BufferObj *buffer_obj) {
    std::unique_lock lock(rw_mutex_);
```

[↑ Back to docs](emvb_index_in_mem_impl_cpp_docs.md)

### `BuildEMVBIndex`

```
            SegmentMeta segment_meta(segment_id_, table_meta);
            emvb_index_->BuildEMVBIndex(begin_row_id_, row_count_, segment_meta, column...
```

[↑ Back to docs](emvb_index_in_mem_impl_cpp_docs.md)

### `begin_row_id`

```
                               const u32 embedding_dimension,
                               const RowID begin_row_id,
                               ...
```

[↑ Back to docs](emvb_index_in_mem_impl_cpp_docs.md)

### `begin_row_id_`

```
    : residual_pq_subspace_num_(residual_pq_subspace_num), residual_pq_subspace_bits_(residual_pq_subspace_bits),
      embedding_dimension_(embedding...
```

[↑ Back to docs](emvb_index_in_mem_impl_cpp_docs.md)

### `begin_ts`

```
                            KVInstance &kv_instance,
                            TxnTimeStamp begin_ts,
                            MetaCache *meta_ca...
```

[↑ Back to docs](emvb_index_in_mem_impl_cpp_docs.md)

### `bitmask`

```
                                                                                              const u32 top_n,
                                       ...
```

[↑ Back to docs](emvb_index_in_mem_impl_cpp_docs.md)

### `block_column_iter`

```
import :buffer_manager;
import :block_column_iter;
import :infinity_exception;
```

[↑ Back to docs](emvb_index_in_mem_impl_cpp_docs.md)

### `block_index`

```
import :column_vector;
import :block_index;
import :table_meta;
```

[↑ Back to docs](emvb_index_in_mem_impl_cpp_docs.md)

### `buffer_handle`

```
import :index_emvb;
import :buffer_handle;
import :index_base;
```

[↑ Back to docs](emvb_index_in_mem_impl_cpp_docs.md)

### `buffer_manager`

```
import :default_values;
import :buffer_manager;
import :block_column_iter;
```

[↑ Back to docs](emvb_index_in_mem_impl_cpp_docs.md)

### `buffer_obj`

```
import :new_txn;
import :buffer_obj;
import :kv_store;
```

[↑ Back to docs](emvb_index_in_mem_impl_cpp_docs.md)

### `build`

```
      embedding_dimension_(embedding_dimension), begin_row_id_(begin_row_id), column_def_(std::move(column_def)) {
    // build_index_threshold_
    /...
```

[↑ Back to docs](emvb_index_in_mem_impl_cpp_docs.md)

### `build_index_threshold_`

```
      embedding_dimension_(embedding_dimension), begin_row_id_(begin_row_id), column_def_(std::move(column_def)) {
    // build_index_threshold_
    /...
```

[↑ Back to docs](emvb_index_in_mem_impl_cpp_docs.md)

### `built`

```
    std::unique_lock lock(rw_mutex_);
    if (is_built_.test(std::memory_order_acquire)) {
        for (u32 i = 0; i < row_count; ++i) {
```

[↑ Back to docs](emvb_index_in_mem_impl_cpp_docs.md)


## C

### `CONDITIONS`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](emvb_index_in_mem_impl_cpp_docs.md)

### `ChunkIndexMetaInfo`

```

const ChunkIndexMetaInfo EMVBIndexInMem::GetChunkIndexMetaInfo() const { return ChunkIndexMetaInfo{"", begin_row_id_, GetRowCount(), 0, 0}; }
} // na...
```

[↑ Back to docs](emvb_index_in_mem_impl_cpp_docs.md)

### `ColumnDef`

```
                               const RowID begin_row_id,
                               std::shared_ptr<ColumnDef> column_def)
    : residual_pq_subsp...
```

[↑ Back to docs](emvb_index_in_mem_impl_cpp_docs.md)

### `ColumnVector`

```

void EMVBIndexInMem::Insert(const ColumnVector &column_vector,
                            u32 row_offset,
```

[↑ Back to docs](emvb_index_in_mem_impl_cpp_docs.md)

### `Copyright`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](emvb_index_in_mem_impl_cpp_docs.md)

### `call`

```
    auto data_ptr = static_cast<EMVBIndex *>(handle.GetDataMut());
    *data_ptr = std::move(*emvb_index_); // call move in lock
    emvb_index_.reset...
```

[↑ Back to docs](emvb_index_in_mem_impl_cpp_docs.md)

### `centroid_nprobe`

```
                                                                                              const TxnTimeStamp begin_ts,
                           ...
```

[↑ Back to docs](emvb_index_in_mem_impl_cpp_docs.md)

### `centroids`

```
    // need embedding num:
    // 1. (32 ~ 256) * n_centroids_ for centroids
    // 2. (32 ~ 256) * (1 << residual_pq_subspace_bits) for residual prod...
```

[↑ Back to docs](emvb_index_in_mem_impl_cpp_docs.md)

### `chunk_index_meta`

```
import :kv_store;
import :chunk_index_meta;

```

[↑ Back to docs](emvb_index_in_mem_impl_cpp_docs.md)

### `clear`

```
    }
    is_built_.clear(std::memory_order_release);

```

[↑ Back to docs](emvb_index_in_mem_impl_cpp_docs.md)

### `column_def`

```
import internal_types;
import column_def;
import logical_type;
```

[↑ Back to docs](emvb_index_in_mem_impl_cpp_docs.md)

### `column_def_`

```
    : residual_pq_subspace_num_(residual_pq_subspace_num), residual_pq_subspace_bits_(residual_pq_subspace_bits),
      embedding_dimension_(embedding...
```

[↑ Back to docs](emvb_index_in_mem_impl_cpp_docs.md)

### `column_vector`

```
import :emvb_product_quantization;
import :column_vector;
import :block_index;
```

[↑ Back to docs](emvb_index_in_mem_impl_cpp_docs.md)

### `compliance`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](emvb_index_in_mem_impl_cpp_docs.md)

### `consistent`

```
            if (emvb_index_->GetDocNum() != row_count_ || emvb_index_->GetTotalEmbeddingNum() != embedding_count_) {
                UnrecoverableErro...
```

[↑ Back to docs](emvb_index_in_mem_impl_cpp_docs.md)

### `const`

```

EMVBIndexInMem::EMVBIndexInMem(const u32 residual_pq_subspace_num,
                               const u32 residual_pq_subspace_bits,
```

[↑ Back to docs](emvb_index_in_mem_impl_cpp_docs.md)

### `copy`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](emvb_index_in_mem_impl_cpp_docs.md)


## D

### `Dimension`

```
    }
    const u32 embedding_dimension = embedding_type->Dimension();
    return std::make_shared<EMVBIndexInMem>(residual_pq_subspace_num, residual_...
```

[↑ Back to docs](emvb_index_in_mem_impl_cpp_docs.md)

### `Dump`

```

void EMVBIndexInMem::Dump(BufferObj *buffer_obj) {
    std::unique_lock lock(rw_mutex_);
```

[↑ Back to docs](emvb_index_in_mem_impl_cpp_docs.md)

### `data`

```
        for (u32 i = 0; i < row_count; ++i) {
            auto [raw_data, embedding_num] = column_vector.GetTensorRaw(row_offset + i);
            emv...
```

[↑ Back to docs](emvb_index_in_mem_impl_cpp_docs.md)

### `data_ptr`

```
    BufferHandle handle = buffer_obj->Load();
    auto data_ptr = static_cast<EMVBIndex *>(handle.GetDataMut());
    *data_ptr = std::move(*emvb_index...
```

[↑ Back to docs](emvb_index_in_mem_impl_cpp_docs.md)

### `data_type`

```
    const u32 residual_pq_subspace_bits = emvb_def->residual_pq_subspace_bits_;
    const auto data_type = column_def->type();
    if (data_type->type...
```

[↑ Back to docs](emvb_index_in_mem_impl_cpp_docs.md)

### `db_id_str_`

```

            TableMeta table_meta(db_id_str_, table_id_str_, table_name_, &kv_instance, begin_ts, MAX_TIMESTAMP, meta_cache);
            SegmentMeta ...
```

[↑ Back to docs](emvb_index_in_mem_impl_cpp_docs.md)

### `default_values`

```
import :roaring_bitmap;
import :default_values;
import :buffer_manager;
```

[↑ Back to docs](emvb_index_in_mem_impl_cpp_docs.md)

### `distributed`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](emvb_index_in_mem_impl_cpp_docs.md)

### `doc`

```
            if (emvb_index_->GetDocNum() != row_count_ || emvb_index_->GetTotalEmbeddingNum() != embedding_count_) {
                UnrecoverableErro...
```

[↑ Back to docs](emvb_index_in_mem_impl_cpp_docs.md)

### `dynamic_cast`

```
EMVBIndexInMem::NewEMVBIndexInMem(const std::shared_ptr<IndexBase> &index_base, const std::shared_ptr<ColumnDef> &column_def, RowID begin_row_id) {
  ...
```

[↑ Back to docs](emvb_index_in_mem_impl_cpp_docs.md)


## E

### `EMVBInMemQueryResultType`

```
// return id: offset in the segment
std::variant<std::pair<u32, u32>, EMVBInMemQueryResultType> EMVBIndexInMem::SearchWithBitmask(const f32 *query_ptr...
```

[↑ Back to docs](emvb_index_in_mem_impl_cpp_docs.md)

### `EMVBIndex`

```

EMVBIndexInMem::EMVBIndexInMem(const u32 residual_pq_subspace_num,
                               const u32 residual_pq_subspace_bits,
```

[↑ Back to docs](emvb_index_in_mem_impl_cpp_docs.md)

### `EMVBIndexInMem`

```

EMVBIndexInMem::EMVBIndexInMem(const u32 residual_pq_subspace_num,
                               const u32 residual_pq_subspace_bits,
```

[↑ Back to docs](emvb_index_in_mem_impl_cpp_docs.md)

### `EmbeddingDataType`

```
    const auto embedding_type = static_cast<const EmbeddingInfo *>(data_type->type_info().get());
    if (embedding_type->Type() != EmbeddingDataType:...
```

[↑ Back to docs](emvb_index_in_mem_impl_cpp_docs.md)

### `EmbeddingInfo`

```
    }
    const auto embedding_type = static_cast<const EmbeddingInfo *>(data_type->type_info().get());
    if (embedding_type->Type() != EmbeddingDat...
```

[↑ Back to docs](emvb_index_in_mem_impl_cpp_docs.md)

### `either`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](emvb_index_in_mem_impl_cpp_docs.md)

### `else`

```
        }
    } else {
        for (u32 i = 0; i < row_count; ++i) {
```

[↑ Back to docs](emvb_index_in_mem_impl_cpp_docs.md)

### `embedding`

```
import type_info;
import embedding_info;

```

[↑ Back to docs](emvb_index_in_mem_impl_cpp_docs.md)

### `embedding_count_`

```
            ++row_count_;
            embedding_count_ += embedding_num;
        }
```

[↑ Back to docs](emvb_index_in_mem_impl_cpp_docs.md)

### `embedding_dimension`

```
                               const u32 residual_pq_subspace_bits,
                               const u32 embedding_dimension,
                    ...
```

[↑ Back to docs](emvb_index_in_mem_impl_cpp_docs.md)

### `embedding_dimension_`

```
    : residual_pq_subspace_num_(residual_pq_subspace_num), residual_pq_subspace_bits_(residual_pq_subspace_bits),
      embedding_dimension_(embedding...
```

[↑ Back to docs](emvb_index_in_mem_impl_cpp_docs.md)

### `embedding_info`

```
import type_info;
import embedding_info;

```

[↑ Back to docs](emvb_index_in_mem_impl_cpp_docs.md)

### `embedding_num`

```
        for (u32 i = 0; i < row_count; ++i) {
            auto [raw_data, embedding_num] = column_vector.GetTensorRaw(row_offset + i);
            emv...
```

[↑ Back to docs](emvb_index_in_mem_impl_cpp_docs.md)

### `embedding_type`

```
    }
    const auto embedding_type = static_cast<const EmbeddingInfo *>(data_type->type_info().get());
    if (embedding_type->Type() != EmbeddingDat...
```

[↑ Back to docs](emvb_index_in_mem_impl_cpp_docs.md)

### `emvb_def`

```
EMVBIndexInMem::NewEMVBIndexInMem(const std::shared_ptr<IndexBase> &index_base, const std::shared_ptr<ColumnDef> &column_def, RowID begin_row_id) {
  ...
```

[↑ Back to docs](emvb_index_in_mem_impl_cpp_docs.md)

### `emvb_index`

```

module infinity_core:emvb_index_in_mem.impl;

```

[↑ Back to docs](emvb_index_in_mem_impl_cpp_docs.md)

### `emvb_index_`

```

module infinity_core:emvb_index_in_mem.impl;

```

[↑ Back to docs](emvb_index_in_mem_impl_cpp_docs.md)

### `emvb_index_in_mem`

```

module infinity_core:emvb_index_in_mem.impl;

```

[↑ Back to docs](emvb_index_in_mem_impl_cpp_docs.md)

### `emvb_product_quantization`

```
import :index_base;
import :emvb_product_quantization;
import :column_vector;
```

[↑ Back to docs](emvb_index_in_mem_impl_cpp_docs.md)

### `enough`

```
        }
        // build index if have enough data
        if (embedding_count_ >= build_index_threshold_) {
```

[↑ Back to docs](emvb_index_in_mem_impl_cpp_docs.md)

### `except`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](emvb_index_in_mem_impl_cpp_docs.md)

### `execute`

```
    }
    // execute exhaustive search
    return std::make_pair(begin_row_id_.segment_offset_, row_count_);
```

[↑ Back to docs](emvb_index_in_mem_impl_cpp_docs.md)

### `exhaustive`

```
    }
    // execute exhaustive search
    return std::make_pair(begin_row_id_.segment_offset_, row_count_);
```

[↑ Back to docs](emvb_index_in_mem_impl_cpp_docs.md)

### `express`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](emvb_index_in_mem_impl_cpp_docs.md)


## F

### `f32`

```
            auto [raw_data, embedding_num] = column_vector.GetTensorRaw(row_offset + i);
            emvb_index_->AddOneDocEmbeddings(reinterpret_cast...
```

[↑ Back to docs](emvb_index_in_mem_impl_cpp_docs.md)

### `file`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](emvb_index_in_mem_impl_cpp_docs.md)

### `float`

```
    if (embedding_type->Type() != EmbeddingDataType::kElemFloat) {
        UnrecoverableError("EMVBIndex only supports float type");
    }
```

[↑ Back to docs](emvb_index_in_mem_impl_cpp_docs.md)

### `for`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](emvb_index_in_mem_impl_cpp_docs.md)


## G

### `GetChunkIndexMetaInfo`

```

const ChunkIndexMetaInfo EMVBIndexInMem::GetChunkIndexMetaInfo() const { return ChunkIndexMetaInfo{"", begin_row_id_, GetRowCount(), 0, 0}; }
} // na...
```

[↑ Back to docs](emvb_index_in_mem_impl_cpp_docs.md)

### `GetDataMut`

```
    BufferHandle handle = buffer_obj->Load();
    auto data_ptr = static_cast<EMVBIndex *>(handle.GetDataMut());
    *data_ptr = std::move(*emvb_index...
```

[↑ Back to docs](emvb_index_in_mem_impl_cpp_docs.md)

### `GetDocNum`

```
            emvb_index_->BuildEMVBIndex(begin_row_id_, row_count_, segment_meta, column_def_);
            if (emvb_index_->GetDocNum() != row_count_ ...
```

[↑ Back to docs](emvb_index_in_mem_impl_cpp_docs.md)

### `GetRowCount`

```

u32 EMVBIndexInMem::GetRowCount() const {
    std::shared_lock lock(rw_mutex_);
```

[↑ Back to docs](emvb_index_in_mem_impl_cpp_docs.md)

### `GetTensorRaw`

```
        for (u32 i = 0; i < row_count; ++i) {
            auto [raw_data, embedding_num] = column_vector.GetTensorRaw(row_offset + i);
            emv...
```

[↑ Back to docs](emvb_index_in_mem_impl_cpp_docs.md)

### `GetTotalEmbeddingNum`

```
            emvb_index_->BuildEMVBIndex(begin_row_id_, row_count_, segment_meta, column_def_);
            if (emvb_index_->GetDocNum() != row_count_ ...
```

[↑ Back to docs](emvb_index_in_mem_impl_cpp_docs.md)

### `get`

```
EMVBIndexInMem::NewEMVBIndexInMem(const std::shared_ptr<IndexBase> &index_base, const std::shared_ptr<ColumnDef> &column_def, RowID begin_row_id) {
  ...
```

[↑ Back to docs](emvb_index_in_mem_impl_cpp_docs.md)

### `governing`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](emvb_index_in_mem_impl_cpp_docs.md)


## H

### `handle`

```
import :index_emvb;
import :buffer_handle;
import :index_base;
```

[↑ Back to docs](emvb_index_in_mem_impl_cpp_docs.md)

### `have`

```
        }
        // build index if have enough data
        if (embedding_count_ >= build_index_threshold_) {
```

[↑ Back to docs](emvb_index_in_mem_impl_cpp_docs.md)

### `https`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](emvb_index_in_mem_impl_cpp_docs.md)


## I

### `Inc`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](emvb_index_in_mem_impl_cpp_docs.md)

### `IndexBase`

```
std::shared_ptr<EMVBIndexInMem>
EMVBIndexInMem::NewEMVBIndexInMem(const std::shared_ptr<IndexBase> &index_base, const std::shared_ptr<ColumnDef> &colu...
```

[↑ Back to docs](emvb_index_in_mem_impl_cpp_docs.md)

### `IndexEMVB`

```
EMVBIndexInMem::NewEMVBIndexInMem(const std::shared_ptr<IndexBase> &index_base, const std::shared_ptr<ColumnDef> &column_def, RowID begin_row_id) {
  ...
```

[↑ Back to docs](emvb_index_in_mem_impl_cpp_docs.md)

### `InfiniFlow`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](emvb_index_in_mem_impl_cpp_docs.md)

### `Insert`

```

void EMVBIndexInMem::Insert(const ColumnVector &column_vector,
                            u32 row_offset,
```

[↑ Back to docs](emvb_index_in_mem_impl_cpp_docs.md)

### `impl`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](emvb_index_in_mem_impl_cpp_docs.md)

### `implied`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](emvb_index_in_mem_impl_cpp_docs.md)

### `import`

```

import :emvb_index_in_mem;
import :roaring_bitmap;
```

[↑ Back to docs](emvb_index_in_mem_impl_cpp_docs.md)

### `index`

```

module infinity_core:emvb_index_in_mem.impl;

```

[↑ Back to docs](emvb_index_in_mem_impl_cpp_docs.md)

### `index_base`

```
import :buffer_handle;
import :index_base;
import :emvb_product_quantization;
```

[↑ Back to docs](emvb_index_in_mem_impl_cpp_docs.md)

### `index_emvb`

```
import :emvb_index;
import :index_emvb;
import :buffer_handle;
```

[↑ Back to docs](emvb_index_in_mem_impl_cpp_docs.md)

### `infinity`

```

module infinity_core:emvb_index_in_mem.impl;

```

[↑ Back to docs](emvb_index_in_mem_impl_cpp_docs.md)

### `infinity_core`

```

module infinity_core:emvb_index_in_mem.impl;

```

[↑ Back to docs](emvb_index_in_mem_impl_cpp_docs.md)

### `infinity_exception`

```
import :block_column_iter;
import :infinity_exception;
import :emvb_index;
```

[↑ Back to docs](emvb_index_in_mem_impl_cpp_docs.md)

### `internal_types`

```
import logical_type;
import internal_types;
import column_def;
```

[↑ Back to docs](emvb_index_in_mem_impl_cpp_docs.md)

### `is_built_`

```
    std::unique_lock lock(rw_mutex_);
    if (is_built_.test(std::memory_order_acquire)) {
        for (u32 i = 0; i < row_count; ++i) {
```

[↑ Back to docs](emvb_index_in_mem_impl_cpp_docs.md)


## K

### `KIND`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](emvb_index_in_mem_impl_cpp_docs.md)

### `KVInstance`

```
                            u32 row_count,
                            KVInstance &kv_instance,
                            TxnTimeStamp begin_ts,
```

[↑ Back to docs](emvb_index_in_mem_impl_cpp_docs.md)

### `kv_instance`

```
                            u32 row_count,
                            KVInstance &kv_instance,
                            TxnTimeStamp begin_ts,
```

[↑ Back to docs](emvb_index_in_mem_impl_cpp_docs.md)

### `kv_store`

```
import :buffer_obj;
import :kv_store;
import :chunk_index_meta;
```

[↑ Back to docs](emvb_index_in_mem_impl_cpp_docs.md)


## L

### `LICENSE`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](emvb_index_in_mem_impl_cpp_docs.md)

### `License`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](emvb_index_in_mem_impl_cpp_docs.md)

### `Licensed`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](emvb_index_in_mem_impl_cpp_docs.md)

### `Load`

```

    BufferHandle handle = buffer_obj->Load();
    auto data_ptr = static_cast<EMVBIndex *>(handle.GetDataMut());
```

[↑ Back to docs](emvb_index_in_mem_impl_cpp_docs.md)

### `LogicalType`

```
    const auto data_type = column_def->type();
    if (data_type->type() != LogicalType::kTensor) {
        UnrecoverableError("EMVBIndex only support...
```

[↑ Back to docs](emvb_index_in_mem_impl_cpp_docs.md)

### `language`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](emvb_index_in_mem_impl_cpp_docs.md)

### `law`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](emvb_index_in_mem_impl_cpp_docs.md)

### `licenses`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](emvb_index_in_mem_impl_cpp_docs.md)

### `limitations`

```
// See the License for the specific language governing permissions and
// limitations under the License.

```

[↑ Back to docs](emvb_index_in_mem_impl_cpp_docs.md)

### `lock`

```
import :buffer_manager;
import :block_column_iter;
import :infinity_exception;
```

[↑ Back to docs](emvb_index_in_mem_impl_cpp_docs.md)

### `logical_type`

```

import logical_type;
import internal_types;
```

[↑ Back to docs](emvb_index_in_mem_impl_cpp_docs.md)


## M

### `MAX_TIMESTAMP`

```

            TableMeta table_meta(db_id_str_, table_id_str_, table_name_, &kv_instance, begin_ts, MAX_TIMESTAMP, meta_cache);
            SegmentMeta ...
```

[↑ Back to docs](emvb_index_in_mem_impl_cpp_docs.md)

### `MetaCache`

```
                            TxnTimeStamp begin_ts,
                            MetaCache *meta_cache) {
    std::unique_lock lock(rw_mutex_);
```

[↑ Back to docs](emvb_index_in_mem_impl_cpp_docs.md)

### `make_pair`

```
    // execute exhaustive search
    return std::make_pair(begin_row_id_.segment_offset_, row_count_);
}
```

[↑ Back to docs](emvb_index_in_mem_impl_cpp_docs.md)

### `make_shared`

```
    const u32 embedding_dimension = embedding_type->Dimension();
    return std::make_shared<EMVBIndexInMem>(residual_pq_subspace_num, residual_pq_sub...
```

[↑ Back to docs](emvb_index_in_mem_impl_cpp_docs.md)

### `make_unique`

```
        if (embedding_count_ >= build_index_threshold_) {
            emvb_index_ = std::make_unique<EMVBIndex>(begin_row_id_.segment_offset_,
       ...
```

[↑ Back to docs](emvb_index_in_mem_impl_cpp_docs.md)

### `may`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](emvb_index_in_mem_impl_cpp_docs.md)

### `memory_order_acquire`

```
    std::unique_lock lock(rw_mutex_);
    if (is_built_.test(std::memory_order_acquire)) {
        for (u32 i = 0; i < row_count; ++i) {
```

[↑ Back to docs](emvb_index_in_mem_impl_cpp_docs.md)

### `memory_order_release`

```
            }
            is_built_.test_and_set(std::memory_order_release);
        }
```

[↑ Back to docs](emvb_index_in_mem_impl_cpp_docs.md)

### `meta_cache`

```
                            TxnTimeStamp begin_ts,
                            MetaCache *meta_cache) {
    std::unique_lock lock(rw_mutex_);
```

[↑ Back to docs](emvb_index_in_mem_impl_cpp_docs.md)

### `module`

```

module infinity_core:emvb_index_in_mem.impl;

```

[↑ Back to docs](emvb_index_in_mem_impl_cpp_docs.md)

### `move`

```
    : residual_pq_subspace_num_(residual_pq_subspace_num), residual_pq_subspace_bits_(residual_pq_subspace_bits),
      embedding_dimension_(embedding...
```

[↑ Back to docs](emvb_index_in_mem_impl_cpp_docs.md)


## N

### `NewEMVBIndexInMem`

```
std::shared_ptr<EMVBIndexInMem>
EMVBIndexInMem::NewEMVBIndexInMem(const std::shared_ptr<IndexBase> &index_base, const std::shared_ptr<ColumnDef> &colu...
```

[↑ Back to docs](emvb_index_in_mem_impl_cpp_docs.md)

### `n_centroids_`

```
    // need embedding num:
    // 1. (32 ~ 256) * n_centroids_ for centroids
    // 2. (32 ~ 256) * (1 << residual_pq_subspace_bits) for residual prod...
```

[↑ Back to docs](emvb_index_in_mem_impl_cpp_docs.md)

### `n_doc_to_score`

```
                                                                                              const f32 threshold_first,
                             ...
```

[↑ Back to docs](emvb_index_in_mem_impl_cpp_docs.md)

### `namespace`

```

namespace infinity {

```

[↑ Back to docs](emvb_index_in_mem_impl_cpp_docs.md)

### `need`

```
    // build_index_threshold_
    // need embedding num:
    // 1. (32 ~ 256) * n_centroids_ for centroids
```

[↑ Back to docs](emvb_index_in_mem_impl_cpp_docs.md)

### `new_txn`

```
import :segment_meta;
import :new_txn;
import :buffer_obj;
```

[↑ Back to docs](emvb_index_in_mem_impl_cpp_docs.md)

### `not`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](emvb_index_in_mem_impl_cpp_docs.md)

### `nullptr`

```
    const auto *emvb_def = dynamic_cast<const IndexEMVB *>(index_base.get());
    if (emvb_def == nullptr) {
        UnrecoverableError("IndexBase is ...
```

[↑ Back to docs](emvb_index_in_mem_impl_cpp_docs.md)

### `num`

```

EMVBIndexInMem::EMVBIndexInMem(const u32 residual_pq_subspace_num,
                               const u32 residual_pq_subspace_bits,
```

[↑ Back to docs](emvb_index_in_mem_impl_cpp_docs.md)


## O

### `obtain`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](emvb_index_in_mem_impl_cpp_docs.md)

### `offset`

```
void EMVBIndexInMem::Insert(const ColumnVector &column_vector,
                            u32 row_offset,
                            u32 row_count,
```

[↑ Back to docs](emvb_index_in_mem_impl_cpp_docs.md)

### `only`

```
    if (data_type->type() != LogicalType::kTensor) {
        UnrecoverableError("EMVBIndex only supports tensor type");
    }
```

[↑ Back to docs](emvb_index_in_mem_impl_cpp_docs.md)

### `org`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](emvb_index_in_mem_impl_cpp_docs.md)

### `out_second_stage`

```
                                                                                              const u32 n_doc_to_score,
                              ...
```

[↑ Back to docs](emvb_index_in_mem_impl_cpp_docs.md)


## P

### `pair`

```
// return id: offset in the segment
std::variant<std::pair<u32, u32>, EMVBInMemQueryResultType> EMVBIndexInMem::SearchWithBitmask(const f32 *query_ptr...
```

[↑ Back to docs](emvb_index_in_mem_impl_cpp_docs.md)

### `permissions`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](emvb_index_in_mem_impl_cpp_docs.md)

### `product`

```
import :index_base;
import :emvb_product_quantization;
import :column_vector;
```

[↑ Back to docs](emvb_index_in_mem_impl_cpp_docs.md)


## Q

### `quantizer`

```
    // 1. (32 ~ 256) * n_centroids_ for centroids
    // 2. (32 ~ 256) * (1 << residual_pq_subspace_bits) for residual product quantizer
    build_ind...
```

[↑ Back to docs](emvb_index_in_mem_impl_cpp_docs.md)

### `query_embedding_num`

```
std::variant<std::pair<u32, u32>, EMVBInMemQueryResultType> EMVBIndexInMem::SearchWithBitmask(const f32 *query_ptr,
                                  ...
```

[↑ Back to docs](emvb_index_in_mem_impl_cpp_docs.md)

### `query_ptr`

```
// return id: offset in the segment
std::variant<std::pair<u32, u32>, EMVBInMemQueryResultType> EMVBIndexInMem::SearchWithBitmask(const f32 *query_ptr...
```

[↑ Back to docs](emvb_index_in_mem_impl_cpp_docs.md)


## R

### `RowID`

```
                               const u32 embedding_dimension,
                               const RowID begin_row_id,
                               ...
```

[↑ Back to docs](emvb_index_in_mem_impl_cpp_docs.md)

### `raw_data`

```
        for (u32 i = 0; i < row_count; ++i) {
            auto [raw_data, embedding_num] = column_vector.GetTensorRaw(row_offset + i);
            emv...
```

[↑ Back to docs](emvb_index_in_mem_impl_cpp_docs.md)

### `reinterpret_cast`

```
            auto [raw_data, embedding_num] = column_vector.GetTensorRaw(row_offset + i);
            emvb_index_->AddOneDocEmbeddings(reinterpret_cast...
```

[↑ Back to docs](emvb_index_in_mem_impl_cpp_docs.md)

### `required`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](emvb_index_in_mem_impl_cpp_docs.md)

### `reserved`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](emvb_index_in_mem_impl_cpp_docs.md)

### `reset`

```
    *data_ptr = std::move(*emvb_index_); // call move in lock
    emvb_index_.reset();
}
```

[↑ Back to docs](emvb_index_in_mem_impl_cpp_docs.md)

### `residual`

```

EMVBIndexInMem::EMVBIndexInMem(const u32 residual_pq_subspace_num,
                               const u32 residual_pq_subspace_bits,
```

[↑ Back to docs](emvb_index_in_mem_impl_cpp_docs.md)

### `residual_pq_subspace_bits`

```
EMVBIndexInMem::EMVBIndexInMem(const u32 residual_pq_subspace_num,
                               const u32 residual_pq_subspace_bits,
               ...
```

[↑ Back to docs](emvb_index_in_mem_impl_cpp_docs.md)

### `residual_pq_subspace_bits_`

```
                               std::shared_ptr<ColumnDef> column_def)
    : residual_pq_subspace_num_(residual_pq_subspace_num), residual_pq_subspace_...
```

[↑ Back to docs](emvb_index_in_mem_impl_cpp_docs.md)

### `residual_pq_subspace_num`

```

EMVBIndexInMem::EMVBIndexInMem(const u32 residual_pq_subspace_num,
                               const u32 residual_pq_subspace_bits,
```

[↑ Back to docs](emvb_index_in_mem_impl_cpp_docs.md)

### `residual_pq_subspace_num_`

```
                               std::shared_ptr<ColumnDef> column_def)
    : residual_pq_subspace_num_(residual_pq_subspace_num), residual_pq_subspace_...
```

[↑ Back to docs](emvb_index_in_mem_impl_cpp_docs.md)

### `return`

```
    std::shared_lock lock(rw_mutex_);
    return row_count_;
}
```

[↑ Back to docs](emvb_index_in_mem_impl_cpp_docs.md)

### `rights`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](emvb_index_in_mem_impl_cpp_docs.md)

### `roaring_bitmap`

```
import :emvb_index_in_mem;
import :roaring_bitmap;
import :default_values;
```

[↑ Back to docs](emvb_index_in_mem_impl_cpp_docs.md)

### `row_count`

```
    std::shared_lock lock(rw_mutex_);
    return row_count_;
}
```

[↑ Back to docs](emvb_index_in_mem_impl_cpp_docs.md)

### `row_count_`

```
    std::shared_lock lock(rw_mutex_);
    return row_count_;
}
```

[↑ Back to docs](emvb_index_in_mem_impl_cpp_docs.md)

### `row_offset`

```
void EMVBIndexInMem::Insert(const ColumnVector &column_vector,
                            u32 row_offset,
                            u32 row_count,
```

[↑ Back to docs](emvb_index_in_mem_impl_cpp_docs.md)

### `rw_mutex_`

```
u32 EMVBIndexInMem::GetRowCount() const {
    std::shared_lock lock(rw_mutex_);
    return row_count_;
```

[↑ Back to docs](emvb_index_in_mem_impl_cpp_docs.md)


## S

### `SearchWithBitmask`

```
// return id: offset in the segment
std::variant<std::pair<u32, u32>, EMVBInMemQueryResultType> EMVBIndexInMem::SearchWithBitmask(const f32 *query_ptr...
```

[↑ Back to docs](emvb_index_in_mem_impl_cpp_docs.md)

### `See`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](emvb_index_in_mem_impl_cpp_docs.md)

### `SegmentMeta`

```
            TableMeta table_meta(db_id_str_, table_id_str_, table_name_, &kv_instance, begin_ts, MAX_TIMESTAMP, meta_cache);
            SegmentMeta s...
```

[↑ Back to docs](emvb_index_in_mem_impl_cpp_docs.md)

### `search`

```
    }
    // execute exhaustive search
    return std::make_pair(begin_row_id_.segment_offset_, row_count_);
```

[↑ Back to docs](emvb_index_in_mem_impl_cpp_docs.md)

### `segment`

```
import :table_meta;
import :segment_meta;
import :new_txn;
```

[↑ Back to docs](emvb_index_in_mem_impl_cpp_docs.md)

### `segment_id_`

```
            TableMeta table_meta(db_id_str_, table_id_str_, table_name_, &kv_instance, begin_ts, MAX_TIMESTAMP, meta_cache);
            SegmentMeta s...
```

[↑ Back to docs](emvb_index_in_mem_impl_cpp_docs.md)

### `segment_meta`

```
import :table_meta;
import :segment_meta;
import :new_txn;
```

[↑ Back to docs](emvb_index_in_mem_impl_cpp_docs.md)

### `segment_offset_`

```
        if (embedding_count_ >= build_index_threshold_) {
            emvb_index_ = std::make_unique<EMVBIndex>(begin_row_id_.segment_offset_,
       ...
```

[↑ Back to docs](emvb_index_in_mem_impl_cpp_docs.md)

### `shared_lock`

```
u32 EMVBIndexInMem::GetRowCount() const {
    std::shared_lock lock(rw_mutex_);
    return row_count_;
```

[↑ Back to docs](emvb_index_in_mem_impl_cpp_docs.md)

### `shared_ptr`

```
                               const RowID begin_row_id,
                               std::shared_ptr<ColumnDef> column_def)
    : residual_pq_subsp...
```

[↑ Back to docs](emvb_index_in_mem_impl_cpp_docs.md)

### `software`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](emvb_index_in_mem_impl_cpp_docs.md)

### `specific`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](emvb_index_in_mem_impl_cpp_docs.md)

### `static_cast`

```
    BufferHandle handle = buffer_obj->Load();
    auto data_ptr = static_cast<EMVBIndex *>(handle.GetDataMut());
    *data_ptr = std::move(*emvb_index...
```

[↑ Back to docs](emvb_index_in_mem_impl_cpp_docs.md)

### `std`

```

import std;

```

[↑ Back to docs](emvb_index_in_mem_impl_cpp_docs.md)

### `supports`

```
    if (data_type->type() != LogicalType::kTensor) {
        UnrecoverableError("EMVBIndex only supports tensor type");
    }
```

[↑ Back to docs](emvb_index_in_mem_impl_cpp_docs.md)


## T

### `TableMeta`

```

            TableMeta table_meta(db_id_str_, table_id_str_, table_name_, &kv_instance, begin_ts, MAX_TIMESTAMP, meta_cache);
            SegmentMeta ...
```

[↑ Back to docs](emvb_index_in_mem_impl_cpp_docs.md)

### `TxnTimeStamp`

```
                            KVInstance &kv_instance,
                            TxnTimeStamp begin_ts,
                            MetaCache *meta_ca...
```

[↑ Back to docs](emvb_index_in_mem_impl_cpp_docs.md)

### `Type`

```
    const auto data_type = column_def->type();
    if (data_type->type() != LogicalType::kTensor) {
        UnrecoverableError("EMVBIndex only support...
```

[↑ Back to docs](emvb_index_in_mem_impl_cpp_docs.md)

### `table_id_str_`

```

            TableMeta table_meta(db_id_str_, table_id_str_, table_name_, &kv_instance, begin_ts, MAX_TIMESTAMP, meta_cache);
            SegmentMeta ...
```

[↑ Back to docs](emvb_index_in_mem_impl_cpp_docs.md)

### `table_meta`

```
import :block_index;
import :table_meta;
import :segment_meta;
```

[↑ Back to docs](emvb_index_in_mem_impl_cpp_docs.md)

### `table_name_`

```

            TableMeta table_meta(db_id_str_, table_id_str_, table_name_, &kv_instance, begin_ts, MAX_TIMESTAMP, meta_cache);
            SegmentMeta ...
```

[↑ Back to docs](emvb_index_in_mem_impl_cpp_docs.md)

### `tensor`

```
    if (data_type->type() != LogicalType::kTensor) {
        UnrecoverableError("EMVBIndex only supports tensor type");
    }
```

[↑ Back to docs](emvb_index_in_mem_impl_cpp_docs.md)

### `test`

```
    std::unique_lock lock(rw_mutex_);
    if (is_built_.test(std::memory_order_acquire)) {
        for (u32 i = 0; i < row_count; ++i) {
```

[↑ Back to docs](emvb_index_in_mem_impl_cpp_docs.md)

### `test_and_set`

```
            }
            is_built_.test_and_set(std::memory_order_release);
        }
```

[↑ Back to docs](emvb_index_in_mem_impl_cpp_docs.md)

### `the`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](emvb_index_in_mem_impl_cpp_docs.md)

### `this`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](emvb_index_in_mem_impl_cpp_docs.md)

### `threshold_final`

```
                                                                                              const u32 out_second_stage,
                            ...
```

[↑ Back to docs](emvb_index_in_mem_impl_cpp_docs.md)

### `threshold_first`

```
                                                                                              const u32 centroid_nprobe,
                             ...
```

[↑ Back to docs](emvb_index_in_mem_impl_cpp_docs.md)

### `top_n`

```
                                                                                              const u32 query_embedding_num,
                         ...
```

[↑ Back to docs](emvb_index_in_mem_impl_cpp_docs.md)

### `type`

```

import logical_type;
import internal_types;
```

[↑ Back to docs](emvb_index_in_mem_impl_cpp_docs.md)

### `type_info`

```
import logical_type;
import type_info;
import embedding_info;
```

[↑ Back to docs](emvb_index_in_mem_impl_cpp_docs.md)


## U

### `Unless`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](emvb_index_in_mem_impl_cpp_docs.md)

### `UnrecoverableError`

```
            if (emvb_index_->GetDocNum() != row_count_ || emvb_index_->GetTotalEmbeddingNum() != embedding_count_) {
                UnrecoverableErro...
```

[↑ Back to docs](emvb_index_in_mem_impl_cpp_docs.md)

### `u32`

```

EMVBIndexInMem::EMVBIndexInMem(const u32 residual_pq_subspace_num,
                               const u32 residual_pq_subspace_bits,
```

[↑ Back to docs](emvb_index_in_mem_impl_cpp_docs.md)

### `under`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](emvb_index_in_mem_impl_cpp_docs.md)

### `unique_lock`

```
                            MetaCache *meta_cache) {
    std::unique_lock lock(rw_mutex_);
    if (is_built_.test(std::memory_order_acquire)) {
```

[↑ Back to docs](emvb_index_in_mem_impl_cpp_docs.md)

### `use`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](emvb_index_in_mem_impl_cpp_docs.md)


## V

### `Version`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](emvb_index_in_mem_impl_cpp_docs.md)

### `variant`

```
// return id: offset in the segment
std::variant<std::pair<u32, u32>, EMVBInMemQueryResultType> EMVBIndexInMem::SearchWithBitmask(const f32 *query_ptr...
```

[↑ Back to docs](emvb_index_in_mem_impl_cpp_docs.md)

### `void`

```

void EMVBIndexInMem::Insert(const ColumnVector &column_vector,
                            u32 row_offset,
```

[↑ Back to docs](emvb_index_in_mem_impl_cpp_docs.md)


## W

### `WARRANTIES`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](emvb_index_in_mem_impl_cpp_docs.md)

### `WITHOUT`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](emvb_index_in_mem_impl_cpp_docs.md)

### `with`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](emvb_index_in_mem_impl_cpp_docs.md)

### `writing`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](emvb_index_in_mem_impl_cpp_docs.md)

### `www`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](emvb_index_in_mem_impl_cpp_docs.md)


## Y

### `You`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](emvb_index_in_mem_impl_cpp_docs.md)

### `yet`

```
    if (!is_built_.test(std::memory_order_acquire)) {
        UnrecoverableError("EMVBIndexInMem Dump: index not built yet!");
    }
```

[↑ Back to docs](emvb_index_in_mem_impl_cpp_docs.md)

### `you`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](emvb_index_in_mem_impl_cpp_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
