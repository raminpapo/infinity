# Keywords Index: config_ut.cpp

**Source:** `src/unit_test/main/config_ut.cpp`
**Total Keywords:** 193

---


## A

### `ANY`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](config_ut_cpp_docs.md)

### `ASSERT_FALSE`

```
    auto status = config.Init(path, nullptr);
    ASSERT_FALSE(status.ok());
}
```

[↑ Back to docs](config_ut_cpp_docs.md)

### `ASSERT_TRUE`

```
    auto status = config.Init(path, nullptr);
    ASSERT_TRUE(status.ok());

```

[↑ Back to docs](config_ut_cpp_docs.md)

### `All`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](config_ut_cpp_docs.md)

### `Apache`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](config_ut_cpp_docs.md)

### `agreed`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](config_ut_cpp_docs.md)

### `and`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](config_ut_cpp_docs.md)

### `apache`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](config_ut_cpp_docs.md)

### `applicable`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](config_ut_cpp_docs.md)

### `auto`

```
    Config config;
    auto status = config.Init(path, nullptr);
    ASSERT_TRUE(status.ok());
```

[↑ Back to docs](config_ut_cpp_docs.md)


## B

### `BASIS`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](config_ut_cpp_docs.md)

### `BaseTest`

```
using namespace infinity;
class ConfigTest : public BaseTest {};

```

[↑ Back to docs](config_ut_cpp_docs.md)

### `BufferManagerSize`

```
    // buffer
    EXPECT_EQ(config.BufferManagerSize(), 8 * 1024l * 1024l * 1024l);
    EXPECT_EQ(config.LRUNum(), 7);
```

[↑ Back to docs](config_ut_cpp_docs.md)

### `base_test`

```

import :ut.base_test;
import :config;
```

[↑ Back to docs](config_ut_cpp_docs.md)

### `buffer`

```

    // buffer
    EXPECT_EQ(config.BufferManagerSize(), 8 * 1024l * 1024l * 1024l);
```

[↑ Back to docs](config_ut_cpp_docs.md)


## C

### `CONDITIONS`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](config_ut_cpp_docs.md)

### `CPULimit`

```
    EXPECT_EQ(config.TimeZoneBias(), 8);
    EXPECT_EQ(config.CPULimit(), std::thread::hardware_concurrency());

```

[↑ Back to docs](config_ut_cpp_docs.md)

### `CacheResultNum`

```
    EXPECT_EQ(config.ResultCache(), "off");
    EXPECT_EQ(config.CacheResultNum(), 10000);
}
```

[↑ Back to docs](config_ut_cpp_docs.md)

### `CheckpointInterval`

```
    EXPECT_EQ(config.WALDir(), "/var/infinity/wal");
    EXPECT_EQ(config.CheckpointInterval(), 86400l);
    EXPECT_EQ(config.WALCompactThreshold(), 1...
```

[↑ Back to docs](config_ut_cpp_docs.md)

### `CleanupInterval`

```
    EXPECT_EQ(config.OptimizeIndexInterval(), 10);
    EXPECT_EQ(config.CleanupInterval(), 60);
    EXPECT_EQ(config.CompactInterval(), 120);
```

[↑ Back to docs](config_ut_cpp_docs.md)

### `ClientPort`

```
    EXPECT_EQ(config.HTTPPort(), 23820u);
    EXPECT_EQ(config.ClientPort(), 23817u);

```

[↑ Back to docs](config_ut_cpp_docs.md)

### `CompactInterval`

```
    EXPECT_EQ(config.CleanupInterval(), 60);
    EXPECT_EQ(config.CompactInterval(), 120);
    EXPECT_EQ(config.MemIndexCapacity(), 1048576);
```

[↑ Back to docs](config_ut_cpp_docs.md)

### `Config`

```
using namespace infinity;
class ConfigTest : public BaseTest {};

```

[↑ Back to docs](config_ut_cpp_docs.md)

### `ConfigTest`

```
using namespace infinity;
class ConfigTest : public BaseTest {};

```

[↑ Back to docs](config_ut_cpp_docs.md)

### `ConnectionPoolSize`

```
    EXPECT_EQ(config.ClientPort(), 23817u);
    EXPECT_EQ(config.ConnectionPoolSize(), 128);

```

[↑ Back to docs](config_ut_cpp_docs.md)

### `Copyright`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](config_ut_cpp_docs.md)

### `class`

```
using namespace infinity;
class ConfigTest : public BaseTest {};

```

[↑ Back to docs](config_ut_cpp_docs.md)

### `code`

```
    auto status = config_invalid_version.Init(path, nullptr);
    EXPECT_EQ(status.code(), ErrorCode::kMismatchVersion);

```

