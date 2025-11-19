# Keywords Index: bmp_handler.cppm

**Source:** `src/storage/knn_index/sparse/bmp_handler.cppm`
**Total Keywords:** 197

---


## A

### `ANY`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](bmp_handler_cppm_docs.md)

### `AbstractBMP`

```

using AbstractBMP = std::variant<std::unique_ptr<BMPAlg<f32, i32, BMPCompressType::kCompressed>>,
                                 std::unique_ptr<BM...
```

[↑ Back to docs](bmp_handler_cppm_docs.md)

### `AddDocs`

```

    size_t AddDocs(SegmentOffset block_offset, const ColumnVector &col, BlockOffset offset, BlockOffset row_count);

```

[↑ Back to docs](bmp_handler_cppm_docs.md)

### `All`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](bmp_handler_cppm_docs.md)

### `Apache`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](bmp_handler_cppm_docs.md)

### `agreed`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](bmp_handler_cppm_docs.md)

### `and`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](bmp_handler_cppm_docs.md)

### `apache`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](bmp_handler_cppm_docs.md)

### `applicable`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](bmp_handler_cppm_docs.md)

### `auto`

```
    template <typename ResultType, typename DistFunc, typename Filter = std::nullopt_t, typename MergeHeap = std::nullopt_t>
    void SearchIndex(cons...
```

[↑ Back to docs](bmp_handler_cppm_docs.md)


## B

### `BASIS`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](bmp_handler_cppm_docs.md)

### `BMPAlg`

```

using AbstractBMP = std::variant<std::unique_ptr<BMPAlg<f32, i32, BMPCompressType::kCompressed>>,
                                 std::unique_ptr<BM...
```

[↑ Back to docs](bmp_handler_cppm_docs.md)

### `BMPCompressType`

```

using AbstractBMP = std::variant<std::unique_ptr<BMPAlg<f32, i32, BMPCompressType::kCompressed>>,
                                 std::unique_ptr<BM...
```

[↑ Back to docs](bmp_handler_cppm_docs.md)

### `BMPHandler`

```

export class BMPHandler {
public:
```

[↑ Back to docs](bmp_handler_cppm_docs.md)

### `BMPHandlerPtr`

```

export using BMPHandlerPtr = BMPHandler *;

```

[↑ Back to docs](bmp_handler_cppm_docs.md)

### `BMPIndexInMem`

```

export struct BMPIndexInMem final : public BaseMemIndex {
public:
```

[↑ Back to docs](bmp_handler_cppm_docs.md)

### `BMPOptimizeOptions`

```
    void LoadFromPtr(const char *ptr, size_t file_size);
    void Optimize(const BMPOptimizeOptions &options);

```

[↑ Back to docs](bmp_handler_cppm_docs.md)

### `BMPOwnMem`

```

                                 std::unique_ptr<BMPAlg<f32, i32, BMPCompressType::kCompressed, BMPOwnMem::kFalse>>,
                                ...
```

[↑ Back to docs](bmp_handler_cppm_docs.md)

### `BaseMemIndex`

```

export struct BMPIndexInMem final : public BaseMemIndex {
public:
```

[↑ Back to docs](bmp_handler_cppm_docs.md)

### `BlockOffset`

```

    size_t AddDocs(SegmentOffset block_offset, const ColumnVector &col, BlockOffset offset, BlockOffset row_count);

```

[↑ Back to docs](bmp_handler_cppm_docs.md)

### `BmpSearchOptions`

```
                     i32 topn,
                     const BmpSearchOptions &options,
                     const Filter &filter,
```

[↑ Back to docs](bmp_handler_cppm_docs.md)

### `BufferHandle`

```
    mutable bool own_memory_ = true;
    mutable BufferHandle chunk_handle_{};
};
```

[↑ Back to docs](bmp_handler_cppm_docs.md)

### `BufferManager`

```
struct ChunkIndexMetaInfo;
class BufferManager;
class BufferObj;
```

[↑ Back to docs](bmp_handler_cppm_docs.md)

### `BufferObj`

```
class BufferManager;
class BufferObj;
class LocalFileHandle;
```

[↑ Back to docs](bmp_handler_cppm_docs.md)

### `base_memindex`

```
import :buffer_handle;
import :base_memindex;
import :memindex_tracer;
```

