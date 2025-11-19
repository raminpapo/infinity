# Keywords Index: hnsw_handler_impl.cpp

**Source:** `src/storage/knn_index/knn_hnsw/hnsw_handler_impl.cpp`
**Total Keywords:** 202

---


## A

### `AbstractHnsw`

```
template <typename DataType, bool OwnMem>
AbstractHnsw InitAbstractIndexT(const IndexHnsw *index_hnsw) {
    switch (index_hnsw->encode_type_) {
```

[↑ Back to docs](hnsw_handler_impl_cpp_docs.md)

### `auto`

```
AbstractHnsw InitAbstractIndexT(const IndexBase *index_base, std::shared_ptr<ColumnDef> column_def) {
    const auto *index_hnsw = static_cast<const I...
```

[↑ Back to docs](hnsw_handler_impl_cpp_docs.md)


## B

### `BlockOffset`

```
                               const ColumnVector &col,
                               BlockOffset offset,
                               BlockOffset ...
```

[↑ Back to docs](hnsw_handler_impl_cpp_docs.md)

### `BufferHandle`

```

    BufferHandle handle = buffer_obj->Load();
    auto *data_ptr = static_cast<HnswHandlerPtr *>(handle.GetDataMut());
```

[↑ Back to docs](hnsw_handler_impl_cpp_docs.md)

### `BufferObj`

```

void HnswIndexInMem::Dump(BufferObj *buffer_obj, size_t *dump_size_ptr) {
    if (dump_size_ptr != nullptr) {
```

[↑ Back to docs](hnsw_handler_impl_cpp_docs.md)

### `Build`

```
        case HnswEncodeType::kPlain: {
            if (index_hnsw->build_type_ == HnswBuildType::kLSG) {
                switch (index_hnsw->metric_ty...
```

[↑ Back to docs](hnsw_handler_impl_cpp_docs.md)

### `begin_row_id`

```

std::unique_ptr<HnswIndexInMem> HnswIndexInMem::Make(RowID begin_row_id, const IndexBase *index_base, std::shared_ptr<ColumnDef> column_def) {
    au...
```

[↑ Back to docs](hnsw_handler_impl_cpp_docs.md)

### `begin_row_id_`

```
const ChunkIndexMetaInfo HnswIndexInMem::GetChunkIndexMetaInfo() const {
    return ChunkIndexMetaInfo{"", begin_row_id_, GetRowCount(), 0, GetSizeInB...
```

[↑ Back to docs](hnsw_handler_impl_cpp_docs.md)

### `block_column_iter`

```
import :buffer_handle;
import :block_column_iter;
import :memindex_tracer;
```

[↑ Back to docs](hnsw_handler_impl_cpp_docs.md)

### `block_offset`

```

size_t HnswHandler::InsertVecs(SegmentOffset block_offset,
                               const ColumnVector &col,
```

[↑ Back to docs](hnsw_handler_impl_cpp_docs.md)

### `block_size_`

```

    size_t chunk_size = index_hnsw->block_size_;
    size_t max_chunk_num = (DEFAULT_SEGMENT_CAPACITY - 1) / chunk_size + 1;
```

[↑ Back to docs](hnsw_handler_impl_cpp_docs.md)

### `bool`

```

template <typename DataType, bool OwnMem>
AbstractHnsw InitAbstractIndexT(const IndexHnsw *index_hnsw) {
```

[↑ Back to docs](hnsw_handler_impl_cpp_docs.md)

### `break`

```
                            HnswHandler::InsertVecs(index, std::move(iter), config, mem_usage, kBuildBucketSize);
                            break;
 ...
```

[↑ Back to docs](hnsw_handler_impl_cpp_docs.md)

### `buffer_handle`

```
import :buffer_manager;
import :buffer_handle;
import :block_column_iter;
```

[↑ Back to docs](hnsw_handler_impl_cpp_docs.md)

### `buffer_manager`

```
import :hnsw_handler;
import :buffer_manager;
import :buffer_handle;
```

[↑ Back to docs](hnsw_handler_impl_cpp_docs.md)

### `buffer_obj`

```

void HnswIndexInMem::Dump(BufferObj *buffer_obj, size_t *dump_size_ptr) {
    if (dump_size_ptr != nullptr) {
```

[↑ Back to docs](hnsw_handler_impl_cpp_docs.md)

### `build_type_`

```
        case HnswEncodeType::kPlain: {
            if (index_hnsw->build_type_ == HnswBuildType::kLSG) {
                switch (index_hnsw->metric_ty...
```

[↑ Back to docs](hnsw_handler_impl_cpp_docs.md)


## C

### `Check`

```

void HnswHandler::Check() const {
    std::visit(
```

[↑ Back to docs](hnsw_handler_impl_cpp_docs.md)

### `ChunkIndexMetaInfo`

```

const ChunkIndexMetaInfo HnswIndexInMem::GetChunkIndexMetaInfo() const {
    return ChunkIndexMetaInfo{"", begin_row_id_, GetRowCount(), 0, GetSizeIn...
```

[↑ Back to docs](hnsw_handler_impl_cpp_docs.md)

### `ColumnDef`

```
template <bool OwnMem>
AbstractHnsw InitAbstractIndexT(const IndexBase *index_base, std::shared_ptr<ColumnDef> column_def) {
    const auto *index_hns...
```

[↑ Back to docs](hnsw_handler_impl_cpp_docs.md)

### `ColumnVector`

```
size_t HnswHandler::InsertVecs(SegmentOffset block_offset,
                               const ColumnVector &col,
                               Bloc...
```

[↑ Back to docs](hnsw_handler_impl_cpp_docs.md)

### `CompressToLVQ`

```

void HnswHandler::CompressToLVQ() {
    std::visit(
```

[↑ Back to docs](hnsw_handler_impl_cpp_docs.md)

### `CompressToRabitq`

```

void HnswHandler::CompressToRabitq() {
    std::visit(
```

[↑ Back to docs](hnsw_handler_impl_cpp_docs.md)

### `Created`

```
//
// Created by infiniflow on 25-5-13.
//
```

