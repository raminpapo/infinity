# Keywords Index: log_file_impl.cpp

**Source:** `src/storage/wal/log_file_impl.cpp`
**Total Keywords:** 158

---


## A

### `ANY`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](log_file_impl_cpp_docs.md)

### `All`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](log_file_impl_cpp_docs.md)

### `Apache`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](log_file_impl_cpp_docs.md)

### `admin_statement`

```

import admin_statement;

```

[↑ Back to docs](log_file_impl_cpp_docs.md)

### `agreed`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](log_file_impl_cpp_docs.md)

### `and`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](log_file_impl_cpp_docs.md)

### `apache`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](log_file_impl_cpp_docs.md)

### `applicable`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](log_file_impl_cpp_docs.md)

### `are`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](log_file_impl_cpp_docs.md)

### `auto`

```

    auto [entries, status] = VirtualStore::ListDirectory(wal_dir);
    if (!status.ok()) {
```

[↑ Back to docs](log_file_impl_cpp_docs.md)


## B

### `BASIS`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](log_file_impl_cpp_docs.md)

### `brief`

```
// /**
//  * @brief Gc the old wal files.
//  * Only delete the wal.log.* files. the wal.log file is current wal file.
```

[↑ Back to docs](log_file_impl_cpp_docs.md)


## C

### `CONDITIONS`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](log_file_impl_cpp_docs.md)

### `Check`

```
//  * Only delete the wal.log.* files. the wal.log file is current wal file.
//  * Check if the wal.log.* files are too old.
//  * if * is less than t...
```

[↑ Back to docs](log_file_impl_cpp_docs.md)

### `Checkpoint`

```
//         if (wal_info.max_commit_ts_ <= max_commit_ts) {
//             LOG_INFO(fmt::format("WalManager::Checkpoint delete wal file: {}", wal_info....
```

[↑ Back to docs](log_file_impl_cpp_docs.md)

### `Copyright`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](log_file_impl_cpp_docs.md)

### `Current`

```
        // this happens when temp wal file is swapped and new wal is not created yet
        LOG_INFO(fmt::format("Current wal file not found in the w...
```

[↑ Back to docs](log_file_impl_cpp_docs.md)

### `catch`

```
                checkpoint_ts = std::stoll(filename.substr(dot_pos + 1));
            } catch (...) {
                LOG_WARN(fmt::format("Wal file {...
```

[↑ Back to docs](log_file_impl_cpp_docs.md)

### `checkpoint_ts`

```
            }
            TxnTimeStamp checkpoint_ts;
            try {
```

[↑ Back to docs](log_file_impl_cpp_docs.md)

### `compliance`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](log_file_impl_cpp_docs.md)

### `const`

```

std::pair<std::optional<TempWalFileInfo>, std::vector<WalFileInfo>> WalFile::ParseWalFilenames(const std::string &wal_dir) {

```

[↑ Back to docs](log_file_impl_cpp_docs.md)

### `continue`

```
            LOG_WARN(fmt::format("Wal file {} is not a regular file", entry->path().string()));
            continue;
        }
```

[↑ Back to docs](log_file_impl_cpp_docs.md)

### `copy`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](log_file_impl_cpp_docs.md)

### `created`

```
    if (!cur_wal_info.has_value()) {
        // this happens when temp wal file is swapped and new wal is not created yet
        LOG_INFO(fmt::format...
```

[↑ Back to docs](log_file_impl_cpp_docs.md)

### `cur_wal_info`

```
    }
    std::optional<TempWalFileInfo> cur_wal_info;
    std::vector<WalFileInfo> wal_infos;
```

[↑ Back to docs](log_file_impl_cpp_docs.md)

### `current`

```
            if (cur_wal_info.has_value()) {
                UnrecoverableError(fmt::format("Multiple current wal files found in the wal directory: {}"...
```

[↑ Back to docs](log_file_impl_cpp_docs.md)


## D

### `DeleteFile`

```
//             LOG_INFO(fmt::format("WalManager::Checkpoint delete wal file: {}", wal_info.path_));
//             VirtualStore::DeleteFile(wal_info.p...
```

[↑ Back to docs](log_file_impl_cpp_docs.md)

### `default_values`

```
import :logger;
import :default_values;
import :infinity_context;
```

[↑ Back to docs](log_file_impl_cpp_docs.md)

### `delete`

