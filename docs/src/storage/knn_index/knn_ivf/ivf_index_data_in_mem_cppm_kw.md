# Keywords Index: ivf_index_data_in_mem.cppm

**Source:** `src/storage/knn_index/knn_ivf/ivf_index_data_in_mem.cppm`
**Total Keywords:** 147

---


## A

### `ANY`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](ivf_index_data_in_mem_cppm_docs.md)

### `All`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](ivf_index_data_in_mem_cppm_docs.md)

### `Apache`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](ivf_index_data_in_mem_cppm_docs.md)

### `add_result_func`

```
                     const std::function<bool(SegmentOffset)> &satisfy_filter_func,
                     const std::function<void(f32, SegmentOffset)>...
```

[↑ Back to docs](ivf_index_data_in_mem_cppm_docs.md)

### `agreed`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](ivf_index_data_in_mem_cppm_docs.md)

### `and`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](ivf_index_data_in_mem_cppm_docs.md)

### `apache`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](ivf_index_data_in_mem_cppm_docs.md)

### `applicable`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](ivf_index_data_in_mem_cppm_docs.md)

### `atomic_flag`

```
    const RowID begin_row_id_ = {};
    std::atomic_flag have_ivf_index_ = {};
    mutable std::shared_mutex rw_mutex_ = {};
```

[↑ Back to docs](ivf_index_data_in_mem_cppm_docs.md)


## B

### `BASIS`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](ivf_index_data_in_mem_cppm_docs.md)

### `BaseMemIndex`

```

export class IVFIndexInMem : public BaseMemIndex {
protected:
```

[↑ Back to docs](ivf_index_data_in_mem_cppm_docs.md)

### `BlockOffset`

```

    virtual void InsertBlockData(const SegmentOffset block_offset, const ColumnVector &col, BlockOffset row_offset, BlockOffset row_cnt) = 0;
    vir...
```

[↑ Back to docs](ivf_index_data_in_mem_cppm_docs.md)

### `BufferHandle`

```
    bool own_ivf_index_storage_ = true;
    BufferHandle dump_handle_{};

```

[↑ Back to docs](ivf_index_data_in_mem_cppm_docs.md)

### `BufferManager`

```

class BufferManager;
class IndexBase;
```

[↑ Back to docs](ivf_index_data_in_mem_cppm_docs.md)

### `BufferObj`

```
export struct ColumnVector;
class BufferObj;

```

[↑ Back to docs](ivf_index_data_in_mem_cppm_docs.md)

### `base_memindex`

```
import :buffer_handle;
import :base_memindex;
import :memindex_tracer;
```

[↑ Back to docs](ivf_index_data_in_mem_cppm_docs.md)

### `begin_row_id`

```
protected:
    const RowID begin_row_id_ = {};
    std::atomic_flag have_ivf_index_ = {};
```

[↑ Back to docs](ivf_index_data_in_mem_cppm_docs.md)

### `begin_row_id_`

```
protected:
    const RowID begin_row_id_ = {};
    std::atomic_flag have_ivf_index_ = {};
```

[↑ Back to docs](ivf_index_data_in_mem_cppm_docs.md)

### `block_offset`

```

    virtual void InsertBlockData(const SegmentOffset block_offset, const ColumnVector &col, BlockOffset row_offset, BlockOffset row_cnt) = 0;
    vir...
```

[↑ Back to docs](ivf_index_data_in_mem_cppm_docs.md)

### `bool`

```
    IVF_Index_Storage *ivf_index_storage_ = nullptr;
    bool own_ivf_index_storage_ = true;
    BufferHandle dump_handle_{};
```

[↑ Back to docs](ivf_index_data_in_mem_cppm_docs.md)

### `buffer_handle`

```
import :ivf_index_storage;
import :buffer_handle;
import :base_memindex;
```

[↑ Back to docs](ivf_index_data_in_mem_cppm_docs.md)

### `buffer_obj`

```
    virtual void InsertBlockData(const SegmentOffset block_offset, const ColumnVector &col, BlockOffset row_offset, BlockOffset row_cnt) = 0;
    virt...
```

[↑ Back to docs](ivf_index_data_in_mem_cppm_docs.md)


## C

### `CONDITIONS`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](ivf_index_data_in_mem_cppm_docs.md)

### `ChunkIndexMetaInfo`

