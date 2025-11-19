# Keywords Index: graph_store.cppm

**Source:** `src/storage/knn_index/knn_hnsw/data_store/graph_store.cppm`
**Total Keywords:** 226

---


## A

### `ANY`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](graph_store_cppm_docs.md)

### `AddVertex`

```

    void AddVertex(VertexType vertex_i, i32 layer_n, const GraphStoreMeta &meta, size_t &mem_usage) {
        VertexL0 *v = GetLevel0(vertex_i, meta)...
```

[↑ Back to docs](graph_store_cppm_docs.md)

### `All`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](graph_store_cppm_docs.md)

### `Apache`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](graph_store_cppm_docs.md)

### `Append`

```
    void Save(LocalFileHandle &file_handle, size_t cur_vec_num) const {
        file_handle.Append(&Mmax0_, sizeof(Mmax0_));
        file_handle.Appen...
```

[↑ Back to docs](graph_store_cppm_docs.md)

### `ArrayPtr`

```
protected:
    ArrayPtr<char, OwnMem> graph_;
    PPtr<OwnMem> layer_start_;
```

[↑ Back to docs](graph_store_cppm_docs.md)

### `agreed`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](graph_store_cppm_docs.md)

### `and`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](graph_store_cppm_docs.md)

### `apache`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](graph_store_cppm_docs.md)

### `applicable`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](graph_store_cppm_docs.md)

### `assert`

```

#include <cassert>

```

[↑ Back to docs](graph_store_cppm_docs.md)

### `auto`

```
    void Dump(std::ostream &os) const {
        auto [max_layer, enterpoint] = GetEnterPoint();
        os << "[CONST] Mmax0: " << Mmax0_ << ", Mmax: ...
```

[↑ Back to docs](graph_store_cppm_docs.md)


## B

### `BASIS`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](graph_store_cppm_docs.md)

### `Base`

```
template <bool OwnMem>
class GraphStoreInnerBase {
public:
```

[↑ Back to docs](graph_store_cppm_docs.md)

### `bool`

```

template <bool OwnMem>
class GraphStoreInnerBase {
```

[↑ Back to docs](graph_store_cppm_docs.md)

### `buffer`

```
            const auto &inner = inners[i];
            auto buffer = std::make_unique<char[]>(chunk_size * meta.level0_size());
            std::copy(...
```

[↑ Back to docs](graph_store_cppm_docs.md)


## C

### `CONDITIONS`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](graph_store_cppm_docs.md)

### `CONST`

```
        auto [max_layer, enterpoint] = GetEnterPoint();
        os << "[CONST] Mmax0: " << Mmax0_ << ", Mmax: " << Mmax_ << ", level0_size: " << level...
```

[↑ Back to docs](graph_store_cppm_docs.md)

### `Check`

```
#pragma clang diagnostic ignored "-Wunused-variable"
    void Check(VertexType cur_vertex_n, const GraphStoreMeta &meta, VertexType vertex_i_offset, s...
```

[↑ Back to docs](graph_store_cppm_docs.md)

### `Copyright`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](graph_store_cppm_docs.md)

### `cassert`

```

#include <cassert>

```

[↑ Back to docs](graph_store_cppm_docs.md)

### `char`

```
    LayerSize layer_n_;
    char *layers_p_;
    VertexListSize neighbor_n_;
```

[↑ Back to docs](graph_store_cppm_docs.md)

### `check`

```
public:
// check invariant of graph
#pragma clang diagnostic push
```

[↑ Back to docs](graph_store_cppm_docs.md)

### `chunk_num`

```
                          size_t ck_size,
                          size_t chunk_num,
                          size_t last_chunk_size) {
```

[↑ Back to docs](graph_store_cppm_docs.md)

### `chunk_size`

```
                          size_t chunk_num,
                          size_t last_chunk_size) {
        size_t layer_sum = 0;
```

[↑ Back to docs](graph_store_cppm_docs.md)

### `ck_size`

```
                          const GraphStoreMeta &meta,
                          size_t ck_size,
                          size_t chunk_num,
```

[↑ Back to docs](graph_store_cppm_docs.md)

### `clang`

```
// check invariant of graph
#pragma clang diagnostic push
#pragma clang diagnostic ignored "-Wunused-variable"
```

[↑ Back to docs](graph_store_cppm_docs.md)

### `class`

```

export class GraphStoreMeta {
private:
```

[↑ Back to docs](graph_store_cppm_docs.md)

### `compliance`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](graph_store_cppm_docs.md)

### `const`

```

    size_t GetSizeInBytes() const { return sizeof(Mmax0_) + sizeof(Mmax_) + sizeof(max_layer_) + sizeof(enterpoint_); }

```

[↑ Back to docs](graph_store_cppm_docs.md)

### `constexpr`

```
        assert(layer_i > 0);
        if constexpr (OwnMem) {
            return reinterpret_cast<const VertexLX *>(layer_p + (layer_i - 1) * meta.leve...
```

[↑ Back to docs](graph_store_cppm_docs.md)

### `continue`

```
                if (!v->layer_n_) {
                    continue;
                }
```

[↑ Back to docs](graph_store_cppm_docs.md)

### `copy`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](graph_store_cppm_docs.md)

### `cur_vec_num`