[↑ Back to docs](hnsw_handler_impl_cpp_docs.md)

### `case`

```
    switch (index_hnsw->encode_type_) {
        case HnswEncodeType::kPlain: {
            if (index_hnsw->build_type_ == HnswBuildType::kLSG) {
```

[↑ Back to docs](hnsw_handler_impl_cpp_docs.md)

### `char`

```

void HnswHandler::LoadFromPtr(const char *ptr, size_t size) {
    std::visit(
```

[↑ Back to docs](hnsw_handler_impl_cpp_docs.md)

### `chunk_handle_`

```
    own_memory_ = false;
    chunk_handle_ = std::move(handle);
}
```

[↑ Back to docs](hnsw_handler_impl_cpp_docs.md)

### `chunk_index_meta`

```
import :local_file_handle;
import :chunk_index_meta;
import :plain_vec_store;
```

[↑ Back to docs](hnsw_handler_impl_cpp_docs.md)

### `chunk_size`

```

    size_t chunk_size = index_hnsw->block_size_;
    size_t max_chunk_num = (DEFAULT_SEGMENT_CAPACITY - 1) / chunk_size + 1;
```

[↑ Back to docs](hnsw_handler_impl_cpp_docs.md)

### `col`

```
import :buffer_handle;
import :block_column_iter;
import :memindex_tracer;
```

[↑ Back to docs](hnsw_handler_impl_cpp_docs.md)

### `column`

```
import :buffer_handle;
import :block_column_iter;
import :memindex_tracer;
```

[↑ Back to docs](hnsw_handler_impl_cpp_docs.md)

### `column_data_type`

```
                    using DataType = typename IndexT::DataType;
                    switch (const auto &column_data_type = col.data_type(); column_dat...
```

[↑ Back to docs](hnsw_handler_impl_cpp_docs.md)

### `column_def`

```
import embedding_type;
import column_def;
import row_id;
```

[↑ Back to docs](hnsw_handler_impl_cpp_docs.md)

### `column_vector`

```
import :infinity_exception;
import :column_vector;
import :local_file_handle;
```

[↑ Back to docs](hnsw_handler_impl_cpp_docs.md)

### `config`

```
                               BlockOffset row_count,
                               const HnswInsertConfig &config,
                               si...
```

[↑ Back to docs](hnsw_handler_impl_cpp_docs.md)

### `const`

```
template <typename DataType, bool OwnMem>
AbstractHnsw InitAbstractIndexT(const IndexHnsw *index_hnsw) {
    switch (index_hnsw->encode_type_) {
```

[↑ Back to docs](hnsw_handler_impl_cpp_docs.md)

### `constexpr`

```
        case HnswEncodeType::kLVQ: {
            if constexpr (std::is_same_v<DataType, u8> || std::is_same_v<DataType, i8>) {
                return ...
```

[↑ Back to docs](hnsw_handler_impl_cpp_docs.md)


## D

### `DEFAULT_SEGMENT_CAPACITY`

```
    size_t chunk_size = index_hnsw->block_size_;
    size_t max_chunk_num = (DEFAULT_SEGMENT_CAPACITY - 1) / chunk_size + 1;

```

[↑ Back to docs](hnsw_handler_impl_cpp_docs.md)

### `DataType`

```

template <typename DataType, bool OwnMem>
AbstractHnsw InitAbstractIndexT(const IndexHnsw *index_hnsw) {
```

[↑ Back to docs](hnsw_handler_impl_cpp_docs.md)

### `DecreaseMemUsed`

```
    if (memindex_tracer != nullptr) {
        memindex_tracer->DecreaseMemUsed(mem_usage);
    }
```

[↑ Back to docs](hnsw_handler_impl_cpp_docs.md)

### `Dimension`

```

    size_t dim = embedding_info->Dimension();
    size_t M = index_hnsw->M_;
```

[↑ Back to docs](hnsw_handler_impl_cpp_docs.md)

### `Dump`

```

void HnswIndexInMem::Dump(BufferObj *buffer_obj, size_t *dump_size_ptr) {
    if (dump_size_ptr != nullptr) {
```

[↑ Back to docs](hnsw_handler_impl_cpp_docs.md)

### `data_ptr`

```
    BufferHandle handle = buffer_obj->Load();
    auto *data_ptr = static_cast<HnswHandlerPtr *>(handle.GetDataMut());
    *data_ptr = hnsw_handler_;
```

[↑ Back to docs](hnsw_handler_impl_cpp_docs.md)

### `data_type`

```
                    using DataType = typename IndexT::DataType;
                    switch (const auto &column_data_type = col.data_type(); column_dat...
```

[↑ Back to docs](hnsw_handler_impl_cpp_docs.md)

### `db_name_`

```
                              std::make_shared<std::string>(table_name_),
                              std::make_shared<std::string>(db_name_),
     ...
```

[↑ Back to docs](hnsw_handler_impl_cpp_docs.md)

### `decay_t`

```
        [&](auto &&index) {
            using T = std::decay_t<decltype(index)>;
            if constexpr (!std::is_same_v<T, std::nullptr_t>) {
```

[↑ Back to docs](hnsw_handler_impl_cpp_docs.md)

### `decltype`

```
        [&](auto &&index) {
            using T = std::decay_t<decltype(index)>;
            if constexpr (!std::is_same_v<T, std::nullptr_t>) {
```

[↑ Back to docs](hnsw_handler_impl_cpp_docs.md)

### `default`

```
import :memindex_tracer;
import :default_values;
import :multivector_util;
```

[↑ Back to docs](hnsw_handler_impl_cpp_docs.md)

### `default_values`

```
import :memindex_tracer;
import :default_values;
import :multivector_util;
```

[↑ Back to docs](hnsw_handler_impl_cpp_docs.md)

### `delete`

```
    if (own_memory_ && hnsw_handler_ != nullptr) {
        delete hnsw_handler_;
    }
```

[↑ Back to docs](hnsw_handler_impl_cpp_docs.md)

### `dim`