[↑ Back to docs](config_ut_cpp_docs.md)

### `compilation_config`

```

import compilation_config;

```

[↑ Back to docs](config_ut_cpp_docs.md)

### `compliance`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](config_ut_cpp_docs.md)

### `config`

```

module infinity_core:ut.config;

```

[↑ Back to docs](config_ut_cpp_docs.md)

### `config_bytesize`

```
    std::shared_ptr<std::string> path = std::make_shared<std::string>(std::string(test_data_path()) + "/config/test_conf_out_of_bound_bytesize.toml");...
```

[↑ Back to docs](config_ut_cpp_docs.md)

### `config_invalid_bytesize`

```

    Config config_invalid_bytesize;
    path = std::make_shared<std::string>(std::string(test_data_path()) + "/config/test_conf_invalid_bytesize.toml...
```

[↑ Back to docs](config_ut_cpp_docs.md)

### `config_invalid_log_level`

```

    Config config_invalid_log_level;
    path = std::make_shared<std::string>(std::string(test_data_path()) + "/config/test_conf_invalid_log_level.to...
```

[↑ Back to docs](config_ut_cpp_docs.md)

### `config_invalid_server_address`

```

    Config config_invalid_server_address;
    path = std::make_shared<std::string>(std::string(test_data_path()) + "/config/test_conf_invalid_server_...
```

[↑ Back to docs](config_ut_cpp_docs.md)

### `config_invalid_timeinfo`

```

    Config config_invalid_timeinfo;
    path = std::make_shared<std::string>(std::string(test_data_path()) + "/config/test_conf_invalid_timeinfo.toml...
```

[↑ Back to docs](config_ut_cpp_docs.md)

### `config_invalid_timezone`

```

    Config config_invalid_timezone;
    path = std::make_shared<std::string>(std::string(test_data_path()) + "/config/test_conf_invalid_timezone.toml...
```

[↑ Back to docs](config_ut_cpp_docs.md)

### `config_invalid_version`

```
    std::shared_ptr<std::string> path = std::make_shared<std::string>(std::string(test_data_path()) + "/config/test_conf_invalid_version.toml");
    C...
```

[↑ Back to docs](config_ut_cpp_docs.md)

### `config_number`

```

    Config config_number;
    path = std::make_shared<std::string>(std::string(test_data_path()) + "/config/test_conf_out_of_bound_number.toml");
```

[↑ Back to docs](config_ut_cpp_docs.md)

### `config_timeinfo`

```

    Config config_timeinfo;
    path = std::make_shared<std::string>(std::string(test_data_path()) + "/config/test_conf_out_of_bound_timeinfo.toml");
```

[↑ Back to docs](config_ut_cpp_docs.md)

### `config_timezone`

```

    Config config_timezone;
    path = std::make_shared<std::string>(std::string(test_data_path()) + "/config/test_conf_out_of_bound_timezone.toml");
```

[↑ Back to docs](config_ut_cpp_docs.md)

### `config_walflush`

```

    Config config_walflush;
    path = std::make_shared<std::string>(std::string(test_data_path()) + "/config/test_conf_out_of_bound_walflush.toml");
```

[↑ Back to docs](config_ut_cpp_docs.md)

### `copy`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](config_ut_cpp_docs.md)


## D

### `DEFAULT_PEER_CONNECT_TIMEOUT`

```
    EXPECT_EQ(config.PeerRetryCount(), DEFAULT_PEER_RETRY_COUNT);
    EXPECT_EQ(config.PeerConnectTimeout(), DEFAULT_PEER_CONNECT_TIMEOUT);
    EXPECT...
```

[↑ Back to docs](config_ut_cpp_docs.md)

### `DEFAULT_PEER_RECV_TIMEOUT`

```
    EXPECT_EQ(config.PeerConnectTimeout(), DEFAULT_PEER_CONNECT_TIMEOUT);
    EXPECT_EQ(config.PeerRecvTimeout(), DEFAULT_PEER_RECV_TIMEOUT);
    EXPE...
```

[↑ Back to docs](config_ut_cpp_docs.md)

### `DEFAULT_PEER_RETRY_COUNT`

```
    EXPECT_EQ(config.PeerRetryDelay(), DEFAULT_PEER_RETRY_DELAY);
    EXPECT_EQ(config.PeerRetryCount(), DEFAULT_PEER_RETRY_COUNT);
    EXPECT_EQ(conf...
```

[↑ Back to docs](config_ut_cpp_docs.md)

### `DEFAULT_PEER_RETRY_DELAY`

```

    EXPECT_EQ(config.PeerRetryDelay(), DEFAULT_PEER_RETRY_DELAY);
    EXPECT_EQ(config.PeerRetryCount(), DEFAULT_PEER_RETRY_COUNT);
```

