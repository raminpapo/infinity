# Keywords Index: status_impl.cpp

**Source:** `src/common/status_impl.cpp`
**Total Keywords:** 500

---


## A

### `ADMIN`

```
Status Status::AdminOnlySupportInMaintenanceMode() {
    return Status(ErrorCode::kAdminOnlySupportInMaintenanceMode, std::make_unique<std::string>("O...
```

[↑ Back to docs](status_impl_cpp_docs.md)

### `ANY`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](status_impl_cpp_docs.md)

### `AST`

```
    return Status(ErrorCode::kQueryIsTooComplex,
                  std::make_unique<std::string>(fmt::format("Query: {} is too complex with {} AST nod...
```

[↑ Back to docs](status_impl_cpp_docs.md)

### `AdminOnlySupportInMaintenanceMode`

```

Status Status::AdminOnlySupportInMaintenanceMode() {
    return Status(ErrorCode::kAdminOnlySupportInMaintenanceMode, std::make_unique<std::string>("...
```

[↑ Back to docs](status_impl_cpp_docs.md)

### `AggNotAllowInWhere`

```

Status Status::AggNotAllowInWhere(const std::string &func_name) {
    return Status(ErrorCode::kAggNotAllowInWhereClause,
```

[↑ Back to docs](status_impl_cpp_docs.md)

### `Aggregate`

```
    return Status(ErrorCode::kAggNotAllowInWhereClause,
                  std::make_unique<std::string>(fmt::format("Aggregate function: {} isn't allo...
```

[↑ Back to docs](status_impl_cpp_docs.md)

### `AggregateFunctionWithEmptyArgs`

```

Status Status::AggregateFunctionWithEmptyArgs() {
    return Status(ErrorCode::kAggregateFunctionWithEmptyArgs, std::make_unique<std::string>("Aggreg...
```

[↑ Back to docs](status_impl_cpp_docs.md)

### `All`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](status_impl_cpp_docs.md)

### `AlreadyLocked`

```

Status Status::AlreadyLocked(const std::string &detail) { return Status(ErrorCode::kAlreadyLocked, std::make_unique<std::string>(detail)); }

```

[↑ Back to docs](status_impl_cpp_docs.md)

### `Analyzer`

```

Status Status::AnalyzerNotFound(const std::string &name) {
    return Status(ErrorCode::kAnalyzerNotFound, std::make_unique<std::string>(fmt::format(...
```

[↑ Back to docs](status_impl_cpp_docs.md)

### `AnalyzerNotFound`

```

Status Status::AnalyzerNotFound(const std::string &name) {
    return Status(ErrorCode::kAnalyzerNotFound, std::make_unique<std::string>(fmt::format(...
```

[↑ Back to docs](status_impl_cpp_docs.md)

### `Apache`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](status_impl_cpp_docs.md)

### `AppendMessage`

```

void Status::AppendMessage(const std::string &msg) {
    if (msg_.get() != nullptr) {
```

[↑ Back to docs](status_impl_cpp_docs.md)

### `Auth`

```

// 2. Auth error
Status Status::WrongPasswd(const std::string &user_name) {
```

[↑ Back to docs](status_impl_cpp_docs.md)

### `access`

```

// 3. Syntax error or access rule violation
Status Status::InvalidUserName(const std::string &user_name) {
```

[↑ Back to docs](status_impl_cpp_docs.md)

### `actual`

```

Status Status::InvalidStorageType(const std::string &expected, const std::string &actual) {
    return Status(ErrorCode::kInvalidStorageType,
```

[↑ Back to docs](status_impl_cpp_docs.md)

### `actual_node_name`

```

Status Status::NodeNameMismatch(const std::string &actual_node_name, const std::string &expected_node_name) {
    return Status(ErrorCode::kNodeNameM...
```

[↑ Back to docs](status_impl_cpp_docs.md)

### `actual_type`

```

Status Status::WrongCheckpointType(const std::string &expect_type, const std::string &actual_type) {
    return Status(ErrorCode::kWrongCheckpointTyp...
```

[↑ Back to docs](status_impl_cpp_docs.md)

### `address`

```
Status Status::InvalidIPAddr(const std::string &ip_addr) {
    return Status(ErrorCode::kInvalidIPAddr, std::make_unique<std::string>(fmt::format("Inv...
```

[↑ Back to docs](status_impl_cpp_docs.md)

### `aggregate`

```
                  std::make_unique<std::string>(
                      fmt::format("Column: {} must appear in the GROUP BY clause or be used in an agg...
```

[↑ Back to docs](status_impl_cpp_docs.md)

### `aggregated`

```
                  std::make_unique<std::string>(
                      fmt::format("Column: {} must appear in the GROUP BY clause or be used in an agg...
```

[↑ Back to docs](status_impl_cpp_docs.md)

### `agreed`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](status_impl_cpp_docs.md)

### `allowed`

```
    return Status(ErrorCode::kAggNotAllowInWhereClause,
                  std::make_unique<std::string>(fmt::format("Aggregate function: {} isn't allo...
```

[↑ Back to docs](status_impl_cpp_docs.md)

### `already`

```
Status Status::DuplicateUserName(const std::string &user_name) {
    return Status(ErrorCode::kDuplicateUser, std::make_unique<std::string>(fmt::forma...
```

[↑ Back to docs](status_impl_cpp_docs.md)

### `analyzer`

```
Status Status::InvalidAnalyzerFile(const std::string &detailed_info) {
    return Status(ErrorCode::kInvalidAnalyzerName, std::make_unique<std::string...
```

[↑ Back to docs](status_impl_cpp_docs.md)

### `and`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](status_impl_cpp_docs.md)

### `another`

```
Status Status::RecursiveAggregate(const std::string &expr_name) {
    return Status(ErrorCode::kRecursiveAgg, std::make_unique<std::string>(fmt::forma...
```

[↑ Back to docs](status_impl_cpp_docs.md)

### `any`

```
Status Status::NoColumnDefined(const std::string &table_name) {
    return Status(ErrorCode::kNoColumnDefined, std::make_unique<std::string>(fmt::form...
```

[↑ Back to docs](status_impl_cpp_docs.md)

### `apache`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](status_impl_cpp_docs.md)

### `appear`

```
                  std::make_unique<std::string>(
                      fmt::format("Column: {} must appear in the GROUP BY clause or be used in an agg...
```

[↑ Back to docs](status_impl_cpp_docs.md)

### `append`

```
    if (msg_.get() != nullptr) {
        msg_->append(msg);
    } else {
```

[↑ Back to docs](status_impl_cpp_docs.md)

### `applicable`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](status_impl_cpp_docs.md)

### `are`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](status_impl_cpp_docs.md)

### `arguments`

```
Status Status::FunctionArgsError(const std::string &func_name) {
    return Status(ErrorCode::kFunctionArgsError, std::make_unique<std::string>(fmt::f...
```

[↑ Back to docs](status_impl_cpp_docs.md)

### `ast_node`

```

Status Status::QueryTooBig(const std::string &query_text, u64 ast_node) {
    return Status(ErrorCode::kQueryIsTooComplex,
```

[↑ Back to docs](status_impl_cpp_docs.md)


## B

### `BASIS`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](status_impl_cpp_docs.md)

### `Block`

```

Status Status::BlockNotExist(BlockID block_id) {
    return Status(ErrorCode::kBlockNotExist, std::make_unique<std::string>(fmt::format("Block: {} do...
```

[↑ Back to docs](status_impl_cpp_docs.md)

### `BlockID`

```

Status Status::BlockNotExist(BlockID block_id) {
    return Status(ErrorCode::kBlockNotExist, std::make_unique<std::string>(fmt::format("Block: {} do...
```

[↑ Back to docs](status_impl_cpp_docs.md)

### `BlockNotExist`

```

Status Status::BlockNotExist(BlockID block_id) {
    return Status(ErrorCode::kBlockNotExist, std::make_unique<std::string>(fmt::format("Block: {} do...
```

[↑ Back to docs](status_impl_cpp_docs.md)

### `Bucket`

```

Status Status::MinioBucketNotExists(const std::string &bucket_name) {
    return Status(ErrorCode::kMinioBucketNotExists, std::make_unique<std::strin...
```

[↑ Back to docs](status_impl_cpp_docs.md)

### `Buffer`

```

Status Status::BufferManagerError(const std::string &detailed_info) {
    return Status(ErrorCode::kBufferManagerError, std::make_unique<std::string>...
```

[↑ Back to docs](status_impl_cpp_docs.md)

### `BufferManagerError`

```

Status Status::BufferManagerError(const std::string &detailed_info) {
    return Status(ErrorCode::kBufferManagerError, std::make_unique<std::string>...
```

[↑ Back to docs](status_impl_cpp_docs.md)

### `block_id`

```

Status Status::BlockNotExist(BlockID block_id) {
    return Status(ErrorCode::kBlockNotExist, std::make_unique<std::string>(fmt::format("Block: {} do...
```

[↑ Back to docs](status_impl_cpp_docs.md)

### `bucket_name`

```

Status Status::MinioBucketNotExists(const std::string &bucket_name) {
    return Status(ErrorCode::kMinioBucketNotExists, std::make_unique<std::strin...
```

[↑ Back to docs](status_impl_cpp_docs.md)

### `but`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](status_impl_cpp_docs.md)

### `byte`

```

Status Status::InvalidByteSize(const std::string &byte_size) {
    return Status(ErrorCode::kInvalidByteSize, std::make_unique<std::string>(fmt::form...
```

[↑ Back to docs](status_impl_cpp_docs.md)

### `byte_size`

```

Status Status::InvalidByteSize(const std::string &byte_size) {
    return Status(ErrorCode::kInvalidByteSize, std::make_unique<std::string>(fmt::form...
```

[↑ Back to docs](status_impl_cpp_docs.md)


## C

### `CONDITIONS`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](status_impl_cpp_docs.md)

### `Can`

```
Status Status::DroppingUsingDb(const std::string &db_name) {
    return Status(ErrorCode::kDroppingUsingDb, std::make_unique<std::string>(fmt::format(...
```

[↑ Back to docs](status_impl_cpp_docs.md)

### `CantConnectLeader`

```

Status Status::CantConnectLeader(const std::string &leader_info) {
    return Status(ErrorCode::kCantConnectLeader, std::make_unique<std::string>(fmt...
```

[↑ Back to docs](status_impl_cpp_docs.md)

### `CantConnectServer`

```

Status Status::CantConnectServer(const std::string &ip, i64 port, const std::string &reason) {
    return Status(ErrorCode::kCantConnectServer, std::...
```

[↑ Back to docs](status_impl_cpp_docs.md)

### `CantSwitchRole`

```

Status Status::CantSwitchRole(const std::string &detailed_info) {
    return Status(ErrorCode::kCantSwitchRole, std::make_unique<std::string>(detaile...
```

[↑ Back to docs](status_impl_cpp_docs.md)

### `Catalog`

```
Status Status::FileCorrupted(const std::string &path) {
    return Status(ErrorCode::kFileCorrupted, std::make_unique<std::string>(fmt::format("Catalo...
```

[↑ Back to docs](status_impl_cpp_docs.md)

### `CatalogError`

```

Status Status::CatalogError(const std::string &detailed_info) {
    return Status(ErrorCode::kCatalogError, std::make_unique<std::string>(fmt::format...
```

[↑ Back to docs](status_impl_cpp_docs.md)

### `Checkpointing`

```

Status Status::Checkpointing() { return Status(ErrorCode::kCheckpointing, std::make_unique<std::string>("Checkpointing")); }

```

[↑ Back to docs](status_impl_cpp_docs.md)

### `ChunkID`

```

Status Status::ChunkNotExist(ChunkID chunk_id) {
    return Status(ErrorCode::kChunkNotExist, std::make_unique<std::string>(fmt::format("Index chunk:...
```

[↑ Back to docs](status_impl_cpp_docs.md)

### `ChunkNotExist`

```

Status Status::ChunkNotExist(ChunkID chunk_id) {
    return Status(ErrorCode::kChunkNotExist, std::make_unique<std::string>(fmt::format("Index chunk:...
```

[↑ Back to docs](status_impl_cpp_docs.md)

### `ClientClose`

```

Status Status::ClientClose() { return Status(ErrorCode::kClientClose); }

```

[↑ Back to docs](status_impl_cpp_docs.md)

### `ClientVersionMismatch`

```

Status Status::ClientVersionMismatch(const char *expected_version, const char *given_version) {
    return Status(ErrorCode::kClientVersionMismatch,
```

[↑ Back to docs](status_impl_cpp_docs.md)

### `Column`

```

Status Status::InvalidColumnName(const std::string &column_name) {
    return Status(ErrorCode::kInvalidColumnName, std::make_unique<std::string>(fmt...
```

[↑ Back to docs](status_impl_cpp_docs.md)

### `ColumnCountMismatch`

```

Status Status::ColumnCountMismatch(const std::string &detailed_info) {
    return Status(ErrorCode::kColumnCountMismatch, std::make_unique<std::strin...
```

[↑ Back to docs](status_impl_cpp_docs.md)

### `ColumnID`

```

Status Status::ColumnNotExist(const ColumnID &column_idx) {
    return Status(ErrorCode::kColumnNotExist, std::make_unique<std::string>(fmt::format("...
```

[↑ Back to docs](status_impl_cpp_docs.md)

### `ColumnInSelectNotInGroupBy`

```

Status Status::ColumnInSelectNotInGroupBy(const std::string &column_name) {
    return Status(ErrorCode::kColumnInSelectNotInGroupBy,
```

[↑ Back to docs](status_impl_cpp_docs.md)

### `ColumnNotExist`

```

Status Status::ColumnNotExist(const std::string &column_name) {
    return Status(ErrorCode::kColumnNotExist, std::make_unique<std::string>(fmt::form...
```

[↑ Back to docs](status_impl_cpp_docs.md)

### `Config`

```

// 1. Config error
Status Status::InvalidTimeInfo(const std::string &time_info) {
```