```

    void Save(LocalFileHandle &file_handle, size_t cur_vec_num) const {
        file_handle.Append(&Mmax0_, sizeof(Mmax0_));
```

[↑ Back to docs](graph_store_cppm_docs.md)

### `cur_vertex_n`

```

    void Save(LocalFileHandle &file_handle, size_t cur_vertex_n, const GraphStoreMeta &meta) const {
        size_t layer_sum = 0;
```

[↑ Back to docs](graph_store_cppm_docs.md)

### `current_vertex_num`

```

    void Free(size_t current_vertex_num, const GraphStoreMeta &meta) {
        for (VertexType vertex_i = loaded_vertex_n_; vertex_i < VertexType(cur...
```

[↑ Back to docs](graph_store_cppm_docs.md)


## D

### `Dump`

```
public:
    void Dump(std::ostream &os) const {
        auto [max_layer, enterpoint] = GetEnterPoint();
```

[↑ Back to docs](graph_store_cppm_docs.md)

### `data_store_util`

```
import :local_file_handle;
import :data_store_util;

```

[↑ Back to docs](graph_store_cppm_docs.md)

### `debug`

```

    //---------------------------------------------- Following is the tmp debug function. ----------------------------------------------

```

[↑ Back to docs](graph_store_cppm_docs.md)

### `default`

```
    }
    ~GraphStoreMeta() = default;

```

[↑ Back to docs](graph_store_cppm_docs.md)

### `delete`

```
        for (VertexType vertex_i = loaded_vertex_n_; vertex_i < VertexType(current_vertex_num); ++vertex_i) {
            delete[] GetLevel0(vertex_i,...
```

[↑ Back to docs](graph_store_cppm_docs.md)

### `diagnostic`

```
// check invariant of graph
#pragma clang diagnostic push
#pragma clang diagnostic ignored "-Wunused-variable"
```

[↑ Back to docs](graph_store_cppm_docs.md)

### `distributed`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](graph_store_cppm_docs.md)


## E

### `either`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](graph_store_cppm_docs.md)

### `else`

```
            return {old_max_layer, old_enterpoint};
        } else {
            return {max_layer_, enterpoint_};
```

[↑ Back to docs](graph_store_cppm_docs.md)

### `emplace_back`

```
                size_t ptr_off = reinterpret_cast<const char *>(&v->layers_p_) - inner->graph_.get();
                layers_ptrs_off.emplace_back(ptr...
```

[↑ Back to docs](graph_store_cppm_docs.md)

### `endl`

```
        os << "[CONST] Mmax0: " << Mmax0_ << ", Mmax: " << Mmax_ << ", level0_size: " << level0_size_ << ", levelx_size: " << levelx_size_
           ...
```

[↑ Back to docs](graph_store_cppm_docs.md)

### `enterpoint`

```
public:
    GraphStoreMeta() : Mmax0_(0), Mmax_(0), level0_size_(0), levelx_size_(0), max_layer_(-1), enterpoint_(-1) {}
    GraphStoreMeta(GraphStore...
```

[↑ Back to docs](graph_store_cppm_docs.md)

### `enterpoint_`

```
public:
    GraphStoreMeta() : Mmax0_(0), Mmax_(0), level0_size_(0), levelx_size_(0), max_layer_(-1), enterpoint_(-1) {}
    GraphStoreMeta(GraphStore...
```

[↑ Back to docs](graph_store_cppm_docs.md)

### `except`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](graph_store_cppm_docs.md)

### `exchange`

```
    GraphStoreMeta(GraphStoreMeta &&other)
        : Mmax0_(std::exchange(other.Mmax0_, 0)), Mmax_(std::exchange(other.Mmax_, 0)), level0_size_(std::e...
```

[↑ Back to docs](graph_store_cppm_docs.md)

### `export`

```

export module infinity_core:graph_store;

```

[↑ Back to docs](graph_store_cppm_docs.md)

### `express`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](graph_store_cppm_docs.md)


## F

### `Following`

```

    //---------------------------------------------- Following is the tmp debug function. ----------------------------------------------

```

[↑ Back to docs](graph_store_cppm_docs.md)

### `Free`

```

    void Free(size_t current_vertex_num, const GraphStoreMeta &meta) {
        for (VertexType vertex_i = loaded_vertex_n_; vertex_i < VertexType(cur...
```

[↑ Back to docs](graph_store_cppm_docs.md)

### `false`

```
export template <>
class GraphStoreInner<false> : public GraphStoreInnerBase<false> {
public:
```

[↑ Back to docs](graph_store_cppm_docs.md)

### `file`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](graph_store_cppm_docs.md)

### `file_handle`

```
import :hnsw_common;
import :local_file_handle;
import :data_store_util;
```

[↑ Back to docs](graph_store_cppm_docs.md)

### `fill`

```
        GraphStoreInner graph_store(max_vertex, meta, 0);
        std::fill(graph_store.graph_.get(), graph_store.graph_.get() + max_vertex * meta.lev...
```

[↑ Back to docs](graph_store_cppm_docs.md)

### `for`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](graph_store_cppm_docs.md)

### `function`

```

    //---------------------------------------------- Following is the tmp debug function. ----------------------------------------------

```

[↑ Back to docs](graph_store_cppm_docs.md)


## G

