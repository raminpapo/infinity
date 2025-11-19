# Keywords Index: diskann_partition_and_pq.cppm

**Source:** `src/storage/knn_index/knn_diskann/diskann_partition_and_pq.cppm`
**Total Keywords:** 394

---


## A

### `ANY`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](diskann_partition_and_pq_cppm_docs.md)

### `AggregateCoords`

```

export void AggregateCoords(const size_t *ids, const size_t n_ids, const u8 *all_coords, const u64 ndims, u8 *out) {
    for (size_t i = 0; i < n_ids...
```

[↑ Back to docs](diskann_partition_and_pq_cppm_docs.md)

### `All`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](diskann_partition_and_pq_cppm_docs.md)

### `Apache`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](diskann_partition_and_pq_cppm_docs.md)

### `Append`

```
    meta_sector[3] = sizeof(u32) * chunk_offsets.size() + meta_sector[2]; // chunk_offsets end offset
    pq_pivot_file_handle.Append(meta_sector.get(...
```

[↑ Back to docs](diskann_partition_and_pq_cppm_docs.md)

### `agreed`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](diskann_partition_and_pq_cppm_docs.md)

### `algorithm`

```
        KmeansppSelectingPivots(cur_data.get(), num_train, cur_chunk_size, cur_pivot_data.get(), num_centers);
        // run lloyd's algorithm when u...
```

[↑ Back to docs](diskann_partition_and_pq_cppm_docs.md)

### `all`

```

    size_t low_val = (size_t)std::floor((double)dim / (double)num_pq_chunks); // size of small chunk
    size_t high_val = (size_t)std::ceil((double)...
```

[↑ Back to docs](diskann_partition_and_pq_cppm_docs.md)

### `all_coords`

```

export void AggregateCoords(const size_t *ids, const size_t n_ids, const u8 *all_coords, const u64 ndims, u8 *out) {
    for (size_t i = 0; i < n_ids...
```

[↑ Back to docs](diskann_partition_and_pq_cppm_docs.md)

### `and`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](diskann_partition_and_pq_cppm_docs.md)

### `apache`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](diskann_partition_and_pq_cppm_docs.md)

### `applicable`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](diskann_partition_and_pq_cppm_docs.md)

### `are`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](diskann_partition_and_pq_cppm_docs.md)

### `array`

```

    // IP distance no mean zero, i.e., centroid array is all zeros
    void PopulateChunkInnerProdects(const f32 *query_vec, f32 *dist_vec) {
```

[↑ Back to docs](diskann_partition_and_pq_cppm_docs.md)

### `assert`

```

#include <cassert>
#include <cstring>
```

[↑ Back to docs](diskann_partition_and_pq_cppm_docs.md)

### `assign`

```

    // assign each dimension to a chunk in order(big chunks first)
    for (u32 cur_chunk = 0; cur_chunk < max_num_high; cur_chunk++) {
```

[↑ Back to docs](diskann_partition_and_pq_cppm_docs.md)

### `assumes`

```

    // calculate each centers's chunks in table distances to the query vector, assumes pre-processed query
    void PopulateChunkDistances(const f32 ...
```

[↑ Back to docs](diskann_partition_and_pq_cppm_docs.md)

### `auto`

```
    for (u32 b = 0; b < num_pq_chunks; b++) {
        for (auto p : bin_to_dims[b]) {
            rearrangement.push_back(p);
```

[↑ Back to docs](diskann_partition_and_pq_cppm_docs.md)


## B

### `BASIS`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](diskann_partition_and_pq_cppm_docs.md)

### `BLOCK_SIZE`

```
                              std::vector<u32> &chunk_offsets) {
    const size_t BLOCK_SIZE = 5000000; // Chunking Processing Block Size
    size_t b...
```

[↑ Back to docs](diskann_partition_and_pq_cppm_docs.md)

### `BUF_PAD`

```
    if (compute_residual) {
        size_t BUF_PAD = 32;
        size_t CHUNK_SIZE = 2 * 8192;
```

[↑ Back to docs](diskann_partition_and_pq_cppm_docs.md)

### `Block`

```
                              std::vector<u32> &chunk_offsets) {
    const size_t BLOCK_SIZE = 5000000; // Chunking Processing Block Size
    size_t b...
```

[↑ Back to docs](diskann_partition_and_pq_cppm_docs.md)

### `base_vec`

```

    // base_vec is compressed data (n_chunks_ * u32 takes closest center id of each chunk)
    f32 L2Distance(const f32 *query_vec, u32 *base_vec) {
```

[↑ Back to docs](diskann_partition_and_pq_cppm_docs.md)

### `begin`

```

    std::copy(sampled_ids_vec.begin(), sampled_ids_vec.end(), sampled_ids.get());
    for (u32 i = 0; i < slice_size; i++) {
```

[↑ Back to docs](diskann_partition_and_pq_cppm_docs.md)

### `belong`

```
    std::vector<std::vector<u32>> bin_to_dims(num_pq_chunks);                 // which dimensions are in which chunk
    std::unordered_map<u32, u32> ...
```

[↑ Back to docs](diskann_partition_and_pq_cppm_docs.md)

### `best`

```

// Run Lloyd's algorithm to find the best centers store in closest_center
f32 RunLloyds(f32 *data, u32 num_points, u32 dim, f32 *centers, const u32 n...
```

[↑ Back to docs](diskann_partition_and_pq_cppm_docs.md)

### `big`

```
    size_t low_val = (size_t)std::floor((double)dim / (double)num_pq_chunks); // size of small chunk
    size_t high_val = (size_t)std::ceil((double)d...
```

[↑ Back to docs](diskann_partition_and_pq_cppm_docs.md)

### `bin_to_dims`

```
    size_t max_num_high = dim - (low_val * num_pq_chunks);                    // number of big chunks
    std::vector<std::vector<u32>> bin_to_dims(nu...
```

[↑ Back to docs](diskann_partition_and_pq_cppm_docs.md)

### `block`

```
    const size_t BLOCK_SIZE = 5000000; // Chunking Processing Block Size
    size_t block_size = num_points <= BLOCK_SIZE ? num_points : BLOCK_SIZE;

```

[↑ Back to docs](diskann_partition_and_pq_cppm_docs.md)

### `block_compressed_base`

```

    std::unique_ptr<u32[]> block_compressed_base = std::make_unique<u32[]>(block_size * num_pq_chunks);
    memset(block_compressed_base.get(), 0, si...
```

[↑ Back to docs](diskann_partition_and_pq_cppm_docs.md)

### `block_data_float`

```
    std::unique_ptr<VectorDataType[]> block_data_T = std::make_unique<VectorDataType[]>(block_size * dim);
    std::unique_ptr<f32[]> block_data_float...
```

[↑ Back to docs](diskann_partition_and_pq_cppm_docs.md)

### `block_data_tmp`

```
    std::unique_ptr<f32[]> block_data_float = std::make_unique<f32[]>(block_size * dim);
    std::unique_ptr<f32[]> block_data_tmp = std::make_unique<...
```

[↑ Back to docs](diskann_partition_and_pq_cppm_docs.md)

### `block_size`

```
    const size_t BLOCK_SIZE = 5000000; // Chunking Processing Block Size
    size_t block_size = num_points <= BLOCK_SIZE ? num_points : BLOCK_SIZE;

```

[↑ Back to docs](diskann_partition_and_pq_cppm_docs.md)

### `bool`

```
                      u32 max_k_means_reps,
                      bool make_zero_mean,
                      std::shared_ptr<f32[]> &full_pivot_data,
```

[↑ Back to docs](diskann_partition_and_pq_cppm_docs.md)

### `break`

```
        if (((i != 0) && ((old_residual - residual) / residual) < 0.00001) || (residual < std::numeric_limits<f32>::epsilon())) {
            break;
 ...
```

[↑ Back to docs](diskann_partition_and_pq_cppm_docs.md)


## C

### `CHUNK_SIZE`

```
        size_t BUF_PAD = 32;
        size_t CHUNK_SIZE = 2 * 8192;
        size_t nchunks = num_points / CHUNK_SIZE + (num_points % CHUNK_SIZE == 0 ? ...
```

[↑ Back to docs](diskann_partition_and_pq_cppm_docs.md)

### `CONDITIONS`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](diskann_partition_and_pq_cppm_docs.md)

### `Chunking`

```
                              std::vector<u32> &chunk_offsets) {
    const size_t BLOCK_SIZE = 5000000; // Chunking Processing Block Size
    size_t b...
```

[↑ Back to docs](diskann_partition_and_pq_cppm_docs.md)

### `Compressed`

```
void GeneratePqDataFromPivots(LocalFileHandle &data_file,
                              LocalFileHandle &pqCompressed_data_file,
                     ...
```

[↑ Back to docs](diskann_partition_and_pq_cppm_docs.md)

### `ComputL2sq`

```
    // for (u32 i = 0; i < num_points; i++) {
    //     docs_l2sq[i] = ComputL2sq<f32, u32>(docs_l2sq+i, data + i * dim, dim);
    // }
```

[↑ Back to docs](diskann_partition_and_pq_cppm_docs.md)

### `ComputeClosestCenters`

```

            ComputeClosestCenters(cur_data.get(), cur_blk_size, cur_chunk_size, cur_pivot_data.get(), num_centers, closest_center.get());

```

[↑ Back to docs](diskann_partition_and_pq_cppm_docs.md)

### `ConvertTypes`

```
template <typename InType, typename OutType>
void ConvertTypes(const InType *srcmat, OutType *destmat, size_t npts, size_t dim);

```

[↑ Back to docs](diskann_partition_and_pq_cppm_docs.md)

### `Copyright`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](diskann_partition_and_pq_cppm_docs.md)

### `calculate`

```

    // calculate each centers's chunks in table distances to the query vector, assumes pre-processed query
    void PopulateChunkDistances(const f32 ...
```

[↑ Back to docs](diskann_partition_and_pq_cppm_docs.md)

### `cassert`

```

#include <cassert>
#include <cstring>
```

[↑ Back to docs](diskann_partition_and_pq_cppm_docs.md)

### `ceil`

```
    size_t low_val = (size_t)std::floor((double)dim / (double)num_pq_chunks); // size of small chunk
    size_t high_val = (size_t)std::ceil((double)d...
```

[↑ Back to docs](diskann_partition_and_pq_cppm_docs.md)

### `center`

```

void KmeansppSelectingPivots(f32 *data, u32 num_points, u32 dim, f32 *pivot_data, u32 num_centers);

```

[↑ Back to docs](diskann_partition_and_pq_cppm_docs.md)

### `centering`

```

    // mean centering
    if (make_zero_mean) {
```

[↑ Back to docs](diskann_partition_and_pq_cppm_docs.md)

