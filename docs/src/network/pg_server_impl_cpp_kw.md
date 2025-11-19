# Keywords Index: pg_server_impl.cpp

**Source:** `src/network/pg_server_impl.cpp`
**Total Keywords:** 159

---


## A

### `ANY`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](pg_server_impl_cpp_docs.md)

### `All`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](pg_server_impl_cpp_docs.md)

### `Apache`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](pg_server_impl_cpp_docs.md)

### `acceptor`

```
    io_context_ptr_ = std::make_unique<boost::asio::io_context>();
    acceptor_ptr_ = std::make_unique<boost::asio::ip::tcp::acceptor>(*io_context_pt...
```

[↑ Back to docs](pg_server_impl_cpp_docs.md)

### `acceptor_ptr_`

```
    io_context_ptr_ = std::make_unique<boost::asio::io_context>();
    acceptor_ptr_ = std::make_unique<boost::asio::ip::tcp::acceptor>(*io_context_pt...
```

[↑ Back to docs](pg_server_impl_cpp_docs.md)

### `address`

```
    boost::system::error_code error;
    boost::asio::ip::address address = boost::asio::ip::make_address(pg_listen_addr, error);
    if (error) {
```

[↑ Back to docs](pg_server_impl_cpp_docs.md)

### `agreed`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](pg_server_impl_cpp_docs.md)

### `and`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](pg_server_impl_cpp_docs.md)

### `apache`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](pg_server_impl_cpp_docs.md)

### `applicable`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](pg_server_impl_cpp_docs.md)

### `asio`

```
    boost::system::error_code error;
    boost::asio::ip::address address = boost::asio::ip::make_address(pg_listen_addr, error);
    if (error) {
```

[↑ Back to docs](pg_server_impl_cpp_docs.md)

### `async_accept`

```
    std::shared_ptr<Connection> connection_ptr = std::make_shared<Connection>(*io_context_ptr_);
    acceptor_ptr_->async_accept(*(connection_ptr->soc...
```

[↑ Back to docs](pg_server_impl_cpp_docs.md)

### `auto`

```
    {
        auto expected = PGServerStatus::kStopped;
        if (!status_.compare_exchange_strong(expected, PGServerStatus::kStarting)) {
```

[↑ Back to docs](pg_server_impl_cpp_docs.md)


## B

### `BASIS`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](pg_server_impl_cpp_docs.md)

### `bind`

```
    std::shared_ptr<Connection> connection_ptr = std::make_shared<Connection>(*io_context_ptr_);
    acceptor_ptr_->async_accept(*(connection_ptr->soc...
```

[↑ Back to docs](pg_server_impl_cpp_docs.md)

### `bool`

```
void PGServer::StartConnection(std::shared_ptr<Connection> &connection) {
    bool started = status_ == PGServerStatus::kRunning;
    if (started) {
```

[↑ Back to docs](pg_server_impl_cpp_docs.md)

### `boost`

```
import :infinity_context;
import :boost;
import :infinity_exception;
```

[↑ Back to docs](pg_server_impl_cpp_docs.md)


## C

### `CONDITIONS`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](pg_server_impl_cpp_docs.md)

### `Connection`

```
    acceptor_ptr_ = std::make_unique<boost::asio::ip::tcp::acceptor>(*io_context_ptr_, boost::asio::ip::tcp::endpoint(address, pg_port));
    CreateCo...
```

[↑ Back to docs](pg_server_impl_cpp_docs.md)

### `Copyright`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](pg_server_impl_cpp_docs.md)

### `CreateConnection`

```
    acceptor_ptr_ = std::make_unique<boost::asio::ip::tcp::acceptor>(*io_context_ptr_, boost::asio::ip::tcp::endpoint(address, pg_port));
    CreateCo...
```

[↑ Back to docs](pg_server_impl_cpp_docs.md)

### `catch`

```
                connection->Run();
            } catch (...) {
                std::string ip_address;
```

[↑ Back to docs](pg_server_impl_cpp_docs.md)

### `close`

```
    io_context_ptr_->stop();
    acceptor_ptr_->close();

```

[↑ Back to docs](pg_server_impl_cpp_docs.md)

### `closed`

```
                connection->GetClientInfo(ip_address, port);
                LOG_ERROR(fmt::format("closed connection with {}:{} due to exception", ip...
```

[↑ Back to docs](pg_server_impl_cpp_docs.md)

### `compare_exchange_strong`

