# Keywords Index: emvb_index_in_mem.cppm

**Source:** `src/storage/knn_index/emvb/emvb_index_in_mem.cppm`
**Total Keywords:** 172

---


## A

### `ANY`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](emvb_index_in_mem_cppm_docs.md)

### `All`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](emvb_index_in_mem_cppm_docs.md)

### `Apache`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](emvb_index_in_mem_cppm_docs.md)

### `agreed`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](emvb_index_in_mem_cppm_docs.md)

### `and`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](emvb_index_in_mem_cppm_docs.md)

### `apache`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](emvb_index_in_mem_cppm_docs.md)

### `applicable`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](emvb_index_in_mem_cppm_docs.md)

### `atomic_flag`

```
    std::unique_ptr<EMVBIndex> emvb_index_;
    std::atomic_flag is_built_;
    mutable std::shared_mutex rw_mutex_;
```

[↑ Back to docs](emvb_index_in_mem_cppm_docs.md)


## B

### `BASIS`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](emvb_index_in_mem_cppm_docs.md)

### `Bitmask`

```
    // return id: offset in the segment
    std::variant<std::pair<u32, u32>, EMVBInMemQueryResultType> SearchWithBitmask(const f32 *query_ptr,
      ...
```

[↑ Back to docs](emvb_index_in_mem_cppm_docs.md)

### `BlockIndex`

```
class EMVBIndex;
struct BlockIndex;
class ColumnVector;
```

[↑ Back to docs](emvb_index_in_mem_cppm_docs.md)

### `BufferManager`

```

class BufferManager;
// class ColumnDef;
```

[↑ Back to docs](emvb_index_in_mem_cppm_docs.md)

### `BufferObj`

```
class ColumnVector;
class BufferObj;
class KVInstance;
```

[↑ Back to docs](emvb_index_in_mem_cppm_docs.md)

### `bar`

```
    mutable std::shared_mutex rw_mutex_;
    u32 build_index_threshold_ = 0; // bar for building index

```

[↑ Back to docs](emvb_index_in_mem_cppm_docs.md)

### `begin_row_id`

```
    const u32 embedding_dimension_ = 0;
    const RowID begin_row_id_ = {};
    const std::shared_ptr<ColumnDef> column_def_;
```

[↑ Back to docs](emvb_index_in_mem_cppm_docs.md)

### `begin_row_id_`

```
    const u32 embedding_dimension_ = 0;
    const RowID begin_row_id_ = {};
    const std::shared_ptr<ColumnDef> column_def_;
```

[↑ Back to docs](emvb_index_in_mem_cppm_docs.md)

### `begin_ts`

```

    void Insert(const ColumnVector &col, u32 row_offset, u32 row_count, KVInstance &kv_instance, TxnTimeStamp begin_ts, MetaCache *meta_cache);

```

[↑ Back to docs](emvb_index_in_mem_cppm_docs.md)

### `bitmask`

```
                                                                                  u32 top_n,
                                                         ...
```

[↑ Back to docs](emvb_index_in_mem_cppm_docs.md)

### `block_index`

```
                                                                                  Bitmask &bitmask,
                                                  ...
```

[↑ Back to docs](emvb_index_in_mem_cppm_docs.md)

### `buffer_obj`

```

    void Dump(BufferObj *buffer_obj);

```

[↑ Back to docs](emvb_index_in_mem_cppm_docs.md)

### `build`

```
// 1. when data count is not enough for training centroids, just keep a record of the embeddings count
// 2. when data count is enough, build the emvb...
```

[↑ Back to docs](emvb_index_in_mem_cppm_docs.md)

### `build_index_threshold_`

```
    mutable std::shared_mutex rw_mutex_;
    u32 build_index_threshold_ = 0; // bar for building index

```

[↑ Back to docs](emvb_index_in_mem_cppm_docs.md)

### `building`

```
    mutable std::shared_mutex rw_mutex_;
    u32 build_index_threshold_ = 0; // bar for building index

```

[↑ Back to docs](emvb_index_in_mem_cppm_docs.md)


## C

### `CONDITIONS`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](emvb_index_in_mem_cppm_docs.md)

### `ChunkIndexMetaInfo`

```
class KVInstance;
struct ChunkIndexMetaInfo;
class MetaCache;
```

