# Keywords Index: diskann_utils.cppm

**Source:** `src/storage/knn_index/knn_diskann/inner/diskann_utils.cppm`
**Total Keywords:** 370

---


## A

### `ANY`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](diskann_utils_cppm_docs.md)

### `AbstractScratch`

```
export template <typename DataType>
class AbstractScratch {
public:
```

[↑ Back to docs](diskann_utils_cppm_docs.md)

### `AlignedFileReader`

```
// reader of disk index, async = false for now
export class AlignedFileReader {
    using This = AlignedFileReader;
```

[↑ Back to docs](diskann_utils_cppm_docs.md)

### `AlignedFree`

```

export inline void AlignedFree(void *ptr) {
    if (ptr == nullptr)
```

[↑ Back to docs](diskann_utils_cppm_docs.md)

### `AlignedQuery`

```

    DataType *AlignedQueryT() { return aligned_query_T_; }
    PQScratch<DataType> *PqScratch() { return pq_scratch_; }
```

[↑ Back to docs](diskann_utils_cppm_docs.md)

### `AlignedQueryT`

```

    DataType *AlignedQueryT() { return aligned_query_T_; }
    PQScratch<DataType> *PqScratch() { return pq_scratch_; }
```

[↑ Back to docs](diskann_utils_cppm_docs.md)

### `AlignedRead`

```
// Read request info, used in pq_flash_index
export struct AlignedRead {
    // all 3 fields must be 512-aligned
```

[↑ Back to docs](diskann_utils_cppm_docs.md)

### `All`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](diskann_utils_cppm_docs.md)

### `AllocAligned`

```

export inline void AllocAligned(void **ptr, size_t size, size_t align) {
    *ptr = nullptr;
```

[↑ Back to docs](diskann_utils_cppm_docs.md)

### `Apache`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](diskann_utils_cppm_docs.md)

### `Async`

```
        if (async) {
            Status status = Status::NotSupport("DiskAnn(): Async read not supported yet");
            RecoverableError(status);
```

[↑ Back to docs](diskann_utils_cppm_docs.md)

### `agreed`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](diskann_utils_cppm_docs.md)

### `align`

```
export struct AlignedRead {
    // all 3 fields must be 512-aligned
    u64 offset; // read offset
```

[↑ Back to docs](diskann_utils_cppm_docs.md)

### `aligned`

```
export struct AlignedRead {
    // all 3 fields must be 512-aligned
    u64 offset; // read offset
```

[↑ Back to docs](diskann_utils_cppm_docs.md)

### `aligned_alloc`

```

    *ptr = std::aligned_alloc(align, size);
    if (*ptr == nullptr) {
```

[↑ Back to docs](diskann_utils_cppm_docs.md)

### `aligned_dim`

```

    PQScratch(size_t graph_degree, size_t aligned_dim) {
        AllocAligned((void **)&aligned_pq_coord_scratch_, graph_degree * DISKANN_MAX_PQ_CHUN...
```

[↑ Back to docs](diskann_utils_cppm_docs.md)

### `aligned_dist_scratch_`

```
    f32 *aligned_pqtable_dist_scratch_ = nullptr;
    f32 *aligned_dist_scratch_ = nullptr;
    u8 *aligned_pq_coord_scratch_ = nullptr;
```

[↑ Back to docs](diskann_utils_cppm_docs.md)

### `aligned_pq_coord_scratch_`

```
    f32 *aligned_dist_scratch_ = nullptr;
    u8 *aligned_pq_coord_scratch_ = nullptr;
    f32 *rotated_query_ = nullptr;
```

[↑ Back to docs](diskann_utils_cppm_docs.md)

### `aligned_pqtable_dist_scratch_`

```
public:
    f32 *aligned_pqtable_dist_scratch_ = nullptr;
    f32 *aligned_dist_scratch_ = nullptr;
```

[↑ Back to docs](diskann_utils_cppm_docs.md)

### `aligned_query_float_`

```
    f32 *rotated_query_ = nullptr;
    f32 *aligned_query_float_ = nullptr;

```

[↑ Back to docs](diskann_utils_cppm_docs.md)

### `alignment_factor`

```
                      size_t aligned_dim,
                      size_t alignment_factor,
                      bool init_pq_scratch = false)
```

[↑ Back to docs](diskann_utils_cppm_docs.md)

### `all`

```
export struct AlignedRead {
    // all 3 fields must be 512-aligned
    u64 offset; // read offset
```

[↑ Back to docs](diskann_utils_cppm_docs.md)

### `allocate`

```
    if (*ptr == nullptr) {
        UnrecoverableError("AllocAligned(): Failed to allocate memory");
    }
```

[↑ Back to docs](diskann_utils_cppm_docs.md)

### `and`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](diskann_utils_cppm_docs.md)

### `apache`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](diskann_utils_cppm_docs.md)

### `applicable`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](diskann_utils_cppm_docs.md)

### `assert`

```

#include <cassert>

```

[↑ Back to docs](diskann_utils_cppm_docs.md)

### `async`

```

// reader of disk index, async = false for now
export class AlignedFileReader {
```

[↑ Back to docs](diskann_utils_cppm_docs.md)

### `auto`

```
    void Open(const std::string &file_path) {
        auto [data_file_handle, status] = VirtualStore::Open(file_path, FileAccessMode::kRead);
        ...
```

[↑ Back to docs](diskann_utils_cppm_docs.md)


## B

### `BACK`

```

    // PUSH BACK
    void Push(T &new_val) {
```

[↑ Back to docs](diskann_utils_cppm_docs.md)

### `BASIS`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](diskann_utils_cppm_docs.md)

### `BestLNodes`

```
    inline std::vector<Neighbor> &Pool() { return this->pool_; }
    inline NeighborPriorityQueue &BestLNodes() { return this->best_l_nodes_; }
    in...
```

[↑ Back to docs](diskann_utils_cppm_docs.md)

### `based`

```

// AbstractScratch space for in-memory index based search
export template <typename DataType>
```

[↑ Back to docs](diskann_utils_cppm_docs.md)

### `begin`

```

        auto it = std::lower_bound(data_.begin(), data_.begin() + size_, nbr);
        // if (it != data_.start()+size_ && (*it).id == nbr.id) {
```

[↑ Back to docs](diskann_utils_cppm_docs.md)

### `best`

```
            pool_.reserve(3 * L_ + R_);
            best_l_nodes_.Reserve(L_);

```

[↑ Back to docs](diskann_utils_cppm_docs.md)

### `best_l_nodes_`

```
            pool_.reserve(3 * L_ + R_);
            best_l_nodes_.Reserve(L_);

```

[↑ Back to docs](diskann_utils_cppm_docs.md)

### `bool`

```

    void Read(std::vector<AlignedRead> &read_reqs, bool async = false) {
        if (async) {
```

[↑ Back to docs](diskann_utils_cppm_docs.md)

### `boost`

```
import :infinity_exception;
import :boost;

```

[↑ Back to docs](diskann_utils_cppm_docs.md)

### `buf`

```
    u64 len;    // read length
    void *buf;  // read into buffer

```

[↑ Back to docs](diskann_utils_cppm_docs.md)

### `buffer`

```
    u64 len;    // read length
    void *buf;  // read into buffer

```

[↑ Back to docs](diskann_utils_cppm_docs.md)


## C

### `CONDITIONS`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](diskann_utils_cppm_docs.md)

### `Capacity`

```

    size_t Capacity() const { return capacity_; }

```

[↑ Back to docs](diskann_utils_cppm_docs.md)

### `Clear`

```

    void Clear() {
        size_ = 0;
```

[↑ Back to docs](diskann_utils_cppm_docs.md)

### `Close`

```

    void Close() { file_desc_.reset(); }
};
```

[↑ Back to docs](diskann_utils_cppm_docs.md)

### `ClosestUnexpanded`

```

    Neighbor ClosestUnexpanded() {
        data_[cur_].expanded = true;
```

[↑ Back to docs](diskann_utils_cppm_docs.md)

### `ConcurrentQueue`

```
export template <typename T>
class ConcurrentQueue {
    typedef std::chrono::microseconds chrono_us_t;
```

[↑ Back to docs](diskann_utils_cppm_docs.md)

### `Copyright`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](diskann_utils_cppm_docs.md)

### `capacity`

```
public:
    NeighborPriorityQueue() : size_(0), capacity_(0), cur_(0) {}

```

[↑ Back to docs](diskann_utils_cppm_docs.md)

### `capacity_`

```
public:
    NeighborPriorityQueue() : size_(0), capacity_(0), cur_(0) {}

```

[↑ Back to docs](diskann_utils_cppm_docs.md)

### `cassert`

