# Keywords Index: config.cppm

**Source:** `src/main/config.cppm`
**Total Keywords:** 242

---


## A

### `ANY`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](config_cppm_docs.md)

### `All`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](config_cppm_docs.md)

### `Apache`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](config_cppm_docs.md)

### `agreed`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](config_cppm_docs.md)

### `and`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](config_cppm_docs.md)

### `apache`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](config_cppm_docs.md)

### `applicable`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](config_cppm_docs.md)

### `atomic`

```
    // record running query flag
    std::atomic<bool> record_running_query_{false};

```

[↑ Back to docs](config_cppm_docs.md)


## B

### `BASIS`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](config_cppm_docs.md)

### `BaseOption`

```
    // Get config by name
    std::tuple<BaseOption *, Status> GetConfigByName(const std::string &name);

```

[↑ Back to docs](config_cppm_docs.md)

### `BottomExecutorWorker`

```
    i64 FulltextIndexBuildingWorker();
    i64 BottomExecutorWorker();

```

[↑ Back to docs](config_cppm_docs.md)

### `Buffer`

```

    // Buffer
    i64 BufferManagerSize();
```

[↑ Back to docs](config_cppm_docs.md)

### `BufferManagerSize`

```
    // Buffer
    i64 BufferManagerSize();
    size_t LRUNum();
```

[↑ Back to docs](config_cppm_docs.md)

### `bool`

```
    LogLevel default_log_level_{LogLevel::kInfo};
    bool default_log_to_stdout_{false};
    std::string default_log_dir_ = "/var/infinity/log";
```

[↑ Back to docs](config_cppm_docs.md)

### `byte_size`

```

    static Status ParseByteSize(const std::string &byte_size_str, i64 &byte_size);

```

[↑ Back to docs](config_cppm_docs.md)

### `byte_size_str`

```

    static Status ParseByteSize(const std::string &byte_size_str, i64 &byte_size);

```

[↑ Back to docs](config_cppm_docs.md)


## C

### `CONDITIONS`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](config_cppm_docs.md)

### `CPULimit`

```

    void SetCPULimit(i64 new_cpu_limit);
    i64 CPULimit();
```

[↑ Back to docs](config_cppm_docs.md)

### `CacheResultNum`

```
    std::string ResultCache();
    i64 CacheResultNum();
    void SetCacheResult(const std::string &mode);
```

[↑ Back to docs](config_cppm_docs.md)

### `CatalogDir`

```
    std::string DataDir();
    std::string CatalogDir();
    std::string SnapshotDir();
```

[↑ Back to docs](config_cppm_docs.md)

### `CheckpointInterval`

```

    i64 CheckpointInterval();
    void SetFullCheckpointInterval(i64);
```

[↑ Back to docs](config_cppm_docs.md)

### `CleanupInterval`

```

    i64 CleanupInterval();
    void SetCleanupInterval(i64);
```

[↑ Back to docs](config_cppm_docs.md)

### `ClientPort`

```
    i64 HTTPPort();
    i64 ClientPort();
    i64 ConnectionPoolSize();
```

[↑ Back to docs](config_cppm_docs.md)

### `CompactInterval`

```

    i64 CompactInterval();
    void SetCompactInterval(i64);
```

[↑ Back to docs](config_cppm_docs.md)

### `Config`

```

export struct DefaultConfig {
    LogLevel default_log_level_{LogLevel::kInfo};
```

[↑ Back to docs](config_cppm_docs.md)

### `ConnectionPoolSize`

```
    i64 ClientPort();
    i64 ConnectionPoolSize();
    i64 PeerServerConnectionPoolSize();
```

[↑ Back to docs](config_cppm_docs.md)

### `Copyright`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](config_cppm_docs.md)

### `catalog`

```
    std::string default_log_dir_ = "/var/infinity/log";
    std::string default_catalog_dir_ = "/var/infinity/catalog";
    std::string default_snapsh...
```

[↑ Back to docs](config_cppm_docs.md)

### `chrono`

```

using namespace std::chrono;
export constexpr std::string_view profile_history_capacity_name = "profile_history_capacity";
```

[↑ Back to docs](config_cppm_docs.md)

### `compliance`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](config_cppm_docs.md)

### `config`

```

export module infinity_core:config;

```

[↑ Back to docs](config_cppm_docs.md)

### `config_path`

```

    Status Init(const std::shared_ptr<std::string> &config_path, DefaultConfig *default_config);

```

[↑ Back to docs](config_cppm_docs.md)

### `const`

```
using namespace std::chrono;
export constexpr std::string_view profile_history_capacity_name = "profile_history_capacity";
export constexpr std::strin...
```

[↑ Back to docs](config_cppm_docs.md)

