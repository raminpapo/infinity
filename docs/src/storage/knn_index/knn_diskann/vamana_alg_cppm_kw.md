# Keywords Index: vamana_alg.cppm

**Source:** `src/storage/knn_index/knn_diskann/vamana_alg.cppm`
**Total Keywords:** 402

---


## A

### `ANY`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](vamana_alg_cppm_docs.md)

### `AddNeighbour`

```
                    if (des_pool.size() < range * DISKANN_GRAPH_SLACK_FACTOR) {
                        graph_store_.AddNeighbour(des, n);
           ...
```

[↑ Back to docs](vamana_alg_cppm_docs.md)

### `AlignedQuery`

```
        std::vector<size_t> init_ids = GetInitIds();
        data_store_.GetVector(location, scratch->AlignedQuery());
        IterateToFixedPoint(scr...
```

[↑ Back to docs](vamana_alg_cppm_docs.md)

### `All`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](vamana_alg_cppm_docs.md)

### `Apache`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](vamana_alg_cppm_docs.md)

### `Avoid`

```
            size_t node = visit_order[node_ctr];
            // Avoid the case where the first Prune node is exactly start_ resulting in a pruned_list...
```

[↑ Back to docs](vamana_alg_cppm_docs.md)

### `abtain`

```
    // used in SearchForPointAndPrune()
    // abtain search path of location starting from init_ids
    std::pair<u32, u32>
```

[↑ Back to docs](vamana_alg_cppm_docs.md)

### `add`

```

            // add the reverse edge of the nodes in pruned_list to node
            InterInsert(node, pruned_list, scratch);
```

[↑ Back to docs](vamana_alg_cppm_docs.md)

### `agreed`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](vamana_alg_cppm_docs.md)

### `aligned_dim_`

```
    size_t max_points_; // maximum number of data points
    // size_t aligned_dim_; // in data_store_

```

[↑ Back to docs](vamana_alg_cppm_docs.md)

### `aligned_query`

```

        VectorDataType *aligned_query = scratch->AlignedQuery();
        data_store_.PreprocessQuery(aligned_query, scratch);
```

[↑ Back to docs](vamana_alg_cppm_docs.md)

### `alpha`

```
        size_t max_candidate_size = this->maxc_;
        f32 alpha = this->alpha_;

```

[↑ Back to docs](vamana_alg_cppm_docs.md)

### `alpha_`

```
        size_t max_candidate_size = this->maxc_;
        f32 alpha = this->alpha_;

```

[↑ Back to docs](vamana_alg_cppm_docs.md)

### `and`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](vamana_alg_cppm_docs.md)

### `apache`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](vamana_alg_cppm_docs.md)

### `applicable`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](vamana_alg_cppm_docs.md)

### `assert`

```

#include <cassert>

```

[↑ Back to docs](vamana_alg_cppm_docs.md)

### `auto`

```
            ScratchStoreManager<InMemQueryScratch> manager(query_scratch_); // get new scratch
            auto scratch = manager.ScratchSpace();
    ...
```

[↑ Back to docs](vamana_alg_cppm_docs.md)


## B

### `BASIS`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](vamana_alg_cppm_docs.md)

### `BestLNodes`

```
        std::vector<Neighbor> &expanded_nodes = scratch->Pool();
        NeighborPriorityQueue &best_l_nodes = scratch->BestLNodes();
        best_l_n...
```

[↑ Back to docs](vamana_alg_cppm_docs.md)

### `Build`

```

    void Build(LocalFileHandle &data_file_handle, size_t num_points, std::vector<LabelType> &labels) {
        // https://github.com/microsoft/DiskAN...
```

[↑ Back to docs](vamana_alg_cppm_docs.md)

### `BuildWithDataPopulated`

```
        // build graph
        BuildWithDataPopulated(labels);
    }
```

[↑ Back to docs](vamana_alg_cppm_docs.md)

### `before`

```
        // https://github.com/microsoft/DiskANN/issues/53
        // graph initialization not be necessary if you shuffle the data before building it
...
```

[↑ Back to docs](vamana_alg_cppm_docs.md)

### `begin`

```
        visit_order.resize(nd_ + num_frozen_pts_);
        std::iota(visit_order.begin(), visit_order.begin() + nd_, 0);
        if (num_frozen_pts_ >...
```

[↑ Back to docs](vamana_alg_cppm_docs.md)

### `best`

```
        std::vector<Neighbor> &expanded_nodes = scratch->Pool();
        NeighborPriorityQueue &best_l_nodes = scratch->BestLNodes();
        best_l_n...
```

[↑ Back to docs](vamana_alg_cppm_docs.md)

### `best_l_nodes`

```
        std::vector<Neighbor> &expanded_nodes = scratch->Pool();
        NeighborPriorityQueue &best_l_nodes = scratch->BestLNodes();
        best_l_n...
```

[↑ Back to docs](vamana_alg_cppm_docs.md)

### `bitset`

```
        std::unordered_set<u32> &inserted_into_pool_rs = scratch->InsertedIntoPoolRs();
        boost::dynamic_bitset<> &inserted_into_pool_bs = scrat...
```

[↑ Back to docs](vamana_alg_cppm_docs.md)

### `bool`

```
    std::pair<u32, u32>
    IterateToFixedPoint(InMemQueryScratch *scratch, const u32 Lsize, std::vector<size_t> &init_ids, bool search_invocations = ...
```

[↑ Back to docs](vamana_alg_cppm_docs.md)

### `boost`

```
        std::unordered_set<u32> &inserted_into_pool_rs = scratch->InsertedIntoPoolRs();
        boost::dynamic_bitset<> &inserted_into_pool_bs = scrat...
```

[↑ Back to docs](vamana_alg_cppm_docs.md)

### `break`

```
                if (pruned_list.size() >= range) {
                    break;
                }
```

[↑ Back to docs](vamana_alg_cppm_docs.md)

### `build`

```
        // https://github.com/microsoft/DiskANN/issues/53
        // graph initialization not be necessary if you shuffle the data before building it
...
```

[↑ Back to docs](vamana_alg_cppm_docs.md)

### `building`

```
        // https://github.com/microsoft/DiskANN/issues/53
        // graph initialization not be necessary if you shuffle the data before building it
...
```

[↑ Back to docs](vamana_alg_cppm_docs.md)


## C

### `CONDITIONS`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](vamana_alg_cppm_docs.md)

### `CalculateEntryPoint`

```
        } else {
            start_ = CalculateEntryPoint(); // calculate medoid as enterpoint
            LOG_DEBUG(fmt::format("CalculateEntryPoint ...
```

[↑ Back to docs](vamana_alg_cppm_docs.md)

### `CalculateMedoid`

```
        // calculate global centroid
        return data_store_.CalculateMedoid();
    }
```

[↑ Back to docs](vamana_alg_cppm_docs.md)

### `ClearNeighbours`

```

                graph_store_.ClearNeighbours(node);
                graph_store_.SetNeighbours(node, new_out_neighbors);
```

[↑ Back to docs](vamana_alg_cppm_docs.md)

### `ClosestUnexpanded`

```
        while (best_l_nodes.HasUnexpandedNode()) {
            auto nbr = best_l_nodes.ClosestUnexpanded();
            auto n = nbr.id;
```

[↑ Back to docs](vamana_alg_cppm_docs.md)

### `ConcurrentQueue`

```
    f32 alpha_ = 1.2f;  // alpha in RobustPrune
    ConcurrentQueue<InMemQueryScratch *> query_scratch_;
    u32 indexingThreads_ = 1; // number of th...
```

[↑ Back to docs](vamana_alg_cppm_docs.md)

### `Copyright`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](vamana_alg_cppm_docs.md)

### `Cosine`

```
        DiskAnnMetricType dist_metric;
        if constexpr (metric == MetricType::kMetricCosine) {
            dist_metric = DiskAnnMetricType::Cosin...
```

[↑ Back to docs](vamana_alg_cppm_docs.md)

### `calculate`

```
        } else {
            start_ = CalculateEntryPoint(); // calculate medoid as enterpoint
            LOG_DEBUG(fmt::format("CalculateEntryPoint ...
```

[↑ Back to docs](vamana_alg_cppm_docs.md)

### `candiates`

```

        // add initial nodes to the best candiates queue
        for (auto id : init_ids) {
```

[↑ Back to docs](vamana_alg_cppm_docs.md)

### `candidate`

```
        size_t range = this->R_;
        size_t max_candidate_size = this->maxc_;
        f32 alpha = this->alpha_;
```

[↑ Back to docs](vamana_alg_cppm_docs.md)

### `candidates`

```
private:
    size_t L_; // candidates list size when building
    size_t R_; // max degree of a vertex
```

[↑ Back to docs](vamana_alg_cppm_docs.md)

### `capacity`

```

            assert(dist_scratch.capacity() >= id_scratch.size());
            compute_dists(id_scratch, dist_scratch);
```

[↑ Back to docs](vamana_alg_cppm_docs.md)

### `case`

```
            size_t node = visit_order[node_ctr];
            // Avoid the case where the first Prune node is exactly start_ resulting in a pruned_list...
```

[↑ Back to docs](vamana_alg_cppm_docs.md)

### `cassert`

```

#include <cassert>

```

[↑ Back to docs](vamana_alg_cppm_docs.md)

### `ceil`

```

                size_t reserveSize = (size_t)(std::ceil(1.05 * DISKANN_GRAPH_SLACK_FACTOR * range));
                dummy_visited.reserve(reserveSiz...
```

[↑ Back to docs](vamana_alg_cppm_docs.md)

### `centroid`

```
    size_t CalculateEntryPoint() {
        // calculate global centroid
        return data_store_.CalculateMedoid();
```

[↑ Back to docs](vamana_alg_cppm_docs.md)

### `centroid_`

```

    std::unique_ptr<f32[]> centroid_; // global centroid data to calculate enterpoint
    size_t start_;                    // enterpoint
```

[↑ Back to docs](vamana_alg_cppm_docs.md)

### `class`

```
export template <typename VectorDataType, typename LabelType, MetricType metric>
class MemVamana {
public:
```

