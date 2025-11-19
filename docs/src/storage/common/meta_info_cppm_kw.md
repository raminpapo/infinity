# Keywords Index: meta_info.cppm

**Source:** `src/storage/common/meta_info.cppm`
**Total Keywords:** 153

---


## A

### `ANY`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](meta_info_cppm_docs.md)

### `All`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](meta_info_cppm_docs.md)

### `Apache`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](meta_info_cppm_docs.md)

### `absolute_db_path_`

```
    std::shared_ptr<std::string> db_entry_dir_{};
    std::shared_ptr<std::string> absolute_db_path_{};
    std::shared_ptr<std::string> db_comment_{}...
```

[↑ Back to docs](meta_info_cppm_docs.md)

### `actual_row_count_`

```
    i64 row_count_{};
    i64 actual_row_count_{};
    i64 row_capacity_{};
```

[↑ Back to docs](meta_info_cppm_docs.md)

### `agreed`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](meta_info_cppm_docs.md)

### `and`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](meta_info_cppm_docs.md)

### `apache`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](meta_info_cppm_docs.md)

### `applicable`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](meta_info_cppm_docs.md)


## B

### `BASIS`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](meta_info_cppm_docs.md)

### `BlockColumnInfo`

```

export struct BlockColumnInfo {
    ColumnID column_id_;
```

[↑ Back to docs](meta_info_cppm_docs.md)

### `BlockID`

```
export struct BlockInfo {
    BlockID block_id_;
    std::shared_ptr<std::string> block_dir_{};
```

[↑ Back to docs](meta_info_cppm_docs.md)

### `BlockInfo`

```

export struct BlockInfo {
    BlockID block_id_;
```

[↑ Back to docs](meta_info_cppm_docs.md)

### `block_count_`

```
    std::shared_ptr<std::string> segment_dir_{};
    i64 block_count_{};
    i64 row_count_{};
```

[↑ Back to docs](meta_info_cppm_docs.md)

### `block_dir_`

```
    BlockID block_id_;
    std::shared_ptr<std::string> block_dir_{};
    i64 row_count_{};
```

[↑ Back to docs](meta_info_cppm_docs.md)

### `block_id_`

```
export struct BlockInfo {
    BlockID block_id_;
    std::shared_ptr<std::string> block_dir_{};
```

[↑ Back to docs](meta_info_cppm_docs.md)


## C

### `CONDITIONS`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](meta_info_cppm_docs.md)

### `ColumnDef`

```
    TxnTimeStamp max_commit_ts_{UNCOMMIT_TS};
    std::vector<std::shared_ptr<ColumnDef>> column_defs_{};
    std::string db_id_{};
```

[↑ Back to docs](meta_info_cppm_docs.md)

### `ColumnID`

```
    u64 GetColumnIdByName(const std::string &column_name) const;
    const ColumnDef *GetColumnDefByID(ColumnID column_id) const;
    const ColumnDef ...
```

[↑ Back to docs](meta_info_cppm_docs.md)

### `Copyright`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](meta_info_cppm_docs.md)

### `checkpoint_row_count_`

```
    i64 row_capacity_{};
    i64 checkpoint_row_count_{};
    i64 column_count_{};
```

[↑ Back to docs](meta_info_cppm_docs.md)

### `checkpoint_ts_`

```
    i64 column_count_{};
    TxnTimeStamp checkpoint_ts_{};
    size_t storage_size_{};
```

[↑ Back to docs](meta_info_cppm_docs.md)

### `chunk_count_`

```
    std::shared_ptr<std::string> index_dir_{};
    size_t chunk_count_{};
    std::vector<std::string> files_{};
```

[↑ Back to docs](meta_info_cppm_docs.md)

### `class`

```
export struct WalChunkIndexInfo;
export enum class SegmentStatus : u8;

```

[↑ Back to docs](meta_info_cppm_docs.md)

### `column_count_`

```
    std::shared_ptr<std::string> table_full_dir_{};
    i64 column_count_{};
    i64 segment_count_{};
```