```
        auto expected = PGServerStatus::kStopped;
        if (!status_.compare_exchange_strong(expected, PGServerStatus::kStarting)) {
            Unr...
```

[↑ Back to docs](pg_server_impl_cpp_docs.md)

### `compliance`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](pg_server_impl_cpp_docs.md)

### `config`

```
    }
    u16 pg_port = InfinityContext::instance().config()->PostgresPort();
    const std::string &pg_listen_addr = InfinityContext::instance().conf...
```

[↑ Back to docs](pg_server_impl_cpp_docs.md)

### `connect`

```
import :infinity_exception;
import :connection;

```

[↑ Back to docs](pg_server_impl_cpp_docs.md)

### `connection`

```
import :infinity_exception;
import :connection;

```

[↑ Back to docs](pg_server_impl_cpp_docs.md)

### `connection_ptr`

```
void PGServer::CreateConnection() {
    std::shared_ptr<Connection> connection_ptr = std::make_shared<Connection>(*io_context_ptr_);
    acceptor_ptr_...
```

[↑ Back to docs](pg_server_impl_cpp_docs.md)

### `connection_thread`

```
    if (started) {
        std::thread connection_thread([connection = connection, &num_running_connections = this->running_connection_count_]() mutab...
```

[↑ Back to docs](pg_server_impl_cpp_docs.md)

### `const`

```
    u16 pg_port = InfinityContext::instance().config()->PostgresPort();
    const std::string &pg_listen_addr = InfinityContext::instance().config()->...
```

[↑ Back to docs](pg_server_impl_cpp_docs.md)

### `copy`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](pg_server_impl_cpp_docs.md)


## D

### `detach`

```
        });
        connection_thread.detach();
        CreateConnection();
```

[↑ Back to docs](pg_server_impl_cpp_docs.md)

### `disconnected`

```

            // User disconnected
            connection.reset();
```

[↑ Back to docs](pg_server_impl_cpp_docs.md)

### `distributed`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](pg_server_impl_cpp_docs.md)

### `due`

```
                connection->GetClientInfo(ip_address, port);
                LOG_ERROR(fmt::format("closed connection with {}:{} due to exception", ip...
```

[↑ Back to docs](pg_server_impl_cpp_docs.md)


## E

### `either`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](pg_server_impl_cpp_docs.md)

### `else`

```
                return;
            } else {
                UnrecoverableError(fmt::format("PGServer in unexpected state: {}", u8(expected)));
```

[↑ Back to docs](pg_server_impl_cpp_docs.md)

### `endpoint`

```
    io_context_ptr_ = std::make_unique<boost::asio::io_context>();
    acceptor_ptr_ = std::make_unique<boost::asio::ip::tcp::acceptor>(*io_context_pt...
```

[↑ Back to docs](pg_server_impl_cpp_docs.md)

### `error`

```

    boost::system::error_code error;
    boost::asio::ip::address address = boost::asio::ip::make_address(pg_listen_addr, error);
```

[↑ Back to docs](pg_server_impl_cpp_docs.md)

### `error_code`

```

    boost::system::error_code error;
    boost::asio::ip::address address = boost::asio::ip::make_address(pg_listen_addr, error);
```

[↑ Back to docs](pg_server_impl_cpp_docs.md)

### `except`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](pg_server_impl_cpp_docs.md)

### `exception`

```
import :boost;
import :infinity_exception;
import :connection;
```

[↑ Back to docs](pg_server_impl_cpp_docs.md)

### `exists`

```
    while (running_connection_count_ > 0) {
        // Running connection exists.
        std::this_thread::yield();
```

[↑ Back to docs](pg_server_impl_cpp_docs.md)

### `expected`

```
    {
        auto expected = PGServerStatus::kStopped;
        if (!status_.compare_exchange_strong(expected, PGServerStatus::kStarting)) {
```

[↑ Back to docs](pg_server_impl_cpp_docs.md)

### `express`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](pg_server_impl_cpp_docs.md)


## F

### `file`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](pg_server_impl_cpp_docs.md)

### `fmt`

```
        if (!status_.compare_exchange_strong(expected, PGServerStatus::kStarting)) {
            UnrecoverableError(fmt::format("PGServer in unexpecte...
```

[↑ Back to docs](pg_server_impl_cpp_docs.md)

### `for`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](pg_server_impl_cpp_docs.md)

### `format`

```
        if (!status_.compare_exchange_strong(expected, PGServerStatus::kStarting)) {
            UnrecoverableError(fmt::format("PGServer in unexpecte...
```

