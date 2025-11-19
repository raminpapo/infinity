# Keywords Index: bmp_handler_impl.cpp

**Source:** `src/storage/knn_index/sparse/bmp_handler_impl.cpp`
**Total Keywords:** 208

---


## A

### `ANY`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](bmp_handler_impl_cpp_docs.md)

### `AbstractBMP`

```
template <typename DataType, typename IndexType, BMPOwnMem OwnMem>
static AbstractBMP InitAbstractIndex(const IndexBMP *index_bmp) {
    switch (index...
```

[↑ Back to docs](bmp_handler_impl_cpp_docs.md)

### `AddDocs`

```

size_t BMPHandler::AddDocs(SegmentOffset block_offset, const ColumnVector &col, BlockOffset offset, BlockOffset row_count) {
    size_t mem_usage{};
```

[↑ Back to docs](bmp_handler_impl_cpp_docs.md)

### `All`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](bmp_handler_impl_cpp_docs.md)

### `Apache`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](bmp_handler_impl_cpp_docs.md)

### `add`

```
                    mem_usage = mem_after - mem_before;
                    LOG_INFO(fmt::format("before : {} -> after : {}, add mem_used : {}", mem_b...
```

[↑ Back to docs](bmp_handler_impl_cpp_docs.md)

### `after`

```
                    index->AddDocs(std::move(iter));
                    size_t mem_after = index->MemoryUsage();
                    mem_usage = mem_...
```

[↑ Back to docs](bmp_handler_impl_cpp_docs.md)

### `agreed`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](bmp_handler_impl_cpp_docs.md)

### `and`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](bmp_handler_impl_cpp_docs.md)

### `apache`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](bmp_handler_impl_cpp_docs.md)

### `applicable`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](bmp_handler_impl_cpp_docs.md)

### `auto`

```
static AbstractBMP InitAbstractIndex(const IndexBase *index_base, const ColumnDef *column_def) {
    const auto *index_bmp = static_cast<const IndexBM...
```

[↑ Back to docs](bmp_handler_impl_cpp_docs.md)


## B

### `BASIS`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](bmp_handler_impl_cpp_docs.md)

### `BMPAlg`

```
        case BMPCompressType::kCompressed: {
            using BMPIndex = BMPAlg<DataType, IndexType, BMPCompressType::kCompressed, OwnMem>;
         ...
```

[↑ Back to docs](bmp_handler_impl_cpp_docs.md)

### `BMPCompressType`

```
    switch (index_bmp->compress_type_) {
        case BMPCompressType::kCompressed: {
            using BMPIndex = BMPAlg<DataType, IndexType, BMPComp...
```

[↑ Back to docs](bmp_handler_impl_cpp_docs.md)

### `BMPHandler`

```

AbstractBMP BMPHandler::InitAbstractIndex(const IndexBase *index_base, const ColumnDef *column_def, bool own_mem) {
    if (own_mem) {
```

[↑ Back to docs](bmp_handler_impl_cpp_docs.md)

### `BMPHandlerPtr`

```
    BufferHandle handle = buffer_obj->Load();
    auto *data_ptr = static_cast<BMPHandlerPtr *>(handle.GetDataMut());
    *data_ptr = bmp_handler_;
```

[↑ Back to docs](bmp_handler_impl_cpp_docs.md)

### `BMPIndex`

```
        case BMPCompressType::kCompressed: {
            using BMPIndex = BMPAlg<DataType, IndexType, BMPCompressType::kCompressed, OwnMem>;
         ...
```

[↑ Back to docs](bmp_handler_impl_cpp_docs.md)

### `BMPIndexInMem`

```

BMPIndexInMem::~BMPIndexInMem() {
    if (!own_memory_) {
```

[↑ Back to docs](bmp_handler_impl_cpp_docs.md)

### `BMPOptimizeOptions`

```

void BMPHandler::Optimize(const BMPOptimizeOptions &options) {
    std::visit(
```

[↑ Back to docs](bmp_handler_impl_cpp_docs.md)

### `BMPOwnMem`

```

template <typename DataType, typename IndexType, BMPOwnMem OwnMem>
static AbstractBMP InitAbstractIndex(const IndexBMP *index_bmp) {
```

[↑ Back to docs](bmp_handler_impl_cpp_docs.md)

### `BlockOffset`

```

size_t BMPHandler::AddDocs(SegmentOffset block_offset, const ColumnVector &col, BlockOffset offset, BlockOffset row_count) {
    size_t mem_usage{};
```

[↑ Back to docs](bmp_handler_impl_cpp_docs.md)

### `BufferHandle`

```

    BufferHandle handle = buffer_obj->Load();
    auto *data_ptr = static_cast<BMPHandlerPtr *>(handle.GetDataMut());
```

[↑ Back to docs](bmp_handler_impl_cpp_docs.md)

### `BufferObj`

```

void BMPIndexInMem::Dump(BufferObj *buffer_obj, size_t *dump_size_ptr) {
    if (!own_memory_) {
```

[↑ Back to docs](bmp_handler_impl_cpp_docs.md)

### `before`

