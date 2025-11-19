# Keywords Index: options_impl.cpp

**Source:** `src/main/options_impl.cpp`
**Total Keywords:** 192

---


## A

### `ANY`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](options_impl_cpp_docs.md)

### `AddOption`

```

Status GlobalOptions::AddOption(std::unique_ptr<BaseOption> option) {
    GlobalOptionIndex global_option_index = GetOptionIndex(option->name_);
```

[↑ Back to docs](options_impl_cpp_docs.md)

### `All`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](options_impl_cpp_docs.md)

### `Apache`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](options_impl_cpp_docs.md)

### `Attempt`

```
    if (global_option_index == GlobalOptionIndex::kInvalid) {
        return Status::InvalidConfig(fmt::format("Attempt to insert option: {}, which is...
```

[↑ Back to docs](options_impl_cpp_docs.md)

### `add`

```
    if (options_[option_index].get() != nullptr) {
        return Status::InvalidConfig(fmt::format("Attempt to add an existed option", option->name_)...
```

[↑ Back to docs](options_impl_cpp_docs.md)

### `agreed`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](options_impl_cpp_docs.md)

### `and`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](options_impl_cpp_docs.md)

### `apache`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](options_impl_cpp_docs.md)

### `applicable`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](options_impl_cpp_docs.md)

### `auto`

```
GlobalOptionIndex GlobalOptions::GetOptionIndex(const std::string &option_name) const {
    auto iter = name2index_.find(option_name);
    if (iter ==...
```

[↑ Back to docs](options_impl_cpp_docs.md)


## B

### `BASIS`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](options_impl_cpp_docs.md)

### `BOTTOM_EXECUTOR_WORKER_OPTION_NAME`

```
    name2index_[std::string(FULLTEXT_INDEX_BUILDING_WORKER_OPTION_NAME)] = GlobalOptionIndex::kFulltextIndexBuildingWorker;
    name2index_[std::strin...
```

[↑ Back to docs](options_impl_cpp_docs.md)

### `BUFFER_MANAGER_SIZE_OPTION_NAME`

```

    name2index_[std::string(BUFFER_MANAGER_SIZE_OPTION_NAME)] = GlobalOptionIndex::kBufferManagerSize;
    name2index_[std::string(LRU_NUM_OPTION_NAM...
```

[↑ Back to docs](options_impl_cpp_docs.md)

### `BaseOption`

```

Status GlobalOptions::AddOption(std::unique_ptr<BaseOption> option) {
    GlobalOptionIndex global_option_index = GetOptionIndex(option->name_);
```

[↑ Back to docs](options_impl_cpp_docs.md)

### `BaseOptionDataType`

```
    BaseOption *base_option = GetOptionByIndex(option_index);
    if (base_option->data_type_ != BaseOptionDataType::kString) {
        UnrecoverableE...
```

[↑ Back to docs](options_impl_cpp_docs.md)

### `BooleanOption`

```
    }
    BooleanOption *boolean_option = static_cast<BooleanOption *>(base_option);
    return boolean_option->value_;
```

[↑ Back to docs](options_impl_cpp_docs.md)

### `base_option`

```
std::string GlobalOptions::GetStringValue(GlobalOptionIndex option_index) {
    BaseOption *base_option = GetOptionByIndex(option_index);
    if (base...
```

[↑ Back to docs](options_impl_cpp_docs.md)

### `bool`

```

bool GlobalOptions::GetBoolValue(GlobalOptionIndex option_index) {
    BaseOption *base_option = GetOptionByIndex(option_index);
```

[↑ Back to docs](options_impl_cpp_docs.md)

### `boolean_option`

```
    }
    BooleanOption *boolean_option = static_cast<BooleanOption *>(base_option);
    return boolean_option->value_;
```

[↑ Back to docs](options_impl_cpp_docs.md)


## C

### `CACHE_RESULT_CAPACITY_OPTION_NAME`

```
    name2index_[std::string(RESULT_CACHE_OPTION_NAME)] = GlobalOptionIndex::kResultCache;
    name2index_[std::string(CACHE_RESULT_CAPACITY_OPTION_NAM...
```

[↑ Back to docs](options_impl_cpp_docs.md)

### `CATALOG_DIR_OPTION_NAME`

```
    name2index_[std::string(DATA_DIR_OPTION_NAME)] = GlobalOptionIndex::kDataDir;
    name2index_[std::string(CATALOG_DIR_OPTION_NAME)] = GlobalOption...
```

[↑ Back to docs](options_impl_cpp_docs.md)

### `CHECKPOINT_INTERVAL_OPTION_NAME`

```
    name2index_[std::string(WAL_COMPACT_THRESHOLD_OPTION_NAME)] = GlobalOptionIndex::kWALCompactThreshold;
    name2index_[std::string(CHECKPOINT_INTE...
```

[↑ Back to docs](options_impl_cpp_docs.md)

### `CLEANUP_INTERVAL_OPTION_NAME`

```
    name2index_[std::string(SNAPSHOT_DIR_OPTION_NAME)] = GlobalOptionIndex::kSnapshotDir;
    name2index_[std::string(CLEANUP_INTERVAL_OPTION_NAME)] =...
```

[↑ Back to docs](options_impl_cpp_docs.md)

