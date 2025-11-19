# Keywords Index: kv_utility_impl.cpp

**Source:** `src/storage/catalog/kv_utility_impl.cpp`
**Total Keywords:** 224

---


## A

### `ANY`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](kv_utility_impl_cpp_docs.md)

### `All`

```
// Copyright(C) 2025 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](kv_utility_impl_cpp_docs.md)

### `Apache`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](kv_utility_impl_cpp_docs.md)

### `agreed`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](kv_utility_impl_cpp_docs.md)

### `and`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](kv_utility_impl_cpp_docs.md)

### `apache`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](kv_utility_impl_cpp_docs.md)

### `applicable`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](kv_utility_impl_cpp_docs.md)

### `auto`

```
    std::string segment_id_prefix = KeyEncode::CatalogTableSegmentKeyPrefix(db_id_str, table_id_str);
    auto iter = kv_instance->GetIterator();
    ...
```

[↑ Back to docs](kv_utility_impl_cpp_docs.md)


## B

### `BASIS`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](kv_utility_impl_cpp_docs.md)

### `BLOCK`

```
        if (block_commit_ts > begin_ts and block_commit_ts != commit_ts and block_commit_ts != std::numeric_limits<TxnTimeStamp>::max()) {
           ...
```

[↑ Back to docs](kv_utility_impl_cpp_docs.md)

### `BlockID`

```

std::vector<BlockID> GetTableSegmentBlocks(KVInstance *kv_instance,
                                           const std::string &db_id_str,
```

[↑ Back to docs](kv_utility_impl_cpp_docs.md)

### `BlockLock`

```

    std::shared_ptr<BlockLock> block_lock;
    Status status = new_catalog->GetBlockLock(block_lock_key, block_lock);
```

[↑ Back to docs](kv_utility_impl_cpp_docs.md)

### `BlockVersion`

```
                                               block_id,
                                               BlockVersion::PATH);
    BufferObj *version_bu...
```

[↑ Back to docs](kv_utility_impl_cpp_docs.md)

### `BufferHandle`

```

    BufferHandle buffer_handle = version_buffer->Load();
    const auto *block_version = reinterpret_cast<const BlockVersion *>(buffer_handle.GetData...
```

[↑ Back to docs](kv_utility_impl_cpp_docs.md)

### `BufferManager`

```

    BufferManager *buffer_mgr = InfinityContext::instance().storage()->buffer_manager();
    std::string version_filepath = fmt::format("{}/db_{}/tbl...
```

[↑ Back to docs](kv_utility_impl_cpp_docs.md)

### `BufferObj`

```
                                               BlockVersion::PATH);
    BufferObj *version_buffer = buffer_mgr->GetBufferObject(version_filepath);
   ...
```

[↑ Back to docs](kv_utility_impl_cpp_docs.md)

### `before`

```
        }
        // the key is committed before the txn or the key isn't committed
        SegmentID segment_id = std::stoull(iter->Key().ToString()....
```

[↑ Back to docs](kv_utility_impl_cpp_docs.md)

### `begin`

```
                                                         const std::string &table_id_str,
                                                         Txn...
```

[↑ Back to docs](kv_utility_impl_cpp_docs.md)

### `begin_ts`

```
                                                         const std::string &table_id_str,
                                                         Txn...
```

[↑ Back to docs](kv_utility_impl_cpp_docs.md)

### `blk_`

```
    BufferManager *buffer_mgr = InfinityContext::instance().storage()->buffer_manager();
    std::string version_filepath = fmt::format("{}/db_{}/tbl_...
```

[↑ Back to docs](kv_utility_impl_cpp_docs.md)

### `block`

```
import :buffer_obj;
import :block_version;
import :buffer_manager;
```

[↑ Back to docs](kv_utility_impl_cpp_docs.md)

### `block_commit_ts`

```
    while (iter->Valid() && iter->Key().starts_with(block_id_prefix)) {
        TxnTimeStamp block_commit_ts = std::stoull(iter->Value().ToString());
...
```

[↑ Back to docs](kv_utility_impl_cpp_docs.md)

### `block_id`

```
                                           TxnTimeStamp commit_ts) {
    std::vector<BlockID> block_ids;

```

[↑ Back to docs](kv_utility_impl_cpp_docs.md)

### `block_id_prefix`

```

    std::string block_id_prefix = KeyEncode::CatalogTableSegmentBlockKeyPrefix(db_id_str, table_id_str, segment_id);
    auto iter = kv_instance->Get...
```

[↑ Back to docs](kv_utility_impl_cpp_docs.md)

### `block_ids`

```
                                           TxnTimeStamp commit_ts) {
    std::vector<BlockID> block_ids;

```

[↑ Back to docs](kv_utility_impl_cpp_docs.md)

### `block_lock`

```
    NewCatalog *new_catalog = InfinityContext::instance().storage()->new_catalog();
    std::string block_lock_key = KeyEncode::CatalogTableSegmentBlo...
```

[↑ Back to docs](kv_utility_impl_cpp_docs.md)

### `block_lock_key`

```
    NewCatalog *new_catalog = InfinityContext::instance().storage()->new_catalog();
    std::string block_lock_key = KeyEncode::CatalogTableSegmentBlo...
```

[↑ Back to docs](kv_utility_impl_cpp_docs.md)

### `block_row_cnt`

```
    for (BlockID block_id : blocks) {
        size_t block_row_cnt = GetBlockRowCount(kv_instance, db_id_str, table_id_str, segment_id, block_id, begi...
```

[↑ Back to docs](kv_utility_impl_cpp_docs.md)

### `block_version`

```
import :buffer_obj;
import :block_version;
import :buffer_manager;
```

[↑ Back to docs](kv_utility_impl_cpp_docs.md)

### `blocks`

```
                          TxnTimeStamp commit_ts) {
    std::vector<BlockID> blocks = GetTableSegmentBlocks(kv_instance, db_id_str, table_id_str, segm...
```

[↑ Back to docs](kv_utility_impl_cpp_docs.md)

### `buffer`

```
import :infinity_context;
import :buffer_handle;
import :buffer_obj;
```

[↑ Back to docs](kv_utility_impl_cpp_docs.md)

### `buffer_handle`

```
import :infinity_context;
import :buffer_handle;
import :buffer_obj;
```

[↑ Back to docs](kv_utility_impl_cpp_docs.md)

### `buffer_manager`

```
import :block_version;
import :buffer_manager;
import :infinity_exception;
```

[↑ Back to docs](kv_utility_impl_cpp_docs.md)

### `buffer_mgr`

```

    BufferManager *buffer_mgr = InfinityContext::instance().storage()->buffer_manager();
    std::string version_filepath = fmt::format("{}/db_{}/tbl...
```

[↑ Back to docs](kv_utility_impl_cpp_docs.md)

### `buffer_obj`

```
import :buffer_handle;
import :buffer_obj;
import :block_version;
```

[↑ Back to docs](kv_utility_impl_cpp_docs.md)


## C

### `CONDITIONS`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](kv_utility_impl_cpp_docs.md)

### `CatalogIdxSegmentKeyPrefix`

```

    const std::string segment_id_prefix = KeyEncode::CatalogIdxSegmentKeyPrefix(db_id_str, table_id_str, index_id_str);
    auto iter = kv_instance->...
```

[↑ Back to docs](kv_utility_impl_cpp_docs.md)

### `CatalogIndexTagKey`

```
                                            TxnTimeStamp begin_ts) {
    std::string index_def_key = KeyEncode::CatalogIndexTagKey(db_id_str, table_id...
```

[↑ Back to docs](kv_utility_impl_cpp_docs.md)

### `CatalogTableSegmentBlockKeyPrefix`

```

    std::string block_id_prefix = KeyEncode::CatalogTableSegmentBlockKeyPrefix(db_id_str, table_id_str, segment_id);
    auto iter = kv_instance->Get...
```

[↑ Back to docs](kv_utility_impl_cpp_docs.md)

### `CatalogTableSegmentBlockTagKey`

```
    NewCatalog *new_catalog = InfinityContext::instance().storage()->new_catalog();
    std::string block_lock_key = KeyEncode::CatalogTableSegmentBlo...
```

[↑ Back to docs](kv_utility_impl_cpp_docs.md)

### `CatalogTableSegmentKeyPrefix`

```

    std::string segment_id_prefix = KeyEncode::CatalogTableSegmentKeyPrefix(db_id_str, table_id_str);
    auto iter = kv_instance->GetIterator();
```

[↑ Back to docs](kv_utility_impl_cpp_docs.md)

### `Copyright`

```
// Copyright(C) 2025 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](kv_utility_impl_cpp_docs.md)

### `cause`

```
    if (!status.ok()) {
        LOG_ERROR(fmt::format("Fail to get index definition from kv store, key: {}, cause: {}", index_def_key, status.message(...
```

[↑ Back to docs](kv_utility_impl_cpp_docs.md)

### `char`

```

std::string GetLastPartOfKey(const std::string &key, char delimiter) {
    size_t last_pos = key.rfind(delimiter);
```

[↑ Back to docs](kv_utility_impl_cpp_docs.md)

### `commit_cnt`

```
        row_cnt = block_version->GetRowCount(begin_ts);
        auto [offset, commit_cnt] = block_version->GetCommitRowCount(commit_ts);
        row_c...
```

[↑ Back to docs](kv_utility_impl_cpp_docs.md)

### `commit_ts`

```
                                                         TxnTimeStamp begin_ts,
                                                         TxnTimeStamp ...
```

[↑ Back to docs](kv_utility_impl_cpp_docs.md)

### `committed`

```
        }
        // the key is committed before the txn or the key isn't committed
        SegmentID segment_id = std::stoull(iter->Key().ToString()....
```

[↑ Back to docs](kv_utility_impl_cpp_docs.md)

### `compat`

```

import std.compat;
import third_party;
```

[↑ Back to docs](kv_utility_impl_cpp_docs.md)

### `compliance`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](kv_utility_impl_cpp_docs.md)

### `config`

```
import :infinity_exception;
import :config;

```

[↑ Back to docs](kv_utility_impl_cpp_docs.md)

### `const`

```
std::shared_ptr<std::vector<SegmentID>> GetTableSegments(KVInstance *kv_instance,
                                                         const std::...
```

[↑ Back to docs](kv_utility_impl_cpp_docs.md)

### `continue`

```
            iter->Next();
            continue;
        }
```

[↑ Back to docs](kv_utility_impl_cpp_docs.md)

### `copy`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](kv_utility_impl_cpp_docs.md)


## D

### `DataDir`

```
    std::string version_filepath = fmt::format("{}/db_{}/tbl_{}/seg_{}/blk_{}/{}",
                                               InfinityContext::ins...
```

[↑ Back to docs](kv_utility_impl_cpp_docs.md)

### `Deserialize`

```
    }
    std::shared_ptr<IndexBase> index_base = IndexBase::Deserialize(index_def_str);
    return index_base;
```

[↑ Back to docs](kv_utility_impl_cpp_docs.md)

### `DropSegmentKey`

```
        std::string drop_segment_ts{};
        kv_instance->Get(KeyEncode::DropSegmentKey(db_id_str, table_id_str, segment_id), drop_segment_ts);

```

[↑ Back to docs](kv_utility_impl_cpp_docs.md)

### `db_`

```
std::shared_ptr<std::vector<SegmentID>> GetTableSegments(KVInstance *kv_instance,
                                                         const std::...
```

[↑ Back to docs](kv_utility_impl_cpp_docs.md)

### `db_id_str`

```
std::shared_ptr<std::vector<SegmentID>> GetTableSegments(KVInstance *kv_instance,
                                                         const std::...
```

[↑ Back to docs](kv_utility_impl_cpp_docs.md)

### `definition`

```
    if (!status.ok()) {
        LOG_ERROR(fmt::format("Fail to get index definition from kv store, key: {}, cause: {}", index_def_key, status.message(...
```

[↑ Back to docs](kv_utility_impl_cpp_docs.md)

### `delimiter`

```

std::string GetLastPartOfKey(const std::string &key, char delimiter) {
    size_t last_pos = key.rfind(delimiter);
```

[↑ Back to docs](kv_utility_impl_cpp_docs.md)

### `distributed`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](kv_utility_impl_cpp_docs.md)

### `drop_segment_ts`

```
        SegmentID segment_id = std::stoull(iter->Key().ToString().substr(segment_id_prefix.size()));
        std::string drop_segment_ts{};
        kv...
```

[↑ Back to docs](kv_utility_impl_cpp_docs.md)


## E

### `ExtractU64FromStringSuffix`

```
        std::string key = iter->Key().ToString();
        auto [segment_id, is_segment_id] = ExtractU64FromStringSuffix(key, segment_id_prefix.size())...
```

[↑ Back to docs](kv_utility_impl_cpp_docs.md)

### `either`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](kv_utility_impl_cpp_docs.md)

### `else`

```
            segment_ids.push_back(segment_id);
        } else {
            LOG_DEBUG(fmt::format("Key: {} isn't segment id", iter->Key().ToString()))...
```

[↑ Back to docs](kv_utility_impl_cpp_docs.md)

### `empty`

```

        if (drop_segment_ts.empty() || (std::stoull(drop_segment_ts) > begin_ts && std::stoull(drop_segment_ts) != commit_ts)) {
            segment_...
```

[↑ Back to docs](kv_utility_impl_cpp_docs.md)

### `end`

```
    }
    std::sort(segment_ids->begin(), segment_ids->end());
    return segment_ids;
```

[↑ Back to docs](kv_utility_impl_cpp_docs.md)

### `except`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](kv_utility_impl_cpp_docs.md)

### `express`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](kv_utility_impl_cpp_docs.md)


## F

### `Fail`

```
    if (!status.ok()) {
        LOG_ERROR(fmt::format("Fail to get index definition from kv store, key: {}, cause: {}", index_def_key, status.message(...
```

[↑ Back to docs](kv_utility_impl_cpp_docs.md)

### `Failed`

```
    if (!status.ok()) {
        UnrecoverableError("Failed to get block lock");
    }
```

[↑ Back to docs](kv_utility_impl_cpp_docs.md)

### `failed`

```
    if (version_buffer == nullptr) {
        UnrecoverableError(fmt::format("Get version buffer failed: {}", version_filepath));
    }
```

[↑ Back to docs](kv_utility_impl_cpp_docs.md)

### `file`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](kv_utility_impl_cpp_docs.md)

### `fmt`

```
        if (segment_commit_ts > begin_ts and segment_commit_ts != std::numeric_limits<TxnTimeStamp>::max()) {
            LOG_DEBUG(fmt::format("SKIP ...
```

[↑ Back to docs](kv_utility_impl_cpp_docs.md)

### `for`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](kv_utility_impl_cpp_docs.md)

### `format`

```
        if (segment_commit_ts > begin_ts and segment_commit_ts != std::numeric_limits<TxnTimeStamp>::max()) {
            LOG_DEBUG(fmt::format("SKIP ...
```

[↑ Back to docs](kv_utility_impl_cpp_docs.md)

### `found`

```
    } else {
        UnrecoverableError(fmt::format("No '{}' found", delimiter));
    }
```

[↑ Back to docs](kv_utility_impl_cpp_docs.md)

### `from`

```
    if (!status.ok()) {
        LOG_ERROR(fmt::format("Fail to get index definition from kv store, key: {}, cause: {}", index_def_key, status.message(...
```

[↑ Back to docs](kv_utility_impl_cpp_docs.md)


## G

### `Get`

```

std::shared_ptr<std::vector<SegmentID>> GetTableSegments(KVInstance *kv_instance,
                                                         const std:...
```

[↑ Back to docs](kv_utility_impl_cpp_docs.md)

### `GetBlockLock`

```
    std::shared_ptr<BlockLock> block_lock;
    Status status = new_catalog->GetBlockLock(block_lock_key, block_lock);
    if (!status.ok()) {
```

[↑ Back to docs](kv_utility_impl_cpp_docs.md)

### `GetBlockRowCount`

```

size_t GetBlockRowCount(KVInstance *kv_instance,
                        const std::string &db_id_str,
```

[↑ Back to docs](kv_utility_impl_cpp_docs.md)

### `GetBufferObject`

```
                                               BlockVersion::PATH);
    BufferObj *version_buffer = buffer_mgr->GetBufferObject(version_filepath);
   ...
```

[↑ Back to docs](kv_utility_impl_cpp_docs.md)

### `GetCommitRowCount`

```
        row_cnt = block_version->GetRowCount(begin_ts);
        auto [offset, commit_cnt] = block_version->GetCommitRowCount(commit_ts);
        row_c...
```

[↑ Back to docs](kv_utility_impl_cpp_docs.md)

### `GetData`

```
    BufferHandle buffer_handle = version_buffer->Load();
    const auto *block_version = reinterpret_cast<const BlockVersion *>(buffer_handle.GetData(...
```

[↑ Back to docs](kv_utility_impl_cpp_docs.md)

### `GetIterator`

```
    std::string segment_id_prefix = KeyEncode::CatalogTableSegmentKeyPrefix(db_id_str, table_id_str);
    auto iter = kv_instance->GetIterator();
    ...
```

[↑ Back to docs](kv_utility_impl_cpp_docs.md)

### `GetLastPartOfKey`

```

std::string GetLastPartOfKey(const std::string &key, char delimiter) {
    size_t last_pos = key.rfind(delimiter);
```

[↑ Back to docs](kv_utility_impl_cpp_docs.md)

### `GetRowCount`

```
        std::shared_lock lock(block_lock->mtx_);
        row_cnt = block_version->GetRowCount(begin_ts);
        auto [offset, commit_cnt] = block_ver...
```

[↑ Back to docs](kv_utility_impl_cpp_docs.md)

### `GetSegmentRowCount`

```

size_t GetSegmentRowCount(KVInstance *kv_instance,
                          const std::string &db_id_str,
```

[↑ Back to docs](kv_utility_impl_cpp_docs.md)

### `GetTableIndexDef`

```

std::shared_ptr<IndexBase> GetTableIndexDef(KVInstance *kv_instance,
                                            const std::string &db_id_str,
```

[↑ Back to docs](kv_utility_impl_cpp_docs.md)

### `GetTableIndexSegments`

```

std::vector<SegmentID> GetTableIndexSegments(KVInstance *kv_instance,
                                             const std::string &db_id_str,
```

[↑ Back to docs](kv_utility_impl_cpp_docs.md)

### `GetTableSegmentBlocks`

```

std::vector<BlockID> GetTableSegmentBlocks(KVInstance *kv_instance,
                                           const std::string &db_id_str,
```

[↑ Back to docs](kv_utility_impl_cpp_docs.md)

### `GetTableSegments`

```

std::shared_ptr<std::vector<SegmentID>> GetTableSegments(KVInstance *kv_instance,
                                                         const std:...
```

[↑ Back to docs](kv_utility_impl_cpp_docs.md)

### `GetTimestampFromKey`

```

u64 GetTimestampFromKey(const std::string &key) {
    std::string ts_str = GetLastPartOfKey(key, '|');
```

[↑ Back to docs](kv_utility_impl_cpp_docs.md)

### `get`

```
    if (!status.ok()) {
        LOG_ERROR(fmt::format("Fail to get index definition from kv store, key: {}, cause: {}", index_def_key, status.message(...
```

[↑ Back to docs](kv_utility_impl_cpp_docs.md)

### `governing`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](kv_utility_impl_cpp_docs.md)


## H

### `https`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](kv_utility_impl_cpp_docs.md)


## I

### `INDEX`

```
            if (segment_commit_ts > begin_ts && segment_commit_ts != commit_ts && segment_commit_ts != std::numeric_limits<TxnTimeStamp>::max()) {
   ...
```

[↑ Back to docs](kv_utility_impl_cpp_docs.md)

### `Inc`

```
// Copyright(C) 2025 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](kv_utility_impl_cpp_docs.md)

### `IndexBase`

```

std::shared_ptr<IndexBase> GetTableIndexDef(KVInstance *kv_instance,
                                            const std::string &db_id_str,
```

[↑ Back to docs](kv_utility_impl_cpp_docs.md)

### `InfiniFlow`

```
// Copyright(C) 2025 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](kv_utility_impl_cpp_docs.md)

### `InfinityContext`

```

    NewCatalog *new_catalog = InfinityContext::instance().storage()->new_catalog();
    std::string block_lock_key = KeyEncode::CatalogTableSegmentBl...
```

[↑ Back to docs](kv_utility_impl_cpp_docs.md)

### `impl`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](kv_utility_impl_cpp_docs.md)

### `implied`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](kv_utility_impl_cpp_docs.md)

### `import`

```

import :kv_utility;
import :kv_code;
```

[↑ Back to docs](kv_utility_impl_cpp_docs.md)

### `index`

```
import :kv_store;
import :index_base;
import :utility;
```

[↑ Back to docs](kv_utility_impl_cpp_docs.md)

### `index_base`

```
import :kv_store;
import :index_base;
import :utility;
```

[↑ Back to docs](kv_utility_impl_cpp_docs.md)

### `index_def_key`

```
                                            TxnTimeStamp begin_ts) {
    std::string index_def_key = KeyEncode::CatalogIndexTagKey(db_id_str, table_id...
```

[↑ Back to docs](kv_utility_impl_cpp_docs.md)

### `index_def_str`

```
    std::string index_def_key = KeyEncode::CatalogIndexTagKey(db_id_str, table_id_str, index_id_str, "index_base");
    std::string index_def_str;
   ...
```

[↑ Back to docs](kv_utility_impl_cpp_docs.md)

### `index_id_str`

```
                                             const std::string &table_id_str,
                                             const std::string &index_id...
```

[↑ Back to docs](kv_utility_impl_cpp_docs.md)

### `infinity`

```

module infinity_core:kv_utility.impl;

```

[↑ Back to docs](kv_utility_impl_cpp_docs.md)

### `infinity_context`

```
import :new_catalog;
import :infinity_context;
import :buffer_handle;
```

[↑ Back to docs](kv_utility_impl_cpp_docs.md)

### `infinity_core`

```

module infinity_core:kv_utility.impl;

```

[↑ Back to docs](kv_utility_impl_cpp_docs.md)

### `infinity_exception`

```
import :buffer_manager;
import :infinity_exception;
import :config;
```

[↑ Back to docs](kv_utility_impl_cpp_docs.md)

### `instance`

```

std::shared_ptr<std::vector<SegmentID>> GetTableSegments(KVInstance *kv_instance,
                                                         const std:...
```

[↑ Back to docs](kv_utility_impl_cpp_docs.md)

### `is_segment_id`

```
        std::string key = iter->Key().ToString();
        auto [segment_id, is_segment_id] = ExtractU64FromStringSuffix(key, segment_id_prefix.size())...
```

[↑ Back to docs](kv_utility_impl_cpp_docs.md)

### `isn`

```
        }
        // the key is committed before the txn or the key isn't committed
        SegmentID segment_id = std::stoull(iter->Key().ToString()....
```

[↑ Back to docs](kv_utility_impl_cpp_docs.md)

### `iter`

```
    std::string segment_id_prefix = KeyEncode::CatalogTableSegmentKeyPrefix(db_id_str, table_id_str);
    auto iter = kv_instance->GetIterator();
    ...
```

[↑ Back to docs](kv_utility_impl_cpp_docs.md)


## K

### `KIND`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](kv_utility_impl_cpp_docs.md)

### `KVInstance`

```

std::shared_ptr<std::vector<SegmentID>> GetTableSegments(KVInstance *kv_instance,
                                                         const std:...
```

[↑ Back to docs](kv_utility_impl_cpp_docs.md)

### `Key`

```

    std::string segment_id_prefix = KeyEncode::CatalogTableSegmentKeyPrefix(db_id_str, table_id_str);
    auto iter = kv_instance->GetIterator();
```

[↑ Back to docs](kv_utility_impl_cpp_docs.md)

### `KeyEncode`

```

    std::string segment_id_prefix = KeyEncode::CatalogTableSegmentKeyPrefix(db_id_str, table_id_str);
    auto iter = kv_instance->GetIterator();
```

[↑ Back to docs](kv_utility_impl_cpp_docs.md)

### `key`

```
        }
        // the key is committed before the txn or the key isn't committed
        SegmentID segment_id = std::stoull(iter->Key().ToString()....
```

[↑ Back to docs](kv_utility_impl_cpp_docs.md)

### `kv_code`

```
import :kv_utility;
import :kv_code;
import :kv_store;
```

[↑ Back to docs](kv_utility_impl_cpp_docs.md)

### `kv_instance`

```

std::shared_ptr<std::vector<SegmentID>> GetTableSegments(KVInstance *kv_instance,
                                                         const std:...
```

[↑ Back to docs](kv_utility_impl_cpp_docs.md)

### `kv_store`

```
import :kv_code;
import :kv_store;
import :index_base;
```

[↑ Back to docs](kv_utility_impl_cpp_docs.md)

### `kv_utility`

```

module infinity_core:kv_utility.impl;

```

[↑ Back to docs](kv_utility_impl_cpp_docs.md)


## L

### `LICENSE`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](kv_utility_impl_cpp_docs.md)

### `LOG_DEBUG`

```
        if (segment_commit_ts > begin_ts and segment_commit_ts != std::numeric_limits<TxnTimeStamp>::max()) {
            LOG_DEBUG(fmt::format("SKIP ...
```

[↑ Back to docs](kv_utility_impl_cpp_docs.md)

### `LOG_ERROR`

```
    if (!status.ok()) {
        LOG_ERROR(fmt::format("Fail to get index definition from kv store, key: {}, cause: {}", index_def_key, status.message(...
```

[↑ Back to docs](kv_utility_impl_cpp_docs.md)

### `License`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](kv_utility_impl_cpp_docs.md)

### `Licensed`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](kv_utility_impl_cpp_docs.md)

### `Load`

```

    BufferHandle buffer_handle = version_buffer->Load();
    const auto *block_version = reinterpret_cast<const BlockVersion *>(buffer_handle.GetData...
```

[↑ Back to docs](kv_utility_impl_cpp_docs.md)

### `language`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](kv_utility_impl_cpp_docs.md)

### `last_pos`

```
std::string GetLastPartOfKey(const std::string &key, char delimiter) {
    size_t last_pos = key.rfind(delimiter);

```

[↑ Back to docs](kv_utility_impl_cpp_docs.md)

### `law`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](kv_utility_impl_cpp_docs.md)

### `licenses`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](kv_utility_impl_cpp_docs.md)

### `limitations`

```
// See the License for the specific language governing permissions and
// limitations under the License.

```

[↑ Back to docs](kv_utility_impl_cpp_docs.md)

### `lock`

```
import :buffer_obj;
import :block_version;
import :buffer_manager;
```

[↑ Back to docs](kv_utility_impl_cpp_docs.md)

### `logger`

```
import :utility;
import :logger;
import :new_catalog;
```

[↑ Back to docs](kv_utility_impl_cpp_docs.md)


## M

### `make_shared`

```
                                                         TxnTimeStamp commit_ts) {
    std::shared_ptr<std::vector<SegmentID>> segment_ids = std::make...
```

[↑ Back to docs](kv_utility_impl_cpp_docs.md)

### `max`

```
        TxnTimeStamp segment_commit_ts = std::stoull(iter->Value().ToString());
        if (segment_commit_ts > begin_ts and segment_commit_ts != std:...
```

[↑ Back to docs](kv_utility_impl_cpp_docs.md)

### `may`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](kv_utility_impl_cpp_docs.md)

### `message`

```
    if (!status.ok()) {
        LOG_ERROR(fmt::format("Fail to get index definition from kv store, key: {}, cause: {}", index_def_key, status.message(...
```

[↑ Back to docs](kv_utility_impl_cpp_docs.md)

### `module`

```

module infinity_core:kv_utility.impl;

```

[↑ Back to docs](kv_utility_impl_cpp_docs.md)

### `mtx_`

```
    {
        std::shared_lock lock(block_lock->mtx_);
        row_cnt = block_version->GetRowCount(begin_ts);
```

[↑ Back to docs](kv_utility_impl_cpp_docs.md)


## N

### `NewCatalog`

```

    NewCatalog *new_catalog = InfinityContext::instance().storage()->new_catalog();
    std::string block_lock_key = KeyEncode::CatalogTableSegmentBl...
```

[↑ Back to docs](kv_utility_impl_cpp_docs.md)

### `Next`

```
            LOG_DEBUG(fmt::format("SKIP SEGMENT: {} {} {}", iter->Key().ToString(), segment_commit_ts, begin_ts));
            iter->Next();
         ...
```

[↑ Back to docs](kv_utility_impl_cpp_docs.md)

### `namespace`

```

namespace infinity {

```

[↑ Back to docs](kv_utility_impl_cpp_docs.md)

### `new_catalog`

```
import :logger;
import :new_catalog;
import :infinity_context;
```

[↑ Back to docs](kv_utility_impl_cpp_docs.md)

### `not`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](kv_utility_impl_cpp_docs.md)

### `npos`

```

    if (last_pos != std::string::npos) {
        return key.substr(last_pos + 1);
```

[↑ Back to docs](kv_utility_impl_cpp_docs.md)

### `nullptr`

```
        LOG_ERROR(fmt::format("Fail to get index definition from kv store, key: {}, cause: {}", index_def_key, status.message()));
        return null...
```

[↑ Back to docs](kv_utility_impl_cpp_docs.md)

### `numeric_limits`

```
        TxnTimeStamp segment_commit_ts = std::stoull(iter->Value().ToString());
        if (segment_commit_ts > begin_ts and segment_commit_ts != std:...
```

[↑ Back to docs](kv_utility_impl_cpp_docs.md)


## O

### `obtain`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](kv_utility_impl_cpp_docs.md)

### `offset`

```
        row_cnt = block_version->GetRowCount(begin_ts);
        auto [offset, commit_cnt] = block_version->GetCommitRowCount(commit_ts);
        row_c...
```

[↑ Back to docs](kv_utility_impl_cpp_docs.md)

### `org`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](kv_utility_impl_cpp_docs.md)


## P

### `PATH`

```
                                               block_id,
                                               BlockVersion::PATH);
    BufferObj *version_bu...
```

[↑ Back to docs](kv_utility_impl_cpp_docs.md)

### `permissions`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](kv_utility_impl_cpp_docs.md)

### `push_back`

```
        if (drop_segment_ts.empty() || (std::stoull(drop_segment_ts) > begin_ts && std::stoull(drop_segment_ts) != commit_ts)) {
            segment_i...
```

[↑ Back to docs](kv_utility_impl_cpp_docs.md)


## R

### `reinterpret_cast`

```
    BufferHandle buffer_handle = version_buffer->Load();
    const auto *block_version = reinterpret_cast<const BlockVersion *>(buffer_handle.GetData(...
```

[↑ Back to docs](kv_utility_impl_cpp_docs.md)

### `required`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](kv_utility_impl_cpp_docs.md)

### `reserved`

```
// Copyright(C) 2025 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](kv_utility_impl_cpp_docs.md)

### `return`

```
    std::sort(segment_ids->begin(), segment_ids->end());
    return segment_ids;
}
```

[↑ Back to docs](kv_utility_impl_cpp_docs.md)

### `rfind`

```
std::string GetLastPartOfKey(const std::string &key, char delimiter) {
    size_t last_pos = key.rfind(delimiter);

```

[↑ Back to docs](kv_utility_impl_cpp_docs.md)

### `rights`

```
// Copyright(C) 2025 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](kv_utility_impl_cpp_docs.md)

### `row_cnt`

```

    size_t row_cnt = 0;
    {
```

[↑ Back to docs](kv_utility_impl_cpp_docs.md)


## S

### `SEGMENT`

```
        if (segment_commit_ts > begin_ts and segment_commit_ts != std::numeric_limits<TxnTimeStamp>::max()) {
            LOG_DEBUG(fmt::format("SKIP ...
```

[↑ Back to docs](kv_utility_impl_cpp_docs.md)

### `SKIP`

```
        if (segment_commit_ts > begin_ts and segment_commit_ts != std::numeric_limits<TxnTimeStamp>::max()) {
            LOG_DEBUG(fmt::format("SKIP ...
```

[↑ Back to docs](kv_utility_impl_cpp_docs.md)

### `See`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](kv_utility_impl_cpp_docs.md)

### `Seek`

```
    auto iter = kv_instance->GetIterator();
    iter->Seek(segment_id_prefix);
    while (iter->Valid() && iter->Key().starts_with(segment_id_prefix))...
```

[↑ Back to docs](kv_utility_impl_cpp_docs.md)

### `SegmentID`

```

std::shared_ptr<std::vector<SegmentID>> GetTableSegments(KVInstance *kv_instance,
                                                         const std:...
```

[↑ Back to docs](kv_utility_impl_cpp_docs.md)

### `Status`

```
    std::string index_def_str;
    Status status = kv_instance->Get(index_def_key, index_def_str);
    if (!status.ok()) {
```

[↑ Back to docs](kv_utility_impl_cpp_docs.md)

### `seg_`

```
    BufferManager *buffer_mgr = InfinityContext::instance().storage()->buffer_manager();
    std::string version_filepath = fmt::format("{}/db_{}/tbl_...
```

[↑ Back to docs](kv_utility_impl_cpp_docs.md)

### `segment`

```
                                                         TxnTimeStamp commit_ts) {
    std::shared_ptr<std::vector<SegmentID>> segment_ids = std::make...
```

[↑ Back to docs](kv_utility_impl_cpp_docs.md)

### `segment_commit_ts`

```
    while (iter->Valid() && iter->Key().starts_with(segment_id_prefix)) {
        TxnTimeStamp segment_commit_ts = std::stoull(iter->Value().ToString(...
```

[↑ Back to docs](kv_utility_impl_cpp_docs.md)

### `segment_id`

```
                                                         TxnTimeStamp commit_ts) {
    std::shared_ptr<std::vector<SegmentID>> segment_ids = std::make...
```

[↑ Back to docs](kv_utility_impl_cpp_docs.md)

### `segment_id_prefix`

```

    std::string segment_id_prefix = KeyEncode::CatalogTableSegmentKeyPrefix(db_id_str, table_id_str);
    auto iter = kv_instance->GetIterator();
```

[↑ Back to docs](kv_utility_impl_cpp_docs.md)

### `segment_ids`

```
                                                         TxnTimeStamp commit_ts) {
    std::shared_ptr<std::vector<SegmentID>> segment_ids = std::make...
```

[↑ Back to docs](kv_utility_impl_cpp_docs.md)

### `segment_row_count`

```

    size_t segment_row_count = 0;
    for (BlockID block_id : blocks) {
```

[↑ Back to docs](kv_utility_impl_cpp_docs.md)

### `shared_lock`

```
    {
        std::shared_lock lock(block_lock->mtx_);
        row_cnt = block_version->GetRowCount(begin_ts);
```

[↑ Back to docs](kv_utility_impl_cpp_docs.md)

### `shared_ptr`

```

std::shared_ptr<std::vector<SegmentID>> GetTableSegments(KVInstance *kv_instance,
                                                         const std:...
```

[↑ Back to docs](kv_utility_impl_cpp_docs.md)

### `size`

```
        // the key is committed before the txn or the key isn't committed
        SegmentID segment_id = std::stoull(iter->Key().ToString().substr(seg...
```

[↑ Back to docs](kv_utility_impl_cpp_docs.md)

### `size_t`

```

size_t GetBlockRowCount(KVInstance *kv_instance,
                        const std::string &db_id_str,
```

[↑ Back to docs](kv_utility_impl_cpp_docs.md)

### `software`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](kv_utility_impl_cpp_docs.md)

### `sort`

```
    }
    std::sort(segment_ids->begin(), segment_ids->end());
    return segment_ids;
```

[↑ Back to docs](kv_utility_impl_cpp_docs.md)

### `specific`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](kv_utility_impl_cpp_docs.md)

### `starts_with`

```
    iter->Seek(segment_id_prefix);
    while (iter->Valid() && iter->Key().starts_with(segment_id_prefix)) {
        TxnTimeStamp segment_commit_ts = ...
```

[↑ Back to docs](kv_utility_impl_cpp_docs.md)

### `status`

```
    std::string index_def_str;
    Status status = kv_instance->Get(index_def_key, index_def_str);
    if (!status.ok()) {
```

[↑ Back to docs](kv_utility_impl_cpp_docs.md)

### `std`

```

import std.compat;
import third_party;
```

[↑ Back to docs](kv_utility_impl_cpp_docs.md)

### `storage`

```

    NewCatalog *new_catalog = InfinityContext::instance().storage()->new_catalog();
    std::string block_lock_key = KeyEncode::CatalogTableSegmentBl...
```

[↑ Back to docs](kv_utility_impl_cpp_docs.md)

### `store`

```
import :kv_code;
import :kv_store;
import :index_base;
```

[↑ Back to docs](kv_utility_impl_cpp_docs.md)

### `stoull`

```
    while (iter->Valid() && iter->Key().starts_with(segment_id_prefix)) {
        TxnTimeStamp segment_commit_ts = std::stoull(iter->Value().ToString(...
```

[↑ Back to docs](kv_utility_impl_cpp_docs.md)

### `string`

```
std::shared_ptr<std::vector<SegmentID>> GetTableSegments(KVInstance *kv_instance,
                                                         const std::...
```

[↑ Back to docs](kv_utility_impl_cpp_docs.md)

### `substr`

```
        // the key is committed before the txn or the key isn't committed
        SegmentID segment_id = std::stoull(iter->Key().ToString().substr(seg...
```

[↑ Back to docs](kv_utility_impl_cpp_docs.md)


## T

### `ToString`

```
    while (iter->Valid() && iter->Key().starts_with(segment_id_prefix)) {
        TxnTimeStamp segment_commit_ts = std::stoull(iter->Value().ToString(...
```

[↑ Back to docs](kv_utility_impl_cpp_docs.md)

### `TxnTimeStamp`

```
                                                         const std::string &table_id_str,
                                                         Txn...
```

[↑ Back to docs](kv_utility_impl_cpp_docs.md)

### `table_id_str`

```
                                                         const std::string &db_id_str,
                                                         const ...
```

[↑ Back to docs](kv_utility_impl_cpp_docs.md)

### `tbl_`

```
    BufferManager *buffer_mgr = InfinityContext::instance().storage()->buffer_manager();
    std::string version_filepath = fmt::format("{}/db_{}/tbl_...
```

[↑ Back to docs](kv_utility_impl_cpp_docs.md)

### `the`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](kv_utility_impl_cpp_docs.md)

### `third_party`

```
import std.compat;
import third_party;

```

[↑ Back to docs](kv_utility_impl_cpp_docs.md)

### `this`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](kv_utility_impl_cpp_docs.md)

### `ts_str`

```
u64 GetTimestampFromKey(const std::string &key) {
    std::string ts_str = GetLastPartOfKey(key, '|');
    return std::stoull(ts_str);
```

[↑ Back to docs](kv_utility_impl_cpp_docs.md)

### `txn`

```
        }
        // the key is committed before the txn or the key isn't committed
        SegmentID segment_id = std::stoull(iter->Key().ToString()....
```

[↑ Back to docs](kv_utility_impl_cpp_docs.md)


## U

### `Unless`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](kv_utility_impl_cpp_docs.md)

### `UnrecoverableError`

```
    if (!status.ok()) {
        UnrecoverableError("Failed to get block lock");
    }
```

[↑ Back to docs](kv_utility_impl_cpp_docs.md)

### `u64`

```

u64 GetTimestampFromKey(const std::string &key) {
    std::string ts_str = GetLastPartOfKey(key, '|');
```

[↑ Back to docs](kv_utility_impl_cpp_docs.md)

### `under`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](kv_utility_impl_cpp_docs.md)

### `use`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](kv_utility_impl_cpp_docs.md)

### `utility`

```

module infinity_core:kv_utility.impl;

```

[↑ Back to docs](kv_utility_impl_cpp_docs.md)


## V

### `Valid`

```
    iter->Seek(segment_id_prefix);
    while (iter->Valid() && iter->Key().starts_with(segment_id_prefix)) {
        TxnTimeStamp segment_commit_ts = ...
```

[↑ Back to docs](kv_utility_impl_cpp_docs.md)

### `Value`

```
    while (iter->Valid() && iter->Key().starts_with(segment_id_prefix)) {
        TxnTimeStamp segment_commit_ts = std::stoull(iter->Value().ToString(...
```

[↑ Back to docs](kv_utility_impl_cpp_docs.md)

### `Version`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](kv_utility_impl_cpp_docs.md)

### `vector`

```

std::shared_ptr<std::vector<SegmentID>> GetTableSegments(KVInstance *kv_instance,
                                                         const std:...
```

[↑ Back to docs](kv_utility_impl_cpp_docs.md)

### `version`

```
import :buffer_obj;
import :block_version;
import :buffer_manager;
```

[↑ Back to docs](kv_utility_impl_cpp_docs.md)

### `version_buffer`

```
                                               BlockVersion::PATH);
    BufferObj *version_buffer = buffer_mgr->GetBufferObject(version_filepath);
   ...
```

[↑ Back to docs](kv_utility_impl_cpp_docs.md)

### `version_filepath`

```
    BufferManager *buffer_mgr = InfinityContext::instance().storage()->buffer_manager();
    std::string version_filepath = fmt::format("{}/db_{}/tbl_...
```

[↑ Back to docs](kv_utility_impl_cpp_docs.md)


## W

### `WARRANTIES`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](kv_utility_impl_cpp_docs.md)

### `WITHOUT`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](kv_utility_impl_cpp_docs.md)

### `while`

```
    iter->Seek(segment_id_prefix);
    while (iter->Valid() && iter->Key().starts_with(segment_id_prefix)) {
        TxnTimeStamp segment_commit_ts = ...
```

[↑ Back to docs](kv_utility_impl_cpp_docs.md)

### `with`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](kv_utility_impl_cpp_docs.md)

### `writing`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](kv_utility_impl_cpp_docs.md)

### `www`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](kv_utility_impl_cpp_docs.md)


## Y

### `You`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](kv_utility_impl_cpp_docs.md)

### `you`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](kv_utility_impl_cpp_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