[↑ Back to docs](meta_info_cppm_docs.md)

### `column_def`

```
import create_index_info;
import column_def;

```

[↑ Back to docs](meta_info_cppm_docs.md)

### `column_defs_`

```
    TxnTimeStamp max_commit_ts_{UNCOMMIT_TS};
    std::vector<std::shared_ptr<ColumnDef>> column_defs_{};
    std::string db_id_{};
```

[↑ Back to docs](meta_info_cppm_docs.md)

### `column_id`

```
    u64 GetColumnIdByName(const std::string &column_name) const;
    const ColumnDef *GetColumnDefByID(ColumnID column_id) const;
    const ColumnDef ...
```

[↑ Back to docs](meta_info_cppm_docs.md)

### `column_id_`

```
export struct BlockColumnInfo {
    ColumnID column_id_;
    std::shared_ptr<DataType> data_type_{};
```

[↑ Back to docs](meta_info_cppm_docs.md)

### `column_name`

```
public:
    u64 GetColumnIdByName(const std::string &column_name) const;
    const ColumnDef *GetColumnDefByID(ColumnID column_id) const;
```

[↑ Back to docs](meta_info_cppm_docs.md)

### `compat`

```

import std.compat;
import third_party;
```

[↑ Back to docs](meta_info_cppm_docs.md)

### `compliance`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](meta_info_cppm_docs.md)

### `const`

```
public:
    u64 GetColumnIdByName(const std::string &column_name) const;
    const ColumnDef *GetColumnDefByID(ColumnID column_id) const;
```

[↑ Back to docs](meta_info_cppm_docs.md)

### `copy`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](meta_info_cppm_docs.md)

### `create_index_info`

```
import data_type;
import create_index_info;
import column_def;
```

[↑ Back to docs](meta_info_cppm_docs.md)

### `create_ts_`

```
    std::shared_ptr<std::string> table_comment_{};
    TxnTimeStamp create_ts_{};
    i64 column_count_{};
```

[↑ Back to docs](meta_info_cppm_docs.md)


## D

### `DataType`

```
    ColumnID column_id_;
    std::shared_ptr<DataType> data_type_{};
    std::shared_ptr<std::string> filename_{};
```

[↑ Back to docs](meta_info_cppm_docs.md)

### `DatabaseInfo`

```

export struct DatabaseInfo {
    std::shared_ptr<std::string> db_name_{};
```

[↑ Back to docs](meta_info_cppm_docs.md)

### `data_type`

```

import data_type;
import create_index_info;
```

[↑ Back to docs](meta_info_cppm_docs.md)

### `data_type_`

```
    ColumnID column_id_;
    std::shared_ptr<DataType> data_type_{};
    std::shared_ptr<std::string> filename_{};
```

[↑ Back to docs](meta_info_cppm_docs.md)

### `db_comment_`

```
    std::shared_ptr<std::string> absolute_db_path_{};
    std::shared_ptr<std::string> db_comment_{};
    i64 table_count_{};
```

[↑ Back to docs](meta_info_cppm_docs.md)

### `db_entry_dir_`

```
    std::shared_ptr<std::string> db_name_{};
    std::shared_ptr<std::string> db_entry_dir_{};
    std::shared_ptr<std::string> absolute_db_path_{};
```

[↑ Back to docs](meta_info_cppm_docs.md)

### `db_id_`

```
    std::vector<std::shared_ptr<ColumnDef>> column_defs_{};
    std::string db_id_{};
    std::string table_id_{};
```

[↑ Back to docs](meta_info_cppm_docs.md)

### `db_name_`

```
export struct DatabaseInfo {
    std::shared_ptr<std::string> db_name_{};
    std::shared_ptr<std::string> db_entry_dir_{};
```

[↑ Back to docs](meta_info_cppm_docs.md)

### `default_values`

```

import :default_values;
import :infinity_type;
```

[↑ Back to docs](meta_info_cppm_docs.md)

### `distributed`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](meta_info_cppm_docs.md)


## E

### `either`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](meta_info_cppm_docs.md)

