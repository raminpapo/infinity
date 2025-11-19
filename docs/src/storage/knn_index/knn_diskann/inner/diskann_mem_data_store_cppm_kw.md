# Keywords Index: diskann_mem_data_store.cppm

**Source:** `src/storage/knn_index/knn_diskann/inner/diskann_mem_data_store.cppm`
**Total Keywords:** 235

---


## A

### `ANY`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](diskann_mem_data_store_cppm_docs.md)

### `AbstractScratch`

```

    void PreprocessQuery(DataType *query, AbstractScratch<DataType> *query_scratch) const {
        if (query_scratch != nullptr) {
```

[↑ Back to docs](diskann_mem_data_store_cppm_docs.md)

### `AlignedFree`

```
        // data_ is freed in the destructor of std::unique_ptr
        // AlignedFree(data_);
    }
```

[↑ Back to docs](diskann_mem_data_store_cppm_docs.md)

### `AlignedQueryT`

```
        if (query_scratch != nullptr) {
            memcpy(query_scratch->AlignedQueryT(), query, sizeof(DataType) * dim_);
        } else {
```

[↑ Back to docs](diskann_mem_data_store_cppm_docs.md)

### `All`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](diskann_mem_data_store_cppm_docs.md)

### `AllocAligned`

```
        DataType *ptr;
        AllocAligned((void **)&ptr, this->capacity_ * aligned_dim_ * sizeof(DataType), 8 * sizeof(DataType));
        // auto p...
```

[↑ Back to docs](diskann_mem_data_store_cppm_docs.md)

### `Apache`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](diskann_mem_data_store_cppm_docs.md)

### `after`

```
            if (mem_clear_loc_start < new_location_start + num_locations) {
                // Clear only after the end of the new range.
            ...
```

[↑ Back to docs](diskann_mem_data_store_cppm_docs.md)

### `agreed`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](diskann_mem_data_store_cppm_docs.md)

### `aligned_alloc`

```
        AllocAligned((void **)&ptr, this->capacity_ * aligned_dim_ * sizeof(DataType), 8 * sizeof(DataType));
        // auto ptr = std::aligned_alloc...
```

[↑ Back to docs](diskann_mem_data_store_cppm_docs.md)

### `aligned_dim_`

```
        : capacity_(num_points), dim_(dim), distance_fn_(std::move(distance_fn)) {
        aligned_dim_ = RoundUp(dim, distance_fn.GetRequiredAlignmen...
```

[↑ Back to docs](diskann_mem_data_store_cppm_docs.md)

### `and`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](diskann_mem_data_store_cppm_docs.md)

### `apache`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](diskann_mem_data_store_cppm_docs.md)

### `applicable`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](diskann_mem_data_store_cppm_docs.md)

### `are`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](diskann_mem_data_store_cppm_docs.md)

### `assert`

```

#include <cassert>

```

[↑ Back to docs](diskann_mem_data_store_cppm_docs.md)

### `auto`

```
        AllocAligned((void **)&ptr, this->capacity_ * aligned_dim_ * sizeof(DataType), 8 * sizeof(DataType));
        // auto ptr = std::aligned_alloc...
```

[↑ Back to docs](diskann_mem_data_store_cppm_docs.md)


## B

### `BASIS`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](diskann_mem_data_store_cppm_docs.md)

### `beginning`

```
            if (mem_clear_loc_end_limit > new_location_start) {
                // Clear only up to the beginning of the new range.
                me...
```

[↑ Back to docs](diskann_mem_data_store_cppm_docs.md)


## C

### `CONDITIONS`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](diskann_mem_data_store_cppm_docs.md)

### `CalculateMedoid`

```
    // retun the index of min distance point from the center as the enter point
    size_t CalculateMedoid() const {
        std::unique_ptr<f32[]> ce...
```

[↑ Back to docs](diskann_mem_data_store_cppm_docs.md)

### `Capacity`

```

    size_t Capacity() const { return capacity_; }

```

[↑ Back to docs](diskann_mem_data_store_cppm_docs.md)

### `Clear`

```
            if (mem_clear_loc_start < new_location_start + num_locations) {
                // Clear only after the end of the new range.
            ...
```

[↑ Back to docs](diskann_mem_data_store_cppm_docs.md)

### `Compare`

```

    f32 GetDistance(DataType *query, size_t loc) const { return distance_fn_.Compare(query, data_ + loc * aligned_dim_, aligned_dim_); }

```

[↑ Back to docs](diskann_mem_data_store_cppm_docs.md)

### `CopyVectors`

```

        CopyVectors(old_location_start, new_location_start, num_locations);
        memset(data_ + aligned_dim_ * mem_clear_loc_start, 0, sizeof(Data...
```

[↑ Back to docs](diskann_mem_data_store_cppm_docs.md)

### `Copyright`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](diskann_mem_data_store_cppm_docs.md)

### `cannot`

```
        } else if (new_size < this->capacity_) {
            UnrecoverableError("DiskAnnMemDataStore::Expand(): cannot Expand to smaller size");
     ...
```

[↑ Back to docs](diskann_mem_data_store_cppm_docs.md)

### `capacity_`

```

    DiskAnnMemDataStore() : capacity_(0), dim_(0) {};
    DiskAnnMemDataStore(size_t num_points, size_t dim, DistanceFunc distance_fn)
```

[↑ Back to docs](diskann_mem_data_store_cppm_docs.md)

### `case`

```
    DistanceFunc distance_fn_;
    std::shared_ptr<f32[]> pre_computed_norms_; // in case we need to save vector norms for optimization
};
```

[↑ Back to docs](diskann_mem_data_store_cppm_docs.md)

### `cassert`

```

#include <cassert>

```

[↑ Back to docs](diskann_mem_data_store_cppm_docs.md)

### `center`

