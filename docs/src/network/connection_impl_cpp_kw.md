# Keywords Index: connection_impl.cpp

**Source:** `src/network/connection_impl.cpp`
**Total Keywords:** 282

---


## A

### `ANY`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](connection_impl_cpp_docs.md)

### `All`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](connection_impl_cpp_docs.md)

### `Apache`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](connection_impl_cpp_docs.md)

### `access`

```
    if (session_ == nullptr) {
        // To avoid null ptr access
        return;
```

[↑ Back to docs](connection_impl_cpp_docs.md)

### `address`

```

    session_->SetClientInfo(socket_->remote_endpoint().address().to_string(), socket_->remote_endpoint().port());

```

[↑ Back to docs](connection_impl_cpp_docs.md)

### `agreed`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](connection_impl_cpp_docs.md)

### `algorithm`

```
void Connection::Run() {
    // Disable Nagle's algorithm to reduce TCP latency, but will reduce the throughput.
    socket_->set_option(boost::asio::...
```

[↑ Back to docs](connection_impl_cpp_docs.md)

### `allowed`

```
    if (remote_session == nullptr) {
        HandleError("Infinity is running under maintenance mode, only one connection is allowed.");
        retur...
```

[↑ Back to docs](connection_impl_cpp_docs.md)

### `and`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](connection_impl_cpp_docs.md)

### `apache`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](connection_impl_cpp_docs.md)

### `applicable`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](connection_impl_cpp_docs.md)

### `asio`

```

Connection::Connection(boost::asio::io_context &io_context)
    : socket_(std::make_shared<boost::asio::ip::tcp::socket>(io_context)), pg_handler_(st...
```

[↑ Back to docs](connection_impl_cpp_docs.md)

### `auto`

```
void Connection::HandleConnection() {
    const auto body_length = pg_handler_->read_startup_header();

```

[↑ Back to docs](connection_impl_cpp_docs.md)

### `avoid`

```
    if (session_ == nullptr) {
        // To avoid null ptr access
        return;
```

[↑ Back to docs](connection_impl_cpp_docs.md)


## B

### `BASIS`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](connection_impl_cpp_docs.md)

### `BindCommand`

```
    switch (cmd_type) {
        case PGMessageType::kBindCommand: {
            LOG_TRACE("BindCommand");
```

[↑ Back to docs](connection_impl_cpp_docs.md)

### `block`

```
    auto values_as_strings = std::vector<std::optional<std::string>>(column_count);
    size_t block_count = result_table->DataBlockCount();
    for (...
```

[↑ Back to docs](connection_impl_cpp_docs.md)

### `block_count`

```
    auto values_as_strings = std::vector<std::optional<std::string>>(column_count);
    size_t block_count = result_table->DataBlockCount();
    for (...
```

[↑ Back to docs](connection_impl_cpp_docs.md)

### `body_length`

```
void Connection::HandleConnection() {
    const auto body_length = pg_handler_->read_startup_header();

```

[↑ Back to docs](connection_impl_cpp_docs.md)

### `boost`

```
import :pg_protocol_handler;
import :boost;
import :infinity_exception;
```

[↑ Back to docs](connection_impl_cpp_docs.md)

### `break`

```
            LOG_TRACE("BindCommand");
            break;
        }
```

[↑ Back to docs](connection_impl_cpp_docs.md)

### `but`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](connection_impl_cpp_docs.md)


## C

### `CONDITIONS`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](connection_impl_cpp_docs.md)

### `ColumnCount`

```
    u32 column_name_length_sum = 0;
    size_t column_count = result_table->ColumnCount();
    for (size_t idx = 0; idx < column_count; ++idx) {
```

[↑ Back to docs](connection_impl_cpp_docs.md)

### `Connection`

```

Connection::Connection(boost::asio::io_context &io_context)
    : socket_(std::make_shared<boost::asio::ip::tcp::socket>(io_context)), pg_handler_(st...
```

[↑ Back to docs](connection_impl_cpp_docs.md)

### `Copyright`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](connection_impl_cpp_docs.md)

### `CreateRemoteSession`

```
    SessionManager *session_manager = InfinityContext::instance().session_manager();
    std::shared_ptr<RemoteSession> remote_session = session_manag...
```

[↑ Back to docs](connection_impl_cpp_docs.md)

### `case`

```
    switch (cmd_type) {
        case PGMessageType::kBindCommand: {
            LOG_TRACE("BindCommand");
```

[↑ Back to docs](connection_impl_cpp_docs.md)

### `catch`

```
            HandleRequest();
        } catch (const infinity::RecoverableException &e) {
            LOG_TRACE(fmt::format("Recoverable exception: {}"...
```

[↑ Back to docs](connection_impl_cpp_docs.md)

### `char`

```

void Connection::HandleError(const char *error_msg) {
    std::unordered_map<PGMessageType, std::string> error_message_map;
```

[↑ Back to docs](connection_impl_cpp_docs.md)

### `client`

```
    pg_handler_->send_parameter("server_encoding", "UTF8");
    pg_handler_->send_parameter("client_encoding", "UTF8");
    pg_handler_->send_paramete...
```

[↑ Back to docs](connection_impl_cpp_docs.md)

### `client_encoding`

```
    pg_handler_->send_parameter("server_encoding", "UTF8");
    pg_handler_->send_parameter("client_encoding", "UTF8");
    pg_handler_->send_paramete...
```

[↑ Back to docs](connection_impl_cpp_docs.md)

### `cmd_type`

```
void Connection::HandleRequest() {
    const auto cmd_type = pg_handler_->read_command_type();

```

[↑ Back to docs](connection_impl_cpp_docs.md)

### `column_count`

```
    u32 column_name_length_sum = 0;
    size_t column_count = result_table->ColumnCount();
    for (size_t idx = 0; idx < column_count; ++idx) {
```

[↑ Back to docs](connection_impl_cpp_docs.md)

### `column_id`

```
            // iterate each column_vector of the block
            for (size_t column_id = 0; column_id < column_count; ++column_id) {
               ...
```

[↑ Back to docs](connection_impl_cpp_docs.md)

### `column_name_length_sum`

```
void Connection::SendTableDescription(const std::shared_ptr<DataTable> &result_table) {
    u32 column_name_length_sum = 0;
    size_t column_count = ...
```