### `enum`

```
export struct WalChunkIndexInfo;
export enum class SegmentStatus : u8;

```

[↑ Back to docs](meta_info_cppm_docs.md)

### `except`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](meta_info_cppm_docs.md)

### `export`

```

export module infinity_core:meta_info;

```

[↑ Back to docs](meta_info_cppm_docs.md)

### `express`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](meta_info_cppm_docs.md)

### `extra_file_count_`

```
    i64 storage_size_{};
    size_t extra_file_count_{};
    std::vector<std::shared_ptr<std::string>> extra_file_names_{};
```

[↑ Back to docs](meta_info_cppm_docs.md)

### `extra_file_names_`

```
    size_t extra_file_count_{};
    std::vector<std::shared_ptr<std::string>> extra_file_names_{};
};
```

[↑ Back to docs](meta_info_cppm_docs.md)


## F

### `file`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](meta_info_cppm_docs.md)

### `filename_`

```
    std::shared_ptr<DataType> data_type_{};
    std::shared_ptr<std::string> filename_{};
    i64 storage_size_{};
```

[↑ Back to docs](meta_info_cppm_docs.md)

### `files_`

```
    size_t storage_size_{};
    std::vector<std::string> files_{};
};
```

[↑ Back to docs](meta_info_cppm_docs.md)

### `for`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](meta_info_cppm_docs.md)


## G

### `GetColumnDefByID`

```
    u64 GetColumnIdByName(const std::string &column_name) const;
    const ColumnDef *GetColumnDefByID(ColumnID column_id) const;
    const ColumnDef ...
```

[↑ Back to docs](meta_info_cppm_docs.md)

### `GetColumnDefByIdx`

```
    const ColumnDef *GetColumnDefByID(ColumnID column_id) const;
    const ColumnDef *GetColumnDefByIdx(size_t idx) const;
    const ColumnDef *GetCol...
```

[↑ Back to docs](meta_info_cppm_docs.md)

### `GetColumnDefByName`

```
    const ColumnDef *GetColumnDefByIdx(size_t idx) const;
    const ColumnDef *GetColumnDefByName(const std::string &column_name) const;
    size_t Ge...
```

[↑ Back to docs](meta_info_cppm_docs.md)

### `GetColumnIdByName`

```
public:
    u64 GetColumnIdByName(const std::string &column_name) const;
    const ColumnDef *GetColumnDefByID(ColumnID column_id) const;
```

[↑ Back to docs](meta_info_cppm_docs.md)

### `GetColumnIdxByID`

```
    const ColumnDef *GetColumnDefByName(const std::string &column_name) const;
    size_t GetColumnIdxByID(ColumnID column_id) const;
};
```

[↑ Back to docs](meta_info_cppm_docs.md)

### `governing`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](meta_info_cppm_docs.md)


## H

### `https`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](meta_info_cppm_docs.md)


## I

### `Inc`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](meta_info_cppm_docs.md)

### `IndexType`

```
    SegmentID segment_id_{};
    IndexType index_type_{};
    std::shared_ptr<std::string> index_dir_{};
```

[↑ Back to docs](meta_info_cppm_docs.md)

### `InfiniFlow`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](meta_info_cppm_docs.md)

### `i64`

```
    std::shared_ptr<std::string> db_comment_{};
    i64 table_count_{};
};
```

[↑ Back to docs](meta_info_cppm_docs.md)

### `idx`

```
    const ColumnDef *GetColumnDefByID(ColumnID column_id) const;
    const ColumnDef *GetColumnDefByIdx(size_t idx) const;
    const ColumnDef *GetCol...
```

[↑ Back to docs](meta_info_cppm_docs.md)

### `implied`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](meta_info_cppm_docs.md)

### `import`

```

import :default_values;
import :infinity_type;
```

[↑ Back to docs](meta_info_cppm_docs.md)

### `index_column_ids_`

```
    std::shared_ptr<std::string> index_other_params_{};
    std::shared_ptr<std::string> index_column_ids_{};
    std::shared_ptr<std::string> index_c...
```