### `constexpr`

```
using namespace std::chrono;
export constexpr std::string_view profile_history_capacity_name = "profile_history_capacity";
export constexpr std::strin...
```

[↑ Back to docs](config_cppm_docs.md)

### `copy`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](config_cppm_docs.md)

### `cpu_count`

```
export constexpr std::string_view enable_profile_name = "enable_profile";
export constexpr std::string_view worker_cpu_limit = "cpu_count";
export con...
```

[↑ Back to docs](config_cppm_docs.md)


## D

### `DataDir`

```
    bool ReplayWal();
    std::string DataDir();
    std::string CatalogDir();
```

[↑ Back to docs](config_cppm_docs.md)

### `Date`

```

    // Date and Time

```

[↑ Back to docs](config_cppm_docs.md)

### `DefaultConfig`

```

export struct DefaultConfig {
    LogLevel default_log_level_{LogLevel::kInfo};
```

[↑ Back to docs](config_cppm_docs.md)

### `DeltaCheckpointInterval`

```

    i64 DeltaCheckpointInterval();
    void SetDeltaCheckpointInterval(i64);
```

[↑ Back to docs](config_cppm_docs.md)

### `DeltaCheckpointThreshold`

```

    i64 DeltaCheckpointThreshold();

```

[↑ Back to docs](config_cppm_docs.md)

### `DenseIndexBuildingWorker`

```
    i64 MemIndexCapacity();
    i64 DenseIndexBuildingWorker();
    i64 SparseIndexBuildingWorker();
```

[↑ Back to docs](config_cppm_docs.md)

### `data`

```
    std::string default_snapshot_dir_ = "/var/infinity/snapshot";
    std::string default_data_dir_ = "/var/infinity/data";
    std::string default_wa...
```

[↑ Back to docs](config_cppm_docs.md)

### `default_catalog_dir_`

```
    std::string default_log_dir_ = "/var/infinity/log";
    std::string default_catalog_dir_ = "/var/infinity/catalog";
    std::string default_snapsh...
```

[↑ Back to docs](config_cppm_docs.md)

### `default_config`

```

    Status Init(const std::shared_ptr<std::string> &config_path, DefaultConfig *default_config);

```

[↑ Back to docs](config_cppm_docs.md)

### `default_data_dir_`

```
    std::string default_snapshot_dir_ = "/var/infinity/snapshot";
    std::string default_data_dir_ = "/var/infinity/data";
    std::string default_wa...
```

[↑ Back to docs](config_cppm_docs.md)

### `default_log_dir_`

```
    bool default_log_to_stdout_{false};
    std::string default_log_dir_ = "/var/infinity/log";
    std::string default_catalog_dir_ = "/var/infinity/...
```

[↑ Back to docs](config_cppm_docs.md)

### `default_log_level_`

```
export struct DefaultConfig {
    LogLevel default_log_level_{LogLevel::kInfo};
    bool default_log_to_stdout_{false};
```

[↑ Back to docs](config_cppm_docs.md)

### `default_log_to_stdout_`

```
    LogLevel default_log_level_{LogLevel::kInfo};
    bool default_log_to_stdout_{false};
    std::string default_log_dir_ = "/var/infinity/log";
```

[↑ Back to docs](config_cppm_docs.md)

### `default_persistence_dir_`

```
    std::string default_resource_dir_ = "/var/infinity/resource";
    std::string default_persistence_dir_ = "/var/infinity/persistence";
};
```

[↑ Back to docs](config_cppm_docs.md)

### `default_resource_dir_`

```
    std::string default_temp_dir_ = "/var/infinity/tmp";
    std::string default_resource_dir_ = "/var/infinity/resource";
    std::string default_per...
```

[↑ Back to docs](config_cppm_docs.md)

### `default_snapshot_dir_`

```
    std::string default_catalog_dir_ = "/var/infinity/catalog";
    std::string default_snapshot_dir_ = "/var/infinity/snapshot";
    std::string defa...
```

[↑ Back to docs](config_cppm_docs.md)

### `default_temp_dir_`

```
    std::string default_wal_dir_ = "/var/infinity/wal";
    std::string default_temp_dir_ = "/var/infinity/tmp";
    std::string default_resource_dir_...
```

[↑ Back to docs](config_cppm_docs.md)

### `default_wal_dir_`

```
    std::string default_data_dir_ = "/var/infinity/data";
    std::string default_wal_dir_ = "/var/infinity/wal";
    std::string default_temp_dir_ = ...
```

[↑ Back to docs](config_cppm_docs.md)

### `distributed`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](config_cppm_docs.md)


## E

### `either`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](config_cppm_docs.md)

### `enable_profile`