```

    const ChunkIndexMetaInfo GetChunkIndexMetaInfo() const override;

```

[↑ Back to docs](ivf_index_data_in_mem_cppm_docs.md)

### `ColumnDef`

```
                     const std::function<void(f32, SegmentOffset)> &add_result_func) const;
    static std::shared_ptr<IVFIndexInMem> NewIVFIndexInMem...
```

[↑ Back to docs](ivf_index_data_in_mem_cppm_docs.md)

### `ColumnVector`

```
class KnnDistanceBase1;
export struct ColumnVector;
class BufferObj;
```

[↑ Back to docs](ivf_index_data_in_mem_cppm_docs.md)

### `Copyright`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](ivf_index_data_in_mem_cppm_docs.md)

### `chunk_index_meta`

```
import :memindex_tracer;
import :chunk_index_meta;

```

[↑ Back to docs](ivf_index_data_in_mem_cppm_docs.md)

### `class`

```

class BufferManager;
class IndexBase;
```

[↑ Back to docs](ivf_index_data_in_mem_cppm_docs.md)

### `col`

```

import column_def;
import logical_type;
```

[↑ Back to docs](ivf_index_data_in_mem_cppm_docs.md)

### `column_def`

```

import column_def;
import logical_type;
```

[↑ Back to docs](ivf_index_data_in_mem_cppm_docs.md)

### `column_logical_type`

```
                  const IndexIVFOption &ivf_option,
                  LogicalType column_logical_type,
                  EmbeddingDataType embedding_d...
```

[↑ Back to docs](ivf_index_data_in_mem_cppm_docs.md)

### `compliance`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](ivf_index_data_in_mem_cppm_docs.md)

### `const`

```
protected:
    const RowID begin_row_id_ = {};
    std::atomic_flag have_ivf_index_ = {};
```

[↑ Back to docs](ivf_index_data_in_mem_cppm_docs.md)

### `copy`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](ivf_index_data_in_mem_cppm_docs.md)


## D

### `Dump`

```
    virtual void InsertBlockData(const SegmentOffset block_offset, const ColumnVector &col, BlockOffset row_offset, BlockOffset row_cnt) = 0;
    virt...
```

[↑ Back to docs](ivf_index_data_in_mem_cppm_docs.md)

### `distributed`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](ivf_index_data_in_mem_cppm_docs.md)

### `dump_handle_`

```
    bool own_ivf_index_storage_ = true;
    BufferHandle dump_handle_{};

```

[↑ Back to docs](ivf_index_data_in_mem_cppm_docs.md)


## E

### `EmbeddingDataType`

```
                  LogicalType column_logical_type,
                  EmbeddingDataType embedding_data_type,
                  u32 embedding_dimension)...
```

[↑ Back to docs](ivf_index_data_in_mem_cppm_docs.md)

### `either`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](ivf_index_data_in_mem_cppm_docs.md)

### `embedding_data_type`

```
                  LogicalType column_logical_type,
                  EmbeddingDataType embedding_data_type,
                  u32 embedding_dimension)...
```

[↑ Back to docs](ivf_index_data_in_mem_cppm_docs.md)

### `embedding_dimension`

```
    const IndexIVFOption &ivf_option() const { return ivf_index_storage_->ivf_option(); }
    u32 embedding_dimension() const { return ivf_index_stora...
```

[↑ Back to docs](ivf_index_data_in_mem_cppm_docs.md)

### `except`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](ivf_index_data_in_mem_cppm_docs.md)

### `export`

```

export module infinity_core:ivf_index_data_in_mem;

```

[↑ Back to docs](ivf_index_data_in_mem_cppm_docs.md)

### `express`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](ivf_index_data_in_mem_cppm_docs.md)


## F

### `f32`

```
                     const std::function<bool(SegmentOffset)> &satisfy_filter_func,
                     const std::function<void(f32, SegmentOffset)>...
```

[↑ Back to docs](ivf_index_data_in_mem_cppm_docs.md)

### `file`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](ivf_index_data_in_mem_cppm_docs.md)

### `for`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](ivf_index_data_in_mem_cppm_docs.md)

### `function`

```
                     u32 nprobe,
                     const std::function<bool(SegmentOffset)> &satisfy_filter_func,
                     const std::f...
```

[↑ Back to docs](ivf_index_data_in_mem_cppm_docs.md)


## G

### `GetBeginRowID`

