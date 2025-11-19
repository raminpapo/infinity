# Keywords Index: pq_flash_index.cppm

**Source:** `src/storage/knn_index/knn_diskann/pq_flash_index.cppm`
**Total Keywords:** 500

---


## A

### `ANY`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](pq_flash_index_cppm_docs.md)

### `AggregateCoords`

```
        auto compute_dists = [this, pq_coord_scratch, pq_dists](const size_t *ids, const size_t n_ids, f32 *dists_out) {
            AggregateCoords(i...
```

[↑ Back to docs](pq_flash_index_cppm_docs.md)

### `AlignedFileReader`

```
public:
    PqFlashIndex(std::unique_ptr<AlignedFileReader> &fileReader, DiskAnnMetricType metric, u64 data_dim, u64 num_points, u64 num_pq_chunks)
  ...
```

[↑ Back to docs](pq_flash_index_cppm_docs.md)

### `AlignedFree`

```
        if (this->centroid_data_ != nullptr) {
            AlignedFree((void *)this->centroid_data_.get());
        }
```

[↑ Back to docs](pq_flash_index_cppm_docs.md)

### `AlignedQueryT`

```
        f32 query_norm = 0;
        VectorDataType *aligned_query_T = query_scratch->AlignedQueryT();
        f32 *query_float = pq_query_scratch->ali...
```

[↑ Back to docs](pq_flash_index_cppm_docs.md)

### `AlignedRead`

```
        frontier_nhoods.reserve(2 * beam_width);
        std::vector<AlignedRead> frontier_read_reqs;
        frontier_read_reqs.reserve(2 * beam_widt...
```

[↑ Back to docs](pq_flash_index_cppm_docs.md)

### `All`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](pq_flash_index_cppm_docs.md)

### `AllocAligned`

```
        char *tmp_coord_cache_ptr = nullptr;
        AllocAligned((void **)&tmp_coord_cache_ptr, coord_cache_buf_len * sizeof(VectorDataType), 8 * siz...
```

[↑ Back to docs](pq_flash_index_cppm_docs.md)

### `Apache`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](pq_flash_index_cppm_docs.md)

### `add`

```
        // cosine: normalize the query
        // IP: normalize the first d-1 dims, and add a 0 for last dim, convert MIPS to L2 search
        if (me...
```

[↑ Back to docs](pq_flash_index_cppm_docs.md)

### `aggregate`

```
                            this->n_chunks_,
                            pq_coord_scratch); // aggregate pq compressed coords of ids into pq_coord_scr...
```

[↑ Back to docs](pq_flash_index_cppm_docs.md)

### `agreed`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](pq_flash_index_cppm_docs.md)

### `aligned`

```
        : data_dim_(data_dim), num_points_(num_points), n_chunks_(num_pq_chunks), metric_(metric), reader_(std::move(fileReader)) {
        this->alig...
```

[↑ Back to docs](pq_flash_index_cppm_docs.md)

### `aligned_dim_`

```
        : data_dim_(data_dim), num_points_(num_points), n_chunks_(num_pq_chunks), metric_(metric), reader_(std::move(fileReader)) {
        this->alig...
```

[↑ Back to docs](pq_flash_index_cppm_docs.md)

### `aligned_dist_scratch_`

```
        // query <-> neighbor list
        f32 *dist_scratch = pq_query_scratch->aligned_dist_scratch_;
        u8 *pq_coord_scratch = pq_query_scratc...
```

[↑ Back to docs](pq_flash_index_cppm_docs.md)

### `aligned_pq_coord_scratch_`

```
        f32 *dist_scratch = pq_query_scratch->aligned_dist_scratch_;
        u8 *pq_coord_scratch = pq_query_scratch->aligned_pq_coord_scratch_;

```

[↑ Back to docs](pq_flash_index_cppm_docs.md)

### `aligned_pqtable_dist_scratch_`

```
        f32 *pq_dists =
            pq_query_scratch->aligned_pqtable_dist_scratch_;        // pq_dists stores query to each PQ chunk centers distance...
```

[↑ Back to docs](pq_flash_index_cppm_docs.md)

### `aligned_query_float_`

```
        VectorDataType *aligned_query_T = query_scratch->AlignedQueryT();
        f32 *query_float = pq_query_scratch->aligned_query_float_;
        f...
```

[↑ Back to docs](pq_flash_index_cppm_docs.md)

### `all`

```

        // check if all nodes are cached or cur_level has no unexpaned nodes
        assert(node_set.size() + cur_level->size() == num_nodes_to_cache...
```

[↑ Back to docs](pq_flash_index_cppm_docs.md)

### `and`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](pq_flash_index_cppm_docs.md)

### `apache`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](pq_flash_index_cppm_docs.md)

### `applicable`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](pq_flash_index_cppm_docs.md)

### `are`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](pq_flash_index_cppm_docs.md)

### `assert`

```

#include <cassert>

```

[↑ Back to docs](pq_flash_index_cppm_docs.md)

### `async`

```

    void SetupThreadData(u64 nthreads, u64 visited_reserve = 4096, bool async = false) {
        if (async == true) {
```

[↑ Back to docs](pq_flash_index_cppm_docs.md)

### `auto`

```
    static std::unique_ptr<This> Make(DiskAnnMetricType metric, u64 data_dim, u64 num_points, u64 num_pq_chunks) {
        auto fileReader = AlignedFi...
```

[↑ Back to docs](pq_flash_index_cppm_docs.md)


## B

### `BASIS`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](pq_flash_index_cppm_docs.md)

### `BFS`

```
        }
        LOG_DEBUG(fmt::format("CacheBfsLevels(): Finish cached {} nodes in BFS {} level order", node_list.size(), lvl));
    }
```

[↑ Back to docs](pq_flash_index_cppm_docs.md)

### `BLOCK_SIZE`

```
            bool finish_flag = false;
            size_t BLOCK_SIZE = 1024;
            size_t nblocks = DivRoundUp(nodes_to_expand.size(), BLOCK_SIZE...
```

[↑ Back to docs](pq_flash_index_cppm_docs.md)

### `Beam`

```
    // Fourth step
    void CachedBeamSearch(const VectorDataType *query1,
                          const u64 k_search,
```

[↑ Back to docs](pq_flash_index_cppm_docs.md)

### `batch`

```

        // lamda to batch compute query<-> node distances in PQ space
        auto compute_dists = [this, pq_coord_scratch, pq_dists](const size_t *i...
```

[↑ Back to docs](pq_flash_index_cppm_docs.md)

### `beam`

```
                          f32 *distances,
                          const u64 beam_width,
                          const bool use_filter = false,
```

[↑ Back to docs](pq_flash_index_cppm_docs.md)

### `beam_width`

```
                          f32 *distances,
                          const u64 beam_width,
                          const bool use_filter = false,
```

[↑ Back to docs](pq_flash_index_cppm_docs.md)

### `been`

```

            // 4. process frontier nodes' nhoods which have been readed from disk
            for (auto &frontier_nhood : frontier_nhoods) {
```

[↑ Back to docs](pq_flash_index_cppm_docs.md)

### `begin`

```
            if (shuffle) {
                std::shuffle(nodes_to_expand.begin(), nodes_to_expand.end(), urng);
            } else {
```

[↑ Back to docs](pq_flash_index_cppm_docs.md)

### `best`

```

        // compute best medoid as the enter point of beam search
        size_t best_medoid = 0;
```

[↑ Back to docs](pq_flash_index_cppm_docs.md)

### `best_dist`

```
        size_t best_medoid = 0;
        f32 best_dist = std::numeric_limits<f32>::max();
        if (!use_filter) {
```

[↑ Back to docs](pq_flash_index_cppm_docs.md)

### `best_medoid`

```
        // compute best medoid as the enter point of beam search
        size_t best_medoid = 0;
        f32 best_dist = std::numeric_limits<f32>::max...
```

[↑ Back to docs](pq_flash_index_cppm_docs.md)

### `bfs`

```
    // Second step
    // nodes ids to cache in the bfs level order which starting from the medoids node
    void CacheBfsLevels(u64 num_nodes_to_cach...
```

[↑ Back to docs](pq_flash_index_cppm_docs.md)

### `bin`

```
    int Load(std::string index_prefix, u32 num_threads = 1) {
        std::string pq_table_bin = index_prefix + "/pq_pivot.bin";
        std::string p...
```

[↑ Back to docs](pq_flash_index_cppm_docs.md)

### `bind`

```

        // bind query scratch data
        std::unordered_set<size_t> &visited = query_scratch->visited_;
```

[↑ Back to docs](pq_flash_index_cppm_docs.md)

### `block`

```
            size_t BLOCK_SIZE = 1024;
            size_t nblocks = DivRoundUp(nodes_to_expand.size(), BLOCK_SIZE);
            for (size_t block = 0; ...
```

[↑ Back to docs](pq_flash_index_cppm_docs.md)

### `bool`

```
    // nodes ids to cache in the bfs level order which starting from the medoids node
    void CacheBfsLevels(u64 num_nodes_to_cache, std::vector<size...
```

[↑ Back to docs](pq_flash_index_cppm_docs.md)

### `break`

```
                    if (cur_level->size() == num_nodes_to_cache)
                        break;
                }
```

[↑ Back to docs](pq_flash_index_cppm_docs.md)

### `buf`

```
                std::vector<size_t> nodes_to_read;
                std::vector<VectorDataType *> coord_buffers(end - start, nullptr); // nullptr for n...
```

[↑ Back to docs](pq_flash_index_cppm_docs.md)

### `buffer`

```
                std::vector<size_t> nodes_to_read;
                std::vector<VectorDataType *> coord_buffers(end - start, nullptr); // nullptr for n...
```

[↑ Back to docs](pq_flash_index_cppm_docs.md)

### `buffers`

```
                std::vector<size_t> nodes_to_read;
                std::vector<VectorDataType *> coord_buffers(end - start, nullptr); // nullptr for n...
```

[↑ Back to docs](pq_flash_index_cppm_docs.md)

### `bytes`

```
                VectorDataType *node_fp_coords = OffsetToNodeCoords(node_disk_buf);
                memcpy(data_buf, node_fp_coords, disk_bytes_per_po...
```

[↑ Back to docs](pq_flash_index_cppm_docs.md)


## C

### `CONDITIONS`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](pq_flash_index_cppm_docs.md)

### `CacheBfsLevels`

```
    // nodes ids to cache in the bfs level order which starting from the medoids node
    void CacheBfsLevels(u64 num_nodes_to_cache, std::vector<size...
```

[↑ Back to docs](pq_flash_index_cppm_docs.md)

### `CachedBeamSearch`

```
    // Fourth step
    void CachedBeamSearch(const VectorDataType *query1,
                          const u64 k_search,
```

[↑ Back to docs](pq_flash_index_cppm_docs.md)

### `Close`

```
        if (this->load_flag_) {
            this->reader_->Close();
            ScratchStoreManager<SsdQueryScratch<VectorDataType>> manager(this->ssd...
```

[↑ Back to docs](pq_flash_index_cppm_docs.md)

### `ClosestUnexpanded`

```
                // expand beam_width nodes within one iteration
                auto nbr = retset.ClosestUnexpanded();
                num_seen++;
```

[↑ Back to docs](pq_flash_index_cppm_docs.md)

### `Compare`

```
            for (u64 cur_m = 0; cur_m < this->num_medoids_; cur_m++) {
                f32 cur_expanded_dist = dist_cmp_float_->Compare(query_float, c...
```

[↑ Back to docs](pq_flash_index_cppm_docs.md)

### `ConcurrentQueue`

```
    u64 max_nthreads_; // max number of threads to use
    // ConcurrentQueue<SSDThreadData<VectorDataType> *> thread_data_; // thread data for async ...
```

[↑ Back to docs](pq_flash_index_cppm_docs.md)

### `Copyright`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](pq_flash_index_cppm_docs.md)

### `Cosine`

```
        // IP: normalize the first d-1 dims, and add a 0 for last dim, convert MIPS to L2 search
        if (metric_ == DiskAnnMetricType::IP || metri...
```

[↑ Back to docs](pq_flash_index_cppm_docs.md)

### `cache`

```
    // Second step
    // nodes ids to cache in the bfs level order which starting from the medoids node
    void CacheBfsLevels(u64 num_nodes_to_cach...
```

[↑ Back to docs](pq_flash_index_cppm_docs.md)

### `cached`

```

        // check if all nodes are cached or cur_level has no unexpaned nodes
        assert(node_set.size() + cur_level->size() == num_nodes_to_cache...
```

[↑ Back to docs](pq_flash_index_cppm_docs.md)

### `cached_nhood`

```
        std::vector<std::pair<size_t, std::pair<u32, size_t *>>>
            cached_nhoods; // cached id and neighbors while searching, [node_id, (num...
```

[↑ Back to docs](pq_flash_index_cppm_docs.md)

### `cached_nhoods`

```
        std::vector<std::pair<size_t, std::pair<u32, size_t *>>>
            cached_nhoods; // cached id and neighbors while searching, [node_id, (num...
```

[↑ Back to docs](pq_flash_index_cppm_docs.md)

### `caching`

```

        // process block by block for caching
        size_t BLOCK_SIZE = 8;
```

[↑ Back to docs](pq_flash_index_cppm_docs.md)

### `cassert`

```

#include <cassert>

```

[↑ Back to docs](pq_flash_index_cppm_docs.md)

### `centers`

```

        // query <-> PQ chunk centers distances
        pq_table_->PreprocessQuery(query_rotated);
```

[↑ Back to docs](pq_flash_index_cppm_docs.md)

### `centroid`

```

        // 6. load medoids data as centroids
        this->UseMedoidsDataAsCentroids();
```