```

#include <cassert>

```

[↑ Back to docs](diskann_utils_cppm_docs.md)

### `ceil`

```
        inserted_into_pool_bs_ = new boost::dynamic_bitset<>();
        id_scratch_.reserve((size_t)std::ceil(1.5 * DISKANN_GRAPH_SLACK_FACTOR * R_));...
```

[↑ Back to docs](diskann_utils_cppm_docs.md)

### `char`

```

    char *sector_scratch_ = nullptr; // at least [MAX_N_SECTOR_READS * SECTOR_LEN]
    size_t sector_idx_ = 0;          // index of the next [SECTOR_...
```

[↑ Back to docs](diskann_utils_cppm_docs.md)

### `chrono`

```
class ConcurrentQueue {
    typedef std::chrono::microseconds chrono_us_t;
    typedef std::unique_lock<std::mutex> mutex_locker;
```

[↑ Back to docs](diskann_utils_cppm_docs.md)

### `chrono_us_t`

```
class ConcurrentQueue {
    typedef std::chrono::microseconds chrono_us_t;
    typedef std::unique_lock<std::mutex> mutex_locker;
```

[↑ Back to docs](diskann_utils_cppm_docs.md)

### `class`

```
// reader of disk index, async = false for now
export class AlignedFileReader {
    using This = AlignedFileReader;
```

[↑ Back to docs](diskann_utils_cppm_docs.md)

### `clear`

```
    void Clear() {
        pool_.clear();
        best_l_nodes_.Clear();
```

[↑ Back to docs](diskann_utils_cppm_docs.md)

### `closest`

```
        size_t pre = cur_;
        while (cur_ < size_ && data_[cur_].expanded) { // find the second-closest unexpanded neighbor
            cur_++;
```

[↑ Back to docs](diskann_utils_cppm_docs.md)

### `cmp`

```
    u32 read_size_ = 0;
    u32 n_cmps_saved_ = 0; // saved cmp operations
    u32 n_cmps_ = 0;       // cmp operations
```

[↑ Back to docs](diskann_utils_cppm_docs.md)

### `compat`

```

import std.compat;
import third_party;
```

[↑ Back to docs](diskann_utils_cppm_docs.md)

### `compliance`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](diskann_utils_cppm_docs.md)

### `condition_variable`

```
    std::mutex pop_mut_;
    std::condition_variable push_cv_;
    std::condition_variable pop_cv_;
```

[↑ Back to docs](diskann_utils_cppm_docs.md)

### `const`

```

    void Open(const std::string &file_path) {
        auto [data_file_handle, status] = VirtualStore::Open(file_path, FileAccessMode::kRead);
```

[↑ Back to docs](diskann_utils_cppm_docs.md)

### `coord_alloc_size`

```
    SsdQueryScratch(size_t aligned_dim, size_t visited_reserve) {
        size_t coord_alloc_size = RoundUp(sizeof(DataType) * aligned_dim, 256);

```

[↑ Back to docs](diskann_utils_cppm_docs.md)

### `coord_scratch_`

```
    f32 *aligned_dist_scratch_ = nullptr;
    u8 *aligned_pq_coord_scratch_ = nullptr;
    f32 *rotated_query_ = nullptr;
```

[↑ Back to docs](diskann_utils_cppm_docs.md)

### `copy`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](diskann_utils_cppm_docs.md)

### `cpu_us_`

```
    f32 io_us_ = 0;
    f32 cpu_us_ = 0;

```

[↑ Back to docs](diskann_utils_cppm_docs.md)

### `cur_`

```
public:
    NeighborPriorityQueue() : size_(0), capacity_(0), cur_(0) {}

```

[↑ Back to docs](diskann_utils_cppm_docs.md)


## D

### `DISKANN_GRAPH_SLACK_FACTOR`

```
        inserted_into_pool_bs_ = new boost::dynamic_bitset<>();
        id_scratch_.reserve((size_t)std::ceil(1.5 * DISKANN_GRAPH_SLACK_FACTOR * R_));...
```

[↑ Back to docs](diskann_utils_cppm_docs.md)

### `DISKANN_MAX_GRAPH_DEGREE`

```
        if (init_pq_scratch)
            this->pq_scratch_ = new PQScratch<DataType>(DISKANN_MAX_GRAPH_DEGREE, aligned_dim);
        else
```

[↑ Back to docs](diskann_utils_cppm_docs.md)

### `DISKANN_MAX_N_SECTOR_READS`

```
        AllocAligned((void **)&coord_scratch_, coord_alloc_size, 256);
        AllocAligned((void **)&sector_scratch_, DISKANN_MAX_N_SECTOR_READS * DI...
```

[↑ Back to docs](diskann_utils_cppm_docs.md)

### `DISKANN_MAX_PQ_CHUNKS`

```
    PQScratch(size_t graph_degree, size_t aligned_dim) {
        AllocAligned((void **)&aligned_pq_coord_scratch_, graph_degree * DISKANN_MAX_PQ_CHUNK...
```

[↑ Back to docs](diskann_utils_cppm_docs.md)

### `DISKANN_SECTOR_LEN`

```
        AllocAligned((void **)&coord_scratch_, coord_alloc_size, 256);
        AllocAligned((void **)&sector_scratch_, DISKANN_MAX_N_SECTOR_READS * DI...
```

[↑ Back to docs](diskann_utils_cppm_docs.md)

### `DataType`

```

export template <typename DataType>
class PQScratch {
```

[↑ Back to docs](diskann_utils_cppm_docs.md)

### `Destroy`

```

    void Destroy() {
        if (scratch_ != nullptr) {
```

[↑ Back to docs](diskann_utils_cppm_docs.md)

### `DiskAnn`

```
        if (async) {
            Status status = Status::NotSupport("DiskAnn(): Async read not supported yet");
            RecoverableError(status);
```

[↑ Back to docs](diskann_utils_cppm_docs.md)

### `DistScratch`

```
    inline std::vector<size_t> &IdScratch() { return this->id_scratch_; }
    inline std::vector<f32> &DistScratch() { return this->dist_scratch_; }
 ...
```

[↑ Back to docs](diskann_utils_cppm_docs.md)

### `data_`

```
    void Open(const std::string &file_path) {
        auto [data_file_handle, status] = VirtualStore::Open(file_path, FileAccessMode::kRead);
        ...
```

[↑ Back to docs](diskann_utils_cppm_docs.md)

### `data_dim`

```
public:
    DataType *coord_scratch_ = nullptr; // at least [sizeof(DataType) * data_dim]

```

[↑ Back to docs](diskann_utils_cppm_docs.md)

### `data_file_handle`

```
    void Open(const std::string &file_path) {
        auto [data_file_handle, status] = VirtualStore::Open(file_path, FileAccessMode::kRead);
        ...
```

[↑ Back to docs](diskann_utils_cppm_docs.md)

### `default`

```

import :default_values;
import :status;
```

[↑ Back to docs](diskann_utils_cppm_docs.md)

### `default_values`

```

import :default_values;
import :status;
```

[↑ Back to docs](diskann_utils_cppm_docs.md)

### `delete`

```

    AbstractScratch(const AbstractScratch &) = delete;
    AbstractScratch &operator=(const AbstractScratch &) = delete;
```

[↑ Back to docs](diskann_utils_cppm_docs.md)

### `dim`

```

    PQScratch(size_t graph_degree, size_t aligned_dim) {
        AllocAligned((void **)&aligned_pq_coord_scratch_, graph_degree * DISKANN_MAX_PQ_CHUN...
```

[↑ Back to docs](diskann_utils_cppm_docs.md)

### `disk`

```

export module infinity_core:diskann_utils;

```

[↑ Back to docs](diskann_utils_cppm_docs.md)

### `diskann_dist_func`

```
import :virtual_store;
import :diskann_dist_func;
import :infinity_exception;
```

[↑ Back to docs](diskann_utils_cppm_docs.md)

### `diskann_utils`

```

export module infinity_core:diskann_utils;

```

[↑ Back to docs](diskann_utils_cppm_docs.md)

### `dist_scratch_`

```
public:
    f32 *aligned_pqtable_dist_scratch_ = nullptr;
    f32 *aligned_dist_scratch_ = nullptr;
```

[↑ Back to docs](diskann_utils_cppm_docs.md)

### `distance`

```
    size_t id;
    f32 distance;
    bool expanded;
```

[↑ Back to docs](diskann_utils_cppm_docs.md)

### `distributed`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](diskann_utils_cppm_docs.md)

### `dynamic_bitset`

```
        occlude_factor_.reserve(maxc);
        inserted_into_pool_bs_ = new boost::dynamic_bitset<>();
        id_scratch_.reserve((size_t)std::ceil(1...
```

