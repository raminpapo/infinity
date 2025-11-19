# Keywords Index: data_store.cppm

**Source:** `src/storage/knn_index/knn_hnsw/data_store/data_store.cppm`
**Total Keywords:** 308

---


## A

### `ANY`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](data_store_cppm_docs.md)

### `AddVec`

```
    template <DataIteratorConcept<QueryVecType, LabelType> Iterator>
    std::pair<size_t, size_t> AddVec(Iterator &&query_iter) {
        size_t mem_...
```

[↑ Back to docs](data_store_cppm_docs.md)

### `AddVertex`

```
    // Graph store
    void AddVertex(VertexType vec_i, i32 layer_n) {
        auto [inner, idx] = GetInner(vec_i);
```

[↑ Back to docs](data_store_cppm_docs.md)

### `All`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](data_store_cppm_docs.md)

### `Apache`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](data_store_cppm_docs.md)

### `Append`

```

        file_handle.Append(&chunk_size_, sizeof(chunk_size_));
        file_handle.Append(&max_chunk_n_, sizeof(max_chunk_n_));
```

[↑ Back to docs](data_store_cppm_docs.md)

### `ArrayPtr`

```
    GraphStoreInner graph_store_inner_;
    ArrayPtr<LabelType, OwnMem> labels_;

```

[↑ Back to docs](data_store_cppm_docs.md)

### `agreed`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](data_store_cppm_docs.md)

### `and`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](data_store_cppm_docs.md)

### `apache`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](data_store_cppm_docs.md)

### `applicable`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](data_store_cppm_docs.md)

### `assert`

```

#include <cassert>

```

[↑ Back to docs](data_store_cppm_docs.md)

### `atomic`

```

    std::atomic<size_t> cur_vec_num_;

```

[↑ Back to docs](data_store_cppm_docs.md)

### `auto`

```
        size_t cur_vec_num = this->cur_vec_num();
        auto [chunk_num, last_chunk_size] = ChunkInfo(cur_vec_num);
        for (size_t i = 0; i < c...
```

[↑ Back to docs](data_store_cppm_docs.md)


## B

### `BASIS`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](data_store_cppm_docs.md)

### `Base`

```
export template <typename VecStoreT, typename LabelType, bool OwnMem>
class DataStoreBase {
public:
```

[↑ Back to docs](data_store_cppm_docs.md)

### `bool`

```

template <typename VecStoreT, typename LabelType, bool OwnMem>
class DataStoreInner;
```

[↑ Back to docs](data_store_cppm_docs.md)

### `break`

```
            if (cur_vec_num == max_chunk_n_ * chunk_size_) {
                break;
            }
```

[↑ Back to docs](data_store_cppm_docs.md)


## C

### `CONDITIONS`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](data_store_cppm_docs.md)

### `CONST`

```

        os << "[CONST] chunk_size: " << chunk_size_ << ", max_chunk_n: " << max_chunk_n_ << ", chunk_shift: " << chunk_shift_ << std::endl;
        o...
```

[↑ Back to docs](data_store_cppm_docs.md)

### `Check`

```
public:
    void Check() const {
        i32 max_l = -1;
```

[↑ Back to docs](data_store_cppm_docs.md)

### `ChunkInfo`

```
        size_t cur_vec_num = this->cur_vec_num();
        auto [chunk_num, last_chunk_size] = ChunkInfo(cur_vec_num);
        for (size_t i = 0; i < c...
```

[↑ Back to docs](data_store_cppm_docs.md)

### `CompressToLVQ`

```
    template <typename CompressVecStoreType>
    DataStore<CompressVecStoreType, LabelType, OwnMem> CompressToLVQ() &&;

```

[↑ Back to docs](data_store_cppm_docs.md)

### `CompressToRabitq`

```
    template <typename CompressVecStoreType>
    DataStore<CompressVecStoreType, LabelType, OwnMem> CompressToRabitq() &&;

```

[↑ Back to docs](data_store_cppm_docs.md)

### `CompressType`

```
    template <typename T>
    struct has_compress_type<T, std::void_t<typename T::CompressType>> : std::true_type {};

```

[↑ Back to docs](data_store_cppm_docs.md)

### `CompressVecStoreType`

```

    template <typename CompressVecStoreType>
    DataStore<CompressVecStoreType, LabelType, OwnMem> CompressToLVQ() &&;
```

[↑ Back to docs](data_store_cppm_docs.md)

### `Copyright`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](data_store_cppm_docs.md)

### `cassert`

```

#include <cassert>

```

[↑ Back to docs](data_store_cppm_docs.md)

### `char`

```

    static This LoadFromPtr(const char *&ptr) {
        size_t cur_vec_num = ReadBufAdv<size_t>(ptr);
```

[↑ Back to docs](data_store_cppm_docs.md)

### `chunk`

```
private:
    DataStore(size_t chunk_size, size_t max_chunk_n, VecStoreMeta &&vec_store_meta, GraphStoreMeta &&graph_store_meta)
        : Base(std::mo...
```

[↑ Back to docs](data_store_cppm_docs.md)

### `chunk_num`

```
        size_t cur_vec_num = this->cur_vec_num();
        auto [chunk_num, last_chunk_size] = ChunkInfo(cur_vec_num);
        for (size_t i = 0; i < c...
```

[↑ Back to docs](data_store_cppm_docs.md)

### `chunk_num_`

```
    DataStoreChunkIter(const DataStore<VecStoreT, LabelType, true> *data_store) : data_store_(data_store) {
        std::tie(chunk_num_, last_chunk_si...
```

[↑ Back to docs](data_store_cppm_docs.md)

### `chunk_shift`

```
        : Base(std::move(vec_store_meta), std::move(graph_store_meta)), chunk_size_(chunk_size), max_chunk_n_(max_chunk_n),
          chunk_shift_(__b...
```

[↑ Back to docs](data_store_cppm_docs.md)

### `chunk_shift_`

```
        : Base(std::move(vec_store_meta), std::move(graph_store_meta)), chunk_size_(chunk_size), max_chunk_n_(max_chunk_n),
          chunk_shift_(__b...
```

[↑ Back to docs](data_store_cppm_docs.md)

### `chunk_size`

```
private:
    DataStore(size_t chunk_size, size_t max_chunk_n, VecStoreMeta &&vec_store_meta, GraphStoreMeta &&graph_store_meta)
        : Base(std::mo...
```

[↑ Back to docs](data_store_cppm_docs.md)

### `chunk_size_`

```
    DataStore(size_t chunk_size, size_t max_chunk_n, VecStoreMeta &&vec_store_meta, GraphStoreMeta &&graph_store_meta)
        : Base(std::move(vec_st...
```

[↑ Back to docs](data_store_cppm_docs.md)

### `ck_size`

```
                          const GraphStoreMeta &graph_store_meta,
                          size_t ck_size,
                          size_t chunk_num...
```

[↑ Back to docs](data_store_cppm_docs.md)

### `clang`

```

#pragma clang diagnostic push
#pragma clang diagnostic ignored "-Wunused-variable"
```

[↑ Back to docs](data_store_cppm_docs.md)

### `class`

```
template <typename VecStoreT, typename LabelType, bool OwnMem>
class DataStoreInner;

```

[↑ Back to docs](data_store_cppm_docs.md)

### `compliance`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](data_store_cppm_docs.md)

### `const`

```

    typename VecStoreT::QueryType MakeQuery(QueryVecType query) const { return vec_store_meta_.MakeQuery(query); }

```

[↑ Back to docs](data_store_cppm_docs.md)

### `constexpr`

