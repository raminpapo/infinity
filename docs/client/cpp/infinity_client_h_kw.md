# Keywords Index: infinity_client.h

**Source:** `client/cpp/infinity_client.h`
**Total Keywords:** 182

---


## A

### `ANY`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](infinity_client_h_docs.md)

### `All`

```
// Copyright(C) 2024 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](infinity_client_h_docs.md)

### `Apache`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](infinity_client_h_docs.md)

### `Auth`

```

    // 2. Auth error
    kWrongPasswd = 2001,
```

[↑ Back to docs](infinity_client_h_docs.md)

### `access`

```

    // 3. syntax error or access rule violation
    kInvalidUsername = 3001,
```

[↑ Back to docs](infinity_client_h_docs.md)

### `agreed`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](infinity_client_h_docs.md)

### `and`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](infinity_client_h_docs.md)

### `apache`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](infinity_client_h_docs.md)

### `applicable`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](infinity_client_h_docs.md)


## B

### `BASIS`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](infinity_client_h_docs.md)

### `block`

```
    /// Show Segment
    /// Show blocks
    /// Show block
```

[↑ Back to docs](infinity_client_h_docs.md)

### `blocks`

```
    /// Show Segment
    /// Show blocks
    /// Show block
```

[↑ Back to docs](infinity_client_h_docs.md)

### `bool`

```
    inline static ClientStatus OK() { return {ClientErrorCode::kOk, {}}; }
    inline bool IsOK() { return error_code_ == ClientErrorCode::kOk; }
    ...
```

[↑ Back to docs](infinity_client_h_docs.md)


## C

### `CONDITIONS`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](infinity_client_h_docs.md)

### `Client`

```

