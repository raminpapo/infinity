# Keywords Index: table_index_meta.cppm

**Source:** `src/storage/catalog/meta/table_index_meta.cppm`
**Total Keywords:** 138

---


## A

### `ANY`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](table_index_meta_cppm_docs.md)

### `AddSegmentIndexID1`

```

    Status AddSegmentIndexID1(SegmentID segment_id, NewTxn *new_txn);

```

[↑ Back to docs](table_index_meta_cppm_docs.md)

### `All`

```
// Copyright(C) 2024 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](table_index_meta_cppm_docs.md)

### `Apache`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](table_index_meta_cppm_docs.md)

### `agreed`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](table_index_meta_cppm_docs.md)

### `and`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](table_index_meta_cppm_docs.md)

### `apache`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](table_index_meta_cppm_docs.md)

### `applicable`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](table_index_meta_cppm_docs.md)


## B

### `BASIS`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](table_index_meta_cppm_docs.md)

### `bool`

```

    bool HasSegmentIndexID(SegmentID segment_id);

```

[↑ Back to docs](table_index_meta_cppm_docs.md)


## C

### `CONDITIONS`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](table_index_meta_cppm_docs.md)

### `ColumnDef`

```

    std::tuple<std::shared_ptr<ColumnDef>, Status> GetColumnDef();

```

[↑ Back to docs](table_index_meta_cppm_docs.md)

### `Copyright`

```
// Copyright(C) 2024 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](table_index_meta_cppm_docs.md)

### `cardinality`

```

// Enum for secondary index cardinality
export enum class SecondaryIndexCardinality : u8 { kHighCardinality = 0, kLowCardinality = 1, kInvalid = 255 ...
```

[↑ Back to docs](table_index_meta_cppm_docs.md)

### `class`

```

class KVInstance;
class TableMeta;
```

[↑ Back to docs](table_index_meta_cppm_docs.md)

### `column_def`

```

import column_def;

```

[↑ Back to docs](table_index_meta_cppm_docs.md)

### `compliance`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](table_index_meta_cppm_docs.md)

### `const`

```
public:
    TableIndexMeta(const std::string &index_id_str, const std::string &index_name, TableMeta &table_meta);

```

[↑ Back to docs](table_index_meta_cppm_docs.md)

### `copy`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](table_index_meta_cppm_docs.md)


## D

### `distributed`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](table_index_meta_cppm_docs.md)


## E

### `Enum`

```

// Enum for secondary index cardinality
export enum class SecondaryIndexCardinality : u8 { kHighCardinality = 0, kLowCardinality = 1, kInvalid = 255 ...
```

[↑ Back to docs](table_index_meta_cppm_docs.md)

### `either`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](table_index_meta_cppm_docs.md)

### `enum`

```
class NewTxn;
// enum class UsageFlag;

```

[↑ Back to docs](table_index_meta_cppm_docs.md)

### `except`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](table_index_meta_cppm_docs.md)

### `export`

```

export module infinity_core:table_index_meta;

```

[↑ Back to docs](table_index_meta_cppm_docs.md)

### `express`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](table_index_meta_cppm_docs.md)


## F

### `file`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](table_index_meta_cppm_docs.md)

### `for`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](table_index_meta_cppm_docs.md)


## G

### `GetColumnDef`

```

    std::tuple<std::shared_ptr<ColumnDef>, Status> GetColumnDef();

```

[↑ Back to docs](table_index_meta_cppm_docs.md)

### `GetIndexBase`

```

    std::tuple<std::shared_ptr<IndexBase>, Status> GetIndexBase();

```

[↑ Back to docs](table_index_meta_cppm_docs.md)

### `GetSecondaryIndexCardinality`

```

    std::tuple<SecondaryIndexCardinality, Status> GetSecondaryIndexCardinality();

```

[↑ Back to docs](table_index_meta_cppm_docs.md)

### `GetSegmentIndexIDs1`