### `CLIENT_PORT_OPTION_NAME`

```
    name2index_[std::string(HTTP_PORT_OPTION_NAME)] = GlobalOptionIndex::kHTTPPort;
    name2index_[std::string(CLIENT_PORT_OPTION_NAME)] = GlobalOpti...
```

[↑ Back to docs](options_impl_cpp_docs.md)

### `COMPACT_INTERVAL_OPTION_NAME`

```
    name2index_[std::string(CLEANUP_INTERVAL_OPTION_NAME)] = GlobalOptionIndex::kCleanupInterval;
    name2index_[std::string(COMPACT_INTERVAL_OPTION_...
```

[↑ Back to docs](options_impl_cpp_docs.md)

### `CONDITIONS`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](options_impl_cpp_docs.md)

### `CONNECTION_POOL_SIZE_OPTION_NAME`

```
    name2index_[std::string(CLIENT_PORT_OPTION_NAME)] = GlobalOptionIndex::kClientPort;
    name2index_[std::string(CONNECTION_POOL_SIZE_OPTION_NAME)]...
```

[↑ Back to docs](options_impl_cpp_docs.md)

### `CPU_LIMIT_OPTION_NAME`

```
    name2index_[std::string(TIME_ZONE_BIAS_OPTION_NAME)] = GlobalOptionIndex::kTimeZoneBias;
    name2index_[std::string(CPU_LIMIT_OPTION_NAME)] = Glo...
```

[↑ Back to docs](options_impl_cpp_docs.md)

### `Copyright`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](options_impl_cpp_docs.md)

### `compliance`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](options_impl_cpp_docs.md)

### `const`

```

GlobalOptionIndex GlobalOptions::GetOptionIndex(const std::string &option_name) const {
    auto iter = name2index_.find(option_name);
```

[↑ Back to docs](options_impl_cpp_docs.md)

### `copy`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](options_impl_cpp_docs.md)


## D

### `DATA_DIR_OPTION_NAME`

```

    name2index_[std::string(DATA_DIR_OPTION_NAME)] = GlobalOptionIndex::kDataDir;
    name2index_[std::string(CATALOG_DIR_OPTION_NAME)] = GlobalOptio...
```

[↑ Back to docs](options_impl_cpp_docs.md)

### `DENSE_INDEX_BUILDING_WORKER_OPTION_NAME`

```

    name2index_[std::string(DENSE_INDEX_BUILDING_WORKER_OPTION_NAME)] = GlobalOptionIndex::kDenseIndexBuildingWorker;
    name2index_[std::string(SPA...
```

[↑ Back to docs](options_impl_cpp_docs.md)

### `data`

```
    BaseOption *base_option = GetOptionByIndex(option_index);
    if (base_option->data_type_ != BaseOptionDataType::kString) {
        UnrecoverableE...
```

[↑ Back to docs](options_impl_cpp_docs.md)

### `data_type_`

```
    BaseOption *base_option = GetOptionByIndex(option_index);
    if (base_option->data_type_ != BaseOptionDataType::kString) {
        UnrecoverableE...
```

[↑ Back to docs](options_impl_cpp_docs.md)

### `default_values`

```
import :options;
import :default_values;
import :infinity_exception;
```

[↑ Back to docs](options_impl_cpp_docs.md)

### `distributed`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](options_impl_cpp_docs.md)

### `doesn`

```
    if (iter == name2index_.end()) {
        return {nullptr, Status::InvalidConfig(fmt::format("Attempt to get option: {} which doesn't exist.", opti...
```

[↑ Back to docs](options_impl_cpp_docs.md)


## E

### `either`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](options_impl_cpp_docs.md)

### `end`

```
    name2index_[std::string(PEER_RECV_TIMEOUT_OPTION_NAME)] = GlobalOptionIndex::kPeerRecvTimeout;
    name2index_[std::string(PEER_SEND_TIMEOUT_OPTIO...
```

[↑ Back to docs](options_impl_cpp_docs.md)

### `except`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](options_impl_cpp_docs.md)

### `exist`

```
    if (options_[option_index].get() != nullptr) {
        return Status::InvalidConfig(fmt::format("Attempt to add an existed option", option->name_)...
```

[↑ Back to docs](options_impl_cpp_docs.md)

### `existed`

```
    if (options_[option_index].get() != nullptr) {
        return Status::InvalidConfig(fmt::format("Attempt to add an existed option", option->name_)...
```

[↑ Back to docs](options_impl_cpp_docs.md)

### `express`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](options_impl_cpp_docs.md)


## F

### `FULLTEXT_INDEX_BUILDING_WORKER_OPTION_NAME`

```
    name2index_[std::string(SPARSE_INDEX_BUILDING_WORKER_OPTION_NAME)] = GlobalOptionIndex::kSparseIndexBuildingWorker;
    name2index_[std::string(FU...
```

[↑ Back to docs](options_impl_cpp_docs.md)

### `fetch`

```
    if (base_option->data_type_ != BaseOptionDataType::kString) {
        UnrecoverableError("Attempt to fetch string value from non-string data type ...
```

[↑ Back to docs](options_impl_cpp_docs.md)

### `file`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](options_impl_cpp_docs.md)

### `find`