enum ClientErrorCode : int64_t {

```

[↑ Back to docs](infinity_client_h_docs.md)

### `ClientErrorCode`

```

enum ClientErrorCode : int64_t {

```

[↑ Back to docs](infinity_client_h_docs.md)

### `ClientStatus`

```

struct ClientStatus {
    inline static ClientStatus OK() { return {ClientErrorCode::kOk, {}}; }
```

[↑ Back to docs](infinity_client_h_docs.md)

### `ColumnDefinition`

```
    kInvalidIndexName = 3006,
    kInvalidColumnDefinition = 3007,
    kInvalidTableDefinition = 3008,
```

[↑ Back to docs](infinity_client_h_docs.md)

### `Connect`

```
    kOutOfMemory = 5002,
    kTooManyConnections = 5003,
    kConfigurationLimitExceed = 5004,
```

[↑ Back to docs](infinity_client_h_docs.md)

### `Copyright`

```
// Copyright(C) 2024 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](infinity_client_h_docs.md)

### `Create`

```

enum CreateOption : int8_t { kErrorIfExists = 0, kIgnoreIfExists = 1, kReplaceIfExists = 2 };

```

[↑ Back to docs](infinity_client_h_docs.md)

### `CreateDatabase`

```
    /// TODO: comment
    ClientStatus CreateDatabase(const std::string &db_name, CreateOption create_option = CreateOption::kErrorIfExists);

```

[↑ Back to docs](infinity_client_h_docs.md)

### `CreateOption`

```

enum CreateOption : int8_t { kErrorIfExists = 0, kIgnoreIfExists = 1, kReplaceIfExists = 2 };

```

[↑ Back to docs](infinity_client_h_docs.md)

### `CreateTable`

```
    /// Create table
    ClientStatus CreateTable(const std::string &table_name,
                             std::vector<ColumnDefinition> &columns,
```

[↑ Back to docs](infinity_client_h_docs.md)

### `class`

```

enum class DropOption { kErrorIfNotExists, kIgnoreIfNotExists };

```

[↑ Back to docs](infinity_client_h_docs.md)

### `client`

```

namespace infinity::client {

```

[↑ Back to docs](infinity_client_h_docs.md)

### `client_`

```
           int64_t session_id)
        : socket_(socket), transport_(transport), protocol_(protocol), client_(std::move(client)), session_id_(session_...
```

[↑ Back to docs](infinity_client_h_docs.md)

### `column_count_`

```
    std::string storage_path_;
    int64_t column_count_;
    int64_t segment_count_;
```

[↑ Back to docs](infinity_client_h_docs.md)

### `columns`

```
    ClientStatus CreateTable(const std::string &table_name,
                             std::vector<ColumnDefinition> &columns,
                     ...
```

[↑ Back to docs](infinity_client_h_docs.md)

### `comment`

```
public:
    /// TODO: comment
    static Client Connect(const std::string &ip_address, uint16_t port);
```

[↑ Back to docs](infinity_client_h_docs.md)

### `compliance`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](infinity_client_h_docs.md)

### `config`

```

    // 1. config error,
    kInvalidTimeInfo = 1001,
```

[↑ Back to docs](infinity_client_h_docs.md)

### `const`

```
    inline bool IsOK() { return error_code_ == ClientErrorCode::kOk; }
    ClientErrorCode ErrorCode() const { return error_code_; }
    const std::st...
```

[↑ Back to docs](infinity_client_h_docs.md)

### `copy`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](infinity_client_h_docs.md)

### `create_option`

```
    /// TODO: comment
    ClientStatus CreateDatabase(const std::string &db_name, CreateOption create_option = CreateOption::kErrorIfExists);

```

[↑ Back to docs](infinity_client_h_docs.md)


## D

### `DatabaseInfo`

```

struct DatabaseInfo {
    std::string name_;
```

[↑ Back to docs](infinity_client_h_docs.md)

### `Delete`

```
    /// Select
    /// Delete
    /// Update
```

[↑ Back to docs](infinity_client_h_docs.md)

### `Describe`

```

    /// Describe database
    [[nodiscard]] DatabaseInfo ShowDatabase(const std::string &db_name) const;
```

[↑ Back to docs](infinity_client_h_docs.md)

### `Disconnect`

```
    /// TODO: comment
    ClientStatus Disconnect();

```

[↑ Back to docs](infinity_client_h_docs.md)

### `Drop`

```
    kNotSupported = 3032,
    kDroppingUsingDb = 3033,
    kSessionNotFound = 3034,
```

[↑ Back to docs](infinity_client_h_docs.md)

### `DropDatabase`

```
    /// TODO: comment
    ClientStatus DropDatabase(const std::string &db_name, DropOption drop_option = DropOption::kErrorIfNotExists);

```

[↑ Back to docs](infinity_client_h_docs.md)

### `DropOption`

```

enum class DropOption { kErrorIfNotExists, kIgnoreIfNotExists };

```

[↑ Back to docs](infinity_client_h_docs.md)

### `DropTable`

```
    /// Drop table
    ClientStatus DropTable(const std::string &table_name, DropOption drop_option = DropOption::kErrorIfNotExists);

```

[↑ Back to docs](infinity_client_h_docs.md)

### `database`

```
struct TableInfo {
    std::string database_name_;
    std::string name_;
```

[↑ Back to docs](infinity_client_h_docs.md)

### `database_name`

```
struct TableInfo {
    std::string database_name_;
    std::string name_;
```

[↑ Back to docs](infinity_client_h_docs.md)

### `database_name_`

```
struct TableInfo {
    std::string database_name_;
    std::string name_;
```

[↑ Back to docs](infinity_client_h_docs.md)

### `db_name`

```
    /// TODO: comment
    ClientStatus CreateDatabase(const std::string &db_name, CreateOption create_option = CreateOption::kErrorIfExists);

```

[↑ Back to docs](infinity_client_h_docs.md)

### `distributed`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](infinity_client_h_docs.md)

### `drop_option`

```
    /// TODO: comment
    ClientStatus DropDatabase(const std::string &db_name, DropOption drop_option = DropOption::kErrorIfNotExists);

```

[↑ Back to docs](infinity_client_h_docs.md)


## E

### `ErrorCode`

```

enum ClientErrorCode : int64_t {

```

[↑ Back to docs](infinity_client_h_docs.md)

### `ErrorMessage`

```
    ClientErrorCode ErrorCode() const { return error_code_; }
    const std::string &ErrorMessage() const { return msg_; }

```

[↑ Back to docs](infinity_client_h_docs.md)

### `Explain`

```
    /// Update
    /// Explain
    /// ShowVariable
```

[↑ Back to docs](infinity_client_h_docs.md)

### `either`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](infinity_client_h_docs.md)

### `enum`

```

enum ClientErrorCode : int64_t {

```

[↑ Back to docs](infinity_client_h_docs.md)

### `error`

```

    // 1. config error,
    kInvalidTimeInfo = 1001,
```

[↑ Back to docs](infinity_client_h_docs.md)

### `error_code_`

```
    inline static ClientStatus OK() { return {ClientErrorCode::kOk, {}}; }
    inline bool IsOK() { return error_code_ == ClientErrorCode::kOk; }
    ...
```

[↑ Back to docs](infinity_client_h_docs.md)

### `exceed`

```

    // 5. Insufficient resource or exceed limits
    kDiskFull = 5001,
```

[↑ Back to docs](infinity_client_h_docs.md)

### `except`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](infinity_client_h_docs.md)

### `express`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](infinity_client_h_docs.md)


## F

### `fail`

```

    // 4. Txn fail
    kTxnRollback = 4001,
```

[↑ Back to docs](infinity_client_h_docs.md)

### `file`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](infinity_client_h_docs.md)

### `for`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](infinity_client_h_docs.md)


## G

### `governing`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](infinity_client_h_docs.md)


## H

### `https`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](infinity_client_h_docs.md)


## I

### `Import`

```
    kFunctionArgsError = 3036,
    kImportFileFormatError = 3037,
    kDataNotExist = 3038,
```

[↑ Back to docs](infinity_client_h_docs.md)

### `Inc`

```
// Copyright(C) 2024 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](infinity_client_h_docs.md)

### `Index`

```
    kInvalidColumnName = 3005,
    kInvalidIndexName = 3006,
    kInvalidColumnDefinition = 3007,
```

[↑ Back to docs](infinity_client_h_docs.md)

### `InfiniFlow`

```
// Copyright(C) 2024 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](infinity_client_h_docs.md)

### `InfinityService`

```

#include "InfinityService.h"
#include "table_info.h"
```

[↑ Back to docs](infinity_client_h_docs.md)

### `InfinityServiceClient`

```
           std::shared_ptr<TProtocol> protocol,
           std::unique_ptr<InfinityServiceClient> client,
           int64_t session_id)
```

[↑ Back to docs](infinity_client_h_docs.md)

### `Insert`

```
    kMultipleFunctionMatched = 3064,
    kInsertWithoutValues = 3065,
    kInvalidConflictType = 3066,
```

[↑ Back to docs](infinity_client_h_docs.md)

### `Insufficient`

```
    kWrongPasswd = 2001,
    kInsufficientPrivilege = 2002,

```

[↑ Back to docs](infinity_client_h_docs.md)

### `IsOK`

```
    inline static ClientStatus OK() { return {ClientErrorCode::kOk, {}}; }
    inline bool IsOK() { return error_code_ == ClientErrorCode::kOk; }
    ...
```

[↑ Back to docs](infinity_client_h_docs.md)

### `implied`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](infinity_client_h_docs.md)

### `include`

```

#include "InfinityService.h"
#include "table_info.h"
```

[↑ Back to docs](infinity_client_h_docs.md)

### `index`

```
    /// Drop Index
    /// Show index
    /// Insert
```

[↑ Back to docs](infinity_client_h_docs.md)

### `infinity`

```

namespace infinity::client {

```

[↑ Back to docs](infinity_client_h_docs.md)

### `infinity_thrift_rpc`

```
using namespace apache::thrift::transport;
using namespace infinity_thrift_rpc;

```

[↑ Back to docs](infinity_client_h_docs.md)

### `inline`

```
struct ClientStatus {
    inline static ClientStatus OK() { return {ClientErrorCode::kOk, {}}; }
    inline bool IsOK() { return error_code_ == Client...
```

[↑ Back to docs](infinity_client_h_docs.md)

### `int64_t`

```

enum ClientErrorCode : int64_t {

```

[↑ Back to docs](infinity_client_h_docs.md)

### `int8_t`

```

enum CreateOption : int8_t { kErrorIfExists = 0, kIgnoreIfExists = 1, kReplaceIfExists = 2 };

```

[↑ Back to docs](infinity_client_h_docs.md)

### `intervention`

```

    // 6. Query intervention
    kQueryCancelled = 6001,
```

[↑ Back to docs](infinity_client_h_docs.md)

### `ip_address`

```
    /// TODO: comment
    static Client Connect(const std::string &ip_address, uint16_t port);

```

[↑ Back to docs](infinity_client_h_docs.md)


## K

### `KIND`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](infinity_client_h_docs.md)


## L

### `LICENSE`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](infinity_client_h_docs.md)

### `License`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](infinity_client_h_docs.md)

### `Licensed`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](infinity_client_h_docs.md)

### `List`

```
    kNotFoundEntry = 8002,
    kEmptyEntryList = 8003,
};
```

[↑ Back to docs](infinity_client_h_docs.md)

### `ListDatabases`

```
    /// TODO: comment
    [[nodiscard]] std::vector<std::string> ListDatabases() const;

```

[↑ Back to docs](infinity_client_h_docs.md)

### `ListTables`

```
    /// List tables
    [[nodiscard]] std::vector<std::string> ListTables(const std::string &database_name) const;

```

[↑ Back to docs](infinity_client_h_docs.md)

### `language`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](infinity_client_h_docs.md)

### `law`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](infinity_client_h_docs.md)

### `licenses`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](infinity_client_h_docs.md)

### `limitations`

```
// See the License for the specific language governing permissions and
// limitations under the License.

```

[↑ Back to docs](infinity_client_h_docs.md)

### `limits`

```

    // 5. Insufficient resource or exceed limits
    kDiskFull = 5001,
```

[↑ Back to docs](infinity_client_h_docs.md)


## M

### `may`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](infinity_client_h_docs.md)

### `memory`

```
#include "table_info.h"
#include <memory>
#include <string>
```

[↑ Back to docs](infinity_client_h_docs.md)

### `meta`

```

    // 8. meta error
    kInvalidEntry = 8001,
```

[↑ Back to docs](infinity_client_h_docs.md)

### `move`

```
           int64_t session_id)
        : socket_(socket), transport_(transport), protocol_(protocol), client_(std::move(client)), session_id_(session_...
```

[↑ Back to docs](infinity_client_h_docs.md)

### `msg_`

```
    ClientErrorCode ErrorCode() const { return error_code_; }
    const std::string &ErrorMessage() const { return msg_; }

```

[↑ Back to docs](infinity_client_h_docs.md)


## N

### `name_`

```
struct DatabaseInfo {
    std::string name_;
    std::string storage_path_;
```

[↑ Back to docs](infinity_client_h_docs.md)

### `namespace`

```

namespace infinity::client {

```

[↑ Back to docs](infinity_client_h_docs.md)

### `nodiscard`

```
    /// TODO: comment
    [[nodiscard]] std::vector<std::string> ListDatabases() const;

```

[↑ Back to docs](infinity_client_h_docs.md)

### `not`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](infinity_client_h_docs.md)


## O

### `obtain`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](infinity_client_h_docs.md)

### `once`

```

#pragma once

```

[↑ Back to docs](infinity_client_h_docs.md)

### `org`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](infinity_client_h_docs.md)


## P

### `permissions`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](infinity_client_h_docs.md)

### `port`

```
#include <thrift/protocol/TBinaryProtocol.h>
#include <thrift/transport/TSocket.h>
#include <thrift/transport/TTransportUtils.h>
```

[↑ Back to docs](infinity_client_h_docs.md)

### `pragma`

```

#pragma once

```

[↑ Back to docs](infinity_client_h_docs.md)

### `private`

```

private:
    std::shared_ptr<TTransport> socket_;
```

[↑ Back to docs](infinity_client_h_docs.md)

### `protocol`

```
#include <string>
#include <thrift/protocol/TBinaryProtocol.h>
#include <thrift/transport/TSocket.h>
```

[↑ Back to docs](infinity_client_h_docs.md)

### `protocol_`

```
           int64_t session_id)
        : socket_(socket), transport_(transport), protocol_(protocol), client_(std::move(client)), session_id_(session_...
```

[↑ Back to docs](infinity_client_h_docs.md)

### `public`

```
class Client {
public:
    /// TODO: comment
```

[↑ Back to docs](infinity_client_h_docs.md)


## Q

### `Query`

```
    kConfigurationLimitExceed = 5004,
    kQueryIsTooComplex = 5005,

```

[↑ Back to docs](infinity_client_h_docs.md)


## R

### `required`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](infinity_client_h_docs.md)

### `reserved`

```
// Copyright(C) 2024 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](infinity_client_h_docs.md)

### `resource`

```