```

    virtual RowID GetBeginRowID() const override = 0;

```

[↑ Back to docs](ivf_index_data_in_mem_cppm_docs.md)

### `GetChunkIndexMetaInfo`

```

    const ChunkIndexMetaInfo GetChunkIndexMetaInfo() const override;

```

[↑ Back to docs](ivf_index_data_in_mem_cppm_docs.md)

### `GetInputRowCount`

```
    virtual ~IVFIndexInMem();
    u32 GetInputRowCount() const;

```

[↑ Back to docs](ivf_index_data_in_mem_cppm_docs.md)

### `GetRowCount`

```

    virtual u32 GetRowCount() const = 0;

```

[↑ Back to docs](ivf_index_data_in_mem_cppm_docs.md)

### `governing`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](ivf_index_data_in_mem_cppm_docs.md)


## H

### `have_ivf_index_`

```
    const RowID begin_row_id_ = {};
    std::atomic_flag have_ivf_index_ = {};
    mutable std::shared_mutex rw_mutex_ = {};
```

[↑ Back to docs](ivf_index_data_in_mem_cppm_docs.md)

### `https`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](ivf_index_data_in_mem_cppm_docs.md)


## I

### `IVFIndexInMem`

```

export class IVFIndexInMem : public BaseMemIndex {
protected:
```

[↑ Back to docs](ivf_index_data_in_mem_cppm_docs.md)

### `IVF_Index_Storage`

```
    u32 input_embedding_count_ = 0;
    IVF_Index_Storage *ivf_index_storage_ = nullptr;
    bool own_ivf_index_storage_ = true;
```

[↑ Back to docs](ivf_index_data_in_mem_cppm_docs.md)

### `Inc`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](ivf_index_data_in_mem_cppm_docs.md)

### `IndexBase`

```
class BufferManager;
class IndexBase;
class KnnDistanceBase1;
```

[↑ Back to docs](ivf_index_data_in_mem_cppm_docs.md)

### `IndexIVFOption`

```

    const IndexIVFOption &ivf_option() const { return ivf_index_storage_->ivf_option(); }
    u32 embedding_dimension() const { return ivf_index_stor...
```

[↑ Back to docs](ivf_index_data_in_mem_cppm_docs.md)

### `InfiniFlow`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](ivf_index_data_in_mem_cppm_docs.md)

### `InsertBlockData`

```

    virtual void InsertBlockData(const SegmentOffset block_offset, const ColumnVector &col, BlockOffset row_offset, BlockOffset row_cnt) = 0;
    vir...
```

[↑ Back to docs](ivf_index_data_in_mem_cppm_docs.md)

### `implied`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](ivf_index_data_in_mem_cppm_docs.md)

### `import`

```

import :index_ivf;
import :ivf_index_storage;
```

[↑ Back to docs](ivf_index_data_in_mem_cppm_docs.md)

### `index_base`

```
                     const std::function<void(f32, SegmentOffset)> &add_result_func) const;
    static std::shared_ptr<IVFIndexInMem> NewIVFIndexInMem...
```

[↑ Back to docs](ivf_index_data_in_mem_cppm_docs.md)

### `index_ivf`

```

import :index_ivf;
import :ivf_index_storage;
```

[↑ Back to docs](ivf_index_data_in_mem_cppm_docs.md)

### `infinity`

```

export module infinity_core:ivf_index_data_in_mem;

```

[↑ Back to docs](ivf_index_data_in_mem_cppm_docs.md)

### `infinity_core`

```

export module infinity_core:ivf_index_data_in_mem;

```

[↑ Back to docs](ivf_index_data_in_mem_cppm_docs.md)

### `input_embedding_count_`

```
    u32 input_row_count_ = 0;
    u32 input_embedding_count_ = 0;
    IVF_Index_Storage *ivf_index_storage_ = nullptr;
```

[↑ Back to docs](ivf_index_data_in_mem_cppm_docs.md)

### `input_row_count_`

```
    mutable std::shared_mutex rw_mutex_ = {};
    u32 input_row_count_ = 0;
    u32 input_embedding_count_ = 0;
```

[↑ Back to docs](ivf_index_data_in_mem_cppm_docs.md)

### `internal_types`

```
import logical_type;
import internal_types;

```

[↑ Back to docs](ivf_index_data_in_mem_cppm_docs.md)

### `ivf_index_data_in_mem`