[↑ Back to docs](meta_info_cppm_docs.md)

### `index_column_names_`

```
    std::shared_ptr<std::string> index_column_ids_{};
    std::shared_ptr<std::string> index_column_names_{};
};
```

[↑ Back to docs](meta_info_cppm_docs.md)

### `index_comment_`

```
    std::shared_ptr<std::string> index_name_{};
    std::shared_ptr<std::string> index_comment_{};
    std::shared_ptr<std::string> index_entry_dir_{}...
```

[↑ Back to docs](meta_info_cppm_docs.md)

### `index_dir_`

```
    IndexType index_type_{};
    std::shared_ptr<std::string> index_dir_{};
    size_t chunk_count_{};
```

[↑ Back to docs](meta_info_cppm_docs.md)

### `index_entry_dir_`

```
    std::shared_ptr<std::string> index_comment_{};
    std::shared_ptr<std::string> index_entry_dir_{};
    i64 segment_index_count_{};
```

[↑ Back to docs](meta_info_cppm_docs.md)

### `index_name_`

```
export struct TableIndexInfo {
    std::shared_ptr<std::string> index_name_{};
    std::shared_ptr<std::string> index_comment_{};
```

[↑ Back to docs](meta_info_cppm_docs.md)

### `index_other_params_`

```
    std::shared_ptr<std::string> index_type_{};
    std::shared_ptr<std::string> index_other_params_{};
    std::shared_ptr<std::string> index_column_...
```

[↑ Back to docs](meta_info_cppm_docs.md)

### `index_type_`

```
    i64 segment_index_count_{};
    std::shared_ptr<std::string> index_type_{};
    std::shared_ptr<std::string> index_other_params_{};
```

[↑ Back to docs](meta_info_cppm_docs.md)

### `infinity`

```

export module infinity_core:meta_info;

```

[↑ Back to docs](meta_info_cppm_docs.md)

### `infinity_core`

```

export module infinity_core:meta_info;

```

[↑ Back to docs](meta_info_cppm_docs.md)

### `infinity_type`

```
import :default_values;
import :infinity_type;

```

[↑ Back to docs](meta_info_cppm_docs.md)


## K

### `KIND`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](meta_info_cppm_docs.md)


## L

### `LICENSE`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](meta_info_cppm_docs.md)

### `License`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](meta_info_cppm_docs.md)

### `Licensed`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](meta_info_cppm_docs.md)

### `language`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](meta_info_cppm_docs.md)

### `law`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](meta_info_cppm_docs.md)

### `licenses`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](meta_info_cppm_docs.md)

### `limitations`

```
// See the License for the specific language governing permissions and
// limitations under the License.

```

[↑ Back to docs](meta_info_cppm_docs.md)


## M

### `max_commit_ts_`

```
    i64 segment_count_{};
    TxnTimeStamp max_commit_ts_{UNCOMMIT_TS};
    std::vector<std::shared_ptr<ColumnDef>> column_defs_{};
```

[↑ Back to docs](meta_info_cppm_docs.md)

### `may`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](meta_info_cppm_docs.md)

### `meta_info`

```

export module infinity_core:meta_info;

```

[↑ Back to docs](meta_info_cppm_docs.md)

### `module`

```

export module infinity_core:meta_info;

```

[↑ Back to docs](meta_info_cppm_docs.md)


## N

### `namespace`

```

namespace infinity {

```

[↑ Back to docs](meta_info_cppm_docs.md)

### `not`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](meta_info_cppm_docs.md)


## O

### `obtain`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](meta_info_cppm_docs.md)

### `org`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](meta_info_cppm_docs.md)


## P

### `permissions`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](meta_info_cppm_docs.md)

### `public`

```

public:
    u64 GetColumnIdByName(const std::string &column_name) const;
```

[↑ Back to docs](meta_info_cppm_docs.md)


## R

### `required`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](meta_info_cppm_docs.md)

### `reserved`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](meta_info_cppm_docs.md)

### `rights`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](meta_info_cppm_docs.md)