```
        bool normalize = false;
        if constexpr (Base::template has_compress_type<VecStoreT>::value) {
            normalize = std::is_same_v<Vec...
```

[↑ Back to docs](data_store_cppm_docs.md)

### `copy`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](data_store_cppm_docs.md)

### `cout`

```
    void Dump() const {
        std::cout << "[CONST] cur_vec_num: " << cur_vec_num_ << std::endl;
        this->vec_store_meta_.Dump();
```

[↑ Back to docs](data_store_cppm_docs.md)

### `cur_chunk_i_`

```
    std::optional<std::pair<const Inner *, size_t>> Next() {
        if (cur_chunk_i_ >= chunk_num_) {
            return std::nullopt;
```

[↑ Back to docs](data_store_cppm_docs.md)

### `cur_chunk_size`

```
        for (size_t i = 0; i < chunk_num; ++i) {
            size_t cur_chunk_size = (i < chunk_num - 1) ? chunk_size : last_chunk_size;
            r...
```

[↑ Back to docs](data_store_cppm_docs.md)

### `cur_idx_`

```
    DataStoreInnerIter(const VecMeta *vec_meta, const Inner *inner, size_t max_vec_num)
        : vec_meta_(vec_meta), inner_(inner), max_vec_num_(max...
```

[↑ Back to docs](data_store_cppm_docs.md)

### `cur_vec_num`

```
        assert((chunk_size & (chunk_size - 1)) == 0);
        cur_vec_num_ = 0;
    }
```

[↑ Back to docs](data_store_cppm_docs.md)

### `cur_vec_num_`

```
        assert((chunk_size & (chunk_size - 1)) == 0);
        cur_vec_num_ = 0;
    }
```

[↑ Back to docs](data_store_cppm_docs.md)


## D

### `DataIteratorConcept`

```
    // Vec store
    template <DataIteratorConcept<QueryVecType, LabelType> Iterator>
    std::pair<size_t, size_t> AddVec(Iterator &&query_iter) {
```

[↑ Back to docs](data_store_cppm_docs.md)

### `DataStore`

```
template <typename VecStoreT, typename LabelType, bool OwnMem>
class DataStoreInner;

```

[↑ Back to docs](data_store_cppm_docs.md)

### `DataStoreBase`

```
export template <typename VecStoreT, typename LabelType, bool OwnMem>
class DataStoreBase {
public:
```

[↑ Back to docs](data_store_cppm_docs.md)

### `DataStoreChunkIter`

```
export template <typename VecStoreT, typename LabelType>
class DataStoreChunkIter;

```

[↑ Back to docs](data_store_cppm_docs.md)

### `DataStoreInner`

```
template <typename VecStoreT, typename LabelType, bool OwnMem>
class DataStoreInner;

```

[↑ Back to docs](data_store_cppm_docs.md)

### `DataStoreInnerBase`

```
template <typename VecStoreT, typename LabelType, bool OwnMem>
class DataStoreInnerBase {
public:
```

[↑ Back to docs](data_store_cppm_docs.md)

### `DataStoreInnerIter`

```
template <typename VecStoreT, typename LabelType>
class DataStoreInnerIter {
public:
```

[↑ Back to docs](data_store_cppm_docs.md)

### `DataStoreIter`

```
template <typename VecStoreT, typename LabelType>
class DataStoreIter;

```

[↑ Back to docs](data_store_cppm_docs.md)

### `DataType`

```
    using Base = DataStoreBase<VecStoreT, LabelType, OwnMem>;
    using DataType = typename VecStoreT::DataType;
    using QueryVecType = typename Vec...
```

[↑ Back to docs](data_store_cppm_docs.md)

### `DenseVectorIter`

```
        }
        DenseVectorIter<DataType, LabelType> empty_iter(nullptr, this->dim(), 0);
        AddVec(std::move(empty_iter));
```

[↑ Back to docs](data_store_cppm_docs.md)

### `Dump`

```

    void Dump(std::ostream &os) const {
        size_t cur_vec_num = this->cur_vec_num();
```

[↑ Back to docs](data_store_cppm_docs.md)

### `DumpGraph`

```
            size_t cur_chunk_size = (i < chunk_num - 1) ? chunk_size_ : last_chunk_size;
            inners_[i].DumpGraph(os, cur_chunk_size, this->gr...
```

[↑ Back to docs](data_store_cppm_docs.md)

### `DumpVec`

```
            size_t cur_chunk_size = (i < chunk_num - 1) ? chunk_size_ : last_chunk_size;
            inners_[i].DumpVec(os, i * chunk_size_, cur_chunk...
```

[↑ Back to docs](data_store_cppm_docs.md)

### `data_store`

```

export module infinity_core:data_store;

```

[↑ Back to docs](data_store_cppm_docs.md)

### `data_store_`

```
import :infinity_exception;
import :data_store_util;
import :plain_vec_store;
```

[↑ Back to docs](data_store_cppm_docs.md)

### `data_store_iter_`

```
    DataStoreIter(const DataStore<VecStoreT, LabelType, true> *data_store)
        : data_store_iter_(data_store), inner_iter_(std::nullopt), row_coun...
```

[↑ Back to docs](data_store_cppm_docs.md)

### `data_store_util`

```
import :infinity_exception;
import :data_store_util;
import :plain_vec_store;
```

[↑ Back to docs](data_store_cppm_docs.md)

### `default`

```

    DataStoreBase() = default;
    DataStoreBase(VecStoreMeta &&vec_store_meta, GraphStoreMeta &&graph_store_meta)
```

[↑ Back to docs](data_store_cppm_docs.md)

### `diagnostic`

```

#pragma clang diagnostic push
#pragma clang diagnostic ignored "-Wunused-variable"
```

[↑ Back to docs](data_store_cppm_docs.md)

### `dim`

```

    size_t dim() const { return vec_store_meta_.dim(); }

```

[↑ Back to docs](data_store_cppm_docs.md)

### `distributed`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](data_store_cppm_docs.md)


## E

### `either`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](data_store_cppm_docs.md)

### `else`

```
                ++insert_n;
            } else {
                used_up = true;
```

[↑ Back to docs](data_store_cppm_docs.md)

### `emplace_back`

```
                    size_t chunk_size = (i < chunk_num - 1) ? chunk_size_ : last_chunk_size;
                    vec_inners.emplace_back(inners_[i].ve...
```

[↑ Back to docs](data_store_cppm_docs.md)

### `empty_iter`

```
        }
        DenseVectorIter<DataType, LabelType> empty_iter(nullptr, this->dim(), 0);
        AddVec(std::move(empty_iter));
```

[↑ Back to docs](data_store_cppm_docs.md)

### `endl`

```

        os << "[CONST] chunk_size: " << chunk_size_ << ", max_chunk_n: " << max_chunk_n_ << ", chunk_shift: " << chunk_shift_ << std::endl;
        o...
```

[↑ Back to docs](data_store_cppm_docs.md)

### `except`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](data_store_cppm_docs.md)

### `exchange`

```
    DataStore(DataStore &&other) : Base(std::move(other)) {
        chunk_size_ = std::exchange(other.chunk_size_, 0);
        max_chunk_n_ = std::exc...
```

[↑ Back to docs](data_store_cppm_docs.md)

### `export`

```

export module infinity_core:data_store;

```

[↑ Back to docs](data_store_cppm_docs.md)

### `express`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](data_store_cppm_docs.md)


## F

### `Free`

```
            size_t chunk_size = (i < chunk_num - 1) ? chunk_size_ : last_chunk_size;
            inners_[i].Free(chunk_size, this->graph_store_meta_);...
```

