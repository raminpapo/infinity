# Keywords Index: secondary_index_in_mem.cppm

**Source:** `src/storage/secondary_index/secondary_index_in_mem.cppm`
**Total Keywords:** 113

---


## A

### `ANY`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](secondary_index_in_mem_cppm_docs.md)

### `All`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](secondary_index_in_mem_cppm_docs.md)

### `Apache`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](secondary_index_in_mem_cppm_docs.md)

### `agreed`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](secondary_index_in_mem_cppm_docs.md)

### `and`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](secondary_index_in_mem_cppm_docs.md)

### `apache`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](secondary_index_in_mem_cppm_docs.md)

### `applicable`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](secondary_index_in_mem_cppm_docs.md)


## B

### `BASIS`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](secondary_index_in_mem_cppm_docs.md)

### `BaseMemIndex`

```

export class SecondaryIndexInMem : public BaseMemIndex {
protected:
```

[↑ Back to docs](secondary_index_in_mem_cppm_docs.md)

### `Bitmask`

```

    virtual std::pair<u32, Bitmask> RangeQuery(const void *input) const = 0;

```

[↑ Back to docs](secondary_index_in_mem_cppm_docs.md)

### `BlockOffset`

```

    virtual void InsertBlockData(SegmentOffset block_offset, const ColumnVector &col, BlockOffset offset, BlockOffset row_cnt) = 0;

```

[↑ Back to docs](secondary_index_in_mem_cppm_docs.md)

### `BufferManager`

```

class BufferManager;
struct ColumnVector;
```

[↑ Back to docs](secondary_index_in_mem_cppm_docs.md)

### `BufferObj`

```
struct ColumnVector;
class BufferObj;

```

[↑ Back to docs](secondary_index_in_mem_cppm_docs.md)

### `base_memindex`

```
import :roaring_bitmap;
import :base_memindex;
import :memindex_tracer;
```

[↑ Back to docs](secondary_index_in_mem_cppm_docs.md)

### `begin_row_id`

```

    static std::shared_ptr<SecondaryIndexInMem> NewSecondaryIndexInMem(const std::shared_ptr<ColumnDef> &column_def, RowID begin_row_id);
};
```

[↑ Back to docs](secondary_index_in_mem_cppm_docs.md)

### `block_offset`

```

    virtual void InsertBlockData(SegmentOffset block_offset, const ColumnVector &col, BlockOffset offset, BlockOffset row_cnt) = 0;

```

[↑ Back to docs](secondary_index_in_mem_cppm_docs.md)

### `buffer_obj`

```

    virtual void Dump(BufferObj *buffer_obj) const = 0;

```

[↑ Back to docs](secondary_index_in_mem_cppm_docs.md)


## C

### `CONDITIONS`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](secondary_index_in_mem_cppm_docs.md)

### `ChunkIndexMetaInfo`

```

    const ChunkIndexMetaInfo GetChunkIndexMetaInfo() const override;

```

[↑ Back to docs](secondary_index_in_mem_cppm_docs.md)

### `ColumnDef`

```

    static std::shared_ptr<SecondaryIndexInMem> NewSecondaryIndexInMem(const std::shared_ptr<ColumnDef> &column_def, RowID begin_row_id);
};
```

[↑ Back to docs](secondary_index_in_mem_cppm_docs.md)

### `ColumnVector`

```
class BufferManager;
struct ColumnVector;
class BufferObj;
```

[↑ Back to docs](secondary_index_in_mem_cppm_docs.md)

### `Copyright`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](secondary_index_in_mem_cppm_docs.md)

### `chunk_index_meta`

```
import :memindex_tracer;
import :chunk_index_meta;

```

[↑ Back to docs](secondary_index_in_mem_cppm_docs.md)

### `class`

```

class BufferManager;
struct ColumnVector;
```

[↑ Back to docs](secondary_index_in_mem_cppm_docs.md)

### `col`

```
import internal_types;
import column_def;

```