### `row_capacity_`

```
    i64 actual_row_count_{};
    i64 row_capacity_{};
    i64 column_count_{};
```

[↑ Back to docs](meta_info_cppm_docs.md)

### `row_count_`

```
    i64 block_count_{};
    i64 row_count_{};
    i64 actual_row_count_{};
```

[↑ Back to docs](meta_info_cppm_docs.md)


## S

### `See`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](meta_info_cppm_docs.md)

### `SegmentID`

```
export struct SegmentInfo {
    SegmentID segment_id_{};
    SegmentStatus status_{};
```

[↑ Back to docs](meta_info_cppm_docs.md)

### `SegmentIndexInfo`

```

export struct SegmentIndexInfo {
    SegmentID segment_id_{};
```

[↑ Back to docs](meta_info_cppm_docs.md)

### `SegmentInfo`

```

export struct SegmentInfo {
    SegmentID segment_id_{};
```

[↑ Back to docs](meta_info_cppm_docs.md)

### `SegmentStatus`

```
export struct WalChunkIndexInfo;
export enum class SegmentStatus : u8;

```

[↑ Back to docs](meta_info_cppm_docs.md)

### `segment_count_`

```
    i64 column_count_{};
    i64 segment_count_{};
    TxnTimeStamp max_commit_ts_{UNCOMMIT_TS};
```

[↑ Back to docs](meta_info_cppm_docs.md)

### `segment_dir_`

```
    SegmentStatus status_{};
    std::shared_ptr<std::string> segment_dir_{};
    i64 block_count_{};
```

[↑ Back to docs](meta_info_cppm_docs.md)

### `segment_id_`

```
export struct SegmentInfo {
    SegmentID segment_id_{};
    SegmentStatus status_{};
```

[↑ Back to docs](meta_info_cppm_docs.md)

### `segment_index_count_`

```
    std::shared_ptr<std::string> index_entry_dir_{};
    i64 segment_index_count_{};
    std::shared_ptr<std::string> index_type_{};
```

[↑ Back to docs](meta_info_cppm_docs.md)

### `shared_ptr`

```
export struct DatabaseInfo {
    std::shared_ptr<std::string> db_name_{};
    std::shared_ptr<std::string> db_entry_dir_{};
```

[↑ Back to docs](meta_info_cppm_docs.md)

### `size_t`

```
    const ColumnDef *GetColumnDefByID(ColumnID column_id) const;
    const ColumnDef *GetColumnDefByIdx(size_t idx) const;
    const ColumnDef *GetCol...
```

[↑ Back to docs](meta_info_cppm_docs.md)

### `software`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](meta_info_cppm_docs.md)

### `specific`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](meta_info_cppm_docs.md)

### `status_`

```
    SegmentID segment_id_{};
    SegmentStatus status_{};
    std::shared_ptr<std::string> segment_dir_{};
```

[↑ Back to docs](meta_info_cppm_docs.md)

### `std`

```

import std.compat;
import third_party;
```

[↑ Back to docs](meta_info_cppm_docs.md)

### `storage_size_`

```
    i64 column_count_{};
    size_t storage_size_{};
    std::vector<std::string> files_{};
```

[↑ Back to docs](meta_info_cppm_docs.md)

### `string`

```
export struct DatabaseInfo {
    std::shared_ptr<std::string> db_name_{};
    std::shared_ptr<std::string> db_entry_dir_{};
```

[↑ Back to docs](meta_info_cppm_docs.md)

### `struct`

```

export struct WalChunkIndexInfo;
export enum class SegmentStatus : u8;
```

[↑ Back to docs](meta_info_cppm_docs.md)


## T

### `TableDetail`

```

export struct TableDetail {
    std::shared_ptr<std::string> db_name_{};
```

[↑ Back to docs](meta_info_cppm_docs.md)

### `TableIndexInfo`

```

export struct TableIndexInfo {
    std::shared_ptr<std::string> index_name_{};
```

[↑ Back to docs](meta_info_cppm_docs.md)