```
//  * @brief Gc the old wal files.
//  * Only delete the wal.log.* files. the wal.log file is current wal file.
//  * Check if the wal.log.* files are...
```

[↑ Back to docs](log_file_impl_cpp_docs.md)

### `directory`

```
            if (cur_wal_info.has_value()) {
                UnrecoverableError(fmt::format("Multiple current wal files found in the wal directory: {}"...
```

[↑ Back to docs](log_file_impl_cpp_docs.md)

### `distributed`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](log_file_impl_cpp_docs.md)

### `dot_pos`

```
        } else {
            auto dot_pos = filename.rfind('.');
            if (dot_pos == std::string::npos) {
```

[↑ Back to docs](log_file_impl_cpp_docs.md)


## E

### `Exists`

```

    if (!VirtualStore::Exists(wal_dir)) {
        return {std::nullopt, std::vector<WalFileInfo>{}};
```

[↑ Back to docs](log_file_impl_cpp_docs.md)

### `either`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](log_file_impl_cpp_docs.md)

### `else`

```
            cur_wal_info = TempWalFileInfo{entry->path().string()};
        } else {
            auto dot_pos = filename.rfind('.');
```

[↑ Back to docs](log_file_impl_cpp_docs.md)

### `empty`

```

    if (entries.empty()) {
        return {std::nullopt, std::vector<WalFileInfo>{}};
```

[↑ Back to docs](log_file_impl_cpp_docs.md)

### `entries`

```

    auto [entries, status] = VirtualStore::ListDirectory(wal_dir);
    if (!status.ok()) {
```

[↑ Back to docs](log_file_impl_cpp_docs.md)

### `entry`

```
    std::vector<WalFileInfo> wal_infos;
    for (const auto &entry : entries) {
        if (!entry->is_regular_file()) {
```

[↑ Back to docs](log_file_impl_cpp_docs.md)

### `except`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](log_file_impl_cpp_docs.md)

### `express`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](log_file_impl_cpp_docs.md)


## F

### `file`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](log_file_impl_cpp_docs.md)

### `file_prefix`

```
            }
            auto file_prefix = filename.substr(0, dot_pos);
            if (file_prefix != std::string(WAL_FILE_PREFIX)) {
```

[↑ Back to docs](log_file_impl_cpp_docs.md)

### `filename`

```
        }
        const auto &filename = entry->path().filename().string();
        if (filename == WalFile::TempWalFilename()) {
```

[↑ Back to docs](log_file_impl_cpp_docs.md)

### `files`

```
            if (cur_wal_info.has_value()) {
                UnrecoverableError(fmt::format("Multiple current wal files found in the wal directory: {}"...
```

[↑ Back to docs](log_file_impl_cpp_docs.md)

### `fmt`

```
        if (!entry->is_regular_file()) {
            LOG_WARN(fmt::format("Wal file {} is not a regular file", entry->path().string()));
            c...
```

[↑ Back to docs](log_file_impl_cpp_docs.md)

### `for`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](log_file_impl_cpp_docs.md)

### `format`

```
        if (!entry->is_regular_file()) {
            LOG_WARN(fmt::format("Wal file {} is not a regular file", entry->path().string()));
            c...
```

[↑ Back to docs](log_file_impl_cpp_docs.md)

### `found`

```
            if (cur_wal_info.has_value()) {
                UnrecoverableError(fmt::format("Multiple current wal files found in the wal directory: {}"...
```

[↑ Back to docs](log_file_impl_cpp_docs.md)


## G

### `governing`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](log_file_impl_cpp_docs.md)


## H

### `happens`

```
    if (!cur_wal_info.has_value()) {
        // this happens when temp wal file is swapped and new wal is not created yet
        LOG_INFO(fmt::format...
```

[↑ Back to docs](log_file_impl_cpp_docs.md)

### `has`

```
        if (filename == WalFile::TempWalFilename()) {
            if (cur_wal_info.has_value()) {
                UnrecoverableError(fmt::format("Mult...
```

[↑ Back to docs](log_file_impl_cpp_docs.md)

### `has_value`

```
        if (filename == WalFile::TempWalFilename()) {
            if (cur_wal_info.has_value()) {
                UnrecoverableError(fmt::format("Mult...
```

[↑ Back to docs](log_file_impl_cpp_docs.md)

