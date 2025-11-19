# Keywords Index: segment_index_meta.cppm

**Source:** `src/storage/catalog/meta/segment_index_meta.cppm`
**Total Keywords:** 135

---


## A

### `ANY`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](segment_index_meta_cppm_docs.md)

### `AddChunkIndexID1`

```

    Status AddChunkIndexID1(ChunkID chunk_id, NewTxn *new_txn);

```

[↑ Back to docs](segment_index_meta_cppm_docs.md)

### `All`

```
// Copyright(C) 2024 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](segment_index_meta_cppm_docs.md)

### `Apache`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](segment_index_meta_cppm_docs.md)

### `agreed`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](segment_index_meta_cppm_docs.md)

### `and`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](segment_index_meta_cppm_docs.md)

### `apache`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](segment_index_meta_cppm_docs.md)

### `applicable`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](segment_index_meta_cppm_docs.md)


## B

### `BASIS`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](segment_index_meta_cppm_docs.md)

### `begin_ts_`

```

    TxnTimeStamp begin_ts_;
    TxnTimeStamp commit_ts_;
```

[↑ Back to docs](segment_index_meta_cppm_docs.md)

### `bool`

```

    std::shared_ptr<MemIndex> GetMemIndex(bool for_update = false);
    std::shared_ptr<MemIndex> PopMemIndex();
```

[↑ Back to docs](segment_index_meta_cppm_docs.md)


## C

### `CONDITIONS`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](segment_index_meta_cppm_docs.md)

### `ChunkID`

```

    Status GetNextChunkID(ChunkID &chunk_id);
    Status SetNextChunkID(ChunkID chunk_id);
```

[↑ Back to docs](segment_index_meta_cppm_docs.md)

### `Copyright`

```
// Copyright(C) 2024 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](segment_index_meta_cppm_docs.md)

### `chunk_id`

```

    Status GetNextChunkID(ChunkID &chunk_id);
    Status SetNextChunkID(ChunkID chunk_id);
```

[↑ Back to docs](segment_index_meta_cppm_docs.md)

### `chunk_ids`

```

    Status SetChunkIDs(const std::vector<ChunkID> &chunk_ids);

```

[↑ Back to docs](segment_index_meta_cppm_docs.md)

### `chunk_ids_`

```

    std::optional<std::vector<ChunkID>> chunk_ids_{};
    std::optional<ChunkID> next_chunk_id_{};
```

[↑ Back to docs](segment_index_meta_cppm_docs.md)

### `class`

```

class KVInstance;
class TableIndexMeta;
```

[↑ Back to docs](segment_index_meta_cppm_docs.md)

### `commit_ts_`

```
    TxnTimeStamp begin_ts_;
    TxnTimeStamp commit_ts_;
    KVInstance &kv_instance_;
```

[↑ Back to docs](segment_index_meta_cppm_docs.md)

### `compliance`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](segment_index_meta_cppm_docs.md)

### `const`

```

    SegmentID segment_id() const { return segment_id_; }

```

[↑ Back to docs](segment_index_meta_cppm_docs.md)

### `copy`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](segment_index_meta_cppm_docs.md)


## D

### `distributed`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](segment_index_meta_cppm_docs.md)


## E

### `either`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](segment_index_meta_cppm_docs.md)

### `except`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](segment_index_meta_cppm_docs.md)

### `export`

```

export module infinity_core:segment_index_meta;

```

[↑ Back to docs](segment_index_meta_cppm_docs.md)

### `express`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](segment_index_meta_cppm_docs.md)


## F

### `false`

```

    std::shared_ptr<MemIndex> GetMemIndex(bool for_update = false);
    std::shared_ptr<MemIndex> PopMemIndex();
```

[↑ Back to docs](segment_index_meta_cppm_docs.md)

### `file`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](segment_index_meta_cppm_docs.md)

### `for`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](segment_index_meta_cppm_docs.md)

### `for_update`

```

    std::shared_ptr<MemIndex> GetMemIndex(bool for_update = false);
    std::shared_ptr<MemIndex> PopMemIndex();
```

[↑ Back to docs](segment_index_meta_cppm_docs.md)

### `ft_info_`

```

    std::shared_ptr<SegmentIndexFtInfo> ft_info_{};
};
```

[↑ Back to docs](segment_index_meta_cppm_docs.md)


## G

### `GetAndSetNextChunkID`

```
    Status SetNextChunkID(ChunkID chunk_id);
    std::tuple<ChunkID, Status> GetAndSetNextChunkID();

```

[↑ Back to docs](segment_index_meta_cppm_docs.md)

### `GetChunkIDs1`

```

    std::tuple<std::vector<ChunkID> *, Status> GetChunkIDs1();

```

[↑ Back to docs](segment_index_meta_cppm_docs.md)