[↑ Back to docs](pq_flash_index_cppm_docs.md)

### `centroid_data_`

```
            for (u64 cur_m = 0; cur_m < this->num_medoids_; cur_m++) {
                f32 cur_expanded_dist = dist_cmp_float_->Compare(query_float, c...
```

[↑ Back to docs](pq_flash_index_cppm_docs.md)

### `centroids`

```

        // 6. load medoids data as centroids
        this->UseMedoidsDataAsCentroids();
```

[↑ Back to docs](pq_flash_index_cppm_docs.md)

### `char`

```
        size_t coord_cache_buf_len = num_cached_nodes * aligned_dim_;
        char *tmp_coord_cache_ptr = nullptr;
        AllocAligned((void **)&tmp_...
```

[↑ Back to docs](pq_flash_index_cppm_docs.md)

### `check`

```

        // check if all nodes are cached or cur_level has no unexpaned nodes
        assert(node_set.size() + cur_level->size() == num_nodes_to_cache...
```

[↑ Back to docs](pq_flash_index_cppm_docs.md)

### `chunk`

```
public:
    PqFlashIndex(std::unique_ptr<AlignedFileReader> &fileReader, DiskAnnMetricType metric, u64 data_dim, u64 num_points, u64 num_pq_chunks)
  ...
```

[↑ Back to docs](pq_flash_index_cppm_docs.md)

### `chunks`

```
public:
    PqFlashIndex(std::unique_ptr<AlignedFileReader> &fileReader, DiskAnnMetricType metric, u64 data_dim, u64 num_points, u64 num_pq_chunks)
  ...
```

[↑ Back to docs](pq_flash_index_cppm_docs.md)

### `class`

```
export template <typename VectorDataType, typename LabelType>
class PqFlashIndex {
    using This = PqFlashIndex<VectorDataType, LabelType>;
```

[↑ Back to docs](pq_flash_index_cppm_docs.md)

### `clear`

```
            std::swap(cur_level, prev_level);
            cur_level->clear();

```

[↑ Back to docs](pq_flash_index_cppm_docs.md)

### `cmps`

```
        visited.insert(best_medoid);
        u32 cmps = 0;
        u32 hops = 0;
```

[↑ Back to docs](pq_flash_index_cppm_docs.md)

### `compat`

```

import std.compat;
import third_party;
```

[↑ Back to docs](pq_flash_index_cppm_docs.md)

### `compiler`

```
                    coord_cache_.insert(std::make_pair(nodes_to_read[i], coord_buffers[i]));
                    nhood_cache_.insert(std::make_pair(no...
```

[↑ Back to docs](pq_flash_index_cppm_docs.md)

### `compliance`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](pq_flash_index_cppm_docs.md)

### `compressed`

```
        std::string pq_table_bin = index_prefix + "/pq_pivot.bin";
        std::string pq_compressed_vectors = index_prefix + "/pqCompressed_data.bin"...
```

[↑ Back to docs](pq_flash_index_cppm_docs.md)

### `compute`

```

        // lamda to batch compute query<-> node distances in PQ space
        auto compute_dists = [this, pq_coord_scratch, pq_dists](const size_t *i...
```

[↑ Back to docs](pq_flash_index_cppm_docs.md)

### `compute_dists`

```
        // lamda to batch compute query<-> node distances in PQ space
        auto compute_dists = [this, pq_coord_scratch, pq_dists](const size_t *id...
```

[↑ Back to docs](pq_flash_index_cppm_docs.md)

### `const`

```
    // nodes ids to cache in the bfs level order which starting from the medoids node
    void CacheBfsLevels(u64 num_nodes_to_cache, std::vector<size...
```

[↑ Back to docs](pq_flash_index_cppm_docs.md)

### `continue`

```
                if (node_set.find(id) != node_set.end()) {
                    continue;
                }
```

[↑ Back to docs](pq_flash_index_cppm_docs.md)

### `convert`

```
        // cosine: normalize the query
        // IP: normalize the first d-1 dims, and add a 0 for last dim, convert MIPS to L2 search
        if (me...
```

[↑ Back to docs](pq_flash_index_cppm_docs.md)

### `coord`

```
                std::vector<size_t> nodes_to_read;
                std::vector<VectorDataType *> coord_buffers(end - start, nullptr); // nullptr for n...
```

[↑ Back to docs](pq_flash_index_cppm_docs.md)

### `coord_buffers`

```
                std::vector<size_t> nodes_to_read;
                std::vector<VectorDataType *> coord_buffers(end - start, nullptr); // nullptr for n...
```

[↑ Back to docs](pq_flash_index_cppm_docs.md)

### `coord_cache_`

```
        // coord cache buffer
        size_t coord_cache_buf_len = num_cached_nodes * aligned_dim_;
        char *tmp_coord_cache_ptr = nullptr;
```

[↑ Back to docs](pq_flash_index_cppm_docs.md)

### `coord_cache_buf_`

```
        // coord cache buffer
        size_t coord_cache_buf_len = num_cached_nodes * aligned_dim_;
        char *tmp_coord_cache_ptr = nullptr;
```

[↑ Back to docs](pq_flash_index_cppm_docs.md)

### `coord_cache_buf_len`

```
        // coord cache buffer
        size_t coord_cache_buf_len = num_cached_nodes * aligned_dim_;
        char *tmp_coord_cache_ptr = nullptr;
```

[↑ Back to docs](pq_flash_index_cppm_docs.md)

### `coord_scratch_`

```
        // pointers to buffers for data
        VectorDataType *data_buf = query_scratch->coord_scratch_;
        _mm_prefetch((char *)(data_buf), _MM...
```

[↑ Back to docs](pq_flash_index_cppm_docs.md)

### `coords`

```
                            this->n_chunks_,
                            pq_coord_scratch); // aggregate pq compressed coords of ids into pq_coord_scr...
```

[↑ Back to docs](pq_flash_index_cppm_docs.md)

### `copy`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](pq_flash_index_cppm_docs.md)

### `cosine`

```
        // normalize query
        // cosine: normalize the query
        // IP: normalize the first d-1 dims, and add a 0 for last dim, convert MIPS ...
```

[↑ Back to docs](pq_flash_index_cppm_docs.md)

### `count`

```
        index_file_handle->Read(&sector_num_, sizeof(u64));
        max_degree_ = (max_node_len_ - disk_bytes_per_point_) / sizeof(u64) - 1; // -1 for...
```

[↑ Back to docs](pq_flash_index_cppm_docs.md)

### `ctx`

```
        if (async == true) {
            // needs ssd search scratch and async read ctx
            Status status = Status::NotSupport("DiskAnn(): asy...
```

[↑ Back to docs](pq_flash_index_cppm_docs.md)

### `cur_expanded_dist`

```
            for (u64 cur_m = 0; cur_m < this->num_medoids_; cur_m++) {
                f32 cur_expanded_dist = dist_cmp_float_->Compare(query_float, c...
```

[↑ Back to docs](pq_flash_index_cppm_docs.md)

### `cur_level`

```

        std::unique_ptr<std::unordered_set<size_t>> cur_level, prev_level;
        cur_level = std::make_unique<std::unordered_set<size_t>>();
```

[↑ Back to docs](pq_flash_index_cppm_docs.md)

### `cur_m`

```
        if (!use_filter) {
            for (u64 cur_m = 0; cur_m < this->num_medoids_; cur_m++) {
                f32 cur_expanded_dist = dist_cmp_flo...
```

[↑ Back to docs](pq_flash_index_cppm_docs.md)

### `cur_pt`

```
                std::vector<std::pair<u32, size_t *>> nbr_buffers;
                for (size_t cur_pt = start; cur_pt < end; cur_pt++) {
             ...
```

[↑ Back to docs](pq_flash_index_cppm_docs.md)


## D

### `DISKANN_SECTOR_LEN`

```
        u64 &sector_scratch_idx = query_scratch->sector_idx_;
        u64 num_sector_per_node = nnodes_per_sector_ > 0 ? 1 : DivRoundUp(max_node_len_,...
```

[↑ Back to docs](pq_flash_index_cppm_docs.md)

### `Destroy`

```
            ScratchStoreManager<SsdQueryScratch<VectorDataType>> manager(this->ssd_query_data_);
            manager.Destroy();
        }
```

[↑ Back to docs](pq_flash_index_cppm_docs.md)

### `DiskAnn`

```
public:
    PqFlashIndex(std::unique_ptr<AlignedFileReader> &fileReader, DiskAnnMetricType metric, u64 data_dim, u64 num_points, u64 num_pq_chunks)
  ...
```

[↑ Back to docs](pq_flash_index_cppm_docs.md)

### `DiskAnnDistance`

```
        this->aligned_dim_ = RoundUp(data_dim, 8);
        dist_cmp_ = std::make_shared<DiskAnnDistance<VectorDataType>>(metric);
        dist_cmp_flo...
```

[↑ Back to docs](pq_flash_index_cppm_docs.md)

### `DiskAnnMetricType`

```
public:
    PqFlashIndex(std::unique_ptr<AlignedFileReader> &fileReader, DiskAnnMetricType metric, u64 data_dim, u64 num_points, u64 num_pq_chunks)
  ...
```

[↑ Back to docs](pq_flash_index_cppm_docs.md)

### `DivRoundUp`

```
            size_t BLOCK_SIZE = 1024;
            size_t nblocks = DivRoundUp(nodes_to_expand.size(), BLOCK_SIZE);
            for (size_t block = 0; ...
```

[↑ Back to docs](pq_flash_index_cppm_docs.md)

### `data`

```
public:
    PqFlashIndex(std::unique_ptr<AlignedFileReader> &fileReader, DiskAnnMetricType metric, u64 data_dim, u64 num_points, u64 num_pq_chunks)
  ...
```

[↑ Back to docs](pq_flash_index_cppm_docs.md)

### `data_`

```
public:
    PqFlashIndex(std::unique_ptr<AlignedFileReader> &fileReader, DiskAnnMetricType metric, u64 data_dim, u64 num_points, u64 num_pq_chunks)
  ...
```

[↑ Back to docs](pq_flash_index_cppm_docs.md)

### `data_buf`

```
        // pointers to buffers for data
        VectorDataType *data_buf = query_scratch->coord_scratch_;
        _mm_prefetch((char *)(data_buf), _MM...
```

[↑ Back to docs](pq_flash_index_cppm_docs.md)

### `data_dim`

```
public:
    PqFlashIndex(std::unique_ptr<AlignedFileReader> &fileReader, DiskAnnMetricType metric, u64 data_dim, u64 num_points, u64 num_pq_chunks)
  ...
```

[↑ Back to docs](pq_flash_index_cppm_docs.md)

### `data_dim_`

```
    PqFlashIndex(std::unique_ptr<AlignedFileReader> &fileReader, DiskAnnMetricType metric, u64 data_dim, u64 num_points, u64 num_pq_chunks)
        : ...
```

[↑ Back to docs](pq_flash_index_cppm_docs.md)

### `dataset`

```
    u64 disk_bytes_per_point_;    // bytes per vector in disk index
    u64 num_points_;              // number of points in the dataset
    std::stri...
```

[↑ Back to docs](pq_flash_index_cppm_docs.md)

### `decltype`

```

        std::unique_ptr<char[], decltype([](char *p) { std::free(p); })> buf =
            nullptr; // the whole buffer of all read requests aligned ...
```

[↑ Back to docs](pq_flash_index_cppm_docs.md)

### `default`

```
import :diskann_utils;
import :default_values;
import :diskann_partition_and_pq;
```

[↑ Back to docs](pq_flash_index_cppm_docs.md)

### `default_values`

```
import :diskann_utils;
import :default_values;
import :diskann_partition_and_pq;
```

[↑ Back to docs](pq_flash_index_cppm_docs.md)

### `defaults`

```
    std::unique_ptr<size_t[]> medoids_;                                            // one entry point by default
    size_t num_medoids_;             ...
```

[↑ Back to docs](pq_flash_index_cppm_docs.md)

### `defined`

```

#if defined(__GNUC__) && (defined(__x86_64__) || defined(__i386__))
#include <xmmintrin.h>
```

[↑ Back to docs](pq_flash_index_cppm_docs.md)

### `degree`

```
                    nodes_to_read.push_back(nodes_to_expand[cur_pt]);
                    nbr_buffers.emplace_back(std::make_pair(0, new size_t[max_de...
```

[↑ Back to docs](pq_flash_index_cppm_docs.md)

### `delete`

```
                    }
                    delete[] nbr_buffers[i].second;
                }
```

[↑ Back to docs](pq_flash_index_cppm_docs.md)

### `dim`

```
public:
    PqFlashIndex(std::unique_ptr<AlignedFileReader> &fileReader, DiskAnnMetricType metric, u64 data_dim, u64 num_points, u64 num_pq_chunks)
  ...
```

[↑ Back to docs](pq_flash_index_cppm_docs.md)

### `dims`

```
        // cosine: normalize the query
        // IP: normalize the first d-1 dims, and add a 0 for last dim, convert MIPS to L2 search
        if (me...
```

[↑ Back to docs](pq_flash_index_cppm_docs.md)

### `disk`

```
import :infinity_exception;
import :diskann_dist_func;
import :diskann_utils;
```

[↑ Back to docs](pq_flash_index_cppm_docs.md)

### `disk_bytes_per_point_`

```
                VectorDataType *node_fp_coords = OffsetToNodeCoords(node_disk_buf);
                memcpy(data_buf, node_fp_coords, disk_bytes_per_po...
```

[↑ Back to docs](pq_flash_index_cppm_docs.md)

### `disk_index_file`

```
        std::string pq_compressed_vectors = index_prefix + "/pqCompressed_data.bin";
        std::string disk_index_file = index_prefix + "/index.bin"...
```