[↑ Back to docs](pg_server_impl_cpp_docs.md)


## G

### `GetClientInfo`

```
                u16 port;
                connection->GetClientInfo(ip_address, port);
                LOG_ERROR(fmt::format("closed connection with {...
```

[↑ Back to docs](pg_server_impl_cpp_docs.md)

### `governing`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](pg_server_impl_cpp_docs.md)


## H

### `https`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](pg_server_impl_cpp_docs.md)


## I

### `IPv4`

```
        infinity::InfinityContext::instance().UnInit();
        UnrecoverableError(fmt::format("{} isn't a valid IPv4 address.\n", pg_listen_addr));
 ...
```

[↑ Back to docs](pg_server_impl_cpp_docs.md)

### `Inc`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](pg_server_impl_cpp_docs.md)

### `InfiniFlow`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](pg_server_impl_cpp_docs.md)

### `InfinityContext`

```
    }
    u16 pg_port = InfinityContext::instance().config()->PostgresPort();
    const std::string &pg_listen_addr = InfinityContext::instance().conf...
```

[↑ Back to docs](pg_server_impl_cpp_docs.md)

### `impl`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](pg_server_impl_cpp_docs.md)

### `implied`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](pg_server_impl_cpp_docs.md)

### `import`

```

import :pg_server;
import :thrift_server;
```

[↑ Back to docs](pg_server_impl_cpp_docs.md)

### `infinity`

```

module infinity_core:pg_server.impl;

```

[↑ Back to docs](pg_server_impl_cpp_docs.md)

### `infinity_context`

```
import :thrift_server;
import :infinity_context;
import :boost;
```

[↑ Back to docs](pg_server_impl_cpp_docs.md)

### `infinity_core`

```

module infinity_core:pg_server.impl;

```

[↑ Back to docs](pg_server_impl_cpp_docs.md)

### `infinity_exception`

```
import :boost;
import :infinity_exception;
import :connection;
```

[↑ Back to docs](pg_server_impl_cpp_docs.md)

### `instance`

```
    }
    u16 pg_port = InfinityContext::instance().config()->PostgresPort();
    const std::string &pg_listen_addr = InfinityContext::instance().conf...
```

[↑ Back to docs](pg_server_impl_cpp_docs.md)

### `io_context`

```
    running_connection_count_ = 0;
    io_context_ptr_ = std::make_unique<boost::asio::io_context>();
    acceptor_ptr_ = std::make_unique<boost::asio...
```

[↑ Back to docs](pg_server_impl_cpp_docs.md)

### `io_context_ptr_`

```
    running_connection_count_ = 0;
    io_context_ptr_ = std::make_unique<boost::asio::io_context>();
    acceptor_ptr_ = std::make_unique<boost::asio...
```

[↑ Back to docs](pg_server_impl_cpp_docs.md)

### `ip_address`

```
            } catch (...) {
                std::string ip_address;
                u16 port;
```

[↑ Back to docs](pg_server_impl_cpp_docs.md)

### `isn`

```
        infinity::InfinityContext::instance().UnInit();
        UnrecoverableError(fmt::format("{} isn't a valid IPv4 address.\n", pg_listen_addr));
 ...
```

[↑ Back to docs](pg_server_impl_cpp_docs.md)


## K

### `KIND`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](pg_server_impl_cpp_docs.md)


## L

### `LICENSE`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](pg_server_impl_cpp_docs.md)

### `LOG_ERROR`

```
                connection->GetClientInfo(ip_address, port);
                LOG_ERROR(fmt::format("closed connection with {}:{} due to exception", ip...
```

[↑ Back to docs](pg_server_impl_cpp_docs.md)

### `License`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](pg_server_impl_cpp_docs.md)

### `Licensed`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](pg_server_impl_cpp_docs.md)

### `language`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](pg_server_impl_cpp_docs.md)

### `law`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](pg_server_impl_cpp_docs.md)

### `licenses`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](pg_server_impl_cpp_docs.md)

### `limitations`

```
// See the License for the specific language governing permissions and
// limitations under the License.

```

[↑ Back to docs](pg_server_impl_cpp_docs.md)


## M

### `make_address`

```
    boost::system::error_code error;
    boost::asio::ip::address address = boost::asio::ip::make_address(pg_listen_addr, error);
    if (error) {
```

[↑ Back to docs](pg_server_impl_cpp_docs.md)