### `GetMemIndex`

```

    std::shared_ptr<MemIndex> GetMemIndex(bool for_update = false);
    std::shared_ptr<MemIndex> PopMemIndex();
```

[↑ Back to docs](segment_index_meta_cppm_docs.md)

### `GetNextChunkID`

```

    Status GetNextChunkID(ChunkID &chunk_id);
    Status SetNextChunkID(ChunkID chunk_id);
```

[↑ Back to docs](segment_index_meta_cppm_docs.md)

### `GetSegmentIndexDir`

```

    std::shared_ptr<std::string> GetSegmentIndexDir() const;

```

[↑ Back to docs](segment_index_meta_cppm_docs.md)

### `GetSegmentIndexInfo`

```

    std::shared_ptr<SegmentIndexInfo> GetSegmentIndexInfo();

```

[↑ Back to docs](segment_index_meta_cppm_docs.md)

### `GetSegmentIndexTag`

```

    std::string GetSegmentIndexTag(const std::string &tag);

```

[↑ Back to docs](segment_index_meta_cppm_docs.md)

### `governing`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](segment_index_meta_cppm_docs.md)


## H

### `https`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](segment_index_meta_cppm_docs.md)


## I

### `Inc`

```
// Copyright(C) 2024 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](segment_index_meta_cppm_docs.md)

### `InfiniFlow`

```
// Copyright(C) 2024 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](segment_index_meta_cppm_docs.md)

### `InitSet1`

```

    Status InitSet1();

```

[↑ Back to docs](segment_index_meta_cppm_docs.md)

### `implied`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](segment_index_meta_cppm_docs.md)

### `import`

```

import :status;
import :meta_info;
```

[↑ Back to docs](segment_index_meta_cppm_docs.md)

### `infinity`

```

export module infinity_core:segment_index_meta;

```

[↑ Back to docs](segment_index_meta_cppm_docs.md)

### `infinity_core`

```

export module infinity_core:segment_index_meta;

```

[↑ Back to docs](segment_index_meta_cppm_docs.md)


## K

### `KIND`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](segment_index_meta_cppm_docs.md)

### `KVInstance`

```

class KVInstance;
class TableIndexMeta;
```

[↑ Back to docs](segment_index_meta_cppm_docs.md)

### `kv_instance`

```

    KVInstance &kv_instance() const { return kv_instance_; }

```

[↑ Back to docs](segment_index_meta_cppm_docs.md)

### `kv_instance_`

```

    KVInstance &kv_instance() const { return kv_instance_; }

```

[↑ Back to docs](segment_index_meta_cppm_docs.md)


## L

### `LICENSE`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](segment_index_meta_cppm_docs.md)

### `License`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](segment_index_meta_cppm_docs.md)

### `Licensed`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](segment_index_meta_cppm_docs.md)

### `LoadChunkIDs1`

```
private:
    Status LoadChunkIDs1();

```

[↑ Back to docs](segment_index_meta_cppm_docs.md)

### `LoadFtInfo`

```

    Status LoadFtInfo();

```

[↑ Back to docs](segment_index_meta_cppm_docs.md)

### `LoadNextChunkID`

```

    Status LoadNextChunkID();

```

[↑ Back to docs](segment_index_meta_cppm_docs.md)

### `LoadSet`

```

    Status LoadSet();

```

[↑ Back to docs](segment_index_meta_cppm_docs.md)

### `language`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](segment_index_meta_cppm_docs.md)

### `law`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](segment_index_meta_cppm_docs.md)

### `licenses`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](segment_index_meta_cppm_docs.md)

### `limitations`

```
// See the License for the specific language governing permissions and
// limitations under the License.

```

[↑ Back to docs](segment_index_meta_cppm_docs.md)


## M

### `MapMetaToSnapShotInfo`

```

    std::tuple<std::shared_ptr<SegmentIndexSnapshotInfo>, Status> MapMetaToSnapShotInfo();

```

[↑ Back to docs](segment_index_meta_cppm_docs.md)

### `MemIndex`

```
class TableIndexMeta;
struct MemIndex;
// struct SegmentIndexFtInfo;
```

[↑ Back to docs](segment_index_meta_cppm_docs.md)

### `may`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](segment_index_meta_cppm_docs.md)

### `meta_info`

```
import :status;
import :meta_info;
import :new_catalog;
```

[↑ Back to docs](segment_index_meta_cppm_docs.md)

### `module`

```

export module infinity_core:segment_index_meta;

```

[↑ Back to docs](segment_index_meta_cppm_docs.md)

### `mtx_`

```
private:
    mutable std::mutex mtx_;

```

[↑ Back to docs](segment_index_meta_cppm_docs.md)

### `mutable`

```
private:
    mutable std::mutex mtx_;

```