[↑ Back to docs](pq_flash_index_cppm_docs.md)

### `disk_index_file_`

```
        std::string disk_index_file = index_prefix + "/index.bin";
        this->disk_index_file_ = disk_index_file;

```

[↑ Back to docs](pq_flash_index_cppm_docs.md)

### `disk_index_size_`

```

        index_file_handle->Read(&disk_index_size_, sizeof(u64));
    }
```

[↑ Back to docs](pq_flash_index_cppm_docs.md)

### `disk_ndims`

```

        u64 disk_nnodes, disk_ndims;
        index_file_handle->Read(&disk_nnodes, sizeof(u64));
```

[↑ Back to docs](pq_flash_index_cppm_docs.md)

### `disk_nnodes`

```

        u64 disk_nnodes, disk_ndims;
        index_file_handle->Read(&disk_nnodes, sizeof(u64));
```

[↑ Back to docs](pq_flash_index_cppm_docs.md)

### `diskann_dist_func`

```
import :infinity_exception;
import :diskann_dist_func;
import :diskann_utils;
```

[↑ Back to docs](pq_flash_index_cppm_docs.md)

### `diskann_partition_and_pq`

```
import :default_values;
import :diskann_partition_and_pq;
import :virtual_store;
```

[↑ Back to docs](pq_flash_index_cppm_docs.md)

### `diskann_utils`

```
import :diskann_dist_func;
import :diskann_utils;
import :default_values;
```

[↑ Back to docs](pq_flash_index_cppm_docs.md)

### `dist`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](pq_flash_index_cppm_docs.md)

### `dist_cmp_`

```
        this->aligned_dim_ = RoundUp(data_dim, 8);
        dist_cmp_ = std::make_shared<DiskAnnDistance<VectorDataType>>(metric);
        dist_cmp_flo...
```

[↑ Back to docs](pq_flash_index_cppm_docs.md)

### `dist_cmp_float_`

```
        dist_cmp_ = std::make_shared<DiskAnnDistance<VectorDataType>>(metric);
        dist_cmp_float_ = std::make_shared<DiskAnnDistance<f32>>(metric...
```

[↑ Back to docs](pq_flash_index_cppm_docs.md)

### `dist_scratch`

```
        f32 *pq_dists =
            pq_query_scratch->aligned_pqtable_dist_scratch_;        // pq_dists stores query to each PQ chunk centers distance...
```

[↑ Back to docs](pq_flash_index_cppm_docs.md)

### `distance`

```
                          u64 *indices,
                          f32 *distances,
                          const u64 beam_width,
```

[↑ Back to docs](pq_flash_index_cppm_docs.md)

### `distances`

```
                          u64 *indices,
                          f32 *distances,
                          const u64 beam_width,
```

[↑ Back to docs](pq_flash_index_cppm_docs.md)

### `distributed`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](pq_flash_index_cppm_docs.md)

### `dists_out`

```
        // lamda to batch compute query<-> node distances in PQ space
        auto compute_dists = [this, pq_coord_scratch, pq_dists](const size_t *id...
```

[↑ Back to docs](pq_flash_index_cppm_docs.md)

### `does`

```
        if (disk_nnodes != num_points_ || disk_ndims != data_dim_) {
            UnrecoverableError("Index file does not match the PQ flash index");
 ...
```

[↑ Back to docs](pq_flash_index_cppm_docs.md)

### `dummy`

```
                        // filter
                        if (!use_filter && this->dummy_pts_.find(id) != this->dummy_pts_.end()) {
                  ...
```

[↑ Back to docs](pq_flash_index_cppm_docs.md)

### `dummy_pts_`

```
                        // filter
                        if (!use_filter && this->dummy_pts_.find(id) != this->dummy_pts_.end()) {
                  ...
```

[↑ Back to docs](pq_flash_index_cppm_docs.md)

### `dummy_to_real_map_`

```
            if (dummy_pts_.find(key) != dummy_pts_.end()) {
                indices[i] = this->dummy_to_real_map_[key];
            }
```

[↑ Back to docs](pq_flash_index_cppm_docs.md)


## E

### `Expand`

```
            }
            LOG_DEBUG(fmt::format("CacheBfsLevels(): Expand {} nodes in level {}", nodes_to_expand.size(), lvl));
            if (shuffl...
```

[↑ Back to docs](pq_flash_index_cppm_docs.md)

### `each`

```
                auto read_status = ReadNodes(nodes_to_read, coord_buffers, nbr_buffers);
                // process nhood buffer of each readed expand...
```

[↑ Back to docs](pq_flash_index_cppm_docs.md)

### `either`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](pq_flash_index_cppm_docs.md)

### `elif`

```
#include <xmmintrin.h>
#elif defined(__GNUC__) && defined(__aarch64__)
#include <simde/x86/sse.h>
```

[↑ Back to docs](pq_flash_index_cppm_docs.md)

### `else`

```
                std::shuffle(nodes_to_expand.begin(), nodes_to_expand.end(), urng);
            } else {
                std::sort(nodes_to_expand.beg...
```

[↑ Back to docs](pq_flash_index_cppm_docs.md)

### `emplace_back`

```
                    nodes_to_read.push_back(nodes_to_expand[cur_pt]);
                    nbr_buffers.emplace_back(std::make_pair(0, new size_t[max_de...
```

[↑ Back to docs](pq_flash_index_cppm_docs.md)

### `empty`

```
            //  2. process not cached nodes, read data and nhoods of frontier
            if (!frontier.empty()) {
                if (stats != nullpt...
```

[↑ Back to docs](pq_flash_index_cppm_docs.md)

### `end`

```
#include <simde/x86/sse.h>
#endif

```

[↑ Back to docs](pq_flash_index_cppm_docs.md)

### `end_idx`

```
            size_t start_idx = block * BLOCK_SIZE;
            size_t end_idx = std::min((block + 1) * BLOCK_SIZE, num_cached_nodes);

```

[↑ Back to docs](pq_flash_index_cppm_docs.md)

### `endif`

```
#include <simde/x86/sse.h>
#endif

```

[↑ Back to docs](pq_flash_index_cppm_docs.md)

### `enter`

```

        // 5. load medoids node ids as enter point has finished in LoadDiskIndexMetaData()

```

[↑ Back to docs](pq_flash_index_cppm_docs.md)

### `entry`

```

    std::unique_ptr<size_t[]> medoids_;                                            // one entry point by default
    size_t num_medoids_;            ...
```

[↑ Back to docs](pq_flash_index_cppm_docs.md)

### `error`

```
                    coord_cache_.insert(std::make_pair(nodes_to_read[i], coord_buffers[i]));
                    nhood_cache_.insert(std::make_pair(no...
```

[↑ Back to docs](pq_flash_index_cppm_docs.md)

### `except`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](pq_flash_index_cppm_docs.md)

### `exclude`

```
        } else {
            // only ssd search scratch, exclude async read ctx
            for (u64 thread = 0; thread < nthreads; thread++) {
```

[↑ Back to docs](pq_flash_index_cppm_docs.md)

### `expand`

```

            std::vector<size_t> nodes_to_expand; // nodes to expand in this level

```

[↑ Back to docs](pq_flash_index_cppm_docs.md)

### `expanded`

```

            // read expanded nodes data in this level
            bool finish_flag = false;
```

[↑ Back to docs](pq_flash_index_cppm_docs.md)

### `expanding`

```

        std::vector<size_t> frontier; // expanding nodes not found in cache in one iteration, needs to read from disk
        frontier.push_back(2 * ...
```

[↑ Back to docs](pq_flash_index_cppm_docs.md)

### `export`

```

export module infinity_core:pq_flash_index;

```

[↑ Back to docs](pq_flash_index_cppm_docs.md)

### `express`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](pq_flash_index_cppm_docs.md)

### `extract`

```
        reader_->Read(read_reqs);
        // reader reads all sectors of node in disk index, so it needs to extract node data
        for (u32 i = 0; ...
```

[↑ Back to docs](pq_flash_index_cppm_docs.md)


## F

### `FileAccessMode`

```
        auto read_buf = std::make_unique<u32[]>(this->num_points_ * this->n_chunks_ * sizeof(u32));
        auto [pq_data_handle, status] = VirtualSto...
```

[↑ Back to docs](pq_flash_index_cppm_docs.md)

### `Finish`

```
        }
        LOG_DEBUG(fmt::format("CacheBfsLevels(): Finish cached {} nodes in BFS {} level order", node_list.size(), lvl));
    }
```

[↑ Back to docs](pq_flash_index_cppm_docs.md)

### `First`

```

    // First step
    int Load(std::string index_prefix, u32 num_threads = 1) {
```

[↑ Back to docs](pq_flash_index_cppm_docs.md)

### `FixedChunkPQTable`

```
        dist_cmp_float_ = std::make_shared<DiskAnnDistance<f32>>(metric);
        pq_table_ = std::make_unique<FixedChunkPQTable>(data_dim, n_chunks_)...
```

[↑ Back to docs](pq_flash_index_cppm_docs.md)

### `Fourth`

```

    // Fourth step
    void CachedBeamSearch(const VectorDataType *query1,
```

[↑ Back to docs](pq_flash_index_cppm_docs.md)

### `f32`

```
        dist_cmp_ = std::make_shared<DiskAnnDistance<VectorDataType>>(metric);
        dist_cmp_float_ = std::make_shared<DiskAnnDistance<f32>>(metric...
```

[↑ Back to docs](pq_flash_index_cppm_docs.md)

### `false`

```
    // nodes ids to cache in the bfs level order which starting from the medoids node
    void CacheBfsLevels(u64 num_nodes_to_cache, std::vector<size...
```

[↑ Back to docs](pq_flash_index_cppm_docs.md)

### `file`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](pq_flash_index_cppm_docs.md)

### `file_frozen_id`

```
        index_file_handle->Read(&num_frozen_points_, sizeof(u64));
        u64 file_frozen_id;
        index_file_handle->Read(&file_frozen_id, sizeof...
```

[↑ Back to docs](pq_flash_index_cppm_docs.md)

### `filter`

```

        // filter support, not used for now
        if ((filter_to_medoid_ids_.size() > 0) && (cur_level->size() < num_nodes_to_cache)) {
```

[↑ Back to docs](pq_flash_index_cppm_docs.md)

### `filter_labels`

```
                          const bool use_filter = false,
                          const LabelType &filter_labels = 0,
                          const...
```

[↑ Back to docs](pq_flash_index_cppm_docs.md)

### `filter_to_medoid_ids_`

```
        // filter support, not used for now
        if ((filter_to_medoid_ids_.size() > 0) && (cur_level->size() < num_nodes_to_cache)) {
            ...
```

[↑ Back to docs](pq_flash_index_cppm_docs.md)

### `find`

```
            for (const size_t &id : *prev_level) {
                if (node_set.find(id) != node_set.end()) {
                    continue;
```

[↑ Back to docs](pq_flash_index_cppm_docs.md)

### `finish_flag`

```
            // read expanded nodes data in this level
            bool finish_flag = false;
            size_t BLOCK_SIZE = 1024;
```

[↑ Back to docs](pq_flash_index_cppm_docs.md)

### `finished`

```

        // 5. load medoids node ids as enter point has finished in LoadDiskIndexMetaData()

```

[↑ Back to docs](pq_flash_index_cppm_docs.md)

### `first`

```
                    } else {
                        u32 nnbrs = nbr_buffers[i].first;
                        size_t *nbrs = nbr_buffers[i].second;
```

[↑ Back to docs](pq_flash_index_cppm_docs.md)

### `flash`

```

export module infinity_core:pq_flash_index;

```

[↑ Back to docs](pq_flash_index_cppm_docs.md)

### `flip`

```
                if (metric_ == DiskAnnMetricType::IP) {
                    // flip the sign to convert min to max
                    distances[i] = ...
```

[↑ Back to docs](pq_flash_index_cppm_docs.md)

### `fmt`

```
            }
            LOG_DEBUG(fmt::format("CacheBfsLevels(): Expand {} nodes in level {}", nodes_to_expand.size(), lvl));
            if (shuffl...
```

[↑ Back to docs](pq_flash_index_cppm_docs.md)

### `fnhood`

```
                    auto id = frontier[i];
                    std::pair<size_t, char *> fnhood;
                    fnhood.first = id;
```

[↑ Back to docs](pq_flash_index_cppm_docs.md)

### `for`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](pq_flash_index_cppm_docs.md)

### `format`

```
            }
            LOG_DEBUG(fmt::format("CacheBfsLevels(): Expand {} nodes in level {}", nodes_to_expand.size(), lvl));
            if (shuffl...
```

[↑ Back to docs](pq_flash_index_cppm_docs.md)

### `found`

```

        std::vector<size_t> frontier; // expanding nodes not found in cache in one iteration, needs to read from disk
        frontier.push_back(2 * ...
```

[↑ Back to docs](pq_flash_index_cppm_docs.md)

### `free`

```

        std::unique_ptr<char[], decltype([](char *p) { std::free(p); })> buf =
            nullptr; // the whole buffer of all read requests aligned ...
```

[↑ Back to docs](pq_flash_index_cppm_docs.md)

### `from`

```
    // Second step
    // nodes ids to cache in the bfs level order which starting from the medoids node
    void CacheBfsLevels(u64 num_nodes_to_cach...
```

[↑ Back to docs](pq_flash_index_cppm_docs.md)

### `frontier`

```

        std::vector<size_t> frontier; // expanding nodes not found in cache in one iteration, needs to read from disk
        frontier.push_back(2 * ...
```

[↑ Back to docs](pq_flash_index_cppm_docs.md)

### `frontier_nhood`