[↑ Back to docs](emvb_index_in_mem_cppm_docs.md)

### `ColumnDef`

```
class BufferManager;
// class ColumnDef;
class IndexBase;
```

[↑ Back to docs](emvb_index_in_mem_cppm_docs.md)

### `ColumnVector`

```
struct BlockIndex;
class ColumnVector;
class BufferObj;
```

[↑ Back to docs](emvb_index_in_mem_cppm_docs.md)

### `Copyright`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](emvb_index_in_mem_cppm_docs.md)

### `centroid_nprobe`

```
                                                                                  TxnTimeStamp begin_ts,
                                             ...
```

[↑ Back to docs](emvb_index_in_mem_cppm_docs.md)

### `centroids`

```

// 1. when data count is not enough for training centroids, just keep a record of the embeddings count
// 2. when data count is enough, build the emv...
```

[↑ Back to docs](emvb_index_in_mem_cppm_docs.md)

### `class`

```

class BufferManager;
// class ColumnDef;
```

[↑ Back to docs](emvb_index_in_mem_cppm_docs.md)

### `col`

```

import column_def;
import internal_types;
```

[↑ Back to docs](emvb_index_in_mem_cppm_docs.md)

### `column_def`

```

import column_def;
import internal_types;
```

[↑ Back to docs](emvb_index_in_mem_cppm_docs.md)

### `column_def_`

```
    const RowID begin_row_id_ = {};
    const std::shared_ptr<ColumnDef> column_def_;

```

[↑ Back to docs](emvb_index_in_mem_cppm_docs.md)

### `compliance`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](emvb_index_in_mem_cppm_docs.md)

### `const`

```
export class EMVBIndexInMem {
    const u32 residual_pq_subspace_num_ = 0;
    const u32 residual_pq_subspace_bits_ = 0;
```

[↑ Back to docs](emvb_index_in_mem_cppm_docs.md)

### `copy`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](emvb_index_in_mem_cppm_docs.md)

### `count`

```

// 1. when data count is not enough for training centroids, just keep a record of the embeddings count
// 2. when data count is enough, build the emv...
```

[↑ Back to docs](emvb_index_in_mem_cppm_docs.md)


## D

### `Dump`

```

    void Dump(BufferObj *buffer_obj);

```

[↑ Back to docs](emvb_index_in_mem_cppm_docs.md)

### `data`

```

// 1. when data count is not enough for training centroids, just keep a record of the embeddings count
// 2. when data count is enough, build the emv...
```

[↑ Back to docs](emvb_index_in_mem_cppm_docs.md)

### `db_id_str`

```

    std::string db_id_str_;
    std::string table_id_str_;
```

[↑ Back to docs](emvb_index_in_mem_cppm_docs.md)

### `db_id_str_`

```

    std::string db_id_str_;
    std::string table_id_str_;
```

[↑ Back to docs](emvb_index_in_mem_cppm_docs.md)

### `db_name_`

```
public:
    std::string db_name_{};
    std::string table_name_{};
```

[↑ Back to docs](emvb_index_in_mem_cppm_docs.md)

### `distributed`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](emvb_index_in_mem_cppm_docs.md)


## E

### `EMVBInMemQueryResultType`

```

using EMVBInMemQueryResultType = std::tuple<u32, std::unique_ptr<f32[]>, std::unique_ptr<u32[]>>;

```

[↑ Back to docs](emvb_index_in_mem_cppm_docs.md)

### `EMVBIndex`

```
class IndexBase;
class EMVBIndex;
struct BlockIndex;
```

[↑ Back to docs](emvb_index_in_mem_cppm_docs.md)

### `EMVBIndexInMem`

```
// 2. when data count is enough, build the emvb index
export class EMVBIndexInMem {
    const u32 residual_pq_subspace_num_ = 0;
```

[↑ Back to docs](emvb_index_in_mem_cppm_docs.md)

### `either`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](emvb_index_in_mem_cppm_docs.md)

### `embedding_count_`

```
    u32 row_count_ = 0;       // row of tensors
    u32 embedding_count_ = 0; // count of total embeddings
    std::unique_ptr<EMVBIndex> emvb_index_;
```

[↑ Back to docs](emvb_index_in_mem_cppm_docs.md)

