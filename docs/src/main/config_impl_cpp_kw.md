# Keywords Index: config_impl.cpp

**Source:** `src/main/config_impl.cpp`
**Total Keywords:** 500

---


## A

### `ANY`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](config_impl_cpp_docs.md)

### `AddOption`

```
        std::unique_ptr<StringOption> version_option = std::make_unique<StringOption>(VERSION_OPTION_NAME, current_version);
        status = global_o...
```

[↑ Back to docs](config_impl_cpp_docs.md)

### `All`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](config_impl_cpp_docs.md)

### `Apache`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](config_impl_cpp_docs.md)

### `Attempt`

```
    if (base_option->data_type_ != BaseOptionDataType::kBoolean) {
        UnrecoverableError("Attempt to fetch bool value from record running query d...
```

[↑ Back to docs](config_impl_cpp_docs.md)

### `absolute`

```
    }
    if (config_path.get() == nullptr || config_path->empty() || !VirtualStore::Exists(std::filesystem::absolute(*config_path))) {
        if (co...
```

[↑ Back to docs](config_impl_cpp_docs.md)

### `access_key`

```
                                    case GlobalOptionIndex::kObjectStorageAccessKey: {
                                        std::string object_stor...
```

[↑ Back to docs](config_impl_cpp_docs.md)

### `address`

```

        // Server address
        std::string server_address_str = "0.0.0.0";
```

[↑ Back to docs](config_impl_cpp_docs.md)

### `admin`

```
                            ToLower(server_mode);
                            if (server_mode == "standalone" or server_mode == "admin") {
           ...
```

[↑ Back to docs](config_impl_cpp_docs.md)

### `agreed`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](config_impl_cpp_docs.md)

### `and`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](config_impl_cpp_docs.md)

### `apache`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](config_impl_cpp_docs.md)

### `applicable`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](config_impl_cpp_docs.md)

### `as_table`

```
                auto general_config = config_toml["general"];
                auto general_config_table = general_config.as_table();
                f...
```

[↑ Back to docs](config_impl_cpp_docs.md)

### `asio`

```
                            boost::system::error_code error;
                            boost::asio::ip::make_address(server_address, error);
       ...
```

[↑ Back to docs](config_impl_cpp_docs.md)

### `auto`

```
    u64 factor;
    auto res = std::from_chars(byte_size_str.data(), byte_size_str.data() + byte_size_str.size(), factor);
    if (res.ec == std::errc...
```

[↑ Back to docs](config_impl_cpp_docs.md)


## B

### `BASIS`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](config_impl_cpp_docs.md)

### `BOTTOM_EXECUTOR_WORKER_OPTION_NAME`

```
        std::unique_ptr<IntegerOption> bottom_executor_worker_option =
            std::make_unique<IntegerOption>(BOTTOM_EXECUTOR_WORKER_OPTION_NAME,...
```

[↑ Back to docs](config_impl_cpp_docs.md)

### `BUFFER_MANAGER_SIZE_OPTION_NAME`

```
        std::unique_ptr<IntegerOption> buffer_manager_size_option =
            std::make_unique<IntegerOption>(BUFFER_MANAGER_SIZE_OPTION_NAME, buffe...
```

[↑ Back to docs](config_impl_cpp_docs.md)

### `BaseOption`

```

                if (BaseOption *base_option = global_options_.GetOptionByIndex(GlobalOptionIndex::kStorageType); base_option == nullptr) {
          ...
```

[↑ Back to docs](config_impl_cpp_docs.md)

### `BaseOptionDataType`

```
    BaseOption *base_option = global_options_.GetOptionByIndex(GlobalOptionIndex::kRecordRunningQuery);
    if (base_option->data_type_ != BaseOptionD...
```

[↑ Back to docs](config_impl_cpp_docs.md)

### `Bias`

```

        // Timezone Bias
        i64 time_zone_bias = 8;
```

[↑ Back to docs](config_impl_cpp_docs.md)

### `BooleanOption`

```
        record_running_query_ = record_running_query;
        std::unique_ptr<BooleanOption> record_running_query_option =
            std::make_uniqu...
```

[↑ Back to docs](config_impl_cpp_docs.md)

### `Bottom`

```

        // Bottom executor worker
        i64 bottom_executor_worker = std::thread::hardware_concurrency() / 2;
```

[↑ Back to docs](config_impl_cpp_docs.md)

### `BottomExecutorWorker`

```
                        }
                        case GlobalOptionIndex::kBottomExecutorWorker: {
                            i64 bottom_executor_wor...
```

[↑ Back to docs](config_impl_cpp_docs.md)

### `Buffer`

```

        // Buffer Manager Size
        i64 buffer_manager_size = DEFAULT_BUFFER_MANAGER_SIZE;
```

[↑ Back to docs](config_impl_cpp_docs.md)

### `BufferManagerSize`

```
                    switch (option_index) {
                        case GlobalOptionIndex::kBufferManagerSize: {
                            i64 buff...
```

[↑ Back to docs](config_impl_cpp_docs.md)

### `Byte`

```
    u64 pages = sysconf(_SC_PHYS_PAGES);
    u64 page_size = sysconf(_SC_PAGE_SIZE); // Byte
    return pages * page_size;
```

[↑ Back to docs](config_impl_cpp_docs.md)

### `base_option`

```

                if (BaseOption *base_option = global_options_.GetOptionByIndex(GlobalOptionIndex::kStorageType); base_option == nullptr) {
          ...
```

[↑ Back to docs](config_impl_cpp_docs.md)

### `bias`

```

void Config::ParseTimeZoneStr(const std::string &time_zone_str, std::string &parsed_time_zone, i32 &parsed_time_zone_bias) {
    parsed_time_zone = t...
```

[↑ Back to docs](config_impl_cpp_docs.md)

### `bool`

```
        // Record running query
        bool record_running_query = false;
        record_running_query_ = record_running_query;
```

[↑ Back to docs](config_impl_cpp_docs.md)

### `boolean`

```
                            bool record_running_query = false;
                            if (elem.second.is_boolean()) {
                           ...
```

[↑ Back to docs](config_impl_cpp_docs.md)

### `boost`

```
import :infinity_exception;
import :boost;
import :utility;
```

[↑ Back to docs](config_impl_cpp_docs.md)

### `bottom`

```
        // Bottom executor worker
        i64 bottom_executor_worker = std::thread::hardware_concurrency() / 2;
        if (bottom_executor_worker < 2...
```

[↑ Back to docs](config_impl_cpp_docs.md)

### `bottom_executor_worker`

```
        // Bottom executor worker
        i64 bottom_executor_worker = std::thread::hardware_concurrency() / 2;
        if (bottom_executor_worker < 2...
```

[↑ Back to docs](config_impl_cpp_docs.md)

### `bottom_executor_worker_option`

```
        }
        std::unique_ptr<IntegerOption> bottom_executor_worker_option =
            std::make_unique<IntegerOption>(BOTTOM_EXECUTOR_WORKER_OP...
```

[↑ Back to docs](config_impl_cpp_docs.md)

### `break`

```
            time_seconds = time_number;
            break;
        }
```

[↑ Back to docs](config_impl_cpp_docs.md)

### `buffer`

```
        // Buffer Manager Size
        i64 buffer_manager_size = DEFAULT_BUFFER_MANAGER_SIZE;
        std::unique_ptr<IntegerOption> buffer_manager_si...
```

[↑ Back to docs](config_impl_cpp_docs.md)

### `buffer_config`

```
            if (config_toml.contains("buffer")) {
                auto buffer_config = config_toml["buffer"];
                auto buffer_config_table...
```

[↑ Back to docs](config_impl_cpp_docs.md)

### `buffer_config_table`

```
                auto buffer_config = config_toml["buffer"];
                auto buffer_config_table = buffer_config.as_table();
                for (...
```

[↑ Back to docs](config_impl_cpp_docs.md)

### `buffer_manager_size`

```
        // Buffer Manager Size
        i64 buffer_manager_size = DEFAULT_BUFFER_MANAGER_SIZE;
        std::unique_ptr<IntegerOption> buffer_manager_si...
```

[↑ Back to docs](config_impl_cpp_docs.md)

### `buffer_manager_size_option`

```
        i64 buffer_manager_size = DEFAULT_BUFFER_MANAGER_SIZE;
        std::unique_ptr<IntegerOption> buffer_manager_size_option =
            std::ma...
```

[↑ Back to docs](config_impl_cpp_docs.md)

### `buffer_manager_size_str`

```
                            if (elem.second.is_string()) {
                                std::string buffer_manager_size_str = elem.second.value_or(...
```

[↑ Back to docs](config_impl_cpp_docs.md)

### `building`

```

        // Dense index building worker
        i64 dense_index_building_worker = std::thread::hardware_concurrency() / 2;
```

[↑ Back to docs](config_impl_cpp_docs.md)

### `byte_size`

```

Status Config::ParseByteSize(const std::string &byte_size_str, i64 &byte_size) {

```

[↑ Back to docs](config_impl_cpp_docs.md)

### `byte_size_str`

```

Status Config::ParseByteSize(const std::string &byte_size_str, i64 &byte_size) {

```

[↑ Back to docs](config_impl_cpp_docs.md)

### `byte_unit`

```

    std::unordered_map<std::string, u64> byte_unit = {{"kb", 1024ul}, {"mb", 1024ul * 1024ul}, {"gb", 1024ul * 1024ul * 1024ul}};
    if (byte_size_s...
```

[↑ Back to docs](config_impl_cpp_docs.md)


## C

### `CACHE_RESULT_CAPACITY_OPTION_NAME`

```
        auto cache_result_num_option =
            std::make_unique<IntegerOption>(CACHE_RESULT_CAPACITY_OPTION_NAME, cache_result_num, std::numeric_l...
```

[↑ Back to docs](config_impl_cpp_docs.md)

### `CATALOG_DIR_OPTION_NAME`

```
        }
        std::unique_ptr<StringOption> catalog_dir_option = std::make_unique<StringOption>(CATALOG_DIR_OPTION_NAME, catalog_dir);
        sta...
```

[↑ Back to docs](config_impl_cpp_docs.md)

### `CHECKPOINT_INTERVAL_OPTION_NAME`

```
        i64 checkpoint_interval = DEFAULT_CHECKPOINT_INTERVAL_SEC;
        std::unique_ptr<IntegerOption> checkpoint_interval_option = std::make_uniqu...
```

[↑ Back to docs](config_impl_cpp_docs.md)

### `CLEANUP_INTERVAL_OPTION_NAME`

```
        std::unique_ptr<IntegerOption> cleanup_interval_option =
            std::make_unique<IntegerOption>(CLEANUP_INTERVAL_OPTION_NAME, cleanup_int...
```

[↑ Back to docs](config_impl_cpp_docs.md)

### `CLIENT_PORT_OPTION_NAME`

```
        i64 rpc_client_port = DEFAULT_CLIENT_PORT;
        std::unique_ptr<IntegerOption> client_port_option = std::make_unique<IntegerOption>(CLIENT_...
```

[↑ Back to docs](config_impl_cpp_docs.md)

### `COMPACT_INTERVAL_OPTION_NAME`

```
        std::unique_ptr<IntegerOption> compact_interval_option =
            std::make_unique<IntegerOption>(COMPACT_INTERVAL_OPTION_NAME, compact_int...
```

[↑ Back to docs](config_impl_cpp_docs.md)

### `CONDITIONS`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](config_impl_cpp_docs.md)

### `CONNECTION_POOL_SIZE_OPTION_NAME`

```
        std::unique_ptr<IntegerOption> connection_pool_size_option =
            std::make_unique<IntegerOption>(CONNECTION_POOL_SIZE_OPTION_NAME, con...
```

[↑ Back to docs](config_impl_cpp_docs.md)

### `CPU`

```

        // CPU limit
        std::unique_ptr<IntegerOption> cpu_limit_option =
```

[↑ Back to docs](config_impl_cpp_docs.md)

### `CPULimit`

```
                        }
                        case GlobalOptionIndex::kWorkerCPULimit: {
                            i64 total_cpu_number = std::t...
```

[↑ Back to docs](config_impl_cpp_docs.md)

### `CPU_LIMIT_OPTION_NAME`

```
        std::unique_ptr<IntegerOption> cpu_limit_option =
            std::make_unique<IntegerOption>(CPU_LIMIT_OPTION_NAME, std::thread::hardware_con...
```

[↑ Back to docs](config_impl_cpp_docs.md)

### `Cache`

```

        // Result Cache
        std::string result_cache(DEFAULT_RESULT_CACHE);
```

[↑ Back to docs](config_impl_cpp_docs.md)

### `CacheResultNum`

```

i64 Config::CacheResultNum() {
    std::lock_guard<std::mutex> guard(mutex_);
```

[↑ Back to docs](config_impl_cpp_docs.md)

### `Capacity`

```

        // Mem Index Capacity
        i64 mem_index_capacity = DEFAULT_MEMINDEX_CAPACITY;
```

[↑ Back to docs](config_impl_cpp_docs.md)

### `Catalog`

```

        // Catalog Dir
        std::string catalog_dir = "/var/infinity/catalog";
```

[↑ Back to docs](config_impl_cpp_docs.md)

### `CatalogDir`

```
                        }
                        case GlobalOptionIndex::kCatalogDir: {
                            // Catalog Dir
```

[↑ Back to docs](config_impl_cpp_docs.md)

### `Checkpoint`

```

        // Checkpoint Interval
        i64 checkpoint_interval = DEFAULT_CHECKPOINT_INTERVAL_SEC;
```

[↑ Back to docs](config_impl_cpp_docs.md)