### `make_shared`

```
void PGServer::CreateConnection() {
    std::shared_ptr<Connection> connection_ptr = std::make_shared<Connection>(*io_context_ptr_);
    acceptor_ptr_...
```

[↑ Back to docs](pg_server_impl_cpp_docs.md)

### `make_unique`

```
    running_connection_count_ = 0;
    io_context_ptr_ = std::make_unique<boost::asio::io_context>();
    acceptor_ptr_ = std::make_unique<boost::asio...
```

[↑ Back to docs](pg_server_impl_cpp_docs.md)

### `may`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](pg_server_impl_cpp_docs.md)

### `module`

```

module infinity_core:pg_server.impl;

```

[↑ Back to docs](pg_server_impl_cpp_docs.md)

### `mutable`

```
    if (started) {
        std::thread connection_thread([connection = connection, &num_running_connections = this->running_connection_count_]() mutab...
```

[↑ Back to docs](pg_server_impl_cpp_docs.md)


## N

### `namespace`

```

namespace infinity {

```

[↑ Back to docs](pg_server_impl_cpp_docs.md)

### `not`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](pg_server_impl_cpp_docs.md)

### `notify_one`

```
        status_.store(PGServerStatus::kStopped);
        status_.notify_one();
    });
```

[↑ Back to docs](pg_server_impl_cpp_docs.md)

### `num_running_connections`

```
    if (started) {
        std::thread connection_thread([connection = connection, &num_running_connections = this->running_connection_count_]() mutab...
```

[↑ Back to docs](pg_server_impl_cpp_docs.md)


## O

### `obtain`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](pg_server_impl_cpp_docs.md)

### `only`

```

    fmt::print("Run 'psql -h {} -p {}' to connect to the server (SQL is only for test).\n", pg_listen_addr, pg_port);
    status_.store(PGServerStatu...
```

[↑ Back to docs](pg_server_impl_cpp_docs.md)

### `org`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](pg_server_impl_cpp_docs.md)


## P

### `PGServer`

```

std::thread PGServer::Run() {
    {
```

[↑ Back to docs](pg_server_impl_cpp_docs.md)

### `PGServerStatus`

```
    {
        auto expected = PGServerStatus::kStopped;
        if (!status_.compare_exchange_strong(expected, PGServerStatus::kStarting)) {
```

[↑ Back to docs](pg_server_impl_cpp_docs.md)

### `PostgresPort`

```
    }
    u16 pg_port = InfinityContext::instance().config()->PostgresPort();
    const std::string &pg_listen_addr = InfinityContext::instance().conf...
```

[↑ Back to docs](pg_server_impl_cpp_docs.md)

### `permissions`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](pg_server_impl_cpp_docs.md)

### `pg_listen_addr`

```
    u16 pg_port = InfinityContext::instance().config()->PostgresPort();
    const std::string &pg_listen_addr = InfinityContext::instance().config()->...
```

[↑ Back to docs](pg_server_impl_cpp_docs.md)

### `pg_port`

```
    }
    u16 pg_port = InfinityContext::instance().config()->PostgresPort();
    const std::string &pg_listen_addr = InfinityContext::instance().conf...
```

[↑ Back to docs](pg_server_impl_cpp_docs.md)

### `pg_server`

```

module infinity_core:pg_server.impl;

```

[↑ Back to docs](pg_server_impl_cpp_docs.md)

### `port`

```

import :pg_server;
import :thrift_server;
```

[↑ Back to docs](pg_server_impl_cpp_docs.md)

### `print`

```

    fmt::print("Run 'psql -h {} -p {}' to connect to the server (SQL is only for test).\n", pg_listen_addr, pg_port);
    status_.store(PGServerStatu...
```

[↑ Back to docs](pg_server_impl_cpp_docs.md)

### `psql`

```

    fmt::print("Run 'psql -h {} -p {}' to connect to the server (SQL is only for test).\n", pg_listen_addr, pg_port);
    status_.store(PGServerStatu...
```

[↑ Back to docs](pg_server_impl_cpp_docs.md)


## R

### `Run`

```

std::thread PGServer::Run() {
    {
```

[↑ Back to docs](pg_server_impl_cpp_docs.md)

### `Running`

```
    fmt::print("Run 'psql -h {} -p {}' to connect to the server (SQL is only for test).\n", pg_listen_addr, pg_port);
    status_.store(PGServerStatus...
```