```

export module infinity_core:ivf_index_data_in_mem;

```

[↑ Back to docs](ivf_index_data_in_mem_cppm_docs.md)

### `ivf_index_storage`

```
import :index_ivf;
import :ivf_index_storage;
import :buffer_handle;
```

[↑ Back to docs](ivf_index_data_in_mem_cppm_docs.md)

### `ivf_index_storage_`

```
    u32 input_embedding_count_ = 0;
    IVF_Index_Storage *ivf_index_storage_ = nullptr;
    bool own_ivf_index_storage_ = true;
```

[↑ Back to docs](ivf_index_data_in_mem_cppm_docs.md)

### `ivf_option`

```

    const IndexIVFOption &ivf_option() const { return ivf_index_storage_->ivf_option(); }
    u32 embedding_dimension() const { return ivf_index_stor...
```

[↑ Back to docs](ivf_index_data_in_mem_cppm_docs.md)


## K

### `KIND`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](ivf_index_data_in_mem_cppm_docs.md)

### `KnnDistanceBase1`

```
class IndexBase;
class KnnDistanceBase1;
export struct ColumnVector;
```

[↑ Back to docs](ivf_index_data_in_mem_cppm_docs.md)

### `knn_distance`

```
    virtual void Dump(BufferObj *buffer_obj, size_t *p_dump_size = nullptr) = 0;
    void SearchIndex(const KnnDistanceBase1 *knn_distance,
          ...
```

[↑ Back to docs](ivf_index_data_in_mem_cppm_docs.md)


## L

### `LICENSE`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](ivf_index_data_in_mem_cppm_docs.md)

### `License`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](ivf_index_data_in_mem_cppm_docs.md)

### `Licensed`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](ivf_index_data_in_mem_cppm_docs.md)

### `LogicalType`

```
                  const IndexIVFOption &ivf_option,
                  LogicalType column_logical_type,
                  EmbeddingDataType embedding_d...
```

[↑ Back to docs](ivf_index_data_in_mem_cppm_docs.md)

### `language`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](ivf_index_data_in_mem_cppm_docs.md)

### `law`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](ivf_index_data_in_mem_cppm_docs.md)

### `licenses`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](ivf_index_data_in_mem_cppm_docs.md)

### `limitations`

```
// See the License for the specific language governing permissions and
// limitations under the License.

```

[↑ Back to docs](ivf_index_data_in_mem_cppm_docs.md)

### `logical_type`

```
import column_def;
import logical_type;
import internal_types;
```

[↑ Back to docs](ivf_index_data_in_mem_cppm_docs.md)


## M

### `MemoryUsed`

```

    virtual size_t MemoryUsed() const = 0;

```

[↑ Back to docs](ivf_index_data_in_mem_cppm_docs.md)

### `may`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](ivf_index_data_in_mem_cppm_docs.md)

### `memindex_tracer`

```
import :base_memindex;
import :memindex_tracer;
import :chunk_index_meta;
```

[↑ Back to docs](ivf_index_data_in_mem_cppm_docs.md)

### `module`

```

export module infinity_core:ivf_index_data_in_mem;

```

[↑ Back to docs](ivf_index_data_in_mem_cppm_docs.md)

### `mutable`

```
    std::atomic_flag have_ivf_index_ = {};
    mutable std::shared_mutex rw_mutex_ = {};
    u32 input_row_count_ = 0;
```

[↑ Back to docs](ivf_index_data_in_mem_cppm_docs.md)


## N

### `NewIVFIndexInMem`

```
                     const std::function<void(f32, SegmentOffset)> &add_result_func) const;
    static std::shared_ptr<IVFIndexInMem> NewIVFIndexInMem...
```

[↑ Back to docs](ivf_index_data_in_mem_cppm_docs.md)

### `namespace`

```

namespace infinity {

```

[↑ Back to docs](ivf_index_data_in_mem_cppm_docs.md)

### `not`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](ivf_index_data_in_mem_cppm_docs.md)

### `nprobe`

```
                     EmbeddingDataType query_element_type,
                     u32 nprobe,
                     const std::function<bool(SegmentOffse...
```

[↑ Back to docs](ivf_index_data_in_mem_cppm_docs.md)

### `nullptr`

```
    u32 input_embedding_count_ = 0;
    IVF_Index_Storage *ivf_index_storage_ = nullptr;
    bool own_ivf_index_storage_ = true;
```