### `CheckpointInterval`

```
                        }
                        case GlobalOptionIndex::kCheckpointInterval: {
                            // Checkpoint Interval
```

[↑ Back to docs](config_impl_cpp_docs.md)

### `Cleanup`

```

        // Cleanup Interval
        i64 cleanup_interval = DEFAULT_CLEANUP_INTERVAL_SEC;
```

[↑ Back to docs](config_impl_cpp_docs.md)

### `CleanupInterval`

```
                        }
                        case GlobalOptionIndex::kCleanupInterval: {
                            // Cleanup Interval
```

[↑ Back to docs](config_impl_cpp_docs.md)

### `Client`

```

        // RPC Client port
        i64 rpc_client_port = DEFAULT_CLIENT_PORT;
```

[↑ Back to docs](config_impl_cpp_docs.md)

### `ClientPort`

```
                        }
                        case GlobalOptionIndex::kClientPort: {
                            // RPC Client port
```

[↑ Back to docs](config_impl_cpp_docs.md)

### `Commit`

```

        // Flush Method At Commit
        FlushOptionType flush_option_type = FlushOptionType::kFlushAtOnce;
```

[↑ Back to docs](config_impl_cpp_docs.md)

### `Compact`

```

        // Compact Interval
        i64 compact_interval = DEFAULT_COMPACT_INTERVAL_SEC;
```

[↑ Back to docs](config_impl_cpp_docs.md)

### `CompactInterval`

```
                        }
                        case GlobalOptionIndex::kCompactInterval: {
                            // Compact Interval
```

[↑ Back to docs](config_impl_cpp_docs.md)

### `Config`

```

Config::Config() {
#ifdef INFINITY_DEBUG
```

[↑ Back to docs](config_impl_cpp_docs.md)

### `ConnectionPoolSize`

```
                        }
                        case GlobalOptionIndex::kConnectionPoolSize: {
                            // Client pool size
```

[↑ Back to docs](config_impl_cpp_docs.md)

### `Copyright`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](config_impl_cpp_docs.md)

### `cache`

```
        // Result Cache
        std::string result_cache(DEFAULT_RESULT_CACHE);
        auto result_cache_option = std::make_unique<StringOption>(RESU...
```

[↑ Back to docs](config_impl_cpp_docs.md)

### `cache_result_num`

```

        i64 cache_result_num = DEFAULT_CACHE_RESULT_CAPACITY;
        auto cache_result_num_option =
```

[↑ Back to docs](config_impl_cpp_docs.md)

### `cache_result_num_option`

```
        i64 cache_result_num = DEFAULT_CACHE_RESULT_CAPACITY;
        auto cache_result_num_option =
            std::make_unique<IntegerOption>(CACHE...
```

[↑ Back to docs](config_impl_cpp_docs.md)

### `capacity`

```
        // Mem Index Capacity
        i64 mem_index_capacity = DEFAULT_MEMINDEX_CAPACITY;
        std::unique_ptr<IntegerOption> mem_index_capacity_op...
```

[↑ Back to docs](config_impl_cpp_docs.md)

### `case`

```
    switch (time_info[info_size - 1]) {
        case 's':
        case 'S': {
```

[↑ Back to docs](config_impl_cpp_docs.md)

### `catalog`

```
        // Catalog Dir
        std::string catalog_dir = "/var/infinity/catalog";
        if (default_config != nullptr) {
```

[↑ Back to docs](config_impl_cpp_docs.md)

### `catalog_dir`

```
        // Catalog Dir
        std::string catalog_dir = "/var/infinity/catalog";
        if (default_config != nullptr) {
```

[↑ Back to docs](config_impl_cpp_docs.md)

### `catalog_dir_option`

```
        }
        std::unique_ptr<StringOption> catalog_dir_option = std::make_unique<StringOption>(CATALOG_DIR_OPTION_NAME, catalog_dir);
        sta...
```

[↑ Back to docs](config_impl_cpp_docs.md)

### `catch`

```
                                        ParseTimeZoneStr(time_zone_str, time_zone, time_zone_bias);
                                    } catch (...) ...
```

[↑ Back to docs](config_impl_cpp_docs.md)

### `char`

```
    u64 factor;
    auto res = std::from_chars(byte_size_str.data(), byte_size_str.data() + byte_size_str.size(), factor);
    if (res.ec == std::errc...
```

[↑ Back to docs](config_impl_cpp_docs.md)

### `checkpoint`

```
        // Checkpoint Interval
        i64 checkpoint_interval = DEFAULT_CHECKPOINT_INTERVAL_SEC;
        std::unique_ptr<IntegerOption> checkpoint_in...
```

[↑ Back to docs](config_impl_cpp_docs.md)

### `checkpoint_interval`

```
        // Checkpoint Interval
        i64 checkpoint_interval = DEFAULT_CHECKPOINT_INTERVAL_SEC;
        std::unique_ptr<IntegerOption> checkpoint_in...
```

[↑ Back to docs](config_impl_cpp_docs.md)

### `checkpoint_interval_option`

```
        i64 checkpoint_interval = DEFAULT_CHECKPOINT_INTERVAL_SEC;
        std::unique_ptr<IntegerOption> checkpoint_interval_option = std::make_uniqu...
```

[↑ Back to docs](config_impl_cpp_docs.md)

### `checkpoint_interval_str`

```
                            if (elem.second.is_string()) {
                                std::string checkpoint_interval_str = elem.second.value_or(...
```

[↑ Back to docs](config_impl_cpp_docs.md)

### `chrono`

```
namespace infinity {
using namespace std::chrono;

```

[↑ Back to docs](config_impl_cpp_docs.md)

### `cleanup`

```
        // Cleanup Interval
        i64 cleanup_interval = DEFAULT_CLEANUP_INTERVAL_SEC;
        std::unique_ptr<IntegerOption> cleanup_interval_optio...
```

[↑ Back to docs](config_impl_cpp_docs.md)

### `cleanup_interval`

```
        // Cleanup Interval
        i64 cleanup_interval = DEFAULT_CLEANUP_INTERVAL_SEC;
        std::unique_ptr<IntegerOption> cleanup_interval_optio...
```

[↑ Back to docs](config_impl_cpp_docs.md)

### `cleanup_interval_option`

```
        i64 cleanup_interval = DEFAULT_CLEANUP_INTERVAL_SEC;
        std::unique_ptr<IntegerOption> cleanup_interval_option =
            std::make_un...
```

[↑ Back to docs](config_impl_cpp_docs.md)

### `cleanup_interval_str`

```
                            if (elem.second.is_string()) {
                                std::string cleanup_interval_str = elem.second.value_or(DEF...
```

[↑ Back to docs](config_impl_cpp_docs.md)

### `client`

```
        // RPC Client port
        i64 rpc_client_port = DEFAULT_CLIENT_PORT;
        std::unique_ptr<IntegerOption> client_port_option = std::make_un...
```

[↑ Back to docs](config_impl_cpp_docs.md)

### `client_port`

```
        // RPC Client port
        i64 rpc_client_port = DEFAULT_CLIENT_PORT;
        std::unique_ptr<IntegerOption> client_port_option = std::make_un...
```

[↑ Back to docs](config_impl_cpp_docs.md)

### `client_port_option`

```
        i64 rpc_client_port = DEFAULT_CLIENT_PORT;
        std::unique_ptr<IntegerOption> client_port_option = std::make_unique<IntegerOption>(CLIENT_...
```

[↑ Back to docs](config_impl_cpp_docs.md)

### `compact`

```
        // Compact Interval
        i64 compact_interval = DEFAULT_COMPACT_INTERVAL_SEC;
        std::unique_ptr<IntegerOption> compact_interval_optio...
```

[↑ Back to docs](config_impl_cpp_docs.md)

### `compact_interval`

```
        // Compact Interval
        i64 compact_interval = DEFAULT_COMPACT_INTERVAL_SEC;
        std::unique_ptr<IntegerOption> compact_interval_optio...
```

[↑ Back to docs](config_impl_cpp_docs.md)

### `compact_interval_option`

```
        i64 compact_interval = DEFAULT_COMPACT_INTERVAL_SEC;
        std::unique_ptr<IntegerOption> compact_interval_option =
            std::make_un...
```

[↑ Back to docs](config_impl_cpp_docs.md)

### `compact_interval_str`

```
                            if (elem.second.is_string()) {
                                std::string compact_interval_str = elem.second.value_or(DEF...
```

[↑ Back to docs](config_impl_cpp_docs.md)

### `compilation_config`

```

import compilation_config;
import global_resource_usage;
```

[↑ Back to docs](config_impl_cpp_docs.md)

### `compliance`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](config_impl_cpp_docs.md)

### `config`

```

module infinity_core:config.impl;

```

[↑ Back to docs](config_impl_cpp_docs.md)

### `config_path`

```

Status Config::Init(const std::shared_ptr<std::string> &config_path, DefaultConfig *default_config) {
    toml::table config_toml{};
```

[↑ Back to docs](config_impl_cpp_docs.md)

### `config_toml`

```
Status Config::Init(const std::shared_ptr<std::string> &config_path, DefaultConfig *default_config) {
    toml::table config_toml{};
    if (config_pa...
```

[↑ Back to docs](config_impl_cpp_docs.md)

### `configs`

```
    } else {
        LOG_INFO("No config file is given, use default configs.");
    }
```

[↑ Back to docs](config_impl_cpp_docs.md)

### `configure`

```
            } else {
                return Status::InvalidConfig("No 'network' section in configure file.");
            }
```

[↑ Back to docs](config_impl_cpp_docs.md)

### `connect`

```

        // Peer connect timeout
        i64 peer_connect_timeout = DEFAULT_PEER_CONNECT_TIMEOUT;
```

[↑ Back to docs](config_impl_cpp_docs.md)

### `connection`

```
        // Client pool size
        i64 connection_pool_size = 256;
        std::unique_ptr<IntegerOption> connection_pool_size_option =
```

[↑ Back to docs](config_impl_cpp_docs.md)

### `connection_pool_size`

```
        // Client pool size
        i64 connection_pool_size = 256;
        std::unique_ptr<IntegerOption> connection_pool_size_option =
```

[↑ Back to docs](config_impl_cpp_docs.md)

### `connection_pool_size_option`

```
        i64 connection_pool_size = 256;
        std::unique_ptr<IntegerOption> connection_pool_size_option =
            std::make_unique<IntegerOptio...
```

[↑ Back to docs](config_impl_cpp_docs.md)

### `const`

```

void Config::ParseTimeZoneStr(const std::string &time_zone_str, std::string &parsed_time_zone, i32 &parsed_time_zone_bias) {
    parsed_time_zone = t...
```

[↑ Back to docs](config_impl_cpp_docs.md)

### `contains`

```
        {
            if (config_toml.contains("general")) {

```

[↑ Back to docs](config_impl_cpp_docs.md)

### `copy`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](config_impl_cpp_docs.md)

### `count`

```
        // Peer retry num
        i64 peer_retry_count = DEFAULT_PEER_RETRY_COUNT;
        std::unique_ptr<IntegerOption> peer_retry_count_option =
```

[↑ Back to docs](config_impl_cpp_docs.md)

### `cpu`

```
        // CPU limit
        std::unique_ptr<IntegerOption> cpu_limit_option =
            std::make_unique<IntegerOption>(CPU_LIMIT_OPTION_NAME, std:...
```

[↑ Back to docs](config_impl_cpp_docs.md)

### `cpu_limit`

```
        // CPU limit
        std::unique_ptr<IntegerOption> cpu_limit_option =
            std::make_unique<IntegerOption>(CPU_LIMIT_OPTION_NAME, std:...
```

[↑ Back to docs](config_impl_cpp_docs.md)

### `cpu_limit_option`

```
        // CPU limit
        std::unique_ptr<IntegerOption> cpu_limit_option =
            std::make_unique<IntegerOption>(CPU_LIMIT_OPTION_NAME, std:...
```

[↑ Back to docs](config_impl_cpp_docs.md)

### `critical`

```
                                    log_level = LogLevel::kError;
                                } else if (log_level_str == "critical") {
          ...
```

[↑ Back to docs](config_impl_cpp_docs.md)

### `current_major_version`

```
                                } else {
                                    std::string current_major_version = fmt::format("{}.{}", version_major(),...
```

[↑ Back to docs](config_impl_cpp_docs.md)

### `current_version`

```
        // Version
        std::string current_version = fmt::format("{}.{}.{}", version_major(), version_minor(), version_patch());
        std::uniq...
```

[↑ Back to docs](config_impl_cpp_docs.md)


## D

### `DATA_DIR_OPTION_NAME`

```
        }
        std::unique_ptr<StringOption> data_dir_option = std::make_unique<StringOption>(DATA_DIR_OPTION_NAME, data_dir);
        status = glo...
```

[↑ Back to docs](config_impl_cpp_docs.md)

### `DEFAULT_BUFFER_MANAGER_LRU_COUNT`

```
        // Buffer manager size
        size_t lru_num = DEFAULT_BUFFER_MANAGER_LRU_COUNT;
        std::unique_ptr<IntegerOption> lru_num_option = std:...
```

[↑ Back to docs](config_impl_cpp_docs.md)

### `DEFAULT_BUFFER_MANAGER_SIZE`

```
        // Buffer Manager Size
        i64 buffer_manager_size = DEFAULT_BUFFER_MANAGER_SIZE;
        std::unique_ptr<IntegerOption> buffer_manager_si...
```

[↑ Back to docs](config_impl_cpp_docs.md)

### `DEFAULT_BUFFER_MANAGER_SIZE_STR`