[↑ Back to docs](vamana_alg_cppm_docs.md)

### `cleanup`

```

        // start final cleanup
        for (size_t node_ctr = 0; node_ctr < visit_order.size(); node_ctr++) {
```

[↑ Back to docs](vamana_alg_cppm_docs.md)

### `clear`

```

            id_scratch.clear();
            dist_scratch.clear();
```

[↑ Back to docs](vamana_alg_cppm_docs.md)

### `closest`

```
            auto n = nbr.id;
            // std::cout<<"closest unexpanded node: "<<n<<std::endl;

```

[↑ Back to docs](vamana_alg_cppm_docs.md)

### `cmps`

```
        u32 hops = 0; // number of hops in the graph
        u32 cmps = 0; // number of comparisons

```

[↑ Back to docs](vamana_alg_cppm_docs.md)

### `com`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](vamana_alg_cppm_docs.md)

### `comparisons`

```
        u32 hops = 0; // number of hops in the graph
        u32 cmps = 0; // number of comparisons

```

[↑ Back to docs](vamana_alg_cppm_docs.md)

### `compliance`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](vamana_alg_cppm_docs.md)

### `compute_dists`

```

        auto compute_dists = [this, scratch](std::vector<size_t> &ids, std::vector<f32> &dists_out) {
            data_store_.GetDistance(scratch->Al...
```

[↑ Back to docs](vamana_alg_cppm_docs.md)

### `considered`

```
    // indexing parameters
    size_t maxc_ = 750; // Maximum number of candidate neighbours to be considered
    f32 alpha_ = 1.2f;  // alpha in Robu...
```

[↑ Back to docs](vamana_alg_cppm_docs.md)

### `const`

```
        DiskAnnMetricType dist_metric;
        if constexpr (metric == MetricType::kMetricCosine) {
            dist_metric = DiskAnnMetricType::Cosin...
```

[↑ Back to docs](vamana_alg_cppm_docs.md)

### `constexpr`

```
        DiskAnnMetricType dist_metric;
        if constexpr (metric == MetricType::kMetricCosine) {
            dist_metric = DiskAnnMetricType::Cosin...
```

[↑ Back to docs](vamana_alg_cppm_docs.md)

### `continue`

```
            if (node == start_ && node_ctr == 0) {
                continue;
            }
```

[↑ Back to docs](vamana_alg_cppm_docs.md)

### `copy`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](vamana_alg_cppm_docs.md)

### `copy_of_neighbors`

```
            assert(des < max_points_ + num_frozen_pts_);
            std::vector<size_t> copy_of_neighbors;
            bool prune_needed = false;
```

[↑ Back to docs](vamana_alg_cppm_docs.md)

### `cout`

```
            auto n = nbr.id;
            // std::cout<<"closest unexpanded node: "<<n<<std::endl;

```

[↑ Back to docs](vamana_alg_cppm_docs.md)

### `cur_alpha`

```

        f32 cur_alpha = 1;
        while (cur_alpha <= alpha && result.size() < degree) {
```

[↑ Back to docs](vamana_alg_cppm_docs.md)

### `cur_nbr`

```

                for (auto cur_nbr : graph_store_.GetNeighbours(node)) {
                    if (dummy_visited.find(cur_nbr) == dummy_visited.end() &&...
```

[↑ Back to docs](vamana_alg_cppm_docs.md)


## D

### `DISKANN_GRAPH_SLACK_FACTOR`

```
                if (std::find(des_pool.begin(), des_pool.end(), n) == des_pool.end()) {
                    if (des_pool.size() < range * DISKANN_GRAP...
```

[↑ Back to docs](vamana_alg_cppm_docs.md)

### `Destroy`

```
            ScratchStoreManager<InMemQueryScratch> manager(query_scratch_);
            manager.Destroy();
        }
```

[↑ Back to docs](vamana_alg_cppm_docs.md)

### `DiskANN`

```
    void Build(LocalFileHandle &data_file_handle, size_t num_points, std::vector<LabelType> &labels) {
        // https://github.com/microsoft/DiskANN...
```

[↑ Back to docs](vamana_alg_cppm_docs.md)

### `DiskAnnMemDataStore`

```

        data_store_ = DiskAnnMemDataStore<VectorDataType>::Make(point_num, dim, dist_metric);
        graph_store_ = DiskAnnMemGraphStore::Make(point...
```

[↑ Back to docs](vamana_alg_cppm_docs.md)

### `DiskAnnMemGraphStore`

```
        data_store_ = DiskAnnMemDataStore<VectorDataType>::Make(point_num, dim, dist_metric);
        graph_store_ = DiskAnnMemGraphStore::Make(point_...
```

[↑ Back to docs](vamana_alg_cppm_docs.md)

### `DiskAnnMetricType`

```

        DiskAnnMetricType dist_metric;
        if constexpr (metric == MetricType::kMetricCosine) {
```

[↑ Back to docs](vamana_alg_cppm_docs.md)

### `DistScratch`

```
        std::vector<size_t> &id_scratch = scratch->IdScratch();
        std::vector<f32> &dist_scratch = scratch->DistScratch();
        assert(id_scr...
```

[↑ Back to docs](vamana_alg_cppm_docs.md)

### `data`

```
import :knn_result_handler;
import :diskann_mem_data_store;
import :diskann_mem_graph_store;
```

[↑ Back to docs](vamana_alg_cppm_docs.md)

### `data_file_handle`

```

    void Build(LocalFileHandle &data_file_handle, size_t num_points, std::vector<LabelType> &labels) {
        // https://github.com/microsoft/DiskAN...
```

[↑ Back to docs](vamana_alg_cppm_docs.md)

### `data_store_`

```

        data_store_ = DiskAnnMemDataStore<VectorDataType>::Make(point_num, dim, dist_metric);
        graph_store_ = DiskAnnMemGraphStore::Make(point...
```

[↑ Back to docs](vamana_alg_cppm_docs.md)

### `datasets`

```
        const size_t MAX_POINTS_FOR_USING_BITSET = 10000000;                   // 10M points for using bitset
        bool fast_iterate = (total_num_p...
```

[↑ Back to docs](vamana_alg_cppm_docs.md)

### `default_values`

```
import :diskann_utils;
import :default_values;

```

[↑ Back to docs](vamana_alg_cppm_docs.md)

### `degree`

```

        // saturate graph: sample extra points from the pool to reach the desired degree
        if (saturate_graph_ && alpha > 1) {
```

[↑ Back to docs](vamana_alg_cppm_docs.md)

### `delete_set_ptr`

```
                     InMemQueryScratch *scratch,
                     std::unordered_set<size_t> *delete_set_ptr = nullptr) {
        if (pool.size() ...
```

[↑ Back to docs](vamana_alg_cppm_docs.md)

### `des`

```

            // add the reverse edge of the nodes in pruned_list to node
            InterInsert(node, pruned_list, scratch);
```

[↑ Back to docs](vamana_alg_cppm_docs.md)

### `des_pool`

```
                std::lock_guard<std::mutex> guard(locks_[des]);
                auto &des_pool = graph_store_.GetNeighbours(des);
                if (...
```

[↑ Back to docs](vamana_alg_cppm_docs.md)

### `desired`

```

        // saturate graph: sample extra points from the pool to reach the desired degree
        if (saturate_graph_ && alpha > 1) {
```

[↑ Back to docs](vamana_alg_cppm_docs.md)

### `dim`

```

    MemVamana(size_t L, size_t R, size_t dim, size_t point_num) : L_(L), R_(R), dim_(dim), nd_(point_num) {
        max_points_ = point_num;
```

[↑ Back to docs](vamana_alg_cppm_docs.md)

### `dim_`

```

    MemVamana(size_t L, size_t R, size_t dim, size_t point_num) : L_(L), R_(R), dim_(dim), nd_(point_num) {
        max_points_ = point_num;
```

[↑ Back to docs](vamana_alg_cppm_docs.md)

### `diskann_dist_func`

```
import :diskann_mem_graph_store;
import :diskann_dist_func;
import :diskann_utils;
```

[↑ Back to docs](vamana_alg_cppm_docs.md)

### `diskann_mem_data_store`

```
import :knn_result_handler;
import :diskann_mem_data_store;
import :diskann_mem_graph_store;
```

[↑ Back to docs](vamana_alg_cppm_docs.md)

### `diskann_mem_graph_store`

```
import :diskann_mem_data_store;
import :diskann_mem_graph_store;
import :diskann_dist_func;
```

[↑ Back to docs](vamana_alg_cppm_docs.md)

### `diskann_utils`

```
import :diskann_dist_func;
import :diskann_utils;
import :default_values;
```

[↑ Back to docs](vamana_alg_cppm_docs.md)

### `dist`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](vamana_alg_cppm_docs.md)

### `dist_metric`

```

        DiskAnnMetricType dist_metric;
        if constexpr (metric == MetricType::kMetricCosine) {
```

[↑ Back to docs](vamana_alg_cppm_docs.md)

### `dist_scratch`

```
        std::vector<size_t> &id_scratch = scratch->IdScratch();
        std::vector<f32> &dist_scratch = scratch->DistScratch();
        assert(id_scr...
```

[↑ Back to docs](vamana_alg_cppm_docs.md)

### `distance`

```

                f32 distance;
                size_t ids[] = {(size_t)id};
```

[↑ Back to docs](vamana_alg_cppm_docs.md)

### `distances`

```
                size_t ids[] = {(size_t)id};
                f32 distances[] = {std::numeric_limits<f32>::max()};
                data_store_.GetDista...
```

[↑ Back to docs](vamana_alg_cppm_docs.md)

### `distributed`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](vamana_alg_cppm_docs.md)

### `dists_out`

```

        auto compute_dists = [this, scratch](std::vector<size_t> &ids, std::vector<f32> &dists_out) {
            data_store_.GetDistance(scratch->Al...
```

[↑ Back to docs](vamana_alg_cppm_docs.md)

### `djk`

```
                    // bool prune_allowed = true;
                    f32 djk = data_store_.GetDistance(iter2->id, iter->id);
                    if c...
```