```

    size_t dim = embedding_info->Dimension();
    size_t M = index_hnsw->M_;
```

[↑ Back to docs](hnsw_handler_impl_cpp_docs.md)

### `does`

```
                } else {
                    UnrecoverableError("HnswHandler::HnswHandler: index does not own memory");
                }
```

[↑ Back to docs](hnsw_handler_impl_cpp_docs.md)

### `dump_size`

```

void HnswIndexInMem::Dump(BufferObj *buffer_obj, size_t *dump_size_ptr) {
    if (dump_size_ptr != nullptr) {
```

[↑ Back to docs](hnsw_handler_impl_cpp_docs.md)

### `dump_size_ptr`

```

void HnswIndexInMem::Dump(BufferObj *buffer_obj, size_t *dump_size_ptr) {
    if (dump_size_ptr != nullptr) {
```

[↑ Back to docs](hnsw_handler_impl_cpp_docs.md)


## E

### `EmbeddingDataType`

```
    switch (embedding_info->Type()) {
        case EmbeddingDataType::kElemFloat: {
            return InitAbstractIndexT<float, OwnMem>(index_hnsw);
```

[↑ Back to docs](hnsw_handler_impl_cpp_docs.md)

### `EmbeddingInfo`

```
    const auto *index_hnsw = static_cast<const IndexHnsw *>(index_base);
    const auto *embedding_info = static_cast<const EmbeddingInfo *>(column_de...
```

[↑ Back to docs](hnsw_handler_impl_cpp_docs.md)

### `ef_construction`

```
    size_t M = index_hnsw->M_;
    size_t ef_construction = index_hnsw->ef_construction_;
    std::visit(
```

[↑ Back to docs](hnsw_handler_impl_cpp_docs.md)

### `ef_construction_`

```
    size_t M = index_hnsw->M_;
    size_t ef_construction = index_hnsw->ef_construction_;
    std::visit(
```

[↑ Back to docs](hnsw_handler_impl_cpp_docs.md)

### `else`

```
                }
            } else if (index_hnsw->build_type_ == HnswBuildType::kPlain) {
                switch (index_hnsw->metric_type_) {
```

[↑ Back to docs](hnsw_handler_impl_cpp_docs.md)

### `embedding_info`

```

import embedding_info;
import embedding_type;
```

[↑ Back to docs](hnsw_handler_impl_cpp_docs.md)

### `embedding_type`

```
import embedding_info;
import embedding_type;
import column_def;
```

[↑ Back to docs](hnsw_handler_impl_cpp_docs.md)

### `encode_type_`

```
AbstractHnsw InitAbstractIndexT(const IndexHnsw *index_hnsw) {
    switch (index_hnsw->encode_type_) {
        case HnswEncodeType::kPlain: {
```

[↑ Back to docs](hnsw_handler_impl_cpp_docs.md)


## F

### `f32`

```
        case HnswEncodeType::kRabitq: {
            if constexpr (!std::is_same_v<DataType, f32>) {
                return nullptr;
```

[↑ Back to docs](hnsw_handler_impl_cpp_docs.md)

### `false`

```
    } else {
        return InitAbstractIndexT<false>(index_base, column_def);
    }
```

[↑ Back to docs](hnsw_handler_impl_cpp_docs.md)

### `file_handle`

```
import :column_vector;
import :local_file_handle;
import :chunk_index_meta;
```

[↑ Back to docs](hnsw_handler_impl_cpp_docs.md)

### `file_size`

```

void HnswHandler::LoadFromPtr(LocalFileHandle &file_handle, size_t file_size) {
    std::visit(
```

[↑ Back to docs](hnsw_handler_impl_cpp_docs.md)

### `float`

```
        case EmbeddingDataType::kElemFloat: {
            return InitAbstractIndexT<float, OwnMem>(index_hnsw);
        }
```

[↑ Back to docs](hnsw_handler_impl_cpp_docs.md)

### `fmt`

```
                        default: {
                            UnrecoverableError(fmt::format("Unsupported column type for HNSW index: {}", column_dat...
```

[↑ Back to docs](hnsw_handler_impl_cpp_docs.md)

### `for`

```
                        default: {
                            UnrecoverableError(fmt::format("Unsupported column type for HNSW index: {}", column_dat...
```

[↑ Back to docs](hnsw_handler_impl_cpp_docs.md)

### `format`

```
                        default: {
                            UnrecoverableError(fmt::format("Unsupported column type for HNSW index: {}", column_dat...
```

[↑ Back to docs](hnsw_handler_impl_cpp_docs.md)


## G

### `GetChunkIndexMetaInfo`

```

const ChunkIndexMetaInfo HnswIndexInMem::GetChunkIndexMetaInfo() const {
    return ChunkIndexMetaInfo{"", begin_row_id_, GetRowCount(), 0, GetSizeIn...
```

[↑ Back to docs](hnsw_handler_impl_cpp_docs.md)

### `GetDataMut`

```
    BufferHandle handle = buffer_obj->Load();
    auto *data_ptr = static_cast<HnswHandlerPtr *>(handle.GetDataMut());
    *data_ptr = hnsw_handler_;
```

[↑ Back to docs](hnsw_handler_impl_cpp_docs.md)

### `GetInfo`

```

std::pair<size_t, size_t> HnswHandler::GetInfo() const { return {MemUsage(), GetRowCount()}; }

```

[↑ Back to docs](hnsw_handler_impl_cpp_docs.md)

### `GetRowCount`

```

size_t HnswHandler::GetRowCount() const {
    return std::visit(
```

[↑ Back to docs](hnsw_handler_impl_cpp_docs.md)

### `GetSizeInBytes`

```

size_t HnswHandler::GetSizeInBytes() const {
    return std::visit(
```

[↑ Back to docs](hnsw_handler_impl_cpp_docs.md)

### `GetVecNum`

```
            } else {
                return index->GetVecNum();
            }
```

[↑ Back to docs](hnsw_handler_impl_cpp_docs.md)

### `get`

```
    const auto *index_hnsw = static_cast<const IndexHnsw *>(index_base);
    const auto *embedding_info = static_cast<const EmbeddingInfo *>(column_de...
```

