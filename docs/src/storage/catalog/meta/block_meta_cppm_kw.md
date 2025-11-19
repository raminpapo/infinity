# Keywords Index: block_meta.cppm

**Source:** `src/storage/catalog/meta/block_meta.cppm`
**Total Keywords:** 139

---


## A

### `ANY`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](block_meta_cppm_docs.md)

### `All`

```
// Copyright(C) 2024 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](block_meta_cppm_docs.md)

### `Apache`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](block_meta_cppm_docs.md)

### `agreed`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](block_meta_cppm_docs.md)

### `and`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](block_meta_cppm_docs.md)

### `apache`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](block_meta_cppm_docs.md)

### `applicable`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](block_meta_cppm_docs.md)


## B

### `BASIS`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](block_meta_cppm_docs.md)

### `BlockColumnInfo`

```

    std::tuple<std::shared_ptr<BlockColumnInfo>, Status> GetBlockColumnInfo(ColumnID column_id);

```

[↑ Back to docs](block_meta_cppm_docs.md)

### `BlockID`

```
public:
    BlockMeta(BlockID block_id, SegmentMeta &segment_meta);

```

[↑ Back to docs](block_meta_cppm_docs.md)

### `BlockInfo`

```

    std::tuple<std::shared_ptr<BlockInfo>, Status> GetBlockInfo();

```

[↑ Back to docs](block_meta_cppm_docs.md)

### `BlockLock`

```
class SegmentMeta;
// struct BlockLock;
class BufferObj;
```

[↑ Back to docs](block_meta_cppm_docs.md)

### `BlockMeta`

```

export class BlockMeta {
public:
```

[↑ Back to docs](block_meta_cppm_docs.md)

### `BlockSnapshotInfo`

```

    std::tuple<std::shared_ptr<BlockSnapshotInfo>, Status> MapMetaToSnapShotInfo();

```

[↑ Back to docs](block_meta_cppm_docs.md)

### `BufferObj`

```
// struct BlockLock;
class BufferObj;
class FastRoughFilter;
```

[↑ Back to docs](block_meta_cppm_docs.md)

### `begin_ts_`

```

    TxnTimeStamp begin_ts_ = 0;
    TxnTimeStamp commit_ts_;
```

[↑ Back to docs](block_meta_cppm_docs.md)

### `block`

```

export module infinity_core:block_meta;

```

[↑ Back to docs](block_meta_cppm_docs.md)

### `block_capacity`

```

    size_t block_capacity() const { return DEFAULT_BLOCK_CAPACITY; }

```

[↑ Back to docs](block_meta_cppm_docs.md)

### `block_dir_`

```

    std::shared_ptr<std::string> block_dir_;
    std::optional<size_t> row_cnt_; // stored in the block version file
```

[↑ Back to docs](block_meta_cppm_docs.md)

### `block_id`

```
public:
    BlockMeta(BlockID block_id, SegmentMeta &segment_meta);

```

[↑ Back to docs](block_meta_cppm_docs.md)

### `block_id_`

```

    BlockID block_id() const { return block_id_; }

```

[↑ Back to docs](block_meta_cppm_docs.md)

### `block_lock`

```

    Status GetBlockLock(std::shared_ptr<BlockLock> &block_lock);

```

[↑ Back to docs](block_meta_cppm_docs.md)

### `block_meta`

```

export module infinity_core:block_meta;

```

[↑ Back to docs](block_meta_cppm_docs.md)


## C

### `CONDITIONS`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](block_meta_cppm_docs.md)

### `ColumnID`

```