[↑ Back to docs](connection_impl_cpp_docs.md)

### `column_type`

```
    for (size_t idx = 0; idx < column_count; ++idx) {
        std::shared_ptr<DataType> column_type = result_table->GetColumnTypeById(idx);

```

[↑ Back to docs](connection_impl_cpp_docs.md)

### `column_vector`

```

            // iterate each column_vector of the block
            for (size_t column_id = 0; column_id < column_count; ++column_id) {
```

[↑ Back to docs](connection_impl_cpp_docs.md)

### `column_vectors`

```
            for (size_t column_id = 0; column_id < column_count; ++column_id) {
                auto &column_vector = block->column_vectors[column_id]...
```

[↑ Back to docs](connection_impl_cpp_docs.md)

### `columns`

```

    // No output columns, no need to send table description, just return.
    if (column_name_length_sum == 0)
```

[↑ Back to docs](connection_impl_cpp_docs.md)

### `command`

```
void Connection::HandleRequest() {
    const auto cmd_type = pg_handler_->read_command_type();

```

[↑ Back to docs](connection_impl_cpp_docs.md)

### `compat`

```

import std.compat;
import third_party;
```

[↑ Back to docs](connection_impl_cpp_docs.md)

### `compliance`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](connection_impl_cpp_docs.md)

### `config`

```
    std::unique_ptr<QueryContext> query_context_ptr = std::make_unique<QueryContext>(session_.get());
    query_context_ptr->Init(InfinityContext::ins...
```

[↑ Back to docs](connection_impl_cpp_docs.md)

### `connection`

```

module infinity_core:connection.impl;

```

[↑ Back to docs](connection_impl_cpp_docs.md)

### `const`

```

void Connection::HandleError(const char *error_msg) {
    std::unordered_map<PGMessageType, std::string> error_message_map;
```

[↑ Back to docs](connection_impl_cpp_docs.md)

### `copy`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](connection_impl_cpp_docs.md)


## D

### `DMY`

```
    pg_handler_->send_parameter("client_encoding", "UTF8");
    pg_handler_->send_parameter("DateStyle", "IOS, DMY");
    pg_handler_->send_ready_for_...
```

[↑ Back to docs](connection_impl_cpp_docs.md)

### `DataBlockCount`

```
    auto values_as_strings = std::vector<std::optional<std::string>>(column_count);
    size_t block_count = result_table->DataBlockCount();
    for (...
```

[↑ Back to docs](connection_impl_cpp_docs.md)

### `DataTable`

```

void Connection::SendTableDescription(const std::shared_ptr<DataTable> &result_table) {
    u32 column_name_length_sum = 0;
```

[↑ Back to docs](connection_impl_cpp_docs.md)

### `DataType`

```
    for (size_t idx = 0; idx < column_count; ++idx) {
        std::shared_ptr<DataType> column_type = result_table->GetColumnTypeById(idx);

```

[↑ Back to docs](connection_impl_cpp_docs.md)

### `DateStyle`

```
    pg_handler_->send_parameter("client_encoding", "UTF8");
    pg_handler_->send_parameter("DateStyle", "IOS, DMY");
    pg_handler_->send_ready_for_...
```

[↑ Back to docs](connection_impl_cpp_docs.md)

### `DescribeCommand`

```
        }
        case PGMessageType::kDescribeCommand: {
            LOG_TRACE("DescribeCommand");
```

[↑ Back to docs](connection_impl_cpp_docs.md)

### `Disable`

```
void Connection::Run() {
    // Disable Nagle's algorithm to reduce TCP latency, but will reduce the throughput.
    socket_->set_option(boost::asio::...
```

[↑ Back to docs](connection_impl_cpp_docs.md)

### `data`

```
import :infinity_context;
import :data_table;
import :logical_node_type;
```

[↑ Back to docs](connection_impl_cpp_docs.md)

### `data_table`

```
import :infinity_context;
import :data_table;
import :logical_node_type;
```

[↑ Back to docs](connection_impl_cpp_docs.md)

### `data_type`

```
import sparse_info;
import data_type;
import global_resource_usage;
```

[↑ Back to docs](connection_impl_cpp_docs.md)

### `default`

```
        }
        default: {
            UnrecoverableError("Unknown PG command type");
```

[↑ Back to docs](connection_impl_cpp_docs.md)

### `description`

```

    // No output columns, no need to send table description, just return.
    if (column_name_length_sum == 0)
```

[↑ Back to docs](connection_impl_cpp_docs.md)

### `distributed`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](connection_impl_cpp_docs.md)


## E

### `EmbeddingDataType`

```

                    case EmbeddingDataType::kElemBit: {
                        object_id = 1000;
```

[↑ Back to docs](connection_impl_cpp_docs.md)

### `EmbeddingInfo`

```

                auto *embedding_info = static_cast<EmbeddingInfo *>(column_type->type_info().get());
                switch (embedding_info->Type()) ...
```

[↑ Back to docs](connection_impl_cpp_docs.md)

### `ExecuteCommand`

```
        }
        case PGMessageType::kExecuteCommand: {
            LOG_TRACE("ExecuteCommand");
```

[↑ Back to docs](connection_impl_cpp_docs.md)

### `each`

```
                    case EmbeddingDataType::kElemInvalid: {
                        UnrecoverableError("Should not reach here");
                    }
```

[↑ Back to docs](connection_impl_cpp_docs.md)

### `either`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](connection_impl_cpp_docs.md)

### `else`

```
        pg_handler_->send_error_response(error_message_map);
    } else {
        // Have result
```

[↑ Back to docs](connection_impl_cpp_docs.md)

### `embedding`

```
import logical_type;
import embedding_info;
import sparse_info;
```

[↑ Back to docs](connection_impl_cpp_docs.md)

### `embedding_info`

```
import logical_type;
import embedding_info;
import sparse_info;
```

[↑ Back to docs](connection_impl_cpp_docs.md)

### `error_message_map`

```
void Connection::HandleError(const char *error_msg) {
    std::unordered_map<PGMessageType, std::string> error_message_map;
    error_message_map[PGMe...
```

[↑ Back to docs](connection_impl_cpp_docs.md)

### `error_msg`

```

void Connection::HandleError(const char *error_msg) {
    std::unordered_map<PGMessageType, std::string> error_message_map;
```

