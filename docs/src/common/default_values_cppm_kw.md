# Keywords Index: default_values.cppm

**Source:** `src/common/default_values.cppm`
**Total Keywords:** 500

---


## A

### `ACTIVE_TXN_COUNT_VAR_NAME`

```
    constexpr std::string_view UNUSED_BUFFER_OBJECT_COUNT_VAR_NAME = "unused_buffer_object"; // global
    constexpr std::string_view ACTIVE_TXN_COUNT...
```

[↑ Back to docs](default_values_cppm_docs.md)

### `ACTIVE_WAL_FILENAME_VAR_NAME`

```
    constexpr std::string_view CATALOG_VERSION_VAR_NAME = "catalog_version";                 // global
    constexpr std::string_view ACTIVE_WAL_FILEN...
```

[↑ Back to docs](default_values_cppm_docs.md)

### `ANY`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](default_values_cppm_docs.md)

### `All`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](default_values_cppm_docs.md)

### `Apache`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](default_values_cppm_docs.md)

### `access_key`

```
    constexpr std::string_view OBJECT_STORAGE_BUCKET_OPTION_NAME = "bucket_name";
    constexpr std::string_view OBJECT_STORAGE_ACCESS_KEY_OPTION_NAME...
```

[↑ Back to docs](default_values_cppm_docs.md)

### `active_txn_count`

```
    constexpr std::string_view UNUSED_BUFFER_OBJECT_COUNT_VAR_NAME = "unused_buffer_object"; // global
    constexpr std::string_view ACTIVE_TXN_COUNT...
```

[↑ Back to docs](default_values_cppm_docs.md)

### `active_wal_filename`

```
    constexpr std::string_view CATALOG_VERSION_VAR_NAME = "catalog_version";                 // global
    constexpr std::string_view ACTIVE_WAL_FILEN...
```

[↑ Back to docs](default_values_cppm_docs.md)

### `adjusted`

```
    constexpr i64 DEFAULT_BLOCK_CAPACITY = 8192;
    constexpr u64 BLOCK_OFFSET_SHIFT = 13;    // it should be adjusted together with DEFAULT_BLOCK_CA...
```

[↑ Back to docs](default_values_cppm_docs.md)

### `agreed`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](default_values_cppm_docs.md)

### `and`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](default_values_cppm_docs.md)

### `apache`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](default_values_cppm_docs.md)

### `applicable`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](default_values_cppm_docs.md)

### `auto`

```
    constexpr i64 EMBEDDING_LIMIT = 16384;
    constexpr auto PG_MSG_BUFFER_SIZE = 4096u;

```

[↑ Back to docs](default_values_cppm_docs.md)


## B

### `BASIS`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](default_values_cppm_docs.md)

### `BATCH_OR_LEN`

```

    constexpr u32 BATCH_OR_LEN = 128;

```

[↑ Back to docs](default_values_cppm_docs.md)

### `BG_GROUND_TASK_QUEUE_SIZE`

```
    // queue related constants, TODO: double check the necessary
    constexpr size_t BG_GROUND_TASK_QUEUE_SIZE = 65536;
    constexpr size_t EXECUTOR...
```

[↑ Back to docs](default_values_cppm_docs.md)

### `BG_TASK_COUNT_VAR_NAME`

```
    constexpr std::string_view PROFILE_RECORD_CAPACITY_VAR_NAME = "profile_record_capacity"; // session
    constexpr std::string_view BG_TASK_COUNT_V...
```

[↑ Back to docs](default_values_cppm_docs.md)

### `BLOCK_OFFSET_MASK`

```
    constexpr u64 BLOCK_OFFSET_SHIFT = 13;    // it should be adjusted together with DEFAULT_BLOCK_CAPACITY
    constexpr u64 BLOCK_OFFSET_MASK = 0x1F...
```

[↑ Back to docs](default_values_cppm_docs.md)

### `BLOCK_OFFSET_SHIFT`

```
    constexpr i64 DEFAULT_BLOCK_CAPACITY = 8192;
    constexpr u64 BLOCK_OFFSET_SHIFT = 13;    // it should be adjusted together with DEFAULT_BLOCK_CA...
```

[↑ Back to docs](default_values_cppm_docs.md)

### `BMP_BLOCK_SIZE`

```

    constexpr size_t BMP_BLOCK_SIZE = 16;

```

[↑ Back to docs](default_values_cppm_docs.md)

### `BOTTOM_EXECUTOR_WORKER_OPTION_NAME`

```
    constexpr std::string_view FULLTEXT_INDEX_BUILDING_WORKER_OPTION_NAME = "fulltext_index_building_worker";
    constexpr std::string_view BOTTOM_EX...
```

[↑ Back to docs](default_values_cppm_docs.md)

### `BUFFER_MANAGER_SIZE_OPTION_NAME`

```

    constexpr std::string_view BUFFER_MANAGER_SIZE_OPTION_NAME = "buffer_manager_size";
    constexpr std::string_view LRU_NUM_OPTION_NAME = "lru_num...
```

[↑ Back to docs](default_values_cppm_docs.md)

### `BUFFER_OBJECT_COUNT_VAR_NAME`

```
    constexpr std::string_view NEXT_TXN_ID_VAR_NAME = "next_transaction_id";                 // global
    constexpr std::string_view BUFFER_OBJECT_CO...
```

[↑ Back to docs](default_values_cppm_docs.md)

### `BUFFER_USAGE_VAR_NAME`

```
    constexpr std::string_view SESSION_COUNT_VAR_NAME = "session_count";                     // global
    constexpr std::string_view BUFFER_USAGE_VAR...
```

[↑ Back to docs](default_values_cppm_docs.md)

### `Block`

```

    constexpr size_t MIN_MEMINDEX_CAPACITY = DEFAULT_BLOCK_CAPACITY;         // 1 Block
    constexpr size_t DEFAULT_MEMINDEX_CAPACITY = 8 * DEFAULT_...
```

[↑ Back to docs](default_values_cppm_docs.md)

### `bg_task_count`

```
    constexpr std::string_view PROFILE_RECORD_CAPACITY_VAR_NAME = "profile_record_capacity"; // session
    constexpr std::string_view BG_TASK_COUNT_V...
```

[↑ Back to docs](default_values_cppm_docs.md)

### `blas`

```

    // default distance compute blas parameter
    constexpr size_t DISTANCE_COMPUTE_BLAS_QUERY_BS = 4096;
```

[↑ Back to docs](default_values_cppm_docs.md)

### `bottom_executor_worker`

```
    constexpr std::string_view FULLTEXT_INDEX_BUILDING_WORKER_OPTION_NAME = "fulltext_index_building_worker";
    constexpr std::string_view BOTTOM_EX...
```

[↑ Back to docs](default_values_cppm_docs.md)

### `bucket_name`

```
    constexpr std::string_view OBJECT_STORAGE_URL_OPTION_NAME = "url";
    constexpr std::string_view OBJECT_STORAGE_BUCKET_OPTION_NAME = "bucket_name...
```

[↑ Back to docs](default_values_cppm_docs.md)

### `buffer_manager_size`

```

    constexpr std::string_view BUFFER_MANAGER_SIZE_OPTION_NAME = "buffer_manager_size";
    constexpr std::string_view LRU_NUM_OPTION_NAME = "lru_num...
```

[↑ Back to docs](default_values_cppm_docs.md)

### `buffer_object_count`

```
    constexpr std::string_view NEXT_TXN_ID_VAR_NAME = "next_transaction_id";                 // global
    constexpr std::string_view BUFFER_OBJECT_CO...
```

[↑ Back to docs](default_values_cppm_docs.md)

### `buffer_usage`

```
    constexpr std::string_view SESSION_COUNT_VAR_NAME = "session_count";                     // global
    constexpr std::string_view BUFFER_USAGE_VAR...
```

[↑ Back to docs](default_values_cppm_docs.md)


## C

### `CACHE_RESULT_CAPACITY_OPTION_NAME`

```
    constexpr std::string_view RESULT_CACHE_OPTION_NAME = "result_cache";
    constexpr std::string_view CACHE_RESULT_CAPACITY_OPTION_NAME = "cache_re...
```

[↑ Back to docs](default_values_cppm_docs.md)

### `CACHE_RESULT_NUM_VAR_NAME`

```
    constexpr std::string_view FOLLOWER_NUMBER_VAR_NAME = "follower_number";                 // global
    constexpr std::string_view CACHE_RESULT_NUM...
```

[↑ Back to docs](default_values_cppm_docs.md)

### `CATALOG_DIR_OPTION_NAME`

```
    constexpr std::string_view DATA_DIR_OPTION_NAME = "data_dir";
    constexpr std::string_view CATALOG_DIR_OPTION_NAME = "catalog_dir";
    constexp...
```

[↑ Back to docs](default_values_cppm_docs.md)

### `CATALOG_FILE_DIR`

```
    constexpr std::string_view WAL_FILE_PREFIX = "wal.log";
    constexpr std::string_view CATALOG_FILE_DIR = "catalog";

```

[↑ Back to docs](default_values_cppm_docs.md)

### `CATALOG_VERSION_VAR_NAME`

```
    constexpr std::string_view CONNECTED_TS_VAR_NAME = "connected_timestamp";                // session
    constexpr std::string_view CATALOG_VERSION...
```

[↑ Back to docs](default_values_cppm_docs.md)

### `CHECKPOINT_INTERVAL_OPTION_NAME`

```
    constexpr std::string_view WAL_COMPACT_THRESHOLD_OPTION_NAME = "wal_compact_threshold";
    constexpr std::string_view CHECKPOINT_INTERVAL_OPTION_...
```

[↑ Back to docs](default_values_cppm_docs.md)

### `CLEANUP_INTERVAL_OPTION_NAME`

```
    constexpr std::string_view SNAPSHOT_DIR_OPTION_NAME = "snapshot_dir";
    constexpr std::string_view CLEANUP_INTERVAL_OPTION_NAME = "cleanup_inter...
```

[↑ Back to docs](default_values_cppm_docs.md)

### `CLIENT_PORT_OPTION_NAME`

```
    constexpr std::string_view HTTP_PORT_OPTION_NAME = "http_port";
    constexpr std::string_view CLIENT_PORT_OPTION_NAME = "client_port";
    conste...
```

[↑ Back to docs](default_values_cppm_docs.md)

### `COLUMN_IDENTIFIER_CREATE`

```
    constexpr ColumnID COLUMN_IDENTIFIER_ROW_ID = static_cast<ColumnID>(std::numeric_limits<u64>::max() - 1);
    constexpr ColumnID COLUMN_IDENTIFIER...
```

[↑ Back to docs](default_values_cppm_docs.md)

### `COLUMN_IDENTIFIER_DELETE`

```
    constexpr ColumnID COLUMN_IDENTIFIER_CREATE = static_cast<ColumnID>(std::numeric_limits<u64>::max() - 2);
    constexpr ColumnID COLUMN_IDENTIFIER...
```

[↑ Back to docs](default_values_cppm_docs.md)

### `COLUMN_IDENTIFIER_DISTANCE`

```
    constexpr ColumnID COLUMN_IDENTIFIER_SCORE = static_cast<ColumnID>(std::numeric_limits<u64>::max() - 4);
    constexpr ColumnID COLUMN_IDENTIFIER_...
```

[↑ Back to docs](default_values_cppm_docs.md)

### `COLUMN_IDENTIFIER_ROW_ID`

```
    // hidden columns' id
    constexpr ColumnID COLUMN_IDENTIFIER_ROW_ID = static_cast<ColumnID>(std::numeric_limits<u64>::max() - 1);
    constexpr ...
```

[↑ Back to docs](default_values_cppm_docs.md)

### `COLUMN_IDENTIFIER_SCORE`

```
    constexpr ColumnID COLUMN_IDENTIFIER_DELETE = static_cast<ColumnID>(std::numeric_limits<u64>::max() - 3);
    constexpr ColumnID COLUMN_IDENTIFIER...
```

[↑ Back to docs](default_values_cppm_docs.md)

### `COLUMN_NAME_CREATE`

```
    constexpr std::string_view COLUMN_NAME_ROW_ID = "__rowid";
    constexpr std::string_view COLUMN_NAME_CREATE = "__create";
    constexpr std::stri...
```

[↑ Back to docs](default_values_cppm_docs.md)

### `COLUMN_NAME_DELETE`

```
    constexpr std::string_view COLUMN_NAME_CREATE = "__create";
    constexpr std::string_view COLUMN_NAME_DELETE = "__delete";
    constexpr std::str...
```

[↑ Back to docs](default_values_cppm_docs.md)

### `COLUMN_NAME_DISTANCE`

```
    constexpr std::string_view COLUMN_NAME_SCORE = "__score";
    constexpr std::string_view COLUMN_NAME_DISTANCE = "__distance";

```

[↑ Back to docs](default_values_cppm_docs.md)

### `COLUMN_NAME_ROW_ID`

```
    constexpr ColumnID COLUMN_IDENTIFIER_DISTANCE = static_cast<ColumnID>(std::numeric_limits<u64>::max() - 5);
    constexpr std::string_view COLUMN_...
```

[↑ Back to docs](default_values_cppm_docs.md)

### `COLUMN_NAME_SCORE`

```
    constexpr std::string_view COLUMN_NAME_DELETE = "__delete";
    constexpr std::string_view COLUMN_NAME_SCORE = "__score";
    constexpr std::strin...
```

[↑ Back to docs](default_values_cppm_docs.md)

### `COMPACT_INTERVAL_OPTION_NAME`

```
    constexpr std::string_view CLEANUP_INTERVAL_OPTION_NAME = "cleanup_interval";
    constexpr std::string_view COMPACT_INTERVAL_OPTION_NAME = "compa...
```

[↑ Back to docs](default_values_cppm_docs.md)

### `CONDITIONS`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](default_values_cppm_docs.md)

### `CONNECTED_TS_VAR_NAME`

```
    constexpr std::string_view TOTAL_ROLLBACK_COUNT_VAR_NAME = "total_rollback_count";       // global and session
    constexpr std::string_view CONN...
```

[↑ Back to docs](default_values_cppm_docs.md)

### `CONNECTION_POOL_SIZE_OPTION_NAME`

```
    constexpr std::string_view CLIENT_PORT_OPTION_NAME = "client_port";
    constexpr std::string_view CONNECTION_POOL_SIZE_OPTION_NAME = "connection_...
```

[↑ Back to docs](default_values_cppm_docs.md)

### `CPU_LIMIT_OPTION_NAME`

```
    constexpr std::string_view TIME_ZONE_BIAS_OPTION_NAME = "time_zone_bias";
    constexpr std::string_view CPU_LIMIT_OPTION_NAME = "cpu_limit";
    ...
```

[↑ Back to docs](default_values_cppm_docs.md)

### `CPU_USAGE_VAR_NAME`

```
    constexpr std::string_view OPEN_FILE_COUNT_VAR_NAME = "open_file_count";                 // global
    constexpr std::string_view CPU_USAGE_VAR_NA...
```

[↑ Back to docs](default_values_cppm_docs.md)

### `CURRENT_TS_VAR_NAME`

```
    constexpr std::string_view ACTIVE_TXN_COUNT_VAR_NAME = "active_txn_count";               // global
    constexpr std::string_view CURRENT_TS_VAR_N...
```

[↑ Back to docs](default_values_cppm_docs.md)

### `ColumnID`

```
    // hidden columns' id
    constexpr ColumnID COLUMN_IDENTIFIER_ROW_ID = static_cast<ColumnID>(std::numeric_limits<u64>::max() - 1);
    constexpr ...
```

[↑ Back to docs](default_values_cppm_docs.md)

### `Copyright`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](default_values_cppm_docs.md)

### `cache`

```
    constexpr size_t DISKANN_TRAINING_SET_SIZE = 100000;       // sample rate = data_size/TRAINING_SET_SIZE
    constexpr f64 DISKANN_SPACE_FOR_CACHED...
```

[↑ Back to docs](default_values_cppm_docs.md)

### `cache_result_capacity`

```
    constexpr std::string_view RESULT_CACHE_OPTION_NAME = "result_cache";
    constexpr std::string_view CACHE_RESULT_CAPACITY_OPTION_NAME = "cache_re...
```

[↑ Back to docs](default_values_cppm_docs.md)

### `cache_result_num`

```
    constexpr std::string_view FOLLOWER_NUMBER_VAR_NAME = "follower_number";                 // global
    constexpr std::string_view CACHE_RESULT_NUM...
```

[↑ Back to docs](default_values_cppm_docs.md)

### `catalog`

```
    constexpr std::string_view WAL_FILE_PREFIX = "wal.log";
    constexpr std::string_view CATALOG_FILE_DIR = "catalog";

```

[↑ Back to docs](default_values_cppm_docs.md)

### `catalog_dir`