```
        frontier.push_back(2 * beam_width);
        std::vector<std::pair<size_t, char *>> frontier_nhoods; // store ptr in sector_scratch of frontier...
```

[↑ Back to docs](pq_flash_index_cppm_docs.md)

### `frontier_nhoods`

```
        frontier.push_back(2 * beam_width);
        std::vector<std::pair<size_t, char *>> frontier_nhoods; // store ptr in sector_scratch of frontier...
```

[↑ Back to docs](pq_flash_index_cppm_docs.md)

### `frontier_read_reqs`

```
        frontier_nhoods.reserve(2 * beam_width);
        std::vector<AlignedRead> frontier_read_reqs;
        frontier_read_reqs.reserve(2 * beam_widt...
```

[↑ Back to docs](pq_flash_index_cppm_docs.md)

### `frozen`

```

        index_file_handle->Read(&num_frozen_points_, sizeof(u64));
        u64 file_frozen_id;
```

[↑ Back to docs](pq_flash_index_cppm_docs.md)

### `frozen_location_`

```
        if (num_frozen_points_ == 1) {
            frozen_location_ = file_frozen_id;
        }
```

[↑ Back to docs](pq_flash_index_cppm_docs.md)

### `full`

```
        retset.Reserve(l_search);
        std::vector<Neighbor> &full_retset = query_scratch->full_retset_; // store all expanded nodes' full precisio...
```

[↑ Back to docs](pq_flash_index_cppm_docs.md)

### `full_retset`

```
        retset.Reserve(l_search);
        std::vector<Neighbor> &full_retset = query_scratch->full_retset_; // store all expanded nodes' full precisio...
```

[↑ Back to docs](pq_flash_index_cppm_docs.md)

### `full_retset_`

```
        retset.Reserve(l_search);
        std::vector<Neighbor> &full_retset = query_scratch->full_retset_; // store all expanded nodes' full precisio...
```

[↑ Back to docs](pq_flash_index_cppm_docs.md)


## G

### `GetNodeSector`

```
                    frontier_nhoods.push_back(fnhood);
                    frontier_read_reqs.emplace_back(GetNodeSector(id) * DISKANN_SECTOR_LEN, num...
```

[↑ Back to docs](pq_flash_index_cppm_docs.md)

### `get`

```
        nhood_cache_buf_ = std::make_unique<size_t[]>(num_cached_nodes * (max_degree_ + 1));
        memset(nhood_cache_buf_.get(), 0, sizeof(size_t) ...
```

[↑ Back to docs](pq_flash_index_cppm_docs.md)

### `global_cache_iter`

```
            for (auto &cached_nhood : cached_nhoods) {
                auto global_cache_iter = coord_cache_.find(cached_nhood.first); // get coord da...
```

[↑ Back to docs](pq_flash_index_cppm_docs.md)

### `governing`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](pq_flash_index_cppm_docs.md)


## H

### `HasUnexpandedNode`

```

        while (retset.HasUnexpandedNode() && num_ios < io_limit) {
            // clear iterative state
```

[↑ Back to docs](pq_flash_index_cppm_docs.md)

### `has`

```

        // 5. load medoids node ids as enter point has finished in LoadDiskIndexMetaData()

```

[↑ Back to docs](pq_flash_index_cppm_docs.md)

### `have`

```

            // 4. process frontier nodes' nhoods which have been readed from disk
            for (auto &frontier_nhood : frontier_nhoods) {
```

[↑ Back to docs](pq_flash_index_cppm_docs.md)

### `hops`

```
        u32 cmps = 0;
        u32 hops = 0;
        u32 num_ios = 0;
```

[↑ Back to docs](pq_flash_index_cppm_docs.md)

### `https`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](pq_flash_index_cppm_docs.md)


## I

### `IOError`

```
            } else {
                Status status = Status::IOError("DiskAnn(): read_status from ReadNodes() is false");
                RecoverableE...
```

[↑ Back to docs](pq_flash_index_cppm_docs.md)

### `Inc`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](pq_flash_index_cppm_docs.md)

### `Index`

```
export template <typename VectorDataType, typename LabelType>
class PqFlashIndex {
    using This = PqFlashIndex<VectorDataType, LabelType>;
```

[↑ Back to docs](pq_flash_index_cppm_docs.md)

### `InfiniFlow`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](pq_flash_index_cppm_docs.md)

### `Initialize`

```
            }
            pq_query_scratch->Initialize(this->data_dim_, aligned_query_T);
        } else { // L2: do nothing
```

[↑ Back to docs](pq_flash_index_cppm_docs.md)

### `Insert`

```
        compute_dists(&best_medoid, (size_t)1, dist_scratch);
        retset.Insert(Neighbor(best_medoid, dist_scratch[0]));
        visited.insert(be...
```

[↑ Back to docs](pq_flash_index_cppm_docs.md)

### `ids`

```

        // 5. load medoids node ids as enter point has finished in LoadDiskIndexMetaData()

```

[↑ Back to docs](pq_flash_index_cppm_docs.md)

### `implied`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](pq_flash_index_cppm_docs.md)

### `import`

```

import :logger;
import :index_base;
```

[↑ Back to docs](pq_flash_index_cppm_docs.md)

### `include`

```

#include <cassert>

```

[↑ Back to docs](pq_flash_index_cppm_docs.md)

### `index`

```

export module infinity_core:pq_flash_index;

```

[↑ Back to docs](pq_flash_index_cppm_docs.md)

### `index_base`

```
import :logger;
import :index_base;
import :local_file_handle;
```

[↑ Back to docs](pq_flash_index_cppm_docs.md)

### `index_file_handle`

```
    void LoadDiskIndexMetaData(const std::string &disk_index_file) {
        auto [index_file_handle, status] = VirtualStore::Open(disk_index_file, Fi...
```

[↑ Back to docs](pq_flash_index_cppm_docs.md)

### `index_prefix`

```
    // First step
    int Load(std::string index_prefix, u32 num_threads = 1) {
        std::string pq_table_bin = index_prefix + "/pq_pivot.bin";
```

[↑ Back to docs](pq_flash_index_cppm_docs.md)

### `indicating`

```
    // process a batch of read requests of nodes data in disk index file
    // return a vector of bool indicating whether each node is read successfu...
```

[↑ Back to docs](pq_flash_index_cppm_docs.md)

### `indices`

```
                          const u64 l_search,
                          u64 *indices,
                          f32 *distances,
```

[↑ Back to docs](pq_flash_index_cppm_docs.md)

### `infinity`

```

export module infinity_core:pq_flash_index;

```

[↑ Back to docs](pq_flash_index_cppm_docs.md)

### `infinity_core`

```

export module infinity_core:pq_flash_index;

```

[↑ Back to docs](pq_flash_index_cppm_docs.md)

### `infinity_exception`

```
import :status;
import :infinity_exception;
import :diskann_dist_func;
```

[↑ Back to docs](pq_flash_index_cppm_docs.md)

### `info`

```
        frontier.push_back(2 * beam_width);
        std::vector<std::pair<size_t, char *>> frontier_nhoods; // store ptr in sector_scratch of frontier...
```

[↑ Back to docs](pq_flash_index_cppm_docs.md)

### `inherent_dim`

```
        if (metric_ == DiskAnnMetricType::IP || metric_ == DiskAnnMetricType::Cosine) {
            u64 inherent_dim = (metric_ == DiskAnnMetricType::...
```

[↑ Back to docs](pq_flash_index_cppm_docs.md)

### `inline`

```
    // get the sector NO of a node in the disk index file
    inline size_t GetNodeSector(size_t node_id) {
        // +1 for the meta data in the fir...
```

[↑ Back to docs](pq_flash_index_cppm_docs.md)

### `insert`

```
        for (u64 miter = 0; miter < this->num_medoids_ && cur_level->size() < num_nodes_to_cache; miter++) {
            cur_level->insert(this->medoi...
```

[↑ Back to docs](pq_flash_index_cppm_docs.md)

### `int`

```
#if defined(__GNUC__) && (defined(__x86_64__) || defined(__i386__))
#include <xmmintrin.h>
#elif defined(__GNUC__) && defined(__aarch64__)
```

[↑ Back to docs](pq_flash_index_cppm_docs.md)

### `into`

```
                            this->n_chunks_,
                            pq_coord_scratch); // aggregate pq compressed coords of ids into pq_coord_scr...
```

[↑ Back to docs](pq_flash_index_cppm_docs.md)

### `io_limit`

```
                          const LabelType &filter_labels = 0,
                          const u32 io_limit = std::numeric_limits<u32>::max(),
        ...
```

[↑ Back to docs](pq_flash_index_cppm_docs.md)

### `ios`

```
        u32 hops = 0;
        u32 num_ios = 0;

```

[↑ Back to docs](pq_flash_index_cppm_docs.md)

### `iter`

```

        for (u64 miter = 0; miter < this->num_medoids_ && cur_level->size() < num_nodes_to_cache; miter++) {
            cur_level->insert(this->medo...
```

[↑ Back to docs](pq_flash_index_cppm_docs.md)

### `iteration`

```

        std::vector<size_t> frontier; // expanding nodes not found in cache in one iteration, needs to read from disk
        frontier.push_back(2 * ...
```

[↑ Back to docs](pq_flash_index_cppm_docs.md)

### `iterative`

```
        while (retset.HasUnexpandedNode() && num_ios < io_limit) {
            // clear iterative state
            frontier.clear();
```

[↑ Back to docs](pq_flash_index_cppm_docs.md)

### `its`

```
                          const LabelType &filter_labels = 0,
                          const u32 io_limit = std::numeric_limits<u32>::max(),
        ...
```

[↑ Back to docs](pq_flash_index_cppm_docs.md)


## K

### `KIND`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](pq_flash_index_cppm_docs.md)

### `k_search`

```
    void CachedBeamSearch(const VectorDataType *query1,
                          const u64 k_search,
                          const u64 l_search,
```

[↑ Back to docs](pq_flash_index_cppm_docs.md)

### `key`

```
            indices[i] = full_retset[i].id;
            auto key = indices[i];
            // filter
```

[↑ Back to docs](pq_flash_index_cppm_docs.md)


## L

### `LICENSE`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](pq_flash_index_cppm_docs.md)

### `LOG_DEBUG`

```
            }
            LOG_DEBUG(fmt::format("CacheBfsLevels(): Expand {} nodes in level {}", nodes_to_expand.size(), lvl));
            if (shuffl...
```

[↑ Back to docs](pq_flash_index_cppm_docs.md)

### `LabelType`

```

export template <typename VectorDataType, typename LabelType>
class PqFlashIndex {
```

[↑ Back to docs](pq_flash_index_cppm_docs.md)

### `License`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](pq_flash_index_cppm_docs.md)

### `Licensed`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](pq_flash_index_cppm_docs.md)

### `Load`

```
    // First step
    int Load(std::string index_prefix, u32 num_threads = 1) {
        std::string pq_table_bin = index_prefix + "/pq_pivot.bin";
```

[↑ Back to docs](pq_flash_index_cppm_docs.md)

### `LoadCacheList`

```
    // load cache list from disk index
    void LoadCacheList(std::vector<size_t> &node_list) {
        size_t num_cached_nodes = node_list.size();
```

[↑ Back to docs](pq_flash_index_cppm_docs.md)

### `LoadDiskIndexMetaData`

```
        // 3. load disk index meta data
        LoadDiskIndexMetaData(disk_index_file);

```

[↑ Back to docs](pq_flash_index_cppm_docs.md)

### `LoadPqCentroidBin`

```
        // 2. load PQ table
        pq_table_->LoadPqCentroidBin(pq_table_bin, n_chunks_);

```

[↑ Back to docs](pq_flash_index_cppm_docs.md)

### `LoadPqCompressedVec`

```
        // 1. load pq compressed vector
        LoadPqCompressedVec(pq_compressed_vectors);

```

[↑ Back to docs](pq_flash_index_cppm_docs.md)

### `Loaded`

```
        this->medoids_[0] = medoid_id_on_file;
        LOG_DEBUG(fmt::format("LoadDiskIndexMetaData(): Loaded medoid node id: {}", medoid_id_on_file))...
```

[↑ Back to docs](pq_flash_index_cppm_docs.md)

### `l_search`

```
                          const u64 k_search,
                          const u64 l_search,
                          u64 *indices,
```

[↑ Back to docs](pq_flash_index_cppm_docs.md)

### `lamda`

```

        // lamda to batch compute query<-> node distances in PQ space
        auto compute_dists = [this, pq_coord_scratch, pq_dists](const size_t *i...
```

[↑ Back to docs](pq_flash_index_cppm_docs.md)

### `language`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](pq_flash_index_cppm_docs.md)

### `last`

```
        // cosine: normalize the query
        // IP: normalize the first d-1 dims, and add a 0 for last dim, convert MIPS to L2 search
        if (me...
```

[↑ Back to docs](pq_flash_index_cppm_docs.md)

### `law`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](pq_flash_index_cppm_docs.md)

### `len`

```
        // coord cache buffer
        size_t coord_cache_buf_len = num_cached_nodes * aligned_dim_;
        char *tmp_coord_cache_ptr = nullptr;
```

[↑ Back to docs](pq_flash_index_cppm_docs.md)

### `less`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](pq_flash_index_cppm_docs.md)

### `level`

```
    // Second step
    // nodes ids to cache in the bfs level order which starting from the medoids node
    void CacheBfsLevels(u64 num_nodes_to_cach...
```

[↑ Back to docs](pq_flash_index_cppm_docs.md)

### `licenses`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](pq_flash_index_cppm_docs.md)

### `limitations`

```
// See the License for the specific language governing permissions and
// limitations under the License.

```

[↑ Back to docs](pq_flash_index_cppm_docs.md)

### `list`

