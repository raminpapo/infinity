# Keywords Index: block_index.cppm

**Source:** `src/storage/common/block_index.cppm`
**Total Keywords:** 123

---


## A

### `ANY`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](block_index_cppm_docs.md)

### `All`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](block_index_cppm_docs.md)

### `Apache`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](block_index_cppm_docs.md)

### `agreed`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](block_index_cppm_docs.md)

### `and`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](block_index_cppm_docs.md)

### `apache`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](block_index_cppm_docs.md)

### `applicable`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](block_index_cppm_docs.md)


## B

### `BASIS`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](block_index_cppm_docs.md)

### `BlockCount`

```

    size_t BlockCount() const;

```

[↑ Back to docs](block_index_cppm_docs.md)

### `BlockID`

```

    BlockOffset GetBlockOffset(SegmentID segment_id, BlockID block_id) const;

```

[↑ Back to docs](block_index_cppm_docs.md)

### `BlockIndex`

```

export struct BlockIndex {
public:
```

[↑ Back to docs](block_index_cppm_docs.md)

### `BlockMeta`

```
class SegmentMeta;
class BlockMeta;
class NewTxn;
```

[↑ Back to docs](block_index_cppm_docs.md)

### `BlockOffset`

```

    BlockOffset GetBlockOffset(SegmentID segment_id, BlockID block_id) const;

```

[↑ Back to docs](block_index_cppm_docs.md)

### `block_id`

```

import :global_block_id;

```

[↑ Back to docs](block_index_cppm_docs.md)

### `block_index`

```

export module infinity_core:block_index;

```

[↑ Back to docs](block_index_cppm_docs.md)

### `block_map`

```
    SegmentOffset segment_offset() const;
    const std::vector<std::unique_ptr<BlockMeta>> &block_map() const;
    std::unique_ptr<SegmentMeta> segme...
```

[↑ Back to docs](block_index_cppm_docs.md)

### `block_map_`

```
private:
    mutable std::vector<std::unique_ptr<BlockMeta>> block_map_;
};
```

[↑ Back to docs](block_index_cppm_docs.md)

### `bool`

```

    bool IsEmpty() const { return new_segment_block_index_.empty(); }

```

[↑ Back to docs](block_index_cppm_docs.md)


## C

### `CONDITIONS`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](block_index_cppm_docs.md)

### `Copyright`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](block_index_cppm_docs.md)

### `class`

```

class DBMeta;
class TableMeta;
```

[↑ Back to docs](block_index_cppm_docs.md)

### `compliance`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](block_index_cppm_docs.md)

### `const`

```
public:
    SegmentOffset segment_offset() const;
    const std::vector<std::unique_ptr<BlockMeta>> &block_map() const;
```

[↑ Back to docs](block_index_cppm_docs.md)

### `copy`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](block_index_cppm_docs.md)


## D

### `DBMeta`

```

class DBMeta;
class TableMeta;
```

[↑ Back to docs](block_index_cppm_docs.md)

### `distributed`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](block_index_cppm_docs.md)


## E

### `either`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](block_index_cppm_docs.md)

### `empty`

```

    bool IsEmpty() const { return new_segment_block_index_.empty(); }

```

[↑ Back to docs](block_index_cppm_docs.md)

### `except`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](block_index_cppm_docs.md)

### `export`

```

export module infinity_core:block_index;

```

[↑ Back to docs](block_index_cppm_docs.md)

### `express`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](block_index_cppm_docs.md)


## F

### `file`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](block_index_cppm_docs.md)

### `for`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](block_index_cppm_docs.md)


## G

### `GetBlockMeta`

```

    BlockMeta *GetBlockMeta(u32 segment_id, u16 block_id) const;

```

[↑ Back to docs](block_index_cppm_docs.md)

### `GetBlockOffset`

```

    BlockOffset GetBlockOffset(SegmentID segment_id, BlockID block_id) const;

```

