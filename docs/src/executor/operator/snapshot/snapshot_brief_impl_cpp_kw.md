# Keywords Index: snapshot_brief_impl.cpp

**Source:** `src/executor/operator/snapshot/snapshot_brief_impl.cpp`
**Total Keywords:** 190

---


## A

### `ANY`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](snapshot_brief_impl_cpp_docs.md)

### `All`

```
// Copyright(C) 2024 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](snapshot_brief_impl_cpp_docs.md)

### `Apache`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](snapshot_brief_impl_cpp_docs.md)

### `agreed`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](snapshot_brief_impl_cpp_docs.md)

### `and`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](snapshot_brief_impl_cpp_docs.md)

### `apache`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](snapshot_brief_impl_cpp_docs.md)

### `applicable`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](snapshot_brief_impl_cpp_docs.md)

### `auto`

```
    std::vector<std::string> files;
    for (const auto &entry : std::filesystem::directory_iterator(path)) {
        if (entry.is_directory()) {
```

[↑ Back to docs](snapshot_brief_impl_cpp_docs.md)


## B

### `BASIS`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](snapshot_brief_impl_cpp_docs.md)

### `briefs`

```
std::vector<SnapshotBrief> SnapshotBrief::GetSnapshots(const std::string &dir) {
    std::vector<SnapshotBrief> briefs;

```

[↑ Back to docs](snapshot_brief_impl_cpp_docs.md)


## C

### `CONDITIONS`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](snapshot_brief_impl_cpp_docs.md)

### `Check`

```

    // Debug: Check if directory exists and log the path
    LOG_INFO(fmt::format("Scanning snapshot directory: {}", dir));
```

[↑ Back to docs](snapshot_brief_impl_cpp_docs.md)

### `Copyright`

```
// Copyright(C) 2024 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](snapshot_brief_impl_cpp_docs.md)

### `c_str`

```
            struct stat statbuf;
            stat(snapshot_dir_path.c_str(), &statbuf);
            std::time_t creationTime = statbuf.st_ctime;
```

[↑ Back to docs](snapshot_brief_impl_cpp_docs.md)

### `catch`

```
            briefs.emplace_back(snapshot_brief);
        } catch (const std::exception &e) {
            LOG_WARN(fmt::format("Fail to parse file: {}"...
```

[↑ Back to docs](snapshot_brief_impl_cpp_docs.md)

### `char`

```
            std::tm *ptm = std::localtime(&creationTime);
            char time_buffer[80];
            std::strftime(time_buffer, sizeof(time_buffer)...
```

[↑ Back to docs](snapshot_brief_impl_cpp_docs.md)

### `command_statement`

```

import command_statement;

```

[↑ Back to docs](snapshot_brief_impl_cpp_docs.md)

### `commit_ts`

```

            // snapshot_brief.commit_ts_ = doc["commit_ts"].get<u64>();

```

[↑ Back to docs](snapshot_brief_impl_cpp_docs.md)

### `commit_ts_`

```

            // snapshot_brief.commit_ts_ = doc["commit_ts"].get<u64>();

```

[↑ Back to docs](snapshot_brief_impl_cpp_docs.md)

### `compat`

```

import std.compat;
import third_party;
```

[↑ Back to docs](snapshot_brief_impl_cpp_docs.md)

### `compliance`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](snapshot_brief_impl_cpp_docs.md)

### `compressed_file`

```

            //            std::filesystem::path compressed_file(snapshot_path);
            //            compressed_file.replace_extension("lz4");
```

[↑ Back to docs](snapshot_brief_impl_cpp_docs.md)

### `const`

```

std::vector<std::string> find_files_with_suffix(const std::string &path, const std::string &suffix) {
    std::vector<std::string> files;
```

[↑ Back to docs](snapshot_brief_impl_cpp_docs.md)

### `contain`

```
        if (!VirtualStore::Exists(expected_json_path)) {
            LOG_WARN(fmt::format("Snapshot directory {} does not contain expected JSON file",...
```

[↑ Back to docs](snapshot_brief_impl_cpp_docs.md)

### `continue`

```
        if (!entry.is_directory()) {
            continue; // Skip non-directory entries
        }
```

[↑ Back to docs](snapshot_brief_impl_cpp_docs.md)

### `copy`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](snapshot_brief_impl_cpp_docs.md)

### `create_time_`

```
            std::strftime(time_buffer, sizeof(time_buffer), "%Y-%m-%d %H:%M:%S", ptm);
            snapshot_brief.create_time_ = time_buffer;
        ...
```

[↑ Back to docs](snapshot_brief_impl_cpp_docs.md)


## D

### `Debug`

```

    // Debug: Check if directory exists and log the path
    LOG_INFO(fmt::format("Scanning snapshot directory: {}", dir));
```

[↑ Back to docs](snapshot_brief_impl_cpp_docs.md)

### `Don`

```
        if (entry.is_directory()) {
            // Don't search the directory recursively
        } else {
```

[↑ Back to docs](snapshot_brief_impl_cpp_docs.md)

### `data`

```
            std::string json_str(file_size, 0);
            auto [n_bytes, status_read] = snapshot_file_handle->Read(json_str.data(), file_size);

```

[↑ Back to docs](snapshot_brief_impl_cpp_docs.md)

### `deleted`

```

        // Skip deleted directories (directories starting with "deleted_")
        if (dir_name.starts_with("deleted_") || dir_name.starts_with("tmp_...
```

[↑ Back to docs](snapshot_brief_impl_cpp_docs.md)

### `deleted_`

```

        // Skip deleted directories (directories starting with "deleted_")
        if (dir_name.starts_with("deleted_") || dir_name.starts_with("tmp_...
```

[↑ Back to docs](snapshot_brief_impl_cpp_docs.md)

### `dir`

```
    std::vector<std::string> files;
    for (const auto &entry : std::filesystem::directory_iterator(path)) {
        if (entry.is_directory()) {
```

[↑ Back to docs](snapshot_brief_impl_cpp_docs.md)

### `dir_name`

```

        std::string dir_name = entry.path().filename().string();

```

[↑ Back to docs](snapshot_brief_impl_cpp_docs.md)

### `directly`

```

    // Scan for snapshot directories instead of JSON files directly
    for (const auto &entry : std::filesystem::directory_iterator(dir)) {
```

[↑ Back to docs](snapshot_brief_impl_cpp_docs.md)

### `directories`

```

    // Scan for snapshot directories instead of JSON files directly
    for (const auto &entry : std::filesystem::directory_iterator(dir)) {
```

[↑ Back to docs](snapshot_brief_impl_cpp_docs.md)

### `directory`

```
    std::vector<std::string> files;
    for (const auto &entry : std::filesystem::directory_iterator(path)) {
        if (entry.is_directory()) {
```

[↑ Back to docs](snapshot_brief_impl_cpp_docs.md)

### `directory_iterator`

```
    std::vector<std::string> files;
    for (const auto &entry : std::filesystem::directory_iterator(path)) {
        if (entry.is_directory()) {
```

[↑ Back to docs](snapshot_brief_impl_cpp_docs.md)

### `distributed`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](snapshot_brief_impl_cpp_docs.md)

### `doc`

```
            simdjson::parser parser;
            simdjson::document doc = parser.iterate(json_pad);
            SnapshotBrief snapshot_brief;
```

[↑ Back to docs](snapshot_brief_impl_cpp_docs.md)

### `document`

```
            simdjson::parser parser;
            simdjson::document doc = parser.iterate(json_pad);
            SnapshotBrief snapshot_brief;
```

[↑ Back to docs](snapshot_brief_impl_cpp_docs.md)

### `does`

```
    if (!VirtualStore::Exists(dir)) {
        LOG_ERROR(fmt::format("Snapshot directory does not exist: {}", dir));
        return briefs;
```

[↑ Back to docs](snapshot_brief_impl_cpp_docs.md)


## E

### `Exists`

```

    if (!VirtualStore::Exists(dir)) {
        LOG_ERROR(fmt::format("Snapshot directory does not exist: {}", dir));
```

[↑ Back to docs](snapshot_brief_impl_cpp_docs.md)

### `either`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](snapshot_brief_impl_cpp_docs.md)

### `else`

```
            // Don't search the directory recursively
        } else {
            if (entry.path().extension() == suffix) {
```

[↑ Back to docs](snapshot_brief_impl_cpp_docs.md)

### `emplace_back`

```
            if (entry.path().extension() == suffix) {
                files.emplace_back(entry.path().string());
            }
```

[↑ Back to docs](snapshot_brief_impl_cpp_docs.md)

### `entries`

```
        if (!entry.is_directory()) {
            continue; // Skip non-directory entries
        }
```

[↑ Back to docs](snapshot_brief_impl_cpp_docs.md)

### `entry`

```
    std::vector<std::string> files;
    for (const auto &entry : std::filesystem::directory_iterator(path)) {
        if (entry.is_directory()) {
```

[↑ Back to docs](snapshot_brief_impl_cpp_docs.md)

### `except`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](snapshot_brief_impl_cpp_docs.md)

### `exception`

```
import :local_file_handle;
import :infinity_exception;
import :logger;
```

[↑ Back to docs](snapshot_brief_impl_cpp_docs.md)

### `exist`

```

    // Debug: Check if directory exists and log the path
    LOG_INFO(fmt::format("Scanning snapshot directory: {}", dir));
```

[↑ Back to docs](snapshot_brief_impl_cpp_docs.md)

### `exists`

```

    // Debug: Check if directory exists and log the path
    LOG_INFO(fmt::format("Scanning snapshot directory: {}", dir));
```

[↑ Back to docs](snapshot_brief_impl_cpp_docs.md)

### `expected`

```
        std::string snapshot_dir_path = entry.path().string();
        std::string expected_json_path = fmt::format("{}/{}.json", snapshot_dir_path, d...
```

[↑ Back to docs](snapshot_brief_impl_cpp_docs.md)

### `expected_json_path`

```
        std::string snapshot_dir_path = entry.path().string();
        std::string expected_json_path = fmt::format("{}/{}.json", snapshot_dir_path, d...
```

[↑ Back to docs](snapshot_brief_impl_cpp_docs.md)

### `express`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](snapshot_brief_impl_cpp_docs.md)

### `extension`

```
        } else {
            if (entry.path().extension() == suffix) {
                files.emplace_back(entry.path().string());
```

[↑ Back to docs](snapshot_brief_impl_cpp_docs.md)


## F

### `Fail`

```
        } catch (const std::exception &e) {
            LOG_WARN(fmt::format("Fail to parse file: {}", snapshot_dir_path));
        }
```

[↑ Back to docs](snapshot_brief_impl_cpp_docs.md)

### `FileAccessMode`

```
        try {
            auto [snapshot_file_handle, status] = VirtualStore::Open(expected_json_path, FileAccessMode::kRead);
            if (!status...
```

[↑ Back to docs](snapshot_brief_impl_cpp_docs.md)

### `FileSize`

```

            i64 file_size = snapshot_file_handle->FileSize();
            std::string json_str(file_size, 0);
```

[↑ Back to docs](snapshot_brief_impl_cpp_docs.md)

### `file`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](snapshot_brief_impl_cpp_docs.md)

### `file_size`

```

            i64 file_size = snapshot_file_handle->FileSize();
            std::string json_str(file_size, 0);
```

[↑ Back to docs](snapshot_brief_impl_cpp_docs.md)

### `filename`

```

        std::string dir_name = entry.path().filename().string();

```

[↑ Back to docs](snapshot_brief_impl_cpp_docs.md)

### `files`

```

std::vector<std::string> find_files_with_suffix(const std::string &path, const std::string &suffix) {
    std::vector<std::string> files;
```

[↑ Back to docs](snapshot_brief_impl_cpp_docs.md)

### `filesystem`

```
    std::vector<std::string> files;
    for (const auto &entry : std::filesystem::directory_iterator(path)) {
        if (entry.is_directory()) {
```

[↑ Back to docs](snapshot_brief_impl_cpp_docs.md)

### `find_files_with_suffix`

```

std::vector<std::string> find_files_with_suffix(const std::string &path, const std::string &suffix) {
    std::vector<std::string> files;
```

[↑ Back to docs](snapshot_brief_impl_cpp_docs.md)

### `fmt`

```
    // Debug: Check if directory exists and log the path
    LOG_INFO(fmt::format("Scanning snapshot directory: {}", dir));

```

[↑ Back to docs](snapshot_brief_impl_cpp_docs.md)

### `for`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](snapshot_brief_impl_cpp_docs.md)

### `format`

```
    // Debug: Check if directory exists and log the path
    LOG_INFO(fmt::format("Scanning snapshot directory: {}", dir));

```

[↑ Back to docs](snapshot_brief_impl_cpp_docs.md)


## G

### `GetDirectorySize`

```
            //            compressed_file.replace_extension("lz4");
            snapshot_brief.size_ = VirtualStore::GetDirectorySize(snapshot_dir_pat...
```

[↑ Back to docs](snapshot_brief_impl_cpp_docs.md)

### `GetSnapshots`

```

std::vector<SnapshotBrief> SnapshotBrief::GetSnapshots(const std::string &dir) {
    std::vector<SnapshotBrief> briefs;
```

[↑ Back to docs](snapshot_brief_impl_cpp_docs.md)

### `get`

```
            SnapshotBrief snapshot_brief;
            snapshot_brief.snapshot_name_ = doc["snapshot_name"].get<std::string>();
            snapshot_br...
```

[↑ Back to docs](snapshot_brief_impl_cpp_docs.md)

### `governing`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](snapshot_brief_impl_cpp_docs.md)


## H

### `https`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](snapshot_brief_impl_cpp_docs.md)


## I

### `Inc`

```
// Copyright(C) 2024 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](snapshot_brief_impl_cpp_docs.md)

### `InfiniFlow`

```
// Copyright(C) 2024 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](snapshot_brief_impl_cpp_docs.md)

### `i64`

```

            i64 file_size = snapshot_file_handle->FileSize();
            std::string json_str(file_size, 0);
```

[↑ Back to docs](snapshot_brief_impl_cpp_docs.md)

### `impl`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](snapshot_brief_impl_cpp_docs.md)

### `implied`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](snapshot_brief_impl_cpp_docs.md)

### `import`

```

import :snapshot_brief;
import :status;
```

[↑ Back to docs](snapshot_brief_impl_cpp_docs.md)

### `include`

```

#include <sys/stat.h>

```

[↑ Back to docs](snapshot_brief_impl_cpp_docs.md)

### `infinity`

```

module infinity_core:snapshot_brief.impl;

```

[↑ Back to docs](snapshot_brief_impl_cpp_docs.md)

### `infinity_core`

```

module infinity_core:snapshot_brief.impl;

```

[↑ Back to docs](snapshot_brief_impl_cpp_docs.md)

### `infinity_exception`

```
import :local_file_handle;
import :infinity_exception;
import :logger;
```

[↑ Back to docs](snapshot_brief_impl_cpp_docs.md)

### `inside`

```

        // Look for JSON file inside the snapshot directory
        std::string snapshot_dir_path = entry.path().string();
```

[↑ Back to docs](snapshot_brief_impl_cpp_docs.md)

### `instead`

```

    // Scan for snapshot directories instead of JSON files directly
    for (const auto &entry : std::filesystem::directory_iterator(dir)) {
```

[↑ Back to docs](snapshot_brief_impl_cpp_docs.md)

### `is_directory`

```
    for (const auto &entry : std::filesystem::directory_iterator(path)) {
        if (entry.is_directory()) {
            // Don't search the director...
```

[↑ Back to docs](snapshot_brief_impl_cpp_docs.md)

### `iterate`

```
            simdjson::parser parser;
            simdjson::document doc = parser.iterate(json_pad);
            SnapshotBrief snapshot_brief;
```

[↑ Back to docs](snapshot_brief_impl_cpp_docs.md)


## J

### `JSON`

```

    // Scan for snapshot directories instead of JSON files directly
    for (const auto &entry : std::filesystem::directory_iterator(dir)) {
```

[↑ Back to docs](snapshot_brief_impl_cpp_docs.md)

### `json`

```
        std::string snapshot_dir_path = entry.path().string();
        std::string expected_json_path = fmt::format("{}/{}.json", snapshot_dir_path, d...
```

[↑ Back to docs](snapshot_brief_impl_cpp_docs.md)

### `json_pad`

```

            simdjson::padded_string json_pad(json_str);
            simdjson::parser parser;
```

[↑ Back to docs](snapshot_brief_impl_cpp_docs.md)

### `json_str`

```
            i64 file_size = snapshot_file_handle->FileSize();
            std::string json_str(file_size, 0);
            auto [n_bytes, status_read] ...
```

[↑ Back to docs](snapshot_brief_impl_cpp_docs.md)


## K

### `KIND`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](snapshot_brief_impl_cpp_docs.md)


## L

### `LICENSE`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](snapshot_brief_impl_cpp_docs.md)

### `LOG_ERROR`

```
    if (!VirtualStore::Exists(dir)) {
        LOG_ERROR(fmt::format("Snapshot directory does not exist: {}", dir));
        return briefs;
```

[↑ Back to docs](snapshot_brief_impl_cpp_docs.md)

### `LOG_INFO`

```
    // Debug: Check if directory exists and log the path
    LOG_INFO(fmt::format("Scanning snapshot directory: {}", dir));

```

[↑ Back to docs](snapshot_brief_impl_cpp_docs.md)

### `LOG_WARN`

```
        if (!VirtualStore::Exists(expected_json_path)) {
            LOG_WARN(fmt::format("Snapshot directory {} does not contain expected JSON file",...
```

[↑ Back to docs](snapshot_brief_impl_cpp_docs.md)

### `License`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](snapshot_brief_impl_cpp_docs.md)

### `Licensed`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](snapshot_brief_impl_cpp_docs.md)

### `Look`

```

        // Look for JSON file inside the snapshot directory
        std::string snapshot_dir_path = entry.path().string();
```

[↑ Back to docs](snapshot_brief_impl_cpp_docs.md)

### `language`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](snapshot_brief_impl_cpp_docs.md)

### `law`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](snapshot_brief_impl_cpp_docs.md)

### `licenses`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](snapshot_brief_impl_cpp_docs.md)

### `limitations`

```
// See the License for the specific language governing permissions and
// limitations under the License.

```

[↑ Back to docs](snapshot_brief_impl_cpp_docs.md)

### `local_file_handle`

```
import :virtual_store;
import :local_file_handle;
import :infinity_exception;
```

[↑ Back to docs](snapshot_brief_impl_cpp_docs.md)

### `localtime`

```
            std::time_t creationTime = statbuf.st_ctime;
            std::tm *ptm = std::localtime(&creationTime);
            char time_buffer[80];
```

[↑ Back to docs](snapshot_brief_impl_cpp_docs.md)

### `log`

```
import :infinity_exception;
import :logger;

```

[↑ Back to docs](snapshot_brief_impl_cpp_docs.md)

### `logger`

```
import :infinity_exception;
import :logger;

```

[↑ Back to docs](snapshot_brief_impl_cpp_docs.md)

### `lz4`

```
            //            std::filesystem::path compressed_file(snapshot_path);
            //            compressed_file.replace_extension("lz4");
  ...
```

[↑ Back to docs](snapshot_brief_impl_cpp_docs.md)


## M

### `may`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](snapshot_brief_impl_cpp_docs.md)

### `message`

```
            if (!status.ok()) {
                UnrecoverableError(status.message());
            }
```

[↑ Back to docs](snapshot_brief_impl_cpp_docs.md)

### `module`

```

module;

```

[↑ Back to docs](snapshot_brief_impl_cpp_docs.md)


## N

### `n_bytes`

```
            std::string json_str(file_size, 0);
            auto [n_bytes, status_read] = snapshot_file_handle->Read(json_str.data(), file_size);

```

[↑ Back to docs](snapshot_brief_impl_cpp_docs.md)

### `namespace`

```

namespace infinity {

```

[↑ Back to docs](snapshot_brief_impl_cpp_docs.md)

### `non`

```
        if (!entry.is_directory()) {
            continue; // Skip non-directory entries
        }
```

[↑ Back to docs](snapshot_brief_impl_cpp_docs.md)

### `not`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](snapshot_brief_impl_cpp_docs.md)


## O

### `Open`

```
        try {
            auto [snapshot_file_handle, status] = VirtualStore::Open(expected_json_path, FileAccessMode::kRead);
            if (!status...
```

[↑ Back to docs](snapshot_brief_impl_cpp_docs.md)

### `obtain`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](snapshot_brief_impl_cpp_docs.md)

### `org`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](snapshot_brief_impl_cpp_docs.md)


## P

### `padded_string`

```

            simdjson::padded_string json_pad(json_str);
            simdjson::parser parser;
```

[↑ Back to docs](snapshot_brief_impl_cpp_docs.md)

### `parse`

```
            simdjson::padded_string json_pad(json_str);
            simdjson::parser parser;
            simdjson::document doc = parser.iterate(json_...
```

[↑ Back to docs](snapshot_brief_impl_cpp_docs.md)

### `parser`

```
            simdjson::padded_string json_pad(json_str);
            simdjson::parser parser;
            simdjson::document doc = parser.iterate(json_...
```

[↑ Back to docs](snapshot_brief_impl_cpp_docs.md)

### `path`

```

std::vector<std::string> find_files_with_suffix(const std::string &path, const std::string &suffix) {
    std::vector<std::string> files;
```

[↑ Back to docs](snapshot_brief_impl_cpp_docs.md)

### `permissions`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](snapshot_brief_impl_cpp_docs.md)

### `ptm`

```
            std::time_t creationTime = statbuf.st_ctime;
            std::tm *ptm = std::localtime(&creationTime);
            char time_buffer[80];
```

[↑ Back to docs](snapshot_brief_impl_cpp_docs.md)


## R

### `Read`

```
        try {
            auto [snapshot_file_handle, status] = VirtualStore::Open(expected_json_path, FileAccessMode::kRead);
            if (!status...
```

[↑ Back to docs](snapshot_brief_impl_cpp_docs.md)

### `recursively`

```
        if (entry.is_directory()) {
            // Don't search the directory recursively
        } else {
```

[↑ Back to docs](snapshot_brief_impl_cpp_docs.md)

### `replace_extension`

```
            //            std::filesystem::path compressed_file(snapshot_path);
            //            compressed_file.replace_extension("lz4");
  ...
```

[↑ Back to docs](snapshot_brief_impl_cpp_docs.md)

### `required`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](snapshot_brief_impl_cpp_docs.md)

### `reserved`

```
// Copyright(C) 2024 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](snapshot_brief_impl_cpp_docs.md)

### `return`

```
    }
    return files;
}
```

[↑ Back to docs](snapshot_brief_impl_cpp_docs.md)

### `rights`

```
// Copyright(C) 2024 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](snapshot_brief_impl_cpp_docs.md)


## S

### `Scan`

```
    // Debug: Check if directory exists and log the path
    LOG_INFO(fmt::format("Scanning snapshot directory: {}", dir));

```

[↑ Back to docs](snapshot_brief_impl_cpp_docs.md)

### `Scanning`

```
    // Debug: Check if directory exists and log the path
    LOG_INFO(fmt::format("Scanning snapshot directory: {}", dir));

```

[↑ Back to docs](snapshot_brief_impl_cpp_docs.md)

### `See`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](snapshot_brief_impl_cpp_docs.md)

### `Skip`

```
        if (!entry.is_directory()) {
            continue; // Skip non-directory entries
        }
```

[↑ Back to docs](snapshot_brief_impl_cpp_docs.md)

### `Snapshot`

```

std::vector<SnapshotBrief> SnapshotBrief::GetSnapshots(const std::string &dir) {
    std::vector<SnapshotBrief> briefs;
```

[↑ Back to docs](snapshot_brief_impl_cpp_docs.md)

### `SnapshotBrief`

```

std::vector<SnapshotBrief> SnapshotBrief::GetSnapshots(const std::string &dir) {
    std::vector<SnapshotBrief> briefs;
```

[↑ Back to docs](snapshot_brief_impl_cpp_docs.md)

### `SnapshotScope`

```
            snapshot_brief.snapshot_name_ = doc["snapshot_name"].get<std::string>();
            snapshot_brief.scope_ = (SnapshotScope)(u8)doc["snaps...
```

[↑ Back to docs](snapshot_brief_impl_cpp_docs.md)

### `scope_`

```
            snapshot_brief.snapshot_name_ = doc["snapshot_name"].get<std::string>();
            snapshot_brief.scope_ = (SnapshotScope)(u8)doc["snaps...
```

[↑ Back to docs](snapshot_brief_impl_cpp_docs.md)

### `search`

```
        if (entry.is_directory()) {
            // Don't search the directory recursively
        } else {
```

[↑ Back to docs](snapshot_brief_impl_cpp_docs.md)

### `simdjson`

```

            simdjson::padded_string json_pad(json_str);
            simdjson::parser parser;
```

[↑ Back to docs](snapshot_brief_impl_cpp_docs.md)

### `size_`

```
            //            compressed_file.replace_extension("lz4");
            snapshot_brief.size_ = VirtualStore::GetDirectorySize(snapshot_dir_pat...
```

[↑ Back to docs](snapshot_brief_impl_cpp_docs.md)

### `sizeof`

```
            char time_buffer[80];
            std::strftime(time_buffer, sizeof(time_buffer), "%Y-%m-%d %H:%M:%S", ptm);
            snapshot_brief.cr...
```

[↑ Back to docs](snapshot_brief_impl_cpp_docs.md)

### `snapshot`

```

module infinity_core:snapshot_brief.impl;

```

[↑ Back to docs](snapshot_brief_impl_cpp_docs.md)

### `snapshot_brief`

```

module infinity_core:snapshot_brief.impl;

```

[↑ Back to docs](snapshot_brief_impl_cpp_docs.md)

### `snapshot_dir_path`

```
        // Look for JSON file inside the snapshot directory
        std::string snapshot_dir_path = entry.path().string();
        std::string expecte...
```

[↑ Back to docs](snapshot_brief_impl_cpp_docs.md)

### `snapshot_file_handle`

```
        try {
            auto [snapshot_file_handle, status] = VirtualStore::Open(expected_json_path, FileAccessMode::kRead);
            if (!status...
```

[↑ Back to docs](snapshot_brief_impl_cpp_docs.md)

### `snapshot_name`

```
            SnapshotBrief snapshot_brief;
            snapshot_brief.snapshot_name_ = doc["snapshot_name"].get<std::string>();
            snapshot_br...
```

[↑ Back to docs](snapshot_brief_impl_cpp_docs.md)

### `snapshot_name_`

```
            SnapshotBrief snapshot_brief;
            snapshot_brief.snapshot_name_ = doc["snapshot_name"].get<std::string>();
            snapshot_br...
```

[↑ Back to docs](snapshot_brief_impl_cpp_docs.md)

### `snapshot_path`

```

            //            std::filesystem::path compressed_file(snapshot_path);
            //            compressed_file.replace_extension("lz4");
```

[↑ Back to docs](snapshot_brief_impl_cpp_docs.md)

### `snapshot_scope`

```
            snapshot_brief.snapshot_name_ = doc["snapshot_name"].get<std::string>();
            snapshot_brief.scope_ = (SnapshotScope)(u8)doc["snaps...
```

[↑ Back to docs](snapshot_brief_impl_cpp_docs.md)

### `snapshots`

```
        if (dir_name.starts_with("deleted_") || dir_name.starts_with("tmp_")) {
            continue; // Skip deleted snapshots
        }
```

[↑ Back to docs](snapshot_brief_impl_cpp_docs.md)

### `software`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](snapshot_brief_impl_cpp_docs.md)

### `specific`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](snapshot_brief_impl_cpp_docs.md)

### `st_ctime`

```
            stat(snapshot_dir_path.c_str(), &statbuf);
            std::time_t creationTime = statbuf.st_ctime;
            std::tm *ptm = std::localt...
```

[↑ Back to docs](snapshot_brief_impl_cpp_docs.md)

### `starting`

```

        // Skip deleted directories (directories starting with "deleted_")
        if (dir_name.starts_with("deleted_") || dir_name.starts_with("tmp_...
```

[↑ Back to docs](snapshot_brief_impl_cpp_docs.md)

### `starts_with`

```
        // Skip deleted directories (directories starting with "deleted_")
        if (dir_name.starts_with("deleted_") || dir_name.starts_with("tmp_"...
```

[↑ Back to docs](snapshot_brief_impl_cpp_docs.md)

### `stat`

```

#include <sys/stat.h>

```

[↑ Back to docs](snapshot_brief_impl_cpp_docs.md)

### `statbuf`

```

            struct stat statbuf;
            stat(snapshot_dir_path.c_str(), &statbuf);
```

[↑ Back to docs](snapshot_brief_impl_cpp_docs.md)

### `status`

```
import :snapshot_brief;
import :status;
import :virtual_store;
```

[↑ Back to docs](snapshot_brief_impl_cpp_docs.md)

### `status_read`

```
            std::string json_str(file_size, 0);
            auto [n_bytes, status_read] = snapshot_file_handle->Read(json_str.data(), file_size);

```

[↑ Back to docs](snapshot_brief_impl_cpp_docs.md)

### `std`

```

import std.compat;
import third_party;
```

[↑ Back to docs](snapshot_brief_impl_cpp_docs.md)

### `strftime`

```
            char time_buffer[80];
            std::strftime(time_buffer, sizeof(time_buffer), "%Y-%m-%d %H:%M:%S", ptm);
            snapshot_brief.cr...
```

[↑ Back to docs](snapshot_brief_impl_cpp_docs.md)

### `string`

```

std::vector<std::string> find_files_with_suffix(const std::string &path, const std::string &suffix) {
    std::vector<std::string> files;
```

[↑ Back to docs](snapshot_brief_impl_cpp_docs.md)

### `struct`

```

            struct stat statbuf;
            stat(snapshot_dir_path.c_str(), &statbuf);
```

[↑ Back to docs](snapshot_brief_impl_cpp_docs.md)

### `suffix`

```

std::vector<std::string> find_files_with_suffix(const std::string &path, const std::string &suffix) {
    std::vector<std::string> files;
```

[↑ Back to docs](snapshot_brief_impl_cpp_docs.md)

### `sys`

```

#include <sys/stat.h>

```

[↑ Back to docs](snapshot_brief_impl_cpp_docs.md)


## T

### `the`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](snapshot_brief_impl_cpp_docs.md)

### `third_party`

```
import std.compat;
import third_party;

```

[↑ Back to docs](snapshot_brief_impl_cpp_docs.md)

### `this`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](snapshot_brief_impl_cpp_docs.md)

### `time_buffer`

```
            std::tm *ptm = std::localtime(&creationTime);
            char time_buffer[80];
            std::strftime(time_buffer, sizeof(time_buffer)...
```

[↑ Back to docs](snapshot_brief_impl_cpp_docs.md)

### `time_t`

```
            stat(snapshot_dir_path.c_str(), &statbuf);
            std::time_t creationTime = statbuf.st_ctime;
            std::tm *ptm = std::localt...
```

[↑ Back to docs](snapshot_brief_impl_cpp_docs.md)

### `tmp_`

```
        // Skip deleted directories (directories starting with "deleted_")
        if (dir_name.starts_with("deleted_") || dir_name.starts_with("tmp_"...
```

[↑ Back to docs](snapshot_brief_impl_cpp_docs.md)

### `try`

```
    std::vector<std::string> files;
    for (const auto &entry : std::filesystem::directory_iterator(path)) {
        if (entry.is_directory()) {
```

[↑ Back to docs](snapshot_brief_impl_cpp_docs.md)


## U

### `Unless`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](snapshot_brief_impl_cpp_docs.md)

### `UnrecoverableError`

```
            if (!status.ok()) {
                UnrecoverableError(status.message());
            }
```

[↑ Back to docs](snapshot_brief_impl_cpp_docs.md)

### `u64`

```

            // snapshot_brief.commit_ts_ = doc["commit_ts"].get<u64>();

```

[↑ Back to docs](snapshot_brief_impl_cpp_docs.md)

### `under`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](snapshot_brief_impl_cpp_docs.md)

### `use`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](snapshot_brief_impl_cpp_docs.md)


## V

### `Version`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](snapshot_brief_impl_cpp_docs.md)

### `VirtualStore`

```

    if (!VirtualStore::Exists(dir)) {
        LOG_ERROR(fmt::format("Snapshot directory does not exist: {}", dir));
```

[↑ Back to docs](snapshot_brief_impl_cpp_docs.md)

### `vector`

```

std::vector<std::string> find_files_with_suffix(const std::string &path, const std::string &suffix) {
    std::vector<std::string> files;
```

[↑ Back to docs](snapshot_brief_impl_cpp_docs.md)

### `virtual_store`

```
import :status;
import :virtual_store;
import :local_file_handle;
```

[↑ Back to docs](snapshot_brief_impl_cpp_docs.md)


## W

### `WARRANTIES`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](snapshot_brief_impl_cpp_docs.md)

### `WITHOUT`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](snapshot_brief_impl_cpp_docs.md)

### `with`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](snapshot_brief_impl_cpp_docs.md)

### `writing`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](snapshot_brief_impl_cpp_docs.md)

### `www`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](snapshot_brief_impl_cpp_docs.md)


## Y

### `You`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](snapshot_brief_impl_cpp_docs.md)

### `you`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](snapshot_brief_impl_cpp_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
