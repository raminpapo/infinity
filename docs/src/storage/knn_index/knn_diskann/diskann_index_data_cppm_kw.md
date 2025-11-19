# Keywords Index: diskann_index_data.cppm

**Source:** `src/storage/knn_index/knn_diskann/diskann_index_data.cppm`
**Total Keywords:** 366

---


## A

### `ANY`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](diskann_index_data_cppm_docs.md)

### `All`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](diskann_index_data_cppm_docs.md)

### `Apache`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](diskann_index_data_cppm_docs.md)

### `Append`

```
        output_file_meta[9] = disk_index_file_size;
        index_file_handle.Append(output_file_meta.data(), DISKANN_SECTOR_LEN);

```

[↑ Back to docs](diskann_index_data_cppm_docs.md)

### `actual_file_size`

```
        size_t ndims = dimension_;
        size_t actual_file_size = 0;
        u32 width;
```

[↑ Back to docs](diskann_index_data_cppm_docs.md)

### `after`

```
        full_pivot_data_;             // pivot data for all chunks, every num_pq_chunks chunks are combined into a dim vector [num_centers * dim]
    ...
```

[↑ Back to docs](diskann_index_data_cppm_docs.md)

### `agreed`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](diskann_index_data_cppm_docs.md)

### `all`

```
    std::shared_ptr<f32[]>
        full_pivot_data_;             // pivot data for all chunks, every num_pq_chunks chunks are combined into a dim vect...
```

[↑ Back to docs](diskann_index_data_cppm_docs.md)

### `already`

```
        if (loaded_) {
            UnrecoverableError("DiskAnnIndexData::BuildIndex(): Index data already exists.");
        }
```

[↑ Back to docs](diskann_index_data_cppm_docs.md)

### `and`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](diskann_index_data_cppm_docs.md)

### `apache`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](diskann_index_data_cppm_docs.md)

### `append_reorder_data`

```
        output_file_meta[7] = vamana_frozen_loc;
        u64 append_reorder_data = 0; // whether use reorder data, not used for now
        output_fil...
```

[↑ Back to docs](diskann_index_data_cppm_docs.md)

### `applicable`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](diskann_index_data_cppm_docs.md)

### `are`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](diskann_index_data_cppm_docs.md)

### `assert`

```

#include <cassert>

```

[↑ Back to docs](diskann_index_data_cppm_docs.md)

### `atomic`

```
private:
    std::atomic<bool> loaded_{false};
    MetricType metric_{metric};
```

[↑ Back to docs](diskann_index_data_cppm_docs.md)

### `auto`

```

        auto [data_file_handle, data_file_status] = VirtualStore::Open(data_file_path_, FileAccessMode::kRead);
        if (!data_file_status.ok()) {
```

[↑ Back to docs](diskann_index_data_cppm_docs.md)


## B

### `BASIS`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](diskann_index_data_cppm_docs.md)

### `Build`

```
    // build vamana graph and merge graph with num_parts_
    void BuildMergedVamanaIndex(LocalFileHandle &data_file_handle, LocalFileHandle &mem_inde...
```

[↑ Back to docs](diskann_index_data_cppm_docs.md)

### `BuildIndex`

```
    // build index from data file
    void BuildIndex(const u32 dimension,
                    const u32 data_num,
```

[↑ Back to docs](diskann_index_data_cppm_docs.md)

### `BuildMergedVamanaIndex`

```
    // build vamana graph and merge graph with num_parts_
    void BuildMergedVamanaIndex(LocalFileHandle &data_file_handle, LocalFileHandle &mem_inde...
```

[↑ Back to docs](diskann_index_data_cppm_docs.md)

### `bin`

```
    std::shared_ptr<f32[]>
        full_pivot_data_;             // pivot data for all chunks, every num_pq_chunks chunks are combined into a dim vect...
```

[↑ Back to docs](diskann_index_data_cppm_docs.md)

### `bool`

```
private:
    std::atomic<bool> loaded_{false};
    MetricType metric_{metric};
```

[↑ Back to docs](diskann_index_data_cppm_docs.md)

### `buf`

```

        std::unique_ptr<char[]> sector_buf = std::make_unique<char[]>(DISKANN_SECTOR_LEN);                             // sector buffer
        std::...
```

[↑ Back to docs](diskann_index_data_cppm_docs.md)

### `buffer`

```

        std::unique_ptr<char[]> sector_buf = std::make_unique<char[]>(DISKANN_SECTOR_LEN);                             // sector buffer
        std::...
```

[↑ Back to docs](diskann_index_data_cppm_docs.md)

### `build`

```
private:
    // build vamana graph and merge graph with num_parts_
    void BuildMergedVamanaIndex(LocalFileHandle &data_file_handle, LocalFileHandle ...
```

[↑ Back to docs](diskann_index_data_cppm_docs.md)

### `building`

```
            BuildMergedVamanaIndex(*data_file_handle, *mem_index_file_handle, labels_);
            LOG_TRACE(fmt::format("Finished building and mergi...
```

[↑ Back to docs](diskann_index_data_cppm_docs.md)


## C

### `CONDITIONS`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](diskann_index_data_cppm_docs.md)

### `Copyright`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](diskann_index_data_cppm_docs.md)

### `CreateDiskLayout`

```

    void CreateDiskLayout(LocalFileHandle &data_file_handle, LocalFileHandle &mem_index_file_handle, LocalFileHandle &index_file_handle) {
        si...
```

[↑ Back to docs](diskann_index_data_cppm_docs.md)

### `candidates`

```
    u32 R_{};             // max degree
    u32 L_{};             // length of candidates list
    u32 num_pq_chunks_{}; // pq chunks num
```

[↑ Back to docs](diskann_index_data_cppm_docs.md)

### `cassert`

```

#include <cassert>

```

[↑ Back to docs](diskann_index_data_cppm_docs.md)

### `centering`

```

            bool make_zero_mean = true; // mean subtraction for centering, not for inner product
            if (metric_ == MetricType::kMetricInnerP...
```

[↑ Back to docs](diskann_index_data_cppm_docs.md)

### `centers`

```
    u32 num_parts_{};     // Vamana slices num
    u32 num_centers_{};   // kmeans centers num

```

[↑ Back to docs](diskann_index_data_cppm_docs.md)

### `centroid_`

```
        full_pivot_data_;             // pivot data for all chunks, every num_pq_chunks chunks are combined into a dim vector [num_centers * dim]
    ...
```

[↑ Back to docs](diskann_index_data_cppm_docs.md)

### `centroids`

```
        full_pivot_data_;             // pivot data for all chunks, every num_pq_chunks chunks are combined into a dim vector [num_centers * dim]
    ...
```

[↑ Back to docs](diskann_index_data_cppm_docs.md)

### `char`

```

        std::unique_ptr<char[]> sector_buf = std::make_unique<char[]>(DISKANN_SECTOR_LEN);                             // sector buffer
        std::...
```

[↑ Back to docs](diskann_index_data_cppm_docs.md)

### `chunk`

```
    u32 L_{};             // length of candidates list
    u32 num_pq_chunks_{}; // pq chunks num
    u32 num_parts_{};     // Vamana slices num
```

[↑ Back to docs](diskann_index_data_cppm_docs.md)

### `chunk_offsets_`

```
    std::vector<u32> rearrangement_;  // the dimensions in the order of chunks
    std::vector<u32> chunk_offsets_;  // the starting index of each chu...
```

[↑ Back to docs](diskann_index_data_cppm_docs.md)

### `chunks`

```
    u32 L_{};             // length of candidates list
    u32 num_pq_chunks_{}; // pq chunks num
    u32 num_parts_{};     // Vamana slices num
```

[↑ Back to docs](diskann_index_data_cppm_docs.md)

### `class`

```
export template <typename VectorDataType, typename LabelType, MetricType metric>
class DiskAnnIndexData {
    using MemVamana = MemVamana<VectorDataTy...
```

[↑ Back to docs](diskann_index_data_cppm_docs.md)

### `clean`

```

        // step 5. save sample data and clean mem vamana
        {
```

[↑ Back to docs](diskann_index_data_cppm_docs.md)

### `combined`

```
    std::shared_ptr<f32[]>
        full_pivot_data_;             // pivot data for all chunks, every num_pq_chunks chunks are combined into a dim vect...
```

[↑ Back to docs](diskann_index_data_cppm_docs.md)

### `compat`

```

import std.compat;
import third_party;
```

[↑ Back to docs](diskann_index_data_cppm_docs.md)

### `compliance`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](diskann_index_data_cppm_docs.md)

### `compress`

```

        // step 2. generate pq pivots from training data and compress pq data
        {
```

[↑ Back to docs](diskann_index_data_cppm_docs.md)

### `const`

```
        train_ids_handle.Append(&this->train_size_, sizeof(u32));
        u32 const_one = 1;
        train_ids_handle.Append(&const_one, sizeof(u32));
```

[↑ Back to docs](diskann_index_data_cppm_docs.md)

### `const_one`

```
        train_ids_handle.Append(&this->train_size_, sizeof(u32));
        u32 const_one = 1;
        train_ids_handle.Append(&const_one, sizeof(u32));
```

[↑ Back to docs](diskann_index_data_cppm_docs.md)

### `copy`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](diskann_index_data_cppm_docs.md)

### `create`