```

    // retun the index of min distance point from the center as the enter point
    size_t CalculateMedoid() const {
```

[↑ Back to docs](diskann_mem_data_store_cppm_docs.md)

### `char`

```
        for (size_t i = 0; i < max_prefetch_size; i += 64) {
            _mm_prefetch(((const char *)data_ + idx * aligned_dim_ * sizeof(DataType)) + ...
```

[↑ Back to docs](diskann_mem_data_store_cppm_docs.md)

### `class`

```
export template <typename DataType>
class DiskAnnMemDataStore {
public:
```

[↑ Back to docs](diskann_mem_data_store_cppm_docs.md)

### `clear`

```

        u32 mem_clear_loc_start = old_location_start;
        u32 mem_clear_loc_end_limit = old_location_start + num_locations;
```

[↑ Back to docs](diskann_mem_data_store_cppm_docs.md)

### `compat`

```

import std.compat;

```

[↑ Back to docs](diskann_mem_data_store_cppm_docs.md)

### `compliance`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](diskann_mem_data_store_cppm_docs.md)

### `const`

```

    size_t GetAlignedDim() const { return aligned_dim_; }

```

[↑ Back to docs](diskann_mem_data_store_cppm_docs.md)

### `copied`

```

        // If ranges are overlapping, make sure not to clear the newly copied data.
        if (new_location_start < old_location_start) {
```

[↑ Back to docs](diskann_mem_data_store_cppm_docs.md)

### `copy`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](diskann_mem_data_store_cppm_docs.md)

### `cur_vec`

```
            f32 &dist = distances[i];
            const DataType *cur_vec = data_ + i * aligned_dim_;
            dist = L2Distance<f32, DataType, f32...
```

[↑ Back to docs](diskann_mem_data_store_cppm_docs.md)


## D

### `DataType`

```
namespace infinity {
export template <typename DataType>
class DiskAnnMemDataStore {
```

[↑ Back to docs](diskann_mem_data_store_cppm_docs.md)

### `DiskAnnDistance`

```
    using This = DiskAnnMemDataStore<DataType>;
    using DistanceFunc = DiskAnnDistance<DataType>;
    using UniquePtrDataTypeAligned = std::unique_p...
```

[↑ Back to docs](diskann_mem_data_store_cppm_docs.md)

### `DiskAnnMemDataStore`

```
export template <typename DataType>
class DiskAnnMemDataStore {
public:
```

[↑ Back to docs](diskann_mem_data_store_cppm_docs.md)

### `DiskAnnMetricType`

```

    static This Make(size_t num_points, size_t dim, DiskAnnMetricType metric) {
        DistanceFunc distance_fn = DistanceFunc::Make(metric);
```

[↑ Back to docs](diskann_mem_data_store_cppm_docs.md)

### `DistanceFunc`

```
    using This = DiskAnnMemDataStore<DataType>;
    using DistanceFunc = DiskAnnDistance<DataType>;
    using UniquePtrDataTypeAligned = std::unique_p...
```

[↑ Back to docs](diskann_mem_data_store_cppm_docs.md)

### `data`

```

export module infinity_core:diskann_mem_data_store;

```

[↑ Back to docs](diskann_mem_data_store_cppm_docs.md)

### `data_`

```

export module infinity_core:diskann_mem_data_store;

```

[↑ Back to docs](diskann_mem_data_store_cppm_docs.md)

### `data_unique_`

```
        // auto ptr = std::aligned_alloc(8 * sizeof(DataType), this->capacity_ * aligned_dim_ * sizeof(DataType));
        data_unique_ = UniquePtrDat...
```

[↑ Back to docs](diskann_mem_data_store_cppm_docs.md)

### `decltype`

```
    using DistanceFunc = DiskAnnDistance<DataType>;
    using UniquePtrDataTypeAligned = std::unique_ptr<DataType[], decltype([](DataType *p) { std::f...
```

[↑ Back to docs](diskann_mem_data_store_cppm_docs.md)

### `defined`

```

#if defined(__GNUC__) && (defined(__x86_64__) || defined(__i386__))
#include <xmmintrin.h>
```

[↑ Back to docs](diskann_mem_data_store_cppm_docs.md)

### `destructor`

```
    ~DiskAnnMemDataStore() {
        // data_ is freed in the destructor of std::unique_ptr
        // AlignedFree(data_);
```

[↑ Back to docs](diskann_mem_data_store_cppm_docs.md)

### `dim`

```

    DiskAnnMemDataStore() : capacity_(0), dim_(0) {};
    DiskAnnMemDataStore(size_t num_points, size_t dim, DistanceFunc distance_fn)
```

[↑ Back to docs](diskann_mem_data_store_cppm_docs.md)

### `dim_`

```

    DiskAnnMemDataStore() : capacity_(0), dim_(0) {};
    DiskAnnMemDataStore(size_t num_points, size_t dim, DistanceFunc distance_fn)
```

[↑ Back to docs](diskann_mem_data_store_cppm_docs.md)

### `diskann_dist_func`

```

import :diskann_dist_func;
import :diskann_utils;
```

[↑ Back to docs](diskann_mem_data_store_cppm_docs.md)

### `diskann_mem_data_store`

```

export module infinity_core:diskann_mem_data_store;

```

[↑ Back to docs](diskann_mem_data_store_cppm_docs.md)

### `diskann_utils`

```
import :diskann_dist_func;
import :diskann_utils;
import :infinity_exception;
```

[↑ Back to docs](diskann_mem_data_store_cppm_docs.md)

### `dist`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](diskann_mem_data_store_cppm_docs.md)

### `distance`

```
    DiskAnnMemDataStore() : capacity_(0), dim_(0) {};
    DiskAnnMemDataStore(size_t num_points, size_t dim, DistanceFunc distance_fn)
        : capac...
```

[↑ Back to docs](diskann_mem_data_store_cppm_docs.md)