[↑ Back to docs](block_index_cppm_docs.md)

### `GetSegmentOffset`

```

    SegmentOffset GetSegmentOffset(SegmentID segment_id) const;

```

[↑ Back to docs](block_index_cppm_docs.md)

### `global_block_id`

```

import :global_block_id;

```

[↑ Back to docs](block_index_cppm_docs.md)

### `governing`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](block_index_cppm_docs.md)


## H

### `https`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](block_index_cppm_docs.md)


## I

### `Inc`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](block_index_cppm_docs.md)

### `IndexIndex`

```

export struct IndexIndex {
public:
```

[↑ Back to docs](block_index_cppm_docs.md)

### `InfiniFlow`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](block_index_cppm_docs.md)

### `Insert`

```
public:
    std::shared_ptr<NewIndexSnapshot> Insert(const std::string &index_name, std::shared_ptr<TableIndexMeta> table_index_meta);

```

[↑ Back to docs](block_index_cppm_docs.md)

### `IsEmpty`

```

    bool IsEmpty() const { return new_segment_block_index_.empty(); }

```

[↑ Back to docs](block_index_cppm_docs.md)

### `implied`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](block_index_cppm_docs.md)

### `import`

```

import :global_block_id;

```

[↑ Back to docs](block_index_cppm_docs.md)

### `index_name`

```
public:
    std::shared_ptr<NewIndexSnapshot> Insert(const std::string &index_name, std::shared_ptr<TableIndexMeta> table_index_meta);

```

[↑ Back to docs](block_index_cppm_docs.md)

### `infinity`

```

export module infinity_core:block_index;

```

[↑ Back to docs](block_index_cppm_docs.md)

### `infinity_core`

```

export module infinity_core:block_index;

```

[↑ Back to docs](block_index_cppm_docs.md)


## K

### `KIND`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](block_index_cppm_docs.md)


## L

### `LICENSE`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](block_index_cppm_docs.md)

### `License`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](block_index_cppm_docs.md)

### `Licensed`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](block_index_cppm_docs.md)

### `language`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](block_index_cppm_docs.md)

### `law`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](block_index_cppm_docs.md)

### `licenses`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](block_index_cppm_docs.md)

### `limitations`

```
// See the License for the specific language governing permissions and
// limitations under the License.

```

[↑ Back to docs](block_index_cppm_docs.md)


## M

### `map`

```
    SegmentOffset segment_offset() const;
    const std::vector<std::unique_ptr<BlockMeta>> &block_map() const;
    std::unique_ptr<SegmentMeta> segme...
```

[↑ Back to docs](block_index_cppm_docs.md)

### `may`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](block_index_cppm_docs.md)

### `module`

```

export module infinity_core:block_index;

```

[↑ Back to docs](block_index_cppm_docs.md)

### `mutable`

```
private:
    mutable std::vector<std::unique_ptr<BlockMeta>> block_map_;
};
```

[↑ Back to docs](block_index_cppm_docs.md)


## N

### `NewIndexSnapshot`

```

export struct NewIndexSnapshot {
    std::shared_ptr<TableIndexMeta> table_index_meta_;
```

[↑ Back to docs](block_index_cppm_docs.md)

### `NewInit`

```

    void NewInit(const std::shared_ptr<TableMeta> &table_meta);

```

[↑ Back to docs](block_index_cppm_docs.md)

### `NewSegmentSnapshot`

```

export struct NewSegmentSnapshot {
public:
```

[↑ Back to docs](block_index_cppm_docs.md)

### `NewTxn`

```
class BlockMeta;
class NewTxn;
class TableIndexMeta;
```

[↑ Back to docs](block_index_cppm_docs.md)

### `namespace`

```

namespace infinity {

```

[↑ Back to docs](block_index_cppm_docs.md)

### `new_index_snapshot`

```

    void Insert(std::string index_name, std::shared_ptr<NewIndexSnapshot> new_index_snapshot);

```