```

        // step 4. create disk layout
        {
```

[↑ Back to docs](diskann_index_data_cppm_docs.md)

### `creating`

```
            CreateDiskLayout(*data_file_handle, *mem_index_file_handle, *index_file_handle);
            LOG_TRACE(fmt::format("Finished creating disk...
```

[↑ Back to docs](diskann_index_data_cppm_docs.md)

### `cur_node_coord`

```
        std::unique_ptr<char[]> node_buf = std::make_unique<char[]>(max_node_len);                                     // node buffer
        std::uni...
```

[↑ Back to docs](diskann_index_data_cppm_docs.md)

### `cur_node_id`

```

        u64 cur_node_id = 0;
        if (nnodes_per_sector > 0) { // Write multiple nodes per sector
```

[↑ Back to docs](diskann_index_data_cppm_docs.md)


## D

### `DISKANN_MAX_PQ_CHUNKS`

```
        num_pq_chunks_ = std::min(num_pq_chunks_, static_cast<u32>(dimension));
        num_pq_chunks_ = std::min(num_pq_chunks_, static_cast<u32>(DIS...
```

[↑ Back to docs](diskann_index_data_cppm_docs.md)

### `DISKANN_NUM_CENTERS`

```
    DiskAnnIndexData() = default;
    DiskAnnIndexData(u32 dimension, size_t data_num, u32 R, u32 L, u32 num_pq_chunks, u32 num_parts, u32 num_centers...
```

[↑ Back to docs](diskann_index_data_cppm_docs.md)

### `DISKANN_NUM_KMEANS_REPS`

```
                                                 num_pq_chunks_,
                                                 DISKANN_NUM_KMEANS_REPS,
           ...
```

[↑ Back to docs](diskann_index_data_cppm_docs.md)

### `DISKANN_SECTOR_LEN`

```
        u64 max_node_len = (width) * sizeof(size_t) + sizeof(u32) + ndims * sizeof(VectorDataType); // graph node + vector
        u32 nnodes_per_sect...
```

[↑ Back to docs](diskann_index_data_cppm_docs.md)

### `DISKANN_TRAINING_SET_SIZE`

```
            u32 train_size;
            p_val_ = ((f64)DISKANN_TRAINING_SET_SIZE / (f64)data_num);
            if (data_num > DISKANN_TRAINING_SET_SIZ...
```

[↑ Back to docs](diskann_index_data_cppm_docs.md)

### `Delete`

```
            // train_data_ids.reset();
            LOG_INFO(fmt::format("Delete diskann mem index file: {}", mem_index_file_path_.string()));
        ...
```

[↑ Back to docs](diskann_index_data_cppm_docs.md)

### `DeleteFile`

```
            LOG_INFO(fmt::format("Delete diskann mem index file: {}", mem_index_file_path_.string()));
            VirtualStore::DeleteFile(mem_index_...
```

[↑ Back to docs](diskann_index_data_cppm_docs.md)

### `Dimension`

```
        if (dimension != dimension_) {
            UnrecoverableError("DiskAnnIndexData::BuildIndex(): Dimension not match");
        }
```

[↑ Back to docs](diskann_index_data_cppm_docs.md)

### `DiskAnn`

```
export template <typename VectorDataType, typename LabelType, MetricType metric>
class DiskAnnIndexData {
    using MemVamana = MemVamana<VectorDataTy...
```

[↑ Back to docs](diskann_index_data_cppm_docs.md)

### `DiskAnnIndexData`

```
export template <typename VectorDataType, typename LabelType, MetricType metric>
class DiskAnnIndexData {
    using MemVamana = MemVamana<VectorDataTy...
```

[↑ Back to docs](diskann_index_data_cppm_docs.md)

### `DivRoundUp`

```
        u64 n_sectors = nnodes_per_sector > 0 ? RoundUp(npts, nnodes_per_sector) / nnodes_per_sector
                                              : n...
```

[↑ Back to docs](diskann_index_data_cppm_docs.md)

### `data`

```

export module infinity_core:diskann_index_data;

```

[↑ Back to docs](diskann_index_data_cppm_docs.md)

### `data_file_handle`

```
    // build vamana graph and merge graph with num_parts_
    void BuildMergedVamanaIndex(LocalFileHandle &data_file_handle, LocalFileHandle &mem_inde...
```

[↑ Back to docs](diskann_index_data_cppm_docs.md)

### `data_file_path`

```

    std::filesystem::path data_file_path_;
    std::filesystem::path mem_index_file_path_;
```

[↑ Back to docs](diskann_index_data_cppm_docs.md)

### `data_file_path_`

```

    std::filesystem::path data_file_path_;
    std::filesystem::path mem_index_file_path_;
```

[↑ Back to docs](diskann_index_data_cppm_docs.md)

### `data_file_status`

```

        auto [data_file_handle, data_file_status] = VirtualStore::Open(data_file_path_, FileAccessMode::kRead);
        if (!data_file_status.ok()) {
```

[↑ Back to docs](diskann_index_data_cppm_docs.md)

### `data_num`

```
    u32 dimension_{};
    size_t data_num_{};
    u32 R_{};             // max degree
```

[↑ Back to docs](diskann_index_data_cppm_docs.md)

### `data_num_`

```
    u32 dimension_{};
    size_t data_num_{};
    u32 R_{};             // max degree
```

[↑ Back to docs](diskann_index_data_cppm_docs.md)

### `default`

```
import :status;
import :default_values;
import :diskann_partition_and_pq;
```

[↑ Back to docs](diskann_index_data_cppm_docs.md)

### `default_values`

```
import :status;
import :default_values;
import :diskann_partition_and_pq;
```

[↑ Back to docs](diskann_index_data_cppm_docs.md)

### `degree`

```
    size_t data_num_{};
    u32 R_{};             // max degree
    u32 L_{};             // length of candidates list
```

[↑ Back to docs](diskann_index_data_cppm_docs.md)

### `delete`

```
            LOG_INFO(fmt::format("Delete diskann mem index file: {}", mem_index_file_path_.string()));
            VirtualStore::DeleteFile(mem_index_...
```

[↑ Back to docs](diskann_index_data_cppm_docs.md)

### `dim`

```
    MetricType metric_{metric};
    u32 dimension_{};
    size_t data_num_{};
```

[↑ Back to docs](diskann_index_data_cppm_docs.md)

### `dimension`

```
    MetricType metric_{metric};
    u32 dimension_{};
    size_t data_num_{};
```

[↑ Back to docs](diskann_index_data_cppm_docs.md)

### `dimension_`

```
    MetricType metric_{metric};
    u32 dimension_{};
    size_t data_num_{};
```

[↑ Back to docs](diskann_index_data_cppm_docs.md)

### `dimensions`

```
    std::shared_ptr<f32[]> centroid_; // centroids after zero-mean, used for an option of L2 distance
    std::vector<u32> rearrangement_;  // the dim...
```

[↑ Back to docs](diskann_index_data_cppm_docs.md)

### `disk`

```

export module infinity_core:diskann_index_data;

```

[↑ Back to docs](diskann_index_data_cppm_docs.md)

### `disk_index_file_size`

```
                                              : npts * DivRoundUp(max_node_len, DISKANN_SECTOR_LEN); // total sectors num
        u64 disk_index_file_...
```

[↑ Back to docs](diskann_index_data_cppm_docs.md)

### `diskann`

```

export module infinity_core:diskann_index_data;

```

[↑ Back to docs](diskann_index_data_cppm_docs.md)

### `diskann_dist_func`

```
import :vamana_alg;
import :diskann_dist_func;
import :local_file_handle;
```

[↑ Back to docs](diskann_index_data_cppm_docs.md)

### `diskann_index_data`

```

export module infinity_core:diskann_index_data;

```

[↑ Back to docs](diskann_index_data_cppm_docs.md)

### `diskann_partition_and_pq`

```
import :default_values;
import :diskann_partition_and_pq;
import :vamana_alg;
```

[↑ Back to docs](diskann_index_data_cppm_docs.md)

### `distance`

```
        full_pivot_data_;             // pivot data for all chunks, every num_pq_chunks chunks are combined into a dim vector [num_centers * dim]
    ...
```

[↑ Back to docs](diskann_index_data_cppm_docs.md)

### `distributed`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](diskann_index_data_cppm_docs.md)

### `done`

```
                                                         chunk_offsets_);
                LOG_TRACE(fmt::format("generate Pq data done"));
           ...
```

[↑ Back to docs](diskann_index_data_cppm_docs.md)


## E

### `Empty`

```
        if (data_num == 0) {
            LOG_TRACE("DiskAnnIndexData::BuildIndex(): Empty data, no need to build index");
            loaded_.store(tr...
```

[↑ Back to docs](diskann_index_data_cppm_docs.md)

### `each`

```
    std::vector<u32> rearrangement_;  // the dimensions in the order of chunks
    std::vector<u32> chunk_offsets_;  // the starting index of each chu...
```

[↑ Back to docs](diskann_index_data_cppm_docs.md)

### `either`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](diskann_index_data_cppm_docs.md)

### `else`

```
            mem_index.SaveGraph(mem_index_file_handle);
        } else if (num_parts_ > 1) {
            Status status = Status::NotSupport("DiskAnn()...
```

[↑ Back to docs](diskann_index_data_cppm_docs.md)