### `distance_fn`

```
    DiskAnnMemDataStore() : capacity_(0), dim_(0) {};
    DiskAnnMemDataStore(size_t num_points, size_t dim, DistanceFunc distance_fn)
        : capac...
```

[↑ Back to docs](diskann_mem_data_store_cppm_docs.md)

### `distance_fn_`

```
    DiskAnnMemDataStore(size_t num_points, size_t dim, DistanceFunc distance_fn)
        : capacity_(num_points), dim_(dim), distance_fn_(std::move(di...
```

[↑ Back to docs](diskann_mem_data_store_cppm_docs.md)

### `distances`

```
    void
    GetDistance(DataType *query, size_t *locations, const size_t location_count, f32 *distances, AbstractScratch<DataType> *query_scratch) co...
```

[↑ Back to docs](diskann_mem_data_store_cppm_docs.md)

### `distributed`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](diskann_mem_data_store_cppm_docs.md)


## E

### `Expand`

```
        if (new_num_points > capacity_) {
            return Expand(new_num_points);
        } else if (new_num_points < capacity_) {
```

[↑ Back to docs](diskann_mem_data_store_cppm_docs.md)

### `either`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](diskann_mem_data_store_cppm_docs.md)

### `elif`

```
#include <xmmintrin.h>
#elif defined(__GNUC__) && defined(__aarch64__)
#include <simde/x86/sse.h>
```

[↑ Back to docs](diskann_mem_data_store_cppm_docs.md)

### `else`

```
            return Expand(new_num_points);
        } else if (new_num_points < capacity_) {
            return Shrink(new_num_points);
```

[↑ Back to docs](diskann_mem_data_store_cppm_docs.md)

### `end`

```
#include <simde/x86/sse.h>
#endif

```

[↑ Back to docs](diskann_mem_data_store_cppm_docs.md)

### `endif`

```
#include <simde/x86/sse.h>
#endif

```

[↑ Back to docs](diskann_mem_data_store_cppm_docs.md)

### `enter`

```

    // retun the index of min distance point from the center as the enter point
    size_t CalculateMedoid() const {
```

[↑ Back to docs](diskann_mem_data_store_cppm_docs.md)

### `except`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](diskann_mem_data_store_cppm_docs.md)

### `exchange`

```
    DiskAnnMemDataStore(This &&other)
        : capacity_(std::exchange(other.capacity_, 0)), dim_(std::exchange(other.dim_, 0)), distance_fn_(std::mo...
```

[↑ Back to docs](diskann_mem_data_store_cppm_docs.md)

### `export`

```

export module infinity_core:diskann_mem_data_store;

```

[↑ Back to docs](diskann_mem_data_store_cppm_docs.md)

### `express`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](diskann_mem_data_store_cppm_docs.md)


## F

### `f32`

```

    f32 GetDistance(DataType *query, size_t loc) const { return distance_fn_.Compare(query, data_ + loc * aligned_dim_, aligned_dim_); }

```

[↑ Back to docs](diskann_mem_data_store_cppm_docs.md)

### `file`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](diskann_mem_data_store_cppm_docs.md)

### `file_handle`

```
import :infinity_exception;
import :local_file_handle;

```

[↑ Back to docs](diskann_mem_data_store_cppm_docs.md)

### `find`

```

        // find the min distance point from the center
        std::unique_ptr<f32[]> distances = std::make_unique<f32[]>(capacity_);
```

[↑ Back to docs](diskann_mem_data_store_cppm_docs.md)

### `for`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](diskann_mem_data_store_cppm_docs.md)

### `free`

```
    using DistanceFunc = DiskAnnDistance<DataType>;
    using UniquePtrDataTypeAligned = std::unique_ptr<DataType[], decltype([](DataType *p) { std::f...
```

[↑ Back to docs](diskann_mem_data_store_cppm_docs.md)

### `freed`

```
    ~DiskAnnMemDataStore() {
        // data_ is freed in the destructor of std::unique_ptr
        // AlignedFree(data_);
```

[↑ Back to docs](diskann_mem_data_store_cppm_docs.md)

### `from`

```

    void CopyVectors(size_t from_loc, size_t to_loc, size_t num_points) {
        assert(from_loc < this->capacity_);
```

[↑ Back to docs](diskann_mem_data_store_cppm_docs.md)

### `from_loc`

```

    void CopyVectors(size_t from_loc, size_t to_loc, size_t num_points) {
        assert(from_loc < this->capacity_);
```

[↑ Back to docs](diskann_mem_data_store_cppm_docs.md)


## G

### `GetAlignedDim`

```

    size_t GetAlignedDim() const { return aligned_dim_; }

```

[↑ Back to docs](diskann_mem_data_store_cppm_docs.md)

### `GetAlignmentFactor`

```

    size_t GetAlignmentFactor() const { return distance_fn_.GetRequiredAlignment(); }

```

[↑ Back to docs](diskann_mem_data_store_cppm_docs.md)

### `GetDims`

```

    size_t GetDims() const { return dim_; }

```

[↑ Back to docs](diskann_mem_data_store_cppm_docs.md)

### `GetDistance`

```

    f32 GetDistance(DataType *query, size_t loc) const { return distance_fn_.Compare(query, data_ + loc * aligned_dim_, aligned_dim_); }

```

[↑ Back to docs](diskann_mem_data_store_cppm_docs.md)

### `GetRequiredAlignment`

```
        : capacity_(num_points), dim_(dim), distance_fn_(std::move(distance_fn)) {
        aligned_dim_ = RoundUp(dim, distance_fn.GetRequiredAlignmen...
```

[↑ Back to docs](diskann_mem_data_store_cppm_docs.md)

### `GetVector`

```

    void GetVector(size_t idx, DataType *vector) const { memcpy(vector, data_ + idx * aligned_dim_, dim_ * sizeof(DataType)); }

```

