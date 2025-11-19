# Keywords Index: chunk_index_meta_impl.cpp

**Source:** `src/storage/catalog/meta/chunk_index_meta_impl.cpp`
**Total Keywords:** 288

---


## A

### `ANY`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](chunk_index_meta_impl_cpp_docs.md)

### `AddObjRc`

```
        }
        index_buffer_->AddObjRc();
    }
```

[↑ Back to docs](chunk_index_meta_impl_cpp_docs.md)

### `All`

```
// Copyright(C) 2024 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](chunk_index_meta_impl_cpp_docs.md)

### `AllocateBufferObject`

```
                                                               buffer_mgr->persistence_manager());
                index_buffer_ = buffer_mgr->Allocat...
```

[↑ Back to docs](chunk_index_meta_impl_cpp_docs.md)

### `Apache`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](chunk_index_meta_impl_cpp_docs.md)

### `absolute_dict_file`

```
                std::string absolute_posting_file = fmt::format("{}/{}", InfinityContext::instance().config()->DataDir(), posting_file);
             ...
```

[↑ Back to docs](chunk_index_meta_impl_cpp_docs.md)

### `absolute_posting_file`

```
            } else {
                std::string absolute_posting_file = fmt::format("{}/{}", InfinityContext::instance().config()->DataDir(), posting...
```

[↑ Back to docs](chunk_index_meta_impl_cpp_docs.md)

### `add`

```
void ChunkIndexMetaInfo::FromJson(std::string_view json_str) {
    simdjson::padded_string json(json_str);
    simdjson::parser parser;
```

[↑ Back to docs](chunk_index_meta_impl_cpp_docs.md)

### `agreed`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](chunk_index_meta_impl_cpp_docs.md)

### `and`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](chunk_index_meta_impl_cpp_docs.md)

### `apache`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](chunk_index_meta_impl_cpp_docs.md)

### `applicable`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](chunk_index_meta_impl_cpp_docs.md)

### `auto`

```
        chunk_info_->ToJson(chunk_info_json);
        auto status = kv_instance_.Put(chunk_info_key, chunk_info_json.dump());
        if (!status.ok()...
```

[↑ Back to docs](chunk_index_meta_impl_cpp_docs.md)


## B

### `BASIS`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](chunk_index_meta_impl_cpp_docs.md)

### `BMPIndexFileWorker`

```
                auto file_worker =
                    std::make_unique<BMPIndexFileWorker>(std::make_shared<std::string>(InfinityContext::instance()....
```

[↑ Back to docs](chunk_index_meta_impl_cpp_docs.md)

### `BufferManager`

```
    {
        BufferManager *buffer_mgr = InfinityContext::instance().storage()->buffer_manager();
        switch (index_base->index_type_) {
```

[↑ Back to docs](chunk_index_meta_impl_cpp_docs.md)

### `BufferManagerError`

```
        if (index_buffer_ == nullptr) {
            return Status::BufferManagerError("AllocateBufferObject failed");
        }
```

[↑ Back to docs](chunk_index_meta_impl_cpp_docs.md)

### `BufferObj`

```

Status ChunkIndexMeta::GetIndexBuffer(BufferObj *&index_buffer) {
    if (!index_buffer_) {
```

[↑ Back to docs](chunk_index_meta_impl_cpp_docs.md)

### `base_name`

```
void ChunkIndexMetaInfo::ToJson(nlohmann::json &json) const {
    json["base_name"] = base_name_;
    json["base_row_id"] = base_row_id_.ToUint64();
```

[↑ Back to docs](chunk_index_meta_impl_cpp_docs.md)

### `base_name_`

```
void ChunkIndexMetaInfo::ToJson(nlohmann::json &json) const {
    json["base_name"] = base_name_;
    json["base_row_id"] = base_row_id_.ToUint64();
```

[↑ Back to docs](chunk_index_meta_impl_cpp_docs.md)

### `base_row_id`

```
    json["base_name"] = base_name_;
    json["base_row_id"] = base_row_id_.ToUint64();
    json["row_count"] = row_cnt_;
```

[↑ Back to docs](chunk_index_meta_impl_cpp_docs.md)

### `base_row_id_`

```
    json["base_name"] = base_name_;
    json["base_row_id"] = base_row_id_.ToUint64();
    json["row_count"] = row_cnt_;
```

[↑ Back to docs](chunk_index_meta_impl_cpp_docs.md)

### `bmp_index_file_name`

```
            case IndexType::kBMP: {
                auto bmp_index_file_name = std::make_shared<std::string>(IndexFileName(chunk_id_));
              ...
```

[↑ Back to docs](chunk_index_meta_impl_cpp_docs.md)

### `bmp_index_file_worker`

```
import :hnsw_file_worker;
import :bmp_index_file_worker;
import :emvb_index_file_worker;
```

[↑ Back to docs](chunk_index_meta_impl_cpp_docs.md)

### `break`

```
                index_buffer_ = buffer_mgr->AllocateBufferObject(std::move(index_file_worker));
                break;
            }
```

[↑ Back to docs](chunk_index_meta_impl_cpp_docs.md)

### `buffer_manager`

```
import :infinity_context;
import :buffer_manager;
import :secondary_index_file_worker;
```

[↑ Back to docs](chunk_index_meta_impl_cpp_docs.md)

### `buffer_mgr`

```
    {
        BufferManager *buffer_mgr = InfinityContext::instance().storage()->buffer_manager();
        switch (index_base->index_type_) {
```

[↑ Back to docs](chunk_index_meta_impl_cpp_docs.md)

### `buffer_obj`

```
    }
    auto *buffer_obj = buffer_mgr->GetBufferObject(index_file_worker->GetFilePath());
    if (buffer_obj == nullptr) {
```

[↑ Back to docs](chunk_index_meta_impl_cpp_docs.md)


## C

### `CONDITIONS`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](chunk_index_meta_impl_cpp_docs.md)

### `CatalogIdxChunkTagKey`

```
    const TableMeta &table_meta = table_index_meta.table_meta();
    return KeyEncode::CatalogIdxChunkTagKey(table_meta.db_id_str(),
                 ...
```

[↑ Back to docs](chunk_index_meta_impl_cpp_docs.md)

### `ChunkID`

```

std::string IndexFileName(ChunkID chunk_id) { return fmt::format("chunk_{}.idx", chunk_id); }

```

[↑ Back to docs](chunk_index_meta_impl_cpp_docs.md)

### `ChunkIndexMeta`

```

void ChunkIndexMetaInfo::ToJson(nlohmann::json &json) const {
    json["base_name"] = base_name_;
```

[↑ Back to docs](chunk_index_meta_impl_cpp_docs.md)

### `ChunkIndexMetaInfo`

```

void ChunkIndexMetaInfo::ToJson(nlohmann::json &json) const {
    json["base_name"] = base_name_;
```

[↑ Back to docs](chunk_index_meta_impl_cpp_docs.md)

### `ChunkIndexSnapshotInfo`

```

std::tuple<std::shared_ptr<ChunkIndexSnapshotInfo>, Status> ChunkIndexMeta::MapMetaToSnapShotInfo(ChunkID chunk_id) {
    std::shared_ptr<ChunkIndexS...
```

[↑ Back to docs](chunk_index_meta_impl_cpp_docs.md)

### `Clean`

```
    }
    index_buffer_->PickForCleanup();

```

[↑ Back to docs](chunk_index_meta_impl_cpp_docs.md)

### `Cleaned`

```
            if (pm != nullptr) {
                LOG_INFO(fmt::format("Cleaned chunk index entry, posting: {}, dictionary file: {}", posting_file, dic...
```

[↑ Back to docs](chunk_index_meta_impl_cpp_docs.md)

### `Cleanup`

```
    }
    index_buffer_->PickForCleanup();

```

[↑ Back to docs](chunk_index_meta_impl_cpp_docs.md)

### `ColumnDef`

```

    std::shared_ptr<ColumnDef> column_def;
    {
```

[↑ Back to docs](chunk_index_meta_impl_cpp_docs.md)

### `ConcatenatePath`

```
    if (index_base->index_type_ == IndexType::kFullText) {
        std::string index_prefix = VirtualStore::ConcatenatePath(*index_dir, "seg_" + std::...
```

[↑ Back to docs](chunk_index_meta_impl_cpp_docs.md)

### `Copyright`

```
// Copyright(C) 2024 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](chunk_index_meta_impl_cpp_docs.md)

### `c_str`

```

    std::string index_dir = fmt::format("{}/{}", InfinityContext::instance().config()->DataDir(), segment_index_meta_.GetSegmentIndexDir()->c_str());...
```

[↑ Back to docs](chunk_index_meta_impl_cpp_docs.md)

### `case`

```
        switch (index_base->index_type_) {
            case IndexType::kSecondary: {
                auto secondary_index_file_name = std::make_shared...
```

[↑ Back to docs](chunk_index_meta_impl_cpp_docs.md)

### `chunk`

```

module infinity_core:chunk_index_meta.impl;

```

[↑ Back to docs](chunk_index_meta_impl_cpp_docs.md)

### `chunk_`

```

module infinity_core:chunk_index_meta.impl;

```

[↑ Back to docs](chunk_index_meta_impl_cpp_docs.md)

### `chunk_id`

```

std::string IndexFileName(ChunkID chunk_id) { return fmt::format("chunk_{}.idx", chunk_id); }

```

[↑ Back to docs](chunk_index_meta_impl_cpp_docs.md)

### `chunk_id_`

```
ChunkIndexMeta::ChunkIndexMeta(ChunkID chunk_id, SegmentIndexMeta &segment_index_meta)
    : kv_instance_(segment_index_meta.kv_instance()), segment_i...
```

[↑ Back to docs](chunk_index_meta_impl_cpp_docs.md)

### `chunk_index_meta`

```

module infinity_core:chunk_index_meta.impl;

```

[↑ Back to docs](chunk_index_meta_impl_cpp_docs.md)

### `chunk_index_snapshot_info`

```
std::tuple<std::shared_ptr<ChunkIndexSnapshotInfo>, Status> ChunkIndexMeta::MapMetaToSnapShotInfo(ChunkID chunk_id) {
    std::shared_ptr<ChunkIndexSn...
```

[↑ Back to docs](chunk_index_meta_impl_cpp_docs.md)

### `chunk_info`

```

Status ChunkIndexMeta::GetChunkInfo(ChunkIndexMetaInfo *&chunk_info) {
    std::lock_guard<std::mutex> lock(mtx_);
```

[↑ Back to docs](chunk_index_meta_impl_cpp_docs.md)

### `chunk_info_`

```
    std::lock_guard<std::mutex> lock(mtx_);
    if (!chunk_info_) {
        Status status = LoadChunkInfo();
```

[↑ Back to docs](chunk_index_meta_impl_cpp_docs.md)

### `chunk_info_json`

```
        std::string chunk_info_key = GetChunkIndexTag("chunk_info");
        nlohmann::json chunk_info_json;
        chunk_info_->ToJson(chunk_info_js...
```

[↑ Back to docs](chunk_index_meta_impl_cpp_docs.md)

### `chunk_info_key`

```
    {
        std::string chunk_info_key = GetChunkIndexTag("chunk_info");
        nlohmann::json chunk_info_json;
```

[↑ Back to docs](chunk_index_meta_impl_cpp_docs.md)

### `chunk_info_ptr`

```

    ChunkIndexMetaInfo *chunk_info_ptr = nullptr;
    Status status = this->GetChunkInfo(chunk_info_ptr);
```

[↑ Back to docs](chunk_index_meta_impl_cpp_docs.md)

### `chunk_info_str`

```
    std::string chunk_info_key = GetChunkIndexTag("chunk_info");
    std::string chunk_info_str;
    Status s = kv_instance_.Get(chunk_info_key, chunk...
```

[↑ Back to docs](chunk_index_meta_impl_cpp_docs.md)

### `col_def`

```
    {
        auto [col_def, status] = table_index_meta.GetColumnDef();
        if (!status.ok()) {
```

[↑ Back to docs](chunk_index_meta_impl_cpp_docs.md)

### `col_status`

```
    }
    auto [column_def, col_status] = table_index_meta.GetColumnDef();
    if (!col_status.ok()) {
```

[↑ Back to docs](chunk_index_meta_impl_cpp_docs.md)

### `column_def`

```
import row_id;
import column_def;
import create_index_info;
```

[↑ Back to docs](chunk_index_meta_impl_cpp_docs.md)

### `column_length_file_name`

```
            case IndexType::kFullText: {
                auto column_length_file_name = std::make_shared<std::string>(chunk_info.base_name_ + LENGTH_S...
```

[↑ Back to docs](chunk_index_meta_impl_cpp_docs.md)

### `compliance`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](chunk_index_meta_impl_cpp_docs.md)

### `config`

```
                auto index_file_worker =
                    std::make_unique<SecondaryIndexFileWorker>(std::make_shared<std::string>(InfinityContext:...
```

[↑ Back to docs](chunk_index_meta_impl_cpp_docs.md)

### `const`

```

void ChunkIndexMetaInfo::ToJson(nlohmann::json &json) const {
    json["base_name"] = base_name_;
```

[↑ Back to docs](chunk_index_meta_impl_cpp_docs.md)

### `copy`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](chunk_index_meta_impl_cpp_docs.md)

### `create_index_info`

```
import column_def;
import create_index_info;

```

[↑ Back to docs](chunk_index_meta_impl_cpp_docs.md)


## D

### `DICT_SUFFIX`

```
            std::string posting_file = fmt::format("{}/{}", *index_dir, chunk_info_ptr->base_name_ + POSTING_SUFFIX);
            std::string dict_fil...
```

[↑ Back to docs](chunk_index_meta_impl_cpp_docs.md)

### `DataDir`

```
                auto index_file_worker =
                    std::make_unique<SecondaryIndexFileWorker>(std::make_shared<std::string>(InfinityContext:...
```

[↑ Back to docs](chunk_index_meta_impl_cpp_docs.md)

### `Delete`

```

                VirtualStore::DeleteFile(absolute_posting_file);
                VirtualStore::DeleteFile(absolute_dict_file);
```

[↑ Back to docs](chunk_index_meta_impl_cpp_docs.md)

### `DeleteFile`

```

                VirtualStore::DeleteFile(absolute_posting_file);
                VirtualStore::DeleteFile(absolute_dict_file);
```

[↑ Back to docs](chunk_index_meta_impl_cpp_docs.md)

### `db_id_str`

```
    const TableMeta &table_meta = table_index_meta.table_meta();
    return KeyEncode::CatalogIdxChunkTagKey(table_meta.db_id_str(),
                 ...
```

[↑ Back to docs](chunk_index_meta_impl_cpp_docs.md)

### `default`

```
            }
            default: {
                UnrecoverableError("Not implemented yet");
```

[↑ Back to docs](chunk_index_meta_impl_cpp_docs.md)

### `dict_file`

```
            std::string posting_file = fmt::format("{}/{}", *index_dir, chunk_info_ptr->base_name_ + POSTING_SUFFIX);
            std::string dict_fil...
```

[↑ Back to docs](chunk_index_meta_impl_cpp_docs.md)

### `dictionary`

```
            if (pm != nullptr) {
                LOG_INFO(fmt::format("Cleaned chunk index entry, posting: {}, dictionary file: {}", posting_file, dic...
```

[↑ Back to docs](chunk_index_meta_impl_cpp_docs.md)

### `distributed`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](chunk_index_meta_impl_cpp_docs.md)

### `doc`

```
    simdjson::parser parser;
    simdjson::document doc = parser.iterate(json);
    base_name_ = doc["base_name"].get<std::string>();
```

[↑ Back to docs](chunk_index_meta_impl_cpp_docs.md)

### `document`

```
    simdjson::parser parser;
    simdjson::document doc = parser.iterate(json);
    base_name_ = doc["base_name"].get<std::string>();
```

[↑ Back to docs](chunk_index_meta_impl_cpp_docs.md)

### `dump`

```
        chunk_info_->ToJson(chunk_info_json);
        auto status = kv_instance_.Put(chunk_info_key, chunk_info_json.dump());
        if (!status.ok()...
```

[↑ Back to docs](chunk_index_meta_impl_cpp_docs.md)


## E

### `EMVBIndexFileWorker`

```
                auto file_worker =
                    std::make_unique<EMVBIndexFileWorker>(std::make_shared<std::string>(InfinityContext::instance()...
```

[↑ Back to docs](chunk_index_meta_impl_cpp_docs.md)

### `either`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](chunk_index_meta_impl_cpp_docs.md)

### `else`

```
                handler.HandleWriteResult(result2);
            } else {
                std::string absolute_posting_file = fmt::format("{}/{}", Infi...
```

[↑ Back to docs](chunk_index_meta_impl_cpp_docs.md)

### `emvb_index_file_name`

```
            case IndexType::kEMVB: {
                auto emvb_index_file_name = std::make_shared<std::string>(IndexFileName(chunk_id_));
            ...
```

[↑ Back to docs](chunk_index_meta_impl_cpp_docs.md)

### `emvb_index_file_worker`

```
import :bmp_index_file_worker;
import :emvb_index_file_worker;
import :infinity_exception;
```

[↑ Back to docs](chunk_index_meta_impl_cpp_docs.md)

### `entry`

```
            if (pm != nullptr) {
                LOG_INFO(fmt::format("Cleaned chunk index entry, posting: {}, dictionary file: {}", posting_file, dic...
```

[↑ Back to docs](chunk_index_meta_impl_cpp_docs.md)

### `except`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](chunk_index_meta_impl_cpp_docs.md)

### `express`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](chunk_index_meta_impl_cpp_docs.md)


## F

### `FilePaths`

```

Status ChunkIndexMeta::FilePaths(std::vector<std::string> &paths) {
    Status status;
```

[↑ Back to docs](chunk_index_meta_impl_cpp_docs.md)

### `FileWorker`

```
                auto index_file_worker =
                    std::make_unique<SecondaryIndexFileWorker>(std::make_shared<std::string>(InfinityContext:...
```

[↑ Back to docs](chunk_index_meta_impl_cpp_docs.md)

### `FromJson`

```

void ChunkIndexMetaInfo::FromJson(std::string_view json_str) {
    simdjson::padded_string json(json_str);
```

[↑ Back to docs](chunk_index_meta_impl_cpp_docs.md)

### `FromUint64`

```
    base_name_ = doc["base_name"].get<std::string>();
    base_row_id_ = RowID::FromUint64(doc["base_row_id"].get<u64>());
    row_cnt_ = doc["row_cou...
```

[↑ Back to docs](chunk_index_meta_impl_cpp_docs.md)

### `failed`

```
        if (index_buffer_ == nullptr) {
            return Status::BufferManagerError("AllocateBufferObject failed");
        }
```

[↑ Back to docs](chunk_index_meta_impl_cpp_docs.md)

### `file`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](chunk_index_meta_impl_cpp_docs.md)

### `file_name`

```
            case IndexType::kSecondary: {
                auto secondary_index_file_name = std::make_shared<std::string>(IndexFileName(chunk_id_));
  ...
```

[↑ Back to docs](chunk_index_meta_impl_cpp_docs.md)

### `file_path`

```
            std::string file_name = IndexFileName(chunk_id_);
            std::string file_path = fmt::format("{}/{}", *index_dir, file_name);
       ...
```

[↑ Back to docs](chunk_index_meta_impl_cpp_docs.md)

### `file_worker`

```
import :buffer_manager;
import :secondary_index_file_worker;
import :ivf_index_file_worker;
```

[↑ Back to docs](chunk_index_meta_impl_cpp_docs.md)

### `fmt`

```

std::string IndexFileName(ChunkID chunk_id) { return fmt::format("chunk_{}.idx", chunk_id); }

```

[↑ Back to docs](chunk_index_meta_impl_cpp_docs.md)

### `for`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](chunk_index_meta_impl_cpp_docs.md)

### `format`

```

std::string IndexFileName(ChunkID chunk_id) { return fmt::format("chunk_{}.idx", chunk_id); }

```

[↑ Back to docs](chunk_index_meta_impl_cpp_docs.md)

### `full_text_files_`

```
        std::string len_file = index_prefix + LENGTH_SUFFIX;
        chunk_index_snapshot_info->full_text_files_.push_back(posting_file);
        chun...
```

[↑ Back to docs](chunk_index_meta_impl_cpp_docs.md)


## G

### `Get`

```

Status ChunkIndexMeta::GetChunkInfo(ChunkIndexMetaInfo *&chunk_info) {
    std::lock_guard<std::mutex> lock(mtx_);
```

[↑ Back to docs](chunk_index_meta_impl_cpp_docs.md)

### `GetBufferObject`

```
                                                    buffer_mgr->persistence_manager());
                index_buffer_ = buffer_mgr->GetBufferObject(st...
```

[↑ Back to docs](chunk_index_meta_impl_cpp_docs.md)

### `GetChunkIndexTag`

```
    {
        std::string chunk_info_key = GetChunkIndexTag("chunk_info");
        nlohmann::json chunk_info_json;
```

[↑ Back to docs](chunk_index_meta_impl_cpp_docs.md)

### `GetChunkInfo`

```

Status ChunkIndexMeta::GetChunkInfo(ChunkIndexMetaInfo *&chunk_info) {
    std::lock_guard<std::mutex> lock(mtx_);
```

[↑ Back to docs](chunk_index_meta_impl_cpp_docs.md)

### `GetColumnDef`

```
    {
        auto [col_def, status] = table_index_meta.GetColumnDef();
        if (!status.ok()) {
```

[↑ Back to docs](chunk_index_meta_impl_cpp_docs.md)

### `GetFilePath`

```
    }
    auto *buffer_obj = buffer_mgr->GetBufferObject(index_file_worker->GetFilePath());
    if (buffer_obj == nullptr) {
```

[↑ Back to docs](chunk_index_meta_impl_cpp_docs.md)

### `GetIndexBase`

```

    auto [index_base, index_status] = table_index_meta.GetIndexBase();
    if (!index_status.ok()) {
```

[↑ Back to docs](chunk_index_meta_impl_cpp_docs.md)

### `GetIndexBuffer`

```

Status ChunkIndexMeta::GetIndexBuffer(BufferObj *&index_buffer) {
    if (!index_buffer_) {
```

[↑ Back to docs](chunk_index_meta_impl_cpp_docs.md)

### `GetSegmentIndexDir`

```

    std::shared_ptr<std::string> index_dir = segment_index_meta_.GetSegmentIndexDir();
    {
```

[↑ Back to docs](chunk_index_meta_impl_cpp_docs.md)

### `GetTableIndexDir`

```
    }
    const auto &index_dir = table_index_meta.GetTableIndexDir();
    if (index_base->index_type_ == IndexType::kFullText) {
```

[↑ Back to docs](chunk_index_meta_impl_cpp_docs.md)

### `get`

```
    simdjson::document doc = parser.iterate(json);
    base_name_ = doc["base_name"].get<std::string>();
    base_row_id_ = RowID::FromUint64(doc["bas...
```

[↑ Back to docs](chunk_index_meta_impl_cpp_docs.md)

### `governing`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](chunk_index_meta_impl_cpp_docs.md)


## H

### `HandleWriteResult`

```

                handler.HandleWriteResult(result1);
                handler.HandleWriteResult(result2);
```

[↑ Back to docs](chunk_index_meta_impl_cpp_docs.md)

### `HnswFileWorker`

```
                auto index_file_worker =
                    std::make_unique<HnswFileWorker>(std::make_shared<std::string>(InfinityContext::instance(...
```

[↑ Back to docs](chunk_index_meta_impl_cpp_docs.md)

### `handler`

```
import :persistence_manager;
import :persist_result_handler;
import :virtual_store;
```

[↑ Back to docs](chunk_index_meta_impl_cpp_docs.md)

### `hnsw_file_worker`

```
import :raw_file_worker;
import :hnsw_file_worker;
import :bmp_index_file_worker;
```

[↑ Back to docs](chunk_index_meta_impl_cpp_docs.md)

### `hnsw_index_file_name`

```
            case IndexType::kHnsw: {
                auto hnsw_index_file_name = std::make_shared<std::string>(IndexFileName(chunk_id_));
            ...
```

[↑ Back to docs](chunk_index_meta_impl_cpp_docs.md)

### `https`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](chunk_index_meta_impl_cpp_docs.md)


## I

### `IVFIndexFileWorker`

```
                auto index_file_worker =
                    std::make_unique<IVFIndexFileWorker>(std::make_shared<std::string>(InfinityContext::insta...
```

[↑ Back to docs](chunk_index_meta_impl_cpp_docs.md)

### `Inc`

```
// Copyright(C) 2024 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](chunk_index_meta_impl_cpp_docs.md)

### `IndexFileName`

```

std::string IndexFileName(ChunkID chunk_id) { return fmt::format("chunk_{}.idx", chunk_id); }

```

[↑ Back to docs](chunk_index_meta_impl_cpp_docs.md)

### `IndexType`

```
        switch (index_base->index_type_) {
            case IndexType::kSecondary: {
                auto secondary_index_file_name = std::make_shared...
```

[↑ Back to docs](chunk_index_meta_impl_cpp_docs.md)

### `InfiniFlow`

```
// Copyright(C) 2024 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](chunk_index_meta_impl_cpp_docs.md)

### `InfinityContext`

```
    {
        BufferManager *buffer_mgr = InfinityContext::instance().storage()->buffer_manager();
        switch (index_base->index_type_) {
```

[↑ Back to docs](chunk_index_meta_impl_cpp_docs.md)

### `InitSet`

```

Status ChunkIndexMeta::InitSet(const ChunkIndexMetaInfo &chunk_info) {
    chunk_info_ = chunk_info;
```

[↑ Back to docs](chunk_index_meta_impl_cpp_docs.md)

### `idx`

```

std::string IndexFileName(ChunkID chunk_id) { return fmt::format("chunk_{}.idx", chunk_id); }

```

[↑ Back to docs](chunk_index_meta_impl_cpp_docs.md)

### `impl`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](chunk_index_meta_impl_cpp_docs.md)

### `implemented`

```
            case IndexType::kDiskAnn: {
                LOG_WARN("Not implemented");
                break;
```

[↑ Back to docs](chunk_index_meta_impl_cpp_docs.md)

### `implied`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](chunk_index_meta_impl_cpp_docs.md)

### `import`

```

import :chunk_index_meta;
import :kv_code;
```

[↑ Back to docs](chunk_index_meta_impl_cpp_docs.md)

### `index`

```

module infinity_core:chunk_index_meta.impl;

```

[↑ Back to docs](chunk_index_meta_impl_cpp_docs.md)

### `index_base`

```
import :segment_index_meta;
import :index_base;
import :index_defines;
```

[↑ Back to docs](chunk_index_meta_impl_cpp_docs.md)

### `index_buffer`

```

Status ChunkIndexMeta::GetIndexBuffer(BufferObj *&index_buffer) {
    if (!index_buffer_) {
```

[↑ Back to docs](chunk_index_meta_impl_cpp_docs.md)

### `index_buffer_`

```
Status ChunkIndexMeta::GetIndexBuffer(BufferObj *&index_buffer) {
    if (!index_buffer_) {
        Status status = LoadIndexBuffer();
```

[↑ Back to docs](chunk_index_meta_impl_cpp_docs.md)

### `index_def`

```
import :index_base;
import :index_defines;
import :infinity_context;
```

[↑ Back to docs](chunk_index_meta_impl_cpp_docs.md)

### `index_defines`

```
import :index_base;
import :index_defines;
import :infinity_context;
```

[↑ Back to docs](chunk_index_meta_impl_cpp_docs.md)

### `index_dir`

```

    std::shared_ptr<std::string> index_dir = segment_index_meta_.GetSegmentIndexDir();
    {
```

[↑ Back to docs](chunk_index_meta_impl_cpp_docs.md)

### `index_file_name`

```
            case IndexType::kSecondary: {
                auto secondary_index_file_name = std::make_shared<std::string>(IndexFileName(chunk_id_));
  ...
```

[↑ Back to docs](chunk_index_meta_impl_cpp_docs.md)

### `index_file_worker`

```
import :buffer_manager;
import :secondary_index_file_worker;
import :ivf_index_file_worker;
```

[↑ Back to docs](chunk_index_meta_impl_cpp_docs.md)

### `index_filename_`

```

    chunk_index_snapshot_info->index_filename_ = IndexFileName(chunk_id);
    TableIndexMeta &table_index_meta = segment_index_meta_.table_index_meta...
```

[↑ Back to docs](chunk_index_meta_impl_cpp_docs.md)

### `index_filepath`

```
            std::string index_file_name = IndexFileName(chunk_id_);
            std::string index_filepath = fmt::format("{}/{}", index_dir, index_fil...
```

[↑ Back to docs](chunk_index_meta_impl_cpp_docs.md)

### `index_id_str`

```
                                            table_meta.table_id_str(),
                                            table_index_meta.index_id_str(),
  ...
```

[↑ Back to docs](chunk_index_meta_impl_cpp_docs.md)

### `index_prefix`

```
    if (index_base->index_type_ == IndexType::kFullText) {
        std::string index_prefix = VirtualStore::ConcatenatePath(*index_dir, "seg_" + std::...
```

[↑ Back to docs](chunk_index_meta_impl_cpp_docs.md)

### `index_size`

```
    json["term_count"] = term_cnt_;
    json["index_size"] = index_size_;
}
```

[↑ Back to docs](chunk_index_meta_impl_cpp_docs.md)

### `index_size_`

```
    json["term_count"] = term_cnt_;
    json["index_size"] = index_size_;
}
```

[↑ Back to docs](chunk_index_meta_impl_cpp_docs.md)

### `index_status`

```

    auto [index_base, index_status] = table_index_meta.GetIndexBase();
    if (!index_status.ok()) {
```

[↑ Back to docs](chunk_index_meta_impl_cpp_docs.md)

### `index_type_`

```
        BufferManager *buffer_mgr = InfinityContext::instance().storage()->buffer_manager();
        switch (index_base->index_type_) {
            ca...
```

[↑ Back to docs](chunk_index_meta_impl_cpp_docs.md)

### `infinity`

```

module infinity_core:chunk_index_meta.impl;

```

[↑ Back to docs](chunk_index_meta_impl_cpp_docs.md)

### `infinity_context`

```
import :index_defines;
import :infinity_context;
import :buffer_manager;
```

[↑ Back to docs](chunk_index_meta_impl_cpp_docs.md)

### `infinity_core`

```

module infinity_core:chunk_index_meta.impl;

```

[↑ Back to docs](chunk_index_meta_impl_cpp_docs.md)

### `infinity_exception`

```
import :emvb_index_file_worker;
import :infinity_exception;
import :persistence_manager;
```

[↑ Back to docs](chunk_index_meta_impl_cpp_docs.md)

### `instance`

```
ChunkIndexMeta::ChunkIndexMeta(ChunkID chunk_id, SegmentIndexMeta &segment_index_meta)
    : kv_instance_(segment_index_meta.kv_instance()), segment_i...
```

[↑ Back to docs](chunk_index_meta_impl_cpp_docs.md)

### `iterate`

```
    simdjson::parser parser;
    simdjson::document doc = parser.iterate(json);
    base_name_ = doc["base_name"].get<std::string>();
```

[↑ Back to docs](chunk_index_meta_impl_cpp_docs.md)

### `ivf_index_file_name`

```
            case IndexType::kIVF: {
                auto ivf_index_file_name = std::make_shared<std::string>(IndexFileName(chunk_id_));
              ...
```

[↑ Back to docs](chunk_index_meta_impl_cpp_docs.md)

### `ivf_index_file_worker`

```
import :secondary_index_file_worker;
import :ivf_index_file_worker;
import :raw_file_worker;
```

[↑ Back to docs](chunk_index_meta_impl_cpp_docs.md)


## J

### `json`

```

void ChunkIndexMetaInfo::ToJson(nlohmann::json &json) const {
    json["base_name"] = base_name_;
```

[↑ Back to docs](chunk_index_meta_impl_cpp_docs.md)

### `json_str`

```

void ChunkIndexMetaInfo::FromJson(std::string_view json_str) {
    simdjson::padded_string json(json_str);
```

[↑ Back to docs](chunk_index_meta_impl_cpp_docs.md)


## K

### `KIND`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](chunk_index_meta_impl_cpp_docs.md)

### `KeyEncode`

```
    const TableMeta &table_meta = table_index_meta.table_meta();
    return KeyEncode::CatalogIdxChunkTagKey(table_meta.db_id_str(),
                 ...
```

[↑ Back to docs](chunk_index_meta_impl_cpp_docs.md)

### `kv_code`

```
import :chunk_index_meta;
import :kv_code;
import :kv_store;
```

[↑ Back to docs](chunk_index_meta_impl_cpp_docs.md)

### `kv_instance`

```
ChunkIndexMeta::ChunkIndexMeta(ChunkID chunk_id, SegmentIndexMeta &segment_index_meta)
    : kv_instance_(segment_index_meta.kv_instance()), segment_i...
```

[↑ Back to docs](chunk_index_meta_impl_cpp_docs.md)

### `kv_instance_`

```
ChunkIndexMeta::ChunkIndexMeta(ChunkID chunk_id, SegmentIndexMeta &segment_index_meta)
    : kv_instance_(segment_index_meta.kv_instance()), segment_i...
```

[↑ Back to docs](chunk_index_meta_impl_cpp_docs.md)

### `kv_store`

```
import :kv_code;
import :kv_store;
import :table_meta;
```

[↑ Back to docs](chunk_index_meta_impl_cpp_docs.md)


## L

### `LENGTH_SUFFIX`

```
            case IndexType::kFullText: {
                auto column_length_file_name = std::make_shared<std::string>(chunk_info.base_name_ + LENGTH_S...
```

[↑ Back to docs](chunk_index_meta_impl_cpp_docs.md)

### `LICENSE`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](chunk_index_meta_impl_cpp_docs.md)

### `LOG_INFO`

```
            if (pm != nullptr) {
                LOG_INFO(fmt::format("Cleaned chunk index entry, posting: {}, dictionary file: {}", posting_file, dic...
```

[↑ Back to docs](chunk_index_meta_impl_cpp_docs.md)

### `LOG_WARN`

```
            case IndexType::kDiskAnn: {
                LOG_WARN("Not implemented");
                break;
```

[↑ Back to docs](chunk_index_meta_impl_cpp_docs.md)

### `License`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](chunk_index_meta_impl_cpp_docs.md)

### `Licensed`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](chunk_index_meta_impl_cpp_docs.md)

### `LoadChunkInfo`

```
    if (!chunk_info_) {
        Status status = LoadChunkInfo();
        if (!status.ok()) {
```

[↑ Back to docs](chunk_index_meta_impl_cpp_docs.md)

### `LoadIndexBuffer`

```
    if (!index_buffer_) {
        Status status = LoadIndexBuffer();
        if (!status.ok()) {
```

[↑ Back to docs](chunk_index_meta_impl_cpp_docs.md)

### `LoadSet`

```

Status ChunkIndexMeta::LoadSet() {
    BufferManager *buffer_mgr = InfinityContext::instance().storage()->buffer_manager();
```

[↑ Back to docs](chunk_index_meta_impl_cpp_docs.md)

### `language`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](chunk_index_meta_impl_cpp_docs.md)

### `law`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](chunk_index_meta_impl_cpp_docs.md)

### `len_file`

```
        std::string dict_file = index_prefix + DICT_SUFFIX;
        std::string len_file = index_prefix + LENGTH_SUFFIX;
        chunk_index_snapshot_...
```

[↑ Back to docs](chunk_index_meta_impl_cpp_docs.md)

### `licenses`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](chunk_index_meta_impl_cpp_docs.md)

### `limitations`

```
// See the License for the specific language governing permissions and
// limitations under the License.

```

[↑ Back to docs](chunk_index_meta_impl_cpp_docs.md)

### `lock`

```
Status ChunkIndexMeta::GetChunkInfo(ChunkIndexMetaInfo *&chunk_info) {
    std::lock_guard<std::mutex> lock(mtx_);
    if (!chunk_info_) {
```

[↑ Back to docs](chunk_index_meta_impl_cpp_docs.md)

### `lock_guard`

```
Status ChunkIndexMeta::GetChunkInfo(ChunkIndexMetaInfo *&chunk_info) {
    std::lock_guard<std::mutex> lock(mtx_);
    if (!chunk_info_) {
```

[↑ Back to docs](chunk_index_meta_impl_cpp_docs.md)

### `logger`

```
import :virtual_store;
import :logger;
import :file_worker;
```

[↑ Back to docs](chunk_index_meta_impl_cpp_docs.md)


## M

### `MapMetaToSnapShotInfo`

```

std::tuple<std::shared_ptr<ChunkIndexSnapshotInfo>, Status> ChunkIndexMeta::MapMetaToSnapShotInfo(ChunkID chunk_id) {
    std::shared_ptr<ChunkIndexS...
```

[↑ Back to docs](chunk_index_meta_impl_cpp_docs.md)

### `make_shared`

```
            case IndexType::kSecondary: {
                auto secondary_index_file_name = std::make_shared<std::string>(IndexFileName(chunk_id_));
  ...
```

[↑ Back to docs](chunk_index_meta_impl_cpp_docs.md)

### `make_unique`

```
                auto index_file_worker =
                    std::make_unique<SecondaryIndexFileWorker>(std::make_shared<std::string>(InfinityContext:...
```

[↑ Back to docs](chunk_index_meta_impl_cpp_docs.md)

### `may`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](chunk_index_meta_impl_cpp_docs.md)

### `module`

```

module;

```

[↑ Back to docs](chunk_index_meta_impl_cpp_docs.md)

### `move`

```
        }
        column_def = std::move(col_def);
    }
```

[↑ Back to docs](chunk_index_meta_impl_cpp_docs.md)

### `mtx_`

```
Status ChunkIndexMeta::GetChunkInfo(ChunkIndexMetaInfo *&chunk_info) {
    std::lock_guard<std::mutex> lock(mtx_);
    if (!chunk_info_) {
```

[↑ Back to docs](chunk_index_meta_impl_cpp_docs.md)

### `mutex`

```
Status ChunkIndexMeta::GetChunkInfo(ChunkIndexMetaInfo *&chunk_info) {
    std::lock_guard<std::mutex> lock(mtx_);
    if (!chunk_info_) {
```

[↑ Back to docs](chunk_index_meta_impl_cpp_docs.md)


## N

### `Not`

```
            case IndexType::kDiskAnn: {
                LOG_WARN("Not implemented");
                break;
```

[↑ Back to docs](chunk_index_meta_impl_cpp_docs.md)

### `namespace`

```

namespace infinity {

```

[↑ Back to docs](chunk_index_meta_impl_cpp_docs.md)

### `nlohmann`

```

void ChunkIndexMetaInfo::ToJson(nlohmann::json &json) const {
    json["base_name"] = base_name_;
```

[↑ Back to docs](chunk_index_meta_impl_cpp_docs.md)

### `not`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](chunk_index_meta_impl_cpp_docs.md)

### `nullptr`

```
        }
        if (index_buffer_ == nullptr) {
            return Status::BufferManagerError("AllocateBufferObject failed");
```

[↑ Back to docs](chunk_index_meta_impl_cpp_docs.md)


## O

### `obtain`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](chunk_index_meta_impl_cpp_docs.md)

### `org`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](chunk_index_meta_impl_cpp_docs.md)


## P

### `POSTING_SUFFIX`

```

            std::string posting_file = fmt::format("{}/{}", *index_dir, chunk_info_ptr->base_name_ + POSTING_SUFFIX);
            std::string dict_fi...
```

[↑ Back to docs](chunk_index_meta_impl_cpp_docs.md)

### `PersistResultHandler`

```

                PersistResultHandler handler(pm);
                PersistWriteResult result1 = pm->Cleanup(posting_file);
```

[↑ Back to docs](chunk_index_meta_impl_cpp_docs.md)

### `PersistWriteResult`

```
                PersistResultHandler handler(pm);
                PersistWriteResult result1 = pm->Cleanup(posting_file);
                PersistWrite...
```

[↑ Back to docs](chunk_index_meta_impl_cpp_docs.md)

### `PersistenceManager`

```

            PersistenceManager *pm = InfinityContext::instance().persistence_manager();
            if (pm != nullptr) {
```

[↑ Back to docs](chunk_index_meta_impl_cpp_docs.md)

### `PickForCleanup`

```
    }
    index_buffer_->PickForCleanup();

```

[↑ Back to docs](chunk_index_meta_impl_cpp_docs.md)

### `Put`

```
        chunk_info_->ToJson(chunk_info_json);
        auto status = kv_instance_.Put(chunk_info_key, chunk_info_json.dump());
        if (!status.ok()...
```

[↑ Back to docs](chunk_index_meta_impl_cpp_docs.md)

### `padded_string`

```
void ChunkIndexMetaInfo::FromJson(std::string_view json_str) {
    simdjson::padded_string json(json_str);
    simdjson::parser parser;
```

[↑ Back to docs](chunk_index_meta_impl_cpp_docs.md)

### `parser`

```
    simdjson::padded_string json(json_str);
    simdjson::parser parser;
    simdjson::document doc = parser.iterate(json);
```

[↑ Back to docs](chunk_index_meta_impl_cpp_docs.md)

### `paths`

```

Status ChunkIndexMeta::FilePaths(std::vector<std::string> &paths) {
    Status status;
```

[↑ Back to docs](chunk_index_meta_impl_cpp_docs.md)

### `permissions`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](chunk_index_meta_impl_cpp_docs.md)

### `persist_result_handler`

```
import :persistence_manager;
import :persist_result_handler;
import :virtual_store;
```

[↑ Back to docs](chunk_index_meta_impl_cpp_docs.md)

### `persistence_manager`

```
import :infinity_exception;
import :persistence_manager;
import :persist_result_handler;
```

[↑ Back to docs](chunk_index_meta_impl_cpp_docs.md)

### `posting`

```

            std::string posting_file = fmt::format("{}/{}", *index_dir, chunk_info_ptr->base_name_ + POSTING_SUFFIX);
            std::string dict_fi...
```

[↑ Back to docs](chunk_index_meta_impl_cpp_docs.md)

### `posting_file`

```

            std::string posting_file = fmt::format("{}/{}", *index_dir, chunk_info_ptr->base_name_ + POSTING_SUFFIX);
            std::string dict_fi...
```

[↑ Back to docs](chunk_index_meta_impl_cpp_docs.md)

### `push_back`

```
        case IndexType::kFullText: {
            paths.push_back(fmt::format("{}/{}", *index_dir, chunk_info_ptr->base_name_ + POSTING_SUFFIX));
     ...
```

[↑ Back to docs](chunk_index_meta_impl_cpp_docs.md)


## R

### `RawFileWorker`

```
                auto index_file_worker =
                    std::make_unique<RawFileWorker>(std::make_shared<std::string>(InfinityContext::instance()...
```

[↑ Back to docs](chunk_index_meta_impl_cpp_docs.md)

### `RestoreSet`

```

Status ChunkIndexMeta::RestoreSet() {
    BufferManager *buffer_mgr = InfinityContext::instance().storage()->buffer_manager();
```

[↑ Back to docs](chunk_index_meta_impl_cpp_docs.md)

### `RestoreSetFromSnapshot`

```

Status ChunkIndexMeta::RestoreSetFromSnapshot(const ChunkIndexMetaInfo &chunk_info) {
    chunk_info_ = chunk_info;
```

[↑ Back to docs](chunk_index_meta_impl_cpp_docs.md)

### `RowID`

```
    base_name_ = doc["base_name"].get<std::string>();
    base_row_id_ = RowID::FromUint64(doc["base_row_id"].get<u64>());
    row_cnt_ = doc["row_cou...
```

[↑ Back to docs](chunk_index_meta_impl_cpp_docs.md)

### `raw_file_worker`

```
import :ivf_index_file_worker;
import :raw_file_worker;
import :hnsw_file_worker;
```

[↑ Back to docs](chunk_index_meta_impl_cpp_docs.md)

### `required`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](chunk_index_meta_impl_cpp_docs.md)

### `reserved`

```
// Copyright(C) 2024 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](chunk_index_meta_impl_cpp_docs.md)

### `result1`

```
                PersistResultHandler handler(pm);
                PersistWriteResult result1 = pm->Cleanup(posting_file);
                PersistWrite...
```

[↑ Back to docs](chunk_index_meta_impl_cpp_docs.md)

### `result2`

```
                PersistWriteResult result1 = pm->Cleanup(posting_file);
                PersistWriteResult result2 = pm->Cleanup(dict_file);

```

[↑ Back to docs](chunk_index_meta_impl_cpp_docs.md)

### `return`

```

std::string IndexFileName(ChunkID chunk_id) { return fmt::format("chunk_{}.idx", chunk_id); }

```

[↑ Back to docs](chunk_index_meta_impl_cpp_docs.md)

### `rights`

```
// Copyright(C) 2024 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](chunk_index_meta_impl_cpp_docs.md)

### `row_cnt_`

```
    json["base_row_id"] = base_row_id_.ToUint64();
    json["row_count"] = row_cnt_;
    json["term_count"] = term_cnt_;
```

[↑ Back to docs](chunk_index_meta_impl_cpp_docs.md)

### `row_count`

```
    json["base_row_id"] = base_row_id_.ToUint64();
    json["row_count"] = row_cnt_;
    json["term_count"] = term_cnt_;
```

[↑ Back to docs](chunk_index_meta_impl_cpp_docs.md)

### `row_id`

```

import row_id;
import column_def;
```

[↑ Back to docs](chunk_index_meta_impl_cpp_docs.md)


## S

### `SecondaryIndexFileWorker`

```
                auto index_file_worker =
                    std::make_unique<SecondaryIndexFileWorker>(std::make_shared<std::string>(InfinityContext:...
```

[↑ Back to docs](chunk_index_meta_impl_cpp_docs.md)

### `See`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](chunk_index_meta_impl_cpp_docs.md)

### `SegmentIndexMeta`

```

ChunkIndexMeta::ChunkIndexMeta(ChunkID chunk_id, SegmentIndexMeta &segment_index_meta)
    : kv_instance_(segment_index_meta.kv_instance()), segment_...
```

[↑ Back to docs](chunk_index_meta_impl_cpp_docs.md)

### `SetChunkInfo`

```

Status ChunkIndexMeta::SetChunkInfo(const ChunkIndexMetaInfo &chunk_info) {
    chunk_info_ = chunk_info;
```

[↑ Back to docs](chunk_index_meta_impl_cpp_docs.md)

### `Status`

```

Status ChunkIndexMeta::GetChunkInfo(ChunkIndexMetaInfo *&chunk_info) {
    std::lock_guard<std::mutex> lock(mtx_);
```

[↑ Back to docs](chunk_index_meta_impl_cpp_docs.md)

### `secondary_index_file_name`

```
            case IndexType::kSecondary: {
                auto secondary_index_file_name = std::make_shared<std::string>(IndexFileName(chunk_id_));
  ...
```

[↑ Back to docs](chunk_index_meta_impl_cpp_docs.md)

### `secondary_index_file_worker`

```
import :buffer_manager;
import :secondary_index_file_worker;
import :ivf_index_file_worker;
```

[↑ Back to docs](chunk_index_meta_impl_cpp_docs.md)

### `seg_`

```
    if (index_base->index_type_ == IndexType::kFullText) {
        std::string index_prefix = VirtualStore::ConcatenatePath(*index_dir, "seg_" + std::...
```

[↑ Back to docs](chunk_index_meta_impl_cpp_docs.md)

### `segment_id`

```
                                            table_index_meta.index_id_str(),
                                            segment_index_meta_.segment_i...
```

[↑ Back to docs](chunk_index_meta_impl_cpp_docs.md)

### `segment_index_meta`

```
import :table_index_meta;
import :segment_index_meta;
import :index_base;
```

[↑ Back to docs](chunk_index_meta_impl_cpp_docs.md)

### `segment_index_meta_`

```
ChunkIndexMeta::ChunkIndexMeta(ChunkID chunk_id, SegmentIndexMeta &segment_index_meta)
    : kv_instance_(segment_index_meta.kv_instance()), segment_i...
```

[↑ Back to docs](chunk_index_meta_impl_cpp_docs.md)

### `segment_offset_`

```
                auto emvb_index_file_name = std::make_shared<std::string>(IndexFileName(chunk_id_));
                const auto segment_start_offset =...
```

[↑ Back to docs](chunk_index_meta_impl_cpp_docs.md)

### `segment_start_offset`

```
                auto emvb_index_file_name = std::make_shared<std::string>(IndexFileName(chunk_id_));
                const auto segment_start_offset =...
```

[↑ Back to docs](chunk_index_meta_impl_cpp_docs.md)

### `shared_ptr`

```

    std::shared_ptr<ColumnDef> column_def;
    {
```

[↑ Back to docs](chunk_index_meta_impl_cpp_docs.md)

### `simdjson`

```
void ChunkIndexMetaInfo::FromJson(std::string_view json_str) {
    simdjson::padded_string json(json_str);
    simdjson::parser parser;
```

[↑ Back to docs](chunk_index_meta_impl_cpp_docs.md)

### `size_t`

```
    RowID base_row_id = chunk_info_ptr->base_row_id_;
    size_t row_count = chunk_info_ptr->row_cnt_;
    const std::string &base_name = chunk_info_p...
```

[↑ Back to docs](chunk_index_meta_impl_cpp_docs.md)

### `sizeof`

```
                                                    std::move(column_length_file_name),
                                                    chunk_info...
```

[↑ Back to docs](chunk_index_meta_impl_cpp_docs.md)

### `software`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](chunk_index_meta_impl_cpp_docs.md)

### `specific`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](chunk_index_meta_impl_cpp_docs.md)

### `status`

```
    if (!chunk_info_) {
        Status status = LoadChunkInfo();
        if (!status.ok()) {
```

[↑ Back to docs](chunk_index_meta_impl_cpp_docs.md)

### `std`

```

import std;

```

[↑ Back to docs](chunk_index_meta_impl_cpp_docs.md)

### `storage`

```
    {
        BufferManager *buffer_mgr = InfinityContext::instance().storage()->buffer_manager();
        switch (index_base->index_type_) {
```

[↑ Back to docs](chunk_index_meta_impl_cpp_docs.md)

### `string`

```

std::string IndexFileName(ChunkID chunk_id) { return fmt::format("chunk_{}.idx", chunk_id); }

```

[↑ Back to docs](chunk_index_meta_impl_cpp_docs.md)

### `string_view`

```

void ChunkIndexMetaInfo::FromJson(std::string_view json_str) {
    simdjson::padded_string json(json_str);
```

[↑ Back to docs](chunk_index_meta_impl_cpp_docs.md)

### `switch`

```
        BufferManager *buffer_mgr = InfinityContext::instance().storage()->buffer_manager();
        switch (index_base->index_type_) {
            ca...
```

[↑ Back to docs](chunk_index_meta_impl_cpp_docs.md)


## T

### `TableIndexMeta`

```

    TableIndexMeta &table_index_meta = segment_index_meta_.table_index_meta();

```

[↑ Back to docs](chunk_index_meta_impl_cpp_docs.md)

### `TableMeta`

```
    const TableIndexMeta &table_index_meta = segment_index_meta_.table_index_meta();
    const TableMeta &table_meta = table_index_meta.table_meta();
...
```

[↑ Back to docs](chunk_index_meta_impl_cpp_docs.md)

### `TempDir`

```
                    std::make_unique<SecondaryIndexFileWorker>(std::make_shared<std::string>(InfinityContext::instance().config()->DataDir()),
       ...
```

[↑ Back to docs](chunk_index_meta_impl_cpp_docs.md)

### `ToJson`

```

void ChunkIndexMetaInfo::ToJson(nlohmann::json &json) const {
    json["base_name"] = base_name_;
```

[↑ Back to docs](chunk_index_meta_impl_cpp_docs.md)

### `ToUint64`

```
    json["base_name"] = base_name_;
    json["base_row_id"] = base_row_id_.ToUint64();
    json["row_count"] = row_cnt_;
```

[↑ Back to docs](chunk_index_meta_impl_cpp_docs.md)

### `table_id_str`

```
    return KeyEncode::CatalogIdxChunkTagKey(table_meta.db_id_str(),
                                            table_meta.table_id_str(),
           ...
```

[↑ Back to docs](chunk_index_meta_impl_cpp_docs.md)

### `table_index_meta`

```
import :table_meta;
import :table_index_meta;
import :segment_index_meta;
```

[↑ Back to docs](chunk_index_meta_impl_cpp_docs.md)

### `table_meta`

```
import :kv_store;
import :table_meta;
import :table_index_meta;
```

[↑ Back to docs](chunk_index_meta_impl_cpp_docs.md)

### `tag`

```

std::string ChunkIndexMeta::GetChunkIndexTag(const std::string &tag) const {
    const TableIndexMeta &table_index_meta = segment_index_meta_.table_i...
```

[↑ Back to docs](chunk_index_meta_impl_cpp_docs.md)

### `term_cnt_`

```
    json["row_count"] = row_cnt_;
    json["term_count"] = term_cnt_;
    json["index_size"] = index_size_;
```

[↑ Back to docs](chunk_index_meta_impl_cpp_docs.md)

### `term_count`

```
    json["row_count"] = row_cnt_;
    json["term_count"] = term_cnt_;
    json["index_size"] = index_size_;
```

[↑ Back to docs](chunk_index_meta_impl_cpp_docs.md)

### `the`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](chunk_index_meta_impl_cpp_docs.md)

### `this`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](chunk_index_meta_impl_cpp_docs.md)

### `to_string`

```
    if (index_base->index_type_ == IndexType::kFullText) {
        std::string index_prefix = VirtualStore::ConcatenatePath(*index_dir, "seg_" + std::...
```

[↑ Back to docs](chunk_index_meta_impl_cpp_docs.md)

### `tuple`

```

std::tuple<std::shared_ptr<ChunkIndexSnapshotInfo>, Status> ChunkIndexMeta::MapMetaToSnapShotInfo(ChunkID chunk_id) {
    std::shared_ptr<ChunkIndexS...
```

[↑ Back to docs](chunk_index_meta_impl_cpp_docs.md)

### `type`

```
        BufferManager *buffer_mgr = InfinityContext::instance().storage()->buffer_manager();
        switch (index_base->index_type_) {
            ca...
```

[↑ Back to docs](chunk_index_meta_impl_cpp_docs.md)


## U

### `UninitSet`

```

Status ChunkIndexMeta::UninitSet(UsageFlag usage_flag) {
    Status status = this->GetIndexBuffer(index_buffer_);
```

[↑ Back to docs](chunk_index_meta_impl_cpp_docs.md)

### `Unless`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](chunk_index_meta_impl_cpp_docs.md)

### `UnrecoverableError`

```
            default: {
                UnrecoverableError("Not implemented yet");
            }
```

[↑ Back to docs](chunk_index_meta_impl_cpp_docs.md)

### `Unsupported`

```
        default: {
            UnrecoverableError("Unsupported index type when add wal.");
        }
```

[↑ Back to docs](chunk_index_meta_impl_cpp_docs.md)

### `UsageFlag`

```

Status ChunkIndexMeta::UninitSet(UsageFlag usage_flag) {
    Status status = this->GetIndexBuffer(index_buffer_);
```

[↑ Back to docs](chunk_index_meta_impl_cpp_docs.md)

### `u32`

```
                                                    std::move(column_length_file_name),
                                                    chunk_info...
```

[↑ Back to docs](chunk_index_meta_impl_cpp_docs.md)

### `u64`

```
    base_name_ = doc["base_name"].get<std::string>();
    base_row_id_ = RowID::FromUint64(doc["base_row_id"].get<u64>());
    row_cnt_ = doc["row_cou...
```

[↑ Back to docs](chunk_index_meta_impl_cpp_docs.md)

### `under`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](chunk_index_meta_impl_cpp_docs.md)

### `unique_ptr`

```
    std::shared_ptr<std::string> index_dir = segment_index_meta_.GetSegmentIndexDir();
    std::unique_ptr<FileWorker> index_file_worker;
    switch (...
```

[↑ Back to docs](chunk_index_meta_impl_cpp_docs.md)

### `usage_flag`

```

Status ChunkIndexMeta::UninitSet(UsageFlag usage_flag) {
    Status status = this->GetIndexBuffer(index_buffer_);
```

[↑ Back to docs](chunk_index_meta_impl_cpp_docs.md)

### `use`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](chunk_index_meta_impl_cpp_docs.md)


## V

### `Version`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](chunk_index_meta_impl_cpp_docs.md)

### `VirtualStore`

```

                VirtualStore::DeleteFile(absolute_posting_file);
                VirtualStore::DeleteFile(absolute_dict_file);
```

[↑ Back to docs](chunk_index_meta_impl_cpp_docs.md)

### `value`

```
    }
    chunk_info = &chunk_info_.value();
    return Status::OK();
```

[↑ Back to docs](chunk_index_meta_impl_cpp_docs.md)

### `vector`

```

Status ChunkIndexMeta::FilePaths(std::vector<std::string> &paths) {
    Status status;
```

[↑ Back to docs](chunk_index_meta_impl_cpp_docs.md)

### `virtual_store`

```
import :persist_result_handler;
import :virtual_store;
import :logger;
```

[↑ Back to docs](chunk_index_meta_impl_cpp_docs.md)

### `void`

```

void ChunkIndexMetaInfo::ToJson(nlohmann::json &json) const {
    json["base_name"] = base_name_;
```

[↑ Back to docs](chunk_index_meta_impl_cpp_docs.md)


## W

### `WARRANTIES`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](chunk_index_meta_impl_cpp_docs.md)

### `WITHOUT`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](chunk_index_meta_impl_cpp_docs.md)

### `wal`

```
        default: {
            UnrecoverableError("Unsupported index type when add wal.");
        }
```

[↑ Back to docs](chunk_index_meta_impl_cpp_docs.md)

### `when`

```
        default: {
            UnrecoverableError("Unsupported index type when add wal.");
        }
```

[↑ Back to docs](chunk_index_meta_impl_cpp_docs.md)

### `with`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](chunk_index_meta_impl_cpp_docs.md)

### `writing`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](chunk_index_meta_impl_cpp_docs.md)

### `www`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](chunk_index_meta_impl_cpp_docs.md)


## Y

### `You`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](chunk_index_meta_impl_cpp_docs.md)

### `yet`

```
            default: {
                UnrecoverableError("Not implemented yet");
            }
```

[↑ Back to docs](chunk_index_meta_impl_cpp_docs.md)

### `you`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](chunk_index_meta_impl_cpp_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