[↑ Back to docs](secondary_index_in_mem_cppm_docs.md)

### `column_def`

```
import internal_types;
import column_def;

```

[↑ Back to docs](secondary_index_in_mem_cppm_docs.md)

### `compliance`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](secondary_index_in_mem_cppm_docs.md)

### `const`

```

    virtual u32 GetRowCountNoLock() const = 0;

```

[↑ Back to docs](secondary_index_in_mem_cppm_docs.md)

### `copy`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](secondary_index_in_mem_cppm_docs.md)


## D

### `Dump`

```

    virtual void Dump(BufferObj *buffer_obj) const = 0;

```

[↑ Back to docs](secondary_index_in_mem_cppm_docs.md)

### `default`

```
protected:
    explicit SecondaryIndexInMem() = default;

```

[↑ Back to docs](secondary_index_in_mem_cppm_docs.md)

### `distributed`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](secondary_index_in_mem_cppm_docs.md)


## E

### `either`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](secondary_index_in_mem_cppm_docs.md)

### `except`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](secondary_index_in_mem_cppm_docs.md)

### `explicit`

```
protected:
    explicit SecondaryIndexInMem() = default;

```

[↑ Back to docs](secondary_index_in_mem_cppm_docs.md)

### `export`

```

export module infinity_core:secondary_index_in_mem;

```

[↑ Back to docs](secondary_index_in_mem_cppm_docs.md)

### `express`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](secondary_index_in_mem_cppm_docs.md)


## F

### `file`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](secondary_index_in_mem_cppm_docs.md)

### `for`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](secondary_index_in_mem_cppm_docs.md)


## G

### `GetBeginRowID`

```

    virtual RowID GetBeginRowID() const override = 0;

```

[↑ Back to docs](secondary_index_in_mem_cppm_docs.md)

### `GetChunkIndexMetaInfo`

```

    const ChunkIndexMetaInfo GetChunkIndexMetaInfo() const override;

```

[↑ Back to docs](secondary_index_in_mem_cppm_docs.md)

### `GetInfo`

```

    MemIndexTracerInfo GetInfo() const override;

```

[↑ Back to docs](secondary_index_in_mem_cppm_docs.md)

### `GetRowCount`

```

    virtual u32 GetRowCountNoLock() const = 0;

```

[↑ Back to docs](secondary_index_in_mem_cppm_docs.md)

### `GetRowCountNoLock`

```

    virtual u32 GetRowCountNoLock() const = 0;

```

[↑ Back to docs](secondary_index_in_mem_cppm_docs.md)

### `governing`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](secondary_index_in_mem_cppm_docs.md)


## H

### `https`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](secondary_index_in_mem_cppm_docs.md)


## I

### `Inc`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](secondary_index_in_mem_cppm_docs.md)

### `InfiniFlow`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](secondary_index_in_mem_cppm_docs.md)

### `InsertBlockData`

```

    virtual void InsertBlockData(SegmentOffset block_offset, const ColumnVector &col, BlockOffset offset, BlockOffset row_cnt) = 0;

```

[↑ Back to docs](secondary_index_in_mem_cppm_docs.md)

### `implied`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](secondary_index_in_mem_cppm_docs.md)

### `import`

```

import :roaring_bitmap;
import :base_memindex;
```

[↑ Back to docs](secondary_index_in_mem_cppm_docs.md)

### `infinity`

```

export module infinity_core:secondary_index_in_mem;

```

[↑ Back to docs](secondary_index_in_mem_cppm_docs.md)

### `infinity_core`

```

export module infinity_core:secondary_index_in_mem;

```

[↑ Back to docs](secondary_index_in_mem_cppm_docs.md)

### `input`

```

    virtual std::pair<u32, Bitmask> RangeQuery(const void *input) const = 0;

```

[↑ Back to docs](secondary_index_in_mem_cppm_docs.md)

### `internal_types`

```

import internal_types;
import column_def;
```

