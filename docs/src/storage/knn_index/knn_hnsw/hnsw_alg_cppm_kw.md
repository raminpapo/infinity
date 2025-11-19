# Keywords Index: hnsw_alg.cppm

**Source:** `src/storage/knn_index/knn_hnsw/hnsw_alg.cppm`
**Total Keywords:** 403

---


## A

### `ANY`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](hnsw_alg_cppm_docs.md)

### `AddResult`

```
                    if (filter(this->GetLabel(add_v))) {
                        result_handler.AddResult(0, add_dist, add_v);
                    }
```

[↑ Back to docs](hnsw_alg_cppm_docs.md)

### `AddVec`

```
        if (config.optimize_) {
            return data_store_.OptAddVec(std::move(iter));
        }
```

[↑ Back to docs](hnsw_alg_cppm_docs.md)

### `AddVertex`

```

        data_store_.AddVertex(vertex_i, q_layer);

```

[↑ Back to docs](hnsw_alg_cppm_docs.md)

### `All`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](hnsw_alg_cppm_docs.md)

### `Apache`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](hnsw_alg_cppm_docs.md)

### `Append`

```
    void Save(LocalFileHandle &file_handle) const {
        file_handle.Append(&M_, sizeof(M_));
        file_handle.Append(&ef_construction_, sizeof(...
```

[↑ Back to docs](hnsw_alg_cppm_docs.md)

### `acquired`

```

    // the function does not need mutex because the lock of `result_p` is already acquired
    void SelectNeighborsHeuristic(std::vector<PDV> candida...
```

[↑ Back to docs](hnsw_alg_cppm_docs.md)

### `add`

```
        result_handler.Begin();
        auto add_result = [&](DistanceType add_dist, VertexType add_v) {
            if constexpr (ColumnLogicalType =...
```

[↑ Back to docs](hnsw_alg_cppm_docs.md)

### `add_dist`

```
        result_handler.Begin();
        auto add_result = [&](DistanceType add_dist, VertexType add_v) {
            if constexpr (ColumnLogicalType =...
```

[↑ Back to docs](hnsw_alg_cppm_docs.md)

### `add_result`

```
        result_handler.Begin();
        auto add_result = [&](DistanceType add_dist, VertexType add_v) {
            if constexpr (ColumnLogicalType =...
```

[↑ Back to docs](hnsw_alg_cppm_docs.md)

### `add_v`

```
        result_handler.Begin();
        auto add_result = [&](DistanceType add_dist, VertexType add_v) {
            if constexpr (ColumnLogicalType =...
```

[↑ Back to docs](hnsw_alg_cppm_docs.md)

### `added`

```
        data_store_.PrefetchVec(enter_point);
        // enter_point will not be added to result_handler, the distance is not used
        {
```

[↑ Back to docs](hnsw_alg_cppm_docs.md)

### `agreed`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](hnsw_alg_cppm_docs.md)

### `alpha`

```
        }
        distance_.SetLSGParam(lsg_builder_->alpha(), lsg_builder_->avg());
    }
```

[↑ Back to docs](hnsw_alg_cppm_docs.md)

### `already`

```

    // the function does not need mutex because the lock of `result_p` is already acquired
    void SelectNeighborsHeuristic(std::vector<PDV> candida...
```

[↑ Back to docs](hnsw_alg_cppm_docs.md)

### `and`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](hnsw_alg_cppm_docs.md)

### `apache`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](hnsw_alg_cppm_docs.md)

### `applicable`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](hnsw_alg_cppm_docs.md)

### `auto`

```
        std::uniform_real_distribution<double> distribution(0.0, 1.0);
        auto r1 = distribution(generator);
        double r = -std::log(r1) * m...
```

[↑ Back to docs](hnsw_alg_cppm_docs.md)

### `avg`

```
        }
        distance_.SetLSGParam(lsg_builder_->alpha(), lsg_builder_->avg());
    }
```

[↑ Back to docs](hnsw_alg_cppm_docs.md)


## B

### `BASIS`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](hnsw_alg_cppm_docs.md)

### `Begin`

```
        ResultHandler result_handler(1, result_n, d_ptr.get(), i_ptr.get());
        result_handler.Begin();
        auto add_result = [&](DistanceTyp...
```

[↑ Back to docs](hnsw_alg_cppm_docs.md)

### `Build`

```
public:
    void InitLSGBuilder(const IndexHnsw *index_hnsw, std::shared_ptr<ColumnDef> column_def) {
        if (!LSG) {
```

[↑ Back to docs](hnsw_alg_cppm_docs.md)

### `back`

```
                std::pop_heap(candidates.begin(), candidates.end(), CMPReverse());
                const auto &[c_dist, c_idx] = candidates.back();
  ...
```

[↑ Back to docs](hnsw_alg_cppm_docs.md)

### `because`

```

    // the function does not need mutex because the lock of `result_p` is already acquired
    void SelectNeighborsHeuristic(std::vector<PDV> candida...
```

[↑ Back to docs](hnsw_alg_cppm_docs.md)

### `begin`

```
        if (candidates.size() < M) {
            std::sort(candidates.begin(), candidates.end(), CMPReverse());
            for (const auto &[_, idx] ...
```

[↑ Back to docs](hnsw_alg_cppm_docs.md)

### `bool`

```

export template <typename VecStoreType, typename LabelType, bool OwnMem>
class KnnHnswBase {
```

[↑ Back to docs](hnsw_alg_cppm_docs.md)

### `break`

```
            if (result_handler.GetSize(0) == result_n && -minus_c_dist > result_handler.GetDistance0(0)) {
                break;
            }
```

[↑ Back to docs](hnsw_alg_cppm_docs.md)

### `buffer`

```
    static std::unique_ptr<This> LoadFromPtr(LocalFileHandle &file_handle, size_t size) {
        auto buffer = std::make_unique<char[]>(size);
      ...
```

[↑ Back to docs](hnsw_alg_cppm_docs.md)


## C

### `CMP`

```
    using PDV = std::pair<DistanceType, VertexType>;
    using CMP = CompareByFirst<DistanceType, VertexType>;
    using CMPReverse = CompareByFirstRe...
```

[↑ Back to docs](hnsw_alg_cppm_docs.md)

### `CMPReverse`

```
    using CMP = CompareByFirst<DistanceType, VertexType>;
    using CMPReverse = CompareByFirstReverse<DistanceType, VertexType>;
    using DistHeap =...
```

[↑ Back to docs](hnsw_alg_cppm_docs.md)

### `CONDITIONS`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](hnsw_alg_cppm_docs.md)

### `CONST`

```
        os << std::endl << "---------------------------------------------" << std::endl;
        os << "[CONST] M: " << M_ << ", ef_construction: " <<...
```

[↑ Back to docs](hnsw_alg_cppm_docs.md)

### `Check`

```
public:
    void Check() const { data_store_.Check(); }

```

[↑ Back to docs](hnsw_alg_cppm_docs.md)

### `ColumnDef`

```
public:
    void InitLSGBuilder(const IndexHnsw *index_hnsw, std::shared_ptr<ColumnDef> column_def) {
        if (!LSG) {
```

[↑ Back to docs](hnsw_alg_cppm_docs.md)

### `ColumnLogicalType`

```

    template <LogicalType ColumnLogicalType>
    using SearchLayerReturnParam3T = std::conditional_t<ColumnLogicalType == LogicalType::kEmbedding, Ve...
```

[↑ Back to docs](hnsw_alg_cppm_docs.md)

### `CompareByFirst`

```
    using PDV = std::pair<DistanceType, VertexType>;
    using CMP = CompareByFirst<DistanceType, VertexType>;
    using CMPReverse = CompareByFirstRe...
```

[↑ Back to docs](hnsw_alg_cppm_docs.md)

### `CompareByFirstReverse`

```
    using CMP = CompareByFirst<DistanceType, VertexType>;
    using CMPReverse = CompareByFirstReverse<DistanceType, VertexType>;
    using DistHeap =...
```

[↑ Back to docs](hnsw_alg_cppm_docs.md)

### `CompareMax`

```
        using ResultHandler = std::conditional_t<ColumnLogicalType == LogicalType::kEmbedding,
                                                 HeapRe...
```

[↑ Back to docs](hnsw_alg_cppm_docs.md)

### `CompressLVQVecStoreType`

```
    using Distance = typename VecStoreType::Distance;
    using CompressLVQVecStoreType = decltype(VecStoreType::template ToLVQ<i8>());
    using Comp...
```

[↑ Back to docs](hnsw_alg_cppm_docs.md)

### `CompressRabitqVecStoreType`

```
    using CompressLVQVecStoreType = decltype(VecStoreType::template ToLVQ<i8>());
    using CompressRabitqVecStoreType = decltype(VecStoreType::ToRabi...
```

[↑ Back to docs](hnsw_alg_cppm_docs.md)

### `CompressToLVQ`

```

    std::unique_ptr<KnnHnsw<CompressLVQVecStoreType, LabelType>> CompressToLVQ() && {
        if constexpr (std::is_same_v<VecStoreType, CompressLVQV...
```

[↑ Back to docs](hnsw_alg_cppm_docs.md)

### `CompressToRabitq`

```

    std::unique_ptr<KnnHnsw<CompressRabitqVecStoreType, LabelType>> CompressToRabitq() && {
        if constexpr (std::is_same_v<VecStoreType, Compre...
```

[↑ Back to docs](hnsw_alg_cppm_docs.md)

### `CompressedDistance`

```
        } else {
            using CompressedDistance = typename CompressLVQVecStoreType::Distance;
            CompressedDistance distance = std::mov...
```

[↑ Back to docs](hnsw_alg_cppm_docs.md)

### `ConnectNeighbors`

```

    void ConnectNeighbors(VertexType vertex_i, const VertexType *q_neighbors_p, VertexListSize q_neighbor_size, i32 layer_idx) {
        for (int i =...
```

[↑ Back to docs](hnsw_alg_cppm_docs.md)

### `Copyright`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](hnsw_alg_cppm_docs.md)

### `c_data`

```
                const auto &[c_dist, c_idx] = candidates.back();
                QueryType c_data = data_store_.GetVecToQuery(c_idx);
                ...
```

[↑ Back to docs](hnsw_alg_cppm_docs.md)

### `c_dist`