[↑ Back to docs](diskann_mem_data_store_cppm_docs.md)

### `get`

```
        data_unique_ = UniquePtrDataTypeAligned(ptr);
        data_ = data_unique_.get();
        memset(data_, 0, this->capacity_ * aligned_dim_ * si...
```

[↑ Back to docs](diskann_mem_data_store_cppm_docs.md)

### `governing`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](diskann_mem_data_store_cppm_docs.md)


## H

### `https`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](diskann_mem_data_store_cppm_docs.md)


## I

### `Inc`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](diskann_mem_data_store_cppm_docs.md)

### `InfiniFlow`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](diskann_mem_data_store_cppm_docs.md)

### `ids`

```
    void
    GetDistance(DataType *preprocessed_query, std::vector<size_t> &ids, std::vector<f32> &distances, AbstractScratch<DataType> *query_scratch...
```

[↑ Back to docs](diskann_mem_data_store_cppm_docs.md)

### `idx`

```

    void GetVector(size_t idx, DataType *vector) const { memcpy(vector, data_ + idx * aligned_dim_, dim_ * sizeof(DataType)); }

```

[↑ Back to docs](diskann_mem_data_store_cppm_docs.md)

### `implied`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](diskann_mem_data_store_cppm_docs.md)

### `import`

```

import :diskann_dist_func;
import :diskann_utils;
```

[↑ Back to docs](diskann_mem_data_store_cppm_docs.md)

### `include`

```

#include <cassert>

```

[↑ Back to docs](diskann_mem_data_store_cppm_docs.md)

### `index`

```

    // retun the index of min distance point from the center as the enter point
    size_t CalculateMedoid() const {
```

[↑ Back to docs](diskann_mem_data_store_cppm_docs.md)

### `infinity`

```

export module infinity_core:diskann_mem_data_store;

```

[↑ Back to docs](diskann_mem_data_store_cppm_docs.md)

### `infinity_core`

```

export module infinity_core:diskann_mem_data_store;

```

[↑ Back to docs](diskann_mem_data_store_cppm_docs.md)

### `infinity_exception`

```
import :diskann_utils;
import :infinity_exception;
import :local_file_handle;
```

[↑ Back to docs](diskann_mem_data_store_cppm_docs.md)


## K

### `KIND`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](diskann_mem_data_store_cppm_docs.md)


## L

### `L2Distance`

```
            const DataType *cur_vec = data_ + i * aligned_dim_;
            dist = L2Distance<f32, DataType, f32>(cur_vec, center.get(), static_cast<u...
```

[↑ Back to docs](diskann_mem_data_store_cppm_docs.md)

### `LICENSE`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](diskann_mem_data_store_cppm_docs.md)

### `License`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](diskann_mem_data_store_cppm_docs.md)

### `Licensed`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](diskann_mem_data_store_cppm_docs.md)

### `Load`

```

    void Load(LocalFileHandle &load_file_handle) {}
    void Save(LocalFileHandle &save_file_handle) {}
```

[↑ Back to docs](diskann_mem_data_store_cppm_docs.md)

### `LocalFileHandle`

```

    void Load(LocalFileHandle &load_file_handle) {}
    void Save(LocalFileHandle &save_file_handle) {}
```

[↑ Back to docs](diskann_mem_data_store_cppm_docs.md)

### `language`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](diskann_mem_data_store_cppm_docs.md)

### `larger`

```
        } else if (new_size > this->capacity_) {
            UnrecoverableError("DiskAnnMemDataStore::Shrink(): cannot Shrink to larger size");
      ...
```

[↑ Back to docs](diskann_mem_data_store_cppm_docs.md)

### `law`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](diskann_mem_data_store_cppm_docs.md)

### `licenses`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](diskann_mem_data_store_cppm_docs.md)

### `limitations`

```
// See the License for the specific language governing permissions and
// limitations under the License.

```

[↑ Back to docs](diskann_mem_data_store_cppm_docs.md)

### `load_file_handle`

```

    void Load(LocalFileHandle &load_file_handle) {}
    void Save(LocalFileHandle &save_file_handle) {}
```

[↑ Back to docs](diskann_mem_data_store_cppm_docs.md)

### `loc`

```
import :infinity_exception;
import :local_file_handle;

```

[↑ Back to docs](diskann_mem_data_store_cppm_docs.md)

### `loc1`

```

    f32 GetDistance(const size_t loc1, const size_t loc2) const {
        return distance_fn_.Compare(data_ + loc1 * aligned_dim_, data_ + loc2 * ali...
```

[↑ Back to docs](diskann_mem_data_store_cppm_docs.md)

### `loc2`

```

    f32 GetDistance(const size_t loc1, const size_t loc2) const {
        return distance_fn_.Compare(data_ + loc1 * aligned_dim_, data_ + loc2 * ali...
```

[↑ Back to docs](diskann_mem_data_store_cppm_docs.md)

### `local_file_handle`

```
import :infinity_exception;
import :local_file_handle;

```

[↑ Back to docs](diskann_mem_data_store_cppm_docs.md)

### `location_count`

```
    void
    GetDistance(DataType *query, size_t *locations, const size_t location_count, f32 *distances, AbstractScratch<DataType> *query_scratch) co...
```

[↑ Back to docs](diskann_mem_data_store_cppm_docs.md)

### `locations`

```
    void
    GetDistance(DataType *query, size_t *locations, const size_t location_count, f32 *distances, AbstractScratch<DataType> *query_scratch) co...
```

[↑ Back to docs](diskann_mem_data_store_cppm_docs.md)


## M

### `Make`

```

    static This Make(size_t num_points, size_t dim, DiskAnnMetricType metric) {
        DistanceFunc distance_fn = DistanceFunc::Make(metric);
```

[↑ Back to docs](diskann_mem_data_store_cppm_docs.md)