```
    constexpr std::string_view DATA_DIR_OPTION_NAME = "data_dir";
    constexpr std::string_view CATALOG_DIR_OPTION_NAME = "catalog_dir";
    constexp...
```

[↑ Back to docs](default_values_cppm_docs.md)

### `catalog_version`

```
    constexpr std::string_view CONNECTED_TS_VAR_NAME = "connected_timestamp";                // session
    constexpr std::string_view CATALOG_VERSION...
```

[↑ Back to docs](default_values_cppm_docs.md)

### `centers`

```
    constexpr u32 DISKANN_NUM_KMEANS_REPS = 12;        // max iterations of lloyds kmeans
    constexpr u32 DISKANN_NUM_CENTERS = 256;           // nu...
```

[↑ Back to docs](default_values_cppm_docs.md)

### `char`

```
    constexpr size_t DEFAULT_CHUNK_SIZE = 10 * 1024 * 1024;
    constexpr size_t DEFAULT_ALIGN_SIZE = sizeof(char *);

```

[↑ Back to docs](default_values_cppm_docs.md)

### `check`

```

    // queue related constants, TODO: double check the necessary
    constexpr size_t BG_GROUND_TASK_QUEUE_SIZE = 65536;
```

[↑ Back to docs](default_values_cppm_docs.md)

### `checkpoint`

```

    constexpr i64 MIN_CHECKPOINT_INTERVAL_SEC = 0;                          // 0 means disable checkpoint
    constexpr i64 DEFAULT_CHECKPOINT_INTERV...
```

[↑ Back to docs](default_values_cppm_docs.md)

### `checkpoint_interval`

```
    constexpr std::string_view WAL_COMPACT_THRESHOLD_OPTION_NAME = "wal_compact_threshold";
    constexpr std::string_view CHECKPOINT_INTERVAL_OPTION_...
```

[↑ Back to docs](default_values_cppm_docs.md)

### `chunk`

```

    // Each row has one chunk.
    constexpr u64 DEFAULT_FIXLEN_CHUNK_SIZE = 65536L; // 1MB
```

[↑ Back to docs](default_values_cppm_docs.md)

### `cleanup_interval`

```
    constexpr std::string_view SNAPSHOT_DIR_OPTION_NAME = "snapshot_dir";
    constexpr std::string_view CLEANUP_INTERVAL_OPTION_NAME = "cleanup_inter...
```

[↑ Back to docs](default_values_cppm_docs.md)

### `client_port`

```
    constexpr std::string_view HTTP_PORT_OPTION_NAME = "http_port";
    constexpr std::string_view CLIENT_PORT_OPTION_NAME = "client_port";
    conste...
```

[↑ Back to docs](default_values_cppm_docs.md)

### `column`

```

    // hidden columns' id
    constexpr ColumnID COLUMN_IDENTIFIER_ROW_ID = static_cast<ColumnID>(std::numeric_limits<u64>::max() - 1);
```

[↑ Back to docs](default_values_cppm_docs.md)

### `columns`

```

    // hidden columns' id
    constexpr ColumnID COLUMN_IDENTIFIER_ROW_ID = static_cast<ColumnID>(std::numeric_limits<u64>::max() - 1);
```

[↑ Back to docs](default_values_cppm_docs.md)

### `compact_interval`

```
    constexpr std::string_view CLEANUP_INTERVAL_OPTION_NAME = "cleanup_interval";
    constexpr std::string_view COMPACT_INTERVAL_OPTION_NAME = "compa...
```

[↑ Back to docs](default_values_cppm_docs.md)

### `compat`

```

import std.compat;

```

[↑ Back to docs](default_values_cppm_docs.md)

### `compliance`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](default_values_cppm_docs.md)

### `compute`

```

    // default distance compute blas parameter
    constexpr size_t DISTANCE_COMPUTE_BLAS_QUERY_BS = 4096;
```

[↑ Back to docs](default_values_cppm_docs.md)

### `config`

```
    constexpr std::string_view DEFAULT_DB_NAME = "default_db";
    constexpr std::string_view SYSTEM_CONFIG_TABLE_NAME = "config";
    constexpr size_...
```

[↑ Back to docs](default_values_cppm_docs.md)

### `connected_timestamp`

```
    constexpr std::string_view TOTAL_ROLLBACK_COUNT_VAR_NAME = "total_rollback_count";       // global and session
    constexpr std::string_view CONN...
```

[↑ Back to docs](default_values_cppm_docs.md)

### `connection_pool_size`

```
    constexpr std::string_view CLIENT_PORT_OPTION_NAME = "client_port";
    constexpr std::string_view CONNECTION_POOL_SIZE_OPTION_NAME = "connection_...
```

[↑ Back to docs](default_values_cppm_docs.md)

### `constants`

```
export {
    // infinity related constants
    constexpr u64 MAX_IDENTIFIER_NAME_LENGTH = 65536;
```

[↑ Back to docs](default_values_cppm_docs.md)

### `constexpr`

```
    // infinity related constants
    constexpr u64 MAX_IDENTIFIER_NAME_LENGTH = 65536;

```

[↑ Back to docs](default_values_cppm_docs.md)

### `copy`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](default_values_cppm_docs.md)

### `cpu_limit`

```
    constexpr std::string_view TIME_ZONE_BIAS_OPTION_NAME = "time_zone_bias";
    constexpr std::string_view CPU_LIMIT_OPTION_NAME = "cpu_limit";
    ...
```

[↑ Back to docs](default_values_cppm_docs.md)

### `cpu_usage`

```
    constexpr std::string_view OPEN_FILE_COUNT_VAR_NAME = "open_file_count";                 // global
    constexpr std::string_view CPU_USAGE_VAR_NA...
```

[↑ Back to docs](default_values_cppm_docs.md)

### `current_timestamp`

```
    constexpr std::string_view ACTIVE_TXN_COUNT_VAR_NAME = "active_txn_count";               // global
    constexpr std::string_view CURRENT_TS_VAR_N...
```

[↑ Back to docs](default_values_cppm_docs.md)


## D

### `DATA_DIR_OPTION_NAME`

```

    constexpr std::string_view DATA_DIR_OPTION_NAME = "data_dir";
    constexpr std::string_view CATALOG_DIR_OPTION_NAME = "catalog_dir";
```

[↑ Back to docs](default_values_cppm_docs.md)

### `DBT_COMPACTION_C`

```
    constexpr size_t DBT_COMPACTION_M = 4;
    constexpr size_t DBT_COMPACTION_C = 4;
    constexpr size_t DBT_COMPACTION_S = DEFAULT_BLOCK_CAPACITY;
```

[↑ Back to docs](default_values_cppm_docs.md)

### `DBT_COMPACTION_M`

```

    constexpr size_t DBT_COMPACTION_M = 4;
    constexpr size_t DBT_COMPACTION_C = 4;
```

[↑ Back to docs](default_values_cppm_docs.md)

### `DBT_COMPACTION_S`

```
    constexpr size_t DBT_COMPACTION_C = 4;
    constexpr size_t DBT_COMPACTION_S = DEFAULT_BLOCK_CAPACITY;

```

[↑ Back to docs](default_values_cppm_docs.md)

### `DEFAULT_ALIGN_SIZE`

```
    constexpr size_t DEFAULT_CHUNK_SIZE = 10 * 1024 * 1024;
    constexpr size_t DEFAULT_ALIGN_SIZE = sizeof(char *);

```

[↑ Back to docs](default_values_cppm_docs.md)

### `DEFAULT_BASE_FILE_SIZE`

```
    constexpr size_t DEFAULT_BASE_NUM = 2;
    constexpr size_t DEFAULT_BASE_FILE_SIZE = 8 * 1024;
    constexpr size_t DEFAULT_OUTLINE_FILE_MAX_SIZE ...
```

[↑ Back to docs](default_values_cppm_docs.md)

### `DEFAULT_BASE_NUM`

```

    constexpr size_t DEFAULT_BASE_NUM = 2;
    constexpr size_t DEFAULT_BASE_FILE_SIZE = 8 * 1024;
```

[↑ Back to docs](default_values_cppm_docs.md)

### `DEFAULT_BLOCKING_QUEUE_SIZE`

```
    constexpr size_t EXECUTOR_TASK_QUEUE_SIZE = 1024;
    constexpr size_t DEFAULT_BLOCKING_QUEUE_SIZE = 1024;

```

[↑ Back to docs](default_values_cppm_docs.md)

### `DEFAULT_BLOCK_CAPACITY`

```
    constexpr i64 MAX_BLOCK_CAPACITY = 65536L;
    constexpr i64 DEFAULT_BLOCK_CAPACITY = 8192;
    constexpr u64 BLOCK_OFFSET_SHIFT = 13;    // it sh...
```

[↑ Back to docs](default_values_cppm_docs.md)

### `DEFAULT_BLOCK_PER_SEGMENT`

```
    constexpr size_t DEFAULT_SEGMENT_CAPACITY = 1024 * 8192; // 1024 * 8192 = 8M rows
    constexpr size_t DEFAULT_BLOCK_PER_SEGMENT = DEFAULT_SEGMENT...
```

[↑ Back to docs](default_values_cppm_docs.md)

### `DEFAULT_BUFFER_MANAGER_LRU_COUNT`

```
    constexpr size_t DEFAULT_BUFFER_MANAGER_SIZE = 8 * 1024lu * 1024lu * 1024lu; // 8Gib
    constexpr size_t DEFAULT_BUFFER_MANAGER_LRU_COUNT = 7;
  ...
```

[↑ Back to docs](default_values_cppm_docs.md)

### `DEFAULT_BUFFER_MANAGER_SIZE`

```

    constexpr size_t DEFAULT_BUFFER_MANAGER_SIZE = 8 * 1024lu * 1024lu * 1024lu; // 8Gib
    constexpr size_t DEFAULT_BUFFER_MANAGER_LRU_COUNT = 7;
```

[↑ Back to docs](default_values_cppm_docs.md)

### `DEFAULT_BUFFER_MANAGER_SIZE_STR`

```
    constexpr size_t DEFAULT_BUFFER_MANAGER_LRU_COUNT = 7;
    constexpr std::string_view DEFAULT_BUFFER_MANAGER_SIZE_STR = "8GB"; // 8Gib

```

[↑ Back to docs](default_values_cppm_docs.md)

### `DEFAULT_CACHE_RESULT_CAPACITY`

```
    constexpr std::string_view DEFAULT_RESULT_CACHE = "off";
    constexpr size_t DEFAULT_CACHE_RESULT_CAPACITY = 10000;

```

[↑ Back to docs](default_values_cppm_docs.md)

### `DEFAULT_CHECKPOINT_INTERVAL_SEC`

```
    constexpr i64 MIN_CHECKPOINT_INTERVAL_SEC = 0;                          // 0 means disable checkpoint
    constexpr i64 DEFAULT_CHECKPOINT_INTERVA...
```

[↑ Back to docs](default_values_cppm_docs.md)

### `DEFAULT_CHECKPOINT_INTERVAL_SEC_STR`

```
    constexpr i64 DEFAULT_CHECKPOINT_INTERVAL_SEC = 30;                     // 30 seconds
    constexpr std::string_view DEFAULT_CHECKPOINT_INTERVAL_S...
```

[↑ Back to docs](default_values_cppm_docs.md)

### `DEFAULT_CHUNK_SIZE`

```

    constexpr size_t DEFAULT_CHUNK_SIZE = 10 * 1024 * 1024;
    constexpr size_t DEFAULT_ALIGN_SIZE = sizeof(char *);
```

[↑ Back to docs](default_values_cppm_docs.md)

### `DEFAULT_CLEANUP_INTERVAL_SEC`

```
    constexpr size_t MIN_CLEANUP_INTERVAL_SEC = 0; // 0 means disable the function
    constexpr size_t DEFAULT_CLEANUP_INTERVAL_SEC = 10;
    constex...
```

[↑ Back to docs](default_values_cppm_docs.md)

### `DEFAULT_CLEANUP_INTERVAL_SEC_STR`

```
    constexpr size_t DEFAULT_CLEANUP_INTERVAL_SEC = 10;
    constexpr std::string_view DEFAULT_CLEANUP_INTERVAL_SEC_STR = "10s"; // 10 seconds
    con...
```

[↑ Back to docs](default_values_cppm_docs.md)

### `DEFAULT_CLIENT_PORT`

```
    constexpr size_t DEFAULT_POSTGRES_PORT = 5432;
    constexpr size_t DEFAULT_CLIENT_PORT = 23817;

```

[↑ Back to docs](default_values_cppm_docs.md)

### `DEFAULT_COMPACT_INTERVAL_SEC`

```
    constexpr size_t MIN_COMPACT_INTERVAL_SEC = 0; // 0 means disable the function
    constexpr size_t DEFAULT_COMPACT_INTERVAL_SEC = 10;
    constex...
```

[↑ Back to docs](default_values_cppm_docs.md)

### `DEFAULT_COMPACT_INTERVAL_SEC_STR`

```
    constexpr size_t DEFAULT_COMPACT_INTERVAL_SEC = 10;
    constexpr std::string_view DEFAULT_COMPACT_INTERVAL_SEC_STR = "10s"; // 10 seconds
    con...
```

[↑ Back to docs](default_values_cppm_docs.md)

### `DEFAULT_DB_NAME`

```
    constexpr std::string_view SYSTEM_DB_NAME = "system";
    constexpr std::string_view DEFAULT_DB_NAME = "default_db";
    constexpr std::string_vie...
```

[↑ Back to docs](default_values_cppm_docs.md)

### `DEFAULT_FIXLEN_CHUNK_SIZE`

```
    // Each row has one chunk.
    constexpr u64 DEFAULT_FIXLEN_CHUNK_SIZE = 65536L; // 1MB

```

[↑ Back to docs](default_values_cppm_docs.md)

### `DEFAULT_FUSION_OPTION_TOP_N`

```
    constexpr u32 DEFAULT_MATCH_TENSOR_OPTION_TOP_N = 10;
    constexpr u32 DEFAULT_FUSION_OPTION_TOP_N = 100;

```

[↑ Back to docs](default_values_cppm_docs.md)

### `DEFAULT_HTTP_PORT`

```
    // network
    constexpr size_t DEFAULT_HTTP_PORT = 23820;
    constexpr size_t DEFAULT_PEER_PORT = 23850;
```

[↑ Back to docs](default_values_cppm_docs.md)

### `DEFAULT_ITER_BATCH_SIZE`

```
    constexpr size_t DEFAULT_PREFETCH_SIZE = 4;
    constexpr size_t DEFAULT_ITER_BATCH_SIZE = 1024;

```

[↑ Back to docs](default_values_cppm_docs.md)

### `DEFAULT_LOG_FILE_SIZE`

```

    constexpr size_t DEFAULT_LOG_FILE_SIZE = 64 * 1024lu * 1024lu; // 64MB
    constexpr std::string_view DEFAULT_LOG_FILE_SIZE_STR = "64MB"; // 64MB
```

[↑ Back to docs](default_values_cppm_docs.md)

### `DEFAULT_LOG_FILE_SIZE_STR`

```
    constexpr size_t DEFAULT_LOG_FILE_SIZE = 64 * 1024lu * 1024lu; // 64MB
    constexpr std::string_view DEFAULT_LOG_FILE_SIZE_STR = "64MB"; // 64MB

```

[↑ Back to docs](default_values_cppm_docs.md)

### `DEFAULT_MATCH_TENSOR_OPTION_TOP_N`

```
    constexpr u32 DEFAULT_MATCH_TEXT_OPTION_TOP_N = 10;
    constexpr u32 DEFAULT_MATCH_TENSOR_OPTION_TOP_N = 10;
    constexpr u32 DEFAULT_FUSION_OPT...
```

[↑ Back to docs](default_values_cppm_docs.md)

### `DEFAULT_MATCH_TEXT_OPTION_TOP_N`

```
    // default query option parameter
    constexpr u32 DEFAULT_MATCH_TEXT_OPTION_TOP_N = 10;
    constexpr u32 DEFAULT_MATCH_TENSOR_OPTION_TOP_N = 10...
```

[↑ Back to docs](default_values_cppm_docs.md)

### `DEFAULT_MEMINDEX_CAPACITY`

```
    constexpr size_t MIN_MEMINDEX_CAPACITY = DEFAULT_BLOCK_CAPACITY;         // 1 Block
    constexpr size_t DEFAULT_MEMINDEX_CAPACITY = 8 * DEFAULT_B...
```

[↑ Back to docs](default_values_cppm_docs.md)

### `DEFAULT_MEMINDEX_MEMORY_QUOTA`

```

    constexpr size_t DEFAULT_MEMINDEX_MEMORY_QUOTA = 4 * 1024lu * 1024lu * 1024lu; // 4GB
    constexpr std::string_view DEFAULT_MEMINDEX_MEMORY_QUOT...
```