```
export constexpr std::string_view profile_history_capacity_name = "profile_history_capacity";
export constexpr std::string_view enable_profile_name = ...
```

[↑ Back to docs](config_cppm_docs.md)

### `enable_profile_name`

```
export constexpr std::string_view profile_history_capacity_name = "profile_history_capacity";
export constexpr std::string_view enable_profile_name = ...
```

[↑ Back to docs](config_cppm_docs.md)

### `except`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](config_cppm_docs.md)

### `export`

```

export module infinity_core:config;

```

[↑ Back to docs](config_cppm_docs.md)

### `express`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](config_cppm_docs.md)


## F

### `FlushMethodAtCommit`

```

    FlushOptionType FlushMethodAtCommit();

```

[↑ Back to docs](config_cppm_docs.md)

### `FlushOptionType`

```

    FlushOptionType FlushMethodAtCommit();

```

[↑ Back to docs](config_cppm_docs.md)

### `FulltextIndexBuildingWorker`

```
    i64 SparseIndexBuildingWorker();
    i64 FulltextIndexBuildingWorker();
    i64 BottomExecutorWorker();
```

[↑ Back to docs](config_cppm_docs.md)

### `false`

```
    LogLevel default_log_level_{LogLevel::kInfo};
    bool default_log_to_stdout_{false};
    std::string default_log_dir_ = "/var/infinity/log";
```

[↑ Back to docs](config_cppm_docs.md)

### `file`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](config_cppm_docs.md)

### `flag`

```
    inline bool RecordRunningQuery() { return record_running_query_; }
    void SetRecordRunningQuery(bool flag);

```

[↑ Back to docs](config_cppm_docs.md)

### `for`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](config_cppm_docs.md)


## G

### `General`

```

    // General
    std::string Version();
```

[↑ Back to docs](config_cppm_docs.md)

### `Get`

```
    void SetLogLevel(LogLevel level);
    LogLevel GetLogLevel();

```

[↑ Back to docs](config_cppm_docs.md)

### `GetAvailableMem`

```

    static u64 GetAvailableMem();

```

[↑ Back to docs](config_cppm_docs.md)

### `GetConfigByName`

```
    // Get config by name
    std::tuple<BaseOption *, Status> GetConfigByName(const std::string &name);

```

[↑ Back to docs](config_cppm_docs.md)

### `GetLogLevel`

```
    void SetLogLevel(LogLevel level);
    LogLevel GetLogLevel();

```

[↑ Back to docs](config_cppm_docs.md)

### `GetOptionIndex`

```

    GlobalOptionIndex GetOptionIndex(const std::string &var_name) const { return global_options_.GetOptionIndex(var_name); }

```

[↑ Back to docs](config_cppm_docs.md)

### `GlobalOptionIndex`

```

    GlobalOptionIndex GetOptionIndex(const std::string &var_name) const { return global_options_.GetOptionIndex(var_name); }

```

[↑ Back to docs](config_cppm_docs.md)

### `GlobalOptions`

```
    mutable std::mutex mutex_;
    GlobalOptions global_options_;
    // record running query flag
```

[↑ Back to docs](config_cppm_docs.md)

### `global_options_`

```

    GlobalOptionIndex GetOptionIndex(const std::string &var_name) const { return global_options_.GetOptionIndex(var_name); }

```

[↑ Back to docs](config_cppm_docs.md)

### `governing`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](config_cppm_docs.md)


## H

### `HTTPPort`

```
    i64 PostgresPort();
    i64 HTTPPort();
    i64 ClientPort();
```

[↑ Back to docs](config_cppm_docs.md)

### `hour_offset_`

```
public:
    hours hour_offset_{};
};
```

[↑ Back to docs](config_cppm_docs.md)

### `hours`

```
public:
    hours hour_offset_{};
};
```

[↑ Back to docs](config_cppm_docs.md)

### `https`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](config_cppm_docs.md)


## I

### `Inc`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](config_cppm_docs.md)

### `InfiniFlow`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](config_cppm_docs.md)

### `Init`

```

    Status Init(const std::shared_ptr<std::string> &config_path, DefaultConfig *default_config);

```

[↑ Back to docs](config_cppm_docs.md)

### `i32`

```

    static void ParseTimeZoneStr(const std::string &time_zone_str, std::string &parsed_time_zone, i32 &parsed_time_zone_bias);

```

[↑ Back to docs](config_cppm_docs.md)

### `i64`

```
    std::string TimeZone();
    i64 TimeZoneBias();

```

[↑ Back to docs](config_cppm_docs.md)

### `implied`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](config_cppm_docs.md)

### `import`

```

import :status;
import :virtual_store;
```

[↑ Back to docs](config_cppm_docs.md)

