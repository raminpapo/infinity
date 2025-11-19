# Keywords Index: diskann_mem_graph_store.cppm

**Source:** `src/storage/knn_index/knn_diskann/inner/diskann_mem_graph_store.cppm`
**Total Keywords:** 162

---


## A

### `ANY`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](diskann_mem_graph_store_cppm_docs.md)

### `AddNeighbour`

```

    void AddNeighbour(const size_t vertex_id, const size_t neighbour_id) {
        graph_[vertex_id].emplace_back(neighbour_id);
```

[↑ Back to docs](diskann_mem_graph_store_cppm_docs.md)

### `All`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](diskann_mem_graph_store_cppm_docs.md)

### `Apache`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](diskann_mem_graph_store_cppm_docs.md)

### `Append`

```

        save_handle.Append(&index_size, sizeof(size_t));
        save_handle.Append(&max_degree, sizeof(u32));
```

[↑ Back to docs](diskann_mem_graph_store_cppm_docs.md)

### `agreed`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](diskann_mem_graph_store_cppm_docs.md)

### `and`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](diskann_mem_graph_store_cppm_docs.md)

### `apache`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](diskann_mem_graph_store_cppm_docs.md)

### `applicable`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](diskann_mem_graph_store_cppm_docs.md)

### `assign`

```
    void SetNeighbours(const size_t vertex_id, const VectorStruct &neighbours) {
        graph_[vertex_id].assign(neighbours.begin(), neighbours.end()...
```

[↑ Back to docs](diskann_mem_graph_store_cppm_docs.md)


## B

### `BASIS`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](diskann_mem_graph_store_cppm_docs.md)

### `begin`

```
    void SetNeighbours(const size_t vertex_id, const VectorStruct &neighbours) {
        graph_[vertex_id].assign(neighbours.begin(), neighbours.end()...
```

[↑ Back to docs](diskann_mem_graph_store_cppm_docs.md)

### `bytes`

```

        size_t bytes_read = 28; // meta data size
        size_t nodes_read = 0;  // number of nodes read
```

[↑ Back to docs](diskann_mem_graph_store_cppm_docs.md)

### `bytes_read`

```

        size_t bytes_read = 28; // meta data size
        size_t nodes_read = 0;  // number of nodes read
```

[↑ Back to docs](diskann_mem_graph_store_cppm_docs.md)


## C

### `CONDITIONS`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](diskann_mem_graph_store_cppm_docs.md)

### `ClearGraph`

```

    void ClearGraph() { graph_.clear(); }

```

[↑ Back to docs](diskann_mem_graph_store_cppm_docs.md)

### `ClearNeighbours`

```

    void ClearNeighbours(const size_t vertex_id) { graph_[vertex_id].clear(); }

```

[↑ Back to docs](diskann_mem_graph_store_cppm_docs.md)

### `Copyright`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](diskann_mem_graph_store_cppm_docs.md)

### `capacity`

```

    DiskAnnMemGraphStore() : capacity_(0), reserve_graph_degree_(0), graph_(0), max_range_of_graph_(0), max_observecd_degree_(0) {}

```

[↑ Back to docs](diskann_mem_graph_store_cppm_docs.md)

### `capacity_`

```

    DiskAnnMemGraphStore() : capacity_(0), reserve_graph_degree_(0), graph_(0), max_range_of_graph_(0), max_observecd_degree_(0) {}

```

[↑ Back to docs](diskann_mem_graph_store_cppm_docs.md)

### `class`

```
namespace infinity {
export class DiskAnnMemGraphStore {
public:
```

[↑ Back to docs](diskann_mem_graph_store_cppm_docs.md)

### `clear`

```

    void ClearNeighbours(const size_t vertex_id) { graph_[vertex_id].clear(); }

```

[↑ Back to docs](diskann_mem_graph_store_cppm_docs.md)

### `compliance`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](diskann_mem_graph_store_cppm_docs.md)

### `const`

```

    size_t GetTotalPoints() const { return this->capacity_; }

```

[↑ Back to docs](diskann_mem_graph_store_cppm_docs.md)

### `copy`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](diskann_mem_graph_store_cppm_docs.md)


## D

### `DiskAnnMemGraphStore`

```
namespace infinity {
export class DiskAnnMemGraphStore {
public:
```