[↑ Back to docs](segment_index_meta_cppm_docs.md)

### `mutex`

```
private:
    mutable std::mutex mtx_;

```

[↑ Back to docs](segment_index_meta_cppm_docs.md)


## N

### `NewTxn`

```
// struct SegmentIndexFtInfo;
class NewTxn;

```

[↑ Back to docs](segment_index_meta_cppm_docs.md)

### `namespace`

```

namespace infinity {

```

[↑ Back to docs](segment_index_meta_cppm_docs.md)

### `new_catalog`

```
import :meta_info;
import :new_catalog;
import :snapshot_info;
```

[↑ Back to docs](segment_index_meta_cppm_docs.md)

### `new_txn`

```

    Status AddChunkIndexID1(ChunkID chunk_id, NewTxn *new_txn);

```

[↑ Back to docs](segment_index_meta_cppm_docs.md)

### `next_chunk_id`

```

    Status RestoreSet(const ChunkID &next_chunk_id);

```

[↑ Back to docs](segment_index_meta_cppm_docs.md)

### `next_chunk_id_`

```
    std::optional<std::vector<ChunkID>> chunk_ids_{};
    std::optional<ChunkID> next_chunk_id_{};

```

[↑ Back to docs](segment_index_meta_cppm_docs.md)

### `not`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](segment_index_meta_cppm_docs.md)


## O

### `obtain`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](segment_index_meta_cppm_docs.md)

### `optional`

```

    std::optional<std::vector<ChunkID>> chunk_ids_{};
    std::optional<ChunkID> next_chunk_id_{};
```

[↑ Back to docs](segment_index_meta_cppm_docs.md)

### `org`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](segment_index_meta_cppm_docs.md)


## P

### `PopMemIndex`

```
    std::shared_ptr<MemIndex> GetMemIndex(bool for_update = false);
    std::shared_ptr<MemIndex> PopMemIndex();

```

[↑ Back to docs](segment_index_meta_cppm_docs.md)

### `permissions`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](segment_index_meta_cppm_docs.md)

### `private`

```

private:
    Status LoadChunkIDs1();
```

[↑ Back to docs](segment_index_meta_cppm_docs.md)

### `public`

```
export class SegmentIndexMeta {
public:
    SegmentIndexMeta(SegmentID segment_id, TableIndexMeta &table_index_meta);
```

[↑ Back to docs](segment_index_meta_cppm_docs.md)


## R

### `RemoveChunkIDs`

```

    Status RemoveChunkIDs(const std::vector<ChunkID> &chunk_ids);

```

[↑ Back to docs](segment_index_meta_cppm_docs.md)

### `RestoreSet`

```

    Status RestoreSet(const ChunkID &next_chunk_id);

```

[↑ Back to docs](segment_index_meta_cppm_docs.md)

### `required`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](segment_index_meta_cppm_docs.md)

### `reserved`

```
// Copyright(C) 2024 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](segment_index_meta_cppm_docs.md)

### `return`

```

    SegmentID segment_id() const { return segment_id_; }

```

[↑ Back to docs](segment_index_meta_cppm_docs.md)

### `rights`

```
// Copyright(C) 2024 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](segment_index_meta_cppm_docs.md)


## S

### `See`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](segment_index_meta_cppm_docs.md)

### `SegmentID`

```
public:
    SegmentIndexMeta(SegmentID segment_id, TableIndexMeta &table_index_meta);

```

[↑ Back to docs](segment_index_meta_cppm_docs.md)

### `SegmentIndexFtInfo`

```
struct MemIndex;
// struct SegmentIndexFtInfo;
class NewTxn;
```

[↑ Back to docs](segment_index_meta_cppm_docs.md)

### `SegmentIndexInfo`

```

    std::shared_ptr<SegmentIndexInfo> GetSegmentIndexInfo();

```

[↑ Back to docs](segment_index_meta_cppm_docs.md)

### `SegmentIndexMeta`

```

export class SegmentIndexMeta {
public:
```

[↑ Back to docs](segment_index_meta_cppm_docs.md)

### `SegmentIndexSnapshotInfo`

```

    std::tuple<std::shared_ptr<SegmentIndexSnapshotInfo>, Status> MapMetaToSnapShotInfo();

```

[↑ Back to docs](segment_index_meta_cppm_docs.md)

### `SetChunkIDs`

```

    Status SetChunkIDs(const std::vector<ChunkID> &chunk_ids);

```

[↑ Back to docs](segment_index_meta_cppm_docs.md)

### `SetNextChunkID`

```
    Status GetNextChunkID(ChunkID &chunk_id);
    Status SetNextChunkID(ChunkID chunk_id);
    std::tuple<ChunkID, Status> GetAndSetNextChunkID();
```

[↑ Back to docs](segment_index_meta_cppm_docs.md)