### `centers`

```

void KmeansppSelectingPivots(f32 *data, u32 num_points, u32 dim, f32 *pivot_data, u32 num_centers);

```

[↑ Back to docs](diskann_partition_and_pq_cppm_docs.md)

### `centers_dim_vec`

```
            for (u64 j = chunk_offsets_[chunk]; j < chunk_offsets_[chunk + 1]; j++) {
                const f32 *centers_dim_vec = tables_tr_.get() + ...
```

[↑ Back to docs](diskann_partition_and_pq_cppm_docs.md)

### `centroid`

```
                      std::shared_ptr<f32[]> &full_pivot_data,
                      std::shared_ptr<f32[]> &centroid,
                      std::vect...
```

[↑ Back to docs](diskann_partition_and_pq_cppm_docs.md)

### `centroid_`

```
    std::unique_ptr<u32[]> chunk_offsets_;
    std::unique_ptr<f32[]> centroid_;
    std::unique_ptr<f32[]> tables_tr_; // col-major transposed tables
```

[↑ Back to docs](diskann_partition_and_pq_cppm_docs.md)

### `centroids`

```
        KmeansppSelectingPivots(cur_data.get(), num_train, cur_chunk_size, cur_pivot_data.get(), num_centers);
        // run lloyd's algorithm when u...
```

[↑ Back to docs](diskann_partition_and_pq_cppm_docs.md)

### `char`

```
export void PqDistLookup(const u8 *pq_ids, const size_t n_pts, const size_t pq_nchunks, const f32 *pq_dists, f32 *dists_out) {
    _mm_prefetch((char ...
```

[↑ Back to docs](diskann_partition_and_pq_cppm_docs.md)

### `check`

```
        residual = LloydsIter(data, num_points, dim, centers, num_centers, closest_docs.get(), closest_center);
        // check for convergence
     ...
```

[↑ Back to docs](diskann_partition_and_pq_cppm_docs.md)

### `chunk`

```
                      u32 num_centers,
                      u32 num_pq_chunks,
                      u32 max_k_means_reps,
```

[↑ Back to docs](diskann_partition_and_pq_cppm_docs.md)

### `chunk_dists`

```
        for (u64 chunk = 0; chunk < n_chunks_; chunk++) {
            f32 *chunk_dists = dist_vec + chunk * num_centers_;
            for (u64 j = chu...
```

[↑ Back to docs](diskann_partition_and_pq_cppm_docs.md)

### `chunk_offsets`

```
                      std::vector<u32> &rearrangement,
                      std::vector<u32> &chunk_offsets) {
    centroid = std::make_shared<f32[]>...
```

[↑ Back to docs](diskann_partition_and_pq_cppm_docs.md)

### `chunk_offsets_`

```
    u64 num_centers_;
    std::unique_ptr<u32[]> chunk_offsets_;
    std::unique_ptr<f32[]> centroid_;
```

[↑ Back to docs](diskann_partition_and_pq_cppm_docs.md)

### `chunks`

```
                      u32 num_centers,
                      u32 num_pq_chunks,
                      u32 max_k_means_reps,
```

[↑ Back to docs](diskann_partition_and_pq_cppm_docs.md)

### `class`

```
// used for store PQ table while searching
export class FixedChunkPQTable {
private:
```

[↑ Back to docs](diskann_partition_and_pq_cppm_docs.md)

### `closest`

```

f32 RunLloyds(f32 *data, u32 num_points, u32 dim, f32 *centers, const u32 num_centers, const u32 max_reps, u32 *closest_center);

```

[↑ Back to docs](diskann_partition_and_pq_cppm_docs.md)

### `closest_center`

```

f32 RunLloyds(f32 *data, u32 num_points, u32 dim, f32 *centers, const u32 num_centers, const u32 max_reps, u32 *closest_center);

```

[↑ Back to docs](diskann_partition_and_pq_cppm_docs.md)

### `closest_docs`

```

f32 LloydsIter(f32 *data, size_t num_points, size_t dim, f32 *centers, size_t num_centers, std::vector<size_t> *closest_docs, u32 *&closest_center);

```

[↑ Back to docs](diskann_partition_and_pq_cppm_docs.md)

### `cluster_sum`

```
        f32 *center = centers + (size_t)c * (size_t)dim;
        std::unique_ptr<f64[]> cluster_sum = std::make_unique<f64[]>(dim);
        for (size_...
```

[↑ Back to docs](diskann_partition_and_pq_cppm_docs.md)

### `clustering`

```

    // k-means clustering for each chunk
    full_pivot_data = std::make_shared<f32[]>(num_centers * dim);
```

[↑ Back to docs](diskann_partition_and_pq_cppm_docs.md)

### `col`

```
    std::unique_ptr<f32[]> centroid_;
    std::unique_ptr<f32[]> tables_tr_; // col-major transposed tables
    std::unique_ptr<f32[]> rotmat_tr_;
```

[↑ Back to docs](diskann_partition_and_pq_cppm_docs.md)

### `compat`

```
// import std;
// import std.compat;
import third_party;
```

[↑ Back to docs](diskann_partition_and_pq_cppm_docs.md)

### `compliance`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](diskann_partition_and_pq_cppm_docs.md)

### `compressed`

```

    std::unique_ptr<u32[]> block_compressed_base = std::make_unique<u32[]>(block_size * num_pq_chunks);
    memset(block_compressed_base.get(), 0, si...
```

[↑ Back to docs](diskann_partition_and_pq_cppm_docs.md)

### `compute`

```
    assert(closest_docs != nullptr);
    bool compute_residual = true;

```

[↑ Back to docs](diskann_partition_and_pq_cppm_docs.md)

### `compute_residual`

```
    assert(closest_docs != nullptr);
    bool compute_residual = true;

```

[↑ Back to docs](diskann_partition_and_pq_cppm_docs.md)

### `const`

```

f32 RunLloyds(f32 *data, u32 num_points, u32 dim, f32 *centers, const u32 num_centers, const u32 max_reps, u32 *closest_center);

```

[↑ Back to docs](diskann_partition_and_pq_cppm_docs.md)

### `continue`

```
        if (cur_chunk_size == 0)
            continue;

```

[↑ Back to docs](diskann_partition_and_pq_cppm_docs.md)

### `convergence`

```
        residual = LloydsIter(data, num_points, dim, centers, num_centers, closest_docs.get(), closest_center);
        // check for convergence
     ...
```

[↑ Back to docs](diskann_partition_and_pq_cppm_docs.md)

### `copy`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](diskann_partition_and_pq_cppm_docs.md)

### `cstring`

```
#include <cassert>
#include <cstring>
#include <random>
```

[↑ Back to docs](diskann_partition_and_pq_cppm_docs.md)

### `cur_blk_size`

```
        size_t end_id = (std::min)((block + 1) * block_size, num_points);
        size_t cur_blk_size = end_id - start_id;

```

[↑ Back to docs](diskann_partition_and_pq_cppm_docs.md)

### `cur_chunk`

```
    // assign each dimension to a chunk in order(big chunks first)
    for (u32 cur_chunk = 0; cur_chunk < max_num_high; cur_chunk++) {
        u32 st...
```

[↑ Back to docs](diskann_partition_and_pq_cppm_docs.md)

### `cur_chunk_size`

```
    for (u32 i = 0; i < num_pq_chunks; i++) { // for each chunk
        size_t cur_chunk_size = chunk_offsets[i + 1] - chunk_offsets[i];

```

[↑ Back to docs](diskann_partition_and_pq_cppm_docs.md)

### `cur_data`

```
        std::unique_ptr<f32[]> cur_pivot_data = std::make_unique<f32[]>(num_centers * cur_chunk_size);
        std::unique_ptr<f32[]> cur_data = std::...
```

[↑ Back to docs](diskann_partition_and_pq_cppm_docs.md)

### `cur_pivot_data`

```

        std::unique_ptr<f32[]> cur_pivot_data = std::make_unique<f32[]>(num_centers * cur_chunk_size);
        std::unique_ptr<f32[]> cur_data = std:...
```

[↑ Back to docs](diskann_partition_and_pq_cppm_docs.md)

### `cur_vector_float`

```
        if (rnd_val < p_val) {
            std::vector<f32> cur_vector_float;
            for (u32 d = 0; d < ndims; d++) {
```

[↑ Back to docs](diskann_partition_and_pq_cppm_docs.md)

### `current`

```
        for (size_t i = 0; i < closest_docs[c].size(); i++) {
            f32 *current = data + ((closest_docs[c][i]) * dim);
            for (size_t ...
```

[↑ Back to docs](diskann_partition_and_pq_cppm_docs.md)


## D

### `DISKANN_SECTOR_LEN`

```
    // Write meta_data(first sector) followed by [file_size, full_pivot_data, centroid, chunk_offsets]
    std::unique_ptr<size_t[]> meta_sector = std...
```

[↑ Back to docs](diskann_partition_and_pq_cppm_docs.md)

### `dart_val`

```

    f64 dart_val;
    u32 tmp_pivot;
```

[↑ Back to docs](diskann_partition_and_pq_cppm_docs.md)

### `data`

```

void KmeansppSelectingPivots(f32 *data, u32 num_points, u32 dim, f32 *pivot_data, u32 num_centers);

```

[↑ Back to docs](diskann_partition_and_pq_cppm_docs.md)

### `data_file`

```
export template <typename VectorDataType>
void GenRandomSlice(LocalFileHandle &data_file,
                    f64 p_val,
```

[↑ Back to docs](diskann_partition_and_pq_cppm_docs.md)

### `default`

```
import :diskann_dist_func;
import :default_values;
import :local_file_handle;
```

[↑ Back to docs](diskann_partition_and_pq_cppm_docs.md)

### `default_values`

```
import :diskann_dist_func;
import :default_values;
import :local_file_handle;
```

[↑ Back to docs](diskann_partition_and_pq_cppm_docs.md)

### `defined`

```

#if defined(__GNUC__) && (defined(__x86_64__) || defined(__i386__))
#include <xmmintrin.h>
```

[↑ Back to docs](diskann_partition_and_pq_cppm_docs.md)

### `destmat`

```
template <typename InType, typename OutType>
void ConvertTypes(const InType *srcmat, OutType *destmat, size_t npts, size_t dim);

```

[↑ Back to docs](diskann_partition_and_pq_cppm_docs.md)

### `diff`

```
                for (u64 idx = 0; idx < num_centers_; idx++) {
                    f64 diff = centers_dim_vec[idx] - query_vec[j];
                   ...
```

[↑ Back to docs](diskann_partition_and_pq_cppm_docs.md)

### `dim`

```

void KmeansppSelectingPivots(f32 *data, u32 num_points, u32 dim, f32 *pivot_data, u32 num_centers);

```

