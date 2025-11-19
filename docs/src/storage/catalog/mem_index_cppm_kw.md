# Keywords Index: mem_index.cppm

**Source:** `src/storage/catalog/mem_index.cppm`
**Total Keywords:** 146

---


## A

### `ANY`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](mem_index_cppm_docs.md)

### `All`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](mem_index_cppm_docs.md)

### `Apache`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](mem_index_cppm_docs.md)

### `agreed`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](mem_index_cppm_docs.md)

### `and`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](mem_index_cppm_docs.md)

### `apache`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](mem_index_cppm_docs.md)

### `append`

```
private:
    mutable std::mutex mtx_; // Used by append / mem index dump / clear
    std::condition_variable cv_;
```

[↑ Back to docs](mem_index_cppm_docs.md)

### `applicable`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](mem_index_cppm_docs.md)


## B

### `BASIS`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](mem_index_cppm_docs.md)

### `BMPIndexInMem`

```
class EMVBIndexInMem;
class BMPIndexInMem;
class DummyIndexInMem;
```

[↑ Back to docs](mem_index_cppm_docs.md)

### `BaseMemIndex`

```

class BaseMemIndex;
class HnswIndexInMem;
```

[↑ Back to docs](mem_index_cppm_docs.md)

### `bmp_index`

```
    std::shared_ptr<BMPIndexInMem> GetBMPIndex();
    void SetBMPIndex(std::shared_ptr<BMPIndexInMem> bmp_index);

```

[↑ Back to docs](mem_index_cppm_docs.md)

### `bool`

```

    bool IsNull() const;
    void ClearMemIndex();
```

[↑ Back to docs](mem_index_cppm_docs.md)


## C

### `CONDITIONS`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](mem_index_cppm_docs.md)

### `ClearMemIndex`

```
    bool IsNull() const;
    void ClearMemIndex();
    size_t GetMemUsed() const;
```

[↑ Back to docs](mem_index_cppm_docs.md)

### `Copyright`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](mem_index_cppm_docs.md)

### `class`

```

class BaseMemIndex;
class HnswIndexInMem;
```

[↑ Back to docs](mem_index_cppm_docs.md)

### `clear`

```
private:
    mutable std::mutex mtx_; // Used by append / mem index dump / clear
    std::condition_variable cv_;
```

[↑ Back to docs](mem_index_cppm_docs.md)

### `compat`

```

import std.compat;

```

[↑ Back to docs](mem_index_cppm_docs.md)

### `compliance`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](mem_index_cppm_docs.md)

### `condition_variable`

```
    mutable std::mutex mtx_; // Used by append / mem index dump / clear
    std::condition_variable cv_;
    bool is_dumping_{false};
```

[↑ Back to docs](mem_index_cppm_docs.md)

### `const`

```

    bool IsNull() const;
    void ClearMemIndex();
```

[↑ Back to docs](mem_index_cppm_docs.md)

### `copy`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](mem_index_cppm_docs.md)

### `cv_`

```
    mutable std::mutex mtx_; // Used by append / mem index dump / clear
    std::condition_variable cv_;
    bool is_dumping_{false};
```

[↑ Back to docs](mem_index_cppm_docs.md)


## D

### `DummyIndexInMem`

```
class BMPIndexInMem;
class DummyIndexInMem;

```

[↑ Back to docs](mem_index_cppm_docs.md)

### `db_name_`

```
export struct MemIndexID {
    std::string db_name_;
    std::string table_name_;
```

[↑ Back to docs](mem_index_cppm_docs.md)

### `distributed`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](mem_index_cppm_docs.md)

### `dummy_index`

```
    std::shared_ptr<DummyIndexInMem> GetDummyIndex();
    void SetDummyIndex(std::shared_ptr<DummyIndexInMem> dummy_index);

```

[↑ Back to docs](mem_index_cppm_docs.md)

### `dump`

```
    bool IsDumping() const;
    void SetIsDumping(bool is_dumping);
    void UpdateBegin();
```

[↑ Back to docs](mem_index_cppm_docs.md)


## E

### `EMVBIndexInMem`

```
class SecondaryIndexInMem;
class EMVBIndexInMem;
class BMPIndexInMem;
```

[↑ Back to docs](mem_index_cppm_docs.md)

### `either`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](mem_index_cppm_docs.md)

### `emvb_index`

```
    std::shared_ptr<EMVBIndexInMem> GetEMVBIndex();
    void SetEMVBIndex(std::shared_ptr<EMVBIndexInMem> emvb_index);

```