```
                            if (elem.second.is_string()) {
                                std::string buffer_manager_size_str = elem.second.value_or(...
```

[↑ Back to docs](config_impl_cpp_docs.md)

### `DEFAULT_CACHE_RESULT_CAPACITY`

```

        i64 cache_result_num = DEFAULT_CACHE_RESULT_CAPACITY;
        auto cache_result_num_option =
```

[↑ Back to docs](config_impl_cpp_docs.md)

### `DEFAULT_CHECKPOINT_INTERVAL_SEC`

```
        // Checkpoint Interval
        i64 checkpoint_interval = DEFAULT_CHECKPOINT_INTERVAL_SEC;
        std::unique_ptr<IntegerOption> checkpoint_in...
```

[↑ Back to docs](config_impl_cpp_docs.md)

### `DEFAULT_CHECKPOINT_INTERVAL_SEC_STR`

```
                            if (elem.second.is_string()) {
                                std::string checkpoint_interval_str = elem.second.value_or(...
```

[↑ Back to docs](config_impl_cpp_docs.md)

### `DEFAULT_CLEANUP_INTERVAL_SEC`

```
        // Cleanup Interval
        i64 cleanup_interval = DEFAULT_CLEANUP_INTERVAL_SEC;
        std::unique_ptr<IntegerOption> cleanup_interval_optio...
```

[↑ Back to docs](config_impl_cpp_docs.md)

### `DEFAULT_CLEANUP_INTERVAL_SEC_STR`

```
                            if (elem.second.is_string()) {
                                std::string cleanup_interval_str = elem.second.value_or(DEF...
```

[↑ Back to docs](config_impl_cpp_docs.md)

### `DEFAULT_CLIENT_PORT`

```
        // RPC Client port
        i64 rpc_client_port = DEFAULT_CLIENT_PORT;
        std::unique_ptr<IntegerOption> client_port_option = std::make_un...
```

[↑ Back to docs](config_impl_cpp_docs.md)

### `DEFAULT_COMPACT_INTERVAL_SEC`

```
        // Compact Interval
        i64 compact_interval = DEFAULT_COMPACT_INTERVAL_SEC;
        std::unique_ptr<IntegerOption> compact_interval_optio...
```

[↑ Back to docs](config_impl_cpp_docs.md)

### `DEFAULT_COMPACT_INTERVAL_SEC_STR`

```
                            if (elem.second.is_string()) {
                                std::string compact_interval_str = elem.second.value_or(DEF...
```

[↑ Back to docs](config_impl_cpp_docs.md)

### `DEFAULT_HTTP_PORT`

```
        // HTTP port
        i64 http_port = DEFAULT_HTTP_PORT;
        std::unique_ptr<IntegerOption> http_port_option = std::make_unique<IntegerOpti...
```

[↑ Back to docs](config_impl_cpp_docs.md)

### `DEFAULT_LOG_FILE_SIZE`

```
                            // Log File Max Size
                            i64 log_file_max_size = DEFAULT_LOG_FILE_SIZE;
                          ...
```

[↑ Back to docs](config_impl_cpp_docs.md)

### `DEFAULT_LOG_FILE_SIZE_STR`

```
                            if (elem.second.is_string()) {
                                std::string log_file_max_size_str = elem.second.value_or(DE...
```

[↑ Back to docs](config_impl_cpp_docs.md)

### `DEFAULT_MEMINDEX_CAPACITY`

```
        // Mem Index Capacity
        i64 mem_index_capacity = DEFAULT_MEMINDEX_CAPACITY;
        std::unique_ptr<IntegerOption> mem_index_capacity_op...
```

[↑ Back to docs](config_impl_cpp_docs.md)

### `DEFAULT_MEMINDEX_MEMORY_QUOTA`

```
        // Memory index capacity
        i64 memindex_memory_quota = DEFAULT_MEMINDEX_MEMORY_QUOTA;
        std::unique_ptr<IntegerOption> memindex_me...
```

[↑ Back to docs](config_impl_cpp_docs.md)

### `DEFAULT_MEMINDEX_MEMORY_QUOTA_STR`

```
                            if (elem.second.is_string()) {
                                std::string mem_index_memory_quota_str = elem.second.value_...
```

[↑ Back to docs](config_impl_cpp_docs.md)

### `DEFAULT_OBJECT_STORAGE_BUCKET`

```
                                    case GlobalOptionIndex::kObjectStorageBucket: {
                                        std::string object_storage...
```

[↑ Back to docs](config_impl_cpp_docs.md)

### `DEFAULT_OPTIMIZE_INTERVAL_SEC`

```
        // Optimize Index Interval
        i64 optimize_index_interval = DEFAULT_OPTIMIZE_INTERVAL_SEC;
        std::unique_ptr<IntegerOption> optimiz...
```

[↑ Back to docs](config_impl_cpp_docs.md)

### `DEFAULT_OPTIMIZE_INTERVAL_SEC_STR`

```
                            if (elem.second.is_string()) {
                                std::string optimize_index_interval_str = elem.second.value...
```

[↑ Back to docs](config_impl_cpp_docs.md)

### `DEFAULT_PEER_CONNECT_TIMEOUT`

```
        // Peer connect timeout
        i64 peer_connect_timeout = DEFAULT_PEER_CONNECT_TIMEOUT;
        std::unique_ptr<IntegerOption> peer_connect_t...
```

[↑ Back to docs](config_impl_cpp_docs.md)

### `DEFAULT_PEER_PORT`

```
        // Peer server port
        i64 peer_server_port = DEFAULT_PEER_PORT;
        std::unique_ptr<IntegerOption> peer_server_port_option =
```

[↑ Back to docs](config_impl_cpp_docs.md)

### `DEFAULT_PEER_RECV_TIMEOUT`

```
        // Peer recv timeout
        i64 peer_recv_timeout = DEFAULT_PEER_RECV_TIMEOUT;
        std::unique_ptr<IntegerOption> peer_recv_timeout_optio...
```

[↑ Back to docs](config_impl_cpp_docs.md)

### `DEFAULT_PEER_RETRY_COUNT`

```
        // Peer retry num
        i64 peer_retry_count = DEFAULT_PEER_RETRY_COUNT;
        std::unique_ptr<IntegerOption> peer_retry_count_option =
```

[↑ Back to docs](config_impl_cpp_docs.md)

### `DEFAULT_PEER_RETRY_DELAY`

```
        // Peer retry delay
        i64 peer_retry_delay = DEFAULT_PEER_RETRY_DELAY;
        std::unique_ptr<IntegerOption> peer_retry_delay_option =
```

[↑ Back to docs](config_impl_cpp_docs.md)

### `DEFAULT_PEER_SEND_TIMEOUT`

```
        // Peer send timeout
        i64 peer_send_timeout = DEFAULT_PEER_SEND_TIMEOUT;
        std::unique_ptr<IntegerOption> peer_send_timeout_optio...
```

[↑ Back to docs](config_impl_cpp_docs.md)

### `DEFAULT_PERSISTENCE_DIR`

```
        // Persistence Dir
        std::string persistence_dir = DEFAULT_PERSISTENCE_DIR.data();
        if (default_config != nullptr) {
```

[↑ Back to docs](config_impl_cpp_docs.md)

### `DEFAULT_PERSISTENCE_OBJECT_SIZE_LIMIT`

```
        // Persistence Object Size Limit
        i64 persistence_object_size_limit = DEFAULT_PERSISTENCE_OBJECT_SIZE_LIMIT;
        std::unique_ptr<In...
```

[↑ Back to docs](config_impl_cpp_docs.md)

### `DEFAULT_PERSISTENCE_OBJECT_SIZE_LIMIT_STR`

```
                                std::string persistence_object_size_limit_str =
                                    elem.second.value_or(DEFAULT_PERSI...
```

[↑ Back to docs](config_impl_cpp_docs.md)

### `DEFAULT_POSTGRES_PORT`

```
        // Postgres port
        i64 pg_port = DEFAULT_POSTGRES_PORT;
        std::unique_ptr<IntegerOption> pg_port_option = std::make_unique<Integer...
```

[↑ Back to docs](config_impl_cpp_docs.md)

### `DEFAULT_RESULT_CACHE`

```
        // Result Cache
        std::string result_cache(DEFAULT_RESULT_CACHE);
        auto result_cache_option = std::make_unique<StringOption>(RESU...
```

[↑ Back to docs](config_impl_cpp_docs.md)

### `DEFAULT_SNAPSHOT_DIR`

```
        // Snapshots Dir
        std::string snapshot_dir = DEFAULT_SNAPSHOT_DIR.data();
        std::unique_ptr<StringOption> snapshot_dir_option = s...
```

[↑ Back to docs](config_impl_cpp_docs.md)

### `DEFAULT_STORAGE_TYPE`

```
        // Storage type
        std::string storage_type = std::string(DEFAULT_STORAGE_TYPE);
        std::unique_ptr<StringOption> storage_type_optio...
```

[↑ Back to docs](config_impl_cpp_docs.md)

### `DEFAULT_WAL_FILE_SIZE_THRESHOLD`

```
        // WAL Compact Threshold
        i64 wal_compact_threshold = DEFAULT_WAL_FILE_SIZE_THRESHOLD;
        std::unique_ptr<IntegerOption> wal_compa...
```

[↑ Back to docs](config_impl_cpp_docs.md)

### `DEFAULT_WAL_FILE_SIZE_THRESHOLD_STR`

```
                            if (elem.second.is_string()) {
                                std::string wal_compact_threshold_str = elem.second.value_o...
```

[↑ Back to docs](config_impl_cpp_docs.md)

### `DENSE_INDEX_BUILDING_WORKER_OPTION_NAME`

```
        }
        std::unique_ptr<IntegerOption> dense_index_building_worker_option = std::make_unique<IntegerOption>(DENSE_INDEX_BUILDING_WORKER_OPTI...
```

[↑ Back to docs](config_impl_cpp_docs.md)

### `Data`

```

        // Data Dir
        std::string data_dir = "/var/infinity/data";
```

[↑ Back to docs](config_impl_cpp_docs.md)

### `DataDir`

```
                        }
                        case GlobalOptionIndex::kDataDir: {
                            // Data Dir
```

[↑ Back to docs](config_impl_cpp_docs.md)

### `Date`

```

// Date and Time

```

[↑ Back to docs](config_impl_cpp_docs.md)

### `DecrObjectCount`

```
#ifdef INFINITY_DEBUG
    GlobalResourceUsage::DecrObjectCount("Config");
#endif
```

[↑ Back to docs](config_impl_cpp_docs.md)

### `DefaultConfig`

```

Status Config::Init(const std::shared_ptr<std::string> &config_path, DefaultConfig *default_config) {
    toml::table config_toml{};
```

[↑ Back to docs](config_impl_cpp_docs.md)

### `Dense`

```

        // Dense index building worker
        i64 dense_index_building_worker = std::thread::hardware_concurrency() / 2;
```

[↑ Back to docs](config_impl_cpp_docs.md)

### `DenseIndexBuildingWorker`

```

                        case GlobalOptionIndex::kDenseIndexBuildingWorker: {
                            i64 dense_index_building_worker = std::threa...
```

[↑ Back to docs](config_impl_cpp_docs.md)

### `Dir`

```

        // Data Dir
        std::string data_dir = "/var/infinity/data";
```

[↑ Back to docs](config_impl_cpp_docs.md)

### `data`

```
    u64 factor;
    auto res = std::from_chars(byte_size_str.data(), byte_size_str.data() + byte_size_str.size(), factor);
    if (res.ec == std::errc...
```

[↑ Back to docs](config_impl_cpp_docs.md)

### `data_dir`

```
        // Data Dir
        std::string data_dir = "/var/infinity/data";
        if (default_config != nullptr) {
```

[↑ Back to docs](config_impl_cpp_docs.md)

### `data_dir_option`

```
        }
        std::unique_ptr<StringOption> data_dir_option = std::make_unique<StringOption>(DATA_DIR_OPTION_NAME, data_dir);
        status = glo...
```

[↑ Back to docs](config_impl_cpp_docs.md)

### `data_type_`

```
    BaseOption *base_option = global_options_.GetOptionByIndex(GlobalOptionIndex::kRecordRunningQuery);
    if (base_option->data_type_ != BaseOptionD...
```

[↑ Back to docs](config_impl_cpp_docs.md)

### `debug`

```
                                    log_level = LogLevel::kTrace;
                                } else if (log_level_str == "debug") {
             ...
```

[↑ Back to docs](config_impl_cpp_docs.md)

### `default`

```
        }
        default: {
            return Status::InvalidTimeInfo(time_info);
```

[↑ Back to docs](config_impl_cpp_docs.md)

### `default_catalog_dir_`

```
        if (default_config != nullptr) {
            catalog_dir = default_config->default_catalog_dir_;
        }
```

[↑ Back to docs](config_impl_cpp_docs.md)

### `default_config`

```

Status Config::Init(const std::shared_ptr<std::string> &config_path, DefaultConfig *default_config) {
    toml::table config_toml{};
```

[↑ Back to docs](config_impl_cpp_docs.md)

### `default_data_dir_`

```
        if (default_config != nullptr) {
            data_dir = default_config->default_data_dir_;
        }
```

[↑ Back to docs](config_impl_cpp_docs.md)

### `default_log_dir_`

```
        if (default_config != nullptr) {
            log_dir = default_config->default_log_dir_;
        }
```

[↑ Back to docs](config_impl_cpp_docs.md)

### `default_log_level_`

```
        if (default_config != nullptr) {
            log_level = default_config->default_log_level_;
        }
```