### `infinity`

```

export module infinity_core:config;

```

[↑ Back to docs](config_cppm_docs.md)

### `infinity_core`

```

export module infinity_core:config;

```

[↑ Back to docs](config_cppm_docs.md)

### `inline`

```
    i64 CPULimit();
    inline bool RecordRunningQuery() { return record_running_query_; }
    void SetRecordRunningQuery(bool flag);
```

[↑ Back to docs](config_cppm_docs.md)


## K

### `KIND`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](config_cppm_docs.md)


## L

### `LICENSE`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](config_cppm_docs.md)

### `LRUNum`

```
    i64 BufferManagerSize();
    size_t LRUNum();
    std::string TempDir();
```

[↑ Back to docs](config_cppm_docs.md)

### `License`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](config_cppm_docs.md)

### `Licensed`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](config_cppm_docs.md)

### `Log`

```
export struct DefaultConfig {
    LogLevel default_log_level_{LogLevel::kInfo};
    bool default_log_to_stdout_{false};
```

[↑ Back to docs](config_cppm_docs.md)

### `LogDir`

```
    std::string LogFileName();
    std::string LogDir();
    std::string LogFilePath();
```

[↑ Back to docs](config_cppm_docs.md)

### `LogFileMaxSize`

```

    i64 LogFileMaxSize();
    i64 LogFileRotateCount();
```

[↑ Back to docs](config_cppm_docs.md)

### `LogFileName`

```
    // Log
    std::string LogFileName();
    std::string LogDir();
```

[↑ Back to docs](config_cppm_docs.md)

### `LogFilePath`

```
    std::string LogDir();
    std::string LogFilePath();

```

[↑ Back to docs](config_cppm_docs.md)

### `LogFileRotateCount`

```
    i64 LogFileMaxSize();
    i64 LogFileRotateCount();

```

[↑ Back to docs](config_cppm_docs.md)

### `LogLevel`

```
export struct DefaultConfig {
    LogLevel default_log_level_{LogLevel::kInfo};
    bool default_log_to_stdout_{false};
```

[↑ Back to docs](config_cppm_docs.md)

### `LogToStdout`

```

    void SetLogToStdout(bool log_to_stdout);
    bool LogToStdout();
```

[↑ Back to docs](config_cppm_docs.md)

### `language`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](config_cppm_docs.md)

### `law`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](config_cppm_docs.md)

### `level`

```
export constexpr std::string_view worker_cpu_limit = "cpu_count";
export constexpr std::string_view log_level = "log_level";

```

[↑ Back to docs](config_cppm_docs.md)

### `licenses`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](config_cppm_docs.md)

### `limitations`

```
// See the License for the specific language governing permissions and
// limitations under the License.

```

[↑ Back to docs](config_cppm_docs.md)

### `log`

```
export constexpr std::string_view worker_cpu_limit = "cpu_count";
export constexpr std::string_view log_level = "log_level";

```

[↑ Back to docs](config_cppm_docs.md)

### `log_level`

```
export constexpr std::string_view worker_cpu_limit = "cpu_count";
export constexpr std::string_view log_level = "log_level";

```

[↑ Back to docs](config_cppm_docs.md)

### `log_to_stdout`

```
    LogLevel default_log_level_{LogLevel::kInfo};
    bool default_log_to_stdout_{false};
    std::string default_log_dir_ = "/var/infinity/log";
```

[↑ Back to docs](config_cppm_docs.md)


## M

### `MemIndexCapacity`

```

    i64 MemIndexCapacity();
    i64 DenseIndexBuildingWorker();
```

[↑ Back to docs](config_cppm_docs.md)

### `MemIndexMemoryQuota`

```

    i64 MemIndexMemoryQuota();

```

[↑ Back to docs](config_cppm_docs.md)

### `may`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](config_cppm_docs.md)

### `mode`

```
    i64 CacheResultNum();
    void SetCacheResult(const std::string &mode);

```

[↑ Back to docs](config_cppm_docs.md)

### `module`

```

export module infinity_core:config;

```

[↑ Back to docs](config_cppm_docs.md)

### `mutable`

```
private:
    mutable std::mutex mutex_;
    GlobalOptions global_options_;
```

[↑ Back to docs](config_cppm_docs.md)

### `mutex`

```
private:
    mutable std::mutex mutex_;
    GlobalOptions global_options_;
```

[↑ Back to docs](config_cppm_docs.md)

### `mutex_`

```
private:
    mutable std::mutex mutex_;
    GlobalOptions global_options_;
```

[↑ Back to docs](config_cppm_docs.md)


## N

### `Network`

```

    // Network
    std::string ServerAddress();
```

[↑ Back to docs](config_cppm_docs.md)