### `enter`

```
    u32 num_parts_{};     // Vamana slices num
    u32 num_centers_{};   // kmeans centers num

```

[↑ Back to docs](diskann_index_data_cppm_docs.md)

### `every`

```
    std::shared_ptr<f32[]>
        full_pivot_data_;             // pivot data for all chunks, every num_pq_chunks chunks are combined into a dim vect...
```

[↑ Back to docs](diskann_index_data_cppm_docs.md)

### `except`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](diskann_index_data_cppm_docs.md)

### `exists`

```
        if (loaded_) {
            UnrecoverableError("DiskAnnIndexData::BuildIndex(): Index data already exists.");
        }
```

[↑ Back to docs](diskann_index_data_cppm_docs.md)

### `export`

```

export module infinity_core:diskann_index_data;

```

[↑ Back to docs](diskann_index_data_cppm_docs.md)

### `express`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](diskann_index_data_cppm_docs.md)


## F

### `FileAccessMode`

```

        auto [data_file_handle, data_file_status] = VirtualStore::Open(data_file_path_, FileAccessMode::kRead);
        if (!data_file_status.ok()) {
```

[↑ Back to docs](diskann_index_data_cppm_docs.md)

### `Finished`

```
            }
            LOG_TRACE(fmt::format("Finished generating pq pivots and pq data"));
        }
```

[↑ Back to docs](diskann_index_data_cppm_docs.md)

### `f32`

```

    std::shared_ptr<f32[]>
        full_pivot_data_;             // pivot data for all chunks, every num_pq_chunks chunks are combined into a dim vec...
```

[↑ Back to docs](diskann_index_data_cppm_docs.md)

### `f64`

```
    bool use_disk_pq_{false}; // store pq vector on disk
    f64 p_val_{};             // Sampling ratio
    std::vector<LabelType> labels_;
```

[↑ Back to docs](diskann_index_data_cppm_docs.md)

### `false`

```
private:
    std::atomic<bool> loaded_{false};
    MetricType metric_{metric};
```

[↑ Back to docs](diskann_index_data_cppm_docs.md)

### `file`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](diskann_index_data_cppm_docs.md)

### `filesystem`

```

    std::filesystem::path data_file_path_;
    std::filesystem::path mem_index_file_path_;
```

[↑ Back to docs](diskann_index_data_cppm_docs.md)

### `first`

```

        // meta data for first sector
        std::vector<u64> output_file_meta(DISKANN_SECTOR_LEN / sizeof(u64), 0);
```

[↑ Back to docs](diskann_index_data_cppm_docs.md)

### `fmt`

```
            } else {
                LOG_TRACE(fmt::format("data num is less than sample_size {}, using all data", DISKANN_TRAINING_SET_SIZE));
      ...
```

[↑ Back to docs](diskann_index_data_cppm_docs.md)

### `for`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](diskann_index_data_cppm_docs.md)

### `format`

```
            } else {
                LOG_TRACE(fmt::format("data num is less than sample_size {}, using all data", DISKANN_TRAINING_SET_SIZE));
      ...
```

[↑ Back to docs](diskann_index_data_cppm_docs.md)

### `from`

```

    // build index from data file
    void BuildIndex(const u32 dimension,
```

[↑ Back to docs](diskann_index_data_cppm_docs.md)

### `full_pivot_data_`

```
    std::shared_ptr<f32[]>
        full_pivot_data_;             // pivot data for all chunks, every num_pq_chunks chunks are combined into a dim vect...
```

[↑ Back to docs](diskann_index_data_cppm_docs.md)


## G

### `GenRandomSlice`

```
            if (data_num > DISKANN_TRAINING_SET_SIZE) {
                GenRandomSlice<VectorDataType>(*data_file_handle, p_val_, train_data, train_si...
```

[↑ Back to docs](diskann_index_data_cppm_docs.md)

### `GeneratePqDataFromPivots`

```
                                                 chunk_offsets_);
                GeneratePqDataFromPivots<VectorDataType>(*data_file_handle,
        ...
```

[↑ Back to docs](diskann_index_data_cppm_docs.md)

### `GeneratePqPivots`

```
            if (train_size_ > num_centers_) {
                GeneratePqPivots<VectorDataType>(*pq_pivot_file_handle,
                                ...
```

[↑ Back to docs](diskann_index_data_cppm_docs.md)

### `generate`

```

        // step 1. generates random sample and sets it to train_data and train_size
        {
```

[↑ Back to docs](diskann_index_data_cppm_docs.md)

### `generates`

```

        // step 1. generates random sample and sets it to train_data and train_size
        {
```

[↑ Back to docs](diskann_index_data_cppm_docs.md)

### `generating`

```
            }
            LOG_TRACE(fmt::format("Finished generating pq pivots and pq data"));
        }
```

[↑ Back to docs](diskann_index_data_cppm_docs.md)

### `get`

```
        std::unique_ptr<VectorDataType[]> cur_node_coord = std::make_unique<VectorDataType[]>(ndims);                  // vector buf
        u32 &nnbr...
```

[↑ Back to docs](diskann_index_data_cppm_docs.md)

### `governing`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](diskann_index_data_cppm_docs.md)

### `graph`

```
private:
    // build vamana graph and merge graph with num_parts_
    void BuildMergedVamanaIndex(LocalFileHandle &data_file_handle, LocalFileHandle ...
```

[↑ Back to docs](diskann_index_data_cppm_docs.md)

### `greater`

```
        } else {
            Status status = Status::NotSupport("num_parts should be greater than 0");
            RecoverableError(status);
```

[↑ Back to docs](diskann_index_data_cppm_docs.md)


## H

### `https`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](diskann_index_data_cppm_docs.md)


## I

### `Inc`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](diskann_index_data_cppm_docs.md)

### `Index`

```
export template <typename VectorDataType, typename LabelType, MetricType metric>
class DiskAnnIndexData {
    using MemVamana = MemVamana<VectorDataTy...
```

[↑ Back to docs](diskann_index_data_cppm_docs.md)

### `InfiniFlow`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](diskann_index_data_cppm_docs.md)

### `ids`

```
        full_pivot_data_;             // pivot data for all chunks, every num_pq_chunks chunks are combined into a dim vector [num_centers * dim]
    ...
```

[↑ Back to docs](diskann_index_data_cppm_docs.md)

### `implemented`

```
            if (metric_ != MetricType::kInvalid) {
                RecoverableError(Status::NotSupport("Metric type not implemented"));
            } ...
```

[↑ Back to docs](diskann_index_data_cppm_docs.md)

### `implied`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](diskann_index_data_cppm_docs.md)

### `import`

```

import :index_base;
import :search_top_1;
```

[↑ Back to docs](diskann_index_data_cppm_docs.md)

### `include`

```

#include <cassert>

```

[↑ Back to docs](diskann_index_data_cppm_docs.md)

### `index`

```

export module infinity_core:diskann_index_data;

```

[↑ Back to docs](diskann_index_data_cppm_docs.md)

### `index_base`

```

import :index_base;
import :search_top_1;
```

[↑ Back to docs](diskann_index_data_cppm_docs.md)

### `index_file_handle`

```
    // build vamana graph and merge graph with num_parts_
    void BuildMergedVamanaIndex(LocalFileHandle &data_file_handle, LocalFileHandle &mem_inde...
```

[↑ Back to docs](diskann_index_data_cppm_docs.md)

### `index_file_path`

```
    std::filesystem::path data_file_path_;
    std::filesystem::path mem_index_file_path_;
    std::filesystem::path index_file_path_;
```

[↑ Back to docs](diskann_index_data_cppm_docs.md)

### `index_file_path_`

```
    std::filesystem::path data_file_path_;
    std::filesystem::path mem_index_file_path_;
    std::filesystem::path index_file_path_;
```

[↑ Back to docs](diskann_index_data_cppm_docs.md)

### `index_file_status`

```

            auto [index_file_handle, index_file_status] = VirtualStore::Open(index_file_path_, FileAccessMode::kWrite);
            if (!index_file_s...
```

[↑ Back to docs](diskann_index_data_cppm_docs.md)

### `infinity`

```

export module infinity_core:diskann_index_data;

```

[↑ Back to docs](diskann_index_data_cppm_docs.md)

### `infinity_core`

```

export module infinity_core:diskann_index_data;

```

[↑ Back to docs](diskann_index_data_cppm_docs.md)

### `infinity_exception`

```
import :kmeans_partition;
import :infinity_exception;
import :logger;
```

[↑ Back to docs](diskann_index_data_cppm_docs.md)

### `inner`

```

            bool make_zero_mean = true; // mean subtraction for centering, not for inner product
            if (metric_ == MetricType::kMetricInnerP...
```

[↑ Back to docs](diskann_index_data_cppm_docs.md)

### `into`

```
    std::shared_ptr<f32[]>
        full_pivot_data_;             // pivot data for all chunks, every num_pq_chunks chunks are combined into a dim vect...
```

[↑ Back to docs](diskann_index_data_cppm_docs.md)

### `invalid`

```
            } else {
                RecoverableError(Status::NotSupport("Metric type is invalid"));
            }
```

[↑ Back to docs](diskann_index_data_cppm_docs.md)


## K

### `KIND`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](diskann_index_data_cppm_docs.md)

### `kmeans`