### `https`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](log_file_impl_cpp_docs.md)


## I

### `Inc`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](log_file_impl_cpp_docs.md)

### `InfiniFlow`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](log_file_impl_cpp_docs.md)

### `impl`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](log_file_impl_cpp_docs.md)

### `implied`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](log_file_impl_cpp_docs.md)

### `import`

```

import :log_file;
import :virtual_store;
```

[↑ Back to docs](log_file_impl_cpp_docs.md)

### `infinity`

```

module infinity_core:log_file.impl;

```

[↑ Back to docs](log_file_impl_cpp_docs.md)

### `infinity_context`

```
import :default_values;
import :infinity_context;
import :status;
```

[↑ Back to docs](log_file_impl_cpp_docs.md)

### `infinity_core`

```

module infinity_core:log_file.impl;

```

[↑ Back to docs](log_file_impl_cpp_docs.md)

### `infinity_exception`

```
import :virtual_store;
import :infinity_exception;
import :logger;
```

[↑ Back to docs](log_file_impl_cpp_docs.md)

### `is_regular_file`

```
    for (const auto &entry : entries) {
        if (!entry->is_regular_file()) {
            LOG_WARN(fmt::format("Wal file {} is not a regular file",...
```

[↑ Back to docs](log_file_impl_cpp_docs.md)


## K

### `KIND`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](log_file_impl_cpp_docs.md)


## L

### `LICENSE`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](log_file_impl_cpp_docs.md)

### `LOG_INFO`

```
        // this happens when temp wal file is swapped and new wal is not created yet
        LOG_INFO(fmt::format("Current wal file not found in the w...
```

[↑ Back to docs](log_file_impl_cpp_docs.md)

### `LOG_WARN`

```
        if (!entry->is_regular_file()) {
            LOG_WARN(fmt::format("Wal file {} is not a regular file", entry->path().string()));
            c...
```

[↑ Back to docs](log_file_impl_cpp_docs.md)

### `License`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](log_file_impl_cpp_docs.md)

### `Licensed`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](log_file_impl_cpp_docs.md)

### `ListDirectory`

```

    auto [entries, status] = VirtualStore::ListDirectory(wal_dir);
    if (!status.ok()) {
```

[↑ Back to docs](log_file_impl_cpp_docs.md)

### `language`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](log_file_impl_cpp_docs.md)

### `law`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](log_file_impl_cpp_docs.md)

### `less`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](log_file_impl_cpp_docs.md)

### `licenses`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](log_file_impl_cpp_docs.md)

### `limitations`

```
// See the License for the specific language governing permissions and
// limitations under the License.

```

[↑ Back to docs](log_file_impl_cpp_docs.md)

### `log`

```

module infinity_core:log_file.impl;

```

[↑ Back to docs](log_file_impl_cpp_docs.md)

### `log_file`

```

module infinity_core:log_file.impl;

```

[↑ Back to docs](log_file_impl_cpp_docs.md)

### `logger`

```
import :infinity_exception;
import :logger;
import :default_values;
```

[↑ Back to docs](log_file_impl_cpp_docs.md)


## M

### `Multiple`

```
            if (cur_wal_info.has_value()) {
                UnrecoverableError(fmt::format("Multiple current wal files found in the wal directory: {}"...
```

[↑ Back to docs](log_file_impl_cpp_docs.md)

### `max_commit_ts`

```

std::string WalFile::WalFilename(TxnTimeStamp max_commit_ts) { return fmt::format("{}.{}", std::string(WAL_FILE_PREFIX), max_commit_ts); }

```

[↑ Back to docs](log_file_impl_cpp_docs.md)

### `max_commit_ts_`

```
//     for (const auto &wal_info : wal_infos) {
//         if (wal_info.max_commit_ts_ <= max_commit_ts) {
//             LOG_INFO(fmt::format("WalMan...
```

[↑ Back to docs](log_file_impl_cpp_docs.md)

### `may`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](log_file_impl_cpp_docs.md)

### `message`

```
    if (!status.ok()) {
        UnrecoverableError(status.message());
    }
```

[↑ Back to docs](log_file_impl_cpp_docs.md)

### `module`

```

module infinity_core:log_file.impl;

```

[↑ Back to docs](log_file_impl_cpp_docs.md)


## N

### `name`

```

namespace infinity {

```

[↑ Back to docs](log_file_impl_cpp_docs.md)