[↑ Back to docs](diskann_mem_graph_store_cppm_docs.md)

### `data`

```

        size_t bytes_read = 28; // meta data size
        size_t nodes_read = 0;  // number of nodes read
```

[↑ Back to docs](diskann_mem_graph_store_cppm_docs.md)

### `default`

```

    ~DiskAnnMemGraphStore() = default;

```

[↑ Back to docs](diskann_mem_graph_store_cppm_docs.md)

### `degree`

```

    DiskAnnMemGraphStore() : capacity_(0), reserve_graph_degree_(0), graph_(0), max_range_of_graph_(0), max_observecd_degree_(0) {}

```

[↑ Back to docs](diskann_mem_graph_store_cppm_docs.md)

### `dis`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](diskann_mem_graph_store_cppm_docs.md)

### `diskann_mem_graph_store`

```

export module infinity_core:diskann_mem_graph_store;

```

[↑ Back to docs](diskann_mem_graph_store_cppm_docs.md)

### `distributed`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](diskann_mem_graph_store_cppm_docs.md)


## E

### `either`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](diskann_mem_graph_store_cppm_docs.md)

### `emplace_back`

```
    void AddNeighbour(const size_t vertex_id, const size_t neighbour_id) {
        graph_[vertex_id].emplace_back(neighbour_id);
        if (graph_[ve...
```

[↑ Back to docs](diskann_mem_graph_store_cppm_docs.md)

### `end`

```

        save_handle.Append(&index_size, sizeof(size_t));
        save_handle.Append(&max_degree, sizeof(u32));
```

[↑ Back to docs](diskann_mem_graph_store_cppm_docs.md)

### `enterpoint`

```

    // return std::tuple of (load_point_num, enterpoint, frozen_pts)
    std::tuple<size_t, size_t, size_t> Load(LocalFileHandle &load_handle, size_t...
```

[↑ Back to docs](diskann_mem_graph_store_cppm_docs.md)

### `except`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](diskann_mem_graph_store_cppm_docs.md)

### `exchange`

```
    DiskAnnMemGraphStore(This &&other)
        : capacity_(std::exchange(other.capacity_, 0)), reserve_graph_degree_(std::exchange(other.reserve_graph...
```

[↑ Back to docs](diskann_mem_graph_store_cppm_docs.md)

### `expected_file_size`

```
    std::tuple<size_t, size_t, size_t> Load(LocalFileHandle &load_handle, size_t expected_num_points) {
        size_t expected_file_size = 0;
       ...
```

[↑ Back to docs](diskann_mem_graph_store_cppm_docs.md)

### `expected_num_points`

```
    // return std::tuple of (load_point_num, enterpoint, frozen_pts)
    std::tuple<size_t, size_t, size_t> Load(LocalFileHandle &load_handle, size_t ...
```

[↑ Back to docs](diskann_mem_graph_store_cppm_docs.md)

### `export`

```

export module infinity_core:diskann_mem_graph_store;

```

[↑ Back to docs](diskann_mem_graph_store_cppm_docs.md)

### `express`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](diskann_mem_graph_store_cppm_docs.md)


## F

### `file`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](diskann_mem_graph_store_cppm_docs.md)

### `file_frozen_pts`

```
        size_t start = 0; // enterpoint
        size_t file_frozen_pts = 0;
        load_handle.Read(&expected_file_size, sizeof(size_t));
```

[↑ Back to docs](diskann_mem_graph_store_cppm_docs.md)

### `for`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](diskann_mem_graph_store_cppm_docs.md)

### `frozen_pts`

```

    // return std::tuple of (load_point_num, enterpoint, frozen_pts)
    std::tuple<size_t, size_t, size_t> Load(LocalFileHandle &load_handle, size_t...
```

[↑ Back to docs](diskann_mem_graph_store_cppm_docs.md)


## G

### `GetMaxObservedDegree`

```

    size_t GetMaxObservedDegree() const { return max_observecd_degree_; }

```

[↑ Back to docs](diskann_mem_graph_store_cppm_docs.md)

### `GetMaxRangeOfGraph`

```

    size_t GetMaxRangeOfGraph() const { return max_range_of_graph_; }

```

[↑ Back to docs](diskann_mem_graph_store_cppm_docs.md)

