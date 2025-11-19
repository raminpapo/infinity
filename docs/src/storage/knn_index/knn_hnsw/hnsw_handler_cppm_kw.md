# Keywords Index: hnsw_handler.cppm

**Source:** `src/storage/knn_index/knn_hnsw/hnsw_handler.cppm`
**Total Keywords:** 219

---


## A

### `AbstractHnsw`

```

using AbstractHnsw = std::variant<std::unique_ptr<KnnHnsw<PlainCosVecStoreType<float>, SegmentOffset>>,
                                  std::unique...
```

[↑ Back to docs](hnsw_handler_cppm_docs.md)

### `auto`

```
    std::tuple<size_t, std::unique_ptr<DistanceT[]>, std::unique_ptr<LabelT[]>>
    SearchIndex(const auto &q, size_t k, const Filter &filter, const K...
```

[↑ Back to docs](hnsw_handler_cppm_docs.md)


## B

### `BaseMemIndex`

```

export struct HnswIndexInMem : public BaseMemIndex {
public:
```

[↑ Back to docs](hnsw_handler_cppm_docs.md)

### `BlockOffset`

```
                      const ColumnVector &col,
                      BlockOffset offset,
                      BlockOffset row_count,
```

[↑ Back to docs](hnsw_handler_cppm_docs.md)

### `BufferHandle`

```
    bool own_memory_{};
    BufferHandle chunk_handle_{};
};
```

[↑ Back to docs](hnsw_handler_cppm_docs.md)

### `BufferManager`

```

class BufferManager;
struct ColumnVector;
```

[↑ Back to docs](hnsw_handler_cppm_docs.md)

### `BufferObj`

```
struct ColumnVector;
class BufferObj;
class LocalFileHandle;
```

[↑ Back to docs](hnsw_handler_cppm_docs.md)

### `Build`

```
    template <typename Iter, typename Index>
    static void InsertVecs(Index &index, Iter &&iter, const HnswInsertConfig &config, size_t &mem_usage, ...
```

[↑ Back to docs](hnsw_handler_cppm_docs.md)

### `base_memindex`

```
import :logger;
import :base_memindex;
import :memindex_tracer;
```

[↑ Back to docs](hnsw_handler_cppm_docs.md)

### `begin_row_id`

```
    HnswIndexInMem() : hnsw_handler_(nullptr) {}
    HnswIndexInMem(RowID begin_row_id, const IndexBase *index_base, std::shared_ptr<ColumnDef> column...
```

[↑ Back to docs](hnsw_handler_cppm_docs.md)

### `begin_row_id_`

```
    HnswIndexInMem(RowID begin_row_id, const IndexBase *index_base, std::shared_ptr<ColumnDef> column_def)
        : begin_row_id_(begin_row_id), hnsw...
```

[↑ Back to docs](hnsw_handler_cppm_docs.md)

### `block_offset`

```
public:
    size_t InsertVecs(SegmentOffset block_offset,
                      const ColumnVector &col,
```

[↑ Back to docs](hnsw_handler_cppm_docs.md)

### `bool`

```

    static AbstractHnsw InitAbstractIndex(const IndexBase *index_base, std::shared_ptr<ColumnDef> column_def, bool own_mem = true);

```

[↑ Back to docs](hnsw_handler_cppm_docs.md)

### `bucket_n`

```
                size_t bucket_size = std::max(kBuildBucketSize, size_t(end - start - 1) / thread_pool.size() + 1);
                size_t bucket_n = (...
```

[↑ Back to docs](hnsw_handler_cppm_docs.md)

### `bucket_size`

```
                auto [start, end] = index->StoreData(std::forward<Iter>(iter), config);
                size_t bucket_size = std::max(kBuildBucketSize...
```

[↑ Back to docs](hnsw_handler_cppm_docs.md)

### `buffer_handle`

```
import :memindex_tracer;
import :buffer_handle;
import :config;
```

[↑ Back to docs](hnsw_handler_cppm_docs.md)

### `buffer_obj`

```

    void Dump(BufferObj *buffer_obj, size_t *dump_size_ptr = nullptr);

```

[↑ Back to docs](hnsw_handler_cppm_docs.md)

### `build`

```
        if (thread_pool.size() == 0) {
            LOG_CRITICAL(fmt::format("Dense index building worker: {}", InfinityContext::instance().config()->D...
```

[↑ Back to docs](hnsw_handler_cppm_docs.md)

### `building`

```
        if (thread_pool.size() == 0) {
            LOG_CRITICAL(fmt::format("Dense index building worker: {}", InfinityContext::instance().config()->D...
```

[↑ Back to docs](hnsw_handler_cppm_docs.md)


## C

### `Check`

```
    std::pair<size_t, size_t> GetInfo() const;
    void Check() const;

```

[↑ Back to docs](hnsw_handler_cppm_docs.md)

### `ChunkIndexMetaInfo`

```

    const ChunkIndexMetaInfo GetChunkIndexMetaInfo() const override;

```

[↑ Back to docs](hnsw_handler_cppm_docs.md)

### `ColumnDef`

```

    static AbstractHnsw InitAbstractIndex(const IndexBase *index_base, std::shared_ptr<ColumnDef> column_def, bool own_mem = true);

```

[↑ Back to docs](hnsw_handler_cppm_docs.md)

### `ColumnVector`

```
class BufferManager;
struct ColumnVector;
class BufferObj;
```

[↑ Back to docs](hnsw_handler_cppm_docs.md)

### `CompressToLVQ`

```
    void Optimize();
    void CompressToLVQ();
    void CompressToRabitq();
```

[↑ Back to docs](hnsw_handler_cppm_docs.md)

### `CompressToRabitq`

```
    void CompressToLVQ();
    void CompressToRabitq();

```

[↑ Back to docs](hnsw_handler_cppm_docs.md)

### `Created`

```
//
// Created by infiniflow on 25-5-13.
//
```

[↑ Back to docs](hnsw_handler_cppm_docs.md)

### `char`

```
    void LoadFromPtr(LocalFileHandle &file_handle, size_t file_size);
    void LoadFromPtr(const char *ptr, size_t size);
    void Build(VertexType ve...
```

[↑ Back to docs](hnsw_handler_cppm_docs.md)