```
                    using SparseRefT = SparseVecRef<typename IndexT::DataT, typename IndexT::IdxT>;
                    size_t mem_before = index->Mem...
```

[↑ Back to docs](bmp_handler_impl_cpp_docs.md)

### `begin_row_id_`

```
const ChunkIndexMetaInfo BMPIndexInMem::GetChunkIndexMetaInfo() const {
    return ChunkIndexMetaInfo{"", begin_row_id_, GetRowCount(), 0, GetSizeInBy...
```

[↑ Back to docs](bmp_handler_impl_cpp_docs.md)

### `block_column_iter`

```
import :buffer_handle;
import :block_column_iter;
import :sparse_util;
```

[↑ Back to docs](bmp_handler_impl_cpp_docs.md)

### `block_offset`

```

size_t BMPHandler::AddDocs(SegmentOffset block_offset, const ColumnVector &col, BlockOffset offset, BlockOffset row_count) {
    size_t mem_usage{};
```

[↑ Back to docs](bmp_handler_impl_cpp_docs.md)

### `block_size`

```
    size_t term_num = sparse_info->Dimension();
    size_t block_size = index_bmp->block_size_;
    std::visit(
```

[↑ Back to docs](bmp_handler_impl_cpp_docs.md)

### `block_size_`

```
    size_t term_num = sparse_info->Dimension();
    size_t block_size = index_bmp->block_size_;
    std::visit(
```

[↑ Back to docs](bmp_handler_impl_cpp_docs.md)

### `bmp_`

```

module infinity_core:bmp_handler.impl;

```

[↑ Back to docs](bmp_handler_impl_cpp_docs.md)

### `bmp_alg`

```
import :chunk_index_meta;
import :bmp_alg;

```

[↑ Back to docs](bmp_handler_impl_cpp_docs.md)

### `bmp_handler`

```

module infinity_core:bmp_handler.impl;

```

[↑ Back to docs](bmp_handler_impl_cpp_docs.md)

### `bmp_handler_`

```
    }
    size_t mem_used = bmp_handler_->MemUsage();
    if (bmp_handler_ != nullptr) {
```

[↑ Back to docs](bmp_handler_impl_cpp_docs.md)

### `bool`

```

AbstractBMP BMPHandler::InitAbstractIndex(const IndexBase *index_base, const ColumnDef *column_def, bool own_mem) {
    if (own_mem) {
```

[↑ Back to docs](bmp_handler_impl_cpp_docs.md)

### `buffer_handle`

```
import :buffer_manager;
import :buffer_handle;
import :block_column_iter;
```

[↑ Back to docs](bmp_handler_impl_cpp_docs.md)

### `buffer_manager`

```
import :bmp_handler;
import :buffer_manager;
import :buffer_handle;
```

[↑ Back to docs](bmp_handler_impl_cpp_docs.md)

### `buffer_obj`

```
import :logger;
import :buffer_obj;
import :local_file_handle;
```

[↑ Back to docs](bmp_handler_impl_cpp_docs.md)


## C

### `CONDITIONS`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](bmp_handler_impl_cpp_docs.md)

### `ChunkIndexMetaInfo`

```

const ChunkIndexMetaInfo BMPIndexInMem::GetChunkIndexMetaInfo() const {
    return ChunkIndexMetaInfo{"", begin_row_id_, GetRowCount(), 0, GetSizeInB...
```

[↑ Back to docs](bmp_handler_impl_cpp_docs.md)

### `ColumnDef`

```
template <BMPOwnMem OwnMem>
static AbstractBMP InitAbstractIndex(const IndexBase *index_base, const ColumnDef *column_def) {
    const auto *index_bmp...
```

[↑ Back to docs](bmp_handler_impl_cpp_docs.md)

### `ColumnVector`

```

size_t BMPHandler::AddDocs(SegmentOffset block_offset, const ColumnVector &col, BlockOffset offset, BlockOffset row_count) {
    size_t mem_usage{};
```

[↑ Back to docs](bmp_handler_impl_cpp_docs.md)

### `Copyright`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](bmp_handler_impl_cpp_docs.md)

### `called`

```
    if (!own_memory_) {
        UnrecoverableError("BMPIndexInMem::Dump() called with own_memory_ = false.");
    }
```

[↑ Back to docs](bmp_handler_impl_cpp_docs.md)

### `case`

```
    switch (index_bmp->compress_type_) {
        case BMPCompressType::kCompressed: {
            using BMPIndex = BMPAlg<DataType, IndexType, BMPComp...
```

[↑ Back to docs](bmp_handler_impl_cpp_docs.md)

### `char`

```

void BMPHandler::LoadFromPtr(const char *ptr, size_t file_size) {
    std::visit(
```

[↑ Back to docs](bmp_handler_impl_cpp_docs.md)

### `chunk_handle_`

```
    own_memory_ = false;
    chunk_handle_ = std::move(handle);
}
```

[↑ Back to docs](bmp_handler_impl_cpp_docs.md)

### `chunk_index_meta`

```
import :local_file_handle;
import :chunk_index_meta;
import :bmp_alg;
```