[↑ Back to docs](config_impl_cpp_docs.md)

### `default_log_to_stdout_`

```
        if (default_config != nullptr) {
            log_to_stdout = default_config->default_log_to_stdout_;
        }
```

[↑ Back to docs](config_impl_cpp_docs.md)

### `default_persistence_dir_`

```
        if (default_config != nullptr) {
            persistence_dir = default_config->default_persistence_dir_;
        }
```

[↑ Back to docs](config_impl_cpp_docs.md)

### `default_resource_dir_`

```
        if (default_config != nullptr) {
            resource_dir = default_config->default_resource_dir_;
        }
```

[↑ Back to docs](config_impl_cpp_docs.md)

### `default_temp_dir_`

```
        if (default_config != nullptr) {
            temp_dir = default_config->default_temp_dir_;
        }
```

[↑ Back to docs](config_impl_cpp_docs.md)

### `default_wal_dir_`

```
        if (default_config != nullptr) {
            wal_dir = default_config->default_wal_dir_;
        }
```

[↑ Back to docs](config_impl_cpp_docs.md)

### `delay`

```

        // Peer retry delay
        i64 peer_retry_delay = DEFAULT_PEER_RETRY_DELAY;
```

[↑ Back to docs](config_impl_cpp_docs.md)

### `dense`

```
        // Dense index building worker
        i64 dense_index_building_worker = std::thread::hardware_concurrency() / 2;
        if (dense_index_buil...
```

[↑ Back to docs](config_impl_cpp_docs.md)

### `dense_index_building_worker`

```
        // Dense index building worker
        i64 dense_index_building_worker = std::thread::hardware_concurrency() / 2;
        if (dense_index_buil...
```

[↑ Back to docs](config_impl_cpp_docs.md)

### `dense_index_building_worker_option`

```
        }
        std::unique_ptr<IntegerOption> dense_index_building_worker_option = std::make_unique<IntegerOption>(DENSE_INDEX_BUILDING_WORKER_OPTI...
```

[↑ Back to docs](config_impl_cpp_docs.md)

### `dir`

```

        // Log dir
        std::string log_dir = "/var/infinity/log";
```

[↑ Back to docs](config_impl_cpp_docs.md)

### `distributed`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](config_impl_cpp_docs.md)


## E

### `EmptyConfigParameter`

```
    if (time_info.empty()) {
        return Status::EmptyConfigParameter();
    }
```

[↑ Back to docs](config_impl_cpp_docs.md)

### `Exists`

```
    }
    if (config_path.get() == nullptr || config_path->empty() || !VirtualStore::Exists(std::filesystem::absolute(*config_path))) {
        if (co...
```

[↑ Back to docs](config_impl_cpp_docs.md)

### `either`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](config_impl_cpp_docs.md)

### `elem`

```
                auto general_config_table = general_config.as_table();
                for (auto &elem : *general_config_table) {

```

[↑ Back to docs](config_impl_cpp_docs.md)

### `else`

```
            return Status::OK();
        } else {
            return Status::InvalidByteSize(byte_size_str);
```

[↑ Back to docs](config_impl_cpp_docs.md)

### `empty`

```
    std::unordered_map<std::string, u64> byte_unit = {{"kb", 1024ul}, {"mb", 1024ul * 1024ul}, {"gb", 1024ul * 1024ul * 1024ul}};
    if (byte_size_st...
```

[↑ Back to docs](config_impl_cpp_docs.md)

### `enable_https`

```
                                        } else {
                                            return Status::InvalidConfig("'enable_https' field isn't ...
```

[↑ Back to docs](config_impl_cpp_docs.md)

### `enable_profiler`

```
//// Profiler
// bool enable_profiler() const { return system_option_.enable_profiler; }
//
```

[↑ Back to docs](config_impl_cpp_docs.md)

### `end`

```
    GlobalResourceUsage::IncrObjectCount("Config");
#endif
}
```

[↑ Back to docs](config_impl_cpp_docs.md)

### `endif`

```
    GlobalResourceUsage::IncrObjectCount("Config");
#endif
}
```

[↑ Back to docs](config_impl_cpp_docs.md)

### `errc`

```
    auto res = std::from_chars(byte_size_str.data(), byte_size_str.data() + byte_size_str.size(), factor);
    if (res.ec == std::errc()) {
        st...
```

[↑ Back to docs](config_impl_cpp_docs.md)

### `error`

```
                            // Validate the address format
                            boost::system::error_code error;
                            bo...
```

[↑ Back to docs](config_impl_cpp_docs.md)

### `error_code`

```
                            // Validate the address format
                            boost::system::error_code error;
                            bo...
```

[↑ Back to docs](config_impl_cpp_docs.md)

### `except`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](config_impl_cpp_docs.md)

### `executor`

```

        // Bottom executor worker
        i64 bottom_executor_worker = std::thread::hardware_concurrency() / 2;
```

[↑ Back to docs](config_impl_cpp_docs.md)

### `express`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](config_impl_cpp_docs.md)


## F

### `FULLTEXT_INDEX_BUILDING_WORKER_OPTION_NAME`

```
        std::unique_ptr<IntegerOption> fulltext_index_building_worker_option =
            std::make_unique<IntegerOption>(FULLTEXT_INDEX_BUILDING_WOR...
```

[↑ Back to docs](config_impl_cpp_docs.md)

### `Fatal`

```
        if (!status.ok()) {
            fmt::print("Fatal: {}", status.message());
            UnrecoverableError(status.message());
```

[↑ Back to docs](config_impl_cpp_docs.md)

### `File`

```

        // Log File Max Size
        i64 log_file_max_size = 1024lu * 1024lu * 1024lu;
```

[↑ Back to docs](config_impl_cpp_docs.md)

### `Flush`

```

        // Flush Method At Commit
        FlushOptionType flush_option_type = FlushOptionType::kFlushAtOnce;
```

[↑ Back to docs](config_impl_cpp_docs.md)

### `FlushMethodAtCommit`

```
                        }
                        case GlobalOptionIndex::kFlushMethodAtCommit: {
                            // Flush Method At Commi...
```

[↑ Back to docs](config_impl_cpp_docs.md)

### `FlushOption`

```
        // Flush Method At Commit
        FlushOptionType flush_option_type = FlushOptionType::kFlushAtOnce;
        std::unique_ptr<FlushOption> wal_...
```

[↑ Back to docs](config_impl_cpp_docs.md)

### `FlushOptionType`

```
        // Flush Method At Commit
        FlushOptionType flush_option_type = FlushOptionType::kFlushAtOnce;
        std::unique_ptr<FlushOption> wal_...
```

[↑ Back to docs](config_impl_cpp_docs.md)

### `FlushOptionTypeToString`

```
    fmt::print(" - checkpoint_interval: {}\n", Utility::FormatTimeInfo(CheckpointInterval()));
    fmt::print(" - flush_method_at_commit: {}\n", Flush...
```

[↑ Back to docs](config_impl_cpp_docs.md)

### `FormatByteSize`

```
    fmt::print(" - log_to_stdout: {}\n", LogToStdout());
    fmt::print(" - log_file_max_size: {}\n", Utility::FormatByteSize(LogFileMaxSize()));
    ...
```

[↑ Back to docs](config_impl_cpp_docs.md)

### `FormatTimeInfo`

```
    fmt::print(" - data_dir: {}\n", DataDir());
    fmt::print(" - cleanup_interval: {}\n", Utility::FormatTimeInfo(CleanupInterval()));
    fmt::prin...
```

[↑ Back to docs](config_impl_cpp_docs.md)

### `Fulltext`

```

        // Fulltext index building worker
        i64 fulltext_index_building_worker = std::thread::hardware_concurrency() / 2;
```

[↑ Back to docs](config_impl_cpp_docs.md)

### `FulltextIndexBuildingWorker`

```
                        }
                        case GlobalOptionIndex::kFulltextIndexBuildingWorker: {
                            i64 fulltext_ind...
```

[↑ Back to docs](config_impl_cpp_docs.md)

### `factor`

```

    u64 factor;
    auto res = std::from_chars(byte_size_str.data(), byte_size_str.data() + byte_size_str.size(), factor);
```

[↑ Back to docs](config_impl_cpp_docs.md)

### `false`

```
        // Record running query
        bool record_running_query = false;
        record_running_query_ = record_running_query;
```

[↑ Back to docs](config_impl_cpp_docs.md)

### `fetch`

```
    if (base_option->data_type_ != BaseOptionDataType::kBoolean) {
        UnrecoverableError("Attempt to fetch bool value from record running query d...
```

[↑ Back to docs](config_impl_cpp_docs.md)

### `field`

```
                    if (option_index == GlobalOptionIndex::kInvalid) {
                        return Status::InvalidConfig(fmt::format("Unrecognized ...
```

[↑ Back to docs](config_impl_cpp_docs.md)

### `file`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](config_impl_cpp_docs.md)

### `filesystem`

```
    }
    if (config_path.get() == nullptr || config_path->empty() || !VirtualStore::Exists(std::filesystem::absolute(*config_path))) {
        if (co...
```

[↑ Back to docs](config_impl_cpp_docs.md)

### `find`

```
        ToLower(unit);
        if (auto it = byte_unit.find(unit); it != byte_unit.end()) {
            byte_size = factor * it->second;
```

[↑ Back to docs](config_impl_cpp_docs.md)

### `first`

```

                    std::string var_name = std::string(elem.first);
                    GlobalOptionIndex option_index = global_options_.GetOptionInd...
```

[↑ Back to docs](config_impl_cpp_docs.md)

### `flag`

```

void Config::SetRecordRunningQuery(bool flag) {
    std::lock_guard<std::mutex> guard(mutex_);
```

[↑ Back to docs](config_impl_cpp_docs.md)

### `flush`

```
        // Flush Method At Commit
        FlushOptionType flush_option_type = FlushOptionType::kFlushAtOnce;
        std::unique_ptr<FlushOption> wal_...
```

[↑ Back to docs](config_impl_cpp_docs.md)

### `flush_at_once`

```
                            if (elem.second.is_string()) {
                                std::string flush_option_str = elem.second.value_or("flush_...
```

[↑ Back to docs](config_impl_cpp_docs.md)

### `flush_method_at_commit`

```
    fmt::print(" - checkpoint_interval: {}\n", Utility::FormatTimeInfo(CheckpointInterval()));
    fmt::print(" - flush_method_at_commit: {}\n", Flush...
```

[↑ Back to docs](config_impl_cpp_docs.md)

### `flush_option`

```
        // Flush Method At Commit
        FlushOptionType flush_option_type = FlushOptionType::kFlushAtOnce;
        std::unique_ptr<FlushOption> wal_...
```

[↑ Back to docs](config_impl_cpp_docs.md)

### `flush_option_str`

```
                            if (elem.second.is_string()) {
                                std::string flush_option_str = elem.second.value_or("flush_...
```

[↑ Back to docs](config_impl_cpp_docs.md)

### `flush_option_type`

```
        // Flush Method At Commit
        FlushOptionType flush_option_type = FlushOptionType::kFlushAtOnce;
        std::unique_ptr<FlushOption> wal_...
```

[↑ Back to docs](config_impl_cpp_docs.md)

### `flush_per_second`

```
                                    flush_option_type = FlushOptionType::kFlushAtOnce;
                                } else if (flush_option_str == ...
```

[↑ Back to docs](config_impl_cpp_docs.md)

### `fmt`

```
    if (config_path.get() != nullptr) {
        LOG_INFO(fmt::format("Config file: {}", *config_path));
    } else {
```

[↑ Back to docs](config_impl_cpp_docs.md)

### `for`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](config_impl_cpp_docs.md)

### `format`

```
    if (config_path.get() != nullptr) {
        LOG_INFO(fmt::format("Config file: {}", *config_path));
    } else {
```

[↑ Back to docs](config_impl_cpp_docs.md)

### `found`

```
        } else {
            fmt::print("Config file: {} is not found.\n", *config_path);
            return Status::NotFound(fmt::format("Config file...
```

[↑ Back to docs](config_impl_cpp_docs.md)

### `from`

```
    u64 factor;
    auto res = std::from_chars(byte_size_str.data(), byte_size_str.data() + byte_size_str.size(), factor);
    if (res.ec == std::errc...
```

[↑ Back to docs](config_impl_cpp_docs.md)

### `from_chars`

```
    u64 factor;
    auto res = std::from_chars(byte_size_str.data(), byte_size_str.data() + byte_size_str.size(), factor);
    if (res.ec == std::errc...
```

[↑ Back to docs](config_impl_cpp_docs.md)

### `fulltext`

```
        // Fulltext index building worker
        i64 fulltext_index_building_worker = std::thread::hardware_concurrency() / 2;
        if (fulltext_i...
```

[↑ Back to docs](config_impl_cpp_docs.md)

### `fulltext_index_building_worker`

```
        // Fulltext index building worker
        i64 fulltext_index_building_worker = std::thread::hardware_concurrency() / 2;
        if (fulltext_i...
```

[↑ Back to docs](config_impl_cpp_docs.md)

### `fulltext_index_building_worker_option`

```
        }
        std::unique_ptr<IntegerOption> fulltext_index_building_worker_option =
            std::make_unique<IntegerOption>(FULLTEXT_INDEX_BU...
```

[↑ Back to docs](config_impl_cpp_docs.md)


## G

### `General`

```

        // General
        {
```

[↑ Back to docs](config_impl_cpp_docs.md)

### `GetAvailableMem`

```

u64 Config::GetAvailableMem() {
    u64 pages = sysconf(_SC_PHYS_PAGES);
```

