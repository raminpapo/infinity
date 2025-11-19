# Keywords Index: ivf_index_data.cppm

**Source:** `src/storage/knn_index/knn_ivf/ivf_index_data.cppm`
**Total Keywords:** 117

---


## A

### `ANY`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](ivf_index_data_cppm_docs.md)

### `All`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](ivf_index_data_cppm_docs.md)

### `Apache`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](ivf_index_data_cppm_docs.md)

### `agreed`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](ivf_index_data_cppm_docs.md)

### `and`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](ivf_index_data_cppm_docs.md)

### `apache`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](ivf_index_data_cppm_docs.md)

### `applicable`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](ivf_index_data_cppm_docs.md)


## B

### `BASIS`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](ivf_index_data_cppm_docs.md)

### `BufferManager`

```
class IndexBase;
class BufferManager;
class SegmentMeta;
```

[↑ Back to docs](ivf_index_data_cppm_docs.md)

### `BuildIVFIndex`

```

    void BuildIVFIndex(SegmentMeta &segment_meta, u32 row_count, std::shared_ptr<ColumnDef> column_def);

```

[↑ Back to docs](ivf_index_data_cppm_docs.md)

### `BuildIVFIndexT`

```
    template <LogicalType column_t, EmbeddingDataType embedding_t>
    void BuildIVFIndexT(RowID base_rowid, u32 row_count, IVFDataAccessorBase *data_...
```

[↑ Back to docs](ivf_index_data_cppm_docs.md)

### `base_rowid`

```

    void BuildIVFIndex(RowID base_rowid, u32 row_count, IVFDataAccessorBase *data_accessor, const std::shared_ptr<ColumnDef> &column_def);

```

[↑ Back to docs](ivf_index_data_cppm_docs.md)


## C

### `CONDITIONS`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](ivf_index_data_cppm_docs.md)

### `ColumnDef`

```

    void BuildIVFIndex(SegmentMeta &segment_meta, u32 row_count, std::shared_ptr<ColumnDef> column_def);

```

[↑ Back to docs](ivf_index_data_cppm_docs.md)

### `Copyright`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](ivf_index_data_cppm_docs.md)

### `char`

```
public:
    virtual const char *GetEmbedding(size_t offset) = 0;

```

[↑ Back to docs](ivf_index_data_cppm_docs.md)

### `class`

```

class IndexBase;
class BufferManager;
```

[↑ Back to docs](ivf_index_data_cppm_docs.md)

### `column_def`

```

import column_def;
import embedding_info;
```

[↑ Back to docs](ivf_index_data_cppm_docs.md)

### `column_t`

```
private:
    template <LogicalType column_t, EmbeddingDataType embedding_t>
    void BuildIVFIndexT(RowID base_rowid, u32 row_count, IVFDataAccessorBa...
```

[↑ Back to docs](ivf_index_data_cppm_docs.md)

### `compliance`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](ivf_index_data_cppm_docs.md)

### `const`

```
public:
    virtual const char *GetEmbedding(size_t offset) = 0;

```

[↑ Back to docs](ivf_index_data_cppm_docs.md)

### `copy`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](ivf_index_data_cppm_docs.md)


## D

### `data_accessor`

```

    void BuildIVFIndex(RowID base_rowid, u32 row_count, IVFDataAccessorBase *data_accessor, const std::shared_ptr<ColumnDef> &column_def);

```

[↑ Back to docs](ivf_index_data_cppm_docs.md)

### `distributed`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](ivf_index_data_cppm_docs.md)


## E

### `EmbeddingDataType`

```
private:
    template <LogicalType column_t, EmbeddingDataType embedding_t>
    void BuildIVFIndexT(RowID base_rowid, u32 row_count, IVFDataAccessorBa...
```

[↑ Back to docs](ivf_index_data_cppm_docs.md)

### `either`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](ivf_index_data_cppm_docs.md)

### `embedding_info`

```
import column_def;
import embedding_info;
import internal_types;
```

[↑ Back to docs](ivf_index_data_cppm_docs.md)

### `embedding_t`