[↑ Back to docs](bmp_handler_impl_cpp_docs.md)

### `col`

```
import :buffer_handle;
import :block_column_iter;
import :sparse_util;
```

[↑ Back to docs](bmp_handler_impl_cpp_docs.md)

### `column_def`

```
import embedding_type;
import column_def;

```

[↑ Back to docs](bmp_handler_impl_cpp_docs.md)

### `compliance`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](bmp_handler_impl_cpp_docs.md)

### `compress_type_`

```
static AbstractBMP InitAbstractIndex(const IndexBMP *index_bmp) {
    switch (index_bmp->compress_type_) {
        case BMPCompressType::kCompressed: ...
```

[↑ Back to docs](bmp_handler_impl_cpp_docs.md)

### `const`

```
template <typename DataType, typename IndexType, BMPOwnMem OwnMem>
static AbstractBMP InitAbstractIndex(const IndexBMP *index_bmp) {
    switch (index...
```

[↑ Back to docs](bmp_handler_impl_cpp_docs.md)

### `constexpr`

```
            using T = std::decay_t<decltype(index)>;
            if constexpr (!std::is_same_v<T, std::nullptr_t>) {
                using IndexT = st...
```

[↑ Back to docs](bmp_handler_impl_cpp_docs.md)

### `copy`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](bmp_handler_impl_cpp_docs.md)


## D

### `DataT`

```

template <typename DataType, typename IndexType, BMPOwnMem OwnMem>
static AbstractBMP InitAbstractIndex(const IndexBMP *index_bmp) {
```

[↑ Back to docs](bmp_handler_impl_cpp_docs.md)

### `DataType`

```

template <typename DataType, typename IndexType, BMPOwnMem OwnMem>
static AbstractBMP InitAbstractIndex(const IndexBMP *index_bmp) {
```

[↑ Back to docs](bmp_handler_impl_cpp_docs.md)

### `DecreaseMemoryUsageBase`

```
    }
    DecreaseMemoryUsageBase(mem_used);
}
```

[↑ Back to docs](bmp_handler_impl_cpp_docs.md)

### `Dimension`

```
    }
    size_t term_num = sparse_info->Dimension();
    size_t block_size = index_bmp->block_size_;
```

[↑ Back to docs](bmp_handler_impl_cpp_docs.md)

### `DocNum`

```

size_t BMPHandler::DocNum() const {
    return std::visit(
```

[↑ Back to docs](bmp_handler_impl_cpp_docs.md)

### `Dump`

```

void BMPIndexInMem::Dump(BufferObj *buffer_obj, size_t *dump_size_ptr) {
    if (!own_memory_) {
```

[↑ Back to docs](bmp_handler_impl_cpp_docs.md)

### `data_ptr`

```
    BufferHandle handle = buffer_obj->Load();
    auto *data_ptr = static_cast<BMPHandlerPtr *>(handle.GetDataMut());
    *data_ptr = bmp_handler_;
```

[↑ Back to docs](bmp_handler_impl_cpp_docs.md)

### `db_name_`

```
                              std::make_shared<std::string>(table_name_),
                              std::make_shared<std::string>(db_name_),
     ...
```

[↑ Back to docs](bmp_handler_impl_cpp_docs.md)

### `decay_t`

```
        [&](auto &&index) {
            using T = std::decay_t<decltype(index)>;
            if constexpr (!std::is_same_v<T, std::nullptr_t>) {
```

[↑ Back to docs](bmp_handler_impl_cpp_docs.md)

### `decltype`

```
        [&](auto &&index) {
            using T = std::decay_t<decltype(index)>;
            if constexpr (!std::is_same_v<T, std::nullptr_t>) {
```

[↑ Back to docs](bmp_handler_impl_cpp_docs.md)

### `default`

```
        }
        default: {
            return nullptr;
```

[↑ Back to docs](bmp_handler_impl_cpp_docs.md)

### `delete`

```
    if (bmp_handler_ != nullptr) {
        delete bmp_handler_;
    }
```

[↑ Back to docs](bmp_handler_impl_cpp_docs.md)

### `distributed`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](bmp_handler_impl_cpp_docs.md)

### `does`

```
                } else {
                    UnrecoverableError("BMPHandler::BMPHandler: index does not own memory");
                }
```

[↑ Back to docs](bmp_handler_impl_cpp_docs.md)

### `dump_size_ptr`

```

void BMPIndexInMem::Dump(BufferObj *buffer_obj, size_t *dump_size_ptr) {
    if (!own_memory_) {
```

[↑ Back to docs](bmp_handler_impl_cpp_docs.md)


## E

### `EmbeddingDataType`

```
    switch (sparse_info->IndexType()) {
        case EmbeddingDataType::kElemInt8: {
            return InitAbstractIndex<DataType, i8, OwnMem>(index_...
```

[↑ Back to docs](bmp_handler_impl_cpp_docs.md)

### `either`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](bmp_handler_impl_cpp_docs.md)

### `else`