### `GetNeighbours`

```

    VectorStruct &GetNeighbours(const size_t vertex_id) { return graph_[vertex_id]; }

```

[↑ Back to docs](diskann_mem_graph_store_cppm_docs.md)

### `GetTotalPoints`

```

    size_t GetTotalPoints() const { return this->capacity_; }

```

[↑ Back to docs](diskann_mem_graph_store_cppm_docs.md)

### `GraphStruct`

```
    using This = DiskAnnMemGraphStore;
    using GraphStruct = std::vector<std::vector<size_t>>;
    using VectorStruct = std::vector<size_t>;
```

[↑ Back to docs](diskann_mem_graph_store_cppm_docs.md)

### `gen`

```
        std::random_device rd;
        std::mt19937 gen(rd());
        std::uniform_int_distribution<size_t> dis(0, num_points - 1);
```

[↑ Back to docs](diskann_mem_graph_store_cppm_docs.md)

### `governing`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](diskann_mem_graph_store_cppm_docs.md)

### `graph`

```

export module infinity_core:diskann_mem_graph_store;

```

[↑ Back to docs](diskann_mem_graph_store_cppm_docs.md)

### `graph_`

```

export module infinity_core:diskann_mem_graph_store;

```

[↑ Back to docs](diskann_mem_graph_store_cppm_docs.md)


## H

### `https`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](diskann_mem_graph_store_cppm_docs.md)


## I

### `Inc`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](diskann_mem_graph_store_cppm_docs.md)

### `InfiniFlow`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](diskann_mem_graph_store_cppm_docs.md)

### `InitRandomKnn`

```

    void InitRandomKnn(size_t num_points) {
        std::random_device rd;
```

[↑ Back to docs](diskann_mem_graph_store_cppm_docs.md)

### `implied`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](diskann_mem_graph_store_cppm_docs.md)

### `import`

```

import :local_file_handle;

```

[↑ Back to docs](diskann_mem_graph_store_cppm_docs.md)

### `index_size`

```
    void Save(LocalFileHandle &save_handle, size_t num_points, size_t num_frozen_points, size_t start) {
        size_t index_size = 28; // init size ...
```

[↑ Back to docs](diskann_mem_graph_store_cppm_docs.md)

### `infinity`

```

export module infinity_core:diskann_mem_graph_store;

```

[↑ Back to docs](diskann_mem_graph_store_cppm_docs.md)

### `infinity_core`

```

export module infinity_core:diskann_mem_graph_store;

```

[↑ Back to docs](diskann_mem_graph_store_cppm_docs.md)

### `init`

```

export module infinity_core:diskann_mem_graph_store;

```

[↑ Back to docs](diskann_mem_graph_store_cppm_docs.md)


## K

### `KIND`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](diskann_mem_graph_store_cppm_docs.md)


## L

### `LICENSE`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](diskann_mem_graph_store_cppm_docs.md)

### `License`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](diskann_mem_graph_store_cppm_docs.md)

### `Licensed`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](diskann_mem_graph_store_cppm_docs.md)

### `Load`

```
    // return std::tuple of (load_point_num, enterpoint, frozen_pts)
    std::tuple<size_t, size_t, size_t> Load(LocalFileHandle &load_handle, size_t ...
```

[↑ Back to docs](diskann_mem_graph_store_cppm_docs.md)

### `LocalFileHandle`

```
    // return std::tuple of (load_point_num, enterpoint, frozen_pts)
    std::tuple<size_t, size_t, size_t> Load(LocalFileHandle &load_handle, size_t ...
```

[↑ Back to docs](diskann_mem_graph_store_cppm_docs.md)

### `language`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](diskann_mem_graph_store_cppm_docs.md)

### `law`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](diskann_mem_graph_store_cppm_docs.md)

### `licenses`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](diskann_mem_graph_store_cppm_docs.md)

### `limitations`

```
// See the License for the specific language governing permissions and
// limitations under the License.

```

[↑ Back to docs](diskann_mem_graph_store_cppm_docs.md)

### `load_handle`

```
    // return std::tuple of (load_point_num, enterpoint, frozen_pts)
    std::tuple<size_t, size_t, size_t> Load(LocalFileHandle &load_handle, size_t ...
```