```
import :search_top_1;
import :kmeans_partition;
import :infinity_exception;
```

[↑ Back to docs](diskann_index_data_cppm_docs.md)

### `kmeans_partition`

```
import :search_top_1;
import :kmeans_partition;
import :infinity_exception;
```

[↑ Back to docs](diskann_index_data_cppm_docs.md)


## L

### `LICENSE`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](diskann_index_data_cppm_docs.md)

### `LOG_INFO`

```
            // train_data_ids.reset();
            LOG_INFO(fmt::format("Delete diskann mem index file: {}", mem_index_file_path_.string()));
        ...
```

[↑ Back to docs](diskann_index_data_cppm_docs.md)

### `LOG_TRACE`

```
        if (data_num == 0) {
            LOG_TRACE("DiskAnnIndexData::BuildIndex(): Empty data, no need to build index");
            loaded_.store(tr...
```

[↑ Back to docs](diskann_index_data_cppm_docs.md)

### `LabelType`

```
namespace infinity {
export template <typename VectorDataType, typename LabelType, MetricType metric>
class DiskAnnIndexData {
```

[↑ Back to docs](diskann_index_data_cppm_docs.md)

### `License`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](diskann_index_data_cppm_docs.md)

### `Licensed`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](diskann_index_data_cppm_docs.md)

### `LocalFileHandle`

```
    // build vamana graph and merge graph with num_parts_
    void BuildMergedVamanaIndex(LocalFileHandle &data_file_handle, LocalFileHandle &mem_inde...
```

[↑ Back to docs](diskann_index_data_cppm_docs.md)

### `labels`

```
    f64 p_val_{};             // Sampling ratio
    std::vector<LabelType> labels_;
    u32 train_size_{}; // size of sample training set
```

[↑ Back to docs](diskann_index_data_cppm_docs.md)

### `labels_`

```
    f64 p_val_{};             // Sampling ratio
    std::vector<LabelType> labels_;
    u32 train_size_{}; // size of sample training set
```

[↑ Back to docs](diskann_index_data_cppm_docs.md)

### `language`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](diskann_index_data_cppm_docs.md)

### `law`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](diskann_index_data_cppm_docs.md)

### `layout`

```

        // step 4. create disk layout
        {
```

[↑ Back to docs](diskann_index_data_cppm_docs.md)

### `length`

```
    u32 R_{};             // max degree
    u32 L_{};             // length of candidates list
    u32 num_pq_chunks_{}; // pq chunks num
```

[↑ Back to docs](diskann_index_data_cppm_docs.md)

### `less`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](diskann_index_data_cppm_docs.md)

### `licenses`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](diskann_index_data_cppm_docs.md)

### `limitations`

```
// See the License for the specific language governing permissions and
// limitations under the License.

```

[↑ Back to docs](diskann_index_data_cppm_docs.md)

### `list`

```
    u32 R_{};             // max degree
    u32 L_{};             // length of candidates list
    u32 num_pq_chunks_{}; // pq chunks num
```

[↑ Back to docs](diskann_index_data_cppm_docs.md)

### `loaded_`

```
private:
    std::atomic<bool> loaded_{false};
    MetricType metric_{metric};
```

[↑ Back to docs](diskann_index_data_cppm_docs.md)

### `local_file_handle`

```
import :diskann_dist_func;
import :local_file_handle;
import :virtual_store;
```

[↑ Back to docs](diskann_index_data_cppm_docs.md)

### `logger`

```
import :infinity_exception;
import :logger;
import :status;
```

[↑ Back to docs](diskann_index_data_cppm_docs.md)


## M

### `Make`

```
        if (num_parts_ == 1) {
            // MemVamana mem_index = MemVamana::Make(L_, R_, dimension_, data_num_);
            MemVamana mem_index(L_...
```

[↑ Back to docs](diskann_index_data_cppm_docs.md)

### `MemVamana`

```
class DiskAnnIndexData {
    using MemVamana = MemVamana<VectorDataType, LabelType, metric>;
    using This = DiskAnnIndexData<VectorDataType, LabelTy...
```

[↑ Back to docs](diskann_index_data_cppm_docs.md)

### `Metric`

```
namespace infinity {
export template <typename VectorDataType, typename LabelType, MetricType metric>
class DiskAnnIndexData {
```

[↑ Back to docs](diskann_index_data_cppm_docs.md)

### `MetricType`

```
namespace infinity {
export template <typename VectorDataType, typename LabelType, MetricType metric>
class DiskAnnIndexData {
```

[↑ Back to docs](diskann_index_data_cppm_docs.md)

### `make_unique`

```

        std::unique_ptr<char[]> sector_buf = std::make_unique<char[]>(DISKANN_SECTOR_LEN);                             // sector buffer
        std::...
```

[↑ Back to docs](diskann_index_data_cppm_docs.md)

### `make_unique_for_overwrite`

```

            std::unique_ptr<u32[]> pqdata = std::make_unique_for_overwrite<u32[]>(num_pq_chunks_ * data_num_);
            pqCompressed_data_file_han...
```

[↑ Back to docs](diskann_index_data_cppm_docs.md)

### `make_zero_mean`

```

            bool make_zero_mean = true; // mean subtraction for centering, not for inner product
            if (metric_ == MetricType::kMetricInnerP...
```

[↑ Back to docs](diskann_index_data_cppm_docs.md)

### `match`

```
        if (dimension != dimension_) {
            UnrecoverableError("DiskAnnIndexData::BuildIndex(): Dimension not match");
        }
```

[↑ Back to docs](diskann_index_data_cppm_docs.md)

### `max`

```
    size_t data_num_{};
    u32 R_{};             // max degree
    u32 L_{};             // length of candidates list
```

[↑ Back to docs](diskann_index_data_cppm_docs.md)

### `max_node_len`

```
        // node structure: [vector(VectorDataType)*, neighbor_size(u32), neighbor_id(size_t)*]
        u64 max_node_len = (width) * sizeof(size_t) + s...
```

[↑ Back to docs](diskann_index_data_cppm_docs.md)

### `may`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](diskann_index_data_cppm_docs.md)

### `mean`

```
import :search_top_1;
import :kmeans_partition;
import :infinity_exception;
```

[↑ Back to docs](diskann_index_data_cppm_docs.md)

### `medoid`

```
        u32 width;
        size_t medoid, vamana_frozen_num, vamana_frozen_loc = 0;
        mem_index_file_handle.Read(&actual_file_size, sizeof(size_...
```

[↑ Back to docs](diskann_index_data_cppm_docs.md)

### `mem`

```
    std::filesystem::path data_file_path_;
    std::filesystem::path mem_index_file_path_;
    std::filesystem::path index_file_path_;
```

[↑ Back to docs](diskann_index_data_cppm_docs.md)

### `mem_index`

```
    std::filesystem::path data_file_path_;
    std::filesystem::path mem_index_file_path_;
    std::filesystem::path index_file_path_;
```

[↑ Back to docs](diskann_index_data_cppm_docs.md)

### `mem_index_file_handle`

```
    // build vamana graph and merge graph with num_parts_
    void BuildMergedVamanaIndex(LocalFileHandle &data_file_handle, LocalFileHandle &mem_inde...
```

[↑ Back to docs](diskann_index_data_cppm_docs.md)

### `mem_index_file_path`

```
    std::filesystem::path data_file_path_;
    std::filesystem::path mem_index_file_path_;
    std::filesystem::path index_file_path_;
```

[↑ Back to docs](diskann_index_data_cppm_docs.md)

### `mem_index_file_path_`

```
    std::filesystem::path data_file_path_;
    std::filesystem::path mem_index_file_path_;
    std::filesystem::path index_file_path_;
```

[↑ Back to docs](diskann_index_data_cppm_docs.md)

### `mem_index_read_status`

```
            data_file_handle->Seek(0);
            auto [mem_index_file_handle, mem_index_read_status] = VirtualStore::Open(mem_index_file_path_, File...
```

[↑ Back to docs](diskann_index_data_cppm_docs.md)

### `mem_index_write_status`

```
            data_file_handle->Seek(0);
            auto [mem_index_file_handle, mem_index_write_status] = VirtualStore::Open(mem_index_file_path_, Fil...
```

[↑ Back to docs](diskann_index_data_cppm_docs.md)

### `memcpy`

```
                    // node_buf: [vector(VectorDataType)*, neighbor_num(u32), neighbor_id(size_t)*]
                    memcpy(node_buf.get(), cur_nod...
```

[↑ Back to docs](diskann_index_data_cppm_docs.md)

### `memset`

```
            for (u64 sector = 0; sector < n_sectors; sector++) {
                std::memset(sector_buf.get(), 0, DISKANN_SECTOR_LEN);

```

[↑ Back to docs](diskann_index_data_cppm_docs.md)

### `merge`

```
private:
    // build vamana graph and merge graph with num_parts_
    void BuildMergedVamanaIndex(LocalFileHandle &data_file_handle, LocalFileHandle ...
```

[↑ Back to docs](diskann_index_data_cppm_docs.md)

### `merging`

```
            BuildMergedVamanaIndex(*data_file_handle, *mem_index_file_handle, labels_);
            LOG_TRACE(fmt::format("Finished building and mergi...
```

[↑ Back to docs](diskann_index_data_cppm_docs.md)

### `message`