### `chunk_handle_`

```
    bool own_memory_{};
    BufferHandle chunk_handle_{};
};
```

[↑ Back to docs](hnsw_handler_cppm_docs.md)

### `chunk_index_meta`

```
import :config;
import :chunk_index_meta;

```

[↑ Back to docs](hnsw_handler_cppm_docs.md)

### `class`

```

class BufferManager;
struct ColumnVector;
```

[↑ Back to docs](hnsw_handler_cppm_docs.md)

### `col`

```
import embedding_info;
import column_def;

```

[↑ Back to docs](hnsw_handler_cppm_docs.md)

### `column_def`

```
import embedding_info;
import column_def;

```

[↑ Back to docs](hnsw_handler_cppm_docs.md)

### `compile`

```
public:
    // get infomation from hnsw_ (hnsw_ create in compile)
    size_t MemUsage() const;
```

[↑ Back to docs](hnsw_handler_cppm_docs.md)

### `config`

```
import :buffer_handle;
import :config;
import :chunk_index_meta;
```

[↑ Back to docs](hnsw_handler_cppm_docs.md)

### `const`

```
    virtual ~HnswHandler() {}
    HnswHandler(const HnswHandler &) = delete;
    HnswHandler &operator=(const HnswHandler &) = delete;
```

[↑ Back to docs](hnsw_handler_cppm_docs.md)

### `constexpr`

```
                using T = std::decay_t<decltype(index)>;
                if constexpr (!std::is_same_v<T, std::nullptr_t>) {
                    using...
```

[↑ Back to docs](hnsw_handler_cppm_docs.md)

### `create`

```
public:
    // get infomation from hnsw_ (hnsw_ create in compile)
    size_t MemUsage() const;
```

[↑ Back to docs](hnsw_handler_cppm_docs.md)


## D

### `Data`

```
                size_t mem1 = index->mem_usage();
                auto [start, end] = index->StoreData(std::forward<Iter>(iter), config);
            ...
```

[↑ Back to docs](hnsw_handler_cppm_docs.md)

### `DataType`

```
                    using IndexT = std::decay_t<decltype(*index)>;
                    if constexpr (!std::is_same_v<const typename IndexT::DataType *...
```

[↑ Back to docs](hnsw_handler_cppm_docs.md)

### `Dense`

```
        if (thread_pool.size() == 0) {
            LOG_CRITICAL(fmt::format("Dense index building worker: {}", InfinityContext::instance().config()->D...
```

[↑ Back to docs](hnsw_handler_cppm_docs.md)

### `DenseIndexBuildingWorker`

```
        if (thread_pool.size() == 0) {
            LOG_CRITICAL(fmt::format("Dense index building worker: {}", InfinityContext::instance().config()->D...
```

[↑ Back to docs](hnsw_handler_cppm_docs.md)

### `DenseVectorIter`

```
                        using QueryVecType = typename IndexT::QueryVecType;
                        auto iter = DenseVectorIter<DataType, LabelT>(rein...
```

[↑ Back to docs](hnsw_handler_cppm_docs.md)

### `DistanceT`

```

    template <typename DistanceT, typename LabelT, typename Filter = std::nullopt_t, bool WithLock = true>
    std::tuple<size_t, std::unique_ptr<Dis...
```

[↑ Back to docs](hnsw_handler_cppm_docs.md)

### `Dump`

```

    void Dump(BufferObj *buffer_obj, size_t *dump_size_ptr = nullptr);

```

[↑ Back to docs](hnsw_handler_cppm_docs.md)

### `data`

```
import :hnsw_alg;
import :data_store;
import :vec_store_type;
```

[↑ Back to docs](hnsw_handler_cppm_docs.md)

### `data_store`

```
import :hnsw_alg;
import :data_store;
import :vec_store_type;
```

[↑ Back to docs](hnsw_handler_cppm_docs.md)

### `decay_t`

```
            [&](auto &&index) {
                using T = std::decay_t<decltype(index)>;
                if constexpr (!std::is_same_v<T, std::nullptr...
```

[↑ Back to docs](hnsw_handler_cppm_docs.md)

### `decltype`

```
            [&](auto &&index) {
                using T = std::decay_t<decltype(index)>;
                if constexpr (!std::is_same_v<T, std::nullptr...
```

[↑ Back to docs](hnsw_handler_cppm_docs.md)

### `delete`

```
    virtual ~HnswHandler() {}
    HnswHandler(const HnswHandler &) = delete;
    HnswHandler &operator=(const HnswHandler &) = delete;
```

[↑ Back to docs](hnsw_handler_cppm_docs.md)

### `dim`

```
    std::pair<VertexType, VertexType>
    StoreData(const auto *data, size_t dim, size_t vec_num, const HnswInsertConfig &option = kDefaultHnswInsertC...
```

[↑ Back to docs](hnsw_handler_cppm_docs.md)

### `dist_func_ip`

```
import :dist_func_l2;
import :dist_func_ip;
import :hnsw_common;
```

[↑ Back to docs](hnsw_handler_cppm_docs.md)

### `dist_func_l2`

```
import :vec_store_type;
import :dist_func_l2;
import :dist_func_ip;
```

[↑ Back to docs](hnsw_handler_cppm_docs.md)

### `does`

```
            if constexpr (!IndexT::kOwnMem) {
                UnrecoverableError("HnswHandler::InsertVecs: index does not own memory");
            } ...
```

[↑ Back to docs](hnsw_handler_cppm_docs.md)

### `dump_size_ptr`

```

    void Dump(BufferObj *buffer_obj, size_t *dump_size_ptr = nullptr);

```

[↑ Back to docs](hnsw_handler_cppm_docs.md)


## E

### `else`

```
                UnrecoverableError("HnswHandler::InsertVecs: index does not own memory");
            } else {
                size_t mem1 = index->me...
```

[↑ Back to docs](hnsw_handler_cppm_docs.md)

### `embedding_info`

```
import internal_types;
import embedding_info;
import column_def;
```

[↑ Back to docs](hnsw_handler_cppm_docs.md)

### `emplace_back`

```
                    size_t i2 = std::min(i1 + bucket_size, size_t(end));
                    futs.emplace_back(thread_pool.push([&index, i1, i2](int i...
```