[↑ Back to docs](vamana_alg_cppm_docs.md)

### `dummy_pool`

```
                std::unordered_set<size_t> dummy_visited;
                std::vector<Neighbor> dummy_pool(0);
                std::vector<size_t> new...
```

[↑ Back to docs](vamana_alg_cppm_docs.md)

### `dummy_visited`

```

                std::unordered_set<size_t> dummy_visited;
                std::vector<Neighbor> dummy_pool(0);
```

[↑ Back to docs](vamana_alg_cppm_docs.md)

### `dynamic_bitset`

```
        std::unordered_set<u32> &inserted_into_pool_rs = scratch->InsertedIntoPoolRs();
        boost::dynamic_bitset<> &inserted_into_pool_bs = scrat...
```

[↑ Back to docs](vamana_alg_cppm_docs.md)

### `dynamic_index_`

```

        if (dynamic_index_ && num_frozen_pts_ == 0) { // init medoid as first frozen point
            num_frozen_pts_ = 1;
```

[↑ Back to docs](vamana_alg_cppm_docs.md)


## E

### `Empty`

```
    ~MemVamana() {
        if (!query_scratch_.Empty()) {
            ScratchStoreManager<InMemQueryScratch> manager(query_scratch_);
```

[↑ Back to docs](vamana_alg_cppm_docs.md)

### `edge`

```

            // add the reverse edge of the nodes in pruned_list to node
            InterInsert(node, pruned_list, scratch);
```

[↑ Back to docs](vamana_alg_cppm_docs.md)

### `either`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](vamana_alg_cppm_docs.md)

### `else`

```
            dist_metric = DiskAnnMetricType::Cosine;
        } else if constexpr (metric == MetricType::kMetricL2) {
            dist_metric = DiskAnn...
```

[↑ Back to docs](vamana_alg_cppm_docs.md)

### `emplace_back`

```
                        f32 dist = data_store_.GetDistance(node, cur_nbr);
                        dummy_pool.emplace_back(Neighbor(cur_nbr, dist));
 ...
```

[↑ Back to docs](vamana_alg_cppm_docs.md)

### `empty`

```
        PruneNeighbors(location, pool, pruned_list, scratch);
        assert(!pruned_list.empty());
        assert(graph_store_.GetTotalPoints() == ma...
```

[↑ Back to docs](vamana_alg_cppm_docs.md)

### `end`

```
        if (num_frozen_pts_ > 0) {
            std::iota(visit_order.begin() + nd_, visit_order.end(), max_points_);
        }
```

[↑ Back to docs](vamana_alg_cppm_docs.md)

### `endl`

```
            auto n = nbr.id;
            // std::cout<<"closest unexpanded node: "<<n<<std::endl;

```

[↑ Back to docs](vamana_alg_cppm_docs.md)

### `enterpoint`

```
        } else {
            start_ = CalculateEntryPoint(); // calculate medoid as enterpoint
            LOG_DEBUG(fmt::format("CalculateEntryPoint ...
```

[↑ Back to docs](vamana_alg_cppm_docs.md)

### `eps`

```
        while (cur_alpha <= alpha && result.size() < degree) {
            f32 eps = cur_alpha + 0.01f;

```

[↑ Back to docs](vamana_alg_cppm_docs.md)

### `erase`

```
            if (pool[i].id == location) {
                pool.erase(pool.begin() + i);
                LOG_TRACE(fmt::format("SearchForPointAndPrune(...
```

[↑ Back to docs](vamana_alg_cppm_docs.md)

### `exactly`

```
            size_t node = visit_order[node_ctr];
            // Avoid the case where the first Prune node is exactly start_ resulting in a pruned_list...
```

[↑ Back to docs](vamana_alg_cppm_docs.md)

### `except`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](vamana_alg_cppm_docs.md)

### `exchange`

```
    MemVamana(This &&other)
        : L_(std::exchange(other.L_, 0)), R_(std::exchange(other.R_, 0)), dim_(std::exchange(other.dim_, 0)), nd_(std::exc...
```

[↑ Back to docs](vamana_alg_cppm_docs.md)

### `expanded`

```

        auto &pool = scratch->Pool();              // pool is the expanded list of IterateToFixedPoint()
        for (size_t i = 0; i < pool.size(); ...
```

[↑ Back to docs](vamana_alg_cppm_docs.md)

### `expanded_nodes`

```
    IterateToFixedPoint(InMemQueryScratch *scratch, const u32 Lsize, std::vector<size_t> &init_ids, bool search_invocations = false) {
        std::ve...
```

[↑ Back to docs](vamana_alg_cppm_docs.md)

### `export`

```

export module infinity_core:vamana_alg;

```

[↑ Back to docs](vamana_alg_cppm_docs.md)

### `express`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](vamana_alg_cppm_docs.md)

### `extra`

```

        // saturate graph: sample extra points from the pool to reach the desired degree
        if (saturate_graph_ && alpha > 1) {
```

[↑ Back to docs](vamana_alg_cppm_docs.md)


## F

### `f32`

```
                    if (dummy_visited.find(cur_nbr) == dummy_visited.end() && cur_nbr != node) {
                        f32 dist = data_store_.GetDis...
```

[↑ Back to docs](vamana_alg_cppm_docs.md)

### `factor`

```
        }
        std::vector<f32> &occlude_factor = scratch->OccludeFactor();
        occlude_factor.clear();
```

[↑ Back to docs](vamana_alg_cppm_docs.md)

### `false`

```
    std::pair<u32, u32>
    IterateToFixedPoint(InMemQueryScratch *scratch, const u32 Lsize, std::vector<size_t> &init_ids, bool search_invocations = ...
```

[↑ Back to docs](vamana_alg_cppm_docs.md)

### `fast`

```
        const size_t MAX_POINTS_FOR_USING_BITSET = 10000000;                   // 10M points for using bitset
        bool fast_iterate = (total_num_p...
```

[↑ Back to docs](vamana_alg_cppm_docs.md)

### `fast_iterate`

```
        const size_t MAX_POINTS_FOR_USING_BITSET = 10000000;                   // 10M points for using bitset
        bool fast_iterate = (total_num_p...
```

[↑ Back to docs](vamana_alg_cppm_docs.md)

### `file`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](vamana_alg_cppm_docs.md)

### `file_handle`

```
import :index_base;
import :local_file_handle;
import :infinity_exception;
```

[↑ Back to docs](vamana_alg_cppm_docs.md)

### `file_handler`

```
    void Save(LocalFileHandle &file_handle) {
        // graph_store_.Save(file_handler, nd_ + num_frozen_pts_, num_frozen_pts_, start_);
        // d...
```

[↑ Back to docs](vamana_alg_cppm_docs.md)

### `filtered_index`

```
    // bool dynamic_index_ = false;
    // bool filtered_index = false;
};
```

[↑ Back to docs](vamana_alg_cppm_docs.md)

### `final`

```

        // start final cleanup
        for (size_t node_ctr = 0; node_ctr < visit_order.size(); node_ctr++) {
```

[↑ Back to docs](vamana_alg_cppm_docs.md)

### `find`

```
                for (auto cur_nbr : graph_store_.GetNeighbours(node)) {
                    if (dummy_visited.find(cur_nbr) == dummy_visited.end() && ...
```

[↑ Back to docs](vamana_alg_cppm_docs.md)

### `first`

```

        if (dynamic_index_ && num_frozen_pts_ == 0) { // init medoid as first frozen point
            num_frozen_pts_ = 1;
```

[↑ Back to docs](vamana_alg_cppm_docs.md)

### `float`

```
                    if constexpr (metric == MetricType::kMetricCosine || metric == MetricType::kMetricL2) {
                        occlude_factor[t] ...
```

[↑ Back to docs](vamana_alg_cppm_docs.md)

### `fmt`

```
        if (num_frozen_pts_ > 0) {
            LOG_TRACE(fmt::format("init node start_ = {}", start_));
            start_ = max_points_; // start fro...
```

[↑ Back to docs](vamana_alg_cppm_docs.md)

### `for`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](vamana_alg_cppm_docs.md)

### `format`

```
        if (num_frozen_pts_ > 0) {
            LOG_TRACE(fmt::format("init node start_ = {}", start_));
            start_ = max_points_; // start fro...
```

[↑ Back to docs](vamana_alg_cppm_docs.md)

### `from`

```
            LOG_TRACE(fmt::format("init node start_ = {}", start_));
            start_ = max_points_; // start from the first frozen point
        } ...
```

[↑ Back to docs](vamana_alg_cppm_docs.md)

### `frozen`

```

        if (dynamic_index_ && num_frozen_pts_ == 0) { // init medoid as first frozen point
            num_frozen_pts_ = 1;
```

[↑ Back to docs](vamana_alg_cppm_docs.md)


## G

### `GetAlignedDim`

```
            u32 num_threads = 1; // single thread for now
            InitializeQueryScratch(num_threads + 5, L_, L_, R_, maxc_, data_store_.GetAligne...
```

[↑ Back to docs](vamana_alg_cppm_docs.md)

### `GetAlignmentFactor`

```
        for (u32 i = 0; i < num_threads; i++) {
            auto scratch = new InMemQueryScratch(search_l, indexing_l, r, maxc, dim, data_store_.GetAl...
```

[↑ Back to docs](vamana_alg_cppm_docs.md)

### `GetDistance`

```
                    if (dummy_visited.find(cur_nbr) == dummy_visited.end() && cur_nbr != node) {
                        f32 dist = data_store_.GetDis...
```

[↑ Back to docs](vamana_alg_cppm_docs.md)

### `GetInitIds`

```
    void SearchForPointAndPrune(size_t location, u32 Lindex, std::vector<size_t> &pruned_list, InMemQueryScratch *scratch) {
        std::vector<size_...
```

[↑ Back to docs](vamana_alg_cppm_docs.md)

### `GetNeighbours`

```
                graph_store_.SetNeighbours(node, pruned_list);
                assert(graph_store_.GetNeighbours(node).size() <= R_);
            }
```

[↑ Back to docs](vamana_alg_cppm_docs.md)

### `GetSizeInBytes`