[↑ Back to docs](connection_impl_cpp_docs.md)

### `except`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](connection_impl_cpp_docs.md)

### `exception`

```
import :boost;
import :infinity_exception;
import :pg_message;
```

[↑ Back to docs](connection_impl_cpp_docs.md)

### `execute`

```

    // Start to execute the query.
    QueryResult result = query_context->Query(query);
```

[↑ Back to docs](connection_impl_cpp_docs.md)

### `express`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](connection_impl_cpp_docs.md)


## F

### `FIXME`

```

    // FIXME
    std::unique_ptr<QueryContext> query_context_ptr = std::make_unique<QueryContext>(session_.get());
```

[↑ Back to docs](connection_impl_cpp_docs.md)

### `file`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](connection_impl_cpp_docs.md)

### `fmt`

```
        } catch (const infinity::RecoverableException &e) {
            LOG_TRACE(fmt::format("Recoverable exception: {}", e.what()));
            ret...
```

[↑ Back to docs](connection_impl_cpp_docs.md)

### `for`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](connection_impl_cpp_docs.md)

### `format`

```
        } catch (const infinity::RecoverableException &e) {
            LOG_TRACE(fmt::format("Recoverable exception: {}", e.what()));
            ret...
```

[↑ Back to docs](connection_impl_cpp_docs.md)


## G

### `GetColumnNameById`

```
    for (size_t idx = 0; idx < column_count; ++idx) {
        column_name_length_sum += result_table->GetColumnNameById(idx).length();
    }
```

[↑ Back to docs](connection_impl_cpp_docs.md)

### `GetColumnTypeById`

```
    for (size_t idx = 0; idx < column_count; ++idx) {
        std::shared_ptr<DataType> column_type = result_table->GetColumnTypeById(idx);

```

[↑ Back to docs](connection_impl_cpp_docs.md)

### `GetDataBlockById`

```
    for (size_t idx = 0; idx < block_count; ++idx) {
        auto block = result_table->GetDataBlockById(idx);
        size_t row_count = block->row_c...
```

[↑ Back to docs](connection_impl_cpp_docs.md)

### `get`

```
    // FIXME
    std::unique_ptr<QueryContext> query_context_ptr = std::make_unique<QueryContext>(session_.get());
    query_context_ptr->Init(Infinit...
```

[↑ Back to docs](connection_impl_cpp_docs.md)

### `global_resource_usage`

```
import data_type;
import global_resource_usage;
import internal_types;
```

[↑ Back to docs](connection_impl_cpp_docs.md)

### `governing`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](connection_impl_cpp_docs.md)


## H

### `HandleConnection`

```

    HandleConnection();

```

[↑ Back to docs](connection_impl_cpp_docs.md)

### `HandleError`

```

void Connection::HandleError(const char *error_msg) {
    std::unordered_map<PGMessageType, std::string> error_message_map;
```

[↑ Back to docs](connection_impl_cpp_docs.md)

### `HandleRequest`

```
        try {
            HandleRequest();
        } catch (const infinity::RecoverableException &e) {
```

[↑ Back to docs](connection_impl_cpp_docs.md)

### `HandlerSimpleQuery`

```
        case PGMessageType::kSimpleQueryCommand: {
            HandlerSimpleQuery(query_context_ptr.get());
            break;
```

[↑ Back to docs](connection_impl_cpp_docs.md)

### `Have`

```
    } else {
        // Have result
        SendTableDescription(result.result_table_);
```

[↑ Back to docs](connection_impl_cpp_docs.md)

### `here`

```
                    case EmbeddingDataType::kElemInvalid: {
                        UnrecoverableError("Should not reach here");
                    }
```

[↑ Back to docs](connection_impl_cpp_docs.md)

### `https`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](connection_impl_cpp_docs.md)


## I

### `IOS`

```
    pg_handler_->send_parameter("client_encoding", "UTF8");
    pg_handler_->send_parameter("DateStyle", "IOS, DMY");
    pg_handler_->send_ready_for_...
```

[↑ Back to docs](connection_impl_cpp_docs.md)

### `Inc`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](connection_impl_cpp_docs.md)

### `InfiniFlow`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](connection_impl_cpp_docs.md)

### `Infinity`

```
    }
    SessionManager *session_mgr = InfinityContext::instance().session_manager();
    session_mgr->RemoveSessionByID(session_->session_id());
```

[↑ Back to docs](connection_impl_cpp_docs.md)

### `InfinityContext`

```
    }
    SessionManager *session_mgr = InfinityContext::instance().session_manager();
    session_mgr->RemoveSessionByID(session_->session_id());
```

[↑ Back to docs](connection_impl_cpp_docs.md)

### `Init`

```
    std::unique_ptr<QueryContext> query_context_ptr = std::make_unique<QueryContext>(session_.get());
    query_context_ptr->Init(InfinityContext::ins...
```

[↑ Back to docs](connection_impl_cpp_docs.md)

### `Invalid`

```
                    }
                    case EmbeddingDataType::kElemInvalid: {
                        UnrecoverableError("Invalid embedding data t...
```

[↑ Back to docs](connection_impl_cpp_docs.md)

### `i16`

```
        u32 object_id = 0;
        i16 object_width = 0;

```

[↑ Back to docs](connection_impl_cpp_docs.md)

### `idx`

```
    size_t column_count = result_table->ColumnCount();
    for (size_t idx = 0; idx < column_count; ++idx) {
        column_name_length_sum += result_...
```

[↑ Back to docs](connection_impl_cpp_docs.md)

### `impl`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](connection_impl_cpp_docs.md)

### `implied`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](connection_impl_cpp_docs.md)

### `import`

```

import :connection;
import :pg_protocol_handler;
```

[↑ Back to docs](connection_impl_cpp_docs.md)

### `infinity`

```

module infinity_core:connection.impl;

```

[↑ Back to docs](connection_impl_cpp_docs.md)

### `infinity_context`

```
import :pg_message;
import :infinity_context;
import :data_table;
```

[↑ Back to docs](connection_impl_cpp_docs.md)

### `infinity_core`

```

module infinity_core:connection.impl;

```

[↑ Back to docs](connection_impl_cpp_docs.md)

### `infinity_exception`

```
import :boost;
import :infinity_exception;
import :pg_message;
```