[↑ Back to docs](diskann_utils_cppm_docs.md)


## E

### `Empty`

```

    bool Empty() { return (this->Size() == 0); }

```

[↑ Back to docs](diskann_utils_cppm_docs.md)

### `ExpandedNghrsVec`

```
    inline std::unordered_set<u32> &ExpandedNodesSet() { return this->expanded_nodes_set_; }
    inline std::vector<Neighbor> &ExpandedNghrsVec() { re...
```

[↑ Back to docs](diskann_utils_cppm_docs.md)

### `ExpandedNodesSet`

```
    inline std::vector<f32> &DistScratch() { return this->dist_scratch_; }
    inline std::unordered_set<u32> &ExpandedNodesSet() { return this->expan...
```

[↑ Back to docs](diskann_utils_cppm_docs.md)

### `either`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](diskann_utils_cppm_docs.md)

### `else`

```
                rotated_query_[d] = aligned_query_float_[d] = static_cast<float>(query[d]) / norm;
            else
                rotated_query_[d] ...
```

[↑ Back to docs](diskann_utils_cppm_docs.md)

### `empty`

```
        mutex_locker lk(this->mut_);
        if (this->q_.empty()) {
            lk.unlock();
```

[↑ Back to docs](diskann_utils_cppm_docs.md)

### `except`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](diskann_utils_cppm_docs.md)

### `expanded`

```
    f32 distance;
    bool expanded;

```

[↑ Back to docs](diskann_utils_cppm_docs.md)

### `expanded_nghrs_vec_`

```
        expanded_nodes_set_.clear();
        expanded_nghrs_vec_.clear();
        occlude_list_output_.clear();
```

[↑ Back to docs](diskann_utils_cppm_docs.md)

### `expanded_nodes_set_`

```

        expanded_nodes_set_.clear();
        expanded_nghrs_vec_.clear();
```

[↑ Back to docs](diskann_utils_cppm_docs.md)

### `explored`

```

    std::vector<Neighbor> pool_;         // store all neighbors explored from best_l_nodes_
    NeighborPriorityQueue best_l_nodes_; // store best L ...
```

[↑ Back to docs](diskann_utils_cppm_docs.md)

### `export`

```

export module infinity_core:diskann_utils;

```

[↑ Back to docs](diskann_utils_cppm_docs.md)

### `express`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](diskann_utils_cppm_docs.md)


## F

### `FRONT`

```

    // POP FRONT
    T Pop() {
```

[↑ Back to docs](diskann_utils_cppm_docs.md)

### `Failed`

```
    if (*ptr == nullptr) {
        UnrecoverableError("AllocAligned(): Failed to allocate memory");
    }
```

[↑ Back to docs](diskann_utils_cppm_docs.md)

### `FileAccessMode`

```
    void Open(const std::string &file_path) {
        auto [data_file_handle, status] = VirtualStore::Open(file_path, FileAccessMode::kRead);
        ...
```

[↑ Back to docs](diskann_utils_cppm_docs.md)

### `f32`

```
export struct QueryStats {
    f32 total_us_ = 0;
    f32 io_us_ = 0;
```

[↑ Back to docs](diskann_utils_cppm_docs.md)

### `false`

```

// reader of disk index, async = false for now
export class AlignedFileReader {
```

[↑ Back to docs](diskann_utils_cppm_docs.md)

### `fields`

```
export struct AlignedRead {
    // all 3 fields must be 512-aligned
    u64 offset; // read offset
```

[↑ Back to docs](diskann_utils_cppm_docs.md)

### `file`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](diskann_utils_cppm_docs.md)

### `file_desc_`

```
    u64 file_sz_;
    std::unique_ptr<LocalFileHandle> file_desc_;

```

[↑ Back to docs](diskann_utils_cppm_docs.md)

### `file_path`

```

    void Open(const std::string &file_path) {
        auto [data_file_handle, status] = VirtualStore::Open(file_path, FileAccessMode::kRead);
```

[↑ Back to docs](diskann_utils_cppm_docs.md)

### `file_sz_`

```
private:
    u64 file_sz_;
    std::unique_ptr<LocalFileHandle> file_desc_;
```

[↑ Back to docs](diskann_utils_cppm_docs.md)

### `find`

```
        size_t pre = cur_;
        while (cur_ < size_ && data_[cur_].expanded) { // find the second-closest unexpanded neighbor
            cur_++;
```

[↑ Back to docs](diskann_utils_cppm_docs.md)

### `float`

```
    f32 *rotated_query_ = nullptr;
    f32 *aligned_query_float_ = nullptr;

```

[↑ Back to docs](diskann_utils_cppm_docs.md)

### `fmt`

```
    if ((u64)size % (u64)align != 0) {
        UnrecoverableError(fmt::format("AllocAligned(): size {} is not aligned to {}", size, align));
    }
```

[↑ Back to docs](diskann_utils_cppm_docs.md)

### `for`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](diskann_utils_cppm_docs.md)

### `format`

```
    if ((u64)size % (u64)align != 0) {
        UnrecoverableError(fmt::format("AllocAligned(): size {} is not aligned to {}", size, align));
    }
```

[↑ Back to docs](diskann_utils_cppm_docs.md)

### `free`

```

    free(ptr);
}
```

[↑ Back to docs](diskann_utils_cppm_docs.md)

### `from`

```

    std::vector<Neighbor> pool_;         // store all neighbors explored from best_l_nodes_
    NeighborPriorityQueue best_l_nodes_; // store best L ...
```

[↑ Back to docs](diskann_utils_cppm_docs.md)

### `front`

```
        } else {
            T ret = this->q_.front();
            this->q_.pop();
```

[↑ Back to docs](diskann_utils_cppm_docs.md)

### `full_retset_`

```
    NeighborPriorityQueue retset_;
    std::vector<Neighbor> full_retset_;

```

[↑ Back to docs](diskann_utils_cppm_docs.md)

### `functions`

```

    // just notify functions
    void PushNotifyOne() { this->push_cv_.notify_one(); }
```

[↑ Back to docs](diskann_utils_cppm_docs.md)


## G

### `GetL`

```

    inline u32 GetL() { return L_; }
    inline u32 GetR() { return R_; }
```

[↑ Back to docs](diskann_utils_cppm_docs.md)

### `GetMaxc`

```
    inline u32 GetR() { return R_; }
    inline u32 GetMaxc() { return maxc_; }
    inline DataType *AlignedQuery() { return this->aligned_query_T_; }
```

[↑ Back to docs](diskann_utils_cppm_docs.md)

### `GetR`

```
    inline u32 GetL() { return L_; }
    inline u32 GetR() { return R_; }
    inline u32 GetMaxc() { return maxc_; }
```

[↑ Back to docs](diskann_utils_cppm_docs.md)

### `governing`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](diskann_utils_cppm_docs.md)

### `graph_degree`

```

    PQScratch(size_t graph_degree, size_t aligned_dim) {
        AllocAligned((void **)&aligned_pq_coord_scratch_, graph_degree * DISKANN_MAX_PQ_CHUN...
```

[↑ Back to docs](diskann_utils_cppm_docs.md)


## H

### `HasUnexpandedNode`

```

    bool HasUnexpandedNode() const { return cur_ < size_; }

```

[↑ Back to docs](diskann_utils_cppm_docs.md)

### `https`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](diskann_utils_cppm_docs.md)


## I

### `IdScratch`

```
    inline boost::dynamic_bitset<> &InsertedIntoPoolBs() { return *this->inserted_into_pool_bs_; }
    inline std::vector<size_t> &IdScratch() { retur...
```

[↑ Back to docs](diskann_utils_cppm_docs.md)

### `InMemQueryScratch`

```
export template <typename DataType>
class InMemQueryScratch : public AbstractScratch<DataType> {
public:
```

[↑ Back to docs](diskann_utils_cppm_docs.md)

### `Inc`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](diskann_utils_cppm_docs.md)

### `InfiniFlow`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](diskann_utils_cppm_docs.md)

### `Initialize`

```
    }
    void Initialize(size_t dim, const DataType *query, const f32 norm = 1.0f) {
        for (size_t d = 0; d < dim; ++d) {
```

[↑ Back to docs](diskann_utils_cppm_docs.md)

### `Insert`

```

    void Insert(const Neighbor &nbr) {
        if (size_ == capacity_ && data_[size_ - 1] < nbr)
```

[↑ Back to docs](diskann_utils_cppm_docs.md)

### `InsertedIntoPoolBs`

```
    inline std::unordered_set<u32> &InsertedIntoPoolRs() { return this->inserted_into_pool_rs_; }
    inline boost::dynamic_bitset<> &InsertedIntoPool...
```