```
        while (!candidate.empty()) {
            const auto [minus_c_dist, c_idx] = candidate.top();
            candidate.pop();
```

[↑ Back to docs](hnsw_alg_cppm_docs.md)

### `c_idx`

```
        while (!candidate.empty()) {
            const auto [minus_c_dist, c_idx] = candidate.top();
            candidate.pop();
```

[↑ Back to docs](hnsw_alg_cppm_docs.md)

### `candidate`

```
        };
        DistHeap candidate;

```

[↑ Back to docs](hnsw_alg_cppm_docs.md)

### `candidates`

```
    // the function does not need mutex because the lock of `result_p` is already acquired
    void SelectNeighborsHeuristic(std::vector<PDV> candidat...
```

[↑ Back to docs](hnsw_alg_cppm_docs.md)

### `case`

```
        switch (option.column_logical_type_) {
            case LogicalType::kEmbedding: {
                auto [result_n, d_ptr, v_ptr] = KnnSearchIn...
```

[↑ Back to docs](hnsw_alg_cppm_docs.md)

### `char`

```
    static std::unique_ptr<This> LoadFromPtr(LocalFileHandle &file_handle, size_t size) {
        auto buffer = std::make_unique<char[]>(size);
      ...
```

[↑ Back to docs](hnsw_alg_cppm_docs.md)

### `check`

```
        auto cur_dist = distance_(query, cur_p, data_store_, query_i);
        bool check = true;
        while (check) {
```

[↑ Back to docs](hnsw_alg_cppm_docs.md)

### `chunk_size`

```
public:
    static std::unique_ptr<This> Make(size_t chunk_size, size_t max_chunk_n, size_t dim, size_t M, size_t ef_construction) {
        auto [Mma...
```

[↑ Back to docs](hnsw_alg_cppm_docs.md)

### `class`

```
export template <typename VecStoreType, typename LabelType, bool OwnMem>
class KnnHnswBase {
public:
```

[↑ Back to docs](hnsw_alg_cppm_docs.md)

### `column`

```
import serialize;
import column_def;

```

[↑ Back to docs](hnsw_alg_cppm_docs.md)

### `column_def`

```
import serialize;
import column_def;

```

[↑ Back to docs](hnsw_alg_cppm_docs.md)

### `column_logical_type_`

```
    size_t ef_ = 0;
    LogicalType column_logical_type_ = LogicalType::kEmbedding;
};
```

[↑ Back to docs](hnsw_alg_cppm_docs.md)

### `compliance`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](hnsw_alg_cppm_docs.md)

### `compressed_datastore`

```
            CompressedDistance distance = std::move(this->distance_).ToLVQDistance(this->data_store_.dim());
            auto compressed_datastore = s...
```

[↑ Back to docs](hnsw_alg_cppm_docs.md)

### `conditional_t`

```
    template <LogicalType ColumnLogicalType>
    using SearchLayerReturnParam3T = std::conditional_t<ColumnLogicalType == LogicalType::kEmbedding, Ver...
```

[↑ Back to docs](hnsw_alg_cppm_docs.md)

### `config`

```
    template <DataIteratorConcept<QueryVecType, LabelType> Iterator>
    std::pair<size_t, size_t> InsertVecs(Iterator &&iter, const HnswInsertConfig ...
```

[↑ Back to docs](hnsw_alg_cppm_docs.md)

### `confusing`

```
// Fixme: some variable has implicit type conversion.
// Fixme: some variable has confusing name.
// Fixme: has no test for different `DataType`.
```

[↑ Back to docs](hnsw_alg_cppm_docs.md)

### `const`

```

    constexpr static bool LSG = IsLSGDistance<Distance>;

```

[↑ Back to docs](hnsw_alg_cppm_docs.md)

### `constexpr`

```

    constexpr static bool LSG = IsLSGDistance<Distance>;

```

[↑ Back to docs](hnsw_alg_cppm_docs.md)

### `continue`

```
                if (n_idx >= (VertexType)cur_vec_num || visited[n_idx]) {
                    continue;
                }
```

[↑ Back to docs](hnsw_alg_cppm_docs.md)

### `convenience`

```

    // function for test, add sort for convenience
    template <FilterConcept<LabelType> Filter = std::nullopt_t, bool WithLock = true>
```

[↑ Back to docs](hnsw_alg_cppm_docs.md)

### `conversion`

```

// Fixme: some variable has implicit type conversion.
// Fixme: some variable has confusing name.
```

[↑ Back to docs](hnsw_alg_cppm_docs.md)

### `copy`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](hnsw_alg_cppm_docs.md)

### `cr_dist`

```
                    VertexType r_idx = result_p[i];
                    auto cr_dist = distance_(c_data, r_idx, data_store_, c_idx);
                 ...
```

[↑ Back to docs](hnsw_alg_cppm_docs.md)

### `cur_dist`

```
        VertexType cur_p = enter_point;
        auto cur_dist = distance_(query, cur_p, data_store_, query_i);
        bool check = true;
```

[↑ Back to docs](hnsw_alg_cppm_docs.md)

### `cur_layer`

```
        }
        for (i32 cur_layer = max_layer; cur_layer > 0; --cur_layer) {
            ep = SearchLayerNearest<WithLock>(ep, query, kInvalidVerte...
```

[↑ Back to docs](hnsw_alg_cppm_docs.md)

### `cur_p`

```
    VertexType SearchLayerNearest(VertexType enter_point, const QueryType &query, VertexType query_i, i32 layer_idx) const {
        VertexType cur_p ...
```

[↑ Back to docs](hnsw_alg_cppm_docs.md)

### `cur_vec_num`

```

        size_t cur_vec_num = data_store_.cur_vec_num();
        std::vector<bool> visited(cur_vec_num, false);
```

[↑ Back to docs](hnsw_alg_cppm_docs.md)


## D

### `DEFAULT_PREFETCH_SIZE`

```
public:
    KnnHnswBase() : M_(0), ef_construction_(0), mult_(0), prefetch_step_(DEFAULT_PREFETCH_SIZE) {}
    KnnHnswBase(This &&other)
```

[↑ Back to docs](hnsw_alg_cppm_docs.md)

### `DataIteratorConcept`

```
public:
    template <DataIteratorConcept<QueryVecType, LabelType> Iterator>
    std::pair<size_t, size_t> InsertVecs(Iterator &&iter, const HnswInser...
```

[↑ Back to docs](hnsw_alg_cppm_docs.md)

### `DataStore`

```
    using QueryType = typename VecStoreType::QueryType;
    using DataStore = DataStore<VecStoreType, LabelType, OwnMem>;
    using Distance = typenam...
```

[↑ Back to docs](hnsw_alg_cppm_docs.md)

### `DataType`

```
// Fixme: some variable has confusing name.
// Fixme: has no test for different `DataType`.

```

[↑ Back to docs](hnsw_alg_cppm_docs.md)

### `DistHeap`

```
    using CMPReverse = CompareByFirstReverse<DistanceType, VertexType>;
    using DistHeap = std::priority_queue<PDV, std::vector<PDV>, CMP>;

```

[↑ Back to docs](hnsw_alg_cppm_docs.md)

### `Distance`

```
    using DataStore = DataStore<VecStoreType, LabelType, OwnMem>;
    using Distance = typename VecStoreType::Distance;
    using DistanceType = typen...
```

[↑ Back to docs](hnsw_alg_cppm_docs.md)

### `DistanceType`

```
    using Distance = typename VecStoreType::Distance;
    using DistanceType = typename Distance::DistanceType;

```

[↑ Back to docs](hnsw_alg_cppm_docs.md)

### `Dump`

```

    void Dump(std::ostream &os) const {
        os << std::endl << "---------------------------------------------" << std::endl;
```

[↑ Back to docs](hnsw_alg_cppm_docs.md)

### `d_ptr`

```
        static_assert(ColumnLogicalType == LogicalType::kEmbedding || ColumnLogicalType == LogicalType::kMultiVector);
        auto d_ptr = std::make_...
```

[↑ Back to docs](hnsw_alg_cppm_docs.md)

### `data_store`

```
import :hnsw_common;
import :data_store;
import :dist_func_lsg_wrapper;
```

[↑ Back to docs](hnsw_alg_cppm_docs.md)

### `data_store_`

```
        : M_(std::exchange(other.M_, 0)), ef_construction_(std::exchange(other.ef_construction_, 0)), mult_(std::exchange(other.mult_, 0.0)),
        ...
```

[↑ Back to docs](hnsw_alg_cppm_docs.md)

### `debug`

```

    // //---------------------------------------------- Following is the tmp debug function. ----------------------------------------------
public:
```

[↑ Back to docs](hnsw_alg_cppm_docs.md)

### `decltype`

```
    using Distance = typename VecStoreType::Distance;
    using CompressLVQVecStoreType = decltype(VecStoreType::template ToLVQ<i8>());
    using Comp...
```

[↑ Back to docs](hnsw_alg_cppm_docs.md)

### `default`

```
import :plain_vec_store;
import :default_values;
import :utility;
```

[↑ Back to docs](hnsw_alg_cppm_docs.md)

### `default_values`

```
import :plain_vec_store;
import :default_values;
import :utility;
```

[↑ Back to docs](hnsw_alg_cppm_docs.md)

### `diff`

```
// Fixme: some variable has confusing name.
// Fixme: has no test for different `DataType`.

```

[↑ Back to docs](hnsw_alg_cppm_docs.md)

### `different`

```
// Fixme: some variable has confusing name.
// Fixme: has no test for different `DataType`.

```

[↑ Back to docs](hnsw_alg_cppm_docs.md)

### `dim`

```
public:
    static std::unique_ptr<This> Make(size_t chunk_size, size_t max_chunk_n, size_t dim, size_t M, size_t ef_construction) {
        auto [Mma...
```

[↑ Back to docs](hnsw_alg_cppm_docs.md)

### `dist`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](hnsw_alg_cppm_docs.md)

### `dist_func_lsg_wrapper`

```
import :data_store;
import :dist_func_lsg_wrapper;
import :plain_vec_store;
```

[↑ Back to docs](hnsw_alg_cppm_docs.md)

### `distance`

```
        : M_(std::exchange(other.M_, 0)), ef_construction_(std::exchange(other.ef_construction_, 0)), mult_(std::exchange(other.mult_, 0.0)),
        ...
```