```
        return InitAbstractIndex<BMPOwnMem::kTrue>(index_base, column_def);
    } else {
        return InitAbstractIndex<BMPOwnMem::kFalse>(index_bas...
```

[↑ Back to docs](bmp_handler_impl_cpp_docs.md)

### `embedding_type`

```
import sparse_info;
import embedding_type;
import column_def;
```

[↑ Back to docs](bmp_handler_impl_cpp_docs.md)

### `except`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](bmp_handler_impl_cpp_docs.md)

### `express`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](bmp_handler_impl_cpp_docs.md)


## F

### `f32`

```
        case EmbeddingDataType::kElemFloat: {
            return InitAbstractIndex<f32, OwnMem>(index_bmp, sparse_info);
        }
```

[↑ Back to docs](bmp_handler_impl_cpp_docs.md)

### `f64`

```
        case EmbeddingDataType::kElemDouble: {
            return InitAbstractIndex<f64, OwnMem>(index_bmp, sparse_info);
        }
```

[↑ Back to docs](bmp_handler_impl_cpp_docs.md)

### `false`

```
    if (!own_memory_) {
        UnrecoverableError("BMPIndexInMem::Dump() called with own_memory_ = false.");
    }
```

[↑ Back to docs](bmp_handler_impl_cpp_docs.md)

### `file`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](bmp_handler_impl_cpp_docs.md)

### `file_handle`

```
import :buffer_obj;
import :local_file_handle;
import :chunk_index_meta;
```

[↑ Back to docs](bmp_handler_impl_cpp_docs.md)

### `file_size`

```

void BMPHandler::LoadFromPtr(LocalFileHandle &file_handle, size_t file_size) {
    std::visit(
```

[↑ Back to docs](bmp_handler_impl_cpp_docs.md)

### `fmt`

```
                    mem_usage = mem_after - mem_before;
                    LOG_INFO(fmt::format("before : {} -> after : {}, add mem_used : {}", mem_b...
```

[↑ Back to docs](bmp_handler_impl_cpp_docs.md)

### `for`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](bmp_handler_impl_cpp_docs.md)

### `format`

```
                    mem_usage = mem_after - mem_before;
                    LOG_INFO(fmt::format("before : {} -> after : {}, add mem_used : {}", mem_b...
```

[↑ Back to docs](bmp_handler_impl_cpp_docs.md)


## G

### `GetChunkIndexMetaInfo`

```

const ChunkIndexMetaInfo BMPIndexInMem::GetChunkIndexMetaInfo() const {
    return ChunkIndexMetaInfo{"", begin_row_id_, GetRowCount(), 0, GetSizeInB...
```

[↑ Back to docs](bmp_handler_impl_cpp_docs.md)

### `GetDataMut`

```
    BufferHandle handle = buffer_obj->Load();
    auto *data_ptr = static_cast<BMPHandlerPtr *>(handle.GetDataMut());
    *data_ptr = bmp_handler_;
```

[↑ Back to docs](bmp_handler_impl_cpp_docs.md)

### `GetInfo`

```

MemIndexTracerInfo BMPIndexInMem::GetInfo() const {
    size_t mem_used = bmp_handler_->MemUsage();
```

[↑ Back to docs](bmp_handler_impl_cpp_docs.md)

### `GetRowCount`

```

size_t BMPIndexInMem::GetRowCount() const { return bmp_handler_->DocNum(); }

```

[↑ Back to docs](bmp_handler_impl_cpp_docs.md)

### `GetSizeInBytes`

```

size_t BMPHandler::GetSizeInBytes() const {
    return std::visit(
```

[↑ Back to docs](bmp_handler_impl_cpp_docs.md)

### `get`

```
    const auto *index_bmp = static_cast<const IndexBMP *>(index_base);
    const auto *sparse_info = static_cast<SparseInfo *>(column_def->type()->typ...
```

[↑ Back to docs](bmp_handler_impl_cpp_docs.md)

### `governing`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](bmp_handler_impl_cpp_docs.md)


## H

### `handle`

```

module infinity_core:bmp_handler.impl;

```

[↑ Back to docs](bmp_handler_impl_cpp_docs.md)

### `https`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](bmp_handler_impl_cpp_docs.md)


## I

### `IdxT`

```
                if constexpr (IndexT::kOwnMem) {
                    using SparseRefT = SparseVecRef<typename IndexT::DataT, typename IndexT::IdxT>;
 ...
```

[↑ Back to docs](bmp_handler_impl_cpp_docs.md)

### `Inc`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](bmp_handler_impl_cpp_docs.md)

### `IncreaseMemoryUsageBase`

```
    size_t mem_used = bmp_handler_->AddDocs(block_offset, col, offset, row_count);
    IncreaseMemoryUsageBase(mem_used);
}
```

[↑ Back to docs](bmp_handler_impl_cpp_docs.md)

### `IndexBMP`

```
template <typename DataType, typename IndexType, BMPOwnMem OwnMem>
static AbstractBMP InitAbstractIndex(const IndexBMP *index_bmp) {
    switch (index...
```

[↑ Back to docs](bmp_handler_impl_cpp_docs.md)