```
private:
    template <LogicalType column_t, EmbeddingDataType embedding_t>
    void BuildIVFIndexT(RowID base_rowid, u32 row_count, IVFDataAccessorBa...
```

[↑ Back to docs](ivf_index_data_cppm_docs.md)

### `except`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](ivf_index_data_cppm_docs.md)

### `export`

```

export module infinity_core:ivf_index_data;

```

[↑ Back to docs](ivf_index_data_cppm_docs.md)

### `express`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](ivf_index_data_cppm_docs.md)


## F

### `file`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](ivf_index_data_cppm_docs.md)

### `file_handle`

```
import :ivf_index_storage;
import :local_file_handle;
import :infinity_exception;
```

[↑ Back to docs](ivf_index_data_cppm_docs.md)

### `for`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](ivf_index_data_cppm_docs.md)


## G

### `GetEmbedding`

```
public:
    virtual const char *GetEmbedding(size_t offset) = 0;

```

[↑ Back to docs](ivf_index_data_cppm_docs.md)

### `GetIVFIndexStoragePtr`

```

    IVF_Index_Storage *GetIVFIndexStoragePtr() { return this; }

```

[↑ Back to docs](ivf_index_data_cppm_docs.md)

### `GetMemData`

```
public:
    using IVF_Index_Storage::GetMemData;

```

[↑ Back to docs](ivf_index_data_cppm_docs.md)

### `GetMultiVector`

```

    virtual std::pair<std::span<const char>, size_t> GetMultiVector(size_t offset) = 0;
};
```

[↑ Back to docs](ivf_index_data_cppm_docs.md)

### `GetNewIVFIndexInChunk`

```

    static IVFIndexInChunk *GetNewIVFIndexInChunk(const IndexBase *ivf_index, const ColumnDef *column_def);

```

[↑ Back to docs](ivf_index_data_cppm_docs.md)

### `governing`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](ivf_index_data_cppm_docs.md)


## H

### `https`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](ivf_index_data_cppm_docs.md)


## I

### `IVFDataAccessorBase`

```

export class IVFDataAccessorBase {
public:
```

[↑ Back to docs](ivf_index_data_cppm_docs.md)

### `IVFIndexInChunk`

```

export class IVFIndexInChunk : protected IVF_Index_Storage {
    using IVF_Index_Storage::IVF_Index_Storage;
```

[↑ Back to docs](ivf_index_data_cppm_docs.md)

### `IVF_Index_Storage`

```

export class IVFIndexInChunk : protected IVF_Index_Storage {
    using IVF_Index_Storage::IVF_Index_Storage;
```

[↑ Back to docs](ivf_index_data_cppm_docs.md)

### `Inc`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](ivf_index_data_cppm_docs.md)

### `IndexBase`

```

class IndexBase;
class BufferManager;
```

[↑ Back to docs](ivf_index_data_cppm_docs.md)

### `InfiniFlow`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](ivf_index_data_cppm_docs.md)

### `implied`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](ivf_index_data_cppm_docs.md)

### `import`

```

import :index_ivf;
import :ivf_index_storage;
```

[↑ Back to docs](ivf_index_data_cppm_docs.md)

### `index_ivf`

```

import :index_ivf;
import :ivf_index_storage;
```

[↑ Back to docs](ivf_index_data_cppm_docs.md)

### `infinity`

```

export module infinity_core:ivf_index_data;

```

[↑ Back to docs](ivf_index_data_cppm_docs.md)

### `infinity_core`

```

export module infinity_core:ivf_index_data;

```

[↑ Back to docs](ivf_index_data_cppm_docs.md)

### `infinity_exception`

```
import :local_file_handle;
import :infinity_exception;

```

[↑ Back to docs](ivf_index_data_cppm_docs.md)

### `internal_types`

```
import embedding_info;
import internal_types;
import logical_type;
```

[↑ Back to docs](ivf_index_data_cppm_docs.md)

### `ivf_index`

```

export module infinity_core:ivf_index_data;

```

[↑ Back to docs](ivf_index_data_cppm_docs.md)

### `ivf_index_data`