[↑ Back to docs](default_values_cppm_docs.md)

### `DEFAULT_MEMINDEX_MEMORY_QUOTA_STR`

```
    constexpr size_t DEFAULT_MEMINDEX_MEMORY_QUOTA = 4 * 1024lu * 1024lu * 1024lu; // 4GB
    constexpr std::string_view DEFAULT_MEMINDEX_MEMORY_QUOTA...
```

[↑ Back to docs](default_values_cppm_docs.md)

### `DEFAULT_META_CACHE_SIZE`

```

    constexpr u64 DEFAULT_META_CACHE_SIZE = 8192;
}
```

[↑ Back to docs](default_values_cppm_docs.md)

### `DEFAULT_OBJECT_STORAGE_BUCKET`

```
    constexpr std::string_view DEFAULT_STORAGE_TYPE = "local";
    constexpr std::string_view DEFAULT_OBJECT_STORAGE_BUCKET = "infinity";
    constexp...
```

[↑ Back to docs](default_values_cppm_docs.md)

### `DEFAULT_OBJECT_STORAGE_DISK_CACHE_DIR`

```
    constexpr std::string_view DEFAULT_OBJECT_STORAGE_BUCKET = "infinity";
    constexpr std::string_view DEFAULT_OBJECT_STORAGE_DISK_CACHE_DIR = "/va...
```

[↑ Back to docs](default_values_cppm_docs.md)

### `DEFAULT_OBJECT_STORAGE_DISK_CACHE_LIMIT`

```
    constexpr std::string_view DEFAULT_OBJECT_STORAGE_DISK_CACHE_DIR = "/var/infinity/localdiskcache";
    constexpr std::string_view DEFAULT_OBJECT_S...
```

[↑ Back to docs](default_values_cppm_docs.md)

### `DEFAULT_OBJECT_STORAGE_DISK_CACHE_LIMIT_STR`

```
    constexpr std::string_view DEFAULT_OBJECT_STORAGE_DISK_CACHE_DIR = "/var/infinity/localdiskcache";
    constexpr std::string_view DEFAULT_OBJECT_S...
```

[↑ Back to docs](default_values_cppm_docs.md)

### `DEFAULT_OPTIMIZE_INTERVAL_SEC`

```
    constexpr size_t MIN_OPTIMIZE_INTERVAL_SEC = 1;
    constexpr size_t DEFAULT_OPTIMIZE_INTERVAL_SEC = 10;
    constexpr std::string_view DEFAULT_OP...
```

[↑ Back to docs](default_values_cppm_docs.md)

### `DEFAULT_OPTIMIZE_INTERVAL_SEC_STR`

```
    constexpr size_t DEFAULT_OPTIMIZE_INTERVAL_SEC = 10;
    constexpr std::string_view DEFAULT_OPTIMIZE_INTERVAL_SEC_STR = "10s"; // 10 seconds
    c...
```

[↑ Back to docs](default_values_cppm_docs.md)

### `DEFAULT_OUTLINE_FILE_MAX_SIZE`

```
    constexpr size_t DEFAULT_BASE_FILE_SIZE = 8 * 1024;
    constexpr size_t DEFAULT_OUTLINE_FILE_MAX_SIZE = 16 * 1024 * 1024;

```

[↑ Back to docs](default_values_cppm_docs.md)

### `DEFAULT_PEER_CONNECT_TIMEOUT`

```
    constexpr size_t DEFAULT_PEER_RETRY_COUNT = 2;
    constexpr size_t DEFAULT_PEER_CONNECT_TIMEOUT = 2000; // 2 seconds
    constexpr size_t DEFAULT...
```

[↑ Back to docs](default_values_cppm_docs.md)

### `DEFAULT_PEER_PORT`

```
    constexpr size_t DEFAULT_HTTP_PORT = 23820;
    constexpr size_t DEFAULT_PEER_PORT = 23850;
    constexpr size_t DEFAULT_POSTGRES_PORT = 5432;
```

[↑ Back to docs](default_values_cppm_docs.md)

### `DEFAULT_PEER_RECV_TIMEOUT`

```
    constexpr size_t DEFAULT_PEER_CONNECT_TIMEOUT = 2000; // 2 seconds
    constexpr size_t DEFAULT_PEER_RECV_TIMEOUT = 0;       // not set
    conste...
```

[↑ Back to docs](default_values_cppm_docs.md)

### `DEFAULT_PEER_RETRY_COUNT`

```
    constexpr size_t DEFAULT_PEER_RETRY_DELAY = 1000; // 1 second
    constexpr size_t DEFAULT_PEER_RETRY_COUNT = 2;
    constexpr size_t DEFAULT_PEER...
```

[↑ Back to docs](default_values_cppm_docs.md)

### `DEFAULT_PEER_RETRY_DELAY`

```

    constexpr size_t DEFAULT_PEER_RETRY_DELAY = 1000; // 1 second
    constexpr size_t DEFAULT_PEER_RETRY_COUNT = 2;
```

[↑ Back to docs](default_values_cppm_docs.md)

### `DEFAULT_PEER_SEND_TIMEOUT`

```
    constexpr size_t DEFAULT_PEER_RECV_TIMEOUT = 0;       // not set
    constexpr size_t DEFAULT_PEER_SEND_TIMEOUT = 0;       // not set

```

[↑ Back to docs](default_values_cppm_docs.md)

### `DEFAULT_PERSISTENCE_DIR`

```
    // default persistence parameter
    constexpr std::string_view DEFAULT_PERSISTENCE_DIR = "/var/infinity/persistence";
    constexpr std::string_v...
```

[↑ Back to docs](default_values_cppm_docs.md)

### `DEFAULT_PERSISTENCE_OBJECT_SIZE_LIMIT`

```
    constexpr std::string_view DEFAULT_PERSISTENCE_DIR = "/var/infinity/persistence";
    constexpr std::string_view DEFAULT_PERSISTENCE_OBJECT_SIZE_L...
```

[↑ Back to docs](default_values_cppm_docs.md)

### `DEFAULT_PERSISTENCE_OBJECT_SIZE_LIMIT_STR`

```
    constexpr std::string_view DEFAULT_PERSISTENCE_DIR = "/var/infinity/persistence";
    constexpr std::string_view DEFAULT_PERSISTENCE_OBJECT_SIZE_L...
```

[↑ Back to docs](default_values_cppm_docs.md)

### `DEFAULT_POSTGRES_PORT`

```
    constexpr size_t DEFAULT_PEER_PORT = 23850;
    constexpr size_t DEFAULT_POSTGRES_PORT = 5432;
    constexpr size_t DEFAULT_CLIENT_PORT = 23817;
```

[↑ Back to docs](default_values_cppm_docs.md)

### `DEFAULT_PREFETCH_SIZE`

```
    constexpr size_t HNSW_BLOCK_SIZE = 8192;
    constexpr size_t DEFAULT_PREFETCH_SIZE = 4;
    constexpr size_t DEFAULT_ITER_BATCH_SIZE = 1024;
```

[↑ Back to docs](default_values_cppm_docs.md)

### `DEFAULT_PROFILER_HISTORY_SIZE`

```
    constexpr std::string_view SYSTEM_CONFIG_TABLE_NAME = "config";
    constexpr size_t DEFAULT_PROFILER_HISTORY_SIZE = 128;

```

[↑ Back to docs](default_values_cppm_docs.md)

### `DEFAULT_RANDOM_NAME_LEN`

```

    constexpr size_t DEFAULT_RANDOM_NAME_LEN = 10;

```

[↑ Back to docs](default_values_cppm_docs.md)

### `DEFAULT_READ_BUFFER_SIZE`

```
    // IO related
    constexpr size_t DEFAULT_READ_BUFFER_SIZE = 4096;

```

[↑ Back to docs](default_values_cppm_docs.md)

### `DEFAULT_RESULT_CACHE`

```

    constexpr std::string_view DEFAULT_RESULT_CACHE = "off";
    constexpr size_t DEFAULT_CACHE_RESULT_CAPACITY = 10000;
```

[↑ Back to docs](default_values_cppm_docs.md)

### `DEFAULT_SEGMENT_CAPACITY`

```
    // segment related constants
    constexpr size_t DEFAULT_SEGMENT_CAPACITY = 1024 * 8192; // 1024 * 8192 = 8M rows
    constexpr size_t DEFAULT_BL...
```

[↑ Back to docs](default_values_cppm_docs.md)

### `DEFAULT_SNAPSHOT_DIR`

```

    constexpr std::string_view DEFAULT_SNAPSHOT_DIR = "/var/infinity/snapshot";

```

[↑ Back to docs](default_values_cppm_docs.md)

### `DEFAULT_STORAGE_TYPE`

```

    constexpr std::string_view DEFAULT_STORAGE_TYPE = "local";
    constexpr std::string_view DEFAULT_OBJECT_STORAGE_BUCKET = "infinity";
```

[↑ Back to docs](default_values_cppm_docs.md)

### `DEFAULT_TASK_HISTORY_SIZE`

```
    constexpr size_t DEFAULT_TXN_HISTORY_SIZE = 128;
    constexpr size_t DEFAULT_TASK_HISTORY_SIZE = 128;

```

[↑ Back to docs](default_values_cppm_docs.md)

### `DEFAULT_TXN_HISTORY_SIZE`

```

    constexpr size_t DEFAULT_TXN_HISTORY_SIZE = 128;
    constexpr size_t DEFAULT_TASK_HISTORY_SIZE = 128;
```

[↑ Back to docs](default_values_cppm_docs.md)

### `DEFAULT_VECTOR_SIZE`

```
    // column vector related constants
    constexpr i64 DEFAULT_VECTOR_SIZE = DEFAULT_BLOCK_CAPACITY;
    constexpr u64 INITIAL_VECTOR_CHUNK_ID = std...
```

[↑ Back to docs](default_values_cppm_docs.md)

### `DEFAULT_WAL_FILE_SIZE_THRESHOLD`

```
    constexpr i64 MIN_WAL_FILE_SIZE_THRESHOLD = 1024;                                    // 1KB
    constexpr i64 DEFAULT_WAL_FILE_SIZE_THRESHOLD = 1 ...
```

[↑ Back to docs](default_values_cppm_docs.md)

### `DEFAULT_WAL_FILE_SIZE_THRESHOLD_STR`

```
    constexpr i64 DEFAULT_WAL_FILE_SIZE_THRESHOLD = 1 * 1024l * 1024l * 1024l;           // 1GB
    constexpr std::string_view DEFAULT_WAL_FILE_SIZE_T...
```

[↑ Back to docs](default_values_cppm_docs.md)

### `DELTA_CHECKPOINT_INTERVAL_WAL_BYTES`

```
    constexpr i64 MIN_CHECKPOINT_INTERVAL_WAL_BYTES = 1024;                      // 1K
    constexpr i64 DELTA_CHECKPOINT_INTERVAL_WAL_BYTES = 64 * 10...
```

[↑ Back to docs](default_values_cppm_docs.md)

### `DELTA_CHECKPOINT_INTERVAL_WAL_BYTES_STR`

```
    constexpr i64 DELTA_CHECKPOINT_INTERVAL_WAL_BYTES = 64 * 1024l * 1024l;      // 64 MB
    constexpr std::string_view DELTA_CHECKPOINT_INTERVAL_WAL...
```

[↑ Back to docs](default_values_cppm_docs.md)

### `DELTA_LOG_COUNT_VAR_NAME`

```
    constexpr std::string_view SCHEDULE_POLICY_VAR_NAME = "schedule_policy";                 // global
    constexpr std::string_view DELTA_LOG_COUNT_...
```

[↑ Back to docs](default_values_cppm_docs.md)

### `DENSE_INDEX_BUILDING_WORKER_OPTION_NAME`

```
    constexpr std::string_view CACHE_RESULT_CAPACITY_OPTION_NAME = "cache_result_capacity";
    constexpr std::string_view DENSE_INDEX_BUILDING_WORKER...
```

[↑ Back to docs](default_values_cppm_docs.md)

### `DISKANN_GRAPH_SLACK_FACTOR`

```
    constexpr u32 DISKANN_NUM_CENTERS = 256;           // number of centers for pq chunk
    constexpr f32 DISKANN_GRAPH_SLACK_FACTOR = 1.3f;   // In-...
```

[↑ Back to docs](default_values_cppm_docs.md)

### `DISKANN_L`

```
    constexpr size_t DISKANN_R = 16;
    constexpr size_t DISKANN_L = 200;
    constexpr size_t DISKANN_NUM_PQ_CHUNKS = 4;
```

[↑ Back to docs](default_values_cppm_docs.md)

### `DISKANN_MAX_GRAPH_DEGREE`

```
    constexpr f32 DISKANN_GRAPH_SLACK_FACTOR = 1.3f;   // In-mem index reserve factor
    constexpr size_t DISKANN_MAX_GRAPH_DEGREE = 512;   // SSD in...
```

[↑ Back to docs](default_values_cppm_docs.md)

### `DISKANN_MAX_N_SECTOR_READS`

```
    constexpr size_t DISKANN_SECTOR_LEN = 4096u;       // SSD index sector size
    constexpr size_t DISKANN_MAX_N_SECTOR_READS = 128; // SSD index ma...
```

[↑ Back to docs](default_values_cppm_docs.md)

### `DISKANN_MAX_PQ_CHUNKS`

```
    constexpr size_t DISKANN_NUM_PARTS = 1;
    constexpr size_t DISKANN_MAX_PQ_CHUNKS = 100;
    constexpr size_t DISKANN_TRAINING_SET_SIZE = 100000;...
```

[↑ Back to docs](default_values_cppm_docs.md)

### `DISKANN_NUM_CENTERS`

```
    constexpr u32 DISKANN_NUM_KMEANS_REPS = 12;        // max iterations of lloyds kmeans
    constexpr u32 DISKANN_NUM_CENTERS = 256;           // nu...
```

[↑ Back to docs](default_values_cppm_docs.md)

### `DISKANN_NUM_KMEANS_REPS`

```
    constexpr u32 DISKANN_WARMUP_L = 20;
    constexpr u32 DISKANN_NUM_KMEANS_REPS = 12;        // max iterations of lloyds kmeans
    constexpr u32 D...
```

[↑ Back to docs](default_values_cppm_docs.md)

### `DISKANN_NUM_NODES_TO_CACHE`

```
    constexpr f64 DISKANN_THRESHOLD_FOR_CACHING_IN_GB = 1.0;   //
    constexpr u32 DISKANN_NUM_NODES_TO_CACHE = 250000;         // cache node num
   ...
```

[↑ Back to docs](default_values_cppm_docs.md)

### `DISKANN_NUM_PARTS`

```
    constexpr size_t DISKANN_NUM_PQ_CHUNKS = 4;
    constexpr size_t DISKANN_NUM_PARTS = 1;
    constexpr size_t DISKANN_MAX_PQ_CHUNKS = 100;
```

[↑ Back to docs](default_values_cppm_docs.md)

### `DISKANN_NUM_PQ_CHUNKS`

```
    constexpr size_t DISKANN_L = 200;
    constexpr size_t DISKANN_NUM_PQ_CHUNKS = 4;
    constexpr size_t DISKANN_NUM_PARTS = 1;
```

[↑ Back to docs](default_values_cppm_docs.md)

### `DISKANN_R`

```
    // default diskann parameter
    constexpr size_t DISKANN_R = 16;
    constexpr size_t DISKANN_L = 200;
```

[↑ Back to docs](default_values_cppm_docs.md)

### `DISKANN_SECTOR_LEN`

```
    constexpr size_t DISKANN_MAX_GRAPH_DEGREE = 512;   // SSD index max degree
    constexpr size_t DISKANN_SECTOR_LEN = 4096u;       // SSD index sec...
```

[↑ Back to docs](default_values_cppm_docs.md)

### `DISKANN_SPACE_FOR_CACHED_NODES_IN_GB`

```
    constexpr size_t DISKANN_TRAINING_SET_SIZE = 100000;       // sample rate = data_size/TRAINING_SET_SIZE
    constexpr f64 DISKANN_SPACE_FOR_CACHED...
```

[↑ Back to docs](default_values_cppm_docs.md)

### `DISKANN_THRESHOLD_FOR_CACHING_IN_GB`

```
    constexpr f64 DISKANN_SPACE_FOR_CACHED_NODES_IN_GB = 0.25; // cache vector memory in GB
    constexpr f64 DISKANN_THRESHOLD_FOR_CACHING_IN_GB = 1....
```

[↑ Back to docs](default_values_cppm_docs.md)

### `DISKANN_TRAINING_SET_SIZE`

```
    constexpr size_t DISKANN_MAX_PQ_CHUNKS = 100;
    constexpr size_t DISKANN_TRAINING_SET_SIZE = 100000;       // sample rate = data_size/TRAINING_S...
```