[↑ Back to docs](status_impl_cpp_docs.md)

### `ConfigFileError`

```

Status Status::ConfigFileError(const std::string &path, const std::string &detailed_info) {
    return Status(ErrorCode::kConfigFileError, std::make_...
```

[↑ Back to docs](status_impl_cpp_docs.md)

### `ConfigurationLimitExceed`

```

Status Status::ConfigurationLimitExceed(const std::string &config_name, const std::string &config_value, const std::string &valid_value_range) {
    ...
```

[↑ Back to docs](status_impl_cpp_docs.md)

### `Copyright`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](status_impl_cpp_docs.md)

### `Current`

```
        ErrorCode::kMismatchVersion,
        std::make_unique<std::string>(fmt::format("Current infinity version: {}, expected version: {}", current_v...
```

[↑ Back to docs](status_impl_cpp_docs.md)

### `c_str`

```
    if (msg_.get() != nullptr) {
        return msg_->c_str();
    } else {
```

[↑ Back to docs](status_impl_cpp_docs.md)

### `cancelled`

```
Status Status::QueryCancelled(const std::string &query_text) {
    return Status(ErrorCode::kQueryCancelled, std::make_unique<std::string>(fmt::format...
```

[↑ Back to docs](status_impl_cpp_docs.md)

### `capacity`

```

Status Status::InvalidDatabaseIndex(u64 database_index, u64 capacity) {
    return Status(ErrorCode::kInvalidDatabaseIndex,
```

[↑ Back to docs](status_impl_cpp_docs.md)

### `char`

```

Status::Status(ErrorCode code, const char *msg) : code_(code) { msg_ = std::make_unique<std::string>(msg); }

```

[↑ Back to docs](status_impl_cpp_docs.md)

### `checkpoint`

```
    return Status(ErrorCode::kWrongCheckpointType,
                  std::make_unique<std::string>(fmt::format("Expect checkpoint type: {}, actual che...
```

[↑ Back to docs](status_impl_cpp_docs.md)

### `chunk`

```

Status Status::ChunkNotExist(ChunkID chunk_id) {
    return Status(ErrorCode::kChunkNotExist, std::make_unique<std::string>(fmt::format("Index chunk:...
```

[↑ Back to docs](status_impl_cpp_docs.md)

### `chunk_id`

```

Status Status::ChunkNotExist(ChunkID chunk_id) {
    return Status(ErrorCode::kChunkNotExist, std::make_unique<std::string>(fmt::format("Index chunk:...
```

[↑ Back to docs](status_impl_cpp_docs.md)

### `clause`

```
    return Status(ErrorCode::kAggNotAllowInWhereClause,
                  std::make_unique<std::string>(fmt::format("Aggregate function: {} isn't allo...
```

[↑ Back to docs](status_impl_cpp_docs.md)

### `code`

```

Status::Status(ErrorCode code, const char *msg) : code_(code) { msg_ = std::make_unique<std::string>(msg); }

```

[↑ Back to docs](status_impl_cpp_docs.md)

### `code_`

```

Status::Status(ErrorCode code, const char *msg) : code_(code) { msg_ = std::make_unique<std::string>(msg); }

```

[↑ Back to docs](status_impl_cpp_docs.md)

### `column`

```

Status Status::InvalidColumnName(const std::string &column_name) {
    return Status(ErrorCode::kInvalidColumnName, std::make_unique<std::string>(fmt...
```

[↑ Back to docs](status_impl_cpp_docs.md)

### `column_idx`

```

Status Status::ColumnNotExist(const ColumnID &column_idx) {
    return Status(ErrorCode::kColumnNotExist, std::make_unique<std::string>(fmt::format("...
```

[↑ Back to docs](status_impl_cpp_docs.md)

### `column_name`

```

Status Status::InvalidColumnName(const std::string &column_name) {
    return Status(ErrorCode::kInvalidColumnName, std::make_unique<std::string>(fmt...
```

[↑ Back to docs](status_impl_cpp_docs.md)

### `column_name_length`

```

Status Status::ExceedColumnNameLength(u64 column_name_length) {
    return Status(ErrorCode::kExceedColumnNameLength,
```

[↑ Back to docs](status_impl_cpp_docs.md)

### `command`

```
Status Status::AdminOnlySupportInMaintenanceMode() {
    return Status(ErrorCode::kAdminOnlySupportInMaintenanceMode, std::make_unique<std::string>("O...
```

[↑ Back to docs](status_impl_cpp_docs.md)

### `complex`

```
    return Status(ErrorCode::kQueryIsTooComplex,
                  std::make_unique<std::string>(fmt::format("Query: {} is too complex with {} AST nod...
```

[↑ Back to docs](status_impl_cpp_docs.md)

### `compliance`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](status_impl_cpp_docs.md)

### `config_name`

```

Status Status::ConfigurationLimitExceed(const std::string &config_name, const std::string &config_value, const std::string &valid_value_range) {
    ...
```

[↑ Back to docs](status_impl_cpp_docs.md)

### `config_value`

```

Status Status::ConfigurationLimitExceed(const std::string &config_name, const std::string &config_value, const std::string &valid_value_range) {
    ...
```

[↑ Back to docs](status_impl_cpp_docs.md)

### `configure`

```
Status Status::EmptyConfigParameter() {
    return Status(ErrorCode::kEmptyConfigParameter, std::make_unique<std::string>("Empty configure parameter."...
```

[↑ Back to docs](status_impl_cpp_docs.md)

### `conflict`

```

Status Status::InvalidConflictType() { return Status(ErrorCode::kInvalidConflictType, std::make_unique<std::string>("invalid conflict type")); }

```

[↑ Back to docs](status_impl_cpp_docs.md)

### `conflict_reason`

```

Status Status::TxnConflict(u64 txn_id, const std::string &conflict_reason) {
    return Status(ErrorCode::kTxnConflict,
```

[↑ Back to docs](status_impl_cpp_docs.md)

### `conflicted`

```
    return Status(ErrorCode::kTxnConflict,
                  std::make_unique<std::string>(fmt::format("Transaction: {} is conflicted, detailed info: ...
```

[↑ Back to docs](status_impl_cpp_docs.md)

### `connect`

```
    return Status(ErrorCode::kClientVersionMismatch,
                  std::make_unique<std::string>(fmt::format("Expected version index: {}, connecti...
```

[↑ Back to docs](status_impl_cpp_docs.md)

### `connecting`

```
    return Status(ErrorCode::kClientVersionMismatch,
                  std::make_unique<std::string>(fmt::format("Expected version index: {}, connecti...
```

[↑ Back to docs](status_impl_cpp_docs.md)

### `connections`

```
Status Status::TooManyConnections(const std::string &detailed_info) {
    return Status(ErrorCode::kTooManyConnections, std::make_unique<std::string>(...
```

[↑ Back to docs](status_impl_cpp_docs.md)

### `const`

```

Status::Status(ErrorCode code, const char *msg) : code_(code) { msg_ = std::make_unique<std::string>(msg); }

```

[↑ Back to docs](status_impl_cpp_docs.md)

### `constant`

```

Status Status::InvalidConstantType() { return Status(ErrorCode::kInvalidConstantType, std::make_unique<std::string>("Invalid constant type.")); }

```

[↑ Back to docs](status_impl_cpp_docs.md)

### `constraint`

```
Status Status::InvalidConstraintType() {
    return Status(ErrorCode::kInvalidConstraintType, std::make_unique<std::string>("Invalid constraint type."...
```

[↑ Back to docs](status_impl_cpp_docs.md)

### `convert`

```
    return Status(ErrorCode::kNotSupportedTypeConversion,
                  std::make_unique<std::string>(fmt::format("Not support to convert {} to {}...
```

[↑ Back to docs](status_impl_cpp_docs.md)

### `copy`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](status_impl_cpp_docs.md)

### `corresponding`

```
        std::make_unique<std::string>(fmt::format(
            "Index: {} isn't supported, you are using a deprecated version of Python SDK. Please in...
```

[↑ Back to docs](status_impl_cpp_docs.md)

### `corrupted`

```
Status Status::FileCorrupted(const std::string &path) {
    return Status(ErrorCode::kFileCorrupted, std::make_unique<std::string>(fmt::format("Catalo...
```

[↑ Back to docs](status_impl_cpp_docs.md)

### `count`

```
Status Status::ColumnCountMismatch(const std::string &detailed_info) {
    return Status(ErrorCode::kColumnCountMismatch, std::make_unique<std::string...
```

[↑ Back to docs](status_impl_cpp_docs.md)

### `created`

```
    return Status(ErrorCode::kDuplicateIndexOnColumn,
                  std::make_unique<std::string>(fmt::format("Index: {} is created on column : {}...
```

[↑ Back to docs](status_impl_cpp_docs.md)

### `current_version`

```

Status Status::MismatchVersion(const std::string &current_version, const std::string &expected_version) {
    return Status(
```

[↑ Back to docs](status_impl_cpp_docs.md)


## D

### `DBNotExist`

```

Status Status::DBNotExist(const std::string &db_name) {
    return Status(ErrorCode::kDBNotExist, std::make_unique<std::string>(fmt::format("Database...
```

[↑ Back to docs](status_impl_cpp_docs.md)

### `Data`

```

Status Status::DataTypeMismatch(const std::string &type1, const std::string &type2) {
    return Status(ErrorCode::kDataTypeMismatch, std::make_uniqu...
```

[↑ Back to docs](status_impl_cpp_docs.md)

### `DataCorrupted`

```

Status Status::DataCorrupted(const std::string &path) {
    return Status(ErrorCode::kDataCorrupted, std::make_unique<std::string>(fmt::format("Data:...
```

[↑ Back to docs](status_impl_cpp_docs.md)

### `DataIOError`

```

Status Status::DataIOError(const std::string &detailed_info) {
    return Status(ErrorCode::kDataIOError, std::make_unique<std::string>(fmt::format("...
```

[↑ Back to docs](status_impl_cpp_docs.md)

### `DataNotExist`

```

Status Status::DataNotExist(const std::string &detailed_info) {
    return Status(ErrorCode::kImportFileFormatError, std::make_unique<std::string>(fm...
```

[↑ Back to docs](status_impl_cpp_docs.md)

### `DataTypeMismatch`

```

Status Status::DataTypeMismatch(const std::string &type1, const std::string &type2) {
    return Status(ErrorCode::kDataTypeMismatch, std::make_uniqu...
```

[↑ Back to docs](status_impl_cpp_docs.md)

### `Database`

```

Status Status::DuplicateDatabase(const std::string &db_name) {
    return Status(ErrorCode::kDuplicateDatabaseName, std::make_unique<std::string>(fmt...
```

[↑ Back to docs](status_impl_cpp_docs.md)

### `DirNotFound`

```

Status Status::DirNotFound(const std::string &path) {
    return Status(ErrorCode::kDirNotFound, std::make_unique<std::string>(fmt::format("Directory...
```

[↑ Back to docs](status_impl_cpp_docs.md)

### `Directory`

```
Status Status::DirNotFound(const std::string &path) {
    return Status(ErrorCode::kDirNotFound, std::make_unique<std::string>(fmt::format("Directory:...
```

[↑ Back to docs](status_impl_cpp_docs.md)

### `Disk`

```
// 5. Insufficient resource or exceed limits
Status Status::DiskFull(const std::string &detailed_info) {
    return Status(ErrorCode::kDiskFull, std::...
```

[↑ Back to docs](status_impl_cpp_docs.md)

### `DiskFull`

```
// 5. Insufficient resource or exceed limits
Status Status::DiskFull(const std::string &detailed_info) {
    return Status(ErrorCode::kDiskFull, std::...
```

[↑ Back to docs](status_impl_cpp_docs.md)

### `DroppingUsingDb`

```

Status Status::DroppingUsingDb(const std::string &db_name) {
    return Status(ErrorCode::kDroppingUsingDb, std::make_unique<std::string>(fmt::format...
```

[↑ Back to docs](status_impl_cpp_docs.md)

### `Duplicate`

```

Status Status::DuplicateUserName(const std::string &user_name) {
    return Status(ErrorCode::kDuplicateUser, std::make_unique<std::string>(fmt::form...
```

[↑ Back to docs](status_impl_cpp_docs.md)

### `DuplicateColumnIndex`

```

Status Status::DuplicateColumnIndex(const std::string &detail) {
    return Status(ErrorCode::kDuplicateColumnIndex, std::make_unique<std::string>(de...
```

[↑ Back to docs](status_impl_cpp_docs.md)

### `DuplicateColumnName`

```

Status Status::DuplicateColumnName(const std::string &column_name) {
    return Status(ErrorCode::kDuplicateColumnName, std::make_unique<std::string>...
```

[↑ Back to docs](status_impl_cpp_docs.md)

### `DuplicateDatabase`

```

Status Status::DuplicateDatabase(const std::string &db_name) {
    return Status(ErrorCode::kDuplicateDatabaseName, std::make_unique<std::string>(fmt...
```

[↑ Back to docs](status_impl_cpp_docs.md)

### `DuplicateEntry`

```

Status Status::DuplicateEntry(const std::string &detail_info) {
    return Status(ErrorCode::kDuplicateEntry, std::make_unique<std::string>(detail_in...
```

[↑ Back to docs](status_impl_cpp_docs.md)

### `DuplicateIndex`

```

Status Status::DuplicateIndex(const std::string &index_name) {
    return Status(ErrorCode::kDuplicateIndexName, std::make_unique<std::string>(fmt::f...
```

[↑ Back to docs](status_impl_cpp_docs.md)

### `DuplicateIndexOnColumn`

```

Status Status::DuplicateIndexOnColumn(const std::string &table_name, const std::string &column_name) {
    return Status(ErrorCode::kDuplicateIndexOn...
```

[↑ Back to docs](status_impl_cpp_docs.md)

### `DuplicateNode`