[↑ Back to docs](config_ut_cpp_docs.md)

### `DEFAULT_PEER_SEND_TIMEOUT`

```
    EXPECT_EQ(config.PeerRecvTimeout(), DEFAULT_PEER_RECV_TIMEOUT);
    EXPECT_EQ(config.PeerSendTimeout(), DEFAULT_PEER_SEND_TIMEOUT);

```

[↑ Back to docs](config_ut_cpp_docs.md)

### `DataDir`

```
    // Storage
    EXPECT_EQ(config.DataDir(), "/var/infinity/data");
    EXPECT_EQ(config.WALDir(), "/var/infinity/wal");
```

[↑ Back to docs](config_ut_cpp_docs.md)

### `data`

```
    // Storage
    EXPECT_EQ(config.DataDir(), "/var/infinity/data");
    EXPECT_EQ(config.WALDir(), "/var/infinity/wal");
```

[↑ Back to docs](config_ut_cpp_docs.md)

### `default_values`

```
import :virtual_store;
import :default_values;

```

[↑ Back to docs](config_ut_cpp_docs.md)

### `distributed`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](config_ut_cpp_docs.md)


## E

### `EXPECT_EQ`

```

    EXPECT_EQ(config.Version(), "0.6.5");
    EXPECT_EQ(config.TimeZone(), "UTC");
```

[↑ Back to docs](config_ut_cpp_docs.md)

### `ErrorCode`

```
    auto status = config_invalid_version.Init(path, nullptr);
    EXPECT_EQ(status.code(), ErrorCode::kMismatchVersion);

```

[↑ Back to docs](config_ut_cpp_docs.md)

### `either`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](config_ut_cpp_docs.md)

### `except`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](config_ut_cpp_docs.md)

### `express`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](config_ut_cpp_docs.md)


## F

### `false`

```
    EXPECT_EQ(config.LogFilePath(), "/var/infinity/log/infinity.log");
    EXPECT_EQ(config.LogToStdout(), false);
    EXPECT_EQ(config.LogFileMaxSize...
```

[↑ Back to docs](config_ut_cpp_docs.md)

### `file`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](config_ut_cpp_docs.md)

### `for`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](config_ut_cpp_docs.md)


## G

### `GetLogLevel`

```
    EXPECT_EQ(config.LogFileRotateCount(), 8l);
    EXPECT_EQ(config.GetLogLevel(), LogLevel::kInfo);

```

[↑ Back to docs](config_ut_cpp_docs.md)

### `governing`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](config_ut_cpp_docs.md)

### `gtest_expand`

```

#include "unit_test/gtest_expand.h"

```

[↑ Back to docs](config_ut_cpp_docs.md)


## H

### `HTTPPort`

```
    EXPECT_EQ(config.PostgresPort(), 5432);
    EXPECT_EQ(config.HTTPPort(), 23820u);
    EXPECT_EQ(config.ClientPort(), 23817u);
```

[↑ Back to docs](config_ut_cpp_docs.md)

### `hardware_concurrency`

```
    EXPECT_EQ(config.TimeZoneBias(), 8);
    EXPECT_EQ(config.CPULimit(), std::thread::hardware_concurrency());

```

[↑ Back to docs](config_ut_cpp_docs.md)

### `https`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](config_ut_cpp_docs.md)


## I

### `Inc`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](config_ut_cpp_docs.md)

### `InfiniFlow`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](config_ut_cpp_docs.md)

### `Init`

```
    Config config;
    auto status = config.Init(path, nullptr);
    ASSERT_TRUE(status.ok());
```

[↑ Back to docs](config_ut_cpp_docs.md)

### `implied`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](config_ut_cpp_docs.md)

### `import`

```

import :ut.base_test;
import :config;
```

[↑ Back to docs](config_ut_cpp_docs.md)

### `include`

```

#include "unit_test/gtest_expand.h"

```

[↑ Back to docs](config_ut_cpp_docs.md)

### `infinity`

```

module infinity_core:ut.config;

```

[↑ Back to docs](config_ut_cpp_docs.md)

### `infinity_conf`

```
    using namespace infinity;
    std::shared_ptr<std::string> path = std::make_shared<std::string>(std::string(test_data_path()) + "/config/infinity_...
```

[↑ Back to docs](config_ut_cpp_docs.md)

### `infinity_core`

```

module infinity_core:ut.config;

```

[↑ Back to docs](config_ut_cpp_docs.md)

### `infinity_exception`

```
import :config;
import :infinity_exception;
import third_party;
```

[↑ Back to docs](config_ut_cpp_docs.md)


## K

### `KIND`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](config_ut_cpp_docs.md)


## L

### `LICENSE`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](config_ut_cpp_docs.md)