[↑ Back to docs](hnsw_alg_cppm_docs.md)

### `distance_`

```
        : M_(std::exchange(other.M_, 0)), ef_construction_(std::exchange(other.ef_construction_, 0)), mult_(std::exchange(other.mult_, 0.0)),
        ...
```

[↑ Back to docs](hnsw_alg_cppm_docs.md)

### `distributed`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](hnsw_alg_cppm_docs.md)

### `distribution`

```
        static thread_local std::mt19937 generator;
        std::uniform_real_distribution<double> distribution(0.0, 1.0);
        auto r1 = distribut...
```

[↑ Back to docs](hnsw_alg_cppm_docs.md)

### `does`

```

    // the function does not need mutex because the lock of `result_p` is already acquired
    void SelectNeighborsHeuristic(std::vector<PDV> candida...
```

[↑ Back to docs](hnsw_alg_cppm_docs.md)

### `double`

```
        static thread_local std::mt19937 generator;
        std::uniform_real_distribution<double> distribution(0.0, 1.0);
        auto r1 = distribut...
```

[↑ Back to docs](hnsw_alg_cppm_docs.md)


## E

### `EndWithoutSort`

```
        }
        result_handler.EndWithoutSort();
        return {result_handler.GetSize(0), std::move(d_ptr), std::move(i_ptr)};
```

[↑ Back to docs](hnsw_alg_cppm_docs.md)

### `ef_`

```
export struct KnnSearchOption {
    size_t ef_ = 0;
    LogicalType column_logical_type_ = LogicalType::kEmbedding;
```

[↑ Back to docs](hnsw_alg_cppm_docs.md)

### `ef_construction`

```
public:
    KnnHnswBase() : M_(0), ef_construction_(0), mult_(0), prefetch_step_(DEFAULT_PREFETCH_SIZE) {}
    KnnHnswBase(This &&other)
```

[↑ Back to docs](hnsw_alg_cppm_docs.md)

### `ef_construction_`

```
public:
    KnnHnswBase() : M_(0), ef_construction_(0), mult_(0), prefetch_step_(DEFAULT_PREFETCH_SIZE) {}
    KnnHnswBase(This &&other)
```

[↑ Back to docs](hnsw_alg_cppm_docs.md)

### `either`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](hnsw_alg_cppm_docs.md)

### `else`

```
                    }
                } else {
                    result_handler.AddResult(0, add_dist, add_v);
```

[↑ Back to docs](hnsw_alg_cppm_docs.md)

### `embedding`

```

// Todo: make more embedding type.
// Todo: make module partition.
```

[↑ Back to docs](hnsw_alg_cppm_docs.md)

### `emplace`

```
            auto dist = distance_(query, enter_point, data_store_, query_i);
            candidate.emplace(-dist, enter_point);
            add_result...
```

[↑ Back to docs](hnsw_alg_cppm_docs.md)

### `emplace_back`

```
            candidates.reserve(n_neighbor_size + 1);
            candidates.emplace_back(n_dist, vertex_i);
            for (int j = 0; j < n_neighbor...
```

[↑ Back to docs](hnsw_alg_cppm_docs.md)

### `empty`

```

        while (!candidate.empty()) {
            const auto [minus_c_dist, c_idx] = candidate.top();
```

[↑ Back to docs](hnsw_alg_cppm_docs.md)

### `end`

```
    void Save(LocalFileHandle &file_handle) const {
        file_handle.Append(&M_, sizeof(M_));
        file_handle.Append(&ef_construction_, sizeof(...
```

[↑ Back to docs](hnsw_alg_cppm_docs.md)

### `end_i`

```
    std::pair<size_t, size_t> InsertVecs(Iterator &&iter, const HnswInsertConfig &config = kDefaultHnswInsertConfig) {
        auto [start_i, end_i] =...
```

[↑ Back to docs](hnsw_alg_cppm_docs.md)

### `endl`

```
    void Dump(std::ostream &os) const {
        os << std::endl << "---------------------------------------------" << std::endl;
        os << "[CONST...
```

[↑ Back to docs](hnsw_alg_cppm_docs.md)

### `enter_point`

```
    std::tuple<size_t, std::unique_ptr<DistanceType[]>, std::unique_ptr<SearchLayerReturnParam3T<ColumnLogicalType>[]>>
    SearchLayer(VertexType ent...
```

[↑ Back to docs](hnsw_alg_cppm_docs.md)

### `except`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](hnsw_alg_cppm_docs.md)

### `exchange`

```
    KnnHnswBase(This &&other)
        : M_(std::exchange(other.M_, 0)), ef_construction_(std::exchange(other.ef_construction_, 0)), mult_(std::exchang...
```

[↑ Back to docs](hnsw_alg_cppm_docs.md)

### `exist`

```
        if (!lsg_builder_.has_value()) {
            UnrecoverableError("lsg_builder_ not exist, maybe not Init!");
        }
```

[↑ Back to docs](hnsw_alg_cppm_docs.md)

### `export`

```

export module infinity_core:hnsw_alg;

```

[↑ Back to docs](hnsw_alg_cppm_docs.md)

### `express`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](hnsw_alg_cppm_docs.md)


## F

### `Filter`

```
    template <bool WithLock,
              FilterConcept<LabelType> Filter = std::nullopt_t,
              LogicalType ColumnLogicalType = LogicalType...
```

[↑ Back to docs](hnsw_alg_cppm_docs.md)

### `FilterConcept`

```
    template <bool WithLock,
              FilterConcept<LabelType> Filter = std::nullopt_t,
              LogicalType ColumnLogicalType = LogicalType...
```

[↑ Back to docs](hnsw_alg_cppm_docs.md)

### `Fixme`

```

// Fixme: some variable has implicit type conversion.
// Fixme: some variable has confusing name.
```

[↑ Back to docs](hnsw_alg_cppm_docs.md)

### `Following`

```

    // //---------------------------------------------- Following is the tmp debug function. ----------------------------------------------
public:
```

[↑ Back to docs](hnsw_alg_cppm_docs.md)

### `failed`

```
        if (size_t diff = ptr - buffer.get(); diff != size) {
            UnrecoverableError("LoadFromPtr failed");
        }
```

[↑ Back to docs](hnsw_alg_cppm_docs.md)

### `false`

```
            } else {
                static_assert(false, "Unsupported column logical type");
            }
```

[↑ Back to docs](hnsw_alg_cppm_docs.md)

### `file`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](hnsw_alg_cppm_docs.md)

### `file_handle`

```

import :local_file_handle;
import :infinity_exception;
```

[↑ Back to docs](hnsw_alg_cppm_docs.md)

### `filter`

```
    std::tuple<size_t, std::unique_ptr<DistanceType[]>, std::unique_ptr<SearchLayerReturnParam3T<ColumnLogicalType>[]>>
    SearchLayer(VertexType ent...
```

[↑ Back to docs](hnsw_alg_cppm_docs.md)

### `first`

```
        }
        std::sort(result.begin(), result.end(), [](const auto &a, const auto &b) { return a.first < b.first; });
        return result;
```

[↑ Back to docs](hnsw_alg_cppm_docs.md)

### `fmt`

```
            }
            UnrecoverableError(fmt::format("Unsupported result_n : {}, which is larger than u32::max()", result_n));
            return ...
```

[↑ Back to docs](hnsw_alg_cppm_docs.md)

### `for`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](hnsw_alg_cppm_docs.md)

### `format`

```
            }
            UnrecoverableError(fmt::format("Unsupported result_n : {}, which is larger than u32::max()", result_n));
            return ...
```

[↑ Back to docs](hnsw_alg_cppm_docs.md)

### `function`

```

    // the function does not need mutex because the lock of `result_p` is already acquired
    void SelectNeighborsHeuristic(std::vector<PDV> candida...
```

[↑ Back to docs](hnsw_alg_cppm_docs.md)


## G

### `GenerateRandomLayer`

```
    // >= 0
    i32 GenerateRandomLayer() {
        static thread_local std::mt19937 generator;
```

[↑ Back to docs](hnsw_alg_cppm_docs.md)

### `GetDistance0`

```
            candidate.pop();
            if (result_handler.GetSize(0) == result_n && -minus_c_dist > result_handler.GetDistance0(0)) {
              ...
```

[↑ Back to docs](hnsw_alg_cppm_docs.md)

### `GetEnterPoint`

```
        QueryType query = data_store_.MakeQuery(q);
        auto [max_layer, ep] = data_store_.GetEnterPoint();
        if (ep == -1) {
```

[↑ Back to docs](hnsw_alg_cppm_docs.md)

### `GetLabel`

```

    LabelType GetLabel(VertexType vertex_i) const { return data_store_.GetLabel(vertex_i); }

```

[↑ Back to docs](hnsw_alg_cppm_docs.md)

### `GetMmax`

```

    static std::pair<size_t, size_t> GetMmax(size_t M) { return {2 * M, M}; }

```

[↑ Back to docs](hnsw_alg_cppm_docs.md)

### `GetNeighbors`

```

            const auto [neighbors_p, neighbor_size] = data_store_.GetNeighbors(c_idx, layer_idx);
            i32 prefetch_start = 0;
```

[↑ Back to docs](hnsw_alg_cppm_docs.md)

### `GetNeighborsMut`

```

            auto [n_neighbors_p, n_neighbor_size_p] = data_store_.GetNeighborsMut(n_idx, layer_idx);
            VertexListSize n_neighbor_size = *n_...
```

[↑ Back to docs](hnsw_alg_cppm_docs.md)

### `GetSize`

```

    size_t GetSizeInBytes() const { return sizeof(M_) + sizeof(ef_construction_) + data_store_.GetSizeInBytes(); }

```

[↑ Back to docs](hnsw_alg_cppm_docs.md)

### `GetSizeInBytes`

```

    size_t GetSizeInBytes() const { return sizeof(M_) + sizeof(ef_construction_) + data_store_.GetSizeInBytes(); }

```

[↑ Back to docs](hnsw_alg_cppm_docs.md)

### `GetVecNum`

```

    size_t GetVecNum() const { return data_store_.cur_vec_num(); }

```

[↑ Back to docs](hnsw_alg_cppm_docs.md)

### `GetVecSizeInBytes`

```
          data_store_(std::move(other.data_store_)), distance_(std::move(other.distance_)),
          prefetch_step_(L1_CACHE_SIZE / data_store_.vec_s...
```