[↑ Back to docs](config_impl_cpp_docs.md)

### `GetBoolValue`

```
    std::lock_guard<std::mutex> guard(mutex_);
    return global_options_.GetBoolValue(GlobalOptionIndex::kLogToStdout);
}
```

[↑ Back to docs](config_impl_cpp_docs.md)

### `GetConfigByName`

```

std::tuple<BaseOption *, Status> Config::GetConfigByName(const std::string &name) { return global_options_.GetOptionByName(name); }

```

[↑ Back to docs](config_impl_cpp_docs.md)

### `GetIntegerValue`

```
    std::lock_guard<std::mutex> guard(mutex_);
    return global_options_.GetIntegerValue(GlobalOptionIndex::kTimeZoneBias);
}
```

[↑ Back to docs](config_impl_cpp_docs.md)

### `GetLogLevel`

```

LogLevel Config::GetLogLevel() {
    std::lock_guard<std::mutex> guard(mutex_);
```

[↑ Back to docs](config_impl_cpp_docs.md)

### `GetOptionByIndex`

```

                if (global_options_.GetOptionByIndex(GlobalOptionIndex::kVersion) == nullptr) {
                    // Version
```

[↑ Back to docs](config_impl_cpp_docs.md)

### `GetOptionByName`

```

std::tuple<BaseOption *, Status> Config::GetConfigByName(const std::string &name) { return global_options_.GetOptionByName(name); }

```

[↑ Back to docs](config_impl_cpp_docs.md)

### `GetOptionIndex`

```
                    std::string var_name = std::string(elem.first);
                    GlobalOptionIndex option_index = global_options_.GetOptionInde...
```

[↑ Back to docs](config_impl_cpp_docs.md)

### `GetStringValue`

```
    std::lock_guard<std::mutex> guard(mutex_);
    return global_options_.GetStringValue(GlobalOptionIndex::kVersion);
}
```

[↑ Back to docs](config_impl_cpp_docs.md)

### `GlobalOptionIndex`

```
                    std::string var_name = std::string(elem.first);
                    GlobalOptionIndex option_index = global_options_.GetOptionInde...
```

[↑ Back to docs](config_impl_cpp_docs.md)

### `GlobalResourceUsage`

```
#ifdef INFINITY_DEBUG
    GlobalResourceUsage::IncrObjectCount("Config");
#endif
```

[↑ Back to docs](config_impl_cpp_docs.md)

### `general`

```
        {
            if (config_toml.contains("general")) {

```

[↑ Back to docs](config_impl_cpp_docs.md)

### `general_config`

```

                auto general_config = config_toml["general"];
                auto general_config_table = general_config.as_table();
```

[↑ Back to docs](config_impl_cpp_docs.md)

### `general_config_table`

```
                auto general_config = config_toml["general"];
                auto general_config_table = general_config.as_table();
                f...
```

[↑ Back to docs](config_impl_cpp_docs.md)

### `get`

```
    toml::table config_toml{};
    if (config_path.get() != nullptr) {
        LOG_INFO(fmt::format("Config file: {}", *config_path));
```

[↑ Back to docs](config_impl_cpp_docs.md)

### `given`

```
    } else {
        LOG_INFO("No config file is given, use default configs.");
    }
```

[↑ Back to docs](config_impl_cpp_docs.md)

### `global_options_`

```
        std::unique_ptr<StringOption> version_option = std::make_unique<StringOption>(VERSION_OPTION_NAME, current_version);
        status = global_o...
```

[↑ Back to docs](config_impl_cpp_docs.md)

### `global_resource_usage`

```
import compilation_config;
import global_resource_usage;

```

[↑ Back to docs](config_impl_cpp_docs.md)

### `governing`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](config_impl_cpp_docs.md)

### `guard`

```
std::string Config::Version() {
    std::lock_guard<std::mutex> guard(mutex_);
    return global_options_.GetStringValue(GlobalOptionIndex::kVersion);
```

[↑ Back to docs](config_impl_cpp_docs.md)


## H

### `HTTP`

```

        // HTTP port
        i64 http_port = DEFAULT_HTTP_PORT;
```

[↑ Back to docs](config_impl_cpp_docs.md)

### `HTTPPort`

```
                        }
                        case GlobalOptionIndex::kHTTPPort: {
                            // HTTP port
```

[↑ Back to docs](config_impl_cpp_docs.md)

### `HTTP_PORT_OPTION_NAME`

```
        i64 http_port = DEFAULT_HTTP_PORT;
        std::unique_ptr<IntegerOption> http_port_option = std::make_unique<IntegerOption>(HTTP_PORT_OPTION_...
```

[↑ Back to docs](config_impl_cpp_docs.md)

### `hardware_concurrency`

```
        std::unique_ptr<IntegerOption> cpu_limit_option =
            std::make_unique<IntegerOption>(CPU_LIMIT_OPTION_NAME, std::thread::hardware_con...
```

[↑ Back to docs](config_impl_cpp_docs.md)

### `has_value`

```
                                            std::optional<std::string> str_optional = elem.second.value<std::string>();
                              ...
```

[↑ Back to docs](config_impl_cpp_docs.md)

### `host`

```
                                        } else {
                                            return Status::InvalidConfig("'host' field in [storage.ob...
```

[↑ Back to docs](config_impl_cpp_docs.md)

### `hour_offset_`

```
                                    hours offset_hour(time_zone_bias);
                                    hour_offset_ = offset_hour;
               ...
```

[↑ Back to docs](config_impl_cpp_docs.md)

### `hours`

```

                                    hours offset_hour(time_zone_bias);
                                    hour_offset_ = offset_hour;
```

[↑ Back to docs](config_impl_cpp_docs.md)

### `http`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](config_impl_cpp_docs.md)

### `http_port`

```
        // HTTP port
        i64 http_port = DEFAULT_HTTP_PORT;
        std::unique_ptr<IntegerOption> http_port_option = std::make_unique<IntegerOpti...
```

[↑ Back to docs](config_impl_cpp_docs.md)

### `http_port_option`

```
        i64 http_port = DEFAULT_HTTP_PORT;
        std::unique_ptr<IntegerOption> http_port_option = std::make_unique<IntegerOption>(HTTP_PORT_OPTION_...
```

[↑ Back to docs](config_impl_cpp_docs.md)

### `https`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](config_impl_cpp_docs.md)


## I

### `INFINITY_DEBUG`

```
Config::Config() {
#ifdef INFINITY_DEBUG
    GlobalResourceUsage::IncrObjectCount("Config");
```

[↑ Back to docs](config_impl_cpp_docs.md)

### `Inc`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](config_impl_cpp_docs.md)

### `IncrObjectCount`

```
#ifdef INFINITY_DEBUG
    GlobalResourceUsage::IncrObjectCount("Config");
#endif
```

[↑ Back to docs](config_impl_cpp_docs.md)

### `Index`

```

        // Optimize Index Interval
        i64 optimize_index_interval = DEFAULT_OPTIMIZE_INTERVAL_SEC;
```

[↑ Back to docs](config_impl_cpp_docs.md)

### `InfiniFlow`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](config_impl_cpp_docs.md)

### `Infinity`

```
void Config::PrintAll() {
    fmt::print("Infinity system configs: \n");

```

[↑ Back to docs](config_impl_cpp_docs.md)

### `Init`

```

Status Config::Init(const std::shared_ptr<std::string> &config_path, DefaultConfig *default_config) {
    toml::table config_toml{};
```

[↑ Back to docs](config_impl_cpp_docs.md)

### `IntegerOption`

```
        i64 time_zone_bias = 8;
        std::unique_ptr<IntegerOption> time_zone_bias_option = std::make_unique<IntegerOption>(TIME_ZONE_BIAS_OPTION_N...
```

[↑ Back to docs](config_impl_cpp_docs.md)

### `Interval`

```

        // Cleanup Interval
        i64 cleanup_interval = DEFAULT_CLEANUP_INTERVAL_SEC;
```

[↑ Back to docs](config_impl_cpp_docs.md)

### `Invalid`

```
    if (byte_size_str.empty()) {
        return Status::InvalidByteSize(byte_size_str);
    }
```

[↑ Back to docs](config_impl_cpp_docs.md)

### `InvalidByteSize`

```
    if (byte_size_str.empty()) {
        return Status::InvalidByteSize(byte_size_str);
    }
```

[↑ Back to docs](config_impl_cpp_docs.md)

### `InvalidConfig`

```
                    if (option_index == GlobalOptionIndex::kInvalid) {
                        return Status::InvalidConfig(fmt::format("Unrecognized ...
```

[↑ Back to docs](config_impl_cpp_docs.md)

### `InvalidIPAddr`

```
                            if (error) {
                                return Status::InvalidIPAddr(server_address);
                            }
```

[↑ Back to docs](config_impl_cpp_docs.md)

### `InvalidLogLevel`

```
                                } else {
                                    return Status::InvalidLogLevel(log_level_str);
                          ...
```

[↑ Back to docs](config_impl_cpp_docs.md)

### `InvalidTimeInfo`

```
    if (info_size == 1) {
        return Status::InvalidTimeInfo(time_info);
    }
```

[↑ Back to docs](config_impl_cpp_docs.md)

### `InvalidTimezone`

```
                                if (time_zone_str == "invalid") {
                                    return Status::InvalidTimezone(time_zone_str);
 ...
```

[↑ Back to docs](config_impl_cpp_docs.md)

### `i32`

```

void Config::ParseTimeZoneStr(const std::string &time_zone_str, std::string &parsed_time_zone, i32 &parsed_time_zone_bias) {
    parsed_time_zone = t...
```

[↑ Back to docs](config_impl_cpp_docs.md)

### `i64`

```

Status Config::ParseByteSize(const std::string &byte_size_str, i64 &byte_size) {

```

[↑ Back to docs](config_impl_cpp_docs.md)

### `ifdef`

```
Config::Config() {
#ifdef INFINITY_DEBUG
    GlobalResourceUsage::IncrObjectCount("Config");
```

[↑ Back to docs](config_impl_cpp_docs.md)

### `impl`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](config_impl_cpp_docs.md)

### `implied`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](config_impl_cpp_docs.md)

### `import`

```

import :config;
import :logger;
```

[↑ Back to docs](config_impl_cpp_docs.md)

### `include`

```

#include <unistd.h>

```

[↑ Back to docs](config_impl_cpp_docs.md)

### `index`

```
        // Optimize Index Interval
        i64 optimize_index_interval = DEFAULT_OPTIMIZE_INTERVAL_SEC;
        std::unique_ptr<IntegerOption> optimiz...
```

[↑ Back to docs](config_impl_cpp_docs.md)

### `infinity`

```

module infinity_core:config.impl;

```

[↑ Back to docs](config_impl_cpp_docs.md)

### `infinity_core`

```

module infinity_core:config.impl;

```

[↑ Back to docs](config_impl_cpp_docs.md)

### `infinity_exception`

```
import :logger;
import :infinity_exception;
import :boost;
```

[↑ Back to docs](config_impl_cpp_docs.md)

### `info`

```

Status Config::ParseTimeInfo(const std::string &time_info, i64 &time_seconds) {
    if (time_info.empty()) {
```

[↑ Back to docs](config_impl_cpp_docs.md)

### `info_size`

```

    size_t info_size = time_info.size();
    if (info_size == 1) {
```

[↑ Back to docs](config_impl_cpp_docs.md)

### `inline`

```

// inline void set_worker_cpu_number(u64 new_cpu_limit) { system_option_.worker_cpu_limit = new_cpu_limit; }

```

[↑ Back to docs](config_impl_cpp_docs.md)

### `integer`

```

                            if (elem.second.is_integer()) {
                                total_cpu_number = elem.second.value_or(total_cpu_number)...
```

[↑ Back to docs](config_impl_cpp_docs.md)

### `interval`

```
        // Cleanup Interval
        i64 cleanup_interval = DEFAULT_CLEANUP_INTERVAL_SEC;
        std::unique_ptr<IntegerOption> cleanup_interval_optio...
```

[↑ Back to docs](config_impl_cpp_docs.md)

### `invalid`

```
                            // Version
                            std::string invalid_str = "invalid";
                            std::string versio...
```

[↑ Back to docs](config_impl_cpp_docs.md)

### `invalid_str`

```
                            // Version
                            std::string invalid_str = "invalid";
                            std::string versio...
```

[↑ Back to docs](config_impl_cpp_docs.md)

### `is_boolean`

```
                            bool record_running_query = false;
                            if (elem.second.is_boolean()) {
                           ...
```

[↑ Back to docs](config_impl_cpp_docs.md)

### `is_integer`

```

                            if (elem.second.is_integer()) {
                                total_cpu_number = elem.second.value_or(total_cpu_number)...
```

[↑ Back to docs](config_impl_cpp_docs.md)

### `is_string`

```
                            std::string version_str;
                            if (elem.second.is_string()) {
                                versio...
```

[↑ Back to docs](config_impl_cpp_docs.md)

### `isdigit`

```
    for (size_t i = 0; i < info_size - 1; ++i) {
        if (std::isdigit(time_info[i])) {
            time_number = time_number * 10 + (time_info[i] ...
```

[↑ Back to docs](config_impl_cpp_docs.md)

### `isn`

```
                            } else {
                                return Status::InvalidConfig("'version' field isn't string.");
                  ...
```

[↑ Back to docs](config_impl_cpp_docs.md)


## K

### `KIND`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](config_impl_cpp_docs.md)


## L

### `LICENSE`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](config_impl_cpp_docs.md)

### `LOG_DIR_OPTION_NAME`