[↑ Back to docs](pg_server_impl_cpp_docs.md)

### `required`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](pg_server_impl_cpp_docs.md)

### `reserved`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](pg_server_impl_cpp_docs.md)

### `reset`

```
            // User disconnected
            connection.reset();
            --num_running_connections;
```

[↑ Back to docs](pg_server_impl_cpp_docs.md)

### `return`

```
    status_.store(PGServerStatus::kRunning);
    return std::thread([this] {
        io_context_ptr_->run();
```

[↑ Back to docs](pg_server_impl_cpp_docs.md)

### `rights`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](pg_server_impl_cpp_docs.md)

### `run`

```

    running_connection_count_ = 0;
    io_context_ptr_ = std::make_unique<boost::asio::io_context>();
```

[↑ Back to docs](pg_server_impl_cpp_docs.md)

### `running_connection_count_`

```

    running_connection_count_ = 0;
    io_context_ptr_ = std::make_unique<boost::asio::io_context>();
```

[↑ Back to docs](pg_server_impl_cpp_docs.md)


## S

### `SQL`

```

    fmt::print("Run 'psql -h {} -p {}' to connect to the server (SQL is only for test).\n", pg_listen_addr, pg_port);
    status_.store(PGServerStatu...
```

[↑ Back to docs](pg_server_impl_cpp_docs.md)

### `See`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](pg_server_impl_cpp_docs.md)

### `ServerAddress`

```
    u16 pg_port = InfinityContext::instance().config()->PostgresPort();
    const std::string &pg_listen_addr = InfinityContext::instance().config()->...
```

[↑ Back to docs](pg_server_impl_cpp_docs.md)

### `Shutdown`

```

void PGServer::Shutdown() {
    {
```

[↑ Back to docs](pg_server_impl_cpp_docs.md)

### `StartConnection`

```
    std::shared_ptr<Connection> connection_ptr = std::make_shared<Connection>(*io_context_ptr_);
    acceptor_ptr_->async_accept(*(connection_ptr->soc...
```

[↑ Back to docs](pg_server_impl_cpp_docs.md)

### `server`

```

module infinity_core:pg_server.impl;

```

[↑ Back to docs](pg_server_impl_cpp_docs.md)

### `shared_ptr`

```
void PGServer::CreateConnection() {
    std::shared_ptr<Connection> connection_ptr = std::make_shared<Connection>(*io_context_ptr_);
    acceptor_ptr_...
```

[↑ Back to docs](pg_server_impl_cpp_docs.md)

### `socket`

```
    std::shared_ptr<Connection> connection_ptr = std::make_shared<Connection>(*io_context_ptr_);
    acceptor_ptr_->async_accept(*(connection_ptr->soc...
```

[↑ Back to docs](pg_server_impl_cpp_docs.md)

### `software`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](pg_server_impl_cpp_docs.md)

### `specific`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](pg_server_impl_cpp_docs.md)

### `started`

```
void PGServer::StartConnection(std::shared_ptr<Connection> &connection) {
    bool started = status_ == PGServerStatus::kRunning;
    if (started) {
```

[↑ Back to docs](pg_server_impl_cpp_docs.md)

### `state`

```
        if (!status_.compare_exchange_strong(expected, PGServerStatus::kStarting)) {
            UnrecoverableError(fmt::format("PGServer in unexpecte...
```

[↑ Back to docs](pg_server_impl_cpp_docs.md)

### `status_`

```
        auto expected = PGServerStatus::kStopped;
        if (!status_.compare_exchange_strong(expected, PGServerStatus::kStarting)) {
            Unr...
```

[↑ Back to docs](pg_server_impl_cpp_docs.md)

### `std`

```

import std;
import third_party;
```

[↑ Back to docs](pg_server_impl_cpp_docs.md)

### `stop`

```

    io_context_ptr_->stop();
    acceptor_ptr_->close();
```

[↑ Back to docs](pg_server_impl_cpp_docs.md)

### `store`

```
    fmt::print("Run 'psql -h {} -p {}' to connect to the server (SQL is only for test).\n", pg_listen_addr, pg_port);
    status_.store(PGServerStatus...
```

[↑ Back to docs](pg_server_impl_cpp_docs.md)

### `string`

```
    u16 pg_port = InfinityContext::instance().config()->PostgresPort();
    const std::string &pg_listen_addr = InfinityContext::instance().config()->...
```

[↑ Back to docs](pg_server_impl_cpp_docs.md)

### `system`