[↑ Back to docs](hnsw_handler_impl_cpp_docs.md)


## H

### `HNSW`

```
                        default: {
                            UnrecoverableError(fmt::format("Unsupported column type for HNSW index: {}", column_dat...
```

[↑ Back to docs](hnsw_handler_impl_cpp_docs.md)

### `HnswBuildType`

```
        case HnswEncodeType::kPlain: {
            if (index_hnsw->build_type_ == HnswBuildType::kLSG) {
                switch (index_hnsw->metric_ty...
```

[↑ Back to docs](hnsw_handler_impl_cpp_docs.md)

### `HnswEncodeType`

```
    switch (index_hnsw->encode_type_) {
        case HnswEncodeType::kPlain: {
            if (index_hnsw->build_type_ == HnswBuildType::kLSG) {
```

[↑ Back to docs](hnsw_handler_impl_cpp_docs.md)

### `HnswHandler`

```

AbstractHnsw HnswHandler::InitAbstractIndex(const IndexBase *index_base, std::shared_ptr<ColumnDef> column_def, bool own_mem) {
    if (own_mem) {
```

[↑ Back to docs](hnsw_handler_impl_cpp_docs.md)

### `HnswHandlerPtr`

```
    BufferHandle handle = buffer_obj->Load();
    auto *data_ptr = static_cast<HnswHandlerPtr *>(handle.GetDataMut());
    *data_ptr = hnsw_handler_;
```

[↑ Back to docs](hnsw_handler_impl_cpp_docs.md)

### `HnswIndex`

```
                    case MetricType::kMetricL2: {
                        using HnswIndex = KnnHnsw<PlainL2VecStoreType<DataType, true>, SegmentOffset...
```

[↑ Back to docs](hnsw_handler_impl_cpp_docs.md)

### `HnswIndexDataType`

```
                if constexpr (IndexT::kOwnMem) {
                    using HnswIndexDataType = IndexT::DataType;
                    if constexpr (IsA...
```

[↑ Back to docs](hnsw_handler_impl_cpp_docs.md)

### `HnswIndexInMem`

```

HnswIndexInMem::~HnswIndexInMem() {
    size_t mem_usage = hnsw_handler_->MemUsage();
```

[↑ Back to docs](hnsw_handler_impl_cpp_docs.md)

### `HnswInsertConfig`

```
                               BlockOffset row_count,
                               const HnswInsertConfig &config,
                               si...
```

[↑ Back to docs](hnsw_handler_impl_cpp_docs.md)

### `handle`

```

module infinity_core:hnsw_handler.impl;

```

[↑ Back to docs](hnsw_handler_impl_cpp_docs.md)

### `hnsw_`

```

module infinity_core:hnsw_handler.impl;

```

[↑ Back to docs](hnsw_handler_impl_cpp_docs.md)

### `hnsw_handler`

```

module infinity_core:hnsw_handler.impl;

```

[↑ Back to docs](hnsw_handler_impl_cpp_docs.md)

### `hnsw_handler_`

```
HnswIndexInMem::~HnswIndexInMem() {
    size_t mem_usage = hnsw_handler_->MemUsage();
    if (own_memory_ && hnsw_handler_ != nullptr) {
```

[↑ Back to docs](hnsw_handler_impl_cpp_docs.md)


## I

### `IncreaseMemoryUsage`

```
        if (memindex_tracer != nullptr) {
            memindex_tracer->IncreaseMemoryUsage(memidx->hnsw_handler_->MemUsage());
        }
```

[↑ Back to docs](hnsw_handler_impl_cpp_docs.md)

### `IncreaseMemoryUsageBase`

```
    row_count_ += row_count;
    IncreaseMemoryUsageBase(mem_usage);
}
```

[↑ Back to docs](hnsw_handler_impl_cpp_docs.md)

### `IndexBase`

```
template <bool OwnMem>
AbstractHnsw InitAbstractIndexT(const IndexBase *index_base, std::shared_ptr<ColumnDef> column_def) {
    const auto *index_hns...
```

[↑ Back to docs](hnsw_handler_impl_cpp_docs.md)

### `IndexHnsw`

```
template <typename DataType, bool OwnMem>
AbstractHnsw InitAbstractIndexT(const IndexHnsw *index_hnsw) {
    switch (index_hnsw->encode_type_) {
```

[↑ Back to docs](hnsw_handler_impl_cpp_docs.md)

### `IndexT`

```
template <typename DataType, bool OwnMem>
AbstractHnsw InitAbstractIndexT(const IndexHnsw *index_hnsw) {
    switch (index_hnsw->encode_type_) {
```

[↑ Back to docs](hnsw_handler_impl_cpp_docs.md)

### `IndexType`

```
        [](auto &&index) {
            using IndexType = std::decay_t<decltype(index)>;
            if constexpr (std::is_same_v<IndexType, std::nullp...
```

[↑ Back to docs](hnsw_handler_impl_cpp_docs.md)

### `InfinityContext`

```

    auto *storage = InfinityContext::instance().storage();
    if (storage == nullptr) {
```

[↑ Back to docs](hnsw_handler_impl_cpp_docs.md)

### `InitAbstractIndex`

```
template <typename DataType, bool OwnMem>
AbstractHnsw InitAbstractIndexT(const IndexHnsw *index_hnsw) {
    switch (index_hnsw->encode_type_) {
```

[↑ Back to docs](hnsw_handler_impl_cpp_docs.md)

### `InitAbstractIndexT`

```
template <typename DataType, bool OwnMem>
AbstractHnsw InitAbstractIndexT(const IndexHnsw *index_hnsw) {
    switch (index_hnsw->encode_type_) {
```

[↑ Back to docs](hnsw_handler_impl_cpp_docs.md)

### `InitLSGBuilder`

```
                    if constexpr (IndexT::LSG) {
                        index->InitLSGBuilder(index_hnsw, column_def);
                    }
```

[↑ Back to docs](hnsw_handler_impl_cpp_docs.md)