[↑ Back to docs](bmp_handler_cppm_docs.md)

### `begin_row_id`

```
    BMPIndexInMem() : bmp_handler_(nullptr) {}
    BMPIndexInMem(RowID begin_row_id, const IndexBase *index_base, const ColumnDef *column_def)
       ...
```

[↑ Back to docs](bmp_handler_cppm_docs.md)

### `begin_row_id_`

```
    BMPIndexInMem(RowID begin_row_id, const IndexBase *index_base, const ColumnDef *column_def)
        : begin_row_id_(begin_row_id), bmp_handler_(BM...
```

[↑ Back to docs](bmp_handler_cppm_docs.md)

### `block_offset`

```

    size_t AddDocs(SegmentOffset block_offset, const ColumnVector &col, BlockOffset offset, BlockOffset row_count);

```

[↑ Back to docs](bmp_handler_cppm_docs.md)

### `bmp_`

```

export module infinity_core:bmp_handler;

```

[↑ Back to docs](bmp_handler_cppm_docs.md)

### `bmp_alg`

```

import :bmp_alg;
import :bmp_util;
```

[↑ Back to docs](bmp_handler_cppm_docs.md)

### `bmp_handler`

```

export module infinity_core:bmp_handler;

```

[↑ Back to docs](bmp_handler_cppm_docs.md)

### `bmp_handler_`

```
public:
    BMPIndexInMem() : bmp_handler_(nullptr) {}
    BMPIndexInMem(RowID begin_row_id, const IndexBase *index_base, const ColumnDef *column_def)
```

[↑ Back to docs](bmp_handler_cppm_docs.md)

### `bmp_util`

```
import :bmp_alg;
import :bmp_util;
import :index_base;
```

[↑ Back to docs](bmp_handler_cppm_docs.md)

### `bool`

```

    static AbstractBMP InitAbstractIndex(const IndexBase *index_base, const ColumnDef *column_def, bool own_mem = true);

```

[↑ Back to docs](bmp_handler_cppm_docs.md)

### `buffer_handle`

```
import :index_bmp;
import :buffer_handle;
import :base_memindex;
```

[↑ Back to docs](bmp_handler_cppm_docs.md)

### `buffer_obj`

```

    void Dump(BufferObj *buffer_obj, size_t *dump_size = nullptr);

```

[↑ Back to docs](bmp_handler_cppm_docs.md)


## C

### `CONDITIONS`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](bmp_handler_cppm_docs.md)

### `ChunkIndexMetaInfo`

```

struct ChunkIndexMetaInfo;
class BufferManager;
```

[↑ Back to docs](bmp_handler_cppm_docs.md)

### `ColumnDef`

```

    static AbstractBMP InitAbstractIndex(const IndexBase *index_base, const ColumnDef *column_def, bool own_mem = true);

```

[↑ Back to docs](bmp_handler_cppm_docs.md)

### `ColumnVector`

```

    size_t AddDocs(SegmentOffset block_offset, const ColumnVector &col, BlockOffset offset, BlockOffset row_count);

```

[↑ Back to docs](bmp_handler_cppm_docs.md)

### `Copyright`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](bmp_handler_cppm_docs.md)

### `char`

```
    void LoadFromPtr(LocalFileHandle &file_handle, size_t file_size);
    void LoadFromPtr(const char *ptr, size_t file_size);
    void Optimize(const...
```

[↑ Back to docs](bmp_handler_cppm_docs.md)

### `chunk_handle_`

```
    mutable bool own_memory_ = true;
    mutable BufferHandle chunk_handle_{};
};
```

[↑ Back to docs](bmp_handler_cppm_docs.md)

### `class`

```
struct ChunkIndexMetaInfo;
class BufferManager;
class BufferObj;
```

[↑ Back to docs](bmp_handler_cppm_docs.md)

### `col`

```
import :infinity_exception;
import :column_vector;

```

[↑ Back to docs](bmp_handler_cppm_docs.md)

### `column_def`

```
import data_type;
import column_def;
import internal_types;
```

[↑ Back to docs](bmp_handler_cppm_docs.md)

### `column_vector`

```
import :infinity_exception;
import :column_vector;

```

[↑ Back to docs](bmp_handler_cppm_docs.md)

### `compliance`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](bmp_handler_cppm_docs.md)

### `const`