### `name`

```

namespace infinity {

```

[↑ Back to docs](config_cppm_docs.md)

### `namespace`

```

namespace infinity {

```

[↑ Back to docs](config_cppm_docs.md)

### `new_cpu_limit`

```

    void SetCPULimit(i64 new_cpu_limit);
    i64 CPULimit();
```

[↑ Back to docs](config_cppm_docs.md)

### `not`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](config_cppm_docs.md)


## O

### `ObjectStorageAccessKey`

```
    std::string ObjectStorageBucket();
    std::string ObjectStorageAccessKey();
    std::string ObjectStorageSecretKey();
```

[↑ Back to docs](config_cppm_docs.md)

### `ObjectStorageBucket`

```
    std::string ObjectStorageUrl();
    std::string ObjectStorageBucket();
    std::string ObjectStorageAccessKey();
```

[↑ Back to docs](config_cppm_docs.md)

### `ObjectStorageHttps`

```
    std::string ObjectStorageSecretKey();
    bool ObjectStorageHttps();

```

[↑ Back to docs](config_cppm_docs.md)

### `ObjectStorageSecretKey`

```
    std::string ObjectStorageAccessKey();
    std::string ObjectStorageSecretKey();
    bool ObjectStorageHttps();
```

[↑ Back to docs](config_cppm_docs.md)

### `ObjectStorageUrl`

```
    StorageType StorageType();
    std::string ObjectStorageUrl();
    std::string ObjectStorageBucket();
```

[↑ Back to docs](config_cppm_docs.md)

### `OptimizeIndexInterval`

```

    i64 OptimizeIndexInterval();
    void SetOptimizeInterval(i64);
```

[↑ Back to docs](config_cppm_docs.md)

### `obtain`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](config_cppm_docs.md)

### `options`

```
import :virtual_store;
import :options;

```

[↑ Back to docs](config_cppm_docs.md)

### `org`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](config_cppm_docs.md)


## P

### `ParseByteSize`

```

    static Status ParseByteSize(const std::string &byte_size_str, i64 &byte_size);

```

[↑ Back to docs](config_cppm_docs.md)

### `ParseTimeInfo`

```

    static Status ParseTimeInfo(const std::string &time_info, i64 &time_seconds);

```

[↑ Back to docs](config_cppm_docs.md)

### `ParseTimeZoneStr`

```

    static void ParseTimeZoneStr(const std::string &time_zone_str, std::string &parsed_time_zone, i32 &parsed_time_zone_bias);

```

[↑ Back to docs](config_cppm_docs.md)

### `PeerConnectTimeout`

```
    i64 PeerRetryCount();
    i64 PeerConnectTimeout();
    i64 PeerRecvTimeout();
```

[↑ Back to docs](config_cppm_docs.md)

### `PeerRecvTimeout`

```
    i64 PeerConnectTimeout();
    i64 PeerRecvTimeout();
    i64 PeerSendTimeout();
```

[↑ Back to docs](config_cppm_docs.md)

### `PeerRetryCount`

```
    i64 PeerRetryDelay();
    i64 PeerRetryCount();
    i64 PeerConnectTimeout();
```

[↑ Back to docs](config_cppm_docs.md)

### `PeerRetryDelay`

```

    i64 PeerRetryDelay();
    i64 PeerRetryCount();
```

[↑ Back to docs](config_cppm_docs.md)

### `PeerSendTimeout`

```
    i64 PeerRecvTimeout();
    i64 PeerSendTimeout();

```

[↑ Back to docs](config_cppm_docs.md)

### `PeerServerConnectionPoolSize`

```
    i64 ConnectionPoolSize();
    i64 PeerServerConnectionPoolSize();

```

[↑ Back to docs](config_cppm_docs.md)

### `PeerServerIP`

```
    std::string ServerAddress();
    std::string PeerServerIP();
    i64 PeerServerPort();
```

[↑ Back to docs](config_cppm_docs.md)

### `PeerServerPort`

```
    std::string PeerServerIP();
    i64 PeerServerPort();
    i64 PostgresPort();
```

[↑ Back to docs](config_cppm_docs.md)

### `Persistence`

```

    // Persistence
    std::string PersistenceDir();
```

[↑ Back to docs](config_cppm_docs.md)

### `PersistenceDir`

```
    // Persistence
    std::string PersistenceDir();
    i64 PersistenceObjectSizeLimit();
```

[↑ Back to docs](config_cppm_docs.md)

### `PersistenceObjectSizeLimit`

```
    std::string PersistenceDir();
    i64 PersistenceObjectSizeLimit();
    bool UseVFS();
```

[↑ Back to docs](config_cppm_docs.md)

### `PostgresPort`