### `InsertLSAvg`

```

void HnswHandler::InsertLSAvg(SegmentOffset block_offset, BlockOffset offset, const ColumnVector &col, BlockOffset row_count) {
    std::visit(
```

[↑ Back to docs](hnsw_handler_impl_cpp_docs.md)

### `InsertSampleVecs`

```
size_t
HnswHandler::InsertSampleVecs(size_t sample_num, SegmentOffset block_offset, BlockOffset offset, const ColumnVector &col, BlockOffset row_count...
```

[↑ Back to docs](hnsw_handler_impl_cpp_docs.md)

### `InsertVecs`

```

size_t HnswHandler::InsertVecs(SegmentOffset block_offset,
                               const ColumnVector &col,
```

[↑ Back to docs](hnsw_handler_impl_cpp_docs.md)

### `Invalid`

```
            if constexpr (std::is_same_v<T, std::nullptr_t>) {
                UnrecoverableError("Invalid index type.");
            } else {
```

[↑ Back to docs](hnsw_handler_impl_cpp_docs.md)

### `IsAnyOf`

```
                    using HnswIndexDataType = IndexT::DataType;
                    if constexpr (IsAnyOf<HnswIndexDataType, i8, u8>) {
              ...
```

[↑ Back to docs](hnsw_handler_impl_cpp_docs.md)

### `impl`

```

module infinity_core:hnsw_handler.impl;

```

[↑ Back to docs](hnsw_handler_impl_cpp_docs.md)

### `import`

```

import :hnsw_handler;
import :buffer_manager;
```

[↑ Back to docs](hnsw_handler_impl_cpp_docs.md)

### `index`

```
import :block_column_iter;
import :memindex_tracer;
import :default_values;
```

[↑ Back to docs](hnsw_handler_impl_cpp_docs.md)

### `index_base`

```
template <bool OwnMem>
AbstractHnsw InitAbstractIndexT(const IndexBase *index_base, std::shared_ptr<ColumnDef> column_def) {
    const auto *index_hns...
```

[↑ Back to docs](hnsw_handler_impl_cpp_docs.md)

### `index_hnsw`

```
template <typename DataType, bool OwnMem>
AbstractHnsw InitAbstractIndexT(const IndexHnsw *index_hnsw) {
    switch (index_hnsw->encode_type_) {
```

[↑ Back to docs](hnsw_handler_impl_cpp_docs.md)

### `index_name_`

```
    auto [mem_used, row_cnt] = hnsw_handler_->GetInfo();
    return MemIndexTracerInfo(std::make_shared<std::string>(index_name_),
                   ...
```

[↑ Back to docs](hnsw_handler_impl_cpp_docs.md)

### `infiniflow`

```
//
// Created by infiniflow on 25-5-13.
//
```

[↑ Back to docs](hnsw_handler_impl_cpp_docs.md)

### `infinity`

```

module infinity_core:hnsw_handler.impl;

```

[↑ Back to docs](hnsw_handler_impl_cpp_docs.md)

### `infinity_core`

```

module infinity_core:hnsw_handler.impl;

```

[↑ Back to docs](hnsw_handler_impl_cpp_docs.md)

### `infinity_exception`

```
import :multivector_util;
import :infinity_exception;
import :column_vector;
```

[↑ Back to docs](hnsw_handler_impl_cpp_docs.md)

### `insert_num`

```
HnswHandler::InsertSampleVecs(size_t sample_num, SegmentOffset block_offset, BlockOffset offset, const ColumnVector &col, BlockOffset row_count) {
   ...
```

[↑ Back to docs](hnsw_handler_impl_cpp_docs.md)

### `instance`

```

    auto *storage = InfinityContext::instance().storage();
    if (storage == nullptr) {
```

[↑ Back to docs](hnsw_handler_impl_cpp_docs.md)

### `is_same_v`

```
        case HnswEncodeType::kLVQ: {
            if constexpr (std::is_same_v<DataType, u8> || std::is_same_v<DataType, i8>) {
                return ...
```

[↑ Back to docs](hnsw_handler_impl_cpp_docs.md)

### `iter`

```
import :buffer_handle;
import :block_column_iter;
import :memindex_tracer;
```

[↑ Back to docs](hnsw_handler_impl_cpp_docs.md)


## K

### `KnnHnsw`

```
                    case MetricType::kMetricL2: {
                        using HnswIndex = KnnHnsw<PlainL2VecStoreType<DataType, true>, SegmentOffset...
```

[↑ Back to docs](hnsw_handler_impl_cpp_docs.md)


## L

### `LSG`

```
        case HnswEncodeType::kPlain: {
            if (index_hnsw->build_type_ == HnswBuildType::kLSG) {
                switch (index_hnsw->metric_ty...
```

[↑ Back to docs](hnsw_handler_impl_cpp_docs.md)

### `LVQCosVecStoreType`

```
                    case MetricType::kMetricCosine: {
                        using HnswIndex = KnnHnsw<LVQCosVecStoreType<DataType, i8, true>, Segmen...
```

[↑ Back to docs](hnsw_handler_impl_cpp_docs.md)

### `LVQIPVecStoreType`

```
                    case MetricType::kMetricInnerProduct: {
                        using HnswIndex = KnnHnsw<LVQIPVecStoreType<DataType, i8, true>, S...
```

[↑ Back to docs](hnsw_handler_impl_cpp_docs.md)

### `LVQL2VecStoreType`

```
                    case MetricType::kMetricL2: {
                        using HnswIndex = KnnHnsw<LVQL2VecStoreType<DataType, i8, true>, SegmentOffs...
```

[↑ Back to docs](hnsw_handler_impl_cpp_docs.md)

### `Load`

```

void HnswHandler::Load(LocalFileHandle &file_handle) {
    std::visit(
```

[↑ Back to docs](hnsw_handler_impl_cpp_docs.md)

### `LoadFromPtr`

```

void HnswHandler::LoadFromPtr(LocalFileHandle &file_handle, size_t file_size) {
    std::visit(
```

[↑ Back to docs](hnsw_handler_impl_cpp_docs.md)