[↑ Back to docs](connection_impl_cpp_docs.md)

### `instance`

```
    }
    SessionManager *session_mgr = InfinityContext::instance().session_manager();
    session_mgr->RemoveSessionByID(session_->session_id());
```

[↑ Back to docs](connection_impl_cpp_docs.md)

### `internal_types`

```
import global_resource_usage;
import internal_types;

```

[↑ Back to docs](connection_impl_cpp_docs.md)

### `io_context`

```

Connection::Connection(boost::asio::io_context &io_context)
    : socket_(std::make_shared<boost::asio::ip::tcp::socket>(io_context)), pg_handler_(st...
```

[↑ Back to docs](connection_impl_cpp_docs.md)

### `iterate`

```

            // iterate each column_vector of the block
            for (size_t column_id = 0; column_id < column_count; ++column_id) {
```

[↑ Back to docs](connection_impl_cpp_docs.md)


## J

### `just`

```

    // No output columns, no need to send table description, just return.
    if (column_name_length_sum == 0)
```

[↑ Back to docs](connection_impl_cpp_docs.md)


## K

### `KIND`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](connection_impl_cpp_docs.md)


## L

### `LICENSE`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](connection_impl_cpp_docs.md)

### `LOG_ERROR`

```
    error_message_map[PGMessageType::kHumanReadableError] = error_msg;
    LOG_ERROR(error_msg);
    pg_handler_->send_error_response(error_message_ma...
```

[↑ Back to docs](connection_impl_cpp_docs.md)

### `LOG_TRACE`

```
        } catch (const infinity::RecoverableException &e) {
            LOG_TRACE(fmt::format("Recoverable exception: {}", e.what()));
            ret...
```

[↑ Back to docs](connection_impl_cpp_docs.md)

### `License`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](connection_impl_cpp_docs.md)

### `Licensed`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](connection_impl_cpp_docs.md)

### `LogicalNodeType`

```
    switch (query_result.root_operator_type_) {
        case LogicalNodeType::kInsert: {
            message = query_result.ToString();
```

[↑ Back to docs](connection_impl_cpp_docs.md)

### `LogicalType`

```
        switch (column_type->type()) {
            case LogicalType::kBoolean: {
                object_id = 16;
```

[↑ Back to docs](connection_impl_cpp_docs.md)

### `language`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](connection_impl_cpp_docs.md)

### `latency`

```
void Connection::Run() {
    // Disable Nagle's algorithm to reduce TCP latency, but will reduce the throughput.
    socket_->set_option(boost::asio::...
```

[↑ Back to docs](connection_impl_cpp_docs.md)

### `law`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](connection_impl_cpp_docs.md)

### `length`

```
void Connection::HandleConnection() {
    const auto body_length = pg_handler_->read_startup_header();

```

[↑ Back to docs](connection_impl_cpp_docs.md)

### `licenses`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](connection_impl_cpp_docs.md)

### `limitations`

```
// See the License for the specific language governing permissions and
// limitations under the License.

```

[↑ Back to docs](connection_impl_cpp_docs.md)

### `logical_node_type`

```
import :data_table;
import :logical_node_type;
import :session_manager;
```

[↑ Back to docs](connection_impl_cpp_docs.md)

### `logical_type`

```
import type_info;
import logical_type;
import embedding_info;
```

[↑ Back to docs](connection_impl_cpp_docs.md)


## M

### `maintenance`

```
    if (remote_session == nullptr) {
        HandleError("Infinity is running under maintenance mode, only one connection is allowed.");
        retur...
```

[↑ Back to docs](connection_impl_cpp_docs.md)

### `make_shared`

```
Connection::Connection(boost::asio::io_context &io_context)
    : socket_(std::make_shared<boost::asio::ip::tcp::socket>(io_context)), pg_handler_(std...
```

[↑ Back to docs](connection_impl_cpp_docs.md)

### `make_unique`

```
    // FIXME
    std::unique_ptr<QueryContext> query_context_ptr = std::make_unique<QueryContext>(session_.get());
    query_context_ptr->Init(Infinit...
```

[↑ Back to docs](connection_impl_cpp_docs.md)

### `may`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](connection_impl_cpp_docs.md)

### `message`

```
import :infinity_exception;
import :pg_message;
import :infinity_context;
```

[↑ Back to docs](connection_impl_cpp_docs.md)

### `mode`

```
    if (remote_session == nullptr) {
        HandleError("Infinity is running under maintenance mode, only one connection is allowed.");
        retur...
```

[↑ Back to docs](connection_impl_cpp_docs.md)

### `module`

```

module;

```

[↑ Back to docs](connection_impl_cpp_docs.md)

### `move`

```
    SessionManager *session_mgr = InfinityContext::instance().session_manager();
    session_mgr->RemoveSessionByID(session_->session_id());
}
```

[↑ Back to docs](connection_impl_cpp_docs.md)


## N

### `Nagle`

```
void Connection::Run() {
    // Disable Nagle's algorithm to reduce TCP latency, but will reduce the throughput.
    socket_->set_option(boost::asio::...
```

[↑ Back to docs](connection_impl_cpp_docs.md)

### `Not`

```
                if (column_type->type_info()->type() != TypeInfoType::kEmbedding) {
                    UnrecoverableError("Not embedding type");
    ...
```

[↑ Back to docs](connection_impl_cpp_docs.md)

### `namespace`

```

namespace infinity {

```

[↑ Back to docs](connection_impl_cpp_docs.md)

### `need`

```

    // No output columns, no need to send table description, just return.
    if (column_name_length_sum == 0)
```

[↑ Back to docs](connection_impl_cpp_docs.md)

### `no_delay`

```
    // Disable Nagle's algorithm to reduce TCP latency, but will reduce the throughput.
    socket_->set_option(boost::asio::ip::tcp::no_delay(true));...
```

[↑ Back to docs](connection_impl_cpp_docs.md)

### `not`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](connection_impl_cpp_docs.md)

### `null`

```
Connection::~Connection() {
    if (session_ == nullptr) {
        // To avoid null ptr access
```

[↑ Back to docs](connection_impl_cpp_docs.md)

### `nullptr`

```
Connection::~Connection() {
    if (session_ == nullptr) {
        // To avoid null ptr access
```

[↑ Back to docs](connection_impl_cpp_docs.md)