### `GetEnterPoint`

```

    std::pair<i32, VertexType> GetEnterPoint() const {
        std::unique_lock lck(mtx_);
```

[↑ Back to docs](graph_store_cppm_docs.md)

### `GetLevel0`

```
        for (VertexType vertex_i = 0; vertex_i < (VertexType)cur_vertex_n; ++vertex_i) {
            layer_sum += GetLevel0(vertex_i, meta)->layer_n_;...
```

[↑ Back to docs](graph_store_cppm_docs.md)

### `GetLevelX`

```
            for (i32 layer_i = 1; layer_i <= v->layer_n_; ++layer_i) {
                const VertexLX *vx = GetLevelX(v->layers_p_, layer_i, meta);
  ...
```

[↑ Back to docs](graph_store_cppm_docs.md)

### `GetNeighbors`

```

    std::pair<const VertexType *, VertexListSize> GetNeighbors(VertexType vertex_i, i32 layer_i, const GraphStoreMeta &meta) const {
        const Ve...
```

[↑ Back to docs](graph_store_cppm_docs.md)

### `GetNeighborsMut`

```

    std::pair<VertexType *, VertexListSize *> GetNeighborsMut(VertexType vertex_i, i32 layer_i, const GraphStoreMeta &meta) {
        VertexL0 *v = G...
```

[↑ Back to docs](graph_store_cppm_docs.md)

### `GetSizeInBytes`

```

    size_t GetSizeInBytes() const { return sizeof(Mmax0_) + sizeof(Mmax_) + sizeof(max_layer_) + sizeof(enterpoint_); }

```

[↑ Back to docs](graph_store_cppm_docs.md)

### `GraphStoreInner`

```
template <bool OwnMem>
class GraphStoreInnerBase {
public:
```

[↑ Back to docs](graph_store_cppm_docs.md)

### `GraphStoreInnerBase`

```
template <bool OwnMem>
class GraphStoreInnerBase {
public:
```

[↑ Back to docs](graph_store_cppm_docs.md)

### `GraphStoreMeta`

```

export class GraphStoreMeta {
private:
```

[↑ Back to docs](graph_store_cppm_docs.md)

### `get`

```
        file_handle.Append(&layer_sum, sizeof(layer_sum));
        file_handle.Append(graph_.get(), cur_vertex_n * meta.level0_size());
        for (V...
```

[↑ Back to docs](graph_store_cppm_docs.md)

### `governing`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](graph_store_cppm_docs.md)

### `graph`

```

export module infinity_core:graph_store;

```

[↑ Back to docs](graph_store_cppm_docs.md)

### `graph_`

```

export module infinity_core:graph_store;

```

[↑ Back to docs](graph_store_cppm_docs.md)

### `graph_store`

```

export module infinity_core:graph_store;

```

[↑ Back to docs](graph_store_cppm_docs.md)


## H

### `hnsw_common`

```

import :hnsw_common;
import :local_file_handle;
```

[↑ Back to docs](graph_store_cppm_docs.md)

### `https`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](graph_store_cppm_docs.md)


## I

### `Inc`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](graph_store_cppm_docs.md)

### `InfiniFlow`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](graph_store_cppm_docs.md)

### `i32`

```
        GraphStoreMeta meta(Mmax0, Mmax);
        i32 max_layer;
        VertexType enterpoint;
```

[↑ Back to docs](graph_store_cppm_docs.md)

### `ignored`

```
#pragma clang diagnostic push
#pragma clang diagnostic ignored "-Wunused-variable"
    void Check(VertexType cur_vertex_n, const GraphStoreMeta &meta,...
```

[↑ Back to docs](graph_store_cppm_docs.md)

### `implied`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](graph_store_cppm_docs.md)

### `import`

```

import :hnsw_common;
import :local_file_handle;
```

[↑ Back to docs](graph_store_cppm_docs.md)

### `include`

```

#include <cassert>

```

[↑ Back to docs](graph_store_cppm_docs.md)

### `infinity`

```

export module infinity_core:graph_store;

```

[↑ Back to docs](graph_store_cppm_docs.md)

### `infinity_core`

```

export module infinity_core:graph_store;

```

[↑ Back to docs](graph_store_cppm_docs.md)

### `inner`

```
    static void SaveToPtr(LocalFileHandle &file_handle,
                          const std::vector<const This *> &inners,
                          c...
```

[↑ Back to docs](graph_store_cppm_docs.md)

### `inners`

```
    static void SaveToPtr(LocalFileHandle &file_handle,
                          const std::vector<const This *> &inners,
                          c...
```

[↑ Back to docs](graph_store_cppm_docs.md)

### `int`

```
public:
    GraphStoreMeta() : Mmax0_(0), Mmax_(0), level0_size_(0), levelx_size_(0), max_layer_(-1), enterpoint_(-1) {}
    GraphStoreMeta(GraphStore...
```

[↑ Back to docs](graph_store_cppm_docs.md)

### `invariant`

```
public:
// check invariant of graph
#pragma clang diagnostic push
```

[↑ Back to docs](graph_store_cppm_docs.md)


## K

### `KIND`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](graph_store_cppm_docs.md)


## L

### `LICENSE`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](graph_store_cppm_docs.md)

### `LayerSize`