### `LocalFileHandle`

```

void HnswHandler::SaveToPtr(LocalFileHandle &file_handle) const {
    std::visit(
```

[↑ Back to docs](hnsw_handler_impl_cpp_docs.md)

### `LogicalType`

```
                    switch (const auto &column_data_type = col.data_type(); column_data_type->type()) {
                        case LogicalType::kEmb...
```

[↑ Back to docs](hnsw_handler_impl_cpp_docs.md)

### `local_file_handle`

```
import :column_vector;
import :local_file_handle;
import :chunk_index_meta;
```

[↑ Back to docs](hnsw_handler_impl_cpp_docs.md)

### `logical_type`

```
import row_id;
import logical_type;

```

[↑ Back to docs](hnsw_handler_impl_cpp_docs.md)


## M

### `Make`

```
                if constexpr (IndexT::kOwnMem) {
                    index = IndexT::Make(chunk_size, max_chunk_num, dim, M, ef_construction);
       ...
```

[↑ Back to docs](hnsw_handler_impl_cpp_docs.md)

### `MemIndexInserterIter1`

```
                        case LogicalType::kEmbedding: {
                            MemIndexInserterIter1<DataType> iter(block_offset, col, offset, ro...
```

[↑ Back to docs](hnsw_handler_impl_cpp_docs.md)

### `MemIndexTracerInfo`

```

MemIndexTracerInfo HnswIndexInMem::GetInfo() const {
    auto [mem_used, row_cnt] = hnsw_handler_->GetInfo();
```

[↑ Back to docs](hnsw_handler_impl_cpp_docs.md)

### `MemUsage`

```

size_t HnswHandler::MemUsage() const {
    return std::visit(
```

[↑ Back to docs](hnsw_handler_impl_cpp_docs.md)

### `MetricType`

```
                switch (index_hnsw->metric_type_) {
                    case MetricType::kMetricL2: {
                        using HnswIndex = KnnHns...
```

[↑ Back to docs](hnsw_handler_impl_cpp_docs.md)

### `MultiVectorRef`

```
                        case LogicalType::kMultiVector: {
                            MemIndexInserterIter1<MultiVectorRef<DataType>> iter(block_offse...
```

[↑ Back to docs](hnsw_handler_impl_cpp_docs.md)

### `make_shared`

```
    auto [mem_used, row_cnt] = hnsw_handler_->GetInfo();
    return MemIndexTracerInfo(std::make_shared<std::string>(index_name_),
                   ...
```

[↑ Back to docs](hnsw_handler_impl_cpp_docs.md)

### `make_unique`

```
std::unique_ptr<HnswHandler> HnswHandler::Make(const IndexBase *index_base, std::shared_ptr<ColumnDef> column_def, bool own_mem) {
    return std::mak...
```

[↑ Back to docs](hnsw_handler_impl_cpp_docs.md)

### `max_chunk_num`

```
    size_t chunk_size = index_hnsw->block_size_;
    size_t max_chunk_num = (DEFAULT_SEGMENT_CAPACITY - 1) / chunk_size + 1;

```

[↑ Back to docs](hnsw_handler_impl_cpp_docs.md)

### `mem_usage`

```
                               size_t kBuildBucketSize) {
    size_t mem_usage{};
    std::visit(
```

[↑ Back to docs](hnsw_handler_impl_cpp_docs.md)

### `mem_used`

```
MemIndexTracerInfo HnswIndexInMem::GetInfo() const {
    auto [mem_used, row_cnt] = hnsw_handler_->GetInfo();
    return MemIndexTracerInfo(std::make_...
```

[↑ Back to docs](hnsw_handler_impl_cpp_docs.md)

### `memidx`

```
std::unique_ptr<HnswIndexInMem> HnswIndexInMem::Make(RowID begin_row_id, const IndexBase *index_base, std::shared_ptr<ColumnDef> column_def) {
    aut...
```

[↑ Back to docs](hnsw_handler_impl_cpp_docs.md)

### `memindex_tracer`

```
import :block_column_iter;
import :memindex_tracer;
import :default_values;
```

[↑ Back to docs](hnsw_handler_impl_cpp_docs.md)

### `memory`

```
                } else {
                    UnrecoverableError("HnswHandler::HnswHandler: index does not own memory");
                }
```

[↑ Back to docs](hnsw_handler_impl_cpp_docs.md)

### `metric_type_`

```
            if (index_hnsw->build_type_ == HnswBuildType::kLSG) {
                switch (index_hnsw->metric_type_) {
                    case MetricT...
```

[↑ Back to docs](hnsw_handler_impl_cpp_docs.md)

### `module`

```

module;

```

[↑ Back to docs](hnsw_handler_impl_cpp_docs.md)

### `move`

```
                            MemIndexInserterIter1<DataType> iter(block_offset, col, offset, row_count);
                            HnswHandler::Inser...
```

[↑ Back to docs](hnsw_handler_impl_cpp_docs.md)

### `multivector_util`

```
import :default_values;
import :multivector_util;
import :infinity_exception;
```

[↑ Back to docs](hnsw_handler_impl_cpp_docs.md)


## N

### `namespace`

```

namespace infinity {

```

[↑ Back to docs](hnsw_handler_impl_cpp_docs.md)

### `not`

```
                } else {
                    UnrecoverableError("HnswHandler::HnswHandler: index does not own memory");
                }
```

[↑ Back to docs](hnsw_handler_impl_cpp_docs.md)

### `nullptr`

```
                    default: {
                        return nullptr;
                    }
```

[↑ Back to docs](hnsw_handler_impl_cpp_docs.md)

### `nullptr_t`

```
            using T = std::decay_t<decltype(index)>;
            if constexpr (!std::is_same_v<T, std::nullptr_t>) {
                using IndexT = st...
```

[↑ Back to docs](hnsw_handler_impl_cpp_docs.md)


## O

### `Optimize`

```

void HnswHandler::Optimize() {
    std::visit(
```

[↑ Back to docs](hnsw_handler_impl_cpp_docs.md)

### `OwnMem`

