# Keywords Index: status.cppm

**Source:** `src/common/status.cppm`
**Total Keywords:** 401

---


## A

### `ANY`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](status_cppm_docs.md)

### `AdminOnlySupportInMaintenanceMode`

```
    kClientVersionMismatch = 2004,
    kAdminOnlySupportInMaintenanceMode = 2005,
    kNotSupportInMaintenanceMode = 2006,
```

[↑ Back to docs](status_cppm_docs.md)

### `AggNotAllowInWhere`

```
    kColumnNotExist = 3024,
    kAggNotAllowInWhereClause = 3025,
    kColumnInSelectNotInGroupBy = 3026,
```

[↑ Back to docs](status_cppm_docs.md)

### `AggregateFunctionWithEmptyArgs`

```
    kSegmentNotExist = 3070,
    kAggregateFunctionWithEmptyArgs = 3071,
    kBlockNotExist = 3072,
```

[↑ Back to docs](status_cppm_docs.md)

### `All`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](status_cppm_docs.md)

### `AlreadyLocked`

```
    kFailToStartTxn = 3093,
    kAlreadyLocked = 3094,
    kNotLocked = 3095,
```

[↑ Back to docs](status_cppm_docs.md)

### `AnalyzerNotFound`

```
    kInvalidCommand = 3076,
    kAnalyzerNotFound = 3077,
    kNotSupportedAnalyzer = 3078,
```

[↑ Back to docs](status_cppm_docs.md)

### `Apache`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](status_cppm_docs.md)

### `AppendMessage`

```

    void AppendMessage(const std::string &msg);

```

[↑ Back to docs](status_cppm_docs.md)

### `Auth`

```

    // 2. Auth error
    kWrongPasswd = 2001,
```

[↑ Back to docs](status_cppm_docs.md)

### `access`

```

    // 3. syntax error or access rule violation
    kInvalidUsername = 3001,
```

[↑ Back to docs](status_cppm_docs.md)

### `actual`

```
    static Status MinioBucketNotExists(const std::string &bucket_name);
    static Status InvalidStorageType(const std::string &expected, const std::s...
```

[↑ Back to docs](status_cppm_docs.md)

### `actual_node_name`

```
    static Status NodeInfoUpdated(const std::string &message);
    static Status NodeNameMismatch(const std::string &actual_node_name, const std::stri...
```

[↑ Back to docs](status_cppm_docs.md)

### `actual_type`

```
    static Status NoWALEntryFound(const std::string &file_name, i64 index);
    static Status WrongCheckpointType(const std::string &expect_type, cons...
```

[↑ Back to docs](status_cppm_docs.md)

### `added`

```

// If new error codes are added, it also needs to be added to python/infinity/errors.py.
namespace infinity {
```

[↑ Back to docs](status_cppm_docs.md)

### `agreed`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](status_cppm_docs.md)

### `also`

```

// If new error codes are added, it also needs to be added to python/infinity/errors.py.
namespace infinity {
```

[↑ Back to docs](status_cppm_docs.md)

### `and`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](status_cppm_docs.md)

### `apache`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](status_cppm_docs.md)

### `applicable`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](status_cppm_docs.md)

### `are`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](status_cppm_docs.md)

### `ast_node`

```
    static Status ConfigurationLimitExceed(const std::string &config_name, const std::string &config_value, const std::string &valid_value_range);
   ...
```

[↑ Back to docs](status_cppm_docs.md)


## B

### `BASIS`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](status_cppm_docs.md)

### `BlockID`

```
    static Status SegmentNotExist(SegmentID segment_id);
    static Status BlockNotExist(BlockID block_id);
    static Status AggregateFunctionWithEmp...
```

[↑ Back to docs](status_cppm_docs.md)

### `BlockNotExist`

```
    kAggregateFunctionWithEmptyArgs = 3071,
    kBlockNotExist = 3072,
    kInvalidTopKType = 3073,
```

[↑ Back to docs](status_cppm_docs.md)

### `BufferManagerError`

```
    kCatalogError = 9001,
    kBufferManagerError = 9002,
    kRocksDBError = 9003,
```

[↑ Back to docs](status_cppm_docs.md)

### `block_id`

```
    static Status SegmentNotExist(SegmentID segment_id);
    static Status BlockNotExist(BlockID block_id);
    static Status AggregateFunctionWithEmp...
```

[↑ Back to docs](status_cppm_docs.md)

### `bool`

```

    [[nodiscard]] bool ok() const { return code_ == ErrorCode::kOk && msg_.get() == nullptr; }

```

[↑ Back to docs](status_cppm_docs.md)

### `bucket_name`

```
    static Status MinioInvalidAccessKey(const std::string &detailed);
    static Status MinioBucketNotExists(const std::string &bucket_name);
    stat...
```

[↑ Back to docs](status_cppm_docs.md)

### `byte_size`

```
    static Status InvalidTimezone(const std::string &timezone);
    static Status InvalidByteSize(const std::string &byte_size);
    static Status Inv...
```

[↑ Back to docs](status_cppm_docs.md)


## C

### `CONDITIONS`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](status_cppm_docs.md)

### `CantConnectLeader`

```
    kDuplicateNode = 7020,
    kCantConnectLeader = 7021,
    kMinioInvalidAccessKey = 7022,
```

[↑ Back to docs](status_cppm_docs.md)

### `CantConnectServer`

```
    kFailToRunPython = 7017,
    kCantConnectServer = 7018,
    kNotExistNode = 7019,
```

[↑ Back to docs](status_cppm_docs.md)

### `CantSwitchRole`

```
    kNotRegistered = 7025,
    kCantSwitchRole = 7026,
    kTooManyFollower = 7027,
```

[↑ Back to docs](status_cppm_docs.md)

### `CatalogError`

```
    // 9. internal error
    kCatalogError = 9001,
    kBufferManagerError = 9002,
```

[↑ Back to docs](status_cppm_docs.md)

### `Checkpointing`

```
    kTooManyLearner = 7028,
    kCheckpointing = 7029,

```

[↑ Back to docs](status_cppm_docs.md)

### `ChunkID`

```
    static Status InvalidAnalyzerFile(const std::string &detailed_info);
    static Status ChunkNotExist(ChunkID chunk_id);
    static Status NameMism...
```

[↑ Back to docs](status_cppm_docs.md)

### `ChunkNotExist`

```
    kInvalidExplainType = 3081,
    kChunkNotExist = 3082,
    kNameMismatched = 3083,
```

[↑ Back to docs](status_cppm_docs.md)

### `ClientClose`

```
    kQueryNotSupported = 6002,
    kClientClose = 6003,

```

[↑ Back to docs](status_cppm_docs.md)

### `ClientVersionMismatch`

```
    kUnsupportedVersionIndex = 2003,
    kClientVersionMismatch = 2004,
    kAdminOnlySupportInMaintenanceMode = 2005,
```

[↑ Back to docs](status_cppm_docs.md)

### `ColumnCountMismatch`

```
    kDataNotExist = 3038,
    kColumnCountMismatch = 3039,
    kEmptyDbName = 3040,
```

[↑ Back to docs](status_cppm_docs.md)

### `ColumnID`

```
    static Status ColumnNotExist(const std::string &column_name);
    static Status ColumnNotExist(const ColumnID &column_id);
    static Status AggNo...
```

[↑ Back to docs](status_cppm_docs.md)

### `ColumnInSelectNotInGroupBy`

```
    kAggNotAllowInWhereClause = 3025,
    kColumnInSelectNotInGroupBy = 3026,
    kNoSuchSystemVar = 3027,
```

[↑ Back to docs](status_cppm_docs.md)

### `ColumnNotExist`

```
    kIndexNotExist = 3023,
    kColumnNotExist = 3024,
    kAggNotAllowInWhereClause = 3025,
```

[↑ Back to docs](status_cppm_docs.md)

### `Config`

```
    kInvalidTimeInfo = 1001,
    kEmptyConfigParameter = 1002,
    kMismatchVersion = 1003,
```

[↑ Back to docs](status_cppm_docs.md)

### `ConfigFileError`

```
    kDuplicatedFile = 7002,
    kConfigFileError = 7003,
    kLockFileError = 7004,
```

[↑ Back to docs](status_cppm_docs.md)

### `ConfigurationLimitExceed`

```
    kTooManyConnections = 5003,
    kConfigurationLimitExceed = 5004,
    kQueryIsTooComplex = 5005,
```

[↑ Back to docs](status_cppm_docs.md)

### `Copyright`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](status_cppm_docs.md)

### `capacity`

```
    static Status TransactionNotFound(TransactionID txn_id);
    static Status InvalidDatabaseIndex(u64 database_index, u64 capacity);
    static Stat...
```

[↑ Back to docs](status_cppm_docs.md)

### `catalog`

```

    // catalog
    static Status CatalogError(const std::string &detailed_info);
```

[↑ Back to docs](status_cppm_docs.md)

### `char`

```
    static Status UnsupportedVersionIndex(i64 given_index);
    static Status ClientVersionMismatch(const char *expected_version, const char *given_ve...
```

[↑ Back to docs](status_cppm_docs.md)

### `chunk_id`