```
struct VertexL0 {
    LayerSize layer_n_;
    char *layers_p_;
```

[↑ Back to docs](graph_store_cppm_docs.md)

### `License`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](graph_store_cppm_docs.md)

### `Licensed`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](graph_store_cppm_docs.md)

### `Load`

```

    static GraphStoreMeta Load(LocalFileHandle &file_handle) {
        size_t Mmax0, Mmax;
```

[↑ Back to docs](graph_store_cppm_docs.md)

### `LoadFromPtr`

```

    static GraphStoreMeta LoadFromPtr(const char *&ptr) {
        size_t Mmax0 = ReadBufAdv<size_t>(ptr);
```

[↑ Back to docs](graph_store_cppm_docs.md)

### `LocalFileHandle`

```

    void Save(LocalFileHandle &file_handle, size_t cur_vec_num) const {
        file_handle.Append(&Mmax0_, sizeof(Mmax0_));
```

[↑ Back to docs](graph_store_cppm_docs.md)

### `language`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](graph_store_cppm_docs.md)

### `last_chunk_size`

```
                          size_t chunk_num,
                          size_t last_chunk_size) {
        size_t layer_sum = 0;
```

[↑ Back to docs](graph_store_cppm_docs.md)

### `law`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](graph_store_cppm_docs.md)

### `layer`

```
struct VertexL0 {
    LayerSize layer_n_;
    char *layers_p_;
```

[↑ Back to docs](graph_store_cppm_docs.md)

### `layer2vertex`

```
        i32 max_layer = 0;
        std::vector<std::vector<VertexType>> layer2vertex;
        for (VertexType vertex_i = 0; vertex_i < cur_vertex_n; +...
```

[↑ Back to docs](graph_store_cppm_docs.md)

### `layer_i`

```
            size += sizeof(v->layer_n_) + sizeof(v->neighbor_n_) + sizeof(VertexType) * v->neighbor_n_;
            for (i32 layer_i = 1; layer_i <= v...
```

[↑ Back to docs](graph_store_cppm_docs.md)

### `layer_n`

```
struct VertexL0 {
    LayerSize layer_n_;
    char *layers_p_;
```

[↑ Back to docs](graph_store_cppm_docs.md)

### `layer_n_`

```
struct VertexL0 {
    LayerSize layer_n_;
    char *layers_p_;
```

[↑ Back to docs](graph_store_cppm_docs.md)

### `layer_p`

```

    const VertexLX *GetLevelX(const char *layer_p, i32 layer_i, const GraphStoreMeta &meta) const {
        assert(layer_i > 0);
```

[↑ Back to docs](graph_store_cppm_docs.md)

### `layer_start_`

```
            size_t offset = reinterpret_cast<std::uintptr_t>(layer_p) + (layer_i - 1) * meta.levelx_size();
            return reinterpret_cast<const ...
```

[↑ Back to docs](graph_store_cppm_docs.md)

### `layer_sum`

```
    void Save(LocalFileHandle &file_handle, size_t cur_vertex_n, const GraphStoreMeta &meta) const {
        size_t layer_sum = 0;
        for (Vertex...
```

[↑ Back to docs](graph_store_cppm_docs.md)

### `layers_p_`

```
    LayerSize layer_n_;
    char *layers_p_;
    VertexListSize neighbor_n_;
```

[↑ Back to docs](graph_store_cppm_docs.md)

### `layers_ptrs_off`

```
        size_t layer_sum = 0;
        std::vector<std::vector<std::pair<size_t, size_t>>> layers_ptrs_off_vec;
        for (size_t i = 0; i < chunk_nu...
```

[↑ Back to docs](graph_store_cppm_docs.md)

### `layers_ptrs_off_vec`

```
        size_t layer_sum = 0;
        std::vector<std::vector<std::pair<size_t, size_t>>> layers_ptrs_off_vec;
        for (size_t i = 0; i < chunk_nu...
```

[↑ Back to docs](graph_store_cppm_docs.md)

### `lck`

```
    std::pair<i32, VertexType> GetEnterPoint() const {
        std::unique_lock lck(mtx_);
        return {max_layer_, enterpoint_};
```

[↑ Back to docs](graph_store_cppm_docs.md)

### `level0_size`

```
    GraphStoreMeta(size_t Mmax0, size_t Mmax)
        : Mmax0_(Mmax0), Mmax_(Mmax), level0_size_(sizeof(VertexL0) + sizeof(VertexType) * Mmax0),
     ...
```

[↑ Back to docs](graph_store_cppm_docs.md)

### `level0_size_`

```
    GraphStoreMeta(size_t Mmax0, size_t Mmax)
        : Mmax0_(Mmax0), Mmax_(Mmax), level0_size_(sizeof(VertexL0) + sizeof(VertexType) * Mmax0),
     ...
```

[↑ Back to docs](graph_store_cppm_docs.md)

### `levelx_size`

```
        : Mmax0_(Mmax0), Mmax_(Mmax), level0_size_(sizeof(VertexL0) + sizeof(VertexType) * Mmax0),
          levelx_size_(sizeof(VertexLX) + sizeof(Ve...
```

[↑ Back to docs](graph_store_cppm_docs.md)

### `levelx_size_`