```
GlobalOptionIndex GlobalOptions::GetOptionIndex(const std::string &option_name) const {
    auto iter = name2index_.find(option_name);
    if (iter ==...
```

[↑ Back to docs](options_impl_cpp_docs.md)

### `fmt`

```
    if (global_option_index == GlobalOptionIndex::kInvalid) {
        return Status::InvalidConfig(fmt::format("Attempt to insert option: {}, which is...
```

[↑ Back to docs](options_impl_cpp_docs.md)

### `for`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](options_impl_cpp_docs.md)

### `format`

```
    if (global_option_index == GlobalOptionIndex::kInvalid) {
        return Status::InvalidConfig(fmt::format("Attempt to insert option: {}, which is...
```

[↑ Back to docs](options_impl_cpp_docs.md)

### `from`

```
    if (base_option->data_type_ != BaseOptionDataType::kString) {
        UnrecoverableError("Attempt to fetch string value from non-string data type ...
```

[↑ Back to docs](options_impl_cpp_docs.md)


## G

### `GetBoolValue`

```

bool GlobalOptions::GetBoolValue(GlobalOptionIndex option_index) {
    BaseOption *base_option = GetOptionByIndex(option_index);
```

[↑ Back to docs](options_impl_cpp_docs.md)

### `GetIntegerValue`

```

i64 GlobalOptions::GetIntegerValue(GlobalOptionIndex option_index) {
    BaseOption *base_option = GetOptionByIndex(option_index);
```

[↑ Back to docs](options_impl_cpp_docs.md)

### `GetOptionByIndex`

```

BaseOption *GlobalOptions::GetOptionByIndex(GlobalOptionIndex global_option_index) {
    size_t option_index = static_cast<size_t>(global_option_inde...
```

[↑ Back to docs](options_impl_cpp_docs.md)

### `GetOptionByName`

```

std::tuple<BaseOption *, Status> GlobalOptions::GetOptionByName(const std::string &option_name) {
    auto iter = name2index_.find(option_name);
```

[↑ Back to docs](options_impl_cpp_docs.md)

### `GetOptionIndex`

```
Status GlobalOptions::AddOption(std::unique_ptr<BaseOption> option) {
    GlobalOptionIndex global_option_index = GetOptionIndex(option->name_);
    i...
```

[↑ Back to docs](options_impl_cpp_docs.md)

### `GetStringValue`

```

std::string GlobalOptions::GetStringValue(GlobalOptionIndex option_index) {
    BaseOption *base_option = GetOptionByIndex(option_index);
```

[↑ Back to docs](options_impl_cpp_docs.md)

### `GlobalOptionIndex`

```
GlobalOptions::GlobalOptions() {
    i32 invalid_option_index = static_cast<i32>(GlobalOptionIndex::kInvalid);
    options_.resize(invalid_option_inde...
```

[↑ Back to docs](options_impl_cpp_docs.md)

### `GlobalOptions`

```

GlobalOptions::GlobalOptions() {
    i32 invalid_option_index = static_cast<i32>(GlobalOptionIndex::kInvalid);
```

[↑ Back to docs](options_impl_cpp_docs.md)

### `get`

```

    if (options_[option_index].get() != nullptr) {
        return Status::InvalidConfig(fmt::format("Attempt to add an existed option", option->name_...
```

[↑ Back to docs](options_impl_cpp_docs.md)

### `global_option_index`

```
Status GlobalOptions::AddOption(std::unique_ptr<BaseOption> option) {
    GlobalOptionIndex global_option_index = GetOptionIndex(option->name_);
    i...
```

[↑ Back to docs](options_impl_cpp_docs.md)

### `governing`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](options_impl_cpp_docs.md)


## H

### `HTTP_PORT_OPTION_NAME`

```
    name2index_[std::string(POSTGRES_PORT_OPTION_NAME)] = GlobalOptionIndex::kPostgresPort;
    name2index_[std::string(HTTP_PORT_OPTION_NAME)] = Glob...
```

[↑ Back to docs](options_impl_cpp_docs.md)

### `https`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](options_impl_cpp_docs.md)


## I

### `Inc`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](options_impl_cpp_docs.md)

### `InfiniFlow`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](options_impl_cpp_docs.md)

### `IntegerOption`

```
    }
    IntegerOption *integer_option = static_cast<IntegerOption *>(base_option);
    return integer_option->value_;
```

[↑ Back to docs](options_impl_cpp_docs.md)

### `InvalidConfig`

```
    if (global_option_index == GlobalOptionIndex::kInvalid) {
        return Status::InvalidConfig(fmt::format("Attempt to insert option: {}, which is...
```

[↑ Back to docs](options_impl_cpp_docs.md)

### `i32`

```
GlobalOptions::GlobalOptions() {
    i32 invalid_option_index = static_cast<i32>(GlobalOptionIndex::kInvalid);
    options_.resize(invalid_option_inde...
```

[↑ Back to docs](options_impl_cpp_docs.md)

### `i64`

```

i64 GlobalOptions::GetIntegerValue(GlobalOptionIndex option_index) {
    BaseOption *base_option = GetOptionByIndex(option_index);
```

[↑ Back to docs](options_impl_cpp_docs.md)

### `impl`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](options_impl_cpp_docs.md)

### `implied`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](options_impl_cpp_docs.md)

### `import`

```

import :options;
import :default_values;
```