```
    // nodes ids to cache in the bfs level order which starting from the medoids node
    void CacheBfsLevels(u64 num_nodes_to_cache, std::vector<size...
```

[↑ Back to docs](pq_flash_index_cppm_docs.md)

### `load`

```
    ~PqFlashIndex() {
        if (this->load_flag_) {
            this->reader_->Close();
```

[↑ Back to docs](pq_flash_index_cppm_docs.md)

### `load_flag_`

```
    ~PqFlashIndex() {
        if (this->load_flag_) {
            this->reader_->Close();
```

[↑ Back to docs](pq_flash_index_cppm_docs.md)

### `loaded`

```
        if (!this->load_flag_) {
            Status status = Status::NotSupport("DiskAnn(): index not loaded");
            RecoverableError(status);
```

[↑ Back to docs](pq_flash_index_cppm_docs.md)

### `local_file_handle`

```
import :index_base;
import :local_file_handle;
import :status;
```

[↑ Back to docs](pq_flash_index_cppm_docs.md)

### `locate`

```

    // locate the offset of the vector data from the start sector buffer(i.e. start of the buffer)
    inline VectorDataType *OffsetToNodeCoords(char...
```

[↑ Back to docs](pq_flash_index_cppm_docs.md)

### `location`

```
        if (num_frozen_points_ == 1) {
            frozen_location_ = file_frozen_id;
        }
```

[↑ Back to docs](pq_flash_index_cppm_docs.md)

### `logger`

```

import :logger;
import :index_base;
```

[↑ Back to docs](pq_flash_index_cppm_docs.md)

### `logical_type`

```

import logical_type;

```

[↑ Back to docs](pq_flash_index_cppm_docs.md)

### `lookup`

```
                            pq_coord_scratch); // aggregate pq compressed coords of ids into pq_coord_scratch
            PqDistLookup(pq_coord_scratc...
```

[↑ Back to docs](pq_flash_index_cppm_docs.md)

### `lvl`

```

        u64 lvl = 1;
        while ((node_set.size() + cur_level->size() < num_nodes_to_cache) && cur_level->size() != 0) {
```

[↑ Back to docs](pq_flash_index_cppm_docs.md)


## M

### `MIPS`

```
        // cosine: normalize the query
        // IP: normalize the first d-1 dims, and add a 0 for last dim, convert MIPS to L2 search
        if (me...
```

[↑ Back to docs](pq_flash_index_cppm_docs.md)

### `Make`

```

    static std::unique_ptr<This> Make(DiskAnnMetricType metric, u64 data_dim, u64 num_points, u64 num_pq_chunks) {
        auto fileReader = AlignedF...
```

[↑ Back to docs](pq_flash_index_cppm_docs.md)

### `MakePair`

```
                    coord_cache_.insert(std::make_pair(nodes_to_read[i], coord_buffers[i]));
                    nhood_cache_.insert(std::make_pair(no...
```

[↑ Back to docs](pq_flash_index_cppm_docs.md)

### `make_pair`

```
                    nodes_to_read.push_back(nodes_to_expand[cur_pt]);
                    nbr_buffers.emplace_back(std::make_pair(0, new size_t[max_de...
```

[↑ Back to docs](pq_flash_index_cppm_docs.md)

### `make_shared`

```
        this->aligned_dim_ = RoundUp(data_dim, 8);
        dist_cmp_ = std::make_shared<DiskAnnDistance<VectorDataType>>(metric);
        dist_cmp_flo...
```

[↑ Back to docs](pq_flash_index_cppm_docs.md)

### `make_unique`

```
        dist_cmp_float_ = std::make_shared<DiskAnnDistance<f32>>(metric);
        pq_table_ = std::make_unique<FixedChunkPQTable>(data_dim, n_chunks_)...
```

[↑ Back to docs](pq_flash_index_cppm_docs.md)

### `manager`

```
            this->reader_->Close();
            ScratchStoreManager<SsdQueryScratch<VectorDataType>> manager(this->ssd_query_data_);
            manag...
```

[↑ Back to docs](pq_flash_index_cppm_docs.md)

### `map`

```
            if (dummy_pts_.find(key) != dummy_pts_.end()) {
                indices[i] = this->dummy_to_real_map_[key];
            }
```

[↑ Back to docs](pq_flash_index_cppm_docs.md)

### `match`

```
        if (disk_nnodes != num_points_ || disk_ndims != data_dim_) {
            UnrecoverableError("Index file does not match the PQ flash index");
 ...
```

[↑ Back to docs](pq_flash_index_cppm_docs.md)

### `max`

```
        reader_->Open(disk_index_file);
        this->max_nthreads_ = num_threads;
        this->SetupThreadData(num_threads);
```

[↑ Back to docs](pq_flash_index_cppm_docs.md)

### `max_degree_`

```
                    nodes_to_read.push_back(nodes_to_expand[cur_pt]);
                    nbr_buffers.emplace_back(std::make_pair(0, new size_t[max_de...
```

[↑ Back to docs](pq_flash_index_cppm_docs.md)

### `max_node_len_`

```
        u64 &sector_scratch_idx = query_scratch->sector_idx_;
        u64 num_sector_per_node = nnodes_per_sector_ > 0 ? 1 : DivRoundUp(max_node_len_,...
```

[↑ Back to docs](pq_flash_index_cppm_docs.md)

### `max_nthreads_`

```
        reader_->Open(disk_index_file);
        this->max_nthreads_ = num_threads;
        this->SetupThreadData(num_threads);
```

[↑ Back to docs](pq_flash_index_cppm_docs.md)

### `may`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](pq_flash_index_cppm_docs.md)

### `medoid`

```

        // 5. load medoids node ids as enter point has finished in LoadDiskIndexMetaData()

```

[↑ Back to docs](pq_flash_index_cppm_docs.md)

### `medoid_bufs`

```
        std::vector<size_t> nodes_to_read;              // node ids to read
        std::vector<VectorDataType *> medoid_bufs;      // store the data ...
```

[↑ Back to docs](pq_flash_index_cppm_docs.md)

### `medoid_id_on_file`

```

        u64 medoid_id_on_file; // medoid node id
        index_file_handle->Read(&medoid_id_on_file, sizeof(u64));
```

[↑ Back to docs](pq_flash_index_cppm_docs.md)

### `medoids`

```

        // 5. load medoids node ids as enter point has finished in LoadDiskIndexMetaData()

```

[↑ Back to docs](pq_flash_index_cppm_docs.md)

### `medoids_`

```

        for (u64 miter = 0; miter < this->num_medoids_ && cur_level->size() < num_nodes_to_cache; miter++) {
            cur_level->insert(this->medo...
```

[↑ Back to docs](pq_flash_index_cppm_docs.md)

### `memcpy`

```
                VectorDataType *node_fp_coords = OffsetToNodeCoords(node_disk_buf);
                memcpy(data_buf, node_fp_coords, disk_bytes_per_po...
```

[↑ Back to docs](pq_flash_index_cppm_docs.md)

### `memset`

```
        nhood_cache_buf_ = std::make_unique<size_t[]>(num_cached_nodes * (max_degree_ + 1));
        memset(nhood_cache_buf_.get(), 0, sizeof(size_t) ...
```

[↑ Back to docs](pq_flash_index_cppm_docs.md)

### `message`

```
        if (!status.ok()) {
            UnrecoverableError(status.message());
        }
```

[↑ Back to docs](pq_flash_index_cppm_docs.md)

### `meta`

```

        // 3. load disk index meta data
        LoadDiskIndexMetaData(disk_index_file);
```

[↑ Back to docs](pq_flash_index_cppm_docs.md)

### `metric`

```
public:
    PqFlashIndex(std::unique_ptr<AlignedFileReader> &fileReader, DiskAnnMetricType metric, u64 data_dim, u64 num_points, u64 num_pq_chunks)
  ...
```

[↑ Back to docs](pq_flash_index_cppm_docs.md)

### `metric_`

```
    PqFlashIndex(std::unique_ptr<AlignedFileReader> &fileReader, DiskAnnMetricType metric, u64 data_dim, u64 num_points, u64 num_pq_chunks)
        : ...
```

[↑ Back to docs](pq_flash_index_cppm_docs.md)

### `min`

```
#if defined(__GNUC__) && (defined(__x86_64__) || defined(__i386__))
#include <xmmintrin.h>
#elif defined(__GNUC__) && defined(__aarch64__)
```

[↑ Back to docs](pq_flash_index_cppm_docs.md)

### `miter`

```

        for (u64 miter = 0; miter < this->num_medoids_ && cur_level->size() < num_nodes_to_cache; miter++) {
            cur_level->insert(this->medo...
```

[↑ Back to docs](pq_flash_index_cppm_docs.md)

### `module`

```

module;

```

[↑ Back to docs](pq_flash_index_cppm_docs.md)

### `move`

```
    PqFlashIndex(std::unique_ptr<AlignedFileReader> &fileReader, DiskAnnMetricType metric, u64 data_dim, u64 num_points, u64 num_pq_chunks)
        : ...
```

[↑ Back to docs](pq_flash_index_cppm_docs.md)

### `mt19937`

```
        std::random_device rng;
        std::mt19937 urng(rng());
        std::unordered_set<size_t> node_set;
```

[↑ Back to docs](pq_flash_index_cppm_docs.md)

### `multi`

```
    u64 max_node_len_;      // max bytes of a node in the disk index
    u64 nnodes_per_sector_; // 0 for multi-sector nodes, >0 for multi-node sector...
```

[↑ Back to docs](pq_flash_index_cppm_docs.md)


## N

### `Neighbor`

```
        std::unordered_set<size_t> &visited = query_scratch->visited_;
        NeighborPriorityQueue &retset = query_scratch->retset_; // priority que...
```

[↑ Back to docs](pq_flash_index_cppm_docs.md)

### `NeighborPriorityQueue`

```
        std::unordered_set<size_t> &visited = query_scratch->visited_;
        NeighborPriorityQueue &retset = query_scratch->retset_; // priority que...
```

[↑ Back to docs](pq_flash_index_cppm_docs.md)

### `NotSupport`

```
        if (num_nodes_to_cache > tenp_nodes) {
            Status status = Status::NotSupport("DiskAnn(): num_nodes_to_cache should be less than 10 pe...
```

[↑ Back to docs](pq_flash_index_cppm_docs.md)

### `n_4k_`

```
                    if (stats != nullptr) {
                        stats->n_4k_++;
                        stats->n_ios_++;
```

[↑ Back to docs](pq_flash_index_cppm_docs.md)

### `n_cache_hits_`

```
                    if (stats != nullptr) {
                        stats->n_cache_hits_++;
                    }
```

[↑ Back to docs](pq_flash_index_cppm_docs.md)

### `n_centers`

```
        f32 *pq_dists =
            pq_query_scratch->aligned_pqtable_dist_scratch_;        // pq_dists stores query to each PQ chunk centers distance...
```

[↑ Back to docs](pq_flash_index_cppm_docs.md)

### `n_chunks`

```
    PqFlashIndex(std::unique_ptr<AlignedFileReader> &fileReader, DiskAnnMetricType metric, u64 data_dim, u64 num_points, u64 num_pq_chunks)
        : ...
```

[↑ Back to docs](pq_flash_index_cppm_docs.md)

### `n_chunks_`

```
    PqFlashIndex(std::unique_ptr<AlignedFileReader> &fileReader, DiskAnnMetricType metric, u64 data_dim, u64 num_points, u64 num_pq_chunks)
        : ...
```

[↑ Back to docs](pq_flash_index_cppm_docs.md)

### `n_cmps_`

```
                if (stats != nullptr) {
                    stats->n_cmps_ += nnbrs;
                }
```

[↑ Back to docs](pq_flash_index_cppm_docs.md)

### `n_hops_`

```
                if (stats != nullptr) {
                    stats->n_hops_++;
                }
```

[↑ Back to docs](pq_flash_index_cppm_docs.md)

### `n_ids`

```
        // lamda to batch compute query<-> node distances in PQ space
        auto compute_dists = [this, pq_coord_scratch, pq_dists](const size_t *id...
```

[↑ Back to docs](pq_flash_index_cppm_docs.md)

### `n_ios_`

```
                        stats->n_4k_++;
                        stats->n_ios_++;
                    }
```

[↑ Back to docs](pq_flash_index_cppm_docs.md)

### `namespace`

```

namespace infinity {

```

[↑ Back to docs](pq_flash_index_cppm_docs.md)

### `nblocks`

```
            size_t BLOCK_SIZE = 1024;
            size_t nblocks = DivRoundUp(nodes_to_expand.size(), BLOCK_SIZE);
            for (size_t block = 0; ...
```

[↑ Back to docs](pq_flash_index_cppm_docs.md)

### `nbr`

```
                std::vector<VectorDataType *> coord_buffers(end - start, nullptr); // nullptr for not reading coord in ReadNodes()
                std...
```

[↑ Back to docs](pq_flash_index_cppm_docs.md)

### `nbr_buffers`

```
                std::vector<VectorDataType *> coord_buffers(end - start, nullptr); // nullptr for not reading coord in ReadNodes()
                std...
```

[↑ Back to docs](pq_flash_index_cppm_docs.md)

### `nbr_bufs`

```
        std::vector<VectorDataType *> medoid_bufs;      // store the data of the medoid nodes
        std::vector<std::pair<u32, size_t *>> nbr_bufs; ...
```

[↑ Back to docs](pq_flash_index_cppm_docs.md)

### `nbrs`

```
                    } else {
                        u32 nnbrs = nbr_buffers[i].first;
                        size_t *nbrs = nbr_buffers[i].second;
```

[↑ Back to docs](pq_flash_index_cppm_docs.md)

### `needs`

