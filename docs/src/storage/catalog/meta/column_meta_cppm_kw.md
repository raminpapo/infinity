# Keywords Index: column_meta.cppm

**Source:** `src/storage/catalog/meta/column_meta.cppm`
**Total Keywords:** 113

---


## A

### `ANY`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](column_meta_cppm_docs.md)

### `All`

```
// Copyright(C) 2024 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](column_meta_cppm_docs.md)

### `Apache`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](column_meta_cppm_docs.md)

### `agreed`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](column_meta_cppm_docs.md)

### `and`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](column_meta_cppm_docs.md)

### `apache`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](column_meta_cppm_docs.md)

### `applicable`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](column_meta_cppm_docs.md)


## B

### `BASIS`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](column_meta_cppm_docs.md)

### `BlockColumnSnapshotInfo`

```

    std::tuple<std::shared_ptr<BlockColumnSnapshotInfo>, Status> MapMetaToSnapShotInfo();

```

[↑ Back to docs](column_meta_cppm_docs.md)

### `BlockMeta`

```

class BlockMeta;
class KVInstance;
```

[↑ Back to docs](column_meta_cppm_docs.md)

### `BufferObj`

```
class KVInstance;
class BufferObj;

```

[↑ Back to docs](column_meta_cppm_docs.md)

### `block_meta`

```
public:
    ColumnMeta(size_t column_idx, BlockMeta &block_meta);

```

[↑ Back to docs](column_meta_cppm_docs.md)

### `block_meta_`

```

    BlockMeta &block_meta() const { return block_meta_; }

```

[↑ Back to docs](column_meta_cppm_docs.md)


## C

### `CONDITIONS`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](column_meta_cppm_docs.md)

### `ColumnDef`

```

    std::shared_ptr<ColumnDef> get_column_def() const;

```

[↑ Back to docs](column_meta_cppm_docs.md)

### `ColumnID`

```

    Status RestoreFromSnapshot(ColumnID column_id);

```

[↑ Back to docs](column_meta_cppm_docs.md)

### `ColumnMeta`

```