[↑ Back to docs](default_values_cppm_docs.md)

### `DISKANN_WARMUP_L`

```
    constexpr u32 DISKANN_NUM_NODES_TO_CACHE = 250000;         // cache node num
    constexpr u32 DISKANN_WARMUP_L = 20;
    constexpr u32 DISKANN_NU...
```

[↑ Back to docs](default_values_cppm_docs.md)

### `DISK_CACHE_MISS_VAR_NAME`

```
    constexpr std::string_view MEMORY_CACHE_MISS_VAR_NAME = "memory_cache_miss";             // global
    constexpr std::string_view DISK_CACHE_MISS_...
```

[↑ Back to docs](default_values_cppm_docs.md)

### `DISTANCE_COMPUTE_BLAS_DATABASE_BS`

```
    constexpr size_t DISTANCE_COMPUTE_BLAS_QUERY_BS = 4096;
    constexpr size_t DISTANCE_COMPUTE_BLAS_DATABASE_BS = 1024;

```

[↑ Back to docs](default_values_cppm_docs.md)

### `DISTANCE_COMPUTE_BLAS_QUERY_BS`

```
    // default distance compute blas parameter
    constexpr size_t DISTANCE_COMPUTE_BLAS_QUERY_BS = 4096;
    constexpr size_t DISTANCE_COMPUTE_BLAS_...
```

[↑ Back to docs](default_values_cppm_docs.md)

### `data_dir`

```

    constexpr std::string_view DATA_DIR_OPTION_NAME = "data_dir";
    constexpr std::string_view CATALOG_DIR_OPTION_NAME = "catalog_dir";
```

[↑ Back to docs](default_values_cppm_docs.md)

### `data_size`

```
    constexpr size_t DISKANN_MAX_PQ_CHUNKS = 100;
    constexpr size_t DISKANN_TRAINING_SET_SIZE = 100000;       // sample rate = data_size/TRAINING_S...
```

[↑ Back to docs](default_values_cppm_docs.md)

### `default`

```

export module infinity_core:default_values;

```

[↑ Back to docs](default_values_cppm_docs.md)

### `default_db`

```
    constexpr std::string_view SYSTEM_DB_NAME = "system";
    constexpr std::string_view DEFAULT_DB_NAME = "default_db";
    constexpr std::string_vie...
```

[↑ Back to docs](default_values_cppm_docs.md)

### `default_values`

```

export module infinity_core:default_values;

```

[↑ Back to docs](default_values_cppm_docs.md)

### `degree`

```
    constexpr f32 DISKANN_GRAPH_SLACK_FACTOR = 1.3f;   // In-mem index reserve factor
    constexpr size_t DISKANN_MAX_GRAPH_DEGREE = 512;   // SSD in...
```

[↑ Back to docs](default_values_cppm_docs.md)

### `delta_log_count`

```
    constexpr std::string_view SCHEDULE_POLICY_VAR_NAME = "schedule_policy";                 // global
    constexpr std::string_view DELTA_LOG_COUNT_...
```

[↑ Back to docs](default_values_cppm_docs.md)

### `dense_index_building_worker`

```
    constexpr std::string_view CACHE_RESULT_CAPACITY_OPTION_NAME = "cache_result_capacity";
    constexpr std::string_view DENSE_INDEX_BUILDING_WORKER...
```

[↑ Back to docs](default_values_cppm_docs.md)

### `disable`

```

    constexpr size_t MIN_CLEANUP_INTERVAL_SEC = 0; // 0 means disable the function
    constexpr size_t DEFAULT_CLEANUP_INTERVAL_SEC = 10;
```

[↑ Back to docs](default_values_cppm_docs.md)

### `disk_cache_dir`

```
    constexpr std::string_view OBJECT_STORAGE_ENABLE_HTTPS_OPTION_NAME = "enable_https";
    constexpr std::string_view OBJECT_STORAGE_DISK_CACHE_DIR_...
```

[↑ Back to docs](default_values_cppm_docs.md)

### `disk_cache_limit`

```
    constexpr std::string_view OBJECT_STORAGE_DISK_CACHE_DIR_OPTION_NAME = "disk_cache_dir";
    constexpr std::string_view OBJECT_STORAGE_DISK_CACHE_...
```

[↑ Back to docs](default_values_cppm_docs.md)

### `disk_cache_lru_count`

```
    constexpr std::string_view OBJECT_STORAGE_DISK_CACHE_LIMIT_OPTION_NAME = "disk_cache_limit";
    constexpr std::string_view OBJECT_STORAGE_DISK_CA...
```

[↑ Back to docs](default_values_cppm_docs.md)

### `disk_cache_miss`

```
    constexpr std::string_view MEMORY_CACHE_MISS_VAR_NAME = "memory_cache_miss";             // global
    constexpr std::string_view DISK_CACHE_MISS_...
```

[↑ Back to docs](default_values_cppm_docs.md)

### `diskann`

```

    // default diskann parameter
    constexpr size_t DISKANN_R = 16;
```

[↑ Back to docs](default_values_cppm_docs.md)

### `distance`

```
    constexpr std::string_view COLUMN_NAME_SCORE = "__score";
    constexpr std::string_view COLUMN_NAME_DISTANCE = "__distance";

```

[↑ Back to docs](default_values_cppm_docs.md)

### `distributed`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](default_values_cppm_docs.md)

### `double`

```

    // queue related constants, TODO: double check the necessary
    constexpr size_t BG_GROUND_TASK_QUEUE_SIZE = 65536;
```

[↑ Back to docs](default_values_cppm_docs.md)


## E

### `EMBEDDING_LIMIT`

```
    constexpr i64 MAX_BITMAP_SIZE = 65536;
    constexpr i64 EMBEDDING_LIMIT = 16384;
    constexpr auto PG_MSG_BUFFER_SIZE = 4096u;
```

[↑ Back to docs](default_values_cppm_docs.md)

### `EMVB_CENTROID_NPROBE`

```
    // default emvb parameter
    constexpr u32 EMVB_CENTROID_NPROBE = 3;
    constexpr f32 EMVB_THRESHOLD_FIRST = 0.0f;
```

[↑ Back to docs](default_values_cppm_docs.md)

### `EMVB_N_DOC_OUT_SECOND_STAGE_FACTOR`

```
    constexpr u32 EMVB_N_DOC_TO_SCORE_FACTOR = 100;
    constexpr u32 EMVB_N_DOC_OUT_SECOND_STAGE_FACTOR = 20;
    constexpr f32 EMVB_THRESHOLD_FINAL ...
```

[↑ Back to docs](default_values_cppm_docs.md)

### `EMVB_N_DOC_TO_SCORE_FACTOR`

```
    constexpr f32 EMVB_THRESHOLD_FIRST = 0.0f;
    constexpr u32 EMVB_N_DOC_TO_SCORE_FACTOR = 100;
    constexpr u32 EMVB_N_DOC_OUT_SECOND_STAGE_FACTO...
```

[↑ Back to docs](default_values_cppm_docs.md)

### `EMVB_THRESHOLD_FINAL`

```
    constexpr u32 EMVB_N_DOC_OUT_SECOND_STAGE_FACTOR = 20;
    constexpr f32 EMVB_THRESHOLD_FINAL = 0.0f;

```

[↑ Back to docs](default_values_cppm_docs.md)

### `EMVB_THRESHOLD_FIRST`

```
    constexpr u32 EMVB_CENTROID_NPROBE = 3;
    constexpr f32 EMVB_THRESHOLD_FIRST = 0.0f;
    constexpr u32 EMVB_N_DOC_TO_SCORE_FACTOR = 100;
```

[↑ Back to docs](default_values_cppm_docs.md)

### `ENABLE_PROFILE_VAR_NAME`

```
    constexpr std::string_view DISK_CACHE_MISS_VAR_NAME = "disk_cache_miss";                 // global
    constexpr std::string_view ENABLE_PROFILE_V...
```

[↑ Back to docs](default_values_cppm_docs.md)

### `EXECUTOR_TASK_QUEUE_SIZE`

```
    constexpr size_t BG_GROUND_TASK_QUEUE_SIZE = 65536;
    constexpr size_t EXECUTOR_TASK_QUEUE_SIZE = 1024;
    constexpr size_t DEFAULT_BLOCKING_QU...
```

[↑ Back to docs](default_values_cppm_docs.md)

### `Each`

```

    // Each row has one chunk.
    constexpr u64 DEFAULT_FIXLEN_CHUNK_SIZE = 65536L; // 1MB
```

[↑ Back to docs](default_values_cppm_docs.md)

### `either`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](default_values_cppm_docs.md)

### `emvb`

```

    // default emvb parameter
    constexpr u32 EMVB_CENTROID_NPROBE = 3;
```

[↑ Back to docs](default_values_cppm_docs.md)

### `enable_https`

```
    constexpr std::string_view OBJECT_STORAGE_SECRET_KEY_OPTION_NAME = "secret_key";
    constexpr std::string_view OBJECT_STORAGE_ENABLE_HTTPS_OPTION...
```

[↑ Back to docs](default_values_cppm_docs.md)

### `encoding`

```

    // Use for meta key encoding
    constexpr std::string_view NEXT_DATABASE_ID = "next_database_id";
```

[↑ Back to docs](default_values_cppm_docs.md)

### `except`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](default_values_cppm_docs.md)

### `export`

```

export module infinity_core:default_values;

```

[↑ Back to docs](default_values_cppm_docs.md)

### `express`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](default_values_cppm_docs.md)


## F

### `FOLLOWER_NUMBER_VAR_NAME`

```
    constexpr std::string_view CPU_USAGE_VAR_NAME = "cpu_usage";                             // global
    constexpr std::string_view FOLLOWER_NUMBER_...
```

[↑ Back to docs](default_values_cppm_docs.md)

### `FULLTEXT_INDEX_BUILDING_WORKER_OPTION_NAME`

```
    constexpr std::string_view SPARSE_INDEX_BUILDING_WORKER_OPTION_NAME = "sparse_index_building_worker";
    constexpr std::string_view FULLTEXT_INDE...
```

[↑ Back to docs](default_values_cppm_docs.md)

### `f32`

```
    constexpr u32 EMVB_CENTROID_NPROBE = 3;
    constexpr f32 EMVB_THRESHOLD_FIRST = 0.0f;
    constexpr u32 EMVB_N_DOC_TO_SCORE_FACTOR = 100;
```

[↑ Back to docs](default_values_cppm_docs.md)

### `f64`

```
    constexpr size_t DISKANN_TRAINING_SET_SIZE = 100000;       // sample rate = data_size/TRAINING_SET_SIZE
    constexpr f64 DISKANN_SPACE_FOR_CACHED...
```

[↑ Back to docs](default_values_cppm_docs.md)

### `factor`

```
    constexpr u32 DISKANN_NUM_CENTERS = 256;           // number of centers for pq chunk
    constexpr f32 DISKANN_GRAPH_SLACK_FACTOR = 1.3f;   // In-...
```

[↑ Back to docs](default_values_cppm_docs.md)

### `file`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](default_values_cppm_docs.md)

### `follower_number`

```
    constexpr std::string_view CPU_USAGE_VAR_NAME = "cpu_usage";                             // global
    constexpr std::string_view FOLLOWER_NUMBER_...
```

[↑ Back to docs](default_values_cppm_docs.md)

### `for`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](default_values_cppm_docs.md)

### `fulltext_index_building_worker`

```
    constexpr std::string_view SPARSE_INDEX_BUILDING_WORKER_OPTION_NAME = "sparse_index_building_worker";
    constexpr std::string_view FULLTEXT_INDE...
```

[↑ Back to docs](default_values_cppm_docs.md)

### `function`

```

    constexpr size_t MIN_CLEANUP_INTERVAL_SEC = 0; // 0 means disable the function
    constexpr size_t DEFAULT_CLEANUP_INTERVAL_SEC = 10;
```

[↑ Back to docs](default_values_cppm_docs.md)


## G

### `global`

```
    // Variable name
    constexpr std::string_view QUERY_COUNT_VAR_NAME = "query_count";                         // global and session
    constexpr ...
```

[↑ Back to docs](default_values_cppm_docs.md)

### `governing`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](default_values_cppm_docs.md)


## H

### `HNSW_BLOCK_SIZE`

```
    constexpr size_t HNSW_EF_CONSTRUCTION = 200;
    constexpr size_t HNSW_BLOCK_SIZE = 8192;
    constexpr size_t DEFAULT_PREFETCH_SIZE = 4;
```

[↑ Back to docs](default_values_cppm_docs.md)

### `HNSW_EF_CONSTRUCTION`

```
    constexpr size_t HNSW_M = 16;
    constexpr size_t HNSW_EF_CONSTRUCTION = 200;
    constexpr size_t HNSW_BLOCK_SIZE = 8192;
```

[↑ Back to docs](default_values_cppm_docs.md)

### `HNSW_M`

```
    // default hnsw parameter
    constexpr size_t HNSW_M = 16;
    constexpr size_t HNSW_EF_CONSTRUCTION = 200;
```

[↑ Back to docs](default_values_cppm_docs.md)

### `HTTP_PORT_OPTION_NAME`

```
    constexpr std::string_view POSTGRES_PORT_OPTION_NAME = "postgres_port";
    constexpr std::string_view HTTP_PORT_OPTION_NAME = "http_port";
    co...
```

[↑ Back to docs](default_values_cppm_docs.md)

### `has`

```

    // Each row has one chunk.
    constexpr u64 DEFAULT_FIXLEN_CHUNK_SIZE = 65536L; // 1MB
```

[↑ Back to docs](default_values_cppm_docs.md)

### `hidden`

```

    // hidden columns' id
    constexpr ColumnID COLUMN_IDENTIFIER_ROW_ID = static_cast<ColumnID>(std::numeric_limits<u64>::max() - 1);
```

[↑ Back to docs](default_values_cppm_docs.md)

### `hnsw`

```

    // default hnsw parameter
    constexpr size_t HNSW_M = 16;
```

[↑ Back to docs](default_values_cppm_docs.md)

### `http_port`

```
    constexpr std::string_view POSTGRES_PORT_OPTION_NAME = "postgres_port";
    constexpr std::string_view HTTP_PORT_OPTION_NAME = "http_port";
    co...
```

[↑ Back to docs](default_values_cppm_docs.md)

### `https`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](default_values_cppm_docs.md)


## I

### `INITIAL_VECTOR_CHUNK_ID`

```
    constexpr i64 DEFAULT_VECTOR_SIZE = DEFAULT_BLOCK_CAPACITY;
    constexpr u64 INITIAL_VECTOR_CHUNK_ID = std::numeric_limits<u64>::max();

```

[↑ Back to docs](default_values_cppm_docs.md)

### `INSERT_BATCH_ROW_LIMIT`

```

    constexpr size_t INSERT_BATCH_ROW_LIMIT = 8192;

```

[↑ Back to docs](default_values_cppm_docs.md)

### `INVALID_BLOCK_ID`

```
    constexpr i64 MIN_BLOCK_CAPACITY = 8192;
    constexpr i16 INVALID_BLOCK_ID = std::numeric_limits<u16>::max();
    constexpr i64 MAX_BLOCK_COUNT_I...
```

[↑ Back to docs](default_values_cppm_docs.md)

### `INVALID_COLUMN_ID`

```

    constexpr u64 INVALID_COLUMN_ID = std::numeric_limits<u64>::max();

```

[↑ Back to docs](default_values_cppm_docs.md)

### `INVALID_SEGMENT_ID`

```
    constexpr u64 SEGMENT_MASK_IN_DOCID = 0x7FFFFF; // it should be adjusted together with DEFAULT_SEGMENT_CAPACITY
    constexpr u32 INVALID_SEGMENT_...
```

[↑ Back to docs](default_values_cppm_docs.md)

### `Inc`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](default_values_cppm_docs.md)

### `InfiniFlow`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](default_values_cppm_docs.md)

### `i16`

```
    constexpr i64 MIN_BLOCK_CAPACITY = 8192;
    constexpr i16 INVALID_BLOCK_ID = std::numeric_limits<u16>::max();
    constexpr i64 MAX_BLOCK_COUNT_I...
```

[↑ Back to docs](default_values_cppm_docs.md)

### `i64`

```
    // type related constants
    constexpr i64 MAX_VARCHAR_SIZE = 65536;
    constexpr i64 MAX_BLOB_SIZE = 65536L * 65536L;
```

[↑ Back to docs](default_values_cppm_docs.md)

### `implied`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](default_values_cppm_docs.md)

### `import`

```

import :infinity_type;

```

[↑ Back to docs](default_values_cppm_docs.md)

### `index`

```
    constexpr u32 DISKANN_NUM_CENTERS = 256;           // number of centers for pq chunk
    constexpr f32 DISKANN_GRAPH_SLACK_FACTOR = 1.3f;   // In-...
```