[↑ Back to docs](hnsw_handler_cppm_docs.md)

### `end`

```
                size_t mem1 = index->mem_usage();
                auto [start, end] = index->StoreData(std::forward<Iter>(iter), config);
            ...
```

[↑ Back to docs](hnsw_handler_cppm_docs.md)

### `export`

```

export module infinity_core:hnsw_handler;

```

[↑ Back to docs](hnsw_handler_cppm_docs.md)


## F

### `Filter`

```

    template <typename DistanceT, typename LabelT, typename Filter = std::nullopt_t, bool WithLock = true>
    std::tuple<size_t, std::unique_ptr<Dis...
```

[↑ Back to docs](hnsw_handler_cppm_docs.md)

### `false`

```

                                  std::unique_ptr<KnnHnsw<PlainCosVecStoreType<float>, SegmentOffset, false>>,
                                  std:...
```

[↑ Back to docs](hnsw_handler_cppm_docs.md)

### `file_handle`

```
    // hnsw_ data operator
    void SaveToPtr(LocalFileHandle &file_handle) const;
    void Load(LocalFileHandle &file_handle);
```

[↑ Back to docs](hnsw_handler_cppm_docs.md)

### `file_size`

```
    void Load(LocalFileHandle &file_handle);
    void LoadFromPtr(LocalFileHandle &file_handle, size_t file_size);
    void LoadFromPtr(const char *pt...
```

[↑ Back to docs](hnsw_handler_cppm_docs.md)

### `filter`

```
    std::tuple<size_t, std::unique_ptr<DistanceT[]>, std::unique_ptr<LabelT[]>>
    SearchIndex(const auto &q, size_t k, const Filter &filter, const K...
```

[↑ Back to docs](hnsw_handler_cppm_docs.md)

### `float`

```

using AbstractHnsw = std::variant<std::unique_ptr<KnnHnsw<PlainCosVecStoreType<float>, SegmentOffset>>,
                                  std::unique...
```

[↑ Back to docs](hnsw_handler_cppm_docs.md)

### `fmt`

```
        if (thread_pool.size() == 0) {
            LOG_CRITICAL(fmt::format("Dense index building worker: {}", InfinityContext::instance().config()->D...
```

[↑ Back to docs](hnsw_handler_cppm_docs.md)

### `for`

```
        if (thread_pool.size() == 0) {
            LOG_CRITICAL(fmt::format("Dense index building worker: {}", InfinityContext::instance().config()->D...
```

[↑ Back to docs](hnsw_handler_cppm_docs.md)

### `format`

```
        if (thread_pool.size() == 0) {
            LOG_CRITICAL(fmt::format("Dense index building worker: {}", InfinityContext::instance().config()->D...
```

[↑ Back to docs](hnsw_handler_cppm_docs.md)

### `forward`

```
                size_t mem1 = index->mem_usage();
                auto [start, end] = index->StoreData(std::forward<Iter>(iter), config);
            ...
```

[↑ Back to docs](hnsw_handler_cppm_docs.md)

### `from`

```
public:
    // get infomation from hnsw_ (hnsw_ create in compile)
    size_t MemUsage() const;
```

[↑ Back to docs](hnsw_handler_cppm_docs.md)

### `fut`

```

                std::vector<std::future<void>> futs;
                futs.reserve(bucket_n);
```

[↑ Back to docs](hnsw_handler_cppm_docs.md)

### `futs`

```

                std::vector<std::future<void>> futs;
                futs.reserve(bucket_n);
```

[↑ Back to docs](hnsw_handler_cppm_docs.md)

### `future`

```

                std::vector<std::future<void>> futs;
                futs.reserve(bucket_n);
```

[↑ Back to docs](hnsw_handler_cppm_docs.md)


## G

### `GetBeginRowID`

```
public:
    RowID GetBeginRowID() const override { return begin_row_id_; }
    const HnswHandlerPtr &get() const { return hnsw_handler_; }
```

[↑ Back to docs](hnsw_handler_cppm_docs.md)

### `GetChunkIndexMetaInfo`

```

    const ChunkIndexMetaInfo GetChunkIndexMetaInfo() const override;

```

[↑ Back to docs](hnsw_handler_cppm_docs.md)

### `GetHnswBuildThreadPool`

```
    static void InsertVecs(Index &index, Iter &&iter, const HnswInsertConfig &config, size_t &mem_usage, size_t kBuildBucketSize = 1024) {
        aut...
```

[↑ Back to docs](hnsw_handler_cppm_docs.md)

### `GetInfo`

```
    size_t GetSizeInBytes() const;
    std::pair<size_t, size_t> GetInfo() const;
    void Check() const;
```

[↑ Back to docs](hnsw_handler_cppm_docs.md)

### `GetLabel`

```
    template <typename LabelT>
    LabelT GetLabel(VertexType vertex_i) const {
        LabelT res{};
```

[↑ Back to docs](hnsw_handler_cppm_docs.md)

### `GetRowCount`

```
    size_t MemUsage() const;
    size_t GetRowCount() const;
    size_t GetSizeInBytes() const;
```

[↑ Back to docs](hnsw_handler_cppm_docs.md)

### `GetSizeInBytes`

```
    size_t GetRowCount() const;
    size_t GetSizeInBytes() const;
    std::pair<size_t, size_t> GetInfo() const;
```

[↑ Back to docs](hnsw_handler_cppm_docs.md)

### `get`

```
                for (auto &fut : futs) {
                    fut.get();
                }
```

[↑ Back to docs](hnsw_handler_cppm_docs.md)

### `get_ptr`

```
    const HnswHandlerPtr &get() const { return hnsw_handler_; }
    HnswHandlerPtr *get_ptr() { return &hnsw_handler_; }
    size_t GetRowCount() cons...
```

[↑ Back to docs](hnsw_handler_cppm_docs.md)


## H

### `Hnsw`

```

using AbstractHnsw = std::variant<std::unique_ptr<KnnHnsw<PlainCosVecStoreType<float>, SegmentOffset>>,
                                  std::unique...
```

[↑ Back to docs](hnsw_handler_cppm_docs.md)

### `HnswHandler`

```

export struct HnswHandler {
public:
```