```
    i64 PeerServerPort();
    i64 PostgresPort();
    i64 HTTPPort();
```

[↑ Back to docs](config_cppm_docs.md)

### `PrintAll`

```

    void PrintAll();

```

[↑ Back to docs](config_cppm_docs.md)

### `parsed_time_zone`

```

    static void ParseTimeZoneStr(const std::string &time_zone_str, std::string &parsed_time_zone, i32 &parsed_time_zone_bias);

```

[↑ Back to docs](config_cppm_docs.md)

### `parsed_time_zone_bias`

```

    static void ParseTimeZoneStr(const std::string &time_zone_str, std::string &parsed_time_zone, i32 &parsed_time_zone_bias);

```

[↑ Back to docs](config_cppm_docs.md)

### `permissions`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](config_cppm_docs.md)

### `persistence`

```
    std::string default_resource_dir_ = "/var/infinity/resource";
    std::string default_persistence_dir_ = "/var/infinity/persistence";
};
```

[↑ Back to docs](config_cppm_docs.md)

### `private`

```

private:
    // static void ParseTimeZoneStr(const std::string &time_zone_str);
```

[↑ Back to docs](config_cppm_docs.md)

### `profile_history_capacity`

```
using namespace std::chrono;
export constexpr std::string_view profile_history_capacity_name = "profile_history_capacity";
export constexpr std::strin...
```

[↑ Back to docs](config_cppm_docs.md)

### `profile_history_capacity_name`

```
using namespace std::chrono;
export constexpr std::string_view profile_history_capacity_name = "profile_history_capacity";
export constexpr std::strin...
```

[↑ Back to docs](config_cppm_docs.md)

### `public`

```
export struct Config {
public:
    Config();
```

[↑ Back to docs](config_cppm_docs.md)


## Q

### `query`

```
    i64 CPULimit();
    inline bool RecordRunningQuery() { return record_running_query_; }
    void SetRecordRunningQuery(bool flag);
```

[↑ Back to docs](config_cppm_docs.md)


## R

### `RecordRunningQuery`

```
    i64 CPULimit();
    inline bool RecordRunningQuery() { return record_running_query_; }
    void SetRecordRunningQuery(bool flag);
```

[↑ Back to docs](config_cppm_docs.md)

### `ReplayWal`

```
    // Storage
    bool ReplayWal();
    std::string DataDir();
```

[↑ Back to docs](config_cppm_docs.md)

### `Resource`

```

    // Resource
    std::string ResourcePath();
```

[↑ Back to docs](config_cppm_docs.md)

### `ResourcePath`

```
    // Resource
    std::string ResourcePath();

```

[↑ Back to docs](config_cppm_docs.md)

### `ResultCache`

```

    std::string ResultCache();
    i64 CacheResultNum();
```

[↑ Back to docs](config_cppm_docs.md)

### `record`

```
    i64 CPULimit();
    inline bool RecordRunningQuery() { return record_running_query_; }
    void SetRecordRunningQuery(bool flag);
```

[↑ Back to docs](config_cppm_docs.md)

### `record_running_query_`

```
    i64 CPULimit();
    inline bool RecordRunningQuery() { return record_running_query_; }
    void SetRecordRunningQuery(bool flag);
```

[↑ Back to docs](config_cppm_docs.md)

### `required`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](config_cppm_docs.md)

### `reserved`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](config_cppm_docs.md)

### `resource`

```
    std::string default_temp_dir_ = "/var/infinity/tmp";
    std::string default_resource_dir_ = "/var/infinity/resource";
    std::string default_per...
```

[↑ Back to docs](config_cppm_docs.md)

### `return`

```
    i64 CPULimit();
    inline bool RecordRunningQuery() { return record_running_query_; }
    void SetRecordRunningQuery(bool flag);
```

[↑ Back to docs](config_cppm_docs.md)

### `rights`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](config_cppm_docs.md)

### `running`

```
    i64 CPULimit();
    inline bool RecordRunningQuery() { return record_running_query_; }
    void SetRecordRunningQuery(bool flag);
```

[↑ Back to docs](config_cppm_docs.md)


## S

### `See`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](config_cppm_docs.md)

### `ServerAddress`

```
    // Network
    std::string ServerAddress();
    std::string PeerServerIP();
```

[↑ Back to docs](config_cppm_docs.md)

### `ServerMode`

```
    std::string Version();
    std::string ServerMode();
    std::string TimeZone();
```

[↑ Back to docs](config_cppm_docs.md)

### `SetCPULimit`

```

    void SetCPULimit(i64 new_cpu_limit);
    i64 CPULimit();
```

[↑ Back to docs](config_cppm_docs.md)

### `SetCacheResult`