### `IndexBase`

```
template <BMPOwnMem OwnMem>
static AbstractBMP InitAbstractIndex(const IndexBase *index_base, const ColumnDef *column_def) {
    const auto *index_bmp...
```

[↑ Back to docs](bmp_handler_impl_cpp_docs.md)

### `IndexT`

```

template <typename DataType, typename IndexType, BMPOwnMem OwnMem>
static AbstractBMP InitAbstractIndex(const IndexBMP *index_bmp) {
```

[↑ Back to docs](bmp_handler_impl_cpp_docs.md)

### `IndexType`

```

template <typename DataType, typename IndexType, BMPOwnMem OwnMem>
static AbstractBMP InitAbstractIndex(const IndexBMP *index_bmp) {
```

[↑ Back to docs](bmp_handler_impl_cpp_docs.md)

### `InfiniFlow`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](bmp_handler_impl_cpp_docs.md)

### `InitAbstractIndex`

```
template <typename DataType, typename IndexType, BMPOwnMem OwnMem>
static AbstractBMP InitAbstractIndex(const IndexBMP *index_bmp) {
    switch (index...
```

[↑ Back to docs](bmp_handler_impl_cpp_docs.md)

### `Invalid`

```
            if constexpr (std::is_same_v<T, std::nullptr_t>) {
                UnrecoverableError("Invalid index type.");
            } else {
```

[↑ Back to docs](bmp_handler_impl_cpp_docs.md)

### `i16`

```
        case EmbeddingDataType::kElemInt16: {
            return InitAbstractIndex<DataType, i16, OwnMem>(index_bmp);
        }
```

[↑ Back to docs](bmp_handler_impl_cpp_docs.md)

### `i32`

```
        case EmbeddingDataType::kElemInt32: {
            return InitAbstractIndex<DataType, i32, OwnMem>(index_bmp);
        }
```

[↑ Back to docs](bmp_handler_impl_cpp_docs.md)

### `impl`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](bmp_handler_impl_cpp_docs.md)

### `implied`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](bmp_handler_impl_cpp_docs.md)

### `import`

```

import :bmp_handler;
import :buffer_manager;
```

[↑ Back to docs](bmp_handler_impl_cpp_docs.md)

### `index`

```
import :local_file_handle;
import :chunk_index_meta;
import :bmp_alg;
```

[↑ Back to docs](bmp_handler_impl_cpp_docs.md)

### `index_base`

```
template <BMPOwnMem OwnMem>
static AbstractBMP InitAbstractIndex(const IndexBase *index_base, const ColumnDef *column_def) {
    const auto *index_bmp...
```

[↑ Back to docs](bmp_handler_impl_cpp_docs.md)

### `index_bmp`

```
template <typename DataType, typename IndexType, BMPOwnMem OwnMem>
static AbstractBMP InitAbstractIndex(const IndexBMP *index_bmp) {
    switch (index...
```

[↑ Back to docs](bmp_handler_impl_cpp_docs.md)

### `index_name_`

```
    size_t row_cnt = bmp_handler_->DocNum();
    return MemIndexTracerInfo(std::make_shared<std::string>(index_name_),
                              s...
```

[↑ Back to docs](bmp_handler_impl_cpp_docs.md)

### `infinity`

```

module infinity_core:bmp_handler.impl;

```

[↑ Back to docs](bmp_handler_impl_cpp_docs.md)

### `infinity_core`

```

module infinity_core:bmp_handler.impl;

```

[↑ Back to docs](bmp_handler_impl_cpp_docs.md)

### `is_same_v`

```
            using T = std::decay_t<decltype(index)>;
            if constexpr (!std::is_same_v<T, std::nullptr_t>) {
                using IndexT = st...
```

[↑ Back to docs](bmp_handler_impl_cpp_docs.md)

### `iter`

```
import :buffer_handle;
import :block_column_iter;
import :sparse_util;
```

[↑ Back to docs](bmp_handler_impl_cpp_docs.md)


## K

### `KIND`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](bmp_handler_impl_cpp_docs.md)


## L

### `LICENSE`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](bmp_handler_impl_cpp_docs.md)

### `LOG_INFO`

```
                    mem_usage = mem_after - mem_before;
                    LOG_INFO(fmt::format("before : {} -> after : {}, add mem_used : {}", mem_b...
```

[↑ Back to docs](bmp_handler_impl_cpp_docs.md)

### `License`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](bmp_handler_impl_cpp_docs.md)

### `Licensed`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](bmp_handler_impl_cpp_docs.md)

### `Load`

```

void BMPHandler::Load(LocalFileHandle &file_handle) {
    std::visit(
```

[↑ Back to docs](bmp_handler_impl_cpp_docs.md)

### `LoadFromPtr`

```

void BMPHandler::LoadFromPtr(LocalFileHandle &file_handle, size_t file_size) {
    std::visit(
```

[↑ Back to docs](bmp_handler_impl_cpp_docs.md)

### `LocalFileHandle`

```

void BMPHandler::Save(LocalFileHandle &file_handle) const {
    std::visit(
```