```
}
Status Status::DuplicateNode(const std::string &node_info) {
    return Status(ErrorCode::kDuplicateNode, std::make_unique<std::string>(fmt::format(...
```

[↑ Back to docs](status_impl_cpp_docs.md)

### `DuplicateTable`

```

Status Status::DuplicateTable(const std::string &table_name) {
    return Status(ErrorCode::kDuplicateTableName, std::make_unique<std::string>(fmt::f...
```

[↑ Back to docs](status_impl_cpp_docs.md)

### `DuplicateUserName`

```

Status Status::DuplicateUserName(const std::string &user_name) {
    return Status(ErrorCode::kDuplicateUser, std::make_unique<std::string>(fmt::form...
```

[↑ Back to docs](status_impl_cpp_docs.md)

### `Duplicated`

```
Status Status::DuplicateColumnName(const std::string &column_name) {
    return Status(ErrorCode::kDuplicateColumnName, std::make_unique<std::string>(...
```

[↑ Back to docs](status_impl_cpp_docs.md)

### `DuplicatedFile`

```

Status Status::DuplicatedFile(const std::string &filename) {
    return Status(ErrorCode::kDuplicatedFile, std::make_unique<std::string>(fmt::format(...
```

[↑ Back to docs](status_impl_cpp_docs.md)

### `data`

```
Status Status::DroppingUsingDb(const std::string &db_name) {
    return Status(ErrorCode::kDroppingUsingDb, std::make_unique<std::string>(fmt::format(...
```

[↑ Back to docs](status_impl_cpp_docs.md)

### `database`

```
Status Status::DroppingUsingDb(const std::string &db_name) {
    return Status(ErrorCode::kDroppingUsingDb, std::make_unique<std::string>(fmt::format(...
```

[↑ Back to docs](status_impl_cpp_docs.md)

### `database_index`

```

Status Status::InvalidDatabaseIndex(u64 database_index, u64 capacity) {
    return Status(ErrorCode::kInvalidDatabaseIndex,
```

[↑ Back to docs](status_impl_cpp_docs.md)

### `db_name`

```

Status Status::InvalidIdentifierName(const std::string &db_name) {
    return Status(ErrorCode::kInvalidIdentifierName, std::make_unique<std::string>...
```

[↑ Back to docs](status_impl_cpp_docs.md)

### `db_name_length`

```

Status Status::ExceedDBNameLength(u64 db_name_length) {
    return Status(ErrorCode::kExceedDBNameLength,
```

[↑ Back to docs](status_impl_cpp_docs.md)

### `default_values`

```

import :default_values;
import :status;
```

[↑ Back to docs](status_impl_cpp_docs.md)

### `define`

```
Status Status::NoColumnDefined(const std::string &table_name) {
    return Status(ErrorCode::kNoColumnDefined, std::make_unique<std::string>(fmt::form...
```

[↑ Back to docs](status_impl_cpp_docs.md)

### `deleted`

```
Status Status::SnapshotAlreadyDeleted(const std::string &snapshot_name) {
    return Status(ErrorCode::kSnapshotAlreadyDeleted, std::make_unique<std::...
```

[↑ Back to docs](status_impl_cpp_docs.md)

### `deprecated`

```
        std::make_unique<std::string>(fmt::format(
            "Index: {} isn't supported, you are using a deprecated version of Python SDK. Please in...
```

[↑ Back to docs](status_impl_cpp_docs.md)

### `detail`

```

Status Status::InvalidConfig(const std::string &detailed_info) {
    return Status(ErrorCode::kInvalidConfig, std::make_unique<std::string>(detailed_...
```

[↑ Back to docs](status_impl_cpp_docs.md)

### `detail_info`

```

Status Status::DuplicateEntry(const std::string &detail_info) {
    return Status(ErrorCode::kDuplicateEntry, std::make_unique<std::string>(detail_in...
```

[↑ Back to docs](status_impl_cpp_docs.md)

### `detailed`

```

Status Status::InvalidConfig(const std::string &detailed_info) {
    return Status(ErrorCode::kInvalidConfig, std::make_unique<std::string>(detailed_...
```

[↑ Back to docs](status_impl_cpp_docs.md)

### `detailed_error`

```

Status Status::InsufficientPrivilege(const std::string &user_name, const std::string &detailed_error) {
    return Status(ErrorCode::kInsufficientPri...
```

[↑ Back to docs](status_impl_cpp_docs.md)

### `detailed_info`

```

Status Status::InvalidConfig(const std::string &detailed_info) {
    return Status(ErrorCode::kInvalidConfig, std::make_unique<std::string>(detailed_...
```

[↑ Back to docs](status_impl_cpp_docs.md)

### `detailed_message`

```

Status Status::TxnWWConflict(const std::string &detailed_message) {
    return Status(ErrorCode::kTxnWWConflict, std::make_unique<std::string>(detail...
```

[↑ Back to docs](status_impl_cpp_docs.md)

### `detailed_reason`

```

Status Status::QueryNotSupported(const std::string &query_text, const std::string &detailed_reason) {
    return Status(ErrorCode::kQueryNotSupported...
```

[↑ Back to docs](status_impl_cpp_docs.md)

### `disable`

```
Status Status::FunctionIsDisable(const std::string &function_name) {
    return Status(ErrorCode::kFunctionIsDisable, std::make_unique<std::string>(fm...
```

[↑ Back to docs](status_impl_cpp_docs.md)

### `distance`

```
Status Status::InvalidKnnDistanceType() {
    return Status(ErrorCode::kInvalidKnnDistanceType, std::make_unique<std::string>("Invalid knn distance ty...
```

[↑ Back to docs](status_impl_cpp_docs.md)

### `distributed`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](status_impl_cpp_docs.md)

### `doesn`

```
Status Status::DBNotExist(const std::string &db_name) {
    return Status(ErrorCode::kDBNotExist, std::make_unique<std::string>(fmt::format("Database:...
```

[↑ Back to docs](status_impl_cpp_docs.md)

### `drop`

```
Status Status::DroppingUsingDb(const std::string &db_name) {
    return Status(ErrorCode::kDroppingUsingDb, std::make_unique<std::string>(fmt::format(...
```

[↑ Back to docs](status_impl_cpp_docs.md)


## E

### `Empty`

```

Status Status::EmptyConfigParameter() {
    return Status(ErrorCode::kEmptyConfigParameter, std::make_unique<std::string>("Empty configure parameter....
```

[↑ Back to docs](status_impl_cpp_docs.md)

### `EmptyColumnName`

```

Status Status::EmptyColumnName() { return Status(ErrorCode::kEmptyColumnName, std::make_unique<std::string>("Empty column name.")); }

```

[↑ Back to docs](status_impl_cpp_docs.md)

### `EmptyConfigParameter`

```

Status Status::EmptyConfigParameter() {
    return Status(ErrorCode::kEmptyConfigParameter, std::make_unique<std::string>("Empty configure parameter....
```

[↑ Back to docs](status_impl_cpp_docs.md)

### `EmptyDBName`

```

Status Status::EmptyDBName() { return Status(ErrorCode::kEmptyDbName, std::make_unique<std::string>("Empty database name.")); }

```

[↑ Back to docs](status_impl_cpp_docs.md)

### `EmptyEntryList`

```

Status Status::EmptyEntryList() { return Status(ErrorCode::kEmptyEntryList, std::make_unique<std::string>("Empty entry list")); }

```

[↑ Back to docs](status_impl_cpp_docs.md)

### `EmptyIndexName`

```

Status Status::EmptyIndexName() { return Status(ErrorCode::kEmptyIndexName, std::make_unique<std::string>("Empty index name.")); }

```

[↑ Back to docs](status_impl_cpp_docs.md)

### `EmptyMemIndex`

```

Status Status::EmptyMemIndex() { return Status(ErrorCode::kEmptyMemIndex, std::make_unique<std::string>("Empty mem index")); }

```

[↑ Back to docs](status_impl_cpp_docs.md)

### `EmptySelectFields`

```

Status Status::EmptySelectFields() { return Status(ErrorCode::kEmptySelectFields, std::make_unique<std::string>("Select fields are empty")); }

```

[↑ Back to docs](status_impl_cpp_docs.md)

### `EmptyTableName`

```

Status Status::EmptyTableName() { return Status(ErrorCode::kEmptyTableName, std::make_unique<std::string>("Empty table name.")); }

```

[↑ Back to docs](status_impl_cpp_docs.md)

### `Error`

```

Status::Status(ErrorCode code, const char *msg) : code_(code) { msg_ = std::make_unique<std::string>(msg); }

```

[↑ Back to docs](status_impl_cpp_docs.md)

### `ErrorCode`

```

Status::Status(ErrorCode code, const char *msg) : code_(code) { msg_ = std::make_unique<std::string>(msg); }

```

[↑ Back to docs](status_impl_cpp_docs.md)

### `ErrorInit`

```

Status Status::ErrorInit(const std::string &detailed_info) { return Status(ErrorCode::kErrorInit, std::make_unique<std::string>(detailed_info)); }

```

[↑ Back to docs](status_impl_cpp_docs.md)

### `ExceedColumnNameLength`

```

Status Status::ExceedColumnNameLength(u64 column_name_length) {
    return Status(ErrorCode::kExceedColumnNameLength,
```

[↑ Back to docs](status_impl_cpp_docs.md)

### `ExceedDBNameLength`

```

Status Status::ExceedDBNameLength(u64 db_name_length) {
    return Status(ErrorCode::kExceedDBNameLength,
```

[↑ Back to docs](status_impl_cpp_docs.md)

### `ExceedIndexNameLength`

```

Status Status::ExceedIndexNameLength(u64 index_name_length) {
    return Status(ErrorCode::kExceedIndexNameLength,
```

[↑ Back to docs](status_impl_cpp_docs.md)

### `ExceedTableNameLength`

```

Status Status::ExceedTableNameLength(u64 table_name_length) {
    return Status(ErrorCode::kExceedTableNameLength,
```

[↑ Back to docs](status_impl_cpp_docs.md)

### `Expect`

```
    return Status(ErrorCode::kClientVersionMismatch,
                  std::make_unique<std::string>(fmt::format("Expected version index: {}, connecti...
```

[↑ Back to docs](status_impl_cpp_docs.md)

### `Expected`

```
    return Status(ErrorCode::kClientVersionMismatch,
                  std::make_unique<std::string>(fmt::format("Expected version index: {}, connecti...
```

[↑ Back to docs](status_impl_cpp_docs.md)

### `either`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](status_impl_cpp_docs.md)

### `else`

```
        msg_->append(msg);
    } else {
        msg_ = std::make_unique<std::string>(msg);
```

[↑ Back to docs](status_impl_cpp_docs.md)

### `embedding`

```
Status Status::InvalidEmbeddingDataType(const std::string &type_str) {
    return Status(ErrorCode::kInvalidEmbeddingDataType, std::make_unique<std::s...
```

[↑ Back to docs](status_impl_cpp_docs.md)

### `empty`

```

Status Status::EmptySelectFields() { return Status(ErrorCode::kEmptySelectFields, std::make_unique<std::string>("Select fields are empty")); }

```

[↑ Back to docs](status_impl_cpp_docs.md)

### `entry`

```
// meta
Status Status::InvalidEntry() { return Status(ErrorCode::kInvalidEntry, std::make_unique<std::string>("Invalid entry")); }

```

[↑ Back to docs](status_impl_cpp_docs.md)

### `error`

```

// 1. Config error
Status Status::InvalidTimeInfo(const std::string &time_info) {
```

[↑ Back to docs](status_impl_cpp_docs.md)

### `error_address`

```

Status Status::InvalidServerAddress(const std::string &error_address) {
    return Status(ErrorCode::kInvalidServerAddress, std::make_unique<std::str...
```

[↑ Back to docs](status_impl_cpp_docs.md)

### `error_msg`

```

Status Status::InvalidJsonFormat(const std::string &error_msg) {
    return Status(ErrorCode::kInvalidJsonFormat, std::make_unique<std::string>(fmt::...
```

[↑ Back to docs](status_impl_cpp_docs.md)

### `errors`

```
Status Status::FunctionArgsError(const std::string &func_name) {
    return Status(ErrorCode::kFunctionArgsError, std::make_unique<std::string>(fmt::f...
```

[↑ Back to docs](status_impl_cpp_docs.md)

### `exceed`

```
    return Status(ErrorCode::kExceedDBNameLength,
                  std::make_unique<std::string>(fmt::format("Given database name length exceeds {}",...
```

[↑ Back to docs](status_impl_cpp_docs.md)

### `exceeds`

```
    return Status(ErrorCode::kExceedDBNameLength,
                  std::make_unique<std::string>(fmt::format("Given database name length exceeds {}",...
```

[↑ Back to docs](status_impl_cpp_docs.md)

### `except`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](status_impl_cpp_docs.md)

### `exist`

```
Status Status::DuplicateUserName(const std::string &user_name) {
    return Status(ErrorCode::kDuplicateUser, std::make_unique<std::string>(fmt::forma...
```

[↑ Back to docs](status_impl_cpp_docs.md)

### `existed`

```
Status Status::DuplicateUserName(const std::string &user_name) {
    return Status(ErrorCode::kDuplicateUser, std::make_unique<std::string>(fmt::forma...
```

[↑ Back to docs](status_impl_cpp_docs.md)

### `exists`

```
Status Status::FTSIndexNotExist(const std::string &table_name) {
    return Status(ErrorCode::kFTSIndexNotExist, std::make_unique<std::string>(fmt::fo...
```

[↑ Back to docs](status_impl_cpp_docs.md)

### `expect_type`

```

Status Status::WrongCheckpointType(const std::string &expect_type, const std::string &actual_type) {
    return Status(ErrorCode::kWrongCheckpointTyp...
```

[↑ Back to docs](status_impl_cpp_docs.md)

### `expected`

```

Status Status::MismatchVersion(const std::string &current_version, const std::string &expected_version) {
    return Status(
```

[↑ Back to docs](status_impl_cpp_docs.md)

### `expected_node_name`