[↑ Back to docs](options_impl_cpp_docs.md)

### `index`

```
GlobalOptions::GlobalOptions() {
    i32 invalid_option_index = static_cast<i32>(GlobalOptionIndex::kInvalid);
    options_.resize(invalid_option_inde...
```

[↑ Back to docs](options_impl_cpp_docs.md)

### `infinity`

```

module infinity_core:options.impl;

```

[↑ Back to docs](options_impl_cpp_docs.md)

### `infinity_core`

```

module infinity_core:options.impl;

```

[↑ Back to docs](options_impl_cpp_docs.md)

### `infinity_exception`

```
import :default_values;
import :infinity_exception;

```

[↑ Back to docs](options_impl_cpp_docs.md)

### `insert`

```
    if (global_option_index == GlobalOptionIndex::kInvalid) {
        return Status::InvalidConfig(fmt::format("Attempt to insert option: {}, which is...
```

[↑ Back to docs](options_impl_cpp_docs.md)

### `integer`

```
    if (base_option->data_type_ != BaseOptionDataType::kInteger) {
        UnrecoverableError("Attempt to fetch integer value from non-integer data ty...
```

[↑ Back to docs](options_impl_cpp_docs.md)

### `integer_option`

```
    }
    IntegerOption *integer_option = static_cast<IntegerOption *>(base_option);
    return integer_option->value_;
```

[↑ Back to docs](options_impl_cpp_docs.md)

### `invalid_option_index`

```
GlobalOptions::GlobalOptions() {
    i32 invalid_option_index = static_cast<i32>(GlobalOptionIndex::kInvalid);
    options_.resize(invalid_option_inde...
```

[↑ Back to docs](options_impl_cpp_docs.md)

### `isn`

```
    if (global_option_index == GlobalOptionIndex::kInvalid) {
        return Status::InvalidConfig(fmt::format("Attempt to insert option: {}, which is...
```

[↑ Back to docs](options_impl_cpp_docs.md)

### `iter`

```
GlobalOptionIndex GlobalOptions::GetOptionIndex(const std::string &option_name) const {
    auto iter = name2index_.find(option_name);
    if (iter ==...
```

[↑ Back to docs](options_impl_cpp_docs.md)


## K

### `KIND`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](options_impl_cpp_docs.md)


## L

### `LICENSE`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](options_impl_cpp_docs.md)

### `LOG_DIR_OPTION_NAME`

```

    name2index_[std::string(LOG_DIR_OPTION_NAME)] = GlobalOptionIndex::kLogDir;
    name2index_[std::string(LOG_TO_STDOUT_OPTION_NAME)] = GlobalOptio...
```

[↑ Back to docs](options_impl_cpp_docs.md)

### `LOG_FILENAME_OPTION_NAME`

```
    name2index_[std::string(PEER_SERVER_CONNECTION_POOL_SIZE_OPTION_NAME)] = GlobalOptionIndex::kPeerServerConnectionPoolSize;
    name2index_[std::st...
```

[↑ Back to docs](options_impl_cpp_docs.md)

### `LOG_FILE_MAX_SIZE_OPTION_NAME`

```
    name2index_[std::string(LOG_TO_STDOUT_OPTION_NAME)] = GlobalOptionIndex::kLogToStdout;
    name2index_[std::string(LOG_FILE_MAX_SIZE_OPTION_NAME)]...
```

[↑ Back to docs](options_impl_cpp_docs.md)

### `LOG_FILE_ROTATE_COUNT_OPTION_NAME`

```
    name2index_[std::string(LOG_FILE_MAX_SIZE_OPTION_NAME)] = GlobalOptionIndex::kLogFileMaxSize;
    name2index_[std::string(LOG_FILE_ROTATE_COUNT_OP...
```

[↑ Back to docs](options_impl_cpp_docs.md)

### `LOG_LEVEL_OPTION_NAME`

```
    name2index_[std::string(LOG_FILE_ROTATE_COUNT_OPTION_NAME)] = GlobalOptionIndex::kLogFileRotateCount;
    name2index_[std::string(LOG_LEVEL_OPTION...
```

[↑ Back to docs](options_impl_cpp_docs.md)

### `LOG_TO_STDOUT_OPTION_NAME`

```
    name2index_[std::string(LOG_DIR_OPTION_NAME)] = GlobalOptionIndex::kLogDir;
    name2index_[std::string(LOG_TO_STDOUT_OPTION_NAME)] = GlobalOption...
```

[↑ Back to docs](options_impl_cpp_docs.md)

### `LRU_NUM_OPTION_NAME`

```
    name2index_[std::string(BUFFER_MANAGER_SIZE_OPTION_NAME)] = GlobalOptionIndex::kBufferManagerSize;
    name2index_[std::string(LRU_NUM_OPTION_NAME...
```

[↑ Back to docs](options_impl_cpp_docs.md)

### `License`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](options_impl_cpp_docs.md)

### `Licensed`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](options_impl_cpp_docs.md)

### `language`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](options_impl_cpp_docs.md)

### `law`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](options_impl_cpp_docs.md)

### `licenses`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](options_impl_cpp_docs.md)

### `limitations`

```
// See the License for the specific language governing permissions and
// limitations under the License.

```