[↑ Back to docs](hnsw_handler_cppm_docs.md)

### `HnswHandlerPtr`

```

export using HnswHandlerPtr = HnswHandler *;

```

[↑ Back to docs](hnsw_handler_cppm_docs.md)

### `HnswIndexInMem`

```

export struct HnswIndexInMem : public BaseMemIndex {
public:
```

[↑ Back to docs](hnsw_handler_cppm_docs.md)

### `HnswInsertConfig`

```
    template <typename Iter, typename Index>
    static void InsertVecs(Index &index, Iter &&iter, const HnswInsertConfig &config, size_t &mem_usage, ...
```

[↑ Back to docs](hnsw_handler_cppm_docs.md)

### `hnsw_`

```

export module infinity_core:hnsw_handler;

```

[↑ Back to docs](hnsw_handler_cppm_docs.md)

### `hnsw_alg`

```

import :hnsw_alg;
import :data_store;
```

[↑ Back to docs](hnsw_handler_cppm_docs.md)

### `hnsw_common`

```
import :dist_func_ip;
import :hnsw_common;
import :index_hnsw;
```

[↑ Back to docs](hnsw_handler_cppm_docs.md)

### `hnsw_handler`

```

export module infinity_core:hnsw_handler;

```

[↑ Back to docs](hnsw_handler_cppm_docs.md)

### `hnsw_handler_`

```
public:
    HnswIndexInMem() : hnsw_handler_(nullptr) {}
    HnswIndexInMem(RowID begin_row_id, const IndexBase *index_base, std::shared_ptr<ColumnDef...
```

[↑ Back to docs](hnsw_handler_cppm_docs.md)


## I

### `IncreaseMemoryUsageBase`

```
        row_count_ += iter.GetRowCount();
        IncreaseMemoryUsageBase(mem_usage);
    }
```

[↑ Back to docs](hnsw_handler_cppm_docs.md)

### `Index`

```

    static AbstractHnsw InitAbstractIndex(const IndexBase *index_base, std::shared_ptr<ColumnDef> column_def, bool own_mem = true);

```

[↑ Back to docs](hnsw_handler_cppm_docs.md)

### `IndexBase`

```

    static AbstractHnsw InitAbstractIndex(const IndexBase *index_base, std::shared_ptr<ColumnDef> column_def, bool own_mem = true);

```

[↑ Back to docs](hnsw_handler_cppm_docs.md)

### `IndexT`

```
                if constexpr (!std::is_same_v<T, std::nullptr_t>) {
                    using IndexT = std::decay_t<decltype(*index)>;
               ...
```

[↑ Back to docs](hnsw_handler_cppm_docs.md)

### `IndexType`

```
            [&](auto &&index) {
                using IndexType = std::decay_t<decltype(index)>;
                if constexpr (std::is_same_v<IndexTyp...
```

[↑ Back to docs](hnsw_handler_cppm_docs.md)

### `InfinityContext`

```
    static void InsertVecs(Index &index, Iter &&iter, const HnswInsertConfig &config, size_t &mem_usage, size_t kBuildBucketSize = 1024) {
        aut...
```

[↑ Back to docs](hnsw_handler_cppm_docs.md)

### `InitAbstractIndex`

```

    static AbstractHnsw InitAbstractIndex(const IndexBase *index_base, std::shared_ptr<ColumnDef> column_def, bool own_mem = true);

```

[↑ Back to docs](hnsw_handler_cppm_docs.md)

### `InsertLSAvg`

```
    template <typename Iter>
    void InsertLSAvg(Iter iter, size_t row_count) {
        std::visit(
```

[↑ Back to docs](hnsw_handler_cppm_docs.md)

### `InsertSampleVecs`

```
    template <typename Iter>
    size_t InsertSampleVecs(Iter iter, size_t sample_num = std::numeric_limits<size_t>::max()) {
        size_t insert_nu...
```

[↑ Back to docs](hnsw_handler_cppm_docs.md)

### `InsertVecs`

```
    template <typename Iter, typename Index>
    static void InsertVecs(Index &index, Iter &&iter, const HnswInsertConfig &config, size_t &mem_usage, ...
```

[↑ Back to docs](hnsw_handler_cppm_docs.md)

### `Invalid`

```
                    } else {
                        UnrecoverableError("Invalid index type.");
                    }
```

[↑ Back to docs](hnsw_handler_cppm_docs.md)

### `Iter`

```
private:
    template <typename Iter, typename Index>
    static void InsertVecs(Index &index, Iter &&iter, const HnswInsertConfig &config, size_t &me...
```

[↑ Back to docs](hnsw_handler_cppm_docs.md)

### `import`

```

import :hnsw_alg;
import :data_store;
```

[↑ Back to docs](hnsw_handler_cppm_docs.md)

### `index`

```
import :hnsw_common;
import :index_hnsw;
import :infinity_exception;
```

[↑ Back to docs](hnsw_handler_cppm_docs.md)

### `index_base`

```
import :infinity_exception;
import :index_base;
import :logger;
```

[↑ Back to docs](hnsw_handler_cppm_docs.md)

### `index_hnsw`

```
import :hnsw_common;
import :index_hnsw;
import :infinity_exception;
```

[↑ Back to docs](hnsw_handler_cppm_docs.md)

### `infiniflow`

```
//
// Created by infiniflow on 25-5-13.
//
```

[↑ Back to docs](hnsw_handler_cppm_docs.md)

### `infinity`

```

export module infinity_core:hnsw_handler;

```

[↑ Back to docs](hnsw_handler_cppm_docs.md)

### `infinity_context`

```
import :logger;
import :infinity_context;
import :logger;
```

[↑ Back to docs](hnsw_handler_cppm_docs.md)

### `infinity_core`

```

export module infinity_core:hnsw_handler;

```

[↑ Back to docs](hnsw_handler_cppm_docs.md)

### `infinity_exception`

```
import :index_hnsw;
import :infinity_exception;
import :index_base;
```

[↑ Back to docs](hnsw_handler_cppm_docs.md)

### `infomation`

```
public:
    // get infomation from hnsw_ (hnsw_ create in compile)
    size_t MemUsage() const;
```