### `Status`

```

    Status GetNextChunkID(ChunkID &chunk_id);
    Status SetNextChunkID(ChunkID chunk_id);
```

[↑ Back to docs](segment_index_meta_cppm_docs.md)

### `segment_id`

```
public:
    SegmentIndexMeta(SegmentID segment_id, TableIndexMeta &table_index_meta);

```

[↑ Back to docs](segment_index_meta_cppm_docs.md)

### `segment_id_`

```

    SegmentID segment_id() const { return segment_id_; }

```

[↑ Back to docs](segment_index_meta_cppm_docs.md)

### `segment_index_meta`

```

export module infinity_core:segment_index_meta;

```

[↑ Back to docs](segment_index_meta_cppm_docs.md)

### `shared_ptr`

```

    std::shared_ptr<MemIndex> GetMemIndex(bool for_update = false);
    std::shared_ptr<MemIndex> PopMemIndex();
```

[↑ Back to docs](segment_index_meta_cppm_docs.md)

### `snapshot_info`

```
import :new_catalog;
import :snapshot_info;

```

[↑ Back to docs](segment_index_meta_cppm_docs.md)

### `software`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](segment_index_meta_cppm_docs.md)

### `specific`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](segment_index_meta_cppm_docs.md)

### `status`

```

import :status;
import :meta_info;
```

[↑ Back to docs](segment_index_meta_cppm_docs.md)

### `std`

```
    Status SetNextChunkID(ChunkID chunk_id);
    std::tuple<ChunkID, Status> GetAndSetNextChunkID();

```

[↑ Back to docs](segment_index_meta_cppm_docs.md)

### `string`

```

    std::shared_ptr<std::string> GetSegmentIndexDir() const;

```

[↑ Back to docs](segment_index_meta_cppm_docs.md)

### `struct`

```
class TableIndexMeta;
struct MemIndex;
// struct SegmentIndexFtInfo;
```

[↑ Back to docs](segment_index_meta_cppm_docs.md)


## T

### `TableIndexMeta`

```
class KVInstance;
class TableIndexMeta;
struct MemIndex;
```

[↑ Back to docs](segment_index_meta_cppm_docs.md)

### `TxnTimeStamp`

```

    TxnTimeStamp begin_ts_;
    TxnTimeStamp commit_ts_;
```

[↑ Back to docs](segment_index_meta_cppm_docs.md)

### `table_index_meta`

```
public:
    SegmentIndexMeta(SegmentID segment_id, TableIndexMeta &table_index_meta);

```

[↑ Back to docs](segment_index_meta_cppm_docs.md)

### `table_index_meta_`

```

    TableIndexMeta &table_index_meta() const { return table_index_meta_; }

```

[↑ Back to docs](segment_index_meta_cppm_docs.md)

### `tag`

```

    std::string GetSegmentIndexTag(const std::string &tag);

```

[↑ Back to docs](segment_index_meta_cppm_docs.md)

### `the`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](segment_index_meta_cppm_docs.md)

### `third_party`

```

import third_party;

```

[↑ Back to docs](segment_index_meta_cppm_docs.md)

### `this`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](segment_index_meta_cppm_docs.md)

### `tuple`

```
    Status SetNextChunkID(ChunkID chunk_id);
    std::tuple<ChunkID, Status> GetAndSetNextChunkID();

```

[↑ Back to docs](segment_index_meta_cppm_docs.md)


## U

### `UninitSet1`

```

    Status UninitSet1(UsageFlag usage_flag);

```

[↑ Back to docs](segment_index_meta_cppm_docs.md)

### `Unless`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](segment_index_meta_cppm_docs.md)

### `UsageFlag`

```

    Status UninitSet1(UsageFlag usage_flag);

```

[↑ Back to docs](segment_index_meta_cppm_docs.md)

### `under`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](segment_index_meta_cppm_docs.md)

### `usage_flag`

```

    Status UninitSet1(UsageFlag usage_flag);

```

[↑ Back to docs](segment_index_meta_cppm_docs.md)

### `use`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](segment_index_meta_cppm_docs.md)


## V

### `Version`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](segment_index_meta_cppm_docs.md)

### `vector`

```

    std::tuple<std::vector<ChunkID> *, Status> GetChunkIDs1();

```

[↑ Back to docs](segment_index_meta_cppm_docs.md)


## W

### `WARRANTIES`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](segment_index_meta_cppm_docs.md)

### `WITHOUT`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](segment_index_meta_cppm_docs.md)

### `with`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](segment_index_meta_cppm_docs.md)

### `writing`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](segment_index_meta_cppm_docs.md)

### `www`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](segment_index_meta_cppm_docs.md)


## Y

### `You`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](segment_index_meta_cppm_docs.md)

### `you`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](segment_index_meta_cppm_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