[↑ Back to docs](data_store_cppm_docs.md)

### `false`

```
    template <typename T, typename = void>
    struct has_compress_type : std::false_type {};

```

[↑ Back to docs](data_store_cppm_docs.md)

### `false_type`

```
    template <typename T, typename = void>
    struct has_compress_type : std::false_type {};

```

[↑ Back to docs](data_store_cppm_docs.md)

### `fetch_add`

```
        cur_vec_num_.store(cur_vec_num);
        mem_usage_.fetch_add(mem_usage);
        return {start_idx, cur_vec_num};
```

[↑ Back to docs](data_store_cppm_docs.md)

### `file`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](data_store_cppm_docs.md)

### `file_handle`

```
import :hnsw_common;
import :local_file_handle;
import :vec_store_type;
```

[↑ Back to docs](data_store_cppm_docs.md)

### `for`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](data_store_cppm_docs.md)

### `forward`

```
            auto [insert_n, used_up] =
                inners_[chunk_num - 1].AddVec(std::forward<Iterator>(query_iter), last_chunk_size, remain_size,...
```

[↑ Back to docs](data_store_cppm_docs.md)

### `friend`

```

    friend class DataStoreChunkIter<VecStoreT, LabelType>;
    friend class DataStoreIter<VecStoreT, LabelType>;
```

[↑ Back to docs](data_store_cppm_docs.md)


## G

### `GetEnterPoint`

```
    // Graph store
    std::pair<i32, VertexType> GetEnterPoint() const { return graph_store_meta_.GetEnterPoint(); }

```

[↑ Back to docs](data_store_cppm_docs.md)

### `GetInner`

```
    void PrefetchVec(size_t vec_i) const {
        const auto &[inner, idx] = GetInner(vec_i);
        inner.PrefetchVec(idx, this->vec_store_meta_);
```

[↑ Back to docs](data_store_cppm_docs.md)

### `GetLabel`

```
    // other
    LabelType GetLabel(size_t vec_i) const {
        const auto &[inner, idx] = GetInner(vec_i);
```

[↑ Back to docs](data_store_cppm_docs.md)

### `GetNeighbors`

```

    std::pair<VertexType *, VertexListSize *> GetNeighborsMut(VertexType vertex_i, i32 layer_i) {
        auto [inner, idx] = GetInner(vertex_i);
```

[↑ Back to docs](data_store_cppm_docs.md)

### `GetNeighborsMut`

```

    std::pair<VertexType *, VertexListSize *> GetNeighborsMut(VertexType vertex_i, i32 layer_i) {
        auto [inner, idx] = GetInner(vertex_i);
```

[↑ Back to docs](data_store_cppm_docs.md)

### `GetRowCount`

```

    size_t GetRowCount() const { return row_count_; }

```

[↑ Back to docs](data_store_cppm_docs.md)

### `GetSizeInBytes`

```

    size_t GetSizeInBytes() const {
        size_t cur_vec_num = this->cur_vec_num();
```

[↑ Back to docs](data_store_cppm_docs.md)

### `GetVec`

```

    typename VecStoreT::StoreType GetVec(size_t vec_i) const {
        const auto &[inner, idx] = GetInner(vec_i);
```

[↑ Back to docs](data_store_cppm_docs.md)

### `GetVecToQuery`

```

    typename VecStoreT::QueryType GetVecToQuery(size_t vec_i) const {
        const auto &[inner, idx] = GetInner(vec_i);
```

[↑ Back to docs](data_store_cppm_docs.md)

### `Graph`

```
    DataStoreBase() = default;
    DataStoreBase(VecStoreMeta &&vec_store_meta, GraphStoreMeta &&graph_store_meta)
        : vec_store_meta_(std::move...
```

[↑ Back to docs](data_store_cppm_docs.md)

### `GraphStoreInner`

```

    void SetGraph(GraphStoreMeta &&graph_meta, std::vector<GraphStoreInner<OwnMem>> &&graph_inners) {
        this->graph_store_meta_ = std::move(gra...
```

[↑ Back to docs](data_store_cppm_docs.md)

### `GraphStoreMeta`

```
    DataStoreBase() = default;
    DataStoreBase(VecStoreMeta &&vec_store_meta, GraphStoreMeta &&graph_store_meta)
        : vec_store_meta_(std::move...
```

[↑ Back to docs](data_store_cppm_docs.md)

### `get`

```
        auto [chunk_num, last_chunk_size] = ChunkInfo(cur_vec_num);
        Inner::SaveToPtr(file_handle, inners_.get(), this->vec_store_meta_, this->...
```

[↑ Back to docs](data_store_cppm_docs.md)

### `governing`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](data_store_cppm_docs.md)

### `graph`

```
import :vec_store_type;
import :graph_store;
import :infinity_exception;
```

[↑ Back to docs](data_store_cppm_docs.md)

### `graph_inners`

```

    void SetGraph(GraphStoreMeta &&graph_meta, std::vector<GraphStoreInner<OwnMem>> &&graph_inners) {
        this->graph_store_meta_ = std::move(gra...
```

[↑ Back to docs](data_store_cppm_docs.md)

### `graph_meta`

```

    void SetGraph(GraphStoreMeta &&graph_meta, std::vector<GraphStoreInner<OwnMem>> &&graph_inners) {
        this->graph_store_meta_ = std::move(gra...
```

[↑ Back to docs](data_store_cppm_docs.md)

### `graph_store`

```
import :vec_store_type;
import :graph_store;
import :infinity_exception;
```

[↑ Back to docs](data_store_cppm_docs.md)

### `graph_store_iner`

```
        auto vec_store_inner = VecStoreInner::Load(file_handle, cur_vec_num, chunk_size, vec_store_meta, mem_usage);
        auto graph_store_iner = G...
```

[↑ Back to docs](data_store_cppm_docs.md)

### `graph_store_inner`

```
        this->vec_store_inner_.Save(file_handle, cur_vec_num, vec_store_meta);
        this->graph_store_inner_.Save(file_handle, cur_vec_num, graph_s...
```

[↑ Back to docs](data_store_cppm_docs.md)

### `graph_store_inner_`

```
        this->vec_store_inner_.Save(file_handle, cur_vec_num, vec_store_meta);
        this->graph_store_inner_.Save(file_handle, cur_vec_num, graph_s...
```

[↑ Back to docs](data_store_cppm_docs.md)

### `graph_store_inners`

```
        std::vector<const typename VecStoreInner::Base *> vec_store_inners;
        std::vector<const typename GraphStoreInner::Base *> graph_store_in...
```

[↑ Back to docs](data_store_cppm_docs.md)

### `graph_store_meta`

```
    DataStoreBase() = default;
    DataStoreBase(VecStoreMeta &&vec_store_meta, GraphStoreMeta &&graph_store_meta)
        : vec_store_meta_(std::move...
```

[↑ Back to docs](data_store_cppm_docs.md)

### `graph_store_meta_`

```
    DataStoreBase(VecStoreMeta &&vec_store_meta, GraphStoreMeta &&graph_store_meta)
        : vec_store_meta_(std::move(vec_store_meta)), graph_store_...
```

[↑ Back to docs](data_store_cppm_docs.md)


## H

### `HasOptimize`

```
    std::pair<size_t, size_t> OptAddVec(Iterator &&query_iter) {
        if constexpr (VecStoreT::HasOptimize) {
            size_t mem_usage = 0;
```

[↑ Back to docs](data_store_cppm_docs.md)

### `has_compress_type`