[↑ Back to docs](ivf_index_data_in_mem_cppm_docs.md)


## O

### `obtain`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](ivf_index_data_in_mem_cppm_docs.md)

### `org`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](ivf_index_data_in_mem_cppm_docs.md)

### `override`

```

    virtual RowID GetBeginRowID() const override = 0;

```

[↑ Back to docs](ivf_index_data_in_mem_cppm_docs.md)

### `own_ivf_index_storage_`

```
    IVF_Index_Storage *ivf_index_storage_ = nullptr;
    bool own_ivf_index_storage_ = true;
    BufferHandle dump_handle_{};
```

[↑ Back to docs](ivf_index_data_in_mem_cppm_docs.md)


## P

### `p_dump_size`

```
    virtual void InsertBlockData(const SegmentOffset block_offset, const ColumnVector &col, BlockOffset row_offset, BlockOffset row_cnt) = 0;
    virt...
```

[↑ Back to docs](ivf_index_data_in_mem_cppm_docs.md)

### `permissions`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](ivf_index_data_in_mem_cppm_docs.md)

### `private`

```

private:
    virtual void SearchIndexInMem(const KnnDistanceBase1 *knn_distance,
```

[↑ Back to docs](ivf_index_data_in_mem_cppm_docs.md)

### `protected`

```
export class IVFIndexInMem : public BaseMemIndex {
protected:
    const RowID begin_row_id_ = {};
```

[↑ Back to docs](ivf_index_data_in_mem_cppm_docs.md)

### `public`

```

export class IVFIndexInMem : public BaseMemIndex {
protected:
```

[↑ Back to docs](ivf_index_data_in_mem_cppm_docs.md)


## Q

### `query_element_type`

```
                     const void *query_ptr,
                     EmbeddingDataType query_element_type,
                     u32 nprobe,
```

[↑ Back to docs](ivf_index_data_in_mem_cppm_docs.md)

### `query_ptr`

```
    void SearchIndex(const KnnDistanceBase1 *knn_distance,
                     const void *query_ptr,
                     EmbeddingDataType query_el...
```

[↑ Back to docs](ivf_index_data_in_mem_cppm_docs.md)


## R

### `RowID`

```
protected:
    const RowID begin_row_id_ = {};
    std::atomic_flag have_ivf_index_ = {};
```

[↑ Back to docs](ivf_index_data_in_mem_cppm_docs.md)

### `required`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](ivf_index_data_in_mem_cppm_docs.md)

### `reserved`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](ivf_index_data_in_mem_cppm_docs.md)

### `return`

```

    const IndexIVFOption &ivf_option() const { return ivf_index_storage_->ivf_option(); }
    u32 embedding_dimension() const { return ivf_index_stor...
```

[↑ Back to docs](ivf_index_data_in_mem_cppm_docs.md)

### `rights`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](ivf_index_data_in_mem_cppm_docs.md)

### `row_cnt`

```

    virtual void InsertBlockData(const SegmentOffset block_offset, const ColumnVector &col, BlockOffset row_offset, BlockOffset row_cnt) = 0;
    vir...
```

[↑ Back to docs](ivf_index_data_in_mem_cppm_docs.md)

### `row_offset`

```

    virtual void InsertBlockData(const SegmentOffset block_offset, const ColumnVector &col, BlockOffset row_offset, BlockOffset row_cnt) = 0;
    vir...
```

[↑ Back to docs](ivf_index_data_in_mem_cppm_docs.md)

### `rw_mutex_`

```
    std::atomic_flag have_ivf_index_ = {};
    mutable std::shared_mutex rw_mutex_ = {};
    u32 input_row_count_ = 0;
```

[↑ Back to docs](ivf_index_data_in_mem_cppm_docs.md)


## S

### `SearchIndex`

```
    virtual void Dump(BufferObj *buffer_obj, size_t *p_dump_size = nullptr) = 0;
    void SearchIndex(const KnnDistanceBase1 *knn_distance,
          ...
```

[↑ Back to docs](ivf_index_data_in_mem_cppm_docs.md)

### `SearchIndexInMem`

```
private:
    virtual void SearchIndexInMem(const KnnDistanceBase1 *knn_distance,
                                  const void *query_ptr,
```

[↑ Back to docs](ivf_index_data_in_mem_cppm_docs.md)