### `MoveVectors`

```

    void MoveVectors(u32 old_location_start, u32 new_location_start, u32 num_locations) {
        if (num_locations == 0 || old_location_start == new...
```

[↑ Back to docs](diskann_mem_data_store_cppm_docs.md)

### `make`

```

        // If ranges are overlapping, make sure not to clear the newly copied data.
        if (new_location_start < old_location_start) {
```

[↑ Back to docs](diskann_mem_data_store_cppm_docs.md)

### `make_unique`

```
    size_t CalculateMedoid() const {
        std::unique_ptr<f32[]> center = std::make_unique<f32[]>(aligned_dim_);

```

[↑ Back to docs](diskann_mem_data_store_cppm_docs.md)

### `max_prefetch_size`

```
    void PrefetchVector(size_t idx) {
        size_t max_prefetch_size = (aligned_dim_ * sizeof(DataType) / 64) * 64;
        for (size_t i = 0; i < m...
```

[↑ Back to docs](diskann_mem_data_store_cppm_docs.md)

### `may`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](diskann_mem_data_store_cppm_docs.md)

### `mem_clear_loc_end_limit`

```
        u32 mem_clear_loc_start = old_location_start;
        u32 mem_clear_loc_end_limit = old_location_start + num_locations;

```

[↑ Back to docs](diskann_mem_data_store_cppm_docs.md)

### `mem_clear_loc_start`

```

        u32 mem_clear_loc_start = old_location_start;
        u32 mem_clear_loc_end_limit = old_location_start + num_locations;
```

[↑ Back to docs](diskann_mem_data_store_cppm_docs.md)

### `memcpy`

```

    void GetVector(size_t idx, DataType *vector) const { memcpy(vector, data_ + idx * aligned_dim_, dim_ * sizeof(DataType)); }

```

[↑ Back to docs](diskann_mem_data_store_cppm_docs.md)

### `memmove`

```
        for (size_t i = 0; i < num_pts; i++) {
            std::memmove(data_ + i * aligned_dim_, vectors + i * dim_, dim_ * sizeof(DataType));
      ...
```

[↑ Back to docs](diskann_mem_data_store_cppm_docs.md)

### `memset`

```
        data_ = data_unique_.get();
        memset(data_, 0, this->capacity_ * aligned_dim_ * sizeof(DataType));
    }
```

[↑ Back to docs](diskann_mem_data_store_cppm_docs.md)

### `metric`

```

    static This Make(size_t num_points, size_t dim, DiskAnnMetricType metric) {
        DistanceFunc distance_fn = DistanceFunc::Make(metric);
```

[↑ Back to docs](diskann_mem_data_store_cppm_docs.md)

### `min`

```
#if defined(__GNUC__) && (defined(__x86_64__) || defined(__i386__))
#include <xmmintrin.h>
#elif defined(__GNUC__) && defined(__aarch64__)
```

[↑ Back to docs](diskann_mem_data_store_cppm_docs.md)

### `min_dist`

```
        u32 min_idx = 0;
        f32 min_dist = distances[0];
        for (size_t i = 1; i < capacity_; i++) {
```

[↑ Back to docs](diskann_mem_data_store_cppm_docs.md)

### `min_idx`

```
        }
        u32 min_idx = 0;
        f32 min_dist = distances[0];
```

[↑ Back to docs](diskann_mem_data_store_cppm_docs.md)

### `module`

```

module;

```

[↑ Back to docs](diskann_mem_data_store_cppm_docs.md)

### `move`

```
    DiskAnnMemDataStore(size_t num_points, size_t dim, DistanceFunc distance_fn)
        : capacity_(num_points), dim_(dim), distance_fn_(std::move(di...
```

[↑ Back to docs](diskann_mem_data_store_cppm_docs.md)


## N

### `namespace`

```

namespace infinity {
export template <typename DataType>
```

[↑ Back to docs](diskann_mem_data_store_cppm_docs.md)

### `need`

```
    DistanceFunc distance_fn_;
    std::shared_ptr<f32[]> pre_computed_norms_; // in case we need to save vector norms for optimization
};
```

[↑ Back to docs](diskann_mem_data_store_cppm_docs.md)

### `new`

```

    size_t Resize(size_t new_num_points) {
        if (new_num_points > capacity_) {
```

[↑ Back to docs](diskann_mem_data_store_cppm_docs.md)

### `new_data`

```

        DataType *new_data = nullptr;
        AllocAligned((void **)&new_data, new_size * aligned_dim_ * sizeof(DataType), 8 * sizeof(DataType));
```

[↑ Back to docs](diskann_mem_data_store_cppm_docs.md)

### `new_location_start`

```

    void MoveVectors(u32 old_location_start, u32 new_location_start, u32 num_locations) {
        if (num_locations == 0 || old_location_start == new...
```

[↑ Back to docs](diskann_mem_data_store_cppm_docs.md)

### `new_num_points`

```

    size_t Resize(size_t new_num_points) {
        if (new_num_points > capacity_) {
```

[↑ Back to docs](diskann_mem_data_store_cppm_docs.md)

### `new_size`

```

    size_t Expand(const size_t new_size) {
        if (new_size == this->capacity_) {
```

[↑ Back to docs](diskann_mem_data_store_cppm_docs.md)

### `newly`

```

        // If ranges are overlapping, make sure not to clear the newly copied data.
        if (new_location_start < old_location_start) {
```

[↑ Back to docs](diskann_mem_data_store_cppm_docs.md)

### `norms`

```
          aligned_dim_(std::exchange(other.aligned_dim_, 0)), data_unique_(std::move(other.data_unique_)), data_(std::move(other.data_)),
          pr...
```

[↑ Back to docs](diskann_mem_data_store_cppm_docs.md)

### `not`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](diskann_mem_data_store_cppm_docs.md)

