# Keywords Index: segment_meta.cppm

**Source:** `src/storage/catalog/meta/segment_meta.cppm`
**Total Keywords:** 155

---


## A

### `ANY`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](segment_meta_cppm_docs.md)

### `AddBlockID1`

```

    std::pair<BlockID, Status> AddBlockID1(TxnTimeStamp commit_ts);
    Status AddBlockWithID(TxnTimeStamp commit_ts, BlockID block_id);
```

[↑ Back to docs](segment_meta_cppm_docs.md)

### `AddBlockWithID`

```
    std::pair<BlockID, Status> AddBlockID1(TxnTimeStamp commit_ts);
    Status AddBlockWithID(TxnTimeStamp commit_ts, BlockID block_id);

```

[↑ Back to docs](segment_meta_cppm_docs.md)

### `All`

```
// Copyright(C) 2024 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](segment_meta_cppm_docs.md)

### `Apache`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](segment_meta_cppm_docs.md)

### `agreed`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](segment_meta_cppm_docs.md)

### `and`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](segment_meta_cppm_docs.md)

### `apache`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](segment_meta_cppm_docs.md)

### `applicable`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](segment_meta_cppm_docs.md)


## B

### `BASIS`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](segment_meta_cppm_docs.md)

### `BlockID`

```

    std::pair<BlockID, Status> AddBlockID1(TxnTimeStamp commit_ts);
    Status AddBlockWithID(TxnTimeStamp commit_ts, BlockID block_id);
```

[↑ Back to docs](segment_meta_cppm_docs.md)

### `begin_ts`

```

    TxnTimeStamp begin_ts() const { return begin_ts_; }
    TxnTimeStamp commit_ts() const { return commit_ts_; }
```

[↑ Back to docs](segment_meta_cppm_docs.md)

### `begin_ts_`

```

    TxnTimeStamp begin_ts() const { return begin_ts_; }
    TxnTimeStamp commit_ts() const { return commit_ts_; }
```

[↑ Back to docs](segment_meta_cppm_docs.md)

### `block_id`

```
    std::pair<BlockID, Status> AddBlockID1(TxnTimeStamp commit_ts);
    Status AddBlockWithID(TxnTimeStamp commit_ts, BlockID block_id);

```

[↑ Back to docs](segment_meta_cppm_docs.md)

### `block_ids1_`

```

    std::optional<std::vector<BlockID>> block_ids1_;
    std::optional<size_t> row_cnt_;
```

[↑ Back to docs](segment_meta_cppm_docs.md)

### `bool`

```

    Status RestoreFromSnapshot(const WalSegmentInfoV2 &segment_info, bool is_link_files = false);

```

[↑ Back to docs](segment_meta_cppm_docs.md)


## C

### `CONDITIONS`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](segment_meta_cppm_docs.md)

### `CommitBlock`

```

    Status CommitBlock(BlockID block_id, TxnTimeStamp commit_ts);

```

[↑ Back to docs](segment_meta_cppm_docs.md)

### `Compacting`

```
    kSealed,
    kCompacting,
    kNoDelete,
```

[↑ Back to docs](segment_meta_cppm_docs.md)

### `Copyright`

```
// Copyright(C) 2024 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](segment_meta_cppm_docs.md)

### `case`

```
    switch (segment_status) {
        case SegmentStatus::kUnsealed:
            return "Unsealed";
```

[↑ Back to docs](segment_meta_cppm_docs.md)

### `check`

```
    SegmentID segment_id_;
    std::optional<std::string> segment_dir_; // TODO: check if it is no longer in use

```

[↑ Back to docs](segment_meta_cppm_docs.md)

### `class`

```

class KVInstance;
class TableMeta;
```

[↑ Back to docs](segment_meta_cppm_docs.md)

### `commit_ts`

```
    TxnTimeStamp begin_ts() const { return begin_ts_; }
    TxnTimeStamp commit_ts() const { return commit_ts_; }

```

[↑ Back to docs](segment_meta_cppm_docs.md)

### `commit_ts_`

```
    TxnTimeStamp begin_ts() const { return begin_ts_; }
    TxnTimeStamp commit_ts() const { return commit_ts_; }

```

[↑ Back to docs](segment_meta_cppm_docs.md)

### `compliance`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](segment_meta_cppm_docs.md)

### `const`

```

    TxnTimeStamp begin_ts() const { return begin_ts_; }
    TxnTimeStamp commit_ts() const { return commit_ts_; }
```

[↑ Back to docs](segment_meta_cppm_docs.md)