```

template <typename DataType, bool OwnMem>
AbstractHnsw InitAbstractIndexT(const IndexHnsw *index_hnsw) {
```

[↑ Back to docs](hnsw_handler_impl_cpp_docs.md)

### `offset`

```

size_t HnswHandler::InsertVecs(SegmentOffset block_offset,
                               const ColumnVector &col,
```

[↑ Back to docs](hnsw_handler_impl_cpp_docs.md)

### `own`

```

AbstractHnsw HnswHandler::InitAbstractIndex(const IndexBase *index_base, std::shared_ptr<ColumnDef> column_def, bool own_mem) {
    if (own_mem) {
```

[↑ Back to docs](hnsw_handler_impl_cpp_docs.md)

### `own_mem`

```

AbstractHnsw HnswHandler::InitAbstractIndex(const IndexBase *index_base, std::shared_ptr<ColumnDef> column_def, bool own_mem) {
    if (own_mem) {
```

[↑ Back to docs](hnsw_handler_impl_cpp_docs.md)

### `own_memory_`

```
    size_t mem_usage = hnsw_handler_->MemUsage();
    if (own_memory_ && hnsw_handler_ != nullptr) {
        delete hnsw_handler_;
```

[↑ Back to docs](hnsw_handler_impl_cpp_docs.md)


## P

### `PlainCosVecStoreType`

```
                    case MetricType::kMetricCosine: {
                        using HnswIndex = KnnHnsw<PlainCosVecStoreType<DataType, true>, SegmentO...
```

[↑ Back to docs](hnsw_handler_impl_cpp_docs.md)

### `PlainIPVecStoreType`

```
                    case MetricType::kMetricInnerProduct: {
                        using HnswIndex = KnnHnsw<PlainIPVecStoreType<DataType, true>, Seg...
```

[↑ Back to docs](hnsw_handler_impl_cpp_docs.md)

### `PlainL2VecStoreType`

```
                    case MetricType::kMetricL2: {
                        using HnswIndex = KnnHnsw<PlainL2VecStoreType<DataType, true>, SegmentOffset...
```

[↑ Back to docs](hnsw_handler_impl_cpp_docs.md)

### `pair`

```

std::pair<size_t, size_t> HnswHandler::GetInfo() const { return {MemUsage(), GetRowCount()}; }

```

[↑ Back to docs](hnsw_handler_impl_cpp_docs.md)

### `plain_vec_store`

```
import :chunk_index_meta;
import :plain_vec_store;

```

[↑ Back to docs](hnsw_handler_impl_cpp_docs.md)

### `ptr`

```
                        using HnswIndex = KnnHnsw<PlainL2VecStoreType<DataType, true>, SegmentOffset, OwnMem>;
                        return std::uni...
```

[↑ Back to docs](hnsw_handler_impl_cpp_docs.md)


## R

### `RabitqCosVecStoreType`

```
                    case MetricType::kMetricCosine: {
                        using HnswIndex = KnnHnsw<RabitqCosVecStoreType<DataType, true>, Segment...
```

[↑ Back to docs](hnsw_handler_impl_cpp_docs.md)

### `RabitqIPVecStoreType`

```
                    case MetricType::kMetricInnerProduct: {
                        using HnswIndex = KnnHnsw<RabitqIPVecStoreType<DataType, true>, Se...
```

[↑ Back to docs](hnsw_handler_impl_cpp_docs.md)

### `RabitqL2VecStoreType`

```
                    case MetricType::kMetricL2: {
                        using HnswIndex = KnnHnsw<RabitqL2VecStoreType<DataType, true>, SegmentOffse...
```

[↑ Back to docs](hnsw_handler_impl_cpp_docs.md)

### `RowID`

```

std::unique_ptr<HnswIndexInMem> HnswIndexInMem::Make(RowID begin_row_id, const IndexBase *index_base, std::shared_ptr<ColumnDef> column_def) {
    au...
```

[↑ Back to docs](hnsw_handler_impl_cpp_docs.md)

### `return`

```
                        using HnswIndex = KnnHnsw<PlainL2VecStoreType<DataType, true>, SegmentOffset, OwnMem>;
                        return std::uni...
```

[↑ Back to docs](hnsw_handler_impl_cpp_docs.md)

### `row_cnt`

```
MemIndexTracerInfo HnswIndexInMem::GetInfo() const {
    auto [mem_used, row_cnt] = hnsw_handler_->GetInfo();
    return MemIndexTracerInfo(std::make_...
```

[↑ Back to docs](hnsw_handler_impl_cpp_docs.md)

### `row_count`

```
                               BlockOffset offset,
                               BlockOffset row_count,
                               const HnswInse...
```

[↑ Back to docs](hnsw_handler_impl_cpp_docs.md)

### `row_count_`

```
    size_t mem_usage = hnsw_handler_->InsertVecs(block_offset, col, offset, row_count, config, kBuildBucketSize);
    row_count_ += row_count;
    Inc...
```

[↑ Back to docs](hnsw_handler_impl_cpp_docs.md)

### `row_id`

```
import column_def;
import row_id;
import logical_type;
```

[↑ Back to docs](hnsw_handler_impl_cpp_docs.md)


## S

### `SaveToPtr`

```

void HnswHandler::SaveToPtr(LocalFileHandle &file_handle) const {
    std::visit(
```

[↑ Back to docs](hnsw_handler_impl_cpp_docs.md)

### `SegmentOffset`

```
                    case MetricType::kMetricL2: {
                        using HnswIndex = KnnHnsw<PlainL2VecStoreType<DataType, true>, SegmentOffset...
```

[↑ Back to docs](hnsw_handler_impl_cpp_docs.md)

### `SetLSGParam`

```

void HnswHandler::SetLSGParam() {
    std::visit(
```

[↑ Back to docs](hnsw_handler_impl_cpp_docs.md)

### `sample_num`

```
size_t
HnswHandler::InsertSampleVecs(size_t sample_num, SegmentOffset block_offset, BlockOffset offset, const ColumnVector &col, BlockOffset row_count...
```