[↑ Back to docs](diskann_partition_and_pq_cppm_docs.md)

### `dim_to_bin`

```
    std::vector<std::vector<u32>> bin_to_dims(num_pq_chunks);                 // which dimensions are in which chunk
    std::unordered_map<u32, u32> ...
```

[↑ Back to docs](diskann_partition_and_pq_cppm_docs.md)

### `dimension`

```
    size_t max_num_high = dim - (low_val * num_pq_chunks);                    // number of big chunks
    std::vector<std::vector<u32>> bin_to_dims(nu...
```

[↑ Back to docs](diskann_partition_and_pq_cppm_docs.md)

### `dimensions`

```
    size_t max_num_high = dim - (low_val * num_pq_chunks);                    // number of big chunks
    std::vector<std::vector<u32>> bin_to_dims(nu...
```

[↑ Back to docs](diskann_partition_and_pq_cppm_docs.md)

### `diskann_dist_func`

```
import :simd_functions;
import :diskann_dist_func;
import :default_values;
```

[↑ Back to docs](diskann_partition_and_pq_cppm_docs.md)

### `diskann_partition_and_pq`

```

export module infinity_core:diskann_partition_and_pq;

```

[↑ Back to docs](diskann_partition_and_pq_cppm_docs.md)

### `dist`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](diskann_partition_and_pq_cppm_docs.md)

### `dist_vec`

```
    // calculate each centers's chunks in table distances to the query vector, assumes pre-processed query
    void PopulateChunkDistances(const f32 *...
```

[↑ Back to docs](diskann_partition_and_pq_cppm_docs.md)

### `distance`

```
import :index_base;
import :vector_distance;
import :logger;
```

[↑ Back to docs](diskann_partition_and_pq_cppm_docs.md)

### `distances`

```

    // calculate each centers's chunks in table distances to the query vector, assumes pre-processed query
    void PopulateChunkDistances(const f32 ...
```

[↑ Back to docs](diskann_partition_and_pq_cppm_docs.md)

### `distributed`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](diskann_partition_and_pq_cppm_docs.md)

### `distribution`

```
    std::mt19937 generator(x);
    std::uniform_real_distribution<f32> distribution(0, 1);

```

[↑ Back to docs](diskann_partition_and_pq_cppm_docs.md)

### `dists_out`

```
// look up distances in PQ table
export void PqDistLookup(const u8 *pq_ids, const size_t n_pts, const size_t pq_nchunks, const f32 *pq_dists, f32 *dis...
```

[↑ Back to docs](diskann_partition_and_pq_cppm_docs.md)

### `docs_l2sq`

```
    f32 residual = std::numeric_limits<f32>::max();
    // std::unique_ptr<f32[]> docs_l2sq = std::make_unique<f32[]>(num_points);

```

[↑ Back to docs](diskann_partition_and_pq_cppm_docs.md)

### `does`

```
    std::vector<std::vector<u32>> bin_to_dims(num_pq_chunks);                 // which dimensions are in which chunk
    std::unordered_map<u32, u32> ...
```

[↑ Back to docs](diskann_partition_and_pq_cppm_docs.md)

### `double`

```

    size_t low_val = (size_t)std::floor((double)dim / (double)num_pq_chunks); // size of small chunk
    size_t high_val = (size_t)std::ceil((double)...
```

[↑ Back to docs](diskann_partition_and_pq_cppm_docs.md)


## E

### `each`

```

    // assign each dimension to a chunk in order(big chunks first)
    for (u32 cur_chunk = 0; cur_chunk < max_num_high; cur_chunk++) {
```

[↑ Back to docs](diskann_partition_and_pq_cppm_docs.md)

### `either`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](diskann_partition_and_pq_cppm_docs.md)

### `elif`

```
#include <xmmintrin.h>
#elif defined(__GNUC__) && defined(__aarch64__)
#include <simde/x86/sse.h>
```

[↑ Back to docs](diskann_partition_and_pq_cppm_docs.md)

### `end`

```
#include <simde/x86/sse.h>
#endif

```

[↑ Back to docs](diskann_partition_and_pq_cppm_docs.md)

### `end_id`

```
        size_t start_id = block * block_size;
        size_t end_id = (std::min)((block + 1) * block_size, num_points);
        size_t cur_blk_size = ...
```

[↑ Back to docs](diskann_partition_and_pq_cppm_docs.md)

### `endif`

```
#include <simde/x86/sse.h>
#endif

```

[↑ Back to docs](diskann_partition_and_pq_cppm_docs.md)

### `epsilon`

```
        // check for convergence
        if (((i != 0) && ((old_residual - residual) / residual) < 0.00001) || (residual < std::numeric_limits<f32>::e...
```

[↑ Back to docs](diskann_partition_and_pq_cppm_docs.md)

### `except`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](diskann_partition_and_pq_cppm_docs.md)

### `existing`

```

// Generate random slice from existing data file
export template <typename VectorDataType>
```

[↑ Back to docs](diskann_partition_and_pq_cppm_docs.md)

### `export`

```

export module infinity_core:diskann_partition_and_pq;

```

[↑ Back to docs](diskann_partition_and_pq_cppm_docs.md)

### `express`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](diskann_partition_and_pq_cppm_docs.md)


## F

### `FileAccessMode`

```
        std::unique_ptr<size_t[]> file_offset_data = std::make_unique<size_t[]>(4); // offset of pq_table_file
        auto [pq_table_handle, status] ...
```

[↑ Back to docs](diskann_partition_and_pq_cppm_docs.md)

### `FixedChunkPQTable`

```
// used for store PQ table while searching
export class FixedChunkPQTable {
private:
```

[↑ Back to docs](diskann_partition_and_pq_cppm_docs.md)

### `f32`

```

void KmeansppSelectingPivots(f32 *data, u32 num_points, u32 dim, f32 *pivot_data, u32 num_centers);

```

[↑ Back to docs](diskann_partition_and_pq_cppm_docs.md)

### `f64`

```
void GenRandomSlice(LocalFileHandle &data_file,
                    f64 p_val,
                    std::shared_ptr<VectorDataType[]> &sampled_data,
```

[↑ Back to docs](diskann_partition_and_pq_cppm_docs.md)

### `false`

```
    u32 tmp_pivot;
    bool sum_flag = false;

```

[↑ Back to docs](diskann_partition_and_pq_cppm_docs.md)

### `file`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](diskann_partition_and_pq_cppm_docs.md)

### `file_offset_data`

```
        // read meta data
        std::unique_ptr<size_t[]> file_offset_data = std::make_unique<size_t[]>(4); // offset of pq_table_file
        auto ...
```

[↑ Back to docs](diskann_partition_and_pq_cppm_docs.md)

### `file_size`

```

    // Write meta_data(first sector) followed by [file_size, full_pivot_data, centroid, chunk_offsets]
    std::unique_ptr<size_t[]> meta_sector = st...
```

[↑ Back to docs](diskann_partition_and_pq_cppm_docs.md)

### `find`

```

// Run Lloyd's algorithm to find the best centers store in closest_center
f32 RunLloyds(f32 *data, u32 num_points, u32 dim, f32 *centers, const u32 n...
```

[↑ Back to docs](diskann_partition_and_pq_cppm_docs.md)

### `first`

```

    // assign each dimension to a chunk in order(big chunks first)
    for (u32 cur_chunk = 0; cur_chunk < max_num_high; cur_chunk++) {
```

[↑ Back to docs](diskann_partition_and_pq_cppm_docs.md)

### `float32`

```
// Generate PQ pivots from train_data
// train_data in float32, and return full_pivot_data in float32
export template <typename VectorDataType>
```

[↑ Back to docs](diskann_partition_and_pq_cppm_docs.md)

### `floor`

```

    size_t low_val = (size_t)std::floor((double)dim / (double)num_pq_chunks); // size of small chunk
    size_t high_val = (size_t)std::ceil((double)...
```

[↑ Back to docs](diskann_partition_and_pq_cppm_docs.md)

### `fmt`

```
        }
        LOG_DEBUG(fmt::format("read meta data"));
        pq_table_handle->Read(file_offset_data.get(), 4 * sizeof(size_t));
```

[↑ Back to docs](diskann_partition_and_pq_cppm_docs.md)

### `followed`

```

    // Write meta_data(first sector) followed by [file_size, full_pivot_data, centroid, chunk_offsets]
    std::unique_ptr<size_t[]> meta_sector = st...
```

[↑ Back to docs](diskann_partition_and_pq_cppm_docs.md)

### `for`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](diskann_partition_and_pq_cppm_docs.md)

### `format`

```
        }
        LOG_DEBUG(fmt::format("read meta data"));
        pq_table_handle->Read(file_offset_data.get(), 4 * sizeof(size_t));
```

[↑ Back to docs](diskann_partition_and_pq_cppm_docs.md)

### `from`

```

// Generate random slice from existing data file
export template <typename VectorDataType>
```

[↑ Back to docs](diskann_partition_and_pq_cppm_docs.md)

### `full`

```
// Generate PQ pivots from train_data
// train_data in float32, and return full_pivot_data in float32
export template <typename VectorDataType>
```

[↑ Back to docs](diskann_partition_and_pq_cppm_docs.md)

### `full_pivot_data`

```
// Generate PQ pivots from train_data
// train_data in float32, and return full_pivot_data in float32
export template <typename VectorDataType>
```

[↑ Back to docs](diskann_partition_and_pq_cppm_docs.md)


## G

### `GenRandomSlice`

```
export template <typename VectorDataType>
void GenRandomSlice(LocalFileHandle &data_file,
                    f64 p_val,
```

[↑ Back to docs](diskann_partition_and_pq_cppm_docs.md)

### `Generate`

```

// Generate random slice from existing data file
export template <typename VectorDataType>
```

[↑ Back to docs](diskann_partition_and_pq_cppm_docs.md)

### `GeneratePqDataFromPivots`

```
export template <typename VectorDataType>
void GeneratePqDataFromPivots(LocalFileHandle &data_file,
                              LocalFileHandle &pqC...
```

[↑ Back to docs](diskann_partition_and_pq_cppm_docs.md)

### `GeneratePqPivots`

```
export template <typename VectorDataType>
void GeneratePqPivots(LocalFileHandle &pq_pivot_file_handle,
                      std::shared_ptr<VectorDat...
```

[↑ Back to docs](diskann_partition_and_pq_cppm_docs.md)

### `GetNumChunks`

```

    u64 GetNumChunks() const { return n_chunks_; }

```

[↑ Back to docs](diskann_partition_and_pq_cppm_docs.md)

### `generator`

```
    u32 x = rd();
    std::mt19937 generator(x);
    std::uniform_real_distribution<f32> distribution(0, 1);
```