```

    static AbstractBMP InitAbstractIndex(const IndexBase *index_base, const ColumnDef *column_def, bool own_mem = true);

```

[↑ Back to docs](bmp_handler_cppm_docs.md)

### `constexpr`

```
                using T = std::decay_t<decltype(index)>;
                if constexpr (std::is_same_v<T, std::nullptr_t>) {
                    Unreco...
```

[↑ Back to docs](bmp_handler_cppm_docs.md)

### `copy`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](bmp_handler_cppm_docs.md)


## D

### `DataT`

```
                    using IndexT = std::decay_t<decltype(*index)>;
                    if constexpr (std::is_same_v<typename IndexT::DataT, typename D...
```

[↑ Back to docs](bmp_handler_cppm_docs.md)

### `DistFunc`

```

    template <typename ResultType, typename DistFunc, typename Filter = std::nullopt_t, typename MergeHeap = std::nullopt_t>
    void SearchIndex(con...
```

[↑ Back to docs](bmp_handler_cppm_docs.md)

### `DocNum`

```
    size_t MemUsage() const;
    size_t DocNum() const;
    size_t GetSizeInBytes() const;
```

[↑ Back to docs](bmp_handler_cppm_docs.md)

### `Dump`

```

    void Dump(BufferObj *buffer_obj, size_t *dump_size = nullptr);

```

[↑ Back to docs](bmp_handler_cppm_docs.md)

### `data_type`

```

import data_type;
import column_def;
```

[↑ Back to docs](bmp_handler_cppm_docs.md)

### `decay_t`

```
            [&](auto &&index) {
                using T = std::decay_t<decltype(index)>;
                if constexpr (std::is_same_v<T, std::nullptr_...
```

[↑ Back to docs](bmp_handler_cppm_docs.md)

### `decltype`

```
            [&](auto &&index) {
                using T = std::decay_t<decltype(index)>;
                if constexpr (std::is_same_v<T, std::nullptr_...
```

[↑ Back to docs](bmp_handler_cppm_docs.md)

### `delete`

```
    ~BMPIndexInMem();
    BMPIndexInMem(const BMPIndexInMem &) = delete;
    BMPIndexInMem &operator=(const BMPIndexInMem &) = delete;
```

[↑ Back to docs](bmp_handler_cppm_docs.md)

### `distributed`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](bmp_handler_cppm_docs.md)

### `doc_ids`

```
                                  std::is_same_v<typename IndexT::IdxT, typename DistFunc::IndexT>) {
                        auto [doc_ids, scores] =...
```

[↑ Back to docs](bmp_handler_cppm_docs.md)

### `dump_size`

```

    void Dump(BufferObj *buffer_obj, size_t *dump_size = nullptr);

```

[↑ Back to docs](bmp_handler_cppm_docs.md)


## E

### `either`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](bmp_handler_cppm_docs.md)

### `else`

```
                    UnrecoverableError("Invalid index type.");
                } else {
                    using IndexT = std::decay_t<decltype(*inde...
```

[↑ Back to docs](bmp_handler_cppm_docs.md)

### `except`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](bmp_handler_cppm_docs.md)

### `export`

```

export module infinity_core:bmp_handler;

```

[↑ Back to docs](bmp_handler_cppm_docs.md)

### `express`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](bmp_handler_cppm_docs.md)


## F

### `Filter`

```

    template <typename ResultType, typename DistFunc, typename Filter = std::nullopt_t, typename MergeHeap = std::nullopt_t>
    void SearchIndex(con...
```

[↑ Back to docs](bmp_handler_cppm_docs.md)

### `f32`

```

using AbstractBMP = std::variant<std::unique_ptr<BMPAlg<f32, i32, BMPCompressType::kCompressed>>,
                                 std::unique_ptr<BM...
```

[↑ Back to docs](bmp_handler_cppm_docs.md)

### `f64`

```
                                 std::unique_ptr<BMPAlg<f32, i8, BMPCompressType::kRaw>>,
                                 std::unique_ptr<BMPAlg<f64,...
```

[↑ Back to docs](bmp_handler_cppm_docs.md)

### `file`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](bmp_handler_cppm_docs.md)

### `file_handle`

```

    void Save(LocalFileHandle &file_handle) const;
    void SaveToPtr(LocalFileHandle &file_handle) const;
```