## O

### `object_id`

```

        u32 object_id = 0;
        i16 object_width = 0;
```

[↑ Back to docs](connection_impl_cpp_docs.md)

### `object_width`

```
        u32 object_id = 0;
        i16 object_width = 0;

```

[↑ Back to docs](connection_impl_cpp_docs.md)

### `obtain`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](connection_impl_cpp_docs.md)

### `one`

```
    if (remote_session == nullptr) {
        HandleError("Infinity is running under maintenance mode, only one connection is allowed.");
        retur...
```

[↑ Back to docs](connection_impl_cpp_docs.md)

### `only`

```
    if (remote_session == nullptr) {
        HandleError("Infinity is running under maintenance mode, only one connection is allowed.");
        retur...
```

[↑ Back to docs](connection_impl_cpp_docs.md)

### `optional`

```
    size_t column_count = result_table->ColumnCount();
    auto values_as_strings = std::vector<std::optional<std::string>>(column_count);
    size_t ...
```

[↑ Back to docs](connection_impl_cpp_docs.md)

### `org`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](connection_impl_cpp_docs.md)

### `output`

```

    // No output columns, no need to send table description, just return.
    if (column_name_length_sum == 0)
```

[↑ Back to docs](connection_impl_cpp_docs.md)


## P

### `PGMessageType`

```
void Connection::HandleError(const char *error_msg) {
    std::unordered_map<PGMessageType, std::string> error_message_map;
    error_message_map[PGMe...
```

[↑ Back to docs](connection_impl_cpp_docs.md)

### `PGProtocolHandler`

```
Connection::Connection(boost::asio::io_context &io_context)
    : socket_(std::make_shared<boost::asio::ip::tcp::socket>(io_context)), pg_handler_(std...
```

[↑ Back to docs](connection_impl_cpp_docs.md)

### `ParseCommand`

```
        }
        case PGMessageType::kParseCommand: {
            LOG_TRACE("ParseCommand");
```

[↑ Back to docs](connection_impl_cpp_docs.md)

### `permissions`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](connection_impl_cpp_docs.md)

### `persistence_manager`

```
                            InfinityContext::instance().session_manager(),
                            InfinityContext::instance().persistence_manager...
```

[↑ Back to docs](connection_impl_cpp_docs.md)

### `pg_handler_`

```
Connection::Connection(boost::asio::io_context &io_context)
    : socket_(std::make_shared<boost::asio::ip::tcp::socket>(io_context)), pg_handler_(std...
```

[↑ Back to docs](connection_impl_cpp_docs.md)

### `pg_message`

```
import :infinity_exception;
import :pg_message;
import :infinity_context;
```

[↑ Back to docs](connection_impl_cpp_docs.md)

### `pg_protocol_handler`

```
import :connection;
import :pg_protocol_handler;
import :boost;
```

[↑ Back to docs](connection_impl_cpp_docs.md)

### `port`

```

import :connection;
import :pg_protocol_handler;
```

[↑ Back to docs](connection_impl_cpp_docs.md)

### `ptr`

```
Connection::~Connection() {
    if (session_ == nullptr) {
        // To avoid null ptr access
```

[↑ Back to docs](connection_impl_cpp_docs.md)


## Q

### `Query`

```
    // FIXME
    std::unique_ptr<QueryContext> query_context_ptr = std::make_unique<QueryContext>(session_.get());
    query_context_ptr->Init(Infinit...
```

[↑ Back to docs](connection_impl_cpp_docs.md)

### `QueryContext`

```
    // FIXME
    std::unique_ptr<QueryContext> query_context_ptr = std::make_unique<QueryContext>(session_.get());
    query_context_ptr->Init(Infinit...
```

[↑ Back to docs](connection_impl_cpp_docs.md)

### `QueryResult`

```
    // Start to execute the query.
    QueryResult result = query_context->Query(query);

```

[↑ Back to docs](connection_impl_cpp_docs.md)

### `query`

```
import :session_manager;
import :query_context;

```

[↑ Back to docs](connection_impl_cpp_docs.md)

### `query_context`

```
import :session_manager;
import :query_context;

```

[↑ Back to docs](connection_impl_cpp_docs.md)

### `query_context_ptr`

```
    // FIXME
    std::unique_ptr<QueryContext> query_context_ptr = std::make_unique<QueryContext>(session_.get());
    query_context_ptr->Init(Infinit...
```

[↑ Back to docs](connection_impl_cpp_docs.md)

### `query_result`

```

void Connection::SendQueryResponse(const QueryResult &query_result) {

```

[↑ Back to docs](connection_impl_cpp_docs.md)


## R

### `Recoverable`

```
            HandleRequest();
        } catch (const infinity::RecoverableException &e) {
            LOG_TRACE(fmt::format("Recoverable exception: {}"...
```

[↑ Back to docs](connection_impl_cpp_docs.md)

### `RecoverableException`

```
            HandleRequest();
        } catch (const infinity::RecoverableException &e) {
            LOG_TRACE(fmt::format("Recoverable exception: {}"...
```

[↑ Back to docs](connection_impl_cpp_docs.md)

### `RemoteSession`

```
    SessionManager *session_manager = InfinityContext::instance().session_manager();
    std::shared_ptr<RemoteSession> remote_session = session_manag...
```

[↑ Back to docs](connection_impl_cpp_docs.md)

### `RemoveSessionByID`

```
    SessionManager *session_mgr = InfinityContext::instance().session_manager();
    session_mgr->RemoveSessionByID(session_->session_id());
}
```

[↑ Back to docs](connection_impl_cpp_docs.md)

### `Response`

```

    // Response to the result message to client
    if (result.result_table_.get() == nullptr) {
```

[↑ Back to docs](connection_impl_cpp_docs.md)

### `Run`

```

void Connection::Run() {
    // Disable Nagle's algorithm to reduce TCP latency, but will reduce the throughput.
```

[↑ Back to docs](connection_impl_cpp_docs.md)

### `reach`

```
                    case EmbeddingDataType::kElemInvalid: {
                        UnrecoverableError("Should not reach here");
                    }
```

[↑ Back to docs](connection_impl_cpp_docs.md)

### `read_command_body`

```
void Connection::HandlerSimpleQuery(QueryContext *query_context) {
    const std::string &query = pg_handler_->read_command_body();
    LOG_TRACE(fmt:...
```