```
    template <typename T, typename = void>
    struct has_compress_type : std::false_type {};

```

[↑ Back to docs](data_store_cppm_docs.md)

### `has_value`

```
    std::optional<std::pair<StoreType, LabelType>> Next() {
        if (!inner_iter_.has_value()) {
            auto inner_opt = data_store_iter_.Next...
```

[↑ Back to docs](data_store_cppm_docs.md)

### `hnsw_common`

```

import :hnsw_common;
import :local_file_handle;
```

[↑ Back to docs](data_store_cppm_docs.md)

### `https`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](data_store_cppm_docs.md)


## I

### `Inc`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](data_store_cppm_docs.md)

### `InfiniFlow`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](data_store_cppm_docs.md)

### `Inner`

```
template <typename VecStoreT, typename LabelType, bool OwnMem>
class DataStoreInner;

```

[↑ Back to docs](data_store_cppm_docs.md)

### `InnerIter`

```
template <typename VecStoreT, typename LabelType>
class DataStoreInnerIter {
public:
```

[↑ Back to docs](data_store_cppm_docs.md)

### `Iterator`

```
    // Vec store
    template <DataIteratorConcept<QueryVecType, LabelType> Iterator>
    std::pair<size_t, size_t> AddVec(Iterator &&query_iter) {
```

[↑ Back to docs](data_store_cppm_docs.md)

### `i32`

```
    // Graph store
    std::pair<i32, VertexType> GetEnterPoint() const { return graph_store_meta_.GetEnterPoint(); }

```

[↑ Back to docs](data_store_cppm_docs.md)

### `idx`

```
        size_t cur_vec_num = this->cur_vec_num();
        size_t start_idx = cur_vec_num;
        auto [chunk_num, last_chunk_size] = ChunkInfo(cur_ve...
```

[↑ Back to docs](data_store_cppm_docs.md)

### `ignored`

```
#pragma clang diagnostic push
#pragma clang diagnostic ignored "-Wunused-variable"

```

[↑ Back to docs](data_store_cppm_docs.md)

### `implied`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](data_store_cppm_docs.md)

### `import`

```

import :hnsw_common;
import :local_file_handle;
```

[↑ Back to docs](data_store_cppm_docs.md)

### `include`

```

#include <cassert>

```

[↑ Back to docs](data_store_cppm_docs.md)

### `infinity`

```

export module infinity_core:data_store;

```

[↑ Back to docs](data_store_cppm_docs.md)

### `infinity_core`

```

export module infinity_core:data_store;

```

[↑ Back to docs](data_store_cppm_docs.md)

### `infinity_exception`

```
import :graph_store;
import :infinity_exception;
import :data_store_util;
```

[↑ Back to docs](data_store_cppm_docs.md)

### `inner`

```
        : Base(std::move(vec_store_meta), std::move(graph_store_meta)), chunk_size_(chunk_size), max_chunk_n_(max_chunk_n),
          chunk_shift_(__b...
```

[↑ Back to docs](data_store_cppm_docs.md)

### `inner_`

```
    DataStore() = default;
    // DataStore(DataStore &&other) : Base(std::move(other)), inner_(std::move(other.inner_)), cur_vec_num_(other.cur_vec_n...
```

[↑ Back to docs](data_store_cppm_docs.md)

### `inner_iter_`

```
    DataStoreIter(const DataStore<VecStoreT, LabelType, true> *data_store)
        : data_store_iter_(data_store), inner_iter_(std::nullopt), row_coun...
```

[↑ Back to docs](data_store_cppm_docs.md)

### `inner_opt`

```
        if (!inner_iter_.has_value()) {
            auto inner_opt = data_store_iter_.Next();
            if (!inner_opt.has_value()) {
```

[↑ Back to docs](data_store_cppm_docs.md)

### `inners`

```
        : Base(std::move(vec_store_meta), std::move(graph_store_meta)), chunk_size_(chunk_size), max_chunk_n_(max_chunk_n),
          chunk_shift_(__b...
```

[↑ Back to docs](data_store_cppm_docs.md)

### `inners_`

```
        : Base(std::move(vec_store_meta), std::move(graph_store_meta)), chunk_size_(chunk_size), max_chunk_n_(max_chunk_n),
          chunk_shift_(__b...
```

[↑ Back to docs](data_store_cppm_docs.md)

### `insert_n`

```
            size_t remain_size = chunk_size_ - last_chunk_size;
            auto [insert_n, used_up] =
                inners_[chunk_num - 1].AddVec(s...
```

[↑ Back to docs](data_store_cppm_docs.md)

### `is_same_v`

```
        if constexpr (Base::template has_compress_type<VecStoreT>::value) {
            normalize = std::is_same_v<VecStoreMeta, typename LVQCosVecSto...
```

[↑ Back to docs](data_store_cppm_docs.md)


## K

### `KIND`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](data_store_cppm_docs.md)


## L

### `LICENSE`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](data_store_cppm_docs.md)

### `LVQCosVecStoreType`

```
        if constexpr (Base::template has_compress_type<VecStoreT>::value) {
            normalize = std::is_same_v<VecStoreMeta, typename LVQCosVecSto...
```

[↑ Back to docs](data_store_cppm_docs.md)

### `LabelType`

```

template <typename VecStoreT, typename LabelType, bool OwnMem>
class DataStoreInner;
```

[↑ Back to docs](data_store_cppm_docs.md)

### `License`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](data_store_cppm_docs.md)

### `Licensed`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](data_store_cppm_docs.md)

### `Load`

```

    static This Load(LocalFileHandle &file_handle, size_t max_chunk_n = 0) {
        size_t chunk_size;
```

[↑ Back to docs](data_store_cppm_docs.md)

### `LoadFromPtr`

```

    static This LoadFromPtr(const char *&ptr) {
        size_t cur_vec_num = ReadBufAdv<size_t>(ptr);
```

[↑ Back to docs](data_store_cppm_docs.md)

### `LocalFileHandle`

```

    void Save(LocalFileHandle &file_handle) const {
        size_t cur_vec_num = this->cur_vec_num();
```

[↑ Back to docs](data_store_cppm_docs.md)

### `label`

```
        this->graph_store_inner_.Save(file_handle, cur_vec_num, graph_store_meta);
        file_handle.Append(this->labels_.get(), sizeof(LabelType) *...
```

[↑ Back to docs](data_store_cppm_docs.md)

### `labels`

```
        this->graph_store_inner_.Save(file_handle, cur_vec_num, graph_store_meta);
        file_handle.Append(this->labels_.get(), sizeof(LabelType) *...
```

[↑ Back to docs](data_store_cppm_docs.md)

### `labels_`

```
        this->graph_store_inner_.Save(file_handle, cur_vec_num, graph_store_meta);
        file_handle.Append(this->labels_.get(), sizeof(LabelType) *...
```

[↑ Back to docs](data_store_cppm_docs.md)

### `language`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](data_store_cppm_docs.md)

### `last`

```
        size_t cur_vec_num = this->cur_vec_num();
        auto [chunk_num, last_chunk_size] = ChunkInfo(cur_vec_num);
        for (size_t i = 0; i < c...
```

[↑ Back to docs](data_store_cppm_docs.md)

### `last_chunk_size`

```
        size_t cur_vec_num = this->cur_vec_num();
        auto [chunk_num, last_chunk_size] = ChunkInfo(cur_vec_num);
        for (size_t i = 0; i < c...
```

[↑ Back to docs](data_store_cppm_docs.md)

### `last_chunk_size_`