```

Status Status::NodeNameMismatch(const std::string &actual_node_name, const std::string &expected_node_name) {
    return Status(ErrorCode::kNodeNameM...
```

[↑ Back to docs](status_impl_cpp_docs.md)

### `expected_version`

```

Status Status::MismatchVersion(const std::string &current_version, const std::string &expected_version) {
    return Status(
```

[↑ Back to docs](status_impl_cpp_docs.md)

### `expects`

```
Status Status::NameMismatched(const std::string &name_left, const std::string &name_right) {
    return Status(ErrorCode::kNameMismatched, std::make_u...
```

[↑ Back to docs](status_impl_cpp_docs.md)

### `expr_name`

```

Status Status::RecursiveAggregate(const std::string &expr_name) {
    return Status(ErrorCode::kRecursiveAgg, std::make_unique<std::string>(fmt::form...
```

[↑ Back to docs](status_impl_cpp_docs.md)

### `expr_str`

```

Status Status::InvalidFilterExpression(const std::string &expr_str) {
    return Status(ErrorCode::kInvalidFilterExpression,
```

[↑ Back to docs](status_impl_cpp_docs.md)

### `express`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](status_impl_cpp_docs.md)

### `expression`

```
Status Status::RecursiveAggregate(const std::string &expr_name) {
    return Status(ErrorCode::kRecursiveAgg, std::make_unique<std::string>(fmt::forma...
```

[↑ Back to docs](status_impl_cpp_docs.md)


## F

### `FTSIndexNotExist`

```

Status Status::FTSIndexNotExist(const std::string &table_name) {
    return Status(ErrorCode::kFTSIndexNotExist, std::make_unique<std::string>(fmt::f...
```

[↑ Back to docs](status_impl_cpp_docs.md)

### `FailToGetSysInfo`

```

Status Status::FailToGetSysInfo(const std::string &detailed_info) {
    return Status(ErrorCode::kFailToGetSysInfo, std::make_unique<std::string>(det...
```

[↑ Back to docs](status_impl_cpp_docs.md)

### `FailToRunPython`

```

Status Status::FailToRunPython(const std::string &reason) { return Status(ErrorCode::kFailToRunPython, std::make_unique<std::string>(reason)); }

```

[↑ Back to docs](status_impl_cpp_docs.md)

### `FailToStartTxn`

```

Status Status::FailToStartTxn(const std::string &detail) { return Status(ErrorCode::kFailToStartTxn, std::make_unique<std::string>(detail)); }

```

[↑ Back to docs](status_impl_cpp_docs.md)

### `File`

```

Status Status::ImportFileFormatError(const std::string &detailed_info) {
    return Status(ErrorCode::kImportFileFormatError, std::make_unique<std::s...
```

[↑ Back to docs](status_impl_cpp_docs.md)

### `FileCorrupted`

```

Status Status::FileCorrupted(const std::string &path) {
    return Status(ErrorCode::kFileCorrupted, std::make_unique<std::string>(fmt::format("Catal...
```

[↑ Back to docs](status_impl_cpp_docs.md)

### `FileIsOpen`

```

Status Status::FileIsOpen(const std::string &filename) { return Status(ErrorCode::kFileIsOpen, std::make_unique<std::string>(filename)); }

```

[↑ Back to docs](status_impl_cpp_docs.md)

### `FileNotFound`

```

Status Status::FileNotFound(const std::string &path) {
    return Status(ErrorCode::kFileNotFound, std::make_unique<std::string>(fmt::format("File: {...
```

[↑ Back to docs](status_impl_cpp_docs.md)

### `Full`

```
Status Status::FTSIndexNotExist(const std::string &table_name) {
    return Status(ErrorCode::kFTSIndexNotExist, std::make_unique<std::string>(fmt::fo...
```

[↑ Back to docs](status_impl_cpp_docs.md)

### `Function`

```

Status Status::FunctionNotFound(const std::string &function_name) {
    return Status(ErrorCode::kFunctionNotFound, std::make_unique<std::string>(fmt...
```

[↑ Back to docs](status_impl_cpp_docs.md)

### `FunctionArgsError`

```

Status Status::FunctionArgsError(const std::string &func_name) {
    return Status(ErrorCode::kFunctionArgsError, std::make_unique<std::string>(fmt::...
```

[↑ Back to docs](status_impl_cpp_docs.md)

### `FunctionIsDisable`

```

Status Status::FunctionIsDisable(const std::string &function_name) {
    return Status(ErrorCode::kFunctionIsDisable, std::make_unique<std::string>(f...
```

[↑ Back to docs](status_impl_cpp_docs.md)

### `FunctionNotFound`

```

Status Status::FunctionNotFound(const std::string &function_name) {
    return Status(ErrorCode::kFunctionNotFound, std::make_unique<std::string>(fmt...
```

[↑ Back to docs](status_impl_cpp_docs.md)

### `fail`

```
    return Status(ErrorCode::kParseMatchExprFailed,
                  std::make_unique<std::string>(fmt::format("Trying to match: {} on fields: {} fai...
```

[↑ Back to docs](status_impl_cpp_docs.md)

### `failed`

```
    return Status(ErrorCode::kParseMatchExprFailed,
                  std::make_unique<std::string>(fmt::format("Trying to match: {} on fields: {} fai...
```

[↑ Back to docs](status_impl_cpp_docs.md)

### `fault`

```

import :default_values;
import :status;
```

[↑ Back to docs](status_impl_cpp_docs.md)

### `fields`

```

Status Status::EmptySelectFields() { return Status(ErrorCode::kEmptySelectFields, std::make_unique<std::string>("Select fields are empty")); }

```

[↑ Back to docs](status_impl_cpp_docs.md)

### `file`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](status_impl_cpp_docs.md)

### `file_name`

```

Status Status::NoWALEntryFound(const std::string &file_name, i64 index) {
    return Status(ErrorCode::kEmptyEntryList, std::make_unique<std::string>...
```

[↑ Back to docs](status_impl_cpp_docs.md)

### `filename`

```

Status Status::FileIsOpen(const std::string &filename) { return Status(ErrorCode::kFileIsOpen, std::make_unique<std::string>(filename)); }

```

[↑ Back to docs](status_impl_cpp_docs.md)

### `flag`

```

Status Status::InvalidFileFlag(u8 flag) {
    return Status(ErrorCode::kInvalidFileFlag, std::make_unique<std::string>(fmt::format("Invalid open file...
```

[↑ Back to docs](status_impl_cpp_docs.md)

### `fmt`

```
Status Status::InvalidTimeInfo(const std::string &time_info) {
    return Status(ErrorCode::kInvalidTimeInfo, std::make_unique<std::string>(fmt::forma...
```

[↑ Back to docs](status_impl_cpp_docs.md)

### `follower_limit`

```

Status Status::TooManyFollower(u8 follower_limit) {
    return Status(ErrorCode::kTooManyFollower, std::make_unique<std::string>(fmt::format("Too man...
```

[↑ Back to docs](status_impl_cpp_docs.md)

### `followers`

```
Status Status::TooManyFollower(u8 follower_limit) {
    return Status(ErrorCode::kTooManyFollower, std::make_unique<std::string>(fmt::format("Too many...
```

[↑ Back to docs](status_impl_cpp_docs.md)

### `for`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](status_impl_cpp_docs.md)

### `format`

```
Status Status::InvalidTimeInfo(const std::string &time_info) {
    return Status(ErrorCode::kInvalidTimeInfo, std::make_unique<std::string>(fmt::forma...
```

[↑ Back to docs](status_impl_cpp_docs.md)

### `found`

```
Status Status::FunctionNotFound(const std::string &function_name) {
    return Status(ErrorCode::kFunctionNotFound, std::make_unique<std::string>(fmt:...
```

[↑ Back to docs](status_impl_cpp_docs.md)

### `from_type`

```

Status Status::NotSupportedTypeConversion(const std::string &from_type, const std::string &to_type) {
    return Status(ErrorCode::kNotSupportedTypeC...
```

[↑ Back to docs](status_impl_cpp_docs.md)

### `full`

```
Status Status::UnknownFTSFault() {
    return Status(ErrorCode::kUnknownFTSFault, std::make_unique<std::string>(fmt::format("Unknown full text index f...
```

[↑ Back to docs](status_impl_cpp_docs.md)

### `func_name`

```

Status Status::AggNotAllowInWhere(const std::string &func_name) {
    return Status(ErrorCode::kAggNotAllowInWhereClause,
```

[↑ Back to docs](status_impl_cpp_docs.md)

### `function`

```

// Error functions

```

[↑ Back to docs](status_impl_cpp_docs.md)

### `function_name`

```

Status Status::FunctionNotFound(const std::string &function_name) {
    return Status(ErrorCode::kFunctionNotFound, std::make_unique<std::string>(fmt...
```

[↑ Back to docs](status_impl_cpp_docs.md)

### `functions`

```

// Error functions

```

[↑ Back to docs](status_impl_cpp_docs.md)


## G

### `GROUP`

```
                  std::make_unique<std::string>(
                      fmt::format("Column: {} must appear in the GROUP BY clause or be used in an agg...
```

[↑ Back to docs](status_impl_cpp_docs.md)

### `Given`

```
    return Status(ErrorCode::kExceedDBNameLength,
                  std::make_unique<std::string>(fmt::format("Given database name length exceeds {}",...
```

[↑ Back to docs](status_impl_cpp_docs.md)

### `get`

```
void Status::Init(ErrorCode code, const char *msg) {
    if (msg_.get() != nullptr) {
        msg_.reset();
```

[↑ Back to docs](status_impl_cpp_docs.md)

### `given`

```

Status Status::UnsupportedVersionIndex(i64 given_index) {
    return Status(
```

[↑ Back to docs](status_impl_cpp_docs.md)

### `given_index`

```

Status Status::UnsupportedVersionIndex(i64 given_index) {
    return Status(
```

[↑ Back to docs](status_impl_cpp_docs.md)

### `given_version`

```

Status Status::ClientVersionMismatch(const char *expected_version, const char *given_version) {
    return Status(ErrorCode::kClientVersionMismatch,
```

[↑ Back to docs](status_impl_cpp_docs.md)

### `governing`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](status_impl_cpp_docs.md)


## H

### `have`

```
    return Status(ErrorCode::kInsufficientPrivilege,
                  std::make_unique<std::string>(fmt::format("{} do not have permission to {}", us...
```

[↑ Back to docs](status_impl_cpp_docs.md)

### `https`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](status_impl_cpp_docs.md)


## I

### `IOError`

```
// 7. System error
Status Status::IOError(const std::string &detailed_info) {
    return Status(ErrorCode::kIOError, std::make_unique<std::string>(fmt...
```

[↑ Back to docs](status_impl_cpp_docs.md)

### `IOStatus`

```

Status Status::RocksDBError(rocksdb::IOStatus rocksdb_s, const std::string &msg) {
    return Status(ErrorCode::kRocksDBError, std::make_unique<std::...
```

[↑ Back to docs](status_impl_cpp_docs.md)

### `Ignore`

```

Status Status::Ignore() { return Status(ErrorCode::kIgnore); }

```

[↑ Back to docs](status_impl_cpp_docs.md)

### `Import`

```

Status Status::ImportFileFormatError(const std::string &detailed_info) {
    return Status(ErrorCode::kImportFileFormatError, std::make_unique<std::s...
```

[↑ Back to docs](status_impl_cpp_docs.md)

### `ImportFileFormatError`

```

Status Status::ImportFileFormatError(const std::string &detailed_info) {
    return Status(ErrorCode::kImportFileFormatError, std::make_unique<std::s...
```

[↑ Back to docs](status_impl_cpp_docs.md)

### `Inc`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](status_impl_cpp_docs.md)

### `Index`

```

Status Status::InvalidMemIndex(const std::string &invalid_info) {
    return Status(ErrorCode::kInvalidMemIndex, std::make_unique<std::string>(invali...
```

[↑ Back to docs](status_impl_cpp_docs.md)

### `IndexCorrupted`

```

Status Status::IndexCorrupted(const std::string &path) {
    return Status(ErrorCode::kIndexCorrupted, std::make_unique<std::string>(fmt::format("Ind...
```

[↑ Back to docs](status_impl_cpp_docs.md)

### `IndexNotExist`

```

Status Status::IndexNotExist(const std::string &index_name) {
    return Status(ErrorCode::kIndexNotExist, std::make_unique<std::string>(fmt::format(...
```

[↑ Back to docs](status_impl_cpp_docs.md)

### `IndexOnColumn`

```

Status Status::DuplicateIndexOnColumn(const std::string &table_name, const std::string &column_name) {
    return Status(ErrorCode::kDuplicateIndexOn...
```

[↑ Back to docs](status_impl_cpp_docs.md)

### `InfiniFlow`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](status_impl_cpp_docs.md)

### `Infinity`

```

Status Status::InfinityIsStarting() { return Status(ErrorCode::kInfinityIsStarting, std::make_unique<std::string>("Infinity is starting")); }

```

[↑ Back to docs](status_impl_cpp_docs.md)

### `InfinityIsIniting`

```

Status Status::InfinityIsIniting() { return Status(ErrorCode::kInfinityIsIniting, std::make_unique<std::string>("Infinity is initing")); }

```

[↑ Back to docs](status_impl_cpp_docs.md)

### `InfinityIsStarting`

```

Status Status::InfinityIsStarting() { return Status(ErrorCode::kInfinityIsStarting, std::make_unique<std::string>("Infinity is starting")); }

```

[↑ Back to docs](status_impl_cpp_docs.md)

### `Init`

```

void Status::Init(ErrorCode code, const char *msg) {
    if (msg_.get() != nullptr) {
```

[↑ Back to docs](status_impl_cpp_docs.md)

### `Insert`

```

Status Status::InsertWithoutValues() {
    return Status(ErrorCode::kInsertWithoutValues, std::make_unique<std::string>("Insert into table without an...
```