### `TableInfo`

```

export struct TableInfo {
    std::shared_ptr<std::string> db_name_{};
```

[↑ Back to docs](meta_info_cppm_docs.md)

### `TxnTimeStamp`

```
    i64 segment_count_{};
    TxnTimeStamp max_commit_ts_{UNCOMMIT_TS};
    std::vector<std::shared_ptr<ColumnDef>> column_defs_{};
```

[↑ Back to docs](meta_info_cppm_docs.md)

### `table_comment_`

```
    std::shared_ptr<std::string> table_name_{};
    std::shared_ptr<std::string> table_comment_{};
    std::shared_ptr<std::string> table_full_dir_{};
```

[↑ Back to docs](meta_info_cppm_docs.md)

### `table_count_`

```
    std::shared_ptr<std::string> db_comment_{};
    i64 table_count_{};
};
```

[↑ Back to docs](meta_info_cppm_docs.md)

### `table_full_dir_`

```
    std::shared_ptr<std::string> table_comment_{};
    std::shared_ptr<std::string> table_full_dir_{};
    i64 column_count_{};
```

[↑ Back to docs](meta_info_cppm_docs.md)

### `table_id_`

```
    std::string db_id_{};
    std::string table_id_{};
    std::string table_key_{};
```

[↑ Back to docs](meta_info_cppm_docs.md)

### `table_key_`

```
    std::string table_id_{};
    std::string table_key_{};

```

[↑ Back to docs](meta_info_cppm_docs.md)

### `table_name_`

```
    std::shared_ptr<std::string> db_name_{};
    std::shared_ptr<std::string> table_name_{};
    std::shared_ptr<std::string> table_comment_{};
```

[↑ Back to docs](meta_info_cppm_docs.md)

### `the`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](meta_info_cppm_docs.md)

### `third_party`

```
import std.compat;
import third_party;

```

[↑ Back to docs](meta_info_cppm_docs.md)

### `this`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](meta_info_cppm_docs.md)


## U

### `UNCOMMIT_TS`

```
    i64 segment_count_{};
    TxnTimeStamp max_commit_ts_{UNCOMMIT_TS};
    std::vector<std::shared_ptr<ColumnDef>> column_defs_{};
```

[↑ Back to docs](meta_info_cppm_docs.md)

### `Unless`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](meta_info_cppm_docs.md)

### `u64`

```
public:
    u64 GetColumnIdByName(const std::string &column_name) const;
    const ColumnDef *GetColumnDefByID(ColumnID column_id) const;
```

[↑ Back to docs](meta_info_cppm_docs.md)

### `under`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](meta_info_cppm_docs.md)

### `use`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](meta_info_cppm_docs.md)


## V

### `Version`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](meta_info_cppm_docs.md)

### `ViewDetail`

```

export struct ViewDetail {
    std::shared_ptr<std::string> db_name_{};
```

[↑ Back to docs](meta_info_cppm_docs.md)

### `vector`

```
    TxnTimeStamp max_commit_ts_{UNCOMMIT_TS};
    std::vector<std::shared_ptr<ColumnDef>> column_defs_{};
    std::string db_id_{};
```

[↑ Back to docs](meta_info_cppm_docs.md)

### `view_name_`

```
    std::shared_ptr<std::string> db_name_{};
    std::shared_ptr<std::string> view_name_{};
    i64 column_count_{};
```

[↑ Back to docs](meta_info_cppm_docs.md)


## W

### `WARRANTIES`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](meta_info_cppm_docs.md)

### `WITHOUT`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](meta_info_cppm_docs.md)

### `WalChunkIndexInfo`

```

export struct WalChunkIndexInfo;
export enum class SegmentStatus : u8;
```

[↑ Back to docs](meta_info_cppm_docs.md)

### `with`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](meta_info_cppm_docs.md)

### `writing`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](meta_info_cppm_docs.md)

### `www`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](meta_info_cppm_docs.md)


## Y

### `You`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](meta_info_cppm_docs.md)

### `you`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](meta_info_cppm_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