[↑ Back to docs](diskann_mem_graph_store_cppm_docs.md)

### `load_point_num`

```

    // return std::tuple of (load_point_num, enterpoint, frozen_pts)
    std::tuple<size_t, size_t, size_t> Load(LocalFileHandle &load_handle, size_t...
```

[↑ Back to docs](diskann_mem_graph_store_cppm_docs.md)

### `local_file_handle`

```

import :local_file_handle;

```

[↑ Back to docs](diskann_mem_graph_store_cppm_docs.md)


## M

### `Make`

```

    static This Make(size_t capacity, size_t reserve_graph_degree) { return This(capacity, reserve_graph_degree); }

```

[↑ Back to docs](diskann_mem_graph_store_cppm_docs.md)

### `max`

```

    DiskAnnMemGraphStore() : capacity_(0), reserve_graph_degree_(0), graph_(0), max_range_of_graph_(0), max_observecd_degree_(0) {}

```

[↑ Back to docs](diskann_mem_graph_store_cppm_docs.md)

### `max_degree`

```
        size_t index_size = 28; // init size of meta data :(sizeof(size_t) * 3 + sizeof(u32)) bytes
        u32 max_degree = 0;
        for (size_t i ...
```

[↑ Back to docs](diskann_mem_graph_store_cppm_docs.md)

### `max_observecd_degree_`

```

    DiskAnnMemGraphStore() : capacity_(0), reserve_graph_degree_(0), graph_(0), max_range_of_graph_(0), max_observecd_degree_(0) {}

```

[↑ Back to docs](diskann_mem_graph_store_cppm_docs.md)

### `max_range_of_graph_`

```

    DiskAnnMemGraphStore() : capacity_(0), reserve_graph_degree_(0), graph_(0), max_range_of_graph_(0), max_observecd_degree_(0) {}

```

[↑ Back to docs](diskann_mem_graph_store_cppm_docs.md)

### `may`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](diskann_mem_graph_store_cppm_docs.md)

### `meta`

```

        size_t bytes_read = 28; // meta data size
        size_t nodes_read = 0;  // number of nodes read
```

[↑ Back to docs](diskann_mem_graph_store_cppm_docs.md)

### `module`

```

export module infinity_core:diskann_mem_graph_store;

```

[↑ Back to docs](diskann_mem_graph_store_cppm_docs.md)

### `move`

```
        : capacity_(std::exchange(other.capacity_, 0)), reserve_graph_degree_(std::exchange(other.reserve_graph_degree_, 0)),
          graph_(std::mo...
```

[↑ Back to docs](diskann_mem_graph_store_cppm_docs.md)

### `mt19937`

```
        std::random_device rd;
        std::mt19937 gen(rd());
        std::uniform_int_distribution<size_t> dis(0, num_points - 1);
```

[↑ Back to docs](diskann_mem_graph_store_cppm_docs.md)


## N

### `namespace`

```

namespace infinity {
export class DiskAnnMemGraphStore {
```

[↑ Back to docs](diskann_mem_graph_store_cppm_docs.md)

### `neighbor_id`

```
            for (size_t j = 0; j < k; j++) {
                size_t neighbor_id = dis(gen);
                while (neighbor_id == i) {
```

[↑ Back to docs](diskann_mem_graph_store_cppm_docs.md)

### `neighbors`

```
        while (bytes_read != expected_file_size) {
            u32 k; // number of neighbors
            load_handle.Read(&k, sizeof(u32));
```

[↑ Back to docs](diskann_mem_graph_store_cppm_docs.md)

### `neighbour_id`

```

    void AddNeighbour(const size_t vertex_id, const size_t neighbour_id) {
        graph_[vertex_id].emplace_back(neighbour_id);
```

[↑ Back to docs](diskann_mem_graph_store_cppm_docs.md)

### `neighbours`

```

    void SetNeighbours(const size_t vertex_id, const VectorStruct &neighbours) {
        graph_[vertex_id].assign(neighbours.begin(), neighbours.end(...
```

[↑ Back to docs](diskann_mem_graph_store_cppm_docs.md)

### `new_capacity`

```

    size_t ResizeGraph(const size_t new_capacity) {
        graph_.resize(new_capacity);
```