```
        }
        std::unique_ptr<StringOption> log_dir_option = std::make_unique<StringOption>(LOG_DIR_OPTION_NAME, log_dir);
        status = global...
```

[↑ Back to docs](config_impl_cpp_docs.md)

### `LOG_FILENAME_OPTION_NAME`

```
        std::string log_filename = "infinity.log";
        std::unique_ptr<StringOption> log_file_name_option = std::make_unique<StringOption>(LOG_FIL...
```

[↑ Back to docs](config_impl_cpp_docs.md)

### `LOG_FILE_MAX_SIZE_OPTION_NAME`

```
        std::unique_ptr<IntegerOption> log_file_max_size_option =
            std::make_unique<IntegerOption>(LOG_FILE_MAX_SIZE_OPTION_NAME, log_file_...
```

[↑ Back to docs](config_impl_cpp_docs.md)

### `LOG_FILE_ROTATE_COUNT_OPTION_NAME`

```
        std::unique_ptr<IntegerOption> log_file_rotate_count_option =
            std::make_unique<IntegerOption>(LOG_FILE_ROTATE_COUNT_OPTION_NAME, l...
```

[↑ Back to docs](config_impl_cpp_docs.md)

### `LOG_INFO`

```
    if (config_path.get() != nullptr) {
        LOG_INFO(fmt::format("Config file: {}", *config_path));
    } else {
```

[↑ Back to docs](config_impl_cpp_docs.md)

### `LOG_LEVEL_OPTION_NAME`

```
        }
        std::unique_ptr<LogLevelOption> log_level_option = std::make_unique<LogLevelOption>(LOG_LEVEL_OPTION_NAME, log_level);
        statu...
```

[↑ Back to docs](config_impl_cpp_docs.md)

### `LOG_TO_STDOUT_OPTION_NAME`

```
        }
        std::unique_ptr<BooleanOption> log_to_stdout_option = std::make_unique<BooleanOption>(LOG_TO_STDOUT_OPTION_NAME, log_to_stdout);
   ...
```

[↑ Back to docs](config_impl_cpp_docs.md)

### `LRU`

```
        // Buffer manager size
        size_t lru_num = DEFAULT_BUFFER_MANAGER_LRU_COUNT;
        std::unique_ptr<IntegerOption> lru_num_option = std:...
```

[↑ Back to docs](config_impl_cpp_docs.md)

### `LRUNum`

```
                        }
                        case GlobalOptionIndex::kLRUNum: {
                            i64 lru_num = DEFAULT_BUFFER_MANAGER_...
```

[↑ Back to docs](config_impl_cpp_docs.md)

### `LRU_NUM_OPTION_NAME`

```
        size_t lru_num = DEFAULT_BUFFER_MANAGER_LRU_COUNT;
        std::unique_ptr<IntegerOption> lru_num_option = std::make_unique<IntegerOption>(LRU...
```

[↑ Back to docs](config_impl_cpp_docs.md)

### `Level`

```

        // Log Level
        LogLevel log_level = LogLevel::kInfo;
```

[↑ Back to docs](config_impl_cpp_docs.md)

### `License`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](config_impl_cpp_docs.md)

### `Licensed`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](config_impl_cpp_docs.md)

### `Limit`

```

        // Persistence Object Size Limit
        i64 persistence_object_size_limit = DEFAULT_PERSISTENCE_OBJECT_SIZE_LIMIT;
```

[↑ Back to docs](config_impl_cpp_docs.md)

### `Log`

```

        // Log file name
        std::string log_filename = "infinity.log";
```

[↑ Back to docs](config_impl_cpp_docs.md)

### `LogDir`

```
                        }
                        case GlobalOptionIndex::kLogDir: {
                            // Log dir
```

[↑ Back to docs](config_impl_cpp_docs.md)

### `LogFileMaxSize`

```
                        }
                        case GlobalOptionIndex::kLogFileMaxSize: {
                            // Log File Max Size
```

[↑ Back to docs](config_impl_cpp_docs.md)

### `LogFileName`

```
                    switch (option_index) {
                        case GlobalOptionIndex::kLogFileName: {
                            // Log file na...
```

[↑ Back to docs](config_impl_cpp_docs.md)

### `LogFilePath`

```

std::string Config::LogFilePath() {
    return fmt::format("{}/{}",
```

[↑ Back to docs](config_impl_cpp_docs.md)

### `LogFileRotateCount`

```
                        }
                        case GlobalOptionIndex::kLogFileRotateCount: {
                            // Log File Rotate count
```

[↑ Back to docs](config_impl_cpp_docs.md)

### `LogLevel`

```
        // Log Level
        LogLevel log_level = LogLevel::kInfo;
        if (default_config != nullptr) {
```

[↑ Back to docs](config_impl_cpp_docs.md)

### `LogLevel2Str`

```
    fmt::print(" - log_file_rotate_count: {}\n", LogFileRotateCount());
    fmt::print(" - log_level: {}\n", LogLevel2Str(GetLogLevel()));

```

[↑ Back to docs](config_impl_cpp_docs.md)

### `LogLevelOption`

```
        }
        std::unique_ptr<LogLevelOption> log_level_option = std::make_unique<LogLevelOption>(LOG_LEVEL_OPTION_NAME, log_level);
        statu...
```

[↑ Back to docs](config_impl_cpp_docs.md)

### `LogToStdout`

```
                        }
                        case GlobalOptionIndex::kLogToStdout: {
                            // Log To Stdout
```

[↑ Back to docs](config_impl_cpp_docs.md)

### `language`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](config_impl_cpp_docs.md)

### `law`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](config_impl_cpp_docs.md)

### `level`

```
        // Log Level
        LogLevel log_level = LogLevel::kInfo;
        if (default_config != nullptr) {
```

[↑ Back to docs](config_impl_cpp_docs.md)

### `licenses`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](config_impl_cpp_docs.md)

### `limit`

```
// See the License for the specific language governing permissions and
// limitations under the License.

```

[↑ Back to docs](config_impl_cpp_docs.md)

### `limitations`

```
// See the License for the specific language governing permissions and
// limitations under the License.

```

[↑ Back to docs](config_impl_cpp_docs.md)

### `line`

```

// inline void set_worker_cpu_number(u64 new_cpu_limit) { system_option_.worker_cpu_limit = new_cpu_limit; }

```

[↑ Back to docs](config_impl_cpp_docs.md)

### `lock_guard`

```
std::string Config::Version() {
    std::lock_guard<std::mutex> guard(mutex_);
    return global_options_.GetStringValue(GlobalOptionIndex::kVersion);
```

[↑ Back to docs](config_impl_cpp_docs.md)

### `log`

```
import :config;
import :logger;
import :infinity_exception;
```

[↑ Back to docs](config_impl_cpp_docs.md)

### `log_config`

```

                auto log_config = config_toml["log"];
                auto log_config_table = log_config.as_table();
```

[↑ Back to docs](config_impl_cpp_docs.md)

### `log_config_table`

```
                auto log_config = config_toml["log"];
                auto log_config_table = log_config.as_table();
                for (auto &elem :...
```

[↑ Back to docs](config_impl_cpp_docs.md)

### `log_dir`

```
        // Log dir
        std::string log_dir = "/var/infinity/log";
        if (default_config != nullptr) {
```

[↑ Back to docs](config_impl_cpp_docs.md)


## M

### `MAX_CHECKPOINT_INTERVAL_SEC`

```
                                                                                                    checkpoint_interval,
                             ...
```

[↑ Back to docs](config_impl_cpp_docs.md)

### `MAX_CLEANUP_INTERVAL_SEC`

```
        std::unique_ptr<IntegerOption> cleanup_interval_option =
            std::make_unique<IntegerOption>(CLEANUP_INTERVAL_OPTION_NAME, cleanup_int...
```

[↑ Back to docs](config_impl_cpp_docs.md)

### `MAX_COMPACT_INTERVAL_SEC`

```
        std::unique_ptr<IntegerOption> compact_interval_option =
            std::make_unique<IntegerOption>(COMPACT_INTERVAL_OPTION_NAME, compact_int...
```

[↑ Back to docs](config_impl_cpp_docs.md)

### `MAX_MEMINDEX_CAPACITY`

```
        std::unique_ptr<IntegerOption> mem_index_capacity_option =
            std::make_unique<IntegerOption>(MEM_INDEX_CAPACITY_OPTION_NAME, mem_ind...
```

[↑ Back to docs](config_impl_cpp_docs.md)

### `MAX_WAL_FILE_SIZE_THRESHOLD`

```
                                                                                                      wal_compact_threshold,
                         ...
```

[↑ Back to docs](config_impl_cpp_docs.md)

### `MEMINDEX_MEMORY_QUOTA_OPTION_NAME`

```
        std::unique_ptr<IntegerOption> memindex_memory_quota_option =
            std::make_unique<IntegerOption>(MEMINDEX_MEMORY_QUOTA_OPTION_NAME, m...
```

[↑ Back to docs](config_impl_cpp_docs.md)

### `MEM_INDEX_CAPACITY_OPTION_NAME`

```
        std::unique_ptr<IntegerOption> mem_index_capacity_option =
            std::make_unique<IntegerOption>(MEM_INDEX_CAPACITY_OPTION_NAME, mem_ind...
```

[↑ Back to docs](config_impl_cpp_docs.md)

### `MIN_CHECKPOINT_INTERVAL_SEC`

```
                                                                                                    MAX_CHECKPOINT_INTERVAL_SEC,
                     ...
```

[↑ Back to docs](config_impl_cpp_docs.md)

### `MIN_CLEANUP_INTERVAL_SEC`

```
        std::unique_ptr<IntegerOption> cleanup_interval_option =
            std::make_unique<IntegerOption>(CLEANUP_INTERVAL_OPTION_NAME, cleanup_int...
```

[↑ Back to docs](config_impl_cpp_docs.md)

### `MIN_COMPACT_INTERVAL_SEC`

```
        std::unique_ptr<IntegerOption> compact_interval_option =
            std::make_unique<IntegerOption>(COMPACT_INTERVAL_OPTION_NAME, compact_int...
```

[↑ Back to docs](config_impl_cpp_docs.md)

### `MIN_MEMINDEX_CAPACITY`

```
        std::unique_ptr<IntegerOption> mem_index_capacity_option =
            std::make_unique<IntegerOption>(MEM_INDEX_CAPACITY_OPTION_NAME, mem_ind...
```

[↑ Back to docs](config_impl_cpp_docs.md)

### `MIN_WAL_FILE_SIZE_THRESHOLD`

```
                                                                                                      MAX_WAL_FILE_SIZE_THRESHOLD,
                   ...
```

[↑ Back to docs](config_impl_cpp_docs.md)

### `Manager`

```

        // Buffer Manager Size
        i64 buffer_manager_size = DEFAULT_BUFFER_MANAGER_SIZE;
```

[↑ Back to docs](config_impl_cpp_docs.md)

### `Max`

```

        // Log File Max Size
        i64 log_file_max_size = 1024lu * 1024lu * 1024lu;
```

[↑ Back to docs](config_impl_cpp_docs.md)

### `Mem`

```

u64 Config::GetAvailableMem() {
    u64 pages = sysconf(_SC_PHYS_PAGES);
```

[↑ Back to docs](config_impl_cpp_docs.md)

### `MemIndexCapacity`

```
                        }
                        case GlobalOptionIndex::kMemIndexCapacity: {
                            // Mem Index Capacity
```

[↑ Back to docs](config_impl_cpp_docs.md)

### `MemIndexMemoryQuota`

```
                        }
                        case GlobalOptionIndex::kMemIndexMemoryQuota: {
                            i64 mem_index_memory_quo...
```

[↑ Back to docs](config_impl_cpp_docs.md)

### `Memory`

```

        // Memory index capacity
        i64 memindex_memory_quota = DEFAULT_MEMINDEX_MEMORY_QUOTA;
```

[↑ Back to docs](config_impl_cpp_docs.md)

### `Method`

```

        // Flush Method At Commit
        FlushOptionType flush_option_type = FlushOptionType::kFlushAtOnce;
```

[↑ Back to docs](config_impl_cpp_docs.md)

### `MismatchVersion`

```
                                    } else {
                                        return Status::MismatchVersion(major_version_str, current_major_v...
```

[↑ Back to docs](config_impl_cpp_docs.md)

### `Missing`

```
                    // Version
                    UnrecoverableError("Fatal: Missing version field");
                }
```

[↑ Back to docs](config_impl_cpp_docs.md)

### `Mode`

```
                        }
                        case GlobalOptionIndex::kServerMode: {
                            // Server Mode
```

[↑ Back to docs](config_impl_cpp_docs.md)


## N

### `Network`

```

        // Network
        {
```

[↑ Back to docs](config_impl_cpp_docs.md)

### `NotFound`

```
            fmt::print("Config file: {} is not found.\n", *config_path);
            return Status::NotFound(fmt::format("Config file: {} not found", ...
```

[↑ Back to docs](config_impl_cpp_docs.md)

### `Num`

```
                        }
                        case GlobalOptionIndex::kLRUNum: {
                            i64 lru_num = DEFAULT_BUFFER_MANAGER_...
```

[↑ Back to docs](config_impl_cpp_docs.md)


## O

### `OBJECT_STORAGE_ACCESS_KEY_OPTION_NAME`

```
                                        auto object_storage_access_key_option =
                                            std::make_unique<StringOpt...
```

[↑ Back to docs](config_impl_cpp_docs.md)

### `OBJECT_STORAGE_BUCKET_OPTION_NAME`

```
                                        auto object_bucket_option =
                                            std::make_unique<StringOption>(OBJECT_...
```