[↑ Back to docs](options_impl_cpp_docs.md)


## M

### `MEMINDEX_MEMORY_QUOTA_OPTION_NAME`

```
    name2index_[std::string(TEMP_DIR_OPTION_NAME)] = GlobalOptionIndex::kTempDir;
    name2index_[std::string(MEMINDEX_MEMORY_QUOTA_OPTION_NAME)] = Gl...
```

[↑ Back to docs](options_impl_cpp_docs.md)

### `MEM_INDEX_CAPACITY_OPTION_NAME`

```
    name2index_[std::string(OPTIMIZE_INTERVAL_OPTION_NAME)] = GlobalOptionIndex::kOptimizeIndexInterval;
    name2index_[std::string(MEM_INDEX_CAPACIT...
```

[↑ Back to docs](options_impl_cpp_docs.md)

### `may`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](options_impl_cpp_docs.md)

### `module`

```

module;

```

[↑ Back to docs](options_impl_cpp_docs.md)

### `move`

```

    options_[option_index] = std::move(option);

```

[↑ Back to docs](options_impl_cpp_docs.md)


## N

### `name2index_`

```

    name2index_[std::string(VERSION_OPTION_NAME)] = GlobalOptionIndex::kVersion;
    name2index_[std::string(SERVER_MODE_OPTION_NAME)] = GlobalOption...
```

[↑ Back to docs](options_impl_cpp_docs.md)

### `name_`

```
Status GlobalOptions::AddOption(std::unique_ptr<BaseOption> option) {
    GlobalOptionIndex global_option_index = GetOptionIndex(option->name_);
    i...
```

[↑ Back to docs](options_impl_cpp_docs.md)

### `namespace`

```

namespace infinity {

```

[↑ Back to docs](options_impl_cpp_docs.md)

### `non`

```
    if (base_option->data_type_ != BaseOptionDataType::kString) {
        UnrecoverableError("Attempt to fetch string value from non-string data type ...
```

[↑ Back to docs](options_impl_cpp_docs.md)

### `not`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](options_impl_cpp_docs.md)

### `nullptr`

```

    if (options_[option_index].get() != nullptr) {
        return Status::InvalidConfig(fmt::format("Attempt to add an existed option", option->name_...
```

[↑ Back to docs](options_impl_cpp_docs.md)


## O

### `OBJECT_STORAGE_ACCESS_KEY_OPTION_NAME`

```
    name2index_[std::string(OBJECT_STORAGE_BUCKET_OPTION_NAME)] = GlobalOptionIndex::kObjectStorageBucket;
    name2index_[std::string(OBJECT_STORAGE_...
```

[↑ Back to docs](options_impl_cpp_docs.md)

### `OBJECT_STORAGE_BUCKET_OPTION_NAME`

```
    name2index_[std::string(OBJECT_STORAGE_URL_OPTION_NAME)] = GlobalOptionIndex::kObjectStorageUrl;
    name2index_[std::string(OBJECT_STORAGE_BUCKET...
```

[↑ Back to docs](options_impl_cpp_docs.md)

### `OBJECT_STORAGE_ENABLE_HTTPS_OPTION_NAME`

```
    name2index_[std::string(OBJECT_STORAGE_SECRET_KEY_OPTION_NAME)] = GlobalOptionIndex::kObjectStorageSecretKey;
    name2index_[std::string(OBJECT_S...
```

[↑ Back to docs](options_impl_cpp_docs.md)

### `OBJECT_STORAGE_OPTION_NAME`

```
    name2index_[std::string(STORAGE_TYPE_OPTION_NAME)] = GlobalOptionIndex::kStorageType;
    name2index_[std::string(OBJECT_STORAGE_OPTION_NAME)] = G...
```

[↑ Back to docs](options_impl_cpp_docs.md)

### `OBJECT_STORAGE_SECRET_KEY_OPTION_NAME`

```
    name2index_[std::string(OBJECT_STORAGE_ACCESS_KEY_OPTION_NAME)] = GlobalOptionIndex::kObjectStorageAccessKey;
    name2index_[std::string(OBJECT_S...
```

[↑ Back to docs](options_impl_cpp_docs.md)

### `OBJECT_STORAGE_URL_OPTION_NAME`

```
    name2index_[std::string(OBJECT_STORAGE_OPTION_NAME)] = GlobalOptionIndex::kObjectStorage;
    name2index_[std::string(OBJECT_STORAGE_URL_OPTION_NA...
```

[↑ Back to docs](options_impl_cpp_docs.md)

### `OPTIMIZE_INTERVAL_OPTION_NAME`

```
    name2index_[std::string(COMPACT_INTERVAL_OPTION_NAME)] = GlobalOptionIndex::kCompactInterval;
    name2index_[std::string(OPTIMIZE_INTERVAL_OPTION...
```

[↑ Back to docs](options_impl_cpp_docs.md)

### `obtain`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](options_impl_cpp_docs.md)

### `option`

```

module infinity_core:options.impl;

```

[↑ Back to docs](options_impl_cpp_docs.md)

### `option_index`

```
GlobalOptions::GlobalOptions() {
    i32 invalid_option_index = static_cast<i32>(GlobalOptionIndex::kInvalid);
    options_.resize(invalid_option_inde...
```

[↑ Back to docs](options_impl_cpp_docs.md)