[↑ Back to docs](diskann_utils_cppm_docs.md)

### `InsertedIntoPoolRs`

```
    inline std::vector<f32> &OccludeFactor() { return this->occlude_factor_; }
    inline std::unordered_set<u32> &InsertedIntoPoolRs() { return this-...
```

[↑ Back to docs](diskann_utils_cppm_docs.md)

### `Invalid`

```
        if (search_l == 0 || indexing_l == 0 || r == 0 || dim == 0) {
            UnrecoverableError("InMemQueryScratch(): Invalid input parameters");...
```

[↑ Back to docs](diskann_utils_cppm_docs.md)

### `Iterator`

```

    template <class Iterator>
    void Insert(Iterator iter_begin, Iterator iter_end) {
```

[↑ Back to docs](diskann_utils_cppm_docs.md)

### `id_scratch_`

```
        inserted_into_pool_bs_ = new boost::dynamic_bitset<>();
        id_scratch_.reserve((size_t)std::ceil(1.5 * DISKANN_GRAPH_SLACK_FACTOR * R_));...
```

[↑ Back to docs](diskann_utils_cppm_docs.md)

### `implied`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](diskann_utils_cppm_docs.md)

### `import`

```

import :default_values;
import :status;
```

[↑ Back to docs](diskann_utils_cppm_docs.md)

### `include`

```

#include <cassert>

```

[↑ Back to docs](diskann_utils_cppm_docs.md)

### `index`

```

// Read request info, used in pq_flash_index
export struct AlignedRead {
```

[↑ Back to docs](diskann_utils_cppm_docs.md)

### `indexing_l`

```
    InMemQueryScratch(u32 search_l,
                      u32 indexing_l,
                      u32 r,
```

[↑ Back to docs](diskann_utils_cppm_docs.md)

### `infinity`

```

export module infinity_core:diskann_utils;

```

[↑ Back to docs](diskann_utils_cppm_docs.md)

### `infinity_core`

```

export module infinity_core:diskann_utils;

```

[↑ Back to docs](diskann_utils_cppm_docs.md)

### `infinity_exception`

```
import :diskann_dist_func;
import :infinity_exception;
import :boost;
```

[↑ Back to docs](diskann_utils_cppm_docs.md)

### `info`

```

// Read request info, used in pq_flash_index
export struct AlignedRead {
```

[↑ Back to docs](diskann_utils_cppm_docs.md)

### `init_pq_scratch`

```
                      size_t alignment_factor,
                      bool init_pq_scratch = false)
        : L_(0), R_(r), maxc_(maxc) {
```

[↑ Back to docs](diskann_utils_cppm_docs.md)

### `inline`

```

export inline void AllocAligned(void **ptr, size_t size, size_t align) {
    *ptr = nullptr;
```

[↑ Back to docs](diskann_utils_cppm_docs.md)

### `input`

```
        if (search_l == 0 || indexing_l == 0 || r == 0 || dim == 0) {
            UnrecoverableError("InMemQueryScratch(): Invalid input parameters");...
```

[↑ Back to docs](diskann_utils_cppm_docs.md)

### `inserted_into_pool_bs_`

```
        occlude_factor_.reserve(maxc);
        inserted_into_pool_bs_ = new boost::dynamic_bitset<>();
        id_scratch_.reserve((size_t)std::ceil(1...
```

[↑ Back to docs](diskann_utils_cppm_docs.md)

### `inserted_into_pool_rs_`

```

            inserted_into_pool_rs_.reserve(20 * L_);
        }
```

[↑ Back to docs](diskann_utils_cppm_docs.md)

### `into`

```
    u64 len;    // read length
    void *buf;  // read into buffer

```

[↑ Back to docs](diskann_utils_cppm_docs.md)

### `io_us_`

```
    f32 total_us_ = 0;
    f32 io_us_ = 0;
    f32 cpu_us_ = 0;
```

[↑ Back to docs](diskann_utils_cppm_docs.md)

### `iter_begin`

```
    template <class Iterator>
    void Insert(Iterator iter_begin, Iterator iter_end) {
        mutex_locker lk(this->mut_);
```

[↑ Back to docs](diskann_utils_cppm_docs.md)

### `iter_end`

```
    template <class Iterator>
    void Insert(Iterator iter_begin, Iterator iter_end) {
        mutex_locker lk(this->mut_);
```

[↑ Back to docs](diskann_utils_cppm_docs.md)


## J

### `just`

```

    // just notify functions
    void PushNotifyOne() { this->push_cv_.notify_one(); }
```

[↑ Back to docs](diskann_utils_cppm_docs.md)


## K

### `KIND`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](diskann_utils_cppm_docs.md)


## L

### `LICENSE`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](diskann_utils_cppm_docs.md)

### `License`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](diskann_utils_cppm_docs.md)

### `Licensed`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](diskann_utils_cppm_docs.md)

### `LocalFileHandle`

```
    u64 file_sz_;
    std::unique_ptr<LocalFileHandle> file_desc_;

```

[↑ Back to docs](diskann_utils_cppm_docs.md)

### `language`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](diskann_utils_cppm_docs.md)

### `law`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](diskann_utils_cppm_docs.md)

### `least`

```
public:
    DataType *coord_scratch_ = nullptr; // at least [sizeof(DataType) * data_dim]

```

[↑ Back to docs](diskann_utils_cppm_docs.md)

### `len`

```
    u64 offset; // read offset
    u64 len;    // read length
    void *buf;  // read into buffer
```

[↑ Back to docs](diskann_utils_cppm_docs.md)

### `length`

```
    u64 offset; // read offset
    u64 len;    // read length
    void *buf;  // read into buffer
```

[↑ Back to docs](diskann_utils_cppm_docs.md)

### `licenses`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](diskann_utils_cppm_docs.md)

### `limitations`

```
// See the License for the specific language governing permissions and
// limitations under the License.

```

[↑ Back to docs](diskann_utils_cppm_docs.md)

### `local_file_handle`

```
import :status;
import :local_file_handle;
import :virtual_store;
```

[↑ Back to docs](diskann_utils_cppm_docs.md)

### `lower_bound`

```

        auto it = std::lower_bound(data_.begin(), data_.begin() + size_, nbr);
        // if (it != data_.start()+size_ && (*it).id == nbr.id) {
```

[↑ Back to docs](diskann_utils_cppm_docs.md)


## M

### `MAX_N_SECTOR_READS`

```

    char *sector_scratch_ = nullptr; // at least [MAX_N_SECTOR_READS * SECTOR_LEN]
    size_t sector_idx_ = 0;          // index of the next [SECTOR_...
```

[↑ Back to docs](diskann_utils_cppm_docs.md)

### `Make`

```

    static std::unique_ptr<This> Make() { return std::make_unique<This>(); }

```

[↑ Back to docs](diskann_utils_cppm_docs.md)

### `make_unique`

```

    static std::unique_ptr<This> Make() { return std::make_unique<This>(); }

```

[↑ Back to docs](diskann_utils_cppm_docs.md)

### `max`

```

    Neighbor() : id(-1), distance(std::numeric_limits<f32>::max()), expanded(false) {};
    // Neighbor() = default;
```

[↑ Back to docs](diskann_utils_cppm_docs.md)

### `maxc`

```
                      u32 r,
                      u32 maxc,
                      size_t dim,
```

[↑ Back to docs](diskann_utils_cppm_docs.md)

### `maxc_`

```
                      bool init_pq_scratch = false)
        : L_(0), R_(r), maxc_(maxc) {
        if (search_l == 0 || indexing_l == 0 || r == 0 || di...
```

[↑ Back to docs](diskann_utils_cppm_docs.md)

### `may`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](diskann_utils_cppm_docs.md)

### `memmove`

```
        if (lo < capacity_) {
            std::memmove(&data_[lo + 1], &data_[lo], (size_ - lo) * sizeof(Neighbor));
        }
```

[↑ Back to docs](diskann_utils_cppm_docs.md)

### `memory`

```
    if (*ptr == nullptr) {
        UnrecoverableError("AllocAligned(): Failed to allocate memory");
    }
```

[↑ Back to docs](diskann_utils_cppm_docs.md)

### `memset`

```

        memset(aligned_query_float_, 0, aligned_dim * sizeof(f32));
        memset(rotated_query_, 0, aligned_dim * sizeof(f32));
```

[↑ Back to docs](diskann_utils_cppm_docs.md)

### `message`

```
        if (!status.ok()) {
            UnrecoverableError(status.message());
        }
```

[↑ Back to docs](diskann_utils_cppm_docs.md)

### `microseconds`