[↑ Back to docs](diskann_mem_graph_store_cppm_docs.md)

### `nodes`

```
        size_t bytes_read = 28; // meta data size
        size_t nodes_read = 0;  // number of nodes read
        while (bytes_read != expected_file_s...
```

[↑ Back to docs](diskann_mem_graph_store_cppm_docs.md)

### `nodes_read`

```
        size_t bytes_read = 28; // meta data size
        size_t nodes_read = 0;  // number of nodes read
        while (bytes_read != expected_file_s...
```

[↑ Back to docs](diskann_mem_graph_store_cppm_docs.md)

### `not`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](diskann_mem_graph_store_cppm_docs.md)

### `num`

```

    // return std::tuple of (load_point_num, enterpoint, frozen_pts)
    std::tuple<size_t, size_t, size_t> Load(LocalFileHandle &load_handle, size_t...
```

[↑ Back to docs](diskann_mem_graph_store_cppm_docs.md)

### `num_frozen_points`

```

    void Save(LocalFileHandle &save_handle, size_t num_points, size_t num_frozen_points, size_t start) {
        size_t index_size = 28; // init size...
```

[↑ Back to docs](diskann_mem_graph_store_cppm_docs.md)

### `num_points`

```
    // return std::tuple of (load_point_num, enterpoint, frozen_pts)
    std::tuple<size_t, size_t, size_t> Load(LocalFileHandle &load_handle, size_t ...
```

[↑ Back to docs](diskann_mem_graph_store_cppm_docs.md)

### `number`

```
        size_t bytes_read = 28; // meta data size
        size_t nodes_read = 0;  // number of nodes read
        while (bytes_read != expected_file_s...
```

[↑ Back to docs](diskann_mem_graph_store_cppm_docs.md)


## O

### `obtain`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](diskann_mem_graph_store_cppm_docs.md)

### `operator`

```

    DiskAnnMemGraphStore &operator=(This &&other) {
        if (this != &other) {
```

[↑ Back to docs](diskann_mem_graph_store_cppm_docs.md)

### `org`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](diskann_mem_graph_store_cppm_docs.md)

### `other`

```

    DiskAnnMemGraphStore(This &&other)
        : capacity_(std::exchange(other.capacity_, 0)), reserve_graph_degree_(std::exchange(other.reserve_grap...
```

[↑ Back to docs](diskann_mem_graph_store_cppm_docs.md)


## P

### `permissions`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](diskann_mem_graph_store_cppm_docs.md)

### `point`

```

    // return std::tuple of (load_point_num, enterpoint, frozen_pts)
    std::tuple<size_t, size_t, size_t> Load(LocalFileHandle &load_handle, size_t...
```

[↑ Back to docs](diskann_mem_graph_store_cppm_docs.md)

### `private`

```

private:
    size_t capacity_;             // point num in graph
```

[↑ Back to docs](diskann_mem_graph_store_cppm_docs.md)

### `public`

```
export class DiskAnnMemGraphStore {
public:
    using This = DiskAnnMemGraphStore;
```

[↑ Back to docs](diskann_mem_graph_store_cppm_docs.md)


## R

### `Read`

```
        size_t file_frozen_pts = 0;
        load_handle.Read(&expected_file_size, sizeof(size_t));
        load_handle.Read(&max_observecd_degree_, si...
```

[↑ Back to docs](diskann_mem_graph_store_cppm_docs.md)

### `ResizeGraph`

```
        if (this->capacity_ < expected_num_points) {
            this->ResizeGraph(expected_num_points);
        }
```

[↑ Back to docs](diskann_mem_graph_store_cppm_docs.md)

### `random_device`

```
    void InitRandomKnn(size_t num_points) {
        std::random_device rd;
        std::mt19937 gen(rd());
```

[↑ Back to docs](diskann_mem_graph_store_cppm_docs.md)

### `read`

```

        size_t bytes_read = 28; // meta data size
        size_t nodes_read = 0;  // number of nodes read
```

[↑ Back to docs](diskann_mem_graph_store_cppm_docs.md)

### `required`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](diskann_mem_graph_store_cppm_docs.md)

### `reserve`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](diskann_mem_graph_store_cppm_docs.md)

### `reserve_graph_degree`