[↑ Back to docs](default_values_cppm_docs.md)

### `infinity`

```

export module infinity_core:default_values;

```

[↑ Back to docs](default_values_cppm_docs.md)

### `infinity_core`

```

export module infinity_core:default_values;

```

[↑ Back to docs](default_values_cppm_docs.md)

### `infinity_type`

```

import :infinity_type;

```

[↑ Back to docs](default_values_cppm_docs.md)

### `int`

```

    constexpr i64 MIN_CHECKPOINT_INTERVAL_SEC = 0;                          // 0 means disable checkpoint
    constexpr i64 DEFAULT_CHECKPOINT_INTERV...
```

[↑ Back to docs](default_values_cppm_docs.md)

### `iterations`

```
    constexpr u32 DISKANN_WARMUP_L = 20;
    constexpr u32 DISKANN_NUM_KMEANS_REPS = 12;        // max iterations of lloyds kmeans
    constexpr u32 D...
```

[↑ Back to docs](default_values_cppm_docs.md)


## K

### `KIND`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](default_values_cppm_docs.md)

### `key`

```
    constexpr std::string_view OBJECT_STORAGE_BUCKET_OPTION_NAME = "bucket_name";
    constexpr std::string_view OBJECT_STORAGE_ACCESS_KEY_OPTION_NAME...
```

[↑ Back to docs](default_values_cppm_docs.md)

### `kmeans`

```
    constexpr u32 DISKANN_WARMUP_L = 20;
    constexpr u32 DISKANN_NUM_KMEANS_REPS = 12;        // max iterations of lloyds kmeans
    constexpr u32 D...
```

[↑ Back to docs](default_values_cppm_docs.md)


## L

### `L1_CACHE_SIZE`

```
    constexpr int MAX_TUPLE_LENGTH = 1024;
    constexpr size_t L1_CACHE_SIZE = 32 * KB;

```

[↑ Back to docs](default_values_cppm_docs.md)

### `LICENSE`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](default_values_cppm_docs.md)

### `LOG_DIR_OPTION_NAME`

```

    constexpr std::string_view LOG_DIR_OPTION_NAME = "log_dir";
    constexpr std::string_view LOG_TO_STDOUT_OPTION_NAME = "log_to_stdout";
```

[↑ Back to docs](default_values_cppm_docs.md)

### `LOG_FILENAME_OPTION_NAME`

```
    constexpr std::string_view PEER_SERVER_CONNECTION_POOL_SIZE_OPTION_NAME = "peer_server_connection_pool_size";
    constexpr std::string_view LOG_F...
```

[↑ Back to docs](default_values_cppm_docs.md)

### `LOG_FILE_MAX_SIZE_OPTION_NAME`

```
    constexpr std::string_view LOG_TO_STDOUT_OPTION_NAME = "log_to_stdout";
    constexpr std::string_view LOG_FILE_MAX_SIZE_OPTION_NAME = "log_file_m...
```

[↑ Back to docs](default_values_cppm_docs.md)

### `LOG_FILE_ROTATE_COUNT_OPTION_NAME`

```
    constexpr std::string_view LOG_FILE_MAX_SIZE_OPTION_NAME = "log_file_max_size";
    constexpr std::string_view LOG_FILE_ROTATE_COUNT_OPTION_NAME =...
```

[↑ Back to docs](default_values_cppm_docs.md)

### `LOG_LEVEL_OPTION_NAME`

```
    constexpr std::string_view LOG_FILE_ROTATE_COUNT_OPTION_NAME = "log_file_rotate_count";
    constexpr std::string_view LOG_LEVEL_OPTION_NAME = "lo...
```

[↑ Back to docs](default_values_cppm_docs.md)

### `LOG_TO_STDOUT_OPTION_NAME`

```
    constexpr std::string_view LOG_DIR_OPTION_NAME = "log_dir";
    constexpr std::string_view LOG_TO_STDOUT_OPTION_NAME = "log_to_stdout";
    conste...
```

[↑ Back to docs](default_values_cppm_docs.md)

### `LRU_NUM_OPTION_NAME`

```
    constexpr std::string_view BUFFER_MANAGER_SIZE_OPTION_NAME = "buffer_manager_size";
    constexpr std::string_view LRU_NUM_OPTION_NAME = "lru_num"...
```

[↑ Back to docs](default_values_cppm_docs.md)

### `License`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](default_values_cppm_docs.md)

### `Licensed`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](default_values_cppm_docs.md)

### `language`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](default_values_cppm_docs.md)

### `law`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](default_values_cppm_docs.md)

### `licenses`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](default_values_cppm_docs.md)

### `limitations`

```
// See the License for the specific language governing permissions and
// limitations under the License.

```

[↑ Back to docs](default_values_cppm_docs.md)

### `lloyds`

```
    constexpr u32 DISKANN_WARMUP_L = 20;
    constexpr u32 DISKANN_NUM_KMEANS_REPS = 12;        // max iterations of lloyds kmeans
    constexpr u32 D...
```

[↑ Back to docs](default_values_cppm_docs.md)

### `local`

```

    constexpr std::string_view DEFAULT_STORAGE_TYPE = "local";
    constexpr std::string_view DEFAULT_OBJECT_STORAGE_BUCKET = "infinity";
```

[↑ Back to docs](default_values_cppm_docs.md)

### `localdiskcache`

```
    constexpr std::string_view DEFAULT_OBJECT_STORAGE_BUCKET = "infinity";
    constexpr std::string_view DEFAULT_OBJECT_STORAGE_DISK_CACHE_DIR = "/va...
```

[↑ Back to docs](default_values_cppm_docs.md)

### `log`

```

    constexpr std::string_view WAL_FILE_TEMP_FILE = "wal.log";
    constexpr std::string_view WAL_FILE_PREFIX = "wal.log";
```

[↑ Back to docs](default_values_cppm_docs.md)

### `log_dir`

```

    constexpr std::string_view LOG_DIR_OPTION_NAME = "log_dir";
    constexpr std::string_view LOG_TO_STDOUT_OPTION_NAME = "log_to_stdout";
```

[↑ Back to docs](default_values_cppm_docs.md)

### `log_file_max_size`

```
    constexpr std::string_view LOG_TO_STDOUT_OPTION_NAME = "log_to_stdout";
    constexpr std::string_view LOG_FILE_MAX_SIZE_OPTION_NAME = "log_file_m...
```

[↑ Back to docs](default_values_cppm_docs.md)

### `log_file_rotate_count`

```
    constexpr std::string_view LOG_FILE_MAX_SIZE_OPTION_NAME = "log_file_max_size";
    constexpr std::string_view LOG_FILE_ROTATE_COUNT_OPTION_NAME =...
```

[↑ Back to docs](default_values_cppm_docs.md)

### `log_filename`

```
    constexpr std::string_view PEER_SERVER_CONNECTION_POOL_SIZE_OPTION_NAME = "peer_server_connection_pool_size";
    constexpr std::string_view LOG_F...
```

[↑ Back to docs](default_values_cppm_docs.md)

### `log_level`

```
    constexpr std::string_view LOG_FILE_ROTATE_COUNT_OPTION_NAME = "log_file_rotate_count";
    constexpr std::string_view LOG_LEVEL_OPTION_NAME = "lo...
```

[↑ Back to docs](default_values_cppm_docs.md)

### `log_to_stdout`

```
    constexpr std::string_view LOG_DIR_OPTION_NAME = "log_dir";
    constexpr std::string_view LOG_TO_STDOUT_OPTION_NAME = "log_to_stdout";
    conste...
```

[↑ Back to docs](default_values_cppm_docs.md)

### `lru_num`

```
    constexpr std::string_view BUFFER_MANAGER_SIZE_OPTION_NAME = "buffer_manager_size";
    constexpr std::string_view LRU_NUM_OPTION_NAME = "lru_num"...
```

[↑ Back to docs](default_values_cppm_docs.md)


## M

### `MAX_BITMAP_SIZE`

```
    constexpr i64 MAX_BLOB_SIZE = 65536L * 65536L;
    constexpr i64 MAX_BITMAP_SIZE = 65536;
    constexpr i64 EMBEDDING_LIMIT = 16384;
```

[↑ Back to docs](default_values_cppm_docs.md)

### `MAX_BLOB_SIZE`

```
    constexpr i64 MAX_VARCHAR_SIZE = 65536;
    constexpr i64 MAX_BLOB_SIZE = 65536L * 65536L;
    constexpr i64 MAX_BITMAP_SIZE = 65536;
```

[↑ Back to docs](default_values_cppm_docs.md)

### `MAX_BLOCK_CAPACITY`

```
    // column vector related constants
    constexpr i64 MAX_BLOCK_CAPACITY = 65536L;
    constexpr i64 DEFAULT_BLOCK_CAPACITY = 8192;
```

[↑ Back to docs](default_values_cppm_docs.md)

### `MAX_BLOCK_COUNT_IN_SEGMENT`

```
    constexpr i16 INVALID_BLOCK_ID = std::numeric_limits<u16>::max();
    constexpr i64 MAX_BLOCK_COUNT_IN_SEGMENT = 65536L;

```

[↑ Back to docs](default_values_cppm_docs.md)

### `MAX_CHECKPOINT_INTERVAL_SEC`

```
    constexpr std::string_view DEFAULT_CHECKPOINT_INTERVAL_SEC_STR = "30s"; // 30 seconds
    constexpr i64 MAX_CHECKPOINT_INTERVAL_SEC = 60 * 60 * 24...
```

[↑ Back to docs](default_values_cppm_docs.md)

### `MAX_CHECKPOINT_INTERVAL_WAL_BYTES`

```
    constexpr std::string_view DELTA_CHECKPOINT_INTERVAL_WAL_BYTES_STR = "64MB"; // 64 MB
    constexpr i64 MAX_CHECKPOINT_INTERVAL_WAL_BYTES = 1024l ...
```

[↑ Back to docs](default_values_cppm_docs.md)

### `MAX_CLEANUP_INTERVAL_SEC`

```
    constexpr std::string_view DEFAULT_CLEANUP_INTERVAL_SEC_STR = "10s"; // 10 seconds
    constexpr size_t MAX_CLEANUP_INTERVAL_SEC = 60 * 60 * 24 * ...
```

[↑ Back to docs](default_values_cppm_docs.md)

### `MAX_COMPACT_INTERVAL_SEC`

```
    constexpr std::string_view DEFAULT_COMPACT_INTERVAL_SEC_STR = "10s"; // 10 seconds
    constexpr size_t MAX_COMPACT_INTERVAL_SEC = 60 * 60 * 24 * ...
```

[↑ Back to docs](default_values_cppm_docs.md)

### `MAX_IDENTIFIER_NAME_LENGTH`

```
    // infinity related constants
    constexpr u64 MAX_IDENTIFIER_NAME_LENGTH = 65536;

```

[↑ Back to docs](default_values_cppm_docs.md)

### `MAX_MEMINDEX_CAPACITY`

```
    constexpr size_t DEFAULT_MEMINDEX_CAPACITY = 8 * DEFAULT_BLOCK_CAPACITY; // 8 * 8192 = 65536 rows
    constexpr size_t MAX_MEMINDEX_CAPACITY = DEF...
```

[↑ Back to docs](default_values_cppm_docs.md)

### `MAX_OPTIMIZE_INTERVAL_SEC`

```
    constexpr std::string_view DEFAULT_OPTIMIZE_INTERVAL_SEC_STR = "10s"; // 10 seconds
    constexpr size_t MAX_OPTIMIZE_INTERVAL_SEC = 60 * 60 * 24 ...
```

[↑ Back to docs](default_values_cppm_docs.md)

### `MAX_TIMESTAMP`

```
    constexpr u64 MAX_TXN_ID = std::numeric_limits<u64>::max();
    constexpr u64 MAX_TIMESTAMP = std::numeric_limits<u64>::max();
    constexpr TxnTi...
```

[↑ Back to docs](default_values_cppm_docs.md)

### `MAX_TUPLE_LENGTH`

```

    constexpr int MAX_TUPLE_LENGTH = 1024;
    constexpr size_t L1_CACHE_SIZE = 32 * KB;
```

[↑ Back to docs](default_values_cppm_docs.md)

### `MAX_TXN_ID`

```
    // transaction related constants
    constexpr u64 MAX_TXN_ID = std::numeric_limits<u64>::max();
    constexpr u64 MAX_TIMESTAMP = std::numeric_li...
```

[↑ Back to docs](default_values_cppm_docs.md)

### `MAX_VARCHAR_SIZE`

```
    // type related constants
    constexpr i64 MAX_VARCHAR_SIZE = 65536;
    constexpr i64 MAX_BLOB_SIZE = 65536L * 65536L;
```

[↑ Back to docs](default_values_cppm_docs.md)

### `MAX_VECTOR_CHUNK_COUNT`

```
    constexpr u64 MAX_VECTOR_CHUNK_SIZE = 1024 * 1024UL;
    constexpr u64 MAX_VECTOR_CHUNK_COUNT = std::numeric_limits<u64>::max();

```

[↑ Back to docs](default_values_cppm_docs.md)

### `MAX_VECTOR_CHUNK_SIZE`

```
    constexpr u64 MIN_VECTOR_CHUNK_SIZE = 4096UL;
    constexpr u64 MAX_VECTOR_CHUNK_SIZE = 1024 * 1024UL;
    constexpr u64 MAX_VECTOR_CHUNK_COUNT = ...
```

[↑ Back to docs](default_values_cppm_docs.md)

### `MAX_WAL_FILE_SIZE_THRESHOLD`

```
    constexpr std::string_view DEFAULT_WAL_FILE_SIZE_THRESHOLD_STR = "1GB";              // 1GB
    constexpr i64 MAX_WAL_FILE_SIZE_THRESHOLD = 1024l ...
```

[↑ Back to docs](default_values_cppm_docs.md)

### `MEMINDEX_MEMORY_QUOTA_OPTION_NAME`

```
    constexpr std::string_view TEMP_DIR_OPTION_NAME = "temp_dir";
    constexpr std::string_view MEMINDEX_MEMORY_QUOTA_OPTION_NAME = "memindex_memory_...
```

[↑ Back to docs](default_values_cppm_docs.md)

### `MEMORY_CACHE_MISS_VAR_NAME`

```
    constexpr std::string_view CACHE_RESULT_NUM_VAR_NAME = "cache_result_num";               // global
    constexpr std::string_view MEMORY_CACHE_MIS...
```

[↑ Back to docs](default_values_cppm_docs.md)

### `MEM_INDEX_CAPACITY_OPTION_NAME`

```
    constexpr std::string_view OPTIMIZE_INTERVAL_OPTION_NAME = "optimize_interval";
    constexpr std::string_view MEM_INDEX_CAPACITY_OPTION_NAME = "m...
```

[↑ Back to docs](default_values_cppm_docs.md)

### `MIN_BLOCK_CAPACITY`

```
    constexpr u64 BLOCK_OFFSET_MASK = 0x1FFF; // it should be adjusted together with DEFAULT_BLOCK_CAPACITY
    constexpr i64 MIN_BLOCK_CAPACITY = 819...
```

[↑ Back to docs](default_values_cppm_docs.md)

### `MIN_CHECKPOINT_INTERVAL_SEC`

```

    constexpr i64 MIN_CHECKPOINT_INTERVAL_SEC = 0;                          // 0 means disable checkpoint
    constexpr i64 DEFAULT_CHECKPOINT_INTERV...
```

[↑ Back to docs](default_values_cppm_docs.md)

### `MIN_CHECKPOINT_INTERVAL_WAL_BYTES`

```

    constexpr i64 MIN_CHECKPOINT_INTERVAL_WAL_BYTES = 1024;                      // 1K
    constexpr i64 DELTA_CHECKPOINT_INTERVAL_WAL_BYTES = 64 * 1...
```

[↑ Back to docs](default_values_cppm_docs.md)

### `MIN_CLEANUP_INTERVAL_SEC`

```

    constexpr size_t MIN_CLEANUP_INTERVAL_SEC = 0; // 0 means disable the function
    constexpr size_t DEFAULT_CLEANUP_INTERVAL_SEC = 10;
```

[↑ Back to docs](default_values_cppm_docs.md)

### `MIN_COMPACT_INTERVAL_SEC`

```

    constexpr size_t MIN_COMPACT_INTERVAL_SEC = 0; // 0 means disable the function
    constexpr size_t DEFAULT_COMPACT_INTERVAL_SEC = 10;
```

[↑ Back to docs](default_values_cppm_docs.md)

### `MIN_MEMINDEX_CAPACITY`

```

    constexpr size_t MIN_MEMINDEX_CAPACITY = DEFAULT_BLOCK_CAPACITY;         // 1 Block
    constexpr size_t DEFAULT_MEMINDEX_CAPACITY = 8 * DEFAULT_...
```