```
class ConcurrentQueue {
    typedef std::chrono::microseconds chrono_us_t;
    typedef std::unique_lock<std::mutex> mutex_locker;
```

[↑ Back to docs](diskann_utils_cppm_docs.md)

### `module`

```

module;

```

[↑ Back to docs](diskann_utils_cppm_docs.md)

### `move`

```

    AlignedFileReader(This &&other) : file_sz_(other.file_sz_), file_desc_(std::move(other.file_desc_)) {}

```

[↑ Back to docs](diskann_utils_cppm_docs.md)

### `must`

```
export struct AlignedRead {
    // all 3 fields must be 512-aligned
    u64 offset; // read offset
```

[↑ Back to docs](diskann_utils_cppm_docs.md)

### `mut_`

```
    std::queue<T> q_;
    std::mutex mut_;
    std::mutex push_mut_;
```

[↑ Back to docs](diskann_utils_cppm_docs.md)

### `mutex`

```
    typedef std::chrono::microseconds chrono_us_t;
    typedef std::unique_lock<std::mutex> mutex_locker;

```

[↑ Back to docs](diskann_utils_cppm_docs.md)

### `mutex_locker`

```
    typedef std::chrono::microseconds chrono_us_t;
    typedef std::unique_lock<std::mutex> mutex_locker;

```

[↑ Back to docs](diskann_utils_cppm_docs.md)


## N

### `Neighbor`

```

export struct Neighbor {
    size_t id;
```

[↑ Back to docs](diskann_utils_cppm_docs.md)

### `NeighborPriorityQueue`

```

export class NeighborPriorityQueue {
public:
```

[↑ Back to docs](diskann_utils_cppm_docs.md)

### `NotSupport`

```
        if (async) {
            Status status = Status::NotSupport("DiskAnn(): Async read not supported yet");
            RecoverableError(status);
```

[↑ Back to docs](diskann_utils_cppm_docs.md)

### `n_12k_`

```
    u32 n_8k_ = 0;
    u32 n_12k_ = 0;
    u32 n_ios_ = 0;
```

[↑ Back to docs](diskann_utils_cppm_docs.md)

### `n_4k_`

```

    u32 n_4k_ = 0; // number of 4k reads
    u32 n_8k_ = 0;
```

[↑ Back to docs](diskann_utils_cppm_docs.md)

### `n_8k_`

```
    u32 n_4k_ = 0; // number of 4k reads
    u32 n_8k_ = 0;
    u32 n_12k_ = 0;
```

[↑ Back to docs](diskann_utils_cppm_docs.md)

### `n_cache_hits_`

```
    u32 n_cmps_ = 0;       // cmp operations
    u32 n_cache_hits_ = 0;
    u32 n_hops_ = 0;
```

[↑ Back to docs](diskann_utils_cppm_docs.md)

### `n_cmps_`

```
    u32 read_size_ = 0;
    u32 n_cmps_saved_ = 0; // saved cmp operations
    u32 n_cmps_ = 0;       // cmp operations
```

[↑ Back to docs](diskann_utils_cppm_docs.md)

### `n_cmps_saved_`

```
    u32 read_size_ = 0;
    u32 n_cmps_saved_ = 0; // saved cmp operations
    u32 n_cmps_ = 0;       // cmp operations
```

[↑ Back to docs](diskann_utils_cppm_docs.md)

### `n_hops_`

```
    u32 n_cache_hits_ = 0;
    u32 n_hops_ = 0;
};
```

[↑ Back to docs](diskann_utils_cppm_docs.md)

### `n_ios_`

```
    u32 n_12k_ = 0;
    u32 n_ios_ = 0;
    u32 read_size_ = 0;
```

[↑ Back to docs](diskann_utils_cppm_docs.md)

### `namespace`

```

namespace infinity {
export struct QueryStats {
```

[↑ Back to docs](diskann_utils_cppm_docs.md)

### `nbr`

```

    void Insert(const Neighbor &nbr) {
        if (size_ == capacity_ && data_[size_ - 1] < nbr)
```

[↑ Back to docs](diskann_utils_cppm_docs.md)

### `neighbor`

```
        size_t pre = cur_;
        while (cur_ < size_ && data_[cur_].expanded) { // find the second-closest unexpanded neighbor
            cur_++;
```

[↑ Back to docs](diskann_utils_cppm_docs.md)

### `neighbors`

```

    std::vector<Neighbor> pool_;         // store all neighbors explored from best_l_nodes_
    NeighborPriorityQueue best_l_nodes_; // store best L ...
```

[↑ Back to docs](diskann_utils_cppm_docs.md)

### `new`

```
        if (init_pq_scratch)
            this->pq_scratch_ = new PQScratch<DataType>(DISKANN_MAX_GRAPH_DEGREE, aligned_dim);
        else
```

[↑ Back to docs](diskann_utils_cppm_docs.md)

### `new_l`

```

    void ResizeForNewL(uint32_t new_l) {
        if (new_l > L_) {
```

[↑ Back to docs](diskann_utils_cppm_docs.md)

### `new_val`

```
    // PUSH BACK
    void Push(T &new_val) {
        mutex_locker lk(this->mut_);
```

[↑ Back to docs](diskann_utils_cppm_docs.md)

### `next`

```
    char *sector_scratch_ = nullptr; // at least [MAX_N_SECTOR_READS * SECTOR_LEN]
    size_t sector_idx_ = 0;          // index of the next [SECTOR_L...
```

[↑ Back to docs](diskann_utils_cppm_docs.md)

### `nodes`

```
            pool_.reserve(3 * L_ + R_);
            best_l_nodes_.Reserve(L_);

```

[↑ Back to docs](diskann_utils_cppm_docs.md)

### `norm`

```
    }
    void Initialize(size_t dim, const DataType *query, const f32 norm = 1.0f) {
        for (size_t d = 0; d < dim; ++d) {
```

[↑ Back to docs](diskann_utils_cppm_docs.md)

### `not`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](diskann_utils_cppm_docs.md)

### `notifications`

```

    // register for notifications
    void WaitForPushNotify(chrono_us_t wait_time = chrono_us_t{10}) {
```

[↑ Back to docs](diskann_utils_cppm_docs.md)

### `notify`

```
    ~ConcurrentQueue() {
        this->push_cv_.notify_all();
        this->pop_cv_.notify_all();
```

[↑ Back to docs](diskann_utils_cppm_docs.md)

### `notify_all`

```
    ~ConcurrentQueue() {
        this->push_cv_.notify_all();
        this->pop_cv_.notify_all();
```

[↑ Back to docs](diskann_utils_cppm_docs.md)

### `notify_one`

```
    // just notify functions
    void PushNotifyOne() { this->push_cv_.notify_one(); }
    void PushNotifyAll() { this->push_cv_.notify_all(); }
```

[↑ Back to docs](diskann_utils_cppm_docs.md)

### `now`

```

// reader of disk index, async = false for now
export class AlignedFileReader {
```

[↑ Back to docs](diskann_utils_cppm_docs.md)

### `nullptr`

```

    AlignedRead() : offset(0), len(0), buf(nullptr) {}

```

[↑ Back to docs](diskann_utils_cppm_docs.md)

### `number`

```

    u32 n_4k_ = 0; // number of 4k reads
    u32 n_8k_ = 0;
```

[↑ Back to docs](diskann_utils_cppm_docs.md)

### `numeric_limits`

```

    Neighbor() : id(-1), distance(std::numeric_limits<f32>::max()), expanded(false) {};
    // Neighbor() = default;
```

[↑ Back to docs](diskann_utils_cppm_docs.md)


## O

### `OccludeFactor`

```
    inline NeighborPriorityQueue &BestLNodes() { return this->best_l_nodes_; }
    inline std::vector<f32> &OccludeFactor() { return this->occlude_fac...
```

[↑ Back to docs](diskann_utils_cppm_docs.md)

### `OccludeList`

```
    inline std::vector<Neighbor> &ExpandedNghrsVec() { return this->expanded_nghrs_vec_; }
    inline std::vector<u32> &OccludeListOutput() { return t...
```

[↑ Back to docs](diskann_utils_cppm_docs.md)

### `OccludeListOutput`

```
    inline std::vector<Neighbor> &ExpandedNghrsVec() { return this->expanded_nghrs_vec_; }
    inline std::vector<u32> &OccludeListOutput() { return t...
```

[↑ Back to docs](diskann_utils_cppm_docs.md)

### `Open`

```

    void Open(const std::string &file_path) {
        auto [data_file_handle, status] = VirtualStore::Open(file_path, FileAccessMode::kRead);
```

[↑ Back to docs](diskann_utils_cppm_docs.md)

### `obtain`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](diskann_utils_cppm_docs.md)

