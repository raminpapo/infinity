# Keywords Index: snapshot_impl.cpp

**Source:** `src/executor/operator/snapshot/snapshot_impl.cpp`
**Total Keywords:** 139

---


## A

### `ANY`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](snapshot_impl_cpp_docs.md)

### `ATOMIC`

```

    // ATOMIC RENAME - Move entire directory to deleted location
    std::string deleted_path = fmt::format("{}/deleted_{}", snapshot_dir, snapshot_n...
```

[↑ Back to docs](snapshot_impl_cpp_docs.md)

### `All`

```
// Copyright(C) 2024 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](snapshot_impl_cpp_docs.md)

### `Apache`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](snapshot_impl_cpp_docs.md)

### `Atomically`

```

    LOG_INFO(fmt::format("Atomically moved snapshot directory: {} -> {}", snapshot_path, deleted_path));

```

[↑ Back to docs](snapshot_impl_cpp_docs.md)

### `agreed`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](snapshot_impl_cpp_docs.md)

### `all`

```

    LOG_INFO(fmt::format("Atomically moved snapshot directory: {} -> {}", snapshot_path, deleted_path));

```

[↑ Back to docs](snapshot_impl_cpp_docs.md)

### `already`

```
    if (VirtualStore::Exists(deleted_path)) {
        LOG_WARN(fmt::format("Snapshot: {} already deleted", snapshot_name));
        VirtualStore::Remo...
```

[↑ Back to docs](snapshot_impl_cpp_docs.md)

### `and`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](snapshot_impl_cpp_docs.md)

### `apache`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](snapshot_impl_cpp_docs.md)

### `applicable`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](snapshot_impl_cpp_docs.md)

### `auto`

```
//     bool found = false;
//     for (const auto &entry : std::filesystem::directory_iterator(snapshot_dir)) {
//         if (entry.is_directory()) {
```

[↑ Back to docs](snapshot_impl_cpp_docs.md)


## B

### `BASIS`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](snapshot_impl_cpp_docs.md)

### `base`

```
//         } else {
//             // Just the file base name
//             if (entry.path().stem() == snapshot_name) {
```

[↑ Back to docs](snapshot_impl_cpp_docs.md)

### `bool`

```
//     std::string snapshot_dir = query_context->global_config()->SnapshotDir();
//     bool found = false;
//     for (const auto &entry : std::files...
```

[↑ Back to docs](snapshot_impl_cpp_docs.md)


## C

### `CONDITIONS`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](snapshot_impl_cpp_docs.md)

### `Check`

```

    // Check if snapshot directory exists
    if (!VirtualStore::Exists(snapshot_path)) {
```

[↑ Back to docs](snapshot_impl_cpp_docs.md)

### `Copyright`

```
// Copyright(C) 2024 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](snapshot_impl_cpp_docs.md)

### `compliance`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](snapshot_impl_cpp_docs.md)

### `config`

```
import :status;
import :config;
import :virtual_store;
```

[↑ Back to docs](snapshot_impl_cpp_docs.md)

### `const`

```

// Status Snapshot::DropSnapshot(QueryContext *query_context, const std::string &snapshot_name) {

```

[↑ Back to docs](snapshot_impl_cpp_docs.md)

### `contents`

```

    // Remove the entire deleted snapshot directory and all its contents
    LOG_INFO(fmt::format("Removing snapshot directory: {}", deleted_path));
```

[↑ Back to docs](snapshot_impl_cpp_docs.md)

### `copy`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](snapshot_impl_cpp_docs.md)


## D

### `Delete`

```
//                 if (extension == ".json" or extension == ".lz4") {
//                     LOG_INFO(fmt::format("Delete file: {}", entry.path().stri...
```

[↑ Back to docs](snapshot_impl_cpp_docs.md)

### `DeleteFile`

```
//                     LOG_INFO(fmt::format("Delete file: {}", entry.path().string()));
//                     VirtualStore::DeleteFile(entry.path().s...
```

[↑ Back to docs](snapshot_impl_cpp_docs.md)

### `Don`

```
//         if (entry.is_directory()) {
//             // Don't search the directory recursively
//         } else {
```

[↑ Back to docs](snapshot_impl_cpp_docs.md)

### `DropSnapshot`

```

// Status Snapshot::DropSnapshot(QueryContext *query_context, const std::string &snapshot_name) {

```

[↑ Back to docs](snapshot_impl_cpp_docs.md)

### `delete`

```

    // ATOMIC RENAME - Move entire directory to deleted location
    std::string deleted_path = fmt::format("{}/deleted_{}", snapshot_dir, snapshot_n...
```

[↑ Back to docs](snapshot_impl_cpp_docs.md)

### `deleted`

```

    // ATOMIC RENAME - Move entire directory to deleted location
    std::string deleted_path = fmt::format("{}/deleted_{}", snapshot_dir, snapshot_n...
```

[↑ Back to docs](snapshot_impl_cpp_docs.md)

### `deleted_`

```
    // ATOMIC RENAME - Move entire directory to deleted location
    std::string deleted_path = fmt::format("{}/deleted_{}", snapshot_dir, snapshot_na...
```

[↑ Back to docs](snapshot_impl_cpp_docs.md)

### `deleted_path`

```
    // ATOMIC RENAME - Move entire directory to deleted location
    std::string deleted_path = fmt::format("{}/deleted_{}", snapshot_dir, snapshot_na...
```

[↑ Back to docs](snapshot_impl_cpp_docs.md)

### `directory`

```
//     bool found = false;
//     for (const auto &entry : std::filesystem::directory_iterator(snapshot_dir)) {
//         if (entry.is_directory()) {
```

[↑ Back to docs](snapshot_impl_cpp_docs.md)

### `directory_iterator`

```
//     bool found = false;
//     for (const auto &entry : std::filesystem::directory_iterator(snapshot_dir)) {
//         if (entry.is_directory()) {
```

[↑ Back to docs](snapshot_impl_cpp_docs.md)

### `distributed`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](snapshot_impl_cpp_docs.md)


## E

### `Exists`

```
    // Check if snapshot directory exists
    if (!VirtualStore::Exists(snapshot_path)) {
        return Status::NotFound(fmt::format("Snapshot: {} no...
```

[↑ Back to docs](snapshot_impl_cpp_docs.md)

### `either`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](snapshot_impl_cpp_docs.md)

### `else`

```
//             // Don't search the directory recursively
//         } else {
//             // Just the file base name
```

[↑ Back to docs](snapshot_impl_cpp_docs.md)

### `entire`

```

    // ATOMIC RENAME - Move entire directory to deleted location
    std::string deleted_path = fmt::format("{}/deleted_{}", snapshot_dir, snapshot_n...
```

[↑ Back to docs](snapshot_impl_cpp_docs.md)

### `entry`

```
//     bool found = false;
//     for (const auto &entry : std::filesystem::directory_iterator(snapshot_dir)) {
//         if (entry.is_directory()) {
```

[↑ Back to docs](snapshot_impl_cpp_docs.md)

### `except`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](snapshot_impl_cpp_docs.md)

### `exists`

```

    // Check if snapshot directory exists
    if (!VirtualStore::Exists(snapshot_path)) {
```

[↑ Back to docs](snapshot_impl_cpp_docs.md)

### `express`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](snapshot_impl_cpp_docs.md)

### `extension`

```
//             if (entry.path().stem() == snapshot_name) {
//                 std::string extension = entry.path().extension();
//                 if ...
```

[↑ Back to docs](snapshot_impl_cpp_docs.md)


## F

### `Failed`

```
    if (!rename_status.ok()) {
        return Status::IOError(fmt::format("Failed to delete snapshot: {}", rename_status.message()));
    }
```

[↑ Back to docs](snapshot_impl_cpp_docs.md)

### `false`

```
//     std::string snapshot_dir = query_context->global_config()->SnapshotDir();
//     bool found = false;
//     for (const auto &entry : std::files...
```

[↑ Back to docs](snapshot_impl_cpp_docs.md)

### `file`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](snapshot_impl_cpp_docs.md)

### `filename`

```
//             } else {
//                 std::string filename = entry.path().filename();
//                 LOG_WARN(fmt::format("Invalid snapshot f...
```

[↑ Back to docs](snapshot_impl_cpp_docs.md)

### `filesystem`

```
//     bool found = false;
//     for (const auto &entry : std::filesystem::directory_iterator(snapshot_dir)) {
//         if (entry.is_directory()) {
```

[↑ Back to docs](snapshot_impl_cpp_docs.md)

### `fmt`

```
//                 if (extension == ".json" or extension == ".lz4") {
//                     LOG_INFO(fmt::format("Delete file: {}", entry.path().stri...
```

[↑ Back to docs](snapshot_impl_cpp_docs.md)

### `for`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](snapshot_impl_cpp_docs.md)

### `format`

```
//                 if (extension == ".json" or extension == ".lz4") {
//                     LOG_INFO(fmt::format("Delete file: {}", entry.path().stri...
```

[↑ Back to docs](snapshot_impl_cpp_docs.md)

### `found`

```
//     std::string snapshot_dir = query_context->global_config()->SnapshotDir();
//     bool found = false;
//     for (const auto &entry : std::files...
```

[↑ Back to docs](snapshot_impl_cpp_docs.md)


## G

### `global_config`

```

//     std::string snapshot_dir = query_context->global_config()->SnapshotDir();
//     bool found = false;
```

[↑ Back to docs](snapshot_impl_cpp_docs.md)

### `governing`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](snapshot_impl_cpp_docs.md)


## H

### `https`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](snapshot_impl_cpp_docs.md)


## I

### `IOError`

```
    if (!rename_status.ok()) {
        return Status::IOError(fmt::format("Failed to delete snapshot: {}", rename_status.message()));
    }
```

[↑ Back to docs](snapshot_impl_cpp_docs.md)

### `Inc`

```
// Copyright(C) 2024 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](snapshot_impl_cpp_docs.md)

### `InfiniFlow`

```
// Copyright(C) 2024 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](snapshot_impl_cpp_docs.md)

### `Invalid`

```
//                 std::string filename = entry.path().filename();
//                 LOG_WARN(fmt::format("Invalid snapshot file name: {}", filename)...
```

[↑ Back to docs](snapshot_impl_cpp_docs.md)

### `impl`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](snapshot_impl_cpp_docs.md)

### `implied`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](snapshot_impl_cpp_docs.md)

### `import`

```

import :snapshot;
import :query_context;
```

[↑ Back to docs](snapshot_impl_cpp_docs.md)

### `infinity`

```

module infinity_core:snapshot.impl;

```

[↑ Back to docs](snapshot_impl_cpp_docs.md)

### `infinity_core`

```

module infinity_core:snapshot.impl;

```

[↑ Back to docs](snapshot_impl_cpp_docs.md)

### `is_directory`

```
//     for (const auto &entry : std::filesystem::directory_iterator(snapshot_dir)) {
//         if (entry.is_directory()) {
//             // Don't se...
```

[↑ Back to docs](snapshot_impl_cpp_docs.md)

### `its`

```

    // Remove the entire deleted snapshot directory and all its contents
    LOG_INFO(fmt::format("Removing snapshot directory: {}", deleted_path));
```

[↑ Back to docs](snapshot_impl_cpp_docs.md)


## J

### `Just`

```
//         } else {
//             // Just the file base name
//             if (entry.path().stem() == snapshot_name) {
```

[↑ Back to docs](snapshot_impl_cpp_docs.md)

### `json`

```
//                 std::string extension = entry.path().extension();
//                 if (extension == ".json" or extension == ".lz4") {
//         ...
```

[↑ Back to docs](snapshot_impl_cpp_docs.md)


## K

### `KIND`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](snapshot_impl_cpp_docs.md)


## L

### `LICENSE`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](snapshot_impl_cpp_docs.md)

### `LOG_INFO`

```
//                 if (extension == ".json" or extension == ".lz4") {
//                     LOG_INFO(fmt::format("Delete file: {}", entry.path().stri...
```

[↑ Back to docs](snapshot_impl_cpp_docs.md)

### `LOG_WARN`

```
//                 std::string filename = entry.path().filename();
//                 LOG_WARN(fmt::format("Invalid snapshot file name: {}", filename)...
```

[↑ Back to docs](snapshot_impl_cpp_docs.md)

### `License`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](snapshot_impl_cpp_docs.md)

### `Licensed`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](snapshot_impl_cpp_docs.md)

### `language`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](snapshot_impl_cpp_docs.md)

### `law`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](snapshot_impl_cpp_docs.md)

### `licenses`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](snapshot_impl_cpp_docs.md)

### `limitations`

```
// See the License for the specific language governing permissions and
// limitations under the License.

```

[↑ Back to docs](snapshot_impl_cpp_docs.md)

### `location`

```

    // ATOMIC RENAME - Move entire directory to deleted location
    std::string deleted_path = fmt::format("{}/deleted_{}", snapshot_dir, snapshot_n...
```

[↑ Back to docs](snapshot_impl_cpp_docs.md)

### `logger`

```
import :virtual_store;
import :logger;

```

[↑ Back to docs](snapshot_impl_cpp_docs.md)

### `lz4`

```
//                 std::string extension = entry.path().extension();
//                 if (extension == ".json" or extension == ".lz4") {
//         ...
```

[↑ Back to docs](snapshot_impl_cpp_docs.md)


## M

### `Move`

```

    // ATOMIC RENAME - Move entire directory to deleted location
    std::string deleted_path = fmt::format("{}/deleted_{}", snapshot_dir, snapshot_n...
```

[↑ Back to docs](snapshot_impl_cpp_docs.md)

### `may`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](snapshot_impl_cpp_docs.md)

### `message`

```
    if (!rename_status.ok()) {
        return Status::IOError(fmt::format("Failed to delete snapshot: {}", rename_status.message()));
    }
```

[↑ Back to docs](snapshot_impl_cpp_docs.md)

### `module`

```

module infinity_core:snapshot.impl;

```

[↑ Back to docs](snapshot_impl_cpp_docs.md)

### `moved`

```

    LOG_INFO(fmt::format("Atomically moved snapshot directory: {} -> {}", snapshot_path, deleted_path));

```

[↑ Back to docs](snapshot_impl_cpp_docs.md)


## N

### `NotFound`

```
//     if (!found) {
//         return Status::NotFound(fmt::format("Snapshot: {} not found", snapshot_name));
//     }
```

[↑ Back to docs](snapshot_impl_cpp_docs.md)

### `name`

```

namespace infinity {

```

[↑ Back to docs](snapshot_impl_cpp_docs.md)

### `namespace`

```

namespace infinity {

```

[↑ Back to docs](snapshot_impl_cpp_docs.md)

### `not`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](snapshot_impl_cpp_docs.md)


## O

### `obtain`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](snapshot_impl_cpp_docs.md)

### `org`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](snapshot_impl_cpp_docs.md)


## P

### `path`

```
//             // Just the file base name
//             if (entry.path().stem() == snapshot_name) {
//                 std::string extension = entry....
```

[↑ Back to docs](snapshot_impl_cpp_docs.md)

### `permissions`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](snapshot_impl_cpp_docs.md)


## Q

### `QueryContext`

```

// Status Snapshot::DropSnapshot(QueryContext *query_context, const std::string &snapshot_name) {

```

[↑ Back to docs](snapshot_impl_cpp_docs.md)

### `query_context`

```
import :snapshot;
import :query_context;
import :status;
```

[↑ Back to docs](snapshot_impl_cpp_docs.md)


## R

### `RENAME`

```

    // ATOMIC RENAME - Move entire directory to deleted location
    std::string deleted_path = fmt::format("{}/deleted_{}", snapshot_dir, snapshot_n...
```

[↑ Back to docs](snapshot_impl_cpp_docs.md)

### `Remove`

```
        LOG_WARN(fmt::format("Snapshot: {} already deleted", snapshot_name));
        VirtualStore::RemoveDirectory(deleted_path);
    }
```

[↑ Back to docs](snapshot_impl_cpp_docs.md)

### `RemoveDirectory`

```
        LOG_WARN(fmt::format("Snapshot: {} already deleted", snapshot_name));
        VirtualStore::RemoveDirectory(deleted_path);
    }
```

[↑ Back to docs](snapshot_impl_cpp_docs.md)

### `Removing`

```
    // Remove the entire deleted snapshot directory and all its contents
    LOG_INFO(fmt::format("Removing snapshot directory: {}", deleted_path));
 ...
```

[↑ Back to docs](snapshot_impl_cpp_docs.md)

### `Rename`

```
    }
    Status rename_status = VirtualStore::Rename(snapshot_path, deleted_path);

```

[↑ Back to docs](snapshot_impl_cpp_docs.md)

### `recursively`

```
//         if (entry.is_directory()) {
//             // Don't search the directory recursively
//         } else {
```

[↑ Back to docs](snapshot_impl_cpp_docs.md)

### `rename_status`

```
    }
    Status rename_status = VirtualStore::Rename(snapshot_path, deleted_path);

```

[↑ Back to docs](snapshot_impl_cpp_docs.md)

### `required`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](snapshot_impl_cpp_docs.md)

### `reserved`

```
// Copyright(C) 2024 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](snapshot_impl_cpp_docs.md)

### `return`

```
//     if (!found) {
//         return Status::NotFound(fmt::format("Snapshot: {} not found", snapshot_name));
//     }
```

[↑ Back to docs](snapshot_impl_cpp_docs.md)

### `rights`

```
// Copyright(C) 2024 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](snapshot_impl_cpp_docs.md)


## S

### `See`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](snapshot_impl_cpp_docs.md)

### `Snapshot`

```

// Status Snapshot::DropSnapshot(QueryContext *query_context, const std::string &snapshot_name) {

```

[↑ Back to docs](snapshot_impl_cpp_docs.md)

### `SnapshotDir`

```

//     std::string snapshot_dir = query_context->global_config()->SnapshotDir();
//     bool found = false;
```

[↑ Back to docs](snapshot_impl_cpp_docs.md)

### `Status`

```

// Status Snapshot::DropSnapshot(QueryContext *query_context, const std::string &snapshot_name) {

```

[↑ Back to docs](snapshot_impl_cpp_docs.md)

### `search`

```
//         if (entry.is_directory()) {
//             // Don't search the directory recursively
//         } else {
```

[↑ Back to docs](snapshot_impl_cpp_docs.md)

### `snapshot`

```

module infinity_core:snapshot.impl;

```

[↑ Back to docs](snapshot_impl_cpp_docs.md)

### `snapshot_dir`

```

//     std::string snapshot_dir = query_context->global_config()->SnapshotDir();
//     bool found = false;
```

[↑ Back to docs](snapshot_impl_cpp_docs.md)

### `snapshot_name`

```

// Status Snapshot::DropSnapshot(QueryContext *query_context, const std::string &snapshot_name) {

```

[↑ Back to docs](snapshot_impl_cpp_docs.md)

### `snapshot_path`

```
    std::string snapshot_dir = query_context->global_config()->SnapshotDir();
    std::string snapshot_path = fmt::format("{}/{}", snapshot_dir, snaps...
```

[↑ Back to docs](snapshot_impl_cpp_docs.md)

### `software`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](snapshot_impl_cpp_docs.md)

### `specific`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](snapshot_impl_cpp_docs.md)

### `status`

```
import :query_context;
import :status;
import :config;
```

[↑ Back to docs](snapshot_impl_cpp_docs.md)

### `std`

```

import std;
import third_party;
```

[↑ Back to docs](snapshot_impl_cpp_docs.md)

### `stem`

```
//     bool found = false;
//     for (const auto &entry : std::filesystem::directory_iterator(snapshot_dir)) {
//         if (entry.is_directory()) {
```

[↑ Back to docs](snapshot_impl_cpp_docs.md)

### `string`

```

// Status Snapshot::DropSnapshot(QueryContext *query_context, const std::string &snapshot_name) {

```

[↑ Back to docs](snapshot_impl_cpp_docs.md)


## T

### `the`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](snapshot_impl_cpp_docs.md)

### `third_party`

```
import std;
import third_party;

```

[↑ Back to docs](snapshot_impl_cpp_docs.md)

### `this`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](snapshot_impl_cpp_docs.md)

### `true`

```
//                     VirtualStore::DeleteFile(entry.path().string());
//                     found = true;
//                 }
```

[↑ Back to docs](snapshot_impl_cpp_docs.md)


## U

### `Unless`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](snapshot_impl_cpp_docs.md)

### `under`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](snapshot_impl_cpp_docs.md)

### `use`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](snapshot_impl_cpp_docs.md)


## V

### `Version`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](snapshot_impl_cpp_docs.md)

### `VirtualStore`

```
//                     LOG_INFO(fmt::format("Delete file: {}", entry.path().string()));
//                     VirtualStore::DeleteFile(entry.path().s...
```

[↑ Back to docs](snapshot_impl_cpp_docs.md)

### `virtual_store`

```
import :config;
import :virtual_store;
import :logger;
```

[↑ Back to docs](snapshot_impl_cpp_docs.md)


## W

### `WARRANTIES`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](snapshot_impl_cpp_docs.md)

### `WITHOUT`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](snapshot_impl_cpp_docs.md)

### `with`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](snapshot_impl_cpp_docs.md)

### `writing`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](snapshot_impl_cpp_docs.md)

### `www`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](snapshot_impl_cpp_docs.md)


## Y

### `You`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](snapshot_impl_cpp_docs.md)

### `you`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](snapshot_impl_cpp_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