### `null`

```
    void PreprocessQuery(DataType *query, AbstractScratch<DataType> *query_scratch) const {
        if (query_scratch != nullptr) {
            memcpy...
```

[↑ Back to docs](diskann_mem_data_store_cppm_docs.md)

### `nullptr`

```
    void PreprocessQuery(DataType *query, AbstractScratch<DataType> *query_scratch) const {
        if (query_scratch != nullptr) {
            memcpy...
```

[↑ Back to docs](diskann_mem_data_store_cppm_docs.md)

### `num_locations`

```

    void MoveVectors(u32 old_location_start, u32 new_location_start, u32 num_locations) {
        if (num_locations == 0 || old_location_start == new...
```

[↑ Back to docs](diskann_mem_data_store_cppm_docs.md)

### `num_points`

```
    DiskAnnMemDataStore() : capacity_(0), dim_(0) {};
    DiskAnnMemDataStore(size_t num_points, size_t dim, DistanceFunc distance_fn)
        : capac...
```

[↑ Back to docs](diskann_mem_data_store_cppm_docs.md)

### `num_pts`

```

    void PopulateData(DataType *vectors, size_t num_pts) {
        memset(data_, 0, num_pts * aligned_dim_ * sizeof(DataType));
```

[↑ Back to docs](diskann_mem_data_store_cppm_docs.md)


## O

### `obtain`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](diskann_mem_data_store_cppm_docs.md)

### `offset`

```
    void SetVector(size_t loc, DataType *vector) {
        size_t offset = loc * aligned_dim_;
        memset(data_ + offset, 0, aligned_dim_ * sizeof...
```

[↑ Back to docs](diskann_mem_data_store_cppm_docs.md)

### `old_location_start`

```

    void MoveVectors(u32 old_location_start, u32 new_location_start, u32 num_locations) {
        if (num_locations == 0 || old_location_start == new...
```

[↑ Back to docs](diskann_mem_data_store_cppm_docs.md)

### `only`

```
            if (mem_clear_loc_start < new_location_start + num_locations) {
                // Clear only after the end of the new range.
            ...
```

[↑ Back to docs](diskann_mem_data_store_cppm_docs.md)

### `operator`

```

    DiskAnnMemDataStore &operator=(This &&other) {
        if (this != &other) {
```

[↑ Back to docs](diskann_mem_data_store_cppm_docs.md)

### `optimization`

```
    DistanceFunc distance_fn_;
    std::shared_ptr<f32[]> pre_computed_norms_; // in case we need to save vector norms for optimization
};
```

[↑ Back to docs](diskann_mem_data_store_cppm_docs.md)

### `org`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](diskann_mem_data_store_cppm_docs.md)

### `other`

```

    DiskAnnMemDataStore(This &&other)
        : capacity_(std::exchange(other.capacity_, 0)), dim_(std::exchange(other.dim_, 0)), distance_fn_(std::m...
```

[↑ Back to docs](diskann_mem_data_store_cppm_docs.md)

### `overlapping`

```

        // If ranges are overlapping, make sure not to clear the newly copied data.
        if (new_location_start < old_location_start) {
```

[↑ Back to docs](diskann_mem_data_store_cppm_docs.md)


## P

### `PopulateData`

```

    void PopulateData(DataType *vectors, size_t num_pts) {
        memset(data_, 0, num_pts * aligned_dim_ * sizeof(DataType));
```

[↑ Back to docs](diskann_mem_data_store_cppm_docs.md)

### `PrefetchVector`

```

    void PrefetchVector(size_t idx) {
        size_t max_prefetch_size = (aligned_dim_ * sizeof(DataType) / 64) * 64;
```

[↑ Back to docs](diskann_mem_data_store_cppm_docs.md)

### `PreprocessBasePoints`

```
        if (distance_fn_.PreprocessingRequired()) {
            distance_fn_.PreprocessBasePoints(data_, this->aligned_dim_, num_pts);
        }
```

[↑ Back to docs](diskann_mem_data_store_cppm_docs.md)

### `PreprocessQuery`

```

    void PreprocessQuery(DataType *query, AbstractScratch<DataType> *query_scratch) const {
        if (query_scratch != nullptr) {
```

[↑ Back to docs](diskann_mem_data_store_cppm_docs.md)

### `PreprocessingRequired`

```

        if (distance_fn_.PreprocessingRequired()) {
            distance_fn_.PreprocessBasePoints(data_, this->aligned_dim_, num_pts);
```

[↑ Back to docs](diskann_mem_data_store_cppm_docs.md)

### `permissions`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](diskann_mem_data_store_cppm_docs.md)

### `point`

```
    DiskAnnMemDataStore() : capacity_(0), dim_(0) {};
    DiskAnnMemDataStore(size_t num_points, size_t dim, DistanceFunc distance_fn)
        : capac...
```

[↑ Back to docs](diskann_mem_data_store_cppm_docs.md)

### `pre_computed_norms_`

```
          aligned_dim_(std::exchange(other.aligned_dim_, 0)), data_unique_(std::move(other.data_unique_)), data_(std::move(other.data_)),
          pr...
```

[↑ Back to docs](diskann_mem_data_store_cppm_docs.md)

### `preprocessed_query`

```
    void
    GetDistance(DataType *preprocessed_query, std::vector<size_t> &ids, std::vector<f32> &distances, AbstractScratch<DataType> *query_scratch...
```

[↑ Back to docs](diskann_mem_data_store_cppm_docs.md)

### `private`

```

private:
    size_t capacity_;
```

[↑ Back to docs](diskann_mem_data_store_cppm_docs.md)

### `ptr`

```
    using DistanceFunc = DiskAnnDistance<DataType>;
    using UniquePtrDataTypeAligned = std::unique_ptr<DataType[], decltype([](DataType *p) { std::f...
```