[↑ Back to docs](connection_impl_cpp_docs.md)

### `read_command_type`

```
void Connection::HandleRequest() {
    const auto cmd_type = pg_handler_->read_command_type();

```

[↑ Back to docs](connection_impl_cpp_docs.md)

### `read_startup_body`

```

    pg_handler_->read_startup_body(body_length);
    pg_handler_->send_authentication();
```

[↑ Back to docs](connection_impl_cpp_docs.md)

### `read_startup_header`

```
void Connection::HandleConnection() {
    const auto body_length = pg_handler_->read_startup_header();

```

[↑ Back to docs](connection_impl_cpp_docs.md)

### `reduce`

```
void Connection::Run() {
    // Disable Nagle's algorithm to reduce TCP latency, but will reduce the throughput.
    socket_->set_option(boost::asio::...
```

[↑ Back to docs](connection_impl_cpp_docs.md)

### `remote_endpoint`

```

    session_->SetClientInfo(socket_->remote_endpoint().address().to_string(), socket_->remote_endpoint().port());

```

[↑ Back to docs](connection_impl_cpp_docs.md)

### `remote_session`

```
    SessionManager *session_manager = InfinityContext::instance().session_manager();
    std::shared_ptr<RemoteSession> remote_session = session_manag...
```

[↑ Back to docs](connection_impl_cpp_docs.md)

### `required`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](connection_impl_cpp_docs.md)

### `reserved`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](connection_impl_cpp_docs.md)

### `resource_manager`

```
                            InfinityContext::instance().storage(),
                            InfinityContext::instance().resource_manager(),
       ...
```

[↑ Back to docs](connection_impl_cpp_docs.md)

### `result`

```
    // Start to execute the query.
    QueryResult result = query_context->Query(query);

```

[↑ Back to docs](connection_impl_cpp_docs.md)

### `result_msg`

```
        case LogicalNodeType::kCompact: {
            message = *query_result.result_table_->result_msg();
            break;
```

[↑ Back to docs](connection_impl_cpp_docs.md)

### `result_table`

```
    // Response to the result message to client
    if (result.result_table_.get() == nullptr) {
        std::unordered_map<PGMessageType, std::string...
```

[↑ Back to docs](connection_impl_cpp_docs.md)

### `result_table_`

```
    // Response to the result message to client
    if (result.result_table_.get() == nullptr) {
        std::unordered_map<PGMessageType, std::string...
```

[↑ Back to docs](connection_impl_cpp_docs.md)

### `return`

```
        // To avoid null ptr access
        return;
    }
```

[↑ Back to docs](connection_impl_cpp_docs.md)

### `rights`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](connection_impl_cpp_docs.md)

### `root_operator_type_`

```
    std::string message;
    switch (query_result.root_operator_type_) {
        case LogicalNodeType::kInsert: {
```

[↑ Back to docs](connection_impl_cpp_docs.md)

### `row_count`

```
        auto block = result_table->GetDataBlockById(idx);
        size_t row_count = block->row_count();

```

[↑ Back to docs](connection_impl_cpp_docs.md)

### `row_id`

```

        for (size_t row_id = 0; row_id < row_count; ++row_id) {
            size_t string_length_sum = 0;
```

[↑ Back to docs](connection_impl_cpp_docs.md)

### `running`

```
    if (remote_session == nullptr) {
        HandleError("Infinity is running under maintenance mode, only one connection is allowed.");
        retur...
```

[↑ Back to docs](connection_impl_cpp_docs.md)


## S

### `SELECT`

```
        default: {
            message = fmt::format("SELECT {}", std::to_string(query_result.result_table_->row_count()));
        }
```

[↑ Back to docs](connection_impl_cpp_docs.md)

### `See`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](connection_impl_cpp_docs.md)

### `SendComplete`

```

    pg_handler_->SendComplete(message);
}
```

[↑ Back to docs](connection_impl_cpp_docs.md)

### `SendData`

```
            }
            pg_handler_->SendData(values_as_strings, string_length_sum);
        }
```

[↑ Back to docs](connection_impl_cpp_docs.md)

### `SendDescription`

```

    pg_handler_->SendDescriptionHeader(column_name_length_sum, column_count);

```

[↑ Back to docs](connection_impl_cpp_docs.md)

### `SendDescriptionHeader`

```

    pg_handler_->SendDescriptionHeader(column_name_length_sum, column_count);

```

[↑ Back to docs](connection_impl_cpp_docs.md)

### `SendQueryResponse`

```
        SendTableDescription(result.result_table_);
        SendQueryResponse(result);
    }
```

[↑ Back to docs](connection_impl_cpp_docs.md)

### `SendTableDescription`

```
        // Have result
        SendTableDescription(result.result_table_);
        SendQueryResponse(result);
```

[↑ Back to docs](connection_impl_cpp_docs.md)

### `SessionManager`

```
    }
    SessionManager *session_mgr = InfinityContext::instance().session_manager();
    session_mgr->RemoveSessionByID(session_->session_id());
```

[↑ Back to docs](connection_impl_cpp_docs.md)

### `SetClientInfo`

```

    session_->SetClientInfo(socket_->remote_endpoint().address().to_string(), socket_->remote_endpoint().port());

```

[↑ Back to docs](connection_impl_cpp_docs.md)

### `Should`

```
                    case EmbeddingDataType::kElemInvalid: {
                        UnrecoverableError("Should not reach here");
                    }
```

[↑ Back to docs](connection_impl_cpp_docs.md)

### `SparseInfo`

```
                }
                switch (const auto *sparse_info = static_cast<SparseInfo *>(column_type->type_info().get()); sparse_info->DataType()...
```

[↑ Back to docs](connection_impl_cpp_docs.md)

### `Start`

```

    // Start to execute the query.
    QueryResult result = query_context->Query(query);
```

[↑ Back to docs](connection_impl_cpp_docs.md)

### `SyncCommand`

```
        }
        case PGMessageType::kSyncCommand: {
            LOG_TRACE("SyncCommand");
```

[↑ Back to docs](connection_impl_cpp_docs.md)

### `send`

```
    LOG_ERROR(error_msg);
    pg_handler_->send_error_response(error_message_map);
    pg_handler_->send_ready_for_query();
```