[↑ Back to docs](bmp_handler_cppm_docs.md)

### `file_size`

```
    void Load(LocalFileHandle &file_handle);
    void LoadFromPtr(LocalFileHandle &file_handle, size_t file_size);
    void LoadFromPtr(const char *pt...
```

[↑ Back to docs](bmp_handler_cppm_docs.md)

### `filter`

```
                     const BmpSearchOptions &options,
                     const Filter &filter,
                     size_t query_id,
```

[↑ Back to docs](bmp_handler_cppm_docs.md)

### `final`

```

export struct BMPIndexInMem final : public BaseMemIndex {
public:
```

[↑ Back to docs](bmp_handler_cppm_docs.md)

### `for`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](bmp_handler_cppm_docs.md)


## G

### `GetBeginRowID`

```
    MemIndexTracerInfo GetInfo() const override;
    RowID GetBeginRowID() const override { return begin_row_id_; }
    const BMPHandlerPtr &get() con...
```

[↑ Back to docs](bmp_handler_cppm_docs.md)

### `GetChunkIndexMetaInfo`

```

    const ChunkIndexMetaInfo GetChunkIndexMetaInfo() const override;

```

[↑ Back to docs](bmp_handler_cppm_docs.md)

### `GetInfo`

```
    size_t GetSizeInBytes() const;
    MemIndexTracerInfo GetInfo() const override;
    RowID GetBeginRowID() const override { return begin_row_id_; }
```

[↑ Back to docs](bmp_handler_cppm_docs.md)

### `GetRowCount`

```

    size_t GetRowCount() const;
    size_t GetSizeInBytes() const;
```

[↑ Back to docs](bmp_handler_cppm_docs.md)

### `GetSizeInBytes`

```
    size_t DocNum() const;
    size_t GetSizeInBytes() const;

```

[↑ Back to docs](bmp_handler_cppm_docs.md)

### `get`

```
    RowID GetBeginRowID() const override { return begin_row_id_; }
    const BMPHandlerPtr &get() const { return bmp_handler_; }
    BMPHandlerPtr &ge...
```

[↑ Back to docs](bmp_handler_cppm_docs.md)

### `get_ref`

```
    const BMPHandlerPtr &get() const { return bmp_handler_; }
    BMPHandlerPtr &get_ref() { return bmp_handler_; }

```

[↑ Back to docs](bmp_handler_cppm_docs.md)

### `governing`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](bmp_handler_cppm_docs.md)


## H

### `https`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](bmp_handler_cppm_docs.md)


## I

### `IdxT`

```
                    if constexpr (std::is_same_v<typename IndexT::DataT, typename DistFunc::DataT> &&
                                  std::is_same_v...
```

[↑ Back to docs](bmp_handler_cppm_docs.md)

### `Inc`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](bmp_handler_cppm_docs.md)

### `IndexBase`

```

    static AbstractBMP InitAbstractIndex(const IndexBase *index_base, const ColumnDef *column_def, bool own_mem = true);

```

[↑ Back to docs](bmp_handler_cppm_docs.md)

### `IndexT`

```
                } else {
                    using IndexT = std::decay_t<decltype(*index)>;
                    if constexpr (std::is_same_v<typename ...
```

[↑ Back to docs](bmp_handler_cppm_docs.md)

### `InfiniFlow`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](bmp_handler_cppm_docs.md)

### `InitAbstractIndex`

```

    static AbstractBMP InitAbstractIndex(const IndexBase *index_base, const ColumnDef *column_def, bool own_mem = true);

```

[↑ Back to docs](bmp_handler_cppm_docs.md)

### `Invalid`

```
                if constexpr (std::is_same_v<T, std::nullptr_t>) {
                    UnrecoverableError("Invalid index type.");
                } el...
```

[↑ Back to docs](bmp_handler_cppm_docs.md)

### `i16`

```
                                 std::unique_ptr<BMPAlg<f32, i32, BMPCompressType::kRaw>>,
                                 std::unique_ptr<BMPAlg<f32...
```

[↑ Back to docs](bmp_handler_cppm_docs.md)

### `i32`

```

using AbstractBMP = std::variant<std::unique_ptr<BMPAlg<f32, i32, BMPCompressType::kCompressed>>,
                                 std::unique_ptr<BM...
```