### `occlude_factor_`

```

        occlude_factor_.reserve(maxc);
        inserted_into_pool_bs_ = new boost::dynamic_bitset<>();
```

[↑ Back to docs](diskann_utils_cppm_docs.md)

### `occlude_list_output_`

```
        expanded_nghrs_vec_.clear();
        occlude_list_output_.clear();
    }
```

[↑ Back to docs](diskann_utils_cppm_docs.md)

### `offset`

```
    // all 3 fields must be 512-aligned
    u64 offset; // read offset
    u64 len;    // read length
```

[↑ Back to docs](diskann_utils_cppm_docs.md)

### `operations`

```
    u32 read_size_ = 0;
    u32 n_cmps_saved_ = 0; // saved cmp operations
    u32 n_cmps_ = 0;       // cmp operations
```

[↑ Back to docs](diskann_utils_cppm_docs.md)

### `operator`

```

    inline bool operator<(const Neighbor &other) const { return distance < other.distance || (distance == other.distance && id < other.id); }

```

[↑ Back to docs](diskann_utils_cppm_docs.md)

### `org`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](diskann_utils_cppm_docs.md)

### `other`

```

    AlignedFileReader(This &&other) : file_sz_(other.file_sz_), file_desc_(std::move(other.file_desc_)) {}

```

[↑ Back to docs](diskann_utils_cppm_docs.md)


## P

### `POP`

```

    // POP FRONT
    T Pop() {
```

[↑ Back to docs](diskann_utils_cppm_docs.md)

### `PQScratch`

```
export template <typename DataType>
class PQScratch {
public:
```

[↑ Back to docs](diskann_utils_cppm_docs.md)

### `PUSH`

```

    // PUSH BACK
    void Push(T &new_val) {
```

[↑ Back to docs](diskann_utils_cppm_docs.md)

### `Pool`

```
    inline PQScratch<DataType> *PqScratch() { return this->pq_scratch_; }
    inline std::vector<Neighbor> &Pool() { return this->pool_; }
    inline ...
```

[↑ Back to docs](diskann_utils_cppm_docs.md)

### `Pop`

```
    // POP FRONT
    T Pop() {
        mutex_locker lk(this->mut_);
```

[↑ Back to docs](diskann_utils_cppm_docs.md)

### `PopNotifyAll`

```
    void PopNotifyOne() { this->pop_cv_.notify_one(); }
    void PopNotifyAll() { this->pop_cv_.notify_all(); }
};
```

[↑ Back to docs](diskann_utils_cppm_docs.md)

### `PopNotifyOne`

```
    void PushNotifyAll() { this->push_cv_.notify_all(); }
    void PopNotifyOne() { this->pop_cv_.notify_one(); }
    void PopNotifyAll() { this->pop_...
```

[↑ Back to docs](diskann_utils_cppm_docs.md)

### `PqScratch`

```
    DataType *AlignedQueryT() { return aligned_query_T_; }
    PQScratch<DataType> *PqScratch() { return pq_scratch_; }

```

[↑ Back to docs](diskann_utils_cppm_docs.md)

### `Push`

```
    // PUSH BACK
    void Push(T &new_val) {
        mutex_locker lk(this->mut_);
```

[↑ Back to docs](diskann_utils_cppm_docs.md)

### `PushNotifyAll`

```
    void PushNotifyOne() { this->push_cv_.notify_one(); }
    void PushNotifyAll() { this->push_cv_.notify_all(); }
    void PopNotifyOne() { this->po...
```

[↑ Back to docs](diskann_utils_cppm_docs.md)

### `PushNotifyOne`

```
    // just notify functions
    void PushNotifyOne() { this->push_cv_.notify_one(); }
    void PushNotifyAll() { this->push_cv_.notify_all(); }
```

[↑ Back to docs](diskann_utils_cppm_docs.md)

### `parameters`

```
        if (search_l == 0 || indexing_l == 0 || r == 0 || dim == 0) {
            UnrecoverableError("InMemQueryScratch(): Invalid input parameters");...
```

[↑ Back to docs](diskann_utils_cppm_docs.md)

### `permissions`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](diskann_utils_cppm_docs.md)

### `pool_`

```
        occlude_factor_.reserve(maxc);
        inserted_into_pool_bs_ = new boost::dynamic_bitset<>();
        id_scratch_.reserve((size_t)std::ceil(1...
```

[↑ Back to docs](diskann_utils_cppm_docs.md)

### `pop`

```
    std::mutex push_mut_;
    std::mutex pop_mut_;
    std::condition_variable push_cv_;
```

[↑ Back to docs](diskann_utils_cppm_docs.md)

### `pop_cv_`

```
    std::condition_variable push_cv_;
    std::condition_variable pop_cv_;
    T null_T_;
```

[↑ Back to docs](diskann_utils_cppm_docs.md)

### `pop_mut_`

```
    std::mutex push_mut_;
    std::mutex pop_mut_;
    std::condition_variable push_cv_;
```

[↑ Back to docs](diskann_utils_cppm_docs.md)

### `pq_flash_index`

```

// Read request info, used in pq_flash_index
export struct AlignedRead {
```

[↑ Back to docs](diskann_utils_cppm_docs.md)

### `pq_scratch_`

```
    DataType *AlignedQueryT() { return aligned_query_T_; }
    PQScratch<DataType> *PqScratch() { return pq_scratch_; }

```

[↑ Back to docs](diskann_utils_cppm_docs.md)

### `pre`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](diskann_utils_cppm_docs.md)

### `private`

```

private:
    u64 file_sz_;
```

[↑ Back to docs](diskann_utils_cppm_docs.md)

### `protected`

```

protected:
    DataType *aligned_query_T_;       // aligned query vector
```

[↑ Back to docs](diskann_utils_cppm_docs.md)

### `ptr`

```

    AlignedRead() : offset(0), len(0), buf(nullptr) {}

```

[↑ Back to docs](diskann_utils_cppm_docs.md)

### `public`

```

public:
    AlignedFileReader() : file_sz_(0), file_desc_(nullptr) {}
```

[↑ Back to docs](diskann_utils_cppm_docs.md)

### `push`

```
    std::mutex mut_;
    std::mutex push_mut_;
    std::mutex pop_mut_;
```

[↑ Back to docs](diskann_utils_cppm_docs.md)

### `push_cv_`

```
    std::mutex pop_mut_;
    std::condition_variable push_cv_;
    std::condition_variable pop_cv_;
```

[↑ Back to docs](diskann_utils_cppm_docs.md)

### `push_mut_`

```
    std::mutex mut_;
    std::mutex push_mut_;
    std::mutex pop_mut_;
```

[↑ Back to docs](diskann_utils_cppm_docs.md)


## Q

### `QueryStats`

```
namespace infinity {
export struct QueryStats {
    f32 total_us_ = 0;
```

[↑ Back to docs](diskann_utils_cppm_docs.md)

### `query`

```
    u8 *aligned_pq_coord_scratch_ = nullptr;
    f32 *rotated_query_ = nullptr;
    f32 *aligned_query_float_ = nullptr;
```

[↑ Back to docs](diskann_utils_cppm_docs.md)

### `query_scratch`

```
public:
    ScratchStoreManager(ConcurrentQueue<T *> &query_scratch) : scratch_pool_(query_scratch) {
        scratch_ = query_scratch.Pop();
```

[↑ Back to docs](diskann_utils_cppm_docs.md)

### `queue`

```

    std::queue<T> q_;
    std::mutex mut_;
```

[↑ Back to docs](diskann_utils_cppm_docs.md)


## R

### `Read`

```

// Read request info, used in pq_flash_index
export struct AlignedRead {
```

[↑ Back to docs](diskann_utils_cppm_docs.md)

### `RecoverableError`

```
            Status status = Status::NotSupport("DiskAnn(): Async read not supported yet");
            RecoverableError(status);
        }
```

[↑ Back to docs](diskann_utils_cppm_docs.md)

### `Reserve`

```

    void Reserve(size_t capacity) {
        if (capacity + 1 > data_.size()) {
```

[↑ Back to docs](diskann_utils_cppm_docs.md)

### `Reset`

```

    void Clear() { this->Reset(); }

```

[↑ Back to docs](diskann_utils_cppm_docs.md)

### `ResizeForNewL`

```

        ResizeForNewL(std::max(search_l, indexing_l));
    }
```

[↑ Back to docs](diskann_utils_cppm_docs.md)

### `RoundUp`

```
    SsdQueryScratch(size_t aligned_dim, size_t visited_reserve) {
        size_t coord_alloc_size = RoundUp(sizeof(DataType) * aligned_dim, 256);

```

[↑ Back to docs](diskann_utils_cppm_docs.md)