[↑ Back to docs](bmp_handler_impl_cpp_docs.md)

### `language`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](bmp_handler_impl_cpp_docs.md)

### `law`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](bmp_handler_impl_cpp_docs.md)

### `licenses`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](bmp_handler_impl_cpp_docs.md)

### `limitations`

```
// See the License for the specific language governing permissions and
// limitations under the License.

```

[↑ Back to docs](bmp_handler_impl_cpp_docs.md)

### `local_file_handle`

```
import :buffer_obj;
import :local_file_handle;
import :chunk_index_meta;
```

[↑ Back to docs](bmp_handler_impl_cpp_docs.md)

### `logger`

```
import :sparse_util;
import :logger;
import :buffer_obj;
```

[↑ Back to docs](bmp_handler_impl_cpp_docs.md)


## M

### `Make`

```

std::unique_ptr<BMPHandler> BMPHandler::Make(const IndexBase *index_base, const ColumnDef *column_def, bool own_mem) {
    return std::make_unique<BM...
```

[↑ Back to docs](bmp_handler_impl_cpp_docs.md)

### `MemIndexInserterIter1`

```
                    size_t mem_before = index->MemoryUsage();
                    MemIndexInserterIter1<SparseRefT> iter(block_offset, col, offset, ro...
```

[↑ Back to docs](bmp_handler_impl_cpp_docs.md)

### `MemIndexTracerInfo`

```

MemIndexTracerInfo BMPIndexInMem::GetInfo() const {
    size_t mem_used = bmp_handler_->MemUsage();
```

[↑ Back to docs](bmp_handler_impl_cpp_docs.md)

### `MemUsage`

```

size_t BMPHandler::MemUsage() const {
    return std::visit(
```

[↑ Back to docs](bmp_handler_impl_cpp_docs.md)

### `MemoryUsage`

```
                    using SparseRefT = SparseVecRef<typename IndexT::DataT, typename IndexT::IdxT>;
                    size_t mem_before = index->Mem...
```

[↑ Back to docs](bmp_handler_impl_cpp_docs.md)

### `make_shared`

```
    size_t row_cnt = bmp_handler_->DocNum();
    return MemIndexTracerInfo(std::make_shared<std::string>(index_name_),
                              s...
```

[↑ Back to docs](bmp_handler_impl_cpp_docs.md)

### `make_unique`

```
                if constexpr (IndexT::kOwnMem) {
                    index = std::make_unique<IndexT>(term_num, block_size);
                } else {
```

[↑ Back to docs](bmp_handler_impl_cpp_docs.md)

### `may`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](bmp_handler_impl_cpp_docs.md)

### `mem_after`

```
                    index->AddDocs(std::move(iter));
                    size_t mem_after = index->MemoryUsage();
                    mem_usage = mem_...
```

[↑ Back to docs](bmp_handler_impl_cpp_docs.md)

### `mem_before`

```
                    using SparseRefT = SparseVecRef<typename IndexT::DataT, typename IndexT::IdxT>;
                    size_t mem_before = index->Mem...
```

[↑ Back to docs](bmp_handler_impl_cpp_docs.md)

### `mem_usage`

```
size_t BMPHandler::AddDocs(SegmentOffset block_offset, const ColumnVector &col, BlockOffset offset, BlockOffset row_count) {
    size_t mem_usage{};
 ...
```

[↑ Back to docs](bmp_handler_impl_cpp_docs.md)

### `mem_used`

```
                    mem_usage = mem_after - mem_before;
                    LOG_INFO(fmt::format("before : {} -> after : {}, add mem_used : {}", mem_b...
```

[↑ Back to docs](bmp_handler_impl_cpp_docs.md)

### `memory`

```
                } else {
                    UnrecoverableError("BMPHandler::BMPHandler: index does not own memory");
                }
```

[↑ Back to docs](bmp_handler_impl_cpp_docs.md)

### `module`

```

module infinity_core:bmp_handler.impl;

```

[↑ Back to docs](bmp_handler_impl_cpp_docs.md)

### `move`

```
                    MemIndexInserterIter1<SparseRefT> iter(block_offset, col, offset, row_count);
                    index->AddDocs(std::move(iter));...
```

[↑ Back to docs](bmp_handler_impl_cpp_docs.md)


## N

### `namespace`

```

namespace infinity {

```

[↑ Back to docs](bmp_handler_impl_cpp_docs.md)

### `not`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](bmp_handler_impl_cpp_docs.md)

### `nullptr`

```
        default: {
            return nullptr;
        }
```

[↑ Back to docs](bmp_handler_impl_cpp_docs.md)

### `nullptr_t`

```
            using T = std::decay_t<decltype(index)>;
            if constexpr (!std::is_same_v<T, std::nullptr_t>) {
                using IndexT = st...
```

[↑ Back to docs](bmp_handler_impl_cpp_docs.md)


## O

### `Optimize`

```

void BMPHandler::Optimize(const BMPOptimizeOptions &options) {
    std::visit(
```

[↑ Back to docs](bmp_handler_impl_cpp_docs.md)

### `OwnMem`

