# Keywords Index: snapshot_info.cppm

**Source:** `src/storage/common/snapshot_info.cppm`
**Total Keywords:** 207

---


## A

### `ANY`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](snapshot_info_cppm_docs.md)

### `All`

```
// Copyright(C) 2024 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](snapshot_info_cppm_docs.md)

### `Apache`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](snapshot_info_cppm_docs.md)

### `actual_row_count_`

```
    TxnTimeStamp row_count_;
    TxnTimeStamp actual_row_count_;
    std::vector<std::shared_ptr<BlockSnapshotInfo>> block_snapshots_;
```

[↑ Back to docs](snapshot_info_cppm_docs.md)

### `agreed`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](snapshot_info_cppm_docs.md)

### `and`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](snapshot_info_cppm_docs.md)

### `apache`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](snapshot_info_cppm_docs.md)

### `applicable`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](snapshot_info_cppm_docs.md)

### `are`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](snapshot_info_cppm_docs.md)


## B

### `BASIS`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](snapshot_info_cppm_docs.md)

### `BlockColumnSnapshotInfo`

```

export struct BlockColumnSnapshotInfo {
    ColumnID column_id_;
```

[↑ Back to docs](snapshot_info_cppm_docs.md)

### `BlockID`

```
export struct BlockSnapshotInfo {
    BlockID block_id_;
    size_t row_count_;
```

[↑ Back to docs](snapshot_info_cppm_docs.md)

### `BlockSnapshotInfo`

```

export struct BlockSnapshotInfo {
    BlockID block_id_;
```

[↑ Back to docs](snapshot_info_cppm_docs.md)

### `base_name_`

```
    std::vector<std::string> full_text_files_; // full text files of the chunk
    std::string base_name_{};
    RowID base_row_id_{};
```

[↑ Back to docs](snapshot_info_cppm_docs.md)

### `base_row_id_`

```
    std::string base_name_{};
    RowID base_row_id_{};
    size_t row_cnt_{};
```

[↑ Back to docs](snapshot_info_cppm_docs.md)

### `begin_ts_`

```
    // TODO: remove these two fields and figure out why they are here in the first place
    // TxnTimeStamp begin_ts_{};
    // TxnTimeStamp commit_t...
```

[↑ Back to docs](snapshot_info_cppm_docs.md)

### `block_dir_`

```
    size_t row_capacity_;
    std::string block_dir_;
    TxnTimeStamp create_ts_;
```

[↑ Back to docs](snapshot_info_cppm_docs.md)

### `block_id_`

```
export struct BlockSnapshotInfo {
    BlockID block_id_;
    size_t row_count_;
```

[↑ Back to docs](snapshot_info_cppm_docs.md)

### `block_json`

```
    nlohmann::json Serialize();
    static std::shared_ptr<BlockColumnSnapshotInfo> Deserialize(const nlohmann::json &column_block_json);
};
```

[↑ Back to docs](snapshot_info_cppm_docs.md)

### `block_snapshots_`

```
    TxnTimeStamp create_ts_;
    std::vector<std::shared_ptr<BlockColumnSnapshotInfo>> column_block_snapshots_;
    std::string fast_rough_filter_;
```

[↑ Back to docs](snapshot_info_cppm_docs.md)

### `bool`

```
                                std::vector<std::string> &restored_file_paths,
                                bool ignore_table_id = false);
};
```

[↑ Back to docs](snapshot_info_cppm_docs.md)


## C

### `CONDITIONS`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](snapshot_info_cppm_docs.md)

### `ChunkID`

```
export struct ChunkIndexSnapshotInfo {
    ChunkID chunk_id_;
    std::string index_filename_;
```

[↑ Back to docs](snapshot_info_cppm_docs.md)

### `ChunkIndexSnapshotInfo`

```

export struct ChunkIndexSnapshotInfo {
    ChunkID chunk_id_;
```

[↑ Back to docs](snapshot_info_cppm_docs.md)

### `ColumnDef`

```
    size_t row_count_{};
    std::vector<std::shared_ptr<ColumnDef>> columns_{};
    std::map<SegmentID, std::shared_ptr<SegmentSnapshotInfo>> segment...
```

[↑ Back to docs](snapshot_info_cppm_docs.md)

### `ColumnID`

```
export struct BlockColumnSnapshotInfo {
    ColumnID column_id_;
    std::string filepath_;
```

[↑ Back to docs](snapshot_info_cppm_docs.md)

### `Copyright`

```
// Copyright(C) 2024 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](snapshot_info_cppm_docs.md)

### `CreateSnapshotMetadataJSON`

```
    std::string ToString() const;
    nlohmann::json CreateSnapshotMetadataJSON() const;
    static std::tuple<std::shared_ptr<TableSnapshotInfo>, Sta...
```

[↑ Back to docs](snapshot_info_cppm_docs.md)

### `chunk`

```
export struct ChunkIndexSnapshotInfo {
    ChunkID chunk_id_;
    std::string index_filename_;
```

[↑ Back to docs](snapshot_info_cppm_docs.md)

### `chunk_id_`

```
export struct ChunkIndexSnapshotInfo {
    ChunkID chunk_id_;
    std::string index_filename_;
```

[↑ Back to docs](snapshot_info_cppm_docs.md)

### `chunk_index_json`

```
    nlohmann::json Serialize();
    static std::shared_ptr<ChunkIndexSnapshotInfo> Deserialize(const nlohmann::json &chunk_index_json);
};
```

[↑ Back to docs](snapshot_info_cppm_docs.md)

### `chunk_index_snapshots_`

```
    SegmentID segment_id_;
    std::vector<std::shared_ptr<ChunkIndexSnapshotInfo>> chunk_index_snapshots_{};
    nlohmann::json Serialize();
```

[↑ Back to docs](snapshot_info_cppm_docs.md)

### `class`

```

export enum class SnapshotType { kUnknown, kDatabaseSnapshot, kTableSnapshot, kSystemSnapshot };

```

[↑ Back to docs](snapshot_info_cppm_docs.md)

### `column_block_json`

```
    nlohmann::json Serialize();
    static std::shared_ptr<BlockColumnSnapshotInfo> Deserialize(const nlohmann::json &column_block_json);
};
```

[↑ Back to docs](snapshot_info_cppm_docs.md)

### `column_block_snapshots_`

```
    TxnTimeStamp create_ts_;
    std::vector<std::shared_ptr<BlockColumnSnapshotInfo>> column_block_snapshots_;
    std::string fast_rough_filter_;
```

[↑ Back to docs](snapshot_info_cppm_docs.md)

### `column_def`

```
import row_id;
import column_def;
import command_statement;
```

[↑ Back to docs](snapshot_info_cppm_docs.md)

### `column_id_`

```
export struct BlockColumnSnapshotInfo {
    ColumnID column_id_;
    std::string filepath_;
```

[↑ Back to docs](snapshot_info_cppm_docs.md)

### `columns_`

```
    size_t row_count_{};
    std::vector<std::shared_ptr<ColumnDef>> columns_{};
    std::map<SegmentID, std::shared_ptr<SegmentSnapshotInfo>> segment...
```

[↑ Back to docs](snapshot_info_cppm_docs.md)

### `command_statement`

```
import column_def;
import command_statement;

```

[↑ Back to docs](snapshot_info_cppm_docs.md)

### `commit_ts`

```
    // TxnTimeStamp begin_ts_{};
    // TxnTimeStamp commit_ts_{};
    TxnTimeStamp max_commit_ts_{};
```

[↑ Back to docs](snapshot_info_cppm_docs.md)

### `commit_ts_`

```
    // TxnTimeStamp begin_ts_{};
    // TxnTimeStamp commit_ts_{};
    TxnTimeStamp max_commit_ts_{};
```

[↑ Back to docs](snapshot_info_cppm_docs.md)

### `compat`

```

import std.compat;
import third_party;
```

[↑ Back to docs](snapshot_info_cppm_docs.md)

### `compliance`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](snapshot_info_cppm_docs.md)

### `const`

```
    size_t version_{1}; // version 1, start from 0.6.0
    Status RestoreSnapshotFiles(const std::string &snapshot_dir,
                              ...
```

[↑ Back to docs](snapshot_info_cppm_docs.md)

### `copy`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](snapshot_info_cppm_docs.md)

### `create_ts_`

```
    std::string block_dir_;
    TxnTimeStamp create_ts_;
    std::vector<std::shared_ptr<BlockColumnSnapshotInfo>> column_block_snapshots_;
```

[↑ Back to docs](snapshot_info_cppm_docs.md)


## D

### `DatabaseSnapshotInfo`

```

export struct DatabaseSnapshotInfo : public SnapshotInfo {
    std::string db_id_str_;
```

[↑ Back to docs](snapshot_info_cppm_docs.md)

### `Deserialize`

```
    nlohmann::json Serialize();
    static std::shared_ptr<BlockColumnSnapshotInfo> Deserialize(const nlohmann::json &column_block_json);
};
```

[↑ Back to docs](snapshot_info_cppm_docs.md)

### `db_comment_`

```
    std::string db_name_;
    std::string db_comment_{};
    std::string db_next_table_id_str_{};
```

[↑ Back to docs](snapshot_info_cppm_docs.md)

### `db_id_str_`

```
export struct TableSnapshotInfo : public SnapshotInfo {
    std::string db_id_str_;
    std::string table_id_str_;
```

[↑ Back to docs](snapshot_info_cppm_docs.md)

### `db_name_`

```
    std::string table_id_str_;
    std::string db_name_;
    std::string table_name_;
```

[↑ Back to docs](snapshot_info_cppm_docs.md)

### `db_next_table_id_str_`

```
    std::string db_comment_{};
    std::string db_next_table_id_str_{};
    std::vector<std::shared_ptr<TableSnapshotInfo>> table_snapshots_{};
```

[↑ Back to docs](snapshot_info_cppm_docs.md)

### `deprecate_ts_`

```
    TxnTimeStamp first_delete_ts_;
    TxnTimeStamp deprecate_ts_;
    TxnTimeStamp create_ts_;
```

[↑ Back to docs](snapshot_info_cppm_docs.md)

### `distributed`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](snapshot_info_cppm_docs.md)


## E

### `either`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](snapshot_info_cppm_docs.md)

### `enum`

```

export enum class SnapshotType { kUnknown, kDatabaseSnapshot, kTableSnapshot, kSystemSnapshot };

```

[↑ Back to docs](snapshot_info_cppm_docs.md)

### `except`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](snapshot_info_cppm_docs.md)

### `export`

```

export module infinity_core:snapshot_info;

```

[↑ Back to docs](snapshot_info_cppm_docs.md)

### `express`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](snapshot_info_cppm_docs.md)


## F

### `false`

```
                                std::vector<std::string> &restored_file_paths,
                                bool ignore_table_id = false);
};
```

[↑ Back to docs](snapshot_info_cppm_docs.md)

### `fast_rough_filter_`

```
    std::vector<std::shared_ptr<BlockColumnSnapshotInfo>> column_block_snapshots_;
    std::string fast_rough_filter_;

```

[↑ Back to docs](snapshot_info_cppm_docs.md)

### `fields`

```
    TxnTimeStamp txn_id_{};
    // TODO: remove these two fields and figure out why they are here in the first place
    // TxnTimeStamp begin_ts_{};
```

[↑ Back to docs](snapshot_info_cppm_docs.md)

### `figure`

```
    TxnTimeStamp txn_id_{};
    // TODO: remove these two fields and figure out why they are here in the first place
    // TxnTimeStamp begin_ts_{};
```

[↑ Back to docs](snapshot_info_cppm_docs.md)

### `file`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](snapshot_info_cppm_docs.md)

### `filepath_`

```
export struct OutlineSnapshotInfo {
    std::string filepath_;
};
```

[↑ Back to docs](snapshot_info_cppm_docs.md)

### `files`

```
                                const std::string &snapshot_name,
                                const std::vector<std::string> &files_to_restore,
  ...
```

[↑ Back to docs](snapshot_info_cppm_docs.md)

### `files_to_restore`

```
                                const std::string &snapshot_name,
                                const std::vector<std::string> &files_to_restore,
  ...
```

[↑ Back to docs](snapshot_info_cppm_docs.md)

### `first`

```
    SegmentStatus status_;
    TxnTimeStamp first_delete_ts_;
    TxnTimeStamp deprecate_ts_;
```

[↑ Back to docs](snapshot_info_cppm_docs.md)

### `first_delete_ts_`

```
    SegmentStatus status_;
    TxnTimeStamp first_delete_ts_;
    TxnTimeStamp deprecate_ts_;
```

[↑ Back to docs](snapshot_info_cppm_docs.md)

### `for`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](snapshot_info_cppm_docs.md)

### `from`

```
    SnapshotScope scope_;
    size_t version_{1}; // version 1, start from 0.6.0
    Status RestoreSnapshotFiles(const std::string &snapshot_dir,
```

[↑ Back to docs](snapshot_info_cppm_docs.md)

### `full`

```
    std::string index_filename_;
    std::vector<std::string> full_text_files_; // full text files of the chunk
    std::string base_name_{};
```

[↑ Back to docs](snapshot_info_cppm_docs.md)

### `full_text_files_`

```
    std::string index_filename_;
    std::vector<std::string> full_text_files_; // full text files of the chunk
    std::string base_name_{};
```

[↑ Back to docs](snapshot_info_cppm_docs.md)


## G

### `GetFiles`

```
    std::vector<std::string> GetIndexFiles() const;
    std::vector<std::string> GetFiles() const;
    Status Serialize(const std::string &save_path, ...
```

[↑ Back to docs](snapshot_info_cppm_docs.md)

### `GetIndexFiles`

```

    std::vector<std::string> GetIndexFiles() const;
    std::vector<std::string> GetFiles() const;
```

[↑ Back to docs](snapshot_info_cppm_docs.md)

### `governing`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](snapshot_info_cppm_docs.md)


## H

### `here`

```
    TxnTimeStamp txn_id_{};
    // TODO: remove these two fields and figure out why they are here in the first place
    // TxnTimeStamp begin_ts_{};
```

[↑ Back to docs](snapshot_info_cppm_docs.md)

### `https`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](snapshot_info_cppm_docs.md)


## I

### `Inc`

```
// Copyright(C) 2024 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](snapshot_info_cppm_docs.md)

### `IndexBase`

```
export struct TableIndexSnapshotInfo {
    std::shared_ptr<IndexBase> index_base_{};
    std::shared_ptr<std::string> index_dir_{};
```

[↑ Back to docs](snapshot_info_cppm_docs.md)

### `InfiniFlow`

```
// Copyright(C) 2024 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](snapshot_info_cppm_docs.md)

### `ignore_table_id`

```
                                std::vector<std::string> &restored_file_paths,
                                bool ignore_table_id = false);
};
```

[↑ Back to docs](snapshot_info_cppm_docs.md)

### `implied`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](snapshot_info_cppm_docs.md)

### `import`

```

import :status;
import :index_base;
```

[↑ Back to docs](snapshot_info_cppm_docs.md)

### `index_base`

```
import :status;
import :index_base;
import :meta_info;
```

[↑ Back to docs](snapshot_info_cppm_docs.md)

### `index_base_`

```
export struct TableIndexSnapshotInfo {
    std::shared_ptr<IndexBase> index_base_{};
    std::shared_ptr<std::string> index_dir_{};
```

[↑ Back to docs](snapshot_info_cppm_docs.md)

### `index_dir_`

```
    std::shared_ptr<IndexBase> index_base_{};
    std::shared_ptr<std::string> index_dir_{};
    std::shared_ptr<std::string> index_id_str_;
```

[↑ Back to docs](snapshot_info_cppm_docs.md)

### `index_filename_`

```
    ChunkID chunk_id_;
    std::string index_filename_;
    std::vector<std::string> full_text_files_; // full text files of the chunk
```

[↑ Back to docs](snapshot_info_cppm_docs.md)

### `index_id_str_`

```
    std::shared_ptr<std::string> index_dir_{};
    std::shared_ptr<std::string> index_id_str_;
    std::vector<std::shared_ptr<SegmentIndexSnapshotInf...
```

[↑ Back to docs](snapshot_info_cppm_docs.md)

### `index_size_`

```
    size_t row_cnt_{};
    size_t index_size_{};
    nlohmann::json Serialize();
```

[↑ Back to docs](snapshot_info_cppm_docs.md)

### `infinity`

```

export module infinity_core:snapshot_info;

```

[↑ Back to docs](snapshot_info_cppm_docs.md)

### `infinity_core`

```

export module infinity_core:snapshot_info;

```

[↑ Back to docs](snapshot_info_cppm_docs.md)


## J

### `json`

```

    nlohmann::json Serialize();
    static std::shared_ptr<BlockColumnSnapshotInfo> Deserialize(const nlohmann::json &column_block_json);
```

[↑ Back to docs](snapshot_info_cppm_docs.md)


## K

### `KIND`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](snapshot_info_cppm_docs.md)


## L

### `LICENSE`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](snapshot_info_cppm_docs.md)

### `License`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](snapshot_info_cppm_docs.md)

### `Licensed`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](snapshot_info_cppm_docs.md)

### `language`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](snapshot_info_cppm_docs.md)

### `law`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](snapshot_info_cppm_docs.md)

### `licenses`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](snapshot_info_cppm_docs.md)

### `limitations`

```
// See the License for the specific language governing permissions and
// limitations under the License.

```

[↑ Back to docs](snapshot_info_cppm_docs.md)

### `longer`

```
    TxnTimeStamp create_ts_{};
    std::string table_entry_dir_{}; // no longer in use
    ColumnID next_column_id_{};
```

[↑ Back to docs](snapshot_info_cppm_docs.md)


## M

### `map`

```
    std::vector<std::shared_ptr<ColumnDef>> columns_{};
    std::map<SegmentID, std::shared_ptr<SegmentSnapshotInfo>> segment_snapshots_{};
    std::m...
```

[↑ Back to docs](snapshot_info_cppm_docs.md)

### `max_commit_ts_`

```
    // TxnTimeStamp commit_ts_{};
    TxnTimeStamp max_commit_ts_{};
    TxnTimeStamp create_ts_{};
```

[↑ Back to docs](snapshot_info_cppm_docs.md)

### `may`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](snapshot_info_cppm_docs.md)

### `meta_info`

```
import :index_base;
import :meta_info;

```

[↑ Back to docs](snapshot_info_cppm_docs.md)

### `module`

```

export module infinity_core:snapshot_info;

```

[↑ Back to docs](snapshot_info_cppm_docs.md)


## N

### `namespace`

```

namespace infinity {

```

[↑ Back to docs](snapshot_info_cppm_docs.md)

### `new_db_id_str`

```
                                const std::string &new_table_id_str,
                                const std::string &new_db_id_str,
               ...
```

[↑ Back to docs](snapshot_info_cppm_docs.md)

### `new_table_id_str`

```
                                const std::vector<std::string> &files_to_restore,
                                const std::string &new_table_id_str,...
```

[↑ Back to docs](snapshot_info_cppm_docs.md)

### `next_column_id_`

```
    std::string table_entry_dir_{}; // no longer in use
    ColumnID next_column_id_{};
    SegmentID unsealed_id_{};
```

[↑ Back to docs](snapshot_info_cppm_docs.md)

### `next_segment_id_`

```
    SegmentID unsealed_id_{};
    SegmentID next_segment_id_{};
    size_t row_count_{};
```

[↑ Back to docs](snapshot_info_cppm_docs.md)

### `nlohmann`

```

    nlohmann::json Serialize();
    static std::shared_ptr<BlockColumnSnapshotInfo> Deserialize(const nlohmann::json &column_block_json);
```

[↑ Back to docs](snapshot_info_cppm_docs.md)

### `not`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](snapshot_info_cppm_docs.md)


## O

### `OutlineSnapshotInfo`

```

export struct OutlineSnapshotInfo {
    std::string filepath_;
```

[↑ Back to docs](snapshot_info_cppm_docs.md)

### `obtain`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](snapshot_info_cppm_docs.md)

### `org`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](snapshot_info_cppm_docs.md)

### `out`

```
    std::string filepath_;
    std::vector<std::shared_ptr<OutlineSnapshotInfo>> outline_snapshots_;

```

[↑ Back to docs](snapshot_info_cppm_docs.md)

### `outline_snapshots_`

```
    std::string filepath_;
    std::vector<std::shared_ptr<OutlineSnapshotInfo>> outline_snapshots_;

```

[↑ Back to docs](snapshot_info_cppm_docs.md)


## P

### `permissions`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](snapshot_info_cppm_docs.md)

### `place`

```
    TxnTimeStamp txn_id_{};
    // TODO: remove these two fields and figure out why they are here in the first place
    // TxnTimeStamp begin_ts_{};
```

[↑ Back to docs](snapshot_info_cppm_docs.md)

### `public`

```

export struct TableSnapshotInfo : public SnapshotInfo {
    std::string db_id_str_;
```

[↑ Back to docs](snapshot_info_cppm_docs.md)


## R

### `RestoreSnapshotFiles`

```
    size_t version_{1}; // version 1, start from 0.6.0
    Status RestoreSnapshotFiles(const std::string &snapshot_dir,
                              ...
```

[↑ Back to docs](snapshot_info_cppm_docs.md)

### `RowID`

```
    std::string base_name_{};
    RowID base_row_id_{};
    size_t row_cnt_{};
```

[↑ Back to docs](snapshot_info_cppm_docs.md)

### `remove`

```
    TxnTimeStamp txn_id_{};
    // TODO: remove these two fields and figure out why they are here in the first place
    // TxnTimeStamp begin_ts_{};
```

[↑ Back to docs](snapshot_info_cppm_docs.md)

### `represent`

```
export struct SnapshotInfo {
    // structure to represent the snapshot
    std::string snapshot_name_;
```

[↑ Back to docs](snapshot_info_cppm_docs.md)

### `required`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](snapshot_info_cppm_docs.md)

### `reserved`

```
// Copyright(C) 2024 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](snapshot_info_cppm_docs.md)

### `restored_file_paths`

```
                                const std::string &new_db_id_str,
                                std::vector<std::string> &restored_file_paths,
     ...
```

[↑ Back to docs](snapshot_info_cppm_docs.md)

### `rights`

```
// Copyright(C) 2024 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](snapshot_info_cppm_docs.md)

### `row_capacity_`

```
    size_t row_count_;
    size_t row_capacity_;
    std::string block_dir_;
```

[↑ Back to docs](snapshot_info_cppm_docs.md)

### `row_cnt_`

```
    RowID base_row_id_{};
    size_t row_cnt_{};
    size_t index_size_{};
```

[↑ Back to docs](snapshot_info_cppm_docs.md)

### `row_count_`

```
    BlockID block_id_;
    size_t row_count_;
    size_t row_capacity_;
```

[↑ Back to docs](snapshot_info_cppm_docs.md)

### `row_id`

```

import row_id;
import column_def;
```

[↑ Back to docs](snapshot_info_cppm_docs.md)


## S

### `See`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](snapshot_info_cppm_docs.md)

### `SegmentID`

```
export struct SegmentSnapshotInfo {
    SegmentID segment_id_;
    std::string segment_dir_;
```

[↑ Back to docs](snapshot_info_cppm_docs.md)

### `SegmentIndexSnapshotInfo`

```

export struct SegmentIndexSnapshotInfo {
    SegmentID segment_id_;
```

[↑ Back to docs](snapshot_info_cppm_docs.md)

### `SegmentSnapshotInfo`

```

export struct SegmentSnapshotInfo {
    SegmentID segment_id_;
```

[↑ Back to docs](snapshot_info_cppm_docs.md)

### `SegmentStatus`

```
    std::string segment_dir_;
    SegmentStatus status_;
    TxnTimeStamp first_delete_ts_;
```

[↑ Back to docs](snapshot_info_cppm_docs.md)

### `Serialize`

```

    nlohmann::json Serialize();
    static std::shared_ptr<BlockColumnSnapshotInfo> Deserialize(const nlohmann::json &column_block_json);
```

[↑ Back to docs](snapshot_info_cppm_docs.md)

### `SnapshotInfo`

```

export struct SnapshotInfo {
    // structure to represent the snapshot
```

[↑ Back to docs](snapshot_info_cppm_docs.md)

### `SnapshotScope`

```
    std::string snapshot_name_;
    SnapshotScope scope_;
    size_t version_{1}; // version 1, start from 0.6.0
```

[↑ Back to docs](snapshot_info_cppm_docs.md)

### `SnapshotType`

```

export enum class SnapshotType { kUnknown, kDatabaseSnapshot, kTableSnapshot, kSystemSnapshot };

```

[↑ Back to docs](snapshot_info_cppm_docs.md)

### `Status`

```
    size_t version_{1}; // version 1, start from 0.6.0
    Status RestoreSnapshotFiles(const std::string &snapshot_dir,
                              ...
```

[↑ Back to docs](snapshot_info_cppm_docs.md)

### `save_path`

```
    std::vector<std::string> GetFiles() const;
    Status Serialize(const std::string &save_path, TxnTimeStamp commit_ts);
    std::string ToString() ...
```

[↑ Back to docs](snapshot_info_cppm_docs.md)

### `scope_`

```
    std::string snapshot_name_;
    SnapshotScope scope_;
    size_t version_{1}; // version 1, start from 0.6.0
```

[↑ Back to docs](snapshot_info_cppm_docs.md)

### `segment_dir_`

```
    SegmentID segment_id_;
    std::string segment_dir_;
    SegmentStatus status_;
```

[↑ Back to docs](snapshot_info_cppm_docs.md)

### `segment_id_`

```
export struct SegmentSnapshotInfo {
    SegmentID segment_id_;
    std::string segment_dir_;
```

[↑ Back to docs](snapshot_info_cppm_docs.md)

### `segment_index_json`

```
    nlohmann::json Serialize();
    static std::shared_ptr<SegmentIndexSnapshotInfo> Deserialize(const nlohmann::json &segment_index_json);
};
```

[↑ Back to docs](snapshot_info_cppm_docs.md)

### `segment_index_snapshots_`

```
    std::shared_ptr<std::string> index_id_str_;
    std::vector<std::shared_ptr<SegmentIndexSnapshotInfo>> segment_index_snapshots_{};
    nlohmann::j...
```

[↑ Back to docs](snapshot_info_cppm_docs.md)

### `segment_json`

```
    nlohmann::json Serialize();
    static std::shared_ptr<SegmentSnapshotInfo> Deserialize(const nlohmann::json &segment_json);
};
```

[↑ Back to docs](snapshot_info_cppm_docs.md)

### `segment_snapshots_`

```
    std::vector<std::shared_ptr<ColumnDef>> columns_{};
    std::map<SegmentID, std::shared_ptr<SegmentSnapshotInfo>> segment_snapshots_{};
    std::m...
```

[↑ Back to docs](snapshot_info_cppm_docs.md)

### `shared_ptr`

```
    std::string filepath_;
    std::vector<std::shared_ptr<OutlineSnapshotInfo>> outline_snapshots_;

```

[↑ Back to docs](snapshot_info_cppm_docs.md)

### `size_t`

```
    SnapshotScope scope_;
    size_t version_{1}; // version 1, start from 0.6.0
    Status RestoreSnapshotFiles(const std::string &snapshot_dir,
```

[↑ Back to docs](snapshot_info_cppm_docs.md)

### `snapshot`

```

export module infinity_core:snapshot_info;

```

[↑ Back to docs](snapshot_info_cppm_docs.md)

### `snapshot_dir`

```
    size_t version_{1}; // version 1, start from 0.6.0
    Status RestoreSnapshotFiles(const std::string &snapshot_dir,
                              ...
```

[↑ Back to docs](snapshot_info_cppm_docs.md)

### `snapshot_info`

```

export module infinity_core:snapshot_info;

```

[↑ Back to docs](snapshot_info_cppm_docs.md)

### `snapshot_meta_json`

```
    static std::tuple<std::shared_ptr<TableSnapshotInfo>, Status> Deserialize(const std::string &snapshot_dir, const std::string &snapshot_name);
    ...
```

[↑ Back to docs](snapshot_info_cppm_docs.md)

### `snapshot_name`

```
    // structure to represent the snapshot
    std::string snapshot_name_;
    SnapshotScope scope_;
```

[↑ Back to docs](snapshot_info_cppm_docs.md)

### `snapshot_name_`

```
    // structure to represent the snapshot
    std::string snapshot_name_;
    SnapshotScope scope_;
```

[↑ Back to docs](snapshot_info_cppm_docs.md)

### `software`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](snapshot_info_cppm_docs.md)

### `specific`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](snapshot_info_cppm_docs.md)

### `start`

```
    SnapshotScope scope_;
    size_t version_{1}; // version 1, start from 0.6.0
    Status RestoreSnapshotFiles(const std::string &snapshot_dir,
```

[↑ Back to docs](snapshot_info_cppm_docs.md)

### `static`

```
    nlohmann::json Serialize();
    static std::shared_ptr<BlockColumnSnapshotInfo> Deserialize(const nlohmann::json &column_block_json);
};
```

[↑ Back to docs](snapshot_info_cppm_docs.md)

### `status`

```

import :status;
import :index_base;
```

[↑ Back to docs](snapshot_info_cppm_docs.md)

### `status_`

```
    std::string segment_dir_;
    SegmentStatus status_;
    TxnTimeStamp first_delete_ts_;
```

[↑ Back to docs](snapshot_info_cppm_docs.md)

### `std`

```

import std.compat;
import third_party;
```

[↑ Back to docs](snapshot_info_cppm_docs.md)

### `string`

```
    // structure to represent the snapshot
    std::string snapshot_name_;
    SnapshotScope scope_;
```

[↑ Back to docs](snapshot_info_cppm_docs.md)

### `struct`

```

export struct SnapshotInfo {
    // structure to represent the snapshot
```

[↑ Back to docs](snapshot_info_cppm_docs.md)

### `structure`

```
export struct SnapshotInfo {
    // structure to represent the snapshot
    std::string snapshot_name_;
```

[↑ Back to docs](snapshot_info_cppm_docs.md)


## T

### `TODO`

```
    TxnTimeStamp txn_id_{};
    // TODO: remove these two fields and figure out why they are here in the first place
    // TxnTimeStamp begin_ts_{};
```

[↑ Back to docs](snapshot_info_cppm_docs.md)

### `TableIndexSnapshotInfo`

```

export struct TableIndexSnapshotInfo {
    std::shared_ptr<IndexBase> index_base_{};
```

[↑ Back to docs](snapshot_info_cppm_docs.md)

### `TableSnapshotInfo`

```

export struct TableSnapshotInfo : public SnapshotInfo {
    std::string db_id_str_;
```

[↑ Back to docs](snapshot_info_cppm_docs.md)

### `ToString`

```
    Status Serialize(const std::string &save_path, TxnTimeStamp commit_ts);
    std::string ToString() const;
    nlohmann::json CreateSnapshotMetadat...
```

[↑ Back to docs](snapshot_info_cppm_docs.md)

### `TxnTimeStamp`

```
    std::string block_dir_;
    TxnTimeStamp create_ts_;
    std::vector<std::shared_ptr<BlockColumnSnapshotInfo>> column_block_snapshots_;
```

[↑ Back to docs](snapshot_info_cppm_docs.md)

### `table_comment_`

```
    std::string table_name_;
    std::string table_comment_{};

```

[↑ Back to docs](snapshot_info_cppm_docs.md)

### `table_entry_dir_`

```
    TxnTimeStamp create_ts_{};
    std::string table_entry_dir_{}; // no longer in use
    ColumnID next_column_id_{};
```

[↑ Back to docs](snapshot_info_cppm_docs.md)

### `table_id_str_`

```
    std::string db_id_str_;
    std::string table_id_str_;
    std::string db_name_;
```

[↑ Back to docs](snapshot_info_cppm_docs.md)

### `table_index_json`

```
    nlohmann::json Serialize();
    static std::shared_ptr<TableIndexSnapshotInfo> Deserialize(const nlohmann::json &table_index_json);
};
```

[↑ Back to docs](snapshot_info_cppm_docs.md)

### `table_index_snapshots_`

```
    std::map<SegmentID, std::shared_ptr<SegmentSnapshotInfo>> segment_snapshots_{};
    std::map<std::string, std::shared_ptr<TableIndexSnapshotInfo>>...
```

[↑ Back to docs](snapshot_info_cppm_docs.md)

### `table_name_`

```
    std::string db_name_;
    std::string table_name_;
    std::string table_comment_{};
```

[↑ Back to docs](snapshot_info_cppm_docs.md)

### `table_snapshots_`

```
    std::string db_next_table_id_str_{};
    std::vector<std::shared_ptr<TableSnapshotInfo>> table_snapshots_{};

```

[↑ Back to docs](snapshot_info_cppm_docs.md)

### `text`

```
    std::string index_filename_;
    std::vector<std::string> full_text_files_; // full text files of the chunk
    std::string base_name_{};
```

[↑ Back to docs](snapshot_info_cppm_docs.md)

### `the`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](snapshot_info_cppm_docs.md)

### `these`

```
    TxnTimeStamp txn_id_{};
    // TODO: remove these two fields and figure out why they are here in the first place
    // TxnTimeStamp begin_ts_{};
```

[↑ Back to docs](snapshot_info_cppm_docs.md)

### `they`

```
    TxnTimeStamp txn_id_{};
    // TODO: remove these two fields and figure out why they are here in the first place
    // TxnTimeStamp begin_ts_{};
```

[↑ Back to docs](snapshot_info_cppm_docs.md)

### `third_party`

```
import std.compat;
import third_party;

```

[↑ Back to docs](snapshot_info_cppm_docs.md)

### `this`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](snapshot_info_cppm_docs.md)

### `tuple`

```
    nlohmann::json CreateSnapshotMetadataJSON() const;
    static std::tuple<std::shared_ptr<TableSnapshotInfo>, Status> Deserialize(const std::string...
```

[↑ Back to docs](snapshot_info_cppm_docs.md)

### `two`

```
    TxnTimeStamp txn_id_{};
    // TODO: remove these two fields and figure out why they are here in the first place
    // TxnTimeStamp begin_ts_{};
```

[↑ Back to docs](snapshot_info_cppm_docs.md)

### `txn_id_`

```

    TxnTimeStamp txn_id_{};
    // TODO: remove these two fields and figure out why they are here in the first place
```

[↑ Back to docs](snapshot_info_cppm_docs.md)


## U

### `Unless`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](snapshot_info_cppm_docs.md)

### `under`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](snapshot_info_cppm_docs.md)

### `unsealed_id_`

```
    ColumnID next_column_id_{};
    SegmentID unsealed_id_{};
    SegmentID next_segment_id_{};
```

[↑ Back to docs](snapshot_info_cppm_docs.md)

### `use`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](snapshot_info_cppm_docs.md)


## V

### `Version`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](snapshot_info_cppm_docs.md)

### `vector`

```
                                const std::string &snapshot_name,
                                const std::vector<std::string> &files_to_restore,
  ...
```

[↑ Back to docs](snapshot_info_cppm_docs.md)

### `version`

```
    SnapshotScope scope_;
    size_t version_{1}; // version 1, start from 0.6.0
    Status RestoreSnapshotFiles(const std::string &snapshot_dir,
```

[↑ Back to docs](snapshot_info_cppm_docs.md)

### `version_`

```
    SnapshotScope scope_;
    size_t version_{1}; // version 1, start from 0.6.0
    Status RestoreSnapshotFiles(const std::string &snapshot_dir,
```

[↑ Back to docs](snapshot_info_cppm_docs.md)


## W

### `WARRANTIES`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](snapshot_info_cppm_docs.md)

### `WITHOUT`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](snapshot_info_cppm_docs.md)

### `why`

```
    TxnTimeStamp txn_id_{};
    // TODO: remove these two fields and figure out why they are here in the first place
    // TxnTimeStamp begin_ts_{};
```

[↑ Back to docs](snapshot_info_cppm_docs.md)

### `with`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](snapshot_info_cppm_docs.md)

### `writing`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](snapshot_info_cppm_docs.md)

### `www`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](snapshot_info_cppm_docs.md)


## Y

### `You`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](snapshot_info_cppm_docs.md)

### `you`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](snapshot_info_cppm_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