[↑ Back to docs](hnsw_handler_cppm_docs.md)

### `insert_num`

```
    size_t InsertSampleVecs(Iter iter, size_t sample_num = std::numeric_limits<size_t>::max()) {
        size_t insert_num = 0;
        std::visit(
```

[↑ Back to docs](hnsw_handler_cppm_docs.md)

### `instance`

```
    static void InsertVecs(Index &index, Iter &&iter, const HnswInsertConfig &config, size_t &mem_usage, size_t kBuildBucketSize = 1024) {
        aut...
```

[↑ Back to docs](hnsw_handler_cppm_docs.md)

### `int`

```

import internal_types;
import embedding_info;
```

[↑ Back to docs](hnsw_handler_cppm_docs.md)

### `internal_types`

```

import internal_types;
import embedding_info;
```

[↑ Back to docs](hnsw_handler_cppm_docs.md)

### `is_same_v`

```
                using T = std::decay_t<decltype(index)>;
                if constexpr (!std::is_same_v<T, std::nullptr_t>) {
                    using...
```

[↑ Back to docs](hnsw_handler_cppm_docs.md)

### `iter`

```
    template <typename Iter, typename Index>
    static void InsertVecs(Index &index, Iter &&iter, const HnswInsertConfig &config, size_t &mem_usage, ...
```

[↑ Back to docs](hnsw_handler_cppm_docs.md)


## K

### `KnnHnsw`

```

using AbstractHnsw = std::variant<std::unique_ptr<KnnHnsw<PlainCosVecStoreType<float>, SegmentOffset>>,
                                  std::unique...
```

[↑ Back to docs](hnsw_handler_cppm_docs.md)

### `KnnSearch`

```
    std::tuple<size_t, std::unique_ptr<DistanceT[]>, std::unique_ptr<LabelT[]>>
    SearchIndex(const auto &q, size_t k, const Filter &filter, const K...
```

[↑ Back to docs](hnsw_handler_cppm_docs.md)

### `KnnSearchOption`

```
    std::tuple<size_t, std::unique_ptr<DistanceT[]>, std::unique_ptr<LabelT[]>>
    SearchIndex(const auto &q, size_t k, const Filter &filter, const K...
```

[↑ Back to docs](hnsw_handler_cppm_docs.md)


## L

### `LOG_CRITICAL`

```
        if (thread_pool.size() == 0) {
            LOG_CRITICAL(fmt::format("Dense index building worker: {}", InfinityContext::instance().config()->D...
```

[↑ Back to docs](hnsw_handler_cppm_docs.md)

### `LSG`

```
public:
    // LSG setting
    template <typename Iter>
```

[↑ Back to docs](hnsw_handler_cppm_docs.md)

### `LVQCosVecStoreType`

```
                                  std::unique_ptr<KnnHnsw<PlainL2VecStoreType<i8>, SegmentOffset>>,
                                  std::unique_ptr<...
```

[↑ Back to docs](hnsw_handler_cppm_docs.md)

### `LVQIPVecStoreType`

```
                                  std::unique_ptr<KnnHnsw<LVQCosVecStoreType<float, i8>, SegmentOffset>>,
                                  std::uniqu...
```

[↑ Back to docs](hnsw_handler_cppm_docs.md)

### `LVQL2VecStoreType`

```
                                  std::unique_ptr<KnnHnsw<LVQIPVecStoreType<float, i8>, SegmentOffset>>,
                                  std::unique...
```

[↑ Back to docs](hnsw_handler_cppm_docs.md)

### `LabelT`

```

    template <typename DistanceT, typename LabelT, typename Filter = std::nullopt_t, bool WithLock = true>
    std::tuple<size_t, std::unique_ptr<Dis...
```

[↑ Back to docs](hnsw_handler_cppm_docs.md)

### `Load`

```
    void SaveToPtr(LocalFileHandle &file_handle) const;
    void Load(LocalFileHandle &file_handle);
    void LoadFromPtr(LocalFileHandle &file_handle...
```

[↑ Back to docs](hnsw_handler_cppm_docs.md)

### `LoadFromPtr`

```
    void Load(LocalFileHandle &file_handle);
    void LoadFromPtr(LocalFileHandle &file_handle, size_t file_size);
    void LoadFromPtr(const char *pt...
```

[↑ Back to docs](hnsw_handler_cppm_docs.md)

### `LocalFileHandle`

```
class BufferObj;
class LocalFileHandle;

```

[↑ Back to docs](hnsw_handler_cppm_docs.md)

### `logger`

```
import :index_base;
import :logger;
import :infinity_context;
```

[↑ Back to docs](hnsw_handler_cppm_docs.md)


## M

### `Make`

```

    static std::unique_ptr<HnswHandler> Make(const IndexBase *index_base, std::shared_ptr<ColumnDef> column_def, bool own_mem = true);

```

[↑ Back to docs](hnsw_handler_cppm_docs.md)

### `MemIndexTracerInfo`

```
protected:
    MemIndexTracerInfo GetInfo() const override;

```

[↑ Back to docs](hnsw_handler_cppm_docs.md)

### `MemUsage`

```
    // get infomation from hnsw_ (hnsw_ create in compile)
    size_t MemUsage() const;
    size_t GetRowCount() const;
```

[↑ Back to docs](hnsw_handler_cppm_docs.md)

### `max`

```
                auto [start, end] = index->StoreData(std::forward<Iter>(iter), config);
                size_t bucket_size = std::max(kBuildBucketSize...
```

[↑ Back to docs](hnsw_handler_cppm_docs.md)

### `mem1`

```
            } else {
                size_t mem1 = index->mem_usage();
                auto [start, end] = index->StoreData(std::forward<Iter>(iter), ...
```

[↑ Back to docs](hnsw_handler_cppm_docs.md)

### `mem2`

```
                }
                size_t mem2 = index->mem_usage();
                mem_usage = mem2 - mem1;
```

[↑ Back to docs](hnsw_handler_cppm_docs.md)

### `mem_usage`

```
    template <typename Iter, typename Index>
    static void InsertVecs(Index &index, Iter &&iter, const HnswInsertConfig &config, size_t &mem_usage, ...
```

[↑ Back to docs](hnsw_handler_cppm_docs.md)