[↑ Back to docs](bmp_handler_cppm_docs.md)

### `implied`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](bmp_handler_cppm_docs.md)

### `import`

```

import :bmp_alg;
import :bmp_util;
```

[↑ Back to docs](bmp_handler_cppm_docs.md)

### `index`

```
import :bmp_util;
import :index_base;
import :index_bmp;
```

[↑ Back to docs](bmp_handler_cppm_docs.md)

### `index_base`

```
import :bmp_util;
import :index_base;
import :index_bmp;
```

[↑ Back to docs](bmp_handler_cppm_docs.md)

### `index_bmp`

```
import :index_base;
import :index_bmp;
import :buffer_handle;
```

[↑ Back to docs](bmp_handler_cppm_docs.md)

### `infinity`

```

export module infinity_core:bmp_handler;

```

[↑ Back to docs](bmp_handler_cppm_docs.md)

### `infinity_core`

```

export module infinity_core:bmp_handler;

```

[↑ Back to docs](bmp_handler_cppm_docs.md)

### `infinity_exception`

```
import :sparse_util;
import :infinity_exception;
import :column_vector;
```

[↑ Back to docs](bmp_handler_cppm_docs.md)

### `internal_types`

```
import column_def;
import internal_types;
import sparse_info;
```

[↑ Back to docs](bmp_handler_cppm_docs.md)

### `is_same_v`

```
                using T = std::decay_t<decltype(index)>;
                if constexpr (std::is_same_v<T, std::nullptr_t>) {
                    Unreco...
```

[↑ Back to docs](bmp_handler_cppm_docs.md)


## K

### `KIND`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](bmp_handler_cppm_docs.md)


## L

### `LICENSE`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](bmp_handler_cppm_docs.md)

### `License`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](bmp_handler_cppm_docs.md)

### `Licensed`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](bmp_handler_cppm_docs.md)

### `Load`

```
    void SaveToPtr(LocalFileHandle &file_handle) const;
    void Load(LocalFileHandle &file_handle);
    void LoadFromPtr(LocalFileHandle &file_handle...
```

[↑ Back to docs](bmp_handler_cppm_docs.md)

### `LoadFromPtr`

```
    void Load(LocalFileHandle &file_handle);
    void LoadFromPtr(LocalFileHandle &file_handle, size_t file_size);
    void LoadFromPtr(const char *pt...
```

[↑ Back to docs](bmp_handler_cppm_docs.md)

### `LocalFileHandle`

```
class BufferObj;
class LocalFileHandle;

```

[↑ Back to docs](bmp_handler_cppm_docs.md)

### `language`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](bmp_handler_cppm_docs.md)

### `law`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](bmp_handler_cppm_docs.md)

### `licenses`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](bmp_handler_cppm_docs.md)

### `limitations`

```
// See the License for the specific language governing permissions and
// limitations under the License.

```

[↑ Back to docs](bmp_handler_cppm_docs.md)


## M

### `Make`

```

    static std::unique_ptr<BMPHandler> Make(const IndexBase *index_base, const ColumnDef *column_def, bool own_mem = true);

```

[↑ Back to docs](bmp_handler_cppm_docs.md)

### `MemIndexTracerInfo`

```
    size_t GetSizeInBytes() const;
    MemIndexTracerInfo GetInfo() const override;
    RowID GetBeginRowID() const override { return begin_row_id_; }
```

[↑ Back to docs](bmp_handler_cppm_docs.md)

### `MemUsage`

```

    size_t MemUsage() const;
    size_t DocNum() const;
```

[↑ Back to docs](bmp_handler_cppm_docs.md)

### `MergeHeap`

```

    template <typename ResultType, typename DistFunc, typename Filter = std::nullopt_t, typename MergeHeap = std::nullopt_t>
    void SearchIndex(con...
```

[↑ Back to docs](bmp_handler_cppm_docs.md)

### `may`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](bmp_handler_cppm_docs.md)

### `memindex_tracer`

```
import :base_memindex;
import :memindex_tracer;
import :sparse_util;
```

[↑ Back to docs](bmp_handler_cppm_docs.md)

### `merge_heap`

```
                     SegmentID segment_id,
                     MergeHeap *merge_heap) const {
        std::visit(
```

[↑ Back to docs](bmp_handler_cppm_docs.md)