```
        : Mmax0_(Mmax0), Mmax_(Mmax), level0_size_(sizeof(VertexL0) + sizeof(VertexType) * Mmax0),
          levelx_size_(sizeof(VertexLX) + sizeof(Ve...
```

[↑ Back to docs](graph_store_cppm_docs.md)

### `licenses`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](graph_store_cppm_docs.md)

### `limitations`

```
// See the License for the specific language governing permissions and
// limitations under the License.

```

[↑ Back to docs](graph_store_cppm_docs.md)

### `loaded_layers`

```

        auto loaded_layers = std::make_unique<char[]>(meta.levelx_size() * layer_sum);
        char *loaded_layers_p = loaded_layers.get();
```

[↑ Back to docs](graph_store_cppm_docs.md)

### `loaded_layers_`

```
        auto loaded_layers = std::make_unique<char[]>(meta.levelx_size() * layer_sum);
        char *loaded_layers_p = loaded_layers.get();
        fo...
```

[↑ Back to docs](graph_store_cppm_docs.md)

### `loaded_layers_p`

```
        auto loaded_layers = std::make_unique<char[]>(meta.levelx_size() * layer_sum);
        char *loaded_layers_p = loaded_layers.get();
        fo...
```

[↑ Back to docs](graph_store_cppm_docs.md)

### `loaded_vertex_n`

```
private:
    GraphStoreInner(size_t max_vertex, const GraphStoreMeta &meta, size_t loaded_vertex_n) : loaded_vertex_n_(loaded_vertex_n) {
        this...
```

[↑ Back to docs](graph_store_cppm_docs.md)

### `loaded_vertex_n_`

```
private:
    GraphStoreInner(size_t max_vertex, const GraphStoreMeta &meta, size_t loaded_vertex_n) : loaded_vertex_n_(loaded_vertex_n) {
        this...
```

[↑ Back to docs](graph_store_cppm_docs.md)

### `local_file_handle`

```
import :hnsw_common;
import :local_file_handle;
import :data_store_util;
```

[↑ Back to docs](graph_store_cppm_docs.md)


## M

### `Make`

```

    static GraphStoreMeta Make(size_t Mmax0, size_t Mmax) {
        GraphStoreMeta meta(Mmax0, Mmax);
```

[↑ Back to docs](graph_store_cppm_docs.md)

### `Mmax`

```
private:
    GraphStoreMeta(size_t Mmax0, size_t Mmax)
        : Mmax0_(Mmax0), Mmax_(Mmax), level0_size_(sizeof(VertexL0) + sizeof(VertexType) * Mmax...
```

[↑ Back to docs](graph_store_cppm_docs.md)

### `Mmax0`

```
private:
    GraphStoreMeta(size_t Mmax0, size_t Mmax)
        : Mmax0_(Mmax0), Mmax_(Mmax), level0_size_(sizeof(VertexL0) + sizeof(VertexType) * Mmax...
```

[↑ Back to docs](graph_store_cppm_docs.md)

### `Mmax0_`

```
    GraphStoreMeta(size_t Mmax0, size_t Mmax)
        : Mmax0_(Mmax0), Mmax_(Mmax), level0_size_(sizeof(VertexL0) + sizeof(VertexType) * Mmax0),
     ...
```

[↑ Back to docs](graph_store_cppm_docs.md)

### `Mmax_`

```
    GraphStoreMeta(size_t Mmax0, size_t Mmax)
        : Mmax0_(Mmax0), Mmax_(Mmax), level0_size_(sizeof(VertexL0) + sizeof(VertexType) * Mmax0),
     ...
```

[↑ Back to docs](graph_store_cppm_docs.md)

### `make_unique`

```
            const auto &inner = inners[i];
            auto buffer = std::make_unique<char[]>(chunk_size * meta.level0_size());
            std::copy(...
```

[↑ Back to docs](graph_store_cppm_docs.md)

### `max`

```
private:
    GraphStoreMeta(size_t Mmax0, size_t Mmax)
        : Mmax0_(Mmax0), Mmax_(Mmax), level0_size_(sizeof(VertexL0) + sizeof(VertexType) * Mmax...
```

[↑ Back to docs](graph_store_cppm_docs.md)

### `max_l`

```
public:
    GraphStoreMeta() : Mmax0_(0), Mmax_(0), level0_size_(0), levelx_size_(0), max_layer_(-1), enterpoint_(-1) {}
    GraphStoreMeta(GraphStore...
```

[↑ Back to docs](graph_store_cppm_docs.md)

### `max_layer`

```
public:
    GraphStoreMeta() : Mmax0_(0), Mmax_(0), level0_size_(0), levelx_size_(0), max_layer_(-1), enterpoint_(-1) {}
    GraphStoreMeta(GraphStore...
```

[↑ Back to docs](graph_store_cppm_docs.md)

### `max_layer_`

```
public:
    GraphStoreMeta() : Mmax0_(0), Mmax_(0), level0_size_(0), levelx_size_(0), max_layer_(-1), enterpoint_(-1) {}
    GraphStoreMeta(GraphStore...
```

[↑ Back to docs](graph_store_cppm_docs.md)

### `max_vertex`

```
private:
    GraphStoreInner(size_t max_vertex, const GraphStoreMeta &meta, size_t loaded_vertex_n) : loaded_vertex_n_(loaded_vertex_n) {
        this...
```