[↑ Back to docs](hnsw_alg_cppm_docs.md)

### `GetVecToQuery`

```
                const auto &[c_dist, c_idx] = candidates.back();
                QueryType c_data = data_store_.GetVecToQuery(c_idx);
                ...
```

[↑ Back to docs](hnsw_alg_cppm_docs.md)

### `generator`

```
    i32 GenerateRandomLayer() {
        static thread_local std::mt19937 generator;
        std::uniform_real_distribution<double> distribution(0.0, 1...
```

[↑ Back to docs](hnsw_alg_cppm_docs.md)

### `get`

```
                                                 MultiVectorResultHandler<DistanceType, LabelType, MultiVectorInnerTopnIndexType>>;
        ResultHand...
```

[↑ Back to docs](hnsw_alg_cppm_docs.md)

### `governing`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](hnsw_alg_cppm_docs.md)


## H

### `HeapResultHandler`

```
        using ResultHandler = std::conditional_t<ColumnLogicalType == LogicalType::kEmbedding,
                                                 HeapRe...
```

[↑ Back to docs](hnsw_alg_cppm_docs.md)

### `HnswInsertConfig`

```
    template <DataIteratorConcept<QueryVecType, LabelType> Iterator>
    std::pair<size_t, size_t> InsertVecs(Iterator &&iter, const HnswInsertConfig ...
```

[↑ Back to docs](hnsw_alg_cppm_docs.md)

### `HnswLSGBuilder`

```
        }
        lsg_builder_ = HnswLSGBuilder<DataType, DistanceType>(index_hnsw, column_def);
    }
```

[↑ Back to docs](hnsw_alg_cppm_docs.md)

### `has`

```

// Fixme: some variable has implicit type conversion.
// Fixme: some variable has confusing name.
```

[↑ Back to docs](hnsw_alg_cppm_docs.md)

### `has_value`

```
        }
        if (!lsg_builder_.has_value()) {
            UnrecoverableError("lsg_builder_ not exist, maybe not Init!");
```

[↑ Back to docs](hnsw_alg_cppm_docs.md)

### `hnsw_alg`

```

export module infinity_core:hnsw_alg;

```

[↑ Back to docs](hnsw_alg_cppm_docs.md)

### `hnsw_common`

```
import :multivector_result_handler;
import :hnsw_common;
import :data_store;
```

[↑ Back to docs](hnsw_alg_cppm_docs.md)

### `hnsw_lsg_builder`

```
import :utility;
import :hnsw_lsg_builder;
import :index_hnsw;
```

[↑ Back to docs](hnsw_alg_cppm_docs.md)

### `https`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](hnsw_alg_cppm_docs.md)


## I

### `Inc`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](hnsw_alg_cppm_docs.md)

### `IndexHnsw`

```
public:
    void InitLSGBuilder(const IndexHnsw *index_hnsw, std::shared_ptr<ColumnDef> column_def) {
        if (!LSG) {
```

[↑ Back to docs](hnsw_alg_cppm_docs.md)

### `InfiniFlow`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](hnsw_alg_cppm_docs.md)

### `Init`

```
public:
    void InitLSGBuilder(const IndexHnsw *index_hnsw, std::shared_ptr<ColumnDef> column_def) {
        if (!LSG) {
```

[↑ Back to docs](hnsw_alg_cppm_docs.md)

### `InitLSGBuilder`

```
public:
    void InitLSGBuilder(const IndexHnsw *index_hnsw, std::shared_ptr<ColumnDef> column_def) {
        if (!LSG) {
```

[↑ Back to docs](hnsw_alg_cppm_docs.md)

### `InsertLSAvg`

```
    template <typename Iter>
    void InsertLSAvg(Iter iter, size_t row_count) {
        if (!LSG) {
```

[↑ Back to docs](hnsw_alg_cppm_docs.md)

### `InsertSampleVec`

```
        if (!LSG) {
            UnrecoverableError("InsertSampleVecs when LSG not use!");
        }
```

[↑ Back to docs](hnsw_alg_cppm_docs.md)

### `InsertSampleVecs`

```
        if (!LSG) {
            UnrecoverableError("InsertSampleVecs when LSG not use!");
        }
```

[↑ Back to docs](hnsw_alg_cppm_docs.md)

### `InsertVecs`

```
    template <DataIteratorConcept<QueryVecType, LabelType> Iterator>
    std::pair<size_t, size_t> InsertVecs(Iterator &&iter, const HnswInsertConfig ...
```

[↑ Back to docs](hnsw_alg_cppm_docs.md)

### `IsLSGDistance`

```

    constexpr static bool LSG = IsLSGDistance<Distance>;

```

[↑ Back to docs](hnsw_alg_cppm_docs.md)

### `Iter`

```

    template <typename Iter>
    size_t InsertSampleVecs(Iter iter, size_t sample_num = std::numeric_limits<size_t>::max()) {
```

[↑ Back to docs](hnsw_alg_cppm_docs.md)

### `Iterator`

```
public:
    template <DataIteratorConcept<QueryVecType, LabelType> Iterator>
    std::pair<size_t, size_t> InsertVecs(Iterator &&iter, const HnswInser...
```

[↑ Back to docs](hnsw_alg_cppm_docs.md)

### `i32`

```
    // >= 0
    i32 GenerateRandomLayer() {
        static thread_local std::mt19937 generator;
```

[↑ Back to docs](hnsw_alg_cppm_docs.md)

### `i_ptr`

```
        auto d_ptr = std::make_unique_for_overwrite<DistanceType[]>(result_n);
        auto i_ptr = std::make_unique_for_overwrite<SearchLayerReturnPa...
```

[↑ Back to docs](hnsw_alg_cppm_docs.md)

### `idx`

```

    // return the nearest `ef_construction_` neighbors of `query` in layer `layer_idx`
    template <bool WithLock,
```

[↑ Back to docs](hnsw_alg_cppm_docs.md)

### `implicit`

```

// Fixme: some variable has implicit type conversion.
// Fixme: some variable has confusing name.
```

[↑ Back to docs](hnsw_alg_cppm_docs.md)

### `implied`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](hnsw_alg_cppm_docs.md)

### `import`

```

import :local_file_handle;
import :infinity_exception;
```

[↑ Back to docs](hnsw_alg_cppm_docs.md)

### `index_hnsw`

```
import :hnsw_lsg_builder;
import :index_hnsw;

```

[↑ Back to docs](hnsw_alg_cppm_docs.md)

### `infinity`

```

export module infinity_core:hnsw_alg;

```

[↑ Back to docs](hnsw_alg_cppm_docs.md)

### `infinity_core`

```

export module infinity_core:hnsw_alg;

```

[↑ Back to docs](hnsw_alg_cppm_docs.md)

### `infinity_exception`

```
import :local_file_handle;
import :infinity_exception;
import :knn_result_handler;
```

[↑ Back to docs](hnsw_alg_cppm_docs.md)

### `int`

```
    std::tuple<size_t, std::unique_ptr<DistanceType[]>, std::unique_ptr<SearchLayerReturnParam3T<ColumnLogicalType>[]>>
    SearchLayer(VertexType ent...
```

[↑ Back to docs](hnsw_alg_cppm_docs.md)

### `is_same_v`

```
            if constexpr (ColumnLogicalType == LogicalType::kEmbedding) {
                if constexpr (!std::is_same_v<Filter, std::nullopt_t>) {
   ...
```

[↑ Back to docs](hnsw_alg_cppm_docs.md)

### `iter`

```
    template <typename Iter>
    size_t InsertSampleVecs(Iter iter, size_t sample_num = std::numeric_limits<size_t>::max()) {
        if (!LSG) {
```

[↑ Back to docs](hnsw_alg_cppm_docs.md)


## K

### `KIND`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](hnsw_alg_cppm_docs.md)

### `KnnHnsw`

```
export template <typename VecStoreType, typename LabelType, bool OwnMem>
class KnnHnswBase {
public:
```

[↑ Back to docs](hnsw_alg_cppm_docs.md)

### `KnnHnswBase`

```
export template <typename VecStoreType, typename LabelType, bool OwnMem>
class KnnHnswBase {
public:
```

[↑ Back to docs](hnsw_alg_cppm_docs.md)

### `KnnSearch`

```

export struct KnnSearchOption {
    size_t ef_ = 0;
```

[↑ Back to docs](hnsw_alg_cppm_docs.md)

### `KnnSearchInner`

```
    std::tuple<size_t, std::unique_ptr<DistanceType[]>, std::unique_ptr<SearchLayerReturnParam3T<ColumnLogicalType>[]>>
    KnnSearchInner(const Query...
```

[↑ Back to docs](hnsw_alg_cppm_docs.md)

### `KnnSearchOption`

```

export struct KnnSearchOption {
    size_t ef_ = 0;
```

[↑ Back to docs](hnsw_alg_cppm_docs.md)

### `KnnSearchSorted`

```
    std::vector<std::pair<DistanceType, LabelType>>
    KnnSearchSorted(const QueryVecType &q, size_t k, const Filter &filter, const KnnSearchOption &...
```

[↑ Back to docs](hnsw_alg_cppm_docs.md)

### `knn_result_handler`

```
import :infinity_exception;
import :knn_result_handler;
import :multivector_result_handler;
```

[↑ Back to docs](hnsw_alg_cppm_docs.md)


## L

### `L1_CACHE_SIZE`

```
          data_store_(std::move(other.data_store_)), distance_(std::move(other.distance_)),
          prefetch_step_(L1_CACHE_SIZE / data_store_.vec_s...
```

[↑ Back to docs](hnsw_alg_cppm_docs.md)

### `LICENSE`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](hnsw_alg_cppm_docs.md)

### `LSG`

```

    constexpr static bool LSG = IsLSGDistance<Distance>;

```

[↑ Back to docs](hnsw_alg_cppm_docs.md)

### `LabelType`

```

export template <typename VecStoreType, typename LabelType, bool OwnMem>
class KnnHnswBase {
```

[↑ Back to docs](hnsw_alg_cppm_docs.md)

### `License`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](hnsw_alg_cppm_docs.md)

### `Licensed`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](hnsw_alg_cppm_docs.md)

### `Load`

```

    static std::unique_ptr<This> Load(LocalFileHandle &file_handle) {
        size_t M;
```