```

    DiskAnnMemGraphStore() : capacity_(0), reserve_graph_degree_(0), graph_(0), max_range_of_graph_(0), max_observecd_degree_(0) {}

```

[↑ Back to docs](diskann_mem_graph_store_cppm_docs.md)

### `reserve_graph_degree_`

```

    DiskAnnMemGraphStore() : capacity_(0), reserve_graph_degree_(0), graph_(0), max_range_of_graph_(0), max_observecd_degree_(0) {}

```

[↑ Back to docs](diskann_mem_graph_store_cppm_docs.md)

### `reserved`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](diskann_mem_graph_store_cppm_docs.md)

### `resize`

```
        : capacity_(capacity), reserve_graph_degree_(reserve_graph_degree), graph_(capacity), max_range_of_graph_(0), max_observecd_degree_(0) {
     ...
```

[↑ Back to docs](diskann_mem_graph_store_cppm_docs.md)

### `return`

```
        }
        return *this;
    }
```

[↑ Back to docs](diskann_mem_graph_store_cppm_docs.md)

### `rights`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](diskann_mem_graph_store_cppm_docs.md)


## S

### `Save`

```

    void Save(LocalFileHandle &save_handle, size_t num_points, size_t num_frozen_points, size_t start) {
        size_t index_size = 28; // init size...
```

[↑ Back to docs](diskann_mem_graph_store_cppm_docs.md)

### `See`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](diskann_mem_graph_store_cppm_docs.md)

### `SetNeighbours`

```

    void SetNeighbours(const size_t vertex_id, const VectorStruct &neighbours) {
        graph_[vertex_id].assign(neighbours.begin(), neighbours.end(...
```

[↑ Back to docs](diskann_mem_graph_store_cppm_docs.md)

### `SwapNeighbours`

```

    void SwapNeighbours(const size_t vertex_a, const size_t vertex_b) { graph_[vertex_a].swap(graph_[vertex_b]); }

```

[↑ Back to docs](diskann_mem_graph_store_cppm_docs.md)

### `save_handle`

```

    void Save(LocalFileHandle &save_handle, size_t num_points, size_t num_frozen_points, size_t start) {
        size_t index_size = 28; // init size...
```

[↑ Back to docs](diskann_mem_graph_store_cppm_docs.md)

### `size`

```
    using This = DiskAnnMemGraphStore;
    using GraphStruct = std::vector<std::vector<size_t>>;
    using VectorStruct = std::vector<size_t>;
```

[↑ Back to docs](diskann_mem_graph_store_cppm_docs.md)

### `size_t`

```
    using This = DiskAnnMemGraphStore;
    using GraphStruct = std::vector<std::vector<size_t>>;
    using VectorStruct = std::vector<size_t>;
```

[↑ Back to docs](diskann_mem_graph_store_cppm_docs.md)

### `sizeof`

```
        size_t file_frozen_pts = 0;
        load_handle.Read(&expected_file_size, sizeof(size_t));
        load_handle.Read(&max_observecd_degree_, si...
```

[↑ Back to docs](diskann_mem_graph_store_cppm_docs.md)

### `software`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](diskann_mem_graph_store_cppm_docs.md)

### `specific`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](diskann_mem_graph_store_cppm_docs.md)

### `start`

```
        size_t expected_file_size = 0;
        size_t start = 0; // enterpoint
        size_t file_frozen_pts = 0;
```

[↑ Back to docs](diskann_mem_graph_store_cppm_docs.md)

### `static`

```

    static This Make(size_t capacity, size_t reserve_graph_degree) { return This(capacity, reserve_graph_degree); }

```

[↑ Back to docs](diskann_mem_graph_store_cppm_docs.md)

### `static_cast`

```
        for (size_t i = 0; i < num_points; i++) {
            u32 gk = static_cast<u32>(graph_[i].size());
            index_size += static_cast<size_...
```

[↑ Back to docs](diskann_mem_graph_store_cppm_docs.md)

### `std`

```

import std;

```

[↑ Back to docs](diskann_mem_graph_store_cppm_docs.md)

### `swap`

```
            load_handle.Read(tmp.data(), sizeof(size_t) * k);
            graph_[nodes_read - 1].swap(tmp);
            bytes_read += sizeof(size_t) *...
```

[↑ Back to docs](diskann_mem_graph_store_cppm_docs.md)