### `embedding_dimension`

```
    const u32 residual_pq_subspace_bits_ = 0;
    const u32 embedding_dimension_ = 0;
    const RowID begin_row_id_ = {};
```

[↑ Back to docs](emvb_index_in_mem_cppm_docs.md)

### `embedding_dimension_`

```
    const u32 residual_pq_subspace_bits_ = 0;
    const u32 embedding_dimension_ = 0;
    const RowID begin_row_id_ = {};
```

[↑ Back to docs](emvb_index_in_mem_cppm_docs.md)

### `embeddings`

```

// 1. when data count is not enough for training centroids, just keep a record of the embeddings count
// 2. when data count is enough, build the emv...
```

[↑ Back to docs](emvb_index_in_mem_cppm_docs.md)

### `emvb`

```

export module infinity_core:emvb_index_in_mem;

```

[↑ Back to docs](emvb_index_in_mem_cppm_docs.md)

### `emvb_index_`

```

export module infinity_core:emvb_index_in_mem;

```

[↑ Back to docs](emvb_index_in_mem_cppm_docs.md)

### `emvb_index_in_mem`

```

export module infinity_core:emvb_index_in_mem;

```

[↑ Back to docs](emvb_index_in_mem_cppm_docs.md)

### `enough`

```

// 1. when data count is not enough for training centroids, just keep a record of the embeddings count
// 2. when data count is enough, build the emv...
```

[↑ Back to docs](emvb_index_in_mem_cppm_docs.md)

### `except`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](emvb_index_in_mem_cppm_docs.md)

### `export`

```

export module infinity_core:emvb_index_in_mem;

```

[↑ Back to docs](emvb_index_in_mem_cppm_docs.md)

### `express`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](emvb_index_in_mem_cppm_docs.md)


## F

### `f32`

```

using EMVBInMemQueryResultType = std::tuple<u32, std::unique_ptr<f32[]>, std::unique_ptr<u32[]>>;

```

[↑ Back to docs](emvb_index_in_mem_cppm_docs.md)

### `file`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](emvb_index_in_mem_cppm_docs.md)

### `for`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](emvb_index_in_mem_cppm_docs.md)


## G

### `GetBeginRowID`

```

    RowID GetBeginRowID() const { return begin_row_id_; }

```

[↑ Back to docs](emvb_index_in_mem_cppm_docs.md)

### `GetChunkIndexMetaInfo`

```

    const ChunkIndexMetaInfo GetChunkIndexMetaInfo() const;
};
```

[↑ Back to docs](emvb_index_in_mem_cppm_docs.md)

### `GetRowCount`

```

    u32 GetRowCount() const;

```

[↑ Back to docs](emvb_index_in_mem_cppm_docs.md)

### `governing`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](emvb_index_in_mem_cppm_docs.md)


## H

### `https`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](emvb_index_in_mem_cppm_docs.md)


## I

### `Inc`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](emvb_index_in_mem_cppm_docs.md)

### `IndexBase`

```
// class ColumnDef;
class IndexBase;
class EMVBIndex;
```

[↑ Back to docs](emvb_index_in_mem_cppm_docs.md)

### `InfiniFlow`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](emvb_index_in_mem_cppm_docs.md)

### `Insert`

```

    void Insert(const ColumnVector &col, u32 row_offset, u32 row_count, KVInstance &kv_instance, TxnTimeStamp begin_ts, MetaCache *meta_cache);

```

[↑ Back to docs](emvb_index_in_mem_cppm_docs.md)

### `implied`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](emvb_index_in_mem_cppm_docs.md)

### `import`

```

import :roaring_bitmap;

```

[↑ Back to docs](emvb_index_in_mem_cppm_docs.md)

### `index`

```

export module infinity_core:emvb_index_in_mem;

```

[↑ Back to docs](emvb_index_in_mem_cppm_docs.md)

### `index_base`

```
    static std::shared_ptr<EMVBIndexInMem>
    NewEMVBIndexInMem(const std::shared_ptr<IndexBase> &index_base, const std::shared_ptr<ColumnDef> &colum...
```

[↑ Back to docs](emvb_index_in_mem_cppm_docs.md)

### `index_name_`

```
    std::string table_name_{};
    std::string index_name_{};
    SegmentID segment_id_ = -1;
```