    std::tuple<std::shared_ptr<BlockColumnInfo>, Status> GetBlockColumnInfo(ColumnID column_id);

```

[↑ Back to docs](block_meta_cppm_docs.md)

### `Copyright`

```
// Copyright(C) 2024 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](block_meta_cppm_docs.md)

### `checkpoint_ts`

```

    Status LoadSet(TxnTimeStamp checkpoint_ts);

```

[↑ Back to docs](block_meta_cppm_docs.md)

### `class`

```

class KVInstance;
class SegmentMeta;
```

[↑ Back to docs](block_meta_cppm_docs.md)

### `column_id`

```

    std::tuple<std::shared_ptr<BlockColumnInfo>, Status> GetBlockColumnInfo(ColumnID column_id);

```

[↑ Back to docs](block_meta_cppm_docs.md)

### `commit_ts_`

```
    TxnTimeStamp begin_ts_ = 0;
    TxnTimeStamp commit_ts_;
    KVInstance &kv_instance_;
```

[↑ Back to docs](block_meta_cppm_docs.md)

### `compliance`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](block_meta_cppm_docs.md)

### `const`

```

    KVInstance &kv_instance() const { return kv_instance_; }

```

[↑ Back to docs](block_meta_cppm_docs.md)

### `copy`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](block_meta_cppm_docs.md)


## D

### `DEFAULT_BLOCK_CAPACITY`

```

    size_t block_capacity() const { return DEFAULT_BLOCK_CAPACITY; }

```

[↑ Back to docs](block_meta_cppm_docs.md)

### `default_values`

```
import :status;
import :default_values;
import :meta_info;
```

[↑ Back to docs](block_meta_cppm_docs.md)

### `distributed`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](block_meta_cppm_docs.md)


## E

### `either`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](block_meta_cppm_docs.md)

### `except`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](block_meta_cppm_docs.md)

### `export`

```

export module infinity_core:block_meta;

```

[↑ Back to docs](block_meta_cppm_docs.md)

### `express`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](block_meta_cppm_docs.md)


## F

### `FastRoughFilter`

```
class BufferObj;
class FastRoughFilter;

```

[↑ Back to docs](block_meta_cppm_docs.md)

### `FilePaths`

```

    std::vector<std::string> FilePaths();

```

[↑ Back to docs](block_meta_cppm_docs.md)

### `fast_rough_filter`

```

    Status GetFastRoughFilter(std::shared_ptr<FastRoughFilter> &fast_rough_filter);

```

[↑ Back to docs](block_meta_cppm_docs.md)

### `fast_rough_filter_`

```
    BufferObj *version_buffer_ = nullptr;
    std::shared_ptr<FastRoughFilter> fast_rough_filter_;
};
```

[↑ Back to docs](block_meta_cppm_docs.md)

### `file`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](block_meta_cppm_docs.md)

### `for`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](block_meta_cppm_docs.md)


## G

### `GetBlockColumnInfo`

```

    std::tuple<std::shared_ptr<BlockColumnInfo>, Status> GetBlockColumnInfo(ColumnID column_id);

```

[↑ Back to docs](block_meta_cppm_docs.md)

### `GetBlockDir`

```

    std::shared_ptr<std::string> GetBlockDir();

```

[↑ Back to docs](block_meta_cppm_docs.md)

### `GetBlockInfo`

```

    std::tuple<std::shared_ptr<BlockInfo>, Status> GetBlockInfo();

```

[↑ Back to docs](block_meta_cppm_docs.md)

### `GetBlockLock`

```

    Status GetBlockLock(std::shared_ptr<BlockLock> &block_lock);

```

[↑ Back to docs](block_meta_cppm_docs.md)

### `GetBlockTag`

```

    std::string GetBlockTag(const std::string &tag) const;

```

[↑ Back to docs](block_meta_cppm_docs.md)

### `GetCreateTimestampFromKV`

```

    TxnTimeStamp GetCreateTimestampFromKV() const;

```

[↑ Back to docs](block_meta_cppm_docs.md)

### `GetFastRoughFilter`

```

    Status GetFastRoughFilter(std::shared_ptr<FastRoughFilter> &fast_rough_filter);

```

[↑ Back to docs](block_meta_cppm_docs.md)

### `GetRowCnt1`

```

    std::tuple<size_t, Status> GetRowCnt1();

```

[↑ Back to docs](block_meta_cppm_docs.md)

### `GetVersionBuffer`

```

    std::tuple<BufferObj *, Status> GetVersionBuffer();

```

[↑ Back to docs](block_meta_cppm_docs.md)

### `governing`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](block_meta_cppm_docs.md)


## H

### `https`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](block_meta_cppm_docs.md)


## I

### `Inc`

```
// Copyright(C) 2024 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](block_meta_cppm_docs.md)

### `InfiniFlow`

```
// Copyright(C) 2024 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](block_meta_cppm_docs.md)

### `InitSet`

```

    Status InitSet();

```

[↑ Back to docs](block_meta_cppm_docs.md)

### `implied`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](block_meta_cppm_docs.md)

### `import`

```

import :status;
import :default_values;
```

[↑ Back to docs](block_meta_cppm_docs.md)

### `infinity`

```

export module infinity_core:block_meta;

```

[↑ Back to docs](block_meta_cppm_docs.md)

### `infinity_core`

```

export module infinity_core:block_meta;

```

[↑ Back to docs](block_meta_cppm_docs.md)


## K

### `KIND`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](block_meta_cppm_docs.md)

### `KVInstance`

```

class KVInstance;
class SegmentMeta;
```

[↑ Back to docs](block_meta_cppm_docs.md)

### `kv_instance`

```

    KVInstance &kv_instance() const { return kv_instance_; }

```

[↑ Back to docs](block_meta_cppm_docs.md)

### `kv_instance_`

```

    KVInstance &kv_instance() const { return kv_instance_; }

```

[↑ Back to docs](block_meta_cppm_docs.md)


## L

### `LICENSE`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](block_meta_cppm_docs.md)

### `License`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](block_meta_cppm_docs.md)

### `Licensed`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](block_meta_cppm_docs.md)

### `LoadSet`

```

    Status LoadSet(TxnTimeStamp checkpoint_ts);

```

[↑ Back to docs](block_meta_cppm_docs.md)

### `language`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](block_meta_cppm_docs.md)

### `law`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](block_meta_cppm_docs.md)

### `licenses`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](block_meta_cppm_docs.md)

### `limitations`

```
// See the License for the specific language governing permissions and
// limitations under the License.

```

[↑ Back to docs](block_meta_cppm_docs.md)


## M

### `MapMetaToSnapShotInfo`

```

    std::tuple<std::shared_ptr<BlockSnapshotInfo>, Status> MapMetaToSnapShotInfo();

```

[↑ Back to docs](block_meta_cppm_docs.md)

### `may`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](block_meta_cppm_docs.md)

### `meta_info`

```
import :default_values;
import :meta_info;
import :new_catalog;
```

[↑ Back to docs](block_meta_cppm_docs.md)

### `module`

```

export module infinity_core:block_meta;

```

[↑ Back to docs](block_meta_cppm_docs.md)

### `mtx_`

```
private:
    mutable std::mutex mtx_;

```

[↑ Back to docs](block_meta_cppm_docs.md)

### `mutable`

```
private:
    mutable std::mutex mtx_;

```

[↑ Back to docs](block_meta_cppm_docs.md)

### `mutex`

```
private:
    mutable std::mutex mtx_;

```

[↑ Back to docs](block_meta_cppm_docs.md)


## N

### `namespace`

```

namespace infinity {

```

[↑ Back to docs](block_meta_cppm_docs.md)

### `new_catalog`

```
import :meta_info;
import :new_catalog;
import :snapshot_info;
```

[↑ Back to docs](block_meta_cppm_docs.md)

### `not`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](block_meta_cppm_docs.md)

### `nullptr`

```

    BufferObj *version_buffer_ = nullptr;
    std::shared_ptr<FastRoughFilter> fast_rough_filter_;
```

[↑ Back to docs](block_meta_cppm_docs.md)


## O

### `obtain`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](block_meta_cppm_docs.md)

### `optional`

```
    std::shared_ptr<std::string> block_dir_;
    std::optional<size_t> row_cnt_; // stored in the block version file

```

[↑ Back to docs](block_meta_cppm_docs.md)

### `org`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](block_meta_cppm_docs.md)


## P

### `permissions`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](block_meta_cppm_docs.md)

### `private`

```

private:
    mutable std::mutex mtx_;
```

[↑ Back to docs](block_meta_cppm_docs.md)

### `public`

```
export class BlockMeta {
public:
    BlockMeta(BlockID block_id, SegmentMeta &segment_meta);
```

[↑ Back to docs](block_meta_cppm_docs.md)


## R

### `RestoreFromSnapshot`

```

    Status RestoreFromSnapshot();

```

[↑ Back to docs](block_meta_cppm_docs.md)

### `RestoreSet`

```

    Status RestoreSet();

```

[↑ Back to docs](block_meta_cppm_docs.md)

### `RestoreSetFromSnapshot`

```

    Status RestoreSetFromSnapshot();

```

[↑ Back to docs](block_meta_cppm_docs.md)

### `required`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](block_meta_cppm_docs.md)

### `reserved`

```
// Copyright(C) 2024 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](block_meta_cppm_docs.md)

### `return`

```