```
    DataStoreChunkIter(const DataStore<VecStoreT, LabelType, true> *data_store) : data_store_(data_store) {
        std::tie(chunk_num_, last_chunk_si...
```

[↑ Back to docs](data_store_cppm_docs.md)

### `law`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](data_store_cppm_docs.md)

### `layer`

```
    // Graph store
    void AddVertex(VertexType vec_i, i32 layer_n) {
        auto [inner, idx] = GetInner(vec_i);
```

[↑ Back to docs](data_store_cppm_docs.md)

### `layer_i`

```

    std::pair<VertexType *, VertexListSize *> GetNeighborsMut(VertexType vertex_i, i32 layer_i) {
        auto [inner, idx] = GetInner(vertex_i);
```

[↑ Back to docs](data_store_cppm_docs.md)

### `layer_n`

```
    // Graph store
    void AddVertex(VertexType vec_i, i32 layer_n) {
        auto [inner, idx] = GetInner(vec_i);
```

[↑ Back to docs](data_store_cppm_docs.md)

### `licenses`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](data_store_cppm_docs.md)

### `limitations`

```
// See the License for the specific language governing permissions and
// limitations under the License.

```

[↑ Back to docs](data_store_cppm_docs.md)

### `load`

```

    size_t cur_vec_num() const { return cur_vec_num_.load(); }

```

[↑ Back to docs](data_store_cppm_docs.md)

### `local_file_handle`

```
import :hnsw_common;
import :local_file_handle;
import :vec_store_type;
```

[↑ Back to docs](data_store_cppm_docs.md)


## M

### `Make`

```

    typename VecStoreT::QueryType MakeQuery(QueryVecType query) const { return vec_store_meta_.MakeQuery(query); }

```

[↑ Back to docs](data_store_cppm_docs.md)

### `MakeQuery`

```

    typename VecStoreT::QueryType MakeQuery(QueryVecType query) const { return vec_store_meta_.MakeQuery(query); }

```

[↑ Back to docs](data_store_cppm_docs.md)

### `Meta`

```
    using QueryVecType = typename VecStoreT::QueryVecType;
    using VecStoreMeta = typename VecStoreT::template Meta<OwnMem>;

```

[↑ Back to docs](data_store_cppm_docs.md)

### `Mmax`

```

    size_t Mmax0() const { return graph_store_meta_.Mmax0(); }
    size_t Mmax() const { return graph_store_meta_.Mmax(); }
```

[↑ Back to docs](data_store_cppm_docs.md)

### `Mmax0`

```

    size_t Mmax0() const { return graph_store_meta_.Mmax0(); }
    size_t Mmax() const { return graph_store_meta_.Mmax(); }
```

[↑ Back to docs](data_store_cppm_docs.md)

### `make_unique`

```
        : Base(std::move(vec_store_meta), std::move(graph_store_meta)), chunk_size_(chunk_size), max_chunk_n_(max_chunk_n),
          chunk_shift_(__b...
```

[↑ Back to docs](data_store_cppm_docs.md)

### `max`

```

    size_t Mmax0() const { return graph_store_meta_.Mmax0(); }
    size_t Mmax() const { return graph_store_meta_.Mmax(); }
```

[↑ Back to docs](data_store_cppm_docs.md)

### `max_chunk_n`

```
private:
    DataStore(size_t chunk_size, size_t max_chunk_n, VecStoreMeta &&vec_store_meta, GraphStoreMeta &&graph_store_meta)
        : Base(std::mo...
```

[↑ Back to docs](data_store_cppm_docs.md)

### `max_chunk_n1`

```
        file_handle.Read(&chunk_size, sizeof(chunk_size));
        size_t max_chunk_n1;
        file_handle.Read(&max_chunk_n1, sizeof(max_chunk_n1));
```

[↑ Back to docs](data_store_cppm_docs.md)

### `max_chunk_n_`

```
    DataStore(size_t chunk_size, size_t max_chunk_n, VecStoreMeta &&vec_store_meta, GraphStoreMeta &&graph_store_meta)
        : Base(std::move(vec_st...
```

[↑ Back to docs](data_store_cppm_docs.md)

### `max_l`

```
    void Check() const {
        i32 max_l = -1;
        size_t i;
```

[↑ Back to docs](data_store_cppm_docs.md)

### `max_l1`

```
        for (i = 0; i < chunk_num; ++i) {
            i32 max_l1 = -1;
            size_t chunk_size = i < chunk_num - 1 ? chunk_size_ : last_chunk_si...
```

[↑ Back to docs](data_store_cppm_docs.md)

### `max_layer`

```
        }
        auto [max_layer, ep] = this->GetEnterPoint();
        if (max_l != max_layer) {
```

[↑ Back to docs](data_store_cppm_docs.md)

### `max_vec_num`

```

    DataStoreInnerIter(const VecMeta *vec_meta, const Inner *inner, size_t max_vec_num)
        : vec_meta_(vec_meta), inner_(inner), max_vec_num_(ma...
```

[↑ Back to docs](data_store_cppm_docs.md)

### `max_vec_num_`

```
    DataStoreInnerIter(const VecMeta *vec_meta, const Inner *inner, size_t max_vec_num)
        : vec_meta_(vec_meta), inner_(inner), max_vec_num_(max...
```

[↑ Back to docs](data_store_cppm_docs.md)

### `may`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](data_store_cppm_docs.md)

### `mem_usage`

```
        : Base(std::move(vec_store_meta), std::move(graph_store_meta)), chunk_size_(chunk_size), max_chunk_n_(max_chunk_n),
          chunk_shift_(__b...
```

[↑ Back to docs](data_store_cppm_docs.md)

### `mem_usage_`

```
        : Base(std::move(vec_store_meta), std::move(graph_store_meta)), chunk_size_(chunk_size), max_chunk_n_(max_chunk_n),
          chunk_shift_(__b...
```

[↑ Back to docs](data_store_cppm_docs.md)

### `memcpy`

```
        This ret(chunk_size, std::move(vec_store_inner), std::move(graph_store_inner));
        std::memcpy(ret.labels_.get(), ptr, sizeof(LabelType) ...
```

[↑ Back to docs](data_store_cppm_docs.md)

### `meta`

```
    DataStoreBase() = default;
    DataStoreBase(VecStoreMeta &&vec_store_meta, GraphStoreMeta &&graph_store_meta)
        : vec_store_meta_(std::move...
```

[↑ Back to docs](data_store_cppm_docs.md)

### `min`

```
    std::pair<size_t, size_t> ChunkInfo(size_t cur_vec_num) const {
        size_t chunk_num = std::min(max_chunk_n_, (cur_vec_num >> chunk_shift_) + ...
```

[↑ Back to docs](data_store_cppm_docs.md)

### `module`

```

module;

```

[↑ Back to docs](data_store_cppm_docs.md)

### `move`

```
    DataStoreBase(VecStoreMeta &&vec_store_meta, GraphStoreMeta &&graph_store_meta)
        : vec_store_meta_(std::move(vec_store_meta)), graph_store_...
```

[↑ Back to docs](data_store_cppm_docs.md)

### `mutable`

```
private:
    mutable std::unique_ptr<std::shared_mutex[]> vertex_mutex_;
};
```

[↑ Back to docs](data_store_cppm_docs.md)


## N

### `Next`

```
        while (insert_n < remain_num) {
            if (auto ret = query_iter.Next(); ret) {
                auto &[vec, label] = *ret;
```

[↑ Back to docs](data_store_cppm_docs.md)

### `namespace`

```

namespace infinity {

```

[↑ Back to docs](data_store_cppm_docs.md)