[↑ Back to docs](emvb_index_in_mem_cppm_docs.md)

### `infinity`

```

export module infinity_core:emvb_index_in_mem;

```

[↑ Back to docs](emvb_index_in_mem_cppm_docs.md)

### `infinity_core`

```

export module infinity_core:emvb_index_in_mem;

```

[↑ Back to docs](emvb_index_in_mem_cppm_docs.md)

### `internal_types`

```
import column_def;
import internal_types;

```

[↑ Back to docs](emvb_index_in_mem_cppm_docs.md)

### `is_built_`

```
    std::unique_ptr<EMVBIndex> emvb_index_;
    std::atomic_flag is_built_;
    mutable std::shared_mutex rw_mutex_;
```

[↑ Back to docs](emvb_index_in_mem_cppm_docs.md)


## J

### `just`

```

// 1. when data count is not enough for training centroids, just keep a record of the embeddings count
// 2. when data count is enough, build the emv...
```

[↑ Back to docs](emvb_index_in_mem_cppm_docs.md)


## K

### `KIND`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](emvb_index_in_mem_cppm_docs.md)

### `KVInstance`

```
class BufferObj;
class KVInstance;
struct ChunkIndexMetaInfo;
```

[↑ Back to docs](emvb_index_in_mem_cppm_docs.md)

### `keep`

```

// 1. when data count is not enough for training centroids, just keep a record of the embeddings count
// 2. when data count is enough, build the emv...
```

[↑ Back to docs](emvb_index_in_mem_cppm_docs.md)

### `kv_instance`

```

    void Insert(const ColumnVector &col, u32 row_offset, u32 row_count, KVInstance &kv_instance, TxnTimeStamp begin_ts, MetaCache *meta_cache);

```

[↑ Back to docs](emvb_index_in_mem_cppm_docs.md)


## L

### `LICENSE`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](emvb_index_in_mem_cppm_docs.md)

### `License`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](emvb_index_in_mem_cppm_docs.md)

### `Licensed`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](emvb_index_in_mem_cppm_docs.md)

### `language`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](emvb_index_in_mem_cppm_docs.md)

### `law`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](emvb_index_in_mem_cppm_docs.md)

### `licenses`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](emvb_index_in_mem_cppm_docs.md)

### `limitations`

```
// See the License for the specific language governing permissions and
// limitations under the License.

```

[↑ Back to docs](emvb_index_in_mem_cppm_docs.md)


## M

### `MetaCache`

```
struct ChunkIndexMetaInfo;
class MetaCache;

```

[↑ Back to docs](emvb_index_in_mem_cppm_docs.md)

### `may`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](emvb_index_in_mem_cppm_docs.md)

### `meta_cache`

```

    void Insert(const ColumnVector &col, u32 row_offset, u32 row_count, KVInstance &kv_instance, TxnTimeStamp begin_ts, MetaCache *meta_cache);

```

[↑ Back to docs](emvb_index_in_mem_cppm_docs.md)

### `module`

```

export module infinity_core:emvb_index_in_mem;

```

[↑ Back to docs](emvb_index_in_mem_cppm_docs.md)

### `move`

```
    void SetSegmentID(std::string db_id_str, std::string table_id_str, SegmentID segment_id) {
        db_id_str_ = std::move(db_id_str);
        tabl...
```

[↑ Back to docs](emvb_index_in_mem_cppm_docs.md)

### `mutable`

```
    std::atomic_flag is_built_;
    mutable std::shared_mutex rw_mutex_;
    u32 build_index_threshold_ = 0; // bar for building index
```

[↑ Back to docs](emvb_index_in_mem_cppm_docs.md)


## N

### `NewEMVBIndexInMem`

```
    static std::shared_ptr<EMVBIndexInMem>
    NewEMVBIndexInMem(const std::shared_ptr<IndexBase> &index_base, const std::shared_ptr<ColumnDef> &colum...
```

[↑ Back to docs](emvb_index_in_mem_cppm_docs.md)

### `n_doc_to_score`

```
                                                                                  f32 threshold_first,
                                               ...
```

[↑ Back to docs](emvb_index_in_mem_cppm_docs.md)

### `namespace`

```

namespace infinity {

```

[↑ Back to docs](emvb_index_in_mem_cppm_docs.md)