[↑ Back to docs](hnsw_handler_impl_cpp_docs.md)

### `shared_ptr`

```
template <bool OwnMem>
AbstractHnsw InitAbstractIndexT(const IndexBase *index_base, std::shared_ptr<ColumnDef> column_def) {
    const auto *index_hns...
```

[↑ Back to docs](hnsw_handler_impl_cpp_docs.md)

### `size`

```

    size_t chunk_size = index_hnsw->block_size_;
    size_t max_chunk_num = (DEFAULT_SEGMENT_CAPACITY - 1) / chunk_size + 1;
```

[↑ Back to docs](hnsw_handler_impl_cpp_docs.md)

### `size_t`

```

    size_t chunk_size = index_hnsw->block_size_;
    size_t max_chunk_num = (DEFAULT_SEGMENT_CAPACITY - 1) / chunk_size + 1;
```

[↑ Back to docs](hnsw_handler_impl_cpp_docs.md)

### `static_cast`

```
AbstractHnsw InitAbstractIndexT(const IndexBase *index_base, std::shared_ptr<ColumnDef> column_def) {
    const auto *index_hnsw = static_cast<const I...
```

[↑ Back to docs](hnsw_handler_impl_cpp_docs.md)

### `std`

```
                        using HnswIndex = KnnHnsw<PlainL2VecStoreType<DataType, true>, SegmentOffset, OwnMem>;
                        return std::uni...
```

[↑ Back to docs](hnsw_handler_impl_cpp_docs.md)

### `storage`

```

    auto *storage = InfinityContext::instance().storage();
    if (storage == nullptr) {
```

[↑ Back to docs](hnsw_handler_impl_cpp_docs.md)

### `string`

```
    auto [mem_used, row_cnt] = hnsw_handler_->GetInfo();
    return MemIndexTracerInfo(std::make_shared<std::string>(index_name_),
                   ...
```

[↑ Back to docs](hnsw_handler_impl_cpp_docs.md)

### `switch`

```
AbstractHnsw InitAbstractIndexT(const IndexHnsw *index_hnsw) {
    switch (index_hnsw->encode_type_) {
        case HnswEncodeType::kPlain: {
```

[↑ Back to docs](hnsw_handler_impl_cpp_docs.md)


## T

### `ToString`

```
                        default: {
                            UnrecoverableError(fmt::format("Unsupported column type for HNSW index: {}", column_dat...
```

[↑ Back to docs](hnsw_handler_impl_cpp_docs.md)

### `Type`

```

template <typename DataType, bool OwnMem>
AbstractHnsw InitAbstractIndexT(const IndexHnsw *index_hnsw) {
```

[↑ Back to docs](hnsw_handler_impl_cpp_docs.md)

### `table_name_`

```
    return MemIndexTracerInfo(std::make_shared<std::string>(index_name_),
                              std::make_shared<std::string>(table_name_),
  ...
```

[↑ Back to docs](hnsw_handler_impl_cpp_docs.md)

### `template`

```

template <typename DataType, bool OwnMem>
AbstractHnsw InitAbstractIndexT(const IndexHnsw *index_hnsw) {
```

[↑ Back to docs](hnsw_handler_impl_cpp_docs.md)

### `third_party`

```

import third_party;

```

[↑ Back to docs](hnsw_handler_impl_cpp_docs.md)

### `true`

```
                    case MetricType::kMetricL2: {
                        using HnswIndex = KnnHnsw<PlainL2VecStoreType<DataType, true>, SegmentOffset...
```

[↑ Back to docs](hnsw_handler_impl_cpp_docs.md)

### `type`

```
import embedding_info;
import embedding_type;
import column_def;
```

[↑ Back to docs](hnsw_handler_impl_cpp_docs.md)

### `type_info`

```
    const auto *index_hnsw = static_cast<const IndexHnsw *>(index_base);
    const auto *embedding_info = static_cast<const EmbeddingInfo *>(column_de...
```

[↑ Back to docs](hnsw_handler_impl_cpp_docs.md)

### `typename`

```

template <typename DataType, bool OwnMem>
AbstractHnsw InitAbstractIndexT(const IndexHnsw *index_hnsw) {
```

[↑ Back to docs](hnsw_handler_impl_cpp_docs.md)


## U

### `UnrecoverableError`

```
                } else {
                    UnrecoverableError("HnswHandler::HnswHandler: index does not own memory");
                }
```

[↑ Back to docs](hnsw_handler_impl_cpp_docs.md)

### `Unsupported`

```
                        default: {
                            UnrecoverableError(fmt::format("Unsupported column type for HNSW index: {}", column_dat...
```

[↑ Back to docs](hnsw_handler_impl_cpp_docs.md)

### `unique_ptr`

```
                        using HnswIndex = KnnHnsw<PlainL2VecStoreType<DataType, true>, SegmentOffset, OwnMem>;
                        return std::uni...
```

[↑ Back to docs](hnsw_handler_impl_cpp_docs.md)

### `using`

```
                    case MetricType::kMetricL2: {
                        using HnswIndex = KnnHnsw<PlainL2VecStoreType<DataType, true>, SegmentOffset...
```

[↑ Back to docs](hnsw_handler_impl_cpp_docs.md)


## V

### `VertexType`

```

void HnswHandler::Build(VertexType vertex_i) {
    std::visit(
```

[↑ Back to docs](hnsw_handler_impl_cpp_docs.md)

### `vertex_i`

```

void HnswHandler::Build(VertexType vertex_i) {
    std::visit(
```

[↑ Back to docs](hnsw_handler_impl_cpp_docs.md)

### `visit`

```
    size_t ef_construction = index_hnsw->ef_construction_;
    std::visit(
        [&](auto &&index) {
```

[↑ Back to docs](hnsw_handler_impl_cpp_docs.md)

### `void`

```

void HnswHandler::InsertLSAvg(SegmentOffset block_offset, BlockOffset offset, const ColumnVector &col, BlockOffset row_count) {
    std::visit(
```

[↑ Back to docs](hnsw_handler_impl_cpp_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