### `namespace`

```

namespace infinity {

```

[↑ Back to docs](log_file_impl_cpp_docs.md)

### `new`

```
    if (!cur_wal_info.has_value()) {
        // this happens when temp wal file is swapped and new wal is not created yet
        LOG_INFO(fmt::format...
```

[↑ Back to docs](log_file_impl_cpp_docs.md)

### `not`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](log_file_impl_cpp_docs.md)

### `npos`

```
            auto dot_pos = filename.rfind('.');
            if (dot_pos == std::string::npos) {
                LOG_WARN(fmt::format("Wal file {} has ...
```

[↑ Back to docs](log_file_impl_cpp_docs.md)

### `nullopt`

```
    if (!VirtualStore::Exists(wal_dir)) {
        return {std::nullopt, std::vector<WalFileInfo>{}};
    }
```

[↑ Back to docs](log_file_impl_cpp_docs.md)


## O

### `Only`

```
//  * @brief Gc the old wal files.
//  * Only delete the wal.log.* files. the wal.log file is current wal file.
//  * Check if the wal.log.* files are...
```

[↑ Back to docs](log_file_impl_cpp_docs.md)

### `obtain`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](log_file_impl_cpp_docs.md)

### `old`

```
// /**
//  * @brief Gc the old wal files.
//  * Only delete the wal.log.* files. the wal.log file is current wal file.
```

[↑ Back to docs](log_file_impl_cpp_docs.md)

### `optional`

```

std::pair<std::optional<TempWalFileInfo>, std::vector<WalFileInfo>> WalFile::ParseWalFilenames(const std::string &wal_dir) {

```

[↑ Back to docs](log_file_impl_cpp_docs.md)

### `org`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](log_file_impl_cpp_docs.md)


## P

### `ParseWalFilenames`

```

std::pair<std::optional<TempWalFileInfo>, std::vector<WalFileInfo>> WalFile::ParseWalFilenames(const std::string &wal_dir) {

```

[↑ Back to docs](log_file_impl_cpp_docs.md)

### `pair`

```

std::pair<std::optional<TempWalFileInfo>, std::vector<WalFileInfo>> WalFile::ParseWalFilenames(const std::string &wal_dir) {

```

[↑ Back to docs](log_file_impl_cpp_docs.md)

### `path`

```
        if (!entry->is_regular_file()) {
            LOG_WARN(fmt::format("Wal file {} is not a regular file", entry->path().string()));
            c...
```

[↑ Back to docs](log_file_impl_cpp_docs.md)

### `path_`

```
//         if (wal_info.max_commit_ts_ <= max_commit_ts) {
//             LOG_INFO(fmt::format("WalManager::Checkpoint delete wal file: {}", wal_info....
```

[↑ Back to docs](log_file_impl_cpp_docs.md)

### `permissions`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](log_file_impl_cpp_docs.md)

### `push_back`

```
            }
            wal_infos.push_back({entry->path().string(), checkpoint_ts});
        }
```

[↑ Back to docs](log_file_impl_cpp_docs.md)


## R

### `RecycleWalFile`

```
//  */
// void WalFile::RecycleWalFile(TxnTimeStamp max_commit_ts, const std::string &wal_dir) {
//     auto [cur_wal_info, wal_infos] = ParseWalFilen...
```

[↑ Back to docs](log_file_impl_cpp_docs.md)

### `regular`

```
    for (const auto &entry : entries) {
        if (!entry->is_regular_file()) {
            LOG_WARN(fmt::format("Wal file {} is not a regular file",...
```

[↑ Back to docs](log_file_impl_cpp_docs.md)

### `required`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](log_file_impl_cpp_docs.md)

### `reserved`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](log_file_impl_cpp_docs.md)

### `return`

```
    if (!VirtualStore::Exists(wal_dir)) {
        return {std::nullopt, std::vector<WalFileInfo>{}};
    }
```

[↑ Back to docs](log_file_impl_cpp_docs.md)

### `rfind`

```
        } else {
            auto dot_pos = filename.rfind('.');
            if (dot_pos == std::string::npos) {
```

[↑ Back to docs](log_file_impl_cpp_docs.md)

### `rights`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](log_file_impl_cpp_docs.md)


## S

### `See`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](log_file_impl_cpp_docs.md)

### `software`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](log_file_impl_cpp_docs.md)