```

    std::tuple<std::vector<SegmentID> *, Status> GetSegmentIndexIDs1();

```

[↑ Back to docs](table_index_meta_cppm_docs.md)

### `GetSegmentUpdateTS`

```
private:
    Status GetSegmentUpdateTS(std::shared_ptr<SegmentUpdateTS> &segment_update_ts);

```

[↑ Back to docs](table_index_meta_cppm_docs.md)

### `GetTableIndexDir`

```

    std::shared_ptr<std::string> GetTableIndexDir();

```

[↑ Back to docs](table_index_meta_cppm_docs.md)

### `GetTableIndexInfo`

```

    Status GetTableIndexInfo(TableIndexInfo &table_index_info);

```

[↑ Back to docs](table_index_meta_cppm_docs.md)

### `GetTableIndexTag`

```
private:
    std::string GetTableIndexTag(const std::string &tag) const;

```

[↑ Back to docs](table_index_meta_cppm_docs.md)

### `governing`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](table_index_meta_cppm_docs.md)


## H

### `HasSegmentIndexID`

```

    bool HasSegmentIndexID(SegmentID segment_id);

```

[↑ Back to docs](table_index_meta_cppm_docs.md)

### `https`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](table_index_meta_cppm_docs.md)


## I

### `Inc`

```
// Copyright(C) 2024 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](table_index_meta_cppm_docs.md)

### `IndexBase`

```
class TableMeta;
class IndexBase;
// struct SegmentUpdateTS;
```

[↑ Back to docs](table_index_meta_cppm_docs.md)

### `InfiniFlow`

```
// Copyright(C) 2024 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](table_index_meta_cppm_docs.md)

### `InitSet1`

```
public:
    Status InitSet1(const std::shared_ptr<IndexBase> &index_base, NewCatalog *new_catalog);

```

[↑ Back to docs](table_index_meta_cppm_docs.md)

### `implied`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](table_index_meta_cppm_docs.md)

### `import`

```

import :status;
import :meta_info;
```

[↑ Back to docs](table_index_meta_cppm_docs.md)

### `index`

```

export module infinity_core:table_index_meta;

```

[↑ Back to docs](table_index_meta_cppm_docs.md)

### `index_base`

```

    Status SetIndexBase(const std::shared_ptr<IndexBase> &index_base);

```

[↑ Back to docs](table_index_meta_cppm_docs.md)

### `index_def_`

```

    std::shared_ptr<IndexBase> index_def_;
    std::optional<std::vector<SegmentID>> segment_ids_;
```

[↑ Back to docs](table_index_meta_cppm_docs.md)

### `index_id_str`

```
public:
    TableIndexMeta(const std::string &index_id_str, const std::string &index_name, TableMeta &table_meta);

```

[↑ Back to docs](table_index_meta_cppm_docs.md)

### `index_id_str_`

```

    const std::string &index_id_str() const { return index_id_str_; }

```

[↑ Back to docs](table_index_meta_cppm_docs.md)

### `index_name`

```
public:
    TableIndexMeta(const std::string &index_id_str, const std::string &index_name, TableMeta &table_meta);

```

[↑ Back to docs](table_index_meta_cppm_docs.md)

### `index_name_str_`

```
    std::string index_id_str_;
    std::string index_name_str_;

```

[↑ Back to docs](table_index_meta_cppm_docs.md)

### `infinity`

```

export module infinity_core:table_index_meta;

```

[↑ Back to docs](table_index_meta_cppm_docs.md)

### `infinity_core`

```

export module infinity_core:table_index_meta;

```

[↑ Back to docs](table_index_meta_cppm_docs.md)


## K

### `KIND`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](table_index_meta_cppm_docs.md)

### `KVInstance`

```

class KVInstance;
class TableMeta;
```

[↑ Back to docs](table_index_meta_cppm_docs.md)

### `kv_instance`

```

    KVInstance &kv_instance() const { return kv_instance_; }

```