    KVInstance &kv_instance() const { return kv_instance_; }

```

[↑ Back to docs](block_meta_cppm_docs.md)

### `rights`

```
// Copyright(C) 2024 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](block_meta_cppm_docs.md)

### `row_cnt_`

```
    std::shared_ptr<std::string> block_dir_;
    std::optional<size_t> row_cnt_; // stored in the block version file

```

[↑ Back to docs](block_meta_cppm_docs.md)


## S

### `See`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](block_meta_cppm_docs.md)

### `SegmentMeta`

```
class KVInstance;
class SegmentMeta;
// struct BlockLock;
```

[↑ Back to docs](block_meta_cppm_docs.md)

### `SetFastRoughFilter`

```

    Status SetFastRoughFilter(std::shared_ptr<FastRoughFilter> fast_rough_filter);

```

[↑ Back to docs](block_meta_cppm_docs.md)

### `Status`

```

    Status GetBlockLock(std::shared_ptr<BlockLock> &block_lock);

```

[↑ Back to docs](block_meta_cppm_docs.md)

### `segment_meta`

```
public:
    BlockMeta(BlockID block_id, SegmentMeta &segment_meta);

```

[↑ Back to docs](block_meta_cppm_docs.md)

### `segment_meta_`

```

    SegmentMeta &segment_meta() const { return segment_meta_; }

```

[↑ Back to docs](block_meta_cppm_docs.md)

### `shared_ptr`

```

    std::shared_ptr<std::string> GetBlockDir();

```

[↑ Back to docs](block_meta_cppm_docs.md)

### `size_t`

```

    size_t block_capacity() const { return DEFAULT_BLOCK_CAPACITY; }

```

[↑ Back to docs](block_meta_cppm_docs.md)

### `snapshot_info`

```
import :new_catalog;
import :snapshot_info;

```

[↑ Back to docs](block_meta_cppm_docs.md)

### `software`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](block_meta_cppm_docs.md)

### `specific`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](block_meta_cppm_docs.md)

### `status`

```

import :status;
import :default_values;
```

[↑ Back to docs](block_meta_cppm_docs.md)

### `std`

```

    std::shared_ptr<std::string> GetBlockDir();

```

[↑ Back to docs](block_meta_cppm_docs.md)

### `stored`

```
    std::shared_ptr<std::string> block_dir_;
    std::optional<size_t> row_cnt_; // stored in the block version file

```

[↑ Back to docs](block_meta_cppm_docs.md)

### `string`

```

    std::shared_ptr<std::string> GetBlockDir();

```

[↑ Back to docs](block_meta_cppm_docs.md)

### `struct`

```
class SegmentMeta;
// struct BlockLock;
class BufferObj;
```

[↑ Back to docs](block_meta_cppm_docs.md)


## T

### `TxnTimeStamp`

```

    Status LoadSet(TxnTimeStamp checkpoint_ts);

```

[↑ Back to docs](block_meta_cppm_docs.md)

### `tag`

```

    std::string GetBlockTag(const std::string &tag) const;

```

[↑ Back to docs](block_meta_cppm_docs.md)

### `the`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](block_meta_cppm_docs.md)

### `this`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](block_meta_cppm_docs.md)

### `tuple`

```

    std::tuple<size_t, Status> GetRowCnt1();

```

[↑ Back to docs](block_meta_cppm_docs.md)


## U

### `UninitSet`

```

    Status UninitSet(UsageFlag usage_flag);

```

[↑ Back to docs](block_meta_cppm_docs.md)

### `Unless`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](block_meta_cppm_docs.md)

### `UsageFlag`

```

    Status UninitSet(UsageFlag usage_flag);

```

[↑ Back to docs](block_meta_cppm_docs.md)

### `under`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](block_meta_cppm_docs.md)

### `usage_flag`

```

    Status UninitSet(UsageFlag usage_flag);

```

[↑ Back to docs](block_meta_cppm_docs.md)

### `use`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](block_meta_cppm_docs.md)


## V

### `Version`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](block_meta_cppm_docs.md)

### `vector`

```

    std::vector<std::string> FilePaths();

```

[↑ Back to docs](block_meta_cppm_docs.md)

### `version`

```
    std::shared_ptr<std::string> block_dir_;
    std::optional<size_t> row_cnt_; // stored in the block version file

```

[↑ Back to docs](block_meta_cppm_docs.md)

### `version_buffer_`

```

    BufferObj *version_buffer_ = nullptr;
    std::shared_ptr<FastRoughFilter> fast_rough_filter_;
```

[↑ Back to docs](block_meta_cppm_docs.md)


## W

### `WARRANTIES`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](block_meta_cppm_docs.md)

### `WITHOUT`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](block_meta_cppm_docs.md)

### `with`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](block_meta_cppm_docs.md)

### `writing`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](block_meta_cppm_docs.md)

### `www`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](block_meta_cppm_docs.md)


## Y

### `You`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](block_meta_cppm_docs.md)

### `you`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](block_meta_cppm_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