```

        std::vector<size_t> frontier; // expanding nodes not found in cache in one iteration, needs to read from disk
        frontier.push_back(2 * ...
```

[↑ Back to docs](pq_flash_index_cppm_docs.md)

### `neighbor`

```

        // query <-> neighbor list
        f32 *dist_scratch = pq_query_scratch->aligned_dist_scratch_;
```

[↑ Back to docs](pq_flash_index_cppm_docs.md)

### `neighbors`

```
        std::vector<std::pair<size_t, std::pair<u32, size_t *>>>
            cached_nhoods; // cached id and neighbors while searching, [node_id, (num...
```

[↑ Back to docs](pq_flash_index_cppm_docs.md)

### `new`

```
                    nodes_to_read.push_back(nodes_to_expand[cur_pt]);
                    nbr_buffers.emplace_back(std::make_pair(0, new size_t[max_de...
```

[↑ Back to docs](pq_flash_index_cppm_docs.md)

### `nhood`

```
                auto read_status = ReadNodes(nodes_to_read, coord_buffers, nbr_buffers);
                // process nhood buffer of each readed expand...
```

[↑ Back to docs](pq_flash_index_cppm_docs.md)

### `nhood_cache_`

```
        // nhood cache buffer
        nhood_cache_buf_ = std::make_unique<size_t[]>(num_cached_nodes * (max_degree_ + 1));
        memset(nhood_cache_...
```

[↑ Back to docs](pq_flash_index_cppm_docs.md)

### `nhood_cache_buf_`

```
        // nhood cache buffer
        nhood_cache_buf_ = std::make_unique<size_t[]>(num_cached_nodes * (max_degree_ + 1));
        memset(nhood_cache_...
```

[↑ Back to docs](pq_flash_index_cppm_docs.md)

### `nhoods`

```
        frontier.push_back(2 * beam_width);
        std::vector<std::pair<size_t, char *>> frontier_nhoods; // store ptr in sector_scratch of frontier...
```

[↑ Back to docs](pq_flash_index_cppm_docs.md)

### `nnbrs`

```
                    } else {
                        u32 nnbrs = nbr_buffers[i].first;
                        size_t *nbrs = nbr_buffers[i].second;
```

[↑ Back to docs](pq_flash_index_cppm_docs.md)

### `nnodes_per_sector_`

```
        u64 &sector_scratch_idx = query_scratch->sector_idx_;
        u64 num_sector_per_node = nnodes_per_sector_ > 0 ? 1 : DivRoundUp(max_node_len_,...
```

[↑ Back to docs](pq_flash_index_cppm_docs.md)

### `node`

```

        // 5. load medoids node ids as enter point has finished in LoadDiskIndexMetaData()

```

[↑ Back to docs](pq_flash_index_cppm_docs.md)

### `node_buf`

```
                char *node_disk_buf = OffsetToNode(frontier_nhood.second, frontier_nhood.first);
                u32 *node_buf = OffsetToNodeNhood(nod...
```

[↑ Back to docs](pq_flash_index_cppm_docs.md)

### `node_coords`

```
            if (coord_buffers[i] != nullptr) { // if coord_buffers[i] is not used, it is nullptr
                VectorDataType *node_coords = OffsetT...
```

[↑ Back to docs](pq_flash_index_cppm_docs.md)

### `node_disk_buf`

```
            for (auto &frontier_nhood : frontier_nhoods) {
                char *node_disk_buf = OffsetToNode(frontier_nhood.second, frontier_nhood.fi...
```

[↑ Back to docs](pq_flash_index_cppm_docs.md)

### `node_fp_coords`

```
                auto global_cache_iter = coord_cache_.find(cached_nhood.first); // get coord data of cached node
                VectorDataType *node_...
```

[↑ Back to docs](pq_flash_index_cppm_docs.md)

### `node_fp_coords_copy`

```
                auto global_cache_iter = coord_cache_.find(cached_nhood.first); // get coord data of cached node
                VectorDataType *node_...
```

[↑ Back to docs](pq_flash_index_cppm_docs.md)

### `node_id`

```
            std::vector<std::pair<u32, size_t *>> nbr_buffers;
            for (size_t node_idx = start_idx; node_idx < end_idx; node_idx++) {
       ...
```

[↑ Back to docs](pq_flash_index_cppm_docs.md)

### `node_ids`

```
    std::vector<bool>
    ReadNodes(const std::vector<size_t> &node_ids, std::vector<VectorDataType *> &coord_buffers, std::vector<std::pair<u32, size...
```

[↑ Back to docs](pq_flash_index_cppm_docs.md)

### `node_idx`

```
            std::vector<std::pair<u32, size_t *>> nbr_buffers;
            for (size_t node_idx = start_idx; node_idx < end_idx; node_idx++) {
       ...
```

[↑ Back to docs](pq_flash_index_cppm_docs.md)

### `node_list`

```
    // nodes ids to cache in the bfs level order which starting from the medoids node
    void CacheBfsLevels(u64 num_nodes_to_cache, std::vector<size...
```

[↑ Back to docs](pq_flash_index_cppm_docs.md)

### `node_nbrs`

```
                u64 nnbrs = cached_nhood.second.first;
                size_t *node_nbrs = cached_nhood.second.second;
                compute_dists(n...
```

[↑ Back to docs](pq_flash_index_cppm_docs.md)

### `node_nhood`

```
            if (nbr_buffers[i].second != nullptr) { // if nbr_buffers[i] is not used, it is (0, nullptr)
                u32 *node_nhood = OffsetToNod...
```

[↑ Back to docs](pq_flash_index_cppm_docs.md)

### `node_set`

```
        std::mt19937 urng(rng());
        std::unordered_set<size_t> node_set;

```

[↑ Back to docs](pq_flash_index_cppm_docs.md)

### `nodes`

```
    // Second step
    // nodes ids to cache in the bfs level order which starting from the medoids node
    void CacheBfsLevels(u64 num_nodes_to_cach...
```

[↑ Back to docs](pq_flash_index_cppm_docs.md)

### `nodes_to_expand`

```

            std::vector<size_t> nodes_to_expand; // nodes to expand in this level

```

[↑ Back to docs](pq_flash_index_cppm_docs.md)

### `nodes_to_read`

```

                std::vector<size_t> nodes_to_read;
                std::vector<VectorDataType *> coord_buffers(end - start, nullptr); // nullptr for ...
```

[↑ Back to docs](pq_flash_index_cppm_docs.md)

### `normalize`

```

        // normalize query
        // cosine: normalize the query
```

[↑ Back to docs](pq_flash_index_cppm_docs.md)

### `not`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](pq_flash_index_cppm_docs.md)

### `nothing`

```
            pq_query_scratch->Initialize(this->data_dim_, aligned_query_T);
        } else { // L2: do nothing
            for (u64 i = 0; i < this->d...
```

[↑ Back to docs](pq_flash_index_cppm_docs.md)

### `now`

```

        // filter support, not used for now
        if ((filter_to_medoid_ids_.size() > 0) && (cur_level->size() < num_nodes_to_cache)) {
```

[↑ Back to docs](pq_flash_index_cppm_docs.md)

### `npts`

```
    // PQ data
    std::unique_ptr<u8[]> data_;                  // npts * [u8 * n_chunks_], store pq compressed vector
    u64 n_chunks_;            ...
```

[↑ Back to docs](pq_flash_index_cppm_docs.md)

### `nthreads`

```
        reader_->Open(disk_index_file);
        this->max_nthreads_ = num_threads;
        this->SetupThreadData(num_threads);
```

[↑ Back to docs](pq_flash_index_cppm_docs.md)

### `nullptr`

```
                std::vector<size_t> nodes_to_read;
                std::vector<VectorDataType *> coord_buffers(end - start, nullptr); // nullptr for n...
```

[↑ Back to docs](pq_flash_index_cppm_docs.md)

### `num`

```
public:
    PqFlashIndex(std::unique_ptr<AlignedFileReader> &fileReader, DiskAnnMetricType metric, u64 data_dim, u64 num_points, u64 num_pq_chunks)
  ...
```

[↑ Back to docs](pq_flash_index_cppm_docs.md)

### `num_blocks`

```
        size_t BLOCK_SIZE = 8;
        size_t num_blocks = DivRoundUp(num_cached_nodes, BLOCK_SIZE);
        for (size_t block = 0; block < num_blocks...
```

[↑ Back to docs](pq_flash_index_cppm_docs.md)

### `num_cached_nodes`

```
    void LoadCacheList(std::vector<size_t> &node_list) {
        size_t num_cached_nodes = node_list.size();

```

[↑ Back to docs](pq_flash_index_cppm_docs.md)

### `num_frozen_points_`

```

        index_file_handle->Read(&num_frozen_points_, sizeof(u64));
        u64 file_frozen_id;
```

[↑ Back to docs](pq_flash_index_cppm_docs.md)

### `num_ios`

```
        u32 hops = 0;
        u32 num_ios = 0;

```

[↑ Back to docs](pq_flash_index_cppm_docs.md)

### `num_medoids_`

```

        for (u64 miter = 0; miter < this->num_medoids_ && cur_level->size() < num_nodes_to_cache; miter++) {
            cur_level->insert(this->medo...
```

[↑ Back to docs](pq_flash_index_cppm_docs.md)

### `num_nbrs`

```
        std::vector<std::pair<size_t, std::pair<u32, size_t *>>>
            cached_nhoods; // cached id and neighbors while searching, [node_id, (num...
```

[↑ Back to docs](pq_flash_index_cppm_docs.md)

### `num_nodes_to_cache`

```
    // nodes ids to cache in the bfs level order which starting from the medoids node
    void CacheBfsLevels(u64 num_nodes_to_cache, std::vector<size...
```

[↑ Back to docs](pq_flash_index_cppm_docs.md)

### `num_points`

```
public:
    PqFlashIndex(std::unique_ptr<AlignedFileReader> &fileReader, DiskAnnMetricType metric, u64 data_dim, u64 num_points, u64 num_pq_chunks)
  ...
```

[↑ Back to docs](pq_flash_index_cppm_docs.md)

### `num_points_`

```
    PqFlashIndex(std::unique_ptr<AlignedFileReader> &fileReader, DiskAnnMetricType metric, u64 data_dim, u64 num_points, u64 num_pq_chunks)
        : ...
```

[↑ Back to docs](pq_flash_index_cppm_docs.md)

### `num_pq_chunks`

```
public:
    PqFlashIndex(std::unique_ptr<AlignedFileReader> &fileReader, DiskAnnMetricType metric, u64 data_dim, u64 num_points, u64 num_pq_chunks)
  ...
```

[↑ Back to docs](pq_flash_index_cppm_docs.md)

### `num_sector_per_node`

```
        u64 &sector_scratch_idx = query_scratch->sector_idx_;
        u64 num_sector_per_node = nnodes_per_sector_ > 0 ? 1 : DivRoundUp(max_node_len_,...
```

[↑ Back to docs](pq_flash_index_cppm_docs.md)

### `num_sectors`

```
            nullptr; // the whole buffer of all read requests aligned to DISKANN_SECTOR_LEN
        auto num_sectors = nnodes_per_sector_ > 0 ? 1 : Di...
```

[↑ Back to docs](pq_flash_index_cppm_docs.md)

### `num_seen`

```
            // 1. find beam_width top unexpanded nodes from retset
            u32 num_seen = 0;
            while (retset.HasUnexpandedNode() && fron...
```

[↑ Back to docs](pq_flash_index_cppm_docs.md)

### `num_threads`

```
    // First step
    int Load(std::string index_prefix, u32 num_threads = 1) {
        std::string pq_table_bin = index_prefix + "/pq_pivot.bin";
```

[↑ Back to docs](pq_flash_index_cppm_docs.md)

### `number`

```
                u32 *node_nhood = OffsetToNodeNhood(node_buf);
                u32 num_nbrs = *node_nhood; // the first u32 is the number of neighbors...
```

[↑ Back to docs](pq_flash_index_cppm_docs.md)

### `numeric_limits`

```
                          const LabelType &filter_labels = 0,
                          const u32 io_limit = std::numeric_limits<u32>::max(),
        ...
```

[↑ Back to docs](pq_flash_index_cppm_docs.md)


## O

### `OffsetToNode`

```
            for (auto &frontier_nhood : frontier_nhoods) {
                char *node_disk_buf = OffsetToNode(frontier_nhood.second, frontier_nhood.fi...
```

[↑ Back to docs](pq_flash_index_cppm_docs.md)

### `OffsetToNodeCoords`

```
                u64 nnbrs = (u64)(*node_buf);
                VectorDataType *node_fp_coords = OffsetToNodeCoords(node_disk_buf);
                memc...
```

[↑ Back to docs](pq_flash_index_cppm_docs.md)

### `OffsetToNodeNhood`

```
                char *node_disk_buf = OffsetToNode(frontier_nhood.second, frontier_nhood.first);
                u32 *node_buf = OffsetToNodeNhood(nod...
```

[↑ Back to docs](pq_flash_index_cppm_docs.md)

### `Open`

```
        // 4. open reader for the disk index file
        reader_->Open(disk_index_file);
        this->max_nthreads_ = num_threads;
```

[↑ Back to docs](pq_flash_index_cppm_docs.md)

### `obtain`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](pq_flash_index_cppm_docs.md)

### `offset`

```
            read.buf = buf.get() + i * num_sectors * DISKANN_SECTOR_LEN;
            read.offset = GetNodeSector(node_id) * DISKANN_SECTOR_LEN;
      ...
```

[↑ Back to docs](pq_flash_index_cppm_docs.md)

### `one`

```

        std::vector<size_t> frontier; // expanding nodes not found in cache in one iteration, needs to read from disk
        frontier.push_back(2 * ...
```