[↑ Back to docs](diskann_partition_and_pq_cppm_docs.md)

### `get`

```
    for (u32 i = 0; i < npts; i++) {
        data_file.Read(cur_vector_T.get(), ndims * sizeof(VectorDataType));
        f32 rnd_val = distribution(ge...
```

[↑ Back to docs](diskann_partition_and_pq_cppm_docs.md)

### `governing`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](diskann_partition_and_pq_cppm_docs.md)


## H

### `high_val`

```
    size_t low_val = (size_t)std::floor((double)dim / (double)num_pq_chunks); // size of small chunk
    size_t high_val = (size_t)std::ceil((double)d...
```

[↑ Back to docs](diskann_partition_and_pq_cppm_docs.md)

### `https`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](diskann_partition_and_pq_cppm_docs.md)


## I

### `InType`

```

template <typename InType, typename OutType>
void ConvertTypes(const InType *srcmat, OutType *destmat, size_t npts, size_t dim);
```

[↑ Back to docs](diskann_partition_and_pq_cppm_docs.md)

### `Inc`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](diskann_partition_and_pq_cppm_docs.md)

### `InfiniFlow`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](diskann_partition_and_pq_cppm_docs.md)

### `InflateVector`

```
    // inflate compressed data to full vector
    void InflateVector(u32 *base_vec, f32 *out_vec) {
        for (size_t chunk = 0; chunk < n_chunks_; ...
```

[↑ Back to docs](diskann_partition_and_pq_cppm_docs.md)

### `InnerProduct`

```

    f32 InnerProduct(const f32 *query_vec, u32 *base_vec) {
        f32 res = 0;
```

[↑ Back to docs](diskann_partition_and_pq_cppm_docs.md)

### `ids`

```
                    size_t &npts,
                    std::shared_ptr<size_t[]> &sampled_ids) {
    std::vector<std::vector<f32>> sampled_vectors;
```

[↑ Back to docs](diskann_partition_and_pq_cppm_docs.md)

### `idx`

```
                const f32 *centers_dim_vec = tables_tr_.get() + j * num_centers_;
                for (u64 idx = 0; idx < num_centers_; idx++) {
     ...
```

[↑ Back to docs](diskann_partition_and_pq_cppm_docs.md)

### `implied`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](diskann_partition_and_pq_cppm_docs.md)

### `import`

```

import :infinity_exception;
import :index_base;
```

[↑ Back to docs](diskann_partition_and_pq_cppm_docs.md)

### `include`

```

#include <cassert>
#include <cstring>
```

[↑ Back to docs](diskann_partition_and_pq_cppm_docs.md)

### `index`

```
import :infinity_exception;
import :index_base;
import :vector_distance;
```

[↑ Back to docs](diskann_partition_and_pq_cppm_docs.md)

### `index_base`

```
import :infinity_exception;
import :index_base;
import :vector_distance;
```

[↑ Back to docs](diskann_partition_and_pq_cppm_docs.md)

### `infinity`

```

export module infinity_core:diskann_partition_and_pq;

```

[↑ Back to docs](diskann_partition_and_pq_cppm_docs.md)

### `infinity_core`

```

export module infinity_core:diskann_partition_and_pq;

```

[↑ Back to docs](diskann_partition_and_pq_cppm_docs.md)

### `infinity_exception`

```

import :infinity_exception;
import :index_base;
```

[↑ Back to docs](diskann_partition_and_pq_cppm_docs.md)

### `inflate`

```

    // inflate compressed data to full vector
    void InflateVector(u32 *base_vec, f32 *out_vec) {
```

[↑ Back to docs](diskann_partition_and_pq_cppm_docs.md)

### `init_id`

```
    std::uniform_int_distribution<u32> int_dist(0, num_points - 1);
    u32 init_id = int_dist(generator);
    u32 num_picked = 1;
```

[↑ Back to docs](diskann_partition_and_pq_cppm_docs.md)

### `initial`

```
        KmeansppSelectingPivots(cur_data.get(), num_train, cur_chunk_size, cur_pivot_data.get(), num_centers);
        // run lloyd's algorithm when u...
```

[↑ Back to docs](diskann_partition_and_pq_cppm_docs.md)

### `initialize`

```

// Select pivots using kmeans++ to initialize the centroids
void KmeansppSelectingPivots(f32 *data, u32 num_points, u32 dim, f32 *pivot_data, u32 num...
```

[↑ Back to docs](diskann_partition_and_pq_cppm_docs.md)

### `inner`

```

    // run lloyd's algorithm inner loop
    f32 old_residual;
```

[↑ Back to docs](diskann_partition_and_pq_cppm_docs.md)

### `int_dist`

```
    std::uniform_real_distribution<> distribution(0, 1);
    std::uniform_int_distribution<u32> int_dist(0, num_points - 1);
    u32 init_id = int_dis...
```

[↑ Back to docs](diskann_partition_and_pq_cppm_docs.md)

### `is_same`

```
void ConvertTypes(const InType *srcmat, OutType *destmat, size_t npts, size_t dim) {
    if (std::is_same<InType, OutType>::value) {
        memcpy(de...
```

[↑ Back to docs](diskann_partition_and_pq_cppm_docs.md)

### `iteration`

```

// Run one iteration of Lloyd's algorithm, return the residual
f32 LloydsIter(f32 *data, size_t num_points, size_t dim, f32 *centers, size_t num_cent...
```

[↑ Back to docs](diskann_partition_and_pq_cppm_docs.md)


## K

### `KIND`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](diskann_partition_and_pq_cppm_docs.md)

### `KmeansppSelectingPivots`

```

void KmeansppSelectingPivots(f32 *data, u32 num_points, u32 dim, f32 *pivot_data, u32 num_centers);

```

[↑ Back to docs](diskann_partition_and_pq_cppm_docs.md)

### `kmeans`

```

        // kmeans++ to select start pivots
        KmeansppSelectingPivots(cur_data.get(), num_train, cur_chunk_size, cur_pivot_data.get(), num_cente...
```

[↑ Back to docs](diskann_partition_and_pq_cppm_docs.md)


## L

### `L2Distance`

```
            for (size_t d = chunk * CHUNK_SIZE; d < num_points && d < (chunk + 1) * CHUNK_SIZE; ++d)
                residuals[chunk * BUF_PAD] += L2D...
```

[↑ Back to docs](diskann_partition_and_pq_cppm_docs.md)

### `LICENSE`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](diskann_partition_and_pq_cppm_docs.md)

### `LOG_DEBUG`

```
        }
        LOG_DEBUG(fmt::format("read meta data"));
        pq_table_handle->Read(file_offset_data.get(), 4 * sizeof(size_t));
```

[↑ Back to docs](diskann_partition_and_pq_cppm_docs.md)

### `License`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](diskann_partition_and_pq_cppm_docs.md)

### `Licensed`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](diskann_partition_and_pq_cppm_docs.md)

### `Lloyd`

```

f32 RunLloyds(f32 *data, u32 num_points, u32 dim, f32 *centers, const u32 num_centers, const u32 max_reps, u32 *closest_center);

```

[↑ Back to docs](diskann_partition_and_pq_cppm_docs.md)

### `LloydsIter`

```

f32 LloydsIter(f32 *data, size_t num_points, size_t dim, f32 *centers, size_t num_centers, std::vector<size_t> *closest_docs, u32 *&closest_center);

```

[↑ Back to docs](diskann_partition_and_pq_cppm_docs.md)

### `LoadPqCentroidBin`

```
    ~FixedChunkPQTable() = default;
    void LoadPqCentroidBin(const std::string &pq_table_file, size_t num_chunks) {
        // read meta data
```

[↑ Back to docs](diskann_partition_and_pq_cppm_docs.md)

### `LocalFileHandle`

```
export template <typename VectorDataType>
void GenRandomSlice(LocalFileHandle &data_file,
                    f64 p_val,
```

[↑ Back to docs](diskann_partition_and_pq_cppm_docs.md)

### `language`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](diskann_partition_and_pq_cppm_docs.md)

### `law`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](diskann_partition_and_pq_cppm_docs.md)

### `left`

```

    // select left num_centers-1 pivots
    while (num_picked < num_centers) {
```

[↑ Back to docs](diskann_partition_and_pq_cppm_docs.md)

### `licenses`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](diskann_partition_and_pq_cppm_docs.md)

### `limitations`

```
// See the License for the specific language governing permissions and
// limitations under the License.

```

[↑ Back to docs](diskann_partition_and_pq_cppm_docs.md)

### `lloyd`

```
        KmeansppSelectingPivots(cur_data.get(), num_train, cur_chunk_size, cur_pivot_data.get(), num_centers);
        // run lloyd's algorithm when u...
```

[↑ Back to docs](diskann_partition_and_pq_cppm_docs.md)

### `local_file_handle`

```
import :default_values;
import :local_file_handle;
import :virtual_store;
```

[↑ Back to docs](diskann_partition_and_pq_cppm_docs.md)

### `logger`

```
import :vector_distance;
import :logger;
import :simd_functions;
```

[↑ Back to docs](diskann_partition_and_pq_cppm_docs.md)

### `look`

```

// look up distances in PQ table
export void PqDistLookup(const u8 *pq_ids, const size_t n_pts, const size_t pq_nchunks, const f32 *pq_dists, f32 *di...
```

[↑ Back to docs](diskann_partition_and_pq_cppm_docs.md)

### `loop`

```

    // run lloyd's algorithm inner loop
    f32 old_residual;
```

[↑ Back to docs](diskann_partition_and_pq_cppm_docs.md)

### `low_val`

```

    size_t low_val = (size_t)std::floor((double)dim / (double)num_pq_chunks); // size of small chunk
    size_t high_val = (size_t)std::ceil((double)...
```

[↑ Back to docs](diskann_partition_and_pq_cppm_docs.md)


## M

### `major`

```
    std::unique_ptr<f32[]> centroid_;
    std::unique_ptr<f32[]> tables_tr_; // col-major transposed tables
    std::unique_ptr<f32[]> rotmat_tr_;
```

[↑ Back to docs](diskann_partition_and_pq_cppm_docs.md)

### `make_shared`

```
    slice_size = sampled_vectors.size();
    sampled_data = std::make_shared<VectorDataType[]>(slice_size * ndims);
    sampled_ids = std::make_shared...
```

[↑ Back to docs](diskann_partition_and_pq_cppm_docs.md)

### `make_unique`

```
    std::vector<size_t> sampled_ids_vec;
    std::shared_ptr<VectorDataType[]> cur_vector_T = std::make_unique<VectorDataType[]>(ndims);
    p_val = p...
```

[↑ Back to docs](diskann_partition_and_pq_cppm_docs.md)