[↑ Back to docs](diskann_mem_data_store_cppm_docs.md)

### `public`

```
class DiskAnnMemDataStore {
public:
    using This = DiskAnnMemDataStore<DataType>;
```

[↑ Back to docs](diskann_mem_data_store_cppm_docs.md)


## Q

### `query`

```

    void PreprocessQuery(DataType *query, AbstractScratch<DataType> *query_scratch) const {
        if (query_scratch != nullptr) {
```

[↑ Back to docs](diskann_mem_data_store_cppm_docs.md)

### `query_scratch`

```

    void PreprocessQuery(DataType *query, AbstractScratch<DataType> *query_scratch) const {
        if (query_scratch != nullptr) {
```

[↑ Back to docs](diskann_mem_data_store_cppm_docs.md)


## R

### `Read`

```
        for (size_t i = 0; i < num_pts; i++) {
            file_handle.Read(data_ + i * aligned_dim_, dim_ * sizeof(DataType));
            memset(dat...
```

[↑ Back to docs](diskann_mem_data_store_cppm_docs.md)

### `Resize`

```

    size_t Resize(size_t new_num_points) {
        if (new_num_points > capacity_) {
```

[↑ Back to docs](diskann_mem_data_store_cppm_docs.md)

### `RoundUp`

```
        : capacity_(num_points), dim_(dim), distance_fn_(std::move(distance_fn)) {
        aligned_dim_ = RoundUp(dim, distance_fn.GetRequiredAlignmen...
```

[↑ Back to docs](diskann_mem_data_store_cppm_docs.md)

### `range`

```

        // If ranges are overlapping, make sure not to clear the newly copied data.
        if (new_location_start < old_location_start) {
```

[↑ Back to docs](diskann_mem_data_store_cppm_docs.md)

### `ranges`

```

        // If ranges are overlapping, make sure not to clear the newly copied data.
        if (new_location_start < old_location_start) {
```

[↑ Back to docs](diskann_mem_data_store_cppm_docs.md)

### `required`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](diskann_mem_data_store_cppm_docs.md)

### `reserved`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](diskann_mem_data_store_cppm_docs.md)

### `reset`

```
        memcpy(new_data, data_, this->capacity_ * aligned_dim_ * sizeof(DataType));
        data_unique_.reset(new_data);
        data_ = data_unique_...
```

[↑ Back to docs](diskann_mem_data_store_cppm_docs.md)

### `resize`

```
        if (distances.size() < ids.size()) {
            distances.resize(ids.size());
        }
```

[↑ Back to docs](diskann_mem_data_store_cppm_docs.md)

### `retun`

```

    // retun the index of min distance point from the center as the enter point
    size_t CalculateMedoid() const {
```

[↑ Back to docs](diskann_mem_data_store_cppm_docs.md)

### `return`

```
        }
        return *this;
    }
```

[↑ Back to docs](diskann_mem_data_store_cppm_docs.md)

### `rights`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](diskann_mem_data_store_cppm_docs.md)


## S

### `Save`

```
    void Load(LocalFileHandle &load_file_handle) {}
    void Save(LocalFileHandle &save_file_handle) {}

```

[↑ Back to docs](diskann_mem_data_store_cppm_docs.md)

### `See`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](diskann_mem_data_store_cppm_docs.md)

### `SetVector`

```

    void SetVector(size_t loc, DataType *vector) {
        size_t offset = loc * aligned_dim_;
```

[↑ Back to docs](diskann_mem_data_store_cppm_docs.md)

### `Shrink`

```
        } else if (new_num_points < capacity_) {
            return Shrink(new_num_points);
        } else {
```

[↑ Back to docs](diskann_mem_data_store_cppm_docs.md)

### `save`

```
    void Load(LocalFileHandle &load_file_handle) {}
    void Save(LocalFileHandle &save_file_handle) {}

```

[↑ Back to docs](diskann_mem_data_store_cppm_docs.md)

### `save_file_handle`

```
    void Load(LocalFileHandle &load_file_handle) {}
    void Save(LocalFileHandle &save_file_handle) {}

```

[↑ Back to docs](diskann_mem_data_store_cppm_docs.md)

### `shared_ptr`

```
    DistanceFunc distance_fn_;
    std::shared_ptr<f32[]> pre_computed_norms_; // in case we need to save vector norms for optimization
};
```

[↑ Back to docs](diskann_mem_data_store_cppm_docs.md)

### `simde`

```
#elif defined(__GNUC__) && defined(__aarch64__)
#include <simde/x86/sse.h>
#endif
```

[↑ Back to docs](diskann_mem_data_store_cppm_docs.md)

### `size`

```
    DiskAnnMemDataStore() : capacity_(0), dim_(0) {};
    DiskAnnMemDataStore(size_t num_points, size_t dim, DistanceFunc distance_fn)
        : capac...
```

[↑ Back to docs](diskann_mem_data_store_cppm_docs.md)

### `size_t`

```
    DiskAnnMemDataStore() : capacity_(0), dim_(0) {};
    DiskAnnMemDataStore(size_t num_points, size_t dim, DistanceFunc distance_fn)
        : capac...
```

[↑ Back to docs](diskann_mem_data_store_cppm_docs.md)

### `sizeof`

```
        DataType *ptr;
        AllocAligned((void **)&ptr, this->capacity_ * aligned_dim_ * sizeof(DataType), 8 * sizeof(DataType));
        // auto p...
```

[↑ Back to docs](diskann_mem_data_store_cppm_docs.md)

### `smaller`

```
        } else if (new_size < this->capacity_) {
            UnrecoverableError("DiskAnnMemDataStore::Expand(): cannot Expand to smaller size");
     ...
```

[↑ Back to docs](diskann_mem_data_store_cppm_docs.md)

### `software`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](diskann_mem_data_store_cppm_docs.md)