[↑ Back to docs](config_impl_cpp_docs.md)

### `OBJECT_STORAGE_ENABLE_HTTPS_OPTION_NAME`

```
                                        std::unique_ptr<BooleanOption> object_storage_https_option =
                                            std::...
```

[↑ Back to docs](config_impl_cpp_docs.md)

### `OBJECT_STORAGE_SECRET_KEY_OPTION_NAME`

```
                                        auto object_storage_secret_key_option =
                                            std::make_unique<StringOpt...
```

[↑ Back to docs](config_impl_cpp_docs.md)

### `OBJECT_STORAGE_URL_OPTION_NAME`

```
                                        auto object_storage_url_option =
                                            std::make_unique<StringOption>(OB...
```

[↑ Back to docs](config_impl_cpp_docs.md)

### `OPTIMIZE_INTERVAL_OPTION_NAME`

```
        i64 optimize_index_interval = DEFAULT_OPTIMIZE_INTERVAL_SEC;
        std::unique_ptr<IntegerOption> optimize_interval_option = std::make_uniqu...
```

[↑ Back to docs](config_impl_cpp_docs.md)

### `Object`

```
#ifdef INFINITY_DEBUG
    GlobalResourceUsage::IncrObjectCount("Config");
#endif
```

[↑ Back to docs](config_impl_cpp_docs.md)

### `ObjectStorageAccessKey`

```
                                    }
                                    case GlobalOptionIndex::kObjectStorageAccessKey: {
                         ...
```

[↑ Back to docs](config_impl_cpp_docs.md)

### `ObjectStorageBucket`

```
                                    }
                                    case GlobalOptionIndex::kObjectStorageBucket: {
                            ...
```

[↑ Back to docs](config_impl_cpp_docs.md)

### `ObjectStorageHttps`

```
                                    }
                                    case GlobalOptionIndex::kObjectStorageHttps: {
                             ...
```

[↑ Back to docs](config_impl_cpp_docs.md)

### `ObjectStorageSecretKey`

```
                                    }
                                    case GlobalOptionIndex::kObjectStorageSecretKey: {
                         ...
```

[↑ Back to docs](config_impl_cpp_docs.md)

### `ObjectStorageUrl`

```
                                switch (option_index) {
                                    case GlobalOptionIndex::kObjectStorageUrl: {
             ...
```

[↑ Back to docs](config_impl_cpp_docs.md)

### `Optimize`

```

        // Optimize Index Interval
        i64 optimize_index_interval = DEFAULT_OPTIMIZE_INTERVAL_SEC;
```

[↑ Back to docs](config_impl_cpp_docs.md)

### `OptimizeIndexInterval`

```
                        }
                        case GlobalOptionIndex::kOptimizeIndexInterval: {
                            // Optimize Index Inte...
```

[↑ Back to docs](config_impl_cpp_docs.md)


## P

### `PEER_CONNECT_TIMEOUT_OPTION_NAME`

```
        std::unique_ptr<IntegerOption> peer_connect_timeout_option =
            std::make_unique<IntegerOption>(PEER_CONNECT_TIMEOUT_OPTION_NAME, pee...
```

[↑ Back to docs](config_impl_cpp_docs.md)

### `PEER_RECV_TIMEOUT_OPTION_NAME`

```
        std::unique_ptr<IntegerOption> peer_recv_timeout_option =
            std::make_unique<IntegerOption>(PEER_RECV_TIMEOUT_OPTION_NAME, peer_recv...
```

[↑ Back to docs](config_impl_cpp_docs.md)

### `PEER_RETRY_COUNT_OPTION_NAME`

```
        std::unique_ptr<IntegerOption> peer_retry_count_option =
            std::make_unique<IntegerOption>(PEER_RETRY_COUNT_OPTION_NAME, peer_retry_...
```

[↑ Back to docs](config_impl_cpp_docs.md)

### `PEER_RETRY_DELAY_OPTION_NAME`

```
        std::unique_ptr<IntegerOption> peer_retry_delay_option =
            std::make_unique<IntegerOption>(PEER_RETRY_DELAY_OPTION_NAME, peer_retry_...
```

[↑ Back to docs](config_impl_cpp_docs.md)

### `PEER_SEND_TIMEOUT_OPTION_NAME`

```
        std::unique_ptr<IntegerOption> peer_send_timeout_option =
            std::make_unique<IntegerOption>(PEER_SEND_TIMEOUT_OPTION_NAME, peer_send...
```

[↑ Back to docs](config_impl_cpp_docs.md)

### `PEER_SERVER_CONNECTION_POOL_SIZE_OPTION_NAME`

```
        std::unique_ptr<IntegerOption> peer_server_connection_pool_size_option =
            std::make_unique<IntegerOption>(PEER_SERVER_CONNECTION_PO...
```

[↑ Back to docs](config_impl_cpp_docs.md)

### `PEER_SERVER_IP_OPTION_NAME`

```
        std::string peer_server_ip_str = "0.0.0.0";
        std::unique_ptr<StringOption> peer_server_ip_option = std::make_unique<StringOption>(PEER_...
```

[↑ Back to docs](config_impl_cpp_docs.md)

### `PEER_SERVER_PORT_OPTION_NAME`

```
        std::unique_ptr<IntegerOption> peer_server_port_option =
            std::make_unique<IntegerOption>(PEER_SERVER_PORT_OPTION_NAME, peer_server...
```

[↑ Back to docs](config_impl_cpp_docs.md)

### `PERSISTENCE_DIR_OPTION_NAME`

```
        }
        std::unique_ptr<StringOption> persistence_dir_option = std::make_unique<StringOption>(PERSISTENCE_DIR_OPTION_NAME, persistence_dir);...
```

[↑ Back to docs](config_impl_cpp_docs.md)

### `PERSISTENCE_OBJECT_SIZE_LIMIT_OPTION_NAME`

```
        std::unique_ptr<IntegerOption> persistence_object_size_limit_option =
            std::make_unique<IntegerOption>(PERSISTENCE_OBJECT_SIZE_LIMI...
```

[↑ Back to docs](config_impl_cpp_docs.md)

### `POSTGRES_PORT_OPTION_NAME`

```
        i64 pg_port = DEFAULT_POSTGRES_PORT;
        std::unique_ptr<IntegerOption> pg_port_option = std::make_unique<IntegerOption>(POSTGRES_PORT_OPT...
```

[↑ Back to docs](config_impl_cpp_docs.md)

### `ParseByteSize`

```

Status Config::ParseByteSize(const std::string &byte_size_str, i64 &byte_size) {

```

[↑ Back to docs](config_impl_cpp_docs.md)

### `ParseTimeInfo`

```

Status Config::ParseTimeInfo(const std::string &time_info, i64 &time_seconds) {
    if (time_info.empty()) {
```

[↑ Back to docs](config_impl_cpp_docs.md)

### `ParseTimeZoneStr`

```

void Config::ParseTimeZoneStr(const std::string &time_zone_str, std::string &parsed_time_zone, i32 &parsed_time_zone_bias) {
    parsed_time_zone = t...
```

[↑ Back to docs](config_impl_cpp_docs.md)

### `Peer`

```

        // Peer server address
        std::string peer_server_ip_str = "0.0.0.0";
```

[↑ Back to docs](config_impl_cpp_docs.md)

### `PeerConnectTimeout`

```
                        }
                        case GlobalOptionIndex::kPeerConnectTimeout: {
                            // Peer connect timeout
```

[↑ Back to docs](config_impl_cpp_docs.md)

### `PeerRecvTimeout`

```
                        }
                        case GlobalOptionIndex::kPeerRecvTimeout: {
                            // Peer recv timeout
```

[↑ Back to docs](config_impl_cpp_docs.md)

### `PeerRetryCount`

```
                        }
                        case GlobalOptionIndex::kPeerRetryCount: {
                            // Peer retry num
```

[↑ Back to docs](config_impl_cpp_docs.md)

### `PeerRetryDelay`

```
                        }
                        case GlobalOptionIndex::kPeerRetryDelay: {
                            // Peer retry delay
```

[↑ Back to docs](config_impl_cpp_docs.md)

### `PeerSendTimeout`

```
                        }
                        case GlobalOptionIndex::kPeerSendTimeout: {
                            // Peer send timeout
```

[↑ Back to docs](config_impl_cpp_docs.md)

### `PeerServerConnectionPoolSize`

```
                        }
                        case GlobalOptionIndex::kPeerServerConnectionPoolSize: {
                            // Client pool ...
```

[↑ Back to docs](config_impl_cpp_docs.md)

### `PeerServerIP`

```
                        }
                        case GlobalOptionIndex::kPeerServerIP: {
                            // Server address
```

[↑ Back to docs](config_impl_cpp_docs.md)

### `PeerServerPort`

```
                        }
                        case GlobalOptionIndex::kPeerServerPort: {
                            // Peer server port
```

[↑ Back to docs](config_impl_cpp_docs.md)

### `Persistence`

```

        // Persistence Dir
        std::string persistence_dir = DEFAULT_PERSISTENCE_DIR.data();
```

[↑ Back to docs](config_impl_cpp_docs.md)

### `PersistenceDir`

```
                        }
                        case GlobalOptionIndex::kPersistenceDir: {
                            std::string persistence_dir;
```

[↑ Back to docs](config_impl_cpp_docs.md)

### `PersistenceObjectSizeLimit`

```
                        }
                        case GlobalOptionIndex::kPersistenceObjectSizeLimit: {
                            i64 persistence_o...
```

[↑ Back to docs](config_impl_cpp_docs.md)

### `Postgres`

```

        // Postgres port
        i64 pg_port = DEFAULT_POSTGRES_PORT;
```

[↑ Back to docs](config_impl_cpp_docs.md)

### `PostgresPort`

```
                        }
                        case GlobalOptionIndex::kPostgresPort: {
                            // Postgres port
```

[↑ Back to docs](config_impl_cpp_docs.md)

### `PrintAll`

```

void Config::PrintAll() {
    fmt::print("Infinity system configs: \n");
```

[↑ Back to docs](config_impl_cpp_docs.md)

### `Profiler`

```

//// Profiler
// bool enable_profiler() const { return system_option_.enable_profiler; }
```

[↑ Back to docs](config_impl_cpp_docs.md)


## Q

### `Quota`

```
                        }
                        case GlobalOptionIndex::kMemIndexMemoryQuota: {
                            i64 mem_index_memory_quo...
```

[↑ Back to docs](config_impl_cpp_docs.md)


## R

### `RECORD_RUNNING_QUERY_OPTION_NAME`

```
        std::unique_ptr<BooleanOption> record_running_query_option =
            std::make_unique<BooleanOption>(RECORD_RUNNING_QUERY_OPTION_NAME, rec...
```

[↑ Back to docs](config_impl_cpp_docs.md)

### `REPLAY_WAL_OPTION_NAME`

```
        bool replay_wal = true;
        std::unique_ptr<BooleanOption> replay_wal_option = std::make_unique<BooleanOption>(REPLAY_WAL_OPTION_NAME, rep...
```

[↑ Back to docs](config_impl_cpp_docs.md)

### `RESULT_CACHE_OPTION_NAME`

```
        std::string result_cache(DEFAULT_RESULT_CACHE);
        auto result_cache_option = std::make_unique<StringOption>(RESULT_CACHE_OPTION_NAME, re...
```

[↑ Back to docs](config_impl_cpp_docs.md)

### `RPC`

```

        // RPC Client port
        i64 rpc_client_port = DEFAULT_CLIENT_PORT;
```

[↑ Back to docs](config_impl_cpp_docs.md)

### `Record`

```

        // Record running query
        bool record_running_query = false;
```

[↑ Back to docs](config_impl_cpp_docs.md)

### `Replay`

```

        // Replay WAL
        bool replay_wal = true;
```

[↑ Back to docs](config_impl_cpp_docs.md)

### `ReplayWal`

```
                    switch (option_index) {
                        case GlobalOptionIndex::kReplayWal: {
                            // Replay wal
```

[↑ Back to docs](config_impl_cpp_docs.md)

### `Resource`

```
#ifdef INFINITY_DEBUG
    GlobalResourceUsage::IncrObjectCount("Config");
#endif
```

[↑ Back to docs](config_impl_cpp_docs.md)

### `ResourcePath`

```
                    switch (option_index) {
                        case GlobalOptionIndex::kResourcePath: {
                            // Resource D...
```

[↑ Back to docs](config_impl_cpp_docs.md)

### `Result`

```

        // Result Cache
        std::string result_cache(DEFAULT_RESULT_CACHE);
```

[↑ Back to docs](config_impl_cpp_docs.md)

### `ResultCache`

```
                        }
                        case GlobalOptionIndex::kResultCache: {
                            std::string result_cache_str(DEF...
```

[↑ Back to docs](config_impl_cpp_docs.md)

### `Rotate`

```

        // Log File Rotate count
        i64 log_file_rotate_count = 8;
```

[↑ Back to docs](config_impl_cpp_docs.md)


## S

### `SERVER_ADDRESS_OPTION_NAME`

```
        std::string server_address_str = "0.0.0.0";
        std::unique_ptr<StringOption> server_address_option = std::make_unique<StringOption>(SERVE...
```

[↑ Back to docs](config_impl_cpp_docs.md)

### `SERVER_MODE_OPTION_NAME`

```
        std::string server_mode = "standalone";
        std::unique_ptr<StringOption> server_mode_option = std::make_unique<StringOption>(SERVER_MODE_...
```

[↑ Back to docs](config_impl_cpp_docs.md)

### `SNAPSHOT_DIR_OPTION_NAME`