### `make_zero_mean`

```
                      u32 max_k_means_reps,
                      bool make_zero_mean,
                      std::shared_ptr<f32[]> &full_pivot_data,
```

[↑ Back to docs](diskann_partition_and_pq_cppm_docs.md)

### `max`

```

f32 RunLloyds(f32 *data, u32 num_points, u32 dim, f32 *centers, const u32 num_centers, const u32 max_reps, u32 *closest_center);

```

[↑ Back to docs](diskann_partition_and_pq_cppm_docs.md)

### `max_k_means_reps`

```
                      u32 num_pq_chunks,
                      u32 max_k_means_reps,
                      bool make_zero_mean,
```

[↑ Back to docs](diskann_partition_and_pq_cppm_docs.md)

### `max_num_high`

```
    size_t high_val = (size_t)std::ceil((double)dim / (double)num_pq_chunks); // size of big chunk
    size_t max_num_high = dim - (low_val * num_pq_c...
```

[↑ Back to docs](diskann_partition_and_pq_cppm_docs.md)

### `max_reps`

```

f32 RunLloyds(f32 *data, u32 num_points, u32 dim, f32 *centers, const u32 num_centers, const u32 max_reps, u32 *closest_center);

```

[↑ Back to docs](diskann_partition_and_pq_cppm_docs.md)

### `maximum`

```
void KmeansppSelectingPivots(f32 *data, u32 num_points, u32 dim, f32 *pivot_data, u32 num_centers) {
    assert(num_points < 1 << 23); // maximum is 8...
```

[↑ Back to docs](diskann_partition_and_pq_cppm_docs.md)

### `may`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](diskann_partition_and_pq_cppm_docs.md)

### `mean`

```

void KmeansppSelectingPivots(f32 *data, u32 num_points, u32 dim, f32 *pivot_data, u32 num_centers);

```

[↑ Back to docs](diskann_partition_and_pq_cppm_docs.md)

### `means`

```

void KmeansppSelectingPivots(f32 *data, u32 num_points, u32 dim, f32 *pivot_data, u32 num_centers);

```

[↑ Back to docs](diskann_partition_and_pq_cppm_docs.md)

### `memcpy`

```
    std::unique_ptr<VectorDataType[]> train_data = std::make_unique<VectorDataType[]>(num_train * dim);
    memcpy(train_data.get(), origin_train_data...
```

[↑ Back to docs](diskann_partition_and_pq_cppm_docs.md)

### `memset`

```
    std::unique_ptr<u32[]> block_compressed_base = std::make_unique<u32[]>(block_size * num_pq_chunks);
    memset(block_compressed_base.get(), 0, siz...
```

[↑ Back to docs](diskann_partition_and_pq_cppm_docs.md)

### `message`

```
        if (!status.ok()) {
            UnrecoverableError(status.message());
        }
```

[↑ Back to docs](diskann_partition_and_pq_cppm_docs.md)

### `meta`

```

    // Write meta_data(first sector) followed by [file_size, full_pivot_data, centroid, chunk_offsets]
    std::unique_ptr<size_t[]> meta_sector = st...
```

[↑ Back to docs](diskann_partition_and_pq_cppm_docs.md)

### `meta_data`

```

    // Write meta_data(first sector) followed by [file_size, full_pivot_data, centroid, chunk_offsets]
    std::unique_ptr<size_t[]> meta_sector = st...
```

[↑ Back to docs](diskann_partition_and_pq_cppm_docs.md)

### `meta_sector`

```
    // Write meta_data(first sector) followed by [file_size, full_pivot_data, centroid, chunk_offsets]
    std::unique_ptr<size_t[]> meta_sector = std...
```

[↑ Back to docs](diskann_partition_and_pq_cppm_docs.md)

### `min`

```
#if defined(__GNUC__) && (defined(__x86_64__) || defined(__i386__))
#include <xmmintrin.h>
#elif defined(__GNUC__) && defined(__aarch64__)
```

[↑ Back to docs](diskann_partition_and_pq_cppm_docs.md)

### `module`

```

module;

```

[↑ Back to docs](diskann_partition_and_pq_cppm_docs.md)

### `mt19937`

```
    u32 x = rd();
    std::mt19937 generator(x);
    std::uniform_real_distribution<f32> distribution(0, 1);
```

[↑ Back to docs](diskann_partition_and_pq_cppm_docs.md)


## N

### `n_chunks`

```
    u64 ndims_;
    u64 n_chunks_;
    bool use_rotation_ = false;
```

[↑ Back to docs](diskann_partition_and_pq_cppm_docs.md)

### `n_chunks_`

```
    u64 ndims_;
    u64 n_chunks_;
    bool use_rotation_ = false;
```

[↑ Back to docs](diskann_partition_and_pq_cppm_docs.md)

### `n_ids`

```

export void AggregateCoords(const size_t *ids, const size_t n_ids, const u8 *all_coords, const u64 ndims, u8 *out) {
    for (size_t i = 0; i < n_ids...
```

[↑ Back to docs](diskann_partition_and_pq_cppm_docs.md)

### `n_pts`

```
// look up distances in PQ table
export void PqDistLookup(const u8 *pq_ids, const size_t n_pts, const size_t pq_nchunks, const f32 *pq_dists, f32 *dis...
```

[↑ Back to docs](diskann_partition_and_pq_cppm_docs.md)

### `namespace`

```

namespace infinity {

```

[↑ Back to docs](diskann_partition_and_pq_cppm_docs.md)

### `nchunks`

```
        size_t CHUNK_SIZE = 2 * 8192;
        size_t nchunks = num_points / CHUNK_SIZE + (num_points % CHUNK_SIZE == 0 ? 0 : 1);
        std::vector<f...
```

[↑ Back to docs](diskann_partition_and_pq_cppm_docs.md)

### `ndims`

```
                    u32 &slice_size,
                    u32 &ndims,
                    size_t &npts,
```

[↑ Back to docs](diskann_partition_and_pq_cppm_docs.md)

### `ndims_`

```
    std::unique_ptr<f32[]> tables_;
    u64 ndims_;
    u64 n_chunks_;
```

[↑ Back to docs](diskann_partition_and_pq_cppm_docs.md)

### `new`

```

        // update dist from new pivot
        for (u32 i = 0; i < num_points; i++) {
```

[↑ Back to docs](diskann_partition_and_pq_cppm_docs.md)

### `not`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](diskann_partition_and_pq_cppm_docs.md)

### `npts`

```
template <typename InType, typename OutType>
void ConvertTypes(const InType *srcmat, OutType *destmat, size_t npts, size_t dim);

```

[↑ Back to docs](diskann_partition_and_pq_cppm_docs.md)

### `nullptr`

```
f32 LloydsIter(f32 *data, size_t num_points, size_t dim, f32 *centers, size_t num_centers, std::vector<size_t> *closest_docs, u32 *&closest_center) {
...
```

[↑ Back to docs](diskann_partition_and_pq_cppm_docs.md)

### `num_blocks`

```

    size_t num_blocks = num_points / block_size + (num_points % block_size == 0 ? 0 : 1);
    // process block by block
```

[↑ Back to docs](diskann_partition_and_pq_cppm_docs.md)

### `num_centers`

```

void KmeansppSelectingPivots(f32 *data, u32 num_points, u32 dim, f32 *pivot_data, u32 num_centers);

```

[↑ Back to docs](diskann_partition_and_pq_cppm_docs.md)

### `num_centers_`

```
    bool use_rotation_ = false;
    u64 num_centers_;
    std::unique_ptr<u32[]> chunk_offsets_;
```

[↑ Back to docs](diskann_partition_and_pq_cppm_docs.md)

### `num_chunks`

```
    ~FixedChunkPQTable() = default;
    void LoadPqCentroidBin(const std::string &pq_table_file, size_t num_chunks) {
        // read meta data
```

[↑ Back to docs](diskann_partition_and_pq_cppm_docs.md)

### `num_picked`

```
    u32 init_id = int_dist(generator);
    u32 num_picked = 1;

```

[↑ Back to docs](diskann_partition_and_pq_cppm_docs.md)

### `num_points`

```

void KmeansppSelectingPivots(f32 *data, u32 num_points, u32 dim, f32 *pivot_data, u32 num_centers);

```

[↑ Back to docs](diskann_partition_and_pq_cppm_docs.md)

### `num_pq_chunks`

```
                      u32 num_centers,
                      u32 num_pq_chunks,
                      u32 max_k_means_reps,
```

[↑ Back to docs](diskann_partition_and_pq_cppm_docs.md)

### `num_train`

```
                      std::shared_ptr<VectorDataType[]> &origin_train_data,
                      u32 num_train,
                      u32 dim,
```

[↑ Back to docs](diskann_partition_and_pq_cppm_docs.md)

### `number`

```
    size_t high_val = (size_t)std::ceil((double)dim / (double)num_pq_chunks); // size of big chunk
    size_t max_num_high = dim - (low_val * num_pq_c...
```

[↑ Back to docs](diskann_partition_and_pq_cppm_docs.md)

### `numeric_limits`

```
f32 RunLloyds(f32 *data, u32 num_points, u32 dim, f32 *centers, const u32 num_centers, const u32 max_reps, u32 *closest_center) {
    f32 residual = s...
```

[↑ Back to docs](diskann_partition_and_pq_cppm_docs.md)


## O

### `Open`

```
        std::unique_ptr<size_t[]> file_offset_data = std::make_unique<size_t[]>(4); // offset of pq_table_file
        auto [pq_table_handle, status] ...
```

[↑ Back to docs](diskann_partition_and_pq_cppm_docs.md)

### `OutType`

```

template <typename InType, typename OutType>
void ConvertTypes(const InType *srcmat, OutType *destmat, size_t npts, size_t dim);
```

[↑ Back to docs](diskann_partition_and_pq_cppm_docs.md)

### `obtain`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](diskann_partition_and_pq_cppm_docs.md)

### `offset`

```
                      std::vector<u32> &rearrangement,
                      std::vector<u32> &chunk_offsets) {
    centroid = std::make_shared<f32[]>...
```

[↑ Back to docs](diskann_partition_and_pq_cppm_docs.md)

### `offsets`

```
                      std::vector<u32> &rearrangement,
                      std::vector<u32> &chunk_offsets) {
    centroid = std::make_shared<f32[]>...
```

[↑ Back to docs](diskann_partition_and_pq_cppm_docs.md)

### `old_residual`

```
    // run lloyd's algorithm inner loop
    f32 old_residual;
    std::unique_ptr<std::vector<size_t>[]> closest_docs = std::make_unique<std::vector<s...
```

[↑ Back to docs](diskann_partition_and_pq_cppm_docs.md)

### `one`