### `read`

```

    u32 n_4k_ = 0; // number of 4k reads
    u32 n_8k_ = 0;
```

[↑ Back to docs](diskann_utils_cppm_docs.md)

### `read_reqs`

```

    void Read(std::vector<AlignedRead> &read_reqs, bool async = false) {
        if (async) {
```

[↑ Back to docs](diskann_utils_cppm_docs.md)

### `read_size_`

```
    u32 n_ios_ = 0;
    u32 read_size_ = 0;
    u32 n_cmps_saved_ = 0; // saved cmp operations
```

[↑ Back to docs](diskann_utils_cppm_docs.md)

### `reader`

```

// reader of disk index, async = false for now
export class AlignedFileReader {
```

[↑ Back to docs](diskann_utils_cppm_docs.md)

### `reads`

```

    u32 n_4k_ = 0; // number of 4k reads
    u32 n_8k_ = 0;
```

[↑ Back to docs](diskann_utils_cppm_docs.md)

### `register`

```

    // register for notifications
    void WaitForPushNotify(chrono_us_t wait_time = chrono_us_t{10}) {
```

[↑ Back to docs](diskann_utils_cppm_docs.md)

### `reinterpret_cast`

```
        assert(len % 512 == 0);
        assert(reinterpret_cast<u64>(buf) % 512 == 0);
    }
```

[↑ Back to docs](diskann_utils_cppm_docs.md)

### `reqs`

```

    void Read(std::vector<AlignedRead> &read_reqs, bool async = false) {
        if (async) {
```

[↑ Back to docs](diskann_utils_cppm_docs.md)

### `request`

```

// Read request info, used in pq_flash_index
export struct AlignedRead {
```

[↑ Back to docs](diskann_utils_cppm_docs.md)

### `required`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](diskann_utils_cppm_docs.md)

### `reserve`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](diskann_utils_cppm_docs.md)

### `reserved`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](diskann_utils_cppm_docs.md)

### `reset`

```

    void Close() { file_desc_.reset(); }
};
```

[↑ Back to docs](diskann_utils_cppm_docs.md)

### `resize`

```
        if (capacity + 1 > data_.size()) {
            data_.resize(capacity + 1);
        }
```

[↑ Back to docs](diskann_utils_cppm_docs.md)

### `ret`

```
        assert(len % 512 == 0);
        assert(reinterpret_cast<u64>(buf) % 512 == 0);
    }
```

[↑ Back to docs](diskann_utils_cppm_docs.md)

### `retset_`

```
    std::unordered_set<size_t> visited_;
    NeighborPriorityQueue retset_;
    std::vector<Neighbor> full_retset_;
```

[↑ Back to docs](diskann_utils_cppm_docs.md)

### `return`

```

    static std::unique_ptr<This> Make() { return std::make_unique<This>(); }

```

[↑ Back to docs](diskann_utils_cppm_docs.md)

### `rights`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](diskann_utils_cppm_docs.md)

### `rotated_query_`

```
    u8 *aligned_pq_coord_scratch_ = nullptr;
    f32 *rotated_query_ = nullptr;
    f32 *aligned_query_float_ = nullptr;
```

[↑ Back to docs](diskann_utils_cppm_docs.md)


## S

### `SECTOR_LEN`

```

    char *sector_scratch_ = nullptr; // at least [MAX_N_SECTOR_READS * SECTOR_LEN]
    size_t sector_idx_ = 0;          // index of the next [SECTOR_...
```

[↑ Back to docs](diskann_utils_cppm_docs.md)

### `SSD`

```
    DataType *aligned_query_T_;       // aligned query vector
    PQScratch<DataType> *pq_scratch_; // used for SSD index
};
```

[↑ Back to docs](diskann_utils_cppm_docs.md)

### `ScratchSpace`

```
    }
    T *ScratchSpace() { return scratch_; }

```

[↑ Back to docs](diskann_utils_cppm_docs.md)

### `ScratchStoreManager`

```
export template <typename T>
class ScratchStoreManager {
public:
```

[↑ Back to docs](diskann_utils_cppm_docs.md)

### `See`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](diskann_utils_cppm_docs.md)

### `Seek`

```
        for (size_t reqs = 0; reqs < read_reqs.size(); reqs++) {
            file_desc_->Seek(read_reqs[reqs].offset);
            file_desc_->Read(re...
```

[↑ Back to docs](diskann_utils_cppm_docs.md)

### `Size`

```

    size_t Size() const { return size_; }

```

[↑ Back to docs](diskann_utils_cppm_docs.md)

### `SsdQueryScratch`

```
export template <typename DataType>
class SsdQueryScratch : public AbstractScratch<DataType> {
public:
```

[↑ Back to docs](diskann_utils_cppm_docs.md)

### `Status`

```
        if (async) {
            Status status = Status::NotSupport("DiskAnn(): Async read not supported yet");
            RecoverableError(status);
```

[↑ Back to docs](diskann_utils_cppm_docs.md)

### `saved`

```
    u32 read_size_ = 0;
    u32 n_cmps_saved_ = 0; // saved cmp operations
    u32 n_cmps_ = 0;       // cmp operations
```

[↑ Back to docs](diskann_utils_cppm_docs.md)

### `scratch`

```
public:
    f32 *aligned_pqtable_dist_scratch_ = nullptr;
    f32 *aligned_dist_scratch_ = nullptr;
```

[↑ Back to docs](diskann_utils_cppm_docs.md)

### `scratch_`

```
public:
    f32 *aligned_pqtable_dist_scratch_ = nullptr;
    f32 *aligned_dist_scratch_ = nullptr;
```

[↑ Back to docs](diskann_utils_cppm_docs.md)

### `scratch_pool_`

```
public:
    ScratchStoreManager(ConcurrentQueue<T *> &query_scratch) : scratch_pool_(query_scratch) {
        scratch_ = query_scratch.Pop();
```

[↑ Back to docs](diskann_utils_cppm_docs.md)

### `search`

```

// AbstractScratch space for in-memory index based search
export template <typename DataType>
```

[↑ Back to docs](diskann_utils_cppm_docs.md)

### `search_l`

```
public:
    InMemQueryScratch(u32 search_l,
                      u32 indexing_l,
```

[↑ Back to docs](diskann_utils_cppm_docs.md)

### `second`

```
        size_t pre = cur_;
        while (cur_ < size_ && data_[cur_].expanded) { // find the second-closest unexpanded neighbor
            cur_++;
```

[↑ Back to docs](diskann_utils_cppm_docs.md)

### `sector_idx_`

```
    char *sector_scratch_ = nullptr; // at least [MAX_N_SECTOR_READS * SECTOR_LEN]
    size_t sector_idx_ = 0;          // index of the next [SECTOR_L...
```

[↑ Back to docs](diskann_utils_cppm_docs.md)

### `sector_scratch_`

```

    char *sector_scratch_ = nullptr; // at least [MAX_N_SECTOR_READS * SECTOR_LEN]
    size_t sector_idx_ = 0;          // index of the next [SECTOR_...
```

[↑ Back to docs](diskann_utils_cppm_docs.md)

### `size`

```
    u32 n_ios_ = 0;
    u32 read_size_ = 0;
    u32 n_cmps_saved_ = 0; // saved cmp operations
```

[↑ Back to docs](diskann_utils_cppm_docs.md)

### `size_`

```
    u32 n_ios_ = 0;
    u32 read_size_ = 0;
    u32 n_cmps_saved_ = 0; // saved cmp operations
```

[↑ Back to docs](diskann_utils_cppm_docs.md)

### `size_t`

```

        for (size_t reqs = 0; reqs < read_reqs.size(); reqs++) {
            file_desc_->Seek(read_reqs[reqs].offset);
```

[↑ Back to docs](diskann_utils_cppm_docs.md)

### `sizeof`

```
        if (lo < capacity_) {
            std::memmove(&data_[lo + 1], &data_[lo], (size_ - lo) * sizeof(Neighbor));
        }
```

[↑ Back to docs](diskann_utils_cppm_docs.md)

### `software`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](diskann_utils_cppm_docs.md)

### `space`

```

namespace infinity {
export struct QueryStats {
```

[↑ Back to docs](diskann_utils_cppm_docs.md)

### `specific`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](diskann_utils_cppm_docs.md)

### `start`

```
        auto it = std::lower_bound(data_.begin(), data_.begin() + size_, nbr);
        // if (it != data_.start()+size_ && (*it).id == nbr.id) {
     ...
```

[↑ Back to docs](diskann_utils_cppm_docs.md)

### `static`

```

    static std::unique_ptr<This> Make() { return std::make_unique<This>(); }

```