```

    size_t GetSizeInBytes() const {}

```

[↑ Back to docs](vamana_alg_cppm_docs.md)

### `GetTotalPoints`

```
        assert(!pruned_list.empty());
        assert(graph_store_.GetTotalPoints() == max_points_ + num_frozen_pts_);
    }
```

[↑ Back to docs](vamana_alg_cppm_docs.md)

### `GetVector`

```
        std::vector<size_t> init_ids = GetInitIds();
        data_store_.GetVector(location, scratch->AlignedQuery());
        IterateToFixedPoint(scr...
```

[↑ Back to docs](vamana_alg_cppm_docs.md)

### `Gready`

```

        // Gready search
        while (best_l_nodes.HasUnexpandedNode()) {
```

[↑ Back to docs](vamana_alg_cppm_docs.md)

### `get`

```
            // LOG_TRACE(fmt::format("start_: {}, Link node: {}",start_, node));
            ScratchStoreManager<InMemQueryScratch> manager(query_scra...
```

[↑ Back to docs](vamana_alg_cppm_docs.md)

### `github`

```
    void Build(LocalFileHandle &data_file_handle, size_t num_points, std::vector<LabelType> &labels) {
        // https://github.com/microsoft/DiskANN...
```

[↑ Back to docs](vamana_alg_cppm_docs.md)

### `global`

```
    size_t CalculateEntryPoint() {
        // calculate global centroid
        return data_store_.CalculateMedoid();
```

[↑ Back to docs](vamana_alg_cppm_docs.md)

### `governing`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](vamana_alg_cppm_docs.md)

### `graph`

```
import :diskann_mem_data_store;
import :diskann_mem_graph_store;
import :diskann_dist_func;
```

[↑ Back to docs](vamana_alg_cppm_docs.md)

### `graph_store_`

```
        data_store_ = DiskAnnMemDataStore<VectorDataType>::Make(point_num, dim, dist_metric);
        graph_store_ = DiskAnnMemGraphStore::Make(point_...
```

[↑ Back to docs](vamana_alg_cppm_docs.md)

### `guard`

```
            {
                std::lock_guard<std::mutex> guard(locks_[node]);
                graph_store_.SetNeighbours(node, pruned_list);
```

[↑ Back to docs](vamana_alg_cppm_docs.md)


## H

### `HasUnexpandedNode`

```
        // Gready search
        while (best_l_nodes.HasUnexpandedNode()) {
            auto nbr = best_l_nodes.ClosestUnexpanded();
```

[↑ Back to docs](vamana_alg_cppm_docs.md)

### `has_built_`

```

        has_built_ = true;
    }
```

[↑ Back to docs](vamana_alg_cppm_docs.md)

### `hops`

```

        u32 hops = 0; // number of hops in the graph
        u32 cmps = 0; // number of comparisons
```

[↑ Back to docs](vamana_alg_cppm_docs.md)

### `https`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](vamana_alg_cppm_docs.md)


## I

### `IdScratch`

```
        boost::dynamic_bitset<> &inserted_into_pool_bs = scratch->InsertedIntoPoolBs();
        std::vector<size_t> &id_scratch = scratch->IdScratch()...
```

[↑ Back to docs](vamana_alg_cppm_docs.md)

### `InMemQueryScratch`

```
    using This = MemVamana<VectorDataType, LabelType, metric>;
    using InMemQueryScratch = InMemQueryScratch<VectorDataType>;

```

[↑ Back to docs](vamana_alg_cppm_docs.md)

### `Inc`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](vamana_alg_cppm_docs.md)

### `InfiniFlow`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](vamana_alg_cppm_docs.md)

### `InitRandomKnn`

```
        // graph initialization not be necessary if you shuffle the data before building it
        // graph_store_.InitRandomKnn(num_points);

```

[↑ Back to docs](vamana_alg_cppm_docs.md)

### `InitializeQueryScratch`

```
            u32 num_threads = 1; // single thread for now
            InitializeQueryScratch(num_threads + 5, L_, L_, R_, maxc_, data_store_.GetAligne...
```

[↑ Back to docs](vamana_alg_cppm_docs.md)

### `Insert`

```
            // add the reverse edge of the nodes in pruned_list to node
            InterInsert(node, pruned_list, scratch);
        }
```

[↑ Back to docs](vamana_alg_cppm_docs.md)

### `InsertedIntoPoolBs`

```
        std::unordered_set<u32> &inserted_into_pool_rs = scratch->InsertedIntoPoolRs();
        boost::dynamic_bitset<> &inserted_into_pool_bs = scrat...
```

[↑ Back to docs](vamana_alg_cppm_docs.md)

### `InsertedIntoPoolRs`

```
        best_l_nodes.Reserve(Lsize);
        std::unordered_set<u32> &inserted_into_pool_rs = scratch->InsertedIntoPoolRs();
        boost::dynamic_bi...
```

[↑ Back to docs](vamana_alg_cppm_docs.md)

### `InterInsert`

```
            // add the reverse edge of the nodes in pruned_list to node
            InterInsert(node, pruned_list, scratch);
        }
```

[↑ Back to docs](vamana_alg_cppm_docs.md)

### `IterateToFixedPoint`

```
        data_store_.GetVector(location, scratch->AlignedQuery());
        IterateToFixedPoint(scratch, Lindex, init_ids);

```

[↑ Back to docs](vamana_alg_cppm_docs.md)

### `id_scratch`

```
        boost::dynamic_bitset<> &inserted_into_pool_bs = scratch->InsertedIntoPoolBs();
        std::vector<size_t> &id_scratch = scratch->IdScratch()...
```

[↑ Back to docs](vamana_alg_cppm_docs.md)

### `ids`

```
    void SearchForPointAndPrune(size_t location, u32 Lindex, std::vector<size_t> &pruned_list, InMemQueryScratch *scratch) {
        std::vector<size_...
```

[↑ Back to docs](vamana_alg_cppm_docs.md)

### `implied`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](vamana_alg_cppm_docs.md)

### `import`

```

import :logger;
import :index_base;
```

[↑ Back to docs](vamana_alg_cppm_docs.md)

### `include`

```

#include <cassert>

```

[↑ Back to docs](vamana_alg_cppm_docs.md)

### `index`

```
import :logger;
import :index_base;
import :local_file_handle;
```

[↑ Back to docs](vamana_alg_cppm_docs.md)

### `index_base`

```
import :logger;
import :index_base;
import :local_file_handle;
```

[↑ Back to docs](vamana_alg_cppm_docs.md)

### `indexing`

```
private:
    void InitializeQueryScratch(u32 num_threads, u32 search_l, u32 indexing_l, u32 r, u32 maxc, u32 dim) {
        for (u32 i = 0; i < num_th...
```

[↑ Back to docs](vamana_alg_cppm_docs.md)

### `indexing_l`

```
private:
    void InitializeQueryScratch(u32 num_threads, u32 search_l, u32 indexing_l, u32 r, u32 maxc, u32 dim) {
        for (u32 i = 0; i < num_th...
```

[↑ Back to docs](vamana_alg_cppm_docs.md)

### `infinity`

```

export module infinity_core:vamana_alg;

```

[↑ Back to docs](vamana_alg_cppm_docs.md)

### `infinity_core`

```

export module infinity_core:vamana_alg;

```

[↑ Back to docs](vamana_alg_cppm_docs.md)

### `infinity_exception`

```
import :local_file_handle;
import :infinity_exception;
import :knn_result_handler;
```

[↑ Back to docs](vamana_alg_cppm_docs.md)

### `init`

```

export module infinity_core:vamana_alg;

```

[↑ Back to docs](vamana_alg_cppm_docs.md)

### `init_ids`

```
    void SearchForPointAndPrune(size_t location, u32 Lindex, std::vector<size_t> &pruned_list, InMemQueryScratch *scratch) {
        std::vector<size_...
```

[↑ Back to docs](vamana_alg_cppm_docs.md)

### `initial`

```
        // https://github.com/microsoft/DiskANN/issues/53
        // graph initialization not be necessary if you shuffle the data before building it
...
```

[↑ Back to docs](vamana_alg_cppm_docs.md)

### `initialization`

```
        // https://github.com/microsoft/DiskANN/issues/53
        // graph initialization not be necessary if you shuffle the data before building it
...
```

[↑ Back to docs](vamana_alg_cppm_docs.md)

### `insert`

```
                        dummy_pool.emplace_back(Neighbor(cur_nbr, dist));
                        dummy_visited.insert(cur_nbr);
                    }
```

[↑ Back to docs](vamana_alg_cppm_docs.md)

### `inserted_into_pool_bs`

```
        std::unordered_set<u32> &inserted_into_pool_rs = scratch->InsertedIntoPoolRs();
        boost::dynamic_bitset<> &inserted_into_pool_bs = scrat...
```

[↑ Back to docs](vamana_alg_cppm_docs.md)

### `inserted_into_pool_rs`

```
        best_l_nodes.Reserve(Lsize);
        std::unordered_set<u32> &inserted_into_pool_rs = scratch->InsertedIntoPoolRs();
        boost::dynamic_bi...
```

[↑ Back to docs](vamana_alg_cppm_docs.md)

### `iota`

```
        visit_order.resize(nd_ + num_frozen_pts_);
        std::iota(visit_order.begin(), visit_order.begin() + nd_, 0);
        if (num_frozen_pts_ >...
```

[↑ Back to docs](vamana_alg_cppm_docs.md)

### `is_not_visited`

```

        auto is_not_visited = [fast_iterate, &inserted_into_pool_bs, &inserted_into_pool_rs](const u32 id) {
            return fast_iterate ? insert...
```

[↑ Back to docs](vamana_alg_cppm_docs.md)

### `is_sorted`

```

        assert(std::is_sorted(pool.begin(), pool.end()));
        assert(result.size() == 0);
```

[↑ Back to docs](vamana_alg_cppm_docs.md)

### `issues`

```
    void Build(LocalFileHandle &data_file_handle, size_t num_points, std::vector<LabelType> &labels) {
        // https://github.com/microsoft/DiskANN...
```

[↑ Back to docs](vamana_alg_cppm_docs.md)