### `option_name`

```

GlobalOptionIndex GlobalOptions::GetOptionIndex(const std::string &option_name) const {
    auto iter = name2index_.find(option_name);
```

[↑ Back to docs](options_impl_cpp_docs.md)

### `options`

```

module infinity_core:options.impl;

```

[↑ Back to docs](options_impl_cpp_docs.md)

### `options_`

```
    i32 invalid_option_index = static_cast<i32>(GlobalOptionIndex::kInvalid);
    options_.resize(invalid_option_index);

```

[↑ Back to docs](options_impl_cpp_docs.md)

### `org`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](options_impl_cpp_docs.md)


## P

### `PEER_CONNECT_TIMEOUT_OPTION_NAME`

```
    name2index_[std::string(PEER_RETRY_COUNT_OPTION_NAME)] = GlobalOptionIndex::kPeerRetryCount;
    name2index_[std::string(PEER_CONNECT_TIMEOUT_OPTI...
```

[↑ Back to docs](options_impl_cpp_docs.md)

### `PEER_RECV_TIMEOUT_OPTION_NAME`

```
    name2index_[std::string(PEER_CONNECT_TIMEOUT_OPTION_NAME)] = GlobalOptionIndex::kPeerConnectTimeout;
    name2index_[std::string(PEER_RECV_TIMEOUT...
```

[↑ Back to docs](options_impl_cpp_docs.md)

### `PEER_RETRY_COUNT_OPTION_NAME`

```
    name2index_[std::string(PEER_RETRY_DELAY_OPTION_NAME)] = GlobalOptionIndex::kPeerRetryDelay;
    name2index_[std::string(PEER_RETRY_COUNT_OPTION_N...
```

[↑ Back to docs](options_impl_cpp_docs.md)

### `PEER_RETRY_DELAY_OPTION_NAME`

```

    name2index_[std::string(PEER_RETRY_DELAY_OPTION_NAME)] = GlobalOptionIndex::kPeerRetryDelay;
    name2index_[std::string(PEER_RETRY_COUNT_OPTION_...
```

[↑ Back to docs](options_impl_cpp_docs.md)

### `PEER_SEND_TIMEOUT_OPTION_NAME`

```
    name2index_[std::string(PEER_RECV_TIMEOUT_OPTION_NAME)] = GlobalOptionIndex::kPeerRecvTimeout;
    name2index_[std::string(PEER_SEND_TIMEOUT_OPTIO...
```

[↑ Back to docs](options_impl_cpp_docs.md)

### `PEER_SERVER_CONNECTION_POOL_SIZE_OPTION_NAME`

```
    name2index_[std::string(CONNECTION_POOL_SIZE_OPTION_NAME)] = GlobalOptionIndex::kConnectionPoolSize;
    name2index_[std::string(PEER_SERVER_CONNE...
```

[↑ Back to docs](options_impl_cpp_docs.md)

### `PEER_SERVER_IP_OPTION_NAME`

```
    name2index_[std::string(SERVER_ADDRESS_OPTION_NAME)] = GlobalOptionIndex::kServerAddress;
    name2index_[std::string(PEER_SERVER_IP_OPTION_NAME)]...
```

[↑ Back to docs](options_impl_cpp_docs.md)

### `PEER_SERVER_PORT_OPTION_NAME`

```
    name2index_[std::string(PEER_SERVER_IP_OPTION_NAME)] = GlobalOptionIndex::kPeerServerIP;
    name2index_[std::string(PEER_SERVER_PORT_OPTION_NAME)...
```

[↑ Back to docs](options_impl_cpp_docs.md)

### `PERSISTENCE_DIR_OPTION_NAME`

```

    name2index_[std::string(PERSISTENCE_DIR_OPTION_NAME)] = GlobalOptionIndex::kPersistenceDir;
    name2index_[std::string(PERSISTENCE_OBJECT_SIZE_L...
```

[↑ Back to docs](options_impl_cpp_docs.md)

### `PERSISTENCE_OBJECT_SIZE_LIMIT_OPTION_NAME`

```
    name2index_[std::string(PERSISTENCE_DIR_OPTION_NAME)] = GlobalOptionIndex::kPersistenceDir;
    name2index_[std::string(PERSISTENCE_OBJECT_SIZE_LI...
```

[↑ Back to docs](options_impl_cpp_docs.md)

### `POSTGRES_PORT_OPTION_NAME`

```

    name2index_[std::string(POSTGRES_PORT_OPTION_NAME)] = GlobalOptionIndex::kPostgresPort;
    name2index_[std::string(HTTP_PORT_OPTION_NAME)] = Glo...
```

[↑ Back to docs](options_impl_cpp_docs.md)

### `permissions`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](options_impl_cpp_docs.md)


## R

### `RECORD_RUNNING_QUERY_OPTION_NAME`

```

    name2index_[std::string(RECORD_RUNNING_QUERY_OPTION_NAME)] = GlobalOptionIndex::kRecordRunningQuery;
    name2index_[std::string(REPLAY_WAL_OPTIO...
```

[↑ Back to docs](options_impl_cpp_docs.md)

### `REPLAY_WAL_OPTION_NAME`