[↑ Back to docs](connection_impl_cpp_docs.md)

### `send_authentication`

```
    pg_handler_->read_startup_body(body_length);
    pg_handler_->send_authentication();
    pg_handler_->send_parameter("server_version", "14");
```

[↑ Back to docs](connection_impl_cpp_docs.md)

### `send_error_response`

```
    LOG_ERROR(error_msg);
    pg_handler_->send_error_response(error_message_map);
    pg_handler_->send_ready_for_query();
```

[↑ Back to docs](connection_impl_cpp_docs.md)

### `send_parameter`

```
    pg_handler_->send_authentication();
    pg_handler_->send_parameter("server_version", "14");
    pg_handler_->send_parameter("server_encoding", "U...
```

[↑ Back to docs](connection_impl_cpp_docs.md)

### `send_ready_for_query`

```
    pg_handler_->send_error_response(error_message_map);
    pg_handler_->send_ready_for_query();
}
```

[↑ Back to docs](connection_impl_cpp_docs.md)

### `server_encoding`

```
    pg_handler_->send_parameter("server_version", "14");
    pg_handler_->send_parameter("server_encoding", "UTF8");
    pg_handler_->send_parameter("...
```

[↑ Back to docs](connection_impl_cpp_docs.md)

### `server_version`

```
    pg_handler_->send_authentication();
    pg_handler_->send_parameter("server_version", "14");
    pg_handler_->send_parameter("server_encoding", "U...
```

[↑ Back to docs](connection_impl_cpp_docs.md)

### `session_`

```
import :logical_node_type;
import :session_manager;
import :query_context;
```

[↑ Back to docs](connection_impl_cpp_docs.md)

### `session_id`

```
    SessionManager *session_mgr = InfinityContext::instance().session_manager();
    session_mgr->RemoveSessionByID(session_->session_id());
}
```

[↑ Back to docs](connection_impl_cpp_docs.md)

### `session_manager`

```
import :logical_node_type;
import :session_manager;
import :query_context;
```

[↑ Back to docs](connection_impl_cpp_docs.md)

### `session_mgr`

```
    }
    SessionManager *session_mgr = InfinityContext::instance().session_manager();
    session_mgr->RemoveSessionByID(session_->session_id());
```

[↑ Back to docs](connection_impl_cpp_docs.md)

### `set_option`

```
    // Disable Nagle's algorithm to reduce TCP latency, but will reduce the throughput.
    socket_->set_option(boost::asio::ip::tcp::no_delay(true));...
```

[↑ Back to docs](connection_impl_cpp_docs.md)

### `shared_ptr`

```
    SessionManager *session_manager = InfinityContext::instance().session_manager();
    std::shared_ptr<RemoteSession> remote_session = session_manag...
```

[↑ Back to docs](connection_impl_cpp_docs.md)

### `size`

```
    u32 column_name_length_sum = 0;
    size_t column_count = result_table->ColumnCount();
    for (size_t idx = 0; idx < column_count; ++idx) {
```

[↑ Back to docs](connection_impl_cpp_docs.md)

### `size_t`

```
    u32 column_name_length_sum = 0;
    size_t column_count = result_table->ColumnCount();
    for (size_t idx = 0; idx < column_count; ++idx) {
```

[↑ Back to docs](connection_impl_cpp_docs.md)

### `socket`

```
Connection::Connection(boost::asio::io_context &io_context)
    : socket_(std::make_shared<boost::asio::ip::tcp::socket>(io_context)), pg_handler_(std...
```

[↑ Back to docs](connection_impl_cpp_docs.md)

### `socket_`

```
Connection::Connection(boost::asio::io_context &io_context)
    : socket_(std::make_shared<boost::asio::ip::tcp::socket>(io_context)), pg_handler_(std...
```

[↑ Back to docs](connection_impl_cpp_docs.md)

### `software`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](connection_impl_cpp_docs.md)

### `sparse`

```
import embedding_info;
import sparse_info;
import data_type;
```

[↑ Back to docs](connection_impl_cpp_docs.md)

### `sparse_info`

```
import embedding_info;
import sparse_info;
import data_type;
```

[↑ Back to docs](connection_impl_cpp_docs.md)

### `specific`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](connection_impl_cpp_docs.md)

### `static_cast`

```

                auto *embedding_info = static_cast<EmbeddingInfo *>(column_type->type_info().get());
                switch (embedding_info->Type()) ...
```

[↑ Back to docs](connection_impl_cpp_docs.md)

### `status_`

```
        std::unordered_map<PGMessageType, std::string> error_message_map;
        error_message_map[PGMessageType::kHumanReadableError] = result.statu...
```

[↑ Back to docs](connection_impl_cpp_docs.md)

### `std`

```

import std.compat;
import third_party;
```

[↑ Back to docs](connection_impl_cpp_docs.md)

### `storage`

```
                            InfinityContext::instance().task_scheduler(),
                            InfinityContext::instance().storage(),
         ...
```

[↑ Back to docs](connection_impl_cpp_docs.md)

### `string`

```
void Connection::HandleError(const char *error_msg) {
    std::unordered_map<PGMessageType, std::string> error_message_map;
    error_message_map[PGMe...
```

[↑ Back to docs](connection_impl_cpp_docs.md)

### `string_length_sum`

```
        for (size_t row_id = 0; row_id < row_count; ++row_id) {
            size_t string_length_sum = 0;

```

[↑ Back to docs](connection_impl_cpp_docs.md)

### `string_value`

```
                auto &column_vector = block->column_vectors[column_id];
                const std::string string_value = column_vector->ToString(row_i...
```

[↑ Back to docs](connection_impl_cpp_docs.md)

### `switch`

```

    switch (cmd_type) {
        case PGMessageType::kBindCommand: {
```

[↑ Back to docs](connection_impl_cpp_docs.md)


## T

### `TCP`

```
void Connection::Run() {
    // Disable Nagle's algorithm to reduce TCP latency, but will reduce the throughput.
    socket_->set_option(boost::asio::...
```

[↑ Back to docs](connection_impl_cpp_docs.md)

### `ToString`

```
                auto &column_vector = block->column_vectors[column_id];
                const std::string string_value = column_vector->ToString(row_i...
```

[↑ Back to docs](connection_impl_cpp_docs.md)

### `Type`