### `normalize`

```
    static This Make(size_t chunk_size, size_t max_chunk_n, size_t dim, size_t Mmax0, size_t Mmax) {
        bool normalize = false;
        if conste...
```

[↑ Back to docs](data_store_cppm_docs.md)

### `not`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](data_store_cppm_docs.md)

### `nullopt`

```
        if (cur_chunk_i_ >= chunk_num_) {
            return std::nullopt;
        }
```

[↑ Back to docs](data_store_cppm_docs.md)

### `nullptr`

```
        cur_vec_num_ = other.cur_vec_num_.exchange(0);
        inners_ = std::exchange(other.inners_, nullptr);
        mem_usage_ = other.mem_usage_....
```

[↑ Back to docs](data_store_cppm_docs.md)


## O

### `OptAddVec`

```
    template <DataIteratorConcept<QueryVecType, LabelType> Iterator>
    std::pair<size_t, size_t> OptAddVec(Iterator &&query_iter) {
        if const...
```

[↑ Back to docs](data_store_cppm_docs.md)

### `Optimize`

```
    std::pair<size_t, size_t> OptAddVec(Iterator &&query_iter) {
        if constexpr (VecStoreT::HasOptimize) {
            size_t mem_usage = 0;
```

[↑ Back to docs](data_store_cppm_docs.md)

### `OwnMem`

```

template <typename VecStoreT, typename LabelType, bool OwnMem>
class DataStoreInner;
```

[↑ Back to docs](data_store_cppm_docs.md)

### `obtain`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](data_store_cppm_docs.md)

### `offset`

```
public:
    void Check(size_t chunk_size, const GraphStoreMeta &meta, VertexType vertex_i_offset, size_t cur_vec_num, i32 &max_l) const {
        grap...
```

[↑ Back to docs](data_store_cppm_docs.md)

### `operator`

```
    // DataStoreBase(This &&other) : vec_store_meta_(std::move(other.vec_store_meta_)), graph_store_meta_(std::move(other.graph_store_meta_)) {}
    /...
```

[↑ Back to docs](data_store_cppm_docs.md)

### `optional`

```

    std::optional<std::pair<const Inner *, size_t>> Next() {
        if (cur_chunk_i_ >= chunk_num_) {
```

[↑ Back to docs](data_store_cppm_docs.md)

### `org`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](data_store_cppm_docs.md)

### `ostream`

```

    void Dump(std::ostream &os) const {
        size_t cur_vec_num = this->cur_vec_num();
```

[↑ Back to docs](data_store_cppm_docs.md)

### `other`

```
        : vec_store_meta_(std::move(vec_store_meta)), graph_store_meta_(std::move(graph_store_meta)) {}
    // DataStoreBase(This &&other) : vec_store...
```

[↑ Back to docs](data_store_cppm_docs.md)


## P

### `Prefetch`

```

    void PrefetchVec(size_t vec_i) const {
        const auto &[inner, idx] = GetInner(vec_i);
```

[↑ Back to docs](data_store_cppm_docs.md)

### `PrefetchVec`

```

    void PrefetchVec(size_t vec_i) const {
        const auto &[inner, idx] = GetInner(vec_i);
```

[↑ Back to docs](data_store_cppm_docs.md)

### `pair`

```
    // Graph store
    std::pair<i32, VertexType> GetEnterPoint() const { return graph_store_meta_.GetEnterPoint(); }

```

[↑ Back to docs](data_store_cppm_docs.md)

### `permissions`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](data_store_cppm_docs.md)

### `plain_vec_store`

```
import :data_store_util;
import :plain_vec_store;

```

[↑ Back to docs](data_store_cppm_docs.md)

### `pop`

```

#pragma clang diagnostic pop
//----------------------------------------------- Inner -----------------------------------------------
```

[↑ Back to docs](data_store_cppm_docs.md)

### `pragma`

```

#pragma clang diagnostic push
#pragma clang diagnostic ignored "-Wunused-variable"
```

[↑ Back to docs](data_store_cppm_docs.md)

### `private`

```

private:
    DataStore(size_t chunk_size, size_t max_chunk_n, VecStoreMeta &&vec_store_meta, GraphStoreMeta &&graph_store_meta)
```

[↑ Back to docs](data_store_cppm_docs.md)

### `protected`

```

protected:
    VecStoreMeta vec_store_meta_;
```

[↑ Back to docs](data_store_cppm_docs.md)

### `ptr`

```
        cur_vec_num_ = other.cur_vec_num_.exchange(0);
        inners_ = std::exchange(other.inners_, nullptr);
        mem_usage_ = other.mem_usage_....
```

[↑ Back to docs](data_store_cppm_docs.md)

### `public`

```
class DataStoreBase {
public:
    using This = DataStoreBase<VecStoreT, LabelType, OwnMem>;
```

[↑ Back to docs](data_store_cppm_docs.md)

### `push`

```

#pragma clang diagnostic push
#pragma clang diagnostic ignored "-Wunused-variable"
```

[↑ Back to docs](data_store_cppm_docs.md)


## Q

### `QueryType`

```

    typename VecStoreT::QueryType MakeQuery(QueryVecType query) const { return vec_store_meta_.MakeQuery(query); }

```

[↑ Back to docs](data_store_cppm_docs.md)

### `QueryVecType`

```
    using This = DataStoreBase<VecStoreT, LabelType, OwnMem>;
    using QueryVecType = typename VecStoreT::QueryVecType;
    using VecStoreMeta = type...
```

[↑ Back to docs](data_store_cppm_docs.md)

### `query`

```

    typename VecStoreT::QueryType MakeQuery(QueryVecType query) const { return vec_store_meta_.MakeQuery(query); }

```

[↑ Back to docs](data_store_cppm_docs.md)

### `query_iter`

```
    template <DataIteratorConcept<QueryVecType, LabelType> Iterator>
    std::pair<size_t, size_t> AddVec(Iterator &&query_iter) {
        size_t mem_...
```

[↑ Back to docs](data_store_cppm_docs.md)

### `query_iter_copy`

```
                }
                Iterator query_iter_copy = query_iter;
                this->vec_store_meta_.template Optimize<LabelType, Iterator>(...
```

[↑ Back to docs](data_store_cppm_docs.md)


## R

### `Read`

```
        size_t chunk_size;
        file_handle.Read(&chunk_size, sizeof(chunk_size));
        size_t max_chunk_n1;
```

[↑ Back to docs](data_store_cppm_docs.md)

### `ReadBufAdv`

```
    static This LoadFromPtr(const char *&ptr) {
        size_t cur_vec_num = ReadBufAdv<size_t>(ptr);
        VecStoreMeta vec_store_meta = VecStoreMe...
```

[↑ Back to docs](data_store_cppm_docs.md)

### `reinterpret_cast`

```
        auto graph_store_inner = GraphStoreInner::LoadFromPtr(ptr, cur_vec_num, chunk_size, graph_store_meta);
        auto *labels = reinterpret_cast...
```

[↑ Back to docs](data_store_cppm_docs.md)

### `remain_num`

```
    template <DataIteratorConcept<QueryVecType, LabelType> Iterator>
    std::pair<size_t, bool> AddVec(Iterator &&query_iter, VertexType start_idx, s...
```

[↑ Back to docs](data_store_cppm_docs.md)

### `remain_size`

```
        while (true) {
            size_t remain_size = chunk_size_ - last_chunk_size;
            auto [insert_n, used_up] =
```

[↑ Back to docs](data_store_cppm_docs.md)

### `required`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](data_store_cppm_docs.md)