### `memindex_tracer`

```
import :base_memindex;
import :memindex_tracer;
import :buffer_handle;
```

[↑ Back to docs](hnsw_handler_cppm_docs.md)

### `memory`

```
            if constexpr (!IndexT::kOwnMem) {
                UnrecoverableError("HnswHandler::InsertVecs: index does not own memory");
            } ...
```

[↑ Back to docs](hnsw_handler_cppm_docs.md)

### `min`

```
import :logger;
import :base_memindex;
import :memindex_tracer;
```

[↑ Back to docs](hnsw_handler_cppm_docs.md)

### `mismatch`

```
                    if constexpr (!std::is_same_v<const typename IndexT::DataType *, typename Iter::ValueType>) {
                        Unrecoverabl...
```

[↑ Back to docs](hnsw_handler_cppm_docs.md)

### `module`

```

export module infinity_core:hnsw_handler;

```

[↑ Back to docs](hnsw_handler_cppm_docs.md)

### `move`

```
                    } else if constexpr (IndexT::kOwnMem) {
                        HnswHandler::InsertVecs(index, std::move(iter), config, mem_usage,...
```

[↑ Back to docs](hnsw_handler_cppm_docs.md)


## N

### `namespace`

```

namespace infinity {

```

[↑ Back to docs](hnsw_handler_cppm_docs.md)

### `not`

```
            if constexpr (!IndexT::kOwnMem) {
                UnrecoverableError("HnswHandler::InsertVecs: index does not own memory");
            } ...
```

[↑ Back to docs](hnsw_handler_cppm_docs.md)

### `nullopt_t`

```

    template <typename DistanceT, typename LabelT, typename Filter = std::nullopt_t, bool WithLock = true>
    std::tuple<size_t, std::unique_ptr<Dis...
```

[↑ Back to docs](hnsw_handler_cppm_docs.md)

### `nullptr`

```
                                  std::unique_ptr<KnnHnsw<RabitqL2VecStoreType<float, true>, SegmentOffset, false>>,
                                 ...
```

[↑ Back to docs](hnsw_handler_cppm_docs.md)

### `nullptr_t`

```
                                  std::unique_ptr<KnnHnsw<RabitqL2VecStoreType<float, true>, SegmentOffset, false>>,
                                 ...
```

[↑ Back to docs](hnsw_handler_cppm_docs.md)

### `numeric_limits`

```
    template <typename Iter>
    size_t InsertSampleVecs(Iter iter, size_t sample_num = std::numeric_limits<size_t>::max()) {
        size_t insert_nu...
```

[↑ Back to docs](hnsw_handler_cppm_docs.md)


## O

### `Optimize`

```
    void Build(VertexType vertex_i);
    void Optimize();
    void CompressToLVQ();
```

[↑ Back to docs](hnsw_handler_cppm_docs.md)

### `offset`

```
public:
    size_t InsertVecs(SegmentOffset block_offset,
                      const ColumnVector &col,
```

[↑ Back to docs](hnsw_handler_cppm_docs.md)

### `operator`

```
    HnswHandler(const HnswHandler &) = delete;
    HnswHandler &operator=(const HnswHandler &) = delete;

```

[↑ Back to docs](hnsw_handler_cppm_docs.md)

### `option`

```
    std::tuple<size_t, std::unique_ptr<DistanceT[]>, std::unique_ptr<LabelT[]>>
    SearchIndex(const auto &q, size_t k, const Filter &filter, const K...
```

[↑ Back to docs](hnsw_handler_cppm_docs.md)

### `override`

```
public:
    RowID GetBeginRowID() const override { return begin_row_id_; }
    const HnswHandlerPtr &get() const { return hnsw_handler_; }
```

[↑ Back to docs](hnsw_handler_cppm_docs.md)

### `own`

```

    static AbstractHnsw InitAbstractIndex(const IndexBase *index_base, std::shared_ptr<ColumnDef> column_def, bool own_mem = true);

```

[↑ Back to docs](hnsw_handler_cppm_docs.md)

### `own_mem`

```

    static AbstractHnsw InitAbstractIndex(const IndexBase *index_base, std::shared_ptr<ColumnDef> column_def, bool own_mem = true);

```

[↑ Back to docs](hnsw_handler_cppm_docs.md)

### `own_memory_`

```
    HnswIndexInMem(RowID begin_row_id, const IndexBase *index_base, std::shared_ptr<ColumnDef> column_def)
        : begin_row_id_(begin_row_id), hnsw...
```

[↑ Back to docs](hnsw_handler_cppm_docs.md)


## P

### `PlainCosVecStoreType`

```

using AbstractHnsw = std::variant<std::unique_ptr<KnnHnsw<PlainCosVecStoreType<float>, SegmentOffset>>,
                                  std::unique...
```

[↑ Back to docs](hnsw_handler_cppm_docs.md)

### `PlainIPVecStoreType`

```
using AbstractHnsw = std::variant<std::unique_ptr<KnnHnsw<PlainCosVecStoreType<float>, SegmentOffset>>,
                                  std::unique_...
```

[↑ Back to docs](hnsw_handler_cppm_docs.md)

### `PlainL2VecStoreType`

```
                                  std::unique_ptr<KnnHnsw<PlainIPVecStoreType<float>, SegmentOffset>>,
                                  std::unique_p...
```

[↑ Back to docs](hnsw_handler_cppm_docs.md)

### `pair`

```
    template <typename LabelT>
    std::pair<VertexType, VertexType>
    StoreData(const auto *data, size_t dim, size_t vec_num, const HnswInsertConfi...
```

[↑ Back to docs](hnsw_handler_cppm_docs.md)

### `pool`

```
    static void InsertVecs(Index &index, Iter &&iter, const HnswInsertConfig &config, size_t &mem_usage, size_t kBuildBucketSize = 1024) {
        aut...
```

[↑ Back to docs](hnsw_handler_cppm_docs.md)

### `private`

```

private:
    template <typename Iter, typename Index>
```

[↑ Back to docs](hnsw_handler_cppm_docs.md)

### `protected`

```

protected:
    MemIndexTracerInfo GetInfo() const override;
```

[↑ Back to docs](hnsw_handler_cppm_docs.md)

### `ptr`