### `iter`

```
        const size_t MAX_POINTS_FOR_USING_BITSET = 10000000;                   // 10M points for using bitset
        bool fast_iterate = (total_num_p...
```

[↑ Back to docs](vamana_alg_cppm_docs.md)

### `iter2`

```
                // Update occlude factor for points from iter+1 to pool.end()
                for (auto iter2 = iter + 1; iter2 != pool.end(); iter2++...
```

[↑ Back to docs](vamana_alg_cppm_docs.md)

### `iterate`

```
        const size_t MAX_POINTS_FOR_USING_BITSET = 10000000;                   // 10M points for using bitset
        bool fast_iterate = (total_num_p...
```

[↑ Back to docs](vamana_alg_cppm_docs.md)


## K

### `KIND`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](vamana_alg_cppm_docs.md)

### `knn_result_handler`

```
import :infinity_exception;
import :knn_result_handler;
import :diskann_mem_data_store;
```

[↑ Back to docs](vamana_alg_cppm_docs.md)


## L

### `LICENSE`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](vamana_alg_cppm_docs.md)

### `LOG_DEBUG`

```
            start_ = CalculateEntryPoint(); // calculate medoid as enterpoint
            LOG_DEBUG(fmt::format("CalculateEntryPoint medoid node start...
```

[↑ Back to docs](vamana_alg_cppm_docs.md)

### `LOG_TRACE`

```
        if (num_frozen_pts_ > 0) {
            LOG_TRACE(fmt::format("init node start_ = {}", start_));
            start_ = max_points_; // start fro...
```

[↑ Back to docs](vamana_alg_cppm_docs.md)

### `LabelType`

```

export template <typename VectorDataType, typename LabelType, MetricType metric>
class MemVamana {
```

[↑ Back to docs](vamana_alg_cppm_docs.md)

### `License`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](vamana_alg_cppm_docs.md)

### `Licensed`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](vamana_alg_cppm_docs.md)

### `Lindex`

```

    void SearchForPointAndPrune(size_t location, u32 Lindex, std::vector<size_t> &pruned_list, InMemQueryScratch *scratch) {
        std::vector<size...
```

[↑ Back to docs](vamana_alg_cppm_docs.md)

### `Link`

```

        Link(); // build vamana graph in 2 rounds

```

[↑ Back to docs](vamana_alg_cppm_docs.md)

### `Load`

```

    static std::unique_ptr<This> Load(LocalFileHandle &file_handle) {}

```

[↑ Back to docs](vamana_alg_cppm_docs.md)

### `LocalFileHandle`

```

    void Save(LocalFileHandle &file_handle) {
        // graph_store_.Save(file_handler, nd_ + num_frozen_pts_, num_frozen_pts_, start_);
```

[↑ Back to docs](vamana_alg_cppm_docs.md)

### `Lsize`

```
    std::pair<u32, u32>
    IterateToFixedPoint(InMemQueryScratch *scratch, const u32 Lsize, std::vector<size_t> &init_ids, bool search_invocations = ...
```

[↑ Back to docs](vamana_alg_cppm_docs.md)

### `labels`

```

    void Build(LocalFileHandle &data_file_handle, size_t num_points, std::vector<LabelType> &labels) {
        // https://github.com/microsoft/DiskAN...
```

[↑ Back to docs](vamana_alg_cppm_docs.md)

### `language`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](vamana_alg_cppm_docs.md)

### `law`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](vamana_alg_cppm_docs.md)

### `licenses`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](vamana_alg_cppm_docs.md)

### `limitations`

```
// See the License for the specific language governing permissions and
// limitations under the License.

```

[↑ Back to docs](vamana_alg_cppm_docs.md)

### `list`

```
            size_t node = visit_order[node_ctr];
            // Avoid the case where the first Prune node is exactly start_ resulting in a pruned_list...
```

[↑ Back to docs](vamana_alg_cppm_docs.md)

### `load`

```

        // load data
        this->nd_ = num_points;
```

[↑ Back to docs](vamana_alg_cppm_docs.md)

### `local_file_handle`

```
import :index_base;
import :local_file_handle;
import :infinity_exception;
```

[↑ Back to docs](vamana_alg_cppm_docs.md)

### `location`

```
        for (size_t i = 0; i < nd_; i++) {
            tag_to_location_[labels[i]] = i;
            location_to_tag_[i] = labels[i];
```

[↑ Back to docs](vamana_alg_cppm_docs.md)

### `location_to_tag_`

```
            tag_to_location_[labels[i]] = i;
            location_to_tag_[i] = labels[i];
        }
```

[↑ Back to docs](vamana_alg_cppm_docs.md)

### `lock`

```
        max_points_ = point_num;
        locks_ = std::vector<std::mutex>(point_num);

```

[↑ Back to docs](vamana_alg_cppm_docs.md)

### `lock_guard`

```
            {
                std::lock_guard<std::mutex> guard(locks_[node]);
                graph_store_.SetNeighbours(node, pruned_list);
```

[↑ Back to docs](vamana_alg_cppm_docs.md)

### `locks_`

```
        max_points_ = point_num;
        locks_ = std::vector<std::mutex>(point_num);

```

[↑ Back to docs](vamana_alg_cppm_docs.md)

### `logger`

```

import :logger;
import :index_base;
```

[↑ Back to docs](vamana_alg_cppm_docs.md)

### `logical_type`

```

import logical_type;

```

[↑ Back to docs](vamana_alg_cppm_docs.md)


## M

### `MAX_POINTS_FOR_USING_BITSET`

```
        size_t total_num_points = max_points_ + num_frozen_pts_;
        const size_t MAX_POINTS_FOR_USING_BITSET = 10000000;                   // 10M...
```

[↑ Back to docs](vamana_alg_cppm_docs.md)

### `Make`

```

        data_store_ = DiskAnnMemDataStore<VectorDataType>::Make(point_num, dim, dist_metric);
        graph_store_ = DiskAnnMemGraphStore::Make(point...
```

[↑ Back to docs](vamana_alg_cppm_docs.md)

### `Maximum`

```
    // indexing parameters
    size_t maxc_ = 750; // Maximum number of candidate neighbours to be considered
    f32 alpha_ = 1.2f;  // alpha in Robu...
```

[↑ Back to docs](vamana_alg_cppm_docs.md)

### `MemVamana`

```
export template <typename VectorDataType, typename LabelType, MetricType metric>
class MemVamana {
public:
```

[↑ Back to docs](vamana_alg_cppm_docs.md)

### `Metric`

```

export template <typename VectorDataType, typename LabelType, MetricType metric>
class MemVamana {
```

[↑ Back to docs](vamana_alg_cppm_docs.md)

### `MetricType`

```

export template <typename VectorDataType, typename LabelType, MetricType metric>
class MemVamana {
```

[↑ Back to docs](vamana_alg_cppm_docs.md)

### `make_pair`

```

        return std::make_pair(hops, cmps);
    }
```

[↑ Back to docs](vamana_alg_cppm_docs.md)

### `manager`

```
        if (!query_scratch_.Empty()) {
            ScratchStoreManager<InMemQueryScratch> manager(query_scratch_);
            manager.Destroy();
```

[↑ Back to docs](vamana_alg_cppm_docs.md)

### `max`

```
    MemVamana(size_t L, size_t R, size_t dim, size_t point_num) : L_(L), R_(R), dim_(dim), nd_(point_num) {
        max_points_ = point_num;
        l...
```

[↑ Back to docs](vamana_alg_cppm_docs.md)

### `max_candidate_size`

```
        size_t range = this->R_;
        size_t max_candidate_size = this->maxc_;
        f32 alpha = this->alpha_;
```

[↑ Back to docs](vamana_alg_cppm_docs.md)

### `max_points_`

```
    MemVamana(size_t L, size_t R, size_t dim, size_t point_num) : L_(L), R_(R), dim_(dim), nd_(point_num) {
        max_points_ = point_num;
        l...
```

[↑ Back to docs](vamana_alg_cppm_docs.md)

### `maxc`

```
            u32 num_threads = 1; // single thread for now
            InitializeQueryScratch(num_threads + 5, L_, L_, R_, maxc_, data_store_.GetAligne...
```

[↑ Back to docs](vamana_alg_cppm_docs.md)

### `maxc_`

```
            u32 num_threads = 1; // single thread for now
            InitializeQueryScratch(num_threads + 5, L_, L_, R_, maxc_, data_store_.GetAligne...
```

[↑ Back to docs](vamana_alg_cppm_docs.md)

### `maximum`

```
    size_t nd_;         // number of data points
    size_t max_points_; // maximum number of data points
    // size_t aligned_dim_; // in data_store...
```

[↑ Back to docs](vamana_alg_cppm_docs.md)

### `may`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](vamana_alg_cppm_docs.md)

### `medoid`

```

        if (dynamic_index_ && num_frozen_pts_ == 0) { // init medoid as first frozen point
            num_frozen_pts_ = 1;
```

[↑ Back to docs](vamana_alg_cppm_docs.md)

### `metric`

```

export template <typename VectorDataType, typename LabelType, MetricType metric>
class MemVamana {
```

[↑ Back to docs](vamana_alg_cppm_docs.md)

### `microsoft`

```
    void Build(LocalFileHandle &data_file_handle, size_t num_points, std::vector<LabelType> &labels) {
        // https://github.com/microsoft/DiskANN...
```

[↑ Back to docs](vamana_alg_cppm_docs.md)

### `module`

```

module;

```

[↑ Back to docs](vamana_alg_cppm_docs.md)

### `move`

```
            this->max_points_ = std::exchange(other.max_points_, 0);
            this->locks_ = std::move(other.locks_);
            this->data_store_...
```

[↑ Back to docs](vamana_alg_cppm_docs.md)

### `mutex`

```
        max_points_ = point_num;
        locks_ = std::vector<std::mutex>(point_num);

```

[↑ Back to docs](vamana_alg_cppm_docs.md)


## N

### `Neighbor`

```
        std::vector<size_t> visit_order;
        // std::vector<Neighbor> pool, tmp;
        // std::unordered_set<size_t> visited;
```