```
    static Status InvalidAnalyzerFile(const std::string &detailed_info);
    static Status ChunkNotExist(ChunkID chunk_id);
    static Status NameMism...
```

[↑ Back to docs](status_cppm_docs.md)

### `class`

```

export enum class ErrorCode : long {

```

[↑ Back to docs](status_cppm_docs.md)

### `clone`

```

    inline Status clone() const { return Status{code_, std::make_unique<std::string>(*msg_)}; }

```

[↑ Back to docs](status_cppm_docs.md)

### `code`

```

// If new error codes are added, it also needs to be added to python/infinity/errors.py.
namespace infinity {
```

[↑ Back to docs](status_cppm_docs.md)

### `code_`

```

    inline explicit Status(ErrorCode code) : code_(code) {}

```

[↑ Back to docs](status_cppm_docs.md)

### `codes`

```

// If new error codes are added, it also needs to be added to python/infinity/errors.py.
namespace infinity {
```

[↑ Back to docs](status_cppm_docs.md)

### `column_id`

```
    static Status ColumnNotExist(const std::string &column_name);
    static Status ColumnNotExist(const ColumnID &column_id);
    static Status AggNo...
```

[↑ Back to docs](status_cppm_docs.md)

### `column_name`

```
    static Status InvalidTableName(const std::string &table_name);
    static Status InvalidColumnName(const std::string &column_name);
    static Sta...
```

[↑ Back to docs](status_cppm_docs.md)

### `column_name_length`

```
    static Status ExceedTableNameLength(u64 table_name_length);
    static Status ExceedColumnNameLength(u64 column_name_length);
    static Status Ex...
```

[↑ Back to docs](status_cppm_docs.md)

### `compliance`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](status_cppm_docs.md)

### `config`

```

    // 1. config error,
    kInvalidTimeInfo = 1001,
```

[↑ Back to docs](status_cppm_docs.md)

### `config_name`

```
    static Status TooManyConnections(const std::string &detailed_info);
    static Status ConfigurationLimitExceed(const std::string &config_name, con...
```

[↑ Back to docs](status_cppm_docs.md)

### `config_value`

```
    static Status TooManyConnections(const std::string &detailed_info);
    static Status ConfigurationLimitExceed(const std::string &config_name, con...
```

[↑ Back to docs](status_cppm_docs.md)

### `conflict_reason`

```
    static Status TxnRollback(u64 txn_id, const std::string &rollback_reason = "no reason");
    static Status TxnConflict(u64 txn_id, const std::stri...
```

[↑ Back to docs](status_cppm_docs.md)

### `const`

```
    // 1. Config error
    static Status InvalidTimeInfo(const std::string &time_info);
    static Status EmptyConfigParameter();
```

[↑ Back to docs](status_cppm_docs.md)

### `copy`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](status_cppm_docs.md)

### `current_version`

```
    static Status EmptyConfigParameter();
    static Status MismatchVersion(const std::string &current_version, const std::string &expected_version);
...
```

[↑ Back to docs](status_cppm_docs.md)


## D

### `DBNotExist`

```
    kNoSuchUser = 3020,
    kDBNotExist = 3021,
    kTableNotExist = 3022,
```

[↑ Back to docs](status_cppm_docs.md)

### `DataCorrupted`

```
    kFileCorrupted = 7005,
    kDataCorrupted = 7006,
    kIndexCorrupted = 7007,
```

[↑ Back to docs](status_cppm_docs.md)

### `DataIOError`

```
    kDirNotFound = 7009,
    kDataIOError = 7010,
    kUnexpectedError = 7011,
```

[↑ Back to docs](status_cppm_docs.md)

### `DataNotExist`

```
    kImportFileFormatError = 3037,
    kDataNotExist = 3038,
    kColumnCountMismatch = 3039,
```

[↑ Back to docs](status_cppm_docs.md)

### `DataTypeMismatch`

```
    kInvalidIndexDefinition = 3009,
    kDataTypeMismatch = 3010,
    kNameTooLong = 3011,
```

[↑ Back to docs](status_cppm_docs.md)

### `DirNotFound`

```
    kFileNotFound = 7008,
    kDirNotFound = 7009,
    kDataIOError = 7010,
```

[↑ Back to docs](status_cppm_docs.md)

### `DiskFull`

```
    // 5. Insufficient resource or exceed limits
    kDiskFull = 5001,
    kOutOfMemory = 5002,
```

[↑ Back to docs](status_cppm_docs.md)

### `DroppingUsingDb`

```
    kNotSupported = 3032,
    kDroppingUsingDb = 3033,
    kSessionNotFound = 3034,
```

[↑ Back to docs](status_cppm_docs.md)

### `DuplicateColumnIndex`

```
    kTableIsUsing = 3096,
    kDuplicateColumnIndex = 3097,
    kInvalidParameter = 3098,
```

[↑ Back to docs](status_cppm_docs.md)

### `DuplicateColumnName`

```
    kInvalidJsonFormat = 3067,
    kDuplicateColumnName = 3068,
    kInvalidExpression = 3069,
```

[↑ Back to docs](status_cppm_docs.md)

### `DuplicateDatabase`

```
    kDuplicateUser = 3015,
    kDuplicateDatabaseName = 3016,
    kDuplicateTableName = 3017,
```

[↑ Back to docs](status_cppm_docs.md)

### `DuplicateEntry`

```
    kInvalidEntry = 8001,
    kDuplicateEntry = 8002,
    kNotFoundEntry = 8003,
```

[↑ Back to docs](status_cppm_docs.md)

### `DuplicateIndex`

```
    kDuplicateTableName = 3017,
    kDuplicateIndexName = 3018,
    kDuplicateIndexOnColumn = 3019,
```

[↑ Back to docs](status_cppm_docs.md)

### `DuplicateIndexOnColumn`

```
    kDuplicateIndexName = 3018,
    kDuplicateIndexOnColumn = 3019,
    kNoSuchUser = 3020,
```

[↑ Back to docs](status_cppm_docs.md)

### `DuplicateNode`

```
    kNotExistNode = 7019,
    kDuplicateNode = 7020,
    kCantConnectLeader = 7021,
```

[↑ Back to docs](status_cppm_docs.md)

### `DuplicateTable`

```
    kDuplicateDatabaseName = 3016,
    kDuplicateTableName = 3017,
    kDuplicateIndexName = 3018,
```

[↑ Back to docs](status_cppm_docs.md)

### `DuplicateUserName`

```
    static Status InvalidParameterValue(const std::string &parameter_name, const std::string &parameter_value, const std::string &recommend_value);
  ...
```

[↑ Back to docs](status_cppm_docs.md)

### `DuplicatedFile`

```
    kIOError = 7001,
    kDuplicatedFile = 7002,
    kConfigFileError = 7003,
```

[↑ Back to docs](status_cppm_docs.md)

### `database_index`

```
    static Status TransactionNotFound(TransactionID txn_id);
    static Status InvalidDatabaseIndex(u64 database_index, u64 capacity);
    static Stat...
```

[↑ Back to docs](status_cppm_docs.md)

### `db_name`

```
    static Status InvalidPasswd();
    static Status InvalidIdentifierName(const std::string &db_name);
    static Status InvalidTableName(const std::...
```

[↑ Back to docs](status_cppm_docs.md)

### `db_name_length`

```
    static Status EmptyIndexName();
    static Status ExceedDBNameLength(u64 db_name_length);
    static Status ExceedTableNameLength(u64 table_name_l...
```

[↑ Back to docs](status_cppm_docs.md)

### `default`

```
public:
    Status() = default;

```

[↑ Back to docs](status_cppm_docs.md)

### `delete`

```

    const Status &operator=(const Status &s) noexcept = delete;

```

[↑ Back to docs](status_cppm_docs.md)

### `detail`

```
    static Status InvalidLogLevel(const std::string &log_level);
    static Status InvalidConfig(const std::string &detailed_info);
    static Status ...
```

[↑ Back to docs](status_cppm_docs.md)

### `detailed`

```
    static Status InvalidLogLevel(const std::string &log_level);
    static Status InvalidConfig(const std::string &detailed_info);
    static Status ...
```

[↑ Back to docs](status_cppm_docs.md)

### `detailed_error`

```
    static Status WrongPasswd(const std::string &user_name);
    static Status InsufficientPrivilege(const std::string &user_name, const std::string &...
```

[↑ Back to docs](status_cppm_docs.md)

### `detailed_info`

```
    static Status InvalidLogLevel(const std::string &log_level);
    static Status InvalidConfig(const std::string &detailed_info);
    static Status ...
```

[↑ Back to docs](status_cppm_docs.md)

### `detailed_message`

```
    static Status TxnConflict(u64 txn_id, const std::string &conflict_reason);
    static Status TxnWWConflict(const std::string &detailed_message);
 ...
```

[↑ Back to docs](status_cppm_docs.md)

### `detailed_reason`

```
    static Status QueryCancelled(const std::string &query_text);
    static Status QueryNotSupported(const std::string &query_text, const std::string ...
```

[↑ Back to docs](status_cppm_docs.md)

### `distributed`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](status_cppm_docs.md)


## E

### `EmptyColumnName`

```
    kEmptyTableName = 3041,
    kEmptyColumnName = 3042,
    kEmptyIndexName = 3043,
```