[↑ Back to docs](status_impl_cpp_docs.md)

### `InsertWithoutValues`

```

Status Status::InsertWithoutValues() {
    return Status(ErrorCode::kInsertWithoutValues, std::make_unique<std::string>("Insert into table without an...
```

[↑ Back to docs](status_impl_cpp_docs.md)

### `Insufficient`

```

Status Status::InsufficientPrivilege(const std::string &user_name, const std::string &detailed_error) {
    return Status(ErrorCode::kInsufficientPri...
```

[↑ Back to docs](status_impl_cpp_docs.md)

### `InsufficientPrivilege`

```

Status Status::InsufficientPrivilege(const std::string &user_name, const std::string &detailed_error) {
    return Status(ErrorCode::kInsufficientPri...
```

[↑ Back to docs](status_impl_cpp_docs.md)

### `Invalid`

```
// 1. Config error
Status Status::InvalidTimeInfo(const std::string &time_info) {
    return Status(ErrorCode::kInvalidTimeInfo, std::make_unique<std:...
```

[↑ Back to docs](status_impl_cpp_docs.md)

### `InvalidAnalyzerFile`

```

Status Status::InvalidAnalyzerFile(const std::string &detailed_info) {
    return Status(ErrorCode::kInvalidAnalyzerName, std::make_unique<std::strin...
```

[↑ Back to docs](status_impl_cpp_docs.md)

### `InvalidAnalyzerName`

```

Status Status::InvalidAnalyzerName(const std::string &name) { return Status(ErrorCode::kInvalidAnalyzerName, std::make_unique<std::string>(name)); }

```

[↑ Back to docs](status_impl_cpp_docs.md)

### `InvalidByteSize`

```

Status Status::InvalidByteSize(const std::string &byte_size) {
    return Status(ErrorCode::kInvalidByteSize, std::make_unique<std::string>(fmt::form...
```

[↑ Back to docs](status_impl_cpp_docs.md)

### `InvalidColumnDefinition`

```

Status Status::InvalidColumnDefinition(const std::string &detailed_info) {
    return Status(ErrorCode::kInvalidColumnDefinition, std::make_unique<st...
```

[↑ Back to docs](status_impl_cpp_docs.md)

### `InvalidColumnName`

```

Status Status::InvalidColumnName(const std::string &column_name) {
    return Status(ErrorCode::kInvalidColumnName, std::make_unique<std::string>(fmt...
```

[↑ Back to docs](status_impl_cpp_docs.md)

### `InvalidCommand`

```

Status Status::InvalidCommand(const std::string &detailed_error) {
    return Status(ErrorCode::kInvalidCommand, std::make_unique<std::string>(fmt::f...
```

[↑ Back to docs](status_impl_cpp_docs.md)

### `InvalidConfig`

```

Status Status::InvalidConfig(const std::string &detailed_info) {
    return Status(ErrorCode::kInvalidConfig, std::make_unique<std::string>(detailed_...
```

[↑ Back to docs](status_impl_cpp_docs.md)

### `InvalidConflictType`

```

Status Status::InvalidConflictType() { return Status(ErrorCode::kInvalidConflictType, std::make_unique<std::string>("invalid conflict type")); }

```

[↑ Back to docs](status_impl_cpp_docs.md)

### `InvalidConstantType`

```

Status Status::InvalidConstantType() { return Status(ErrorCode::kInvalidConstantType, std::make_unique<std::string>("Invalid constant type.")); }

```

[↑ Back to docs](status_impl_cpp_docs.md)

### `InvalidConstraintType`

```

Status Status::InvalidConstraintType() {
    return Status(ErrorCode::kInvalidConstraintType, std::make_unique<std::string>("Invalid constraint type....
```

[↑ Back to docs](status_impl_cpp_docs.md)

### `InvalidDataType`

```

Status Status::InvalidDataType() { return Status(ErrorCode::kInvalidDataType, std::make_unique<std::string>("Invalid data type")); }

```

[↑ Back to docs](status_impl_cpp_docs.md)

### `InvalidDatabaseIndex`

```

Status Status::InvalidDatabaseIndex(u64 database_index, u64 capacity) {
    return Status(ErrorCode::kInvalidDatabaseIndex,
```

[↑ Back to docs](status_impl_cpp_docs.md)

### `InvalidEmbeddingDataType`

```

Status Status::InvalidEmbeddingDataType(const std::string &type_str) {
    return Status(ErrorCode::kInvalidEmbeddingDataType, std::make_unique<std::...
```

[↑ Back to docs](status_impl_cpp_docs.md)

### `InvalidEntry`

```
// meta
Status Status::InvalidEntry() { return Status(ErrorCode::kInvalidEntry, std::make_unique<std::string>("Invalid entry")); }

```

[↑ Back to docs](status_impl_cpp_docs.md)

### `InvalidExpression`

```

Status Status::InvalidExpression(const std::string &expr_str) {
    return Status(ErrorCode::kInvalidExpression, std::make_unique<std::string>(expr_s...
```

[↑ Back to docs](status_impl_cpp_docs.md)

### `InvalidFileFlag`

```

Status Status::InvalidFileFlag(u8 flag) {
    return Status(ErrorCode::kInvalidFileFlag, std::make_unique<std::string>(fmt::format("Invalid open file...
```

[↑ Back to docs](status_impl_cpp_docs.md)

### `InvalidFilterExpression`

```

Status Status::InvalidFilterExpression(const std::string &expr_str) {
    return Status(ErrorCode::kInvalidFilterExpression,
```

[↑ Back to docs](status_impl_cpp_docs.md)

### `InvalidIPAddr`

```

Status Status::InvalidIPAddr(const std::string &ip_addr) {
    return Status(ErrorCode::kInvalidIPAddr, std::make_unique<std::string>(fmt::format("In...
```

[↑ Back to docs](status_impl_cpp_docs.md)

### `InvalidIdentifierName`

```

Status Status::InvalidIdentifierName(const std::string &db_name) {
    return Status(ErrorCode::kInvalidIdentifierName, std::make_unique<std::string>...
```

[↑ Back to docs](status_impl_cpp_docs.md)

### `InvalidIndexDefinition`

```

Status Status::InvalidIndexDefinition(const std::string &detailed_info) {
    return Status(ErrorCode::kInvalidIndexDefinition, std::make_unique<std:...
```

[↑ Back to docs](status_impl_cpp_docs.md)

### `InvalidIndexName`

```

Status Status::InvalidIndexName(const std::string &index_name) {
    return Status(ErrorCode::kInvalidIndexName, std::make_unique<std::string>(fmt::f...
```

[↑ Back to docs](status_impl_cpp_docs.md)

### `InvalidIndexParam`

```

Status Status::InvalidIndexParam(const std::string &param_name) {
    return Status(ErrorCode::kInvalidIndexParam, std::make_unique<std::string>(fmt:...
```

[↑ Back to docs](status_impl_cpp_docs.md)

### `InvalidIndexType`

```

Status Status::InvalidIndexType(const std::string &message) {
    if (message.empty()) {
```

[↑ Back to docs](status_impl_cpp_docs.md)

### `InvalidJsonFormat`

```

Status Status::InvalidJsonFormat(const std::string &error_msg) {
    return Status(ErrorCode::kInvalidJsonFormat, std::make_unique<std::string>(fmt::...
```

[↑ Back to docs](status_impl_cpp_docs.md)

### `InvalidKnnDistanceType`

```

Status Status::InvalidKnnDistanceType() {
    return Status(ErrorCode::kInvalidKnnDistanceType, std::make_unique<std::string>("Invalid knn distance t...
```

[↑ Back to docs](status_impl_cpp_docs.md)

### `InvalidLogLevel`

```

Status Status::InvalidLogLevel(const std::string &log_level) {
    return Status(ErrorCode::kInvalidLogLevel, std::make_unique<std::string>(fmt::form...
```

[↑ Back to docs](status_impl_cpp_docs.md)

### `InvalidMemIndex`

```

Status Status::InvalidMemIndex(const std::string &invalid_info) {
    return Status(ErrorCode::kInvalidMemIndex, std::make_unique<std::string>(invali...
```

[↑ Back to docs](status_impl_cpp_docs.md)

### `InvalidNodeRole`

```

Status Status::InvalidNodeRole(const std::string &message) { return Status(ErrorCode::kInvalidNodeRole, std::make_unique<std::string>(message)); }

```

[↑ Back to docs](status_impl_cpp_docs.md)

### `InvalidNodeStatus`

```

Status Status::InvalidNodeStatus(const std::string &message) { return Status(ErrorCode::kInvalidNodeStatus, std::make_unique<std::string>(message)); ...
```

[↑ Back to docs](status_impl_cpp_docs.md)

### `InvalidParameter`

```

Status Status::InvalidParameterValue(const std::string &parameter_name, const std::string &parameter_value, const std::string &recommend_value) {
   ...
```

[↑ Back to docs](status_impl_cpp_docs.md)

### `InvalidParameterValue`

```

Status Status::InvalidParameterValue(const std::string &parameter_name, const std::string &parameter_value, const std::string &recommend_value) {
   ...
```

[↑ Back to docs](status_impl_cpp_docs.md)

### `InvalidParsedExprType`

```

Status Status::InvalidParsedExprType() {
    return Status(ErrorCode::kInvalidParsedExprType, std::make_unique<std::string>("Invalid parsed expressio...
```

[↑ Back to docs](status_impl_cpp_docs.md)

### `InvalidPasswd`

```

Status Status::InvalidPasswd() { return Status(ErrorCode::kInvalidPasswd, std::make_unique<std::string>(fmt::format("Invalid password"))); }

```

[↑ Back to docs](status_impl_cpp_docs.md)

### `InvalidQueryOption`

```

Status Status::InvalidQueryOption(const std::string &detail) {
    return Status(ErrorCode::kUnknown, std::make_unique<std::string>(fmt::format("Inva...
```

[↑ Back to docs](status_impl_cpp_docs.md)

### `InvalidServerAddress`

```

Status Status::InvalidServerAddress(const std::string &error_address) {
    return Status(ErrorCode::kInvalidServerAddress, std::make_unique<std::str...
```

[↑ Back to docs](status_impl_cpp_docs.md)

### `InvalidStorageType`

```

Status Status::InvalidStorageType(const std::string &expected, const std::string &actual) {
    return Status(ErrorCode::kInvalidStorageType,
```

[↑ Back to docs](status_impl_cpp_docs.md)

### `InvalidTableDefinition`

```

Status Status::InvalidTableDefinition(const std::string &detailed_info) {
    return Status(ErrorCode::kInvalidTableDefinition, std::make_unique<std:...
```

[↑ Back to docs](status_impl_cpp_docs.md)

### `InvalidTableIndex`

```

Status Status::InvalidTableIndex(u64 table_index, u64 capacity) {
    return Status(ErrorCode::kInvalidTableIndex,
```

[↑ Back to docs](status_impl_cpp_docs.md)

### `InvalidTableName`

```

Status Status::InvalidTableName(const std::string &table_name) {
    return Status(ErrorCode::kInvalidTableName, std::make_unique<std::string>(fmt::f...
```

[↑ Back to docs](status_impl_cpp_docs.md)

### `InvalidTimeInfo`

```
// 1. Config error
Status Status::InvalidTimeInfo(const std::string &time_info) {
    return Status(ErrorCode::kInvalidTimeInfo, std::make_unique<std:...
```

[↑ Back to docs](status_impl_cpp_docs.md)

### `InvalidTimezone`

```

Status Status::InvalidTimezone(const std::string &timezone) {
    return Status(ErrorCode::kInvalidTimezone, std::make_unique<std::string>(fmt::forma...
```

[↑ Back to docs](status_impl_cpp_docs.md)

### `InvalidUserName`

```
// 3. Syntax error or access rule violation
Status Status::InvalidUserName(const std::string &user_name) {
    return Status(ErrorCode::kInvalidUserna...
```

[↑ Back to docs](status_impl_cpp_docs.md)

### `i64`

```

Status Status::UnsupportedVersionIndex(i64 given_index) {
    return Status(
```

[↑ Back to docs](status_impl_cpp_docs.md)

### `identifier`

```
Status Status::InvalidIdentifierName(const std::string &db_name) {
    return Status(ErrorCode::kInvalidIdentifierName, std::make_unique<std::string>(...
```

[↑ Back to docs](status_impl_cpp_docs.md)

### `impl`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](status_impl_cpp_docs.md)

### `implied`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](status_impl_cpp_docs.md)

### `import`

```

import :default_values;
import :status;
```

[↑ Back to docs](status_impl_cpp_docs.md)

### `index`

```

Status Status::UnsupportedVersionIndex(i64 given_index) {
    return Status(
```

[↑ Back to docs](status_impl_cpp_docs.md)

### `index_name`

```

Status Status::InvalidIndexName(const std::string &index_name) {
    return Status(ErrorCode::kInvalidIndexName, std::make_unique<std::string>(fmt::f...
```

[↑ Back to docs](status_impl_cpp_docs.md)

### `index_name_length`

```

Status Status::ExceedIndexNameLength(u64 index_name_length) {
    return Status(ErrorCode::kExceedIndexNameLength,
```

[↑ Back to docs](status_impl_cpp_docs.md)

### `infinity`

```

module infinity_core:status.impl;

```

[↑ Back to docs](status_impl_cpp_docs.md)

### `infinity_core`

```

module infinity_core:status.impl;

```

[↑ Back to docs](status_impl_cpp_docs.md)

### `info`

```
// 1. Config error
Status Status::InvalidTimeInfo(const std::string &time_info) {
    return Status(ErrorCode::kInvalidTimeInfo, std::make_unique<std:...
```

[↑ Back to docs](status_impl_cpp_docs.md)

### `initing`

```

Status Status::InfinityIsIniting() { return Status(ErrorCode::kInfinityIsIniting, std::make_unique<std::string>("Infinity is initing")); }

```

[↑ Back to docs](status_impl_cpp_docs.md)

### `install`