```

template <typename DataType, typename IndexType, BMPOwnMem OwnMem>
static AbstractBMP InitAbstractIndex(const IndexBMP *index_bmp) {
```

[↑ Back to docs](bmp_handler_impl_cpp_docs.md)

### `obtain`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](bmp_handler_impl_cpp_docs.md)

### `offset`

```

size_t BMPHandler::AddDocs(SegmentOffset block_offset, const ColumnVector &col, BlockOffset offset, BlockOffset row_count) {
    size_t mem_usage{};
```

[↑ Back to docs](bmp_handler_impl_cpp_docs.md)

### `options`

```

void BMPHandler::Optimize(const BMPOptimizeOptions &options) {
    std::visit(
```

[↑ Back to docs](bmp_handler_impl_cpp_docs.md)

### `org`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](bmp_handler_impl_cpp_docs.md)

### `own`

```

AbstractBMP BMPHandler::InitAbstractIndex(const IndexBase *index_base, const ColumnDef *column_def, bool own_mem) {
    if (own_mem) {
```

[↑ Back to docs](bmp_handler_impl_cpp_docs.md)

### `own_mem`

```

AbstractBMP BMPHandler::InitAbstractIndex(const IndexBase *index_base, const ColumnDef *column_def, bool own_mem) {
    if (own_mem) {
```

[↑ Back to docs](bmp_handler_impl_cpp_docs.md)

### `own_memory_`

```
BMPIndexInMem::~BMPIndexInMem() {
    if (!own_memory_) {
        return;
```

[↑ Back to docs](bmp_handler_impl_cpp_docs.md)


## P

### `permissions`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](bmp_handler_impl_cpp_docs.md)

### `ptr`

```
            using BMPIndex = BMPAlg<DataType, IndexType, BMPCompressType::kCompressed, OwnMem>;
            return std::unique_ptr<BMPIndex>();
      ...
```

[↑ Back to docs](bmp_handler_impl_cpp_docs.md)


## R

### `required`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](bmp_handler_impl_cpp_docs.md)

### `reserved`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](bmp_handler_impl_cpp_docs.md)

### `return`

```
            using BMPIndex = BMPAlg<DataType, IndexType, BMPCompressType::kCompressed, OwnMem>;
            return std::unique_ptr<BMPIndex>();
      ...
```

[↑ Back to docs](bmp_handler_impl_cpp_docs.md)

### `rights`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](bmp_handler_impl_cpp_docs.md)

### `row_cnt`

```
    size_t mem_used = bmp_handler_->MemUsage();
    size_t row_cnt = bmp_handler_->DocNum();
    return MemIndexTracerInfo(std::make_shared<std::strin...
```

[↑ Back to docs](bmp_handler_impl_cpp_docs.md)

### `row_count`

```

size_t BMPHandler::AddDocs(SegmentOffset block_offset, const ColumnVector &col, BlockOffset offset, BlockOffset row_count) {
    size_t mem_usage{};
```

[↑ Back to docs](bmp_handler_impl_cpp_docs.md)


## S

### `Save`

```

void BMPHandler::Save(LocalFileHandle &file_handle) const {
    std::visit(
```

[↑ Back to docs](bmp_handler_impl_cpp_docs.md)

### `SaveToPtr`

```

void BMPHandler::SaveToPtr(LocalFileHandle &file_handle) const {
    std::visit(
```

[↑ Back to docs](bmp_handler_impl_cpp_docs.md)

### `See`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](bmp_handler_impl_cpp_docs.md)

### `SegmentOffset`

```

size_t BMPHandler::AddDocs(SegmentOffset block_offset, const ColumnVector &col, BlockOffset offset, BlockOffset row_count) {
    size_t mem_usage{};
```

[↑ Back to docs](bmp_handler_impl_cpp_docs.md)

### `SparseInfo`

```
template <typename DataType, BMPOwnMem OwnMem>
static AbstractBMP InitAbstractIndex(const IndexBMP *index_bmp, const SparseInfo *sparse_info) {
    sw...
```

[↑ Back to docs](bmp_handler_impl_cpp_docs.md)

### `SparseRefT`

```
                if constexpr (IndexT::kOwnMem) {
                    using SparseRefT = SparseVecRef<typename IndexT::DataT, typename IndexT::IdxT>;
 ...
```

[↑ Back to docs](bmp_handler_impl_cpp_docs.md)

### `SparseVecRef`

```
                if constexpr (IndexT::kOwnMem) {
                    using SparseRefT = SparseVecRef<typename IndexT::DataT, typename IndexT::IdxT>;
 ...
```

[↑ Back to docs](bmp_handler_impl_cpp_docs.md)

### `size_t`

```
    }
    size_t term_num = sparse_info->Dimension();
    size_t block_size = index_bmp->block_size_;
```

[↑ Back to docs](bmp_handler_impl_cpp_docs.md)

### `software`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](bmp_handler_impl_cpp_docs.md)

### `sparse_info`

```

import sparse_info;
import embedding_type;
```

[↑ Back to docs](bmp_handler_impl_cpp_docs.md)