[↑ Back to docs](graph_store_cppm_docs.md)

### `may`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](graph_store_cppm_docs.md)

### `mem_usage`

```

    static GraphStoreInner Make(size_t max_vertex, const GraphStoreMeta &meta, size_t &mem_usage) {
        GraphStoreInner graph_store(max_vertex, m...
```

[↑ Back to docs](graph_store_cppm_docs.md)

### `memcpy`

```
        ptr += cur_vertex_n * meta.level0_size();
        std::memcpy(graph_store.graph_.get(), graph, cur_vertex_n * meta.level0_size());

```

[↑ Back to docs](graph_store_cppm_docs.md)

### `meta`

```
    static GraphStoreMeta Make(size_t Mmax0, size_t Mmax) {
        GraphStoreMeta meta(Mmax0, Mmax);
        meta.max_layer_ = -1;
```

[↑ Back to docs](graph_store_cppm_docs.md)

### `module`

```

module;

```

[↑ Back to docs](graph_store_cppm_docs.md)

### `move`

```
            }
            layers_ptrs_off_vec.emplace_back(std::move(layers_ptrs_off));
        }
```

[↑ Back to docs](graph_store_cppm_docs.md)

### `mtx_`

```
    std::pair<i32, VertexType> GetEnterPoint() const {
        std::unique_lock lck(mtx_);
        return {max_layer_, enterpoint_};
```

[↑ Back to docs](graph_store_cppm_docs.md)

### `mutable`

```

    mutable std::mutex mtx_;
    i32 max_layer_;
```

[↑ Back to docs](graph_store_cppm_docs.md)

### `mutex`

```

    mutable std::mutex mtx_;
    i32 max_layer_;
```

[↑ Back to docs](graph_store_cppm_docs.md)


## N

### `namespace`

```

namespace infinity {

```

[↑ Back to docs](graph_store_cppm_docs.md)

### `neighbor_idx`

```
            for (int i = 0; i < v->neighbor_n_; ++i) {
                VertexType neighbor_idx = v->neighbors_[i];
                assert(neighbor_idx...
```

[↑ Back to docs](graph_store_cppm_docs.md)

### `neighbor_n`

```
    char *layers_p_;
    VertexListSize neighbor_n_;
    VertexType neighbors_[];
```

[↑ Back to docs](graph_store_cppm_docs.md)

### `neighbor_n_`

```
    char *layers_p_;
    VertexListSize neighbor_n_;
    VertexType neighbors_[];
```

[↑ Back to docs](graph_store_cppm_docs.md)

### `neighbors`

```
    VertexListSize neighbor_n_;
    VertexType neighbors_[];
};
```

[↑ Back to docs](graph_store_cppm_docs.md)

### `neighbors_`

```
    VertexListSize neighbor_n_;
    VertexType neighbors_[];
};
```

[↑ Back to docs](graph_store_cppm_docs.md)

### `new`

```
        if (layer_n) {
            v->layers_p_ = new char[meta.levelx_size() * layer_n];
            mem_usage += meta.levelx_size() * layer_n;
```

[↑ Back to docs](graph_store_cppm_docs.md)

### `not`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](graph_store_cppm_docs.md)

### `nullptr`

```
                os << vertex_i << ": ";
                const int *neighbors = nullptr;
                int neighbor_n = 0;
```

[↑ Back to docs](graph_store_cppm_docs.md)


## O

### `OwnMem`

```

template <bool OwnMem>
class GraphStoreInnerBase {
```

[↑ Back to docs](graph_store_cppm_docs.md)

### `obtain`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](graph_store_cppm_docs.md)

### `offset`

```
                }
                size_t offset = layer_sum * meta.levelx_size();
                size_t ptr_off = reinterpret_cast<const char *>(&v->...
```

[↑ Back to docs](graph_store_cppm_docs.md)

### `old_enterpoint`

```
            i32 old_max_layer = max_layer_;
            VertexType old_enterpoint = enterpoint_;
            max_layer_ = layer;
```

[↑ Back to docs](graph_store_cppm_docs.md)

### `old_max_layer`

```
        if (layer > max_layer_) {
            i32 old_max_layer = max_layer_;
            VertexType old_enterpoint = enterpoint_;
```

[↑ Back to docs](graph_store_cppm_docs.md)

### `operator`

```
          enterpoint_(std::exchange(other.enterpoint_, -1)) {}
    GraphStoreMeta &operator=(GraphStoreMeta &&other) {
        Mmax0_ = std::exchange(...
```

[↑ Back to docs](graph_store_cppm_docs.md)

### `org`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](graph_store_cppm_docs.md)

### `ostream`

```
public:
    void Dump(std::ostream &os) const {
        auto [max_layer, enterpoint] = GetEnterPoint();
```

[↑ Back to docs](graph_store_cppm_docs.md)

### `other`

```
    GraphStoreMeta() : Mmax0_(0), Mmax_(0), level0_size_(0), levelx_size_(0), max_layer_(-1), enterpoint_(-1) {}
    GraphStoreMeta(GraphStoreMeta &&o...
```

[↑ Back to docs](graph_store_cppm_docs.md)

### `out_vertex_i`

