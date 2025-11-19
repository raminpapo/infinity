# Keywords Index: infinity_client.cpp

**Source:** `client/cpp/infinity_client.cpp`
**Total Keywords:** 153

---


## A

### `ANY`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](infinity_client_cpp_docs.md)

### `All`

```
// Copyright(C) 2024 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](infinity_client_cpp_docs.md)

### `Apache`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](infinity_client_cpp_docs.md)

### `agreed`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](infinity_client_cpp_docs.md)

### `and`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](infinity_client_cpp_docs.md)

### `apache`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](infinity_client_cpp_docs.md)

### `applicable`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](infinity_client_cpp_docs.md)


## B

### `BASIS`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](infinity_client_cpp_docs.md)

### `break`

```
            request.create_option.conflict_type = infinity_thrift_rpc::CreateConflict::type::Error;
            break;
        }
```

[↑ Back to docs](infinity_client_cpp_docs.md)


## C

### `CONDITIONS`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](infinity_client_cpp_docs.md)

### `Client`

```
/// TODO: comment
Client Client::Connect(const std::string &ip_address, uint16_t port) {
    std::shared_ptr<TSocket> socket = std::make_shared<TSocke...
```

[↑ Back to docs](infinity_client_cpp_docs.md)

### `ClientErrorCode`

```
        default: {
            return ClientStatus{ClientErrorCode::kInvalidConflictType, "invalid conflict type"};
        }
```

[↑ Back to docs](infinity_client_cpp_docs.md)

### `ClientStatus`

```
/// TODO: comment
ClientStatus Client::Disconnect() {
    CommonRequest request;
```

[↑ Back to docs](infinity_client_cpp_docs.md)

### `ColumnDefinition`

```
ClientStatus Client::CreateTable(const std::string &table_name,
                                 std::vector<ColumnDefinition> &columns,
             ...
```

[↑ Back to docs](infinity_client_cpp_docs.md)

### `CommonRequest`

```
ClientStatus Client::Disconnect() {
    CommonRequest request;
    CommonResponse response;
```

[↑ Back to docs](infinity_client_cpp_docs.md)

### `CommonResponse`

```
    transport->open();
    CommonResponse response;
    ConnectRequest request;
```

[↑ Back to docs](infinity_client_cpp_docs.md)

### `Connect`

```
/// TODO: comment
Client Client::Connect(const std::string &ip_address, uint16_t port) {
    std::shared_ptr<TSocket> socket = std::make_shared<TSocke...
```

[↑ Back to docs](infinity_client_cpp_docs.md)

### `ConnectRequest`

```
    CommonResponse response;
    ConnectRequest request;
    request.__set_client_version(32); // 0.6.5
```

[↑ Back to docs](infinity_client_cpp_docs.md)

### `Copyright`

```
// Copyright(C) 2024 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](infinity_client_cpp_docs.md)

### `Create`

```
/// TODO: comment
ClientStatus Client::CreateDatabase(const std::string &db_name, CreateOption create_option) {
    CreateDatabaseRequest request;
```

[↑ Back to docs](infinity_client_cpp_docs.md)

### `CreateConflict`

```
        case CreateOption::kErrorIfExists: {
            request.create_option.conflict_type = infinity_thrift_rpc::CreateConflict::type::Error;
     ...
```

[↑ Back to docs](infinity_client_cpp_docs.md)

### `CreateDatabase`

```
/// TODO: comment
ClientStatus Client::CreateDatabase(const std::string &db_name, CreateOption create_option) {
    CreateDatabaseRequest request;
```

[↑ Back to docs](infinity_client_cpp_docs.md)

### `CreateDatabaseRequest`

```
ClientStatus Client::CreateDatabase(const std::string &db_name, CreateOption create_option) {
    CreateDatabaseRequest request;
    CommonResponse re...
```

[↑ Back to docs](infinity_client_cpp_docs.md)

### `CreateOption`

```
/// TODO: comment
ClientStatus Client::CreateDatabase(const std::string &db_name, CreateOption create_option) {
    CreateDatabaseRequest request;
```

[↑ Back to docs](infinity_client_cpp_docs.md)

### `CreateTable`

```
/// Create table
ClientStatus Client::CreateTable(const std::string &table_name,
                                 std::vector<ColumnDefinition> &colum...
```

[↑ Back to docs](infinity_client_cpp_docs.md)

### `case`

```
    switch (create_option) {
        case CreateOption::kErrorIfExists: {
            request.create_option.conflict_type = infinity_thrift_rpc::Creat...
```

[↑ Back to docs](infinity_client_cpp_docs.md)

### `client`

```

#include "infinity_client.h"

```

[↑ Back to docs](infinity_client_cpp_docs.md)

### `client_`

```
    ConnectRequest request;
    request.__set_client_version(32); // 0.6.5
    client->Connect(response, request);
```

[↑ Back to docs](infinity_client_cpp_docs.md)

### `close`

```
    client_->Disconnect(response, request);
    transport_->close();
    return ClientStatus::OK();
```

[↑ Back to docs](infinity_client_cpp_docs.md)

### `columns`

```
ClientStatus Client::CreateTable(const std::string &table_name,
                                 std::vector<ColumnDefinition> &columns,
             ...
```

[↑ Back to docs](infinity_client_cpp_docs.md)

### `comment`

```

/// TODO: comment
Client Client::Connect(const std::string &ip_address, uint16_t port) {
```

[↑ Back to docs](infinity_client_cpp_docs.md)

### `compliance`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](infinity_client_cpp_docs.md)

### `conflict`

```
        case CreateOption::kErrorIfExists: {
            request.create_option.conflict_type = infinity_thrift_rpc::CreateConflict::type::Error;
     ...
```

[↑ Back to docs](infinity_client_cpp_docs.md)

### `conflict_type`

```
        case CreateOption::kErrorIfExists: {
            request.create_option.conflict_type = infinity_thrift_rpc::CreateConflict::type::Error;
     ...
```

[↑ Back to docs](infinity_client_cpp_docs.md)

### `const`

```
/// TODO: comment
Client Client::Connect(const std::string &ip_address, uint16_t port) {
    std::shared_ptr<TSocket> socket = std::make_shared<TSocke...
```

[↑ Back to docs](infinity_client_cpp_docs.md)

### `copy`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](infinity_client_cpp_docs.md)

### `create_option`

```
/// TODO: comment
ClientStatus Client::CreateDatabase(const std::string &db_name, CreateOption create_option) {
    CreateDatabaseRequest request;
```

[↑ Back to docs](infinity_client_cpp_docs.md)


## D

### `DatabaseInfo`

```
/// Describe database
DatabaseInfo Client::ShowDatabase(const std::string &db_name) const { return DatabaseInfo{}; }

```

[↑ Back to docs](infinity_client_cpp_docs.md)

### `Describe`

```

/// Describe database
DatabaseInfo Client::ShowDatabase(const std::string &db_name) const { return DatabaseInfo{}; }
```

[↑ Back to docs](infinity_client_cpp_docs.md)

### `Disconnect`

```
/// TODO: comment
ClientStatus Client::Disconnect() {
    CommonRequest request;
```

[↑ Back to docs](infinity_client_cpp_docs.md)

### `Drop`

```
/// TODO: comment
ClientStatus Client::DropDatabase(const std::string &db_name, DropOption drop_option) {
    DropDatabaseRequest request;
```

[↑ Back to docs](infinity_client_cpp_docs.md)

### `DropConflict`

```
        case DropOption::kErrorIfNotExists: {
            request.drop_option.conflict_type = infinity_thrift_rpc::DropConflict::type::Error;
        ...
```

[↑ Back to docs](infinity_client_cpp_docs.md)

### `DropDatabase`

```
/// TODO: comment
ClientStatus Client::DropDatabase(const std::string &db_name, DropOption drop_option) {
    DropDatabaseRequest request;
```

[↑ Back to docs](infinity_client_cpp_docs.md)

### `DropDatabaseRequest`

```
ClientStatus Client::DropDatabase(const std::string &db_name, DropOption drop_option) {
    DropDatabaseRequest request;
    CommonResponse response;
```

[↑ Back to docs](infinity_client_cpp_docs.md)

### `DropOption`

```
/// TODO: comment
ClientStatus Client::DropDatabase(const std::string &db_name, DropOption drop_option) {
    DropDatabaseRequest request;
```

[↑ Back to docs](infinity_client_cpp_docs.md)

### `DropTable`

```
/// Drop table
ClientStatus Client::DropTable(const std::string &table_name, DropOption drop_option) { return ClientStatus::OK(); }

```

[↑ Back to docs](infinity_client_cpp_docs.md)

### `database`

```

/// Describe database
DatabaseInfo Client::ShowDatabase(const std::string &db_name) const { return DatabaseInfo{}; }
```

[↑ Back to docs](infinity_client_cpp_docs.md)

### `database_name`

```
/// List tables
[[nodiscard]] std::vector<std::string> Client::ListTables(const std::string &database_name) const {
    ListTableRequest request;
```

[↑ Back to docs](infinity_client_cpp_docs.md)

### `db_name`

```
/// TODO: comment
ClientStatus Client::CreateDatabase(const std::string &db_name, CreateOption create_option) {
    CreateDatabaseRequest request;
```

[↑ Back to docs](infinity_client_cpp_docs.md)

### `db_names`

```
    client_->ListDatabase(response, request);
    return response.db_names;
}
```

[↑ Back to docs](infinity_client_cpp_docs.md)

### `default`

```
        }
        default: {
            return ClientStatus{ClientErrorCode::kInvalidConflictType, "invalid conflict type"};
```

[↑ Back to docs](infinity_client_cpp_docs.md)

### `distributed`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](infinity_client_cpp_docs.md)

### `drop_option`

```
/// TODO: comment
ClientStatus Client::DropDatabase(const std::string &db_name, DropOption drop_option) {
    DropDatabaseRequest request;
```

[↑ Back to docs](infinity_client_cpp_docs.md)


## E

### `Error`

```
    switch (create_option) {
        case CreateOption::kErrorIfExists: {
            request.create_option.conflict_type = infinity_thrift_rpc::Creat...
```

[↑ Back to docs](infinity_client_cpp_docs.md)

### `either`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](infinity_client_cpp_docs.md)

### `error_code`

```
    client_->CreateDatabase(response, request);
    return ClientStatus{static_cast<ClientErrorCode>(response.error_code), response.error_msg};
}
```

[↑ Back to docs](infinity_client_cpp_docs.md)

### `error_msg`

```
    client_->CreateDatabase(response, request);
    return ClientStatus{static_cast<ClientErrorCode>(response.error_code), response.error_msg};
}
```

[↑ Back to docs](infinity_client_cpp_docs.md)

### `except`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](infinity_client_cpp_docs.md)

### `express`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](infinity_client_cpp_docs.md)


## F

### `file`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](infinity_client_cpp_docs.md)

### `for`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](infinity_client_cpp_docs.md)


## G

### `governing`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](infinity_client_cpp_docs.md)


## H

### `https`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](infinity_client_cpp_docs.md)


## I

### `Ignore`

```
        }
        case CreateOption::kIgnoreIfExists: {
            request.create_option.conflict_type = infinity_thrift_rpc::CreateConflict::type::I...
```

[↑ Back to docs](infinity_client_cpp_docs.md)

### `Inc`

```
// Copyright(C) 2024 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](infinity_client_cpp_docs.md)

### `InfiniFlow`

```
// Copyright(C) 2024 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](infinity_client_cpp_docs.md)

### `InfinityServiceClient`

```
    std::shared_ptr<TBinaryProtocol> protocol = std::make_shared<TBinaryProtocol>(transport);
    std::unique_ptr<InfinityServiceClient> client = std:...
```

[↑ Back to docs](infinity_client_cpp_docs.md)

### `implied`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](infinity_client_cpp_docs.md)

### `include`

```

#include "infinity_client.h"

```

[↑ Back to docs](infinity_client_cpp_docs.md)

### `infinity`

```

#include "infinity_client.h"

```

[↑ Back to docs](infinity_client_cpp_docs.md)

### `infinity_client`

```

#include "infinity_client.h"

```

[↑ Back to docs](infinity_client_cpp_docs.md)

### `infinity_thrift_rpc`

```
        case CreateOption::kErrorIfExists: {
            request.create_option.conflict_type = infinity_thrift_rpc::CreateConflict::type::Error;
     ...
```

[↑ Back to docs](infinity_client_cpp_docs.md)

### `invalid`

```
        default: {
            return ClientStatus{ClientErrorCode::kInvalidConflictType, "invalid conflict type"};
        }
```

[↑ Back to docs](infinity_client_cpp_docs.md)

### `ip_address`

```
/// TODO: comment
Client Client::Connect(const std::string &ip_address, uint16_t port) {
    std::shared_ptr<TSocket> socket = std::make_shared<TSocke...
```

[↑ Back to docs](infinity_client_cpp_docs.md)


## K

### `KIND`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](infinity_client_cpp_docs.md)


## L

### `LICENSE`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](infinity_client_cpp_docs.md)

### `License`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](infinity_client_cpp_docs.md)

### `Licensed`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](infinity_client_cpp_docs.md)

### `List`

```
/// TODO: comment
std::vector<std::string> Client::ListDatabases() const {
    ListDatabaseRequest request;
```

[↑ Back to docs](infinity_client_cpp_docs.md)

### `ListDatabase`

```
/// TODO: comment
std::vector<std::string> Client::ListDatabases() const {
    ListDatabaseRequest request;
```

[↑ Back to docs](infinity_client_cpp_docs.md)

### `ListDatabaseRequest`

```
std::vector<std::string> Client::ListDatabases() const {
    ListDatabaseRequest request;
    ListDatabaseResponse response;
```

[↑ Back to docs](infinity_client_cpp_docs.md)

### `ListDatabaseResponse`

```
    ListDatabaseRequest request;
    ListDatabaseResponse response;

```

[↑ Back to docs](infinity_client_cpp_docs.md)

### `ListDatabases`

```
/// TODO: comment
std::vector<std::string> Client::ListDatabases() const {
    ListDatabaseRequest request;
```

[↑ Back to docs](infinity_client_cpp_docs.md)

### `ListTableRequest`

```
[[nodiscard]] std::vector<std::string> Client::ListTables(const std::string &database_name) const {
    ListTableRequest request;
    ListTableRespons...
```

[↑ Back to docs](infinity_client_cpp_docs.md)

### `ListTableResponse`

```
    ListTableRequest request;
    ListTableResponse response;

```

[↑ Back to docs](infinity_client_cpp_docs.md)

### `ListTables`

```
/// List tables
[[nodiscard]] std::vector<std::string> Client::ListTables(const std::string &database_name) const {
    ListTableRequest request;
```

[↑ Back to docs](infinity_client_cpp_docs.md)

### `language`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](infinity_client_cpp_docs.md)

### `law`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](infinity_client_cpp_docs.md)

### `licenses`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](infinity_client_cpp_docs.md)

### `limitations`

```
// See the License for the specific language governing permissions and
// limitations under the License.

```

[↑ Back to docs](infinity_client_cpp_docs.md)


## M

### `make_shared`

```
Client Client::Connect(const std::string &ip_address, uint16_t port) {
    std::shared_ptr<TSocket> socket = std::make_shared<TSocket>(ip_address, por...
```

[↑ Back to docs](infinity_client_cpp_docs.md)

### `make_unique`

```
    std::shared_ptr<TBinaryProtocol> protocol = std::make_shared<TBinaryProtocol>(transport);
    std::unique_ptr<InfinityServiceClient> client = std:...
```

[↑ Back to docs](infinity_client_cpp_docs.md)

### `may`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](infinity_client_cpp_docs.md)

### `move`

```
    client->Connect(response, request);
    return {socket, transport, protocol, std::move(client), response.session_id};
}
```

[↑ Back to docs](infinity_client_cpp_docs.md)


## N

### `namespace`

```

namespace infinity::client {

```

[↑ Back to docs](infinity_client_cpp_docs.md)

### `nodiscard`

```
/// List tables
[[nodiscard]] std::vector<std::string> Client::ListTables(const std::string &database_name) const {
    ListTableRequest request;
```

[↑ Back to docs](infinity_client_cpp_docs.md)

### `not`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](infinity_client_cpp_docs.md)


## O

### `obtain`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](infinity_client_cpp_docs.md)

### `open`

```
    std::unique_ptr<InfinityServiceClient> client = std::make_unique<InfinityServiceClient>(protocol);
    transport->open();
    CommonResponse respo...
```

[↑ Back to docs](infinity_client_cpp_docs.md)

### `org`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](infinity_client_cpp_docs.md)


## P

### `permissions`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](infinity_client_cpp_docs.md)

### `port`

```
/// TODO: comment
Client Client::Connect(const std::string &ip_address, uint16_t port) {
    std::shared_ptr<TSocket> socket = std::make_shared<TSocke...
```

[↑ Back to docs](infinity_client_cpp_docs.md)

### `protocol`

```
    std::shared_ptr<TBufferedTransport> transport = std::make_shared<TBufferedTransport>(socket);
    std::shared_ptr<TBinaryProtocol> protocol = std:...
```

[↑ Back to docs](infinity_client_cpp_docs.md)


## R

### `Replace`

```
        }
        case CreateOption::kReplaceIfExists: {
            request.create_option.conflict_type = infinity_thrift_rpc::CreateConflict::type::...
```

[↑ Back to docs](infinity_client_cpp_docs.md)

### `request`

```
    CommonResponse response;
    ConnectRequest request;
    request.__set_client_version(32); // 0.6.5
```

[↑ Back to docs](infinity_client_cpp_docs.md)

### `required`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](infinity_client_cpp_docs.md)

### `reserved`

```
// Copyright(C) 2024 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](infinity_client_cpp_docs.md)

### `response`

```
    transport->open();
    CommonResponse response;
    ConnectRequest request;
```

[↑ Back to docs](infinity_client_cpp_docs.md)

### `return`

```
    client->Connect(response, request);
    return {socket, transport, protocol, std::move(client), response.session_id};
}
```

[↑ Back to docs](infinity_client_cpp_docs.md)

### `rights`

```
// Copyright(C) 2024 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](infinity_client_cpp_docs.md)


## S

### `See`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](infinity_client_cpp_docs.md)

### `Show`

```
/// Describe database
DatabaseInfo Client::ShowDatabase(const std::string &db_name) const { return DatabaseInfo{}; }

```

[↑ Back to docs](infinity_client_cpp_docs.md)

### `ShowDatabase`

```
/// Describe database
DatabaseInfo Client::ShowDatabase(const std::string &db_name) const { return DatabaseInfo{}; }

```

[↑ Back to docs](infinity_client_cpp_docs.md)

### `ShowTable`

```
/// Show table
TableInfo Client::ShowTable(const std::string &db_name, const std::string &table_name) const { return {}; }

```

[↑ Back to docs](infinity_client_cpp_docs.md)

### `session_id`

```
    client->Connect(response, request);
    return {socket, transport, protocol, std::move(client), response.session_id};
}
```

[↑ Back to docs](infinity_client_cpp_docs.md)

### `session_id_`

```

    request.session_id = session_id_;
    client_->Disconnect(response, request);
```

[↑ Back to docs](infinity_client_cpp_docs.md)

### `shared_ptr`

```
Client Client::Connect(const std::string &ip_address, uint16_t port) {
    std::shared_ptr<TSocket> socket = std::make_shared<TSocket>(ip_address, por...
```

[↑ Back to docs](infinity_client_cpp_docs.md)

### `socket`

```
Client Client::Connect(const std::string &ip_address, uint16_t port) {
    std::shared_ptr<TSocket> socket = std::make_shared<TSocket>(ip_address, por...
```

[↑ Back to docs](infinity_client_cpp_docs.md)

### `software`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](infinity_client_cpp_docs.md)

### `specific`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](infinity_client_cpp_docs.md)

### `static_cast`

```
    client_->CreateDatabase(response, request);
    return ClientStatus{static_cast<ClientErrorCode>(response.error_code), response.error_msg};
}
```

[↑ Back to docs](infinity_client_cpp_docs.md)

### `std`

```
/// TODO: comment
Client Client::Connect(const std::string &ip_address, uint16_t port) {
    std::shared_ptr<TSocket> socket = std::make_shared<TSocke...
```

[↑ Back to docs](infinity_client_cpp_docs.md)

### `string`

```
/// TODO: comment
Client Client::Connect(const std::string &ip_address, uint16_t port) {
    std::shared_ptr<TSocket> socket = std::make_shared<TSocke...
```

[↑ Back to docs](infinity_client_cpp_docs.md)

### `switch`

```

    switch (create_option) {
        case CreateOption::kErrorIfExists: {
```

[↑ Back to docs](infinity_client_cpp_docs.md)


## T

### `TBinaryProtocol`

```
    std::shared_ptr<TBufferedTransport> transport = std::make_shared<TBufferedTransport>(socket);
    std::shared_ptr<TBinaryProtocol> protocol = std:...
```

[↑ Back to docs](infinity_client_cpp_docs.md)

### `TBufferedTransport`

```
    std::shared_ptr<TSocket> socket = std::make_shared<TSocket>(ip_address, port);
    std::shared_ptr<TBufferedTransport> transport = std::make_share...
```

[↑ Back to docs](infinity_client_cpp_docs.md)

### `TODO`

```

/// TODO: comment
Client Client::Connect(const std::string &ip_address, uint16_t port) {
```

[↑ Back to docs](infinity_client_cpp_docs.md)

### `TSocket`

```
Client Client::Connect(const std::string &ip_address, uint16_t port) {
    std::shared_ptr<TSocket> socket = std::make_shared<TSocket>(ip_address, por...
```

[↑ Back to docs](infinity_client_cpp_docs.md)

### `TableInfo`

```
/// Show table
TableInfo Client::ShowTable(const std::string &db_name, const std::string &table_name) const { return {}; }

```

[↑ Back to docs](infinity_client_cpp_docs.md)

### `TableProperties`

```
                                 std::vector<ColumnDefinition> &columns,
                                 const TableProperties &table_properties,
   ...
```

[↑ Back to docs](infinity_client_cpp_docs.md)

### `table`

```

/// Create table
ClientStatus Client::CreateTable(const std::string &table_name,
```

[↑ Back to docs](infinity_client_cpp_docs.md)

### `table_name`

```
/// Create table
ClientStatus Client::CreateTable(const std::string &table_name,
                                 std::vector<ColumnDefinition> &colum...
```

[↑ Back to docs](infinity_client_cpp_docs.md)

### `table_properties`

```
                                 std::vector<ColumnDefinition> &columns,
                                 const TableProperties &table_properties,
   ...
```

[↑ Back to docs](infinity_client_cpp_docs.md)

### `tables`

```

/// List tables
[[nodiscard]] std::vector<std::string> Client::ListTables(const std::string &database_name) const {
```

[↑ Back to docs](infinity_client_cpp_docs.md)

### `the`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](infinity_client_cpp_docs.md)

### `this`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](infinity_client_cpp_docs.md)

### `transport`

```
    std::shared_ptr<TSocket> socket = std::make_shared<TSocket>(ip_address, port);
    std::shared_ptr<TBufferedTransport> transport = std::make_share...
```

[↑ Back to docs](infinity_client_cpp_docs.md)

### `transport_`

```
    client_->Disconnect(response, request);
    transport_->close();
    return ClientStatus::OK();
```

[↑ Back to docs](infinity_client_cpp_docs.md)

### `type`

```
        case CreateOption::kErrorIfExists: {
            request.create_option.conflict_type = infinity_thrift_rpc::CreateConflict::type::Error;
     ...
```

[↑ Back to docs](infinity_client_cpp_docs.md)


## U

### `Unless`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](infinity_client_cpp_docs.md)

### `uint16_t`

```
/// TODO: comment
Client Client::Connect(const std::string &ip_address, uint16_t port) {
    std::shared_ptr<TSocket> socket = std::make_shared<TSocke...
```

[↑ Back to docs](infinity_client_cpp_docs.md)

### `under`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](infinity_client_cpp_docs.md)

### `unique_ptr`

```
    std::shared_ptr<TBinaryProtocol> protocol = std::make_shared<TBinaryProtocol>(transport);
    std::unique_ptr<InfinityServiceClient> client = std:...
```

[↑ Back to docs](infinity_client_cpp_docs.md)

### `use`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](infinity_client_cpp_docs.md)


## V

### `Version`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](infinity_client_cpp_docs.md)

### `vector`

```
/// TODO: comment
std::vector<std::string> Client::ListDatabases() const {
    ListDatabaseRequest request;
```

[↑ Back to docs](infinity_client_cpp_docs.md)


## W

### `WARRANTIES`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](infinity_client_cpp_docs.md)

### `WITHOUT`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](infinity_client_cpp_docs.md)

### `with`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](infinity_client_cpp_docs.md)

### `writing`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](infinity_client_cpp_docs.md)

### `www`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](infinity_client_cpp_docs.md)


## Y

### `You`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](infinity_client_cpp_docs.md)

### `you`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](infinity_client_cpp_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