### `module`

```

export module infinity_core:bmp_handler;

```

[↑ Back to docs](bmp_handler_cppm_docs.md)

### `mutable`

```
    BMPHandlerPtr bmp_handler_ = nullptr;
    mutable bool own_memory_ = true;
    mutable BufferHandle chunk_handle_{};
```

[↑ Back to docs](bmp_handler_cppm_docs.md)


## N

### `namespace`

```

namespace infinity {

```

[↑ Back to docs](bmp_handler_cppm_docs.md)

### `not`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](bmp_handler_cppm_docs.md)

### `nullopt_t`

```

    template <typename ResultType, typename DistFunc, typename Filter = std::nullopt_t, typename MergeHeap = std::nullopt_t>
    void SearchIndex(con...
```

[↑ Back to docs](bmp_handler_cppm_docs.md)

### `nullptr`

```

                                 std::nullptr_t>;

```

[↑ Back to docs](bmp_handler_cppm_docs.md)

### `nullptr_t`

```

                                 std::nullptr_t>;

```

[↑ Back to docs](bmp_handler_cppm_docs.md)


## O

### `Optimize`

```
    void LoadFromPtr(const char *ptr, size_t file_size);
    void Optimize(const BMPOptimizeOptions &options);

```

[↑ Back to docs](bmp_handler_cppm_docs.md)

### `obtain`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](bmp_handler_cppm_docs.md)

### `offset`

```

    size_t AddDocs(SegmentOffset block_offset, const ColumnVector &col, BlockOffset offset, BlockOffset row_count);

```

[↑ Back to docs](bmp_handler_cppm_docs.md)

### `operator`

```
    BMPIndexInMem(const BMPIndexInMem &) = delete;
    BMPIndexInMem &operator=(const BMPIndexInMem &) = delete;

```

[↑ Back to docs](bmp_handler_cppm_docs.md)

### `options`

```
                     i32 topn,
                     const BmpSearchOptions &options,
                     const Filter &filter,
```

[↑ Back to docs](bmp_handler_cppm_docs.md)

### `org`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](bmp_handler_cppm_docs.md)

### `override`

```

    const ChunkIndexMetaInfo GetChunkIndexMetaInfo() const override;

```

[↑ Back to docs](bmp_handler_cppm_docs.md)

### `own_mem`

```

    static AbstractBMP InitAbstractIndex(const IndexBase *index_base, const ColumnDef *column_def, bool own_mem = true);

```

[↑ Back to docs](bmp_handler_cppm_docs.md)

### `own_memory_`

```
    BMPHandlerPtr bmp_handler_ = nullptr;
    mutable bool own_memory_ = true;
    mutable BufferHandle chunk_handle_{};
```

[↑ Back to docs](bmp_handler_cppm_docs.md)


## P

### `permissions`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](bmp_handler_cppm_docs.md)

### `private`

```

private:
    AbstractBMP bmp_ = nullptr;
```

[↑ Back to docs](bmp_handler_cppm_docs.md)

### `ptr`

```

using AbstractBMP = std::variant<std::unique_ptr<BMPAlg<f32, i32, BMPCompressType::kCompressed>>,
                                 std::unique_ptr<BM...
```

[↑ Back to docs](bmp_handler_cppm_docs.md)

### `public`

```
export class BMPHandler {
public:
    BMPHandler() : bmp_(nullptr) {}
```

[↑ Back to docs](bmp_handler_cppm_docs.md)


## Q

### `query`

```
    template <typename ResultType, typename DistFunc, typename Filter = std::nullopt_t, typename MergeHeap = std::nullopt_t>
    void SearchIndex(cons...
```

[↑ Back to docs](bmp_handler_cppm_docs.md)

### `query_id`

```
                     const Filter &filter,
                     size_t query_id,
                     SegmentID segment_id,
```

[↑ Back to docs](bmp_handler_cppm_docs.md)


## R

### `ResultType`

```

    template <typename ResultType, typename DistFunc, typename Filter = std::nullopt_t, typename MergeHeap = std::nullopt_t>
    void SearchIndex(con...
```

[↑ Back to docs](bmp_handler_cppm_docs.md)

### `RowID`

```
                        for (size_t i = 0; i < res_n; ++i) {
                            RowID row_id(segment_id, doc_ids[i]);
                       ...
```