[↑ Back to docs](status_cppm_docs.md)

### `EmptyConfigParameter`

```
    kInvalidTimeInfo = 1001,
    kEmptyConfigParameter = 1002,
    kMismatchVersion = 1003,
```

[↑ Back to docs](status_cppm_docs.md)

### `EmptyDBName`

```
    static Status ColumnCountMismatch(const std::string &detailed_info);
    static Status EmptyDBName();
    static Status EmptyTableName();
```

[↑ Back to docs](status_cppm_docs.md)

### `EmptyEntryList`

```
    kNotFoundEntry = 8003,
    kEmptyEntryList = 8004,
    kNoWALEntryFound = 8005,
```

[↑ Back to docs](status_cppm_docs.md)

### `EmptyIndexName`

```
    kEmptyColumnName = 3042,
    kEmptyIndexName = 3043,
    kExceedDBNameLength = 3044,
```

[↑ Back to docs](status_cppm_docs.md)

### `EmptyMemIndex`

```
    kSnapshotAlreadyDeleted = 3101,
    kEmptyMemIndex = 3102,
    // 4. Txn fail
```

[↑ Back to docs](status_cppm_docs.md)

### `EmptySelectFields`

```
    kNotSupportedTypeConversion = 3049,
    kEmptySelectFields = 3050,
    kInvalidDataType = 3051,
```

[↑ Back to docs](status_cppm_docs.md)

### `EmptyTableName`

```
    kEmptyDbName = 3040,
    kEmptyTableName = 3041,
    kEmptyColumnName = 3042,
```

[↑ Back to docs](status_cppm_docs.md)

### `ErrorCode`

```

export enum class ErrorCode : long {

```

[↑ Back to docs](status_cppm_docs.md)

### `ErrorInit`

```
    kNotFound = 3088,
    kErrorInit = 3089,
    kFileIsOpen = 3090,
```

[↑ Back to docs](status_cppm_docs.md)

### `ExceedColumnNameLength`

```
    kExceedTableNameLength = 3045,
    kExceedColumnNameLength = 3046,
    kExceedIndexNameLength = 3047,
```

[↑ Back to docs](status_cppm_docs.md)

### `ExceedDBNameLength`

```
    kEmptyIndexName = 3043,
    kExceedDBNameLength = 3044,
    kExceedTableNameLength = 3045,
```

[↑ Back to docs](status_cppm_docs.md)

### `ExceedIndexNameLength`

```
    kExceedColumnNameLength = 3046,
    kExceedIndexNameLength = 3047,
    kNoColumnDefined = 3048,
```

[↑ Back to docs](status_cppm_docs.md)

### `ExceedTableNameLength`

```
    kExceedDBNameLength = 3044,
    kExceedTableNameLength = 3045,
    kExceedColumnNameLength = 3046,
```

[↑ Back to docs](status_cppm_docs.md)

### `either`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](status_cppm_docs.md)

### `enum`

```

export enum class ErrorCode : long {

```

[↑ Back to docs](status_cppm_docs.md)

### `error`

```

// If new error codes are added, it also needs to be added to python/infinity/errors.py.
namespace infinity {
```

[↑ Back to docs](status_cppm_docs.md)

### `error_address`

```
    static Status InvalidFileFlag(u8 flag);
    static Status InvalidServerAddress(const std::string &error_address);
    static Status FailToRunPytho...
```

[↑ Back to docs](status_cppm_docs.md)

### `error_msg`

```
    static Status ConfigFileError(const std::string &path, const std::string &detailed_info);
    static Status LockFileError(const std::string &path,...
```

[↑ Back to docs](status_cppm_docs.md)

### `errors`

```

// If new error codes are added, it also needs to be added to python/infinity/errors.py.
namespace infinity {
```

[↑ Back to docs](status_cppm_docs.md)

### `exceed`

```

    // 5. Insufficient resource or exceed limits
    kDiskFull = 5001,
```

[↑ Back to docs](status_cppm_docs.md)

### `except`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](status_cppm_docs.md)

### `expect_type`

```
    static Status NoWALEntryFound(const std::string &file_name, i64 index);
    static Status WrongCheckpointType(const std::string &expect_type, cons...
```

[↑ Back to docs](status_cppm_docs.md)

### `expected`

```
    kDataIOError = 7010,
    kUnexpectedError = 7011,
    kParserError = 7012,
```

[↑ Back to docs](status_cppm_docs.md)

### `expected_node_name`

```
    static Status NodeInfoUpdated(const std::string &message);
    static Status NodeNameMismatch(const std::string &actual_node_name, const std::stri...
```

[↑ Back to docs](status_cppm_docs.md)

### `expected_version`

```
    static Status EmptyConfigParameter();
    static Status MismatchVersion(const std::string &current_version, const std::string &expected_version);
...
```

[↑ Back to docs](status_cppm_docs.md)

### `explicit`

```

    inline explicit Status(ErrorCode code) : code_(code) {}

```

[↑ Back to docs](status_cppm_docs.md)

### `export`

```

export module infinity_core:status;

```

[↑ Back to docs](status_cppm_docs.md)

### `expr`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](status_cppm_docs.md)

### `expr_name`

```
    static Status SessionNotFound(i64 session_id);
    static Status RecursiveAggregate(const std::string &expr_name);
    static Status FunctionArgsE...
```

[↑ Back to docs](status_cppm_docs.md)

### `expr_str`

```
    static Status DuplicateColumnName(const std::string &column_name);
    static Status InvalidExpression(const std::string &expr_str);
    static St...
```

[↑ Back to docs](status_cppm_docs.md)

### `express`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](status_cppm_docs.md)


## F

### `FTSIndexNotExist`

```
    kParseMatchExprFailed = 3052,
    kFTSIndexNotExist = 3053,
    kUnknownFTSFault = 3054,
```

[↑ Back to docs](status_cppm_docs.md)

### `FailToGetSysInfo`

```
    kQueryIsTooComplex = 5005,
    kFailToGetSysInfo = 5006,

```

[↑ Back to docs](status_cppm_docs.md)

### `FailToRunPython`

```
    kInvalidServerAddress = 7016,
    kFailToRunPython = 7017,
    kCantConnectServer = 7018,
```

[↑ Back to docs](status_cppm_docs.md)

### `FailToStartTxn`

```
    kInvalidQueryOption = 3092,
    kFailToStartTxn = 3093,
    kAlreadyLocked = 3094,
```

[↑ Back to docs](status_cppm_docs.md)

### `FileCorrupted`

```
    kLockFileError = 7004,
    kFileCorrupted = 7005,
    kDataCorrupted = 7006,
```

[↑ Back to docs](status_cppm_docs.md)

### `FileIsOpen`

```
    kErrorInit = 3089,
    kFileIsOpen = 3090,
    kUnknown = 3091,
```

[↑ Back to docs](status_cppm_docs.md)

### `FileNotFound`

```
    kIndexCorrupted = 7007,
    kFileNotFound = 7008,
    kDirNotFound = 7009,
```

[↑ Back to docs](status_cppm_docs.md)

### `FunctionArgsError`

```
    kRecursiveAgg = 3035,
    kFunctionArgsError = 3036,
    kImportFileFormatError = 3037,
```

[↑ Back to docs](status_cppm_docs.md)

### `FunctionIsDisable`

```
    kInvalidTableIndex = 3086,
    kFunctionIsDisable = 3087,
    kNotFound = 3088,
```

[↑ Back to docs](status_cppm_docs.md)

### `FunctionNotFound`

```
    kSystemVarReadOnly = 3029,
    kFunctionNotFound = 3030,
    kSpecialFunctionNotFound = 3031,
```

[↑ Back to docs](status_cppm_docs.md)

### `fail`

```
    kEmptyMemIndex = 3102,
    // 4. Txn fail
    kTxnRollback = 4001,
```

[↑ Back to docs](status_cppm_docs.md)

### `fields`

```
    static Status InvalidDataType();
    static Status ParseMatchExprFailed(const std::string &fields, const std::string &matching_text);
    static S...
```

[↑ Back to docs](status_cppm_docs.md)

### `file`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](status_cppm_docs.md)

### `file_name`

```
    static Status EmptyEntryList();
    static Status NoWALEntryFound(const std::string &file_name, i64 index);
    static Status WrongCheckpointType(...
```

[↑ Back to docs](status_cppm_docs.md)

### `filename`

```
    static Status ErrorInit(const std::string &detailed_info);
    static Status FileIsOpen(const std::string &filename);
    static Status Unknown(co...
```

[↑ Back to docs](status_cppm_docs.md)

### `flag`

```
    static Status MunmapFileError(const std::string &detailed_info);
    static Status InvalidFileFlag(u8 flag);
    static Status InvalidServerAddres...
```

[↑ Back to docs](status_cppm_docs.md)

### `follower_limit`

```
    static Status CantSwitchRole(const std::string &detailed_info);
    static Status TooManyFollower(u8 follower_limit);
    static Status TooManyLea...
```

[↑ Back to docs](status_cppm_docs.md)

### `for`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](status_cppm_docs.md)

### `from_type`

```
    static Status NoColumnDefined(const std::string &table_name);
    static Status NotSupportedTypeConversion(const std::string &from_type, const std...
```