[↑ Back to docs](mem_index_cppm_docs.md)

### `except`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](mem_index_cppm_docs.md)

### `export`

```

export module infinity_core:mem_index;

```

[↑ Back to docs](mem_index_cppm_docs.md)

### `express`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](mem_index_cppm_docs.md)


## F

### `false`

```
    std::condition_variable cv_;
    bool is_dumping_{false};
    bool is_updating_{false};
```

[↑ Back to docs](mem_index_cppm_docs.md)

### `file`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](mem_index_cppm_docs.md)

### `for`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](mem_index_cppm_docs.md)


## G

### `GetBMPIndex`

```

    std::shared_ptr<BMPIndexInMem> GetBMPIndex();
    void SetBMPIndex(std::shared_ptr<BMPIndexInMem> bmp_index);
```

[↑ Back to docs](mem_index_cppm_docs.md)

### `GetBaseMemIndex`

```

    const BaseMemIndex *GetBaseMemIndex() const;

```

[↑ Back to docs](mem_index_cppm_docs.md)

### `GetBeginRowID`

```
    size_t GetMemUsed() const;
    RowID GetBeginRowID();
    size_t GetRowCount();
```

[↑ Back to docs](mem_index_cppm_docs.md)

### `GetDummyIndex`

```

    std::shared_ptr<DummyIndexInMem> GetDummyIndex();
    void SetDummyIndex(std::shared_ptr<DummyIndexInMem> dummy_index);
```

[↑ Back to docs](mem_index_cppm_docs.md)

### `GetEMVBIndex`

```

    std::shared_ptr<EMVBIndexInMem> GetEMVBIndex();
    void SetEMVBIndex(std::shared_ptr<EMVBIndexInMem> emvb_index);
```

[↑ Back to docs](mem_index_cppm_docs.md)

### `GetFulltextIndex`

```

    std::shared_ptr<MemoryIndexer> GetFulltextIndex();
    void SetFulltextIndex(std::shared_ptr<MemoryIndexer> indexer);
```

[↑ Back to docs](mem_index_cppm_docs.md)

### `GetHnswIndex`

```

    std::shared_ptr<HnswIndexInMem> GetHnswIndex();
    void SetHnswIndex(std::shared_ptr<HnswIndexInMem> hnsw_index);
```

[↑ Back to docs](mem_index_cppm_docs.md)

### `GetIVFIndex`

```

    std::shared_ptr<IVFIndexInMem> GetIVFIndex();
    void SetIVFIndex(std::shared_ptr<IVFIndexInMem> ivf_index);
```

[↑ Back to docs](mem_index_cppm_docs.md)

### `GetMemUsed`

```
    void ClearMemIndex();
    size_t GetMemUsed() const;
    RowID GetBeginRowID();
```

[↑ Back to docs](mem_index_cppm_docs.md)

### `GetRowCount`

```
    RowID GetBeginRowID();
    size_t GetRowCount();

```

[↑ Back to docs](mem_index_cppm_docs.md)

### `GetSecondaryIndex`

```

    std::shared_ptr<SecondaryIndexInMem> GetSecondaryIndex();
    void SetSecondaryIndex(std::shared_ptr<SecondaryIndexInMem> secondary_index);
```

[↑ Back to docs](mem_index_cppm_docs.md)

### `governing`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](mem_index_cppm_docs.md)


## H

### `HnswIndexInMem`

```
class BaseMemIndex;
class HnswIndexInMem;
class IVFIndexInMem;
```

[↑ Back to docs](mem_index_cppm_docs.md)

### `hnsw_index`

```
    std::shared_ptr<HnswIndexInMem> GetHnswIndex();
    void SetHnswIndex(std::shared_ptr<HnswIndexInMem> hnsw_index);

```

[↑ Back to docs](mem_index_cppm_docs.md)

### `https`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](mem_index_cppm_docs.md)


## I

### `IVFIndexInMem`

```
class HnswIndexInMem;
class IVFIndexInMem;
class MemoryIndexer;
```

[↑ Back to docs](mem_index_cppm_docs.md)

### `Inc`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](mem_index_cppm_docs.md)

### `InfiniFlow`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](mem_index_cppm_docs.md)

### `IsDumping`

```

    bool IsDumping() const;
    void SetIsDumping(bool is_dumping);
```

[↑ Back to docs](mem_index_cppm_docs.md)