[↑ Back to docs](block_index_cppm_docs.md)

### `new_index_snapshots_`

```

    bool IsEmpty() const { return new_index_snapshots_vec_.empty(); }

```

[↑ Back to docs](block_index_cppm_docs.md)

### `new_index_snapshots_vec_`

```

    bool IsEmpty() const { return new_index_snapshots_vec_.empty(); }

```

[↑ Back to docs](block_index_cppm_docs.md)

### `new_segment_block_index_`

```

    bool IsEmpty() const { return new_segment_block_index_.empty(); }

```

[↑ Back to docs](block_index_cppm_docs.md)

### `not`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](block_index_cppm_docs.md)


## O

### `obtain`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](block_index_cppm_docs.md)

### `org`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](block_index_cppm_docs.md)


## P

### `permissions`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](block_index_cppm_docs.md)

### `private`

```

private:
    mutable std::vector<std::unique_ptr<BlockMeta>> block_map_;
```

[↑ Back to docs](block_index_cppm_docs.md)

### `public`

```
export struct NewSegmentSnapshot {
public:
    SegmentOffset segment_offset() const;
```

[↑ Back to docs](block_index_cppm_docs.md)


## R

### `required`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](block_index_cppm_docs.md)

### `reserved`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](block_index_cppm_docs.md)

### `return`

```

    bool IsEmpty() const { return new_segment_block_index_.empty(); }

```

[↑ Back to docs](block_index_cppm_docs.md)

### `rights`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](block_index_cppm_docs.md)


## S

### `See`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](block_index_cppm_docs.md)

### `SegmentCount`

```

    size_t SegmentCount() const;

```

[↑ Back to docs](block_index_cppm_docs.md)

### `SegmentID`

```

    SegmentOffset GetSegmentOffset(SegmentID segment_id) const;

```

[↑ Back to docs](block_index_cppm_docs.md)

### `SegmentIndexMeta`

```
class TableIndexMeta;
class SegmentIndexMeta;

```

[↑ Back to docs](block_index_cppm_docs.md)

### `SegmentMeta`

```
class TableMeta;
class SegmentMeta;
class BlockMeta;
```

[↑ Back to docs](block_index_cppm_docs.md)

### `SegmentOffset`

```
public:
    SegmentOffset segment_offset() const;
    const std::vector<std::unique_ptr<BlockMeta>> &block_map() const;
```

[↑ Back to docs](block_index_cppm_docs.md)

### `segment_id`

```

    BlockMeta *GetBlockMeta(u32 segment_id, u16 block_id) const;

```

[↑ Back to docs](block_index_cppm_docs.md)

### `segment_index_metas_`

```

    std::map<SegmentID, std::unique_ptr<SegmentIndexMeta>> segment_index_metas_;
};
```

[↑ Back to docs](block_index_cppm_docs.md)

### `segment_meta_`

```
    const std::vector<std::unique_ptr<BlockMeta>> &block_map() const;
    std::unique_ptr<SegmentMeta> segment_meta_;

```

[↑ Back to docs](block_index_cppm_docs.md)

### `segment_offset`

```
public:
    SegmentOffset segment_offset() const;
    const std::vector<std::unique_ptr<BlockMeta>> &block_map() const;
```

[↑ Back to docs](block_index_cppm_docs.md)

### `shared_ptr`

```

    void NewInit(const std::shared_ptr<TableMeta> &table_meta);

```

[↑ Back to docs](block_index_cppm_docs.md)

### `size_t`

```

    size_t BlockCount() const;

```

[↑ Back to docs](block_index_cppm_docs.md)

### `software`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](block_index_cppm_docs.md)

### `specific`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](block_index_cppm_docs.md)

### `std`

```

import std;

```

[↑ Back to docs](block_index_cppm_docs.md)

### `string`

