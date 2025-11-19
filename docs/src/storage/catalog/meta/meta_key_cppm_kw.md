# Keywords Index: meta_key.cppm

**Source:** `src/storage/catalog/meta/meta_key.cppm`
**Total Keywords:** 151

---


## A

### `ANY`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](meta_key_cppm_docs.md)

### `All`

```
// Copyright(C) 2025 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](meta_key_cppm_docs.md)

### `Apache`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](meta_key_cppm_docs.md)

### `agreed`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](meta_key_cppm_docs.md)

### `and`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](meta_key_cppm_docs.md)

### `apache`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](meta_key_cppm_docs.md)

### `applicable`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](meta_key_cppm_docs.md)


## B

### `BASIS`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](meta_key_cppm_docs.md)

### `BlockID`

```
export struct BlockMetaKey final : MetaKey {
    BlockMetaKey(std::string db_id_str, std::string table_id_str, SegmentID segment_id, BlockID block_id)...
```

[↑ Back to docs](meta_key_cppm_docs.md)

### `BlockMetaKey`

```

export struct BlockMetaKey final : MetaKey {
    BlockMetaKey(std::string db_id_str, std::string table_id_str, SegmentID segment_id, BlockID block_id...
```

[↑ Back to docs](meta_key_cppm_docs.md)

### `BlockTagMetaKey`

```

export struct BlockTagMetaKey final : MetaKey {
    BlockTagMetaKey(std::string db_id_str, std::string table_id_str, SegmentID segment_id, BlockID bl...
```

[↑ Back to docs](meta_key_cppm_docs.md)

### `block_id`

```
export struct BlockMetaKey final : MetaKey {
    BlockMetaKey(std::string db_id_str, std::string table_id_str, SegmentID segment_id, BlockID block_id)...
```

[↑ Back to docs](meta_key_cppm_docs.md)

### `block_id_`

```
        : MetaKey(MetaType::kBlock), db_id_str_(std::move(db_id_str)), table_id_str_(std::move(table_id_str)), segment_id_(segment_id),
          bloc...
```

[↑ Back to docs](meta_key_cppm_docs.md)


## C

### `CONDITIONS`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](meta_key_cppm_docs.md)

### `ChunkID`

```
export struct ChunkIndexMetaKey final : MetaKey {
    ChunkIndexMetaKey(std::string db_id_str, std::string table_id_str, std::string index_id_str, Seg...
```

[↑ Back to docs](meta_key_cppm_docs.md)

### `ChunkIndexMetaKey`

```

export struct ChunkIndexMetaKey final : MetaKey {
    ChunkIndexMetaKey(std::string db_id_str, std::string table_id_str, std::string index_id_str, Se...
```

[↑ Back to docs](meta_key_cppm_docs.md)

### `ChunkIndexTagMetaKey`

```

export struct ChunkIndexTagMetaKey final : MetaKey {
    ChunkIndexTagMetaKey(std::string db_id_str,
```

[↑ Back to docs](meta_key_cppm_docs.md)

### `ColumnDef`

```
};
// class ColumnDef;

```

[↑ Back to docs](meta_key_cppm_docs.md)

### `ColumnMetaKey`

```

export struct TableColumnMetaKey final : MetaKey {
    TableColumnMetaKey(std::string db_id_str, std::string table_id_str, std::string column_name)
```

[↑ Back to docs](meta_key_cppm_docs.md)

### `Commit`

```
    std::string db_name_{};
    TxnTimeStamp commit_ts_{}; // Commit timestamp of "create database"

```

[↑ Back to docs](meta_key_cppm_docs.md)

### `Copyright`

```
// Copyright(C) 2025 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](meta_key_cppm_docs.md)

### `chunk_id`

```
export struct ChunkIndexMetaKey final : MetaKey {
    ChunkIndexMetaKey(std::string db_id_str, std::string table_id_str, std::string index_id_str, Seg...
```

[↑ Back to docs](meta_key_cppm_docs.md)

### `chunk_id_`

```
        : MetaKey(MetaType::kChunkIndex), db_id_str_(std::move(db_id_str)), table_id_str_(std::move(table_id_str)),
          index_id_str_(std::move(...
```

[↑ Back to docs](meta_key_cppm_docs.md)

### `class`

```
};
// class ColumnDef;

```

[↑ Back to docs](meta_key_cppm_docs.md)

### `column_def`

```

import column_def;

```

[↑ Back to docs](meta_key_cppm_docs.md)

### `column_def_`

```
    BlockID block_id_{};
    std::shared_ptr<ColumnDef> column_def_{};

```

[↑ Back to docs](meta_key_cppm_docs.md)

### `column_name`

```
export struct TableColumnMetaKey final : MetaKey {
    TableColumnMetaKey(std::string db_id_str, std::string table_id_str, std::string column_name)
  ...
```

[↑ Back to docs](meta_key_cppm_docs.md)

### `column_name_`

```
        : MetaKey(MetaType::kTableColumn), db_id_str_(std::move(db_id_str)), table_id_str_(std::move(table_id_str)),
          column_name_(std::move(...
```

[↑ Back to docs](meta_key_cppm_docs.md)

### `commit_ts`

```

    DBMetaKey(std::string db_id_str, std::string db_name, TxnTimeStamp commit_ts)
        : MetaKey(MetaType::kDB), db_id_str_(std::move(db_id_str)),...
```

[↑ Back to docs](meta_key_cppm_docs.md)

### `commit_ts_`

```
    DBMetaKey(std::string db_id_str, std::string db_name, TxnTimeStamp commit_ts)
        : MetaKey(MetaType::kDB), db_id_str_(std::move(db_id_str)), ...
```

[↑ Back to docs](meta_key_cppm_docs.md)

### `compliance`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](meta_key_cppm_docs.md)

### `const`

```

    virtual std::string ToString() const = 0;
    virtual nlohmann::json ToJson() const = 0;
```

[↑ Back to docs](meta_key_cppm_docs.md)

### `copy`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](meta_key_cppm_docs.md)

### `create`

```
    std::string db_name_{};
    TxnTimeStamp commit_ts_{}; // Commit timestamp of "create database"

```

[↑ Back to docs](meta_key_cppm_docs.md)


## D

### `DBMetaKey`

```

export struct DBMetaKey final : MetaKey {
    DBMetaKey(std::string db_id_str, std::string db_name) : MetaKey(MetaType::kDB), db_id_str_(std::move(db...
```

[↑ Back to docs](meta_key_cppm_docs.md)

### `DBTagMetaKey`

```

export struct DBTagMetaKey final : MetaKey {
    DBTagMetaKey(std::string db_id_str, std::string tag_name)
```

[↑ Back to docs](meta_key_cppm_docs.md)

### `DropMetaKey`

```

export struct DropMetaKey final : MetaKey {
    DropMetaKey(std::string scope, std::string object_key) : MetaKey(MetaType::kDrop), scope_(std::move(s...
```

[↑ Back to docs](meta_key_cppm_docs.md)

### `database`

```
    std::string db_name_{};
    TxnTimeStamp commit_ts_{}; // Commit timestamp of "create database"

```

[↑ Back to docs](meta_key_cppm_docs.md)

### `db_id_str`

```
export struct DBMetaKey final : MetaKey {
    DBMetaKey(std::string db_id_str, std::string db_name) : MetaKey(MetaType::kDB), db_id_str_(std::move(db_...
```

[↑ Back to docs](meta_key_cppm_docs.md)

### `db_id_str_`

```
export struct DBMetaKey final : MetaKey {
    DBMetaKey(std::string db_id_str, std::string db_name) : MetaKey(MetaType::kDB), db_id_str_(std::move(db_...
```

[↑ Back to docs](meta_key_cppm_docs.md)

### `db_name`

```
export struct DBMetaKey final : MetaKey {
    DBMetaKey(std::string db_id_str, std::string db_name) : MetaKey(MetaType::kDB), db_id_str_(std::move(db_...
```

[↑ Back to docs](meta_key_cppm_docs.md)

### `db_name_`

```
export struct DBMetaKey final : MetaKey {
    DBMetaKey(std::string db_id_str, std::string db_name) : MetaKey(MetaType::kDB), db_id_str_(std::move(db_...
```

[↑ Back to docs](meta_key_cppm_docs.md)

### `default`

```
import :meta_type;
import :default_values;

```

[↑ Back to docs](meta_key_cppm_docs.md)

### `default_values`

```
import :meta_type;
import :default_values;

```

[↑ Back to docs](meta_key_cppm_docs.md)

### `distributed`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](meta_key_cppm_docs.md)


## E

### `either`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](meta_key_cppm_docs.md)

### `except`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](meta_key_cppm_docs.md)

### `explicit`

```

    explicit MetaKey(MetaType type) : type_(type) {}
    virtual ~MetaKey() = default;
```

[↑ Back to docs](meta_key_cppm_docs.md)

### `export`

```

export module infinity_core:meta_key;

```

[↑ Back to docs](meta_key_cppm_docs.md)

### `express`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](meta_key_cppm_docs.md)


## F

### `file`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](meta_key_cppm_docs.md)

### `final`

```

export struct DBMetaKey final : MetaKey {
    DBMetaKey(std::string db_id_str, std::string db_name) : MetaKey(MetaType::kDB), db_id_str_(std::move(db...
```

[↑ Back to docs](meta_key_cppm_docs.md)

### `for`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](meta_key_cppm_docs.md)


## G

### `governing`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](meta_key_cppm_docs.md)


## H

### `https`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](meta_key_cppm_docs.md)


## I

### `Inc`

```
// Copyright(C) 2025 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](meta_key_cppm_docs.md)

### `InfiniFlow`

```
// Copyright(C) 2025 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](meta_key_cppm_docs.md)

### `implied`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](meta_key_cppm_docs.md)

### `import`

```

import :meta_type;
import :default_values;
```

[↑ Back to docs](meta_key_cppm_docs.md)

### `index_id_str`

```
export struct TableIndexMetaKey final : MetaKey {
    TableIndexMetaKey(std::string db_id_str, std::string table_id_str, std::string index_id_str, std...
```

[↑ Back to docs](meta_key_cppm_docs.md)

### `index_id_str_`

```
        : MetaKey(MetaType::kTableIndex), db_id_str_(std::move(db_id_str)), table_id_str_(std::move(table_id_str)),
          index_id_str_(std::move(...
```

[↑ Back to docs](meta_key_cppm_docs.md)

### `index_name`

```
export struct TableIndexMetaKey final : MetaKey {
    TableIndexMetaKey(std::string db_id_str, std::string table_id_str, std::string index_id_str, std...
```

[↑ Back to docs](meta_key_cppm_docs.md)

### `index_name_`

```
        : MetaKey(MetaType::kTableIndex), db_id_str_(std::move(db_id_str)), table_id_str_(std::move(table_id_str)),
          index_id_str_(std::move(...
```

[↑ Back to docs](meta_key_cppm_docs.md)

### `infinity`

```

export module infinity_core:meta_key;

```

[↑ Back to docs](meta_key_cppm_docs.md)

### `infinity_core`

```

export module infinity_core:meta_key;

```

[↑ Back to docs](meta_key_cppm_docs.md)


## J

### `json`

```
    virtual std::string ToString() const = 0;
    virtual nlohmann::json ToJson() const = 0;
};
```

[↑ Back to docs](meta_key_cppm_docs.md)


## K

### `KIND`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](meta_key_cppm_docs.md)

### `key`

```

export module infinity_core:meta_key;

```

[↑ Back to docs](meta_key_cppm_docs.md)


## L

### `LICENSE`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](meta_key_cppm_docs.md)

### `License`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](meta_key_cppm_docs.md)

### `Licensed`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](meta_key_cppm_docs.md)

### `language`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](meta_key_cppm_docs.md)

### `law`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](meta_key_cppm_docs.md)

### `licenses`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](meta_key_cppm_docs.md)

### `limitations`

```
// See the License for the specific language governing permissions and
// limitations under the License.

```

[↑ Back to docs](meta_key_cppm_docs.md)


## M

### `MetaKey`

```

export struct MetaKey {
    MetaType type_{MetaType::kInvalid};
```

[↑ Back to docs](meta_key_cppm_docs.md)

### `MetaParse`

```

export std::shared_ptr<MetaKey> MetaParse(const std::string &key, const std::string &value);

```

[↑ Back to docs](meta_key_cppm_docs.md)

### `MetaType`

```
export struct MetaKey {
    MetaType type_{MetaType::kInvalid};

```

[↑ Back to docs](meta_key_cppm_docs.md)

### `may`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](meta_key_cppm_docs.md)

### `meta_key`

```

export module infinity_core:meta_key;

```

[↑ Back to docs](meta_key_cppm_docs.md)

### `meta_type`

```

import :meta_type;
import :default_values;
```

[↑ Back to docs](meta_key_cppm_docs.md)

### `module`

```

module;

```

[↑ Back to docs](meta_key_cppm_docs.md)

### `move`

```
export struct DBMetaKey final : MetaKey {
    DBMetaKey(std::string db_id_str, std::string db_name) : MetaKey(MetaType::kDB), db_id_str_(std::move(db_...
```

[↑ Back to docs](meta_key_cppm_docs.md)


## N

### `namespace`

```

namespace infinity {

```

[↑ Back to docs](meta_key_cppm_docs.md)

### `nlohmann`

```
    virtual std::string ToString() const = 0;
    virtual nlohmann::json ToJson() const = 0;
};
```

[↑ Back to docs](meta_key_cppm_docs.md)

### `not`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](meta_key_cppm_docs.md)


## O

### `object_key`

```
export struct PmStatMetaKey final : MetaKey {
    PmStatMetaKey(std::string object_key) : MetaKey(MetaType::kPmStat), object_key_(std::move(object_key...
```

[↑ Back to docs](meta_key_cppm_docs.md)

### `object_key_`

```
export struct PmStatMetaKey final : MetaKey {
    PmStatMetaKey(std::string object_key) : MetaKey(MetaType::kPmStat), object_key_(std::move(object_key...
```

[↑ Back to docs](meta_key_cppm_docs.md)

### `obtain`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](meta_key_cppm_docs.md)

### `org`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](meta_key_cppm_docs.md)

### `override`

```

    ~ColumnMetaKey() override;

```

[↑ Back to docs](meta_key_cppm_docs.md)


## P

### `PmObjectMetaKey`

```

export struct PmObjectMetaKey final : MetaKey {
    PmObjectMetaKey(std::string path_key) : MetaKey(MetaType::kPmObject), path_key_(std::move(path_ke...
```

[↑ Back to docs](meta_key_cppm_docs.md)

### `PmStatMetaKey`

```

export struct PmStatMetaKey final : MetaKey {
    PmStatMetaKey(std::string object_key) : MetaKey(MetaType::kPmStat), object_key_(std::move(object_ke...
```

[↑ Back to docs](meta_key_cppm_docs.md)

### `path_key`

```
export struct PmObjectMetaKey final : MetaKey {
    PmObjectMetaKey(std::string path_key) : MetaKey(MetaType::kPmObject), path_key_(std::move(path_key...
```

[↑ Back to docs](meta_key_cppm_docs.md)

### `path_key_`

```
export struct PmObjectMetaKey final : MetaKey {
    PmObjectMetaKey(std::string path_key) : MetaKey(MetaType::kPmObject), path_key_(std::move(path_key...
```

[↑ Back to docs](meta_key_cppm_docs.md)

### `permissions`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](meta_key_cppm_docs.md)


## R

### `required`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](meta_key_cppm_docs.md)

### `reserved`

```
// Copyright(C) 2025 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](meta_key_cppm_docs.md)

### `rights`

```
// Copyright(C) 2025 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](meta_key_cppm_docs.md)


## S

### `See`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](meta_key_cppm_docs.md)

### `SegmentID`

```
export struct SegmentMetaKey final : MetaKey {
    SegmentMetaKey(std::string db_id_str, std::string table_id_str, SegmentID segment_id)
        : Met...
```

[↑ Back to docs](meta_key_cppm_docs.md)

### `SegmentIndexMetaKey`

```

export struct SegmentIndexMetaKey final : MetaKey {
    SegmentIndexMetaKey(std::string db_id_str, std::string table_id_str, std::string index_id_str...
```

[↑ Back to docs](meta_key_cppm_docs.md)

### `SegmentIndexTagMetaKey`

```

export struct SegmentIndexTagMetaKey final : MetaKey {
    SegmentIndexTagMetaKey(std::string db_id_str, std::string table_id_str, std::string index_...
```

[↑ Back to docs](meta_key_cppm_docs.md)

### `SegmentMetaKey`

```

export struct SegmentMetaKey final : MetaKey {
    SegmentMetaKey(std::string db_id_str, std::string table_id_str, SegmentID segment_id)
```

[↑ Back to docs](meta_key_cppm_docs.md)

### `SegmentTagMetaKey`

```

export struct SegmentTagMetaKey final : MetaKey {
    SegmentTagMetaKey(std::string db_id_str, std::string table_id_str, SegmentID segment_id, std::s...
```

[↑ Back to docs](meta_key_cppm_docs.md)

### `SystemTagMetaKey`

```

export struct SystemTagMetaKey final : MetaKey {
    SystemTagMetaKey(std::string tag_name) : MetaKey(MetaType::kSystemTag), tag_name_(std::move(tag_...
```

[↑ Back to docs](meta_key_cppm_docs.md)

### `scope`

```
export struct DropMetaKey final : MetaKey {
    DropMetaKey(std::string scope, std::string object_key) : MetaKey(MetaType::kDrop), scope_(std::move(sc...
```

[↑ Back to docs](meta_key_cppm_docs.md)

### `scope_`

```
export struct DropMetaKey final : MetaKey {
    DropMetaKey(std::string scope, std::string object_key) : MetaKey(MetaType::kDrop), scope_(std::move(sc...
```

[↑ Back to docs](meta_key_cppm_docs.md)

### `segment_id`

```
export struct SegmentMetaKey final : MetaKey {
    SegmentMetaKey(std::string db_id_str, std::string table_id_str, SegmentID segment_id)
        : Met...
```

[↑ Back to docs](meta_key_cppm_docs.md)

### `segment_id_`

```
    SegmentMetaKey(std::string db_id_str, std::string table_id_str, SegmentID segment_id)
        : MetaKey(MetaType::kSegment), db_id_str_(std::move(...
```

[↑ Back to docs](meta_key_cppm_docs.md)

### `shared_ptr`

```
export struct ColumnMetaKey final : MetaKey {
    ColumnMetaKey(std::string db_id_str, std::string table_id_str, SegmentID segment_id, BlockID block_i...
```

[↑ Back to docs](meta_key_cppm_docs.md)

### `software`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](meta_key_cppm_docs.md)

### `specific`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](meta_key_cppm_docs.md)

### `std`

```

import std;
import third_party;
```

[↑ Back to docs](meta_key_cppm_docs.md)

### `string`

```

    virtual std::string ToString() const = 0;
    virtual nlohmann::json ToJson() const = 0;
```

[↑ Back to docs](meta_key_cppm_docs.md)

### `struct`

```

export struct MetaKey {
    MetaType type_{MetaType::kInvalid};
```

[↑ Back to docs](meta_key_cppm_docs.md)


## T

### `TableColumnMetaKey`

```

export struct TableColumnMetaKey final : MetaKey {
    TableColumnMetaKey(std::string db_id_str, std::string table_id_str, std::string column_name)
```

[↑ Back to docs](meta_key_cppm_docs.md)

### `TableIndexMetaKey`

```

export struct TableIndexMetaKey final : MetaKey {
    TableIndexMetaKey(std::string db_id_str, std::string table_id_str, std::string index_id_str, st...
```

[↑ Back to docs](meta_key_cppm_docs.md)

### `TableIndexTagMetaKey`

```

export struct TableIndexTagMetaKey final : MetaKey {
    TableIndexTagMetaKey(std::string db_id_str, std::string table_id_str, std::string index_id_s...
```

[↑ Back to docs](meta_key_cppm_docs.md)

### `TableMetaKey`

```

export struct TableMetaKey final : MetaKey {
    TableMetaKey(std::string db_id_str, std::string table_id_str, const std::string &table_name)
```

[↑ Back to docs](meta_key_cppm_docs.md)

### `TableNameMetaKey`

```

export struct TableNameMetaKey final : MetaKey {
    TableNameMetaKey(std::string db_id_str, std::string table_id_str, const std::string &table_name)
```

[↑ Back to docs](meta_key_cppm_docs.md)

### `TableTagMetaKey`

```

export struct TableTagMetaKey final : MetaKey {
    TableTagMetaKey(std::string db_id_str, std::string table_id_str, std::string tag_name)
```

[↑ Back to docs](meta_key_cppm_docs.md)

### `ToJson`

```
    virtual std::string ToString() const = 0;
    virtual nlohmann::json ToJson() const = 0;
};
```

[↑ Back to docs](meta_key_cppm_docs.md)

### `ToString`

```

    virtual std::string ToString() const = 0;
    virtual nlohmann::json ToJson() const = 0;
```

[↑ Back to docs](meta_key_cppm_docs.md)

### `TxnTimeStamp`

```

    DBMetaKey(std::string db_id_str, std::string db_name, TxnTimeStamp commit_ts)
        : MetaKey(MetaType::kDB), db_id_str_(std::move(db_id_str)),...
```

[↑ Back to docs](meta_key_cppm_docs.md)

### `table_id_str`

```
export struct TableMetaKey final : MetaKey {
    TableMetaKey(std::string db_id_str, std::string table_id_str, const std::string &table_name)
        ...
```

[↑ Back to docs](meta_key_cppm_docs.md)

### `table_id_str_`

```
    TableMetaKey(std::string db_id_str, std::string table_id_str, const std::string &table_name)
        : MetaKey(MetaType::kTable), db_id_str_(std::...
```

[↑ Back to docs](meta_key_cppm_docs.md)

### `table_name`

```
export struct TableMetaKey final : MetaKey {
    TableMetaKey(std::string db_id_str, std::string table_id_str, const std::string &table_name)
        ...
```

[↑ Back to docs](meta_key_cppm_docs.md)

### `table_name_`

```
    TableMetaKey(std::string db_id_str, std::string table_id_str, const std::string &table_name)
        : MetaKey(MetaType::kTable), db_id_str_(std::...
```

[↑ Back to docs](meta_key_cppm_docs.md)

### `tag_name`

```
export struct DBTagMetaKey final : MetaKey {
    DBTagMetaKey(std::string db_id_str, std::string tag_name)
        : MetaKey(MetaType::kDBTag), db_id_...
```

[↑ Back to docs](meta_key_cppm_docs.md)

### `tag_name_`

```
    DBTagMetaKey(std::string db_id_str, std::string tag_name)
        : MetaKey(MetaType::kDBTag), db_id_str_(std::move(db_id_str)), tag_name_(std::mo...
```

[↑ Back to docs](meta_key_cppm_docs.md)

### `the`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](meta_key_cppm_docs.md)

### `third_party`

```
import std;
import third_party;

```

[↑ Back to docs](meta_key_cppm_docs.md)

### `this`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](meta_key_cppm_docs.md)

### `timestamp`

```
    std::string db_name_{};
    TxnTimeStamp commit_ts_{}; // Commit timestamp of "create database"

```

[↑ Back to docs](meta_key_cppm_docs.md)

### `type`

```

import :meta_type;
import :default_values;
```

[↑ Back to docs](meta_key_cppm_docs.md)

### `type_`

```
export struct MetaKey {
    MetaType type_{MetaType::kInvalid};

```

[↑ Back to docs](meta_key_cppm_docs.md)


## U

### `Unless`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](meta_key_cppm_docs.md)

### `under`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](meta_key_cppm_docs.md)

### `use`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](meta_key_cppm_docs.md)


## V

### `Version`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](meta_key_cppm_docs.md)

### `value`

```
import :meta_type;
import :default_values;

```

[↑ Back to docs](meta_key_cppm_docs.md)

### `value_`

```
    std::string tag_name_{};
    std::string value_{};

```

[↑ Back to docs](meta_key_cppm_docs.md)

### `virtual`

```
    explicit MetaKey(MetaType type) : type_(type) {}
    virtual ~MetaKey() = default;

```

[↑ Back to docs](meta_key_cppm_docs.md)


## W

### `WARRANTIES`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](meta_key_cppm_docs.md)

### `WITHOUT`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](meta_key_cppm_docs.md)

### `with`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](meta_key_cppm_docs.md)

### `writing`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](meta_key_cppm_docs.md)

### `www`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](meta_key_cppm_docs.md)


## Y

### `You`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](meta_key_cppm_docs.md)

### `you`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](meta_key_cppm_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