[↑ Back to docs](hnsw_alg_cppm_docs.md)

### `LoadFromPtr`

```

    static std::unique_ptr<This> LoadFromPtr(LocalFileHandle &file_handle, size_t size) {
        auto buffer = std::make_unique<char[]>(size);
```

[↑ Back to docs](hnsw_alg_cppm_docs.md)

### `LocalFileHandle`

```

    void Save(LocalFileHandle &file_handle) const {
        file_handle.Append(&M_, sizeof(M_));
```

[↑ Back to docs](hnsw_alg_cppm_docs.md)

### `LogicalType`

```
    size_t ef_ = 0;
    LogicalType column_logical_type_ = LogicalType::kEmbedding;
};
```

[↑ Back to docs](hnsw_alg_cppm_docs.md)

### `LogicalType2Str`

```
            default: {
                UnrecoverableError(fmt::format("Unsupported column logical type: {}", LogicalType2Str(option.column_logical_typ...
```

[↑ Back to docs](hnsw_alg_cppm_docs.md)

### `labels`

```
                auto [result_n, d_ptr, v_ptr] = KnnSearchInner<WithLock, Filter>(q, k, filter, option);
                auto labels = std::make_unique...
```

[↑ Back to docs](hnsw_alg_cppm_docs.md)

### `language`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](hnsw_alg_cppm_docs.md)

### `larger`

```
            }
            UnrecoverableError(fmt::format("Unsupported result_n : {}, which is larger than u32::max()", result_n));
            return ...
```

[↑ Back to docs](hnsw_alg_cppm_docs.md)

### `law`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](hnsw_alg_cppm_docs.md)

### `layer`

```

    // return the nearest `ef_construction_` neighbors of `query` in layer `layer_idx`
    template <bool WithLock,
```

[↑ Back to docs](hnsw_alg_cppm_docs.md)

### `layer_idx`

```

    // return the nearest `ef_construction_` neighbors of `query` in layer `layer_idx`
    template <bool WithLock,
```

[↑ Back to docs](hnsw_alg_cppm_docs.md)

### `licenses`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](hnsw_alg_cppm_docs.md)

### `limitations`

```
// See the License for the specific language governing permissions and
// limitations under the License.

```

[↑ Back to docs](hnsw_alg_cppm_docs.md)

### `local_file_handle`

```

import :local_file_handle;
import :infinity_exception;
```

[↑ Back to docs](hnsw_alg_cppm_docs.md)

### `lock`

```

            std::shared_lock<std::shared_mutex> lock;
            if constexpr (WithLock && OwnMem) {
```

[↑ Back to docs](hnsw_alg_cppm_docs.md)

### `log`

```

import logical_type;
import serialize;
```

[↑ Back to docs](hnsw_alg_cppm_docs.md)

### `logical`

```

import logical_type;
import serialize;
```

[↑ Back to docs](hnsw_alg_cppm_docs.md)

### `logical_type`

```

import logical_type;
import serialize;
```

[↑ Back to docs](hnsw_alg_cppm_docs.md)

### `lsg_builder_`

```
        }
        lsg_builder_ = HnswLSGBuilder<DataType, DistanceType>(index_hnsw, column_def);
    }
```

[↑ Back to docs](hnsw_alg_cppm_docs.md)


## M

### `Make`

```
        }
        QueryType query = data_store_.MakeQuery(q);
        auto [max_layer, ep] = data_store_.GetEnterPoint();
```

[↑ Back to docs](hnsw_alg_cppm_docs.md)

### `MakeQuery`

```
        }
        QueryType query = data_store_.MakeQuery(q);
        auto [max_layer, ep] = data_store_.GetEnterPoint();
```

[↑ Back to docs](hnsw_alg_cppm_docs.md)

### `Mmax`

```

    static std::pair<size_t, size_t> GetMmax(size_t M) { return {2 * M, M}; }

```

[↑ Back to docs](hnsw_alg_cppm_docs.md)

### `Mmax0`

```
            VertexListSize n_neighbor_size = *n_neighbor_size_p;
            size_t Mmax = layer_idx == 0 ? data_store_.Mmax0() : data_store_.Mmax();
...
```

[↑ Back to docs](hnsw_alg_cppm_docs.md)

### `MultiVectorInnerTopnIndexType`

```
              LogicalType ColumnLogicalType = LogicalType::kEmbedding,
              typename MultiVectorInnerTopnIndexType = void>
    std::tuple<siz...
```

[↑ Back to docs](hnsw_alg_cppm_docs.md)

### `MultiVectorResultHandler`

```
                                                 HeapResultHandler<CompareMax<DistanceType, VertexType>>,
                                            ...
```

[↑ Back to docs](hnsw_alg_cppm_docs.md)

### `make`

```

// Todo: make more embedding type.
// Todo: make module partition.
```

[↑ Back to docs](hnsw_alg_cppm_docs.md)

### `make_heap`

```
        } else {
            std::make_heap(candidates.begin(), candidates.end(), CMPReverse());
            while (!candidates.empty() && size_t(resu...
```

[↑ Back to docs](hnsw_alg_cppm_docs.md)

### `make_unique`

```
        static_assert(ColumnLogicalType == LogicalType::kEmbedding || ColumnLogicalType == LogicalType::kMultiVector);
        auto d_ptr = std::make_...
```

[↑ Back to docs](hnsw_alg_cppm_docs.md)

### `make_unique_for_overwrite`

```
        static_assert(ColumnLogicalType == LogicalType::kEmbedding || ColumnLogicalType == LogicalType::kMultiVector);
        auto d_ptr = std::make_...
```

[↑ Back to docs](hnsw_alg_cppm_docs.md)

### `max`

```

    static std::pair<size_t, size_t> GetMmax(size_t M) { return {2 * M, M}; }

```

[↑ Back to docs](hnsw_alg_cppm_docs.md)

### `max_chunk_n`

```
public:
    static std::unique_ptr<This> Make(size_t chunk_size, size_t max_chunk_n, size_t dim, size_t M, size_t ef_construction) {
        auto [Mma...
```

[↑ Back to docs](hnsw_alg_cppm_docs.md)

### `max_layer`

```
        QueryType query = data_store_.MakeQuery(q);
        auto [max_layer, ep] = data_store_.GetEnterPoint();
        if (ep == -1) {
```

[↑ Back to docs](hnsw_alg_cppm_docs.md)

### `may`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](hnsw_alg_cppm_docs.md)

### `maybe`

```
        if (!lsg_builder_.has_value()) {
            UnrecoverableError("lsg_builder_ not exist, maybe not Init!");
        }
```

[↑ Back to docs](hnsw_alg_cppm_docs.md)

### `mem_usage`

```

    size_t mem_usage() const { return data_store_.mem_usage(); }

```

[↑ Back to docs](hnsw_alg_cppm_docs.md)

### `memory`

```

            SelectNeighborsHeuristic(std::move(candidates), Mmax, n_neighbors_p, n_neighbor_size_p); // write in memory
        }
```

[↑ Back to docs](hnsw_alg_cppm_docs.md)

### `min`

```
        while (!candidate.empty()) {
            const auto [minus_c_dist, c_idx] = candidate.top();
            candidate.pop();
```

[↑ Back to docs](hnsw_alg_cppm_docs.md)

### `minus_c_dist`

```
        while (!candidate.empty()) {
            const auto [minus_c_dist, c_idx] = candidate.top();
            candidate.pop();
```

[↑ Back to docs](hnsw_alg_cppm_docs.md)

### `module`

```

export module infinity_core:hnsw_alg;

```

[↑ Back to docs](hnsw_alg_cppm_docs.md)

### `more`

```

// Todo: make more embedding type.
// Todo: make module partition.
```

[↑ Back to docs](hnsw_alg_cppm_docs.md)

### `move`

```
        : M_(std::exchange(other.M_, 0)), ef_construction_(std::exchange(other.ef_construction_, 0)), mult_(std::exchange(other.mult_, 0.0)),
        ...
```

[↑ Back to docs](hnsw_alg_cppm_docs.md)

### `mt19937`

```
    i32 GenerateRandomLayer() {
        static thread_local std::mt19937 generator;
        std::uniform_real_distribution<double> distribution(0.0, 1...
```

[↑ Back to docs](hnsw_alg_cppm_docs.md)

### `mult`

```
import :knn_result_handler;
import :multivector_result_handler;
import :hnsw_common;
```

[↑ Back to docs](hnsw_alg_cppm_docs.md)

### `mult_`

```
public:
    KnnHnswBase() : M_(0), ef_construction_(0), mult_(0), prefetch_step_(DEFAULT_PREFETCH_SIZE) {}
    KnnHnswBase(This &&other)
```

[↑ Back to docs](hnsw_alg_cppm_docs.md)

### `multivector_result_handler`

```
import :knn_result_handler;
import :multivector_result_handler;
import :hnsw_common;
```

[↑ Back to docs](hnsw_alg_cppm_docs.md)

### `mutex`

```

            std::shared_lock<std::shared_mutex> lock;
            if constexpr (WithLock && OwnMem) {
```

[↑ Back to docs](hnsw_alg_cppm_docs.md)


## N

### `n_data`

```
            }
            QueryType n_data = data_store_.GetVecToQuery(n_idx);
            auto n_dist = distance_(n_data, vertex_i, data_store_, n_id...
```

[↑ Back to docs](hnsw_alg_cppm_docs.md)

### `n_dist`

```
                VertexType n_idx = neighbors_p[i];
                auto n_dist = distance_(query, n_idx, data_store_, query_i);
                if (n_...
```

[↑ Back to docs](hnsw_alg_cppm_docs.md)

### `n_idx`

```
                }
                VertexType n_idx = neighbors_p[i];
                if (n_idx >= (VertexType)cur_vec_num || visited[n_idx]) {
```

[↑ Back to docs](hnsw_alg_cppm_docs.md)

### `n_neighbor_size`

```

            auto [n_neighbors_p, n_neighbor_size_p] = data_store_.GetNeighborsMut(n_idx, layer_idx);
            VertexListSize n_neighbor_size = *n_...
```

[↑ Back to docs](hnsw_alg_cppm_docs.md)

### `n_neighbor_size_p`

```

            auto [n_neighbors_p, n_neighbor_size_p] = data_store_.GetNeighborsMut(n_idx, layer_idx);
            VertexListSize n_neighbor_size = *n_...
```