[↑ Back to docs](status_cppm_docs.md)

### `func_name`

```
    static Status ColumnNotExist(const ColumnID &column_id);
    static Status AggNotAllowInWhere(const std::string &func_name);
    static Status Col...
```

[↑ Back to docs](status_cppm_docs.md)

### `function`

```
    static Status ReadOnlySysVar(const std::string &sys_var);
    static Status FunctionNotFound(const std::string &function_name);
    static Status ...
```

[↑ Back to docs](status_cppm_docs.md)

### `function_name`

```
    static Status ReadOnlySysVar(const std::string &sys_var);
    static Status FunctionNotFound(const std::string &function_name);
    static Status ...
```

[↑ Back to docs](status_cppm_docs.md)


## G

### `get`

```

    [[nodiscard]] bool ok() const { return code_ == ErrorCode::kOk && msg_.get() == nullptr; }

```

[↑ Back to docs](status_cppm_docs.md)

### `given_index`

```
    static Status InsufficientPrivilege(const std::string &user_name, const std::string &detailed_error);
    static Status UnsupportedVersionIndex(i6...
```

[↑ Back to docs](status_cppm_docs.md)

### `given_version`

```
    static Status UnsupportedVersionIndex(i64 given_index);
    static Status ClientVersionMismatch(const char *expected_version, const char *given_ve...
```

[↑ Back to docs](status_cppm_docs.md)

### `governing`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](status_cppm_docs.md)


## H

### `https`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](status_cppm_docs.md)


## I

### `IOError`

```
    // 7. System error
    kIOError = 7001,
    kDuplicatedFile = 7002,
```

[↑ Back to docs](status_cppm_docs.md)

### `IOStatus`

```
    static Status RocksDBError(rocksdb::Status rocksdb_s, const std::string &msg);
    static Status RocksDBError(rocksdb::IOStatus rocksdb_s, const s...
```

[↑ Back to docs](status_cppm_docs.md)

### `Ignore`

```
    kOk = 0, // success
    kIgnore = 1,

```

[↑ Back to docs](status_cppm_docs.md)

### `ImportFileFormatError`

```
    kFunctionArgsError = 3036,
    kImportFileFormatError = 3037,
    kDataNotExist = 3038,
```

[↑ Back to docs](status_cppm_docs.md)

### `Inc`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](status_cppm_docs.md)

### `IndexCorrupted`

```
    kDataCorrupted = 7006,
    kIndexCorrupted = 7007,
    kFileNotFound = 7008,
```

[↑ Back to docs](status_cppm_docs.md)

### `IndexNotExist`

```
    kTableNotExist = 3022,
    kIndexNotExist = 3023,
    kColumnNotExist = 3024,
```

[↑ Back to docs](status_cppm_docs.md)

### `IndexOnColumn`

```
    kDuplicateIndexName = 3018,
    kDuplicateIndexOnColumn = 3019,
    kNoSuchUser = 3020,
```

[↑ Back to docs](status_cppm_docs.md)

### `InfiniFlow`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](status_cppm_docs.md)

### `InfinityIsIniting`

```
    kInfinityIsStarting = 2007,
    kInfinityIsIniting = 2008,

```

[↑ Back to docs](status_cppm_docs.md)

### `InfinityIsStarting`

```
    kNotSupportInMaintenanceMode = 2006,
    kInfinityIsStarting = 2007,
    kInfinityIsIniting = 2008,
```

[↑ Back to docs](status_cppm_docs.md)

### `Init`

```
    kInfinityIsStarting = 2007,
    kInfinityIsIniting = 2008,

```

[↑ Back to docs](status_cppm_docs.md)

### `InsertWithoutValues`

```
    kMultipleFunctionMatched = 3064,
    kInsertWithoutValues = 3065,
    kInvalidConflictType = 3066,
```

[↑ Back to docs](status_cppm_docs.md)

### `Insufficient`

```
    kWrongPasswd = 2001,
    kInsufficientPrivilege = 2002,
    kUnsupportedVersionIndex = 2003,
```

[↑ Back to docs](status_cppm_docs.md)

### `InsufficientPrivilege`

```
    kWrongPasswd = 2001,
    kInsufficientPrivilege = 2002,
    kUnsupportedVersionIndex = 2003,
```

[↑ Back to docs](status_cppm_docs.md)

### `InvalidAnalyzerFile`

```
    kInvalidAnalyzerName = 3079,
    kInvalidAnalyzerFile = 3080,
    kInvalidExplainType = 3081,
```

[↑ Back to docs](status_cppm_docs.md)

### `InvalidAnalyzerName`

```
    kNotSupportedAnalyzer = 3078,
    kInvalidAnalyzerName = 3079,
    kInvalidAnalyzerFile = 3080,
```

[↑ Back to docs](status_cppm_docs.md)

### `InvalidByteSize`

```
    kInvalidTimezone = 1004,
    kInvalidByteSize = 1005,
    kInvalidIPAddr = 1006,
```

[↑ Back to docs](status_cppm_docs.md)

### `InvalidColumnDefinition`

```
    kInvalidIndexName = 3006,
    kInvalidColumnDefinition = 3007,
    kInvalidTableDefinition = 3008,
```

[↑ Back to docs](status_cppm_docs.md)

### `InvalidColumnName`

```
    kInvalidTableName = 3004,
    kInvalidColumnName = 3005,
    kInvalidIndexName = 3006,
```

[↑ Back to docs](status_cppm_docs.md)

### `InvalidCommand`

```
    kInvalidDropOption = 3075,
    kInvalidCommand = 3076,
    kAnalyzerNotFound = 3077,
```

[↑ Back to docs](status_cppm_docs.md)

### `InvalidConfig`

```
    kInvalidLogLevel = 1007,
    kInvalidConfig = 1008,
    kInvalidMemIndex = 1009,
```

[↑ Back to docs](status_cppm_docs.md)

### `InvalidConflictType`

```
    kInsertWithoutValues = 3065,
    kInvalidConflictType = 3066,
    kInvalidJsonFormat = 3067,
```

[↑ Back to docs](status_cppm_docs.md)

### `InvalidConstantType`

```
    kInvalidEmbeddingDataType = 3057,
    kInvalidConstantType = 3058,
    kInvalidParsedExprType = 3059,
```

[↑ Back to docs](status_cppm_docs.md)

### `InvalidConstraintType`

```
    kUnknownFTSFault = 3054,
    kInvalidConstraintType = 3055,
    kInvalidKnnDistanceType = 3056,
```

[↑ Back to docs](status_cppm_docs.md)

### `InvalidDataType`

```
    kEmptySelectFields = 3050,
    kInvalidDataType = 3051,
    kParseMatchExprFailed = 3052,
```

[↑ Back to docs](status_cppm_docs.md)

### `InvalidDatabaseIndex`

```
    kTransactionNotFound = 3084,
    kInvalidDatabaseIndex = 3085,
    kInvalidTableIndex = 3086,
```

[↑ Back to docs](status_cppm_docs.md)

### `InvalidEmbeddingDataType`

```
    kInvalidKnnDistanceType = 3056,
    kInvalidEmbeddingDataType = 3057,
    kInvalidConstantType = 3058,
```

[↑ Back to docs](status_cppm_docs.md)

### `InvalidEntry`

```
    // 8. meta error
    kInvalidEntry = 8001,
    kDuplicateEntry = 8002,
```

[↑ Back to docs](status_cppm_docs.md)

### `InvalidExpression`

```
    kDuplicateColumnName = 3068,
    kInvalidExpression = 3069,
    kSegmentNotExist = 3070,
```

[↑ Back to docs](status_cppm_docs.md)

### `InvalidFileFlag`

```
    kMunmapFileError = 7014,
    kInvalidFileFlag = 7015,
    kInvalidServerAddress = 7016,
```

[↑ Back to docs](status_cppm_docs.md)

### `InvalidFilterExpression`

```
    kLackIndexParam = 3062,
    kInvalidFilterExpression = 3063,
    kMultipleFunctionMatched = 3064,
```

[↑ Back to docs](status_cppm_docs.md)

### `InvalidIPAddr`

```
    kInvalidByteSize = 1005,
    kInvalidIPAddr = 1006,
    kInvalidLogLevel = 1007,
```

[↑ Back to docs](status_cppm_docs.md)

### `InvalidIdentifierName`

```
    kInvalidPasswd = 3002,
    kInvalidIdentifierName = 3003,
    kInvalidTableName = 3004,
```

[↑ Back to docs](status_cppm_docs.md)

### `InvalidIndexDefinition`

```
    kInvalidTableDefinition = 3008,
    kInvalidIndexDefinition = 3009,
    kDataTypeMismatch = 3010,
```

[↑ Back to docs](status_cppm_docs.md)

### `InvalidIndexName`

```
    kInvalidColumnName = 3005,
    kInvalidIndexName = 3006,
    kInvalidColumnDefinition = 3007,
```

[↑ Back to docs](status_cppm_docs.md)

### `InvalidIndexParam`

```
    kInvalidIndexType = 3060,
    kInvalidIndexParam = 3061,
    kLackIndexParam = 3062,
```

[↑ Back to docs](status_cppm_docs.md)