### `IsNull`

```

    bool IsNull() const;
    void ClearMemIndex();
```

[↑ Back to docs](mem_index_cppm_docs.md)

### `implied`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](mem_index_cppm_docs.md)

### `import`

```

import :infinity_type;

```

[↑ Back to docs](mem_index_cppm_docs.md)

### `index`

```

export module infinity_core:mem_index;

```

[↑ Back to docs](mem_index_cppm_docs.md)

### `index_name_`

```
    std::string table_name_;
    std::string index_name_;
    SegmentID segment_id_ = 0;
```

[↑ Back to docs](mem_index_cppm_docs.md)

### `indexer`

```
    std::shared_ptr<MemoryIndexer> GetFulltextIndex();
    void SetFulltextIndex(std::shared_ptr<MemoryIndexer> indexer);

```

[↑ Back to docs](mem_index_cppm_docs.md)

### `infinity`

```

export module infinity_core:mem_index;

```

[↑ Back to docs](mem_index_cppm_docs.md)

### `infinity_core`

```

export module infinity_core:mem_index;

```

[↑ Back to docs](mem_index_cppm_docs.md)

### `infinity_type`

```

import :infinity_type;

```

[↑ Back to docs](mem_index_cppm_docs.md)

### `is_dumping`

```
    bool IsDumping() const;
    void SetIsDumping(bool is_dumping);
    void UpdateBegin();
```

[↑ Back to docs](mem_index_cppm_docs.md)

### `is_dumping_`

```
    std::condition_variable cv_;
    bool is_dumping_{false};
    bool is_updating_{false};
```

[↑ Back to docs](mem_index_cppm_docs.md)

### `is_updating_`

```
    bool is_dumping_{false};
    bool is_updating_{false};

```

[↑ Back to docs](mem_index_cppm_docs.md)

### `ivf_index`

```
    std::shared_ptr<IVFIndexInMem> GetIVFIndex();
    void SetIVFIndex(std::shared_ptr<IVFIndexInMem> ivf_index);

```

[↑ Back to docs](mem_index_cppm_docs.md)


## K

### `KIND`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](mem_index_cppm_docs.md)


## L

### `LICENSE`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](mem_index_cppm_docs.md)

### `License`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](mem_index_cppm_docs.md)

### `Licensed`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](mem_index_cppm_docs.md)

### `language`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](mem_index_cppm_docs.md)

### `law`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](mem_index_cppm_docs.md)

### `licenses`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](mem_index_cppm_docs.md)

### `limitations`

```
// See the License for the specific language governing permissions and
// limitations under the License.

```

[↑ Back to docs](mem_index_cppm_docs.md)


## M

### `MemIndex`

```

class BaseMemIndex;
class HnswIndexInMem;
```

[↑ Back to docs](mem_index_cppm_docs.md)

### `MemIndexID`

```

export struct MemIndexID {
    std::string db_name_;
```

[↑ Back to docs](mem_index_cppm_docs.md)

### `MemoryIndexer`

```
class IVFIndexInMem;
class MemoryIndexer;
class SecondaryIndexInMem;
```

[↑ Back to docs](mem_index_cppm_docs.md)

### `may`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](mem_index_cppm_docs.md)

### `mem`

```

export module infinity_core:mem_index;

```

[↑ Back to docs](mem_index_cppm_docs.md)

### `mem_index`

```

export module infinity_core:mem_index;

```

[↑ Back to docs](mem_index_cppm_docs.md)

### `memory_bmp_index_`

```
    std::shared_ptr<EMVBIndexInMem> memory_emvb_index_{};
    std::shared_ptr<BMPIndexInMem> memory_bmp_index_{};
    std::shared_ptr<DummyIndexInMem>...
```

[↑ Back to docs](mem_index_cppm_docs.md)

### `memory_dummy_index_`

```
    std::shared_ptr<BMPIndexInMem> memory_bmp_index_{};
    std::shared_ptr<DummyIndexInMem> memory_dummy_index_{};
};
```

[↑ Back to docs](mem_index_cppm_docs.md)

### `memory_emvb_index_`

```
    std::shared_ptr<SecondaryIndexInMem> memory_secondary_index_{};
    std::shared_ptr<EMVBIndexInMem> memory_emvb_index_{};
    std::shared_ptr<BMPI...
```

[↑ Back to docs](mem_index_cppm_docs.md)

### `memory_hnsw_index_`