### `LRUNum`

```
    EXPECT_EQ(config.BufferManagerSize(), 8 * 1024l * 1024l * 1024l);
    EXPECT_EQ(config.LRUNum(), 7);
    EXPECT_EQ(config.TempDir(), "/var/infinit...
```

[↑ Back to docs](config_ut_cpp_docs.md)

### `License`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](config_ut_cpp_docs.md)

### `Licensed`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](config_ut_cpp_docs.md)

### `Log`

```

    // Log
    EXPECT_EQ(config.LogFileName(), "infinity.log");
```

[↑ Back to docs](config_ut_cpp_docs.md)

### `LogDir`

```
    EXPECT_EQ(config.LogFileName(), "infinity.log");
    EXPECT_EQ(config.LogDir(), "/var/infinity/log");
    EXPECT_EQ(config.LogFilePath(), "/var/in...
```

[↑ Back to docs](config_ut_cpp_docs.md)

### `LogFileMaxSize`

```
    EXPECT_EQ(config.LogToStdout(), true);
    EXPECT_EQ(config.LogFileMaxSize(), 1024l * 1024l * 1024l);
    EXPECT_EQ(config.LogFileRotateCount(), 8...
```

[↑ Back to docs](config_ut_cpp_docs.md)

### `LogFileName`

```
    // Log
    EXPECT_EQ(config.LogFileName(), "infinity.log");
    EXPECT_EQ(config.LogDir(), "/var/infinity/log");
```

[↑ Back to docs](config_ut_cpp_docs.md)

### `LogFilePath`

```
    EXPECT_EQ(config.LogDir(), "/var/infinity/log");
    EXPECT_EQ(config.LogFilePath(), "/var/infinity/log/infinity.log");
    EXPECT_EQ(config.LogTo...
```

[↑ Back to docs](config_ut_cpp_docs.md)

### `LogFileRotateCount`

```
    EXPECT_EQ(config.LogFileMaxSize(), 1024l * 1024l * 1024l);
    EXPECT_EQ(config.LogFileRotateCount(), 8l);
    EXPECT_EQ(config.GetLogLevel(), Log...
```

[↑ Back to docs](config_ut_cpp_docs.md)

### `LogLevel`

```
    EXPECT_EQ(config.LogFileRotateCount(), 8l);
    EXPECT_EQ(config.GetLogLevel(), LogLevel::kInfo);

```

[↑ Back to docs](config_ut_cpp_docs.md)

### `LogToStdout`

```
    EXPECT_EQ(config.LogFilePath(), "/var/infinity/log/infinity.log");
    EXPECT_EQ(config.LogToStdout(), true);
    EXPECT_EQ(config.LogFileMaxSize(...
```

[↑ Back to docs](config_ut_cpp_docs.md)

### `language`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](config_ut_cpp_docs.md)

### `law`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](config_ut_cpp_docs.md)

### `licenses`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](config_ut_cpp_docs.md)

### `limitations`

```
// See the License for the specific language governing permissions and
// limitations under the License.

```

[↑ Back to docs](config_ut_cpp_docs.md)

### `log`

```
    // Log
    EXPECT_EQ(config.LogFileName(), "infinity.log");
    EXPECT_EQ(config.LogDir(), "/var/infinity/log");
```

[↑ Back to docs](config_ut_cpp_docs.md)


## M

### `MemIndexCapacity`

```
    EXPECT_EQ(config.CompactInterval(), 120);
    EXPECT_EQ(config.MemIndexCapacity(), 1048576);
    EXPECT_EQ(config.SnapshotDir(), "/var/infinity/sn...
```

[↑ Back to docs](config_ut_cpp_docs.md)

### `MemIndexMemoryQuota`

```
    EXPECT_EQ(config.TempDir(), "/var/infinity/tmp");
    EXPECT_EQ(config.MemIndexMemoryQuota(), 4 * 1024l * 1024l * 1024l);

```

[↑ Back to docs](config_ut_cpp_docs.md)

### `make_shared`

```
    using namespace infinity;
    std::shared_ptr<std::string> path = std::make_shared<std::string>(std::string(test_data_path()) + "/config/infinity_...
```

[↑ Back to docs](config_ut_cpp_docs.md)

### `may`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](config_ut_cpp_docs.md)

### `minioadmin`

```
    EXPECT_EQ(config.ObjectStorageBucket(), "infinity");
    EXPECT_EQ(config.ObjectStorageAccessKey(), "minioadmin");
    EXPECT_EQ(config.ObjectStor...
```

[↑ Back to docs](config_ut_cpp_docs.md)

### `module`

```

module;

```

[↑ Back to docs](config_ut_cpp_docs.md)


## N

### `Network`