[↑ Back to docs](table_index_meta_cppm_docs.md)

### `kv_instance_`

```

    KVInstance &kv_instance() const { return kv_instance_; }

```

[↑ Back to docs](table_index_meta_cppm_docs.md)


## L

### `LICENSE`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](table_index_meta_cppm_docs.md)

### `License`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](table_index_meta_cppm_docs.md)

### `Licensed`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](table_index_meta_cppm_docs.md)

### `language`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](table_index_meta_cppm_docs.md)

### `law`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](table_index_meta_cppm_docs.md)

### `licenses`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](table_index_meta_cppm_docs.md)

### `limitations`

```
// See the License for the specific language governing permissions and
// limitations under the License.

```

[↑ Back to docs](table_index_meta_cppm_docs.md)


## M

### `MapMetaToSnapShotInfo`

```

    std::tuple<std::shared_ptr<TableIndexSnapshotInfo>, Status> MapMetaToSnapShotInfo();

```

[↑ Back to docs](table_index_meta_cppm_docs.md)

### `Methods`

```
public:
    // Methods for secondary index cardinality
    Status SetSecondaryIndexCardinality(SecondaryIndexCardinality cardinality);
```

[↑ Back to docs](table_index_meta_cppm_docs.md)

### `may`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](table_index_meta_cppm_docs.md)

### `meta_info`

```
import :status;
import :meta_info;
import :new_catalog;
```

[↑ Back to docs](table_index_meta_cppm_docs.md)

### `module`

```

export module infinity_core:table_index_meta;

```

[↑ Back to docs](table_index_meta_cppm_docs.md)

### `mtx_`

```
private:
    mutable std::mutex mtx_;

```

[↑ Back to docs](table_index_meta_cppm_docs.md)

### `mutable`

```
private:
    mutable std::mutex mtx_;

```

[↑ Back to docs](table_index_meta_cppm_docs.md)

### `mutex`

```
private:
    mutable std::mutex mtx_;

```

[↑ Back to docs](table_index_meta_cppm_docs.md)


## N

### `NewCatalog`

```
// struct SegmentUpdateTS;
// class NewCatalog;
class NewTxn;
```

[↑ Back to docs](table_index_meta_cppm_docs.md)

### `NewTxn`

```
// class NewCatalog;
class NewTxn;
// enum class UsageFlag;
```

[↑ Back to docs](table_index_meta_cppm_docs.md)

### `namespace`

```

namespace infinity {

```

[↑ Back to docs](table_index_meta_cppm_docs.md)

### `new_catalog`

```
import :meta_info;
import :new_catalog;
import :snapshot_info;
```

[↑ Back to docs](table_index_meta_cppm_docs.md)

### `new_txn`

```

    Status AddSegmentIndexID1(SegmentID segment_id, NewTxn *new_txn);

```

[↑ Back to docs](table_index_meta_cppm_docs.md)

### `not`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](table_index_meta_cppm_docs.md)


## O

### `obtain`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](table_index_meta_cppm_docs.md)

### `optional`

```
    std::shared_ptr<IndexBase> index_def_;
    std::optional<std::vector<SegmentID>> segment_ids_;
    std::shared_ptr<SegmentUpdateTS> segment_update...
```

[↑ Back to docs](table_index_meta_cppm_docs.md)

### `org`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](table_index_meta_cppm_docs.md)


## P

### `permissions`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](table_index_meta_cppm_docs.md)

### `private`

```

private:
    Status GetSegmentUpdateTS(std::shared_ptr<SegmentUpdateTS> &segment_update_ts);
```

[↑ Back to docs](table_index_meta_cppm_docs.md)

### `public`

```
export class TableIndexMeta {
public:
    TableIndexMeta(const std::string &index_id_str, const std::string &index_name, TableMeta &table_meta);
```

[↑ Back to docs](table_index_meta_cppm_docs.md)


## R