[↑ Back to docs](default_values_cppm_docs.md)

### `MIN_OPTIMIZE_INTERVAL_SEC`

```

    constexpr size_t MIN_OPTIMIZE_INTERVAL_SEC = 1;
    constexpr size_t DEFAULT_OPTIMIZE_INTERVAL_SEC = 10;
```

[↑ Back to docs](default_values_cppm_docs.md)

### `MIN_VECTOR_CHUNK_SIZE`

```

    constexpr u64 MIN_VECTOR_CHUNK_SIZE = 4096UL;
    constexpr u64 MAX_VECTOR_CHUNK_SIZE = 1024 * 1024UL;
```

[↑ Back to docs](default_values_cppm_docs.md)

### `MIN_WAL_FILE_SIZE_THRESHOLD`

```

    constexpr i64 MIN_WAL_FILE_SIZE_THRESHOLD = 1024;                                    // 1KB
    constexpr i64 DEFAULT_WAL_FILE_SIZE_THRESHOLD = 1...
```

[↑ Back to docs](default_values_cppm_docs.md)

### `max`

```

    constexpr u64 INVALID_COLUMN_ID = std::numeric_limits<u64>::max();

```

[↑ Back to docs](default_values_cppm_docs.md)

### `may`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](default_values_cppm_docs.md)

### `means`

```

    constexpr size_t MIN_CLEANUP_INTERVAL_SEC = 0; // 0 means disable the function
    constexpr size_t DEFAULT_CLEANUP_INTERVAL_SEC = 10;
```

[↑ Back to docs](default_values_cppm_docs.md)

### `mem`

```
    constexpr size_t DISKANN_TRAINING_SET_SIZE = 100000;       // sample rate = data_size/TRAINING_SET_SIZE
    constexpr f64 DISKANN_SPACE_FOR_CACHED...
```

[↑ Back to docs](default_values_cppm_docs.md)

### `mem_index_capacity`

```
    constexpr std::string_view OPTIMIZE_INTERVAL_OPTION_NAME = "optimize_interval";
    constexpr std::string_view MEM_INDEX_CAPACITY_OPTION_NAME = "m...
```

[↑ Back to docs](default_values_cppm_docs.md)

### `memindex_memory_quota`

```
    constexpr std::string_view TEMP_DIR_OPTION_NAME = "temp_dir";
    constexpr std::string_view MEMINDEX_MEMORY_QUOTA_OPTION_NAME = "memindex_memory_...
```

[↑ Back to docs](default_values_cppm_docs.md)

### `memory`

```
    constexpr size_t DISKANN_TRAINING_SET_SIZE = 100000;       // sample rate = data_size/TRAINING_SET_SIZE
    constexpr f64 DISKANN_SPACE_FOR_CACHED...
```

[↑ Back to docs](default_values_cppm_docs.md)

### `memory_cache_miss`

```
    constexpr std::string_view CACHE_RESULT_NUM_VAR_NAME = "cache_result_num";               // global
    constexpr std::string_view MEMORY_CACHE_MIS...
```

[↑ Back to docs](default_values_cppm_docs.md)

### `meta`

```

    // Use for meta key encoding
    constexpr std::string_view NEXT_DATABASE_ID = "next_database_id";
```

[↑ Back to docs](default_values_cppm_docs.md)

### `module`

```

export module infinity_core:default_values;

```

[↑ Back to docs](default_values_cppm_docs.md)

### `month`

```
    constexpr std::string_view DEFAULT_CLEANUP_INTERVAL_SEC_STR = "10s"; // 10 seconds
    constexpr size_t MAX_CLEANUP_INTERVAL_SEC = 60 * 60 * 24 * ...
```

[↑ Back to docs](default_values_cppm_docs.md)


## N

### `NEXT_BLOCK_ID`

```
    constexpr std::string_view NEXT_INDEX_ID = "next_index_id";
    constexpr std::string_view NEXT_BLOCK_ID = "next_block_id";

```

[↑ Back to docs](default_values_cppm_docs.md)

### `NEXT_COLUMN_ID`

```
    constexpr std::string_view NEXT_TABLE_ID = "next_table_id";
    constexpr std::string_view NEXT_COLUMN_ID = "next_column_id";
    constexpr std::s...
```

[↑ Back to docs](default_values_cppm_docs.md)

### `NEXT_DATABASE_ID`

```
    // Use for meta key encoding
    constexpr std::string_view NEXT_DATABASE_ID = "next_database_id";
    constexpr std::string_view NEXT_TABLE_ID = ...
```

[↑ Back to docs](default_values_cppm_docs.md)

### `NEXT_INDEX_ID`

```
    constexpr std::string_view NEXT_COLUMN_ID = "next_column_id";
    constexpr std::string_view NEXT_INDEX_ID = "next_index_id";
    constexpr std::s...
```

[↑ Back to docs](default_values_cppm_docs.md)

### `NEXT_TABLE_ID`

```
    constexpr std::string_view NEXT_DATABASE_ID = "next_database_id";
    constexpr std::string_view NEXT_TABLE_ID = "next_table_id";
    constexpr st...
```

[↑ Back to docs](default_values_cppm_docs.md)

### `NEXT_TXN_ID_VAR_NAME`

```
    constexpr std::string_view DELTA_LOG_COUNT_VAR_NAME = "delta_log_count";                 // global
    constexpr std::string_view NEXT_TXN_ID_VAR_...
```

[↑ Back to docs](default_values_cppm_docs.md)

### `name`

```

namespace infinity {

```

[↑ Back to docs](default_values_cppm_docs.md)

### `namespace`

```

namespace infinity {

```

[↑ Back to docs](default_values_cppm_docs.md)

### `necessary`

```

    // queue related constants, TODO: double check the necessary
    constexpr size_t BG_GROUND_TASK_QUEUE_SIZE = 65536;
```

[↑ Back to docs](default_values_cppm_docs.md)

### `network`

```

    // network
    constexpr size_t DEFAULT_HTTP_PORT = 23820;
```

[↑ Back to docs](default_values_cppm_docs.md)

### `next_block_id`

```
    constexpr std::string_view NEXT_INDEX_ID = "next_index_id";
    constexpr std::string_view NEXT_BLOCK_ID = "next_block_id";

```

[↑ Back to docs](default_values_cppm_docs.md)

### `next_column_id`

```
    constexpr std::string_view NEXT_TABLE_ID = "next_table_id";
    constexpr std::string_view NEXT_COLUMN_ID = "next_column_id";
    constexpr std::s...
```

[↑ Back to docs](default_values_cppm_docs.md)

### `next_database_id`

```
    // Use for meta key encoding
    constexpr std::string_view NEXT_DATABASE_ID = "next_database_id";
    constexpr std::string_view NEXT_TABLE_ID = ...
```

[↑ Back to docs](default_values_cppm_docs.md)

### `next_index_id`

```
    constexpr std::string_view NEXT_COLUMN_ID = "next_column_id";
    constexpr std::string_view NEXT_INDEX_ID = "next_index_id";
    constexpr std::s...
```

[↑ Back to docs](default_values_cppm_docs.md)

### `next_table_id`

```
    constexpr std::string_view NEXT_DATABASE_ID = "next_database_id";
    constexpr std::string_view NEXT_TABLE_ID = "next_table_id";
    constexpr st...
```

[↑ Back to docs](default_values_cppm_docs.md)

### `next_transaction_id`

```
    constexpr std::string_view DELTA_LOG_COUNT_VAR_NAME = "delta_log_count";                 // global
    constexpr std::string_view NEXT_TXN_ID_VAR_...
```

[↑ Back to docs](default_values_cppm_docs.md)

### `node`

```
    constexpr f64 DISKANN_THRESHOLD_FOR_CACHING_IN_GB = 1.0;   //
    constexpr u32 DISKANN_NUM_NODES_TO_CACHE = 250000;         // cache node num
   ...
```

[↑ Back to docs](default_values_cppm_docs.md)

### `not`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](default_values_cppm_docs.md)

### `num`

```

    constexpr u64 INVALID_COLUMN_ID = std::numeric_limits<u64>::max();

```

[↑ Back to docs](default_values_cppm_docs.md)

### `number`

```
    constexpr u32 DISKANN_NUM_KMEANS_REPS = 12;        // max iterations of lloyds kmeans
    constexpr u32 DISKANN_NUM_CENTERS = 256;           // nu...
```

[↑ Back to docs](default_values_cppm_docs.md)

### `numeric_limits`

```

    constexpr u64 INVALID_COLUMN_ID = std::numeric_limits<u64>::max();

```

[↑ Back to docs](default_values_cppm_docs.md)


## O

### `OBJECT_STORAGE_ACCESS_KEY_OPTION_NAME`

```
    constexpr std::string_view OBJECT_STORAGE_BUCKET_OPTION_NAME = "bucket_name";
    constexpr std::string_view OBJECT_STORAGE_ACCESS_KEY_OPTION_NAME...
```

[↑ Back to docs](default_values_cppm_docs.md)

### `OBJECT_STORAGE_BUCKET_OPTION_NAME`

```
    constexpr std::string_view OBJECT_STORAGE_URL_OPTION_NAME = "url";
    constexpr std::string_view OBJECT_STORAGE_BUCKET_OPTION_NAME = "bucket_name...
```

[↑ Back to docs](default_values_cppm_docs.md)

### `OBJECT_STORAGE_DISK_CACHE_DIR_OPTION_NAME`

```
    constexpr std::string_view OBJECT_STORAGE_ENABLE_HTTPS_OPTION_NAME = "enable_https";
    constexpr std::string_view OBJECT_STORAGE_DISK_CACHE_DIR_...
```

[↑ Back to docs](default_values_cppm_docs.md)

### `OBJECT_STORAGE_DISK_CACHE_LIMIT_OPTION_NAME`

```
    constexpr std::string_view OBJECT_STORAGE_DISK_CACHE_DIR_OPTION_NAME = "disk_cache_dir";
    constexpr std::string_view OBJECT_STORAGE_DISK_CACHE_...
```

[↑ Back to docs](default_values_cppm_docs.md)

### `OBJECT_STORAGE_DISK_CACHE_LRU_COUNT_OPTION_NAME`

```
    constexpr std::string_view OBJECT_STORAGE_DISK_CACHE_LIMIT_OPTION_NAME = "disk_cache_limit";
    constexpr std::string_view OBJECT_STORAGE_DISK_CA...
```

[↑ Back to docs](default_values_cppm_docs.md)

### `OBJECT_STORAGE_ENABLE_HTTPS_OPTION_NAME`

```
    constexpr std::string_view OBJECT_STORAGE_SECRET_KEY_OPTION_NAME = "secret_key";
    constexpr std::string_view OBJECT_STORAGE_ENABLE_HTTPS_OPTION...
```

[↑ Back to docs](default_values_cppm_docs.md)

### `OBJECT_STORAGE_OPTION_NAME`

```
    constexpr std::string_view STORAGE_TYPE_OPTION_NAME = "storage_type";
    constexpr std::string_view OBJECT_STORAGE_OPTION_NAME = "object_storage"...
```

[↑ Back to docs](default_values_cppm_docs.md)

### `OBJECT_STORAGE_SECRET_KEY_OPTION_NAME`

```
    constexpr std::string_view OBJECT_STORAGE_ACCESS_KEY_OPTION_NAME = "access_key";
    constexpr std::string_view OBJECT_STORAGE_SECRET_KEY_OPTION_N...
```

[↑ Back to docs](default_values_cppm_docs.md)

### `OBJECT_STORAGE_URL_OPTION_NAME`

```
    constexpr std::string_view OBJECT_STORAGE_OPTION_NAME = "object_storage";
    constexpr std::string_view OBJECT_STORAGE_URL_OPTION_NAME = "url";
 ...
```

[↑ Back to docs](default_values_cppm_docs.md)

### `OPEN_FILE_COUNT_VAR_NAME`

```
    constexpr std::string_view SYSTEM_MEMORY_USAGE_VAR_NAME = "system_memory_usage";         // global
    constexpr std::string_view OPEN_FILE_COUNT_...
```

[↑ Back to docs](default_values_cppm_docs.md)

### `OPTIMIZE_INTERVAL_OPTION_NAME`

```
    constexpr std::string_view COMPACT_INTERVAL_OPTION_NAME = "compact_interval";
    constexpr std::string_view OPTIMIZE_INTERVAL_OPTION_NAME = "opti...
```

[↑ Back to docs](default_values_cppm_docs.md)

### `object_storage`

```
    constexpr std::string_view STORAGE_TYPE_OPTION_NAME = "storage_type";
    constexpr std::string_view OBJECT_STORAGE_OPTION_NAME = "object_storage"...
```

[↑ Back to docs](default_values_cppm_docs.md)

### `obtain`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](default_values_cppm_docs.md)

### `off`

```

    constexpr std::string_view DEFAULT_RESULT_CACHE = "off";
    constexpr size_t DEFAULT_CACHE_RESULT_CAPACITY = 10000;
```

[↑ Back to docs](default_values_cppm_docs.md)

### `one`

```

    // Each row has one chunk.
    constexpr u64 DEFAULT_FIXLEN_CHUNK_SIZE = 65536L; // 1MB
```

[↑ Back to docs](default_values_cppm_docs.md)

### `open_file_count`

```
    constexpr std::string_view SYSTEM_MEMORY_USAGE_VAR_NAME = "system_memory_usage";         // global
    constexpr std::string_view OPEN_FILE_COUNT_...
```

[↑ Back to docs](default_values_cppm_docs.md)

### `optimize_interval`

```
    constexpr std::string_view COMPACT_INTERVAL_OPTION_NAME = "compact_interval";
    constexpr std::string_view OPTIMIZE_INTERVAL_OPTION_NAME = "opti...
```

[↑ Back to docs](default_values_cppm_docs.md)

### `option`

```

    // default query option parameter
    constexpr u32 DEFAULT_MATCH_TEXT_OPTION_TOP_N = 10;
```

[↑ Back to docs](default_values_cppm_docs.md)

### `org`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](default_values_cppm_docs.md)


## P

### `PEER_CONNECT_TIMEOUT_OPTION_NAME`

```
    constexpr std::string_view PEER_RETRY_COUNT_OPTION_NAME = "peer_retry_count";
    constexpr std::string_view PEER_CONNECT_TIMEOUT_OPTION_NAME = "p...
```

[↑ Back to docs](default_values_cppm_docs.md)

### `PEER_RECV_TIMEOUT_OPTION_NAME`

```
    constexpr std::string_view PEER_CONNECT_TIMEOUT_OPTION_NAME = "peer_connect_timeout";
    constexpr std::string_view PEER_RECV_TIMEOUT_OPTION_NAME...
```

[↑ Back to docs](default_values_cppm_docs.md)

### `PEER_RETRY_COUNT_OPTION_NAME`

```
    constexpr std::string_view PEER_RETRY_DELAY_OPTION_NAME = "peer_retry_delay";
    constexpr std::string_view PEER_RETRY_COUNT_OPTION_NAME = "peer_...
```

[↑ Back to docs](default_values_cppm_docs.md)

### `PEER_RETRY_DELAY_OPTION_NAME`

```

    constexpr std::string_view PEER_RETRY_DELAY_OPTION_NAME = "peer_retry_delay";
    constexpr std::string_view PEER_RETRY_COUNT_OPTION_NAME = "peer...
```

[↑ Back to docs](default_values_cppm_docs.md)

### `PEER_SEND_TIMEOUT_OPTION_NAME`

```
    constexpr std::string_view PEER_RECV_TIMEOUT_OPTION_NAME = "peer_recv_timeout";
    constexpr std::string_view PEER_SEND_TIMEOUT_OPTION_NAME = "pe...
```

[↑ Back to docs](default_values_cppm_docs.md)

### `PEER_SERVER_CONNECTION_POOL_SIZE_OPTION_NAME`

```
    constexpr std::string_view CONNECTION_POOL_SIZE_OPTION_NAME = "connection_pool_size";
    constexpr std::string_view PEER_SERVER_CONNECTION_POOL_S...
```

[↑ Back to docs](default_values_cppm_docs.md)

### `PEER_SERVER_IP_OPTION_NAME`

```
    constexpr std::string_view SERVER_ADDRESS_OPTION_NAME = "server_address";
    constexpr std::string_view PEER_SERVER_IP_OPTION_NAME = "peer_ip";
 ...
```

[↑ Back to docs](default_values_cppm_docs.md)

### `PEER_SERVER_PORT_OPTION_NAME`

```
    constexpr std::string_view PEER_SERVER_IP_OPTION_NAME = "peer_ip";
    constexpr std::string_view PEER_SERVER_PORT_OPTION_NAME = "peer_port";

```

[↑ Back to docs](default_values_cppm_docs.md)