```

    // Network
    EXPECT_EQ(config.ServerAddress(), "0.0.0.0");
```

[↑ Back to docs](config_ut_cpp_docs.md)

### `namespace`

```

using namespace infinity;
class ConfigTest : public BaseTest {};
```

[↑ Back to docs](config_ut_cpp_docs.md)

### `not`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](config_ut_cpp_docs.md)

### `nullptr`

```
    using namespace infinity;
    std::shared_ptr<std::string> path = nullptr;
    Config config;
```

[↑ Back to docs](config_ut_cpp_docs.md)


## O

### `ObjectStorageAccessKey`

```
    EXPECT_EQ(config.ObjectStorageBucket(), "infinity");
    EXPECT_EQ(config.ObjectStorageAccessKey(), "minioadmin");
    EXPECT_EQ(config.ObjectStor...
```

[↑ Back to docs](config_ut_cpp_docs.md)

### `ObjectStorageBucket`

```
    EXPECT_EQ(config.ObjectStorageUrl(), "0.0.0.0:9000");
    EXPECT_EQ(config.ObjectStorageBucket(), "infinity");
    EXPECT_EQ(config.ObjectStorageA...
```

[↑ Back to docs](config_ut_cpp_docs.md)

### `ObjectStorageHttps`

```
    EXPECT_EQ(config.ObjectStorageSecretKey(), "minioadmin");
    EXPECT_EQ(config.ObjectStorageHttps(), false);

```

[↑ Back to docs](config_ut_cpp_docs.md)

### `ObjectStorageSecretKey`

```
    EXPECT_EQ(config.ObjectStorageAccessKey(), "minioadmin");
    EXPECT_EQ(config.ObjectStorageSecretKey(), "minioadmin");
    EXPECT_EQ(config.Objec...
```

[↑ Back to docs](config_ut_cpp_docs.md)

### `ObjectStorageUrl`

```
    EXPECT_EQ(config.StorageType(), StorageType::kLocal);
    EXPECT_EQ(config.ObjectStorageUrl(), "0.0.0.0:9000");
    EXPECT_EQ(config.ObjectStorage...
```

[↑ Back to docs](config_ut_cpp_docs.md)

### `OptimizeIndexInterval`

```
    EXPECT_EQ(config.DataDir(), "/var/infinity/data");
    EXPECT_EQ(config.OptimizeIndexInterval(), 10);
    EXPECT_EQ(config.CleanupInterval(), 60);
```

[↑ Back to docs](config_ut_cpp_docs.md)

### `obtain`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](config_ut_cpp_docs.md)

### `off`

```

    EXPECT_EQ(config.ResultCache(), "off");
    EXPECT_EQ(config.CacheResultNum(), 10000);
```

[↑ Back to docs](config_ut_cpp_docs.md)

### `org`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](config_ut_cpp_docs.md)


## P

### `PeerConnectTimeout`

```
    EXPECT_EQ(config.PeerRetryCount(), DEFAULT_PEER_RETRY_COUNT);
    EXPECT_EQ(config.PeerConnectTimeout(), DEFAULT_PEER_CONNECT_TIMEOUT);
    EXPECT...
```

[↑ Back to docs](config_ut_cpp_docs.md)

### `PeerRecvTimeout`

```
    EXPECT_EQ(config.PeerConnectTimeout(), DEFAULT_PEER_CONNECT_TIMEOUT);
    EXPECT_EQ(config.PeerRecvTimeout(), DEFAULT_PEER_RECV_TIMEOUT);
    EXPE...
```

[↑ Back to docs](config_ut_cpp_docs.md)

### `PeerRetryCount`

```
    EXPECT_EQ(config.PeerRetryDelay(), DEFAULT_PEER_RETRY_DELAY);
    EXPECT_EQ(config.PeerRetryCount(), DEFAULT_PEER_RETRY_COUNT);
    EXPECT_EQ(conf...
```

[↑ Back to docs](config_ut_cpp_docs.md)

### `PeerRetryDelay`

```

    EXPECT_EQ(config.PeerRetryDelay(), DEFAULT_PEER_RETRY_DELAY);
    EXPECT_EQ(config.PeerRetryCount(), DEFAULT_PEER_RETRY_COUNT);
```

[↑ Back to docs](config_ut_cpp_docs.md)

### `PeerSendTimeout`

```
    EXPECT_EQ(config.PeerRecvTimeout(), DEFAULT_PEER_RECV_TIMEOUT);
    EXPECT_EQ(config.PeerSendTimeout(), DEFAULT_PEER_SEND_TIMEOUT);

```

[↑ Back to docs](config_ut_cpp_docs.md)

### `PersistenceDir`

```
    // persistence
    EXPECT_EQ(config.PersistenceDir(), "/var/infinity/persistence");
}
```