[↑ Back to docs](vamana_alg_cppm_docs.md)

### `NeighborPriorityQueue`

```
        std::vector<Neighbor> &expanded_nodes = scratch->Pool();
        NeighborPriorityQueue &best_l_nodes = scratch->BestLNodes();
        best_l_n...
```

[↑ Back to docs](vamana_alg_cppm_docs.md)

### `namespace`

```

namespace infinity {

```

[↑ Back to docs](vamana_alg_cppm_docs.md)

### `nbr`

```

                for (auto cur_nbr : graph_store_.GetNeighbours(node)) {
                    if (dummy_visited.find(cur_nbr) == dummy_visited.end() &&...
```

[↑ Back to docs](vamana_alg_cppm_docs.md)

### `nbrs`

```
                locks_[n].lock();
                auto nbrs = graph_store_.GetNeighbours(n);
                locks_[n].unlock();
```

[↑ Back to docs](vamana_alg_cppm_docs.md)

### `nd_`

```

    MemVamana(size_t L, size_t R, size_t dim, size_t point_num) : L_(L), R_(R), dim_(dim), nd_(point_num) {
        max_points_ = point_num;
```

[↑ Back to docs](vamana_alg_cppm_docs.md)

### `necessary`

```
        // https://github.com/microsoft/DiskANN/issues/53
        // graph initialization not be necessary if you shuffle the data before building it
...
```

[↑ Back to docs](vamana_alg_cppm_docs.md)

### `neighbor`

```
                std::vector<Neighbor> dummy_pool(0);
                std::vector<size_t> new_out_neighbors;

```

[↑ Back to docs](vamana_alg_cppm_docs.md)

### `neighbors`

```
                std::vector<Neighbor> dummy_pool(0);
                std::vector<size_t> new_out_neighbors;

```

[↑ Back to docs](vamana_alg_cppm_docs.md)

### `neighbours`

```
    // indexing parameters
    size_t maxc_ = 750; // Maximum number of candidate neighbours to be considered
    f32 alpha_ = 1.2f;  // alpha in Robu...
```

[↑ Back to docs](vamana_alg_cppm_docs.md)

### `new`

```
            // LOG_TRACE(fmt::format("start_: {}, Link node: {}",start_, node));
            ScratchStoreManager<InMemQueryScratch> manager(query_scra...
```

[↑ Back to docs](vamana_alg_cppm_docs.md)

### `new_out_neighbors`

```
                std::vector<Neighbor> dummy_pool(0);
                std::vector<size_t> new_out_neighbors;

```

[↑ Back to docs](vamana_alg_cppm_docs.md)

### `node`

```
        if (num_frozen_pts_ > 0) {
            LOG_TRACE(fmt::format("init node start_ = {}", start_));
            start_ = max_points_; // start fro...
```

[↑ Back to docs](vamana_alg_cppm_docs.md)

### `node_ctr`

```

        for (size_t node_ctr = 0; node_ctr < visit_order.size(); node_ctr++) {
            size_t node = visit_order[node_ctr];
```

[↑ Back to docs](vamana_alg_cppm_docs.md)

### `nodes`

```

            // add the reverse edge of the nodes in pruned_list to node
            InterInsert(node, pruned_list, scratch);
```

[↑ Back to docs](vamana_alg_cppm_docs.md)

### `none`

```
            size_t node = visit_order[node_ctr];
            // Avoid the case where the first Prune node is exactly start_ resulting in a pruned_list...
```

[↑ Back to docs](vamana_alg_cppm_docs.md)

### `not`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](vamana_alg_cppm_docs.md)

### `now`

```
        } else {
            UnrecoverableError("vamana_alg::MemVamana(): Unknown Metric type!");
        }
```

[↑ Back to docs](vamana_alg_cppm_docs.md)

### `nullptr`

```
                     InMemQueryScratch *scratch,
                     std::unordered_set<size_t> *delete_set_ptr = nullptr) {
        if (pool.size() ...
```

[↑ Back to docs](vamana_alg_cppm_docs.md)

### `num_frozen_pts_`

```

        if (dynamic_index_ && num_frozen_pts_ == 0) { // init medoid as first frozen point
            num_frozen_pts_ = 1;
```

[↑ Back to docs](vamana_alg_cppm_docs.md)

### `num_points`

```

    void Build(LocalFileHandle &data_file_handle, size_t num_points, std::vector<LabelType> &labels) {
        // https://github.com/microsoft/DiskAN...
```

[↑ Back to docs](vamana_alg_cppm_docs.md)

### `num_rnds_`

```
    u32 indexingThreads_ = 1; // number of threads for indexing
    // size_t num_rnds_ = 2; // number of rounds in index building

```

[↑ Back to docs](vamana_alg_cppm_docs.md)

### `num_threads`

```
        if (query_scratch_.Size() == 0) {
            u32 num_threads = 1; // single thread for now
            InitializeQueryScratch(num_threads + 5...
```

[↑ Back to docs](vamana_alg_cppm_docs.md)

### `number`

```
        if (labels.size() != nd_) {
            UnrecoverableError("vamana_alg::Build(): Wrong number of labels!");
        }
```

[↑ Back to docs](vamana_alg_cppm_docs.md)

### `numeric_limits`

```
                size_t ids[] = {(size_t)id};
                f32 distances[] = {std::numeric_limits<f32>::max()};
                data_store_.GetDista...
```

[↑ Back to docs](vamana_alg_cppm_docs.md)


## O

### `OccludeFactor`

```
        }
        std::vector<f32> &occlude_factor = scratch->OccludeFactor();
        occlude_factor.clear();
```

[↑ Back to docs](vamana_alg_cppm_docs.md)

### `OccludeList`

```

        OccludeList(location, pool, alpha, range, max_candidate_size, pruned_list, scratch);
        assert(pruned_list.size() <= range);
```

[↑ Back to docs](vamana_alg_cppm_docs.md)

### `obtain`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](vamana_alg_cppm_docs.md)

### `occlude`

```
        }
        std::vector<f32> &occlude_factor = scratch->OccludeFactor();
        occlude_factor.clear();
```

[↑ Back to docs](vamana_alg_cppm_docs.md)

### `occlude_factor`

```
        }
        std::vector<f32> &occlude_factor = scratch->OccludeFactor();
        occlude_factor.clear();
```

[↑ Back to docs](vamana_alg_cppm_docs.md)

### `operator`

```
        : L_(std::exchange(other.L_, 0)), R_(std::exchange(other.R_, 0)), dim_(std::exchange(other.dim_, 0)), nd_(std::exchange(other.nd_, 0)) {}
    ...
```

[↑ Back to docs](vamana_alg_cppm_docs.md)

### `org`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](vamana_alg_cppm_docs.md)

### `other`

```
    MemVamana() : L_(0), R_(0) {}
    MemVamana(This &&other)
        : L_(std::exchange(other.L_, 0)), R_(std::exchange(other.R_, 0)), dim_(std::exch...
```

[↑ Back to docs](vamana_alg_cppm_docs.md)


## P

### `Per`

```
    std::unordered_map<size_t, LabelType> location_to_tag_;
    std::vector<std::mutex> locks_; // Per node lock

```

[↑ Back to docs](vamana_alg_cppm_docs.md)

### `Pool`

```

        auto &pool = scratch->Pool();              // pool is the expanded list of IterateToFixedPoint()
        for (size_t i = 0; i < pool.size(); ...
```

[↑ Back to docs](vamana_alg_cppm_docs.md)

### `PopulateData`

```
        this->nd_ = num_points;
        data_store_.PopulateData(data_file_handle, num_points);

```

[↑ Back to docs](vamana_alg_cppm_docs.md)

### `PreprocessQuery`

```
        VectorDataType *aligned_query = scratch->AlignedQuery();
        data_store_.PreprocessQuery(aligned_query, scratch);
        assert(expanded_...
```

[↑ Back to docs](vamana_alg_cppm_docs.md)

### `Prune`

```
            size_t node = visit_order[node_ctr];
            // Avoid the case where the first Prune node is exactly start_ resulting in a pruned_list...
```

[↑ Back to docs](vamana_alg_cppm_docs.md)

### `PruneNeighbors`

```
                }
                PruneNeighbors(node, dummy_pool, new_out_neighbors, scratch);

```

[↑ Back to docs](vamana_alg_cppm_docs.md)

### `Push`

```
            auto scratch = new InMemQueryScratch(search_l, indexing_l, r, maxc, dim, data_store_.GetAlignedDim(), data_store_.GetAlignmentFactor());
 ...
```

[↑ Back to docs](vamana_alg_cppm_docs.md)

### `pair`

```
    // abtain search path of location starting from init_ids
    std::pair<u32, u32>
    IterateToFixedPoint(InMemQueryScratch *scratch, const u32 Lsi...
```

[↑ Back to docs](vamana_alg_cppm_docs.md)

### `parameters`

```

    // indexing parameters
    size_t maxc_ = 750; // Maximum number of candidate neighbours to be considered
```

[↑ Back to docs](vamana_alg_cppm_docs.md)

### `path`

```
    // used in SearchForPointAndPrune()
    // abtain search path of location starting from init_ids
    std::pair<u32, u32>
```

[↑ Back to docs](vamana_alg_cppm_docs.md)

### `permissions`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](vamana_alg_cppm_docs.md)

### `point`

```

    MemVamana(size_t L, size_t R, size_t dim, size_t point_num) : L_(L), R_(R), dim_(dim), nd_(point_num) {
        max_points_ = point_num;
```

[↑ Back to docs](vamana_alg_cppm_docs.md)

### `point_num`

```

    MemVamana(size_t L, size_t R, size_t dim, size_t point_num) : L_(L), R_(R), dim_(dim), nd_(point_num) {
        max_points_ = point_num;
```

[↑ Back to docs](vamana_alg_cppm_docs.md)

### `points`

```
    MemVamana(size_t L, size_t R, size_t dim, size_t point_num) : L_(L), R_(R), dim_(dim), nd_(point_num) {
        max_points_ = point_num;
        l...
```

[↑ Back to docs](vamana_alg_cppm_docs.md)