### `InvalidIndexType`

```
    kInvalidParsedExprType = 3059,
    kInvalidIndexType = 3060,
    kInvalidIndexParam = 3061,
```

[↑ Back to docs](status_cppm_docs.md)

### `InvalidJsonFormat`

```
    kInvalidConflictType = 3066,
    kInvalidJsonFormat = 3067,
    kDuplicateColumnName = 3068,
```

[↑ Back to docs](status_cppm_docs.md)

### `InvalidKnnDistanceType`

```
    kInvalidConstraintType = 3055,
    kInvalidKnnDistanceType = 3056,
    kInvalidEmbeddingDataType = 3057,
```

[↑ Back to docs](status_cppm_docs.md)

### `InvalidLogLevel`

```
    kInvalidIPAddr = 1006,
    kInvalidLogLevel = 1007,
    kInvalidConfig = 1008,
```

[↑ Back to docs](status_cppm_docs.md)

### `InvalidMemIndex`

```
    kInvalidConfig = 1008,
    kInvalidMemIndex = 1009,

```

[↑ Back to docs](status_cppm_docs.md)

### `InvalidNodeRole`

```
    kWrongCheckpointType = 8006,
    kInvalidNodeRole = 8007,
    kInvalidNodeStatus = 8008,
```

[↑ Back to docs](status_cppm_docs.md)

### `InvalidNodeStatus`

```
    kInvalidNodeRole = 8007,
    kInvalidNodeStatus = 8008,
    kNodeInfoUpdated = 8009,
```

[↑ Back to docs](status_cppm_docs.md)

### `InvalidParameter`

```
    kSyntaxError = 3013,
    kInvalidParameterValue = 3014,
    kDuplicateUser = 3015,
```

[↑ Back to docs](status_cppm_docs.md)

### `InvalidParameterValue`

```
    kSyntaxError = 3013,
    kInvalidParameterValue = 3014,
    kDuplicateUser = 3015,
```

[↑ Back to docs](status_cppm_docs.md)

### `InvalidParsedExprType`

```
    kInvalidConstantType = 3058,
    kInvalidParsedExprType = 3059,
    kInvalidIndexType = 3060,
```

[↑ Back to docs](status_cppm_docs.md)

### `InvalidPasswd`

```
    kInvalidUsername = 3001,
    kInvalidPasswd = 3002,
    kInvalidIdentifierName = 3003,
```

[↑ Back to docs](status_cppm_docs.md)

### `InvalidQueryOption`

```
    kUnknown = 3091,
    kInvalidQueryOption = 3092,
    kFailToStartTxn = 3093,
```

[↑ Back to docs](status_cppm_docs.md)

### `InvalidServerAddress`

```
    kInvalidFileFlag = 7015,
    kInvalidServerAddress = 7016,
    kFailToRunPython = 7017,
```

[↑ Back to docs](status_cppm_docs.md)

### `InvalidStorageType`

```
    kMinioBucketNotExists = 7023,
    kInvalidStorageType = 7024,
    kNotRegistered = 7025,
```

[↑ Back to docs](status_cppm_docs.md)

### `InvalidTableDefinition`

```
    kInvalidColumnDefinition = 3007,
    kInvalidTableDefinition = 3008,
    kInvalidIndexDefinition = 3009,
```

[↑ Back to docs](status_cppm_docs.md)

### `InvalidTableIndex`

```
    kInvalidDatabaseIndex = 3085,
    kInvalidTableIndex = 3086,
    kFunctionIsDisable = 3087,
```

[↑ Back to docs](status_cppm_docs.md)

### `InvalidTableName`

```
    kInvalidIdentifierName = 3003,
    kInvalidTableName = 3004,
    kInvalidColumnName = 3005,
```

[↑ Back to docs](status_cppm_docs.md)

### `InvalidTimeInfo`

```
    // 1. config error,
    kInvalidTimeInfo = 1001,
    kEmptyConfigParameter = 1002,
```

[↑ Back to docs](status_cppm_docs.md)

### `InvalidTimezone`

```
    kMismatchVersion = 1003,
    kInvalidTimezone = 1004,
    kInvalidByteSize = 1005,
```

[↑ Back to docs](status_cppm_docs.md)

### `InvalidUserName`

```
    // 3. Syntax error or access rule violation`
    static Status InvalidUserName(const std::string &user_name);
    static Status InvalidPasswd();