[↑ Back to docs](secondary_index_in_mem_cppm_docs.md)


## K

### `KIND`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](secondary_index_in_mem_cppm_docs.md)


## L

### `LICENSE`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](secondary_index_in_mem_cppm_docs.md)

### `License`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](secondary_index_in_mem_cppm_docs.md)

### `Licensed`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](secondary_index_in_mem_cppm_docs.md)

### `language`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](secondary_index_in_mem_cppm_docs.md)

### `law`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](secondary_index_in_mem_cppm_docs.md)

### `licenses`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](secondary_index_in_mem_cppm_docs.md)

### `limitations`

```
// See the License for the specific language governing permissions and
// limitations under the License.

```

[↑ Back to docs](secondary_index_in_mem_cppm_docs.md)


## M

### `MemIndexTracerInfo`

```

    MemIndexTracerInfo GetInfo() const override;

```

[↑ Back to docs](secondary_index_in_mem_cppm_docs.md)

### `MemoryCostOfEachRow`

```

    virtual u32 MemoryCostOfEachRow() const = 0;

```

[↑ Back to docs](secondary_index_in_mem_cppm_docs.md)

### `MemoryCostOfThis`

```

    virtual u32 MemoryCostOfThis() const = 0;

```

[↑ Back to docs](secondary_index_in_mem_cppm_docs.md)

### `may`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](secondary_index_in_mem_cppm_docs.md)

### `memindex_tracer`

```
import :base_memindex;
import :memindex_tracer;
import :chunk_index_meta;
```

[↑ Back to docs](secondary_index_in_mem_cppm_docs.md)

### `module`

```

export module infinity_core:secondary_index_in_mem;

```

[↑ Back to docs](secondary_index_in_mem_cppm_docs.md)


## N

### `NewSecondaryIndexInMem`

```

    static std::shared_ptr<SecondaryIndexInMem> NewSecondaryIndexInMem(const std::shared_ptr<ColumnDef> &column_def, RowID begin_row_id);
};
```

[↑ Back to docs](secondary_index_in_mem_cppm_docs.md)

### `namespace`

```

namespace infinity {

```

[↑ Back to docs](secondary_index_in_mem_cppm_docs.md)

### `not`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](secondary_index_in_mem_cppm_docs.md)


## O

### `obtain`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](secondary_index_in_mem_cppm_docs.md)

### `offset`

```

    virtual void InsertBlockData(SegmentOffset block_offset, const ColumnVector &col, BlockOffset offset, BlockOffset row_cnt) = 0;

```

[↑ Back to docs](secondary_index_in_mem_cppm_docs.md)

### `org`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](secondary_index_in_mem_cppm_docs.md)

### `override`

```

    MemIndexTracerInfo GetInfo() const override;

```

[↑ Back to docs](secondary_index_in_mem_cppm_docs.md)


## P

### `pair`

```

    virtual std::pair<u32, Bitmask> RangeQuery(const void *input) const = 0;

```

[↑ Back to docs](secondary_index_in_mem_cppm_docs.md)

### `permissions`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](secondary_index_in_mem_cppm_docs.md)

### `protected`

```
export class SecondaryIndexInMem : public BaseMemIndex {
protected:
    explicit SecondaryIndexInMem() = default;
```

[↑ Back to docs](secondary_index_in_mem_cppm_docs.md)

### `public`

```

export class SecondaryIndexInMem : public BaseMemIndex {
protected:
```

[↑ Back to docs](secondary_index_in_mem_cppm_docs.md)


## R

### `RangeQuery`

```

    virtual std::pair<u32, Bitmask> RangeQuery(const void *input) const = 0;

```

[↑ Back to docs](secondary_index_in_mem_cppm_docs.md)

### `RowID`

```

    virtual RowID GetBeginRowID() const override = 0;

```

[↑ Back to docs](secondary_index_in_mem_cppm_docs.md)

### `required`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](secondary_index_in_mem_cppm_docs.md)