```
    name2index_[std::string(RECORD_RUNNING_QUERY_OPTION_NAME)] = GlobalOptionIndex::kRecordRunningQuery;
    name2index_[std::string(REPLAY_WAL_OPTION...
```

[↑ Back to docs](options_impl_cpp_docs.md)

### `RESOURCE_DIR_OPTION_NAME`

```
    name2index_[std::string(WAL_FLUSH_OPTION_NAME)] = GlobalOptionIndex::kFlushMethodAtCommit;
    name2index_[std::string(RESOURCE_DIR_OPTION_NAME)] ...
```

[↑ Back to docs](options_impl_cpp_docs.md)

### `RESULT_CACHE_OPTION_NAME`

```

    name2index_[std::string(RESULT_CACHE_OPTION_NAME)] = GlobalOptionIndex::kResultCache;
    name2index_[std::string(CACHE_RESULT_CAPACITY_OPTION_NA...
```

[↑ Back to docs](options_impl_cpp_docs.md)

### `required`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](options_impl_cpp_docs.md)

### `reserved`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](options_impl_cpp_docs.md)

### `resize`

```
    i32 invalid_option_index = static_cast<i32>(GlobalOptionIndex::kInvalid);
    options_.resize(invalid_option_index);

```

[↑ Back to docs](options_impl_cpp_docs.md)

### `return`

```
    if (global_option_index == GlobalOptionIndex::kInvalid) {
        return Status::InvalidConfig(fmt::format("Attempt to insert option: {}, which is...
```

[↑ Back to docs](options_impl_cpp_docs.md)

### `rights`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](options_impl_cpp_docs.md)


## S

### `SERVER_ADDRESS_OPTION_NAME`

```
    name2index_[std::string(CPU_LIMIT_OPTION_NAME)] = GlobalOptionIndex::kWorkerCPULimit;
    name2index_[std::string(SERVER_ADDRESS_OPTION_NAME)] = G...
```

[↑ Back to docs](options_impl_cpp_docs.md)

### `SERVER_MODE_OPTION_NAME`

```
    name2index_[std::string(VERSION_OPTION_NAME)] = GlobalOptionIndex::kVersion;
    name2index_[std::string(SERVER_MODE_OPTION_NAME)] = GlobalOptionI...
```

[↑ Back to docs](options_impl_cpp_docs.md)

### `SNAPSHOT_DIR_OPTION_NAME`

```
    name2index_[std::string(CATALOG_DIR_OPTION_NAME)] = GlobalOptionIndex::kCatalogDir;
    name2index_[std::string(SNAPSHOT_DIR_OPTION_NAME)] = Globa...
```

[↑ Back to docs](options_impl_cpp_docs.md)

### `SPARSE_INDEX_BUILDING_WORKER_OPTION_NAME`

```
    name2index_[std::string(DENSE_INDEX_BUILDING_WORKER_OPTION_NAME)] = GlobalOptionIndex::kDenseIndexBuildingWorker;
    name2index_[std::string(SPAR...
```

[↑ Back to docs](options_impl_cpp_docs.md)

### `STORAGE_TYPE_OPTION_NAME`

```

    name2index_[std::string(STORAGE_TYPE_OPTION_NAME)] = GlobalOptionIndex::kStorageType;
    name2index_[std::string(OBJECT_STORAGE_OPTION_NAME)] = ...
```

[↑ Back to docs](options_impl_cpp_docs.md)

### `See`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](options_impl_cpp_docs.md)

### `Status`

```

Status GlobalOptions::AddOption(std::unique_ptr<BaseOption> option) {
    GlobalOptionIndex global_option_index = GetOptionIndex(option->name_);
```

[↑ Back to docs](options_impl_cpp_docs.md)

### `StringOption`

```
    }
    StringOption *string_option = static_cast<StringOption *>(base_option);
    return string_option->value_;
```

[↑ Back to docs](options_impl_cpp_docs.md)

### `second`

```
    }
    return iter->second;
}
```

[↑ Back to docs](options_impl_cpp_docs.md)

### `size`

```
    i32 invalid_option_index = static_cast<i32>(GlobalOptionIndex::kInvalid);
    options_.resize(invalid_option_index);

```

[↑ Back to docs](options_impl_cpp_docs.md)

### `size_t`

```

    size_t option_index = static_cast<size_t>(global_option_index);
    if (option_index >= options_.size()) {
```

[↑ Back to docs](options_impl_cpp_docs.md)

### `software`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](options_impl_cpp_docs.md)

### `specific`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](options_impl_cpp_docs.md)

### `static_cast`

```
GlobalOptions::GlobalOptions() {
    i32 invalid_option_index = static_cast<i32>(GlobalOptionIndex::kInvalid);
    options_.resize(invalid_option_inde...
```

[↑ Back to docs](options_impl_cpp_docs.md)

### `std`

```

    name2index_[std::string(VERSION_OPTION_NAME)] = GlobalOptionIndex::kVersion;
    name2index_[std::string(SERVER_MODE_OPTION_NAME)] = GlobalOption...
```

[↑ Back to docs](options_impl_cpp_docs.md)

### `string`

```

    name2index_[std::string(VERSION_OPTION_NAME)] = GlobalOptionIndex::kVersion;
    name2index_[std::string(SERVER_MODE_OPTION_NAME)] = GlobalOption...
```