```

export module infinity_core:ivf_index_data;

```

[↑ Back to docs](ivf_index_data_cppm_docs.md)

### `ivf_index_storage`

```
import :index_ivf;
import :ivf_index_storage;
import :local_file_handle;
```

[↑ Back to docs](ivf_index_data_cppm_docs.md)


## K

### `KIND`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](ivf_index_data_cppm_docs.md)


## L

### `LICENSE`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](ivf_index_data_cppm_docs.md)

### `License`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](ivf_index_data_cppm_docs.md)

### `Licensed`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](ivf_index_data_cppm_docs.md)

### `LocalFileHandle`

```

    void SaveIndexInner(LocalFileHandle &file_handle) const;

```

[↑ Back to docs](ivf_index_data_cppm_docs.md)

### `LogicalType`

```
private:
    template <LogicalType column_t, EmbeddingDataType embedding_t>
    void BuildIVFIndexT(RowID base_rowid, u32 row_count, IVFDataAccessorBa...
```

[↑ Back to docs](ivf_index_data_cppm_docs.md)

### `language`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](ivf_index_data_cppm_docs.md)

### `law`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](ivf_index_data_cppm_docs.md)

### `licenses`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](ivf_index_data_cppm_docs.md)

### `limitations`

```
// See the License for the specific language governing permissions and
// limitations under the License.

```

[↑ Back to docs](ivf_index_data_cppm_docs.md)

### `local_file_handle`

```
import :ivf_index_storage;
import :local_file_handle;
import :infinity_exception;
```

[↑ Back to docs](ivf_index_data_cppm_docs.md)

### `logical_type`

```
import internal_types;
import logical_type;

```

[↑ Back to docs](ivf_index_data_cppm_docs.md)


## M

### `may`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](ivf_index_data_cppm_docs.md)

### `module`

```

export module infinity_core:ivf_index_data;

```

[↑ Back to docs](ivf_index_data_cppm_docs.md)


## N

### `namespace`

```

namespace infinity {

```

[↑ Back to docs](ivf_index_data_cppm_docs.md)

### `not`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](ivf_index_data_cppm_docs.md)


## O

### `obtain`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](ivf_index_data_cppm_docs.md)

### `offset`

```
public:
    virtual const char *GetEmbedding(size_t offset) = 0;

```

[↑ Back to docs](ivf_index_data_cppm_docs.md)

### `org`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](ivf_index_data_cppm_docs.md)


## P

### `pair`

```

    virtual std::pair<std::span<const char>, size_t> GetMultiVector(size_t offset) = 0;
};
```

[↑ Back to docs](ivf_index_data_cppm_docs.md)

### `permissions`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](ivf_index_data_cppm_docs.md)

### `private`

```

private:
    template <LogicalType column_t, EmbeddingDataType embedding_t>
```

[↑ Back to docs](ivf_index_data_cppm_docs.md)

### `protected`

```

export class IVFIndexInChunk : protected IVF_Index_Storage {
    using IVF_Index_Storage::IVF_Index_Storage;
```

[↑ Back to docs](ivf_index_data_cppm_docs.md)

### `public`

```
export class IVFDataAccessorBase {
public:
    virtual const char *GetEmbedding(size_t offset) = 0;
```

[↑ Back to docs](ivf_index_data_cppm_docs.md)


## R

### `ReadIndexInner`

```

    void ReadIndexInner(LocalFileHandle &file_handle);

```

[↑ Back to docs](ivf_index_data_cppm_docs.md)

### `RowID`

```

    void BuildIVFIndex(RowID base_rowid, u32 row_count, IVFDataAccessorBase *data_accessor, const std::shared_ptr<ColumnDef> &column_def);

```

[↑ Back to docs](ivf_index_data_cppm_docs.md)

### `required`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](ivf_index_data_cppm_docs.md)

### `reserved`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](ivf_index_data_cppm_docs.md)

### `return`

```

    IVF_Index_Storage *GetIVFIndexStoragePtr() { return this; }

```

[↑ Back to docs](ivf_index_data_cppm_docs.md)