```
        std::string snapshot_dir = DEFAULT_SNAPSHOT_DIR.data();
        std::unique_ptr<StringOption> snapshot_dir_option = std::make_unique<StringOpt...
```

[↑ Back to docs](config_impl_cpp_docs.md)

### `SPARSE_INDEX_BUILDING_WORKER_OPTION_NAME`

```
        }
        std::unique_ptr<IntegerOption> sparse_index_building_worker_option = std::make_unique<IntegerOption>(SPARSE_INDEX_BUILDING_WORKER_OP...
```

[↑ Back to docs](config_impl_cpp_docs.md)

### `STORAGE_TYPE_OPTION_NAME`

```
        std::string storage_type = std::string(DEFAULT_STORAGE_TYPE);
        std::unique_ptr<StringOption> storage_type_option = std::make_unique<Str...
```

[↑ Back to docs](config_impl_cpp_docs.md)

### `See`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](config_impl_cpp_docs.md)

### `Server`

```

        // Server mode
        std::string server_mode = "standalone";
```

[↑ Back to docs](config_impl_cpp_docs.md)

### `ServerAddress`

```
                    switch (option_index) {
                        case GlobalOptionIndex::kServerAddress: {
                            // Server ad...
```

[↑ Back to docs](config_impl_cpp_docs.md)

### `ServerMode`

```
                        }
                        case GlobalOptionIndex::kServerMode: {
                            // Server Mode
```

[↑ Back to docs](config_impl_cpp_docs.md)

### `SetCacheResult`

```

void Config::SetCacheResult(const std::string &mode) {
    std::lock_guard<std::mutex> guard(mutex_);
```

[↑ Back to docs](config_impl_cpp_docs.md)

### `SetCleanupInterval`

```

void Config::SetCleanupInterval(i64 interval) {
    std::lock_guard<std::mutex> guard(mutex_);
```

[↑ Back to docs](config_impl_cpp_docs.md)

### `SetCompactInterval`

```

void Config::SetCompactInterval(i64 interval) {
    std::lock_guard<std::mutex> guard(mutex_);
```

[↑ Back to docs](config_impl_cpp_docs.md)

### `SetFullCheckpointInterval`

```

void Config::SetFullCheckpointInterval(i64 interval) {
    std::lock_guard<std::mutex> guard(mutex_);
```

[↑ Back to docs](config_impl_cpp_docs.md)

### `SetLogLevel`

```

void Config::SetLogLevel(LogLevel level) {
    std::lock_guard<std::mutex> guard(mutex_);
```

[↑ Back to docs](config_impl_cpp_docs.md)

### `SetLogToStdout`

```

void Config::SetLogToStdout(bool log_to_stdout) {
    std::lock_guard<std::mutex> guard(mutex_);
```

[↑ Back to docs](config_impl_cpp_docs.md)

### `SetOptimizeInterval`

```

void Config::SetOptimizeInterval(i64 interval) {
    std::lock_guard<std::mutex> guard(mutex_);
```

[↑ Back to docs](config_impl_cpp_docs.md)

### `SetRecordRunningQuery`

```

void Config::SetRecordRunningQuery(bool flag) {
    std::lock_guard<std::mutex> guard(mutex_);
```

[↑ Back to docs](config_impl_cpp_docs.md)

### `SetTimeZone`

```

void Config::SetTimeZone(const std::string &value) {
    std::lock_guard<std::mutex> guard(mutex_);
```

[↑ Back to docs](config_impl_cpp_docs.md)

### `SetTimeZoneBias`

```

void Config::SetTimeZoneBias(i64 bias) {
    std::lock_guard<std::mutex> guard(mutex_);
```

[↑ Back to docs](config_impl_cpp_docs.md)

### `SetUserTimeZone`

```

// void Config::SetUserTimeZone(const std::string &value) {
//     ParseTimeZoneStr(value);
```

[↑ Back to docs](config_impl_cpp_docs.md)

### `Size`

```

Status Config::ParseByteSize(const std::string &byte_size_str, i64 &byte_size) {

```

[↑ Back to docs](config_impl_cpp_docs.md)

### `SnapshotDir`

```
                        }
                        case GlobalOptionIndex::kSnapshotDir: {
                            std::string snapshot_dir;
```

[↑ Back to docs](config_impl_cpp_docs.md)

### `Snapshots`

```

        // Snapshots Dir
        std::string snapshot_dir = DEFAULT_SNAPSHOT_DIR.data();
```

[↑ Back to docs](config_impl_cpp_docs.md)

### `Sparse`

```

        // Sparse index building worker
        i64 sparse_index_building_worker = std::thread::hardware_concurrency() / 2;
```

[↑ Back to docs](config_impl_cpp_docs.md)

### `SparseIndexBuildingWorker`

```
                        }
                        case GlobalOptionIndex::kSparseIndexBuildingWorker: {
                            i64 sparse_index_b...
```

[↑ Back to docs](config_impl_cpp_docs.md)

### `Status`

```

Status Config::ParseByteSize(const std::string &byte_size_str, i64 &byte_size) {

```

[↑ Back to docs](config_impl_cpp_docs.md)

### `Stdout`

```

        // Log To Stdout
        bool log_to_stdout = true;
```

[↑ Back to docs](config_impl_cpp_docs.md)

### `Storage`

```

        // Storage type
        std::string storage_type = std::string(DEFAULT_STORAGE_TYPE);
```

[↑ Back to docs](config_impl_cpp_docs.md)

### `StorageType`

```
                        }
                        case GlobalOptionIndex::kStorageType: {
                            // File System Type
```

[↑ Back to docs](config_impl_cpp_docs.md)

### `String2StorageType`

```
    std::string storage_type_str = global_options_.GetStringValue(GlobalOptionIndex::kStorageType);
    return String2StorageType(storage_type_str);
}
```

[↑ Back to docs](config_impl_cpp_docs.md)

### `StringOption`

```
        std::string current_version = fmt::format("{}.{}.{}", version_major(), version_minor(), version_patch());
        std::unique_ptr<StringOption...
```

[↑ Back to docs](config_impl_cpp_docs.md)

### `System`

```
                        case GlobalOptionIndex::kStorageType: {
                            // File System Type
                            std::strin...
```

[↑ Back to docs](config_impl_cpp_docs.md)


## T

### `TEMP_DIR_OPTION_NAME`

```
        }
        std::unique_ptr<StringOption> temp_dir_option = std::make_unique<StringOption>(TEMP_DIR_OPTION_NAME, temp_dir);
        status = glo...
```

[↑ Back to docs](config_impl_cpp_docs.md)

### `TIME_ZONE_BIAS_OPTION_NAME`

```
        i64 time_zone_bias = 8;
        std::unique_ptr<IntegerOption> time_zone_bias_option = std::make_unique<IntegerOption>(TIME_ZONE_BIAS_OPTION_N...
```

[↑ Back to docs](config_impl_cpp_docs.md)

### `TIME_ZONE_OPTION_NAME`

```
        std::string time_zone_str = "UTC";
        std::unique_ptr<StringOption> time_zone_option = std::make_unique<StringOption>(TIME_ZONE_OPTION_NA...
```

[↑ Back to docs](config_impl_cpp_docs.md)

### `Temp`

```

        // Temp Dir
        std::string temp_dir = "/var/infinity/tmp";
```

[↑ Back to docs](config_impl_cpp_docs.md)

### `TempDir`

```
                        }
                        case GlobalOptionIndex::kTempDir: {
                            std::string temp_dir = "/var/infinit...
```

[↑ Back to docs](config_impl_cpp_docs.md)

### `Threshold`

```

        // WAL Compact Threshold
        i64 wal_compact_threshold = DEFAULT_WAL_FILE_SIZE_THRESHOLD;
```

[↑ Back to docs](config_impl_cpp_docs.md)

### `Time`

```

void Config::ParseTimeZoneStr(const std::string &time_zone_str, std::string &parsed_time_zone, i32 &parsed_time_zone_bias) {
    parsed_time_zone = t...
```

[↑ Back to docs](config_impl_cpp_docs.md)

### `TimeZone`

```

void Config::ParseTimeZoneStr(const std::string &time_zone_str, std::string &parsed_time_zone, i32 &parsed_time_zone_bias) {
    parsed_time_zone = t...
```

[↑ Back to docs](config_impl_cpp_docs.md)

### `TimeZoneBias`

```

                if (global_options_.GetOptionByIndex(GlobalOptionIndex::kTimeZoneBias) == nullptr) {
                    // Time zone bias
```

[↑ Back to docs](config_impl_cpp_docs.md)

### `Timezone`

```

        // Timezone
        std::string time_zone_str = "UTC";
```

[↑ Back to docs](config_impl_cpp_docs.md)

### `ToLower`

```
        std::string unit = res.ptr;
        ToLower(unit);
        if (auto it = byte_unit.find(unit); it != byte_unit.end()) {
```

[↑ Back to docs](config_impl_cpp_docs.md)

### `ToString`

```
    fmt::print(" - fulltext_index_building_worker: {}\n", FulltextIndexBuildingWorker());
    fmt::print(" - storage_type: {}\n", ToString(StorageType...
```

[↑ Back to docs](config_impl_cpp_docs.md)

### `ToUpper`

```
    parsed_time_zone = time_zone_str.substr(0, 3);
    ToUpper(parsed_time_zone);
    parsed_time_zone_bias = std::stoi(time_zone_str.substr(3, std::s...
```

[↑ Back to docs](config_impl_cpp_docs.md)

### `Type`

```
        // Flush Method At Commit
        FlushOptionType flush_option_type = FlushOptionType::kFlushAtOnce;
        std::unique_ptr<FlushOption> wal_...
```

[↑ Back to docs](config_impl_cpp_docs.md)


## U

### `UTC`

```
        // Timezone
        std::string time_zone_str = "UTC";
        std::unique_ptr<StringOption> time_zone_option = std::make_unique<StringOption>...
```

[↑ Back to docs](config_impl_cpp_docs.md)

### `Unless`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](config_impl_cpp_docs.md)

### `Unrecognized`

```
                    if (option_index == GlobalOptionIndex::kInvalid) {
                        return Status::InvalidConfig(fmt::format("Unrecognized ...
```

[↑ Back to docs](config_impl_cpp_docs.md)

### `UnrecoverableError`

```
            fmt::print("Fatal: {}", status.message());
            UnrecoverableError(status.message());
        }
```

[↑ Back to docs](config_impl_cpp_docs.md)

### `Unsupported`

```
                                } else {
                                    return Status::InvalidConfig(fmt::format("Unsupported flush option: {}", ...
```

[↑ Back to docs](config_impl_cpp_docs.md)

### `UseVFS`

```

bool Config::UseVFS() {
    std::lock_guard guard(mutex_);
```

[↑ Back to docs](config_impl_cpp_docs.md)

### `Utility`

```
    fmt::print(" - log_to_stdout: {}\n", LogToStdout());
    fmt::print(" - log_file_max_size: {}\n", Utility::FormatByteSize(LogFileMaxSize()));
    ...
```

[↑ Back to docs](config_impl_cpp_docs.md)


## V

### `VERSION_OPTION_NAME`

```
        std::string current_version = fmt::format("{}.{}.{}", version_major(), version_minor(), version_patch());
        std::unique_ptr<StringOption...
```

[↑ Back to docs](config_impl_cpp_docs.md)

### `Validate`

```
                                        std::make_unique<IntegerOption>(TIME_ZONE_BIAS_OPTION_NAME, time_zone_bias, 12, -12);
                        ...
```

[↑ Back to docs](config_impl_cpp_docs.md)

### `Version`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](config_impl_cpp_docs.md)

### `VirtualStore`

```
    }
    if (config_path.get() == nullptr || config_path->empty() || !VirtualStore::Exists(std::filesystem::absolute(*config_path))) {
        if (co...
```

[↑ Back to docs](config_impl_cpp_docs.md)


## W

### `WAL`

```

        // WAL Dir
        std::string wal_dir = "/var/infinity/wal";
```

[↑ Back to docs](config_impl_cpp_docs.md)

### `WALCompactThreshold`

```
                        }
                        case GlobalOptionIndex::kWALCompactThreshold: {
                            // WAL Compact Threshold
```

[↑ Back to docs](config_impl_cpp_docs.md)

### `WALDir`

```
                    switch (option_index) {
                        case GlobalOptionIndex::kWALDir: {
                            // WAL Dir
```

[↑ Back to docs](config_impl_cpp_docs.md)

### `WAL_COMPACT_THRESHOLD_OPTION_NAME`

```
        i64 wal_compact_threshold = DEFAULT_WAL_FILE_SIZE_THRESHOLD;
        std::unique_ptr<IntegerOption> wal_compact_threshold_option = std::make_u...
```

[↑ Back to docs](config_impl_cpp_docs.md)

### `WAL_DIR_OPTION_NAME`

```
        }
        std::unique_ptr<StringOption> wal_dir_option = std::make_unique<StringOption>(WAL_DIR_OPTION_NAME, wal_dir);
        status = global...
```

[↑ Back to docs](config_impl_cpp_docs.md)

### `WAL_FLUSH_OPTION_NAME`

```
        FlushOptionType flush_option_type = FlushOptionType::kFlushAtOnce;
        std::unique_ptr<FlushOption> wal_flush_option = std::make_unique<Fl...
```

[↑ Back to docs](config_impl_cpp_docs.md)

### `WARRANTIES`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](config_impl_cpp_docs.md)

### `WITHOUT`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](config_impl_cpp_docs.md)


## Y

### `You`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](config_impl_cpp_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