```

using AbstractHnsw = std::variant<std::unique_ptr<KnnHnsw<PlainCosVecStoreType<float>, SegmentOffset>>,
                                  std::unique...
```

[↑ Back to docs](hnsw_handler_cppm_docs.md)

### `public`

```
export struct HnswHandler {
public:
    HnswHandler() : hnsw_(nullptr) {}
```

[↑ Back to docs](hnsw_handler_cppm_docs.md)

### `push`

```
                    size_t i2 = std::min(i1 + bucket_size, size_t(end));
                    futs.emplace_back(thread_pool.push([&index, i1, i2](int i...
```

[↑ Back to docs](hnsw_handler_cppm_docs.md)


## Q

### `QueryVecType`

```
                    using IndexT = std::decay_t<decltype(*index)>;
                    using QueryVecType = typename IndexT::QueryVecType;
           ...
```

[↑ Back to docs](hnsw_handler_cppm_docs.md)


## R

### `RabitqCosVecStoreType`

```
                                  std::unique_ptr<KnnHnsw<LVQL2VecStoreType<float, i8>, SegmentOffset>>,
                                  std::unique...
```

[↑ Back to docs](hnsw_handler_cppm_docs.md)

### `RabitqIPVecStoreType`

```
                                  std::unique_ptr<KnnHnsw<RabitqCosVecStoreType<float>, SegmentOffset>>,
                                  std::unique...
```

[↑ Back to docs](hnsw_handler_cppm_docs.md)

### `RabitqL2VecStoreType`

```
                                  std::unique_ptr<KnnHnsw<RabitqIPVecStoreType<float>, SegmentOffset>>,
                                  std::unique_...
```

[↑ Back to docs](hnsw_handler_cppm_docs.md)

### `RowID`

```
    HnswIndexInMem() : hnsw_handler_(nullptr) {}
    HnswIndexInMem(RowID begin_row_id, const IndexBase *index_base, std::shared_ptr<ColumnDef> column...
```

[↑ Back to docs](hnsw_handler_cppm_docs.md)

### `reinterpret_cast`

```
                    using QueryVecType = typename IndexT::QueryVecType;
                    res = index->template KnnSearch<Filter, WithLock>(reinterp...
```

[↑ Back to docs](hnsw_handler_cppm_docs.md)

### `release`

```
    HnswIndexInMem(RowID begin_row_id, const IndexBase *index_base, std::shared_ptr<ColumnDef> column_def)
        : begin_row_id_(begin_row_id), hnsw...
```

[↑ Back to docs](hnsw_handler_cppm_docs.md)

### `res`

```
    SearchIndex(const auto &q, size_t k, const Filter &filter, const KnnSearchOption &option = {}) const {
        std::tuple<size_t, std::unique_ptr<...
```

[↑ Back to docs](hnsw_handler_cppm_docs.md)

### `reserve`

```
                std::vector<std::future<void>> futs;
                futs.reserve(bucket_n);
                for (size_t i = 0; i < bucket_n; ++i) {
```

[↑ Back to docs](hnsw_handler_cppm_docs.md)

### `return`

```
            hnsw_);
        return res;
    }
```

[↑ Back to docs](hnsw_handler_cppm_docs.md)

### `row_count`

```
                      BlockOffset offset,
                      BlockOffset row_count,
                      const HnswInsertConfig &config = kDefault...
```

[↑ Back to docs](hnsw_handler_cppm_docs.md)

### `row_count_`

```
        size_t mem_usage = hnsw_handler_->InsertVecs(std::move(iter), config, kBuildBucketSize);
        row_count_ += iter.GetRowCount();
        Inc...
```

[↑ Back to docs](hnsw_handler_cppm_docs.md)


## S

### `SaveToPtr`

```
    // hnsw_ data operator
    void SaveToPtr(LocalFileHandle &file_handle) const;
    void Load(LocalFileHandle &file_handle);
```

[↑ Back to docs](hnsw_handler_cppm_docs.md)

### `SearchIndex`

```
    std::tuple<size_t, std::unique_ptr<DistanceT[]>, std::unique_ptr<LabelT[]>>
    SearchIndex(const auto &q, size_t k, const Filter &filter, const K...
```

[↑ Back to docs](hnsw_handler_cppm_docs.md)

### `SegmentOffset`

```

using AbstractHnsw = std::variant<std::unique_ptr<KnnHnsw<PlainCosVecStoreType<float>, SegmentOffset>>,
                                  std::unique...
```

[↑ Back to docs](hnsw_handler_cppm_docs.md)

### `SetLSGParam`

```

    void SetLSGParam();

```

[↑ Back to docs](hnsw_handler_cppm_docs.md)

### `StoreData`

```
                size_t mem1 = index->mem_usage();
                auto [start, end] = index->StoreData(std::forward<Iter>(iter), config);
            ...
```

[↑ Back to docs](hnsw_handler_cppm_docs.md)

### `sample_num`

```
    template <typename Iter>
    size_t InsertSampleVecs(Iter iter, size_t sample_num = std::numeric_limits<size_t>::max()) {
        size_t insert_nu...
```

[↑ Back to docs](hnsw_handler_cppm_docs.md)

### `setting`

```
public:
    // LSG setting
    template <typename Iter>
```

[↑ Back to docs](hnsw_handler_cppm_docs.md)

### `shared_ptr`

```

    static AbstractHnsw InitAbstractIndex(const IndexBase *index_base, std::shared_ptr<ColumnDef> column_def, bool own_mem = true);

```

[↑ Back to docs](hnsw_handler_cppm_docs.md)

### `size`

```
    template <typename DistanceT, typename LabelT, typename Filter = std::nullopt_t, bool WithLock = true>
    std::tuple<size_t, std::unique_ptr<Dist...
```

[↑ Back to docs](hnsw_handler_cppm_docs.md)

### `size_t`

```
    template <typename DistanceT, typename LabelT, typename Filter = std::nullopt_t, bool WithLock = true>
    std::tuple<size_t, std::unique_ptr<Dist...
```

[↑ Back to docs](hnsw_handler_cppm_docs.md)

### `start`

```
                size_t mem1 = index->mem_usage();
                auto [start, end] = index->StoreData(std::forward<Iter>(iter), config);
            ...
```