### `specific`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](log_file_impl_cpp_docs.md)

### `status`

```
import :infinity_context;
import :status;

```

[↑ Back to docs](log_file_impl_cpp_docs.md)

### `std`

```

import std;
import third_party;
```

[↑ Back to docs](log_file_impl_cpp_docs.md)

### `stoll`

```
            try {
                checkpoint_ts = std::stoll(filename.substr(dot_pos + 1));
            } catch (...) {
```

[↑ Back to docs](log_file_impl_cpp_docs.md)

### `string`

```

std::pair<std::optional<TempWalFileInfo>, std::vector<WalFileInfo>> WalFile::ParseWalFilenames(const std::string &wal_dir) {

```

[↑ Back to docs](log_file_impl_cpp_docs.md)

### `substr`

```
            try {
                checkpoint_ts = std::stoll(filename.substr(dot_pos + 1));
            } catch (...) {
```

[↑ Back to docs](log_file_impl_cpp_docs.md)

### `swapped`

```
    if (!cur_wal_info.has_value()) {
        // this happens when temp wal file is swapped and new wal is not created yet
        LOG_INFO(fmt::format...
```

[↑ Back to docs](log_file_impl_cpp_docs.md)


## T

### `TempWalFileInfo`

```

std::pair<std::optional<TempWalFileInfo>, std::vector<WalFileInfo>> WalFile::ParseWalFilenames(const std::string &wal_dir) {

```

[↑ Back to docs](log_file_impl_cpp_docs.md)

### `TempWalFilename`

```
        const auto &filename = entry->path().filename().string();
        if (filename == WalFile::TempWalFilename()) {
            if (cur_wal_info.h...
```

[↑ Back to docs](log_file_impl_cpp_docs.md)

### `TxnTimeStamp`

```
            }
            TxnTimeStamp checkpoint_ts;
            try {
```

[↑ Back to docs](log_file_impl_cpp_docs.md)

### `temp`

```
    if (!cur_wal_info.has_value()) {
        // this happens when temp wal file is swapped and new wal is not created yet
        LOG_INFO(fmt::format...
```

[↑ Back to docs](log_file_impl_cpp_docs.md)

### `than`

```
//  * Check if the wal.log.* files are too old.
//  * if * is less than the max_commit_ts, we will delete it.
//  */
```

[↑ Back to docs](log_file_impl_cpp_docs.md)

### `the`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](log_file_impl_cpp_docs.md)

### `third_party`

```
import std;
import third_party;

```

[↑ Back to docs](log_file_impl_cpp_docs.md)

### `this`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](log_file_impl_cpp_docs.md)

### `too`

```
//  * Only delete the wal.log.* files. the wal.log file is current wal file.
//  * Check if the wal.log.* files are too old.
//  * if * is less than t...
```

[↑ Back to docs](log_file_impl_cpp_docs.md)

### `try`

```
    std::vector<WalFileInfo> wal_infos;
    for (const auto &entry : entries) {
        if (!entry->is_regular_file()) {
```

[↑ Back to docs](log_file_impl_cpp_docs.md)


## U

### `Unless`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](log_file_impl_cpp_docs.md)

### `UnrecoverableError`

```
    if (!status.ok()) {
        UnrecoverableError(status.message());
    }
```

[↑ Back to docs](log_file_impl_cpp_docs.md)

### `under`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](log_file_impl_cpp_docs.md)

### `use`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](log_file_impl_cpp_docs.md)


## V

### `Version`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](log_file_impl_cpp_docs.md)

### `VirtualStore`

```

    if (!VirtualStore::Exists(wal_dir)) {
        return {std::nullopt, std::vector<WalFileInfo>{}};
```

[↑ Back to docs](log_file_impl_cpp_docs.md)

### `vector`

```

std::pair<std::optional<TempWalFileInfo>, std::vector<WalFileInfo>> WalFile::ParseWalFilenames(const std::string &wal_dir) {

```

[↑ Back to docs](log_file_impl_cpp_docs.md)

### `virtual_store`

```
import :log_file;
import :virtual_store;
import :infinity_exception;
```

[↑ Back to docs](log_file_impl_cpp_docs.md)

### `void`

```
//  */
// void WalFile::RecycleWalFile(TxnTimeStamp max_commit_ts, const std::string &wal_dir) {
//     auto [cur_wal_info, wal_infos] = ParseWalFilen...
```