### `copy`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](segment_meta_cppm_docs.md)


## D

### `DEFAULT_SEGMENT_CAPACITY`

```

    size_t segment_capacity() const { return DEFAULT_SEGMENT_CAPACITY; }

```

[↑ Back to docs](segment_meta_cppm_docs.md)

### `Deprecated`

```
    kNoDelete,
    kDeprecated,
};
```

[↑ Back to docs](segment_meta_cppm_docs.md)

### `default_values`

```
import :status;
import :default_values;
import :new_catalog;
```

[↑ Back to docs](segment_meta_cppm_docs.md)

### `distributed`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](segment_meta_cppm_docs.md)


## E

### `either`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](segment_meta_cppm_docs.md)

### `enum`

```

export enum class SegmentStatus : u8 {
    kUnsealed,
```

[↑ Back to docs](segment_meta_cppm_docs.md)

### `except`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](segment_meta_cppm_docs.md)

### `export`

```

export module infinity_core:segment_meta;

```

[↑ Back to docs](segment_meta_cppm_docs.md)

### `express`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](segment_meta_cppm_docs.md)


## F

### `FastRoughFilter`

```
export struct SegmentInfo;
class FastRoughFilter;

```

[↑ Back to docs](segment_meta_cppm_docs.md)

### `false`

```

    Status RestoreFromSnapshot(const WalSegmentInfoV2 &segment_info, bool is_link_files = false);

```

[↑ Back to docs](segment_meta_cppm_docs.md)

### `fast_rough_filter`

```

    Status GetFastRoughFilter(std::shared_ptr<FastRoughFilter> &fast_rough_filter);

```

[↑ Back to docs](segment_meta_cppm_docs.md)

### `fast_rough_filter_`

```
    std::optional<TxnTimeStamp> first_delete_ts_;
    std::shared_ptr<FastRoughFilter> fast_rough_filter_;

```

[↑ Back to docs](segment_meta_cppm_docs.md)

### `file`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](segment_meta_cppm_docs.md)

### `first_delete_ts`

```

    Status SetFirstDeleteTS(TxnTimeStamp first_delete_ts);

```

[↑ Back to docs](segment_meta_cppm_docs.md)

### `first_delete_ts_`

```

    std::optional<TxnTimeStamp> first_delete_ts_;
    std::shared_ptr<FastRoughFilter> fast_rough_filter_;
```

[↑ Back to docs](segment_meta_cppm_docs.md)

### `for`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](segment_meta_cppm_docs.md)


## G

### `GetBlockIDs1`

```

    std::tuple<std::vector<BlockID> *, Status> GetBlockIDs1();
    std::tuple<std::vector<BlockID> *, Status> GetBlockIDs1(TxnTimeStamp commit_ts);
```

[↑ Back to docs](segment_meta_cppm_docs.md)

### `GetCreateTimestampFromKV`

```

    TxnTimeStamp GetCreateTimestampFromKV() const;

```

[↑ Back to docs](segment_meta_cppm_docs.md)

### `GetFastRoughFilter`

```

    Status GetFastRoughFilter(std::shared_ptr<FastRoughFilter> &fast_rough_filter);

```

[↑ Back to docs](segment_meta_cppm_docs.md)

### `GetFirstDeleteTS`

```

    Status GetFirstDeleteTS(TxnTimeStamp &first_delete_ts);

```

[↑ Back to docs](segment_meta_cppm_docs.md)

### `GetRowCnt1`

```

    std::tuple<size_t, Status> GetRowCnt1();

```

[↑ Back to docs](segment_meta_cppm_docs.md)

### `GetSegmentInfo`

```

    std::tuple<std::shared_ptr<SegmentInfo>, Status> GetSegmentInfo();

```

[↑ Back to docs](segment_meta_cppm_docs.md)

### `GetSegmentTag`

```

    std::string GetSegmentTag(const std::string &tag) const;

```

[↑ Back to docs](segment_meta_cppm_docs.md)

### `governing`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](segment_meta_cppm_docs.md)


## H

### `https`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](segment_meta_cppm_docs.md)


## I

### `Inc`

```
// Copyright(C) 2024 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](segment_meta_cppm_docs.md)

### `InfiniFlow`

```
// Copyright(C) 2024 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](segment_meta_cppm_docs.md)

### `Init`

```

    Status InitSet();

```

[↑ Back to docs](segment_meta_cppm_docs.md)

### `InitSet`

```

    Status InitSet();

```

[↑ Back to docs](segment_meta_cppm_docs.md)