### `reserved`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](data_store_cppm_docs.md)

### `ret`

```
    //     }
    //     return *this;
    // }
```

[↑ Back to docs](data_store_cppm_docs.md)

### `return`

```
    //     }
    //     return *this;
    // }
```

[↑ Back to docs](data_store_cppm_docs.md)

### `rights`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](data_store_cppm_docs.md)

### `row_count_`

```
    DataStoreIter(const DataStore<VecStoreT, LabelType, true> *data_store)
        : data_store_iter_(data_store), inner_iter_(std::nullopt), row_coun...
```

[↑ Back to docs](data_store_cppm_docs.md)


## S

### `Save`

```

    void Save(LocalFileHandle &file_handle) const {
        size_t cur_vec_num = this->cur_vec_num();
```

[↑ Back to docs](data_store_cppm_docs.md)

### `SaveToPtr`

```

    void SaveToPtr(LocalFileHandle &file_handle) const {
        size_t cur_vec_num = this->cur_vec_num();
```

[↑ Back to docs](data_store_cppm_docs.md)

### `See`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](data_store_cppm_docs.md)

### `SetGraph`

```

    void SetGraph(GraphStoreMeta &&graph_meta, std::vector<GraphStoreInner<OwnMem>> &&graph_inners) {
        this->graph_store_meta_ = std::move(gra...
```

[↑ Back to docs](data_store_cppm_docs.md)

### `SetGraphStoreInner`

```
        for (size_t i = 0; i < graph_inners.size(); ++i) {
            inners_[i].SetGraphStoreInner(std::move(graph_inners[i]));
        }
```

[↑ Back to docs](data_store_cppm_docs.md)

### `SetVec`

```
                auto &[vec, label] = *ret;
                this->vec_store_inner_.SetVec(start_idx + insert_n, vec, meta, mem_usage);
                ...
```

[↑ Back to docs](data_store_cppm_docs.md)

### `SharedLock`

```

    std::shared_lock<std::shared_mutex> SharedLock(size_t vec_i) const {
        const auto &[inner, idx] = GetInner(vec_i);
```

[↑ Back to docs](data_store_cppm_docs.md)

### `StoreType`

```
        if constexpr (Base::template has_compress_type<VecStoreT>::value) {
            normalize = std::is_same_v<VecStoreMeta, typename LVQCosVecSto...
```

[↑ Back to docs](data_store_cppm_docs.md)

### `serialize`

```

import serialize;

```

[↑ Back to docs](data_store_cppm_docs.md)

### `shared_lock`

```

    std::shared_lock<std::shared_mutex> SharedLock(size_t vec_i) const {
        const auto &[inner, idx] = GetInner(vec_i);
```

[↑ Back to docs](data_store_cppm_docs.md)

### `shared_mutex`

```

    std::shared_lock<std::shared_mutex> SharedLock(size_t vec_i) const {
        const auto &[inner, idx] = GetInner(vec_i);
```

[↑ Back to docs](data_store_cppm_docs.md)

### `size`

```

    size_t dim() const { return vec_store_meta_.dim(); }

```

[↑ Back to docs](data_store_cppm_docs.md)

### `size_t`

```

    size_t dim() const { return vec_store_meta_.dim(); }

```

[↑ Back to docs](data_store_cppm_docs.md)

### `sizeof`

```

        file_handle.Append(&chunk_size_, sizeof(chunk_size_));
        file_handle.Append(&max_chunk_n_, sizeof(max_chunk_n_));
```

[↑ Back to docs](data_store_cppm_docs.md)

### `software`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](data_store_cppm_docs.md)

### `specific`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](data_store_cppm_docs.md)

### `start_idx`

```
        size_t cur_vec_num = this->cur_vec_num();
        size_t start_idx = cur_vec_num;
        auto [chunk_num, last_chunk_size] = ChunkInfo(cur_ve...
```

[↑ Back to docs](data_store_cppm_docs.md)

### `static`

```

    static This Make(size_t chunk_size, size_t max_chunk_n, size_t dim, size_t Mmax0, size_t Mmax) {
        bool normalize = false;
```

[↑ Back to docs](data_store_cppm_docs.md)

### `std`

```

import std;

```

[↑ Back to docs](data_store_cppm_docs.md)

### `store`

```

export module infinity_core:data_store;

```

[↑ Back to docs](data_store_cppm_docs.md)

### `struct`

```
    template <typename T, typename = void>
    struct has_compress_type : std::false_type {};

```

[↑ Back to docs](data_store_cppm_docs.md)


## T

### `This`

```
public:
    using This = DataStoreBase<VecStoreT, LabelType, OwnMem>;
    using QueryVecType = typename VecStoreT::QueryVecType;
```

[↑ Back to docs](data_store_cppm_docs.md)

### `TryUpdateEnterPoint`

```

    std::pair<i32, VertexType> TryUpdateEnterPoint(i32 layer, VertexType vertex_i) {
        return this->graph_store_meta_.TryUpdateEnterPoint(layer...
```

[↑ Back to docs](data_store_cppm_docs.md)

### `template`

```

template <typename VecStoreT, typename LabelType, bool OwnMem>
class DataStoreInner;
```

[↑ Back to docs](data_store_cppm_docs.md)

### `the`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](data_store_cppm_docs.md)

### `this`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](data_store_cppm_docs.md)

### `tie`

```
    DataStoreChunkIter(const DataStore<VecStoreT, LabelType, true> *data_store) : data_store_(data_store) {
        std::tie(chunk_num_, last_chunk_si...
```

[↑ Back to docs](data_store_cppm_docs.md)

### `true`

```
    template <typename T>
    struct has_compress_type<T, std::void_t<typename T::CompressType>> : std::true_type {};

```

[↑ Back to docs](data_store_cppm_docs.md)

### `true_type`

```
    template <typename T>
    struct has_compress_type<T, std::void_t<typename T::CompressType>> : std::true_type {};

```

[↑ Back to docs](data_store_cppm_docs.md)

### `typename`

```

template <typename VecStoreT, typename LabelType, bool OwnMem>
class DataStoreInner;
```

[↑ Back to docs](data_store_cppm_docs.md)


## U

### `UniqueLock`

```

    std::unique_lock<std::shared_mutex> UniqueLock(size_t vec_i) {
        const auto &[inner, idx] = GetInner(vec_i);
```

[↑ Back to docs](data_store_cppm_docs.md)

### `Unless`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](data_store_cppm_docs.md)

### `UnrecoverableError`

```
        if (max_l != max_layer) {
            UnrecoverableError("max_l != max_layer");
        }
```

[↑ Back to docs](data_store_cppm_docs.md)

### `under`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](data_store_cppm_docs.md)

### `unique_lock`

```

    std::unique_lock<std::shared_mutex> UniqueLock(size_t vec_i) {
        const auto &[inner, idx] = GetInner(vec_i);
```

[↑ Back to docs](data_store_cppm_docs.md)

### `unique_ptr`

```

    std::unique_ptr<Inner[]> inners_;
    std::atomic<size_t> mem_usage_ = 0;
```

[↑ Back to docs](data_store_cppm_docs.md)

### `use`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](data_store_cppm_docs.md)

### `used_up`

```
            size_t remain_size = chunk_size_ - last_chunk_size;
            auto [insert_n, used_up] =
                inners_[chunk_num - 1].AddVec(s...
```

[↑ Back to docs](data_store_cppm_docs.md)

### `using`

```
public:
    using This = DataStoreBase<VecStoreT, LabelType, OwnMem>;
    using QueryVecType = typename VecStoreT::QueryVecType;
```