### `not`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](emvb_index_in_mem_cppm_docs.md)


## O

### `obtain`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](emvb_index_in_mem_cppm_docs.md)

### `offset`

```

    void Insert(const ColumnVector &col, u32 row_offset, u32 row_count, KVInstance &kv_instance, TxnTimeStamp begin_ts, MetaCache *meta_cache);

```

[↑ Back to docs](emvb_index_in_mem_cppm_docs.md)

### `org`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](emvb_index_in_mem_cppm_docs.md)

### `out_second_stage`

```
                                                                                  u32 n_doc_to_score,
                                                ...
```

[↑ Back to docs](emvb_index_in_mem_cppm_docs.md)


## P

### `pair`

```
    // return id: offset in the segment
    std::variant<std::pair<u32, u32>, EMVBInMemQueryResultType> SearchWithBitmask(const f32 *query_ptr,
      ...
```

[↑ Back to docs](emvb_index_in_mem_cppm_docs.md)

### `permissions`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](emvb_index_in_mem_cppm_docs.md)

### `public`

```

public:
    std::string db_name_{};
```

[↑ Back to docs](emvb_index_in_mem_cppm_docs.md)


## Q

### `query_embedding_num`

```
    std::variant<std::pair<u32, u32>, EMVBInMemQueryResultType> SearchWithBitmask(const f32 *query_ptr,
                                              ...
```

[↑ Back to docs](emvb_index_in_mem_cppm_docs.md)

### `query_ptr`

```
    // return id: offset in the segment
    std::variant<std::pair<u32, u32>, EMVBInMemQueryResultType> SearchWithBitmask(const f32 *query_ptr,
      ...
```

[↑ Back to docs](emvb_index_in_mem_cppm_docs.md)


## R

### `RowID`

```
    const u32 embedding_dimension_ = 0;
    const RowID begin_row_id_ = {};
    const std::shared_ptr<ColumnDef> column_def_;
```

[↑ Back to docs](emvb_index_in_mem_cppm_docs.md)

### `record`

```

// 1. when data count is not enough for training centroids, just keep a record of the embeddings count
// 2. when data count is enough, build the emv...
```

[↑ Back to docs](emvb_index_in_mem_cppm_docs.md)

### `required`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](emvb_index_in_mem_cppm_docs.md)

### `reserved`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](emvb_index_in_mem_cppm_docs.md)

### `residual_pq_subspace_bits`

```
    const u32 residual_pq_subspace_num_ = 0;
    const u32 residual_pq_subspace_bits_ = 0;
    const u32 embedding_dimension_ = 0;
```

[↑ Back to docs](emvb_index_in_mem_cppm_docs.md)

### `residual_pq_subspace_bits_`

```
    const u32 residual_pq_subspace_num_ = 0;
    const u32 residual_pq_subspace_bits_ = 0;
    const u32 embedding_dimension_ = 0;
```

[↑ Back to docs](emvb_index_in_mem_cppm_docs.md)

### `residual_pq_subspace_num`

```
export class EMVBIndexInMem {
    const u32 residual_pq_subspace_num_ = 0;
    const u32 residual_pq_subspace_bits_ = 0;
```

[↑ Back to docs](emvb_index_in_mem_cppm_docs.md)

### `residual_pq_subspace_num_`

```
export class EMVBIndexInMem {
    const u32 residual_pq_subspace_num_ = 0;
    const u32 residual_pq_subspace_bits_ = 0;
```

[↑ Back to docs](emvb_index_in_mem_cppm_docs.md)

### `return`

```

    RowID GetBeginRowID() const { return begin_row_id_; }

```

[↑ Back to docs](emvb_index_in_mem_cppm_docs.md)

### `rights`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](emvb_index_in_mem_cppm_docs.md)

### `roaring_bitmap`

```

import :roaring_bitmap;

```

[↑ Back to docs](emvb_index_in_mem_cppm_docs.md)

### `row`

```
    const u32 embedding_dimension_ = 0;
    const RowID begin_row_id_ = {};
    const std::shared_ptr<ColumnDef> column_def_;
```

[↑ Back to docs](emvb_index_in_mem_cppm_docs.md)

### `row_count`

```

    u32 row_count_ = 0;       // row of tensors
    u32 embedding_count_ = 0; // count of total embeddings
```