[↑ Back to docs](config_ut_cpp_docs.md)

### `PostgresPort`

```
    EXPECT_EQ(config.ServerAddress(), "0.0.0.0");
    EXPECT_EQ(config.PostgresPort(), 5432);
    EXPECT_EQ(config.HTTPPort(), 23820u);
```

[↑ Back to docs](config_ut_cpp_docs.md)

### `path`

```
    using namespace infinity;
    std::shared_ptr<std::string> path = nullptr;
    Config config;
```

[↑ Back to docs](config_ut_cpp_docs.md)

### `permissions`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](config_ut_cpp_docs.md)

### `persistence`

```
    EXPECT_EQ(config.ResourcePath(), "/var/infinity/resource");
    // persistence
    EXPECT_EQ(config.PersistenceDir(), "/var/infinity/persistence")...
```

[↑ Back to docs](config_ut_cpp_docs.md)

### `public`

```
using namespace infinity;
class ConfigTest : public BaseTest {};

```

[↑ Back to docs](config_ut_cpp_docs.md)


## R

### `ResourcePath`

```
    // resource
    EXPECT_EQ(config.ResourcePath(), "/var/infinity/resource");
    // persistence
```

[↑ Back to docs](config_ut_cpp_docs.md)

### `ResultCache`

```

    EXPECT_EQ(config.ResultCache(), "off");
    EXPECT_EQ(config.CacheResultNum(), 10000);
```

[↑ Back to docs](config_ut_cpp_docs.md)

### `required`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](config_ut_cpp_docs.md)

### `reserved`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](config_ut_cpp_docs.md)

### `resource`

```
    EXPECT_EQ(config.WALCompactThreshold(), 1024l * 1024l * 1024l);
    // resource
    EXPECT_EQ(config.ResourcePath(), "/var/infinity/resource");
```

[↑ Back to docs](config_ut_cpp_docs.md)

### `rights`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](config_ut_cpp_docs.md)


## S

### `See`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](config_ut_cpp_docs.md)

### `ServerAddress`

```
    // Network
    EXPECT_EQ(config.ServerAddress(), "0.0.0.0");
    EXPECT_EQ(config.PostgresPort(), 5432);
```

[↑ Back to docs](config_ut_cpp_docs.md)

### `SnapshotDir`

```
    EXPECT_EQ(config.MemIndexCapacity(), 1048576);
    EXPECT_EQ(config.SnapshotDir(), "/var/infinity/snapshot");

```

[↑ Back to docs](config_ut_cpp_docs.md)

### `Storage`

```

    // Storage
    EXPECT_EQ(config.DataDir(), "/var/infinity/data");
```

[↑ Back to docs](config_ut_cpp_docs.md)

### `StorageType`

```
    EXPECT_EQ(config.WALDir(), "/var/infinity/wal");
    EXPECT_EQ(config.StorageType(), StorageType::kLocal);

```

[↑ Back to docs](config_ut_cpp_docs.md)

### `shared_ptr`

```
    using namespace infinity;
    std::shared_ptr<std::string> path = nullptr;
    Config config;
```

[↑ Back to docs](config_ut_cpp_docs.md)

### `snapshot`

```
    EXPECT_EQ(config.MemIndexCapacity(), 1048576);
    EXPECT_EQ(config.SnapshotDir(), "/var/infinity/snapshot");

```

[↑ Back to docs](config_ut_cpp_docs.md)

### `software`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](config_ut_cpp_docs.md)

### `specific`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](config_ut_cpp_docs.md)

### `status`

```
import third_party;
import :status;
import :virtual_store;
```

[↑ Back to docs](config_ut_cpp_docs.md)

### `std`

```
    using namespace infinity;
    std::shared_ptr<std::string> path = nullptr;
    Config config;
```

[↑ Back to docs](config_ut_cpp_docs.md)

### `storage`

```

    // storage
    EXPECT_EQ(config.DataDir(), "/var/infinity/data");
```

[↑ Back to docs](config_ut_cpp_docs.md)

### `string`

```
    using namespace infinity;
    std::shared_ptr<std::string> path = nullptr;
    Config config;
```

[↑ Back to docs](config_ut_cpp_docs.md)


## T

### `TEST_F`

```

TEST_F(ConfigTest, test1) {
    using namespace infinity;
```

[↑ Back to docs](config_ut_cpp_docs.md)

### `TempDir`

```
    EXPECT_EQ(config.LRUNum(), 7);
    EXPECT_EQ(config.TempDir(), "/var/infinity/tmp");
    EXPECT_EQ(config.MemIndexMemoryQuota(), 4 * 1024l * 1024l...
```

[↑ Back to docs](config_ut_cpp_docs.md)