```

// Run one iteration of Lloyd's algorithm, return the residual
f32 LloydsIter(f32 *data, size_t num_points, size_t dim, f32 *centers, size_t num_cent...
```

[↑ Back to docs](diskann_partition_and_pq_cppm_docs.md)

### `order`

```
    std::vector<std::vector<u32>> bin_to_dims(num_pq_chunks);                 // which dimensions are in which chunk
    std::unordered_map<u32, u32> ...
```

[↑ Back to docs](diskann_partition_and_pq_cppm_docs.md)

### `org`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](diskann_partition_and_pq_cppm_docs.md)

### `origin_train_data`

```
void GeneratePqPivots(LocalFileHandle &pq_pivot_file_handle,
                      std::shared_ptr<VectorDataType[]> &origin_train_data,
             ...
```

[↑ Back to docs](diskann_partition_and_pq_cppm_docs.md)

### `out`

```
    // inflate compressed data to full vector
    void InflateVector(u32 *base_vec, f32 *out_vec) {
        for (size_t chunk = 0; chunk < n_chunks_; ...
```

[↑ Back to docs](diskann_partition_and_pq_cppm_docs.md)

### `out_vec`

```
    // inflate compressed data to full vector
    void InflateVector(u32 *base_vec, f32 *out_vec) {
        for (size_t chunk = 0; chunk < n_chunks_; ...
```

[↑ Back to docs](diskann_partition_and_pq_cppm_docs.md)


## P

### `PopulateChunkDistances`

```
    // calculate each centers's chunks in table distances to the query vector, assumes pre-processed query
    void PopulateChunkDistances(const f32 *...
```

[↑ Back to docs](diskann_partition_and_pq_cppm_docs.md)

### `PopulateChunkInnerProdects`

```
    // IP distance no mean zero, i.e., centroid array is all zeros
    void PopulateChunkInnerProdects(const f32 *query_vec, f32 *dist_vec) {
        ...
```

[↑ Back to docs](diskann_partition_and_pq_cppm_docs.md)

### `PqDistLookup`

```
// look up distances in PQ table
export void PqDistLookup(const u8 *pq_ids, const size_t n_pts, const size_t pq_nchunks, const f32 *pq_dists, f32 *dis...
```

[↑ Back to docs](diskann_partition_and_pq_cppm_docs.md)

### `PreprocessQuery`

```

    void PreprocessQuery(f32 *query_vec) {
        // mean centering
```

[↑ Back to docs](diskann_partition_and_pq_cppm_docs.md)

### `Processing`

```
                              std::vector<u32> &chunk_offsets) {
    const size_t BLOCK_SIZE = 5000000; // Chunking Processing Block Size
    size_t b...
```

[↑ Back to docs](diskann_partition_and_pq_cppm_docs.md)

### `p_val`

```
void GenRandomSlice(LocalFileHandle &data_file,
                    f64 p_val,
                    std::shared_ptr<VectorDataType[]> &sampled_data,
```

[↑ Back to docs](diskann_partition_and_pq_cppm_docs.md)

### `permissions`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](diskann_partition_and_pq_cppm_docs.md)

### `pick`

```
    assert(num_points < 1 << 23); // maximum is 8388608
    std::vector<u32> picked;
    std::random_device rd;
```

[↑ Back to docs](diskann_partition_and_pq_cppm_docs.md)

### `picked`

```
    assert(num_points < 1 << 23); // maximum is 8388608
    std::vector<u32> picked;
    std::random_device rd;
```

[↑ Back to docs](diskann_partition_and_pq_cppm_docs.md)

### `pivot`

```

void KmeansppSelectingPivots(f32 *data, u32 num_points, u32 dim, f32 *pivot_data, u32 num_centers);

```

[↑ Back to docs](diskann_partition_and_pq_cppm_docs.md)

### `pivot_data`

```

void KmeansppSelectingPivots(f32 *data, u32 num_points, u32 dim, f32 *pivot_data, u32 num_centers);

```

[↑ Back to docs](diskann_partition_and_pq_cppm_docs.md)

### `pivots`

```

// Generate PQ pivots from train_data
// train_data in float32, and return full_pivot_data in float32
```

[↑ Back to docs](diskann_partition_and_pq_cppm_docs.md)

### `pq_centerid`

```
        for (size_t idx = 0; idx < n_pts; idx++) {
            u8 pq_centerid = pq_ids[idx * pq_nchunks + chunk];
            dists_out[idx] += chunk_...
```

[↑ Back to docs](diskann_partition_and_pq_cppm_docs.md)

### `pq_dists`

```
// look up distances in PQ table
export void PqDistLookup(const u8 *pq_ids, const size_t n_pts, const size_t pq_nchunks, const f32 *pq_dists, f32 *dis...
```

[↑ Back to docs](diskann_partition_and_pq_cppm_docs.md)

### `pq_ids`

```
// look up distances in PQ table
export void PqDistLookup(const u8 *pq_ids, const size_t n_pts, const size_t pq_nchunks, const f32 *pq_dists, f32 *dis...
```

[↑ Back to docs](diskann_partition_and_pq_cppm_docs.md)

### `pq_nchunks`

```
// look up distances in PQ table
export void PqDistLookup(const u8 *pq_ids, const size_t n_pts, const size_t pq_nchunks, const f32 *pq_dists, f32 *dis...
```

[↑ Back to docs](diskann_partition_and_pq_cppm_docs.md)

### `pq_pivot_file_handle`

```
export template <typename VectorDataType>
void GeneratePqPivots(LocalFileHandle &pq_pivot_file_handle,
                      std::shared_ptr<VectorDat...
```

[↑ Back to docs](diskann_partition_and_pq_cppm_docs.md)

### `pq_table_file`

```
    ~FixedChunkPQTable() = default;
    void LoadPqCentroidBin(const std::string &pq_table_file, size_t num_chunks) {
        // read meta data
```

[↑ Back to docs](diskann_partition_and_pq_cppm_docs.md)

### `pq_table_handle`

```
        std::unique_ptr<size_t[]> file_offset_data = std::make_unique<size_t[]>(4); // offset of pq_table_file
        auto [pq_table_handle, status] ...
```

[↑ Back to docs](diskann_partition_and_pq_cppm_docs.md)

### `pre`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](diskann_partition_and_pq_cppm_docs.md)

### `prefix_sum`

```

        f64 prefix_sum = 0;
        for (u32 i = 0; i < num_points; i++) {
```

[↑ Back to docs](diskann_partition_and_pq_cppm_docs.md)

### `private`

```
export class FixedChunkPQTable {
private:
    std::unique_ptr<f32[]> tables_;
```

[↑ Back to docs](diskann_partition_and_pq_cppm_docs.md)

### `process`

```
    size_t num_blocks = num_points / block_size + (num_points % block_size == 0 ? 0 : 1);
    // process block by block
    for (size_t block = 0; blo...
```

[↑ Back to docs](diskann_partition_and_pq_cppm_docs.md)

### `processed`

```

    // calculate each centers's chunks in table distances to the query vector, assumes pre-processed query
    void PopulateChunkDistances(const f32 ...
```

[↑ Back to docs](diskann_partition_and_pq_cppm_docs.md)

### `prod`

```
                for (size_t idx = 0; idx < num_centers_; idx++) {
                    f64 prod = centers_dim_vec[idx] * query_vec[j];
                ...
```

[↑ Back to docs](diskann_partition_and_pq_cppm_docs.md)

### `public`

```

public:
    FixedChunkPQTable(u64 ndims, u64 n_chunks) : ndims_(ndims), n_chunks_(n_chunks) {}
```

[↑ Back to docs](diskann_partition_and_pq_cppm_docs.md)

### `push_back`

```
            for (u32 d = 0; d < ndims; d++) {
                cur_vector_float.push_back(cur_vector_T[d]);
            }
```

[↑ Back to docs](diskann_partition_and_pq_cppm_docs.md)


## Q

### `query`

```

    void PreprocessQuery(f32 *query_vec) {
        // mean centering
```

[↑ Back to docs](diskann_partition_and_pq_cppm_docs.md)

### `query_vec`

```

    void PreprocessQuery(f32 *query_vec) {
        // mean centering
```

[↑ Back to docs](diskann_partition_and_pq_cppm_docs.md)


## R

### `Read`

```
    for (u32 i = 0; i < npts; i++) {
        data_file.Read(cur_vector_T.get(), ndims * sizeof(VectorDataType));
        f32 rnd_val = distribution(ge...
```

[↑ Back to docs](diskann_partition_and_pq_cppm_docs.md)

### `Run`

```

f32 RunLloyds(f32 *data, u32 num_points, u32 dim, f32 *centers, const u32 num_centers, const u32 max_reps, u32 *closest_center);

```

[↑ Back to docs](diskann_partition_and_pq_cppm_docs.md)

### `RunLloyds`

```

f32 RunLloyds(f32 *data, u32 num_points, u32 dim, f32 *centers, const u32 num_centers, const u32 max_reps, u32 *closest_center);

```

[↑ Back to docs](diskann_partition_and_pq_cppm_docs.md)

### `random`

```
#include <cstring>
#include <random>

```

[↑ Back to docs](diskann_partition_and_pq_cppm_docs.md)

### `random_device`

```

    std::random_device rd;
    u32 x = rd();
```

[↑ Back to docs](diskann_partition_and_pq_cppm_docs.md)

### `randomly`

```

    picked.push_back(init_id); // pick the first pivot randomly
    std::memcpy(pivot_data, data + init_id * dim, dim * sizeof(f32));
```

[↑ Back to docs](diskann_partition_and_pq_cppm_docs.md)

### `read`

```
    void LoadPqCentroidBin(const std::string &pq_table_file, size_t num_chunks) {
        // read meta data
        std::unique_ptr<size_t[]> file_off...
```

[↑ Back to docs](diskann_partition_and_pq_cppm_docs.md)

### `rearrange`

```
                      std::shared_ptr<f32[]> &centroid,
                      std::vector<u32> &rearrangement,
                      std::vector<u32> ...
```

[↑ Back to docs](diskann_partition_and_pq_cppm_docs.md)

### `rearrangement`

```
                      std::shared_ptr<f32[]> &centroid,
                      std::vector<u32> &rearrangement,
                      std::vector<u32> ...
```

[↑ Back to docs](diskann_partition_and_pq_cppm_docs.md)

### `required`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](diskann_partition_and_pq_cppm_docs.md)

### `res`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](diskann_partition_and_pq_cppm_docs.md)

### `reserved`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](diskann_partition_and_pq_cppm_docs.md)

### `reset`

```

        pq_table_handle.reset();

```

[↑ Back to docs](diskann_partition_and_pq_cppm_docs.md)

### `residual`