### `implied`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](segment_meta_cppm_docs.md)

### `import`

```

import :status;
import :default_values;
```

[↑ Back to docs](segment_meta_cppm_docs.md)

### `infinity`

```

export module infinity_core:segment_meta;

```

[↑ Back to docs](segment_meta_cppm_docs.md)

### `infinity_core`

```

export module infinity_core:segment_meta;

```

[↑ Back to docs](segment_meta_cppm_docs.md)

### `is_link_files`

```

    Status RestoreFromSnapshot(const WalSegmentInfoV2 &segment_info, bool is_link_files = false);

```

[↑ Back to docs](segment_meta_cppm_docs.md)


## K

### `KIND`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](segment_meta_cppm_docs.md)

### `KVInstance`

```

class KVInstance;
class TableMeta;
```

[↑ Back to docs](segment_meta_cppm_docs.md)

### `kv_instance`

```

    KVInstance &kv_instance() { return kv_instance_; }

```

[↑ Back to docs](segment_meta_cppm_docs.md)

### `kv_instance_`

```

    KVInstance &kv_instance() { return kv_instance_; }

```

[↑ Back to docs](segment_meta_cppm_docs.md)


## L

### `LICENSE`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](segment_meta_cppm_docs.md)

### `License`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](segment_meta_cppm_docs.md)

### `Licensed`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](segment_meta_cppm_docs.md)

### `LoadFirstDeleteTS`

```
private:
    Status LoadFirstDeleteTS();

```

[↑ Back to docs](segment_meta_cppm_docs.md)

### `language`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](segment_meta_cppm_docs.md)

### `law`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](segment_meta_cppm_docs.md)

### `licenses`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](segment_meta_cppm_docs.md)

### `limitations`

```
// See the License for the specific language governing permissions and
// limitations under the License.

```

[↑ Back to docs](segment_meta_cppm_docs.md)

### `longer`

```
    SegmentID segment_id_;
    std::optional<std::string> segment_dir_; // TODO: check if it is no longer in use

```

[↑ Back to docs](segment_meta_cppm_docs.md)


## M

### `MapMetaToSnapShotInfo`

```

    std::tuple<std::shared_ptr<SegmentSnapshotInfo>, Status> MapMetaToSnapShotInfo();

```

[↑ Back to docs](segment_meta_cppm_docs.md)

### `may`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](segment_meta_cppm_docs.md)

### `module`

```

export module infinity_core:segment_meta;

```

[↑ Back to docs](segment_meta_cppm_docs.md)

### `mtx_`

```

    std::mutex mtx_;
};
```

[↑ Back to docs](segment_meta_cppm_docs.md)

### `mutex`

```

    std::mutex mtx_;
};
```

[↑ Back to docs](segment_meta_cppm_docs.md)


## N

### `New`

```

    // New
    Status Init();
```

[↑ Back to docs](segment_meta_cppm_docs.md)

### `NoDelete`

```
    kCompacting,
    kNoDelete,
    kDeprecated,
```

[↑ Back to docs](segment_meta_cppm_docs.md)

### `namespace`

```

namespace infinity {

```

[↑ Back to docs](segment_meta_cppm_docs.md)

### `new_catalog`

```
import :default_values;
import :new_catalog;
import :snapshot_info;
```

[↑ Back to docs](segment_meta_cppm_docs.md)

### `not`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](segment_meta_cppm_docs.md)


## O

### `obtain`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](segment_meta_cppm_docs.md)

### `optional`

```
    SegmentID segment_id_;
    std::optional<std::string> segment_dir_; // TODO: check if it is no longer in use

```

[↑ Back to docs](segment_meta_cppm_docs.md)

### `org`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](segment_meta_cppm_docs.md)


## P

### `pair`

```

    std::pair<BlockID, Status> AddBlockID1(TxnTimeStamp commit_ts);
    Status AddBlockWithID(TxnTimeStamp commit_ts, BlockID block_id);
```

[↑ Back to docs](segment_meta_cppm_docs.md)

### `permissions`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](segment_meta_cppm_docs.md)

### `private`

```

private:
    Status LoadFirstDeleteTS();
```

[↑ Back to docs](segment_meta_cppm_docs.md)

### `public`

```
export class SegmentMeta {
public:
    SegmentMeta(SegmentID segment_id, TableMeta &table_meta);
```

[↑ Back to docs](segment_meta_cppm_docs.md)


## R

### `RestoreFromSnapshot`

```

    Status RestoreFromSnapshot(const WalSegmentInfoV2 &segment_info, bool is_link_files = false);

```