```

    std::shared_ptr<HnswIndexInMem> memory_hnsw_index_{};
    std::shared_ptr<IVFIndexInMem> memory_ivf_index_{};
```

[↑ Back to docs](mem_index_cppm_docs.md)

### `memory_indexer_`

```
    std::shared_ptr<IVFIndexInMem> memory_ivf_index_{};
    std::shared_ptr<MemoryIndexer> memory_indexer_{};
    std::shared_ptr<SecondaryIndexInMem>...
```

[↑ Back to docs](mem_index_cppm_docs.md)

### `memory_ivf_index_`

```
    std::shared_ptr<HnswIndexInMem> memory_hnsw_index_{};
    std::shared_ptr<IVFIndexInMem> memory_ivf_index_{};
    std::shared_ptr<MemoryIndexer> m...
```

[↑ Back to docs](mem_index_cppm_docs.md)

### `memory_secondary_index_`

```
    std::shared_ptr<MemoryIndexer> memory_indexer_{};
    std::shared_ptr<SecondaryIndexInMem> memory_secondary_index_{};
    std::shared_ptr<EMVBInde...
```

[↑ Back to docs](mem_index_cppm_docs.md)

### `module`

```

module;

```

[↑ Back to docs](mem_index_cppm_docs.md)

### `mtx_`

```
private:
    mutable std::mutex mtx_; // Used by append / mem index dump / clear
    std::condition_variable cv_;
```

[↑ Back to docs](mem_index_cppm_docs.md)

### `mutable`

```
private:
    mutable std::mutex mtx_; // Used by append / mem index dump / clear
    std::condition_variable cv_;
```

[↑ Back to docs](mem_index_cppm_docs.md)

### `mutex`

```
private:
    mutable std::mutex mtx_; // Used by append / mem index dump / clear
    std::condition_variable cv_;
```

[↑ Back to docs](mem_index_cppm_docs.md)


## N

### `namespace`

```

namespace infinity {

```

[↑ Back to docs](mem_index_cppm_docs.md)

### `not`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](mem_index_cppm_docs.md)


## O

### `obtain`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](mem_index_cppm_docs.md)

### `org`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](mem_index_cppm_docs.md)


## P

### `permissions`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](mem_index_cppm_docs.md)

### `private`

```

private:
    mutable std::mutex mtx_; // Used by append / mem index dump / clear
```

[↑ Back to docs](mem_index_cppm_docs.md)

### `public`

```
export class MemIndex {
public:
    ~MemIndex();
```

[↑ Back to docs](mem_index_cppm_docs.md)


## R

### `RowID`

```
    size_t GetMemUsed() const;
    RowID GetBeginRowID();
    size_t GetRowCount();
```

[↑ Back to docs](mem_index_cppm_docs.md)

### `required`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](mem_index_cppm_docs.md)

### `reserved`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](mem_index_cppm_docs.md)

### `rights`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](mem_index_cppm_docs.md)

### `row_id`

```

import row_id;

```

[↑ Back to docs](mem_index_cppm_docs.md)


## S

### `SecondaryIndexInMem`

```
class MemoryIndexer;
class SecondaryIndexInMem;
class EMVBIndexInMem;
```

[↑ Back to docs](mem_index_cppm_docs.md)

### `See`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](mem_index_cppm_docs.md)

### `SegmentID`

```
    std::string index_name_;
    SegmentID segment_id_ = 0;
};
```

[↑ Back to docs](mem_index_cppm_docs.md)

### `SetBMPIndex`

```
    std::shared_ptr<BMPIndexInMem> GetBMPIndex();
    void SetBMPIndex(std::shared_ptr<BMPIndexInMem> bmp_index);

```

[↑ Back to docs](mem_index_cppm_docs.md)

### `SetDummyIndex`

```
    std::shared_ptr<DummyIndexInMem> GetDummyIndex();
    void SetDummyIndex(std::shared_ptr<DummyIndexInMem> dummy_index);

```

[↑ Back to docs](mem_index_cppm_docs.md)

### `SetEMVBIndex`

```
    std::shared_ptr<EMVBIndexInMem> GetEMVBIndex();
    void SetEMVBIndex(std::shared_ptr<EMVBIndexInMem> emvb_index);

```

[↑ Back to docs](mem_index_cppm_docs.md)

### `SetFulltextIndex`

```
    std::shared_ptr<MemoryIndexer> GetFulltextIndex();
    void SetFulltextIndex(std::shared_ptr<MemoryIndexer> indexer);

```