```
    i64 CacheResultNum();
    void SetCacheResult(const std::string &mode);

```

[↑ Back to docs](config_cppm_docs.md)

### `SetCleanupInterval`

```
    i64 CleanupInterval();
    void SetCleanupInterval(i64);

```

[↑ Back to docs](config_cppm_docs.md)

### `SetCompactInterval`

```
    i64 CompactInterval();
    void SetCompactInterval(i64);

```

[↑ Back to docs](config_cppm_docs.md)

### `SetDeltaCheckpointInterval`

```
    i64 DeltaCheckpointInterval();
    void SetDeltaCheckpointInterval(i64);

```

[↑ Back to docs](config_cppm_docs.md)

### `SetFullCheckpointInterval`

```
    i64 CheckpointInterval();
    void SetFullCheckpointInterval(i64);

```

[↑ Back to docs](config_cppm_docs.md)

### `SetLogLevel`

```

    void SetLogLevel(LogLevel level);
    LogLevel GetLogLevel();
```

[↑ Back to docs](config_cppm_docs.md)

### `SetLogToStdout`

```

    void SetLogToStdout(bool log_to_stdout);
    bool LogToStdout();
```

[↑ Back to docs](config_cppm_docs.md)

### `SetOptimizeInterval`

```
    i64 OptimizeIndexInterval();
    void SetOptimizeInterval(i64);

```

[↑ Back to docs](config_cppm_docs.md)

### `SetOption`

```

    void SetOption(const std::string &var_name, const std::string &value);

```

[↑ Back to docs](config_cppm_docs.md)

### `SetRecordRunningQuery`

```
    inline bool RecordRunningQuery() { return record_running_query_; }
    void SetRecordRunningQuery(bool flag);

```

[↑ Back to docs](config_cppm_docs.md)

### `SetTimeZone`

```

    void SetTimeZone(const std::string &value);

```

[↑ Back to docs](config_cppm_docs.md)

### `SetTimeZoneBias`

```

    void SetTimeZoneBias(i64);

```

[↑ Back to docs](config_cppm_docs.md)

### `SetTimeZoneOuter`

```

    static void SetTimeZoneOuter(const std::string &value);

```

[↑ Back to docs](config_cppm_docs.md)

### `SnapshotDir`

```
    std::string CatalogDir();
    std::string SnapshotDir();

```

[↑ Back to docs](config_cppm_docs.md)

### `SparseIndexBuildingWorker`

```
    i64 DenseIndexBuildingWorker();
    i64 SparseIndexBuildingWorker();
    i64 FulltextIndexBuildingWorker();
```

[↑ Back to docs](config_cppm_docs.md)

### `Status`

```

    Status Init(const std::shared_ptr<std::string> &config_path, DefaultConfig *default_config);

```

[↑ Back to docs](config_cppm_docs.md)

### `Storage`

```

    // Storage
    bool ReplayWal();
```

[↑ Back to docs](config_cppm_docs.md)

### `StorageType`

```

    StorageType StorageType();
    std::string ObjectStorageUrl();
```

[↑ Back to docs](config_cppm_docs.md)

### `shared_ptr`

```

    Status Init(const std::shared_ptr<std::string> &config_path, DefaultConfig *default_config);

```

[↑ Back to docs](config_cppm_docs.md)

### `size_t`

```
    i64 BufferManagerSize();
    size_t LRUNum();
    std::string TempDir();
```

[↑ Back to docs](config_cppm_docs.md)

### `snapshot`

```
    std::string default_catalog_dir_ = "/var/infinity/catalog";
    std::string default_snapshot_dir_ = "/var/infinity/snapshot";
    std::string defa...
```

[↑ Back to docs](config_cppm_docs.md)

### `software`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](config_cppm_docs.md)

### `specific`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](config_cppm_docs.md)

### `static`

```

    static void SetTimeZoneOuter(const std::string &value);

```

[↑ Back to docs](config_cppm_docs.md)

### `status`

```

import :status;
import :virtual_store;
```

[↑ Back to docs](config_cppm_docs.md)

### `std`

```

using namespace std::chrono;
export constexpr std::string_view profile_history_capacity_name = "profile_history_capacity";
```

[↑ Back to docs](config_cppm_docs.md)

### `string`

```
using namespace std::chrono;
export constexpr std::string_view profile_history_capacity_name = "profile_history_capacity";
export constexpr std::strin...
```

[↑ Back to docs](config_cppm_docs.md)

### `string_view`

```
using namespace std::chrono;
export constexpr std::string_view profile_history_capacity_name = "profile_history_capacity";
export constexpr std::strin...
```

[↑ Back to docs](config_cppm_docs.md)

### `struct`