[↑ Back to docs](segment_meta_cppm_docs.md)

### `RestoreSet`

```

    Status RestoreSet();

```

[↑ Back to docs](segment_meta_cppm_docs.md)

### `required`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](segment_meta_cppm_docs.md)

### `reserved`

```
// Copyright(C) 2024 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](segment_meta_cppm_docs.md)

### `return`

```
        case SegmentStatus::kUnsealed:
            return "Unsealed";
        case SegmentStatus::kSealed:
```

[↑ Back to docs](segment_meta_cppm_docs.md)

### `rights`

```
// Copyright(C) 2024 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](segment_meta_cppm_docs.md)

### `row_cnt_`

```
    std::optional<std::vector<BlockID>> block_ids1_;
    std::optional<size_t> row_cnt_;

```

[↑ Back to docs](segment_meta_cppm_docs.md)


## S

### `Sealed`

```
    kUnsealed,
    kSealed,
    kCompacting,
```

[↑ Back to docs](segment_meta_cppm_docs.md)

### `See`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](segment_meta_cppm_docs.md)

### `SegmentID`

```
public:
    SegmentMeta(SegmentID segment_id, TableMeta &table_meta);

```

[↑ Back to docs](segment_meta_cppm_docs.md)

### `SegmentInfo`

```
class TableMeta;
export struct SegmentInfo;
class FastRoughFilter;
```

[↑ Back to docs](segment_meta_cppm_docs.md)

### `SegmentMeta`

```

export class SegmentMeta {
public:
```

[↑ Back to docs](segment_meta_cppm_docs.md)

### `SegmentSnapshotInfo`

```

    std::tuple<std::shared_ptr<SegmentSnapshotInfo>, Status> MapMetaToSnapShotInfo();

```

[↑ Back to docs](segment_meta_cppm_docs.md)

### `SegmentStatus`

```

export enum class SegmentStatus : u8 {
    kUnsealed,
```

[↑ Back to docs](segment_meta_cppm_docs.md)

### `SetFastRoughFilter`

```

    Status SetFastRoughFilter(std::shared_ptr<FastRoughFilter> fast_rough_filter);

```

[↑ Back to docs](segment_meta_cppm_docs.md)

### `SetFirstDeleteTS`

```

    Status SetFirstDeleteTS(TxnTimeStamp first_delete_ts);

```

[↑ Back to docs](segment_meta_cppm_docs.md)

### `Status`

```

export enum class SegmentStatus : u8 {
    kUnsealed,
```

[↑ Back to docs](segment_meta_cppm_docs.md)

### `segment_capacity`

```

    size_t segment_capacity() const { return DEFAULT_SEGMENT_CAPACITY; }

```

[↑ Back to docs](segment_meta_cppm_docs.md)

### `segment_dir_`

```
    SegmentID segment_id_;
    std::optional<std::string> segment_dir_; // TODO: check if it is no longer in use

```

[↑ Back to docs](segment_meta_cppm_docs.md)

### `segment_id`

```
public:
    SegmentMeta(SegmentID segment_id, TableMeta &table_meta);

```

[↑ Back to docs](segment_meta_cppm_docs.md)

### `segment_id_`

```

    SegmentID segment_id() const { return segment_id_; }

```

[↑ Back to docs](segment_meta_cppm_docs.md)

### `segment_info`

```

    Status RestoreFromSnapshot(const WalSegmentInfoV2 &segment_info, bool is_link_files = false);

```

[↑ Back to docs](segment_meta_cppm_docs.md)

### `segment_meta`

```

export module infinity_core:segment_meta;

```

[↑ Back to docs](segment_meta_cppm_docs.md)

### `segment_status`

```

export std::string ToString(SegmentStatus segment_status) {
    switch (segment_status) {
```

[↑ Back to docs](segment_meta_cppm_docs.md)

### `shared_ptr`

```

    std::tuple<std::shared_ptr<SegmentInfo>, Status> GetSegmentInfo();

```

[↑ Back to docs](segment_meta_cppm_docs.md)

### `size_t`

```

    size_t segment_capacity() const { return DEFAULT_SEGMENT_CAPACITY; }

```

[↑ Back to docs](segment_meta_cppm_docs.md)

### `snapshot_info`

```
import :new_catalog;
import :snapshot_info;
import :wal_entry;
```

[↑ Back to docs](segment_meta_cppm_docs.md)

### `software`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](segment_meta_cppm_docs.md)

### `specific`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](segment_meta_cppm_docs.md)

### `status`