[↑ Back to docs](emvb_index_in_mem_cppm_docs.md)

### `row_count_`

```

    u32 row_count_ = 0;       // row of tensors
    u32 embedding_count_ = 0; // count of total embeddings
```

[↑ Back to docs](emvb_index_in_mem_cppm_docs.md)

### `row_offset`

```

    void Insert(const ColumnVector &col, u32 row_offset, u32 row_count, KVInstance &kv_instance, TxnTimeStamp begin_ts, MetaCache *meta_cache);

```

[↑ Back to docs](emvb_index_in_mem_cppm_docs.md)

### `rw_mutex_`

```
    std::atomic_flag is_built_;
    mutable std::shared_mutex rw_mutex_;
    u32 build_index_threshold_ = 0; // bar for building index
```

[↑ Back to docs](emvb_index_in_mem_cppm_docs.md)


## S

### `SearchWithBitmask`

```
    // return id: offset in the segment
    std::variant<std::pair<u32, u32>, EMVBInMemQueryResultType> SearchWithBitmask(const f32 *query_ptr,
      ...
```

[↑ Back to docs](emvb_index_in_mem_cppm_docs.md)

### `See`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](emvb_index_in_mem_cppm_docs.md)

### `SegmentID`

```
    std::string index_name_{};
    SegmentID segment_id_ = -1;

```

[↑ Back to docs](emvb_index_in_mem_cppm_docs.md)

### `SetSegmentID`

```

    void SetSegmentID(std::string db_id_str, std::string table_id_str, SegmentID segment_id) {
        db_id_str_ = std::move(db_id_str);
```

[↑ Back to docs](emvb_index_in_mem_cppm_docs.md)

### `segment`

```
    std::string index_name_{};
    SegmentID segment_id_ = -1;

```

[↑ Back to docs](emvb_index_in_mem_cppm_docs.md)

### `segment_id`

```
    std::string index_name_{};
    SegmentID segment_id_ = -1;

```

[↑ Back to docs](emvb_index_in_mem_cppm_docs.md)

### `segment_id_`

```
    std::string index_name_{};
    SegmentID segment_id_ = -1;

```

[↑ Back to docs](emvb_index_in_mem_cppm_docs.md)

### `shared_mutex`

```
    std::atomic_flag is_built_;
    mutable std::shared_mutex rw_mutex_;
    u32 build_index_threshold_ = 0; // bar for building index
```

[↑ Back to docs](emvb_index_in_mem_cppm_docs.md)

### `shared_ptr`

```
    const RowID begin_row_id_ = {};
    const std::shared_ptr<ColumnDef> column_def_;

```

[↑ Back to docs](emvb_index_in_mem_cppm_docs.md)

### `software`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](emvb_index_in_mem_cppm_docs.md)

### `specific`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](emvb_index_in_mem_cppm_docs.md)

### `static`

```

    static std::shared_ptr<EMVBIndexInMem>
    NewEMVBIndexInMem(const std::shared_ptr<IndexBase> &index_base, const std::shared_ptr<ColumnDef> &colu...
```

[↑ Back to docs](emvb_index_in_mem_cppm_docs.md)

### `std`

```

using EMVBInMemQueryResultType = std::tuple<u32, std::unique_ptr<f32[]>, std::unique_ptr<u32[]>>;

```

[↑ Back to docs](emvb_index_in_mem_cppm_docs.md)

### `string`

```

    std::string db_id_str_;
    std::string table_id_str_;
```

[↑ Back to docs](emvb_index_in_mem_cppm_docs.md)

### `struct`

```
class EMVBIndex;
struct BlockIndex;
class ColumnVector;
```

[↑ Back to docs](emvb_index_in_mem_cppm_docs.md)


## T

### `TxnTimeStamp`

```

    void Insert(const ColumnVector &col, u32 row_offset, u32 row_count, KVInstance &kv_instance, TxnTimeStamp begin_ts, MetaCache *meta_cache);

```

[↑ Back to docs](emvb_index_in_mem_cppm_docs.md)

### `table_id_str`

```
    std::string db_id_str_;
    std::string table_id_str_;

```

[↑ Back to docs](emvb_index_in_mem_cppm_docs.md)

### `table_id_str_`