export class ColumnMeta {
public:
```

[↑ Back to docs](column_meta_cppm_docs.md)

### `Copyright`

```
// Copyright(C) 2024 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](column_meta_cppm_docs.md)

### `class`

```

class BlockMeta;
class KVInstance;
```

[↑ Back to docs](column_meta_cppm_docs.md)

### `col_def`

```

    Status InitSet(const std::shared_ptr<ColumnDef> &col_def);

```

[↑ Back to docs](column_meta_cppm_docs.md)

### `column_buffer`

```

    Status GetColumnBuffer(BufferObj *&column_buffer, BufferObj *&outline_buffer);

```

[↑ Back to docs](column_meta_cppm_docs.md)

### `column_buffer_`

```

    BufferObj *column_buffer_ = nullptr;
    BufferObj *outline_buffer_ = nullptr;
```

[↑ Back to docs](column_meta_cppm_docs.md)

### `column_def`

```

import column_def;

```

[↑ Back to docs](column_meta_cppm_docs.md)

### `column_id`

```
public:
    ColumnMeta(size_t column_idx, BlockMeta &block_meta);

```

[↑ Back to docs](column_meta_cppm_docs.md)

### `column_idx`

```
public:
    ColumnMeta(size_t column_idx, BlockMeta &block_meta);

```

[↑ Back to docs](column_meta_cppm_docs.md)

### `column_idx_`

```

    size_t column_idx() const { return column_idx_; }

```

[↑ Back to docs](column_meta_cppm_docs.md)

### `column_meta`

```

export module infinity_core:column_meta;

```

[↑ Back to docs](column_meta_cppm_docs.md)

### `compliance`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](column_meta_cppm_docs.md)

### `const`

```

    KVInstance &kv_instance() const { return kv_instance_; }

```

[↑ Back to docs](column_meta_cppm_docs.md)

### `copy`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](column_meta_cppm_docs.md)


## D

### `distributed`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](column_meta_cppm_docs.md)


## E

### `either`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](column_meta_cppm_docs.md)

### `except`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](column_meta_cppm_docs.md)

### `export`

```

export module infinity_core:column_meta;

```

[↑ Back to docs](column_meta_cppm_docs.md)

### `express`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](column_meta_cppm_docs.md)


## F

### `FilePaths`

```

    Status FilePaths(std::vector<std::string> &paths);

```

[↑ Back to docs](column_meta_cppm_docs.md)

### `file`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](column_meta_cppm_docs.md)

### `for`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](column_meta_cppm_docs.md)


## G

### `GetColumnBuffer`

```

    Status GetColumnBuffer(BufferObj *&column_buffer, BufferObj *&outline_buffer);

```

[↑ Back to docs](column_meta_cppm_docs.md)

### `GetColumnSize`

```

    std::tuple<size_t, Status> GetColumnSize(size_t row_cnt, const std::shared_ptr<ColumnDef> &col_def) const;

```

[↑ Back to docs](column_meta_cppm_docs.md)

### `get_column_def`

```

    std::shared_ptr<ColumnDef> get_column_def() const;

```

[↑ Back to docs](column_meta_cppm_docs.md)

### `governing`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](column_meta_cppm_docs.md)


## H

### `https`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](column_meta_cppm_docs.md)


## I

### `Inc`

```
// Copyright(C) 2024 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](column_meta_cppm_docs.md)

### `InfiniFlow`

```
// Copyright(C) 2024 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](column_meta_cppm_docs.md)

### `InitSet`

```

    Status InitSet(const std::shared_ptr<ColumnDef> &col_def);

```

[↑ Back to docs](column_meta_cppm_docs.md)

### `implied`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](column_meta_cppm_docs.md)

### `import`

```

import :status;
import :new_catalog;
```

[↑ Back to docs](column_meta_cppm_docs.md)

### `infinity`

```

export module infinity_core:column_meta;

```

[↑ Back to docs](column_meta_cppm_docs.md)

### `infinity_core`

```

export module infinity_core:column_meta;

```

[↑ Back to docs](column_meta_cppm_docs.md)


## K

### `KIND`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](column_meta_cppm_docs.md)

### `KVInstance`

```
class BlockMeta;
class KVInstance;
class BufferObj;
```

[↑ Back to docs](column_meta_cppm_docs.md)

### `kv_instance`

```

    KVInstance &kv_instance() const { return kv_instance_; }

```

[↑ Back to docs](column_meta_cppm_docs.md)

### `kv_instance_`

```

    KVInstance &kv_instance() const { return kv_instance_; }

```

[↑ Back to docs](column_meta_cppm_docs.md)


## L

### `LICENSE`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](column_meta_cppm_docs.md)

### `License`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](column_meta_cppm_docs.md)

### `Licensed`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](column_meta_cppm_docs.md)

### `LoadColumnBuffer`

```

    Status LoadColumnBuffer(const ColumnDef *col_def);

```

[↑ Back to docs](column_meta_cppm_docs.md)

### `LoadSet`

```

    Status LoadSet();

```

[↑ Back to docs](column_meta_cppm_docs.md)

### `language`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](column_meta_cppm_docs.md)

### `law`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](column_meta_cppm_docs.md)

### `licenses`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](column_meta_cppm_docs.md)

### `limitations`

```
// See the License for the specific language governing permissions and
// limitations under the License.

```

[↑ Back to docs](column_meta_cppm_docs.md)


## M

### `MapMetaToSnapShotInfo`

```

    std::tuple<std::shared_ptr<BlockColumnSnapshotInfo>, Status> MapMetaToSnapShotInfo();

```

[↑ Back to docs](column_meta_cppm_docs.md)

### `may`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](column_meta_cppm_docs.md)

### `module`

```

export module infinity_core:column_meta;

```

[↑ Back to docs](column_meta_cppm_docs.md)


## N

### `namespace`

```

namespace infinity {

```

[↑ Back to docs](column_meta_cppm_docs.md)

### `new_catalog`

```
import :status;
import :new_catalog;
import :snapshot_info;
```

[↑ Back to docs](column_meta_cppm_docs.md)

### `not`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](column_meta_cppm_docs.md)

### `nullptr`

```

    BufferObj *column_buffer_ = nullptr;
    BufferObj *outline_buffer_ = nullptr;
```

[↑ Back to docs](column_meta_cppm_docs.md)


## O

### `obtain`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](column_meta_cppm_docs.md)

### `org`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](column_meta_cppm_docs.md)

### `outline_buffer`

```

    Status GetColumnBuffer(BufferObj *&column_buffer, BufferObj *&outline_buffer);

```

[↑ Back to docs](column_meta_cppm_docs.md)

### `outline_buffer_`

```
    BufferObj *column_buffer_ = nullptr;
    BufferObj *outline_buffer_ = nullptr;
};
```

[↑ Back to docs](column_meta_cppm_docs.md)


## P

### `paths`

```

    Status FilePaths(std::vector<std::string> &paths);

```

[↑ Back to docs](column_meta_cppm_docs.md)

### `permissions`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](column_meta_cppm_docs.md)

### `private`

```

private:
    Status GetColumnBuffer(BufferObj *&column_buffer, BufferObj *&outline_buffer, const ColumnDef *column_def);
```

[↑ Back to docs](column_meta_cppm_docs.md)

### `public`

```
export class ColumnMeta {
public:
    ColumnMeta(size_t column_idx, BlockMeta &block_meta);
```

[↑ Back to docs](column_meta_cppm_docs.md)


## R

### `RestoreFromSnapshot`

```

    Status RestoreFromSnapshot(ColumnID column_id);

```

[↑ Back to docs](column_meta_cppm_docs.md)

### `RestoreSet`

```

    Status RestoreSet(const ColumnDef *column_def);

```

[↑ Back to docs](column_meta_cppm_docs.md)

### `required`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](column_meta_cppm_docs.md)

### `reserved`

```
// Copyright(C) 2024 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](column_meta_cppm_docs.md)

### `return`

```