[↑ Back to docs](data_store_cppm_docs.md)


## V

### `ValueType`

```
    using InnerIter = DataStoreInnerIter<VecStoreT, LabelType>;
    using ValueType = StoreType;

```

[↑ Back to docs](data_store_cppm_docs.md)

### `Vec`

```

template <typename VecStoreT, typename LabelType, bool OwnMem>
class DataStoreInner;
```

[↑ Back to docs](data_store_cppm_docs.md)

### `VecMeta`

```
public:
    using VecMeta = typename VecStoreT::template Meta<true>;
    using Inner = DataStoreInner<VecStoreT, LabelType, true>;
```

[↑ Back to docs](data_store_cppm_docs.md)

### `VecStoreInner`

```
    using VecStoreMeta = typename VecStoreT::template Meta<OwnMem>;
    using VecStoreInner = typename VecStoreT::template Inner<OwnMem>;

```

[↑ Back to docs](data_store_cppm_docs.md)

### `VecStoreMeta`

```
    using QueryVecType = typename VecStoreT::QueryVecType;
    using VecStoreMeta = typename VecStoreT::template Meta<OwnMem>;

```

[↑ Back to docs](data_store_cppm_docs.md)

### `VecStoreT`

```

template <typename VecStoreT, typename LabelType, bool OwnMem>
class DataStoreInner;
```

[↑ Back to docs](data_store_cppm_docs.md)

### `Version`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](data_store_cppm_docs.md)

### `VertexListSize`

```

    std::pair<VertexType *, VertexListSize *> GetNeighborsMut(VertexType vertex_i, i32 layer_i) {
        auto [inner, idx] = GetInner(vertex_i);
```

[↑ Back to docs](data_store_cppm_docs.md)

### `VertexType`

```
    // Graph store
    std::pair<i32, VertexType> GetEnterPoint() const { return graph_store_meta_.GetEnterPoint(); }

```

[↑ Back to docs](data_store_cppm_docs.md)

### `value`

```
        bool normalize = false;
        if constexpr (Base::template has_compress_type<VecStoreT>::value) {
            normalize = std::is_same_v<Vec...
```

[↑ Back to docs](data_store_cppm_docs.md)

### `variable`

```
#pragma clang diagnostic push
#pragma clang diagnostic ignored "-Wunused-variable"

```

[↑ Back to docs](data_store_cppm_docs.md)

### `vec`

```
import :local_file_handle;
import :vec_store_type;
import :graph_store;
```

[↑ Back to docs](data_store_cppm_docs.md)

### `vec_i`

```
            if (chunk_num > 0) {
                std::vector<std::pair<VecStoreInner *, size_t>> vec_inners;
                for (size_t i = 0; i < ch...
```

[↑ Back to docs](data_store_cppm_docs.md)

### `vec_inners`

```
            if (chunk_num > 0) {
                std::vector<std::pair<VecStoreInner *, size_t>> vec_inners;
                for (size_t i = 0; i < ch...
```

[↑ Back to docs](data_store_cppm_docs.md)

### `vec_meta`

```

    DataStoreInnerIter(const VecMeta *vec_meta, const Inner *inner, size_t max_vec_num)
        : vec_meta_(vec_meta), inner_(inner), max_vec_num_(ma...
```

[↑ Back to docs](data_store_cppm_docs.md)

### `vec_meta_`

```
    DataStoreInnerIter(const VecMeta *vec_meta, const Inner *inner, size_t max_vec_num)
        : vec_meta_(vec_meta), inner_(inner), max_vec_num_(max...
```

[↑ Back to docs](data_store_cppm_docs.md)

### `vec_opt`

```
        auto &inner = inner_iter_.value();
        auto vec_opt = inner.Next();
        if (!vec_opt.has_value()) {
```

[↑ Back to docs](data_store_cppm_docs.md)

### `vec_store_inner`

```
                    size_t chunk_size = (i < chunk_num - 1) ? chunk_size_ : last_chunk_size;
                    vec_inners.emplace_back(inners_[i].ve...
```

[↑ Back to docs](data_store_cppm_docs.md)

### `vec_store_inner_`

```
    void Save(LocalFileHandle &file_handle, size_t cur_vec_num, const VecStoreMeta &vec_store_meta, const GraphStoreMeta &graph_store_meta) const {
  ...
```

[↑ Back to docs](data_store_cppm_docs.md)

### `vec_store_inners`

```
                          size_t last_chunk_size) {
        std::vector<const typename VecStoreInner::Base *> vec_store_inners;
        std::vector<co...
```

[↑ Back to docs](data_store_cppm_docs.md)

### `vec_store_meta`

```
    DataStoreBase() = default;
    DataStoreBase(VecStoreMeta &&vec_store_meta, GraphStoreMeta &&graph_store_meta)
        : vec_store_meta_(std::move...
```

[↑ Back to docs](data_store_cppm_docs.md)

### `vec_store_meta_`

```
    DataStoreBase(VecStoreMeta &&vec_store_meta, GraphStoreMeta &&graph_store_meta)
        : vec_store_meta_(std::move(vec_store_meta)), graph_store_...
```

[↑ Back to docs](data_store_cppm_docs.md)

### `vec_store_type`

```
import :local_file_handle;
import :vec_store_type;
import :graph_store;
```

[↑ Back to docs](data_store_cppm_docs.md)

### `vector`

```

    void SetGraph(GraphStoreMeta &&graph_meta, std::vector<GraphStoreInner<OwnMem>> &&graph_inners) {
        this->graph_store_meta_ = std::move(gra...
```

[↑ Back to docs](data_store_cppm_docs.md)

### `vertex_i`

```

    std::pair<VertexType *, VertexListSize *> GetNeighborsMut(VertexType vertex_i, i32 layer_i) {
        auto [inner, idx] = GetInner(vertex_i);
```

[↑ Back to docs](data_store_cppm_docs.md)

### `vertex_i_offset`

```
public:
    void Check(size_t chunk_size, const GraphStoreMeta &meta, VertexType vertex_i_offset, size_t cur_vec_num, i32 &max_l) const {
        grap...
```

[↑ Back to docs](data_store_cppm_docs.md)

### `vertex_mutex_`

```
        this->labels_ = std::make_unique<LabelType[]>(chunk_size);
        vertex_mutex_ = std::make_unique<std::shared_mutex[]>(chunk_size);
    }
```

[↑ Back to docs](data_store_cppm_docs.md)

### `void`

```
public:
    template <typename T, typename = void>
    struct has_compress_type : std::false_type {};
```

[↑ Back to docs](data_store_cppm_docs.md)

### `void_t`

```
    template <typename T>
    struct has_compress_type<T, std::void_t<typename T::CompressType>> : std::true_type {};

```

[↑ Back to docs](data_store_cppm_docs.md)


## W

### `WARRANTIES`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](data_store_cppm_docs.md)

### `WITHOUT`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](data_store_cppm_docs.md)

### `Wunused`

```
#pragma clang diagnostic push
#pragma clang diagnostic ignored "-Wunused-variable"

```

[↑ Back to docs](data_store_cppm_docs.md)

### `while`

```
        size_t chunk_size = 1;
        while (chunk_size < cur_vec_num) {
            chunk_size <<= 1;
```

[↑ Back to docs](data_store_cppm_docs.md)

### `with`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](data_store_cppm_docs.md)

### `writing`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](data_store_cppm_docs.md)

### `www`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](data_store_cppm_docs.md)


## Y

### `You`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](data_store_cppm_docs.md)

### `you`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](data_store_cppm_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