### `PERSISTENCE_DIR_OPTION_NAME`

```

    constexpr std::string_view PERSISTENCE_DIR_OPTION_NAME = "persistence_dir";
    constexpr std::string_view PERSISTENCE_OBJECT_SIZE_LIMIT_OPTION_N...
```

[↑ Back to docs](default_values_cppm_docs.md)

### `PERSISTENCE_OBJECT_SIZE_LIMIT_OPTION_NAME`

```
    constexpr std::string_view PERSISTENCE_DIR_OPTION_NAME = "persistence_dir";
    constexpr std::string_view PERSISTENCE_OBJECT_SIZE_LIMIT_OPTION_NA...
```

[↑ Back to docs](default_values_cppm_docs.md)

### `PG_MSG_BUFFER_SIZE`

```
    constexpr i64 EMBEDDING_LIMIT = 16384;
    constexpr auto PG_MSG_BUFFER_SIZE = 4096u;

```

[↑ Back to docs](default_values_cppm_docs.md)

### `POSTGRES_PORT_OPTION_NAME`

```

    constexpr std::string_view POSTGRES_PORT_OPTION_NAME = "postgres_port";
    constexpr std::string_view HTTP_PORT_OPTION_NAME = "http_port";
```

[↑ Back to docs](default_values_cppm_docs.md)

### `PROFILE_RECORD_CAPACITY_VAR_NAME`

```
    constexpr std::string_view ACTIVE_WAL_FILENAME_VAR_NAME = "active_wal_filename";         // global
    constexpr std::string_view PROFILE_RECORD_C...
```

[↑ Back to docs](default_values_cppm_docs.md)

### `parameter`

```

    // default emvb parameter
    constexpr u32 EMVB_CENTROID_NPROBE = 3;
```

[↑ Back to docs](default_values_cppm_docs.md)

### `peer_connect_timeout`

```
    constexpr std::string_view PEER_RETRY_COUNT_OPTION_NAME = "peer_retry_count";
    constexpr std::string_view PEER_CONNECT_TIMEOUT_OPTION_NAME = "p...
```

[↑ Back to docs](default_values_cppm_docs.md)

### `peer_ip`

```
    constexpr std::string_view SERVER_ADDRESS_OPTION_NAME = "server_address";
    constexpr std::string_view PEER_SERVER_IP_OPTION_NAME = "peer_ip";
 ...
```

[↑ Back to docs](default_values_cppm_docs.md)

### `peer_port`

```
    constexpr std::string_view PEER_SERVER_IP_OPTION_NAME = "peer_ip";
    constexpr std::string_view PEER_SERVER_PORT_OPTION_NAME = "peer_port";

```

[↑ Back to docs](default_values_cppm_docs.md)

### `peer_recv_timeout`

```
    constexpr std::string_view PEER_CONNECT_TIMEOUT_OPTION_NAME = "peer_connect_timeout";
    constexpr std::string_view PEER_RECV_TIMEOUT_OPTION_NAME...
```

[↑ Back to docs](default_values_cppm_docs.md)

### `peer_retry_count`

```
    constexpr std::string_view PEER_RETRY_DELAY_OPTION_NAME = "peer_retry_delay";
    constexpr std::string_view PEER_RETRY_COUNT_OPTION_NAME = "peer_...
```

[↑ Back to docs](default_values_cppm_docs.md)

### `peer_retry_delay`

```

    constexpr std::string_view PEER_RETRY_DELAY_OPTION_NAME = "peer_retry_delay";
    constexpr std::string_view PEER_RETRY_COUNT_OPTION_NAME = "peer...
```

[↑ Back to docs](default_values_cppm_docs.md)

### `peer_send_timeout`

```
    constexpr std::string_view PEER_RECV_TIMEOUT_OPTION_NAME = "peer_recv_timeout";
    constexpr std::string_view PEER_SEND_TIMEOUT_OPTION_NAME = "pe...
```

[↑ Back to docs](default_values_cppm_docs.md)

### `peer_server_connection_pool_size`

```
    constexpr std::string_view CONNECTION_POOL_SIZE_OPTION_NAME = "connection_pool_size";
    constexpr std::string_view PEER_SERVER_CONNECTION_POOL_S...
```

[↑ Back to docs](default_values_cppm_docs.md)

### `permissions`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](default_values_cppm_docs.md)

### `persistence`

```

    // default persistence parameter
    constexpr std::string_view DEFAULT_PERSISTENCE_DIR = "/var/infinity/persistence";
```

[↑ Back to docs](default_values_cppm_docs.md)

### `persistence_dir`

```

    constexpr std::string_view PERSISTENCE_DIR_OPTION_NAME = "persistence_dir";
    constexpr std::string_view PERSISTENCE_OBJECT_SIZE_LIMIT_OPTION_N...
```

[↑ Back to docs](default_values_cppm_docs.md)

### `persistence_object_size_limit`

```
    constexpr std::string_view PERSISTENCE_DIR_OPTION_NAME = "persistence_dir";
    constexpr std::string_view PERSISTENCE_OBJECT_SIZE_LIMIT_OPTION_NA...
```

[↑ Back to docs](default_values_cppm_docs.md)

### `postgres_port`

```

    constexpr std::string_view POSTGRES_PORT_OPTION_NAME = "postgres_port";
    constexpr std::string_view HTTP_PORT_OPTION_NAME = "http_port";
```

[↑ Back to docs](default_values_cppm_docs.md)

### `profile`

```
    constexpr std::string_view ACTIVE_WAL_FILENAME_VAR_NAME = "active_wal_filename";         // global
    constexpr std::string_view PROFILE_RECORD_C...
```

[↑ Back to docs](default_values_cppm_docs.md)

### `profile_record_capacity`

```
    constexpr std::string_view ACTIVE_WAL_FILENAME_VAR_NAME = "active_wal_filename";         // global
    constexpr std::string_view PROFILE_RECORD_C...
```

[↑ Back to docs](default_values_cppm_docs.md)


## Q

### `QUERY_COUNT_VAR_NAME`

```
    // Variable name
    constexpr std::string_view QUERY_COUNT_VAR_NAME = "query_count";                         // global and session
    constexpr ...
```

[↑ Back to docs](default_values_cppm_docs.md)

### `query`

```

    // default query option parameter
    constexpr u32 DEFAULT_MATCH_TEXT_OPTION_TOP_N = 10;
```

[↑ Back to docs](default_values_cppm_docs.md)

### `query_count`

```
    // Variable name
    constexpr std::string_view QUERY_COUNT_VAR_NAME = "query_count";                         // global and session
    constexpr ...
```

[↑ Back to docs](default_values_cppm_docs.md)

### `queue`

```

    // queue related constants, TODO: double check the necessary
    constexpr size_t BG_GROUND_TASK_QUEUE_SIZE = 65536;
```

[↑ Back to docs](default_values_cppm_docs.md)


## R

### `RECORD_RUNNING_QUERY_OPTION_NAME`

```

    constexpr std::string_view RECORD_RUNNING_QUERY_OPTION_NAME = "record_running_query";
    constexpr std::string_view REPLAY_WAL_OPTION_NAME = "re...
```

[↑ Back to docs](default_values_cppm_docs.md)

### `REPLAY_WAL_OPTION_NAME`

```
    constexpr std::string_view RECORD_RUNNING_QUERY_OPTION_NAME = "record_running_query";
    constexpr std::string_view REPLAY_WAL_OPTION_NAME = "rep...
```

[↑ Back to docs](default_values_cppm_docs.md)

### `RESOURCE_DIR_OPTION_NAME`

```
    constexpr std::string_view WAL_FLUSH_OPTION_NAME = "wal_flush";
    constexpr std::string_view RESOURCE_DIR_OPTION_NAME = "resource_dir";

```

[↑ Back to docs](default_values_cppm_docs.md)

### `RESULT_CACHE_OPTION_NAME`

```
    constexpr std::string_view MEMINDEX_MEMORY_QUOTA_OPTION_NAME = "memindex_memory_quota";
    constexpr std::string_view RESULT_CACHE_OPTION_NAME = ...
```

[↑ Back to docs](default_values_cppm_docs.md)

### `RUNNING_BG_TASK_VAR_NAME`

```
    constexpr std::string_view BG_TASK_COUNT_VAR_NAME = "bg_task_count";                     // global
    constexpr std::string_view RUNNING_BG_TASK_...
```

[↑ Back to docs](default_values_cppm_docs.md)

### `RUNNING_COMPACT_TASK_VAR_NAME`

```
    constexpr std::string_view RUNNING_BG_TASK_VAR_NAME = "running_bg_task";                 // global
    constexpr std::string_view RUNNING_COMPACT_...
```

[↑ Back to docs](default_values_cppm_docs.md)

### `rate`

```
    constexpr size_t DISKANN_MAX_PQ_CHUNKS = 100;
    constexpr size_t DISKANN_TRAINING_SET_SIZE = 100000;       // sample rate = data_size/TRAINING_S...
```

[↑ Back to docs](default_values_cppm_docs.md)

### `reads`

```
    constexpr size_t DISKANN_SECTOR_LEN = 4096u;       // SSD index sector size
    constexpr size_t DISKANN_MAX_N_SECTOR_READS = 128; // SSD index ma...
```

[↑ Back to docs](default_values_cppm_docs.md)

### `record_running_query`

```

    constexpr std::string_view RECORD_RUNNING_QUERY_OPTION_NAME = "record_running_query";
    constexpr std::string_view REPLAY_WAL_OPTION_NAME = "re...
```

[↑ Back to docs](default_values_cppm_docs.md)

### `related`

```
export {
    // infinity related constants
    constexpr u64 MAX_IDENTIFIER_NAME_LENGTH = 65536;
```

[↑ Back to docs](default_values_cppm_docs.md)

### `replay_wal`

```
    constexpr std::string_view RECORD_RUNNING_QUERY_OPTION_NAME = "record_running_query";
    constexpr std::string_view REPLAY_WAL_OPTION_NAME = "rep...
```

[↑ Back to docs](default_values_cppm_docs.md)

### `required`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](default_values_cppm_docs.md)

### `reserve`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](default_values_cppm_docs.md)

### `reserved`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](default_values_cppm_docs.md)

### `resource_dir`

```
    constexpr std::string_view WAL_FLUSH_OPTION_NAME = "wal_flush";
    constexpr std::string_view RESOURCE_DIR_OPTION_NAME = "resource_dir";

```

[↑ Back to docs](default_values_cppm_docs.md)

### `result_cache`

```
    constexpr std::string_view MEMINDEX_MEMORY_QUOTA_OPTION_NAME = "memindex_memory_quota";
    constexpr std::string_view RESULT_CACHE_OPTION_NAME = ...
```

[↑ Back to docs](default_values_cppm_docs.md)

### `rights`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](default_values_cppm_docs.md)

### `row`

```
    constexpr ColumnID COLUMN_IDENTIFIER_DISTANCE = static_cast<ColumnID>(std::numeric_limits<u64>::max() - 5);
    constexpr std::string_view COLUMN_...
```

[↑ Back to docs](default_values_cppm_docs.md)

### `rows`

```
    // segment related constants
    constexpr size_t DEFAULT_SEGMENT_CAPACITY = 1024 * 8192; // 1024 * 8192 = 8M rows
    constexpr size_t DEFAULT_BL...
```

[↑ Back to docs](default_values_cppm_docs.md)

### `running_bg_task`

```
    constexpr std::string_view BG_TASK_COUNT_VAR_NAME = "bg_task_count";                     // global
    constexpr std::string_view RUNNING_BG_TASK_...
```

[↑ Back to docs](default_values_cppm_docs.md)

### `running_compact_task`

```
    constexpr std::string_view RUNNING_BG_TASK_VAR_NAME = "running_bg_task";                 // global
    constexpr std::string_view RUNNING_COMPACT_...
```

[↑ Back to docs](default_values_cppm_docs.md)


## S

### `S3_DEFAULT_BUCKET`

```
    constexpr std::string_view S3_META_SST_PREFIX = "meta/sst";
    constexpr std::string_view S3_DEFAULT_BUCKET = "infinity";

```

[↑ Back to docs](default_values_cppm_docs.md)

### `S3_META_PREFIX`

```
    // S3 meta
    constexpr std::string_view S3_META_PREFIX = "meta";
    constexpr std::string_view S3_META_SST_PREFIX = "meta/sst";
```

[↑ Back to docs](default_values_cppm_docs.md)

### `S3_META_SST_PREFIX`

```
    constexpr std::string_view S3_META_PREFIX = "meta";
    constexpr std::string_view S3_META_SST_PREFIX = "meta/sst";
    constexpr std::string_view...
```

[↑ Back to docs](default_values_cppm_docs.md)

### `SCHEDULE_POLICY_VAR_NAME`

```
    constexpr std::string_view BUFFER_USAGE_VAR_NAME = "buffer_usage";                       // global
    constexpr std::string_view SCHEDULE_POLICY_...
```

[↑ Back to docs](default_values_cppm_docs.md)

### `SEGMENT_MASK_IN_DOCID`

```
    constexpr size_t SEGMENT_OFFSET_IN_DOCID = 23;  // it should be adjusted together with DEFAULT_SEGMENT_CAPACITY
    constexpr u64 SEGMENT_MASK_IN_...
```

[↑ Back to docs](default_values_cppm_docs.md)

### `SEGMENT_OFFSET_IN_DOCID`

```
    constexpr size_t DEFAULT_BLOCK_PER_SEGMENT = DEFAULT_SEGMENT_CAPACITY / DEFAULT_BLOCK_CAPACITY;
    constexpr size_t SEGMENT_OFFSET_IN_DOCID = 23;...
```

[↑ Back to docs](default_values_cppm_docs.md)

### `SERVER_ADDRESS_OPTION_NAME`

```
    constexpr std::string_view CPU_LIMIT_OPTION_NAME = "cpu_limit";
    constexpr std::string_view SERVER_ADDRESS_OPTION_NAME = "server_address";
    ...
```

[↑ Back to docs](default_values_cppm_docs.md)

### `SERVER_MODE_OPTION_NAME`

```
    constexpr std::string_view VERSION_OPTION_NAME = "version";
    constexpr std::string_view SERVER_MODE_OPTION_NAME = "server_mode";
    constexpr ...
```

[↑ Back to docs](default_values_cppm_docs.md)

### `SESSION_COUNT_VAR_NAME`

```
    constexpr std::string_view QUERY_COUNT_VAR_NAME = "query_count";                         // global and session
    constexpr std::string_view SESS...
```

[↑ Back to docs](default_values_cppm_docs.md)

### `SNAPSHOT_DIR_OPTION_NAME`

```
    constexpr std::string_view CATALOG_DIR_OPTION_NAME = "catalog_dir";
    constexpr std::string_view SNAPSHOT_DIR_OPTION_NAME = "snapshot_dir";
    ...
```

[↑ Back to docs](default_values_cppm_docs.md)

### `SPARSE_INDEX_BUILDING_WORKER_OPTION_NAME`

```
    constexpr std::string_view DENSE_INDEX_BUILDING_WORKER_OPTION_NAME = "dense_index_building_worker";
    constexpr std::string_view SPARSE_INDEX_BU...
```

[↑ Back to docs](default_values_cppm_docs.md)

### `SSD`

```
    constexpr f32 DISKANN_GRAPH_SLACK_FACTOR = 1.3f;   // In-mem index reserve factor
    constexpr size_t DISKANN_MAX_GRAPH_DEGREE = 512;   // SSD in...
```

[↑ Back to docs](default_values_cppm_docs.md)

### `STORAGE_TYPE_OPTION_NAME`

```

    constexpr std::string_view STORAGE_TYPE_OPTION_NAME = "storage_type";
    constexpr std::string_view OBJECT_STORAGE_OPTION_NAME = "object_storage...
```

[↑ Back to docs](default_values_cppm_docs.md)

### `SYSTEM_CONFIG_TABLE_NAME`

```
    constexpr std::string_view DEFAULT_DB_NAME = "default_db";
    constexpr std::string_view SYSTEM_CONFIG_TABLE_NAME = "config";
    constexpr size_...
```

[↑ Back to docs](default_values_cppm_docs.md)

### `SYSTEM_DB_NAME`

```

    constexpr std::string_view SYSTEM_DB_NAME = "system";
    constexpr std::string_view DEFAULT_DB_NAME = "default_db";
```

[↑ Back to docs](default_values_cppm_docs.md)

### `SYSTEM_MEMORY_USAGE_VAR_NAME`

```
    constexpr std::string_view RUNNING_COMPACT_TASK_VAR_NAME = "running_compact_task";       // global
    constexpr std::string_view SYSTEM_MEMORY_US...
```

[↑ Back to docs](default_values_cppm_docs.md)

### `See`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](default_values_cppm_docs.md)