```
        std::make_unique<std::string>(fmt::format(
            "Index: {} isn't supported, you are using a deprecated version of Python SDK. Please in...
```

[↑ Back to docs](status_impl_cpp_docs.md)

### `intervention`

```

// 6. Operation intervention
Status Status::QueryCancelled(const std::string &query_text) {
```

[↑ Back to docs](status_impl_cpp_docs.md)

### `into`

```
Status Status::InsertWithoutValues() {
    return Status(ErrorCode::kInsertWithoutValues, std::make_unique<std::string>("Insert into table without any...
```

[↑ Back to docs](status_impl_cpp_docs.md)

### `invalid`

```

Status Status::InvalidMemIndex(const std::string &invalid_info) {
    return Status(ErrorCode::kInvalidMemIndex, std::make_unique<std::string>(invali...
```

[↑ Back to docs](status_impl_cpp_docs.md)

### `invalid_info`

```

Status Status::InvalidMemIndex(const std::string &invalid_info) {
    return Status(ErrorCode::kInvalidMemIndex, std::make_unique<std::string>(invali...
```

[↑ Back to docs](status_impl_cpp_docs.md)

### `ip_addr`

```

Status Status::InvalidIPAddr(const std::string &ip_addr) {
    return Status(ErrorCode::kInvalidIPAddr, std::make_unique<std::string>(fmt::format("In...
```

[↑ Back to docs](status_impl_cpp_docs.md)

### `isn`

```
        std::make_unique<std::string>(fmt::format(
            "Index: {} isn't supported, you are using a deprecated version of Python SDK. Please in...
```

[↑ Back to docs](status_impl_cpp_docs.md)


## J

### `json`

```
Status Status::InvalidJsonFormat(const std::string &error_msg) {
    return Status(ErrorCode::kInvalidJsonFormat, std::make_unique<std::string>(fmt::f...
```

[↑ Back to docs](status_impl_cpp_docs.md)


## K

### `KIND`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](status_impl_cpp_docs.md)

### `knn`

```
Status Status::InvalidKnnDistanceType() {
    return Status(ErrorCode::kInvalidKnnDistanceType, std::make_unique<std::string>("Invalid knn distance ty...
```

[↑ Back to docs](status_impl_cpp_docs.md)


## L

### `LICENSE`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](status_impl_cpp_docs.md)

### `Lack`

```

Status Status::LackIndexParam() { return Status(ErrorCode::kLackIndexParam, std::make_unique<std::string>("Lack index parameter")); }

```

[↑ Back to docs](status_impl_cpp_docs.md)

### `LackIndexParam`

```

Status Status::LackIndexParam() { return Status(ErrorCode::kLackIndexParam, std::make_unique<std::string>("Lack index parameter")); }

```

[↑ Back to docs](status_impl_cpp_docs.md)

### `License`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](status_impl_cpp_docs.md)

### `Licensed`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](status_impl_cpp_docs.md)

### `Lock`

```

Status Status::AlreadyLocked(const std::string &detail) { return Status(ErrorCode::kAlreadyLocked, std::make_unique<std::string>(detail)); }

```

[↑ Back to docs](status_impl_cpp_docs.md)

### `LockFileError`

```

Status Status::LockFileError(const std::string &path, const std::string &error_msg) {
    return Status(ErrorCode::kLockFileError, std::make_unique<s...
```

[↑ Back to docs](status_impl_cpp_docs.md)

### `language`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](status_impl_cpp_docs.md)

### `law`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](status_impl_cpp_docs.md)

### `leader`

```

Status Status::CantConnectLeader(const std::string &leader_info) {
    return Status(ErrorCode::kCantConnectLeader, std::make_unique<std::string>(fmt...
```

[↑ Back to docs](status_impl_cpp_docs.md)

### `leader_info`

```

Status Status::CantConnectLeader(const std::string &leader_info) {
    return Status(ErrorCode::kCantConnectLeader, std::make_unique<std::string>(fmt...
```

[↑ Back to docs](status_impl_cpp_docs.md)

### `learner`

```

Status Status::TooManyLearner() { return Status(ErrorCode::kTooManyLearner, std::make_unique<std::string>("Too many learner, limit: 255")); }

```

[↑ Back to docs](status_impl_cpp_docs.md)

### `length`

```

Status Status::ExceedDBNameLength(u64 db_name_length) {
    return Status(ErrorCode::kExceedDBNameLength,
```

[↑ Back to docs](status_impl_cpp_docs.md)

### `level`

```

Status Status::InvalidLogLevel(const std::string &log_level) {
    return Status(ErrorCode::kInvalidLogLevel, std::make_unique<std::string>(fmt::form...
```

[↑ Back to docs](status_impl_cpp_docs.md)

### `licenses`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](status_impl_cpp_docs.md)

### `limit`

```
// See the License for the specific language governing permissions and
// limitations under the License.

```

[↑ Back to docs](status_impl_cpp_docs.md)

### `limitations`

```
// See the License for the specific language governing permissions and
// limitations under the License.

```

[↑ Back to docs](status_impl_cpp_docs.md)

### `limits`

```

// 5. Insufficient resource or exceed limits
Status Status::DiskFull(const std::string &detailed_info) {
```

[↑ Back to docs](status_impl_cpp_docs.md)

### `list`

```

Status Status::EmptyEntryList() { return Status(ErrorCode::kEmptyEntryList, std::make_unique<std::string>("Empty entry list")); }

```

[↑ Back to docs](status_impl_cpp_docs.md)

### `log`

```

Status Status::InvalidLogLevel(const std::string &log_level) {
    return Status(ErrorCode::kInvalidLogLevel, std::make_unique<std::string>(fmt::form...
```

[↑ Back to docs](status_impl_cpp_docs.md)

### `log_level`

```

Status Status::InvalidLogLevel(const std::string &log_level) {
    return Status(ErrorCode::kInvalidLogLevel, std::make_unique<std::string>(fmt::form...
```

[↑ Back to docs](status_impl_cpp_docs.md)

### `login`

```
Status Status::WrongPasswd(const std::string &user_name) {
    return Status(ErrorCode::kWrongPasswd, std::make_unique<std::string>(fmt::format("Inval...
```

[↑ Back to docs](status_impl_cpp_docs.md)

### `long`

```
Status Status::NameTooLong(const std::string &name, const std::string &object_type) {
    return Status(ErrorCode::kNameTooLong, std::make_unique<std:...
```

[↑ Back to docs](status_impl_cpp_docs.md)


## M

### `MAX_IDENTIFIER_NAME_LENGTH`

```
    return Status(ErrorCode::kExceedDBNameLength,
                  std::make_unique<std::string>(fmt::format("Given database name length exceeds {}",...
```

[↑ Back to docs](status_impl_cpp_docs.md)

### `Minio`

```

Status Status::MinioInvalidAccessKey(const std::string &detailed) {
    return Status(ErrorCode::kMinioInvalidAccessKey, std::make_unique<std::string...
```

[↑ Back to docs](status_impl_cpp_docs.md)

### `MinioBucketNotExists`

```

Status Status::MinioBucketNotExists(const std::string &bucket_name) {
    return Status(ErrorCode::kMinioBucketNotExists, std::make_unique<std::strin...
```

[↑ Back to docs](status_impl_cpp_docs.md)

### `MinioInvalidAccessKey`

```

Status Status::MinioInvalidAccessKey(const std::string &detailed) {
    return Status(ErrorCode::kMinioInvalidAccessKey, std::make_unique<std::string...
```

[↑ Back to docs](status_impl_cpp_docs.md)

### `MismatchVersion`

```

Status Status::MismatchVersion(const std::string &current_version, const std::string &expected_version) {
    return Status(
```

[↑ Back to docs](status_impl_cpp_docs.md)

### `MmapFileError`

```

Status Status::MmapFileError(const std::string &detailed_info) {
    return Status(ErrorCode::kMmapFileError, std::make_unique<std::string>(fmt::form...
```

[↑ Back to docs](status_impl_cpp_docs.md)

### `MoveStatus`

```

Status::Status(Status &s) { MoveStatus(s); }

```

[↑ Back to docs](status_impl_cpp_docs.md)

### `MultipleFunctionMatched`

```

Status Status::MultipleFunctionMatched(const std::string &function, const std::string &functions) {
    return Status(ErrorCode::kMultipleFunctionMat...
```

[↑ Back to docs](status_impl_cpp_docs.md)

### `MunmapFileError`

```

Status Status::MunmapFileError(const std::string &detailed_info) {
    return Status(ErrorCode::kMunmapFileError, std::make_unique<std::string>(fmt::...
```

[↑ Back to docs](status_impl_cpp_docs.md)

### `maintenance`

```
Status Status::AdminOnlySupportInMaintenanceMode() {
    return Status(ErrorCode::kAdminOnlySupportInMaintenanceMode, std::make_unique<std::string>("O...
```

[↑ Back to docs](status_impl_cpp_docs.md)

### `make_unique`

```

Status::Status(ErrorCode code, const char *msg) : code_(code) { msg_ = std::make_unique<std::string>(msg); }

```

[↑ Back to docs](status_impl_cpp_docs.md)

### `manager`

```
Status Status::BufferManagerError(const std::string &detailed_info) {
    return Status(ErrorCode::kBufferManagerError, std::make_unique<std::string>(...
```

[↑ Back to docs](status_impl_cpp_docs.md)

### `many`

```
Status Status::TooManyConnections(const std::string &detailed_info) {
    return Status(ErrorCode::kTooManyConnections, std::make_unique<std::string>(...
```

[↑ Back to docs](status_impl_cpp_docs.md)

### `match`

```

Status Status::MismatchVersion(const std::string &current_version, const std::string &expected_version) {
    return Status(
```

[↑ Back to docs](status_impl_cpp_docs.md)

### `matched`

```
    return Status(ErrorCode::kMultipleFunctionMatched,
                  std::make_unique<std::string>(fmt::format("{}: matched multiple functions: {}...
```

[↑ Back to docs](status_impl_cpp_docs.md)

### `matching_text`

```

Status Status::ParseMatchExprFailed(const std::string &fields, const std::string &matching_text) {
    return Status(ErrorCode::kParseMatchExprFailed...
```

[↑ Back to docs](status_impl_cpp_docs.md)

### `may`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](status_impl_cpp_docs.md)

### `mem`

```
Status Status::OutOfMemory(const std::string &detailed_info) {
    return Status(ErrorCode::kOutOfMemory, std::make_unique<std::string>(fmt::format("O...
```

[↑ Back to docs](status_impl_cpp_docs.md)

### `memory`

```
Status Status::OutOfMemory(const std::string &detailed_info) {
    return Status(ErrorCode::kOutOfMemory, std::make_unique<std::string>(fmt::format("O...
```

[↑ Back to docs](status_impl_cpp_docs.md)

### `message`

```

const char *Status::message() const {
    if (msg_.get() != nullptr) {
```

[↑ Back to docs](status_impl_cpp_docs.md)

### `meta`

```

// meta
Status Status::InvalidEntry() { return Status(ErrorCode::kInvalidEntry, std::make_unique<std::string>("Invalid entry")); }
```

[↑ Back to docs](status_impl_cpp_docs.md)

### `mismatch`

```
Status Status::ColumnCountMismatch(const std::string &detailed_info) {
    return Status(ErrorCode::kColumnCountMismatch, std::make_unique<std::string...
```

[↑ Back to docs](status_impl_cpp_docs.md)

### `mmap`

```
Status Status::MmapFileError(const std::string &detailed_info) {
    return Status(ErrorCode::kMmapFileError, std::make_unique<std::string>(fmt::forma...
```

[↑ Back to docs](status_impl_cpp_docs.md)

### `mode`

```
Status Status::AdminOnlySupportInMaintenanceMode() {
    return Status(ErrorCode::kAdminOnlySupportInMaintenanceMode, std::make_unique<std::string>("O...
```

[↑ Back to docs](status_impl_cpp_docs.md)

### `module`

```

module infinity_core:status.impl;

```

[↑ Back to docs](status_impl_cpp_docs.md)

### `move`

```
    code_ = s.code_;
    msg_ = std::move(s.msg_);
}
```

[↑ Back to docs](status_impl_cpp_docs.md)

### `msg`

```

Status::Status(ErrorCode code, const char *msg) : code_(code) { msg_ = std::make_unique<std::string>(msg); }

```

[↑ Back to docs](status_impl_cpp_docs.md)

### `msg_`

```

Status::Status(ErrorCode code, const char *msg) : code_(code) { msg_ = std::make_unique<std::string>(msg); }

```

[↑ Back to docs](status_impl_cpp_docs.md)

### `multiple`

```
    return Status(ErrorCode::kMultipleFunctionMatched,
                  std::make_unique<std::string>(fmt::format("{}: matched multiple functions: {}...
```

[↑ Back to docs](status_impl_cpp_docs.md)

### `munmap`

```
Status Status::MunmapFileError(const std::string &detailed_info) {
    return Status(ErrorCode::kMunmapFileError, std::make_unique<std::string>(fmt::f...
```

[↑ Back to docs](status_impl_cpp_docs.md)

### `must`

```
                  std::make_unique<std::string>(
                      fmt::format("Column: {} must appear in the GROUP BY clause or be used in an agg...
```

[↑ Back to docs](status_impl_cpp_docs.md)


## N

### `NameMismatched`

```

Status Status::NameMismatched(const std::string &name_left, const std::string &name_right) {
    return Status(ErrorCode::kNameMismatched, std::make_...
```

[↑ Back to docs](status_impl_cpp_docs.md)

### `NameTooLong`

```
}
Status Status::NameTooLong(const std::string &name, const std::string &object_type) {
    return Status(ErrorCode::kNameTooLong, std::make_unique<st...
```

[↑ Back to docs](status_impl_cpp_docs.md)

### `NoColumnDefined`

```

Status Status::NoColumnDefined(const std::string &table_name) {
    return Status(ErrorCode::kNoColumnDefined, std::make_unique<std::string>(fmt::for...
```