### `rights`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](ivf_index_data_cppm_docs.md)

### `row_count`

```

    void BuildIVFIndex(SegmentMeta &segment_meta, u32 row_count, std::shared_ptr<ColumnDef> column_def);

```

[↑ Back to docs](ivf_index_data_cppm_docs.md)


## S

### `SaveIndexInner`

```

    void SaveIndexInner(LocalFileHandle &file_handle) const;

```

[↑ Back to docs](ivf_index_data_cppm_docs.md)

### `See`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](ivf_index_data_cppm_docs.md)

### `SegmentMeta`

```
class BufferManager;
class SegmentMeta;

```

[↑ Back to docs](ivf_index_data_cppm_docs.md)

### `segment_meta`

```

    void BuildIVFIndex(SegmentMeta &segment_meta, u32 row_count, std::shared_ptr<ColumnDef> column_def);

```

[↑ Back to docs](ivf_index_data_cppm_docs.md)

### `shared_ptr`

```

    void BuildIVFIndex(SegmentMeta &segment_meta, u32 row_count, std::shared_ptr<ColumnDef> column_def);

```

[↑ Back to docs](ivf_index_data_cppm_docs.md)

### `size_t`

```
public:
    virtual const char *GetEmbedding(size_t offset) = 0;

```

[↑ Back to docs](ivf_index_data_cppm_docs.md)

### `software`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](ivf_index_data_cppm_docs.md)

### `span`

```

    virtual std::pair<std::span<const char>, size_t> GetMultiVector(size_t offset) = 0;
};
```

[↑ Back to docs](ivf_index_data_cppm_docs.md)

### `specific`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](ivf_index_data_cppm_docs.md)

### `static`

```

    static IVFIndexInChunk *GetNewIVFIndexInChunk(const IndexBase *ivf_index, const ColumnDef *column_def);

```

[↑ Back to docs](ivf_index_data_cppm_docs.md)

### `std`

```

    virtual std::pair<std::span<const char>, size_t> GetMultiVector(size_t offset) = 0;
};
```

[↑ Back to docs](ivf_index_data_cppm_docs.md)


## T

### `template`

```
private:
    template <LogicalType column_t, EmbeddingDataType embedding_t>
    void BuildIVFIndexT(RowID base_rowid, u32 row_count, IVFDataAccessorBa...
```

[↑ Back to docs](ivf_index_data_cppm_docs.md)

### `the`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](ivf_index_data_cppm_docs.md)

### `this`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](ivf_index_data_cppm_docs.md)


## U

### `Unless`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](ivf_index_data_cppm_docs.md)

### `u32`

```

    void BuildIVFIndex(SegmentMeta &segment_meta, u32 row_count, std::shared_ptr<ColumnDef> column_def);

```

[↑ Back to docs](ivf_index_data_cppm_docs.md)

### `under`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](ivf_index_data_cppm_docs.md)

### `use`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](ivf_index_data_cppm_docs.md)

### `using`

```
export class IVFIndexInChunk : protected IVF_Index_Storage {
    using IVF_Index_Storage::IVF_Index_Storage;

```

[↑ Back to docs](ivf_index_data_cppm_docs.md)


## V

### `Version`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](ivf_index_data_cppm_docs.md)

### `virtual`

```
public:
    virtual const char *GetEmbedding(size_t offset) = 0;

```

[↑ Back to docs](ivf_index_data_cppm_docs.md)

### `void`

```

    void BuildIVFIndex(SegmentMeta &segment_meta, u32 row_count, std::shared_ptr<ColumnDef> column_def);

```

[↑ Back to docs](ivf_index_data_cppm_docs.md)


## W

### `WARRANTIES`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](ivf_index_data_cppm_docs.md)

### `WITHOUT`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](ivf_index_data_cppm_docs.md)

### `with`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](ivf_index_data_cppm_docs.md)

### `writing`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](ivf_index_data_cppm_docs.md)

### `www`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](ivf_index_data_cppm_docs.md)


## Y

### `You`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](ivf_index_data_cppm_docs.md)

### `you`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](ivf_index_data_cppm_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