[↑ Back to docs](pq_flash_index_cppm_docs.md)

### `only`

```
        } else {
            // only ssd search scratch, exclude async read ctx
            for (u64 thread = 0; thread < nthreads; thread++) {
```

[↑ Back to docs](pq_flash_index_cppm_docs.md)

### `open`

```

        // 4. open reader for the disk index file
        reader_->Open(disk_index_file);
```

[↑ Back to docs](pq_flash_index_cppm_docs.md)

### `order`

```
    // Second step
    // nodes ids to cache in the bfs level order which starting from the medoids node
    void CacheBfsLevels(u64 num_nodes_to_cach...
```

[↑ Back to docs](pq_flash_index_cppm_docs.md)

### `org`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](pq_flash_index_cppm_docs.md)

### `other`

```

    PqFlashIndex(This &&other)
        : data_dim_(other.data_dim_), num_points_(other.num_points_), n_chunks_(other.n_chunks_), metric_(other.metric...
```

[↑ Back to docs](pq_flash_index_cppm_docs.md)

### `output`

```
        LOG_DEBUG(fmt::format("Beam search hops {}: {} nodes expanded, {} cmps,  {} ios", hops, full_retset.size(), cmps, num_ios));
        // copy t...
```

[↑ Back to docs](pq_flash_index_cppm_docs.md)


## P

### `PopulateChunkDistances`

```
            pq_query_scratch->aligned_pqtable_dist_scratch_;        // pq_dists stores query to each PQ chunk centers distances (n_chunks * n_centers)...
```

[↑ Back to docs](pq_flash_index_cppm_docs.md)

### `PqDistLookup`

```
                            pq_coord_scratch); // aggregate pq compressed coords of ids into pq_coord_scratch
            PqDistLookup(pq_coord_scratc...
```

[↑ Back to docs](pq_flash_index_cppm_docs.md)

### `PqFlashIndex`

```
export template <typename VectorDataType, typename LabelType>
class PqFlashIndex {
    using This = PqFlashIndex<VectorDataType, LabelType>;
```

[↑ Back to docs](pq_flash_index_cppm_docs.md)

### `PqScratch`

```
        auto query_scratch = manager.ScratchSpace();
        auto pq_query_scratch = query_scratch->PqScratch();

```

[↑ Back to docs](pq_flash_index_cppm_docs.md)

### `PreprocessQuery`

```
        // query <-> PQ chunk centers distances
        pq_table_->PreprocessQuery(query_rotated);
        f32 *pq_dists =
```

[↑ Back to docs](pq_flash_index_cppm_docs.md)

### `Push`

```
                SsdQueryScratch<VectorDataType> *scratch = new SsdQueryScratch<VectorDataType>(this->aligned_dim_, visited_reserve);
                t...
```

[↑ Back to docs](pq_flash_index_cppm_docs.md)

### `pair`

```
                std::vector<VectorDataType *> coord_buffers(end - start, nullptr); // nullptr for not reading coord in ReadNodes()
                std...
```

[↑ Back to docs](pq_flash_index_cppm_docs.md)

### `path`

```
    // read pq compressed vectors from disk to this->data_
    void LoadPqCompressedVec(std::string pq_compressed_vectors_path) {
        this->data_ ...
```

[↑ Back to docs](pq_flash_index_cppm_docs.md)

### `per`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](pq_flash_index_cppm_docs.md)

### `percent`

```
        if (num_nodes_to_cache > tenp_nodes) {
            Status status = Status::NotSupport("DiskAnn(): num_nodes_to_cache should be less than 10 pe...
```

[↑ Back to docs](pq_flash_index_cppm_docs.md)

### `permissions`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](pq_flash_index_cppm_docs.md)

### `point`

```
public:
    PqFlashIndex(std::unique_ptr<AlignedFileReader> &fileReader, DiskAnnMetricType metric, u64 data_dim, u64 num_points, u64 num_pq_chunks)
  ...
```

[↑ Back to docs](pq_flash_index_cppm_docs.md)

### `pointers`

```

        // pointers to buffers for data
        VectorDataType *data_buf = query_scratch->coord_scratch_;
```

[↑ Back to docs](pq_flash_index_cppm_docs.md)

### `points`

```
public:
    PqFlashIndex(std::unique_ptr<AlignedFileReader> &fileReader, DiskAnnMetricType metric, u64 data_dim, u64 num_points, u64 num_pq_chunks)
  ...
```

[↑ Back to docs](pq_flash_index_cppm_docs.md)

### `populate`

```
            pq_query_scratch->aligned_pqtable_dist_scratch_;        // pq_dists stores query to each PQ chunk centers distances (n_chunks * n_centers)...
```

[↑ Back to docs](pq_flash_index_cppm_docs.md)

### `pq_compressed_vectors`

```
        std::string pq_table_bin = index_prefix + "/pq_pivot.bin";
        std::string pq_compressed_vectors = index_prefix + "/pqCompressed_data.bin"...
```

[↑ Back to docs](pq_flash_index_cppm_docs.md)

### `pq_compressed_vectors_path`

```
    // read pq compressed vectors from disk to this->data_
    void LoadPqCompressedVec(std::string pq_compressed_vectors_path) {
        this->data_ ...
```

[↑ Back to docs](pq_flash_index_cppm_docs.md)

### `pq_coord_scratch`

```
        f32 *dist_scratch = pq_query_scratch->aligned_dist_scratch_;
        u8 *pq_coord_scratch = pq_query_scratch->aligned_pq_coord_scratch_;

```

[↑ Back to docs](pq_flash_index_cppm_docs.md)

### `pq_data_handle`

```
        auto read_buf = std::make_unique<u32[]>(this->num_points_ * this->n_chunks_ * sizeof(u32));
        auto [pq_data_handle, status] = VirtualSto...
```

[↑ Back to docs](pq_flash_index_cppm_docs.md)

### `pq_dists`

```
        pq_table_->PreprocessQuery(query_rotated);
        f32 *pq_dists =
            pq_query_scratch->aligned_pqtable_dist_scratch_;        // pq_d...
```

[↑ Back to docs](pq_flash_index_cppm_docs.md)

### `pq_flash_index`

```

export module infinity_core:pq_flash_index;

```

[↑ Back to docs](pq_flash_index_cppm_docs.md)

### `pq_pivot`

```
    int Load(std::string index_prefix, u32 num_threads = 1) {
        std::string pq_table_bin = index_prefix + "/pq_pivot.bin";
        std::string p...
```

[↑ Back to docs](pq_flash_index_cppm_docs.md)

### `pq_query_scratch`

```
        auto query_scratch = manager.ScratchSpace();
        auto pq_query_scratch = query_scratch->PqScratch();

```

[↑ Back to docs](pq_flash_index_cppm_docs.md)

### `pq_table_`

```
        dist_cmp_float_ = std::make_shared<DiskAnnDistance<f32>>(metric);
        pq_table_ = std::make_unique<FixedChunkPQTable>(data_dim, n_chunks_)...
```

[↑ Back to docs](pq_flash_index_cppm_docs.md)

### `pq_table_bin`

```
    int Load(std::string index_prefix, u32 num_threads = 1) {
        std::string pq_table_bin = index_prefix + "/pq_pivot.bin";
        std::string p...
```

[↑ Back to docs](pq_flash_index_cppm_docs.md)

### `precision`

```
        retset.Reserve(l_search);
        std::vector<Neighbor> &full_retset = query_scratch->full_retset_; // store all expanded nodes' full precisio...
```

[↑ Back to docs](pq_flash_index_cppm_docs.md)

### `prefetched`

```

                // process prefetched nhood
                for (u64 m = 0; m < nnbrs; m++) {
```

[↑ Back to docs](pq_flash_index_cppm_docs.md)

### `prev_level`

```

        std::unique_ptr<std::unordered_set<size_t>> cur_level, prev_level;
        cur_level = std::make_unique<std::unordered_set<size_t>>();
```

[↑ Back to docs](pq_flash_index_cppm_docs.md)

### `priority`

```
        std::unordered_set<size_t> &visited = query_scratch->visited_;
        NeighborPriorityQueue &retset = query_scratch->retset_; // priority que...
```

[↑ Back to docs](pq_flash_index_cppm_docs.md)

### `private`

```

private:
    // read pq compressed vectors from disk to this->data_
```

[↑ Back to docs](pq_flash_index_cppm_docs.md)

### `process`

```
                auto read_status = ReadNodes(nodes_to_read, coord_buffers, nbr_buffers);
                // process nhood buffer of each readed expand...
```

[↑ Back to docs](pq_flash_index_cppm_docs.md)

### `ptr`

```
public:
    PqFlashIndex(std::unique_ptr<AlignedFileReader> &fileReader, DiskAnnMetricType metric, u64 data_dim, u64 num_points, u64 num_pq_chunks)
  ...
```

[↑ Back to docs](pq_flash_index_cppm_docs.md)

### `public`

```

public:
    PqFlashIndex(std::unique_ptr<AlignedFileReader> &fileReader, DiskAnnMetricType metric, u64 data_dim, u64 num_points, u64 num_pq_chunks)
```

[↑ Back to docs](pq_flash_index_cppm_docs.md)

### `push`

```
                node_set.insert(id);
                nodes_to_expand.push_back(id);
            }
```

[↑ Back to docs](pq_flash_index_cppm_docs.md)

### `push_back`

```
                node_set.insert(id);
                nodes_to_expand.push_back(id);
            }
```

[↑ Back to docs](pq_flash_index_cppm_docs.md)


## Q

### `QueryStats`

```
                          const bool use_reorder_data = false,
                          QueryStats *stats = nullptr) {
        if (!this->load_flag_)...
```

[↑ Back to docs](pq_flash_index_cppm_docs.md)

### `query`

```
            this->reader_->Close();
            ScratchStoreManager<SsdQueryScratch<VectorDataType>> manager(this->ssd_query_data_);
            manag...
```

[↑ Back to docs](pq_flash_index_cppm_docs.md)

### `query1`

```
    // Fourth step
    void CachedBeamSearch(const VectorDataType *query1,
                          const u64 k_search,
```

[↑ Back to docs](pq_flash_index_cppm_docs.md)

### `query_float`

```
        VectorDataType *aligned_query_T = query_scratch->AlignedQueryT();
        f32 *query_float = pq_query_scratch->aligned_query_float_;
        f...
```

[↑ Back to docs](pq_flash_index_cppm_docs.md)

### `query_norm`

```

        f32 query_norm = 0;
        VectorDataType *aligned_query_T = query_scratch->AlignedQueryT();
```

[↑ Back to docs](pq_flash_index_cppm_docs.md)

### `query_rotated`

```
        f32 *query_float = pq_query_scratch->aligned_query_float_;
        f32 *query_rotated = pq_query_scratch->rotated_query_;

```

[↑ Back to docs](pq_flash_index_cppm_docs.md)

### `query_scratch`

```
        ScratchStoreManager<SsdQueryScratch<VectorDataType>> manager(this->ssd_query_data_);
        auto query_scratch = manager.ScratchSpace();
    ...
```

[↑ Back to docs](pq_flash_index_cppm_docs.md)

### `queue`

```
        std::unordered_set<size_t> &visited = query_scratch->visited_;
        NeighborPriorityQueue &retset = query_scratch->retset_; // priority que...
```

[↑ Back to docs](pq_flash_index_cppm_docs.md)


## R

### `Read`

```
public:
    PqFlashIndex(std::unique_ptr<AlignedFileReader> &fileReader, DiskAnnMetricType metric, u64 data_dim, u64 num_points, u64 num_pq_chunks)
  ...
```

[↑ Back to docs](pq_flash_index_cppm_docs.md)

### `ReadNodes`

```
                std::vector<size_t> nodes_to_read;
                std::vector<VectorDataType *> coord_buffers(end - start, nullptr); // nullptr for n...
```

[↑ Back to docs](pq_flash_index_cppm_docs.md)

### `RecoverableError`

```
            Status status = Status::NotSupport("DiskAnn(): num_nodes_to_cache should be less than 10 percent of num_points");
            RecoverableE...
```

[↑ Back to docs](pq_flash_index_cppm_docs.md)

### `Reserve`

```
        NeighborPriorityQueue &retset = query_scratch->retset_; // priority queue for beam search, store pq distances to query
        retset.Reserve(...
```

[↑ Back to docs](pq_flash_index_cppm_docs.md)

### `Reset`

```

        query_scratch->Reset();

```

[↑ Back to docs](pq_flash_index_cppm_docs.md)

### `RoundUp`

```
        : data_dim_(data_dim), num_points_(num_points), n_chunks_(num_pq_chunks), metric_(metric), reader_(std::move(fileReader)) {
        this->alig...
```

[↑ Back to docs](pq_flash_index_cppm_docs.md)

### `random_device`

```
    void CacheBfsLevels(u64 num_nodes_to_cache, std::vector<size_t> &node_list, const bool shuffle = false) {
        std::random_device rng;
        ...
```

[↑ Back to docs](pq_flash_index_cppm_docs.md)

### `read`

```
    PqFlashIndex(std::unique_ptr<AlignedFileReader> &fileReader, DiskAnnMetricType metric, u64 data_dim, u64 num_points, u64 num_pq_chunks)
        : ...
```

[↑ Back to docs](pq_flash_index_cppm_docs.md)

### `read_buf`

```
        this->data_ = std::make_unique<u8[]>(this->num_points_ * this->n_chunks_);
        auto read_buf = std::make_unique<u32[]>(this->num_points_ *...
```

[↑ Back to docs](pq_flash_index_cppm_docs.md)

### `read_reqs`

```
        frontier_nhoods.reserve(2 * beam_width);
        std::vector<AlignedRead> frontier_read_reqs;
        frontier_read_reqs.reserve(2 * beam_widt...
```