```
        if (!data_file_status.ok()) {
            UnrecoverableError(data_file_status.message());
        }
```

[↑ Back to docs](diskann_index_data_cppm_docs.md)

### `meta`

```

        // meta data for first sector
        std::vector<u64> output_file_meta(DISKANN_SECTOR_LEN / sizeof(u64), 0);
```

[↑ Back to docs](diskann_index_data_cppm_docs.md)

### `metric`

```
namespace infinity {
export template <typename VectorDataType, typename LabelType, MetricType metric>
class DiskAnnIndexData {
```

[↑ Back to docs](diskann_index_data_cppm_docs.md)

### `metric_`

```
    std::atomic<bool> loaded_{false};
    MetricType metric_{metric};
    u32 dimension_{};
```

[↑ Back to docs](diskann_index_data_cppm_docs.md)

### `min`

```
        num_pq_chunks_ = std::max(num_pq_chunks_, 1u);
        num_pq_chunks_ = std::min(num_pq_chunks_, static_cast<u32>(dimension));
        num_pq_...
```

[↑ Back to docs](diskann_index_data_cppm_docs.md)

### `module`

```

module;

```

[↑ Back to docs](diskann_index_data_cppm_docs.md)

### `move`

```
        data_num_ = data_num;
        labels_ = std::move(labels);
        this->data_file_path_ = std::move(data_file_path);
```

[↑ Back to docs](diskann_index_data_cppm_docs.md)

### `multi`

```
        u64 max_node_len = (width) * sizeof(size_t) + sizeof(u32) + ndims * sizeof(VectorDataType); // graph node + vector
        u32 nnodes_per_sect...
```

[↑ Back to docs](diskann_index_data_cppm_docs.md)

### `multiple`

```
        u64 cur_node_id = 0;
        if (nnodes_per_sector > 0) { // Write multiple nodes per sector
            for (u64 sector = 0; sector < n_secto...
```

[↑ Back to docs](diskann_index_data_cppm_docs.md)

### `multisector_buf`

```
        std::unique_ptr<char[]> sector_buf = std::make_unique<char[]>(DISKANN_SECTOR_LEN);                             // sector buffer
        std::u...
```

[↑ Back to docs](diskann_index_data_cppm_docs.md)


## N

### `NotSupport`

```
        } else if (num_parts_ > 1) {
            Status status = Status::NotSupport("DiskAnn()::BuildMergedVamanaIndex(): num_parts > 1 not supported"...
```

[↑ Back to docs](diskann_index_data_cppm_docs.md)

### `n_sectors`

```

        u64 n_sectors = nnodes_per_sector > 0 ? RoundUp(npts, nnodes_per_sector) / nnodes_per_sector
                                              : ...
```

[↑ Back to docs](diskann_index_data_cppm_docs.md)

### `namespace`

```

namespace infinity {
export template <typename VectorDataType, typename LabelType, MetricType metric>
```

[↑ Back to docs](diskann_index_data_cppm_docs.md)

### `ndims`

```
        size_t npts = data_num_;
        size_t ndims = dimension_;
        size_t actual_file_size = 0;
```

[↑ Back to docs](diskann_index_data_cppm_docs.md)

### `need`

```
        if (data_num == 0) {
            LOG_TRACE("DiskAnnIndexData::BuildIndex(): Empty data, no need to build index");
            loaded_.store(tr...
```

[↑ Back to docs](diskann_index_data_cppm_docs.md)

### `neighbor`

```
            vamana_frozen_loc = medoid;
        // node structure: [vector(VectorDataType)*, neighbor_size(u32), neighbor_id(size_t)*]
        u64 max...
```

[↑ Back to docs](diskann_index_data_cppm_docs.md)

### `neighbor_id`

```
            vamana_frozen_loc = medoid;
        // node structure: [vector(VectorDataType)*, neighbor_size(u32), neighbor_id(size_t)*]
        u64 max...
```

[↑ Back to docs](diskann_index_data_cppm_docs.md)

### `neighbor_num`

```

                    // node_buf: [vector(VectorDataType)*, neighbor_num(u32), neighbor_id(size_t)*]
                    memcpy(node_buf.get(), cur_no...
```

[↑ Back to docs](diskann_index_data_cppm_docs.md)

### `neighbor_size`

```
            vamana_frozen_loc = medoid;
        // node structure: [vector(VectorDataType)*, neighbor_size(u32), neighbor_id(size_t)*]
        u64 max...
```

[↑ Back to docs](diskann_index_data_cppm_docs.md)

### `nhood_buf`

```
        u32 &nnbrs = *(u32 *)(node_buf.get() + ndims * sizeof(VectorDataType));                                        // neighbor num of node_buf
   ...
```

[↑ Back to docs](diskann_index_data_cppm_docs.md)

### `nnbrs`

```
        std::unique_ptr<VectorDataType[]> cur_node_coord = std::make_unique<VectorDataType[]>(ndims);                  // vector buf
        u32 &nnbr...
```

[↑ Back to docs](diskann_index_data_cppm_docs.md)

### `nnodes_per_sector`

```
        u64 max_node_len = (width) * sizeof(size_t) + sizeof(u32) + ndims * sizeof(VectorDataType); // graph node + vector
        u32 nnodes_per_sect...
```

[↑ Back to docs](diskann_index_data_cppm_docs.md)

### `node`

```
        mem_index_file_handle.Read(&width, sizeof(u32));
        mem_index_file_handle.Read(&medoid, sizeof(size_t)); // medoid node id i.e. enter poi...
```

[↑ Back to docs](diskann_index_data_cppm_docs.md)

### `node_buf`

```
        std::unique_ptr<char[]> multisector_buf = std::make_unique<char[]>(RoundUp(max_node_len, DISKANN_SECTOR_LEN)); // multi-sector buffer
        ...
```

[↑ Back to docs](diskann_index_data_cppm_docs.md)

### `nodes`

```
        u64 max_node_len = (width) * sizeof(size_t) + sizeof(u32) + ndims * sizeof(VectorDataType); // graph node + vector
        u32 nnodes_per_sect...
```

[↑ Back to docs](diskann_index_data_cppm_docs.md)

### `not`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](diskann_index_data_cppm_docs.md)

### `now`

```
        output_file_meta[7] = vamana_frozen_loc;
        u64 append_reorder_data = 0; // whether use reorder data, not used for now
        output_fil...
```

[↑ Back to docs](diskann_index_data_cppm_docs.md)

### `npts`

```
    void CreateDiskLayout(LocalFileHandle &data_file_handle, LocalFileHandle &mem_index_file_handle, LocalFileHandle &index_file_handle) {
        siz...
```

[↑ Back to docs](diskann_index_data_cppm_docs.md)

### `nsectors_per_node`

```
        } else { // Write multi-sector per node
            u64 nsectors_per_node = DivRoundUp(max_node_len, DISKANN_SECTOR_LEN);
            for (u64...
```

[↑ Back to docs](diskann_index_data_cppm_docs.md)

### `num`

```
    u32 dimension_{};
    size_t data_num_{};
    u32 R_{};             // max degree
```

[↑ Back to docs](diskann_index_data_cppm_docs.md)

### `num_centers`

```
    u32 num_parts_{};     // Vamana slices num
    u32 num_centers_{};   // kmeans centers num

```

[↑ Back to docs](diskann_index_data_cppm_docs.md)

### `num_centers_`

```
    u32 num_parts_{};     // Vamana slices num
    u32 num_centers_{};   // kmeans centers num

```

[↑ Back to docs](diskann_index_data_cppm_docs.md)

### `num_parts`

```
    u32 num_pq_chunks_{}; // pq chunks num
    u32 num_parts_{};     // Vamana slices num
    u32 num_centers_{};   // kmeans centers num
```

[↑ Back to docs](diskann_index_data_cppm_docs.md)

### `num_parts_`

```
    u32 num_pq_chunks_{}; // pq chunks num
    u32 num_parts_{};     // Vamana slices num
    u32 num_centers_{};   // kmeans centers num
```

[↑ Back to docs](diskann_index_data_cppm_docs.md)

### `num_pq_chunks`

```
    u32 L_{};             // length of candidates list
    u32 num_pq_chunks_{}; // pq chunks num
    u32 num_parts_{};     // Vamana slices num
```

[↑ Back to docs](diskann_index_data_cppm_docs.md)

### `num_pq_chunks_`

```
    u32 L_{};             // length of candidates list
    u32 num_pq_chunks_{}; // pq chunks num
    u32 num_parts_{};     // Vamana slices num
```

[↑ Back to docs](diskann_index_data_cppm_docs.md)

### `number`

```
                // TODO
                //  LOG_TRACE("Train size is less than number of centers, using train data as pivots");
            }
```

[↑ Back to docs](diskann_index_data_cppm_docs.md)


## O

### `Open`

```

        auto [data_file_handle, data_file_status] = VirtualStore::Open(data_file_path_, FileAccessMode::kRead);
        if (!data_file_status.ok()) {
```

[↑ Back to docs](diskann_index_data_cppm_docs.md)

### `obtain`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](diskann_index_data_cppm_docs.md)

### `offset`

```
    std::vector<u32> rearrangement_;  // the dimensions in the order of chunks
    std::vector<u32> chunk_offsets_;  // the starting index of each chu...
```