[↑ Back to docs](hnsw_alg_cppm_docs.md)

### `n_neighbors_p`

```

            auto [n_neighbors_p, n_neighbor_size_p] = data_store_.GetNeighborsMut(n_idx, layer_idx);
            VertexListSize n_neighbor_size = *n_...
```

[↑ Back to docs](hnsw_alg_cppm_docs.md)

### `name`

```
// Fixme: some variable has implicit type conversion.
// Fixme: some variable has confusing name.
// Fixme: has no test for different `DataType`.
```

[↑ Back to docs](hnsw_alg_cppm_docs.md)

### `namespace`

```

namespace infinity {

```

[↑ Back to docs](hnsw_alg_cppm_docs.md)

### `nearest`

```

    // return the nearest `ef_construction_` neighbors of `query` in layer `layer_idx`
    template <bool WithLock,
```

[↑ Back to docs](hnsw_alg_cppm_docs.md)

### `need`

```

    // the function does not need mutex because the lock of `result_p` is already acquired
    void SelectNeighborsHeuristic(std::vector<PDV> candida...
```

[↑ Back to docs](hnsw_alg_cppm_docs.md)

### `neighbor_size`

```

            const auto [neighbors_p, neighbor_size] = data_store_.GetNeighbors(c_idx, layer_idx);
            i32 prefetch_start = 0;
```

[↑ Back to docs](hnsw_alg_cppm_docs.md)

### `neighbors`

```

    // return the nearest `ef_construction_` neighbors of `query` in layer `layer_idx`
    template <bool WithLock,
```

[↑ Back to docs](hnsw_alg_cppm_docs.md)

### `neighbors_p`

```

            const auto [neighbors_p, neighbor_size] = data_store_.GetNeighbors(c_idx, layer_idx);
            i32 prefetch_start = 0;
```

[↑ Back to docs](hnsw_alg_cppm_docs.md)

### `not`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](hnsw_alg_cppm_docs.md)

### `nullopt`

```
    template <bool WithLock,
              FilterConcept<LabelType> Filter = std::nullopt_t,
              LogicalType ColumnLogicalType = LogicalType...
```

[↑ Back to docs](hnsw_alg_cppm_docs.md)

### `nullopt_t`

```
    template <bool WithLock,
              FilterConcept<LabelType> Filter = std::nullopt_t,
              LogicalType ColumnLogicalType = LogicalType...
```

[↑ Back to docs](hnsw_alg_cppm_docs.md)

### `nullptr`

```
        if (ep == -1) {
            return {0, nullptr, nullptr};
        }
```

[↑ Back to docs](hnsw_alg_cppm_docs.md)

### `numeric_limits`

```
        } else if constexpr (ColumnLogicalType == LogicalType::kMultiVector) {
            if (result_n <= std::numeric_limits<u8>::max()) {
         ...
```

[↑ Back to docs](hnsw_alg_cppm_docs.md)


## O

### `OptAddVec`

```
        if (config.optimize_) {
            return data_store_.OptAddVec(std::move(iter));
        }
```

[↑ Back to docs](hnsw_alg_cppm_docs.md)

### `Optimize`

```

    void Optimize() { data_store_.Optimize(); }

```

[↑ Back to docs](hnsw_alg_cppm_docs.md)

### `OwnMem`

```

export template <typename VecStoreType, typename LabelType, bool OwnMem>
class KnnHnswBase {
```

[↑ Back to docs](hnsw_alg_cppm_docs.md)

### `obtain`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](hnsw_alg_cppm_docs.md)

### `operator`

```
          prefetch_step_(L1_CACHE_SIZE / data_store_.vec_store_meta().GetVecSizeInBytes()) {}
    This &operator=(This &&other) {
        if (this != ...
```

[↑ Back to docs](hnsw_alg_cppm_docs.md)

### `optimize_`

```
    std::pair<VertexType, VertexType> StoreData(Iterator &&iter, const HnswInsertConfig &config = kDefaultHnswInsertConfig) {
        if (config.optim...
```

[↑ Back to docs](hnsw_alg_cppm_docs.md)

### `option`

```
    std::tuple<size_t, std::unique_ptr<DistanceType[]>, std::unique_ptr<SearchLayerReturnParam3T<ColumnLogicalType>[]>>
    KnnSearchInner(const Query...
```

[↑ Back to docs](hnsw_alg_cppm_docs.md)

### `optional`

```

    std::optional<HnswLSGBuilder<DataType, DistanceType>> lsg_builder_{};

```

[↑ Back to docs](hnsw_alg_cppm_docs.md)

### `org`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](hnsw_alg_cppm_docs.md)

### `ostream`

```

    void Dump(std::ostream &os) const {
        os << std::endl << "---------------------------------------------" << std::endl;
```

[↑ Back to docs](hnsw_alg_cppm_docs.md)

### `other`

```
    KnnHnswBase() : M_(0), ef_construction_(0), mult_(0), prefetch_step_(DEFAULT_PREFETCH_SIZE) {}
    KnnHnswBase(This &&other)
        : M_(std::exc...
```

[↑ Back to docs](hnsw_alg_cppm_docs.md)


## P

### `PDV`

```

    using PDV = std::pair<DistanceType, VertexType>;
    using CMP = CompareByFirst<DistanceType, VertexType>;
```

[↑ Back to docs](hnsw_alg_cppm_docs.md)

### `PrefetchVec`

```

        data_store_.PrefetchVec(enter_point);
        // enter_point will not be added to result_handler, the distance is not used
```

[↑ Back to docs](hnsw_alg_cppm_docs.md)

### `pair`

```

    using PDV = std::pair<DistanceType, VertexType>;
    using CMP = CompareByFirst<DistanceType, VertexType>;
```

[↑ Back to docs](hnsw_alg_cppm_docs.md)

### `partition`

```
// Todo: make more embedding type.
// Todo: make module partition.

```

[↑ Back to docs](hnsw_alg_cppm_docs.md)

### `permissions`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](hnsw_alg_cppm_docs.md)

### `plain_vec_store`

```
import :dist_func_lsg_wrapper;
import :plain_vec_store;
import :default_values;
```

[↑ Back to docs](hnsw_alg_cppm_docs.md)

### `pop`

```
            const auto [minus_c_dist, c_idx] = candidate.top();
            candidate.pop();
            if (result_handler.GetSize(0) == result_n && ...
```

[↑ Back to docs](hnsw_alg_cppm_docs.md)

### `pop_back`

```
                }
                candidates.pop_back();
            }
```

[↑ Back to docs](hnsw_alg_cppm_docs.md)

### `pop_heap`

```
            while (!candidates.empty() && size_t(result_size) < M) {
                std::pop_heap(candidates.begin(), candidates.end(), CMPReverse())...
```

[↑ Back to docs](hnsw_alg_cppm_docs.md)

### `prefetch_start`

```
            const auto [neighbors_p, neighbor_size] = data_store_.GetNeighbors(c_idx, layer_idx);
            i32 prefetch_start = 0;
            for ...
```

[↑ Back to docs](hnsw_alg_cppm_docs.md)

### `prefetch_step_`

```
public:
    KnnHnswBase() : M_(0), ef_construction_(0), mult_(0), prefetch_step_(DEFAULT_PREFETCH_SIZE) {}
    KnnHnswBase(This &&other)
```

[↑ Back to docs](hnsw_alg_cppm_docs.md)

### `priority_queue`

```
    using CMPReverse = CompareByFirstReverse<DistanceType, VertexType>;
    using DistHeap = std::priority_queue<PDV, std::vector<PDV>, CMP>;

```

[↑ Back to docs](hnsw_alg_cppm_docs.md)

### `protected`

```

protected:
    // >= 0
```

[↑ Back to docs](hnsw_alg_cppm_docs.md)

### `ptr`

```
              typename MultiVectorInnerTopnIndexType = void>
    std::tuple<size_t, std::unique_ptr<DistanceType[]>, std::unique_ptr<SearchLayerReturn...
```

[↑ Back to docs](hnsw_alg_cppm_docs.md)

### `ptr_end`

```
    static std::unique_ptr<This> LoadFromPtr(const char *&ptr, size_t size) {
        const char *ptr_end = ptr + size;
        size_t M = ReadBufAdv<...
```

[↑ Back to docs](hnsw_alg_cppm_docs.md)

### `public`

```
class KnnHnswBase {
public:
    using This = KnnHnswBase<VecStoreType, LabelType, OwnMem>;
```

[↑ Back to docs](hnsw_alg_cppm_docs.md)


## Q

### `QueryType`

```
    using QueryVecType = typename VecStoreType::QueryVecType;
    using QueryType = typename VecStoreType::QueryType;
    using DataStore = DataStore<...
```

[↑ Back to docs](hnsw_alg_cppm_docs.md)

### `QueryVecType`

```
    using DataType = typename VecStoreType::DataType;
    using QueryVecType = typename VecStoreType::QueryVecType;
    using QueryType = typename Vec...
```

[↑ Back to docs](hnsw_alg_cppm_docs.md)

### `q_layer`

```

        i32 q_layer = GenerateRandomLayer();
        auto [max_layer, ep] = data_store_.TryUpdateEnterPoint(q_layer, vertex_i);
```

[↑ Back to docs](hnsw_alg_cppm_docs.md)

### `q_neighbor_size`

```

    void ConnectNeighbors(VertexType vertex_i, const VertexType *q_neighbors_p, VertexListSize q_neighbor_size, i32 layer_idx) {
        for (int i =...
```

[↑ Back to docs](hnsw_alg_cppm_docs.md)

### `q_neighbor_size_p`

```

            const auto [q_neighbors_p, q_neighbor_size_p] = data_store_.GetNeighborsMut(vertex_i, cur_layer);
            SelectNeighborsHeuristic(st...
```

[↑ Back to docs](hnsw_alg_cppm_docs.md)

### `q_neighbors_p`

```

    void ConnectNeighbors(VertexType vertex_i, const VertexType *q_neighbors_p, VertexListSize q_neighbor_size, i32 layer_idx) {
        for (int i =...
```

[↑ Back to docs](hnsw_alg_cppm_docs.md)

### `query`

```

    // return the nearest `ef_construction_` neighbors of `query` in layer `layer_idx`
    template <bool WithLock,
```