### `RemoveSegmentIndexIDs`

```

    Status RemoveSegmentIndexIDs(const std::vector<SegmentID> &segment_ids);

```

[↑ Back to docs](table_index_meta_cppm_docs.md)

### `required`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](table_index_meta_cppm_docs.md)

### `reserved`

```
// Copyright(C) 2024 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](table_index_meta_cppm_docs.md)

### `return`

```

    KVInstance &kv_instance() const { return kv_instance_; }

```

[↑ Back to docs](table_index_meta_cppm_docs.md)

### `rights`

```
// Copyright(C) 2024 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](table_index_meta_cppm_docs.md)


## S

### `SecondaryIndexCardinality`

```
// Enum for secondary index cardinality
export enum class SecondaryIndexCardinality : u8 { kHighCardinality = 0, kLowCardinality = 1, kInvalid = 255 }...
```

[↑ Back to docs](table_index_meta_cppm_docs.md)

### `See`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](table_index_meta_cppm_docs.md)

### `SegmentID`

```

    std::tuple<std::vector<SegmentID> *, Status> GetSegmentIndexIDs1();

```

[↑ Back to docs](table_index_meta_cppm_docs.md)

### `SegmentUpdateTS`

```
class IndexBase;
// struct SegmentUpdateTS;
// class NewCatalog;
```

[↑ Back to docs](table_index_meta_cppm_docs.md)

### `SetIndexBase`

```

    Status SetIndexBase(const std::shared_ptr<IndexBase> &index_base);

```

[↑ Back to docs](table_index_meta_cppm_docs.md)

### `SetSecondaryIndexCardinality`

```
    // Methods for secondary index cardinality
    Status SetSecondaryIndexCardinality(SecondaryIndexCardinality cardinality);

```

[↑ Back to docs](table_index_meta_cppm_docs.md)

### `Status`

```

    std::tuple<std::shared_ptr<IndexBase>, Status> GetIndexBase();

```

[↑ Back to docs](table_index_meta_cppm_docs.md)

### `secondary`

```

// Enum for secondary index cardinality
export enum class SecondaryIndexCardinality : u8 { kHighCardinality = 0, kLowCardinality = 1, kInvalid = 255 ...
```

[↑ Back to docs](table_index_meta_cppm_docs.md)

### `segment_id`

```

    bool HasSegmentIndexID(SegmentID segment_id);

```

[↑ Back to docs](table_index_meta_cppm_docs.md)

### `segment_ids`

```

    Status RemoveSegmentIndexIDs(const std::vector<SegmentID> &segment_ids);

```

[↑ Back to docs](table_index_meta_cppm_docs.md)

### `segment_ids_`

```
    std::shared_ptr<IndexBase> index_def_;
    std::optional<std::vector<SegmentID>> segment_ids_;
    std::shared_ptr<SegmentUpdateTS> segment_update...
```

[↑ Back to docs](table_index_meta_cppm_docs.md)

### `segment_update_ts`

```
private:
    Status GetSegmentUpdateTS(std::shared_ptr<SegmentUpdateTS> &segment_update_ts);

```

[↑ Back to docs](table_index_meta_cppm_docs.md)

### `segment_update_ts_`

```
    std::optional<std::vector<SegmentID>> segment_ids_;
    std::shared_ptr<SegmentUpdateTS> segment_update_ts_;
};
```

[↑ Back to docs](table_index_meta_cppm_docs.md)

### `shared_ptr`

```

    std::tuple<std::shared_ptr<IndexBase>, Status> GetIndexBase();

```

[↑ Back to docs](table_index_meta_cppm_docs.md)

### `snapshot_info`

```
import :new_catalog;
import :snapshot_info;

```

[↑ Back to docs](table_index_meta_cppm_docs.md)

### `software`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](table_index_meta_cppm_docs.md)

### `specific`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](table_index_meta_cppm_docs.md)

### `status`

```

import :status;
import :meta_info;
```