[↑ Back to docs](diskann_index_data_cppm_docs.md)

### `option`

```
        full_pivot_data_;             // pivot data for all chunks, every num_pq_chunks chunks are combined into a dim vector [num_centers * dim]
    ...
```

[↑ Back to docs](diskann_index_data_cppm_docs.md)

### `order`

```
    std::shared_ptr<f32[]> centroid_; // centroids after zero-mean, used for an option of L2 distance
    std::vector<u32> rearrangement_;  // the dim...
```

[↑ Back to docs](diskann_index_data_cppm_docs.md)

### `org`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](diskann_index_data_cppm_docs.md)

### `output_file_meta`

```
        // meta data for first sector
        std::vector<u64> output_file_meta(DISKANN_SECTOR_LEN / sizeof(u64), 0);
        output_file_meta[0] = np...
```

[↑ Back to docs](diskann_index_data_cppm_docs.md)


## P

### `p_val_`

```
    bool use_disk_pq_{false}; // store pq vector on disk
    f64 p_val_{};             // Sampling ratio
    std::vector<LabelType> labels_;
```

[↑ Back to docs](diskann_index_data_cppm_docs.md)

### `path`

```

    std::filesystem::path data_file_path_;
    std::filesystem::path mem_index_file_path_;
```

[↑ Back to docs](diskann_index_data_cppm_docs.md)

### `per`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](diskann_index_data_cppm_docs.md)

### `permissions`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](diskann_index_data_cppm_docs.md)

### `pivot`

```
    std::shared_ptr<f32[]>
        full_pivot_data_;             // pivot data for all chunks, every num_pq_chunks chunks are combined into a dim vect...
```

[↑ Back to docs](diskann_index_data_cppm_docs.md)

### `pivots`

```

        // step 2. generate pq pivots from training data and compress pq data
        {
```

[↑ Back to docs](diskann_index_data_cppm_docs.md)

### `point`

```
        mem_index_file_handle.Read(&width, sizeof(u32));
        mem_index_file_handle.Read(&medoid, sizeof(size_t)); // medoid node id i.e. enter poi...
```

[↑ Back to docs](diskann_index_data_cppm_docs.md)

### `pq_data_file_status`

```
            data_file_handle->Seek(0);
            auto [pqCompressed_data_file_handle, pq_data_file_status] = VirtualStore::Open(pqCompressed_data_fi...
```

[↑ Back to docs](diskann_index_data_cppm_docs.md)

### `pq_pivot_file_handle`

```

            auto [pq_pivot_file_handle, pq_pivot_file_status] = VirtualStore::Open(pq_pivot_file_path_, FileAccessMode::kWrite);
            if (!pq_...
```

[↑ Back to docs](diskann_index_data_cppm_docs.md)

### `pq_pivot_file_path`

```
    std::filesystem::path sample_data_file_path_;
    std::filesystem::path pq_pivot_file_path_;

```

[↑ Back to docs](diskann_index_data_cppm_docs.md)

### `pq_pivot_file_path_`

```
    std::filesystem::path sample_data_file_path_;
    std::filesystem::path pq_pivot_file_path_;

```

[↑ Back to docs](diskann_index_data_cppm_docs.md)

### `pq_pivot_file_status`

```

            auto [pq_pivot_file_handle, pq_pivot_file_status] = VirtualStore::Open(pq_pivot_file_path_, FileAccessMode::kWrite);
            if (!pq_...
```

[↑ Back to docs](diskann_index_data_cppm_docs.md)

### `pqdata`

```

            std::unique_ptr<u32[]> pqdata = std::make_unique_for_overwrite<u32[]>(num_pq_chunks_ * data_num_);
            pqCompressed_data_file_han...
```

[↑ Back to docs](diskann_index_data_cppm_docs.md)

### `print`

```
            std::unique_ptr<size_t[]> train_data_ids = std::make_unique<size_t[]>(train_size_);
            fmt::print("train_size: {}, dimension: {}\...
```

[↑ Back to docs](diskann_index_data_cppm_docs.md)

### `private`

```

private:
    std::atomic<bool> loaded_{false};
```

[↑ Back to docs](diskann_index_data_cppm_docs.md)

### `product`

```

            bool make_zero_mean = true; // mean subtraction for centering, not for inner product
            if (metric_ == MetricType::kMetricInnerP...
```

[↑ Back to docs](diskann_index_data_cppm_docs.md)

### `ptr`

```

    std::shared_ptr<f32[]>
        full_pivot_data_;             // pivot data for all chunks, every num_pq_chunks chunks are combined into a dim vec...
```

[↑ Back to docs](diskann_index_data_cppm_docs.md)

### `public`

```

public:
    DiskAnnIndexData() = default;
```

[↑ Back to docs](diskann_index_data_cppm_docs.md)


## R

### `Read`

```
        size_t medoid, vamana_frozen_num, vamana_frozen_loc = 0;
        mem_index_file_handle.Read(&actual_file_size, sizeof(size_t));
        mem_in...
```

[↑ Back to docs](diskann_index_data_cppm_docs.md)

### `RecoverableError`

```
            Status status = Status::NotSupport("DiskAnn()::BuildMergedVamanaIndex(): num_parts > 1 not supported");
            RecoverableError(statu...
```

[↑ Back to docs](diskann_index_data_cppm_docs.md)

### `RoundUp`

```
        std::unique_ptr<char[]> sector_buf = std::make_unique<char[]>(DISKANN_SECTOR_LEN);                             // sector buffer
        std::u...
```

[↑ Back to docs](diskann_index_data_cppm_docs.md)

### `random`

```

        // step 1. generates random sample and sets it to train_data and train_size
        {
```

[↑ Back to docs](diskann_index_data_cppm_docs.md)

### `ratio`

```
    bool use_disk_pq_{false}; // store pq vector on disk
    f64 p_val_{};             // Sampling ratio
    std::vector<LabelType> labels_;
```

[↑ Back to docs](diskann_index_data_cppm_docs.md)

### `read`

```

                    mem_index_file_handle.Read(&nnbrs, sizeof(u32)); // read neighbor num
                    assert(nnbrs <= width && nnbrs > 0);
```

[↑ Back to docs](diskann_index_data_cppm_docs.md)

### `rearrangement_`

```
    std::shared_ptr<f32[]> centroid_; // centroids after zero-mean, used for an option of L2 distance
    std::vector<u32> rearrangement_;  // the dim...
```

[↑ Back to docs](diskann_index_data_cppm_docs.md)

### `reorder`

```
        output_file_meta[7] = vamana_frozen_loc;
        u64 append_reorder_data = 0; // whether use reorder data, not used for now
        output_fil...
```

[↑ Back to docs](diskann_index_data_cppm_docs.md)

### `required`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](diskann_index_data_cppm_docs.md)

### `reserved`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](diskann_index_data_cppm_docs.md)

### `reset`

```
            SaveSampleData(*train_data_handle, *train_data_ids_handle, train_data, train_data_ids);
            // train_data.reset();
            // ...
```

[↑ Back to docs](diskann_index_data_cppm_docs.md)

### `return`

```
    Make(u32 dimension, size_t data_num, u32 R, u32 L, u32 num_pq_chunks, u32 num_parts, u32 num_centers = DISKANN_NUM_CENTERS) {
        return std::...
```

[↑ Back to docs](diskann_index_data_cppm_docs.md)

### `rights`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](diskann_index_data_cppm_docs.md)


## S

### `SECTOR_LEN`

```
        u64 max_node_len = (width) * sizeof(size_t) + sizeof(u32) + ndims * sizeof(VectorDataType); // graph node + vector
        u32 nnodes_per_sect...
```

[↑ Back to docs](diskann_index_data_cppm_docs.md)

### `Sample`

```

    void SaveSampleData(LocalFileHandle &train_data_handle,
                        LocalFileHandle &train_ids_handle,
```

[↑ Back to docs](diskann_index_data_cppm_docs.md)

### `Sampling`

```
    bool use_disk_pq_{false}; // store pq vector on disk
    f64 p_val_{};             // Sampling ratio
    std::vector<LabelType> labels_;
```

[↑ Back to docs](diskann_index_data_cppm_docs.md)

### `SaveGraph`

```

            mem_index.SaveGraph(mem_index_file_handle);
        } else if (num_parts_ > 1) {
```

[↑ Back to docs](diskann_index_data_cppm_docs.md)

### `SaveSampleData`

```

    void SaveSampleData(LocalFileHandle &train_data_handle,
                        LocalFileHandle &train_ids_handle,
```

[↑ Back to docs](diskann_index_data_cppm_docs.md)

### `See`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](diskann_index_data_cppm_docs.md)

### `Seek`

```
        {
            data_file_handle->Seek(0);
            auto [pqCompressed_data_file_handle, pq_data_file_status] = VirtualStore::Open(pqCompress...
```

[↑ Back to docs](diskann_index_data_cppm_docs.md)

### `Status`

```
        } else if (num_parts_ > 1) {
            Status status = Status::NotSupport("DiskAnn()::BuildMergedVamanaIndex(): num_parts > 1 not supported"...
```

[↑ Back to docs](diskann_index_data_cppm_docs.md)

### `sample`

```
    std::vector<LabelType> labels_;
    u32 train_size_{}; // size of sample training set

```

[↑ Back to docs](diskann_index_data_cppm_docs.md)