### `Segment`

```
    constexpr size_t DEFAULT_MEMINDEX_CAPACITY = 8 * DEFAULT_BLOCK_CAPACITY; // 8 * 8192 = 65536 rows
    constexpr size_t MAX_MEMINDEX_CAPACITY = DEF...
```

[↑ Back to docs](default_values_cppm_docs.md)

### `sample`

```
    constexpr size_t DISKANN_MAX_PQ_CHUNKS = 100;
    constexpr size_t DISKANN_TRAINING_SET_SIZE = 100000;       // sample rate = data_size/TRAINING_S...
```

[↑ Back to docs](default_values_cppm_docs.md)

### `schedule_policy`

```
    constexpr std::string_view BUFFER_USAGE_VAR_NAME = "buffer_usage";                       // global
    constexpr std::string_view SCHEDULE_POLICY_...
```

[↑ Back to docs](default_values_cppm_docs.md)

### `second`

```
    constexpr size_t DEFAULT_CLEANUP_INTERVAL_SEC = 10;
    constexpr std::string_view DEFAULT_CLEANUP_INTERVAL_SEC_STR = "10s"; // 10 seconds
    con...
```

[↑ Back to docs](default_values_cppm_docs.md)

### `seconds`

```
    constexpr size_t DEFAULT_CLEANUP_INTERVAL_SEC = 10;
    constexpr std::string_view DEFAULT_CLEANUP_INTERVAL_SEC_STR = "10s"; // 10 seconds
    con...
```

[↑ Back to docs](default_values_cppm_docs.md)

### `secret_key`

```
    constexpr std::string_view OBJECT_STORAGE_ACCESS_KEY_OPTION_NAME = "access_key";
    constexpr std::string_view OBJECT_STORAGE_SECRET_KEY_OPTION_N...
```

[↑ Back to docs](default_values_cppm_docs.md)

### `sector`

```
    constexpr size_t DISKANN_MAX_GRAPH_DEGREE = 512;   // SSD index max degree
    constexpr size_t DISKANN_SECTOR_LEN = 4096u;       // SSD index sec...
```

[↑ Back to docs](default_values_cppm_docs.md)

### `segment`

```

    // segment related constants
    constexpr size_t DEFAULT_SEGMENT_CAPACITY = 1024 * 8192; // 1024 * 8192 = 8M rows
```

[↑ Back to docs](default_values_cppm_docs.md)

### `server_address`

```
    constexpr std::string_view CPU_LIMIT_OPTION_NAME = "cpu_limit";
    constexpr std::string_view SERVER_ADDRESS_OPTION_NAME = "server_address";
    ...
```

[↑ Back to docs](default_values_cppm_docs.md)

### `server_mode`

```
    constexpr std::string_view VERSION_OPTION_NAME = "version";
    constexpr std::string_view SERVER_MODE_OPTION_NAME = "server_mode";
    constexpr ...
```

[↑ Back to docs](default_values_cppm_docs.md)

### `session`

```
    // Variable name
    constexpr std::string_view QUERY_COUNT_VAR_NAME = "query_count";                         // global and session
    constexpr ...
```

[↑ Back to docs](default_values_cppm_docs.md)

### `session_count`

```
    constexpr std::string_view QUERY_COUNT_VAR_NAME = "query_count";                         // global and session
    constexpr std::string_view SESS...
```

[↑ Back to docs](default_values_cppm_docs.md)

### `set`

```
    constexpr size_t DEFAULT_PEER_CONNECT_TIMEOUT = 2000; // 2 seconds
    constexpr size_t DEFAULT_PEER_RECV_TIMEOUT = 0;       // not set
    conste...
```

[↑ Back to docs](default_values_cppm_docs.md)

### `should`

```
    constexpr i64 DEFAULT_BLOCK_CAPACITY = 8192;
    constexpr u64 BLOCK_OFFSET_SHIFT = 13;    // it should be adjusted together with DEFAULT_BLOCK_CA...
```

[↑ Back to docs](default_values_cppm_docs.md)

### `size`

```
    // segment related constants
    constexpr size_t DEFAULT_SEGMENT_CAPACITY = 1024 * 8192; // 1024 * 8192 = 8M rows
    constexpr size_t DEFAULT_BL...
```

[↑ Back to docs](default_values_cppm_docs.md)

### `size_t`

```
    // segment related constants
    constexpr size_t DEFAULT_SEGMENT_CAPACITY = 1024 * 8192; // 1024 * 8192 = 8M rows
    constexpr size_t DEFAULT_BL...
```

[↑ Back to docs](default_values_cppm_docs.md)

### `sizeof`

```
    constexpr size_t DEFAULT_CHUNK_SIZE = 10 * 1024 * 1024;
    constexpr size_t DEFAULT_ALIGN_SIZE = sizeof(char *);

```

[↑ Back to docs](default_values_cppm_docs.md)

### `snapshot`

```

    constexpr std::string_view DEFAULT_SNAPSHOT_DIR = "/var/infinity/snapshot";

```

[↑ Back to docs](default_values_cppm_docs.md)

### `snapshot_dir`

```
    constexpr std::string_view CATALOG_DIR_OPTION_NAME = "catalog_dir";
    constexpr std::string_view SNAPSHOT_DIR_OPTION_NAME = "snapshot_dir";
    ...
```

[↑ Back to docs](default_values_cppm_docs.md)

### `software`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](default_values_cppm_docs.md)

### `sparse_index_building_worker`

```
    constexpr std::string_view DENSE_INDEX_BUILDING_WORKER_OPTION_NAME = "dense_index_building_worker";
    constexpr std::string_view SPARSE_INDEX_BU...
```

[↑ Back to docs](default_values_cppm_docs.md)

### `specific`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](default_values_cppm_docs.md)

### `sst`

```
    constexpr std::string_view S3_META_PREFIX = "meta";
    constexpr std::string_view S3_META_SST_PREFIX = "meta/sst";
    constexpr std::string_view...
```

[↑ Back to docs](default_values_cppm_docs.md)

### `static_cast`

```
    // hidden columns' id
    constexpr ColumnID COLUMN_IDENTIFIER_ROW_ID = static_cast<ColumnID>(std::numeric_limits<u64>::max() - 1);
    constexpr ...
```

[↑ Back to docs](default_values_cppm_docs.md)

### `std`

```

import std.compat;

```

[↑ Back to docs](default_values_cppm_docs.md)

### `storage_type`

```

    constexpr std::string_view STORAGE_TYPE_OPTION_NAME = "storage_type";
    constexpr std::string_view OBJECT_STORAGE_OPTION_NAME = "object_storage...
```

[↑ Back to docs](default_values_cppm_docs.md)

### `string_view`

```
    constexpr ColumnID COLUMN_IDENTIFIER_DISTANCE = static_cast<ColumnID>(std::numeric_limits<u64>::max() - 5);
    constexpr std::string_view COLUMN_...
```

[↑ Back to docs](default_values_cppm_docs.md)

### `system`

```

    constexpr std::string_view SYSTEM_DB_NAME = "system";
    constexpr std::string_view DEFAULT_DB_NAME = "default_db";
```

[↑ Back to docs](default_values_cppm_docs.md)

### `system_memory_usage`

```
    constexpr std::string_view RUNNING_COMPACT_TASK_VAR_NAME = "running_compact_task";       // global
    constexpr std::string_view SYSTEM_MEMORY_US...
```

[↑ Back to docs](default_values_cppm_docs.md)


## T

### `TEMP_DIR_OPTION_NAME`

```
    constexpr std::string_view LRU_NUM_OPTION_NAME = "lru_num";
    constexpr std::string_view TEMP_DIR_OPTION_NAME = "temp_dir";
    constexpr std::s...
```

[↑ Back to docs](default_values_cppm_docs.md)

### `TIME_ZONE_BIAS_OPTION_NAME`

```
    constexpr std::string_view TIME_ZONE_OPTION_NAME = "time_zone";
    constexpr std::string_view TIME_ZONE_BIAS_OPTION_NAME = "time_zone_bias";
    ...
```

[↑ Back to docs](default_values_cppm_docs.md)

### `TIME_ZONE_OPTION_NAME`

```
    constexpr std::string_view SERVER_MODE_OPTION_NAME = "server_mode";
    constexpr std::string_view TIME_ZONE_OPTION_NAME = "time_zone";
    conste...
```

[↑ Back to docs](default_values_cppm_docs.md)

### `TODO`

```

    // queue related constants, TODO: double check the necessary
    constexpr size_t BG_GROUND_TASK_QUEUE_SIZE = 65536;
```

[↑ Back to docs](default_values_cppm_docs.md)

### `TOTAL_COMMIT_COUNT_VAR_NAME`

```
    constexpr std::string_view CURRENT_TS_VAR_NAME = "current_timestamp";                    // global
    constexpr std::string_view TOTAL_COMMIT_COU...
```

[↑ Back to docs](default_values_cppm_docs.md)

### `TOTAL_ROLLBACK_COUNT_VAR_NAME`

```
    constexpr std::string_view TOTAL_COMMIT_COUNT_VAR_NAME = "total_commit_count";           // global and session
    constexpr std::string_view TOTA...
```

[↑ Back to docs](default_values_cppm_docs.md)

### `TRAINING_SET_SIZE`

```
    constexpr size_t DISKANN_MAX_PQ_CHUNKS = 100;
    constexpr size_t DISKANN_TRAINING_SET_SIZE = 100000;       // sample rate = data_size/TRAINING_S...
```

[↑ Back to docs](default_values_cppm_docs.md)

### `TxnTimeStamp`

```
    constexpr u64 MAX_TIMESTAMP = std::numeric_limits<u64>::max();
    constexpr TxnTimeStamp UNCOMMIT_TS = std::numeric_limits<u64>::max();

```

[↑ Back to docs](default_values_cppm_docs.md)

### `temp_dir`

```
    constexpr std::string_view LRU_NUM_OPTION_NAME = "lru_num";
    constexpr std::string_view TEMP_DIR_OPTION_NAME = "temp_dir";
    constexpr std::s...
```

[↑ Back to docs](default_values_cppm_docs.md)

### `the`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](default_values_cppm_docs.md)

### `this`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](default_values_cppm_docs.md)

### `time_zone`

```
    constexpr std::string_view SERVER_MODE_OPTION_NAME = "server_mode";
    constexpr std::string_view TIME_ZONE_OPTION_NAME = "time_zone";
    conste...
```

[↑ Back to docs](default_values_cppm_docs.md)

### `time_zone_bias`

```
    constexpr std::string_view TIME_ZONE_OPTION_NAME = "time_zone";
    constexpr std::string_view TIME_ZONE_BIAS_OPTION_NAME = "time_zone_bias";
    ...
```

[↑ Back to docs](default_values_cppm_docs.md)

### `together`

```
    constexpr i64 DEFAULT_BLOCK_CAPACITY = 8192;
    constexpr u64 BLOCK_OFFSET_SHIFT = 13;    // it should be adjusted together with DEFAULT_BLOCK_CA...
```

[↑ Back to docs](default_values_cppm_docs.md)

### `total_commit_count`

```
    constexpr std::string_view CURRENT_TS_VAR_NAME = "current_timestamp";                    // global
    constexpr std::string_view TOTAL_COMMIT_COU...
```

[↑ Back to docs](default_values_cppm_docs.md)

### `total_rollback_count`

```
    constexpr std::string_view TOTAL_COMMIT_COUNT_VAR_NAME = "total_commit_count";           // global and session
    constexpr std::string_view TOTA...
```

[↑ Back to docs](default_values_cppm_docs.md)

### `transaction`

```

    // transaction related constants
    constexpr u64 MAX_TXN_ID = std::numeric_limits<u64>::max();
```

[↑ Back to docs](default_values_cppm_docs.md)

### `type`

```

import :infinity_type;

```

[↑ Back to docs](default_values_cppm_docs.md)


## U

### `UNCOMMIT_TS`

```
    constexpr u64 MAX_TIMESTAMP = std::numeric_limits<u64>::max();
    constexpr TxnTimeStamp UNCOMMIT_TS = std::numeric_limits<u64>::max();

```

[↑ Back to docs](default_values_cppm_docs.md)

### `UNUSED_BUFFER_OBJECT_COUNT_VAR_NAME`

```
    constexpr std::string_view BUFFER_OBJECT_COUNT_VAR_NAME = "buffer_object_count";         // global
    constexpr std::string_view UNUSED_BUFFER_OB...
```

[↑ Back to docs](default_values_cppm_docs.md)

### `Unless`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](default_values_cppm_docs.md)

### `Use`

```

    // Use for meta key encoding
    constexpr std::string_view NEXT_DATABASE_ID = "next_database_id";
```

[↑ Back to docs](default_values_cppm_docs.md)

### `u16`

```
    constexpr i64 MIN_BLOCK_CAPACITY = 8192;
    constexpr i16 INVALID_BLOCK_ID = std::numeric_limits<u16>::max();
    constexpr i64 MAX_BLOCK_COUNT_I...
```

[↑ Back to docs](default_values_cppm_docs.md)

### `u32`

```
    constexpr u64 SEGMENT_MASK_IN_DOCID = 0x7FFFFF; // it should be adjusted together with DEFAULT_SEGMENT_CAPACITY
    constexpr u32 INVALID_SEGMENT_...
```

[↑ Back to docs](default_values_cppm_docs.md)

### `u64`

```
    // infinity related constants
    constexpr u64 MAX_IDENTIFIER_NAME_LENGTH = 65536;

```

[↑ Back to docs](default_values_cppm_docs.md)

### `under`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](default_values_cppm_docs.md)

### `unused_buffer_object`

```
    constexpr std::string_view BUFFER_OBJECT_COUNT_VAR_NAME = "buffer_object_count";         // global
    constexpr std::string_view UNUSED_BUFFER_OB...
```

[↑ Back to docs](default_values_cppm_docs.md)

### `url`

```
    constexpr std::string_view OBJECT_STORAGE_OPTION_NAME = "object_storage";
    constexpr std::string_view OBJECT_STORAGE_URL_OPTION_NAME = "url";
 ...
```

[↑ Back to docs](default_values_cppm_docs.md)

### `use`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](default_values_cppm_docs.md)


## V

### `VERSION_OPTION_NAME`

```
    // config name
    constexpr std::string_view VERSION_OPTION_NAME = "version";
    constexpr std::string_view SERVER_MODE_OPTION_NAME = "server_mo...
```

[↑ Back to docs](default_values_cppm_docs.md)

### `Variable`

```

    // Variable name
    constexpr std::string_view QUERY_COUNT_VAR_NAME = "query_count";                         // global and session
```

[↑ Back to docs](default_values_cppm_docs.md)

### `Version`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](default_values_cppm_docs.md)

### `var`

```

    constexpr std::string_view DEFAULT_SNAPSHOT_DIR = "/var/infinity/snapshot";

```

[↑ Back to docs](default_values_cppm_docs.md)

### `vector`

```

    // column vector related constants
    constexpr i64 MAX_BLOCK_CAPACITY = 65536L;
```

[↑ Back to docs](default_values_cppm_docs.md)


## W

### `WAL_COMPACT_THRESHOLD_OPTION_NAME`

```
    constexpr std::string_view WAL_DIR_OPTION_NAME = "wal_dir";
    constexpr std::string_view WAL_COMPACT_THRESHOLD_OPTION_NAME = "wal_compact_thresh...
```

[↑ Back to docs](default_values_cppm_docs.md)

### `WAL_DIR_OPTION_NAME`

```

    constexpr std::string_view WAL_DIR_OPTION_NAME = "wal_dir";
    constexpr std::string_view WAL_COMPACT_THRESHOLD_OPTION_NAME = "wal_compact_thres...
```

[↑ Back to docs](default_values_cppm_docs.md)

### `WAL_FILE_PREFIX`

```
    constexpr std::string_view WAL_FILE_TEMP_FILE = "wal.log";
    constexpr std::string_view WAL_FILE_PREFIX = "wal.log";
    constexpr std::string_v...
```

[↑ Back to docs](default_values_cppm_docs.md)

### `WAL_FILE_TEMP_FILE`

```

    constexpr std::string_view WAL_FILE_TEMP_FILE = "wal.log";
    constexpr std::string_view WAL_FILE_PREFIX = "wal.log";
```

[↑ Back to docs](default_values_cppm_docs.md)

### `WAL_FLUSH_OPTION_NAME`

```

    constexpr std::string_view WAL_FLUSH_OPTION_NAME = "wal_flush";
    constexpr std::string_view RESOURCE_DIR_OPTION_NAME = "resource_dir";
```

[↑ Back to docs](default_values_cppm_docs.md)

### `WARRANTIES`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](default_values_cppm_docs.md)

### `WITHOUT`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](default_values_cppm_docs.md)


## Y

### `You`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](default_values_cppm_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