```
void Connection::HandleError(const char *error_msg) {
    std::unordered_map<PGMessageType, std::string> error_message_map;
    error_message_map[PGMe...
```

[↑ Back to docs](connection_impl_cpp_docs.md)

### `TypeInfoType`

```
            case LogicalType::kEmbedding: {
                if (column_type->type_info()->type() != TypeInfoType::kEmbedding) {
                    Un...
```

[↑ Back to docs](connection_impl_cpp_docs.md)

### `table`

```
import :infinity_context;
import :data_table;
import :logical_node_type;
```

[↑ Back to docs](connection_impl_cpp_docs.md)

### `task_scheduler`

```
    query_context_ptr->Init(InfinityContext::instance().config(),
                            InfinityContext::instance().task_scheduler(),
          ...
```

[↑ Back to docs](connection_impl_cpp_docs.md)

### `tcp`

```
Connection::Connection(boost::asio::io_context &io_context)
    : socket_(std::make_shared<boost::asio::ip::tcp::socket>(io_context)), pg_handler_(std...
```

[↑ Back to docs](connection_impl_cpp_docs.md)

### `terminate_connection_`

```

    while (!terminate_connection_) {
        try {
```

[↑ Back to docs](connection_impl_cpp_docs.md)

### `the`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](connection_impl_cpp_docs.md)

### `third_party`

```
import std.compat;
import third_party;

```

[↑ Back to docs](connection_impl_cpp_docs.md)

### `this`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](connection_impl_cpp_docs.md)

### `throughput`

```
void Connection::Run() {
    // Disable Nagle's algorithm to reduce TCP latency, but will reduce the throughput.
    socket_->set_option(boost::asio::...
```

[↑ Back to docs](connection_impl_cpp_docs.md)

### `to_string`

```

    session_->SetClientInfo(socket_->remote_endpoint().address().to_string(), socket_->remote_endpoint().port());

```

[↑ Back to docs](connection_impl_cpp_docs.md)

### `true`

```
    // Disable Nagle's algorithm to reduce TCP latency, but will reduce the throughput.
    socket_->set_option(boost::asio::ip::tcp::no_delay(true));...
```

[↑ Back to docs](connection_impl_cpp_docs.md)

### `try`

```
    while (!terminate_connection_) {
        try {
            HandleRequest();
```

[↑ Back to docs](connection_impl_cpp_docs.md)

### `type`

```
import :data_table;
import :logical_node_type;
import :session_manager;
```

[↑ Back to docs](connection_impl_cpp_docs.md)

### `type_info`

```

import type_info;
import logical_type;
```

[↑ Back to docs](connection_impl_cpp_docs.md)


## U

### `UTF8`

```
    pg_handler_->send_parameter("server_version", "14");
    pg_handler_->send_parameter("server_encoding", "UTF8");
    pg_handler_->send_parameter("...
```

[↑ Back to docs](connection_impl_cpp_docs.md)

### `Unexpected`

```
            default: {
                LOG_ERROR("Unexpected type");
                UnrecoverableError("Unexpected type");
```

[↑ Back to docs](connection_impl_cpp_docs.md)

### `Unknown`

```
        default: {
            UnrecoverableError("Unknown PG command type");
        }
```

[↑ Back to docs](connection_impl_cpp_docs.md)

### `Unless`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](connection_impl_cpp_docs.md)

### `UnrecoverableError`

```
        default: {
            UnrecoverableError("Unknown PG command type");
        }
```

[↑ Back to docs](connection_impl_cpp_docs.md)

### `UnrecoverableException`

```
            return;
        } catch (const infinity::UnrecoverableException &e) {
            HandleError(e.what());
```

[↑ Back to docs](connection_impl_cpp_docs.md)

### `u32`

```
void Connection::SendTableDescription(const std::shared_ptr<DataTable> &result_table) {
    u32 column_name_length_sum = 0;
    size_t column_count = ...
```

[↑ Back to docs](connection_impl_cpp_docs.md)

### `under`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](connection_impl_cpp_docs.md)

### `unique_ptr`

```
    // FIXME
    std::unique_ptr<QueryContext> query_context_ptr = std::make_unique<QueryContext>(session_.get());
    query_context_ptr->Init(Infinit...
```

[↑ Back to docs](connection_impl_cpp_docs.md)

### `unordered_map`

```
void Connection::HandleError(const char *error_msg) {
    std::unordered_map<PGMessageType, std::string> error_message_map;
    error_message_map[PGMe...
```

[↑ Back to docs](connection_impl_cpp_docs.md)

### `use`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](connection_impl_cpp_docs.md)


## V

### `Version`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](connection_impl_cpp_docs.md)

### `values_as_strings`

```
    size_t column_count = result_table->ColumnCount();
    auto values_as_strings = std::vector<std::optional<std::string>>(column_count);
    size_t ...
```

[↑ Back to docs](connection_impl_cpp_docs.md)

### `vector`

```
    size_t column_count = result_table->ColumnCount();
    auto values_as_strings = std::vector<std::optional<std::string>>(column_count);
    size_t ...
```

[↑ Back to docs](connection_impl_cpp_docs.md)

### `void`

```
    if (session_ == nullptr) {
        // To avoid null ptr access
        return;
```

[↑ Back to docs](connection_impl_cpp_docs.md)


## W

### `WARRANTIES`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](connection_impl_cpp_docs.md)

### `WITHOUT`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](connection_impl_cpp_docs.md)

### `what`

```
        } catch (const infinity::RecoverableException &e) {
            LOG_TRACE(fmt::format("Recoverable exception: {}", e.what()));
            ret...
```

[↑ Back to docs](connection_impl_cpp_docs.md)

### `while`

```

    while (!terminate_connection_) {
        try {
```

[↑ Back to docs](connection_impl_cpp_docs.md)

### `will`

```
void Connection::Run() {
    // Disable Nagle's algorithm to reduce TCP latency, but will reduce the throughput.
    socket_->set_option(boost::asio::...
```

[↑ Back to docs](connection_impl_cpp_docs.md)

### `with`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](connection_impl_cpp_docs.md)

### `writing`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](connection_impl_cpp_docs.md)

### `www`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](connection_impl_cpp_docs.md)


## Y

### `You`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](connection_impl_cpp_docs.md)

### `you`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](connection_impl_cpp_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