[↑ Back to docs](hnsw_alg_cppm_docs.md)

### `query_i`

```
    std::tuple<size_t, std::unique_ptr<DistanceType[]>, std::unique_ptr<SearchLayerReturnParam3T<ColumnLogicalType>[]>>
    SearchLayer(VertexType ent...
```

[↑ Back to docs](hnsw_alg_cppm_docs.md)


## R

### `Read`

```
        size_t M;
        file_handle.Read(&M, sizeof(M));
        size_t ef_construction;
```

[↑ Back to docs](hnsw_alg_cppm_docs.md)

### `ReadBufAdv`

```
        const char *ptr = buffer.get();
        size_t M = ReadBufAdv<size_t>(ptr);
        size_t ef_construction = ReadBufAdv<size_t>(ptr);
```

[↑ Back to docs](hnsw_alg_cppm_docs.md)

### `ResultHandler`

```
        auto i_ptr = std::make_unique_for_overwrite<SearchLayerReturnParam3T<ColumnLogicalType>[]>(result_n);
        using ResultHandler = std::condi...
```

[↑ Back to docs](hnsw_alg_cppm_docs.md)

### `r_idx`

```

    // return the nearest `ef_construction_` neighbors of `query` in layer `layer_idx`
    template <bool WithLock,
```

[↑ Back to docs](hnsw_alg_cppm_docs.md)

### `required`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](hnsw_alg_cppm_docs.md)

### `reserve`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](hnsw_alg_cppm_docs.md)

### `reserved`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](hnsw_alg_cppm_docs.md)

### `result`

```
import :infinity_exception;
import :knn_result_handler;
import :multivector_result_handler;
```

[↑ Back to docs](hnsw_alg_cppm_docs.md)

### `result_handler`

```
import :infinity_exception;
import :knn_result_handler;
import :multivector_result_handler;
```

[↑ Back to docs](hnsw_alg_cppm_docs.md)

### `result_n`

```
    std::tuple<size_t, std::unique_ptr<DistanceType[]>, std::unique_ptr<SearchLayerReturnParam3T<ColumnLogicalType>[]>>
    SearchLayer(VertexType ent...
```

[↑ Back to docs](hnsw_alg_cppm_docs.md)

### `result_p`

```

    // the function does not need mutex because the lock of `result_p` is already acquired
    void SelectNeighborsHeuristic(std::vector<PDV> candida...
```

[↑ Back to docs](hnsw_alg_cppm_docs.md)

### `result_size`

```
    // the function does not need mutex because the lock of `result_p` is already acquired
    void SelectNeighborsHeuristic(std::vector<PDV> candidat...
```

[↑ Back to docs](hnsw_alg_cppm_docs.md)

### `result_size_p`

```
    // the function does not need mutex because the lock of `result_p` is already acquired
    void SelectNeighborsHeuristic(std::vector<PDV> candidat...
```

[↑ Back to docs](hnsw_alg_cppm_docs.md)

### `return`

```

    static std::pair<size_t, size_t> GetMmax(size_t M) { return {2 * M, M}; }

```

[↑ Back to docs](hnsw_alg_cppm_docs.md)

### `reverse`

```
            }
            std::reverse(result_p, result_p + result_size);
        }
```

[↑ Back to docs](hnsw_alg_cppm_docs.md)

### `rights`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](hnsw_alg_cppm_docs.md)

### `row_count`

```
    template <typename Iter>
    void InsertLSAvg(Iter iter, size_t row_count) {
        if (!LSG) {
```

[↑ Back to docs](hnsw_alg_cppm_docs.md)


## S

### `Save`

```

    void Save(LocalFileHandle &file_handle) const {
        file_handle.Append(&M_, sizeof(M_));
```

[↑ Back to docs](hnsw_alg_cppm_docs.md)

### `SaveToPtr`

```

    void SaveToPtr(LocalFileHandle &file_handle) const {
        file_handle.Append(&M_, sizeof(M_));
```

[↑ Back to docs](hnsw_alg_cppm_docs.md)

### `SearchLayer`

```
    template <LogicalType ColumnLogicalType>
    using SearchLayerReturnParam3T = std::conditional_t<ColumnLogicalType == LogicalType::kEmbedding, Ver...
```

[↑ Back to docs](hnsw_alg_cppm_docs.md)

### `SearchLayerHelper`

```
    template <bool WithLock, FilterConcept<LabelType> Filter, LogicalType ColumnLogicalType>
    auto SearchLayerHelper(VertexType enter_point, const ...
```

[↑ Back to docs](hnsw_alg_cppm_docs.md)

### `SearchLayerNearest`

```
    template <bool WithLock>
    VertexType SearchLayerNearest(VertexType enter_point, const QueryType &query, VertexType query_i, i32 layer_idx) cons...
```

[↑ Back to docs](hnsw_alg_cppm_docs.md)

### `SearchLayerReturnParam3T`

```
    template <LogicalType ColumnLogicalType>
    using SearchLayerReturnParam3T = std::conditional_t<ColumnLogicalType == LogicalType::kEmbedding, Ver...
```

[↑ Back to docs](hnsw_alg_cppm_docs.md)

### `See`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](hnsw_alg_cppm_docs.md)

### `SelectNeighborsHeuristic`

```
    // the function does not need mutex because the lock of `result_p` is already acquired
    void SelectNeighborsHeuristic(std::vector<PDV> candidat...
```

[↑ Back to docs](hnsw_alg_cppm_docs.md)

### `SetLSGParam`

```

    void SetLSGParam() {
        if (!LSG) {
```

[↑ Back to docs](hnsw_alg_cppm_docs.md)

### `SharedLock`

```
            if constexpr (WithLock && OwnMem) {
                lock = data_store_.SharedLock(c_idx);
            }
```

[↑ Back to docs](hnsw_alg_cppm_docs.md)

### `StoreData`

```
    std::pair<size_t, size_t> InsertVecs(Iterator &&iter, const HnswInsertConfig &config = kDefaultHnswInsertConfig) {
        auto [start_i, end_i] =...
```

[↑ Back to docs](hnsw_alg_cppm_docs.md)

### `sample_num`

```
    template <typename Iter>
    size_t InsertSampleVecs(Iter iter, size_t sample_num = std::numeric_limits<size_t>::max()) {
        if (!LSG) {
```

[↑ Back to docs](hnsw_alg_cppm_docs.md)

### `search_result`

```
            auto [result_n, d_ptr, v_ptr] = SearchLayer<true>(ep, query, vertex_i, cur_layer, ef_construction_, std::nullopt);
            auto search...
```

[↑ Back to docs](hnsw_alg_cppm_docs.md)

### `serialize`

```
import logical_type;
import serialize;
import column_def;
```

[↑ Back to docs](hnsw_alg_cppm_docs.md)

### `shared_lock`

```

            std::shared_lock<std::shared_mutex> lock;
            if constexpr (WithLock && OwnMem) {
```

[↑ Back to docs](hnsw_alg_cppm_docs.md)

### `shared_mutex`

```

            std::shared_lock<std::shared_mutex> lock;
            if constexpr (WithLock && OwnMem) {
```

[↑ Back to docs](hnsw_alg_cppm_docs.md)

### `shared_ptr`

```
public:
    void InitLSGBuilder(const IndexHnsw *index_hnsw, std::shared_ptr<ColumnDef> column_def) {
        if (!LSG) {
```

[↑ Back to docs](hnsw_alg_cppm_docs.md)

### `size`

```
export struct KnnSearchOption {
    size_t ef_ = 0;
    LogicalType column_logical_type_ = LogicalType::kEmbedding;
```

[↑ Back to docs](hnsw_alg_cppm_docs.md)

### `size_t`

```
export struct KnnSearchOption {
    size_t ef_ = 0;
    LogicalType column_logical_type_ = LogicalType::kEmbedding;
```

[↑ Back to docs](hnsw_alg_cppm_docs.md)

### `sizeof`

```

    size_t GetSizeInBytes() const { return sizeof(M_) + sizeof(ef_construction_) + data_store_.GetSizeInBytes(); }

```

[↑ Back to docs](hnsw_alg_cppm_docs.md)

### `software`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](hnsw_alg_cppm_docs.md)

### `some`

```

// Fixme: some variable has implicit type conversion.
// Fixme: some variable has confusing name.
```

[↑ Back to docs](hnsw_alg_cppm_docs.md)

### `sort`

```
        if (candidates.size() < M) {
            std::sort(candidates.begin(), candidates.end(), CMPReverse());
            for (const auto &[_, idx] ...
```

[↑ Back to docs](hnsw_alg_cppm_docs.md)

### `specific`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](hnsw_alg_cppm_docs.md)

### `start_i`

```
    std::pair<size_t, size_t> InsertVecs(Iterator &&iter, const HnswInsertConfig &config = kDefaultHnswInsertConfig) {
        auto [start_i, end_i] =...
```

[↑ Back to docs](hnsw_alg_cppm_docs.md)

### `static`

```

    constexpr static bool LSG = IsLSGDistance<Distance>;

```

[↑ Back to docs](hnsw_alg_cppm_docs.md)

### `static_assert`

```
    SearchLayer(VertexType enter_point, const QueryType &query, VertexType query_i, i32 layer_idx, size_t result_n, const Filter &filter) const {
    ...
```

[↑ Back to docs](hnsw_alg_cppm_docs.md)

### `static_cast`

```
        double r = -std::log(r1) * mult_;
        return static_cast<i32>(r);
    }
```

[↑ Back to docs](hnsw_alg_cppm_docs.md)

### `std`

```

import std;
import third_party;
```

[↑ Back to docs](hnsw_alg_cppm_docs.md)

### `struct`

```

export struct KnnSearchOption {
    size_t ef_ = 0;
```

[↑ Back to docs](hnsw_alg_cppm_docs.md)

### `switch`

```
    KnnSearch(const QueryVecType &q, size_t k, const Filter &filter, const KnnSearchOption &option = {}) const {
        switch (option.column_logical...
```

[↑ Back to docs](hnsw_alg_cppm_docs.md)


## T

### `This`

```
public:
    using This = KnnHnswBase<VecStoreType, LabelType, OwnMem>;
    using DataType = typename VecStoreType::DataType;
```

[↑ Back to docs](hnsw_alg_cppm_docs.md)

### `ToLVQ`