[↑ Back to docs](table_index_meta_cppm_docs.md)

### `std`

```
public:
    TableIndexMeta(const std::string &index_id_str, const std::string &index_name, TableMeta &table_meta);

```

[↑ Back to docs](table_index_meta_cppm_docs.md)

### `string`

```
public:
    TableIndexMeta(const std::string &index_id_str, const std::string &index_name, TableMeta &table_meta);

```

[↑ Back to docs](table_index_meta_cppm_docs.md)

### `struct`

```
class IndexBase;
// struct SegmentUpdateTS;
// class NewCatalog;
```

[↑ Back to docs](table_index_meta_cppm_docs.md)


## T

### `TableIndexInfo`

```

    Status GetTableIndexInfo(TableIndexInfo &table_index_info);

```

[↑ Back to docs](table_index_meta_cppm_docs.md)

### `TableIndexMeta`

```

export class TableIndexMeta {
public:
```

[↑ Back to docs](table_index_meta_cppm_docs.md)

### `TableIndexSnapshotInfo`

```

    std::tuple<std::shared_ptr<TableIndexSnapshotInfo>, Status> MapMetaToSnapShotInfo();

```

[↑ Back to docs](table_index_meta_cppm_docs.md)

### `TableMeta`

```
class KVInstance;
class TableMeta;
class IndexBase;
```

[↑ Back to docs](table_index_meta_cppm_docs.md)

### `table_index_info`

```

    Status GetTableIndexInfo(TableIndexInfo &table_index_info);

```

[↑ Back to docs](table_index_meta_cppm_docs.md)

### `table_index_meta`

```

export module infinity_core:table_index_meta;

```

[↑ Back to docs](table_index_meta_cppm_docs.md)

### `table_meta`

```
public:
    TableIndexMeta(const std::string &index_id_str, const std::string &index_name, TableMeta &table_meta);

```

[↑ Back to docs](table_index_meta_cppm_docs.md)

### `table_meta_`

```

    TableMeta &table_meta() const { return table_meta_; }

```

[↑ Back to docs](table_index_meta_cppm_docs.md)

### `tag`

```
private:
    std::string GetTableIndexTag(const std::string &tag) const;

```

[↑ Back to docs](table_index_meta_cppm_docs.md)

### `the`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](table_index_meta_cppm_docs.md)

### `this`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](table_index_meta_cppm_docs.md)

### `tuple`

```

    std::tuple<std::shared_ptr<IndexBase>, Status> GetIndexBase();

```

[↑ Back to docs](table_index_meta_cppm_docs.md)


## U

### `UninitSet1`

```

    Status UninitSet1(UsageFlag usage_flag);

```

[↑ Back to docs](table_index_meta_cppm_docs.md)

### `Unless`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](table_index_meta_cppm_docs.md)

### `UsageFlag`

```
class NewTxn;
// enum class UsageFlag;

```

[↑ Back to docs](table_index_meta_cppm_docs.md)

### `under`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](table_index_meta_cppm_docs.md)

### `usage_flag`

```

    Status UninitSet1(UsageFlag usage_flag);

```

[↑ Back to docs](table_index_meta_cppm_docs.md)

### `use`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](table_index_meta_cppm_docs.md)


## V

### `Version`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](table_index_meta_cppm_docs.md)

### `vector`

```

    std::tuple<std::vector<SegmentID> *, Status> GetSegmentIndexIDs1();

```

[↑ Back to docs](table_index_meta_cppm_docs.md)


## W

### `WARRANTIES`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](table_index_meta_cppm_docs.md)

### `WITHOUT`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](table_index_meta_cppm_docs.md)

### `with`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](table_index_meta_cppm_docs.md)

### `writing`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](table_index_meta_cppm_docs.md)

### `www`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](table_index_meta_cppm_docs.md)


## Y

### `You`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](table_index_meta_cppm_docs.md)

### `you`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](table_index_meta_cppm_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