[↑ Back to docs](diskann_utils_cppm_docs.md)

### `static_cast`

```
            if (norm != 1.0f)
                rotated_query_[d] = aligned_query_float_[d] = static_cast<float>(query[d]) / norm;
            else
```

[↑ Back to docs](diskann_utils_cppm_docs.md)

### `stats`

```

    // queue stats
    uint64_t Size() {
```

[↑ Back to docs](diskann_utils_cppm_docs.md)

### `status`

```
import :default_values;
import :status;
import :local_file_handle;
```

[↑ Back to docs](diskann_utils_cppm_docs.md)

### `std`

```

import std.compat;
import third_party;
```

[↑ Back to docs](diskann_utils_cppm_docs.md)

### `store`

```
import :local_file_handle;
import :virtual_store;
import :diskann_dist_func;
```

[↑ Back to docs](diskann_utils_cppm_docs.md)

### `string`

```

    void Open(const std::string &file_path) {
        auto [data_file_handle, status] = VirtualStore::Open(file_path, FileAccessMode::kRead);
```

[↑ Back to docs](diskann_utils_cppm_docs.md)

### `struct`

```
namespace infinity {
export struct QueryStats {
    f32 total_us_ = 0;
```

[↑ Back to docs](diskann_utils_cppm_docs.md)

### `supported`

```
        if (async) {
            Status status = Status::NotSupport("DiskAnn(): Async read not supported yet");
            RecoverableError(status);
```

[↑ Back to docs](diskann_utils_cppm_docs.md)


## T

### `This`

```
export class AlignedFileReader {
    using This = AlignedFileReader;

```

[↑ Back to docs](diskann_utils_cppm_docs.md)

### `template`

```

export template <typename DataType>
class PQScratch {
```

[↑ Back to docs](diskann_utils_cppm_docs.md)

### `the`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](diskann_utils_cppm_docs.md)

### `third_party`

```
import std.compat;
import third_party;

```

[↑ Back to docs](diskann_utils_cppm_docs.md)

### `this`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](diskann_utils_cppm_docs.md)

### `total_us_`

```
export struct QueryStats {
    f32 total_us_ = 0;
    f32 io_us_ = 0;
```

[↑ Back to docs](diskann_utils_cppm_docs.md)

### `true`

```
    Neighbor ClosestUnexpanded() {
        data_[cur_].expanded = true;
        size_t pre = cur_;
```

[↑ Back to docs](diskann_utils_cppm_docs.md)

### `typedef`

```
class ConcurrentQueue {
    typedef std::chrono::microseconds chrono_us_t;
    typedef std::unique_lock<std::mutex> mutex_locker;
```

[↑ Back to docs](diskann_utils_cppm_docs.md)

### `typename`

```

export template <typename DataType>
class PQScratch {
```

[↑ Back to docs](diskann_utils_cppm_docs.md)


## U

### `Unless`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](diskann_utils_cppm_docs.md)

### `UnrecoverableError`

```
        if (!status.ok()) {
            UnrecoverableError(status.message());
        }
```

[↑ Back to docs](diskann_utils_cppm_docs.md)

### `u32`

```

    u32 n_4k_ = 0; // number of 4k reads
    u32 n_8k_ = 0;
```

[↑ Back to docs](diskann_utils_cppm_docs.md)

### `u64`

```
    // all 3 fields must be 512-aligned
    u64 offset; // read offset
    u64 len;    // read length
```

[↑ Back to docs](diskann_utils_cppm_docs.md)

### `uint32_t`

```

    void ResizeForNewL(uint32_t new_l) {
        if (new_l > L_) {
```

[↑ Back to docs](diskann_utils_cppm_docs.md)

### `uint64_t`

```
    // queue stats
    uint64_t Size() {
        mutex_locker lk(this->mut_);
```

[↑ Back to docs](diskann_utils_cppm_docs.md)

### `under`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](diskann_utils_cppm_docs.md)

### `unexpanded`

```
        size_t pre = cur_;
        while (cur_ < size_ && data_[cur_].expanded) { // find the second-closest unexpanded neighbor
            cur_++;
```

[↑ Back to docs](diskann_utils_cppm_docs.md)

### `unique_lock`

```
    typedef std::chrono::microseconds chrono_us_t;
    typedef std::unique_lock<std::mutex> mutex_locker;

```

[↑ Back to docs](diskann_utils_cppm_docs.md)

### `unique_ptr`

```
    u64 file_sz_;
    std::unique_ptr<LocalFileHandle> file_desc_;

```

[↑ Back to docs](diskann_utils_cppm_docs.md)

### `unlock`

```
        uint64_t ret = q_.size();
        lk.unlock();
        return ret;
```

[↑ Back to docs](diskann_utils_cppm_docs.md)

### `unordered_set`

```
    inline std::vector<f32> &OccludeFactor() { return this->occlude_factor_; }
    inline std::unordered_set<u32> &InsertedIntoPoolRs() { return this-...
```

[↑ Back to docs](diskann_utils_cppm_docs.md)

### `use`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](diskann_utils_cppm_docs.md)

### `used`

```

// Read request info, used in pq_flash_index
export struct AlignedRead {
```

[↑ Back to docs](diskann_utils_cppm_docs.md)

### `using`

```
export class AlignedFileReader {
    using This = AlignedFileReader;

```

[↑ Back to docs](diskann_utils_cppm_docs.md)


## V

### `Version`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](diskann_utils_cppm_docs.md)

### `VirtualStore`

```
    void Open(const std::string &file_path) {
        auto [data_file_handle, status] = VirtualStore::Open(file_path, FileAccessMode::kRead);
        ...
```

[↑ Back to docs](diskann_utils_cppm_docs.md)

### `vector`

```

    void Read(std::vector<AlignedRead> &read_reqs, bool async = false) {
        if (async) {
```

[↑ Back to docs](diskann_utils_cppm_docs.md)

### `virtual`

```
import :local_file_handle;
import :virtual_store;
import :diskann_dist_func;
```

[↑ Back to docs](diskann_utils_cppm_docs.md)

### `virtual_store`

```
import :local_file_handle;
import :virtual_store;
import :diskann_dist_func;
```

[↑ Back to docs](diskann_utils_cppm_docs.md)

### `visited_`

```

    std::unordered_set<size_t> visited_;
    NeighborPriorityQueue retset_;
```

[↑ Back to docs](diskann_utils_cppm_docs.md)

### `visited_reserve`

```
public:
    SsdQueryScratch(size_t aligned_dim, size_t visited_reserve) {
        size_t coord_alloc_size = RoundUp(sizeof(DataType) * aligned_dim, 25...
```

[↑ Back to docs](diskann_utils_cppm_docs.md)

### `void`

```
    u64 len;    // read length
    void *buf;  // read into buffer

```

[↑ Back to docs](diskann_utils_cppm_docs.md)


## W

### `WARRANTIES`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](diskann_utils_cppm_docs.md)

### `WITHOUT`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](diskann_utils_cppm_docs.md)

### `WaitForPopNotify`

```

    void WaitForPopNotify(chrono_us_t wait_time = chrono_us_t{10}) {
        mutex_locker lk(this->pop_mut_);
```

[↑ Back to docs](diskann_utils_cppm_docs.md)

### `WaitForPushNotify`

```
    // register for notifications
    void WaitForPushNotify(chrono_us_t wait_time = chrono_us_t{10}) {
        mutex_locker lk(this->push_mut_);
```

[↑ Back to docs](diskann_utils_cppm_docs.md)

### `wait_for`

```
        mutex_locker lk(this->push_mut_);
        this->push_cv_.wait_for(lk, wait_time);
        lk.unlock();
```

[↑ Back to docs](diskann_utils_cppm_docs.md)

### `wait_time`

```
    // register for notifications
    void WaitForPushNotify(chrono_us_t wait_time = chrono_us_t{10}) {
        mutex_locker lk(this->push_mut_);
```

[↑ Back to docs](diskann_utils_cppm_docs.md)

### `while`

```
        size_t pre = cur_;
        while (cur_ < size_ && data_[cur_].expanded) { // find the second-closest unexpanded neighbor
            cur_++;
```

[↑ Back to docs](diskann_utils_cppm_docs.md)

### `with`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](diskann_utils_cppm_docs.md)

### `writing`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](diskann_utils_cppm_docs.md)

### `www`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](diskann_utils_cppm_docs.md)


## Y

### `You`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](diskann_utils_cppm_docs.md)

### `yet`

```
        if (async) {
            Status status = Status::NotSupport("DiskAnn(): Async read not supported yet");
            RecoverableError(status);
```

[↑ Back to docs](diskann_utils_cppm_docs.md)

### `you`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](diskann_utils_cppm_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