### `pool`

```
        std::vector<size_t> visit_order;
        // std::vector<Neighbor> pool, tmp;
        // std::unordered_set<size_t> visited;
```

[↑ Back to docs](vamana_alg_cppm_docs.md)

### `private`

```

private:
    void BuildWithDataPopulated(std::vector<LabelType> &labels) {
```

[↑ Back to docs](vamana_alg_cppm_docs.md)

### `prune_allowed`

```

                    // bool prune_allowed = true;
                    f32 djk = data_store_.GetDistance(iter2->id, iter->id);
```

[↑ Back to docs](vamana_alg_cppm_docs.md)

### `prune_needed`

```
            std::vector<size_t> copy_of_neighbors;
            bool prune_needed = false;
            {
```

[↑ Back to docs](vamana_alg_cppm_docs.md)

### `pruned_list`

```
            size_t node = visit_order[node_ctr];
            // Avoid the case where the first Prune node is exactly start_ resulting in a pruned_list...
```

[↑ Back to docs](vamana_alg_cppm_docs.md)

### `public`

```
class MemVamana {
public:
    using This = MemVamana<VectorDataType, LabelType, metric>;
```

[↑ Back to docs](vamana_alg_cppm_docs.md)

### `push_back`

```
                    if (is_not_visited(id)) {
                        id_scratch.push_back(id); // add neighbors of expanded node
                    ...
```

[↑ Back to docs](vamana_alg_cppm_docs.md)


## Q

### `query_scratch_`

```
    ~MemVamana() {
        if (!query_scratch_.Empty()) {
            ScratchStoreManager<InMemQueryScratch> manager(query_scratch_);
```

[↑ Back to docs](vamana_alg_cppm_docs.md)

### `queue`

```

        // add initial nodes to the best candiates queue
        for (auto id : init_ids) {
```

[↑ Back to docs](vamana_alg_cppm_docs.md)


## R

### `Reserve`

```
        NeighborPriorityQueue &best_l_nodes = scratch->BestLNodes();
        best_l_nodes.Reserve(Lsize);
        std::unordered_set<u32> &inserted_in...
```

[↑ Back to docs](vamana_alg_cppm_docs.md)

### `RobustPrune`

```
    size_t maxc_ = 750; // Maximum number of candidate neighbours to be considered
    f32 alpha_ = 1.2f;  // alpha in RobustPrune
    ConcurrentQueue...
```

[↑ Back to docs](vamana_alg_cppm_docs.md)

### `range`

```
    void PruneNeighbors(size_t location, std::vector<Neighbor> &pool, std::vector<size_t> &pruned_list, InMemQueryScratch *scratch) {
        size_t r...
```

[↑ Back to docs](vamana_alg_cppm_docs.md)

### `reach`

```

        // saturate graph: sample extra points from the pool to reach the desired degree
        if (saturate_graph_ && alpha > 1) {
```

[↑ Back to docs](vamana_alg_cppm_docs.md)

### `remove`

```
        auto &pool = scratch->Pool();              // pool is the expanded list of IterateToFixedPoint()
        for (size_t i = 0; i < pool.size(); i...
```

[↑ Back to docs](vamana_alg_cppm_docs.md)

### `required`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](vamana_alg_cppm_docs.md)

### `reserve`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](vamana_alg_cppm_docs.md)

### `reserved`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](vamana_alg_cppm_docs.md)

### `resize`

```
        // std::unordered_set<size_t> visited;
        visit_order.resize(nd_ + num_frozen_pts_);
        std::iota(visit_order.begin(), visit_order.b...
```

[↑ Back to docs](vamana_alg_cppm_docs.md)

### `resize_size`

```
            if (inserted_into_pool_bs.size() < total_num_points) {
                size_t resize_size = 2 * total_num_points > MAX_POINTS_FOR_USING_BI...
```

[↑ Back to docs](vamana_alg_cppm_docs.md)

### `result`

```
import :infinity_exception;
import :knn_result_handler;
import :diskann_mem_data_store;
```

[↑ Back to docs](vamana_alg_cppm_docs.md)

### `resulting`

```
            size_t node = visit_order[node_ctr];
            // Avoid the case where the first Prune node is exactly start_ resulting in a pruned_list...
```

[↑ Back to docs](vamana_alg_cppm_docs.md)

### `ret`

```
        }
        return *this;
    }
```

[↑ Back to docs](vamana_alg_cppm_docs.md)

### `return`

```
        }
        return *this;
    }
```

[↑ Back to docs](vamana_alg_cppm_docs.md)

### `reverse`

```

            // add the reverse edge of the nodes in pruned_list to node
            InterInsert(node, pruned_list, scratch);
```

[↑ Back to docs](vamana_alg_cppm_docs.md)

### `rights`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](vamana_alg_cppm_docs.md)

### `rounds`

```

        Link(); // build vamana graph in 2 rounds

```

[↑ Back to docs](vamana_alg_cppm_docs.md)


## S

### `Save`

```

    void Save(LocalFileHandle &file_handle) {
        // graph_store_.Save(file_handler, nd_ + num_frozen_pts_, num_frozen_pts_, start_);
```

[↑ Back to docs](vamana_alg_cppm_docs.md)

### `SaveGraph`

```

    void SaveGraph(LocalFileHandle &file_handle) { graph_store_.Save(file_handle, nd_ + num_frozen_pts_, num_frozen_pts_, start_); }

```

[↑ Back to docs](vamana_alg_cppm_docs.md)

### `SaveLabels`

```
        // data_store_.Save(file_handler);
        // SaveLabels(file_handler);
    }
```

[↑ Back to docs](vamana_alg_cppm_docs.md)

### `ScratchSpace`

```
            ScratchStoreManager<InMemQueryScratch> manager(query_scratch_); // get new scratch
            auto scratch = manager.ScratchSpace();
    ...
```

[↑ Back to docs](vamana_alg_cppm_docs.md)

### `ScratchStoreManager`

```
        if (!query_scratch_.Empty()) {
            ScratchStoreManager<InMemQueryScratch> manager(query_scratch_);
            manager.Destroy();
```

[↑ Back to docs](vamana_alg_cppm_docs.md)

### `SearchForPointAndPrune`

```
            std::vector<size_t> pruned_list;
            SearchForPointAndPrune(node, L_, pruned_list, scratch);
            assert(pruned_list.size()...
```

[↑ Back to docs](vamana_alg_cppm_docs.md)

### `See`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](vamana_alg_cppm_docs.md)

### `SetNeighbours`

```
                std::lock_guard<std::mutex> guard(locks_[node]);
                graph_store_.SetNeighbours(node, pruned_list);
                assert...
```

[↑ Back to docs](vamana_alg_cppm_docs.md)

### `Size`

```

    size_t GetSizeInBytes() const {}

```

[↑ Back to docs](vamana_alg_cppm_docs.md)

### `sample`

```

        // saturate graph: sample extra points from the pool to reach the desired degree
        if (saturate_graph_ && alpha > 1) {
```

[↑ Back to docs](vamana_alg_cppm_docs.md)

### `saturate`

```

        // saturate graph: sample extra points from the pool to reach the desired degree
        if (saturate_graph_ && alpha > 1) {
```

[↑ Back to docs](vamana_alg_cppm_docs.md)

### `saturate_graph_`

```
        // saturate graph: sample extra points from the pool to reach the desired degree
        if (saturate_graph_ && alpha > 1) {
            for (...
```

[↑ Back to docs](vamana_alg_cppm_docs.md)

### `scratch`

```
    ~MemVamana() {
        if (!query_scratch_.Empty()) {
            ScratchStoreManager<InMemQueryScratch> manager(query_scratch_);
```

[↑ Back to docs](vamana_alg_cppm_docs.md)

### `search`

```
private:
    void InitializeQueryScratch(u32 num_threads, u32 search_l, u32 indexing_l, u32 r, u32 maxc, u32 dim) {
        for (u32 i = 0; i < num_th...
```

[↑ Back to docs](vamana_alg_cppm_docs.md)

### `search_invocations`

```
    std::pair<u32, u32>
    IterateToFixedPoint(InMemQueryScratch *scratch, const u32 Lsize, std::vector<size_t> &init_ids, bool search_invocations = ...
```

[↑ Back to docs](vamana_alg_cppm_docs.md)

### `search_l`

```
private:
    void InitializeQueryScratch(u32 num_threads, u32 search_l, u32 indexing_l, u32 r, u32 maxc, u32 dim) {
        for (u32 i = 0; i < num_th...
```

[↑ Back to docs](vamana_alg_cppm_docs.md)

### `self`

```
        auto &pool = scratch->Pool();              // pool is the expanded list of IterateToFixedPoint()
        for (size_t i = 0; i < pool.size(); i...
```

[↑ Back to docs](vamana_alg_cppm_docs.md)

### `shuffle`

```
        // https://github.com/microsoft/DiskANN/issues/53
        // graph initialization not be necessary if you shuffle the data before building it
...
```

[↑ Back to docs](vamana_alg_cppm_docs.md)

### `single`

```
        if (query_scratch_.Size() == 0) {
            u32 num_threads = 1; // single thread for now
            InitializeQueryScratch(num_threads + 5...
```

[↑ Back to docs](vamana_alg_cppm_docs.md)

### `size`

```

    MemVamana(size_t L, size_t R, size_t dim, size_t point_num) : L_(L), R_(R), dim_(dim), nd_(point_num) {
        max_points_ = point_num;
```

[↑ Back to docs](vamana_alg_cppm_docs.md)

### `size_t`

```

    MemVamana(size_t L, size_t R, size_t dim, size_t point_num) : L_(L), R_(R), dim_(dim), nd_(point_num) {
        max_points_ = point_num;
```

[↑ Back to docs](vamana_alg_cppm_docs.md)

### `small`

```
        const size_t MAX_POINTS_FOR_USING_BITSET = 10000000;                   // 10M points for using bitset
        bool fast_iterate = (total_num_p...
```

[↑ Back to docs](vamana_alg_cppm_docs.md)

### `software`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](vamana_alg_cppm_docs.md)

### `sort`