### `sparse_util`

```
import :block_column_iter;
import :sparse_util;
import :logger;
```

[↑ Back to docs](bmp_handler_impl_cpp_docs.md)

### `specific`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](bmp_handler_impl_cpp_docs.md)

### `static`

```
template <typename DataType, typename IndexType, BMPOwnMem OwnMem>
static AbstractBMP InitAbstractIndex(const IndexBMP *index_bmp) {
    switch (index...
```

[↑ Back to docs](bmp_handler_impl_cpp_docs.md)

### `static_cast`

```
static AbstractBMP InitAbstractIndex(const IndexBase *index_base, const ColumnDef *column_def) {
    const auto *index_bmp = static_cast<const IndexBM...
```

[↑ Back to docs](bmp_handler_impl_cpp_docs.md)

### `std`

```
            using BMPIndex = BMPAlg<DataType, IndexType, BMPCompressType::kCompressed, OwnMem>;
            return std::unique_ptr<BMPIndex>();
      ...
```

[↑ Back to docs](bmp_handler_impl_cpp_docs.md)

### `string`

```
    size_t row_cnt = bmp_handler_->DocNum();
    return MemIndexTracerInfo(std::make_shared<std::string>(index_name_),
                              s...
```

[↑ Back to docs](bmp_handler_impl_cpp_docs.md)

### `switch`

```
static AbstractBMP InitAbstractIndex(const IndexBMP *index_bmp) {
    switch (index_bmp->compress_type_) {
        case BMPCompressType::kCompressed: ...
```

[↑ Back to docs](bmp_handler_impl_cpp_docs.md)


## T

### `table_name_`

```
    return MemIndexTracerInfo(std::make_shared<std::string>(index_name_),
                              std::make_shared<std::string>(table_name_),
  ...
```

[↑ Back to docs](bmp_handler_impl_cpp_docs.md)

### `template`

```

template <typename DataType, typename IndexType, BMPOwnMem OwnMem>
static AbstractBMP InitAbstractIndex(const IndexBMP *index_bmp) {
```

[↑ Back to docs](bmp_handler_impl_cpp_docs.md)

### `term_num`

```
    }
    size_t term_num = sparse_info->Dimension();
    size_t block_size = index_bmp->block_size_;
```

[↑ Back to docs](bmp_handler_impl_cpp_docs.md)

### `the`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](bmp_handler_impl_cpp_docs.md)

### `this`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](bmp_handler_impl_cpp_docs.md)

### `type`

```
import sparse_info;
import embedding_type;
import column_def;
```

[↑ Back to docs](bmp_handler_impl_cpp_docs.md)

### `type_info`

```
    const auto *index_bmp = static_cast<const IndexBMP *>(index_base);
    const auto *sparse_info = static_cast<SparseInfo *>(column_def->type()->typ...
```

[↑ Back to docs](bmp_handler_impl_cpp_docs.md)

### `typename`

```

template <typename DataType, typename IndexType, BMPOwnMem OwnMem>
static AbstractBMP InitAbstractIndex(const IndexBMP *index_bmp) {
```

[↑ Back to docs](bmp_handler_impl_cpp_docs.md)


## U

### `Unless`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](bmp_handler_impl_cpp_docs.md)

### `UnrecoverableError`

```
                } else {
                    UnrecoverableError("BMPHandler::BMPHandler: index does not own memory");
                }
```

[↑ Back to docs](bmp_handler_impl_cpp_docs.md)

### `under`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](bmp_handler_impl_cpp_docs.md)

### `unique_ptr`

```
            using BMPIndex = BMPAlg<DataType, IndexType, BMPCompressType::kCompressed, OwnMem>;
            return std::unique_ptr<BMPIndex>();
      ...
```

[↑ Back to docs](bmp_handler_impl_cpp_docs.md)

### `use`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](bmp_handler_impl_cpp_docs.md)

### `using`

```
        case BMPCompressType::kCompressed: {
            using BMPIndex = BMPAlg<DataType, IndexType, BMPCompressType::kCompressed, OwnMem>;
         ...
```

[↑ Back to docs](bmp_handler_impl_cpp_docs.md)


## V

### `Version`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](bmp_handler_impl_cpp_docs.md)

### `visit`

```
    size_t block_size = index_bmp->block_size_;
    std::visit(
        [&](auto &&index) {
```

[↑ Back to docs](bmp_handler_impl_cpp_docs.md)

### `void`

```

void BMPHandler::Save(LocalFileHandle &file_handle) const {
    std::visit(
```

[↑ Back to docs](bmp_handler_impl_cpp_docs.md)


## W

### `WARRANTIES`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](bmp_handler_impl_cpp_docs.md)

### `WITHOUT`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](bmp_handler_impl_cpp_docs.md)

### `with`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](bmp_handler_impl_cpp_docs.md)

### `writing`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](bmp_handler_impl_cpp_docs.md)

### `www`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](bmp_handler_impl_cpp_docs.md)


## Y

### `You`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](bmp_handler_impl_cpp_docs.md)

### `you`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](bmp_handler_impl_cpp_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