[↑ Back to docs](mem_index_cppm_docs.md)

### `SetHnswIndex`

```
    std::shared_ptr<HnswIndexInMem> GetHnswIndex();
    void SetHnswIndex(std::shared_ptr<HnswIndexInMem> hnsw_index);

```

[↑ Back to docs](mem_index_cppm_docs.md)

### `SetIVFIndex`

```
    std::shared_ptr<IVFIndexInMem> GetIVFIndex();
    void SetIVFIndex(std::shared_ptr<IVFIndexInMem> ivf_index);

```

[↑ Back to docs](mem_index_cppm_docs.md)

### `SetIsDumping`

```
    bool IsDumping() const;
    void SetIsDumping(bool is_dumping);
    void UpdateBegin();
```

[↑ Back to docs](mem_index_cppm_docs.md)

### `SetSecondaryIndex`

```
    std::shared_ptr<SecondaryIndexInMem> GetSecondaryIndex();
    void SetSecondaryIndex(std::shared_ptr<SecondaryIndexInMem> secondary_index);

```

[↑ Back to docs](mem_index_cppm_docs.md)

### `secondary_index`

```
    std::shared_ptr<SecondaryIndexInMem> GetSecondaryIndex();
    void SetSecondaryIndex(std::shared_ptr<SecondaryIndexInMem> secondary_index);

```

[↑ Back to docs](mem_index_cppm_docs.md)

### `segment_id_`

```
    std::string index_name_;
    SegmentID segment_id_ = 0;
};
```

[↑ Back to docs](mem_index_cppm_docs.md)

### `shared_ptr`

```

    std::shared_ptr<HnswIndexInMem> GetHnswIndex();
    void SetHnswIndex(std::shared_ptr<HnswIndexInMem> hnsw_index);
```

[↑ Back to docs](mem_index_cppm_docs.md)

### `size_t`

```
    void ClearMemIndex();
    size_t GetMemUsed() const;
    RowID GetBeginRowID();
```

[↑ Back to docs](mem_index_cppm_docs.md)

### `software`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](mem_index_cppm_docs.md)

### `specific`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](mem_index_cppm_docs.md)

### `std`

```

import std.compat;

```

[↑ Back to docs](mem_index_cppm_docs.md)

### `string`

```
export struct MemIndexID {
    std::string db_name_;
    std::string table_name_;
```

[↑ Back to docs](mem_index_cppm_docs.md)

### `struct`

```

export struct MemIndexID {
    std::string db_name_;
```

[↑ Back to docs](mem_index_cppm_docs.md)


## T

### `table_name_`

```
    std::string db_name_;
    std::string table_name_;
    std::string index_name_;
```

[↑ Back to docs](mem_index_cppm_docs.md)

### `the`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](mem_index_cppm_docs.md)

### `this`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](mem_index_cppm_docs.md)


## U

### `Unless`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](mem_index_cppm_docs.md)

### `UpdateBegin`

```
    void SetIsDumping(bool is_dumping);
    void UpdateBegin();
    void UpdateEnd();
```

[↑ Back to docs](mem_index_cppm_docs.md)

### `UpdateEnd`

```
    void UpdateBegin();
    void UpdateEnd();
    void WaitUpdate();
```

[↑ Back to docs](mem_index_cppm_docs.md)

### `Used`

```
    void ClearMemIndex();
    size_t GetMemUsed() const;
    RowID GetBeginRowID();
```

[↑ Back to docs](mem_index_cppm_docs.md)

### `under`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](mem_index_cppm_docs.md)

### `use`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](mem_index_cppm_docs.md)


## V

### `Version`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](mem_index_cppm_docs.md)

### `void`

```
    bool IsNull() const;
    void ClearMemIndex();
    size_t GetMemUsed() const;
```

[↑ Back to docs](mem_index_cppm_docs.md)


## W

### `WARRANTIES`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](mem_index_cppm_docs.md)

### `WITHOUT`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](mem_index_cppm_docs.md)

### `WaitUpdate`

```
    void UpdateEnd();
    void WaitUpdate();

```

[↑ Back to docs](mem_index_cppm_docs.md)

### `with`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](mem_index_cppm_docs.md)

### `writing`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](mem_index_cppm_docs.md)

### `www`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](mem_index_cppm_docs.md)


## Y

### `You`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](mem_index_cppm_docs.md)

### `you`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](mem_index_cppm_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