```
    std::string db_id_str_;
    std::string table_id_str_;

```

[↑ Back to docs](emvb_index_in_mem_cppm_docs.md)

### `table_name_`

```
    std::string db_name_{};
    std::string table_name_{};
    std::string index_name_{};
```

[↑ Back to docs](emvb_index_in_mem_cppm_docs.md)

### `tensors`

```

    u32 row_count_ = 0;       // row of tensors
    u32 embedding_count_ = 0; // count of total embeddings
```

[↑ Back to docs](emvb_index_in_mem_cppm_docs.md)

### `the`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](emvb_index_in_mem_cppm_docs.md)

### `this`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](emvb_index_in_mem_cppm_docs.md)

### `threshold_final`

```
                                                                                  u32 out_second_stage,
                                              ...
```

[↑ Back to docs](emvb_index_in_mem_cppm_docs.md)

### `threshold_first`

```
                                                                                  u32 centroid_nprobe,
                                               ...
```

[↑ Back to docs](emvb_index_in_mem_cppm_docs.md)

### `top_n`

```
                                                                                  u32 query_embedding_num,
                                           ...
```

[↑ Back to docs](emvb_index_in_mem_cppm_docs.md)

### `total`

```
    u32 row_count_ = 0;       // row of tensors
    u32 embedding_count_ = 0; // count of total embeddings
    std::unique_ptr<EMVBIndex> emvb_index_;
```

[↑ Back to docs](emvb_index_in_mem_cppm_docs.md)

### `training`

```

// 1. when data count is not enough for training centroids, just keep a record of the embeddings count
// 2. when data count is enough, build the emv...
```

[↑ Back to docs](emvb_index_in_mem_cppm_docs.md)

### `tuple`

```

using EMVBInMemQueryResultType = std::tuple<u32, std::unique_ptr<f32[]>, std::unique_ptr<u32[]>>;

```

[↑ Back to docs](emvb_index_in_mem_cppm_docs.md)


## U

### `Unless`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](emvb_index_in_mem_cppm_docs.md)

### `u32`

```

using EMVBInMemQueryResultType = std::tuple<u32, std::unique_ptr<f32[]>, std::unique_ptr<u32[]>>;

```

[↑ Back to docs](emvb_index_in_mem_cppm_docs.md)

### `under`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](emvb_index_in_mem_cppm_docs.md)

### `unique_ptr`

```

using EMVBInMemQueryResultType = std::tuple<u32, std::unique_ptr<f32[]>, std::unique_ptr<u32[]>>;

```

[↑ Back to docs](emvb_index_in_mem_cppm_docs.md)

### `use`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](emvb_index_in_mem_cppm_docs.md)

### `using`

```

using EMVBInMemQueryResultType = std::tuple<u32, std::unique_ptr<f32[]>, std::unique_ptr<u32[]>>;

```

[↑ Back to docs](emvb_index_in_mem_cppm_docs.md)


## V

### `Version`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](emvb_index_in_mem_cppm_docs.md)

### `variant`

```
    // return id: offset in the segment
    std::variant<std::pair<u32, u32>, EMVBInMemQueryResultType> SearchWithBitmask(const f32 *query_ptr,
      ...
```

[↑ Back to docs](emvb_index_in_mem_cppm_docs.md)

### `void`

```

    void SetSegmentID(std::string db_id_str, std::string table_id_str, SegmentID segment_id) {
        db_id_str_ = std::move(db_id_str);
```

[↑ Back to docs](emvb_index_in_mem_cppm_docs.md)


## W

### `WARRANTIES`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](emvb_index_in_mem_cppm_docs.md)

### `WITHOUT`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](emvb_index_in_mem_cppm_docs.md)

### `when`

```

// 1. when data count is not enough for training centroids, just keep a record of the embeddings count
// 2. when data count is enough, build the emv...
```

[↑ Back to docs](emvb_index_in_mem_cppm_docs.md)

### `with`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](emvb_index_in_mem_cppm_docs.md)

### `writing`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](emvb_index_in_mem_cppm_docs.md)

### `www`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](emvb_index_in_mem_cppm_docs.md)


## Y

### `You`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](emvb_index_in_mem_cppm_docs.md)

### `you`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](emvb_index_in_mem_cppm_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