### `specific`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](diskann_mem_data_store_cppm_docs.md)

### `sse`

```

#include <cassert>

```

[↑ Back to docs](diskann_mem_data_store_cppm_docs.md)

### `static`

```

    static This Make(size_t num_points, size_t dim, DiskAnnMetricType metric) {
        DistanceFunc distance_fn = DistanceFunc::Make(metric);
```

[↑ Back to docs](diskann_mem_data_store_cppm_docs.md)

### `static_cast`

```
            const DataType *cur_vec = data_ + i * aligned_dim_;
            dist = L2Distance<f32, DataType, f32>(cur_vec, center.get(), static_cast<u...
```

[↑ Back to docs](diskann_mem_data_store_cppm_docs.md)

### `std`

```

import std.compat;

```

[↑ Back to docs](diskann_mem_data_store_cppm_docs.md)

### `sure`

```

        // If ranges are overlapping, make sure not to clear the newly copied data.
        if (new_location_start < old_location_start) {
```

[↑ Back to docs](diskann_mem_data_store_cppm_docs.md)


## T

### `This`

```
public:
    using This = DiskAnnMemDataStore<DataType>;
    using DistanceFunc = DiskAnnDistance<DataType>;
```

[↑ Back to docs](diskann_mem_data_store_cppm_docs.md)

### `template`

```
namespace infinity {
export template <typename DataType>
class DiskAnnMemDataStore {
```

[↑ Back to docs](diskann_mem_data_store_cppm_docs.md)

### `the`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](diskann_mem_data_store_cppm_docs.md)

### `this`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](diskann_mem_data_store_cppm_docs.md)

### `to_loc`

```

    void CopyVectors(size_t from_loc, size_t to_loc, size_t num_points) {
        assert(from_loc < this->capacity_);
```

[↑ Back to docs](diskann_mem_data_store_cppm_docs.md)

### `typename`

```
namespace infinity {
export template <typename DataType>
class DiskAnnMemDataStore {
```

[↑ Back to docs](diskann_mem_data_store_cppm_docs.md)


## U

### `UniquePtrDataTypeAligned`

```
    using DistanceFunc = DiskAnnDistance<DataType>;
    using UniquePtrDataTypeAligned = std::unique_ptr<DataType[], decltype([](DataType *p) { std::f...
```

[↑ Back to docs](diskann_mem_data_store_cppm_docs.md)

### `Unless`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](diskann_mem_data_store_cppm_docs.md)

### `UnrecoverableError`

```
        if (num_pts > this->capacity_) {
            UnrecoverableError("DiskAnnMemDataStore::PopulateData(): num_pts > capacity_");
        }
```

[↑ Back to docs](diskann_mem_data_store_cppm_docs.md)

### `u32`

```

    void MoveVectors(u32 old_location_start, u32 new_location_start, u32 num_locations) {
        if (num_locations == 0 || old_location_start == new...
```

[↑ Back to docs](diskann_mem_data_store_cppm_docs.md)

### `under`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](diskann_mem_data_store_cppm_docs.md)

### `unique_ptr`

```
    using DistanceFunc = DiskAnnDistance<DataType>;
    using UniquePtrDataTypeAligned = std::unique_ptr<DataType[], decltype([](DataType *p) { std::f...
```

[↑ Back to docs](diskann_mem_data_store_cppm_docs.md)

### `use`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](diskann_mem_data_store_cppm_docs.md)

### `using`

```
public:
    using This = DiskAnnMemDataStore<DataType>;
    using DistanceFunc = DiskAnnDistance<DataType>;
```

[↑ Back to docs](diskann_mem_data_store_cppm_docs.md)


## V

### `Version`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](diskann_mem_data_store_cppm_docs.md)

### `vector`

```

    void PopulateData(DataType *vectors, size_t num_pts) {
        memset(data_, 0, num_pts * aligned_dim_ * sizeof(DataType));
```

[↑ Back to docs](diskann_mem_data_store_cppm_docs.md)

### `vectors`

```

    void PopulateData(DataType *vectors, size_t num_pts) {
        memset(data_, 0, num_pts * aligned_dim_ * sizeof(DataType));
```

[↑ Back to docs](diskann_mem_data_store_cppm_docs.md)

### `void`

```
        DataType *ptr;
        AllocAligned((void **)&ptr, this->capacity_ * aligned_dim_ * sizeof(DataType), 8 * sizeof(DataType));
        // auto p...
```

[↑ Back to docs](diskann_mem_data_store_cppm_docs.md)


## W

### `WARRANTIES`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](diskann_mem_data_store_cppm_docs.md)

### `WITHOUT`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](diskann_mem_data_store_cppm_docs.md)

### `with`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](diskann_mem_data_store_cppm_docs.md)

### `writing`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](diskann_mem_data_store_cppm_docs.md)

### `www`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](diskann_mem_data_store_cppm_docs.md)


## X

### `x86`

```

#if defined(__GNUC__) && (defined(__x86_64__) || defined(__i386__))
#include <xmmintrin.h>
```

[↑ Back to docs](diskann_mem_data_store_cppm_docs.md)

### `xmmintrin`

```
#if defined(__GNUC__) && (defined(__x86_64__) || defined(__i386__))
#include <xmmintrin.h>
#elif defined(__GNUC__) && defined(__aarch64__)
```

[↑ Back to docs](diskann_mem_data_store_cppm_docs.md)


## Y

### `You`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](diskann_mem_data_store_cppm_docs.md)

### `you`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](diskann_mem_data_store_cppm_docs.md)


## _

### `_mm_prefetch`

```
        for (size_t i = 0; i < max_prefetch_size; i += 64) {
            _mm_prefetch(((const char *)data_ + idx * aligned_dim_ * sizeof(DataType)) + ...
```

[↑ Back to docs](diskann_mem_data_store_cppm_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