```

import :status;
import :default_values;
```

[↑ Back to docs](segment_meta_cppm_docs.md)

### `std`

```

export std::string ToString(SegmentStatus segment_status) {
    switch (segment_status) {
```

[↑ Back to docs](segment_meta_cppm_docs.md)

### `string`

```

export std::string ToString(SegmentStatus segment_status) {
    switch (segment_status) {
```

[↑ Back to docs](segment_meta_cppm_docs.md)

### `struct`

```
class TableMeta;
export struct SegmentInfo;
class FastRoughFilter;
```

[↑ Back to docs](segment_meta_cppm_docs.md)

### `switch`

```
export std::string ToString(SegmentStatus segment_status) {
    switch (segment_status) {
        case SegmentStatus::kUnsealed:
```

[↑ Back to docs](segment_meta_cppm_docs.md)


## T

### `TODO`

```
    SegmentID segment_id_;
    std::optional<std::string> segment_dir_; // TODO: check if it is no longer in use

```

[↑ Back to docs](segment_meta_cppm_docs.md)

### `TableMeta`

```
class KVInstance;
class TableMeta;
export struct SegmentInfo;
```

[↑ Back to docs](segment_meta_cppm_docs.md)

### `ToString`

```

export std::string ToString(SegmentStatus segment_status) {
    switch (segment_status) {
```

[↑ Back to docs](segment_meta_cppm_docs.md)

### `TxnTimeStamp`

```

    TxnTimeStamp begin_ts() const { return begin_ts_; }
    TxnTimeStamp commit_ts() const { return commit_ts_; }
```

[↑ Back to docs](segment_meta_cppm_docs.md)

### `table_meta`

```
public:
    SegmentMeta(SegmentID segment_id, TableMeta &table_meta);

```

[↑ Back to docs](segment_meta_cppm_docs.md)

### `table_meta_`

```

    TableMeta &table_meta() { return table_meta_; }

```

[↑ Back to docs](segment_meta_cppm_docs.md)

### `tag`

```

    std::string GetSegmentTag(const std::string &tag) const;

```

[↑ Back to docs](segment_meta_cppm_docs.md)

### `the`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](segment_meta_cppm_docs.md)

### `this`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](segment_meta_cppm_docs.md)

### `tuple`

```

    std::tuple<std::vector<BlockID> *, Status> GetBlockIDs1();
    std::tuple<std::vector<BlockID> *, Status> GetBlockIDs1(TxnTimeStamp commit_ts);
```

[↑ Back to docs](segment_meta_cppm_docs.md)


## U

### `UninitSet`

```

    // Status UninitSet(UsageFlag usage_flag);

```

[↑ Back to docs](segment_meta_cppm_docs.md)

### `Unless`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](segment_meta_cppm_docs.md)

### `Unsealed`

```
export enum class SegmentStatus : u8 {
    kUnsealed,
    kSealed,
```

[↑ Back to docs](segment_meta_cppm_docs.md)

### `UsageFlag`

```

    // Status UninitSet(UsageFlag usage_flag);

```

[↑ Back to docs](segment_meta_cppm_docs.md)

### `under`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](segment_meta_cppm_docs.md)

### `usage_flag`

```

    // Status UninitSet(UsageFlag usage_flag);

```

[↑ Back to docs](segment_meta_cppm_docs.md)

### `use`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](segment_meta_cppm_docs.md)


## V

### `Version`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](segment_meta_cppm_docs.md)

### `vector`

```

    std::tuple<std::vector<BlockID> *, Status> GetBlockIDs1();
    std::tuple<std::vector<BlockID> *, Status> GetBlockIDs1(TxnTimeStamp commit_ts);
```

[↑ Back to docs](segment_meta_cppm_docs.md)


## W

### `WARRANTIES`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](segment_meta_cppm_docs.md)

### `WITHOUT`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](segment_meta_cppm_docs.md)

### `WalSegmentInfoV2`

```

    Status RestoreFromSnapshot(const WalSegmentInfoV2 &segment_info, bool is_link_files = false);

```

[↑ Back to docs](segment_meta_cppm_docs.md)

### `wal_entry`

```
import :snapshot_info;
import :wal_entry;

```

[↑ Back to docs](segment_meta_cppm_docs.md)

### `with`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](segment_meta_cppm_docs.md)

### `writing`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](segment_meta_cppm_docs.md)

### `www`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](segment_meta_cppm_docs.md)


## Y

### `You`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](segment_meta_cppm_docs.md)

### `you`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](segment_meta_cppm_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
