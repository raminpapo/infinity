# Keywords Index: snapshot_info_impl.cpp

**Source:** `src/storage/common/snapshot_info_impl.cpp`
**Total Keywords:** 500

---


## A

### `ANY`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](snapshot_info_impl_cpp_docs.md)

### `Add`

```

            const ObjAddr &obj_addr = pm_handler.HandleReadResult(result);
            if (!obj_addr.Valid()) {
```

[↑ Back to docs](snapshot_info_impl_cpp_docs.md)

### `All`

```
// Copyright(C) 2024 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](snapshot_info_impl_cpp_docs.md)

### `Apache`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](snapshot_info_impl_cpp_docs.md)

### `Append`

```

            Status write_status = write_file_handle->Append(buffer.get(), file_size);
            if (!write_status.ok()) {
```

[↑ Back to docs](snapshot_info_impl_cpp_docs.md)

### `Atomic`

```

    // Atomically move temporary directory to final location
    std::string final_snapshot_dir = fmt::format("{}/{}", save_dir, snapshot_name_);
```

[↑ Back to docs](snapshot_info_impl_cpp_docs.md)

### `Atomically`

```

    // Atomically move temporary directory to final location
    std::string final_snapshot_dir = fmt::format("{}/{}", save_dir, snapshot_name_);
```

[↑ Back to docs](snapshot_info_impl_cpp_docs.md)

### `actual_row_count`

```
    json_res["row_count"] = row_count_;
    json_res["actual_row_count"] = actual_row_count_;
    json_res["segment_status"] = status_;
```

[↑ Back to docs](snapshot_info_impl_cpp_docs.md)

### `actual_row_count_`

```
    json_res["row_count"] = row_count_;
    json_res["actual_row_count"] = actual_row_count_;
    json_res["segment_status"] = status_;
```

[↑ Back to docs](snapshot_info_impl_cpp_docs.md)

### `address`

```
        // For dictionary files, the FST is embedded at the end
        // Read the FST root address from the end of the file
        size_t fst_root_...
```

[↑ Back to docs](snapshot_info_impl_cpp_docs.md)

### `addresses`

```
        if (root_addr >= fst_len || len > fst_len) {
            LOG_WARN("FST validation: Invalid addresses. root_addr=" + std::to_string(root_addr) ...
```

[↑ Back to docs](snapshot_info_impl_cpp_docs.md)

### `after`

```
            write_file_handle->Sync();
            // Validate FST files after copying to catch corruption early
            if (dst_file_path.find("....
```

[↑ Back to docs](snapshot_info_impl_cpp_docs.md)

### `agreed`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](snapshot_info_impl_cpp_docs.md)

### `all`

```
        if (rc < 0 || data_ptr == nullptr || data_len < 36) {
            LOG_WARN("FST validation: Failed to mmap file or file too small. rc=" + std:...
```

[↑ Back to docs](snapshot_info_impl_cpp_docs.md)

### `and`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](snapshot_info_impl_cpp_docs.md)

### `any`

```
        // Find and replace the tbl_* pattern in the file path
        // Look for pattern: /db_*/tbl_* where * can be any number of digits
        si...
```

[↑ Back to docs](snapshot_info_impl_cpp_docs.md)

### `apache`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](snapshot_info_impl_cpp_docs.md)

### `applicable`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](snapshot_info_impl_cpp_docs.md)

### `atomic`

```
    auto data_copy_start = std::chrono::high_resolution_clock::now();
    // Create temporary directory for atomic operation
    std::string temp_snap...
```

[↑ Back to docs](snapshot_info_impl_cpp_docs.md)

### `auto`

```
    json_res["filepath"] = filepath_;
    for (const auto &outline_snapshot : outline_snapshots_) {
        json_res["outlines"].emplace_back(outline_...
```

[↑ Back to docs](snapshot_info_impl_cpp_docs.md)


## B

### `BASIS`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](snapshot_info_impl_cpp_docs.md)

### `Basic`

```

        // Basic sanity checks
        if (root_addr >= fst_len || len > fst_len) {
```

[↑ Back to docs](snapshot_info_impl_cpp_docs.md)

### `BlockColumnSnapshotInfo`

```

nlohmann::json BlockColumnSnapshotInfo::Serialize() {
    nlohmann::json json_res;
```

[↑ Back to docs](snapshot_info_impl_cpp_docs.md)

### `BlockSnapshotInfo`

```

nlohmann::json BlockSnapshotInfo::Serialize() {
    nlohmann::json json_res;
```

[↑ Back to docs](snapshot_info_impl_cpp_docs.md)

### `BlockVersion`

```

            files.emplace_back(VirtualStore::ConcatenatePath(block_snapshot->block_dir_, *BlockVersion::FileName()));
        }
```

[↑ Back to docs](snapshot_info_impl_cpp_docs.md)

### `back`

```
    for (const auto &outline_snapshot : outline_snapshots_) {
        json_res["outlines"].emplace_back(outline_snapshot->filepath_);
    }
```

[↑ Back to docs](snapshot_info_impl_cpp_docs.md)

### `base_name`

```
    json_res["chunk_id"] = chunk_id_;
    json_res["base_name"] = base_name_;
    json_res["base_row_id"] = base_row_id_.ToString();
```

[↑ Back to docs](snapshot_info_impl_cpp_docs.md)

### `base_name_`

```
    json_res["chunk_id"] = chunk_id_;
    json_res["base_name"] = base_name_;
    json_res["base_row_id"] = base_row_id_.ToString();
```

[↑ Back to docs](snapshot_info_impl_cpp_docs.md)

### `base_row_id`

```
    json_res["base_name"] = base_name_;
    json_res["base_row_id"] = base_row_id_.ToString();
    json_res["row_cnt"] = row_cnt_;
```

[↑ Back to docs](snapshot_info_impl_cpp_docs.md)

### `base_row_id_`

```
    json_res["base_name"] = base_name_;
    json_res["base_row_id"] = base_row_id_.ToString();
    json_res["row_cnt"] = row_cnt_;
```

[↑ Back to docs](snapshot_info_impl_cpp_docs.md)

### `basic`

```

    // Deserialize basic fields
    database_snapshot->version_ = snapshot_meta_json["version"];
```

[↑ Back to docs](snapshot_info_impl_cpp_docs.md)

### `begin`

```

        // Now read the version from the FST data (not the beginning of the file)
        u64 version = ReadU64LE(fst_data);
```

[↑ Back to docs](snapshot_info_impl_cpp_docs.md)

### `begin_ts`

```
    table_snapshot->txn_id_ = snapshot_meta_json["txn_id"];
    // table_snapshot->begin_ts_ = snapshot_meta_json["begin_ts"];
    // table_snapshot->...
```

[↑ Back to docs](snapshot_info_impl_cpp_docs.md)

### `begin_ts_`

```
    table_snapshot->txn_id_ = snapshot_meta_json["txn_id"];
    // table_snapshot->begin_ts_ = snapshot_meta_json["begin_ts"];
    // table_snapshot->...
```

[↑ Back to docs](snapshot_info_impl_cpp_docs.md)

### `beginning`

```

        // Now read the version from the FST data (not the beginning of the file)
        u64 version = ReadU64LE(fst_data);
```

[↑ Back to docs](snapshot_info_impl_cpp_docs.md)

### `block_dir`

```
    json_res["block_id"] = block_id_;
    json_res["block_dir"] = block_dir_;
    for (const auto &column_block_snapshot : column_block_snapshots_) {
```

[↑ Back to docs](snapshot_info_impl_cpp_docs.md)

### `block_dir_`

```
    json_res["block_id"] = block_id_;
    json_res["block_dir"] = block_dir_;
    for (const auto &column_block_snapshot : column_block_snapshots_) {
```

[↑ Back to docs](snapshot_info_impl_cpp_docs.md)

### `block_id`

```
    nlohmann::json json_res;
    json_res["block_id"] = block_id_;
    json_res["block_dir"] = block_dir_;
```

[↑ Back to docs](snapshot_info_impl_cpp_docs.md)

### `block_id_`

```
    nlohmann::json json_res;
    json_res["block_id"] = block_id_;
    json_res["block_dir"] = block_dir_;
```

[↑ Back to docs](snapshot_info_impl_cpp_docs.md)

### `block_json`

```

std::shared_ptr<BlockColumnSnapshotInfo> BlockColumnSnapshotInfo::Deserialize(const nlohmann::json &column_block_json) {
    auto column_block_snapsh...
```

[↑ Back to docs](snapshot_info_impl_cpp_docs.md)

### `block_snapshot`

```
std::shared_ptr<BlockColumnSnapshotInfo> BlockColumnSnapshotInfo::Deserialize(const nlohmann::json &column_block_json) {
    auto column_block_snapsho...
```

[↑ Back to docs](snapshot_info_impl_cpp_docs.md)

### `block_snapshots_`

```
    json_res["block_dir"] = block_dir_;
    for (const auto &column_block_snapshot : column_block_snapshots_) {
        json_res["columns"].emplace_ba...
```

[↑ Back to docs](snapshot_info_impl_cpp_docs.md)

### `block_version`

```
import :utility;
import :block_version;
import :fst.fst;
```

[↑ Back to docs](snapshot_info_impl_cpp_docs.md)

### `blocks`

```
    for (const auto &block_snapshot : block_snapshots_) {
        json_res["blocks"].emplace_back(block_snapshot->Serialize());
    }
```

[↑ Back to docs](snapshot_info_impl_cpp_docs.md)

### `bool`

```
// Simple FST validation function
bool ValidateFstFile(const std::string &file_path) {
    try {
```

[↑ Back to docs](snapshot_info_impl_cpp_docs.md)

### `buffer`

```
            auto file_size = obj_addr.part_size_;
            auto buffer = std::make_unique<char[]>(file_size);
            auto [nread, read_status]...
```

[↑ Back to docs](snapshot_info_impl_cpp_docs.md)

### `but`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](snapshot_info_impl_cpp_docs.md)


## C

### `CONDITIONS`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](snapshot_info_impl_cpp_docs.md)

### `Calculate`

```

        // Calculate the start of FST data
        u8 *fst_data = data_ptr + (data_len - fst_len);
```

[↑ Back to docs](snapshot_info_impl_cpp_docs.md)

### `Check`

```

        // Check if we can read the root address from FST data
        size_t end = fst_len - 4;
```

[↑ Back to docs](snapshot_info_impl_cpp_docs.md)

### `ChunkIndexSnapshotInfo`

```

nlohmann::json ChunkIndexSnapshotInfo::Serialize() {
    nlohmann::json json_res;
```

[↑ Back to docs](snapshot_info_impl_cpp_docs.md)

### `Clean`

```
            if (!obj_addr.Valid()) {
                // Clean up temp directory on failure
                VirtualStore::RemoveDirectory(temp_snapshot...
```

[↑ Back to docs](snapshot_info_impl_cpp_docs.md)

### `ColumnDef`

```

        std::shared_ptr<ColumnDef> column_def = std::make_shared<ColumnDef>(column_id, data_type, column_name, constraints, comment, default_expr);
 ...
```

[↑ Back to docs](snapshot_info_impl_cpp_docs.md)

### `ConcatenatePath`

```
                    files.emplace_back(
                        VirtualStore::ConcatenatePath(*table_index_snapshot_pair.second->index_dir_,
         ...
```

[↑ Back to docs](snapshot_info_impl_cpp_docs.md)

### `Config`

```

    Config *config = InfinityContext::instance().config();
    PersistenceManager *persistence_manager = InfinityContext::instance().persistence_mana...
```

[↑ Back to docs](snapshot_info_impl_cpp_docs.md)

### `ConstantExpr`

```
        if (column_def_json.contains("default")) {
            default_expr = ConstantExpr::Deserialize(column_def_json["default"].dump());
        }
```

[↑ Back to docs](snapshot_info_impl_cpp_docs.md)

### `ConstraintType`

```

        std::set<ConstraintType> constraints;
        if (column_def_json.contains("constraints")) {
```

[↑ Back to docs](snapshot_info_impl_cpp_docs.md)

### `Continue`

```
                    LOG_WARN("FST validation failed during snapshot creation for file: " + dst_file_path);
                    // Continue with snapsh...
```

[↑ Back to docs](snapshot_info_impl_cpp_docs.md)

### `Copy`

```
// Copyright(C) 2024 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](snapshot_info_impl_cpp_docs.md)

### `Copyright`

```
// Copyright(C) 2024 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](snapshot_info_impl_cpp_docs.md)

### `Create`

```
    auto data_copy_start = std::chrono::high_resolution_clock::now();
    // Create temporary directory for atomic operation
    std::string temp_snap...
```

[↑ Back to docs](snapshot_info_impl_cpp_docs.md)

### `CreateSnapshotMetadataJSON`

```
    // Create metadata JSON
    nlohmann::json json_res = CreateSnapshotMetadataJSON();
    std::string json_string = json_res.dump();
```

[↑ Back to docs](snapshot_info_impl_cpp_docs.md)

### `can`

```

        // Check if we can read the root address from FST data
        size_t end = fst_len - 4;
```

[↑ Back to docs](snapshot_info_impl_cpp_docs.md)

### `catch`

```
        return true;
    } catch (const std::exception &e) {
        LOG_ERROR("FST validation: Exception during validation: " + std::string(e.what())...
```

[↑ Back to docs](snapshot_info_impl_cpp_docs.md)

### `cbegin`

```
                } else {
                    files.insert(files.end(), chunk_index_snapshot->full_text_files_.cbegin(), chunk_index_snapshot->full_tex...
```

[↑ Back to docs](snapshot_info_impl_cpp_docs.md)

### `cend`

```
                } else {
                    files.insert(files.end(), chunk_index_snapshot->full_text_files_.cbegin(), chunk_index_snapshot->full_tex...
```

[↑ Back to docs](snapshot_info_impl_cpp_docs.md)

### `char`

```
            auto file_size = obj_addr.part_size_;
            auto buffer = std::make_unique<char[]>(file_size);
            auto [nread, read_status]...
```

[↑ Back to docs](snapshot_info_impl_cpp_docs.md)

### `checks`

```

        // Basic sanity checks
        if (root_addr >= fst_len || len > fst_len) {
```

[↑ Back to docs](snapshot_info_impl_cpp_docs.md)

### `chrono`

```
    // Start timing for data copying
    auto data_copy_start = std::chrono::high_resolution_clock::now();
    // Create temporary directory for atomi...
```

[↑ Back to docs](snapshot_info_impl_cpp_docs.md)

### `chunk_id`

```
    nlohmann::json json_res;
    json_res["chunk_id"] = chunk_id_;
    json_res["base_name"] = base_name_;
```

[↑ Back to docs](snapshot_info_impl_cpp_docs.md)

### `chunk_id_`

```
    nlohmann::json json_res;
    json_res["chunk_id"] = chunk_id_;
    json_res["base_name"] = base_name_;
```

[↑ Back to docs](snapshot_info_impl_cpp_docs.md)

### `chunk_index_json`

```

std::shared_ptr<ChunkIndexSnapshotInfo> ChunkIndexSnapshotInfo::Deserialize(const nlohmann::json &chunk_index_json) {
    auto chunk_index_snapshot =...
```

[↑ Back to docs](snapshot_info_impl_cpp_docs.md)

### `chunk_index_snapshot`

```
std::shared_ptr<ChunkIndexSnapshotInfo> ChunkIndexSnapshotInfo::Deserialize(const nlohmann::json &chunk_index_json) {
    auto chunk_index_snapshot = ...
```

[↑ Back to docs](snapshot_info_impl_cpp_docs.md)

### `chunk_index_snapshots_`

```
    json_res["segment_id"] = segment_id_;
    for (const auto &chunk_index_snapshot : chunk_index_snapshots_) {
        json_res["chunk_indexes"].empl...
```

[↑ Back to docs](snapshot_info_impl_cpp_docs.md)

### `chunk_indexes`

```
    for (const auto &chunk_index_snapshot : chunk_index_snapshots_) {
        json_res["chunk_indexes"].emplace_back(chunk_index_snapshot->Serialize()...
```

[↑ Back to docs](snapshot_info_impl_cpp_docs.md)

### `column_block_json`

```

std::shared_ptr<BlockColumnSnapshotInfo> BlockColumnSnapshotInfo::Deserialize(const nlohmann::json &column_block_json) {
    auto column_block_snapsh...
```

[↑ Back to docs](snapshot_info_impl_cpp_docs.md)

### `column_block_snapshot`

```
std::shared_ptr<BlockColumnSnapshotInfo> BlockColumnSnapshotInfo::Deserialize(const nlohmann::json &column_block_json) {
    auto column_block_snapsho...
```

[↑ Back to docs](snapshot_info_impl_cpp_docs.md)

### `column_block_snapshots_`

```
    json_res["block_dir"] = block_dir_;
    for (const auto &column_block_snapshot : column_block_snapshots_) {
        json_res["columns"].emplace_ba...
```

[↑ Back to docs](snapshot_info_impl_cpp_docs.md)

### `column_comment`

```
        std::string comment;
        if (column_def_json.contains("column_comment")) {
            comment = column_def_json["column_comment"];
```

[↑ Back to docs](snapshot_info_impl_cpp_docs.md)

### `column_constraint`

```
        if (column_def_json.contains("constraints")) {
            for (const auto &column_constraint : column_def_json["constraints"]) {
            ...
```

[↑ Back to docs](snapshot_info_impl_cpp_docs.md)

### `column_def`

```

import column_def;
import data_type;
```

[↑ Back to docs](snapshot_info_impl_cpp_docs.md)

### `column_def_json`

```

    for (const auto &column_def_json : snapshot_meta_json["column_definition"]) {
        std::shared_ptr<DataType> data_type = DataType::Deserialize...
```

[↑ Back to docs](snapshot_info_impl_cpp_docs.md)

### `column_definition`

```

    for (const auto &column_def_json : snapshot_meta_json["column_definition"]) {
        std::shared_ptr<DataType> data_type = DataType::Deserialize...
```

[↑ Back to docs](snapshot_info_impl_cpp_docs.md)

### `column_id`

```
    nlohmann::json json_res;
    json_res["column_id"] = column_id_;
    json_res["filepath"] = filepath_;
```

[↑ Back to docs](snapshot_info_impl_cpp_docs.md)

### `column_id_`

```
    nlohmann::json json_res;
    json_res["column_id"] = column_id_;
    json_res["filepath"] = filepath_;
```

[↑ Back to docs](snapshot_info_impl_cpp_docs.md)

### `column_name`

```
        i64 column_id = column_def_json["column_id"];
        std::string column_name = column_def_json["column_name"];

```

[↑ Back to docs](snapshot_info_impl_cpp_docs.md)

### `column_type`

```
    for (const auto &column_def_json : snapshot_meta_json["column_definition"]) {
        std::shared_ptr<DataType> data_type = DataType::Deserialize(...
```

[↑ Back to docs](snapshot_info_impl_cpp_docs.md)

### `columns`

```
    for (const auto &column_block_snapshot : column_block_snapshots_) {
        json_res["columns"].emplace_back(column_block_snapshot->Serialize());
...
```

[↑ Back to docs](snapshot_info_impl_cpp_docs.md)

### `columns_`

```
        std::shared_ptr<ColumnDef> column_def = std::make_shared<ColumnDef>(column_id, data_type, column_name, constraints, comment, default_expr);
  ...
```

[↑ Back to docs](snapshot_info_impl_cpp_docs.md)

### `command_statement`

```
import parsed_expr;
import command_statement;
import constant_expr;
```

[↑ Back to docs](snapshot_info_impl_cpp_docs.md)

### `comment`

```
    table_snapshot->table_id_str_ = snapshot_meta_json["table_id_str"];
    table_snapshot->table_comment_ = snapshot_meta_json["table_comment"];

```

[↑ Back to docs](snapshot_info_impl_cpp_docs.md)

### `commit_ts`

```
    // table_snapshot->begin_ts_ = snapshot_meta_json["begin_ts"];
    // table_snapshot->commit_ts_ = snapshot_meta_json["commit_ts"];
    table_snap...
```

[↑ Back to docs](snapshot_info_impl_cpp_docs.md)

### `commit_ts_`

```
    // table_snapshot->begin_ts_ = snapshot_meta_json["begin_ts"];
    // table_snapshot->commit_ts_ = snapshot_meta_json["commit_ts"];
    table_snap...
```

[↑ Back to docs](snapshot_info_impl_cpp_docs.md)

### `compat`

```

import std.compat;
import third_party;
```

[↑ Back to docs](snapshot_info_impl_cpp_docs.md)

### `completed`

```

    LOG_INFO(fmt::format("Atomic snapshot creation completed: {}", json_res.dump()));
    return Status::OK();
```

[↑ Back to docs](snapshot_info_impl_cpp_docs.md)

### `compliance`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](snapshot_info_impl_cpp_docs.md)

### `composition`

```

            // Check if this is an index file (in idx_* subdirectory) and disable composition
            bool try_compose = true;
```

[↑ Back to docs](snapshot_info_impl_cpp_docs.md)

### `config`

```
import :infinity_context;
import :config;
import :persistence_manager;
```

[↑ Back to docs](snapshot_info_impl_cpp_docs.md)

### `const`

```
import command_statement;
import constant_expr;

```

[↑ Back to docs](snapshot_info_impl_cpp_docs.md)

### `constant_expr`

```
import command_statement;
import constant_expr;

```

[↑ Back to docs](snapshot_info_impl_cpp_docs.md)

### `constraint`

```

        std::set<ConstraintType> constraints;
        if (column_def_json.contains("constraints")) {
```

[↑ Back to docs](snapshot_info_impl_cpp_docs.md)

### `constraints`

```

        std::set<ConstraintType> constraints;
        if (column_def_json.contains("constraints")) {
```

[↑ Back to docs](snapshot_info_impl_cpp_docs.md)

### `constraints_`

```

        for (const auto &column_constraint : column_def->constraints_) {
            column_def_json["constraints"].emplace_back(column_constraint);
```

[↑ Back to docs](snapshot_info_impl_cpp_docs.md)

### `contains`

```
    column_block_snapshot->filepath_ = column_block_json["filepath"];
    if (column_block_json.contains("outlines")) {
        for (const auto &outli...
```

[↑ Back to docs](snapshot_info_impl_cpp_docs.md)

### `continue`

```
                LOG_WARN(fmt::format("Failed to copy file to temp: {}", copy_status.message()));
                continue;
            }
```

[↑ Back to docs](snapshot_info_impl_cpp_docs.md)

### `copy`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](snapshot_info_impl_cpp_docs.md)

### `copy_status`

```

            Status copy_status = VirtualStore::Copy(dst_file_path, src_file_path);
            if (!copy_status.ok()) {
```

[↑ Back to docs](snapshot_info_impl_cpp_docs.md)

### `copying`

```

    // Start timing for data copying
    auto data_copy_start = std::chrono::high_resolution_clock::now();
```

[↑ Back to docs](snapshot_info_impl_cpp_docs.md)

### `corruption`

```
            write_file_handle->Sync();
            // Validate FST files after copying to catch corruption early
            if (dst_file_path.find("....
```

[↑ Back to docs](snapshot_info_impl_cpp_docs.md)

### `count`

```
    json_res["deprecate_ts"] = deprecate_ts_;
    json_res["row_count"] = row_count_;
    json_res["actual_row_count"] = actual_row_count_;
```

[↑ Back to docs](snapshot_info_impl_cpp_docs.md)

### `create_temp_status`

```
    // Create temporary directory
    Status create_temp_status = VirtualStore::MakeDirectory(temp_snapshot_dir);
    if (!create_temp_status.ok()) {
```

[↑ Back to docs](snapshot_info_impl_cpp_docs.md)

### `create_ts`

```
    // table_snapshot->commit_ts_ = snapshot_meta_json["commit_ts"];
    table_snapshot->create_ts_ = snapshot_meta_json["create_ts"];

```

[↑ Back to docs](snapshot_info_impl_cpp_docs.md)

### `create_ts_`

```
    // table_snapshot->commit_ts_ = snapshot_meta_json["commit_ts"];
    table_snapshot->create_ts_ = snapshot_meta_json["create_ts"];

```

[↑ Back to docs](snapshot_info_impl_cpp_docs.md)

### `creation`

```
                if (!is_valid) {
                    LOG_WARN("FST validation failed during snapshot creation for file: " + dst_file_path);
          ...
```

[↑ Back to docs](snapshot_info_impl_cpp_docs.md)


## D

### `Data`

```
    } else {
        std::string data_dir = config->DataDir();
        for (const auto &file : original_files) {
```

[↑ Back to docs](snapshot_info_impl_cpp_docs.md)

### `DataDir`

```
    } else {
        std::string data_dir = config->DataDir();
        for (const auto &file : original_files) {
```

[↑ Back to docs](snapshot_info_impl_cpp_docs.md)

### `DataType`

```
    for (const auto &column_def_json : snapshot_meta_json["column_definition"]) {
        std::shared_ptr<DataType> data_type = DataType::Deserialize(...
```

[↑ Back to docs](snapshot_info_impl_cpp_docs.md)

### `DatabaseSnapshotInfo`

```

std::vector<std::string> DatabaseSnapshotInfo::GetFiles() const {
    std::vector<std::string> files;
```

[↑ Back to docs](snapshot_info_impl_cpp_docs.md)

### `DeferFn`

```
            PersistReadResult result = persistence_manager->GetObjCache(file);
            DeferFn defer_fn([&]() {
                auto res = persist...
```

[↑ Back to docs](snapshot_info_impl_cpp_docs.md)

### `Deserialize`

```

std::shared_ptr<BlockColumnSnapshotInfo> BlockColumnSnapshotInfo::Deserialize(const nlohmann::json &column_block_json) {
    auto column_block_snapsh...
```

[↑ Back to docs](snapshot_info_impl_cpp_docs.md)

### `data`

```
import column_def;
import data_type;
import parsed_expr;
```

[↑ Back to docs](snapshot_info_impl_cpp_docs.md)

### `data_copy_duration`

```
    auto data_copy_end = std::chrono::high_resolution_clock::now();
    auto data_copy_duration = std::chrono::duration_cast<std::chrono::milliseconds...
```

[↑ Back to docs](snapshot_info_impl_cpp_docs.md)

### `data_copy_end`

```
    // End timing for data copying
    auto data_copy_end = std::chrono::high_resolution_clock::now();
    auto data_copy_duration = std::chrono::dura...
```

[↑ Back to docs](snapshot_info_impl_cpp_docs.md)

### `data_copy_start`

```
    // Start timing for data copying
    auto data_copy_start = std::chrono::high_resolution_clock::now();
    // Create temporary directory for atomi...
```

[↑ Back to docs](snapshot_info_impl_cpp_docs.md)

### `data_dir`

```
    } else {
        std::string data_dir = config->DataDir();
        for (const auto &file : original_files) {
```

[↑ Back to docs](snapshot_info_impl_cpp_docs.md)

### `data_len`

```
        u8 *data_ptr = nullptr;
        size_t data_len = 0;
        int rc = VirtualStore::MmapFile(file_path, data_ptr, data_len);
```

[↑ Back to docs](snapshot_info_impl_cpp_docs.md)

### `data_ptr`

```
        // Try to memory map the file
        u8 *data_ptr = nullptr;
        size_t data_len = 0;
```

[↑ Back to docs](snapshot_info_impl_cpp_docs.md)

### `data_type`

```
import column_def;
import data_type;
import parsed_expr;
```

[↑ Back to docs](snapshot_info_impl_cpp_docs.md)

### `database`

```
    table_snapshot->version_ = snapshot_meta_json["version"];
    table_snapshot->db_name_ = snapshot_meta_json["database_name"];
    table_snapshot->...
```

[↑ Back to docs](snapshot_info_impl_cpp_docs.md)

### `database_name`

```
    table_snapshot->version_ = snapshot_meta_json["version"];
    table_snapshot->db_name_ = snapshot_meta_json["database_name"];
    table_snapshot->...
```

[↑ Back to docs](snapshot_info_impl_cpp_docs.md)

### `database_snapshot`

```
    // Create DatabaseSnapshotInfo object
    auto database_snapshot = std::make_shared<DatabaseSnapshotInfo>();

```

[↑ Back to docs](snapshot_info_impl_cpp_docs.md)

### `db_`

```
    table_snapshot->version_ = snapshot_meta_json["version"];
    table_snapshot->db_name_ = snapshot_meta_json["database_name"];
    table_snapshot->...
```

[↑ Back to docs](snapshot_info_impl_cpp_docs.md)

### `db_comment`

```
    json_res["db_id_str"] = db_id_str_;
    json_res["db_comment"] = db_comment_;
    json_res["db_next_table_id_str"] = db_next_table_id_str_;
```

[↑ Back to docs](snapshot_info_impl_cpp_docs.md)

### `db_comment_`

```
    json_res["db_id_str"] = db_id_str_;
    json_res["db_comment"] = db_comment_;
    json_res["db_next_table_id_str"] = db_next_table_id_str_;
```

[↑ Back to docs](snapshot_info_impl_cpp_docs.md)

### `db_end`

```
            // Replace the old database ID with the new one
            size_t db_end = modified_file.find('/', db_pos + 3);
            if (db_end ==...
```

[↑ Back to docs](snapshot_info_impl_cpp_docs.md)

### `db_id_str`

```
    table_snapshot->table_name_ = snapshot_meta_json["table_name"];
    table_snapshot->db_id_str_ = snapshot_meta_json["db_id_str"];
    table_snapsh...
```

[↑ Back to docs](snapshot_info_impl_cpp_docs.md)

### `db_id_str_`

```
    table_snapshot->table_name_ = snapshot_meta_json["table_name"];
    table_snapshot->db_id_str_ = snapshot_meta_json["db_id_str"];
    table_snapsh...
```

[↑ Back to docs](snapshot_info_impl_cpp_docs.md)

### `db_name`

```
    table_snapshot->version_ = snapshot_meta_json["version"];
    table_snapshot->db_name_ = snapshot_meta_json["database_name"];
    table_snapshot->...
```

[↑ Back to docs](snapshot_info_impl_cpp_docs.md)

### `db_name_`

```
    table_snapshot->version_ = snapshot_meta_json["version"];
    table_snapshot->db_name_ = snapshot_meta_json["database_name"];
    table_snapshot->...
```

[↑ Back to docs](snapshot_info_impl_cpp_docs.md)

### `db_next_table_id_str`

```
    json_res["db_comment"] = db_comment_;
    json_res["db_next_table_id_str"] = db_next_table_id_str_;

```

[↑ Back to docs](snapshot_info_impl_cpp_docs.md)

### `db_next_table_id_str_`

```
    json_res["db_comment"] = db_comment_;
    json_res["db_next_table_id_str"] = db_next_table_id_str_;

```

[↑ Back to docs](snapshot_info_impl_cpp_docs.md)

### `db_pos`

```
        // Look for pattern: /db_*/tbl_* where * can be any number of digits
        size_t db_pos = modified_file.find("db_");
        if (db_pos != ...
```

[↑ Back to docs](snapshot_info_impl_cpp_docs.md)

### `default`

```

        std::shared_ptr<ParsedExpr> default_expr = nullptr;
        if (column_def_json.contains("default")) {
```

[↑ Back to docs](snapshot_info_impl_cpp_docs.md)

### `default_expr`

```

        std::shared_ptr<ParsedExpr> default_expr = nullptr;
        if (column_def_json.contains("default")) {
```

[↑ Back to docs](snapshot_info_impl_cpp_docs.md)

### `default_expr_`

```
        if (column_def->has_default_value()) {
            auto default_expr = dynamic_pointer_cast<ConstantExpr>(column_def->default_expr_);
        ...
```

[↑ Back to docs](snapshot_info_impl_cpp_docs.md)

### `defer_fn`

```
            PersistReadResult result = persistence_manager->GetObjCache(file);
            DeferFn defer_fn([&]() {
                auto res = persist...
```

[↑ Back to docs](snapshot_info_impl_cpp_docs.md)

### `defer_op`

```
import :persist_result_handler;
import :defer_op;
import :utility;
```

[↑ Back to docs](snapshot_info_impl_cpp_docs.md)

### `deleted`

```
            }
            // there exists empty files getting deleted, so we need to ignore them
            Status copy_status = VirtualStore::Copy(d...
```

[↑ Back to docs](snapshot_info_impl_cpp_docs.md)

### `deprecate_ts`

```
    json_res["first_delete_ts"] = first_delete_ts_;
    json_res["deprecate_ts"] = deprecate_ts_;
    json_res["row_count"] = row_count_;
```

[↑ Back to docs](snapshot_info_impl_cpp_docs.md)

### `deprecate_ts_`

```
    json_res["first_delete_ts"] = first_delete_ts_;
    json_res["deprecate_ts"] = deprecate_ts_;
    json_res["row_count"] = row_count_;
```

[↑ Back to docs](snapshot_info_impl_cpp_docs.md)

### `deserialization`

```

    // Start timing for JSON deserialization
    auto json_deserialize_start = std::chrono::high_resolution_clock::now();
```

[↑ Back to docs](snapshot_info_impl_cpp_docs.md)

### `destination`

```

            // Add the destination file path to the output vector
            restored_file_paths.push_back(modified_file);
```

[↑ Back to docs](snapshot_info_impl_cpp_docs.md)

### `detected`

```
                try_compose = false;
                LOG_DEBUG(fmt::format("Index file detected, disabling composition: {}", dst_file_path));
        ...
```

[↑ Back to docs](snapshot_info_impl_cpp_docs.md)

### `dic`

```

        // For dictionary files, the FST is embedded at the end
        // Read the FST root address from the end of the file
```

[↑ Back to docs](snapshot_info_impl_cpp_docs.md)

### `dictionary`

```

        // For dictionary files, the FST is embedded at the end
        // Read the FST root address from the end of the file
```

[↑ Back to docs](snapshot_info_impl_cpp_docs.md)

### `digits`

```
        // Find and replace the tbl_* pattern in the file path
        // Look for pattern: /db_*/tbl_* where * can be any number of digits
        si...
```

[↑ Back to docs](snapshot_info_impl_cpp_docs.md)

### `direct`

```
    auto data_copy_start = std::chrono::high_resolution_clock::now();
    // Create temporary directory for atomic operation
    std::string temp_snap...
```

[↑ Back to docs](snapshot_info_impl_cpp_docs.md)

### `directory`

```
    auto data_copy_start = std::chrono::high_resolution_clock::now();
    // Create temporary directory for atomic operation
    std::string temp_snap...
```

[↑ Back to docs](snapshot_info_impl_cpp_docs.md)

### `disable`

```

            // Check if this is an index file (in idx_* subdirectory) and disable composition
            bool try_compose = true;
```

[↑ Back to docs](snapshot_info_impl_cpp_docs.md)

### `disabling`

```
                try_compose = false;
                LOG_DEBUG(fmt::format("Index file detected, disabling composition: {}", dst_file_path));
        ...
```

[↑ Back to docs](snapshot_info_impl_cpp_docs.md)

### `distributed`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](snapshot_info_impl_cpp_docs.md)

### `dst_dir`

```
            std::string dst_file_path = fmt::format("{}/{}", temp_snapshot_dir, file);
            std::string dst_dir = VirtualStore::GetParentPath(d...
```

[↑ Back to docs](snapshot_info_impl_cpp_docs.md)

### `dst_file_path`

```

            std::string dst_file_path = fmt::format("{}/{}", temp_snapshot_dir, file);
            std::string dst_dir = VirtualStore::GetParentPath(...
```

[↑ Back to docs](snapshot_info_impl_cpp_docs.md)

### `dump`

```
    table_index_snapshot->index_id_str_ = std::make_shared<std::string>(table_index_json["index_id_str"]);
    table_index_snapshot->index_base_ = Ind...
```

[↑ Back to docs](snapshot_info_impl_cpp_docs.md)

### `duration_cast`

```
    auto data_copy_end = std::chrono::high_resolution_clock::now();
    auto data_copy_duration = std::chrono::duration_cast<std::chrono::milliseconds...
```

[↑ Back to docs](snapshot_info_impl_cpp_docs.md)

### `during`

```
    } catch (const std::exception &e) {
        LOG_ERROR("FST validation: Exception during validation: " + std::string(e.what()));
        return fal...
```

[↑ Back to docs](snapshot_info_impl_cpp_docs.md)

### `dynamic_pointer_cast`

```
        if (column_def->has_default_value()) {
            auto default_expr = dynamic_pointer_cast<ConstantExpr>(column_def->default_expr_);
        ...
```

[↑ Back to docs](snapshot_info_impl_cpp_docs.md)


## E

### `End`

```

    // End timing for data copying
    auto data_copy_end = std::chrono::high_resolution_clock::now();
```

[↑ Back to docs](snapshot_info_impl_cpp_docs.md)

### `Ensure`

```

    // Ensure save directory exists
    if (!VirtualStore::Exists(save_dir)) {
```

[↑ Back to docs](snapshot_info_impl_cpp_docs.md)

### `Exception`

```
    } catch (const std::exception &e) {
        LOG_ERROR("FST validation: Exception during validation: " + std::string(e.what()));
        return fal...
```

[↑ Back to docs](snapshot_info_impl_cpp_docs.md)

### `Exists`

```

            if (!VirtualStore::Exists(dst_dir)) {
                Status mkdir_status = VirtualStore::MakeDirectory(dst_dir);
```

[↑ Back to docs](snapshot_info_impl_cpp_docs.md)

### `Extract`

```

                // Extract the old table ID from the path
                std::string old_tbl_id_in_path = modified_file.substr(tbl_pos + 5, tbl_end ...
```

[↑ Back to docs](snapshot_info_impl_cpp_docs.md)

### `early`

```
            write_file_handle->Sync();
            // Validate FST files after copying to catch corruption early
            if (dst_file_path.find("....
```

[↑ Back to docs](snapshot_info_impl_cpp_docs.md)

### `either`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](snapshot_info_impl_cpp_docs.md)

### `else`

```
            fst_len = 36;
        } else {
            fst_len = fst_root_addr + 21;
```

[↑ Back to docs](snapshot_info_impl_cpp_docs.md)

### `embedded`

```

        // For dictionary files, the FST is embedded at the end
        // Read the FST root address from the end of the file
```

[↑ Back to docs](snapshot_info_impl_cpp_docs.md)

### `emplace`

```
    for (const auto &outline_snapshot : outline_snapshots_) {
        json_res["outlines"].emplace_back(outline_snapshot->filepath_);
    }
```

[↑ Back to docs](snapshot_info_impl_cpp_docs.md)

### `emplace_back`

```
    for (const auto &outline_snapshot : outline_snapshots_) {
        json_res["outlines"].emplace_back(outline_snapshot->filepath_);
    }
```

[↑ Back to docs](snapshot_info_impl_cpp_docs.md)

### `empty`

```
            for (const auto &chunk_index_snapshot : segment_index_snapshot->chunk_index_snapshots_) {
                if (chunk_index_snapshot->full_t...
```

[↑ Back to docs](snapshot_info_impl_cpp_docs.md)

### `end`

```

        // For dictionary files, the FST is embedded at the end
        // Read the FST root address from the end of the file
```

[↑ Back to docs](snapshot_info_impl_cpp_docs.md)

### `error_msg`

```
                VirtualStore::RemoveDirectory(temp_snapshot_dir);
                std::string error_msg = fmt::format("Failed to find object for local...
```

[↑ Back to docs](snapshot_info_impl_cpp_docs.md)

### `except`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](snapshot_info_impl_cpp_docs.md)

### `exception`

```
import :local_file_handle;
import :infinity_exception;
import :infinity_context;
```

[↑ Back to docs](snapshot_info_impl_cpp_docs.md)

### `exists`

```

    // Ensure save directory exists
    if (!VirtualStore::Exists(save_dir)) {
```

[↑ Back to docs](snapshot_info_impl_cpp_docs.md)

### `expected`

```
        u64 version = ReadU64LE(fst_data);
        LOG_DEBUG("FST validation: Version=" + std::to_string(version) + ", expected=3");

```

[↑ Back to docs](snapshot_info_impl_cpp_docs.md)

### `express`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](snapshot_info_impl_cpp_docs.md)


## F

### `FST`

```

// Simple FST validation function
bool ValidateFstFile(const std::string &file_path) {
```

[↑ Back to docs](snapshot_info_impl_cpp_docs.md)

### `Failed`

```
        if (rc < 0 || data_ptr == nullptr || data_len < 36) {
            LOG_WARN("FST validation: Failed to mmap file or file too small. rc=" + std:...
```

[↑ Back to docs](snapshot_info_impl_cpp_docs.md)

### `Fallback`

```
        } else {
            // Fallback to direct file copying when no persistence manager
            // Create destination directory
```

[↑ Back to docs](snapshot_info_impl_cpp_docs.md)

### `File`

```
// Simple FST validation function
bool ValidateFstFile(const std::string &file_path) {
    try {
```

[↑ Back to docs](snapshot_info_impl_cpp_docs.md)

### `FileAccessMode`

```

            auto [reader_handle, reader_open_status] = VirtualStore::Open(read_path, FileAccessMode::kRead);
            if (!reader_open_status.ok()...
```

[↑ Back to docs](snapshot_info_impl_cpp_docs.md)

### `FileCorrupted`

```
    if ((size_t)file_size != n_bytes) {
        Status status = Status::FileCorrupted(meta_path);
        RecoverableError(status);
```

[↑ Back to docs](snapshot_info_impl_cpp_docs.md)

### `FileName`

```

            files.emplace_back(VirtualStore::ConcatenatePath(block_snapshot->block_dir_, *BlockVersion::FileName()));
        }
```

[↑ Back to docs](snapshot_info_impl_cpp_docs.md)

### `FileNotFound`

```
                std::string error_msg = fmt::format("Failed to find object for local path {}", file);
                return Status::FileNotFound(erro...
```

[↑ Back to docs](snapshot_info_impl_cpp_docs.md)

### `FileSize`

```

    i64 file_size = meta_file_handle->FileSize();
    std::string json_str(file_size, 0);
```

[↑ Back to docs](snapshot_info_impl_cpp_docs.md)

### `Find`

```

        // Find and replace the tbl_* pattern in the file path
        // Look for pattern: /db_*/tbl_* where * can be any number of digits
```

[↑ Back to docs](snapshot_info_impl_cpp_docs.md)

### `For`

```

        // For dictionary files, the FST is embedded at the end
        // Read the FST root address from the end of the file
```

[↑ Back to docs](snapshot_info_impl_cpp_docs.md)

### `FromUint64`

```
    chunk_index_snapshot->base_name_ = chunk_index_json["base_name"];
    chunk_index_snapshot->base_row_id_ = RowID::FromUint64(std::stoull(chunk_ind...
```

[↑ Back to docs](snapshot_info_impl_cpp_docs.md)

### `failed`

```
                if (!is_valid) {
                    LOG_WARN("FST validation failed during snapshot creation for file: " + dst_file_path);
          ...
```

[↑ Back to docs](snapshot_info_impl_cpp_docs.md)

### `failure`

```
            if (!obj_addr.Valid()) {
                // Clean up temp directory on failure
                VirtualStore::RemoveDirectory(temp_snapshot...
```

[↑ Back to docs](snapshot_info_impl_cpp_docs.md)

### `false`

```
                     ", data_ptr=" + (data_ptr ? "valid" : "null") + ", data_len=" + std::to_string(data_len));
            return false;
        }
```

[↑ Back to docs](snapshot_info_impl_cpp_docs.md)

### `fields`

```

    // Deserialize basic fields
    database_snapshot->version_ = snapshot_meta_json["version"];
```

[↑ Back to docs](snapshot_info_impl_cpp_docs.md)

### `file`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](snapshot_info_impl_cpp_docs.md)

### `file_path`

```
// Simple FST validation function
bool ValidateFstFile(const std::string &file_path) {
    try {
```

[↑ Back to docs](snapshot_info_impl_cpp_docs.md)

### `file_restore_duration`

```
    auto file_restore_end = std::chrono::high_resolution_clock::now();
    auto file_restore_duration = std::chrono::duration_cast<std::chrono::millis...
```

[↑ Back to docs](snapshot_info_impl_cpp_docs.md)

### `file_restore_end`

```
    // End timing for file restoration
    auto file_restore_end = std::chrono::high_resolution_clock::now();
    auto file_restore_duration = std::ch...
```

[↑ Back to docs](snapshot_info_impl_cpp_docs.md)

### `file_restore_start`

```
    // Start timing for file restoration
    auto file_restore_start = std::chrono::high_resolution_clock::now();

```

[↑ Back to docs](snapshot_info_impl_cpp_docs.md)

### `file_size`

```

            auto file_size = obj_addr.part_size_;
            auto buffer = std::make_unique<char[]>(file_size);
```

[↑ Back to docs](snapshot_info_impl_cpp_docs.md)

### `filepath`

```
    json_res["column_id"] = column_id_;
    json_res["filepath"] = filepath_;
    for (const auto &outline_snapshot : outline_snapshots_) {
```

[↑ Back to docs](snapshot_info_impl_cpp_docs.md)

### `filepath_`

```
    json_res["column_id"] = column_id_;
    json_res["filepath"] = filepath_;
    for (const auto &outline_snapshot : outline_snapshots_) {
```

[↑ Back to docs](snapshot_info_impl_cpp_docs.md)

### `files`

```

        // For dictionary files, the FST is embedded at the end
        // Read the FST root address from the end of the file
```

[↑ Back to docs](snapshot_info_impl_cpp_docs.md)

### `files_to_restore`

```
                                          const std::string &snapshot_name,
                                          const std::vector<std::string> &...
```

[↑ Back to docs](snapshot_info_impl_cpp_docs.md)

### `final`

```

    // Atomically move temporary directory to final location
    std::string final_snapshot_dir = fmt::format("{}/{}", save_dir, snapshot_name_);
```

[↑ Back to docs](snapshot_info_impl_cpp_docs.md)

### `final_snapshot_dir`

```
    // Atomically move temporary directory to final location
    std::string final_snapshot_dir = fmt::format("{}/{}", save_dir, snapshot_name_);

```

[↑ Back to docs](snapshot_info_impl_cpp_docs.md)

### `find`

```
                VirtualStore::RemoveDirectory(temp_snapshot_dir);
                std::string error_msg = fmt::format("Failed to find object for local...
```

[↑ Back to docs](snapshot_info_impl_cpp_docs.md)

### `first`

```
    json_res["segment_dir"] = segment_dir_;
    json_res["first_delete_ts"] = first_delete_ts_;
    json_res["deprecate_ts"] = deprecate_ts_;
```

[↑ Back to docs](snapshot_info_impl_cpp_docs.md)

### `first_delete_ts`

```
    json_res["segment_dir"] = segment_dir_;
    json_res["first_delete_ts"] = first_delete_ts_;
    json_res["deprecate_ts"] = deprecate_ts_;
```

[↑ Back to docs](snapshot_info_impl_cpp_docs.md)

### `first_delete_ts_`

```
    json_res["segment_dir"] = segment_dir_;
    json_res["first_delete_ts"] = first_delete_ts_;
    json_res["deprecate_ts"] = deprecate_ts_;
```

[↑ Back to docs](snapshot_info_impl_cpp_docs.md)

### `fmt`

```

    LOG_INFO(fmt::format("Serialize snapshot at {} with txn_id {}", snapshot_name_, txn_id));

```

[↑ Back to docs](snapshot_info_impl_cpp_docs.md)

### `for`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](snapshot_info_impl_cpp_docs.md)

### `format`

```

    LOG_INFO(fmt::format("Serialize snapshot at {} with txn_id {}", snapshot_name_, txn_id));

```

[↑ Back to docs](snapshot_info_impl_cpp_docs.md)

### `from`

```
        // For dictionary files, the FST is embedded at the end
        // Read the FST root address from the end of the file
        size_t fst_root_...
```

[↑ Back to docs](snapshot_info_impl_cpp_docs.md)

### `fst`

```
import :block_version;
import :fst.fst;

```

[↑ Back to docs](snapshot_info_impl_cpp_docs.md)

### `fst_data`

```
        // Calculate the start of FST data
        u8 *fst_data = data_ptr + (data_len - fst_len);

```

[↑ Back to docs](snapshot_info_impl_cpp_docs.md)

### `fst_len`

```
        size_t fst_root_addr = ReadU64LE(data_ptr + data_len - 4 - 8);
        size_t fst_len;
        if (fst_root_addr == 0UL) {
```

[↑ Back to docs](snapshot_info_impl_cpp_docs.md)

### `fst_root_addr`

```
        // Read the FST root address from the end of the file
        size_t fst_root_addr = ReadU64LE(data_ptr + data_len - 4 - 8);
        size_t fs...
```

[↑ Back to docs](snapshot_info_impl_cpp_docs.md)

### `full_text_files`

```
    json_res["index_filename"] = index_filename_;
    for (const auto &file : full_text_files_) {
        json_res["full_text_files"].emplace_back(fil...
```

[↑ Back to docs](snapshot_info_impl_cpp_docs.md)

### `full_text_files_`

```
    json_res["index_filename"] = index_filename_;
    for (const auto &file : full_text_files_) {
        json_res["full_text_files"].emplace_back(fil...
```

[↑ Back to docs](snapshot_info_impl_cpp_docs.md)

### `function`

```

// Simple FST validation function
bool ValidateFstFile(const std::string &file_path) {
```

[↑ Back to docs](snapshot_info_impl_cpp_docs.md)


## G

### `Get`

```

    // Get files
    std::vector<std::string> original_files = GetFiles();
```

[↑ Back to docs](snapshot_info_impl_cpp_docs.md)

### `GetFiles`

```
    // Get files
    std::vector<std::string> original_files = GetFiles();

```

[↑ Back to docs](snapshot_info_impl_cpp_docs.md)

### `GetIndexFiles`

```

std::vector<std::string> TableSnapshotInfo::GetIndexFiles() const {
    std::vector<std::string> files;
```

[↑ Back to docs](snapshot_info_impl_cpp_docs.md)

### `GetObjCache`

```
        for (const auto &file : original_files) {
            PersistReadResult result = persistence_manager->GetObjCache(file);
            DeferFn d...
```

[↑ Back to docs](snapshot_info_impl_cpp_docs.md)

### `GetObjPath`

```
            }
            std::string read_path = persistence_manager->GetObjPath(obj_addr.obj_key_);
            LOG_INFO(fmt::format("READ: {} from ...
```

[↑ Back to docs](snapshot_info_impl_cpp_docs.md)

### `GetParentPath`

```
            std::string dst_file_path = fmt::format("{}/{}", temp_snapshot_dir, file);
            std::string dst_dir = VirtualStore::GetParentPath(d...
```

[↑ Back to docs](snapshot_info_impl_cpp_docs.md)

### `Got`

```
        if (version != 3) { // FST VERSION should be 3
            LOG_WARN("FST validation: Version mismatch. Got=" + std::to_string(version) + ", ex...
```

[↑ Back to docs](snapshot_info_impl_cpp_docs.md)

### `get`

```
    chunk_index_snapshot->base_name_ = chunk_index_json["base_name"];
    chunk_index_snapshot->base_row_id_ = RowID::FromUint64(std::stoull(chunk_ind...
```

[↑ Back to docs](snapshot_info_impl_cpp_docs.md)

### `getting`

```
            }
            // there exists empty files getting deleted, so we need to ignore them
            Status copy_status = VirtualStore::Copy(d...
```

[↑ Back to docs](snapshot_info_impl_cpp_docs.md)

### `governing`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](snapshot_info_impl_cpp_docs.md)


## H

### `HandleReadResult`

```

            const ObjAddr &obj_addr = pm_handler.HandleReadResult(result);
            if (!obj_addr.Valid()) {
```

[↑ Back to docs](snapshot_info_impl_cpp_docs.md)

### `HandleWriteResult`

```
                auto res = persistence_manager->PutObjCache(file);
                pm_handler.HandleWriteResult(res);
            });
```

[↑ Back to docs](snapshot_info_impl_cpp_docs.md)

### `handler`

```
import :persistence_manager;
import :persist_result_handler;
import :defer_op;
```

[↑ Back to docs](snapshot_info_impl_cpp_docs.md)

### `has_default_value`

```

        if (column_def->has_default_value()) {
            auto default_expr = dynamic_pointer_cast<ConstantExpr>(column_def->default_expr_);
```

[↑ Back to docs](snapshot_info_impl_cpp_docs.md)

### `high_resolution_clock`

```
    // Start timing for data copying
    auto data_copy_start = std::chrono::high_resolution_clock::now();
    // Create temporary directory for atomi...
```

[↑ Back to docs](snapshot_info_impl_cpp_docs.md)

### `https`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](snapshot_info_impl_cpp_docs.md)


## I

### `Inc`

```
// Copyright(C) 2024 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](snapshot_info_impl_cpp_docs.md)

### `Index`

```

nlohmann::json ChunkIndexSnapshotInfo::Serialize() {
    nlohmann::json json_res;
```

[↑ Back to docs](snapshot_info_impl_cpp_docs.md)

### `IndexBase`

```
    table_index_snapshot->index_id_str_ = std::make_shared<std::string>(table_index_json["index_id_str"]);
    table_index_snapshot->index_base_ = Ind...
```

[↑ Back to docs](snapshot_info_impl_cpp_docs.md)

### `InfiniFlow`

```
// Copyright(C) 2024 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](snapshot_info_impl_cpp_docs.md)

### `InfinityContext`

```

    Config *config = InfinityContext::instance().config();
    PersistenceManager *persistence_manager = InfinityContext::instance().persistence_mana...
```

[↑ Back to docs](snapshot_info_impl_cpp_docs.md)

### `Invalid`

```
        if (root_addr >= fst_len || len > fst_len) {
            LOG_WARN("FST validation: Invalid addresses. root_addr=" + std::to_string(root_addr) ...
```

[↑ Back to docs](snapshot_info_impl_cpp_docs.md)

### `i64`

```

    i64 file_size = meta_file_handle->FileSize();
    std::string json_str(file_size, 0);
```

[↑ Back to docs](snapshot_info_impl_cpp_docs.md)

### `idx_`

```

            // Check if this is an index file (in idx_* subdirectory) and disable composition
            bool try_compose = true;
```

[↑ Back to docs](snapshot_info_impl_cpp_docs.md)

### `ignore`

```
                                          std::vector<std::string> &restored_file_paths,
                                          bool ignore_table_i...
```

[↑ Back to docs](snapshot_info_impl_cpp_docs.md)

### `ignore_table_id`

```
                                          std::vector<std::string> &restored_file_paths,
                                          bool ignore_table_i...
```

[↑ Back to docs](snapshot_info_impl_cpp_docs.md)

### `impl`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](snapshot_info_impl_cpp_docs.md)

### `implied`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](snapshot_info_impl_cpp_docs.md)

### `import`

```

import :snapshot_info;
import :status;
```

[↑ Back to docs](snapshot_info_impl_cpp_docs.md)

### `index`

```
    json_res["row_cnt"] = row_cnt_;
    json_res["index_size"] = index_size_;
    json_res["index_filename"] = index_filename_;
```

[↑ Back to docs](snapshot_info_impl_cpp_docs.md)

### `index_base`

```
    json_res["index_id_str"] = *index_id_str_;
    json_res["index_base"] = index_base_->Serialize();
    for (const auto &segment_index_snapshot : se...
```

[↑ Back to docs](snapshot_info_impl_cpp_docs.md)

### `index_base_`

```
    json_res["index_id_str"] = *index_id_str_;
    json_res["index_base"] = index_base_->Serialize();
    for (const auto &segment_index_snapshot : se...
```

[↑ Back to docs](snapshot_info_impl_cpp_docs.md)

### `index_dir`

```
    nlohmann::json json_res;
    json_res["index_dir"] = *index_dir_;
    json_res["index_id_str"] = *index_id_str_;
```

[↑ Back to docs](snapshot_info_impl_cpp_docs.md)

### `index_dir_`

```
    nlohmann::json json_res;
    json_res["index_dir"] = *index_dir_;
    json_res["index_id_str"] = *index_id_str_;
```

[↑ Back to docs](snapshot_info_impl_cpp_docs.md)

### `index_filename`

```
    json_res["index_size"] = index_size_;
    json_res["index_filename"] = index_filename_;
    for (const auto &file : full_text_files_) {
```

[↑ Back to docs](snapshot_info_impl_cpp_docs.md)

### `index_filename_`

```
    json_res["index_size"] = index_size_;
    json_res["index_filename"] = index_filename_;
    for (const auto &file : full_text_files_) {
```

[↑ Back to docs](snapshot_info_impl_cpp_docs.md)

### `index_id_str`

```
    json_res["index_dir"] = *index_dir_;
    json_res["index_id_str"] = *index_id_str_;
    json_res["index_base"] = index_base_->Serialize();
```

[↑ Back to docs](snapshot_info_impl_cpp_docs.md)

### `index_id_str_`

```
    json_res["index_dir"] = *index_dir_;
    json_res["index_id_str"] = *index_id_str_;
    json_res["index_base"] = index_base_->Serialize();
```

[↑ Back to docs](snapshot_info_impl_cpp_docs.md)

### `index_name_`

```
            std::shared_ptr<TableIndexSnapshotInfo> table_index_snapshot = TableIndexSnapshotInfo::Deserialize(table_index_meta_json);
            tab...
```

[↑ Back to docs](snapshot_info_impl_cpp_docs.md)

### `index_size`

```
    json_res["row_cnt"] = row_cnt_;
    json_res["index_size"] = index_size_;
    json_res["index_filename"] = index_filename_;
```

[↑ Back to docs](snapshot_info_impl_cpp_docs.md)

### `index_size_`

```
    json_res["row_cnt"] = row_cnt_;
    json_res["index_size"] = index_size_;
    json_res["index_filename"] = index_filename_;
```

[↑ Back to docs](snapshot_info_impl_cpp_docs.md)

### `infinity`

```

module infinity_core:snapshot_info.impl;

```

[↑ Back to docs](snapshot_info_impl_cpp_docs.md)

### `infinity_context`

```
import :infinity_exception;
import :infinity_context;
import :config;
```

[↑ Back to docs](snapshot_info_impl_cpp_docs.md)

### `infinity_core`

```

module infinity_core:snapshot_info.impl;

```

[↑ Back to docs](snapshot_info_impl_cpp_docs.md)

### `infinity_exception`

```
import :local_file_handle;
import :infinity_exception;
import :infinity_context;
```

[↑ Back to docs](snapshot_info_impl_cpp_docs.md)

### `insert`

```
                } else {
                    files.insert(files.end(), chunk_index_snapshot->full_text_files_.cbegin(), chunk_index_snapshot->full_tex...
```

[↑ Back to docs](snapshot_info_impl_cpp_docs.md)

### `instance`

```

    Config *config = InfinityContext::instance().config();
    PersistenceManager *persistence_manager = InfinityContext::instance().persistence_mana...
```

[↑ Back to docs](snapshot_info_impl_cpp_docs.md)

### `int`

```
        size_t data_len = 0;
        int rc = VirtualStore::MmapFile(file_path, data_ptr, data_len);
        LOG_DEBUG("FST validation: MmapFile resul...
```

[↑ Back to docs](snapshot_info_impl_cpp_docs.md)

### `is_valid`

```
            if (dst_file_path.find(".dic") != std::string::npos) {
                bool is_valid = ValidateFstFile(dst_file_path);
                if ...
```

[↑ Back to docs](snapshot_info_impl_cpp_docs.md)


## J

### `JSON`

```

    // Start timing for JSON serialization
    auto json_start = std::chrono::high_resolution_clock::now();
```

[↑ Back to docs](snapshot_info_impl_cpp_docs.md)

### `json`

```

nlohmann::json BlockColumnSnapshotInfo::Serialize() {
    nlohmann::json json_res;
```

[↑ Back to docs](snapshot_info_impl_cpp_docs.md)

### `json_deserialize_duration`

```
    auto json_deserialize_end = std::chrono::high_resolution_clock::now();
    auto json_deserialize_duration = std::chrono::duration_cast<std::chrono...
```

[↑ Back to docs](snapshot_info_impl_cpp_docs.md)

### `json_deserialize_end`

```
    // End timing for JSON deserialization
    auto json_deserialize_end = std::chrono::high_resolution_clock::now();
    auto json_deserialize_durati...
```

[↑ Back to docs](snapshot_info_impl_cpp_docs.md)

### `json_deserialize_start`

```
    // Start timing for JSON deserialization
    auto json_deserialize_start = std::chrono::high_resolution_clock::now();

```

[↑ Back to docs](snapshot_info_impl_cpp_docs.md)

### `json_duration`

```
    auto json_end = std::chrono::high_resolution_clock::now();
    auto json_duration = std::chrono::duration_cast<std::chrono::milliseconds>(json_end...
```

[↑ Back to docs](snapshot_info_impl_cpp_docs.md)

### `json_end`

```
    // End timing for JSON serialization
    auto json_end = std::chrono::high_resolution_clock::now();
    auto json_duration = std::chrono::duration...
```

[↑ Back to docs](snapshot_info_impl_cpp_docs.md)

### `json_res`

```
nlohmann::json BlockColumnSnapshotInfo::Serialize() {
    nlohmann::json json_res;
    json_res["column_id"] = column_id_;
```

[↑ Back to docs](snapshot_info_impl_cpp_docs.md)

### `json_start`

```
    // Start timing for JSON serialization
    auto json_start = std::chrono::high_resolution_clock::now();

```

[↑ Back to docs](snapshot_info_impl_cpp_docs.md)

### `json_str`

```
    nlohmann::json json_res = CreateSnapshotMetadataJSON();
    std::string json_string = json_res.dump();

```

[↑ Back to docs](snapshot_info_impl_cpp_docs.md)

### `json_string`

```
    nlohmann::json json_res = CreateSnapshotMetadataJSON();
    std::string json_string = json_res.dump();

```

[↑ Back to docs](snapshot_info_impl_cpp_docs.md)


## K

### `KIND`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](snapshot_info_impl_cpp_docs.md)


## L

### `LICENSE`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](snapshot_info_impl_cpp_docs.md)

### `LOG_DEBUG`

```
    try {
        LOG_DEBUG("FST validation: Starting validation for " + file_path);

```

[↑ Back to docs](snapshot_info_impl_cpp_docs.md)

### `LOG_ERROR`

```
    } catch (const std::exception &e) {
        LOG_ERROR("FST validation: Exception during validation: " + std::string(e.what()));
        return fal...
```

[↑ Back to docs](snapshot_info_impl_cpp_docs.md)

### `LOG_INFO`

```

    LOG_INFO(fmt::format("Serialize snapshot at {} with txn_id {}", snapshot_name_, txn_id));

```

[↑ Back to docs](snapshot_info_impl_cpp_docs.md)

### `LOG_TRACE`

```

            LOG_TRACE(fmt::format("Restored file via persistence manager: {} -> {}", src_file_path, dst_file_path));
        } else {
```

[↑ Back to docs](snapshot_info_impl_cpp_docs.md)

### `LOG_WARN`

```
        if (rc < 0 || data_ptr == nullptr || data_len < 36) {
            LOG_WARN("FST validation: Failed to mmap file or file too small. rc=" + std:...
```

[↑ Back to docs](snapshot_info_impl_cpp_docs.md)

### `License`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](snapshot_info_impl_cpp_docs.md)

### `Licensed`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](snapshot_info_impl_cpp_docs.md)

### `Look`

```
        // Find and replace the tbl_* pattern in the file path
        // Look for pattern: /db_*/tbl_* where * can be any number of digits
        si...
```

[↑ Back to docs](snapshot_info_impl_cpp_docs.md)

### `language`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](snapshot_info_impl_cpp_docs.md)

### `law`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](snapshot_info_impl_cpp_docs.md)

### `len`

```
        u8 *data_ptr = nullptr;
        size_t data_len = 0;
        int rc = VirtualStore::MmapFile(file_path, data_ptr, data_len);
```

[↑ Back to docs](snapshot_info_impl_cpp_docs.md)

### `length`

```
            if (db_end == std::string::npos) {
                db_end = modified_file.length();
            }
```

[↑ Back to docs](snapshot_info_impl_cpp_docs.md)

### `licenses`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](snapshot_info_impl_cpp_docs.md)

### `limitations`

```
// See the License for the specific language governing permissions and
// limitations under the License.

```

[↑ Back to docs](snapshot_info_impl_cpp_docs.md)

### `local`

```
import :virtual_store;
import :local_file_handle;
import :infinity_exception;
```

[↑ Back to docs](snapshot_info_impl_cpp_docs.md)

### `local_file_handle`

```
import :virtual_store;
import :local_file_handle;
import :infinity_exception;
```

[↑ Back to docs](snapshot_info_impl_cpp_docs.md)

### `location`

```

    // Copy files to temporary location
    if (persistence_manager != nullptr) {
```

[↑ Back to docs](snapshot_info_impl_cpp_docs.md)

### `log`

```
import :status;
import :logger;
import :virtual_store;
```

[↑ Back to docs](snapshot_info_impl_cpp_docs.md)

### `logger`

```
import :status;
import :logger;
import :virtual_store;
```

[↑ Back to docs](snapshot_info_impl_cpp_docs.md)


## M

### `MakeDirectory`

```
    // Create temporary directory
    Status create_temp_status = VirtualStore::MakeDirectory(temp_snapshot_dir);
    if (!create_temp_status.ok()) {
```

[↑ Back to docs](snapshot_info_impl_cpp_docs.md)

### `MmapFile`

```
        size_t data_len = 0;
        int rc = VirtualStore::MmapFile(file_path, data_ptr, data_len);
        LOG_DEBUG("FST validation: MmapFile resul...
```

[↑ Back to docs](snapshot_info_impl_cpp_docs.md)

### `MunmapFile`

```
            LOG_WARN("FST validation: Version mismatch. Got=" + std::to_string(version) + ", expected=3");
            VirtualStore::MunmapFile(file_p...
```

[↑ Back to docs](snapshot_info_impl_cpp_docs.md)

### `make_shared`

```
std::shared_ptr<BlockColumnSnapshotInfo> BlockColumnSnapshotInfo::Deserialize(const nlohmann::json &column_block_json) {
    auto column_block_snapsho...
```

[↑ Back to docs](snapshot_info_impl_cpp_docs.md)

### `make_unique`

```
            auto file_size = obj_addr.part_size_;
            auto buffer = std::make_unique<char[]>(file_size);
            auto [nread, read_status]...
```

[↑ Back to docs](snapshot_info_impl_cpp_docs.md)

### `manager`

```
import :config;
import :persistence_manager;
import :persist_result_handler;
```

[↑ Back to docs](snapshot_info_impl_cpp_docs.md)

### `map`

```

        // Try to memory map the file
        u8 *data_ptr = nullptr;
```

[↑ Back to docs](snapshot_info_impl_cpp_docs.md)

### `max_commit_ts`

```

    table_snapshot->max_commit_ts_ = snapshot_meta_json["max_commit_ts"];
    table_snapshot->next_column_id_ = snapshot_meta_json["next_column_id"];
```

[↑ Back to docs](snapshot_info_impl_cpp_docs.md)

### `max_commit_ts_`

```

    table_snapshot->max_commit_ts_ = snapshot_meta_json["max_commit_ts"];
    table_snapshot->next_column_id_ = snapshot_meta_json["next_column_id"];
```

[↑ Back to docs](snapshot_info_impl_cpp_docs.md)

### `may`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](snapshot_info_impl_cpp_docs.md)

### `memory`

```

        // Try to memory map the file
        u8 *data_ptr = nullptr;
```

[↑ Back to docs](snapshot_info_impl_cpp_docs.md)

### `message`

```
            if (!copy_status.ok()) {
                LOG_WARN(fmt::format("Failed to copy file to temp: {}", copy_status.message()));
                ...
```

[↑ Back to docs](snapshot_info_impl_cpp_docs.md)

### `meta_file_handle`

```
    }
    auto [meta_file_handle, status] = VirtualStore::Open(meta_path, FileAccessMode::kRead);
    if (!status.ok()) {
```

[↑ Back to docs](snapshot_info_impl_cpp_docs.md)

### `meta_path`

```
    // Write metadata to temporary location
    std::string temp_meta_path = fmt::format("{}/{}.json", temp_snapshot_dir, snapshot_name_);
    auto [s...
```

[↑ Back to docs](snapshot_info_impl_cpp_docs.md)

### `metadata`

```

    // Create metadata JSON
    nlohmann::json json_res = CreateSnapshotMetadataJSON();
```

[↑ Back to docs](snapshot_info_impl_cpp_docs.md)

### `milliseconds`

```
    auto data_copy_end = std::chrono::high_resolution_clock::now();
    auto data_copy_duration = std::chrono::duration_cast<std::chrono::milliseconds...
```

[↑ Back to docs](snapshot_info_impl_cpp_docs.md)

### `mismatch`

```
        if (version != 3) { // FST VERSION should be 3
            LOG_WARN("FST validation: Version mismatch. Got=" + std::to_string(version) + ", ex...
```

[↑ Back to docs](snapshot_info_impl_cpp_docs.md)

### `mkdir_status`

```
            if (!VirtualStore::Exists(dst_dir)) {
                Status mkdir_status = VirtualStore::MakeDirectory(dst_dir);
                if (!mkd...
```

[↑ Back to docs](snapshot_info_impl_cpp_docs.md)

### `mmap`

```
        if (rc < 0 || data_ptr == nullptr || data_len < 36) {
            LOG_WARN("FST validation: Failed to mmap file or file too small. rc=" + std:...
```

[↑ Back to docs](snapshot_info_impl_cpp_docs.md)

### `modified_file`

```
        // Replace the old table_id_str with the new one in the file path
        std::string modified_file = file;

```

[↑ Back to docs](snapshot_info_impl_cpp_docs.md)

### `module`

```

module infinity_core:snapshot_info.impl;

```

[↑ Back to docs](snapshot_info_impl_cpp_docs.md)

### `move`

```
                // Clean up temp directory on failure
                VirtualStore::RemoveDirectory(temp_snapshot_dir);
                std::string er...
```

[↑ Back to docs](snapshot_info_impl_cpp_docs.md)


## N

### `Now`

```

        // Now read the version from the FST data (not the beginning of the file)
        u64 version = ReadU64LE(fst_data);
```

[↑ Back to docs](snapshot_info_impl_cpp_docs.md)

### `n_bytes`

```
    std::string json_str(file_size, 0);
    auto [n_bytes, status_read] = meta_file_handle->Read(json_str.data(), file_size);
    if (!status.ok()) {
```

[↑ Back to docs](snapshot_info_impl_cpp_docs.md)

### `name`

```

namespace infinity {

```

[↑ Back to docs](snapshot_info_impl_cpp_docs.md)

### `namespace`

```

namespace infinity {

```

[↑ Back to docs](snapshot_info_impl_cpp_docs.md)

### `need`

```
            }
            // there exists empty files getting deleted, so we need to ignore them
            Status copy_status = VirtualStore::Copy(d...
```

[↑ Back to docs](snapshot_info_impl_cpp_docs.md)

### `new`

```
                                          const std::vector<std::string> &files_to_restore,
                                          const std::strin...
```

[↑ Back to docs](snapshot_info_impl_cpp_docs.md)

### `new_db_id_str`

```
                                          const std::string &new_table_id_str,
                                          const std::string &new_db_id_...
```

[↑ Back to docs](snapshot_info_impl_cpp_docs.md)

### `new_table_id_str`

```
                                          const std::vector<std::string> &files_to_restore,
                                          const std::strin...
```

[↑ Back to docs](snapshot_info_impl_cpp_docs.md)

### `next`

```
    table_snapshot->max_commit_ts_ = snapshot_meta_json["max_commit_ts"];
    table_snapshot->next_column_id_ = snapshot_meta_json["next_column_id"];
...
```

[↑ Back to docs](snapshot_info_impl_cpp_docs.md)

### `next_column_id`

```
    table_snapshot->max_commit_ts_ = snapshot_meta_json["max_commit_ts"];
    table_snapshot->next_column_id_ = snapshot_meta_json["next_column_id"];
...
```

[↑ Back to docs](snapshot_info_impl_cpp_docs.md)

### `next_column_id_`

```
    table_snapshot->max_commit_ts_ = snapshot_meta_json["max_commit_ts"];
    table_snapshot->next_column_id_ = snapshot_meta_json["next_column_id"];
...
```

[↑ Back to docs](snapshot_info_impl_cpp_docs.md)

### `next_segment_id`

```
    table_snapshot->unsealed_id_ = snapshot_meta_json["unsealed_id"];
    table_snapshot->next_segment_id_ = snapshot_meta_json["next_segment_id"];
  ...
```

[↑ Back to docs](snapshot_info_impl_cpp_docs.md)

### `next_segment_id_`

```
    table_snapshot->unsealed_id_ = snapshot_meta_json["unsealed_id"];
    table_snapshot->next_segment_id_ = snapshot_meta_json["next_segment_id"];
  ...
```

[↑ Back to docs](snapshot_info_impl_cpp_docs.md)

### `nlohmann`

```

nlohmann::json BlockColumnSnapshotInfo::Serialize() {
    nlohmann::json json_res;
```

[↑ Back to docs](snapshot_info_impl_cpp_docs.md)

### `not`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](snapshot_info_impl_cpp_docs.md)

### `now`

```
    } catch (...) {
        LOG_ERROR("FST validation: Unknown exception during validation");
        return false;
```

[↑ Back to docs](snapshot_info_impl_cpp_docs.md)

### `npos`

```
            // Validate FST files after copying to catch corruption early
            if (dst_file_path.find(".dic") != std::string::npos) {
         ...
```

[↑ Back to docs](snapshot_info_impl_cpp_docs.md)

### `nread`

```
            auto buffer = std::make_unique<char[]>(file_size);
            auto [nread, read_status] = reader_handle->Read(buffer.get(), file_size);

```

[↑ Back to docs](snapshot_info_impl_cpp_docs.md)

### `null`

```
        // Try to memory map the file
        u8 *data_ptr = nullptr;
        size_t data_len = 0;
```

[↑ Back to docs](snapshot_info_impl_cpp_docs.md)

### `nullptr`

```
        // Try to memory map the file
        u8 *data_ptr = nullptr;
        size_t data_len = 0;
```

[↑ Back to docs](snapshot_info_impl_cpp_docs.md)

### `number`

```
        // Find and replace the tbl_* pattern in the file path
        // Look for pattern: /db_*/tbl_* where * can be any number of digits
        si...
```

[↑ Back to docs](snapshot_info_impl_cpp_docs.md)


## O

### `ObjAddr`

```

            const ObjAddr &obj_addr = pm_handler.HandleReadResult(result);
            if (!obj_addr.Valid()) {
```

[↑ Back to docs](snapshot_info_impl_cpp_docs.md)

### `Open`

```

            auto [reader_handle, reader_open_status] = VirtualStore::Open(read_path, FileAccessMode::kRead);
            if (!reader_open_status.ok()...
```

[↑ Back to docs](snapshot_info_impl_cpp_docs.md)

### `OutlineSnapshotInfo`

```
        for (const auto &outline_snapshot : column_block_json["outlines"]) {
            auto outline_snapshot_info = std::make_shared<OutlineSnapshot...
```

[↑ Back to docs](snapshot_info_impl_cpp_docs.md)

### `obj_addr`

```

            const ObjAddr &obj_addr = pm_handler.HandleReadResult(result);
            if (!obj_addr.Valid()) {
```

[↑ Back to docs](snapshot_info_impl_cpp_docs.md)

### `obj_key_`

```
            }
            std::string read_path = persistence_manager->GetObjPath(obj_addr.obj_key_);
            LOG_INFO(fmt::format("READ: {} from ...
```

[↑ Back to docs](snapshot_info_impl_cpp_docs.md)

### `object`

```
                VirtualStore::RemoveDirectory(temp_snapshot_dir);
                std::string error_msg = fmt::format("Failed to find object for local...
```

[↑ Back to docs](snapshot_info_impl_cpp_docs.md)

### `obtain`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](snapshot_info_impl_cpp_docs.md)

### `old`

```

        // Replace the old table_id_str with the new one in the file path
        std::string modified_file = file;
```

[↑ Back to docs](snapshot_info_impl_cpp_docs.md)

### `old_db_id_in_path`

```
            }
            std::string old_db_id_in_path = modified_file.substr(db_pos + 3, db_end - (db_pos + 3));
            modified_file.replace(d...
```

[↑ Back to docs](snapshot_info_impl_cpp_docs.md)

### `old_tbl_id_in_path`

```
                // Extract the old table ID from the path
                std::string old_tbl_id_in_path = modified_file.substr(tbl_pos + 5, tbl_end -...
```

[↑ Back to docs](snapshot_info_impl_cpp_docs.md)

### `one`

```

        // Replace the old table_id_str with the new one in the file path
        std::string modified_file = file;
```

[↑ Back to docs](snapshot_info_impl_cpp_docs.md)

### `operation`

```
    auto data_copy_start = std::chrono::high_resolution_clock::now();
    // Create temporary directory for atomic operation
    std::string temp_snap...
```

[↑ Back to docs](snapshot_info_impl_cpp_docs.md)

### `org`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](snapshot_info_impl_cpp_docs.md)

### `original_files`

```
    // Get files
    std::vector<std::string> original_files = GetFiles();

```

[↑ Back to docs](snapshot_info_impl_cpp_docs.md)

### `outline_snapshot`

```
    json_res["filepath"] = filepath_;
    for (const auto &outline_snapshot : outline_snapshots_) {
        json_res["outlines"].emplace_back(outline_...
```

[↑ Back to docs](snapshot_info_impl_cpp_docs.md)

### `outline_snapshot_info`

```
        for (const auto &outline_snapshot : column_block_json["outlines"]) {
            auto outline_snapshot_info = std::make_shared<OutlineSnapshot...
```

[↑ Back to docs](snapshot_info_impl_cpp_docs.md)

### `outline_snapshots_`

```
    json_res["filepath"] = filepath_;
    for (const auto &outline_snapshot : outline_snapshots_) {
        json_res["outlines"].emplace_back(outline_...
```

[↑ Back to docs](snapshot_info_impl_cpp_docs.md)

### `outlines`

```
    for (const auto &outline_snapshot : outline_snapshots_) {
        json_res["outlines"].emplace_back(outline_snapshot->filepath_);
    }
```

[↑ Back to docs](snapshot_info_impl_cpp_docs.md)

### `output`

```

            // Add the destination file path to the output vector
            restored_file_paths.push_back(modified_file);
```

[↑ Back to docs](snapshot_info_impl_cpp_docs.md)


## P

### `ParsedExpr`

```

        std::shared_ptr<ParsedExpr> default_expr = nullptr;
        if (column_def_json.contains("default")) {
```

[↑ Back to docs](snapshot_info_impl_cpp_docs.md)

### `Persist`

```
    Config *config = InfinityContext::instance().config();
    PersistenceManager *persistence_manager = InfinityContext::instance().persistence_manag...
```

[↑ Back to docs](snapshot_info_impl_cpp_docs.md)

### `PersistReadResult`

```
        for (const auto &file : original_files) {
            PersistReadResult result = persistence_manager->GetObjCache(file);
            DeferFn d...
```

[↑ Back to docs](snapshot_info_impl_cpp_docs.md)

### `PersistResultHandler`

```
    if (persistence_manager != nullptr) {
        PersistResultHandler pm_handler(persistence_manager);
        for (const auto &file : original_files...
```

[↑ Back to docs](snapshot_info_impl_cpp_docs.md)

### `PersistWriteResult`

```

            PersistWriteResult persist_result = persistence_manager->Persist(dst_file_path, tmp_file_path, try_compose);
            handler.HandleWr...
```

[↑ Back to docs](snapshot_info_impl_cpp_docs.md)

### `PersistenceManager`

```
    Config *config = InfinityContext::instance().config();
    PersistenceManager *persistence_manager = InfinityContext::instance().persistence_manag...
```

[↑ Back to docs](snapshot_info_impl_cpp_docs.md)

### `PutObjCache`

```
            DeferFn defer_fn([&]() {
                auto res = persistence_manager->PutObjCache(file);
                pm_handler.HandleWriteResult(r...
```

[↑ Back to docs](snapshot_info_impl_cpp_docs.md)

### `parse`

```
import data_type;
import parsed_expr;
import command_statement;
```

[↑ Back to docs](snapshot_info_impl_cpp_docs.md)

### `parsed_expr`

```
import data_type;
import parsed_expr;
import command_statement;
```

[↑ Back to docs](snapshot_info_impl_cpp_docs.md)

### `part_offset_`

```

            auto seek_status = reader_handle->Seek(obj_addr.part_offset_);
            if (!seek_status.ok()) {
```

[↑ Back to docs](snapshot_info_impl_cpp_docs.md)

### `part_size_`

```

            auto file_size = obj_addr.part_size_;
            auto buffer = std::make_unique<char[]>(file_size);
```

[↑ Back to docs](snapshot_info_impl_cpp_docs.md)

### `passed`

```

        LOG_DEBUG("FST validation: Validation passed for " + file_path);
        VirtualStore::MunmapFile(file_path);
```

[↑ Back to docs](snapshot_info_impl_cpp_docs.md)

### `path`

```
// Simple FST validation function
bool ValidateFstFile(const std::string &file_path) {
    try {
```

[↑ Back to docs](snapshot_info_impl_cpp_docs.md)

### `pattern`

```

        // Find and replace the tbl_* pattern in the file path
        // Look for pattern: /db_*/tbl_* where * can be any number of digits
```

[↑ Back to docs](snapshot_info_impl_cpp_docs.md)

### `permissions`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](snapshot_info_impl_cpp_docs.md)

### `persist`

```
import :config;
import :persistence_manager;
import :persist_result_handler;
```

[↑ Back to docs](snapshot_info_impl_cpp_docs.md)

### `persist_result`

```
import :persistence_manager;
import :persist_result_handler;
import :defer_op;
```

[↑ Back to docs](snapshot_info_impl_cpp_docs.md)

### `persist_result_handler`

```
import :persistence_manager;
import :persist_result_handler;
import :defer_op;
```

[↑ Back to docs](snapshot_info_impl_cpp_docs.md)

### `persistence`

```
import :config;
import :persistence_manager;
import :persist_result_handler;
```

[↑ Back to docs](snapshot_info_impl_cpp_docs.md)

### `persistence_manager`

```
import :config;
import :persistence_manager;
import :persist_result_handler;
```

[↑ Back to docs](snapshot_info_impl_cpp_docs.md)

### `pm_handler`

```
    if (persistence_manager != nullptr) {
        PersistResultHandler pm_handler(persistence_manager);
        for (const auto &file : original_files...
```

[↑ Back to docs](snapshot_info_impl_cpp_docs.md)

### `push_back`

```
            // Add the destination file path to the output vector
            restored_file_paths.push_back(modified_file);

```

[↑ Back to docs](snapshot_info_impl_cpp_docs.md)


## R

### `READ`

```
            std::string read_path = persistence_manager->GetObjPath(obj_addr.obj_key_);
            LOG_INFO(fmt::format("READ: {} from {}", file, rea...
```

[↑ Back to docs](snapshot_info_impl_cpp_docs.md)

### `Read`

```
        // For dictionary files, the FST is embedded at the end
        // Read the FST root address from the end of the file
        size_t fst_root_...
```

[↑ Back to docs](snapshot_info_impl_cpp_docs.md)

### `ReadU64LE`

```
        // Read the FST root address from the end of the file
        size_t fst_root_addr = ReadU64LE(data_ptr + data_len - 4 - 8);
        size_t fs...
```

[↑ Back to docs](snapshot_info_impl_cpp_docs.md)

### `RecoverableError`

```
    if (!status.ok()) {
        RecoverableError(status_read);
    }
```

[↑ Back to docs](snapshot_info_impl_cpp_docs.md)

### `RemoveDirectory`

```
                // Clean up temp directory on failure
                VirtualStore::RemoveDirectory(temp_snapshot_dir);
                std::string er...
```

[↑ Back to docs](snapshot_info_impl_cpp_docs.md)

### `Rename`

```
    try {
        Status rename_status = VirtualStore::Rename(temp_snapshot_dir, final_snapshot_dir);
        if (!rename_status.ok()) {
```

[↑ Back to docs](snapshot_info_impl_cpp_docs.md)

### `Replace`

```

        // Replace the old table_id_str with the new one in the file path
        std::string modified_file = file;
```

[↑ Back to docs](snapshot_info_impl_cpp_docs.md)

### `RestoreSnapshotFiles`

```
    //    LOG_INFO(table_snapshot->ToString());
    // Status restore_status = RestoreSnapshotFiles(snapshot_dir, snapshot_name, table_snapshot->GetFi...
```

[↑ Back to docs](snapshot_info_impl_cpp_docs.md)

### `Restored`

```

            LOG_TRACE(fmt::format("Restored file via persistence manager: {} -> {}", src_file_path, dst_file_path));
        } else {
```

[↑ Back to docs](snapshot_info_impl_cpp_docs.md)

### `RowID`

```
    chunk_index_snapshot->base_name_ = chunk_index_json["base_name"];
    chunk_index_snapshot->base_row_id_ = RowID::FromUint64(std::stoull(chunk_ind...
```

[↑ Back to docs](snapshot_info_impl_cpp_docs.md)

### `race`

```
            // Create destination directory
            // no race as unique table/db_id_str
            std::string dst_dir = VirtualStore::GetParent...
```

[↑ Back to docs](snapshot_info_impl_cpp_docs.md)

### `read`

```

        // Now read the version from the FST data (not the beginning of the file)
        u64 version = ReadU64LE(fst_data);
```

[↑ Back to docs](snapshot_info_impl_cpp_docs.md)

### `read_path`

```
            }
            std::string read_path = persistence_manager->GetObjPath(obj_addr.obj_key_);
            LOG_INFO(fmt::format("READ: {} from ...
```

[↑ Back to docs](snapshot_info_impl_cpp_docs.md)

### `read_status`

```
            auto buffer = std::make_unique<char[]>(file_size);
            auto [nread, read_status] = reader_handle->Read(buffer.get(), file_size);

```

[↑ Back to docs](snapshot_info_impl_cpp_docs.md)

### `reader_handle`

```

            auto [reader_handle, reader_open_status] = VirtualStore::Open(read_path, FileAccessMode::kRead);
            if (!reader_open_status.ok()...
```

[↑ Back to docs](snapshot_info_impl_cpp_docs.md)

### `reader_open_status`

```

            auto [reader_handle, reader_open_status] = VirtualStore::Open(read_path, FileAccessMode::kRead);
            if (!reader_open_status.ok()...
```

[↑ Back to docs](snapshot_info_impl_cpp_docs.md)

### `rename`

```

    // Atomic rename operation
    try {
```

[↑ Back to docs](snapshot_info_impl_cpp_docs.md)

### `rename_status`

```
    try {
        Status rename_status = VirtualStore::Rename(temp_snapshot_dir, final_snapshot_dir);
        if (!rename_status.ok()) {
```

[↑ Back to docs](snapshot_info_impl_cpp_docs.md)

### `replace`

```

        // Find and replace the tbl_* pattern in the file path
        // Look for pattern: /db_*/tbl_* where * can be any number of digits
```

[↑ Back to docs](snapshot_info_impl_cpp_docs.md)

### `required`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](snapshot_info_impl_cpp_docs.md)

### `res`

```
// Copyright(C) 2024 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](snapshot_info_impl_cpp_docs.md)

### `reserved`

```
// Copyright(C) 2024 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](snapshot_info_impl_cpp_docs.md)

### `restoration`

```

    // Start timing for file restoration
    auto file_restore_start = std::chrono::high_resolution_clock::now();
```

[↑ Back to docs](snapshot_info_impl_cpp_docs.md)

### `restore`

```
    //    LOG_INFO(table_snapshot->ToString());
    // Status restore_status = RestoreSnapshotFiles(snapshot_dir, snapshot_name, table_snapshot->GetFi...
```

[↑ Back to docs](snapshot_info_impl_cpp_docs.md)

### `restore_status`

```
    //    LOG_INFO(table_snapshot->ToString());
    // Status restore_status = RestoreSnapshotFiles(snapshot_dir, snapshot_name, table_snapshot->GetFi...
```

[↑ Back to docs](snapshot_info_impl_cpp_docs.md)

### `restored_file_paths`

```
                                          const std::string &new_db_id_str,
                                          std::vector<std::string> &restor...
```

[↑ Back to docs](snapshot_info_impl_cpp_docs.md)

### `result`

```
import :persistence_manager;
import :persist_result_handler;
import :defer_op;
```

[↑ Back to docs](snapshot_info_impl_cpp_docs.md)

### `return`

```
                     ", data_ptr=" + (data_ptr ? "valid" : "null") + ", data_len=" + std::to_string(data_len));
            return false;
        }
```

[↑ Back to docs](snapshot_info_impl_cpp_docs.md)

### `rights`

```
// Copyright(C) 2024 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](snapshot_info_impl_cpp_docs.md)

### `root`

```
        // For dictionary files, the FST is embedded at the end
        // Read the FST root address from the end of the file
        size_t fst_root_...
```

[↑ Back to docs](snapshot_info_impl_cpp_docs.md)

### `root_addr`

```
        // Read the FST root address from the end of the file
        size_t fst_root_addr = ReadU64LE(data_ptr + data_len - 4 - 8);
        size_t fs...
```

[↑ Back to docs](snapshot_info_impl_cpp_docs.md)

### `row_cnt`

```
    json_res["base_row_id"] = base_row_id_.ToString();
    json_res["row_cnt"] = row_cnt_;
    json_res["index_size"] = index_size_;
```

[↑ Back to docs](snapshot_info_impl_cpp_docs.md)

### `row_cnt_`

```
    json_res["base_row_id"] = base_row_id_.ToString();
    json_res["row_cnt"] = row_cnt_;
    json_res["index_size"] = index_size_;
```

[↑ Back to docs](snapshot_info_impl_cpp_docs.md)

### `row_count`

```
    json_res["deprecate_ts"] = deprecate_ts_;
    json_res["row_count"] = row_count_;
    json_res["actual_row_count"] = actual_row_count_;
```

[↑ Back to docs](snapshot_info_impl_cpp_docs.md)

### `row_count_`

```
    json_res["deprecate_ts"] = deprecate_ts_;
    json_res["row_count"] = row_count_;
    json_res["actual_row_count"] = actual_row_count_;
```

[↑ Back to docs](snapshot_info_impl_cpp_docs.md)


## S

### `See`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](snapshot_info_impl_cpp_docs.md)

### `Seek`

```

            auto seek_status = reader_handle->Seek(obj_addr.part_offset_);
            if (!seek_status.ok()) {
```

[↑ Back to docs](snapshot_info_impl_cpp_docs.md)

### `SegmentIndexSnapshotInfo`

```

nlohmann::json SegmentIndexSnapshotInfo::Serialize() {
    nlohmann::json json_res;
```

[↑ Back to docs](snapshot_info_impl_cpp_docs.md)

### `SegmentSnapshotInfo`

```

nlohmann::json SegmentSnapshotInfo::Serialize() {
    nlohmann::json json_res;
```

[↑ Back to docs](snapshot_info_impl_cpp_docs.md)

### `SegmentStatus`

```
    segment_snapshot->actual_row_count_ = segment_json["actual_row_count"];
    segment_snapshot->status_ = static_cast<SegmentStatus>(segment_json["s...
```

[↑ Back to docs](snapshot_info_impl_cpp_docs.md)

### `Serialize`

```

nlohmann::json BlockColumnSnapshotInfo::Serialize() {
    nlohmann::json json_res;
```

[↑ Back to docs](snapshot_info_impl_cpp_docs.md)

### `Simple`

```

// Simple FST validation function
bool ValidateFstFile(const std::string &file_path) {
```

[↑ Back to docs](snapshot_info_impl_cpp_docs.md)

### `SnapshotAlreadyExists`

```
        VirtualStore::RemoveDirectory(temp_snapshot_dir);
        return Status::SnapshotAlreadyExists(snapshot_name_);
    }
```

[↑ Back to docs](snapshot_info_impl_cpp_docs.md)

### `SnapshotInfo`

```

nlohmann::json BlockColumnSnapshotInfo::Serialize() {
    nlohmann::json json_res;
```

[↑ Back to docs](snapshot_info_impl_cpp_docs.md)

### `SnapshotScope`

```
    table_snapshot->snapshot_name_ = snapshot_meta_json["snapshot_name"];
    SnapshotScope scope = static_cast<SnapshotScope>(snapshot_meta_json["sna...
```

[↑ Back to docs](snapshot_info_impl_cpp_docs.md)

### `Start`

```
    try {
        LOG_DEBUG("FST validation: Starting validation for " + file_path);

```

[↑ Back to docs](snapshot_info_impl_cpp_docs.md)

### `Starting`

```
    try {
        LOG_DEBUG("FST validation: Starting validation for " + file_path);

```

[↑ Back to docs](snapshot_info_impl_cpp_docs.md)

### `Status`

```
    segment_snapshot->actual_row_count_ = segment_json["actual_row_count"];
    segment_snapshot->status_ = static_cast<SegmentStatus>(segment_json["s...
```

[↑ Back to docs](snapshot_info_impl_cpp_docs.md)

### `StringTransform`

```
            // Create a temporary file path for the source file
            std::string tmp_file_path = fmt::format("{}/{}", config->TempDir(), String...
```

[↑ Back to docs](snapshot_info_impl_cpp_docs.md)

### `Sync`

```
            }
            write_file_handle->Sync();
            // Validate FST files after copying to catch corruption early
```

[↑ Back to docs](snapshot_info_impl_cpp_docs.md)

### `sanity`

```

        // Basic sanity checks
        if (root_addr >= fst_len || len > fst_len) {
```

[↑ Back to docs](snapshot_info_impl_cpp_docs.md)

### `save`

```

Status TableSnapshotInfo::Serialize(const std::string &save_dir, TransactionID txn_id) {

```

[↑ Back to docs](snapshot_info_impl_cpp_docs.md)

### `save_dir`

```

Status TableSnapshotInfo::Serialize(const std::string &save_dir, TransactionID txn_id) {

```

[↑ Back to docs](snapshot_info_impl_cpp_docs.md)

### `scope`

```
    table_snapshot->snapshot_name_ = snapshot_meta_json["snapshot_name"];
    SnapshotScope scope = static_cast<SnapshotScope>(snapshot_meta_json["sna...
```

[↑ Back to docs](snapshot_info_impl_cpp_docs.md)

### `scope_`

```

    table_snapshot->scope_ = SnapshotScope::kTable;
    table_snapshot->version_ = snapshot_meta_json["version"];
```

[↑ Back to docs](snapshot_info_impl_cpp_docs.md)

### `second`

```
    auto data_copy_end = std::chrono::high_resolution_clock::now();
    auto data_copy_duration = std::chrono::duration_cast<std::chrono::milliseconds...
```

[↑ Back to docs](snapshot_info_impl_cpp_docs.md)

### `seek_status`

```

            auto seek_status = reader_handle->Seek(obj_addr.part_offset_);
            if (!seek_status.ok()) {
```

[↑ Back to docs](snapshot_info_impl_cpp_docs.md)

### `seg_`

```
                        VirtualStore::ConcatenatePath(*table_index_snapshot_pair.second->index_dir_,
                                                 ...
```

[↑ Back to docs](snapshot_info_impl_cpp_docs.md)

### `segment_dir`

```
    json_res["segment_id"] = segment_id_;
    json_res["segment_dir"] = segment_dir_;
    json_res["first_delete_ts"] = first_delete_ts_;
```

[↑ Back to docs](snapshot_info_impl_cpp_docs.md)

### `segment_dir_`

```
    json_res["segment_id"] = segment_id_;
    json_res["segment_dir"] = segment_dir_;
    json_res["first_delete_ts"] = first_delete_ts_;
```

[↑ Back to docs](snapshot_info_impl_cpp_docs.md)

### `segment_id`

```

    json_res["segment_id"] = segment_id_;
    json_res["segment_dir"] = segment_dir_;
```

[↑ Back to docs](snapshot_info_impl_cpp_docs.md)

### `segment_id_`

```

    json_res["segment_id"] = segment_id_;
    json_res["segment_dir"] = segment_dir_;
```

[↑ Back to docs](snapshot_info_impl_cpp_docs.md)

### `segment_index_json`

```

std::shared_ptr<SegmentIndexSnapshotInfo> SegmentIndexSnapshotInfo::Deserialize(const nlohmann::json &segment_index_json) {
    auto segment_index_sn...
```

[↑ Back to docs](snapshot_info_impl_cpp_docs.md)

### `segment_index_snapshot`

```
std::shared_ptr<SegmentIndexSnapshotInfo> SegmentIndexSnapshotInfo::Deserialize(const nlohmann::json &segment_index_json) {
    auto segment_index_sna...
```

[↑ Back to docs](snapshot_info_impl_cpp_docs.md)

### `segment_index_snapshots_`

```
    json_res["index_base"] = index_base_->Serialize();
    for (const auto &segment_index_snapshot : segment_index_snapshots_) {
        json_res["seg...
```

[↑ Back to docs](snapshot_info_impl_cpp_docs.md)

### `segment_indexes`

```
    for (const auto &segment_index_snapshot : segment_index_snapshots_) {
        json_res["segment_indexes"].emplace_back(segment_index_snapshot->Ser...
```

[↑ Back to docs](snapshot_info_impl_cpp_docs.md)

### `segment_json`

```

std::shared_ptr<SegmentSnapshotInfo> SegmentSnapshotInfo::Deserialize(const nlohmann::json &segment_json) {
    auto segment_snapshot = std::make_sha...
```

[↑ Back to docs](snapshot_info_impl_cpp_docs.md)

### `segment_meta_json`

```
    if (snapshot_meta_json.contains("segments")) {
        for (const auto &segment_meta_json : snapshot_meta_json["segments"]) {
            std::sha...
```

[↑ Back to docs](snapshot_info_impl_cpp_docs.md)

### `segment_snapshot`

```
std::shared_ptr<SegmentSnapshotInfo> SegmentSnapshotInfo::Deserialize(const nlohmann::json &segment_json) {
    auto segment_snapshot = std::make_shar...
```

[↑ Back to docs](snapshot_info_impl_cpp_docs.md)

### `segment_snapshot_pair`

```
    std::vector<std::string> files;
    for (const auto &segment_snapshot_pair : segment_snapshots_) {
        for (const auto &block_snapshot : segme...
```

[↑ Back to docs](snapshot_info_impl_cpp_docs.md)

### `segment_snapshots_`

```
    std::vector<std::string> files;
    for (const auto &segment_snapshot_pair : segment_snapshots_) {
        for (const auto &block_snapshot : segme...
```

[↑ Back to docs](snapshot_info_impl_cpp_docs.md)

### `segment_status`

```
    json_res["actual_row_count"] = actual_row_count_;
    json_res["segment_status"] = status_;

```

[↑ Back to docs](snapshot_info_impl_cpp_docs.md)

### `segments`

```

    if (snapshot_meta_json.contains("segments")) {
        for (const auto &segment_meta_json : snapshot_meta_json["segments"]) {
```

[↑ Back to docs](snapshot_info_impl_cpp_docs.md)

### `serialization`

```

    // Start timing for JSON serialization
    auto json_start = std::chrono::high_resolution_clock::now();
```

[↑ Back to docs](snapshot_info_impl_cpp_docs.md)

### `set`

```

            auto seek_status = reader_handle->Seek(obj_addr.part_offset_);
            if (!seek_status.ok()) {
```

[↑ Back to docs](snapshot_info_impl_cpp_docs.md)

### `shared_ptr`

```

std::shared_ptr<BlockColumnSnapshotInfo> BlockColumnSnapshotInfo::Deserialize(const nlohmann::json &column_block_json) {
    auto column_block_snapsh...
```

[↑ Back to docs](snapshot_info_impl_cpp_docs.md)

### `should`

```

        if (version != 3) { // FST VERSION should be 3
            LOG_WARN("FST validation: Version mismatch. Got=" + std::to_string(version) + ", e...
```

[↑ Back to docs](snapshot_info_impl_cpp_docs.md)

### `size`

```
        u8 *data_ptr = nullptr;
        size_t data_len = 0;
        int rc = VirtualStore::MmapFile(file_path, data_ptr, data_len);
```

[↑ Back to docs](snapshot_info_impl_cpp_docs.md)

### `size_t`

```
        u8 *data_ptr = nullptr;
        size_t data_len = 0;
        int rc = VirtualStore::MmapFile(file_path, data_ptr, data_len);
```

[↑ Back to docs](snapshot_info_impl_cpp_docs.md)

### `small`

```
        if (rc < 0 || data_ptr == nullptr || data_len < 36) {
            LOG_WARN("FST validation: Failed to mmap file or file too small. rc=" + std:...
```

[↑ Back to docs](snapshot_info_impl_cpp_docs.md)

### `snapshot`

```

module infinity_core:snapshot_info.impl;

```

[↑ Back to docs](snapshot_info_impl_cpp_docs.md)

### `snapshot_dir`

```
    // Create temporary directory for atomic operation
    std::string temp_snapshot_dir = fmt::format("{}/temp_{}_{}", save_dir, snapshot_name_, txn_...
```

[↑ Back to docs](snapshot_info_impl_cpp_docs.md)

### `snapshot_file_handle`

```
    std::string temp_meta_path = fmt::format("{}/{}.json", temp_snapshot_dir, snapshot_name_);
    auto [snapshot_file_handle, status] = VirtualStore:...
```

[↑ Back to docs](snapshot_info_impl_cpp_docs.md)

### `snapshot_info`

```

module infinity_core:snapshot_info.impl;

```

[↑ Back to docs](snapshot_info_impl_cpp_docs.md)

### `snapshot_meta_json`

```

    nlohmann::json snapshot_meta_json = nlohmann::json::parse(json_str);

```

[↑ Back to docs](snapshot_info_impl_cpp_docs.md)


## T

### `TableIndexSnapshotInfo`

```

nlohmann::json TableIndexSnapshotInfo::Serialize() {
    nlohmann::json json_res;
```

[↑ Back to docs](snapshot_info_impl_cpp_docs.md)

### `TableSnapshotInfo`

```

Status TableSnapshotInfo::Serialize(const std::string &save_dir, TransactionID txn_id) {

```

[↑ Back to docs](snapshot_info_impl_cpp_docs.md)

### `TempDir`

```
            // Create a temporary file path for the source file
            std::string tmp_file_path = fmt::format("{}/{}", config->TempDir(), String...
```

[↑ Back to docs](snapshot_info_impl_cpp_docs.md)

### `ToString`

```
    json_res["base_name"] = base_name_;
    json_res["base_row_id"] = base_row_id_.ToString();
    json_res["row_cnt"] = row_cnt_;
```

[↑ Back to docs](snapshot_info_impl_cpp_docs.md)

### `TransactionID`

```

Status TableSnapshotInfo::Serialize(const std::string &save_dir, TransactionID txn_id) {

```

[↑ Back to docs](snapshot_info_impl_cpp_docs.md)

### `Try`

```

        // Try to memory map the file
        u8 *data_ptr = nullptr;
```

[↑ Back to docs](snapshot_info_impl_cpp_docs.md)

### `TxnTimeStamp`

```

Status DatabaseSnapshotInfo::Serialize(const std::string &save_dir, TxnTimeStamp commit_ts) {
    Config *config = InfinityContext::instance().config...
```

[↑ Back to docs](snapshot_info_impl_cpp_docs.md)


## U

### `Unknown`

```
    } catch (...) {
        LOG_ERROR("FST validation: Unknown exception during validation");
        return false;
```

[↑ Back to docs](snapshot_info_impl_cpp_docs.md)

### `Unless`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](snapshot_info_impl_cpp_docs.md)

### `Use`

```
        if (persistence_manager != nullptr) {
            // Use persistence manager to restore files
            // Create a temporary file path for ...
```

[↑ Back to docs](snapshot_info_impl_cpp_docs.md)


## V

### `VERSION`

```

        if (version != 3) { // FST VERSION should be 3
            LOG_WARN("FST validation: Version mismatch. Got=" + std::to_string(version) + ", e...
```

[↑ Back to docs](snapshot_info_impl_cpp_docs.md)

### `Valid`

```
// Simple FST validation function
bool ValidateFstFile(const std::string &file_path) {
    try {
```

[↑ Back to docs](snapshot_info_impl_cpp_docs.md)

### `Validate`

```
// Simple FST validation function
bool ValidateFstFile(const std::string &file_path) {
    try {
```

[↑ Back to docs](snapshot_info_impl_cpp_docs.md)

### `ValidateFstFile`

```
// Simple FST validation function
bool ValidateFstFile(const std::string &file_path) {
    try {
```

[↑ Back to docs](snapshot_info_impl_cpp_docs.md)

### `Validation`

```

        LOG_DEBUG("FST validation: Validation passed for " + file_path);
        VirtualStore::MunmapFile(file_path);
```

[↑ Back to docs](snapshot_info_impl_cpp_docs.md)

### `Version`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](snapshot_info_impl_cpp_docs.md)

### `VirtualStore`

```
        size_t data_len = 0;
        int rc = VirtualStore::MmapFile(file_path, data_ptr, data_len);
        LOG_DEBUG("FST validation: MmapFile resul...
```

[↑ Back to docs](snapshot_info_impl_cpp_docs.md)


## W

### `WARRANTIES`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](snapshot_info_impl_cpp_docs.md)

### `WITHOUT`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](snapshot_info_impl_cpp_docs.md)

### `Write`

```
                auto res = persistence_manager->PutObjCache(file);
                pm_handler.HandleWriteResult(res);
            });
```

[↑ Back to docs](snapshot_info_impl_cpp_docs.md)


## Y

### `You`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](snapshot_info_impl_cpp_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