[↑ Back to docs](bmp_handler_cppm_docs.md)

### `release`

```
    BMPIndexInMem(RowID begin_row_id, const IndexBase *index_base, const ColumnDef *column_def)
        : begin_row_id_(begin_row_id), bmp_handler_(BM...
```

[↑ Back to docs](bmp_handler_cppm_docs.md)

### `required`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](bmp_handler_cppm_docs.md)

### `res_n`

```
                        auto [doc_ids, scores] = index->SearchKnn(query, topn, options, filter);
                        size_t res_n = doc_ids.size()...
```

[↑ Back to docs](bmp_handler_cppm_docs.md)

### `reserved`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](bmp_handler_cppm_docs.md)

### `return`

```
    MemIndexTracerInfo GetInfo() const override;
    RowID GetBeginRowID() const override { return begin_row_id_; }
    const BMPHandlerPtr &get() con...
```

[↑ Back to docs](bmp_handler_cppm_docs.md)

### `rights`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](bmp_handler_cppm_docs.md)

### `row_count`

```

    size_t AddDocs(SegmentOffset block_offset, const ColumnVector &col, BlockOffset offset, BlockOffset row_count);

```

[↑ Back to docs](bmp_handler_cppm_docs.md)

### `row_id`

```
                        for (size_t i = 0; i < res_n; ++i) {
                            RowID row_id(segment_id, doc_ids[i]);
                       ...
```

[↑ Back to docs](bmp_handler_cppm_docs.md)


## S

### `Save`

```

    void Save(LocalFileHandle &file_handle) const;
    void SaveToPtr(LocalFileHandle &file_handle) const;
```

[↑ Back to docs](bmp_handler_cppm_docs.md)

### `SaveToPtr`

```
    void Save(LocalFileHandle &file_handle) const;
    void SaveToPtr(LocalFileHandle &file_handle) const;
    void Load(LocalFileHandle &file_handle)...
```

[↑ Back to docs](bmp_handler_cppm_docs.md)

### `Search`

```
    template <typename ResultType, typename DistFunc, typename Filter = std::nullopt_t, typename MergeHeap = std::nullopt_t>
    void SearchIndex(cons...
```

[↑ Back to docs](bmp_handler_cppm_docs.md)

### `SearchIndex`

```
    template <typename ResultType, typename DistFunc, typename Filter = std::nullopt_t, typename MergeHeap = std::nullopt_t>
    void SearchIndex(cons...
```

[↑ Back to docs](bmp_handler_cppm_docs.md)

### `SearchKnn`

```
                                  std::is_same_v<typename IndexT::IdxT, typename DistFunc::IndexT>) {
                        auto [doc_ids, scores] =...
```

[↑ Back to docs](bmp_handler_cppm_docs.md)

### `See`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](bmp_handler_cppm_docs.md)

### `SegmentID`

```
                     size_t query_id,
                     SegmentID segment_id,
                     MergeHeap *merge_heap) const {
```

[↑ Back to docs](bmp_handler_cppm_docs.md)

### `SegmentOffset`

```

    size_t AddDocs(SegmentOffset block_offset, const ColumnVector &col, BlockOffset offset, BlockOffset row_count);

```

[↑ Back to docs](bmp_handler_cppm_docs.md)

### `scores`

```
                                  std::is_same_v<typename IndexT::IdxT, typename DistFunc::IndexT>) {
                        auto [doc_ids, scores] =...
```

[↑ Back to docs](bmp_handler_cppm_docs.md)

### `segment_id`

```
                     size_t query_id,
                     SegmentID segment_id,
                     MergeHeap *merge_heap) const {
```

[↑ Back to docs](bmp_handler_cppm_docs.md)

### `size`

```

    size_t AddDocs(SegmentOffset block_offset, const ColumnVector &col, BlockOffset offset, BlockOffset row_count);

```

[↑ Back to docs](bmp_handler_cppm_docs.md)

### `size_t`

```

    size_t AddDocs(SegmentOffset block_offset, const ColumnVector &col, BlockOffset offset, BlockOffset row_count);

```

[↑ Back to docs](bmp_handler_cppm_docs.md)

### `software`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](bmp_handler_cppm_docs.md)

### `sparse_info`

```
import internal_types;
import sparse_info;
import internal_types;
```