### `reserved`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](secondary_index_in_mem_cppm_docs.md)

### `rights`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](secondary_index_in_mem_cppm_docs.md)

### `roaring_bitmap`

```

import :roaring_bitmap;
import :base_memindex;
```

[↑ Back to docs](secondary_index_in_mem_cppm_docs.md)

### `row_cnt`

```

    virtual void InsertBlockData(SegmentOffset block_offset, const ColumnVector &col, BlockOffset offset, BlockOffset row_cnt) = 0;

```

[↑ Back to docs](secondary_index_in_mem_cppm_docs.md)


## S

### `SecondaryIndexInMem`

```

export class SecondaryIndexInMem : public BaseMemIndex {
protected:
```

[↑ Back to docs](secondary_index_in_mem_cppm_docs.md)

### `See`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](secondary_index_in_mem_cppm_docs.md)

### `SegmentOffset`

```

    virtual void InsertBlockData(SegmentOffset block_offset, const ColumnVector &col, BlockOffset offset, BlockOffset row_cnt) = 0;

```

[↑ Back to docs](secondary_index_in_mem_cppm_docs.md)

### `secondary_index_in_mem`

```

export module infinity_core:secondary_index_in_mem;

```

[↑ Back to docs](secondary_index_in_mem_cppm_docs.md)

### `shared_ptr`

```

    static std::shared_ptr<SecondaryIndexInMem> NewSecondaryIndexInMem(const std::shared_ptr<ColumnDef> &column_def, RowID begin_row_id);
};
```

[↑ Back to docs](secondary_index_in_mem_cppm_docs.md)

### `software`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](secondary_index_in_mem_cppm_docs.md)

### `specific`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](secondary_index_in_mem_cppm_docs.md)

### `static`

```

    static std::shared_ptr<SecondaryIndexInMem> NewSecondaryIndexInMem(const std::shared_ptr<ColumnDef> &column_def, RowID begin_row_id);
};
```

[↑ Back to docs](secondary_index_in_mem_cppm_docs.md)

### `std`

```

    virtual std::pair<u32, Bitmask> RangeQuery(const void *input) const = 0;

```

[↑ Back to docs](secondary_index_in_mem_cppm_docs.md)

### `struct`

```
class BufferManager;
struct ColumnVector;
class BufferObj;
```

[↑ Back to docs](secondary_index_in_mem_cppm_docs.md)


## T

### `the`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](secondary_index_in_mem_cppm_docs.md)

### `this`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](secondary_index_in_mem_cppm_docs.md)


## U

### `Unless`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](secondary_index_in_mem_cppm_docs.md)

### `u32`

```

    virtual u32 GetRowCountNoLock() const = 0;

```

[↑ Back to docs](secondary_index_in_mem_cppm_docs.md)

### `under`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](secondary_index_in_mem_cppm_docs.md)

### `use`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](secondary_index_in_mem_cppm_docs.md)


## V

### `Version`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](secondary_index_in_mem_cppm_docs.md)

### `virtual`

```

    virtual u32 GetRowCountNoLock() const = 0;

```

[↑ Back to docs](secondary_index_in_mem_cppm_docs.md)

### `void`

```

    virtual void InsertBlockData(SegmentOffset block_offset, const ColumnVector &col, BlockOffset offset, BlockOffset row_cnt) = 0;

```

[↑ Back to docs](secondary_index_in_mem_cppm_docs.md)


## W

### `WARRANTIES`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](secondary_index_in_mem_cppm_docs.md)

### `WITHOUT`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](secondary_index_in_mem_cppm_docs.md)

### `with`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](secondary_index_in_mem_cppm_docs.md)

### `writing`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](secondary_index_in_mem_cppm_docs.md)

### `www`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](secondary_index_in_mem_cppm_docs.md)


## Y

### `You`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](secondary_index_in_mem_cppm_docs.md)

### `you`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](secondary_index_in_mem_cppm_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