    KVInstance &kv_instance() const { return kv_instance_; }

```

[↑ Back to docs](column_meta_cppm_docs.md)

### `rights`

```
// Copyright(C) 2024 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](column_meta_cppm_docs.md)

### `row_cnt`

```

    std::tuple<size_t, Status> GetColumnSize(size_t row_cnt, const std::shared_ptr<ColumnDef> &col_def) const;

```

[↑ Back to docs](column_meta_cppm_docs.md)


## S

### `See`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](column_meta_cppm_docs.md)

### `Status`

```

    Status InitSet(const std::shared_ptr<ColumnDef> &col_def);

```

[↑ Back to docs](column_meta_cppm_docs.md)

### `shared_ptr`

```

    std::shared_ptr<ColumnDef> get_column_def() const;

```

[↑ Back to docs](column_meta_cppm_docs.md)

### `size_t`

```
public:
    ColumnMeta(size_t column_idx, BlockMeta &block_meta);

```

[↑ Back to docs](column_meta_cppm_docs.md)

### `snapshot_info`

```
import :new_catalog;
import :snapshot_info;

```

[↑ Back to docs](column_meta_cppm_docs.md)

### `software`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](column_meta_cppm_docs.md)

### `specific`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](column_meta_cppm_docs.md)

### `status`

```

import :status;
import :new_catalog;
```

[↑ Back to docs](column_meta_cppm_docs.md)

### `std`

```

    std::shared_ptr<ColumnDef> get_column_def() const;

```

[↑ Back to docs](column_meta_cppm_docs.md)

### `string`

```

    Status FilePaths(std::vector<std::string> &paths);

```

[↑ Back to docs](column_meta_cppm_docs.md)


## T

### `the`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](column_meta_cppm_docs.md)

### `this`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](column_meta_cppm_docs.md)

### `tuple`

```

    std::tuple<size_t, Status> GetColumnSize(size_t row_cnt, const std::shared_ptr<ColumnDef> &col_def) const;

```

[↑ Back to docs](column_meta_cppm_docs.md)


## U

### `UninitSet`

```

    Status UninitSet(const ColumnDef *column_def, UsageFlag usage_flag);

```

[↑ Back to docs](column_meta_cppm_docs.md)

### `Unless`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](column_meta_cppm_docs.md)

### `UsageFlag`

```

    Status UninitSet(const ColumnDef *column_def, UsageFlag usage_flag);

```

[↑ Back to docs](column_meta_cppm_docs.md)

### `under`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](column_meta_cppm_docs.md)

### `usage_flag`

```

    Status UninitSet(const ColumnDef *column_def, UsageFlag usage_flag);

```

[↑ Back to docs](column_meta_cppm_docs.md)

### `use`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](column_meta_cppm_docs.md)


## V

### `Version`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](column_meta_cppm_docs.md)

### `vector`

```

    Status FilePaths(std::vector<std::string> &paths);

```

[↑ Back to docs](column_meta_cppm_docs.md)


## W

### `WARRANTIES`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](column_meta_cppm_docs.md)

### `WITHOUT`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](column_meta_cppm_docs.md)

### `with`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](column_meta_cppm_docs.md)

### `writing`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](column_meta_cppm_docs.md)

### `www`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](column_meta_cppm_docs.md)


## Y

### `You`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](column_meta_cppm_docs.md)

### `you`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](column_meta_cppm_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