```
            const VertexL0 *v = GetLevel0(vertex_i, meta);
            VertexType out_vertex_i = vertex_i + vertex_i_offset;
            assert(v->lay...
```

[↑ Back to docs](graph_store_cppm_docs.md)


## P

### `PPtr`

```
    ArrayPtr<char, OwnMem> graph_;
    PPtr<OwnMem> layer_start_;

```

[↑ Back to docs](graph_store_cppm_docs.md)

### `pair`

```

    std::pair<i32, VertexType> GetEnterPoint() const {
        std::unique_lock lck(mtx_);
```

[↑ Back to docs](graph_store_cppm_docs.md)

### `permissions`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](graph_store_cppm_docs.md)

### `pop`

```
    }
#pragma clang diagnostic pop

```

[↑ Back to docs](graph_store_cppm_docs.md)

### `pragma`

```
// check invariant of graph
#pragma clang diagnostic push
#pragma clang diagnostic ignored "-Wunused-variable"
```

[↑ Back to docs](graph_store_cppm_docs.md)

### `private`

```
export class GraphStoreMeta {
private:
    GraphStoreMeta(size_t Mmax0, size_t Mmax)
```

[↑ Back to docs](graph_store_cppm_docs.md)

### `protected`

```

protected:
    const VertexL0 *GetLevel0(VertexType vertex_i, const GraphStoreMeta &meta) const {
```

[↑ Back to docs](graph_store_cppm_docs.md)

### `ptr`

```

    static GraphStoreMeta LoadFromPtr(const char *&ptr) {
        size_t Mmax0 = ReadBufAdv<size_t>(ptr);
```

[↑ Back to docs](graph_store_cppm_docs.md)

### `ptr_off`

```
                size_t offset = layer_sum * meta.levelx_size();
                size_t ptr_off = reinterpret_cast<const char *>(&v->layers_p_) - inner...
```

[↑ Back to docs](graph_store_cppm_docs.md)

### `public`

```

public:
    GraphStoreMeta() : Mmax0_(0), Mmax_(0), level0_size_(0), levelx_size_(0), max_layer_(-1), enterpoint_(-1) {}
```

[↑ Back to docs](graph_store_cppm_docs.md)

### `push`

```
// check invariant of graph
#pragma clang diagnostic push
#pragma clang diagnostic ignored "-Wunused-variable"
```

[↑ Back to docs](graph_store_cppm_docs.md)


## R

### `Read`

```
        size_t Mmax0, Mmax;
        file_handle.Read(&Mmax0, sizeof(Mmax0));
        file_handle.Read(&Mmax, sizeof(Mmax));
```

[↑ Back to docs](graph_store_cppm_docs.md)

### `ReadBufAdv`

```
    static GraphStoreMeta LoadFromPtr(const char *&ptr) {
        size_t Mmax0 = ReadBufAdv<size_t>(ptr);
        size_t Mmax = ReadBufAdv<size_t>(ptr...
```

[↑ Back to docs](graph_store_cppm_docs.md)

### `reinterpret_cast`

```
                size_t offset = layer_sum * meta.levelx_size();
                size_t ptr_off = reinterpret_cast<const char *>(&v->layers_p_) - inner...
```

[↑ Back to docs](graph_store_cppm_docs.md)

### `required`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](graph_store_cppm_docs.md)

### `reserved`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](graph_store_cppm_docs.md)

### `resize`

```
            if (max_layer >= i32(layer2vertex.size())) {
                layer2vertex.resize(max_layer + 1);
            }
```

[↑ Back to docs](graph_store_cppm_docs.md)

### `return`

```
        enterpoint_ = std::exchange(other.enterpoint_, -1);
        return *this;
    }
```

[↑ Back to docs](graph_store_cppm_docs.md)

### `rights`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](graph_store_cppm_docs.md)


## S

### `Save`

```

    void Save(LocalFileHandle &file_handle, size_t cur_vec_num) const {
        file_handle.Append(&Mmax0_, sizeof(Mmax0_));
```

[↑ Back to docs](graph_store_cppm_docs.md)

### `SaveToPtr`

```

    static void SaveToPtr(LocalFileHandle &file_handle,
                          const std::vector<const This *> &inners,
```

[↑ Back to docs](graph_store_cppm_docs.md)

### `See`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](graph_store_cppm_docs.md)

### `serialize`

```

import serialize;

```

[↑ Back to docs](graph_store_cppm_docs.md)

### `set`

```
                }
                size_t offset = layer_sum * meta.levelx_size();
                size_t ptr_off = reinterpret_cast<const char *>(&v->...
```

[↑ Back to docs](graph_store_cppm_docs.md)

### `size`

```
private:
    GraphStoreMeta(size_t Mmax0, size_t Mmax)
        : Mmax0_(Mmax0), Mmax_(Mmax), level0_size_(sizeof(VertexL0) + sizeof(VertexType) * Mmax...
```

[↑ Back to docs](graph_store_cppm_docs.md)

### `size_t`

```
private:
    GraphStoreMeta(size_t Mmax0, size_t Mmax)
        : Mmax0_(Mmax0), Mmax_(Mmax), level0_size_(sizeof(VertexL0) + sizeof(VertexType) * Mmax...
```

[↑ Back to docs](graph_store_cppm_docs.md)

### `sizeof`