```
f32 RunLloyds(f32 *data, u32 num_points, u32 dim, f32 *centers, const u32 num_centers, const u32 max_reps, u32 *closest_center) {
    f32 residual = s...
```

[↑ Back to docs](diskann_partition_and_pq_cppm_docs.md)

### `residuals`

```
        size_t nchunks = num_points / CHUNK_SIZE + (num_points % CHUNK_SIZE == 0 ? 0 : 1);
        std::vector<f32> residuals(nchunks * BUF_PAD, 0.0);...
```

[↑ Back to docs](diskann_partition_and_pq_cppm_docs.md)

### `return`

```
// Generate PQ pivots from train_data
// train_data in float32, and return full_pivot_data in float32
export template <typename VectorDataType>
```

[↑ Back to docs](diskann_partition_and_pq_cppm_docs.md)

### `rights`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](diskann_partition_and_pq_cppm_docs.md)

### `rnd_val`

```
        data_file.Read(cur_vector_T.get(), ndims * sizeof(VectorDataType));
        f32 rnd_val = distribution(generator);
        if (rnd_val < p_val...
```

[↑ Back to docs](diskann_partition_and_pq_cppm_docs.md)

### `rotate`

```

        // if use rotation, rotate query vector
        if (use_rotation_) {
```

[↑ Back to docs](diskann_partition_and_pq_cppm_docs.md)

### `rotation`

```
    u64 n_chunks_;
    bool use_rotation_ = false;
    u64 num_centers_;
```

[↑ Back to docs](diskann_partition_and_pq_cppm_docs.md)

### `rotmat_tr_`

```
    std::unique_ptr<f32[]> tables_tr_; // col-major transposed tables
    std::unique_ptr<f32[]> rotmat_tr_;

```

[↑ Back to docs](diskann_partition_and_pq_cppm_docs.md)

### `rows`

```
        // read table data
        u64 num_centers = (file_offset_data[1] - file_offset_data[0]) / (ndims_ * sizeof(f32)); // rows of table
        th...
```

[↑ Back to docs](diskann_partition_and_pq_cppm_docs.md)

### `run`

```
        KmeansppSelectingPivots(cur_data.get(), num_train, cur_chunk_size, cur_pivot_data.get(), num_centers);
        // run lloyd's algorithm when u...
```

[↑ Back to docs](diskann_partition_and_pq_cppm_docs.md)


## S

### `See`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](diskann_partition_and_pq_cppm_docs.md)

### `Seek`

```
        this->num_centers_ = num_centers;
        pq_table_handle->Seek(file_offset_data[0]);
        this->tables_ = std::make_unique<f32[]>(num_cent...
```

[↑ Back to docs](diskann_partition_and_pq_cppm_docs.md)

### `Select`

```

void KmeansppSelectingPivots(f32 *data, u32 num_points, u32 dim, f32 *pivot_data, u32 num_centers);

```

[↑ Back to docs](diskann_partition_and_pq_cppm_docs.md)

### `Size`

```
                              std::vector<u32> &chunk_offsets) {
    const size_t BLOCK_SIZE = 5000000; // Chunking Processing Block Size
    size_t b...
```

[↑ Back to docs](diskann_partition_and_pq_cppm_docs.md)

### `sampled_data`

```
                    f64 p_val,
                    std::shared_ptr<VectorDataType[]> &sampled_data,
                    u32 &slice_size,
```

[↑ Back to docs](diskann_partition_and_pq_cppm_docs.md)

### `sampled_ids`

```
                    size_t &npts,
                    std::shared_ptr<size_t[]> &sampled_ids) {
    std::vector<std::vector<f32>> sampled_vectors;
```

[↑ Back to docs](diskann_partition_and_pq_cppm_docs.md)

### `sampled_ids_vec`

```
    std::vector<std::vector<f32>> sampled_vectors;
    std::vector<size_t> sampled_ids_vec;
    std::shared_ptr<VectorDataType[]> cur_vector_T = std::...
```

[↑ Back to docs](diskann_partition_and_pq_cppm_docs.md)

### `sampled_vectors`

```
                    std::shared_ptr<size_t[]> &sampled_ids) {
    std::vector<std::vector<f32>> sampled_vectors;
    std::vector<size_t> sampled_ids_v...
```

[↑ Back to docs](diskann_partition_and_pq_cppm_docs.md)

### `searching`

```

// used for store PQ table while searching
export class FixedChunkPQTable {
```

[↑ Back to docs](diskann_partition_and_pq_cppm_docs.md)

### `sector`

```

    // Write meta_data(first sector) followed by [file_size, full_pivot_data, centroid, chunk_offsets]
    std::unique_ptr<size_t[]> meta_sector = st...
```

[↑ Back to docs](diskann_partition_and_pq_cppm_docs.md)

### `select`

```

        // kmeans++ to select start pivots
        KmeansppSelectingPivots(cur_data.get(), num_train, cur_chunk_size, cur_pivot_data.get(), num_cente...
```

[↑ Back to docs](diskann_partition_and_pq_cppm_docs.md)

### `shared_ptr`

```
                    f64 p_val,
                    std::shared_ptr<VectorDataType[]> &sampled_data,
                    u32 &slice_size,
```

[↑ Back to docs](diskann_partition_and_pq_cppm_docs.md)

### `simd_functions`

```
import :logger;
import :simd_functions;
import :diskann_dist_func;
```

[↑ Back to docs](diskann_partition_and_pq_cppm_docs.md)

### `simde`

```
#elif defined(__GNUC__) && defined(__aarch64__)
#include <simde/x86/sse.h>
#endif
```

[↑ Back to docs](diskann_partition_and_pq_cppm_docs.md)

### `size`

```

f32 LloydsIter(f32 *data, size_t num_points, size_t dim, f32 *centers, size_t num_centers, std::vector<size_t> *closest_docs, u32 *&closest_center);

```

[↑ Back to docs](diskann_partition_and_pq_cppm_docs.md)

### `size_t`

```

f32 LloydsIter(f32 *data, size_t num_points, size_t dim, f32 *centers, size_t num_centers, std::vector<size_t> *closest_docs, u32 *&closest_center);

```

[↑ Back to docs](diskann_partition_and_pq_cppm_docs.md)

### `sizeof`

```
    for (u32 i = 0; i < npts; i++) {
        data_file.Read(cur_vector_T.get(), ndims * sizeof(VectorDataType));
        f32 rnd_val = distribution(ge...
```

[↑ Back to docs](diskann_partition_and_pq_cppm_docs.md)

### `slice`

```

// Generate random slice from existing data file
export template <typename VectorDataType>
```

[↑ Back to docs](diskann_partition_and_pq_cppm_docs.md)

### `slice_size`

```
                    std::shared_ptr<VectorDataType[]> &sampled_data,
                    u32 &slice_size,
                    u32 &ndims,
```

[↑ Back to docs](diskann_partition_and_pq_cppm_docs.md)

### `small`

```

    size_t low_val = (size_t)std::floor((double)dim / (double)num_pq_chunks); // size of small chunk
    size_t high_val = (size_t)std::ceil((double)...
```

[↑ Back to docs](diskann_partition_and_pq_cppm_docs.md)

### `software`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](diskann_partition_and_pq_cppm_docs.md)

### `specific`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](diskann_partition_and_pq_cppm_docs.md)

### `srcmat`

```
template <typename InType, typename OutType>
void ConvertTypes(const InType *srcmat, OutType *destmat, size_t npts, size_t dim);

```

[↑ Back to docs](diskann_partition_and_pq_cppm_docs.md)

### `sse`

```

#include <cassert>
#include <cstring>
```

[↑ Back to docs](diskann_partition_and_pq_cppm_docs.md)

### `start`

```
    for (u32 cur_chunk = 0; cur_chunk < max_num_high; cur_chunk++) {
        u32 start_d = high_val * cur_chunk;
        for (u32 d = start_d; d < sta...
```

[↑ Back to docs](diskann_partition_and_pq_cppm_docs.md)

### `start_d`

```
    for (u32 cur_chunk = 0; cur_chunk < max_num_high; cur_chunk++) {
        u32 start_d = high_val * cur_chunk;
        for (u32 d = start_d; d < sta...
```

[↑ Back to docs](diskann_partition_and_pq_cppm_docs.md)

### `start_id`

```
    for (size_t block = 0; block < num_blocks; block++) {
        size_t start_id = block * block_size;
        size_t end_id = (std::min)((block + 1)...
```

[↑ Back to docs](diskann_partition_and_pq_cppm_docs.md)

### `starting`

```
    // rearrangement: the dimensions in the order of chunks
    // chunk_offsets: the starting index of each chunk in rearrangement
    chunk_offsets....
```

[↑ Back to docs](diskann_partition_and_pq_cppm_docs.md)

### `status`

```
        std::unique_ptr<size_t[]> file_offset_data = std::make_unique<size_t[]>(4); // offset of pq_table_file
        auto [pq_table_handle, status] ...
```

[↑ Back to docs](diskann_partition_and_pq_cppm_docs.md)

### `std`

```

// import std;
// import std.compat;
```

[↑ Back to docs](diskann_partition_and_pq_cppm_docs.md)

### `store`

```
import :local_file_handle;
import :virtual_store;

```

[↑ Back to docs](diskann_partition_and_pq_cppm_docs.md)

### `string`

```
#include <cassert>
#include <cstring>
#include <random>
```

[↑ Back to docs](diskann_partition_and_pq_cppm_docs.md)

### `sum`

```
        f32 *center = centers + (size_t)c * (size_t)dim;
        std::unique_ptr<f64[]> cluster_sum = std::make_unique<f64[]>(dim);
        for (size_...
```

[↑ Back to docs](diskann_partition_and_pq_cppm_docs.md)

### `sum_flag`

```
    u32 tmp_pivot;
    bool sum_flag = false;

```

[↑ Back to docs](diskann_partition_and_pq_cppm_docs.md)


## T

### `table`

```

// used for store PQ table while searching
export class FixedChunkPQTable {
```

[↑ Back to docs](diskann_partition_and_pq_cppm_docs.md)

### `tables`

```
private:
    std::unique_ptr<f32[]> tables_;
    u64 ndims_;
```

[↑ Back to docs](diskann_partition_and_pq_cppm_docs.md)

### `tables_`

```
private:
    std::unique_ptr<f32[]> tables_;
    u64 ndims_;
```

[↑ Back to docs](diskann_partition_and_pq_cppm_docs.md)

### `tables_tr_`

```
    std::unique_ptr<f32[]> centroid_;
    std::unique_ptr<f32[]> tables_tr_; // col-major transposed tables
    std::unique_ptr<f32[]> rotmat_tr_;
```