[↑ Back to docs](status_impl_cpp_docs.md)

### `NoSysVar`

```

Status Status::NoSysVar(const std::string &variable_name) {
    return Status(ErrorCode::kNoSuchSystemVar, std::make_unique<std::string>(fmt::format(...
```

[↑ Back to docs](status_impl_cpp_docs.md)

### `NoUser`

```

Status Status::NoUser(const std::string &user_name) {
    return Status(ErrorCode::kNoSuchUser, std::make_unique<std::string>(fmt::format("No such us...
```

[↑ Back to docs](status_impl_cpp_docs.md)

### `NoWALEntryFound`

```

Status Status::NoWALEntryFound(const std::string &file_name, i64 index) {
    return Status(ErrorCode::kEmptyEntryList, std::make_unique<std::string>...
```

[↑ Back to docs](status_impl_cpp_docs.md)

### `Node`

```

Status Status::NotExistNode(const std::string &node_info) {
    return Status(ErrorCode::kNotExistNode, std::make_unique<std::string>(fmt::format("No...
```

[↑ Back to docs](status_impl_cpp_docs.md)

### `NodeInfoUpdated`

```

Status Status::NodeInfoUpdated(const std::string &message) { return Status(ErrorCode::kNodeInfoUpdated, std::make_unique<std::string>(message)); }

```

[↑ Back to docs](status_impl_cpp_docs.md)

### `NodeNameMismatch`

```

Status Status::NodeNameMismatch(const std::string &actual_node_name, const std::string &expected_node_name) {
    return Status(ErrorCode::kNodeNameM...
```

[↑ Back to docs](status_impl_cpp_docs.md)

### `Not`

```

Status Status::NotSupportInMaintenanceMode() {
    return Status(ErrorCode::kAdminOnlySupportInMaintenanceMode, std::make_unique<std::string>("Not su...
```

[↑ Back to docs](status_impl_cpp_docs.md)

### `NotExistNode`

```

Status Status::NotExistNode(const std::string &node_info) {
    return Status(ErrorCode::kNotExistNode, std::make_unique<std::string>(fmt::format("No...
```

[↑ Back to docs](status_impl_cpp_docs.md)

### `NotFound`

```

Status Status::FunctionNotFound(const std::string &function_name) {
    return Status(ErrorCode::kFunctionNotFound, std::make_unique<std::string>(fmt...
```

[↑ Back to docs](status_impl_cpp_docs.md)

### `NotFoundEntry`

```

Status Status::NotFoundEntry() { return Status(ErrorCode::kNotFoundEntry, std::make_unique<std::string>("Not found entry")); }

```

[↑ Back to docs](status_impl_cpp_docs.md)

### `NotLocked`

```

Status Status::NotLocked(const std::string &detail) { return Status(ErrorCode::kNotLocked, std::make_unique<std::string>(detail)); }

```

[↑ Back to docs](status_impl_cpp_docs.md)

### `NotRegistered`

```

Status Status::NotRegistered(const std::string &node_info) {
    return Status(ErrorCode::kNotRegistered, std::make_unique<std::string>(fmt::format("...
```

[↑ Back to docs](status_impl_cpp_docs.md)

### `NotSupport`

```

Status Status::NotSupportInMaintenanceMode() {
    return Status(ErrorCode::kAdminOnlySupportInMaintenanceMode, std::make_unique<std::string>("Not su...
```

[↑ Back to docs](status_impl_cpp_docs.md)

### `NotSupportInMaintenanceMode`

```

Status Status::NotSupportInMaintenanceMode() {
    return Status(ErrorCode::kAdminOnlySupportInMaintenanceMode, std::make_unique<std::string>("Not su...
```

[↑ Back to docs](status_impl_cpp_docs.md)

### `NotSupportedAnalyzer`

```

Status Status::NotSupportedAnalyzer(const std::string &name) {
    return Status(ErrorCode::kNotSupportedAnalyzer, std::make_unique<std::string>(fmt:...
```

[↑ Back to docs](status_impl_cpp_docs.md)

### `NotSupportedTypeConversion`

```

Status Status::NotSupportedTypeConversion(const std::string &from_type, const std::string &to_type) {
    return Status(ErrorCode::kNotSupportedTypeC...
```

[↑ Back to docs](status_impl_cpp_docs.md)

### `name`

```

namespace infinity {

```

[↑ Back to docs](status_impl_cpp_docs.md)

### `name_left`

```

Status Status::NameMismatched(const std::string &name_left, const std::string &name_right) {
    return Status(ErrorCode::kNameMismatched, std::make_...
```

[↑ Back to docs](status_impl_cpp_docs.md)

### `name_right`

```

Status Status::NameMismatched(const std::string &name_left, const std::string &name_right) {
    return Status(ErrorCode::kNameMismatched, std::make_...
```

[↑ Back to docs](status_impl_cpp_docs.md)

### `namespace`

```

namespace infinity {

```

[↑ Back to docs](status_impl_cpp_docs.md)

### `node`

```

Status Status::QueryTooBig(const std::string &query_text, u64 ast_node) {
    return Status(ErrorCode::kQueryIsTooComplex,
```

[↑ Back to docs](status_impl_cpp_docs.md)

### `node_info`

```

Status Status::NotExistNode(const std::string &node_info) {
    return Status(ErrorCode::kNotExistNode, std::make_unique<std::string>(fmt::format("No...
```

[↑ Back to docs](status_impl_cpp_docs.md)

### `nodes`

```
    return Status(ErrorCode::kQueryIsTooComplex,
                  std::make_unique<std::string>(fmt::format("Query: {} is too complex with {} AST nod...
```

[↑ Back to docs](status_impl_cpp_docs.md)

### `noexcept`

```

Status::Status(Status &&s) noexcept { MoveStatus(s); }

```

[↑ Back to docs](status_impl_cpp_docs.md)

### `not`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](status_impl_cpp_docs.md)

### `nullptr`

```
void Status::Init(ErrorCode code, const char *msg) {
    if (msg_.get() != nullptr) {
        msg_.reset();
```

[↑ Back to docs](status_impl_cpp_docs.md)


## O

### `Only`

```

Status Status::AdminOnlySupportInMaintenanceMode() {
    return Status(ErrorCode::kAdminOnlySupportInMaintenanceMode, std::make_unique<std::string>("...
```

[↑ Back to docs](status_impl_cpp_docs.md)

### `Operation`

```

// 6. Operation intervention
Status Status::QueryCancelled(const std::string &query_text) {
```

[↑ Back to docs](status_impl_cpp_docs.md)

### `Out`

```

Status Status::OutOfMemory(const std::string &detailed_info) {
    return Status(ErrorCode::kOutOfMemory, std::make_unique<std::string>(fmt::format("...
```

[↑ Back to docs](status_impl_cpp_docs.md)

### `OutOfMemory`

```

Status Status::OutOfMemory(const std::string &detailed_info) {
    return Status(ErrorCode::kOutOfMemory, std::make_unique<std::string>(fmt::format("...
```

[↑ Back to docs](status_impl_cpp_docs.md)

### `object_type`

```
}
Status Status::NameTooLong(const std::string &name, const std::string &object_type) {
    return Status(ErrorCode::kNameTooLong, std::make_unique<st...
```

[↑ Back to docs](status_impl_cpp_docs.md)

### `obtain`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](status_impl_cpp_docs.md)

### `only`

```
Status Status::ReadOnlySysVar(const std::string &sys_var) {
    return Status(ErrorCode::kSystemVarReadOnly, std::make_unique<std::string>(fmt::format...
```

[↑ Back to docs](status_impl_cpp_docs.md)

### `open`

```
Status Status::InvalidFileFlag(u8 flag) {
    return Status(ErrorCode::kInvalidFileFlag, std::make_unique<std::string>(fmt::format("Invalid open file ...
```

[↑ Back to docs](status_impl_cpp_docs.md)

### `operator`

```

Status &Status::operator=(Status &s) noexcept {
    MoveStatus(s);
```

[↑ Back to docs](status_impl_cpp_docs.md)

### `option`

```
Status Status::InvalidQueryOption(const std::string &detail) {
    return Status(ErrorCode::kUnknown, std::make_unique<std::string>(fmt::format("Inval...
```

[↑ Back to docs](status_impl_cpp_docs.md)

### `org`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](status_impl_cpp_docs.md)


## P

### `ParseMatchExprFailed`

```

Status Status::ParseMatchExprFailed(const std::string &fields, const std::string &matching_text) {
    return Status(ErrorCode::kParseMatchExprFailed...
```

[↑ Back to docs](status_impl_cpp_docs.md)

### `Parser`

```

Status Status::ParserError(const std::string &detailed_info) {
    return Status(ErrorCode::kParserError, std::make_unique<std::string>(fmt::format("...
```

[↑ Back to docs](status_impl_cpp_docs.md)

### `ParserError`

```

Status Status::ParserError(const std::string &detailed_info) {
    return Status(ErrorCode::kParserError, std::make_unique<std::string>(fmt::format("...
```

[↑ Back to docs](status_impl_cpp_docs.md)

### `Please`

```
        std::make_unique<std::string>(fmt::format(
            "Index: {} isn't supported, you are using a deprecated version of Python SDK. Please in...
```

[↑ Back to docs](status_impl_cpp_docs.md)

### `Python`

```
        std::make_unique<std::string>(fmt::format(
            "Index: {} isn't supported, you are using a deprecated version of Python SDK. Please in...
```

[↑ Back to docs](status_impl_cpp_docs.md)

### `param_name`

```

Status Status::InvalidIndexParam(const std::string &param_name) {
    return Status(ErrorCode::kInvalidIndexParam, std::make_unique<std::string>(fmt:...
```

[↑ Back to docs](status_impl_cpp_docs.md)

### `parameter`

```
Status Status::EmptyConfigParameter() {
    return Status(ErrorCode::kEmptyConfigParameter, std::make_unique<std::string>("Empty configure parameter."...
```

[↑ Back to docs](status_impl_cpp_docs.md)

### `parameter_name`

```

Status Status::InvalidParameterValue(const std::string &parameter_name, const std::string &parameter_value, const std::string &recommend_value) {
   ...
```

[↑ Back to docs](status_impl_cpp_docs.md)

### `parameter_value`

```

Status Status::InvalidParameterValue(const std::string &parameter_name, const std::string &parameter_value, const std::string &recommend_value) {
   ...
```

[↑ Back to docs](status_impl_cpp_docs.md)

### `parameters`

```
    return Status(ErrorCode::kDuplicateIndexOnColumn,
                  std::make_unique<std::string>(fmt::format("Index: {} is created on column : {}...
```

[↑ Back to docs](status_impl_cpp_docs.md)

### `parsed`

```
Status Status::InvalidParsedExprType() {
    return Status(ErrorCode::kInvalidParsedExprType, std::make_unique<std::string>("Invalid parsed expression...
```

[↑ Back to docs](status_impl_cpp_docs.md)

### `password`

```
Status Status::WrongPasswd(const std::string &user_name) {
    return Status(ErrorCode::kWrongPasswd, std::make_unique<std::string>(fmt::format("Inval...
```

[↑ Back to docs](status_impl_cpp_docs.md)

### `path`

```
Status Status::InvalidAnalyzerFile(const std::string &detailed_info) {
    return Status(ErrorCode::kInvalidAnalyzerName, std::make_unique<std::string...
```

[↑ Back to docs](status_impl_cpp_docs.md)

### `permission`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](status_impl_cpp_docs.md)

### `permissions`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](status_impl_cpp_docs.md)

### `port`

```

import :default_values;
import :status;
```

[↑ Back to docs](status_impl_cpp_docs.md)


## Q

### `Query`

```

Status Status::InvalidQueryOption(const std::string &detail) {
    return Status(ErrorCode::kUnknown, std::make_unique<std::string>(fmt::format("Inva...
```

[↑ Back to docs](status_impl_cpp_docs.md)

### `QueryCancelled`

```
// 6. Operation intervention
Status Status::QueryCancelled(const std::string &query_text) {
    return Status(ErrorCode::kQueryCancelled, std::make_un...
```

[↑ Back to docs](status_impl_cpp_docs.md)

### `QueryNotSupported`

```

Status Status::QueryNotSupported(const std::string &query_text, const std::string &detailed_reason) {
    return Status(ErrorCode::kQueryNotSupported...
```

[↑ Back to docs](status_impl_cpp_docs.md)

### `QueryTooBig`

```

Status Status::QueryTooBig(const std::string &query_text, u64 ast_node) {
    return Status(ErrorCode::kQueryIsTooComplex,
```

[↑ Back to docs](status_impl_cpp_docs.md)

### `query`

```
Status Status::InvalidQueryOption(const std::string &detail) {
    return Status(ErrorCode::kUnknown, std::make_unique<std::string>(fmt::format("Inval...
```

[↑ Back to docs](status_impl_cpp_docs.md)

### `query_text`

```

Status Status::QueryTooBig(const std::string &query_text, u64 ast_node) {
    return Status(ErrorCode::kQueryIsTooComplex,
```

[↑ Back to docs](status_impl_cpp_docs.md)


## R

### `ReadOnlySysVar`

```

Status Status::ReadOnlySysVar(const std::string &sys_var) {
    return Status(ErrorCode::kSystemVarReadOnly, std::make_unique<std::string>(fmt::forma...
```

[↑ Back to docs](status_impl_cpp_docs.md)

### `Recommended`

```
        ErrorCode::kInvalidParameterValue,
        std::make_unique<std::string>(fmt::format("{}: {} is invalid, Recommended value: {}", parameter_nam...
```

[↑ Back to docs](status_impl_cpp_docs.md)

### `RecursiveAggregate`

```

Status Status::RecursiveAggregate(const std::string &expr_name) {
    return Status(ErrorCode::kRecursiveAgg, std::make_unique<std::string>(fmt::form...
```

[↑ Back to docs](status_impl_cpp_docs.md)

### `ReservedName`