    // 5. Insufficient resource or exceed limits
    kDiskFull = 5001,
```

[↑ Back to docs](infinity_client_h_docs.md)

### `return`

```
struct ClientStatus {
    inline static ClientStatus OK() { return {ClientErrorCode::kOk, {}}; }
    inline bool IsOK() { return error_code_ == Client...
```

[↑ Back to docs](infinity_client_h_docs.md)

### `rights`

```
// Copyright(C) 2024 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](infinity_client_h_docs.md)

### `row_count_`

```
    int64_t segment_count_;
    int64_t row_count_;
};
```

[↑ Back to docs](infinity_client_h_docs.md)

### `rule`

```

    // 3. syntax error or access rule violation
    kInvalidUsername = 3001,
```

[↑ Back to docs](infinity_client_h_docs.md)


## S

### `See`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](infinity_client_h_docs.md)

### `Segment`

```
    /// ShowVariable
    /// Show Segments
    /// Show Segment
```

[↑ Back to docs](infinity_client_h_docs.md)

### `Segments`

```
    /// ShowVariable
    /// Show Segments
    /// Show Segment
```

[↑ Back to docs](infinity_client_h_docs.md)

### `Select`

```
    kAggNotAllowInWhereClause = 3025,
    kColumnInSelectNotInGroupBy = 3026,
    kNoSuchSystemVar = 3027,
```

[↑ Back to docs](infinity_client_h_docs.md)

### `Show`

```
    /// Describe database
    [[nodiscard]] DatabaseInfo ShowDatabase(const std::string &db_name) const;

```

[↑ Back to docs](infinity_client_h_docs.md)

### `ShowDatabase`

```
    /// Describe database
    [[nodiscard]] DatabaseInfo ShowDatabase(const std::string &db_name) const;

```

[↑ Back to docs](infinity_client_h_docs.md)

### `ShowTable`

```
    /// Show table
    TableInfo ShowTable(const std::string &db_name, const std::string &table_name) const;

```

[↑ Back to docs](infinity_client_h_docs.md)

### `ShowVariable`

```
    /// Explain
    /// ShowVariable
    /// Show Segments
```

[↑ Back to docs](infinity_client_h_docs.md)

### `System`

```
    kColumnInSelectNotInGroupBy = 3026,
    kNoSuchSystemVar = 3027,
    kInvalidSystemVarValue = 3028,
```

[↑ Back to docs](infinity_client_h_docs.md)

### `segment_count_`

```
    int64_t column_count_;
    int64_t segment_count_;
    int64_t row_count_;
```

[↑ Back to docs](infinity_client_h_docs.md)

### `session_id`

```
           std::unique_ptr<InfinityServiceClient> client,
           int64_t session_id)
        : socket_(socket), transport_(transport), protocol_(p...
```

[↑ Back to docs](infinity_client_h_docs.md)

### `session_id_`

```
           int64_t session_id)
        : socket_(socket), transport_(transport), protocol_(protocol), client_(std::move(client)), session_id_(session_...
```

[↑ Back to docs](infinity_client_h_docs.md)

### `shared_ptr`

```

    Client(std::shared_ptr<TTransport> socket,
           std::shared_ptr<TTransport> transport,
```

[↑ Back to docs](infinity_client_h_docs.md)

### `socket`

```

    Client(std::shared_ptr<TTransport> socket,
           std::shared_ptr<TTransport> transport,
```

[↑ Back to docs](infinity_client_h_docs.md)

### `socket_`

```
           int64_t session_id)
        : socket_(socket), transport_(transport), protocol_(protocol), client_(std::move(client)), session_id_(session_...
```

[↑ Back to docs](infinity_client_h_docs.md)

### `software`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](infinity_client_h_docs.md)

### `specific`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](infinity_client_h_docs.md)

### `static`

```
struct ClientStatus {
    inline static ClientStatus OK() { return {ClientErrorCode::kOk, {}}; }
    inline bool IsOK() { return error_code_ == Client...
```

[↑ Back to docs](infinity_client_h_docs.md)

### `std`

```
    ClientErrorCode ErrorCode() const { return error_code_; }
    const std::string &ErrorMessage() const { return msg_; }

```

[↑ Back to docs](infinity_client_h_docs.md)

### `storage_path_`

```
    std::string name_;
    std::string storage_path_;
};
```

[↑ Back to docs](infinity_client_h_docs.md)

### `string`

```
#include <memory>
#include <string>
#include <thrift/protocol/TBinaryProtocol.h>
```

[↑ Back to docs](infinity_client_h_docs.md)

### `struct`

```

struct ClientStatus {
    inline static ClientStatus OK() { return {ClientErrorCode::kOk, {}}; }
```

[↑ Back to docs](infinity_client_h_docs.md)

### `success`

```

    kOk = 0, // success
    kIgnore = 1,
```

[↑ Back to docs](infinity_client_h_docs.md)

### `syntax`

```

    // 3. syntax error or access rule violation
    kInvalidUsername = 3001,
```

[↑ Back to docs](infinity_client_h_docs.md)


## T

### `TBinaryProtocol`

```
#include <string>
#include <thrift/protocol/TBinaryProtocol.h>
#include <thrift/transport/TSocket.h>
```

[↑ Back to docs](infinity_client_h_docs.md)

### `TODO`

```
public:
    /// TODO: comment
    static Client Connect(const std::string &ip_address, uint16_t port);
```

[↑ Back to docs](infinity_client_h_docs.md)

### `TProtocol`

```
           std::shared_ptr<TTransport> transport,
           std::shared_ptr<TProtocol> protocol,
           std::unique_ptr<InfinityServiceClient> cl...
```

[↑ Back to docs](infinity_client_h_docs.md)

### `TSocket`

```
#include <thrift/protocol/TBinaryProtocol.h>
#include <thrift/transport/TSocket.h>
#include <thrift/transport/TTransportUtils.h>
```

[↑ Back to docs](infinity_client_h_docs.md)

### `TTransport`

```
#include <thrift/transport/TSocket.h>
#include <thrift/transport/TTransportUtils.h>
#include <vector>
```

[↑ Back to docs](infinity_client_h_docs.md)

### `TTransportUtils`

```
#include <thrift/transport/TSocket.h>
#include <thrift/transport/TTransportUtils.h>
#include <vector>
```

[↑ Back to docs](infinity_client_h_docs.md)

### `TableInfo`

```

struct TableInfo {
    std::string database_name_;
```

[↑ Back to docs](infinity_client_h_docs.md)

### `TableProperties`

```
                             std::vector<ColumnDefinition> &columns,
                             const TableProperties &table_properties,
           ...
```

[↑ Back to docs](infinity_client_h_docs.md)

### `Txn`

```

    // 4. Txn fail
    kTxnRollback = 4001,
```

[↑ Back to docs](infinity_client_h_docs.md)

### `table`

```
#include "InfinityService.h"
#include "table_info.h"
#include <memory>
```

[↑ Back to docs](infinity_client_h_docs.md)

### `table_info`

```
#include "InfinityService.h"
#include "table_info.h"
#include <memory>
```

[↑ Back to docs](infinity_client_h_docs.md)

### `table_name`

```
    /// Create table
    ClientStatus CreateTable(const std::string &table_name,
                             std::vector<ColumnDefinition> &columns,
```

[↑ Back to docs](infinity_client_h_docs.md)

### `table_properties`

```
                             std::vector<ColumnDefinition> &columns,
                             const TableProperties &table_properties,
           ...
```

[↑ Back to docs](infinity_client_h_docs.md)

### `tables`

```

    /// List tables
    [[nodiscard]] std::vector<std::string> ListTables(const std::string &database_name) const;
```

[↑ Back to docs](infinity_client_h_docs.md)

### `the`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](infinity_client_h_docs.md)

### `this`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](infinity_client_h_docs.md)

### `thrift`

```
#include <string>
#include <thrift/protocol/TBinaryProtocol.h>
#include <thrift/transport/TSocket.h>
```

[↑ Back to docs](infinity_client_h_docs.md)

### `transport`

```
#include <thrift/protocol/TBinaryProtocol.h>
#include <thrift/transport/TSocket.h>
#include <thrift/transport/TTransportUtils.h>
```

[↑ Back to docs](infinity_client_h_docs.md)

### `transport_`

```
           int64_t session_id)
        : socket_(socket), transport_(transport), protocol_(protocol), client_(std::move(client)), session_id_(session_...
```

[↑ Back to docs](infinity_client_h_docs.md)


## U

### `Unless`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](infinity_client_h_docs.md)

### `Update`

```
    /// Delete
    /// Update
    /// Explain
```

[↑ Back to docs](infinity_client_h_docs.md)

### `uint16_t`

```
    /// TODO: comment
    static Client Connect(const std::string &ip_address, uint16_t port);

```

[↑ Back to docs](infinity_client_h_docs.md)

### `under`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](infinity_client_h_docs.md)

### `unique_ptr`

```
           std::shared_ptr<TProtocol> protocol,
           std::unique_ptr<InfinityServiceClient> client,
           int64_t session_id)
```

[↑ Back to docs](infinity_client_h_docs.md)

### `use`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](infinity_client_h_docs.md)

### `using`

```

using namespace apache::thrift;
using namespace apache::thrift::protocol;
```

[↑ Back to docs](infinity_client_h_docs.md)


## V

### `Version`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](infinity_client_h_docs.md)

### `vector`

```
#include <thrift/transport/TTransportUtils.h>
#include <vector>

```

[↑ Back to docs](infinity_client_h_docs.md)

### `violation`

```

    // 3. syntax error or access rule violation
    kInvalidUsername = 3001,
```

[↑ Back to docs](infinity_client_h_docs.md)


## W

### `WARRANTIES`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](infinity_client_h_docs.md)

### `WITHOUT`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](infinity_client_h_docs.md)

### `with`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](infinity_client_h_docs.md)

### `writing`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](infinity_client_h_docs.md)

### `www`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](infinity_client_h_docs.md)


## Y

### `You`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](infinity_client_h_docs.md)

### `you`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](infinity_client_h_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