```
    using Distance = typename VecStoreType::Distance;
    using CompressLVQVecStoreType = decltype(VecStoreType::template ToLVQ<i8>());
    using Comp...
```

[↑ Back to docs](hnsw_alg_cppm_docs.md)

### `ToLVQDistance`

```
            using CompressedDistance = typename CompressLVQVecStoreType::Distance;
            CompressedDistance distance = std::move(this->distance_...
```

[↑ Back to docs](hnsw_alg_cppm_docs.md)

### `ToRabitq`

```
    using CompressLVQVecStoreType = decltype(VecStoreType::template ToLVQ<i8>());
    using CompressRabitqVecStoreType = decltype(VecStoreType::ToRabi...
```

[↑ Back to docs](hnsw_alg_cppm_docs.md)

### `ToRabitqDistance`

```
            using CompressedDistance = typename CompressRabitqVecStoreType::Distance;
            CompressedDistance distance = std::move(this->distan...
```

[↑ Back to docs](hnsw_alg_cppm_docs.md)

### `Todo`

```

// Todo: make more embedding type.
// Todo: make module partition.
```

[↑ Back to docs](hnsw_alg_cppm_docs.md)

### `TryUpdateEnterPoint`

```
        i32 q_layer = GenerateRandomLayer();
        auto [max_layer, ep] = data_store_.TryUpdateEnterPoint(q_layer, vertex_i);

```

[↑ Back to docs](hnsw_alg_cppm_docs.md)

### `template`

```

export template <typename VecStoreType, typename LabelType, bool OwnMem>
class KnnHnswBase {
```

[↑ Back to docs](hnsw_alg_cppm_docs.md)

### `test`

```
// Fixme: some variable has confusing name.
// Fixme: has no test for different `DataType`.

```

[↑ Back to docs](hnsw_alg_cppm_docs.md)

### `than`

```
            }
            UnrecoverableError(fmt::format("Unsupported result_n : {}, which is larger than u32::max()", result_n));
            return ...
```

[↑ Back to docs](hnsw_alg_cppm_docs.md)

### `the`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](hnsw_alg_cppm_docs.md)

### `third_party`

```
import std;
import third_party;

```

[↑ Back to docs](hnsw_alg_cppm_docs.md)

### `this`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](hnsw_alg_cppm_docs.md)

### `thread_local`

```
    i32 GenerateRandomLayer() {
        static thread_local std::mt19937 generator;
        std::uniform_real_distribution<double> distribution(0.0, 1...
```

[↑ Back to docs](hnsw_alg_cppm_docs.md)

### `tmp`

```

    // //---------------------------------------------- Following is the tmp debug function. ----------------------------------------------
public:
```

[↑ Back to docs](hnsw_alg_cppm_docs.md)

### `top`

```
        while (!candidate.empty()) {
            const auto [minus_c_dist, c_idx] = candidate.top();
            candidate.pop();
```

[↑ Back to docs](hnsw_alg_cppm_docs.md)

### `true`

```
        std::vector<bool> visited(cur_vec_num, false);
        visited[enter_point] = true;

```

[↑ Back to docs](hnsw_alg_cppm_docs.md)

### `tuple`

```
              typename MultiVectorInnerTopnIndexType = void>
    std::tuple<size_t, std::unique_ptr<DistanceType[]>, std::unique_ptr<SearchLayerReturn...
```

[↑ Back to docs](hnsw_alg_cppm_docs.md)

### `type`

```

import logical_type;
import serialize;
```

[↑ Back to docs](hnsw_alg_cppm_docs.md)

### `typename`

```

export template <typename VecStoreType, typename LabelType, bool OwnMem>
class KnnHnswBase {
```

[↑ Back to docs](hnsw_alg_cppm_docs.md)


## U

### `UniqueLock`

```

            std::unique_lock<std::shared_mutex> lock = data_store_.UniqueLock(n_idx);

```

[↑ Back to docs](hnsw_alg_cppm_docs.md)

### `Unless`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](hnsw_alg_cppm_docs.md)

### `UnrecoverableError`

```
            }
            UnrecoverableError(fmt::format("Unsupported result_n : {}, which is larger than u32::max()", result_n));
            return ...
```

[↑ Back to docs](hnsw_alg_cppm_docs.md)

### `Unsupported`

```
            } else {
                static_assert(false, "Unsupported column logical type");
            }
```

[↑ Back to docs](hnsw_alg_cppm_docs.md)

### `u16`

```
            }
            if (result_n <= std::numeric_limits<u16>::max()) {
                return SearchLayer<WithLock, Filter, ColumnLogicalType, u...
```

[↑ Back to docs](hnsw_alg_cppm_docs.md)

### `u32`

```
            }
            if (result_n <= std::numeric_limits<u32>::max()) {
                return SearchLayer<WithLock, Filter, ColumnLogicalType, u...
```

[↑ Back to docs](hnsw_alg_cppm_docs.md)

### `under`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](hnsw_alg_cppm_docs.md)

### `uniform_real_distribution`

```
        static thread_local std::mt19937 generator;
        std::uniform_real_distribution<double> distribution(0.0, 1.0);
        auto r1 = distribut...
```

[↑ Back to docs](hnsw_alg_cppm_docs.md)

### `unique_lock`

```

            std::unique_lock<std::shared_mutex> lock = data_store_.UniqueLock(n_idx);

```

[↑ Back to docs](hnsw_alg_cppm_docs.md)

### `unique_ptr`

```
              typename MultiVectorInnerTopnIndexType = void>
    std::tuple<size_t, std::unique_ptr<DistanceType[]>, std::unique_ptr<SearchLayerReturn...
```

[↑ Back to docs](hnsw_alg_cppm_docs.md)

### `use`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](hnsw_alg_cppm_docs.md)

### `used`

```
        data_store_.PrefetchVec(enter_point);
        // enter_point will not be added to result_handler, the distance is not used
        {
```

[↑ Back to docs](hnsw_alg_cppm_docs.md)

### `using`

```
// Fixme: some variable has implicit type conversion.
// Fixme: some variable has confusing name.
// Fixme: has no test for different `DataType`.
```

[↑ Back to docs](hnsw_alg_cppm_docs.md)

### `utility`

```
import :default_values;
import :utility;
import :hnsw_lsg_builder;
```

[↑ Back to docs](hnsw_alg_cppm_docs.md)


## V

### `VecStoreType`

```

export template <typename VecStoreType, typename LabelType, bool OwnMem>
class KnnHnswBase {
```

[↑ Back to docs](hnsw_alg_cppm_docs.md)

### `Version`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](hnsw_alg_cppm_docs.md)

### `VertexListSize`

```
    // the function does not need mutex because the lock of `result_p` is already acquired
    void SelectNeighborsHeuristic(std::vector<PDV> candidat...
```

[↑ Back to docs](hnsw_alg_cppm_docs.md)

### `VertexType`

```

    using PDV = std::pair<DistanceType, VertexType>;
    using CMP = CompareByFirst<DistanceType, VertexType>;
```

[↑ Back to docs](hnsw_alg_cppm_docs.md)

### `v_ptr`

```
        for (i32 cur_layer = std::min(q_layer, max_layer); cur_layer >= 0; --cur_layer) {
            auto [result_n, d_ptr, v_ptr] = SearchLayer<true...
```

[↑ Back to docs](hnsw_alg_cppm_docs.md)

### `variable`

```

// Fixme: some variable has implicit type conversion.
// Fixme: some variable has confusing name.
```

[↑ Back to docs](hnsw_alg_cppm_docs.md)

### `vec_store_meta`

```
          data_store_(std::move(other.data_store_)), distance_(std::move(other.distance_)),
          prefetch_step_(L1_CACHE_SIZE / data_store_.vec_s...
```

[↑ Back to docs](hnsw_alg_cppm_docs.md)

### `vector`

```
import :knn_result_handler;
import :multivector_result_handler;
import :hnsw_common;
```

[↑ Back to docs](hnsw_alg_cppm_docs.md)

### `vertex_i`

```

    LabelType GetLabel(VertexType vertex_i) const { return data_store_.GetLabel(vertex_i); }

```

[↑ Back to docs](hnsw_alg_cppm_docs.md)

### `visited`

```
        size_t cur_vec_num = data_store_.cur_vec_num();
        std::vector<bool> visited(cur_vec_num, false);
        visited[enter_point] = true;
```

[↑ Back to docs](hnsw_alg_cppm_docs.md)

### `void`

```

    void Save(LocalFileHandle &file_handle) const {
        file_handle.Append(&M_, sizeof(M_));
```

[↑ Back to docs](hnsw_alg_cppm_docs.md)


## W

### `WARRANTIES`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](hnsw_alg_cppm_docs.md)

### `WITHOUT`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](hnsw_alg_cppm_docs.md)

### `WithLock`

```
    // return the nearest `ef_construction_` neighbors of `query` in layer `layer_idx`
    template <bool WithLock,
              FilterConcept<LabelT...
```

[↑ Back to docs](hnsw_alg_cppm_docs.md)

### `when`

```
        if (!LSG) {
            UnrecoverableError("InsertSampleVecs when LSG not use!");
        }
```

[↑ Back to docs](hnsw_alg_cppm_docs.md)

### `which`

```
            }
            UnrecoverableError(fmt::format("Unsupported result_n : {}, which is larger than u32::max()", result_n));
            return ...
```

[↑ Back to docs](hnsw_alg_cppm_docs.md)

### `while`

```

        while (!candidate.empty()) {
            const auto [minus_c_dist, c_idx] = candidate.top();
```

[↑ Back to docs](hnsw_alg_cppm_docs.md)

### `will`

```
        data_store_.PrefetchVec(enter_point);
        // enter_point will not be added to result_handler, the distance is not used
        {
```

[↑ Back to docs](hnsw_alg_cppm_docs.md)

### `with`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](hnsw_alg_cppm_docs.md)

### `write`

```
        static_assert(ColumnLogicalType == LogicalType::kEmbedding || ColumnLogicalType == LogicalType::kMultiVector);
        auto d_ptr = std::make_...
```

[↑ Back to docs](hnsw_alg_cppm_docs.md)

### `writing`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](hnsw_alg_cppm_docs.md)

### `www`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](hnsw_alg_cppm_docs.md)


## Y

### `You`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](hnsw_alg_cppm_docs.md)

### `you`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](hnsw_alg_cppm_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