```

    boost::system::error_code error;
    boost::asio::ip::address address = boost::asio::ip::make_address(pg_listen_addr, error);
```

[↑ Back to docs](pg_server_impl_cpp_docs.md)


## T

### `tcp`

```
    io_context_ptr_ = std::make_unique<boost::asio::io_context>();
    acceptor_ptr_ = std::make_unique<boost::asio::ip::tcp::acceptor>(*io_context_pt...
```

[↑ Back to docs](pg_server_impl_cpp_docs.md)

### `test`

```

    fmt::print("Run 'psql -h {} -p {}' to connect to the server (SQL is only for test).\n", pg_listen_addr, pg_port);
    status_.store(PGServerStatu...
```

[↑ Back to docs](pg_server_impl_cpp_docs.md)

### `the`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](pg_server_impl_cpp_docs.md)

### `third_party`

```
import std;
import third_party;

```

[↑ Back to docs](pg_server_impl_cpp_docs.md)

### `this`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](pg_server_impl_cpp_docs.md)

### `this_thread`

```
        // Running connection exists.
        std::this_thread::yield();
    }
```

[↑ Back to docs](pg_server_impl_cpp_docs.md)

### `thread`

```

std::thread PGServer::Run() {
    {
```

[↑ Back to docs](pg_server_impl_cpp_docs.md)

### `thrift_server`

```
import :pg_server;
import :thrift_server;
import :infinity_context;
```

[↑ Back to docs](pg_server_impl_cpp_docs.md)

### `try`

```
            ++num_running_connections;
            try {
                connection->Run();
```

[↑ Back to docs](pg_server_impl_cpp_docs.md)


## U

### `UnInit`

```
    if (error) {
        infinity::InfinityContext::instance().UnInit();
        UnrecoverableError(fmt::format("{} isn't a valid IPv4 address.\n", pg...
```

[↑ Back to docs](pg_server_impl_cpp_docs.md)

### `Unless`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](pg_server_impl_cpp_docs.md)

### `UnrecoverableError`

```
        if (!status_.compare_exchange_strong(expected, PGServerStatus::kStarting)) {
            UnrecoverableError(fmt::format("PGServer in unexpecte...
```

[↑ Back to docs](pg_server_impl_cpp_docs.md)

### `User`

```

            // User disconnected
            connection.reset();
```

[↑ Back to docs](pg_server_impl_cpp_docs.md)

### `u16`

```
    }
    u16 pg_port = InfinityContext::instance().config()->PostgresPort();
    const std::string &pg_listen_addr = InfinityContext::instance().conf...
```

[↑ Back to docs](pg_server_impl_cpp_docs.md)

### `under`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](pg_server_impl_cpp_docs.md)

### `unexpected`

```
        if (!status_.compare_exchange_strong(expected, PGServerStatus::kStarting)) {
            UnrecoverableError(fmt::format("PGServer in unexpecte...
```

[↑ Back to docs](pg_server_impl_cpp_docs.md)

### `use`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](pg_server_impl_cpp_docs.md)


## V

### `Version`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](pg_server_impl_cpp_docs.md)

### `valid`

```
        infinity::InfinityContext::instance().UnInit();
        UnrecoverableError(fmt::format("{} isn't a valid IPv4 address.\n", pg_listen_addr));
 ...
```

[↑ Back to docs](pg_server_impl_cpp_docs.md)

### `void`

```

void PGServer::Shutdown() {
    {
```

[↑ Back to docs](pg_server_impl_cpp_docs.md)


## W

### `WARRANTIES`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](pg_server_impl_cpp_docs.md)

### `WITHOUT`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](pg_server_impl_cpp_docs.md)

### `wait`

```

    status_.wait(PGServerStatus::kStopping);
}
```

[↑ Back to docs](pg_server_impl_cpp_docs.md)

### `while`

```

    while (running_connection_count_ > 0) {
        // Running connection exists.
```

[↑ Back to docs](pg_server_impl_cpp_docs.md)

### `with`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](pg_server_impl_cpp_docs.md)

### `writing`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](pg_server_impl_cpp_docs.md)

### `www`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](pg_server_impl_cpp_docs.md)


## Y

### `You`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](pg_server_impl_cpp_docs.md)

### `yield`

```
        // Running connection exists.
        std::this_thread::yield();
    }
```

[↑ Back to docs](pg_server_impl_cpp_docs.md)

### `you`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](pg_server_impl_cpp_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