## T

### `This`

```
public:
    using This = DiskAnnMemGraphStore;
    using GraphStruct = std::vector<std::vector<size_t>>;
```

[↑ Back to docs](diskann_mem_graph_store_cppm_docs.md)

### `the`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](diskann_mem_graph_store_cppm_docs.md)

### `this`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](diskann_mem_graph_store_cppm_docs.md)

### `tmp`

```
            load_handle.Read(&k, sizeof(u32));
            std::vector<size_t> tmp(k);
            tmp.reserve(k);
```

[↑ Back to docs](diskann_mem_graph_store_cppm_docs.md)

### `tuple`

```

    // return std::tuple of (load_point_num, enterpoint, frozen_pts)
    std::tuple<size_t, size_t, size_t> Load(LocalFileHandle &load_handle, size_t...
```

[↑ Back to docs](diskann_mem_graph_store_cppm_docs.md)


## U

### `Unless`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](diskann_mem_graph_store_cppm_docs.md)

### `u32`

```

    DiskAnnMemGraphStore(size_t capacity, u32 reserve_graph_degree)
        : capacity_(capacity), reserve_graph_degree_(reserve_graph_degree), graph...
```

[↑ Back to docs](diskann_mem_graph_store_cppm_docs.md)

### `under`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](diskann_mem_graph_store_cppm_docs.md)

### `uniform_int_distribution`

```
        std::mt19937 gen(rd());
        std::uniform_int_distribution<size_t> dis(0, num_points - 1);

```

[↑ Back to docs](diskann_mem_graph_store_cppm_docs.md)

### `use`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](diskann_mem_graph_store_cppm_docs.md)

### `using`

```
public:
    using This = DiskAnnMemGraphStore;
    using GraphStruct = std::vector<std::vector<size_t>>;
```

[↑ Back to docs](diskann_mem_graph_store_cppm_docs.md)


## V

### `VectorStruct`

```
    using GraphStruct = std::vector<std::vector<size_t>>;
    using VectorStruct = std::vector<size_t>;

```

[↑ Back to docs](diskann_mem_graph_store_cppm_docs.md)

### `Version`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](diskann_mem_graph_store_cppm_docs.md)

### `vector`

```
    using This = DiskAnnMemGraphStore;
    using GraphStruct = std::vector<std::vector<size_t>>;
    using VectorStruct = std::vector<size_t>;
```

[↑ Back to docs](diskann_mem_graph_store_cppm_docs.md)

### `vertex_a`

```

    void SwapNeighbours(const size_t vertex_a, const size_t vertex_b) { graph_[vertex_a].swap(graph_[vertex_b]); }

```

[↑ Back to docs](diskann_mem_graph_store_cppm_docs.md)

### `vertex_b`

```

    void SwapNeighbours(const size_t vertex_a, const size_t vertex_b) { graph_[vertex_a].swap(graph_[vertex_b]); }

```

[↑ Back to docs](diskann_mem_graph_store_cppm_docs.md)

### `vertex_id`

```

    VectorStruct &GetNeighbours(const size_t vertex_id) { return graph_[vertex_id]; }

```

[↑ Back to docs](diskann_mem_graph_store_cppm_docs.md)

### `void`

```

    void Save(LocalFileHandle &save_handle, size_t num_points, size_t num_frozen_points, size_t start) {
        size_t index_size = 28; // init size...
```

[↑ Back to docs](diskann_mem_graph_store_cppm_docs.md)


## W

### `WARRANTIES`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](diskann_mem_graph_store_cppm_docs.md)

### `WITHOUT`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](diskann_mem_graph_store_cppm_docs.md)

### `while`

```
        size_t nodes_read = 0;  // number of nodes read
        while (bytes_read != expected_file_size) {
            u32 k; // number of neighbors
```

[↑ Back to docs](diskann_mem_graph_store_cppm_docs.md)

### `with`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](diskann_mem_graph_store_cppm_docs.md)

### `writing`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](diskann_mem_graph_store_cppm_docs.md)

### `www`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](diskann_mem_graph_store_cppm_docs.md)


## Y

### `You`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](diskann_mem_graph_store_cppm_docs.md)

### `you`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](diskann_mem_graph_store_cppm_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