```
public:
    std::shared_ptr<NewIndexSnapshot> Insert(const std::string &index_name, std::shared_ptr<TableIndexMeta> table_index_meta);

```

[↑ Back to docs](block_index_cppm_docs.md)

### `struct`

```

export struct NewSegmentSnapshot {
public:
```

[↑ Back to docs](block_index_cppm_docs.md)


## T

### `TableIndexMeta`

```
class NewTxn;
class TableIndexMeta;
class SegmentIndexMeta;
```

[↑ Back to docs](block_index_cppm_docs.md)

### `TableMeta`

```
class DBMeta;
class TableMeta;
class SegmentMeta;
```

[↑ Back to docs](block_index_cppm_docs.md)

### `table_index_meta`

```
public:
    std::vector<std::shared_ptr<TableIndexMeta>> table_index_meta_map_;
    std::shared_ptr<TableMeta> table_meta_;
```

[↑ Back to docs](block_index_cppm_docs.md)

### `table_index_meta_`

```
public:
    std::vector<std::shared_ptr<TableIndexMeta>> table_index_meta_map_;
    std::shared_ptr<TableMeta> table_meta_;
```

[↑ Back to docs](block_index_cppm_docs.md)

### `table_index_meta_map_`

```
public:
    std::vector<std::shared_ptr<TableIndexMeta>> table_index_meta_map_;
    std::shared_ptr<TableMeta> table_meta_;
```

[↑ Back to docs](block_index_cppm_docs.md)

### `table_meta`

```

    void NewInit(const std::shared_ptr<TableMeta> &table_meta);

```

[↑ Back to docs](block_index_cppm_docs.md)

### `table_meta_`

```
    std::vector<std::shared_ptr<TableIndexMeta>> table_index_meta_map_;
    std::shared_ptr<TableMeta> table_meta_;
    std::map<SegmentID, NewSegment...
```

[↑ Back to docs](block_index_cppm_docs.md)

### `the`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](block_index_cppm_docs.md)

### `this`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](block_index_cppm_docs.md)


## U

### `Unless`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](block_index_cppm_docs.md)

### `u16`

```

    BlockMeta *GetBlockMeta(u32 segment_id, u16 block_id) const;

```

[↑ Back to docs](block_index_cppm_docs.md)

### `u32`

```

    BlockMeta *GetBlockMeta(u32 segment_id, u16 block_id) const;

```

[↑ Back to docs](block_index_cppm_docs.md)

### `under`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](block_index_cppm_docs.md)

### `unique_ptr`

```
    SegmentOffset segment_offset() const;
    const std::vector<std::unique_ptr<BlockMeta>> &block_map() const;
    std::unique_ptr<SegmentMeta> segme...
```

[↑ Back to docs](block_index_cppm_docs.md)

### `unordered_map`

```
public:
    std::unordered_map<std::string, std::shared_ptr<NewIndexSnapshot>> new_index_snapshots_;
    std::vector<NewIndexSnapshot *> new_index_sna...
```

[↑ Back to docs](block_index_cppm_docs.md)

### `use`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](block_index_cppm_docs.md)


## V

### `Version`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](block_index_cppm_docs.md)

### `vector`

```
    SegmentOffset segment_offset() const;
    const std::vector<std::unique_ptr<BlockMeta>> &block_map() const;
    std::unique_ptr<SegmentMeta> segme...
```

[↑ Back to docs](block_index_cppm_docs.md)

### `void`

```

    void NewInit(const std::shared_ptr<TableMeta> &table_meta);

```

[↑ Back to docs](block_index_cppm_docs.md)


## W

### `WARRANTIES`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](block_index_cppm_docs.md)

### `WITHOUT`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](block_index_cppm_docs.md)

### `with`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](block_index_cppm_docs.md)

### `writing`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](block_index_cppm_docs.md)

### `www`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](block_index_cppm_docs.md)


## Y

### `You`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](block_index_cppm_docs.md)

### `you`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](block_index_cppm_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