```

export struct DefaultConfig {
    LogLevel default_log_level_{LogLevel::kInfo};
```

[↑ Back to docs](config_cppm_docs.md)


## T

### `TempDir`

```
    size_t LRUNum();
    std::string TempDir();

```

[↑ Back to docs](config_cppm_docs.md)

### `Time`

```
    std::string ServerMode();
    std::string TimeZone();
    i64 TimeZoneBias();
```

[↑ Back to docs](config_cppm_docs.md)

### `TimeZone`

```
    std::string ServerMode();
    std::string TimeZone();
    i64 TimeZoneBias();
```

[↑ Back to docs](config_cppm_docs.md)

### `TimeZoneBias`

```
    std::string TimeZone();
    i64 TimeZoneBias();

```

[↑ Back to docs](config_cppm_docs.md)

### `the`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](config_cppm_docs.md)

### `third_party`

```

import third_party;

```

[↑ Back to docs](config_cppm_docs.md)

### `this`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](config_cppm_docs.md)

### `time_info`

```

    static Status ParseTimeInfo(const std::string &time_info, i64 &time_seconds);

```

[↑ Back to docs](config_cppm_docs.md)

### `time_seconds`

```

    static Status ParseTimeInfo(const std::string &time_info, i64 &time_seconds);

```

[↑ Back to docs](config_cppm_docs.md)

### `time_zone_str`

```

    static void ParseTimeZoneStr(const std::string &time_zone_str, std::string &parsed_time_zone, i32 &parsed_time_zone_bias);

```

[↑ Back to docs](config_cppm_docs.md)

### `tmp`

```
    std::string default_wal_dir_ = "/var/infinity/wal";
    std::string default_temp_dir_ = "/var/infinity/tmp";
    std::string default_resource_dir_...
```

[↑ Back to docs](config_cppm_docs.md)

### `tuple`

```
    // Get config by name
    std::tuple<BaseOption *, Status> GetConfigByName(const std::string &name);

```

[↑ Back to docs](config_cppm_docs.md)


## U

### `Unless`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](config_cppm_docs.md)

### `UseVFS`

```
    i64 PersistenceObjectSizeLimit();
    bool UseVFS();

```

[↑ Back to docs](config_cppm_docs.md)

### `u64`

```

    static u64 GetAvailableMem();

```

[↑ Back to docs](config_cppm_docs.md)

### `under`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](config_cppm_docs.md)

### `use`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](config_cppm_docs.md)

### `using`

```

using namespace std::chrono;
export constexpr std::string_view profile_history_capacity_name = "profile_history_capacity";
```

[↑ Back to docs](config_cppm_docs.md)


## V

### `Version`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](config_cppm_docs.md)

### `value`

```

    void SetTimeZone(const std::string &value);

```

[↑ Back to docs](config_cppm_docs.md)

### `var`

```
    bool default_log_to_stdout_{false};
    std::string default_log_dir_ = "/var/infinity/log";
    std::string default_catalog_dir_ = "/var/infinity/...
```

[↑ Back to docs](config_cppm_docs.md)

### `var_name`

```

    GlobalOptionIndex GetOptionIndex(const std::string &var_name) const { return global_options_.GetOptionIndex(var_name); }

```

[↑ Back to docs](config_cppm_docs.md)

### `virtual_store`

```
import :status;
import :virtual_store;
import :options;
```

[↑ Back to docs](config_cppm_docs.md)

### `void`

```

    void PrintAll();

```

[↑ Back to docs](config_cppm_docs.md)


## W

### `WAL`

```

    // WAL
    std::string WALDir();
```

[↑ Back to docs](config_cppm_docs.md)

### `WALCompactThreshold`

```

    i64 WALCompactThreshold();

```

[↑ Back to docs](config_cppm_docs.md)

### `WALDir`

```
    // WAL
    std::string WALDir();

```

[↑ Back to docs](config_cppm_docs.md)

### `WARRANTIES`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](config_cppm_docs.md)

### `WITHOUT`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](config_cppm_docs.md)

### `wal`

```
    std::string default_data_dir_ = "/var/infinity/data";
    std::string default_wal_dir_ = "/var/infinity/wal";
    std::string default_temp_dir_ = ...
```

[↑ Back to docs](config_cppm_docs.md)

### `with`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](config_cppm_docs.md)

### `worker_cpu_limit`

```
export constexpr std::string_view enable_profile_name = "enable_profile";
export constexpr std::string_view worker_cpu_limit = "cpu_count";
export con...
```

[↑ Back to docs](config_cppm_docs.md)

### `writing`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](config_cppm_docs.md)

### `www`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](config_cppm_docs.md)


## Y

### `You`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](config_cppm_docs.md)

### `you`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](config_cppm_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