[↑ Back to docs](pq_flash_index_cppm_docs.md)

### `read_status`

```

                auto read_status = ReadNodes(nodes_to_read, coord_buffers, nbr_buffers);
                // process nhood buffer of each readed expan...
```

[↑ Back to docs](pq_flash_index_cppm_docs.md)

### `readed`

```
                auto read_status = ReadNodes(nodes_to_read, coord_buffers, nbr_buffers);
                // process nhood buffer of each readed expand...
```

[↑ Back to docs](pq_flash_index_cppm_docs.md)

### `reader`

```
    PqFlashIndex(std::unique_ptr<AlignedFileReader> &fileReader, DiskAnnMetricType metric, u64 data_dim, u64 num_points, u64 num_pq_chunks)
        : ...
```

[↑ Back to docs](pq_flash_index_cppm_docs.md)

### `reader_`

```
    PqFlashIndex(std::unique_ptr<AlignedFileReader> &fileReader, DiskAnnMetricType metric, u64 data_dim, u64 num_points, u64 num_pq_chunks)
        : ...
```

[↑ Back to docs](pq_flash_index_cppm_docs.md)

### `reading`

```
                std::vector<size_t> nodes_to_read;
                std::vector<VectorDataType *> coord_buffers(end - start, nullptr); // nullptr for n...
```

[↑ Back to docs](pq_flash_index_cppm_docs.md)

### `reads`

```
    // First step
    int Load(std::string index_prefix, u32 num_threads = 1) {
        std::string pq_table_bin = index_prefix + "/pq_pivot.bin";
```

[↑ Back to docs](pq_flash_index_cppm_docs.md)

### `real`

```
            if (dummy_pts_.find(key) != dummy_pts_.end()) {
                indices[i] = this->dummy_to_real_map_[key];
            }
```

[↑ Back to docs](pq_flash_index_cppm_docs.md)

### `reinterpret_cast`

```
        AllocAligned((void **)&tmp_coord_cache_ptr, coord_cache_buf_len * sizeof(VectorDataType), 8 * sizeof(VectorDataType));
        this->coord_cac...
```

[↑ Back to docs](pq_flash_index_cppm_docs.md)

### `reorder_data_exists_`

```
        }
        index_file_handle->Read(&reorder_data_exists_, sizeof(u64));

```

[↑ Back to docs](pq_flash_index_cppm_docs.md)

### `requests`

```

    // process a batch of read requests of nodes data in disk index file
    // return a vector of bool indicating whether each node is read successf...
```

[↑ Back to docs](pq_flash_index_cppm_docs.md)

### `required`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](pq_flash_index_cppm_docs.md)

### `reserve`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](pq_flash_index_cppm_docs.md)

### `reserved`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](pq_flash_index_cppm_docs.md)

### `reset`

```
        AllocAligned((void **)&tmp_coord_cache_ptr, coord_cache_buf_len * sizeof(VectorDataType), 8 * sizeof(VectorDataType));
        this->coord_cac...
```

[↑ Back to docs](pq_flash_index_cppm_docs.md)

### `results`

```
        LOG_DEBUG(fmt::format("Beam search hops {}: {} nodes expanded, {} cmps,  {} ios", hops, full_retset.size(), cmps, num_ios));
        // copy t...
```

[↑ Back to docs](pq_flash_index_cppm_docs.md)

### `retset`

```
        std::unordered_set<size_t> &visited = query_scratch->visited_;
        NeighborPriorityQueue &retset = query_scratch->retset_; // priority que...
```

[↑ Back to docs](pq_flash_index_cppm_docs.md)

### `retset_`

```
        std::unordered_set<size_t> &visited = query_scratch->visited_;
        NeighborPriorityQueue &retset = query_scratch->retset_; // priority que...
```

[↑ Back to docs](pq_flash_index_cppm_docs.md)

### `return`

```
        auto fileReader = AlignedFileReader::Make();
        return std::make_unique<This>(fileReader, metric, data_dim, num_points, num_pq_chunks);
 ...
```

[↑ Back to docs](pq_flash_index_cppm_docs.md)

### `retval`

```
        std::vector<AlignedRead> read_reqs;
        std::vector<bool> retval(node_ids.size(), true);

```

[↑ Back to docs](pq_flash_index_cppm_docs.md)

### `rights`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](pq_flash_index_cppm_docs.md)

### `rng`

```
    void CacheBfsLevels(u64 num_nodes_to_cache, std::vector<size_t> &node_list, const bool shuffle = false) {
        std::random_device rng;
        ...
```

[↑ Back to docs](pq_flash_index_cppm_docs.md)

### `rotated_query_`

```
        f32 *query_float = pq_query_scratch->aligned_query_float_;
        f32 *query_rotated = pq_query_scratch->rotated_query_;

```

[↑ Back to docs](pq_flash_index_cppm_docs.md)

### `round`

```

        u64 tenp_nodes = (u64)(std::round(this->num_points_ * 0.1));
        if (num_nodes_to_cache > tenp_nodes) {
```

[↑ Back to docs](pq_flash_index_cppm_docs.md)


## S

### `SSDThreadData`

```
    u64 max_nthreads_; // max number of threads to use
    // ConcurrentQueue<SSDThreadData<VectorDataType> *> thread_data_; // thread data for async ...
```

[↑ Back to docs](pq_flash_index_cppm_docs.md)

### `ScratchSpace`

```
        ScratchStoreManager<SsdQueryScratch<VectorDataType>> manager(this->ssd_query_data_);
        auto query_scratch = manager.ScratchSpace();
    ...
```

[↑ Back to docs](pq_flash_index_cppm_docs.md)

### `ScratchStoreManager`

```
            this->reader_->Close();
            ScratchStoreManager<SsdQueryScratch<VectorDataType>> manager(this->ssd_query_data_);
            manag...
```

[↑ Back to docs](pq_flash_index_cppm_docs.md)

### `Second`

```

    // Second step
    // nodes ids to cache in the bfs level order which starting from the medoids node
```

[↑ Back to docs](pq_flash_index_cppm_docs.md)

### `See`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](pq_flash_index_cppm_docs.md)

### `SetupThreadData`

```
        this->max_nthreads_ = num_threads;
        this->SetupThreadData(num_threads);

```

[↑ Back to docs](pq_flash_index_cppm_docs.md)

### `SsdQueryScratch`

```
            this->reader_->Close();
            ScratchStoreManager<SsdQueryScratch<VectorDataType>> manager(this->ssd_query_data_);
            manag...
```

[↑ Back to docs](pq_flash_index_cppm_docs.md)

### `Status`

```
        if (num_nodes_to_cache > tenp_nodes) {
            Status status = Status::NotSupport("DiskAnn(): num_nodes_to_cache should be less than 10 pe...
```

[↑ Back to docs](pq_flash_index_cppm_docs.md)

### `scratch`

```
        ScratchStoreManager<SsdQueryScratch<VectorDataType>> manager(this->ssd_query_data_);
        auto query_scratch = manager.ScratchSpace();
    ...
```

[↑ Back to docs](pq_flash_index_cppm_docs.md)

### `search`

```
    void CachedBeamSearch(const VectorDataType *query1,
                          const u64 k_search,
                          const u64 l_search,
```

[↑ Back to docs](pq_flash_index_cppm_docs.md)

### `searching`

```

        // searching start from the best medoid
        compute_dists(&best_medoid, (size_t)1, dist_scratch);
```

[↑ Back to docs](pq_flash_index_cppm_docs.md)

### `second`

```
            for (auto &x : filter_to_medoid_ids_) {
                for (auto &y : x.second) {
                    cur_level->insert(y);
```

[↑ Back to docs](pq_flash_index_cppm_docs.md)

### `sector`

```

        // sector scratch
        char *sector_scratch = query_scratch->sector_scratch_;
```

[↑ Back to docs](pq_flash_index_cppm_docs.md)

### `sector_buf`

```
    // get the offset of a node in its start sector buffer
    inline char *OffsetToNode(char *sector_buf, size_t node_id) {
        return sector_buf...
```

[↑ Back to docs](pq_flash_index_cppm_docs.md)

### `sector_idx_`

```
        char *sector_scratch = query_scratch->sector_scratch_;
        u64 &sector_scratch_idx = query_scratch->sector_idx_;
        u64 num_sector_pe...
```

[↑ Back to docs](pq_flash_index_cppm_docs.md)

### `sector_num_`

```
        index_file_handle->Read(&nnodes_per_sector_, sizeof(u64));
        index_file_handle->Read(&sector_num_, sizeof(u64));
        max_degree_ = (...
```

[↑ Back to docs](pq_flash_index_cppm_docs.md)

### `sector_scratch`

```
        // sector scratch
        char *sector_scratch = query_scratch->sector_scratch_;
        u64 &sector_scratch_idx = query_scratch->sector_idx_;
```

[↑ Back to docs](pq_flash_index_cppm_docs.md)

### `sector_scratch_`

```
        // sector scratch
        char *sector_scratch = query_scratch->sector_scratch_;
        u64 &sector_scratch_idx = query_scratch->sector_idx_;
```

[↑ Back to docs](pq_flash_index_cppm_docs.md)

### `sector_scratch_idx`

```
        char *sector_scratch = query_scratch->sector_scratch_;
        u64 &sector_scratch_idx = query_scratch->sector_idx_;
        u64 num_sector_pe...
```

[↑ Back to docs](pq_flash_index_cppm_docs.md)

### `sectors`

```
            nullptr; // the whole buffer of all read requests aligned to DISKANN_SECTOR_LEN
        auto num_sectors = nnodes_per_sector_ > 0 ? 1 : Di...
```

[↑ Back to docs](pq_flash_index_cppm_docs.md)

### `shared_ptr`

```

    std::shared_ptr<DiskAnnDistance<VectorDataType>> dist_cmp_;
    std::shared_ptr<DiskAnnDistance<f32>> dist_cmp_float_;
```

[↑ Back to docs](pq_flash_index_cppm_docs.md)

### `should`

```
        if (num_nodes_to_cache > tenp_nodes) {
            Status status = Status::NotSupport("DiskAnn(): num_nodes_to_cache should be less than 10 pe...
```

[↑ Back to docs](pq_flash_index_cppm_docs.md)

### `shuffle`

```
    // nodes ids to cache in the bfs level order which starting from the medoids node
    void CacheBfsLevels(u64 num_nodes_to_cache, std::vector<size...
```

[↑ Back to docs](pq_flash_index_cppm_docs.md)

### `sign`

```
                if (metric_ == DiskAnnMetricType::IP) {
                    // flip the sign to convert min to max
                    distances[i] = ...
```

[↑ Back to docs](pq_flash_index_cppm_docs.md)

### `simde`

```
#elif defined(__GNUC__) && defined(__aarch64__)
#include <simde/x86/sse.h>
#endif
```

[↑ Back to docs](pq_flash_index_cppm_docs.md)

### `size`

```
    // nodes ids to cache in the bfs level order which starting from the medoids node
    void CacheBfsLevels(u64 num_nodes_to_cache, std::vector<size...
```

[↑ Back to docs](pq_flash_index_cppm_docs.md)

### `size_t`

```
    // nodes ids to cache in the bfs level order which starting from the medoids node
    void CacheBfsLevels(u64 num_nodes_to_cache, std::vector<size...
```

[↑ Back to docs](pq_flash_index_cppm_docs.md)

### `sizeof`

```
        nhood_cache_buf_ = std::make_unique<size_t[]>(num_cached_nodes * (max_degree_ + 1));
        memset(nhood_cache_buf_.get(), 0, sizeof(size_t) ...
```

[↑ Back to docs](pq_flash_index_cppm_docs.md)

### `skip`

```

    // locate the offset of the neighbor data from the start sector buffer(i.e. skip the vector data)
    inline u32 *OffsetToNodeNhood(char *node_bu...
```

[↑ Back to docs](pq_flash_index_cppm_docs.md)


## T

### `Third`

```

    // Third step
    // load cache list from disk index
```

[↑ Back to docs](pq_flash_index_cppm_docs.md)

### `This`

```
class PqFlashIndex {
    using This = PqFlashIndex<VectorDataType, LabelType>;

```

[↑ Back to docs](pq_flash_index_cppm_docs.md)


## U

### `Unless`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](pq_flash_index_cppm_docs.md)

### `UnrecoverableError`

```
        if (!status.ok()) {
            UnrecoverableError(status.message());
        }
```

[↑ Back to docs](pq_flash_index_cppm_docs.md)

### `UseMedoidsDataAsCentroids`

```
        // 6. load medoids data as centroids
        this->UseMedoidsDataAsCentroids();

```

[↑ Back to docs](pq_flash_index_cppm_docs.md)


## V

### `VectorDataType`

```

export template <typename VectorDataType, typename LabelType>
class PqFlashIndex {
```

[↑ Back to docs](pq_flash_index_cppm_docs.md)

### `Version`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](pq_flash_index_cppm_docs.md)

### `VirtualStore`

```
        auto read_buf = std::make_unique<u32[]>(this->num_points_ * this->n_chunks_ * sizeof(u32));
        auto [pq_data_handle, status] = VirtualSto...
```

[↑ Back to docs](pq_flash_index_cppm_docs.md)


## W

### `WARRANTIES`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](pq_flash_index_cppm_docs.md)

### `WITHOUT`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](pq_flash_index_cppm_docs.md)


## Y

### `You`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](pq_flash_index_cppm_docs.md)


## _

### `_mm_prefetch`

```
        VectorDataType *data_buf = query_scratch->coord_scratch_;
        _mm_prefetch((char *)(data_buf), _MM_HINT_T1);

```

[↑ Back to docs](pq_flash_index_cppm_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