[↑ Back to docs](hnsw_handler_cppm_docs.md)

### `static`

```

    static AbstractHnsw InitAbstractIndex(const IndexBase *index_base, std::shared_ptr<ColumnDef> column_def, bool own_mem = true);

```

[↑ Back to docs](hnsw_handler_cppm_docs.md)

### `std`

```

import std;
import third_party;
```

[↑ Back to docs](hnsw_handler_cppm_docs.md)

### `struct`

```
class BufferManager;
struct ColumnVector;
class BufferObj;
```

[↑ Back to docs](hnsw_handler_cppm_docs.md)


## T

### `template`

```

    template <typename DistanceT, typename LabelT, typename Filter = std::nullopt_t, bool WithLock = true>
    std::tuple<size_t, std::unique_ptr<Dis...
```

[↑ Back to docs](hnsw_handler_cppm_docs.md)

### `third_party`

```
import std;
import third_party;

```

[↑ Back to docs](hnsw_handler_cppm_docs.md)

### `thread`

```
    static void InsertVecs(Index &index, Iter &&iter, const HnswInsertConfig &config, size_t &mem_usage, size_t kBuildBucketSize = 1024) {
        aut...
```

[↑ Back to docs](hnsw_handler_cppm_docs.md)

### `thread_pool`

```
    static void InsertVecs(Index &index, Iter &&iter, const HnswInsertConfig &config, size_t &mem_usage, size_t kBuildBucketSize = 1024) {
        aut...
```

[↑ Back to docs](hnsw_handler_cppm_docs.md)

### `true`

```
                                  std::unique_ptr<KnnHnsw<RabitqL2VecStoreType<float>, SegmentOffset>>,
                                  std::unique_...
```

[↑ Back to docs](hnsw_handler_cppm_docs.md)

### `tuple`

```
    template <typename DistanceT, typename LabelT, typename Filter = std::nullopt_t, bool WithLock = true>
    std::tuple<size_t, std::unique_ptr<Dist...
```

[↑ Back to docs](hnsw_handler_cppm_docs.md)

### `type`

```
import :data_store;
import :vec_store_type;
import :dist_func_l2;
```

[↑ Back to docs](hnsw_handler_cppm_docs.md)

### `typename`

```

    template <typename DistanceT, typename LabelT, typename Filter = std::nullopt_t, bool WithLock = true>
    std::tuple<size_t, std::unique_ptr<Dis...
```

[↑ Back to docs](hnsw_handler_cppm_docs.md)


## U

### `UnrecoverableError`

```
            LOG_CRITICAL(fmt::format("Dense index building worker: {}", InfinityContext::instance().config()->DenseIndexBuildingWorker()));
          ...
```

[↑ Back to docs](hnsw_handler_cppm_docs.md)

### `unique_ptr`

```

using AbstractHnsw = std::variant<std::unique_ptr<KnnHnsw<PlainCosVecStoreType<float>, SegmentOffset>>,
                                  std::unique...
```

[↑ Back to docs](hnsw_handler_cppm_docs.md)

### `using`

```

using AbstractHnsw = std::variant<std::unique_ptr<KnnHnsw<PlainCosVecStoreType<float>, SegmentOffset>>,
                                  std::unique...
```

[↑ Back to docs](hnsw_handler_cppm_docs.md)


## V

### `ValueType`

```
                    using IndexT = std::decay_t<decltype(*index)>;
                    if constexpr (!std::is_same_v<const typename IndexT::DataType *...
```

[↑ Back to docs](hnsw_handler_cppm_docs.md)

### `VertexType`

```
    template <typename LabelT>
    std::pair<VertexType, VertexType>
    StoreData(const auto *data, size_t dim, size_t vec_num, const HnswInsertConfi...
```

[↑ Back to docs](hnsw_handler_cppm_docs.md)

### `variant`

```

using AbstractHnsw = std::variant<std::unique_ptr<KnnHnsw<PlainCosVecStoreType<float>, SegmentOffset>>,
                                  std::unique...
```

[↑ Back to docs](hnsw_handler_cppm_docs.md)

### `vec_num`

```
    std::pair<VertexType, VertexType>
    StoreData(const auto *data, size_t dim, size_t vec_num, const HnswInsertConfig &option = kDefaultHnswInsertC...
```

[↑ Back to docs](hnsw_handler_cppm_docs.md)

### `vec_store_type`

```
import :data_store;
import :vec_store_type;
import :dist_func_l2;
```

[↑ Back to docs](hnsw_handler_cppm_docs.md)

### `vector`

```

                std::vector<std::future<void>> futs;
                futs.reserve(bucket_n);
```

[↑ Back to docs](hnsw_handler_cppm_docs.md)

### `vertex_i`

```
    template <typename LabelT>
    LabelT GetLabel(VertexType vertex_i) const {
        LabelT res{};
```

[↑ Back to docs](hnsw_handler_cppm_docs.md)

### `virtual`

```
    HnswHandler() : hnsw_(nullptr) {}
    virtual ~HnswHandler() {}
    HnswHandler(const HnswHandler &) = delete;
```

[↑ Back to docs](hnsw_handler_cppm_docs.md)

### `visit`

```
        std::tuple<size_t, std::unique_ptr<DistanceT[]>, std::unique_ptr<LabelT[]>> res{};
        std::visit(
            [&](auto &&index) {
```

[↑ Back to docs](hnsw_handler_cppm_docs.md)

### `void`

```
    template <typename Iter, typename Index>
    static void InsertVecs(Index &index, Iter &&iter, const HnswInsertConfig &config, size_t &mem_usage, ...
```

[↑ Back to docs](hnsw_handler_cppm_docs.md)


## W

### `WithLock`

```

    template <typename DistanceT, typename LabelT, typename Filter = std::nullopt_t, bool WithLock = true>
    std::tuple<size_t, std::unique_ptr<Dis...
```

[↑ Back to docs](hnsw_handler_cppm_docs.md)

### `worker`

```
        if (thread_pool.size() == 0) {
            LOG_CRITICAL(fmt::format("Dense index building worker: {}", InfinityContext::instance().config()->D...
```

[↑ Back to docs](hnsw_handler_cppm_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