```

Status Status::ReservedName(const std::string &name) {
    return Status(ErrorCode::kReservedName, std::make_unique<std::string>(fmt::format("{} is a...
```

[↑ Back to docs](status_impl_cpp_docs.md)

### `RocksDBError`

```

Status Status::RocksDBError(rocksdb::Status rocksdb_s, const std::string &msg) {
    return Status(ErrorCode::kRocksDBError, std::make_unique<std::st...
```

[↑ Back to docs](status_impl_cpp_docs.md)

### `range`

```

Status Status::SetInvalidVarValue(const std::string &variable_name, const std::string &valid_value_range) {
    return Status(ErrorCode::kInvalidSyst...
```

[↑ Back to docs](status_impl_cpp_docs.md)

### `read`

```
Status Status::DuplicateUserName(const std::string &user_name) {
    return Status(ErrorCode::kDuplicateUser, std::make_unique<std::string>(fmt::forma...
```

[↑ Back to docs](status_impl_cpp_docs.md)

### `reason`

```
// 4. TXN fail
Status Status::TxnRollback(u64 txn_id, const std::string &rollback_reason) {
    return Status(ErrorCode::kTxnRollback, std::make_uniqu...
```

[↑ Back to docs](status_impl_cpp_docs.md)

### `recommend_value`

```

Status Status::InvalidParameterValue(const std::string &parameter_name, const std::string &parameter_value, const std::string &recommend_value) {
   ...
```

[↑ Back to docs](status_impl_cpp_docs.md)

### `registered`

```
Status Status::NotRegistered(const std::string &node_info) {
    return Status(ErrorCode::kNotRegistered, std::make_unique<std::string>(fmt::format("N...
```

[↑ Back to docs](status_impl_cpp_docs.md)

### `required`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](status_impl_cpp_docs.md)

### `reserved`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](status_impl_cpp_docs.md)

### `reset`

```
    if (msg_.get() != nullptr) {
        msg_.reset();
    }
```

[↑ Back to docs](status_impl_cpp_docs.md)

### `resource`

```

// 5. Insufficient resource or exceed limits
Status Status::DiskFull(const std::string &detailed_info) {
```

[↑ Back to docs](status_impl_cpp_docs.md)

### `return`

```
    MoveStatus(s);
    return *this;
}
```

[↑ Back to docs](status_impl_cpp_docs.md)


## S

### `SDK`

```
        std::make_unique<std::string>(fmt::format(
            "Index: {} isn't supported, you are using a deprecated version of Python SDK. Please in...
```

[↑ Back to docs](status_impl_cpp_docs.md)

### `See`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](status_impl_cpp_docs.md)

### `Segment`

```

Status Status::SegmentNotExist(SegmentID segment_id) {
    return Status(ErrorCode::kSegmentNotExist, std::make_unique<std::string>(fmt::format("Segm...
```

[↑ Back to docs](status_impl_cpp_docs.md)

### `SegmentID`

```

Status Status::SegmentNotExist(SegmentID segment_id) {
    return Status(ErrorCode::kSegmentNotExist, std::make_unique<std::string>(fmt::format("Segm...
```

[↑ Back to docs](status_impl_cpp_docs.md)

### `SegmentNotExist`

```

Status Status::SegmentNotExist(SegmentID segment_id) {
    return Status(ErrorCode::kSegmentNotExist, std::make_unique<std::string>(fmt::format("Segm...
```

[↑ Back to docs](status_impl_cpp_docs.md)

### `Select`

```

Status Status::ColumnInSelectNotInGroupBy(const std::string &column_name) {
    return Status(ErrorCode::kColumnInSelectNotInGroupBy,
```

[↑ Back to docs](status_impl_cpp_docs.md)

### `Session`

```

Status Status::SessionNotFound(i64 session_id) {
    return Status(ErrorCode::kSessionNotFound, std::make_unique<std::string>(fmt::format("Session id...
```

[↑ Back to docs](status_impl_cpp_docs.md)

### `SessionNotFound`

```

Status Status::SessionNotFound(i64 session_id) {
    return Status(ErrorCode::kSessionNotFound, std::make_unique<std::string>(fmt::format("Session id...
```

[↑ Back to docs](status_impl_cpp_docs.md)

### `Set`

```

Status Status::SetInvalidVarValue(const std::string &variable_name, const std::string &valid_value_range) {
    return Status(ErrorCode::kInvalidSyst...
```

[↑ Back to docs](status_impl_cpp_docs.md)

### `SetInvalidVarValue`

```

Status Status::SetInvalidVarValue(const std::string &variable_name, const std::string &valid_value_range) {
    return Status(ErrorCode::kInvalidSyst...
```

[↑ Back to docs](status_impl_cpp_docs.md)

### `Snapshot`

```

Status Status::SnapshotAlreadyExists(const std::string &snapshot_name) {
    return Status(ErrorCode::kSnapshotAlreadyExists, std::make_unique<std::s...
```

[↑ Back to docs](status_impl_cpp_docs.md)

### `SnapshotAlreadyDeleted`

```

Status Status::SnapshotAlreadyDeleted(const std::string &snapshot_name) {
    return Status(ErrorCode::kSnapshotAlreadyDeleted, std::make_unique<std:...
```

[↑ Back to docs](status_impl_cpp_docs.md)

### `SnapshotAlreadyExists`

```

Status Status::SnapshotAlreadyExists(const std::string &snapshot_name) {
    return Status(ErrorCode::kSnapshotAlreadyExists, std::make_unique<std::s...
```

[↑ Back to docs](status_impl_cpp_docs.md)

### `SpecialFunctionNotFound`

```

Status Status::SpecialFunctionNotFound() { return Status(ErrorCode::kSpecialFunctionNotFound); }

```

[↑ Back to docs](status_impl_cpp_docs.md)

### `Status`

```

Status::Status(ErrorCode code, const char *msg) : code_(code) { msg_ = std::make_unique<std::string>(msg); }

```

[↑ Back to docs](status_impl_cpp_docs.md)

### `Syntax`

```

// 3. Syntax error or access rule violation
Status Status::InvalidUserName(const std::string &user_name) {
```

[↑ Back to docs](status_impl_cpp_docs.md)

### `SyntaxError`

```

Status Status::SyntaxError(const std::string &detailed_info) {
    return Status(ErrorCode::kSyntaxError, std::make_unique<std::string>(fmt::format("...
```

[↑ Back to docs](status_impl_cpp_docs.md)

### `System`

```
Status Status::NoSysVar(const std::string &variable_name) {
    return Status(ErrorCode::kNoSuchSystemVar, std::make_unique<std::string>(fmt::format("...
```

[↑ Back to docs](status_impl_cpp_docs.md)


## T

### `TXN`

```

// 4. TXN fail
Status Status::TxnRollback(u64 txn_id, const std::string &rollback_reason) {
```

[↑ Back to docs](status_impl_cpp_docs.md)

### `Table`

```

Status Status::InvalidTableName(const std::string &table_name) {
    return Status(ErrorCode::kInvalidTableName, std::make_unique<std::string>(fmt::f...
```

[↑ Back to docs](status_impl_cpp_docs.md)

### `TableIsUsing`

```

Status Status::TableIsUsing(const std::string &detail) { return Status(ErrorCode::kTableIsUsing, std::make_unique<std::string>(detail)); }

```

[↑ Back to docs](status_impl_cpp_docs.md)

### `TableNotExist`

```

Status Status::TableNotExist(const std::string &table_name) {
    return Status(ErrorCode::kTableNotExist, std::make_unique<std::string>(fmt::format(...
```

[↑ Back to docs](status_impl_cpp_docs.md)

### `ToString`

```
Status Status::RocksDBError(rocksdb::Status rocksdb_s, const std::string &msg) {
    return Status(ErrorCode::kRocksDBError, std::make_unique<std::str...
```

[↑ Back to docs](status_impl_cpp_docs.md)

### `Too`

```
}
Status Status::NameTooLong(const std::string &name, const std::string &object_type) {
    return Status(ErrorCode::kNameTooLong, std::make_unique<st...
```

[↑ Back to docs](status_impl_cpp_docs.md)

### `TooManyConnections`

```

Status Status::TooManyConnections(const std::string &detailed_info) {
    return Status(ErrorCode::kTooManyConnections, std::make_unique<std::string>...
```

[↑ Back to docs](status_impl_cpp_docs.md)

### `TooManyFollower`

```

Status Status::TooManyFollower(u8 follower_limit) {
    return Status(ErrorCode::kTooManyFollower, std::make_unique<std::string>(fmt::format("Too man...
```

[↑ Back to docs](status_impl_cpp_docs.md)

### `TooManyLearner`

```

Status Status::TooManyLearner() { return Status(ErrorCode::kTooManyLearner, std::make_unique<std::string>("Too many learner, limit: 255")); }

```

[↑ Back to docs](status_impl_cpp_docs.md)

### `Transaction`

```

Status Status::TransactionNotFound(TransactionID txn_id) {
    return Status(ErrorCode::kTransactionNotFound, std::make_unique<std::string>(fmt::form...
```

[↑ Back to docs](status_impl_cpp_docs.md)

### `TransactionID`

```

Status Status::TransactionNotFound(TransactionID txn_id) {
    return Status(ErrorCode::kTransactionNotFound, std::make_unique<std::string>(fmt::form...
```

[↑ Back to docs](status_impl_cpp_docs.md)

### `TransactionNotFound`

```

Status Status::TransactionNotFound(TransactionID txn_id) {
    return Status(ErrorCode::kTransactionNotFound, std::make_unique<std::string>(fmt::form...
```

[↑ Back to docs](status_impl_cpp_docs.md)

### `Try`

```
Status Status::NoColumnDefined(const std::string &table_name) {
    return Status(ErrorCode::kNoColumnDefined, std::make_unique<std::string>(fmt::form...
```

[↑ Back to docs](status_impl_cpp_docs.md)

### `Trying`

```
    return Status(ErrorCode::kParseMatchExprFailed,
                  std::make_unique<std::string>(fmt::format("Trying to match: {} on fields: {} fai...
```

[↑ Back to docs](status_impl_cpp_docs.md)

### `TxnConflict`

```

Status Status::TxnConflict(u64 txn_id, const std::string &conflict_reason) {
    return Status(ErrorCode::kTxnConflict,
```

[↑ Back to docs](status_impl_cpp_docs.md)

### `TxnConflictNoRetry`

```

Status Status::TxnConflictNoRetry(u64 txn_id, const std::string &conflict_reason) {
    return Status(ErrorCode::kTxnConflictNoRetry,
```

[↑ Back to docs](status_impl_cpp_docs.md)

### `TxnRWConflict`

```

Status Status::TxnRWConflict(const std::string &detailed_message) {
    return Status(ErrorCode::kTxnRWConflict, std::make_unique<std::string>(detail...
```

[↑ Back to docs](status_impl_cpp_docs.md)

### `TxnRollback`

```
// 4. TXN fail
Status Status::TxnRollback(u64 txn_id, const std::string &rollback_reason) {
    return Status(ErrorCode::kTxnRollback, std::make_uniqu...
```

[↑ Back to docs](status_impl_cpp_docs.md)

### `TxnWWConflict`

```

Status Status::TxnWWConflict(const std::string &detailed_message) {
    return Status(ErrorCode::kTxnWWConflict, std::make_unique<std::string>(detail...
```

[↑ Back to docs](status_impl_cpp_docs.md)


## U

### `Unexpected`

```

Status Status::UnexpectedError(const std::string &detailed_info) {
    return Status(ErrorCode::kUnexpectedError, std::make_unique<std::string>(fmt::...
```

[↑ Back to docs](status_impl_cpp_docs.md)

### `UnexpectedError`

```

Status Status::UnexpectedError(const std::string &detailed_info) {
    return Status(ErrorCode::kUnexpectedError, std::make_unique<std::string>(fmt::...
```

[↑ Back to docs](status_impl_cpp_docs.md)

### `Unknown`

```

Status Status::UnknownFTSFault() {
    return Status(ErrorCode::kUnknownFTSFault, std::make_unique<std::string>(fmt::format("Unknown full text index ...
```

[↑ Back to docs](status_impl_cpp_docs.md)

### `UnknownFTSFault`

```

Status Status::UnknownFTSFault() {
    return Status(ErrorCode::kUnknownFTSFault, std::make_unique<std::string>(fmt::format("Unknown full text index ...
```

[↑ Back to docs](status_impl_cpp_docs.md)

### `Unless`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](status_impl_cpp_docs.md)

### `UnsupportedVersionIndex`

```

Status Status::UnsupportedVersionIndex(i64 given_index) {
    return Status(
```

[↑ Back to docs](status_impl_cpp_docs.md)

### `User`

```
// 3. Syntax error or access rule violation
Status Status::InvalidUserName(const std::string &user_name) {
    return Status(ErrorCode::kInvalidUserna...
```

[↑ Back to docs](status_impl_cpp_docs.md)


## V

### `Version`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](status_impl_cpp_docs.md)


## W

### `WAL`

```

Status Status::NoWALEntryFound(const std::string &file_name, i64 index) {
    return Status(ErrorCode::kEmptyEntryList, std::make_unique<std::string>...
```

[↑ Back to docs](status_impl_cpp_docs.md)

### `WARRANTIES`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](status_impl_cpp_docs.md)

### `WITHOUT`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](status_impl_cpp_docs.md)

### `WrongCheckpointType`

```

Status Status::WrongCheckpointType(const std::string &expect_type, const std::string &actual_type) {
    return Status(ErrorCode::kWrongCheckpointTyp...
```

[↑ Back to docs](status_impl_cpp_docs.md)

### `WrongPasswd`

```
// 2. Auth error
Status Status::WrongPasswd(const std::string &user_name) {
    return Status(ErrorCode::kWrongPasswd, std::make_unique<std::string>(f...
```

[↑ Back to docs](status_impl_cpp_docs.md)


## Y

### `You`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](status_impl_cpp_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