### `sample_data_file_path`

```
    std::filesystem::path pqCompressed_data_file_path_;
    std::filesystem::path sample_data_file_path_;
    std::filesystem::path pq_pivot_file_path...
```

[↑ Back to docs](diskann_index_data_cppm_docs.md)

### `sample_data_file_path_`

```
    std::filesystem::path pqCompressed_data_file_path_;
    std::filesystem::path sample_data_file_path_;
    std::filesystem::path pq_pivot_file_path...
```

[↑ Back to docs](diskann_index_data_cppm_docs.md)

### `sample_size`

```
            } else {
                LOG_TRACE(fmt::format("data num is less than sample_size {}, using all data", DISKANN_TRAINING_SET_SIZE));
      ...
```

[↑ Back to docs](diskann_index_data_cppm_docs.md)

### `save`

```

        // step 5. save sample data and clean mem vamana
        {
```

[↑ Back to docs](diskann_index_data_cppm_docs.md)

### `saving`

```
            VirtualStore::DeleteFile(mem_index_file_path_); // delete mem index file
            LOG_TRACE(fmt::format("Finished saving sample data"))...
```

[↑ Back to docs](diskann_index_data_cppm_docs.md)

### `search_top_1`

```
import :index_base;
import :search_top_1;
import :kmeans_partition;
```

[↑ Back to docs](diskann_index_data_cppm_docs.md)

### `sector`

```
        u64 max_node_len = (width) * sizeof(size_t) + sizeof(u32) + ndims * sizeof(VectorDataType); // graph node + vector
        u32 nnodes_per_sect...
```

[↑ Back to docs](diskann_index_data_cppm_docs.md)

### `sector_buf`

```

        std::unique_ptr<char[]> sector_buf = std::make_unique<char[]>(DISKANN_SECTOR_LEN);                             // sector buffer
        std::...
```

[↑ Back to docs](diskann_index_data_cppm_docs.md)

### `sector_node_buf`

```

                    char *sector_node_buf = sector_buf.get() + (sector_node_id * max_node_len); // node offset in sector
                    memcpy(s...
```

[↑ Back to docs](diskann_index_data_cppm_docs.md)

### `sector_node_id`

```

                for (u64 sector_node_id = 0; sector_node_id < nnodes_per_sector && cur_node_id < npts; sector_node_id++) {
                    std::m...
```

[↑ Back to docs](diskann_index_data_cppm_docs.md)

### `sectors`

```

        u64 n_sectors = nnodes_per_sector > 0 ? RoundUp(npts, nnodes_per_sector) / nnodes_per_sector
                                              : ...
```

[↑ Back to docs](diskann_index_data_cppm_docs.md)

### `set`

```
    std::vector<LabelType> labels_;
    u32 train_size_{}; // size of sample training set

```

[↑ Back to docs](diskann_index_data_cppm_docs.md)

### `sets`

```
    std::vector<u32> rearrangement_;  // the dimensions in the order of chunks
    std::vector<u32> chunk_offsets_;  // the starting index of each chu...
```

[↑ Back to docs](diskann_index_data_cppm_docs.md)

### `shared_ptr`

```

    std::shared_ptr<f32[]>
        full_pivot_data_;             // pivot data for all chunks, every num_pq_chunks chunks are combined into a dim vec...
```

[↑ Back to docs](diskann_index_data_cppm_docs.md)

### `should`

```
        } else {
            Status status = Status::NotSupport("num_parts should be greater than 0");
            RecoverableError(status);
```

[↑ Back to docs](diskann_index_data_cppm_docs.md)

### `size`

```
    u32 dimension_{};
    size_t data_num_{};
    u32 R_{};             // max degree
```

[↑ Back to docs](diskann_index_data_cppm_docs.md)

### `size_t`

```
    u32 dimension_{};
    size_t data_num_{};
    u32 R_{};             // max degree
```

[↑ Back to docs](diskann_index_data_cppm_docs.md)

### `sizeof`

```
        size_t medoid, vamana_frozen_num, vamana_frozen_loc = 0;
        mem_index_file_handle.Read(&actual_file_size, sizeof(size_t));
        mem_in...
```

[↑ Back to docs](diskann_index_data_cppm_docs.md)

### `slices`

```
    u32 num_pq_chunks_{}; // pq chunks num
    u32 num_parts_{};     // Vamana slices num
    u32 num_centers_{};   // kmeans centers num
```

[↑ Back to docs](diskann_index_data_cppm_docs.md)

### `software`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](diskann_index_data_cppm_docs.md)

### `specific`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](diskann_index_data_cppm_docs.md)

### `starting`

```
    std::vector<u32> rearrangement_;  // the dimensions in the order of chunks
    std::vector<u32> chunk_offsets_;  // the starting index of each chu...
```

[↑ Back to docs](diskann_index_data_cppm_docs.md)

### `static`

```

    static std::unique_ptr<This>
    Make(u32 dimension, size_t data_num, u32 R, u32 L, u32 num_pq_chunks, u32 num_parts, u32 num_centers = DISKANN_N...
```

[↑ Back to docs](diskann_index_data_cppm_docs.md)

### `static_cast`

```
        num_pq_chunks_ = std::max(num_pq_chunks_, 1u);
        num_pq_chunks_ = std::min(num_pq_chunks_, static_cast<u32>(dimension));
        num_pq_...
```

[↑ Back to docs](diskann_index_data_cppm_docs.md)

### `status`

```
import :logger;
import :status;
import :default_values;
```

[↑ Back to docs](diskann_index_data_cppm_docs.md)

### `std`

```

import std.compat;
import third_party;
```

[↑ Back to docs](diskann_index_data_cppm_docs.md)

### `step`

```

        // step 1. generates random sample and sets it to train_data and train_size
        {
```

[↑ Back to docs](diskann_index_data_cppm_docs.md)

### `store`

```
import :local_file_handle;
import :virtual_store;

```

[↑ Back to docs](diskann_index_data_cppm_docs.md)

### `string`

```
            // train_data_ids.reset();
            LOG_INFO(fmt::format("Delete diskann mem index file: {}", mem_index_file_path_.string()));
        ...
```

[↑ Back to docs](diskann_index_data_cppm_docs.md)

### `structure`

```
            vamana_frozen_loc = medoid;
        // node structure: [vector(VectorDataType)*, neighbor_size(u32), neighbor_id(size_t)*]
        u64 max...
```

[↑ Back to docs](diskann_index_data_cppm_docs.md)

### `subtraction`

```

            bool make_zero_mean = true; // mean subtraction for centering, not for inner product
            if (metric_ == MetricType::kMetricInnerP...
```

[↑ Back to docs](diskann_index_data_cppm_docs.md)

### `supported`

```
        } else if (num_parts_ > 1) {
            Status status = Status::NotSupport("DiskAnn()::BuildMergedVamanaIndex(): num_parts > 1 not supported"...
```

[↑ Back to docs](diskann_index_data_cppm_docs.md)


## T

### `TODO`

```
                RecoverableError(status);
                // TODO
                //  LOG_TRACE("Train size is less than number of centers, using trai...
```

[↑ Back to docs](diskann_index_data_cppm_docs.md)

### `Test`

```

    void UnitTest() {
        LOG_TRACE("DiskAnnIndexData::UnitTest()");
```

[↑ Back to docs](diskann_index_data_cppm_docs.md)

### `This`

```
    using MemVamana = MemVamana<VectorDataType, LabelType, metric>;
    using This = DiskAnnIndexData<VectorDataType, LabelType, metric>;

```

[↑ Back to docs](diskann_index_data_cppm_docs.md)

### `Train`

```
                // TODO
                //  LOG_TRACE("Train size is less than number of centers, using train data as pivots");
            }
```

[↑ Back to docs](diskann_index_data_cppm_docs.md)

### `template`

```
namespace infinity {
export template <typename VectorDataType, typename LabelType, MetricType metric>
class DiskAnnIndexData {
```

[↑ Back to docs](diskann_index_data_cppm_docs.md)

### `than`

```
        } else {
            Status status = Status::NotSupport("num_parts should be greater than 0");
            RecoverableError(status);
```

[↑ Back to docs](diskann_index_data_cppm_docs.md)

### `the`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](diskann_index_data_cppm_docs.md)

### `third_party`

```
import std.compat;
import third_party;

```

[↑ Back to docs](diskann_index_data_cppm_docs.md)

### `this`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](diskann_index_data_cppm_docs.md)

### `total`

```
        u64 n_sectors = nnodes_per_sector > 0 ? RoundUp(npts, nnodes_per_sector) / nnodes_per_sector
                                              : n...
```

[↑ Back to docs](diskann_index_data_cppm_docs.md)

### `train`

```
    std::vector<LabelType> labels_;
    u32 train_size_{}; // size of sample training set

```

[↑ Back to docs](diskann_index_data_cppm_docs.md)

### `train_data`

```

    void SaveSampleData(LocalFileHandle &train_data_handle,
                        LocalFileHandle &train_ids_handle,
```

[↑ Back to docs](diskann_index_data_cppm_docs.md)

### `train_data_handle`

```

    void SaveSampleData(LocalFileHandle &train_data_handle,
                        LocalFileHandle &train_ids_handle,
```

[↑ Back to docs](diskann_index_data_cppm_docs.md)