```

[↑ Back to docs](status_cppm_docs.md)

### `i64`

```
    static Status InsufficientPrivilege(const std::string &user_name, const std::string &detailed_error);
    static Status UnsupportedVersionIndex(i6...
```

[↑ Back to docs](status_cppm_docs.md)

### `implied`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](status_cppm_docs.md)

### `import`

```

import :infinity_type;

```

[↑ Back to docs](status_cppm_docs.md)

### `index`

```
    static Status InsufficientPrivilege(const std::string &user_name, const std::string &detailed_error);
    static Status UnsupportedVersionIndex(i6...
```

[↑ Back to docs](status_cppm_docs.md)

### `index_name`

```
    static Status InvalidColumnName(const std::string &column_name);
    static Status InvalidIndexName(const std::string &index_name);
    static Sta...
```

[↑ Back to docs](status_cppm_docs.md)

### `index_name_length`

```
    static Status ExceedColumnNameLength(u64 column_name_length);
    static Status ExceedIndexNameLength(u64 index_name_length);
    static Status No...
```

[↑ Back to docs](status_cppm_docs.md)

### `infinity`

```

export module infinity_core:status;

```

[↑ Back to docs](status_cppm_docs.md)

### `infinity_core`

```

export module infinity_core:status;

```

[↑ Back to docs](status_cppm_docs.md)

### `infinity_type`

```

import :infinity_type;

```

[↑ Back to docs](status_cppm_docs.md)

### `inline`

```

    inline explicit Status(ErrorCode code) : code_(code) {}

```

[↑ Back to docs](status_cppm_docs.md)

### `internal`

```

    // 9. internal error
    kCatalogError = 9001,
```

[↑ Back to docs](status_cppm_docs.md)

### `intervention`

```

    // 6. Query intervention
    kQueryCancelled = 6001,
```

[↑ Back to docs](status_cppm_docs.md)

### `invalid_info`

```
    static Status InvalidConfig(const std::string &detailed_info);
    static Status InvalidMemIndex(const std::string &invalid_info);

```

[↑ Back to docs](status_cppm_docs.md)

### `invalid_json`

```
    static Status InvalidConflictType();
    static Status InvalidJsonFormat(const std::string &invalid_json);
    static Status DuplicateColumnName(c...
```

[↑ Back to docs](status_cppm_docs.md)

### `ip_addr`

```
    static Status InvalidByteSize(const std::string &byte_size);
    static Status InvalidIPAddr(const std::string &ip_addr);
    static Status Invali...
```

[↑ Back to docs](status_cppm_docs.md)


## K

### `KIND`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](status_cppm_docs.md)


## L

### `LICENSE`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](status_cppm_docs.md)

### `LackIndexParam`

```
    kInvalidIndexParam = 3061,
    kLackIndexParam = 3062,
    kInvalidFilterExpression = 3063,
```

[↑ Back to docs](status_cppm_docs.md)

### `License`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](status_cppm_docs.md)

### `Licensed`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](status_cppm_docs.md)

### `LockFileError`

```
    kConfigFileError = 7003,
    kLockFileError = 7004,
    kFileCorrupted = 7005,
```

[↑ Back to docs](status_cppm_docs.md)

### `language`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](status_cppm_docs.md)

### `law`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](status_cppm_docs.md)

### `leader_info`

```
    static Status DuplicateNode(const std::string &node_info);
    static Status CantConnectLeader(const std::string &leader_info);
    static Status ...
```

[↑ Back to docs](status_cppm_docs.md)

### `licenses`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](status_cppm_docs.md)

### `limitations`

```
// See the License for the specific language governing permissions and
// limitations under the License.

```

[↑ Back to docs](status_cppm_docs.md)

### `limits`

```

    // 5. Insufficient resource or exceed limits
    kDiskFull = 5001,
```

[↑ Back to docs](status_cppm_docs.md)

### `log_level`

```
    static Status InvalidIPAddr(const std::string &ip_addr);
    static Status InvalidLogLevel(const std::string &log_level);
    static Status Invali...
```

[↑ Back to docs](status_cppm_docs.md)

### `long`

```

export enum class ErrorCode : long {

```

[↑ Back to docs](status_cppm_docs.md)


## M

### `MinioBucketNotExists`

```
    kMinioInvalidAccessKey = 7022,
    kMinioBucketNotExists = 7023,
    kInvalidStorageType = 7024,
```

[↑ Back to docs](status_cppm_docs.md)

### `MinioInvalidAccessKey`

```
    kCantConnectLeader = 7021,
    kMinioInvalidAccessKey = 7022,
    kMinioBucketNotExists = 7023,
```

[↑ Back to docs](status_cppm_docs.md)

### `MismatchVersion`

```
    kEmptyConfigParameter = 1002,
    kMismatchVersion = 1003,
    kInvalidTimezone = 1004,
```

[↑ Back to docs](status_cppm_docs.md)

### `MmapFileError`

```
    kParserError = 7012,
    kMmapFileError = 7013,
    kMunmapFileError = 7014,
```

[↑ Back to docs](status_cppm_docs.md)

### `MoveStatus`

```

    void MoveStatus(Status &s);
    void MoveStatus(Status &&s);
```

[↑ Back to docs](status_cppm_docs.md)

### `MultipleFunctionMatched`

```
    kInvalidFilterExpression = 3063,
    kMultipleFunctionMatched = 3064,
    kInsertWithoutValues = 3065,
```

[↑ Back to docs](status_cppm_docs.md)

### `MunmapFileError`

```
    kMmapFileError = 7013,
    kMunmapFileError = 7014,
    kInvalidFileFlag = 7015,
```

[↑ Back to docs](status_cppm_docs.md)

### `make_unique`

```

    inline Status clone() const { return Status{code_, std::make_unique<std::string>(*msg_)}; }

```

[↑ Back to docs](status_cppm_docs.md)

### `matched_functions`

```
    static Status InvalidFilterExpression(const std::string &expr);
    static Status MultipleFunctionMatched(const std::string &function, const std::...
```

[↑ Back to docs](status_cppm_docs.md)

### `matching_text`

```
    static Status InvalidDataType();
    static Status ParseMatchExprFailed(const std::string &fields, const std::string &matching_text);
    static S...
```

[↑ Back to docs](status_cppm_docs.md)

### `may`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](status_cppm_docs.md)

### `message`

```
    static Status InvalidParsedExprType();
    static Status InvalidIndexType(const std::string &message);
    static Status InvalidIndexParam(const s...
```

[↑ Back to docs](status_cppm_docs.md)

### `meta`

```

    // 8. meta error
    kInvalidEntry = 8001,
```

[↑ Back to docs](status_cppm_docs.md)

### `module`

```

export module infinity_core:status;

```

[↑ Back to docs](status_cppm_docs.md)

### `move`

```

    inline Status(ErrorCode code, std::unique_ptr<std::string> message) : code_(code), msg_(std::move(message)) {}

```

[↑ Back to docs](status_cppm_docs.md)

### `msg`

```
    static Status ConfigFileError(const std::string &path, const std::string &detailed_info);
    static Status LockFileError(const std::string &path,...
```

[↑ Back to docs](status_cppm_docs.md)

### `msg_`

```

    inline Status(ErrorCode code, std::unique_ptr<std::string> message) : code_(code), msg_(std::move(message)) {}

```

[↑ Back to docs](status_cppm_docs.md)

### `mutable`

```
    ErrorCode code_{ErrorCode::kOk};
    mutable std::unique_ptr<std::string> msg_{};
};
```

[↑ Back to docs](status_cppm_docs.md)


## N

### `NameMismatched`

```
    kChunkNotExist = 3082,
    kNameMismatched = 3083,
    kTransactionNotFound = 3084,
```

[↑ Back to docs](status_cppm_docs.md)

### `NameTooLong`

```
    kDataTypeMismatch = 3010,
    kNameTooLong = 3011,
    kReservedName = 3012,
```

[↑ Back to docs](status_cppm_docs.md)

### `NoColumnDefined`

```
    kExceedIndexNameLength = 3047,
    kNoColumnDefined = 3048,
    kNotSupportedTypeConversion = 3049,
```

[↑ Back to docs](status_cppm_docs.md)

### `NoSysVar`

```
    static Status ColumnInSelectNotInGroupBy(const std::string &column_name);
    static Status NoSysVar(const std::string &variable_name);
    static...
```

[↑ Back to docs](status_cppm_docs.md)

### `NoUser`

```
    static Status DuplicateIndexOnColumn(const std::string &table_name, const std::string &column_name);
    static Status NoUser(const std::string &u...
```

[↑ Back to docs](status_cppm_docs.md)

### `NoWALEntryFound`

```
    kEmptyEntryList = 8004,
    kNoWALEntryFound = 8005,
    kWrongCheckpointType = 8006,
```

[↑ Back to docs](status_cppm_docs.md)

### `NodeInfoUpdated`

```
    kInvalidNodeStatus = 8008,
    kNodeInfoUpdated = 8009,
    kNodeNameMismatch = 8010,
```

[↑ Back to docs](status_cppm_docs.md)

### `NodeNameMismatch`

```
    kNodeInfoUpdated = 8009,
    kNodeNameMismatch = 8010,

```

[↑ Back to docs](status_cppm_docs.md)

### `NotExistNode`

```
    kCantConnectServer = 7018,
    kNotExistNode = 7019,
    kDuplicateNode = 7020,
```

[↑ Back to docs](status_cppm_docs.md)

### `NotFound`

```
    kSystemVarReadOnly = 3029,
    kFunctionNotFound = 3030,
    kSpecialFunctionNotFound = 3031,
```

[↑ Back to docs](status_cppm_docs.md)

### `NotFoundEntry`

```
    kDuplicateEntry = 8002,
    kNotFoundEntry = 8003,
    kEmptyEntryList = 8004,
```

[↑ Back to docs](status_cppm_docs.md)

### `NotLocked`

```
    kAlreadyLocked = 3094,
    kNotLocked = 3095,
    kTableIsUsing = 3096,
```

[↑ Back to docs](status_cppm_docs.md)

### `NotRegistered`

```
    kInvalidStorageType = 7024,
    kNotRegistered = 7025,
    kCantSwitchRole = 7026,
```

[↑ Back to docs](status_cppm_docs.md)

### `NotSupport`

```
    kAdminOnlySupportInMaintenanceMode = 2005,
    kNotSupportInMaintenanceMode = 2006,
    kInfinityIsStarting = 2007,
```

[↑ Back to docs](status_cppm_docs.md)

### `NotSupportInMaintenanceMode`

```
    kAdminOnlySupportInMaintenanceMode = 2005,
    kNotSupportInMaintenanceMode = 2006,
    kInfinityIsStarting = 2007,
```

[↑ Back to docs](status_cppm_docs.md)

### `NotSupportedAnalyzer`

```
    kAnalyzerNotFound = 3077,
    kNotSupportedAnalyzer = 3078,
    kInvalidAnalyzerName = 3079,
```

[↑ Back to docs](status_cppm_docs.md)

### `NotSupportedTypeConversion`

```
    kNoColumnDefined = 3048,
    kNotSupportedTypeConversion = 3049,
    kEmptySelectFields = 3050,
```

[↑ Back to docs](status_cppm_docs.md)

### `name`

```
// If new error codes are added, it also needs to be added to python/infinity/errors.py.
namespace infinity {

```

[↑ Back to docs](status_cppm_docs.md)

### `name_left`

```
    static Status ChunkNotExist(ChunkID chunk_id);
    static Status NameMismatched(const std::string &name_left, const std::string &name_right);
    ...
```

[↑ Back to docs](status_cppm_docs.md)

### `name_right`

```
    static Status ChunkNotExist(ChunkID chunk_id);
    static Status NameMismatched(const std::string &name_left, const std::string &name_right);
    ...
```

[↑ Back to docs](status_cppm_docs.md)

### `namespace`

```
// If new error codes are added, it also needs to be added to python/infinity/errors.py.
namespace infinity {

```

[↑ Back to docs](status_cppm_docs.md)

### `needs`

```

// If new error codes are added, it also needs to be added to python/infinity/errors.py.
namespace infinity {
```

[↑ Back to docs](status_cppm_docs.md)

### `new`

```

// If new error codes are added, it also needs to be added to python/infinity/errors.py.
namespace infinity {
```

[↑ Back to docs](status_cppm_docs.md)

### `node_info`

```
    static Status CantConnectServer(const std::string &ip, i64 port, const std::string &reason);
    static Status NotExistNode(const std::string &nod...
```

[↑ Back to docs](status_cppm_docs.md)

### `nodiscard`

```

    [[nodiscard]] bool ok() const { return code_ == ErrorCode::kOk && msg_.get() == nullptr; }

```

[↑ Back to docs](status_cppm_docs.md)

### `noexcept`

```

    Status(Status &&s) noexcept;

```

[↑ Back to docs](status_cppm_docs.md)

### `not`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](status_cppm_docs.md)

### `nullptr`

```

    [[nodiscard]] bool ok() const { return code_ == ErrorCode::kOk && msg_.get() == nullptr; }

```

[↑ Back to docs](status_cppm_docs.md)


## O

### `Operation`

```

    // 6. Operation intervention
    static Status QueryCancelled(const std::string &query_text);
```

[↑ Back to docs](status_cppm_docs.md)

### `OutOfMemory`

```
    kDiskFull = 5001,
    kOutOfMemory = 5002,
    kTooManyConnections = 5003,
```

[↑ Back to docs](status_cppm_docs.md)

### `object_type`

```
    static Status DataTypeMismatch(const std::string &type1, const std::string &type2);
    static Status NameTooLong(const std::string &name, const s...
```

[↑ Back to docs](status_cppm_docs.md)

### `obtain`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](status_cppm_docs.md)

### `operator`

```

    Status &operator=(Status &s) noexcept;

```

[↑ Back to docs](status_cppm_docs.md)

### `org`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](status_cppm_docs.md)


## P

### `ParseMatchExprFailed`

```
    kInvalidDataType = 3051,
    kParseMatchExprFailed = 3052,
    kFTSIndexNotExist = 3053,
```

[↑ Back to docs](status_cppm_docs.md)

### `ParserError`

```
    kUnexpectedError = 7011,
    kParserError = 7012,
    kMmapFileError = 7013,
```

[↑ Back to docs](status_cppm_docs.md)

### `param_name`

```
    static Status InvalidIndexType(const std::string &message);
    static Status InvalidIndexParam(const std::string &param_name);
    static Status ...
```

[↑ Back to docs](status_cppm_docs.md)

### `parameter_name`

```
    static Status SyntaxError(const std::string &detailed);
    static Status InvalidParameterValue(const std::string &parameter_name, const std::stri...
```

[↑ Back to docs](status_cppm_docs.md)

### `parameter_value`

```
    static Status SyntaxError(const std::string &detailed);
    static Status InvalidParameterValue(const std::string &parameter_name, const std::stri...
```

[↑ Back to docs](status_cppm_docs.md)

### `path`

```
    static Status DuplicatedFile(const std::string &filename);
    static Status ConfigFileError(const std::string &path, const std::string &detailed_...
```

[↑ Back to docs](status_cppm_docs.md)

### `permissions`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](status_cppm_docs.md)

### `port`

```

export module infinity_core:status;

```

[↑ Back to docs](status_cppm_docs.md)

### `public`

```
export class Status {
public:
    // 0. Success
```

[↑ Back to docs](status_cppm_docs.md)

### `python`

```

// If new error codes are added, it also needs to be added to python/infinity/errors.py.
namespace infinity {
```

[↑ Back to docs](status_cppm_docs.md)


## Q

### `Query`

```
    kUnknown = 3091,
    kInvalidQueryOption = 3092,
    kFailToStartTxn = 3093,
```

[↑ Back to docs](status_cppm_docs.md)

### `QueryCancelled`

```
    // 6. Query intervention
    kQueryCancelled = 6001,
    kQueryNotSupported = 6002,
```

[↑ Back to docs](status_cppm_docs.md)

### `QueryNotSupported`

```
    kQueryCancelled = 6001,
    kQueryNotSupported = 6002,
    kClientClose = 6003,
```

[↑ Back to docs](status_cppm_docs.md)

### `QueryTooBig`

```
    static Status ConfigurationLimitExceed(const std::string &config_name, const std::string &config_value, const std::string &valid_value_range);
   ...
```

[↑ Back to docs](status_cppm_docs.md)

### `query_text`

```
    static Status ConfigurationLimitExceed(const std::string &config_name, const std::string &config_value, const std::string &valid_value_range);
   ...
```

[↑ Back to docs](status_cppm_docs.md)


## R

### `ReadOnlySysVar`

```
    static Status SetInvalidVarValue(const std::string &variable_name, const std::string &valid_value_range);
    static Status ReadOnlySysVar(const s...
```

[↑ Back to docs](status_cppm_docs.md)

### `RecursiveAggregate`

```
    static Status SessionNotFound(i64 session_id);
    static Status RecursiveAggregate(const std::string &expr_name);
    static Status FunctionArgsE...
```

[↑ Back to docs](status_cppm_docs.md)

### `ReservedName`

```
    kNameTooLong = 3011,
    kReservedName = 3012,
    kSyntaxError = 3013,
```

[↑ Back to docs](status_cppm_docs.md)

### `RocksDBError`

```
    kBufferManagerError = 9002,
    kRocksDBError = 9003,
};
```

[↑ Back to docs](status_cppm_docs.md)

### `reason`

```
    // 4. TXN fail
    static Status TxnRollback(u64 txn_id, const std::string &rollback_reason = "no reason");
    static Status TxnConflict(u64 txn_...
```

[↑ Back to docs](status_cppm_docs.md)

### `recommend_value`

```
    static Status SyntaxError(const std::string &detailed);
    static Status InvalidParameterValue(const std::string &parameter_name, const std::stri...
```

[↑ Back to docs](status_cppm_docs.md)

### `required`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](status_cppm_docs.md)

### `reserved`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](status_cppm_docs.md)

### `resource`

```

    // 5. Insufficient resource or exceed limits
    kDiskFull = 5001,
```

[↑ Back to docs](status_cppm_docs.md)

### `return`

```
    // 0. Success
    static Status OK() { return {}; }
    static Status Ignore();
```

[↑ Back to docs](status_cppm_docs.md)

### `rights`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](status_cppm_docs.md)

### `rocksdb`

```
    static Status BufferManagerError(const std::string &detailed_info);
    static Status RocksDBError(rocksdb::Status rocksdb_s, const std::string &m...
```

[↑ Back to docs](status_cppm_docs.md)

### `rocksdb_s`

```
    static Status BufferManagerError(const std::string &detailed_info);
    static Status RocksDBError(rocksdb::Status rocksdb_s, const std::string &m...
```

[↑ Back to docs](status_cppm_docs.md)

### `rollback_reason`

```
    // 4. TXN fail
    static Status TxnRollback(u64 txn_id, const std::string &rollback_reason = "no reason");
    static Status TxnConflict(u64 txn_...
```

[↑ Back to docs](status_cppm_docs.md)

### `rule`

```

    // 3. syntax error or access rule violation
    kInvalidUsername = 3001,
```

[↑ Back to docs](status_cppm_docs.md)


## S

### `See`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](status_cppm_docs.md)

### `SegmentID`

```
    static Status InvalidExpression(const std::string &expr_str);
    static Status SegmentNotExist(SegmentID segment_id);
    static Status BlockNotE...
```

[↑ Back to docs](status_cppm_docs.md)

### `SegmentNotExist`

```
    kInvalidExpression = 3069,
    kSegmentNotExist = 3070,
    kAggregateFunctionWithEmptyArgs = 3071,
```

[↑ Back to docs](status_cppm_docs.md)

### `SessionNotFound`

```
    kDroppingUsingDb = 3033,
    kSessionNotFound = 3034,
    kRecursiveAgg = 3035,
```

[↑ Back to docs](status_cppm_docs.md)

### `SetInvalidVarValue`

```
    static Status NoSysVar(const std::string &variable_name);
    static Status SetInvalidVarValue(const std::string &variable_name, const std::string...
```

[↑ Back to docs](status_cppm_docs.md)

### `SnapshotAlreadyDeleted`

```
    kSnapshotAlreadyExists = 3100,
    kSnapshotAlreadyDeleted = 3101,
    kEmptyMemIndex = 3102,
```

[↑ Back to docs](status_cppm_docs.md)

### `SnapshotAlreadyExists`

```
    kIndexOnColumn = 3099,
    kSnapshotAlreadyExists = 3100,
    kSnapshotAlreadyDeleted = 3101,
```

[↑ Back to docs](status_cppm_docs.md)

### `SpecialFunctionNotFound`

```
    kFunctionNotFound = 3030,
    kSpecialFunctionNotFound = 3031,
    kNotSupported = 3032,
```

[↑ Back to docs](status_cppm_docs.md)

### `Status`

```
    kInvalidNodeRole = 8007,
    kInvalidNodeStatus = 8008,
    kNodeInfoUpdated = 8009,
```

[↑ Back to docs](status_cppm_docs.md)

### `Success`

```
public:
    // 0. Success
    static Status OK() { return {}; }
```

[↑ Back to docs](status_cppm_docs.md)

### `Syntax`

```
    kReservedName = 3012,
    kSyntaxError = 3013,
    kInvalidParameterValue = 3014,
```

[↑ Back to docs](status_cppm_docs.md)

### `SyntaxError`

```
    kReservedName = 3012,
    kSyntaxError = 3013,
    kInvalidParameterValue = 3014,
```

[↑ Back to docs](status_cppm_docs.md)

### `System`

```
    kColumnInSelectNotInGroupBy = 3026,
    kNoSuchSystemVar = 3027,
    kInvalidSystemVarValue = 3028,
```

[↑ Back to docs](status_cppm_docs.md)

### `segment_id`

```
    static Status InvalidExpression(const std::string &expr_str);
    static Status SegmentNotExist(SegmentID segment_id);
    static Status BlockNotE...
```

[↑ Back to docs](status_cppm_docs.md)

### `session_id`

```
    static Status DroppingUsingDb(const std::string &db_name);
    static Status SessionNotFound(i64 session_id);
    static Status RecursiveAggregate...
```

[↑ Back to docs](status_cppm_docs.md)

### `snapshot_name`

```
    static Status IndexOnColumn(const std::string &column_name);
    static Status SnapshotAlreadyExists(const std::string &snapshot_name);
    static...
```

[↑ Back to docs](status_cppm_docs.md)

### `software`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](status_cppm_docs.md)

### `specific`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](status_cppm_docs.md)

### `static`

```
    // 0. Success
    static Status OK() { return {}; }
    static Status Ignore();
```

[↑ Back to docs](status_cppm_docs.md)

### `status`

```

export module infinity_core:status;

```

[↑ Back to docs](status_cppm_docs.md)

### `std`

```

import std;
import third_party;
```

[↑ Back to docs](status_cppm_docs.md)

### `string`

```
    // 1. Config error
    static Status InvalidTimeInfo(const std::string &time_info);
    static Status EmptyConfigParameter();
```

[↑ Back to docs](status_cppm_docs.md)

### `success`

```

    kOk = 0, // success
    kIgnore = 1,
```

[↑ Back to docs](status_cppm_docs.md)

### `syntax`

```

    // 3. syntax error or access rule violation
    kInvalidUsername = 3001,
```

[↑ Back to docs](status_cppm_docs.md)

### `sys_var`

```
    static Status SetInvalidVarValue(const std::string &variable_name, const std::string &valid_value_range);
    static Status ReadOnlySysVar(const s...
```

[↑ Back to docs](status_cppm_docs.md)


## T

### `TXN`

```
    static Status EmptyMemIndex();
    // 4. TXN fail
    static Status TxnRollback(u64 txn_id, const std::string &rollback_reason = "no reason");
```

[↑ Back to docs](status_cppm_docs.md)

### `TableIsUsing`

```
    kNotLocked = 3095,
    kTableIsUsing = 3096,
    kDuplicateColumnIndex = 3097,
```

[↑ Back to docs](status_cppm_docs.md)

### `TableNotExist`

```
    kDBNotExist = 3021,
    kTableNotExist = 3022,
    kIndexNotExist = 3023,
```

[↑ Back to docs](status_cppm_docs.md)

### `TooManyConnections`

```
    kOutOfMemory = 5002,
    kTooManyConnections = 5003,
    kConfigurationLimitExceed = 5004,
```

[↑ Back to docs](status_cppm_docs.md)

### `TooManyFollower`

```
    kCantSwitchRole = 7026,
    kTooManyFollower = 7027,
    kTooManyLearner = 7028,
```

[↑ Back to docs](status_cppm_docs.md)

### `TooManyLearner`

```
    kTooManyFollower = 7027,
    kTooManyLearner = 7028,
    kCheckpointing = 7029,
```

[↑ Back to docs](status_cppm_docs.md)

### `TransactionID`

```
    static Status NameMismatched(const std::string &name_left, const std::string &name_right);
    static Status TransactionNotFound(TransactionID txn...
```

[↑ Back to docs](status_cppm_docs.md)

### `TransactionNotFound`

```
    kNameMismatched = 3083,
    kTransactionNotFound = 3084,
    kInvalidDatabaseIndex = 3085,
```

[↑ Back to docs](status_cppm_docs.md)

### `Txn`

```
    kInvalidQueryOption = 3092,
    kFailToStartTxn = 3093,
    kAlreadyLocked = 3094,
```

[↑ Back to docs](status_cppm_docs.md)

### `TxnConflict`

```
    kTxnRollback = 4001,
    kTxnConflict = 4002,
    kTxnWWConflict = 4003,
```

[↑ Back to docs](status_cppm_docs.md)

### `TxnConflictNoRetry`

```
    kTxnRWConflict = 4004,
    kTxnConflictNoRetry = 4005,

```

[↑ Back to docs](status_cppm_docs.md)

### `TxnRWConflict`

```
    kTxnWWConflict = 4003,
    kTxnRWConflict = 4004,
    kTxnConflictNoRetry = 4005,
```

[↑ Back to docs](status_cppm_docs.md)

### `TxnRollback`

```
    // 4. Txn fail
    kTxnRollback = 4001,
    kTxnConflict = 4002,
```

[↑ Back to docs](status_cppm_docs.md)

### `TxnWWConflict`

```
    kTxnConflict = 4002,
    kTxnWWConflict = 4003,
    kTxnRWConflict = 4004,
```

[↑ Back to docs](status_cppm_docs.md)

### `table_index`

```
    static Status InvalidDatabaseIndex(u64 database_index, u64 capacity);
    static Status InvalidTableIndex(u64 table_index, u64 capacity);
    stat...
```

[↑ Back to docs](status_cppm_docs.md)

### `table_name`

```
    static Status InvalidIdentifierName(const std::string &db_name);
    static Status InvalidTableName(const std::string &table_name);
    static Sta...
```

[↑ Back to docs](status_cppm_docs.md)

### `table_name_length`

```
    static Status ExceedDBNameLength(u64 db_name_length);
    static Status ExceedTableNameLength(u64 table_name_length);
    static Status ExceedColu...
```

[↑ Back to docs](status_cppm_docs.md)

### `the`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](status_cppm_docs.md)

### `third_party`

```
import std;
import third_party;

```

[↑ Back to docs](status_cppm_docs.md)

### `this`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](status_cppm_docs.md)

### `time_info`

```
    // 1. Config error
    static Status InvalidTimeInfo(const std::string &time_info);
    static Status EmptyConfigParameter();
```

[↑ Back to docs](status_cppm_docs.md)

### `timezone`

```
    static Status MismatchVersion(const std::string &current_version, const std::string &expected_version);
    static Status InvalidTimezone(const st...
```

[↑ Back to docs](status_cppm_docs.md)

### `to_type`

```
    static Status NoColumnDefined(const std::string &table_name);
    static Status NotSupportedTypeConversion(const std::string &from_type, const std...
```

[↑ Back to docs](status_cppm_docs.md)

### `txn_id`

```
    static Status NameMismatched(const std::string &name_left, const std::string &name_right);
    static Status TransactionNotFound(TransactionID txn...
```

[↑ Back to docs](status_cppm_docs.md)

### `type1`

```
    static Status InvalidIndexDefinition(const std::string &detailed_info);
    static Status DataTypeMismatch(const std::string &type1, const std::st...
```

[↑ Back to docs](status_cppm_docs.md)

### `type2`

```
    static Status InvalidIndexDefinition(const std::string &detailed_info);
    static Status DataTypeMismatch(const std::string &type1, const std::st...
```

[↑ Back to docs](status_cppm_docs.md)

### `type_str`

```
    static Status InvalidKnnDistanceType();
    static Status InvalidEmbeddingDataType(const std::string &type_str);
    static Status InvalidConstant...
```

[↑ Back to docs](status_cppm_docs.md)


## U

### `UnexpectedError`

```
    kDataIOError = 7010,
    kUnexpectedError = 7011,
    kParserError = 7012,
```

[↑ Back to docs](status_cppm_docs.md)

### `Unknown`

```
    kFTSIndexNotExist = 3053,
    kUnknownFTSFault = 3054,
    kInvalidConstraintType = 3055,
```

[↑ Back to docs](status_cppm_docs.md)

### `UnknownFTSFault`

```
    kFTSIndexNotExist = 3053,
    kUnknownFTSFault = 3054,
    kInvalidConstraintType = 3055,
```

[↑ Back to docs](status_cppm_docs.md)

### `Unless`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](status_cppm_docs.md)

### `UnsupportedVersionIndex`

```
    kInsufficientPrivilege = 2002,
    kUnsupportedVersionIndex = 2003,
    kClientVersionMismatch = 2004,
```

[↑ Back to docs](status_cppm_docs.md)

### `u64`

```
    static Status EmptyIndexName();
    static Status ExceedDBNameLength(u64 db_name_length);
    static Status ExceedTableNameLength(u64 table_name_l...
```

[↑ Back to docs](status_cppm_docs.md)

### `under`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](status_cppm_docs.md)

### `unique_ptr`

```

    inline Status(ErrorCode code, std::unique_ptr<std::string> message) : code_(code), msg_(std::move(message)) {}

```

[↑ Back to docs](status_cppm_docs.md)

### `use`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](status_cppm_docs.md)

### `user_name`

```
    // 2. Auth error
    static Status WrongPasswd(const std::string &user_name);
    static Status InsufficientPrivilege(const std::string &user_name...
```

[↑ Back to docs](status_cppm_docs.md)


## V

### `Version`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](status_cppm_docs.md)

### `valid_value_range`

```
    static Status NoSysVar(const std::string &variable_name);
    static Status SetInvalidVarValue(const std::string &variable_name, const std::string...
```

[↑ Back to docs](status_cppm_docs.md)

### `variable_name`

```
    static Status ColumnInSelectNotInGroupBy(const std::string &column_name);
    static Status NoSysVar(const std::string &variable_name);
    static...
```

[↑ Back to docs](status_cppm_docs.md)

### `violation`

```

    // 3. syntax error or access rule violation
    kInvalidUsername = 3001,
```

[↑ Back to docs](status_cppm_docs.md)

### `void`

```

    void Init(ErrorCode code, const char *msg);

```

[↑ Back to docs](status_cppm_docs.md)


## W

### `WARRANTIES`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](status_cppm_docs.md)

### `WITHOUT`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](status_cppm_docs.md)

### `WrongCheckpointType`

```
    kNoWALEntryFound = 8005,
    kWrongCheckpointType = 8006,
    kInvalidNodeRole = 8007,
```

[↑ Back to docs](status_cppm_docs.md)

### `WrongPasswd`

```
    // 2. Auth error
    kWrongPasswd = 2001,
    kInsufficientPrivilege = 2002,
```

[↑ Back to docs](status_cppm_docs.md)

### `with`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](status_cppm_docs.md)

### `writing`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](status_cppm_docs.md)

### `www`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](status_cppm_docs.md)


## Y

### `You`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](status_cppm_docs.md)

### `you`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](status_cppm_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