### `See`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](ivf_index_data_in_mem_cppm_docs.md)

### `SegmentOffset`

```

    virtual void InsertBlockData(const SegmentOffset block_offset, const ColumnVector &col, BlockOffset row_offset, BlockOffset row_cnt) = 0;
    vir...
```

[↑ Back to docs](ivf_index_data_in_mem_cppm_docs.md)

### `satisfy_filter_func`

```
                     u32 nprobe,
                     const std::function<bool(SegmentOffset)> &satisfy_filter_func,
                     const std::f...
```

[↑ Back to docs](ivf_index_data_in_mem_cppm_docs.md)

### `shared_mutex`

```
    std::atomic_flag have_ivf_index_ = {};
    mutable std::shared_mutex rw_mutex_ = {};
    u32 input_row_count_ = 0;
```

[↑ Back to docs](ivf_index_data_in_mem_cppm_docs.md)

### `shared_ptr`

```
                     const std::function<void(f32, SegmentOffset)> &add_result_func) const;
    static std::shared_ptr<IVFIndexInMem> NewIVFIndexInMem...
```

[↑ Back to docs](ivf_index_data_in_mem_cppm_docs.md)

### `size_t`

```
    virtual void InsertBlockData(const SegmentOffset block_offset, const ColumnVector &col, BlockOffset row_offset, BlockOffset row_cnt) = 0;
    virt...
```

[↑ Back to docs](ivf_index_data_in_mem_cppm_docs.md)

### `software`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](ivf_index_data_in_mem_cppm_docs.md)

### `specific`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](ivf_index_data_in_mem_cppm_docs.md)

### `static`

```
                     const std::function<void(f32, SegmentOffset)> &add_result_func) const;
    static std::shared_ptr<IVFIndexInMem> NewIVFIndexInMem...
```

[↑ Back to docs](ivf_index_data_in_mem_cppm_docs.md)

### `std`

```
    const RowID begin_row_id_ = {};
    std::atomic_flag have_ivf_index_ = {};
    mutable std::shared_mutex rw_mutex_ = {};
```

[↑ Back to docs](ivf_index_data_in_mem_cppm_docs.md)

### `struct`

```
class KnnDistanceBase1;
export struct ColumnVector;
class BufferObj;
```

[↑ Back to docs](ivf_index_data_in_mem_cppm_docs.md)


## T

### `the`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](ivf_index_data_in_mem_cppm_docs.md)

### `this`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](ivf_index_data_in_mem_cppm_docs.md)

### `true`

```
    IVF_Index_Storage *ivf_index_storage_ = nullptr;
    bool own_ivf_index_storage_ = true;
    BufferHandle dump_handle_{};
```

[↑ Back to docs](ivf_index_data_in_mem_cppm_docs.md)


## U

### `Unless`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](ivf_index_data_in_mem_cppm_docs.md)

### `u32`

```
    mutable std::shared_mutex rw_mutex_ = {};
    u32 input_row_count_ = 0;
    u32 input_embedding_count_ = 0;
```

[↑ Back to docs](ivf_index_data_in_mem_cppm_docs.md)

### `under`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](ivf_index_data_in_mem_cppm_docs.md)

### `use`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](ivf_index_data_in_mem_cppm_docs.md)


## V

### `Version`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](ivf_index_data_in_mem_cppm_docs.md)

### `virtual`

```
                  u32 embedding_dimension);
    virtual ~IVFIndexInMem();
    u32 GetInputRowCount() const;
```

[↑ Back to docs](ivf_index_data_in_mem_cppm_docs.md)

### `void`

```

    virtual void InsertBlockData(const SegmentOffset block_offset, const ColumnVector &col, BlockOffset row_offset, BlockOffset row_cnt) = 0;
    vir...
```

[↑ Back to docs](ivf_index_data_in_mem_cppm_docs.md)


## W

### `WARRANTIES`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](ivf_index_data_in_mem_cppm_docs.md)

### `WITHOUT`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](ivf_index_data_in_mem_cppm_docs.md)

### `with`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](ivf_index_data_in_mem_cppm_docs.md)

### `writing`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](ivf_index_data_in_mem_cppm_docs.md)

### `www`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](ivf_index_data_in_mem_cppm_docs.md)


## Y

### `You`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](ivf_index_data_in_mem_cppm_docs.md)

### `you`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](ivf_index_data_in_mem_cppm_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