### `train_data_ids`

```
                        std::shared_ptr<VectorDataType[]> &train_data,
                        std::shared_ptr<size_t[]> &train_data_ids) {
        tr...
```

[↑ Back to docs](diskann_index_data_cppm_docs.md)

### `train_data_ids_handle`

```

            auto [train_data_ids_handle, train_data_ids_status] = VirtualStore::Open(train_data_ids_path, FileAccessMode::kWrite);
            if (!t...
```

[↑ Back to docs](diskann_index_data_cppm_docs.md)

### `train_data_ids_path`

```
            std::filesystem::path train_data_path = sample_data_file_path_ / "train_data.bin";
            std::filesystem::path train_data_ids_path =...
```

[↑ Back to docs](diskann_index_data_cppm_docs.md)

### `train_data_ids_status`

```

            auto [train_data_ids_handle, train_data_ids_status] = VirtualStore::Open(train_data_ids_path, FileAccessMode::kWrite);
            if (!t...
```

[↑ Back to docs](diskann_index_data_cppm_docs.md)

### `train_data_path`

```
            data_file_handle->Seek(0);
            std::filesystem::path train_data_path = sample_data_file_path_ / "train_data.bin";
            std:...
```

[↑ Back to docs](diskann_index_data_cppm_docs.md)

### `train_data_status`

```
            std::filesystem::path train_data_ids_path = sample_data_file_path_ / "train_ids.bin";
            auto [train_data_handle, train_data_stat...
```

[↑ Back to docs](diskann_index_data_cppm_docs.md)

### `train_ids`

```
    void SaveSampleData(LocalFileHandle &train_data_handle,
                        LocalFileHandle &train_ids_handle,
                        std::sh...
```

[↑ Back to docs](diskann_index_data_cppm_docs.md)

### `train_ids_handle`

```
    void SaveSampleData(LocalFileHandle &train_data_handle,
                        LocalFileHandle &train_ids_handle,
                        std::sh...
```

[↑ Back to docs](diskann_index_data_cppm_docs.md)

### `train_size`

```
    std::vector<LabelType> labels_;
    u32 train_size_{}; // size of sample training set

```

[↑ Back to docs](diskann_index_data_cppm_docs.md)

### `train_size_`

```
    std::vector<LabelType> labels_;
    u32 train_size_{}; // size of sample training set

```

[↑ Back to docs](diskann_index_data_cppm_docs.md)

### `training`

```
    std::vector<LabelType> labels_;
    u32 train_size_{}; // size of sample training set

```

[↑ Back to docs](diskann_index_data_cppm_docs.md)

### `true`

```
            LOG_TRACE("DiskAnnIndexData::BuildIndex(): Empty data, no need to build index");
            loaded_.store(true);
            return;
```

[↑ Back to docs](diskann_index_data_cppm_docs.md)

### `type`

```
namespace infinity {
export template <typename VectorDataType, typename LabelType, MetricType metric>
class DiskAnnIndexData {
```

[↑ Back to docs](diskann_index_data_cppm_docs.md)

### `typename`

```
namespace infinity {
export template <typename VectorDataType, typename LabelType, MetricType metric>
class DiskAnnIndexData {
```

[↑ Back to docs](diskann_index_data_cppm_docs.md)


## U

### `UnitTest`

```

    void UnitTest() {
        LOG_TRACE("DiskAnnIndexData::UnitTest()");
```

[↑ Back to docs](diskann_index_data_cppm_docs.md)

### `Unless`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](diskann_index_data_cppm_docs.md)

### `UnrecoverableError`

```
        if (loaded_) {
            UnrecoverableError("DiskAnnIndexData::BuildIndex(): Index data already exists.");
        }
```

[↑ Back to docs](diskann_index_data_cppm_docs.md)

### `u32`

```
    MetricType metric_{metric};
    u32 dimension_{};
    size_t data_num_{};
```

[↑ Back to docs](diskann_index_data_cppm_docs.md)

### `u64`

```
        // node structure: [vector(VectorDataType)*, neighbor_size(u32), neighbor_id(size_t)*]
        u64 max_node_len = (width) * sizeof(size_t) + s...
```

[↑ Back to docs](diskann_index_data_cppm_docs.md)

### `under`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](diskann_index_data_cppm_docs.md)

### `unique_ptr`

```

        std::unique_ptr<char[]> sector_buf = std::make_unique<char[]>(DISKANN_SECTOR_LEN);                             // sector buffer
        std::...
```

[↑ Back to docs](diskann_index_data_cppm_docs.md)

### `use`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](diskann_index_data_cppm_docs.md)

### `use_disk_pq_`

```

    bool use_disk_pq_{false}; // store pq vector on disk
    f64 p_val_{};             // Sampling ratio
```

[↑ Back to docs](diskann_index_data_cppm_docs.md)

### `used`

```
        full_pivot_data_;             // pivot data for all chunks, every num_pq_chunks chunks are combined into a dim vector [num_centers * dim]
    ...
```

[↑ Back to docs](diskann_index_data_cppm_docs.md)

### `using`

```
class DiskAnnIndexData {
    using MemVamana = MemVamana<VectorDataType, LabelType, metric>;
    using This = DiskAnnIndexData<VectorDataType, LabelTy...
```

[↑ Back to docs](diskann_index_data_cppm_docs.md)


## V

### `Vamana`

```
class DiskAnnIndexData {
    using MemVamana = MemVamana<VectorDataType, LabelType, metric>;
    using This = DiskAnnIndexData<VectorDataType, LabelTy...
```

[↑ Back to docs](diskann_index_data_cppm_docs.md)

### `VectorDataType`

```
namespace infinity {
export template <typename VectorDataType, typename LabelType, MetricType metric>
class DiskAnnIndexData {
```

[↑ Back to docs](diskann_index_data_cppm_docs.md)

### `Version`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](diskann_index_data_cppm_docs.md)

### `VirtualStore`

```

        auto [data_file_handle, data_file_status] = VirtualStore::Open(data_file_path_, FileAccessMode::kRead);
        if (!data_file_status.ok()) {
```

[↑ Back to docs](diskann_index_data_cppm_docs.md)

### `vamana`

```
import :diskann_partition_and_pq;
import :vamana_alg;
import :diskann_dist_func;
```

[↑ Back to docs](diskann_index_data_cppm_docs.md)

### `vamana_alg`

```
import :diskann_partition_and_pq;
import :vamana_alg;
import :diskann_dist_func;
```

[↑ Back to docs](diskann_index_data_cppm_docs.md)

### `vamana_frozen_loc`

```
        u32 width;
        size_t medoid, vamana_frozen_num, vamana_frozen_loc = 0;
        mem_index_file_handle.Read(&actual_file_size, sizeof(size_...
```

[↑ Back to docs](diskann_index_data_cppm_docs.md)

### `vamana_frozen_num`

```
        u32 width;
        size_t medoid, vamana_frozen_num, vamana_frozen_loc = 0;
        mem_index_file_handle.Read(&actual_file_size, sizeof(size_...
```

[↑ Back to docs](diskann_index_data_cppm_docs.md)

### `vector`

```

    bool use_disk_pq_{false}; // store pq vector on disk
    f64 p_val_{};             // Sampling ratio
```

[↑ Back to docs](diskann_index_data_cppm_docs.md)

### `virtual_store`

```
import :local_file_handle;
import :virtual_store;

```

[↑ Back to docs](diskann_index_data_cppm_docs.md)

### `void`

```
    // build vamana graph and merge graph with num_parts_
    void BuildMergedVamanaIndex(LocalFileHandle &data_file_handle, LocalFileHandle &mem_inde...
```

[↑ Back to docs](diskann_index_data_cppm_docs.md)


## W

### `WARRANTIES`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](diskann_index_data_cppm_docs.md)

### `WITHOUT`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](diskann_index_data_cppm_docs.md)

### `Write`

```
        u64 cur_node_id = 0;
        if (nnodes_per_sector > 0) { // Write multiple nodes per sector
            for (u64 sector = 0; sector < n_secto...
```

[↑ Back to docs](diskann_index_data_cppm_docs.md)

### `whether`

```
        output_file_meta[7] = vamana_frozen_loc;
        u64 append_reorder_data = 0; // whether use reorder data, not used for now
        output_fil...
```

[↑ Back to docs](diskann_index_data_cppm_docs.md)

### `width`

```
        size_t actual_file_size = 0;
        u32 width;
        size_t medoid, vamana_frozen_num, vamana_frozen_loc = 0;
```

[↑ Back to docs](diskann_index_data_cppm_docs.md)

### `with`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](diskann_index_data_cppm_docs.md)

### `write`

```

                // write sector to disk
                index_file_handle.Append(sector_buf.get(), DISKANN_SECTOR_LEN);
```

[↑ Back to docs](diskann_index_data_cppm_docs.md)

### `writing`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](diskann_index_data_cppm_docs.md)

### `www`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](diskann_index_data_cppm_docs.md)


## Y

### `You`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](diskann_index_data_cppm_docs.md)

### `you`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](diskann_index_data_cppm_docs.md)


## Z

### `zero`

```
        full_pivot_data_;             // pivot data for all chunks, every num_pq_chunks chunks are combined into a dim vector [num_centers * dim]
    ...
```

[↑ Back to docs](diskann_index_data_cppm_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