[↑ Back to docs](diskann_partition_and_pq_cppm_docs.md)

### `takes`

```

    // base_vec is compressed data (n_chunks_ * u32 takes closest center id of each chunk)
    f32 L2Distance(const f32 *query_vec, u32 *base_vec) {
```

[↑ Back to docs](diskann_partition_and_pq_cppm_docs.md)

### `template`

```

template <typename InType, typename OutType>
void ConvertTypes(const InType *srcmat, OutType *destmat, size_t npts, size_t dim);
```

[↑ Back to docs](diskann_partition_and_pq_cppm_docs.md)

### `the`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](diskann_partition_and_pq_cppm_docs.md)

### `third_party`

```
// import std.compat;
import third_party;

```

[↑ Back to docs](diskann_partition_and_pq_cppm_docs.md)

### `this`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](diskann_partition_and_pq_cppm_docs.md)

### `tmp`

```
    std::unique_ptr<f32[]> block_data_float = std::make_unique<f32[]>(block_size * dim);
    std::unique_ptr<f32[]> block_data_tmp = std::make_unique<...
```

[↑ Back to docs](diskann_partition_and_pq_cppm_docs.md)

### `tmp_pivot`

```
    f64 dart_val;
    u32 tmp_pivot;
    bool sum_flag = false;
```

[↑ Back to docs](diskann_partition_and_pq_cppm_docs.md)

### `train_data`

```

// Generate PQ pivots from train_data
// train_data in float32, and return full_pivot_data in float32
```

[↑ Back to docs](diskann_partition_and_pq_cppm_docs.md)

### `transpose`

```
    std::unique_ptr<f32[]> centroid_;
    std::unique_ptr<f32[]> tables_tr_; // col-major transposed tables
    std::unique_ptr<f32[]> rotmat_tr_;
```

[↑ Back to docs](diskann_partition_and_pq_cppm_docs.md)

### `transposed`

```
    std::unique_ptr<f32[]> centroid_;
    std::unique_ptr<f32[]> tables_tr_; // col-major transposed tables
    std::unique_ptr<f32[]> rotmat_tr_;
```

[↑ Back to docs](diskann_partition_and_pq_cppm_docs.md)

### `true`

```
    assert(closest_docs != nullptr);
    bool compute_residual = true;

```

[↑ Back to docs](diskann_partition_and_pq_cppm_docs.md)

### `typename`

```

template <typename InType, typename OutType>
void ConvertTypes(const InType *srcmat, OutType *destmat, size_t npts, size_t dim);
```

[↑ Back to docs](diskann_partition_and_pq_cppm_docs.md)


## U

### `Unless`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](diskann_partition_and_pq_cppm_docs.md)

### `UnrecoverableError`

```
        if (!status.ok()) {
            UnrecoverableError(status.message());
        }
```

[↑ Back to docs](diskann_partition_and_pq_cppm_docs.md)

### `u32`

```

void KmeansppSelectingPivots(f32 *data, u32 num_points, u32 dim, f32 *pivot_data, u32 num_centers);

```

[↑ Back to docs](diskann_partition_and_pq_cppm_docs.md)

### `u64`

```

        for (u64 j = 0; j < num_centers; j++) {
            std::memcpy(full_pivot_data.get() + j * dim + chunk_offsets[i], cur_pivot_data.get() + j ...
```

[↑ Back to docs](diskann_partition_and_pq_cppm_docs.md)

### `u8`

```

export void AggregateCoords(const size_t *ids, const size_t n_ids, const u8 *all_coords, const u64 ndims, u8 *out) {
    for (size_t i = 0; i < n_ids...
```

[↑ Back to docs](diskann_partition_and_pq_cppm_docs.md)

### `uint64_t`

```

    for (uint64_t d = 0; d < dim; d++) {
        centroid[d] = 0;
```

[↑ Back to docs](diskann_partition_and_pq_cppm_docs.md)

### `under`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](diskann_partition_and_pq_cppm_docs.md)

### `uniform_int_distribution`

```
    std::uniform_real_distribution<> distribution(0, 1);
    std::uniform_int_distribution<u32> int_dist(0, num_points - 1);
    u32 init_id = int_dis...
```

[↑ Back to docs](diskann_partition_and_pq_cppm_docs.md)

### `uniform_real_distribution`

```
    std::mt19937 generator(x);
    std::uniform_real_distribution<f32> distribution(0, 1);

```

[↑ Back to docs](diskann_partition_and_pq_cppm_docs.md)

### `unique_ptr`

```
    centroid = std::make_shared<f32[]>(dim);
    std::unique_ptr<VectorDataType[]> train_data = std::make_unique<VectorDataType[]>(num_train * dim);
 ...
```

[↑ Back to docs](diskann_partition_and_pq_cppm_docs.md)

### `unordered_map`

```
    std::vector<std::vector<u32>> bin_to_dims(num_pq_chunks);                 // which dimensions are in which chunk
    std::unordered_map<u32, u32> ...
```

[↑ Back to docs](diskann_partition_and_pq_cppm_docs.md)

### `unsigned`

```
        if (b > 0)
            chunk_offsets.push_back(chunk_offsets[b - 1] + (unsigned)bin_to_dims[b - 1].size());
    }
```

[↑ Back to docs](diskann_partition_and_pq_cppm_docs.md)

### `update`

```

        // update dist from new pivot
        for (u32 i = 0; i < num_points; i++) {
```

[↑ Back to docs](diskann_partition_and_pq_cppm_docs.md)

### `use`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](diskann_partition_and_pq_cppm_docs.md)

### `use_rotation_`

```
    u64 n_chunks_;
    bool use_rotation_ = false;
    u64 num_centers_;
```

[↑ Back to docs](diskann_partition_and_pq_cppm_docs.md)

### `used`

```

// used for store PQ table while searching
export class FixedChunkPQTable {
```

[↑ Back to docs](diskann_partition_and_pq_cppm_docs.md)

### `using`

```
        KmeansppSelectingPivots(cur_data.get(), num_train, cur_chunk_size, cur_pivot_data.get(), num_centers);
        // run lloyd's algorithm when u...
```

[↑ Back to docs](diskann_partition_and_pq_cppm_docs.md)


## V

### `VectorDataType`

```
// Generate random slice from existing data file
export template <typename VectorDataType>
void GenRandomSlice(LocalFileHandle &data_file,
```

[↑ Back to docs](diskann_partition_and_pq_cppm_docs.md)

### `Version`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](diskann_partition_and_pq_cppm_docs.md)

### `VirtualStore`

```
        std::unique_ptr<size_t[]> file_offset_data = std::make_unique<size_t[]>(4); // offset of pq_table_file
        auto [pq_table_handle, status] ...
```

[↑ Back to docs](diskann_partition_and_pq_cppm_docs.md)

### `value`

```
import :diskann_dist_func;
import :default_values;
import :local_file_handle;
```

[↑ Back to docs](diskann_partition_and_pq_cppm_docs.md)

### `vector`

```
import :index_base;
import :vector_distance;
import :logger;
```

[↑ Back to docs](diskann_partition_and_pq_cppm_docs.md)

### `vector_distance`

```
import :index_base;
import :vector_distance;
import :logger;
```

[↑ Back to docs](diskann_partition_and_pq_cppm_docs.md)

### `virtual_store`

```
import :local_file_handle;
import :virtual_store;

```

[↑ Back to docs](diskann_partition_and_pq_cppm_docs.md)

### `void`

```

void KmeansppSelectingPivots(f32 *data, u32 num_points, u32 dim, f32 *pivot_data, u32 num_centers);

```

[↑ Back to docs](diskann_partition_and_pq_cppm_docs.md)


## W

### `WARRANTIES`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](diskann_partition_and_pq_cppm_docs.md)

### `WITHOUT`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](diskann_partition_and_pq_cppm_docs.md)

### `Write`

```

    // Write meta_data(first sector) followed by [file_size, full_pivot_data, centroid, chunk_offsets]
    std::unique_ptr<size_t[]> meta_sector = st...
```

[↑ Back to docs](diskann_partition_and_pq_cppm_docs.md)

### `when`

```
        KmeansppSelectingPivots(cur_data.get(), num_train, cur_chunk_size, cur_pivot_data.get(), num_centers);
        // run lloyd's algorithm when u...
```

[↑ Back to docs](diskann_partition_and_pq_cppm_docs.md)

### `which`

```
    size_t max_num_high = dim - (low_val * num_pq_chunks);                    // number of big chunks
    std::vector<std::vector<u32>> bin_to_dims(nu...
```

[↑ Back to docs](diskann_partition_and_pq_cppm_docs.md)

### `while`

```
    // select left num_centers-1 pivots
    while (num_picked < num_centers) {
        dart_val = distribution(generator);
```

[↑ Back to docs](diskann_partition_and_pq_cppm_docs.md)

### `with`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](diskann_partition_and_pq_cppm_docs.md)

### `write`

```
        }
        // write pq Compressed data file
        pqCompressed_data_file.Append(block_compressed_base.get(), cur_blk_size * num_pq_chunks * s...
```

[↑ Back to docs](diskann_partition_and_pq_cppm_docs.md)

### `writing`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](diskann_partition_and_pq_cppm_docs.md)

### `www`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](diskann_partition_and_pq_cppm_docs.md)


## X

### `x86`

```

#if defined(__GNUC__) && (defined(__x86_64__) || defined(__i386__))
#include <xmmintrin.h>
```

[↑ Back to docs](diskann_partition_and_pq_cppm_docs.md)

### `xmmintrin`

```
#if defined(__GNUC__) && (defined(__x86_64__) || defined(__i386__))
#include <xmmintrin.h>
#elif defined(__GNUC__) && defined(__aarch64__)
```

[↑ Back to docs](diskann_partition_and_pq_cppm_docs.md)


## Y

### `You`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](diskann_partition_and_pq_cppm_docs.md)

### `you`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](diskann_partition_and_pq_cppm_docs.md)


## Z

### `zero`

```
                      u32 max_k_means_reps,
                      bool make_zero_mean,
                      std::shared_ptr<f32[]> &full_pivot_data,
```

[↑ Back to docs](diskann_partition_and_pq_cppm_docs.md)

### `zeros`

```

    // IP distance no mean zero, i.e., centroid array is all zeros
    void PopulateChunkInnerProdects(const f32 *query_vec, f32 *dist_vec) {
```

[↑ Back to docs](diskann_partition_and_pq_cppm_docs.md)


## _

### `_mm_prefetch`

```
export void PqDistLookup(const u8 *pq_ids, const size_t n_pts, const size_t pq_nchunks, const f32 *pq_dists, f32 *dists_out) {
    _mm_prefetch((char ...
```

[↑ Back to docs](diskann_partition_and_pq_cppm_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