[↑ Back to docs](options_impl_cpp_docs.md)

### `string_option`

```
    }
    StringOption *string_option = static_cast<StringOption *>(base_option);
    return string_option->value_;
```

[↑ Back to docs](options_impl_cpp_docs.md)

### `supported`

```
    if (global_option_index == GlobalOptionIndex::kInvalid) {
        return Status::InvalidConfig(fmt::format("Attempt to insert option: {}, which is...
```

[↑ Back to docs](options_impl_cpp_docs.md)


## T

### `TEMP_DIR_OPTION_NAME`

```
    name2index_[std::string(LRU_NUM_OPTION_NAME)] = GlobalOptionIndex::kLRUNum;
    name2index_[std::string(TEMP_DIR_OPTION_NAME)] = GlobalOptionIndex...
```

[↑ Back to docs](options_impl_cpp_docs.md)

### `TIME_ZONE_BIAS_OPTION_NAME`

```
    name2index_[std::string(TIME_ZONE_OPTION_NAME)] = GlobalOptionIndex::kTimeZone;
    name2index_[std::string(TIME_ZONE_BIAS_OPTION_NAME)] = GlobalO...
```

[↑ Back to docs](options_impl_cpp_docs.md)

### `TIME_ZONE_OPTION_NAME`

```
    name2index_[std::string(SERVER_MODE_OPTION_NAME)] = GlobalOptionIndex::kServerMode;
    name2index_[std::string(TIME_ZONE_OPTION_NAME)] = GlobalOp...
```

[↑ Back to docs](options_impl_cpp_docs.md)

### `the`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](options_impl_cpp_docs.md)

### `this`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](options_impl_cpp_docs.md)

### `tuple`

```

std::tuple<BaseOption *, Status> GlobalOptions::GetOptionByName(const std::string &option_name) {
    auto iter = name2index_.find(option_name);
```

[↑ Back to docs](options_impl_cpp_docs.md)

### `type`

```
    BaseOption *base_option = GetOptionByIndex(option_index);
    if (base_option->data_type_ != BaseOptionDataType::kString) {
        UnrecoverableE...
```

[↑ Back to docs](options_impl_cpp_docs.md)


## U

### `Unless`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](options_impl_cpp_docs.md)

### `UnrecoverableError`

```
    if (base_option->data_type_ != BaseOptionDataType::kString) {
        UnrecoverableError("Attempt to fetch string value from non-string data type ...
```

[↑ Back to docs](options_impl_cpp_docs.md)

### `under`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](options_impl_cpp_docs.md)

### `unique_ptr`

```

Status GlobalOptions::AddOption(std::unique_ptr<BaseOption> option) {
    GlobalOptionIndex global_option_index = GetOptionIndex(option->name_);
```

[↑ Back to docs](options_impl_cpp_docs.md)

### `use`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](options_impl_cpp_docs.md)


## V

### `VERSION_OPTION_NAME`

```

    name2index_[std::string(VERSION_OPTION_NAME)] = GlobalOptionIndex::kVersion;
    name2index_[std::string(SERVER_MODE_OPTION_NAME)] = GlobalOption...
```

[↑ Back to docs](options_impl_cpp_docs.md)

### `Version`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](options_impl_cpp_docs.md)

### `value`

```
import :options;
import :default_values;
import :infinity_exception;
```

[↑ Back to docs](options_impl_cpp_docs.md)

### `value_`

```
    StringOption *string_option = static_cast<StringOption *>(base_option);
    return string_option->value_;
}
```

[↑ Back to docs](options_impl_cpp_docs.md)


## W

### `WAL_COMPACT_THRESHOLD_OPTION_NAME`

```
    name2index_[std::string(WAL_DIR_OPTION_NAME)] = GlobalOptionIndex::kWALDir;
    name2index_[std::string(WAL_COMPACT_THRESHOLD_OPTION_NAME)] = Glob...
```

[↑ Back to docs](options_impl_cpp_docs.md)

### `WAL_DIR_OPTION_NAME`

```

    name2index_[std::string(WAL_DIR_OPTION_NAME)] = GlobalOptionIndex::kWALDir;
    name2index_[std::string(WAL_COMPACT_THRESHOLD_OPTION_NAME)] = Glo...
```

[↑ Back to docs](options_impl_cpp_docs.md)

### `WAL_FLUSH_OPTION_NAME`

```

    name2index_[std::string(WAL_FLUSH_OPTION_NAME)] = GlobalOptionIndex::kFlushMethodAtCommit;
    name2index_[std::string(RESOURCE_DIR_OPTION_NAME)]...
```

[↑ Back to docs](options_impl_cpp_docs.md)

### `WARRANTIES`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](options_impl_cpp_docs.md)

### `WITHOUT`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](options_impl_cpp_docs.md)

### `which`

```
    if (global_option_index == GlobalOptionIndex::kInvalid) {
        return Status::InvalidConfig(fmt::format("Attempt to insert option: {}, which is...
```

[↑ Back to docs](options_impl_cpp_docs.md)

### `with`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](options_impl_cpp_docs.md)

### `writing`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](options_impl_cpp_docs.md)

### `www`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](options_impl_cpp_docs.md)


## Y

### `You`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](options_impl_cpp_docs.md)

### `you`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](options_impl_cpp_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
