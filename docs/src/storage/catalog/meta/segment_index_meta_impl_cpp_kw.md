# Keywords Index: segment_index_meta_impl.cpp

**Source:** `src/storage/catalog/meta/segment_index_meta_impl.cpp`
**Total Keywords:** 259

---


## A

### `ANY`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](segment_index_meta_impl_cpp_docs.md)

### `AddChunkIndexID1`

```

Status SegmentIndexMeta::AddChunkIndexID1(ChunkID chunk_id, NewTxn *new_txn) {

```

[↑ Back to docs](segment_index_meta_impl_cpp_docs.md)

### `AddMetaKeyForCommit`

```
            commit_ts_str = "-1"; // Wait for commit
            new_txn->AddMetaKeyForCommit(chunk_id_key);
            break;
```

[↑ Back to docs](segment_index_meta_impl_cpp_docs.md)

### `All`

```
// Copyright(C) 2024 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](segment_index_meta_impl_cpp_docs.md)

### `Apache`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](segment_index_meta_impl_cpp_docs.md)

### `added`

```
Status SegmentIndexMeta::InitSet1() {
    // next_chunk_id is not set in InitSet1, it will be set when the first chunk is added.
    return Status::OK...
```

[↑ Back to docs](segment_index_meta_impl_cpp_docs.md)

### `agreed`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](segment_index_meta_impl_cpp_docs.md)

### `all`

```
    {
        // Remove all chunk ids
        TableMeta &table_meta = table_index_meta_.table_meta();
```

[↑ Back to docs](segment_index_meta_impl_cpp_docs.md)

### `and`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](segment_index_meta_impl_cpp_docs.md)

### `apache`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](segment_index_meta_impl_cpp_docs.md)

### `applicable`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](segment_index_meta_impl_cpp_docs.md)

### `auto`

```
    if (!chunk_ids_) {
        auto status = LoadChunkIDs1();
        if (!status.ok()) {
```

[↑ Back to docs](segment_index_meta_impl_cpp_docs.md)


## B

### `BASIS`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](segment_index_meta_impl_cpp_docs.md)

### `before`

```
            }
            // the key is committed before the txn or the key isn't committed
            chunk_ids.push_back(chunk_id);
```

[↑ Back to docs](segment_index_meta_impl_cpp_docs.md)

### `begin`

```
SegmentIndexMeta::SegmentIndexMeta(SegmentID segment_id, TableIndexMeta &table_index_meta)
    : begin_ts_(table_index_meta.table_meta().begin_ts()), ...
```

[↑ Back to docs](segment_index_meta_impl_cpp_docs.md)

### `begin_ts`

```
SegmentIndexMeta::SegmentIndexMeta(SegmentID segment_id, TableIndexMeta &table_index_meta)
    : begin_ts_(table_index_meta.table_meta().begin_ts()), ...
```

[↑ Back to docs](segment_index_meta_impl_cpp_docs.md)

### `begin_ts_`

```
SegmentIndexMeta::SegmentIndexMeta(SegmentID segment_id, TableIndexMeta &table_index_meta)
    : begin_ts_(table_index_meta.table_meta().begin_ts()), ...
```

[↑ Back to docs](segment_index_meta_impl_cpp_docs.md)

### `bool`

```

std::shared_ptr<MemIndex> SegmentIndexMeta::GetMemIndex(bool for_update) {
    std::string mem_index_key = GetSegmentIndexTag("mem_index");
```

[↑ Back to docs](segment_index_meta_impl_cpp_docs.md)

### `break`

```
                chunk_ids_->erase(it);
                break;
            }
```

[↑ Back to docs](segment_index_meta_impl_cpp_docs.md)


## C

### `CONDITIONS`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](segment_index_meta_impl_cpp_docs.md)

### `CatalogIdxChunkKey`

```
        std::string chunk_id_key =
            KeyEncode::CatalogIdxChunkKey(table_meta.db_id_str(), table_meta.table_id_str(), table_index_meta_.inde...
```

[↑ Back to docs](segment_index_meta_impl_cpp_docs.md)

### `CatalogIdxChunkPrefix`

```
        std::string chunk_id_prefix =
            KeyEncode::CatalogIdxChunkPrefix(table_meta.db_id_str(), table_meta.table_id_str(), table_index_meta...
```

[↑ Back to docs](segment_index_meta_impl_cpp_docs.md)

### `CatalogIdxSegmentTagKey`

```
    const TableMeta &table_meta = table_index_meta_.table_meta();
    return KeyEncode::CatalogIdxSegmentTagKey(table_meta.db_id_str(), table_meta.tab...
```

[↑ Back to docs](segment_index_meta_impl_cpp_docs.md)

### `ChunkID`

```

Status SegmentIndexMeta::GetNextChunkID(ChunkID &chunk_id) {
    std::lock_guard<std::mutex> lock(mtx_);
```

[↑ Back to docs](segment_index_meta_impl_cpp_docs.md)

### `ChunkIndexMeta`

```
    for (auto &chunk_id : *chunk_ids_) {
        ChunkIndexMeta chunk_index_meta(chunk_id, *this);
        std::vector<std::string> chunk_index_files;
```

[↑ Back to docs](segment_index_meta_impl_cpp_docs.md)

### `Clear`

```
    if (usage_flag == UsageFlag::kOther) {
        // Clear mem index
        std::shared_ptr<MemIndex> mem_index = GetMemIndex();
```

[↑ Back to docs](segment_index_meta_impl_cpp_docs.md)

### `ClearMemIndex`

```
        if (mem_index != nullptr) {
            mem_index->ClearMemIndex();
        }
```

[↑ Back to docs](segment_index_meta_impl_cpp_docs.md)

### `CommitTS`

```
        case TxnState::kCommitted: {
            commit_ts_str = fmt::format("{}", new_txn->CommitTS());
            break;
```

[↑ Back to docs](segment_index_meta_impl_cpp_docs.md)

### `Copyright`

```
// Copyright(C) 2024 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](segment_index_meta_impl_cpp_docs.md)

### `can`

```
        // If next_chunk_id is not found, it means the segment index is empty.
        // We can use chunk id 0 and set the next_chunk_id to 1.
      ...
```

[↑ Back to docs](segment_index_meta_impl_cpp_docs.md)

### `case`

```
    switch (new_txn->GetTxnState()) {
        case TxnState::kStarted: {
            commit_ts_str = "-1"; // Wait for commit
```

[↑ Back to docs](segment_index_meta_impl_cpp_docs.md)

### `chunk`

```
import :meta_info;
import :chunk_index_meta;
import :new_txn;
```

[↑ Back to docs](segment_index_meta_impl_cpp_docs.md)

### `chunk_commit_ts`

```
        if (is_chunk_id) {
            TxnTimeStamp chunk_commit_ts = std::stoull(iter->Value().ToString());
            if (chunk_commit_ts > begin_t...
```

[↑ Back to docs](segment_index_meta_impl_cpp_docs.md)

### `chunk_count_`

```
    segment_index_info->index_dir_ = GetSegmentIndexDir();
    segment_index_info->chunk_count_ = chunk_ids_.value().size();
    segment_index_info->f...
```

[↑ Back to docs](segment_index_meta_impl_cpp_docs.md)

### `chunk_id`

```

Status SegmentIndexMeta::GetNextChunkID(ChunkID &chunk_id) {
    std::lock_guard<std::mutex> lock(mtx_);
```

[↑ Back to docs](segment_index_meta_impl_cpp_docs.md)

### `chunk_id_key`

```
    next_chunk_id_ = chunk_id;
    std::string next_chunk_id_key = GetSegmentIndexTag("next_chunk_id");
    std::string next_chunk_id_str = std::to_st...
```

[↑ Back to docs](segment_index_meta_impl_cpp_docs.md)

### `chunk_id_prefix`

```
        TableMeta &table_meta = table_index_meta_.table_meta();
        std::string chunk_id_prefix =
            KeyEncode::CatalogIdxChunkPrefix(tab...
```

[↑ Back to docs](segment_index_meta_impl_cpp_docs.md)

### `chunk_ids`

```
std::tuple<std::vector<ChunkID> *, Status> SegmentIndexMeta::GetChunkIDs1() {
    if (!chunk_ids_) {
        auto status = LoadChunkIDs1();
```

[↑ Back to docs](segment_index_meta_impl_cpp_docs.md)

### `chunk_ids_`

```
std::tuple<std::vector<ChunkID> *, Status> SegmentIndexMeta::GetChunkIDs1() {
    if (!chunk_ids_) {
        auto status = LoadChunkIDs1();
```

[↑ Back to docs](segment_index_meta_impl_cpp_docs.md)

### `chunk_index_files`

```
        ChunkIndexMeta chunk_index_meta(chunk_id, *this);
        std::vector<std::string> chunk_index_files;
        status = chunk_index_meta.FilePa...
```

[↑ Back to docs](segment_index_meta_impl_cpp_docs.md)

### `chunk_index_meta`

```
import :meta_info;
import :chunk_index_meta;
import :new_txn;
```

[↑ Back to docs](segment_index_meta_impl_cpp_docs.md)

### `chunk_index_snapshot`

```
        ChunkIndexMeta chunk_index_meta(chunk_id, *this);
        auto [chunk_index_snapshot, chunk_index_status] = chunk_index_meta.MapMetaToSnapShot...
```

[↑ Back to docs](segment_index_meta_impl_cpp_docs.md)

### `chunk_index_snapshots_`

```
        }
        segment_index_snapshot_info->chunk_index_snapshots_.push_back(chunk_index_snapshot);
    }
```

[↑ Back to docs](segment_index_meta_impl_cpp_docs.md)

### `chunk_index_status`

```
        ChunkIndexMeta chunk_index_meta(chunk_id, *this);
        auto [chunk_index_snapshot, chunk_index_status] = chunk_index_meta.MapMetaToSnapShot...
```

[↑ Back to docs](segment_index_meta_impl_cpp_docs.md)

### `code_`

```
        // We can use chunk id 0 and set the next_chunk_id to 1.
        if (status.code_ == ErrorCode::kNotFound) {
            next_chunk_id_ = 0;
```

[↑ Back to docs](segment_index_meta_impl_cpp_docs.md)

### `commit`

```
SegmentIndexMeta::SegmentIndexMeta(SegmentID segment_id, TableIndexMeta &table_index_meta)
    : begin_ts_(table_index_meta.table_meta().begin_ts()), ...
```

[↑ Back to docs](segment_index_meta_impl_cpp_docs.md)

### `commit_ts`

```
SegmentIndexMeta::SegmentIndexMeta(SegmentID segment_id, TableIndexMeta &table_index_meta)
    : begin_ts_(table_index_meta.table_meta().begin_ts()), ...
```

[↑ Back to docs](segment_index_meta_impl_cpp_docs.md)

### `commit_ts_`

```
SegmentIndexMeta::SegmentIndexMeta(SegmentID segment_id, TableIndexMeta &table_index_meta)
    : begin_ts_(table_index_meta.table_meta().begin_ts()), ...
```

[↑ Back to docs](segment_index_meta_impl_cpp_docs.md)

### `commit_ts_str`

```
        KeyEncode::CatalogIdxChunkKey(table_meta.db_id_str(), table_meta.table_id_str(), table_index_meta_.index_id_str(), segment_id_, chunk_id);
   ...
```

[↑ Back to docs](segment_index_meta_impl_cpp_docs.md)

### `committed`

```
            }
            // the key is committed before the txn or the key isn't committed
            chunk_ids.push_back(chunk_id);
```

[↑ Back to docs](segment_index_meta_impl_cpp_docs.md)

### `compliance`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](segment_index_meta_impl_cpp_docs.md)

### `const`

```

Status SegmentIndexMeta::RemoveChunkIDs(const std::vector<ChunkID> &chunk_ids) {
    TableMeta &table_meta = table_index_meta_.table_meta();
```

[↑ Back to docs](segment_index_meta_impl_cpp_docs.md)

### `continue`

```
                iter->Next();
                continue;
            }
```

[↑ Back to docs](segment_index_meta_impl_cpp_docs.md)

### `copy`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](segment_index_meta_impl_cpp_docs.md)

### `create_index_info`

```

import create_index_info;

```

[↑ Back to docs](segment_index_meta_impl_cpp_docs.md)


## D

### `Delete`

```
            KeyEncode::CatalogIdxChunkKey(table_meta.db_id_str(), table_meta.table_id_str(), table_index_meta_.index_id_str(), segment_id_, chunk_id);...
```

[↑ Back to docs](segment_index_meta_impl_cpp_docs.md)

### `DropMemIndexByMemIndexKey`

```
        NewCatalog *new_catalog = InfinityContext::instance().storage()->new_catalog();
        Status status = new_catalog->DropMemIndexByMemIndexKey...
```

[↑ Back to docs](segment_index_meta_impl_cpp_docs.md)

### `db_id_str`

```
        std::string chunk_id_key =
            KeyEncode::CatalogIdxChunkKey(table_meta.db_id_str(), table_meta.table_id_str(), table_index_meta_.inde...
```

[↑ Back to docs](segment_index_meta_impl_cpp_docs.md)

### `default`

```

SegmentIndexMeta::~SegmentIndexMeta() = default;

```

[↑ Back to docs](segment_index_meta_impl_cpp_docs.md)

### `distributed`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](segment_index_meta_impl_cpp_docs.md)


## E

### `ErrorCode`

```
        // We can use chunk id 0 and set the next_chunk_id to 1.
        if (status.code_ == ErrorCode::kNotFound) {
            next_chunk_id_ = 0;
```

[↑ Back to docs](segment_index_meta_impl_cpp_docs.md)

### `ExtractU64FromStringSuffix`

```
        std::string key = iter->Key().ToString();
        auto [chunk_id, is_chunk_id] = ExtractU64FromStringSuffix(key, chunk_id_prefix.size());
    ...
```

[↑ Back to docs](segment_index_meta_impl_cpp_docs.md)

### `either`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](segment_index_meta_impl_cpp_docs.md)

### `else`

```
            next_chunk_id_ = 0;
        } else if (!status.ok()) {
            return {chunk_id, status};
```

[↑ Back to docs](segment_index_meta_impl_cpp_docs.md)

### `empty`

```
        Status status = LoadNextChunkID();
        // If next_chunk_id is not found, it means the segment index is empty.
        // We can use chunk ...
```

[↑ Back to docs](segment_index_meta_impl_cpp_docs.md)

### `end`

```

        for (auto it = chunk_ids_->begin(); it != chunk_ids_->end(); ++it) {
            if (*it == chunk_id) {
```

[↑ Back to docs](segment_index_meta_impl_cpp_docs.md)

### `erase`

```
            if (*it == chunk_id) {
                chunk_ids_->erase(it);
                break;
```

[↑ Back to docs](segment_index_meta_impl_cpp_docs.md)

### `except`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](segment_index_meta_impl_cpp_docs.md)

### `express`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](segment_index_meta_impl_cpp_docs.md)


## F

### `FilePaths`

```
        std::vector<std::string> chunk_index_files;
        status = chunk_index_meta.FilePaths(chunk_index_files);
        if (!status.ok()) {
```

[↑ Back to docs](segment_index_meta_impl_cpp_docs.md)

### `file`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](segment_index_meta_impl_cpp_docs.md)

### `files_`

```
    segment_index_info->chunk_count_ = chunk_ids_.value().size();
    segment_index_info->files_ = std::move(segment_index_files);
    return segment_...
```

[↑ Back to docs](segment_index_meta_impl_cpp_docs.md)

### `first`

```
Status SegmentIndexMeta::InitSet1() {
    // next_chunk_id is not set in InitSet1, it will be set when the first chunk is added.
    return Status::OK...
```

[↑ Back to docs](segment_index_meta_impl_cpp_docs.md)

### `fmt`

```
        case TxnState::kCommitted: {
            commit_ts_str = fmt::format("{}", new_txn->CommitTS());
            break;
```

[↑ Back to docs](segment_index_meta_impl_cpp_docs.md)

### `for`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](segment_index_meta_impl_cpp_docs.md)

### `for_update`

```

std::shared_ptr<MemIndex> SegmentIndexMeta::GetMemIndex(bool for_update) {
    std::string mem_index_key = GetSegmentIndexTag("mem_index");
```

[↑ Back to docs](segment_index_meta_impl_cpp_docs.md)

### `format`

```
        case TxnState::kCommitted: {
            commit_ts_str = fmt::format("{}", new_txn->CommitTS());
            break;
```

[↑ Back to docs](segment_index_meta_impl_cpp_docs.md)

### `found`

```
        Status status = LoadNextChunkID();
        // If next_chunk_id is not found, it means the segment index is empty.
        // We can use chunk ...
```

[↑ Back to docs](segment_index_meta_impl_cpp_docs.md)

### `ft_info`

```
    {
        // Remove ft_info tag
        std::string ft_info_key = GetSegmentIndexTag("ft_info");
```

[↑ Back to docs](segment_index_meta_impl_cpp_docs.md)

### `ft_info_`

```
        // Remove ft_info tag
        std::string ft_info_key = GetSegmentIndexTag("ft_info");
        Status status = kv_instance_.Delete(ft_info_key...
```

[↑ Back to docs](segment_index_meta_impl_cpp_docs.md)

### `ft_info_key`

```
        // Remove ft_info tag
        std::string ft_info_key = GetSegmentIndexTag("ft_info");
        Status status = kv_instance_.Delete(ft_info_key...
```

[↑ Back to docs](segment_index_meta_impl_cpp_docs.md)


## G

### `Get`

```

Status SegmentIndexMeta::GetNextChunkID(ChunkID &chunk_id) {
    std::lock_guard<std::mutex> lock(mtx_);
```

[↑ Back to docs](segment_index_meta_impl_cpp_docs.md)

### `GetAndSetNextChunkID`

```

std::tuple<ChunkID, Status> SegmentIndexMeta::GetAndSetNextChunkID() {
    std::lock_guard<std::mutex> lock(mtx_);
```

[↑ Back to docs](segment_index_meta_impl_cpp_docs.md)

### `GetChunkIDs1`

```

std::tuple<std::vector<ChunkID> *, Status> SegmentIndexMeta::GetChunkIDs1() {
    if (!chunk_ids_) {
```

[↑ Back to docs](segment_index_meta_impl_cpp_docs.md)

### `GetIndexBase`

```
    {
        auto [index_base, status] = table_index_meta_.GetIndexBase();
        if (!status.ok()) {
```

[↑ Back to docs](segment_index_meta_impl_cpp_docs.md)

### `GetIterator`

```
            KeyEncode::CatalogIdxChunkPrefix(table_meta.db_id_str(), table_meta.table_id_str(), table_index_meta_.index_id_str(), segment_id_);
      ...
```

[↑ Back to docs](segment_index_meta_impl_cpp_docs.md)

### `GetMemIndex`

```
        // Clear mem index
        std::shared_ptr<MemIndex> mem_index = GetMemIndex();
        if (mem_index != nullptr) {
```

[↑ Back to docs](segment_index_meta_impl_cpp_docs.md)

### `GetNextChunkID`

```

Status SegmentIndexMeta::GetNextChunkID(ChunkID &chunk_id) {
    std::lock_guard<std::mutex> lock(mtx_);
```

[↑ Back to docs](segment_index_meta_impl_cpp_docs.md)

### `GetSegmentIndexDir`

```

std::shared_ptr<std::string> SegmentIndexMeta::GetSegmentIndexDir() const {
    std::shared_ptr<std::string> table_index_dir = table_index_meta_.GetT...
```

[↑ Back to docs](segment_index_meta_impl_cpp_docs.md)

### `GetSegmentIndexInfo`

```

std::shared_ptr<SegmentIndexInfo> SegmentIndexMeta::GetSegmentIndexInfo() {
    std::shared_ptr<IndexBase> index_def;
```

[↑ Back to docs](segment_index_meta_impl_cpp_docs.md)

### `GetSegmentIndexTag`

```
    next_chunk_id_ = chunk_id;
    std::string next_chunk_id_key = GetSegmentIndexTag("next_chunk_id");
    std::string next_chunk_id_str = std::to_st...
```

[↑ Back to docs](segment_index_meta_impl_cpp_docs.md)

### `GetTableIndexDir`

```
std::shared_ptr<std::string> SegmentIndexMeta::GetSegmentIndexDir() const {
    std::shared_ptr<std::string> table_index_dir = table_index_meta_.GetTa...
```

[↑ Back to docs](segment_index_meta_impl_cpp_docs.md)

### `GetTxnState`

```
    std::string commit_ts_str;
    switch (new_txn->GetTxnState()) {
        case TxnState::kStarted: {
```

[↑ Back to docs](segment_index_meta_impl_cpp_docs.md)

### `governing`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](segment_index_meta_impl_cpp_docs.md)


## H

### `https`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](segment_index_meta_impl_cpp_docs.md)


## I

### `Inc`

```
// Copyright(C) 2024 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](segment_index_meta_impl_cpp_docs.md)

### `IndexBase`

```
    {
        auto [index_base, status] = table_index_meta_.GetIndexBase();
        if (!status.ok()) {
```

[↑ Back to docs](segment_index_meta_impl_cpp_docs.md)

### `InfiniFlow`

```
// Copyright(C) 2024 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](segment_index_meta_impl_cpp_docs.md)

### `InfinityContext`

```
        std::string mem_index_key = GetSegmentIndexTag("mem_index");
        NewCatalog *new_catalog = InfinityContext::instance().storage()->new_cata...
```

[↑ Back to docs](segment_index_meta_impl_cpp_docs.md)

### `InitSet1`

```

Status SegmentIndexMeta::InitSet1() {
    // next_chunk_id is not set in InitSet1, it will be set when the first chunk is added.
```

[↑ Back to docs](segment_index_meta_impl_cpp_docs.md)

### `Invalid`

```
        default: {
            UnrecoverableError(fmt::format("Invalid transaction state: {}", TxnState2Str(new_txn->GetTxnState())));
        }
```

[↑ Back to docs](segment_index_meta_impl_cpp_docs.md)

### `ids`

```
std::tuple<std::vector<ChunkID> *, Status> SegmentIndexMeta::GetChunkIDs1() {
    if (!chunk_ids_) {
        auto status = LoadChunkIDs1();
```

[↑ Back to docs](segment_index_meta_impl_cpp_docs.md)

### `impl`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](segment_index_meta_impl_cpp_docs.md)

### `implied`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](segment_index_meta_impl_cpp_docs.md)

### `import`

```

import :segment_index_meta;
import :kv_code;
```

[↑ Back to docs](segment_index_meta_impl_cpp_docs.md)

### `index`

```

module infinity_core:segment_index_meta.impl;

```

[↑ Back to docs](segment_index_meta_impl_cpp_docs.md)

### `index_base`

```
import :mem_index;
import :index_base;
import :meta_info;
```

[↑ Back to docs](segment_index_meta_impl_cpp_docs.md)

### `index_def`

```
std::shared_ptr<SegmentIndexInfo> SegmentIndexMeta::GetSegmentIndexInfo() {
    std::shared_ptr<IndexBase> index_def;
    Status status;
```

[↑ Back to docs](segment_index_meta_impl_cpp_docs.md)

### `index_dir_`

```
    segment_index_info->index_type_ = index_def->index_type_;
    segment_index_info->index_dir_ = GetSegmentIndexDir();
    segment_index_info->chunk...
```

[↑ Back to docs](segment_index_meta_impl_cpp_docs.md)

### `index_id_str`

```
        std::string chunk_id_key =
            KeyEncode::CatalogIdxChunkKey(table_meta.db_id_str(), table_meta.table_id_str(), table_index_meta_.inde...
```

[↑ Back to docs](segment_index_meta_impl_cpp_docs.md)

### `index_type_`

```
    segment_index_info->segment_id_ = segment_id_;
    segment_index_info->index_type_ = index_def->index_type_;
    segment_index_info->index_dir_ = ...
```

[↑ Back to docs](segment_index_meta_impl_cpp_docs.md)

### `infinity`

```

module infinity_core:segment_index_meta.impl;

```

[↑ Back to docs](segment_index_meta_impl_cpp_docs.md)

### `infinity_context`

```
import :table_meta;
import :infinity_context;
import :new_catalog;
```

[↑ Back to docs](segment_index_meta_impl_cpp_docs.md)

### `infinity_core`

```

module infinity_core:segment_index_meta.impl;

```

[↑ Back to docs](segment_index_meta_impl_cpp_docs.md)

### `infinity_exception`

```
import :txn_state;
import :infinity_exception;
import :utility;
```

[↑ Back to docs](segment_index_meta_impl_cpp_docs.md)

### `insert`

```
        }
        segment_index_files.insert(segment_index_files.end(), chunk_index_files.begin(), chunk_index_files.end());
    }
```

[↑ Back to docs](segment_index_meta_impl_cpp_docs.md)

### `instance`

```
    : begin_ts_(table_index_meta.table_meta().begin_ts()), commit_ts_(table_index_meta.table_meta().commit_ts()),
      kv_instance_(table_index_meta....
```

[↑ Back to docs](segment_index_meta_impl_cpp_docs.md)

### `is_chunk_id`

```
        std::string key = iter->Key().ToString();
        auto [chunk_id, is_chunk_id] = ExtractU64FromStringSuffix(key, chunk_id_prefix.size());
    ...
```

[↑ Back to docs](segment_index_meta_impl_cpp_docs.md)

### `isn`

```
            }
            // the key is committed before the txn or the key isn't committed
            chunk_ids.push_back(chunk_id);
```

[↑ Back to docs](segment_index_meta_impl_cpp_docs.md)

### `iter`

```
            KeyEncode::CatalogIdxChunkPrefix(table_meta.db_id_str(), table_meta.table_id_str(), table_index_meta_.index_id_str(), segment_id_);
      ...
```

[↑ Back to docs](segment_index_meta_impl_cpp_docs.md)


## K

### `KIND`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](segment_index_meta_impl_cpp_docs.md)

### `Key`

```
        std::string chunk_id_key =
            KeyEncode::CatalogIdxChunkKey(table_meta.db_id_str(), table_meta.table_id_str(), table_index_meta_.inde...
```

[↑ Back to docs](segment_index_meta_impl_cpp_docs.md)

### `KeyEncode`

```
        std::string chunk_id_key =
            KeyEncode::CatalogIdxChunkKey(table_meta.db_id_str(), table_meta.table_id_str(), table_index_meta_.inde...
```

[↑ Back to docs](segment_index_meta_impl_cpp_docs.md)

### `key`

```
    next_chunk_id_ = chunk_id;
    std::string next_chunk_id_key = GetSegmentIndexTag("next_chunk_id");
    std::string next_chunk_id_str = std::to_st...
```

[↑ Back to docs](segment_index_meta_impl_cpp_docs.md)

### `kv_code`

```
import :segment_index_meta;
import :kv_code;
import :kv_store;
```

[↑ Back to docs](segment_index_meta_impl_cpp_docs.md)

### `kv_instance`

```
    : begin_ts_(table_index_meta.table_meta().begin_ts()), commit_ts_(table_index_meta.table_meta().commit_ts()),
      kv_instance_(table_index_meta....
```

[↑ Back to docs](segment_index_meta_impl_cpp_docs.md)

### `kv_instance_`

```
    : begin_ts_(table_index_meta.table_meta().begin_ts()), commit_ts_(table_index_meta.table_meta().commit_ts()),
      kv_instance_(table_index_meta....
```

[↑ Back to docs](segment_index_meta_impl_cpp_docs.md)

### `kv_store`

```
import :kv_code;
import :kv_store;
import :table_index_meta;
```

[↑ Back to docs](segment_index_meta_impl_cpp_docs.md)


## L

### `LICENSE`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](segment_index_meta_impl_cpp_docs.md)

### `License`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](segment_index_meta_impl_cpp_docs.md)

### `Licensed`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](segment_index_meta_impl_cpp_docs.md)

### `LoadChunkIDs1`

```
    if (!chunk_ids_) {
        auto status = LoadChunkIDs1();
        if (!status.ok()) {
```

[↑ Back to docs](segment_index_meta_impl_cpp_docs.md)

### `LoadNextChunkID`

```
    if (!next_chunk_id_) {
        Status status = LoadNextChunkID();
        if (!status.ok()) {
```

[↑ Back to docs](segment_index_meta_impl_cpp_docs.md)

### `LoadSet`

```

Status SegmentIndexMeta::LoadSet() {
    {
```

[↑ Back to docs](segment_index_meta_impl_cpp_docs.md)

### `language`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](segment_index_meta_impl_cpp_docs.md)

### `law`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](segment_index_meta_impl_cpp_docs.md)

### `licenses`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](segment_index_meta_impl_cpp_docs.md)

### `limitations`

```
// See the License for the specific language governing permissions and
// limitations under the License.

```

[↑ Back to docs](segment_index_meta_impl_cpp_docs.md)

### `lock`

```
Status SegmentIndexMeta::GetNextChunkID(ChunkID &chunk_id) {
    std::lock_guard<std::mutex> lock(mtx_);
    if (!next_chunk_id_) {
```

[↑ Back to docs](segment_index_meta_impl_cpp_docs.md)

### `lock_guard`

```
Status SegmentIndexMeta::GetNextChunkID(ChunkID &chunk_id) {
    std::lock_guard<std::mutex> lock(mtx_);
    if (!next_chunk_id_) {
```

[↑ Back to docs](segment_index_meta_impl_cpp_docs.md)

### `logger`

```
import :memory_indexer;
import :logger;

```

[↑ Back to docs](segment_index_meta_impl_cpp_docs.md)


## M

### `MapMetaToSnapShotInfo`

```

std::tuple<std::shared_ptr<SegmentIndexSnapshotInfo>, Status> SegmentIndexMeta::MapMetaToSnapShotInfo() {
    std::shared_ptr<SegmentIndexSnapshotInf...
```

[↑ Back to docs](segment_index_meta_impl_cpp_docs.md)

### `MemIndex`

```
        // Clear mem index
        std::shared_ptr<MemIndex> mem_index = GetMemIndex();
        if (mem_index != nullptr) {
```

[↑ Back to docs](segment_index_meta_impl_cpp_docs.md)

### `make_shared`

```
    }
    return std::make_shared<std::string>(fmt::format("{}/seg_{}", *table_index_dir, segment_id_));
}
```

[↑ Back to docs](segment_index_meta_impl_cpp_docs.md)

### `max`

```
    std::lock_guard<std::mutex> lock(mtx_);
    ChunkID chunk_id = std::numeric_limits<ChunkID>::max();
    if (!next_chunk_id_) {
```

[↑ Back to docs](segment_index_meta_impl_cpp_docs.md)

### `may`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](segment_index_meta_impl_cpp_docs.md)

### `means`

```
        Status status = LoadNextChunkID();
        // If next_chunk_id is not found, it means the segment index is empty.
        // We can use chunk ...
```

[↑ Back to docs](segment_index_meta_impl_cpp_docs.md)

### `mem`

```
import :new_catalog;
import :mem_index;
import :index_base;
```

[↑ Back to docs](segment_index_meta_impl_cpp_docs.md)

### `mem_index`

```
import :new_catalog;
import :mem_index;
import :index_base;
```

[↑ Back to docs](segment_index_meta_impl_cpp_docs.md)

### `mem_index_key`

```
        // Remove mem index
        std::string mem_index_key = GetSegmentIndexTag("mem_index");
        NewCatalog *new_catalog = InfinityContext::in...
```

[↑ Back to docs](segment_index_meta_impl_cpp_docs.md)

### `memory_indexer`

```
import :utility;
import :memory_indexer;
import :logger;
```

[↑ Back to docs](segment_index_meta_impl_cpp_docs.md)

### `meta_info`

```
import :index_base;
import :meta_info;
import :chunk_index_meta;
```

[↑ Back to docs](segment_index_meta_impl_cpp_docs.md)

### `module`

```

module;

```

[↑ Back to docs](segment_index_meta_impl_cpp_docs.md)

### `move`

```

Status SegmentIndexMeta::RemoveChunkIDs(const std::vector<ChunkID> &chunk_ids) {
    TableMeta &table_meta = table_index_meta_.table_meta();
```

[↑ Back to docs](segment_index_meta_impl_cpp_docs.md)

### `mtx_`

```
Status SegmentIndexMeta::GetNextChunkID(ChunkID &chunk_id) {
    std::lock_guard<std::mutex> lock(mtx_);
    if (!next_chunk_id_) {
```

[↑ Back to docs](segment_index_meta_impl_cpp_docs.md)

### `mutex`

```
Status SegmentIndexMeta::GetNextChunkID(ChunkID &chunk_id) {
    std::lock_guard<std::mutex> lock(mtx_);
    if (!next_chunk_id_) {
```

[↑ Back to docs](segment_index_meta_impl_cpp_docs.md)


## N

### `NewCatalog`

```
        std::string mem_index_key = GetSegmentIndexTag("mem_index");
        NewCatalog *new_catalog = InfinityContext::instance().storage()->new_cata...
```

[↑ Back to docs](segment_index_meta_impl_cpp_docs.md)

### `NewTxn`

```

Status SegmentIndexMeta::AddChunkIndexID1(ChunkID chunk_id, NewTxn *new_txn) {

```

[↑ Back to docs](segment_index_meta_impl_cpp_docs.md)

### `Next`

```

Status SegmentIndexMeta::GetNextChunkID(ChunkID &chunk_id) {
    std::lock_guard<std::mutex> lock(mtx_);
```

[↑ Back to docs](segment_index_meta_impl_cpp_docs.md)

### `namespace`

```

namespace infinity {

```

[↑ Back to docs](segment_index_meta_impl_cpp_docs.md)

### `new_catalog`

```
import :infinity_context;
import :new_catalog;
import :mem_index;
```

[↑ Back to docs](segment_index_meta_impl_cpp_docs.md)

### `new_txn`

```
import :chunk_index_meta;
import :new_txn;
import :txn_state;
```

[↑ Back to docs](segment_index_meta_impl_cpp_docs.md)

### `next`

```
    std::lock_guard<std::mutex> lock(mtx_);
    if (!next_chunk_id_) {
        Status status = LoadNextChunkID();
```

[↑ Back to docs](segment_index_meta_impl_cpp_docs.md)

### `next_chunk_id`

```
    std::lock_guard<std::mutex> lock(mtx_);
    if (!next_chunk_id_) {
        Status status = LoadNextChunkID();
```

[↑ Back to docs](segment_index_meta_impl_cpp_docs.md)

### `next_chunk_id_`

```
    std::lock_guard<std::mutex> lock(mtx_);
    if (!next_chunk_id_) {
        Status status = LoadNextChunkID();
```

[↑ Back to docs](segment_index_meta_impl_cpp_docs.md)

### `next_chunk_id_key`

```
    next_chunk_id_ = chunk_id;
    std::string next_chunk_id_key = GetSegmentIndexTag("next_chunk_id");
    std::string next_chunk_id_str = std::to_st...
```

[↑ Back to docs](segment_index_meta_impl_cpp_docs.md)

### `next_chunk_id_str`

```
    std::string next_chunk_id_key = GetSegmentIndexTag("next_chunk_id");
    std::string next_chunk_id_str = std::to_string(chunk_id);
    Status stat...
```

[↑ Back to docs](segment_index_meta_impl_cpp_docs.md)

### `not`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](segment_index_meta_impl_cpp_docs.md)

### `nullptr`

```
        if (!status.ok()) {
            return {nullptr, status};
        }
```

[↑ Back to docs](segment_index_meta_impl_cpp_docs.md)

### `numeric_limits`

```
    std::lock_guard<std::mutex> lock(mtx_);
    ChunkID chunk_id = std::numeric_limits<ChunkID>::max();
    if (!next_chunk_id_) {
```

[↑ Back to docs](segment_index_meta_impl_cpp_docs.md)


## O

### `obtain`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](segment_index_meta_impl_cpp_docs.md)

### `org`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](segment_index_meta_impl_cpp_docs.md)


## P

### `PopMemIndex`

```

std::shared_ptr<MemIndex> SegmentIndexMeta::PopMemIndex() {
    std::string mem_index_key = GetSegmentIndexTag("mem_index");
```

[↑ Back to docs](segment_index_meta_impl_cpp_docs.md)

### `Put`

```
    std::string next_chunk_id_str = std::to_string(chunk_id);
    Status status = kv_instance_.Put(next_chunk_id_key, next_chunk_id_str);
    if (!sta...
```

[↑ Back to docs](segment_index_meta_impl_cpp_docs.md)

### `permissions`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](segment_index_meta_impl_cpp_docs.md)

### `push_back`

```
    }
    chunk_ids_->push_back(chunk_id);
    return kv_instance_.Put(chunk_id_key, commit_ts_str);
```

[↑ Back to docs](segment_index_meta_impl_cpp_docs.md)


## R

### `Remove`

```

Status SegmentIndexMeta::RemoveChunkIDs(const std::vector<ChunkID> &chunk_ids) {
    TableMeta &table_meta = table_index_meta_.table_meta();
```

[↑ Back to docs](segment_index_meta_impl_cpp_docs.md)

### `RemoveChunkIDs`

```

Status SegmentIndexMeta::RemoveChunkIDs(const std::vector<ChunkID> &chunk_ids) {
    TableMeta &table_meta = table_index_meta_.table_meta();
```

[↑ Back to docs](segment_index_meta_impl_cpp_docs.md)

### `RestoreSet`

```

Status SegmentIndexMeta::RestoreSet(const ChunkID &next_chunk_id) { return SetNextChunkID(next_chunk_id); }

```

[↑ Back to docs](segment_index_meta_impl_cpp_docs.md)

### `required`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](segment_index_meta_impl_cpp_docs.md)

### `reserved`

```
// Copyright(C) 2024 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](segment_index_meta_impl_cpp_docs.md)

### `reset`

```
        }
        chunk_ids_.reset();
    }
```

[↑ Back to docs](segment_index_meta_impl_cpp_docs.md)

### `return`

```
        if (!status.ok()) {
            return status;
        }
```

[↑ Back to docs](segment_index_meta_impl_cpp_docs.md)

### `rights`

```
// Copyright(C) 2024 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](segment_index_meta_impl_cpp_docs.md)


## S

### `See`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](segment_index_meta_impl_cpp_docs.md)

### `Seek`

```
        auto iter = kv_instance_.GetIterator();
        iter->Seek(chunk_id_prefix);
        while (iter->Valid() && iter->Key().starts_with(chunk_id_...
```

[↑ Back to docs](segment_index_meta_impl_cpp_docs.md)

### `SegmentID`

```

SegmentIndexMeta::SegmentIndexMeta(SegmentID segment_id, TableIndexMeta &table_index_meta)
    : begin_ts_(table_index_meta.table_meta().begin_ts()),...
```

[↑ Back to docs](segment_index_meta_impl_cpp_docs.md)

### `SegmentIndexInfo`

```

std::shared_ptr<SegmentIndexInfo> SegmentIndexMeta::GetSegmentIndexInfo() {
    std::shared_ptr<IndexBase> index_def;
```

[↑ Back to docs](segment_index_meta_impl_cpp_docs.md)

### `SegmentIndexMeta`

```

SegmentIndexMeta::SegmentIndexMeta(SegmentID segment_id, TableIndexMeta &table_index_meta)
    : begin_ts_(table_index_meta.table_meta().begin_ts()),...
```

[↑ Back to docs](segment_index_meta_impl_cpp_docs.md)

### `SegmentIndexSnapshotInfo`

```

std::tuple<std::shared_ptr<SegmentIndexSnapshotInfo>, Status> SegmentIndexMeta::MapMetaToSnapShotInfo() {
    std::shared_ptr<SegmentIndexSnapshotInf...
```

[↑ Back to docs](segment_index_meta_impl_cpp_docs.md)

### `SetNextChunkID`

```

Status SegmentIndexMeta::SetNextChunkID(ChunkID chunk_id) {
    next_chunk_id_ = chunk_id;
```

[↑ Back to docs](segment_index_meta_impl_cpp_docs.md)

### `Status`

```

Status SegmentIndexMeta::GetNextChunkID(ChunkID &chunk_id) {
    std::lock_guard<std::mutex> lock(mtx_);
```

[↑ Back to docs](segment_index_meta_impl_cpp_docs.md)

### `seg_`

```
    }
    return std::make_shared<std::string>(fmt::format("{}/seg_{}", *table_index_dir, segment_id_));
}
```

[↑ Back to docs](segment_index_meta_impl_cpp_docs.md)

### `segment`

```

module infinity_core:segment_index_meta.impl;

```

[↑ Back to docs](segment_index_meta_impl_cpp_docs.md)

### `segment_id`

```

SegmentIndexMeta::SegmentIndexMeta(SegmentID segment_id, TableIndexMeta &table_index_meta)
    : begin_ts_(table_index_meta.table_meta().begin_ts()),...
```

[↑ Back to docs](segment_index_meta_impl_cpp_docs.md)

### `segment_id_`

```
    : begin_ts_(table_index_meta.table_meta().begin_ts()), commit_ts_(table_index_meta.table_meta().commit_ts()),
      kv_instance_(table_index_meta....
```

[↑ Back to docs](segment_index_meta_impl_cpp_docs.md)

### `segment_index_files`

```
    }
    std::vector<std::string> segment_index_files;
    for (auto &chunk_id : *chunk_ids_) {
```

[↑ Back to docs](segment_index_meta_impl_cpp_docs.md)

### `segment_index_info`

```

    std::shared_ptr<SegmentIndexInfo> segment_index_info = std::make_shared<SegmentIndexInfo>();
    segment_index_info->segment_id_ = segment_id_;
```

[↑ Back to docs](segment_index_meta_impl_cpp_docs.md)

### `segment_index_meta`

```

module infinity_core:segment_index_meta.impl;

```

[↑ Back to docs](segment_index_meta_impl_cpp_docs.md)

### `segment_index_snapshot_info`

```
std::tuple<std::shared_ptr<SegmentIndexSnapshotInfo>, Status> SegmentIndexMeta::MapMetaToSnapShotInfo() {
    std::shared_ptr<SegmentIndexSnapshotInfo...
```

[↑ Back to docs](segment_index_meta_impl_cpp_docs.md)

### `set`

```
        // If next_chunk_id is not found, it means the segment index is empty.
        // We can use chunk id 0 and set the next_chunk_id to 1.
      ...
```

[↑ Back to docs](segment_index_meta_impl_cpp_docs.md)

### `shared_ptr`

```
        // Clear mem index
        std::shared_ptr<MemIndex> mem_index = GetMemIndex();
        if (mem_index != nullptr) {
```

[↑ Back to docs](segment_index_meta_impl_cpp_docs.md)

### `size`

```
        std::string key = iter->Key().ToString();
        auto [chunk_id, is_chunk_id] = ExtractU64FromStringSuffix(key, chunk_id_prefix.size());
    ...
```

[↑ Back to docs](segment_index_meta_impl_cpp_docs.md)

### `software`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](segment_index_meta_impl_cpp_docs.md)

### `sort`

```

    std::sort(chunk_ids.begin(), chunk_ids.end());
    return Status::OK();
```

[↑ Back to docs](segment_index_meta_impl_cpp_docs.md)

### `specific`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](segment_index_meta_impl_cpp_docs.md)

### `starts_with`

```
        iter->Seek(chunk_id_prefix);
        while (iter->Valid() && iter->Key().starts_with(chunk_id_prefix)) {
            kv_instance_.Delete(iter-...
```

[↑ Back to docs](segment_index_meta_impl_cpp_docs.md)

### `state`

```
import :new_txn;
import :txn_state;
import :infinity_exception;
```

[↑ Back to docs](segment_index_meta_impl_cpp_docs.md)

### `status`

```
    if (!next_chunk_id_) {
        Status status = LoadNextChunkID();
        if (!status.ok()) {
```

[↑ Back to docs](segment_index_meta_impl_cpp_docs.md)

### `std`

```

import std;
import third_party;
```

[↑ Back to docs](segment_index_meta_impl_cpp_docs.md)

### `storage`

```
        std::string mem_index_key = GetSegmentIndexTag("mem_index");
        NewCatalog *new_catalog = InfinityContext::instance().storage()->new_cata...
```

[↑ Back to docs](segment_index_meta_impl_cpp_docs.md)

### `stoull`

```
        if (is_chunk_id) {
            TxnTimeStamp chunk_commit_ts = std::stoull(iter->Value().ToString());
            if (chunk_commit_ts > begin_t...
```

[↑ Back to docs](segment_index_meta_impl_cpp_docs.md)

### `string`

```
    next_chunk_id_ = chunk_id;
    std::string next_chunk_id_key = GetSegmentIndexTag("next_chunk_id");
    std::string next_chunk_id_str = std::to_st...
```

[↑ Back to docs](segment_index_meta_impl_cpp_docs.md)

### `switch`

```
    std::string commit_ts_str;
    switch (new_txn->GetTxnState()) {
        case TxnState::kStarted: {
```

[↑ Back to docs](segment_index_meta_impl_cpp_docs.md)


## T

### `TableIndexMeta`

```

SegmentIndexMeta::SegmentIndexMeta(SegmentID segment_id, TableIndexMeta &table_index_meta)
    : begin_ts_(table_index_meta.table_meta().begin_ts()),...
```

[↑ Back to docs](segment_index_meta_impl_cpp_docs.md)

### `TableMeta`

```
Status SegmentIndexMeta::RemoveChunkIDs(const std::vector<ChunkID> &chunk_ids) {
    TableMeta &table_meta = table_index_meta_.table_meta();
    for (...
```

[↑ Back to docs](segment_index_meta_impl_cpp_docs.md)

### `ToString`

```
        while (iter->Valid() && iter->Key().starts_with(chunk_id_prefix)) {
            kv_instance_.Delete(iter->Key().ToString());
            iter-...
```

[↑ Back to docs](segment_index_meta_impl_cpp_docs.md)

### `TxnState`

```
    std::string commit_ts_str;
    switch (new_txn->GetTxnState()) {
        case TxnState::kStarted: {
```

[↑ Back to docs](segment_index_meta_impl_cpp_docs.md)

### `TxnState2Str`

```
        default: {
            UnrecoverableError(fmt::format("Invalid transaction state: {}", TxnState2Str(new_txn->GetTxnState())));
        }
```

[↑ Back to docs](segment_index_meta_impl_cpp_docs.md)

### `TxnTimeStamp`

```
    std::vector<ChunkID> &chunk_ids = *chunk_ids_;
    TxnTimeStamp begin_ts = table_index_meta_.table_meta().begin_ts();
    TxnTimeStamp commit_ts =...
```

[↑ Back to docs](segment_index_meta_impl_cpp_docs.md)

### `table_id_str`

```
        std::string chunk_id_key =
            KeyEncode::CatalogIdxChunkKey(table_meta.db_id_str(), table_meta.table_id_str(), table_index_meta_.inde...
```

[↑ Back to docs](segment_index_meta_impl_cpp_docs.md)

### `table_index_dir`

```
std::shared_ptr<std::string> SegmentIndexMeta::GetSegmentIndexDir() const {
    std::shared_ptr<std::string> table_index_dir = table_index_meta_.GetTa...
```

[↑ Back to docs](segment_index_meta_impl_cpp_docs.md)

### `table_index_meta`

```
import :kv_store;
import :table_index_meta;
import :table_meta;
```

[↑ Back to docs](segment_index_meta_impl_cpp_docs.md)

### `table_index_meta_`

```
    : begin_ts_(table_index_meta.table_meta().begin_ts()), commit_ts_(table_index_meta.table_meta().commit_ts()),
      kv_instance_(table_index_meta....
```

[↑ Back to docs](segment_index_meta_impl_cpp_docs.md)

### `table_meta`

```
import :table_index_meta;
import :table_meta;
import :infinity_context;
```

[↑ Back to docs](segment_index_meta_impl_cpp_docs.md)

### `tag`

```
    {
        // Remove ft_info tag
        std::string ft_info_key = GetSegmentIndexTag("ft_info");
```

[↑ Back to docs](segment_index_meta_impl_cpp_docs.md)

### `the`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](segment_index_meta_impl_cpp_docs.md)

### `third_party`

```
import std;
import third_party;

```

[↑ Back to docs](segment_index_meta_impl_cpp_docs.md)

### `this`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](segment_index_meta_impl_cpp_docs.md)

### `tie`

```
    Status status;
    std::tie(index_def, status) = table_index_meta_.GetIndexBase();
    if (!status.ok()) {
```

[↑ Back to docs](segment_index_meta_impl_cpp_docs.md)

### `to_string`

```
    std::string next_chunk_id_key = GetSegmentIndexTag("next_chunk_id");
    std::string next_chunk_id_str = std::to_string(chunk_id);
    Status stat...
```

[↑ Back to docs](segment_index_meta_impl_cpp_docs.md)

### `transaction`

```
        default: {
            UnrecoverableError(fmt::format("Invalid transaction state: {}", TxnState2Str(new_txn->GetTxnState())));
        }
```

[↑ Back to docs](segment_index_meta_impl_cpp_docs.md)

### `tuple`

```

std::tuple<ChunkID, Status> SegmentIndexMeta::GetAndSetNextChunkID() {
    std::lock_guard<std::mutex> lock(mtx_);
```

[↑ Back to docs](segment_index_meta_impl_cpp_docs.md)

### `txn`

```
import :chunk_index_meta;
import :new_txn;
import :txn_state;
```

[↑ Back to docs](segment_index_meta_impl_cpp_docs.md)

### `txn_state`

```
import :new_txn;
import :txn_state;
import :infinity_exception;
```

[↑ Back to docs](segment_index_meta_impl_cpp_docs.md)


## U

### `UninitSet1`

```

Status SegmentIndexMeta::UninitSet1(UsageFlag usage_flag) {
    {
```

[↑ Back to docs](segment_index_meta_impl_cpp_docs.md)

### `Unless`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](segment_index_meta_impl_cpp_docs.md)

### `UnrecoverableError`

```
        default: {
            UnrecoverableError(fmt::format("Invalid transaction state: {}", TxnState2Str(new_txn->GetTxnState())));
        }
```

[↑ Back to docs](segment_index_meta_impl_cpp_docs.md)

### `UsageFlag`

```

Status SegmentIndexMeta::UninitSet1(UsageFlag usage_flag) {
    {
```

[↑ Back to docs](segment_index_meta_impl_cpp_docs.md)

### `under`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](segment_index_meta_impl_cpp_docs.md)

### `usage_flag`

```

Status SegmentIndexMeta::UninitSet1(UsageFlag usage_flag) {
    {
```

[↑ Back to docs](segment_index_meta_impl_cpp_docs.md)

### `use`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](segment_index_meta_impl_cpp_docs.md)

### `utility`

```
import :infinity_exception;
import :utility;
import :memory_indexer;
```

[↑ Back to docs](segment_index_meta_impl_cpp_docs.md)


## V

### `Valid`

```
        iter->Seek(chunk_id_prefix);
        while (iter->Valid() && iter->Key().starts_with(chunk_id_prefix)) {
            kv_instance_.Delete(iter-...
```

[↑ Back to docs](segment_index_meta_impl_cpp_docs.md)

### `Value`

```
        if (is_chunk_id) {
            TxnTimeStamp chunk_commit_ts = std::stoull(iter->Value().ToString());
            if (chunk_commit_ts > begin_t...
```

[↑ Back to docs](segment_index_meta_impl_cpp_docs.md)

### `Version`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](segment_index_meta_impl_cpp_docs.md)

### `value`

```
    segment_index_info->index_dir_ = GetSegmentIndexDir();
    segment_index_info->chunk_count_ = chunk_ids_.value().size();
    segment_index_info->f...
```

[↑ Back to docs](segment_index_meta_impl_cpp_docs.md)

### `vector`

```

std::tuple<std::vector<ChunkID> *, Status> SegmentIndexMeta::GetChunkIDs1() {
    if (!chunk_ids_) {
```

[↑ Back to docs](segment_index_meta_impl_cpp_docs.md)


## W

### `WARRANTIES`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](segment_index_meta_impl_cpp_docs.md)

### `WITHOUT`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](segment_index_meta_impl_cpp_docs.md)

### `Wait`

```
        case TxnState::kStarted: {
            commit_ts_str = "-1"; // Wait for commit
            new_txn->AddMetaKeyForCommit(chunk_id_key);
```

[↑ Back to docs](segment_index_meta_impl_cpp_docs.md)

### `when`

```
Status SegmentIndexMeta::InitSet1() {
    // next_chunk_id is not set in InitSet1, it will be set when the first chunk is added.
    return Status::OK...
```

[↑ Back to docs](segment_index_meta_impl_cpp_docs.md)

### `while`

```
        iter->Seek(chunk_id_prefix);
        while (iter->Valid() && iter->Key().starts_with(chunk_id_prefix)) {
            kv_instance_.Delete(iter-...
```

[↑ Back to docs](segment_index_meta_impl_cpp_docs.md)

### `will`

```
Status SegmentIndexMeta::InitSet1() {
    // next_chunk_id is not set in InitSet1, it will be set when the first chunk is added.
    return Status::OK...
```

[↑ Back to docs](segment_index_meta_impl_cpp_docs.md)

### `with`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](segment_index_meta_impl_cpp_docs.md)

### `writing`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](segment_index_meta_impl_cpp_docs.md)

### `www`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](segment_index_meta_impl_cpp_docs.md)


## Y

### `You`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](segment_index_meta_impl_cpp_docs.md)

### `you`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](segment_index_meta_impl_cpp_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