### `TestConfInvalidValues`

```

TEST_F(ConfigTest, TestConfInvalidValues) {
    using namespace infinity;
```

[↑ Back to docs](config_ut_cpp_docs.md)

### `TestOutofRangeValues`

```

TEST_F(ConfigTest, TestOutofRangeValues) {

```

[↑ Back to docs](config_ut_cpp_docs.md)

### `TestValidValues`

```

TEST_F(ConfigTest, TestValidValues) {
    using namespace infinity;
```

[↑ Back to docs](config_ut_cpp_docs.md)

### `TestWrongParamNames`

```

TEST_F(ConfigTest, TestWrongParamNames) {
    using namespace infinity;
```

[↑ Back to docs](config_ut_cpp_docs.md)

### `TimeZone`

```
    EXPECT_EQ(config.Version(), "0.6.5");
    EXPECT_EQ(config.TimeZone(), "UTC");
    EXPECT_EQ(config.TimeZoneBias(), 8);
```

[↑ Back to docs](config_ut_cpp_docs.md)

### `TimeZoneBias`

```
    EXPECT_EQ(config.TimeZone(), "UTC");
    EXPECT_EQ(config.TimeZoneBias(), 8);
    EXPECT_EQ(config.CPULimit(), std::thread::hardware_concurrency()...
```

[↑ Back to docs](config_ut_cpp_docs.md)

### `test1`

```

TEST_F(ConfigTest, test1) {
    using namespace infinity;
```

[↑ Back to docs](config_ut_cpp_docs.md)

### `test2`

```

TEST_F(ConfigTest, test2) {
    using namespace infinity;
```

[↑ Back to docs](config_ut_cpp_docs.md)

### `test_conf_invalid_bytesize`

```
    Config config_invalid_bytesize;
    path = std::make_shared<std::string>(std::string(test_data_path()) + "/config/test_conf_invalid_bytesize.toml"...
```

[↑ Back to docs](config_ut_cpp_docs.md)

### `test_conf_invalid_log_level`

```
    Config config_invalid_log_level;
    path = std::make_shared<std::string>(std::string(test_data_path()) + "/config/test_conf_invalid_log_level.tom...
```

[↑ Back to docs](config_ut_cpp_docs.md)

### `test_conf_invalid_param`

```
    using namespace infinity;
    std::shared_ptr<std::string> path = std::make_shared<std::string>(std::string(test_data_path()) + "/config/test_conf...
```

[↑ Back to docs](config_ut_cpp_docs.md)

### `test_conf_invalid_server_address`

```
    Config config_invalid_server_address;
    path = std::make_shared<std::string>(std::string(test_data_path()) + "/config/test_conf_invalid_server_a...
```

[↑ Back to docs](config_ut_cpp_docs.md)

### `test_conf_invalid_timeinfo`

```
    Config config_invalid_timeinfo;
    path = std::make_shared<std::string>(std::string(test_data_path()) + "/config/test_conf_invalid_timeinfo.toml"...
```

[↑ Back to docs](config_ut_cpp_docs.md)

### `test_conf_invalid_timezone`

```
    Config config_invalid_timezone;
    path = std::make_shared<std::string>(std::string(test_data_path()) + "/config/test_conf_invalid_timezone.toml"...
```

[↑ Back to docs](config_ut_cpp_docs.md)

### `test_conf_invalid_version`

```
    using namespace infinity;
    std::shared_ptr<std::string> path = std::make_shared<std::string>(std::string(test_data_path()) + "/config/test_conf...
```

[↑ Back to docs](config_ut_cpp_docs.md)

### `test_conf_out_of_bound_bytesize`

```
    using namespace infinity;
    std::shared_ptr<std::string> path = std::make_shared<std::string>(std::string(test_data_path()) + "/config/test_conf...
```

[↑ Back to docs](config_ut_cpp_docs.md)

### `test_conf_out_of_bound_number`

```
    Config config_number;
    path = std::make_shared<std::string>(std::string(test_data_path()) + "/config/test_conf_out_of_bound_number.toml");
    ...
```

[↑ Back to docs](config_ut_cpp_docs.md)

### `test_conf_out_of_bound_timeinfo`

```
    Config config_timeinfo;
    path = std::make_shared<std::string>(std::string(test_data_path()) + "/config/test_conf_out_of_bound_timeinfo.toml");
...
```

[↑ Back to docs](config_ut_cpp_docs.md)

### `test_conf_out_of_bound_timezone`

```
    Config config_timezone;
    path = std::make_shared<std::string>(std::string(test_data_path()) + "/config/test_conf_out_of_bound_timezone.toml");
...
```

[↑ Back to docs](config_ut_cpp_docs.md)