[↑ Back to docs](log_file_impl_cpp_docs.md)


## W

### `WAL_FILE_PREFIX`

```
            auto file_prefix = filename.substr(0, dot_pos);
            if (file_prefix != std::string(WAL_FILE_PREFIX)) {
                LOG_WARN(fm...
```

[↑ Back to docs](log_file_impl_cpp_docs.md)

### `WAL_FILE_TEMP_FILE`

```

std::string WalFile::TempWalFilename() { return std::string(WAL_FILE_TEMP_FILE); }

```

[↑ Back to docs](log_file_impl_cpp_docs.md)

### `WARRANTIES`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](log_file_impl_cpp_docs.md)

### `WITHOUT`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](log_file_impl_cpp_docs.md)

### `Wal`

```

std::pair<std::optional<TempWalFileInfo>, std::vector<WalFileInfo>> WalFile::ParseWalFilenames(const std::string &wal_dir) {

```

[↑ Back to docs](log_file_impl_cpp_docs.md)

### `WalFile`

```

std::pair<std::optional<TempWalFileInfo>, std::vector<WalFileInfo>> WalFile::ParseWalFilenames(const std::string &wal_dir) {

```

[↑ Back to docs](log_file_impl_cpp_docs.md)

### `WalFileInfo`

```

std::pair<std::optional<TempWalFileInfo>, std::vector<WalFileInfo>> WalFile::ParseWalFilenames(const std::string &wal_dir) {

```

[↑ Back to docs](log_file_impl_cpp_docs.md)

### `WalFilename`

```

std::pair<std::optional<TempWalFileInfo>, std::vector<WalFileInfo>> WalFile::ParseWalFilenames(const std::string &wal_dir) {

```

[↑ Back to docs](log_file_impl_cpp_docs.md)

### `WalManager`

```
//         if (wal_info.max_commit_ts_ <= max_commit_ts) {
//             LOG_INFO(fmt::format("WalManager::Checkpoint delete wal file: {}", wal_info....
```

[↑ Back to docs](log_file_impl_cpp_docs.md)

### `wal`

```

std::pair<std::optional<TempWalFileInfo>, std::vector<WalFileInfo>> WalFile::ParseWalFilenames(const std::string &wal_dir) {

```

[↑ Back to docs](log_file_impl_cpp_docs.md)

### `wal_dir`

```

std::pair<std::optional<TempWalFileInfo>, std::vector<WalFileInfo>> WalFile::ParseWalFilenames(const std::string &wal_dir) {

```

[↑ Back to docs](log_file_impl_cpp_docs.md)

### `wal_info`

```
    }
    std::optional<TempWalFileInfo> cur_wal_info;
    std::vector<WalFileInfo> wal_infos;
```

[↑ Back to docs](log_file_impl_cpp_docs.md)

### `wal_infos`

```
    std::optional<TempWalFileInfo> cur_wal_info;
    std::vector<WalFileInfo> wal_infos;
    for (const auto &entry : entries) {
```

[↑ Back to docs](log_file_impl_cpp_docs.md)

### `when`

```
    if (!cur_wal_info.has_value()) {
        // this happens when temp wal file is swapped and new wal is not created yet
        LOG_INFO(fmt::format...
```

[↑ Back to docs](log_file_impl_cpp_docs.md)

### `will`

```
//  * Check if the wal.log.* files are too old.
//  * if * is less than the max_commit_ts, we will delete it.
//  */
```

[↑ Back to docs](log_file_impl_cpp_docs.md)

### `with`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](log_file_impl_cpp_docs.md)

### `writing`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](log_file_impl_cpp_docs.md)

### `wrong`

```
            if (dot_pos == std::string::npos) {
                LOG_WARN(fmt::format("Wal file {} has wrong file name", entry->path().string()));
    ...
```

[↑ Back to docs](log_file_impl_cpp_docs.md)

### `www`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](log_file_impl_cpp_docs.md)


## Y

### `You`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](log_file_impl_cpp_docs.md)

### `yet`

```
    if (!cur_wal_info.has_value()) {
        // this happens when temp wal file is swapped and new wal is not created yet
        LOG_INFO(fmt::format...
```

[↑ Back to docs](log_file_impl_cpp_docs.md)

### `you`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](log_file_impl_cpp_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