```

        std::sort(pool.begin(), pool.end());
        pruned_list.clear();
```

[↑ Back to docs](vamana_alg_cppm_docs.md)

### `specific`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](vamana_alg_cppm_docs.md)

### `src_pool`

```
        const size_t range = this->R_;
        const auto &src_pool = pruned_list;
        assert(!src_pool.empty());
```

[↑ Back to docs](vamana_alg_cppm_docs.md)

### `start`

```
    void Save(LocalFileHandle &file_handle) {
        // graph_store_.Save(file_handler, nd_ + num_frozen_pts_, num_frozen_pts_, start_);
        // d...
```

[↑ Back to docs](vamana_alg_cppm_docs.md)

### `start_`

```
    void Save(LocalFileHandle &file_handle) {
        // graph_store_.Save(file_handler, nd_ + num_frozen_pts_, num_frozen_pts_, start_);
        // d...
```

[↑ Back to docs](vamana_alg_cppm_docs.md)

### `starting`

```
    // used in SearchForPointAndPrune()
    // abtain search path of location starting from init_ids
    std::pair<u32, u32>
```

[↑ Back to docs](vamana_alg_cppm_docs.md)

### `static`

```

    static This Make(size_t L, size_t R, size_t dim, size_t point_num) {
        This ret(L, R, dim, point_num);
```

[↑ Back to docs](vamana_alg_cppm_docs.md)

### `std`

```

import std;
import third_party;
```

[↑ Back to docs](vamana_alg_cppm_docs.md)


## T

### `This`

```
public:
    using This = MemVamana<VectorDataType, LabelType, metric>;
    using InMemQueryScratch = InMemQueryScratch<VectorDataType>;
```

[↑ Back to docs](vamana_alg_cppm_docs.md)

### `tag_to_location_`

```
        for (size_t i = 0; i < nd_; i++) {
            tag_to_location_[labels[i]] = i;
            location_to_tag_[i] = labels[i];
```

[↑ Back to docs](vamana_alg_cppm_docs.md)

### `template`

```

export template <typename VectorDataType, typename LabelType, MetricType metric>
class MemVamana {
```

[↑ Back to docs](vamana_alg_cppm_docs.md)

### `the`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](vamana_alg_cppm_docs.md)

### `third_party`

```
import std;
import third_party;

```

[↑ Back to docs](vamana_alg_cppm_docs.md)

### `this`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](vamana_alg_cppm_docs.md)

### `thread`

```
        if (query_scratch_.Size() == 0) {
            u32 num_threads = 1; // single thread for now
            InitializeQueryScratch(num_threads + 5...
```

[↑ Back to docs](vamana_alg_cppm_docs.md)

### `threads`

```
        if (query_scratch_.Size() == 0) {
            u32 num_threads = 1; // single thread for now
            InitializeQueryScratch(num_threads + 5...
```

[↑ Back to docs](vamana_alg_cppm_docs.md)

### `tmp`

```
        std::vector<size_t> visit_order;
        // std::vector<Neighbor> pool, tmp;
        // std::unordered_set<size_t> visited;
```

[↑ Back to docs](vamana_alg_cppm_docs.md)

### `total_num_points`

```

        size_t total_num_points = max_points_ + num_frozen_pts_;
        const size_t MAX_POINTS_FOR_USING_BITSET = 10000000;                   // 10...
```

[↑ Back to docs](vamana_alg_cppm_docs.md)

### `true`

```

        has_built_ = true;
    }
```

[↑ Back to docs](vamana_alg_cppm_docs.md)

### `turn`

```
        }
        return *this;
    }
```

[↑ Back to docs](vamana_alg_cppm_docs.md)

### `type`

```

import logical_type;

```

[↑ Back to docs](vamana_alg_cppm_docs.md)

### `typename`

```

export template <typename VectorDataType, typename LabelType, MetricType metric>
class MemVamana {
```

[↑ Back to docs](vamana_alg_cppm_docs.md)


## U

### `Unknown`

```
        } else {
            UnrecoverableError("vamana_alg::MemVamana(): Unknown Metric type!");
        }
```

[↑ Back to docs](vamana_alg_cppm_docs.md)

### `Unless`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](vamana_alg_cppm_docs.md)

### `UnrecoverableError`

```
        } else {
            UnrecoverableError("vamana_alg::MemVamana(): Unknown Metric type!");
        }
```

[↑ Back to docs](vamana_alg_cppm_docs.md)

### `Update`

```

                // Update occlude factor for points from iter+1 to pool.end()
                for (auto iter2 = iter + 1; iter2 != pool.end(); iter2+...
```

[↑ Back to docs](vamana_alg_cppm_docs.md)

### `u32`

```
        if (query_scratch_.Size() == 0) {
            u32 num_threads = 1; // single thread for now
            InitializeQueryScratch(num_threads + 5...
```

[↑ Back to docs](vamana_alg_cppm_docs.md)

### `under`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](vamana_alg_cppm_docs.md)

### `unexpanded`

```
            auto n = nbr.id;
            // std::cout<<"closest unexpanded node: "<<n<<std::endl;

```

[↑ Back to docs](vamana_alg_cppm_docs.md)

### `unique_ptr`

```

    static std::unique_ptr<This> Load(LocalFileHandle &file_handle) {}

```

[↑ Back to docs](vamana_alg_cppm_docs.md)

### `unlock`

```
                auto nbrs = graph_store_.GetNeighbours(n);
                locks_[n].unlock();
                for (auto id : nbrs) {
```

[↑ Back to docs](vamana_alg_cppm_docs.md)

### `unordered_map`

```
    size_t start_;                    // enterpoint
    std::unordered_map<LabelType, size_t> tag_to_location_;
    std::unordered_map<size_t, LabelTy...
```

[↑ Back to docs](vamana_alg_cppm_docs.md)

### `unordered_set`

```
        // std::vector<Neighbor> pool, tmp;
        // std::unordered_set<size_t> visited;
        visit_order.resize(nd_ + num_frozen_pts_);
```

[↑ Back to docs](vamana_alg_cppm_docs.md)

### `use`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](vamana_alg_cppm_docs.md)

### `use_filters`

```

    bool saturate_graph_ = true; // whether to saturate the graph, is true when use_filters is false
    bool has_built_ = false;
```

[↑ Back to docs](vamana_alg_cppm_docs.md)

### `used`

```

    // used in SearchForPointAndPrune()
    // abtain search path of location starting from init_ids
```

[↑ Back to docs](vamana_alg_cppm_docs.md)

### `using`

```
public:
    using This = MemVamana<VectorDataType, LabelType, metric>;
    using InMemQueryScratch = InMemQueryScratch<VectorDataType>;
```

[↑ Back to docs](vamana_alg_cppm_docs.md)


## V

### `VamanaStore`

```

    // VamanaStore vamana_store_;
    size_t dim_;
```

[↑ Back to docs](vamana_alg_cppm_docs.md)

### `VectorDataType`

```

export template <typename VectorDataType, typename LabelType, MetricType metric>
class MemVamana {
```

[↑ Back to docs](vamana_alg_cppm_docs.md)

### `Version`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](vamana_alg_cppm_docs.md)

### `vamana`

```

export module infinity_core:vamana_alg;

```

[↑ Back to docs](vamana_alg_cppm_docs.md)

### `vamana_alg`

```

export module infinity_core:vamana_alg;

```

[↑ Back to docs](vamana_alg_cppm_docs.md)

### `vamana_store_`

```

    // VamanaStore vamana_store_;
    size_t dim_;
```

[↑ Back to docs](vamana_alg_cppm_docs.md)

### `vector`

```
        max_points_ = point_num;
        locks_ = std::vector<std::mutex>(point_num);

```

[↑ Back to docs](vamana_alg_cppm_docs.md)

### `vertex`

```
    size_t L_; // candidates list size when building
    size_t R_; // max degree of a vertex

```

[↑ Back to docs](vamana_alg_cppm_docs.md)

### `visit_order`

```
    void Link() {
        std::vector<size_t> visit_order;
        // std::vector<Neighbor> pool, tmp;
```

[↑ Back to docs](vamana_alg_cppm_docs.md)

### `visited`

```
        // std::vector<Neighbor> pool, tmp;
        // std::unordered_set<size_t> visited;
        visit_order.resize(nd_ + num_frozen_pts_);
```

[↑ Back to docs](vamana_alg_cppm_docs.md)

### `void`

```

    void Save(LocalFileHandle &file_handle) {
        // graph_store_.Save(file_handler, nd_ + num_frozen_pts_, num_frozen_pts_, start_);
```

[↑ Back to docs](vamana_alg_cppm_docs.md)


## W

### `WARRANTIES`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](vamana_alg_cppm_docs.md)

### `WITHOUT`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](vamana_alg_cppm_docs.md)

### `Wrong`

```
        if (labels.size() != nd_) {
            UnrecoverableError("vamana_alg::Build(): Wrong number of labels!");
        }
```

[↑ Back to docs](vamana_alg_cppm_docs.md)

### `when`

```
private:
    size_t L_; // candidates list size when building
    size_t R_; // max degree of a vertex
```

[↑ Back to docs](vamana_alg_cppm_docs.md)

### `where`

```
            size_t node = visit_order[node_ctr];
            // Avoid the case where the first Prune node is exactly start_ resulting in a pruned_list...
```

[↑ Back to docs](vamana_alg_cppm_docs.md)

### `whether`

```

    bool saturate_graph_ = true; // whether to saturate the graph, is true when use_filters is false
    bool has_built_ = false;
```

[↑ Back to docs](vamana_alg_cppm_docs.md)

### `while`

```
        // Gready search
        while (best_l_nodes.HasUnexpandedNode()) {
            auto nbr = best_l_nodes.ClosestUnexpanded();
```

[↑ Back to docs](vamana_alg_cppm_docs.md)

### `with`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](vamana_alg_cppm_docs.md)

### `writing`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](vamana_alg_cppm_docs.md)

### `www`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](vamana_alg_cppm_docs.md)


## Y

### `You`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](vamana_alg_cppm_docs.md)

### `you`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](vamana_alg_cppm_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