[↑ Back to docs](bmp_handler_cppm_docs.md)

### `sparse_util`

```
import :memindex_tracer;
import :sparse_util;
import :infinity_exception;
```

[↑ Back to docs](bmp_handler_cppm_docs.md)

### `specific`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](bmp_handler_cppm_docs.md)

### `static`

```

    static AbstractBMP InitAbstractIndex(const IndexBase *index_base, const ColumnDef *column_def, bool own_mem = true);

```

[↑ Back to docs](bmp_handler_cppm_docs.md)

### `std`

```

using AbstractBMP = std::variant<std::unique_ptr<BMPAlg<f32, i32, BMPCompressType::kCompressed>>,
                                 std::unique_ptr<BM...
```

[↑ Back to docs](bmp_handler_cppm_docs.md)

### `struct`

```

struct ChunkIndexMetaInfo;
class BufferManager;
```

[↑ Back to docs](bmp_handler_cppm_docs.md)


## T

### `template`

```

    template <typename ResultType, typename DistFunc, typename Filter = std::nullopt_t, typename MergeHeap = std::nullopt_t>
    void SearchIndex(con...
```

[↑ Back to docs](bmp_handler_cppm_docs.md)

### `the`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](bmp_handler_cppm_docs.md)

### `this`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](bmp_handler_cppm_docs.md)

### `topn`

```
    void SearchIndex(const auto &query,
                     i32 topn,
                     const BmpSearchOptions &options,
```

[↑ Back to docs](bmp_handler_cppm_docs.md)

### `true`

```

    static AbstractBMP InitAbstractIndex(const IndexBase *index_base, const ColumnDef *column_def, bool own_mem = true);

```

[↑ Back to docs](bmp_handler_cppm_docs.md)

### `type`

```

import data_type;
import column_def;
```

[↑ Back to docs](bmp_handler_cppm_docs.md)

### `typename`

```

    template <typename ResultType, typename DistFunc, typename Filter = std::nullopt_t, typename MergeHeap = std::nullopt_t>
    void SearchIndex(con...
```

[↑ Back to docs](bmp_handler_cppm_docs.md)


## U

### `Unless`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](bmp_handler_cppm_docs.md)

### `UnrecoverableError`

```
                if constexpr (std::is_same_v<T, std::nullptr_t>) {
                    UnrecoverableError("Invalid index type.");
                } el...
```

[↑ Back to docs](bmp_handler_cppm_docs.md)

### `under`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](bmp_handler_cppm_docs.md)

### `unique_ptr`

```

using AbstractBMP = std::variant<std::unique_ptr<BMPAlg<f32, i32, BMPCompressType::kCompressed>>,
                                 std::unique_ptr<BM...
```

[↑ Back to docs](bmp_handler_cppm_docs.md)

### `use`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](bmp_handler_cppm_docs.md)

### `using`

```

using AbstractBMP = std::variant<std::unique_ptr<BMPAlg<f32, i32, BMPCompressType::kCompressed>>,
                                 std::unique_ptr<BM...
```

[↑ Back to docs](bmp_handler_cppm_docs.md)


## V

### `Version`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](bmp_handler_cppm_docs.md)

### `variant`

```

using AbstractBMP = std::variant<std::unique_ptr<BMPAlg<f32, i32, BMPCompressType::kCompressed>>,
                                 std::unique_ptr<BM...
```

[↑ Back to docs](bmp_handler_cppm_docs.md)

### `visit`

```
                     MergeHeap *merge_heap) const {
        std::visit(
            [&](auto &&index) {
```

[↑ Back to docs](bmp_handler_cppm_docs.md)

### `void`

```
    template <typename ResultType, typename DistFunc, typename Filter = std::nullopt_t, typename MergeHeap = std::nullopt_t>
    void SearchIndex(cons...
```

[↑ Back to docs](bmp_handler_cppm_docs.md)


## W

### `WARRANTIES`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](bmp_handler_cppm_docs.md)

### `WITHOUT`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](bmp_handler_cppm_docs.md)

### `with`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](bmp_handler_cppm_docs.md)

### `writing`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](bmp_handler_cppm_docs.md)

### `www`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](bmp_handler_cppm_docs.md)


## Y

### `You`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](bmp_handler_cppm_docs.md)

### `you`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](bmp_handler_cppm_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