### `test_conf_out_of_bound_walflush`

```
    Config config_walflush;
    path = std::make_shared<std::string>(std::string(test_data_path()) + "/config/test_conf_out_of_bound_walflush.toml");
...
```

[↑ Back to docs](config_ut_cpp_docs.md)

### `test_conf_valid_value`

```
    using namespace infinity;
    std::shared_ptr<std::string> path = std::make_shared<std::string>(std::string(test_data_path()) + "/config/test_conf...
```

[↑ Back to docs](config_ut_cpp_docs.md)

### `test_data_path`

```
    using namespace infinity;
    std::shared_ptr<std::string> path = std::make_shared<std::string>(std::string(test_data_path()) + "/config/infinity_...
```

[↑ Back to docs](config_ut_cpp_docs.md)

### `the`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](config_ut_cpp_docs.md)

### `third_party`

```
import :infinity_exception;
import third_party;
import :status;
```

[↑ Back to docs](config_ut_cpp_docs.md)

### `this`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](config_ut_cpp_docs.md)

### `thread`

```
    EXPECT_EQ(config.TimeZoneBias(), 8);
    EXPECT_EQ(config.CPULimit(), std::thread::hardware_concurrency());

```

[↑ Back to docs](config_ut_cpp_docs.md)

### `tmp`

```
    EXPECT_EQ(config.LRUNum(), 7);
    EXPECT_EQ(config.TempDir(), "/var/infinity/tmp");
    EXPECT_EQ(config.MemIndexMemoryQuota(), 4 * 1024l * 1024l...
```

[↑ Back to docs](config_ut_cpp_docs.md)

### `toml`

```
    using namespace infinity;
    std::shared_ptr<std::string> path = std::make_shared<std::string>(std::string(test_data_path()) + "/config/infinity_...
```

[↑ Back to docs](config_ut_cpp_docs.md)

### `true`

```
    EXPECT_EQ(config.LogFilePath(), "/var/infinity/log/infinity.log");
    EXPECT_EQ(config.LogToStdout(), true);
    EXPECT_EQ(config.LogFileMaxSize(...
```

[↑ Back to docs](config_ut_cpp_docs.md)


## U

### `UTC`

```
    EXPECT_EQ(config.Version(), "0.6.5");
    EXPECT_EQ(config.TimeZone(), "UTC");
    EXPECT_EQ(config.TimeZoneBias(), 8);
```

[↑ Back to docs](config_ut_cpp_docs.md)

### `Unless`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](config_ut_cpp_docs.md)

### `under`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](config_ut_cpp_docs.md)

### `unit_test`

```

#include "unit_test/gtest_expand.h"

```

[↑ Back to docs](config_ut_cpp_docs.md)

### `use`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](config_ut_cpp_docs.md)

### `using`

```

using namespace infinity;
class ConfigTest : public BaseTest {};
```

[↑ Back to docs](config_ut_cpp_docs.md)


## V

### `Version`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](config_ut_cpp_docs.md)

### `var`

```
    EXPECT_EQ(config.LogFileName(), "infinity.log");
    EXPECT_EQ(config.LogDir(), "/var/infinity/log");
    EXPECT_EQ(config.LogFilePath(), "/var/in...
```

[↑ Back to docs](config_ut_cpp_docs.md)

### `virtual_store`

```
import :status;
import :virtual_store;
import :default_values;
```

[↑ Back to docs](config_ut_cpp_docs.md)


## W

### `WALCompactThreshold`

```
    EXPECT_EQ(config.CheckpointInterval(), 86400l);
    EXPECT_EQ(config.WALCompactThreshold(), 1024l * 1024l * 1024l);
    // resource
```

[↑ Back to docs](config_ut_cpp_docs.md)

### `WALDir`

```
    EXPECT_EQ(config.DataDir(), "/var/infinity/data");
    EXPECT_EQ(config.WALDir(), "/var/infinity/wal");
    EXPECT_EQ(config.StorageType(), Storag...
```

[↑ Back to docs](config_ut_cpp_docs.md)

### `WARRANTIES`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](config_ut_cpp_docs.md)

### `WITHOUT`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](config_ut_cpp_docs.md)

### `wal`

```
    EXPECT_EQ(config.DataDir(), "/var/infinity/data");
    EXPECT_EQ(config.WALDir(), "/var/infinity/wal");
    EXPECT_EQ(config.StorageType(), Storag...
```

[↑ Back to docs](config_ut_cpp_docs.md)

### `with`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](config_ut_cpp_docs.md)

### `writing`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](config_ut_cpp_docs.md)

### `www`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](config_ut_cpp_docs.md)


## Y

### `You`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](config_ut_cpp_docs.md)

### `you`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](config_ut_cpp_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