```
    GraphStoreMeta(size_t Mmax0, size_t Mmax)
        : Mmax0_(Mmax0), Mmax_(Mmax), level0_size_(sizeof(VertexL0) + sizeof(VertexType) * Mmax0),
     ...
```

[↑ Back to docs](graph_store_cppm_docs.md)

### `software`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](graph_store_cppm_docs.md)

### `specific`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](graph_store_cppm_docs.md)

### `static`

```

    static GraphStoreMeta Make(size_t Mmax0, size_t Mmax) {
        GraphStoreMeta meta(Mmax0, Mmax);
```

[↑ Back to docs](graph_store_cppm_docs.md)

### `std`

```

import std;

```

[↑ Back to docs](graph_store_cppm_docs.md)

### `struct`

```

struct VertexL0 {
    LayerSize layer_n_;
```

[↑ Back to docs](graph_store_cppm_docs.md)


## T

### `This`

```
public:
    using This = GraphStoreInnerBase<OwnMem>;

```

[↑ Back to docs](graph_store_cppm_docs.md)

### `TryUpdateEnterPoint`

```

    std::pair<i32, VertexType> TryUpdateEnterPoint(i32 layer, VertexType vertex_i) {
        std::unique_lock lck(mtx_);
```

[↑ Back to docs](graph_store_cppm_docs.md)

### `template`

```

template <bool OwnMem>
class GraphStoreInnerBase {
```

[↑ Back to docs](graph_store_cppm_docs.md)

### `the`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](graph_store_cppm_docs.md)

### `this`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](graph_store_cppm_docs.md)

### `tmp`

```

    //---------------------------------------------- Following is the tmp debug function. ----------------------------------------------

```

[↑ Back to docs](graph_store_cppm_docs.md)


## U

### `Unless`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](graph_store_cppm_docs.md)

### `uintptr_t`

```
        } else {
            size_t offset = reinterpret_cast<std::uintptr_t>(layer_p) + (layer_i - 1) * meta.levelx_size();
            return reinte...
```

[↑ Back to docs](graph_store_cppm_docs.md)

### `under`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](graph_store_cppm_docs.md)

### `unique_lock`

```
    std::pair<i32, VertexType> GetEnterPoint() const {
        std::unique_lock lck(mtx_);
        return {max_layer_, enterpoint_};
```

[↑ Back to docs](graph_store_cppm_docs.md)

### `use`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](graph_store_cppm_docs.md)

### `using`

```
public:
    using This = GraphStoreInnerBase<OwnMem>;

```

[↑ Back to docs](graph_store_cppm_docs.md)


## V

### `Version`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](graph_store_cppm_docs.md)

### `VertexL0`

```

struct VertexL0 {
    LayerSize layer_n_;
```

[↑ Back to docs](graph_store_cppm_docs.md)

### `VertexLX`

```
};
struct VertexLX {
    VertexListSize neighbor_n_;
```

[↑ Back to docs](graph_store_cppm_docs.md)

### `VertexListSize`

```
    char *layers_p_;
    VertexListSize neighbor_n_;
    VertexType neighbors_[];
```

[↑ Back to docs](graph_store_cppm_docs.md)

### `VertexType`

```
    VertexListSize neighbor_n_;
    VertexType neighbors_[];
};
```

[↑ Back to docs](graph_store_cppm_docs.md)

### `variable`

```
#pragma clang diagnostic push
#pragma clang diagnostic ignored "-Wunused-variable"
    void Check(VertexType cur_vertex_n, const GraphStoreMeta &meta,...
```

[↑ Back to docs](graph_store_cppm_docs.md)

### `vector`

```
    static void SaveToPtr(LocalFileHandle &file_handle,
                          const std::vector<const This *> &inners,
                          c...
```

[↑ Back to docs](graph_store_cppm_docs.md)

### `vertex_i`

```

    std::pair<i32, VertexType> TryUpdateEnterPoint(i32 layer, VertexType vertex_i) {
        std::unique_lock lck(mtx_);
```

[↑ Back to docs](graph_store_cppm_docs.md)

### `vertex_i_offset`

```
#pragma clang diagnostic ignored "-Wunused-variable"
    void Check(VertexType cur_vertex_n, const GraphStoreMeta &meta, VertexType vertex_i_offset, s...
```

[↑ Back to docs](graph_store_cppm_docs.md)

### `void`

```

    void Save(LocalFileHandle &file_handle, size_t cur_vec_num) const {
        file_handle.Append(&Mmax0_, sizeof(Mmax0_));
```

[↑ Back to docs](graph_store_cppm_docs.md)


## W

### `WARRANTIES`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](graph_store_cppm_docs.md)

### `WITHOUT`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](graph_store_cppm_docs.md)

### `Wunused`

```
#pragma clang diagnostic push
#pragma clang diagnostic ignored "-Wunused-variable"
    void Check(VertexType cur_vertex_n, const GraphStoreMeta &meta,...
```

[↑ Back to docs](graph_store_cppm_docs.md)

### `with`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](graph_store_cppm_docs.md)

### `writing`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](graph_store_cppm_docs.md)

### `www`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](graph_store_cppm_docs.md)


## Y

### `You`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](graph_store_cppm_docs.md)

### `you`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](graph_store_cppm_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
