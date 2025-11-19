# Keywords Index: peer_thrift_server_impl.cpp

**Source:** `src/network/peer_thrift_server_impl.cpp`
**Total Keywords:** 136

---


## A

### `ANY`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](peer_thrift_server_impl_cpp_docs.md)

### `All`

```
// Copyright(C) 2024 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](peer_thrift_server_impl_cpp_docs.md)

### `Apache`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](peer_thrift_server_impl_cpp_docs.md)

### `agreed`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](peer_thrift_server_impl_cpp_docs.md)

### `and`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](peer_thrift_server_impl_cpp_docs.md)

### `apache`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](peer_thrift_server_impl_cpp_docs.md)

### `applicable`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](peer_thrift_server_impl_cpp_docs.md)

### `auto`

```
    {
        auto expect = PeerThriftServerStatus::kStopped;
        if (!status_.compare_exchange_strong(expect, PeerThriftServerStatus::kRunning)) ...
```

[↑ Back to docs](peer_thrift_server_impl_cpp_docs.md)


## B

### `BASIS`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](peer_thrift_server_impl_cpp_docs.md)


## C

### `CONDITIONS`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](peer_thrift_server_impl_cpp_docs.md)

### `Copyright`

```
// Copyright(C) 2024 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](peer_thrift_server_impl_cpp_docs.md)

### `class`

```

class PeerServiceCloneFactory final : public infinity_peer_server::PeerServiceIfFactory {
public:
```

[↑ Back to docs](peer_thrift_server_impl_cpp_docs.md)

### `compare_exchange_strong`

```
        auto expect = PeerThriftServerStatus::kStopped;
        if (!status_.compare_exchange_strong(expect, PeerThriftServerStatus::kRunning)) {
    ...
```

[↑ Back to docs](peer_thrift_server_impl_cpp_docs.md)

### `compliance`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](peer_thrift_server_impl_cpp_docs.md)

### `concurrency`

```

    std::shared_ptr<apache::thrift::concurrency::ThreadFactory> threadFactory = std::make_shared<apache::thrift::concurrency::ThreadFactory>();

```

[↑ Back to docs](peer_thrift_server_impl_cpp_docs.md)

### `connection`

```

    fmt::print("Peer server listen on {}: {}, connection limit: {}\n", server_address, port_no, pool_size);

```

[↑ Back to docs](peer_thrift_server_impl_cpp_docs.md)

### `const`

```

    infinity_peer_server::PeerServiceIf *getHandler(const apache::thrift::TConnectionInfo &connInfo) final { return new PeerServerThriftService; }

```

[↑ Back to docs](peer_thrift_server_impl_cpp_docs.md)

### `copy`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](peer_thrift_server_impl_cpp_docs.md)


## D

### `default`

```
public:
    ~PeerServiceCloneFactory() final = default;

```

[↑ Back to docs](peer_thrift_server_impl_cpp_docs.md)

### `delete`

```

    void releaseHandler(infinity_peer_server::PeerServiceIf *handler) final { delete handler; }
};
```

[↑ Back to docs](peer_thrift_server_impl_cpp_docs.md)

### `distributed`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](peer_thrift_server_impl_cpp_docs.md)


## E

### `either`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](peer_thrift_server_impl_cpp_docs.md)

### `else`

```
                return;
            } else {
                UnrecoverableError(fmt::format("Peer server in unexpected state: {}", u8(expected)));
```

[↑ Back to docs](peer_thrift_server_impl_cpp_docs.md)

### `except`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](peer_thrift_server_impl_cpp_docs.md)

### `expect`

```
    {
        auto expect = PeerThriftServerStatus::kStopped;
        if (!status_.compare_exchange_strong(expect, PeerThriftServerStatus::kRunning)) ...
```

[↑ Back to docs](peer_thrift_server_impl_cpp_docs.md)

### `expected`

```
        if (!status_.compare_exchange_strong(expect, PeerThriftServerStatus::kRunning)) {
            UnrecoverableError(fmt::format("Peer server in u...
```

[↑ Back to docs](peer_thrift_server_impl_cpp_docs.md)

### `express`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](peer_thrift_server_impl_cpp_docs.md)


## F

### `file`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](peer_thrift_server_impl_cpp_docs.md)

### `final`

```

class PeerServiceCloneFactory final : public infinity_peer_server::PeerServiceIfFactory {
public:
```

[↑ Back to docs](peer_thrift_server_impl_cpp_docs.md)

### `fmt`

```

    fmt::print("Peer server listen on {}: {}, connection limit: {}\n", server_address, port_no, pool_size);

```

[↑ Back to docs](peer_thrift_server_impl_cpp_docs.md)

### `for`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](peer_thrift_server_impl_cpp_docs.md)

### `format`

```
        if (!status_.compare_exchange_strong(expect, PeerThriftServerStatus::kRunning)) {
            UnrecoverableError(fmt::format("Peer server in u...
```

[↑ Back to docs](peer_thrift_server_impl_cpp_docs.md)


## G

### `governing`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](peer_thrift_server_impl_cpp_docs.md)


## H

### `handler`

```

    void releaseHandler(infinity_peer_server::PeerServiceIf *handler) final { delete handler; }
};
```

[↑ Back to docs](peer_thrift_server_impl_cpp_docs.md)

### `https`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](peer_thrift_server_impl_cpp_docs.md)


## I

### `Inc`

```
// Copyright(C) 2024 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](peer_thrift_server_impl_cpp_docs.md)

### `InfiniFlow`

```
// Copyright(C) 2024 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](peer_thrift_server_impl_cpp_docs.md)

### `Init`

```

void PoolPeerThriftServer::Init(const std::string &server_address, i32 port_no, i32 pool_size) {

```

[↑ Back to docs](peer_thrift_server_impl_cpp_docs.md)

### `i32`

```

void PoolPeerThriftServer::Init(const std::string &server_address, i32 port_no, i32 pool_size) {

```

[↑ Back to docs](peer_thrift_server_impl_cpp_docs.md)

### `impl`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](peer_thrift_server_impl_cpp_docs.md)

### `implied`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](peer_thrift_server_impl_cpp_docs.md)

### `import`

```

import :peer_thrift_server;
import :peer_server_thrift_service;
```

[↑ Back to docs](peer_thrift_server_impl_cpp_docs.md)

### `infinity`

```

module infinity_core:peer_thrift_server.impl;

```

[↑ Back to docs](peer_thrift_server_impl_cpp_docs.md)

### `infinity_core`

```

module infinity_core:peer_thrift_server.impl;

```

[↑ Back to docs](peer_thrift_server_impl_cpp_docs.md)

### `infinity_exception`

```
import :peer_server_thrift_types;
import :infinity_exception;

```

[↑ Back to docs](peer_thrift_server_impl_cpp_docs.md)

### `infinity_peer_server`

```

class PeerServiceCloneFactory final : public infinity_peer_server::PeerServiceIfFactory {
public:
```

[↑ Back to docs](peer_thrift_server_impl_cpp_docs.md)

### `initialized`

```
        threadManager);
    initialized_ = true;
}
```

[↑ Back to docs](peer_thrift_server_impl_cpp_docs.md)

### `initialized_`

```
        threadManager);
    initialized_ = true;
}
```

[↑ Back to docs](peer_thrift_server_impl_cpp_docs.md)


## K

### `KIND`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](peer_thrift_server_impl_cpp_docs.md)


## L

### `LICENSE`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](peer_thrift_server_impl_cpp_docs.md)

### `License`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](peer_thrift_server_impl_cpp_docs.md)

### `Licensed`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](peer_thrift_server_impl_cpp_docs.md)

### `language`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](peer_thrift_server_impl_cpp_docs.md)

### `law`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](peer_thrift_server_impl_cpp_docs.md)

### `licenses`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](peer_thrift_server_impl_cpp_docs.md)

### `limit`

```
// See the License for the specific language governing permissions and
// limitations under the License.

```

[↑ Back to docs](peer_thrift_server_impl_cpp_docs.md)

### `limitations`

```
// See the License for the specific language governing permissions and
// limitations under the License.

```

[↑ Back to docs](peer_thrift_server_impl_cpp_docs.md)

### `listen`

```

    fmt::print("Peer server listen on {}: {}, connection limit: {}\n", server_address, port_no, pool_size);

```

[↑ Back to docs](peer_thrift_server_impl_cpp_docs.md)


## M

### `make_shared`

```
    std::shared_ptr<apache::thrift::transport::TServerSocket> server_socket =
        std::make_shared<apache::thrift::transport::TServerSocket>(serve...
```

[↑ Back to docs](peer_thrift_server_impl_cpp_docs.md)

### `make_unique`

```

    server = std::make_unique<apache::thrift::server::TThreadPoolServer>(
        std::make_shared<infinity_peer_server::PeerServiceProcessorFactory>...
```

[↑ Back to docs](peer_thrift_server_impl_cpp_docs.md)

### `may`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](peer_thrift_server_impl_cpp_docs.md)

### `module`

```

module infinity_core:peer_thrift_server.impl;

```

[↑ Back to docs](peer_thrift_server_impl_cpp_docs.md)


## N

### `namespace`

```

namespace infinity {

```

[↑ Back to docs](peer_thrift_server_impl_cpp_docs.md)

### `new`

```

    infinity_peer_server::PeerServiceIf *getHandler(const apache::thrift::TConnectionInfo &connInfo) final { return new PeerServerThriftService; }

```

[↑ Back to docs](peer_thrift_server_impl_cpp_docs.md)

### `not`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](peer_thrift_server_impl_cpp_docs.md)

### `notify_one`

```
        status_.store(PeerThriftServerStatus::kStopped);
        status_.notify_one();
    });
```

[↑ Back to docs](peer_thrift_server_impl_cpp_docs.md)


## O

### `obtain`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](peer_thrift_server_impl_cpp_docs.md)

### `org`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](peer_thrift_server_impl_cpp_docs.md)


## P

### `Peer`

```

class PeerServiceCloneFactory final : public infinity_peer_server::PeerServiceIfFactory {
public:
```

[↑ Back to docs](peer_thrift_server_impl_cpp_docs.md)

### `PeerServerThriftService`

```

    infinity_peer_server::PeerServiceIf *getHandler(const apache::thrift::TConnectionInfo &connInfo) final { return new PeerServerThriftService; }

```

[↑ Back to docs](peer_thrift_server_impl_cpp_docs.md)

### `PeerServiceCloneFactory`

```

class PeerServiceCloneFactory final : public infinity_peer_server::PeerServiceIfFactory {
public:
```

[↑ Back to docs](peer_thrift_server_impl_cpp_docs.md)

### `PeerServiceIf`

```

class PeerServiceCloneFactory final : public infinity_peer_server::PeerServiceIfFactory {
public:
```

[↑ Back to docs](peer_thrift_server_impl_cpp_docs.md)

### `PeerServiceIfFactory`

```

class PeerServiceCloneFactory final : public infinity_peer_server::PeerServiceIfFactory {
public:
```

[↑ Back to docs](peer_thrift_server_impl_cpp_docs.md)

### `PeerServiceProcessorFactory`

```
    server = std::make_unique<apache::thrift::server::TThreadPoolServer>(
        std::make_shared<infinity_peer_server::PeerServiceProcessorFactory>(...
```

[↑ Back to docs](peer_thrift_server_impl_cpp_docs.md)

### `PeerThriftServerStatus`

```
    {
        auto expect = PeerThriftServerStatus::kStopped;
        if (!status_.compare_exchange_strong(expect, PeerThriftServerStatus::kRunning)) ...
```

[↑ Back to docs](peer_thrift_server_impl_cpp_docs.md)

### `PoolPeerThriftServer`

```

void PoolPeerThriftServer::Init(const std::string &server_address, i32 port_no, i32 pool_size) {

```

[↑ Back to docs](peer_thrift_server_impl_cpp_docs.md)

### `peer_server_thrift_service`

```
import :peer_thrift_server;
import :peer_server_thrift_service;
import :peer_server_thrift_types;
```

[↑ Back to docs](peer_thrift_server_impl_cpp_docs.md)

### `peer_server_thrift_types`

```
import :peer_server_thrift_service;
import :peer_server_thrift_types;
import :infinity_exception;
```

[↑ Back to docs](peer_thrift_server_impl_cpp_docs.md)

### `peer_thrift_server`

```

module infinity_core:peer_thrift_server.impl;

```

[↑ Back to docs](peer_thrift_server_impl_cpp_docs.md)

### `permissions`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](peer_thrift_server_impl_cpp_docs.md)

### `pool_size`

```

void PoolPeerThriftServer::Init(const std::string &server_address, i32 port_no, i32 pool_size) {

```

[↑ Back to docs](peer_thrift_server_impl_cpp_docs.md)

### `port_no`

```

void PoolPeerThriftServer::Init(const std::string &server_address, i32 port_no, i32 pool_size) {

```

[↑ Back to docs](peer_thrift_server_impl_cpp_docs.md)

### `print`

```

    fmt::print("Peer server listen on {}: {}, connection limit: {}\n", server_address, port_no, pool_size);

```

[↑ Back to docs](peer_thrift_server_impl_cpp_docs.md)

### `protocol`

```

    std::shared_ptr<apache::thrift::protocol::TBinaryProtocolFactory> protocol_factory =
        std::make_shared<apache::thrift::protocol::TBinaryPr...
```

[↑ Back to docs](peer_thrift_server_impl_cpp_docs.md)

### `protocol_factory`

```

    std::shared_ptr<apache::thrift::protocol::TBinaryProtocolFactory> protocol_factory =
        std::make_shared<apache::thrift::protocol::TBinaryPr...
```

[↑ Back to docs](peer_thrift_server_impl_cpp_docs.md)

### `public`

```

class PeerServiceCloneFactory final : public infinity_peer_server::PeerServiceIfFactory {
public:
```

[↑ Back to docs](peer_thrift_server_impl_cpp_docs.md)


## R

### `required`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](peer_thrift_server_impl_cpp_docs.md)

### `reserved`

```
// Copyright(C) 2024 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](peer_thrift_server_impl_cpp_docs.md)

### `return`

```

    infinity_peer_server::PeerServiceIf *getHandler(const apache::thrift::TConnectionInfo &connInfo) final { return new PeerServerThriftService; }

```

[↑ Back to docs](peer_thrift_server_impl_cpp_docs.md)

### `rights`

```
// Copyright(C) 2024 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](peer_thrift_server_impl_cpp_docs.md)


## S

### `See`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](peer_thrift_server_impl_cpp_docs.md)

### `Shutdown`

```

void PoolPeerThriftServer::Shutdown() {
    {
```

[↑ Back to docs](peer_thrift_server_impl_cpp_docs.md)

### `Start`

```

std::thread PoolPeerThriftServer::Start() {
    if (!initialized_) {
```

[↑ Back to docs](peer_thrift_server_impl_cpp_docs.md)

### `serve`

```
// Copyright(C) 2024 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](peer_thrift_server_impl_cpp_docs.md)

### `server`

```

module infinity_core:peer_thrift_server.impl;

```

[↑ Back to docs](peer_thrift_server_impl_cpp_docs.md)

### `server_address`

```

void PoolPeerThriftServer::Init(const std::string &server_address, i32 port_no, i32 pool_size) {

```

[↑ Back to docs](peer_thrift_server_impl_cpp_docs.md)

### `server_socket`

```

    std::shared_ptr<apache::thrift::transport::TServerSocket> server_socket =
        std::make_shared<apache::thrift::transport::TServerSocket>(serv...
```

[↑ Back to docs](peer_thrift_server_impl_cpp_docs.md)

### `shared_ptr`

```

    std::shared_ptr<apache::thrift::transport::TServerSocket> server_socket =
        std::make_shared<apache::thrift::transport::TServerSocket>(serv...
```

[↑ Back to docs](peer_thrift_server_impl_cpp_docs.md)

### `software`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](peer_thrift_server_impl_cpp_docs.md)

### `specific`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](peer_thrift_server_impl_cpp_docs.md)

### `start`

```
    threadManager->threadFactory(threadFactory);
    threadManager->start();

```

[↑ Back to docs](peer_thrift_server_impl_cpp_docs.md)

### `state`

```
        if (!status_.compare_exchange_strong(expect, PeerThriftServerStatus::kRunning)) {
            UnrecoverableError(fmt::format("Peer server in u...
```

[↑ Back to docs](peer_thrift_server_impl_cpp_docs.md)

### `status_`

```
        auto expect = PeerThriftServerStatus::kStopped;
        if (!status_.compare_exchange_strong(expect, PeerThriftServerStatus::kRunning)) {
    ...
```

[↑ Back to docs](peer_thrift_server_impl_cpp_docs.md)

### `std`

```

import std;
import third_party;
```

[↑ Back to docs](peer_thrift_server_impl_cpp_docs.md)

### `stop`

```
    }
    server->stop();

```

[↑ Back to docs](peer_thrift_server_impl_cpp_docs.md)

### `store`

```

        status_.store(PeerThriftServerStatus::kStopped);
        status_.notify_one();
```

[↑ Back to docs](peer_thrift_server_impl_cpp_docs.md)

### `string`

```

void PoolPeerThriftServer::Init(const std::string &server_address, i32 port_no, i32 pool_size) {

```

[↑ Back to docs](peer_thrift_server_impl_cpp_docs.md)


## T

### `TBinaryProtocolFactory`

```

    std::shared_ptr<apache::thrift::protocol::TBinaryProtocolFactory> protocol_factory =
        std::make_shared<apache::thrift::protocol::TBinaryPr...
```

[↑ Back to docs](peer_thrift_server_impl_cpp_docs.md)

### `TBufferedTransportFactory`

```
        server_socket,
        std::make_shared<apache::thrift::transport::TBufferedTransportFactory>(),
        protocol_factory,
```

[↑ Back to docs](peer_thrift_server_impl_cpp_docs.md)

### `TConnectionInfo`

```

    infinity_peer_server::PeerServiceIf *getHandler(const apache::thrift::TConnectionInfo &connInfo) final { return new PeerServerThriftService; }

```

[↑ Back to docs](peer_thrift_server_impl_cpp_docs.md)

### `TServerSocket`

```

    std::shared_ptr<apache::thrift::transport::TServerSocket> server_socket =
        std::make_shared<apache::thrift::transport::TServerSocket>(serv...
```

[↑ Back to docs](peer_thrift_server_impl_cpp_docs.md)

### `TThreadPoolServer`

```

    server = std::make_unique<apache::thrift::server::TThreadPoolServer>(
        std::make_shared<infinity_peer_server::PeerServiceProcessorFactory>...
```

[↑ Back to docs](peer_thrift_server_impl_cpp_docs.md)

### `ThreadFactory`

```

    std::shared_ptr<apache::thrift::concurrency::ThreadFactory> threadFactory = std::make_shared<apache::thrift::concurrency::ThreadFactory>();

```

[↑ Back to docs](peer_thrift_server_impl_cpp_docs.md)

### `ThreadManager`

```

    std::shared_ptr<apache::thrift::concurrency::ThreadManager> threadManager =
        apache::thrift::concurrency::ThreadManager::newSimpleThreadMa...
```

[↑ Back to docs](peer_thrift_server_impl_cpp_docs.md)

### `the`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](peer_thrift_server_impl_cpp_docs.md)

### `third_party`

```
import std;
import third_party;

```

[↑ Back to docs](peer_thrift_server_impl_cpp_docs.md)

### `this`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](peer_thrift_server_impl_cpp_docs.md)

### `thread`

```

    std::shared_ptr<apache::thrift::concurrency::ThreadFactory> threadFactory = std::make_shared<apache::thrift::concurrency::ThreadFactory>();

```

[↑ Back to docs](peer_thrift_server_impl_cpp_docs.md)

### `thrift`

```

module infinity_core:peer_thrift_server.impl;

```

[↑ Back to docs](peer_thrift_server_impl_cpp_docs.md)

### `transport`

```

    std::shared_ptr<apache::thrift::transport::TServerSocket> server_socket =
        std::make_shared<apache::thrift::transport::TServerSocket>(serv...
```

[↑ Back to docs](peer_thrift_server_impl_cpp_docs.md)

### `true`

```
        threadManager);
    initialized_ = true;
}
```

[↑ Back to docs](peer_thrift_server_impl_cpp_docs.md)


## U

### `Unless`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](peer_thrift_server_impl_cpp_docs.md)

### `UnrecoverableError`

```
    if (!initialized_) {
        UnrecoverableError("Peer server is not initialized.");
    }
```

[↑ Back to docs](peer_thrift_server_impl_cpp_docs.md)

### `under`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](peer_thrift_server_impl_cpp_docs.md)

### `unexpected`

```
        if (!status_.compare_exchange_strong(expect, PeerThriftServerStatus::kRunning)) {
            UnrecoverableError(fmt::format("Peer server in u...
```

[↑ Back to docs](peer_thrift_server_impl_cpp_docs.md)

### `use`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](peer_thrift_server_impl_cpp_docs.md)


## V

### `Version`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](peer_thrift_server_impl_cpp_docs.md)

### `void`

```

    void releaseHandler(infinity_peer_server::PeerServiceIf *handler) final { delete handler; }
};
```

[↑ Back to docs](peer_thrift_server_impl_cpp_docs.md)


## W

### `WARRANTIES`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](peer_thrift_server_impl_cpp_docs.md)

### `WITHOUT`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](peer_thrift_server_impl_cpp_docs.md)

### `wait`

```

    status_.wait(PeerThriftServerStatus::kStopping);
}
```

[↑ Back to docs](peer_thrift_server_impl_cpp_docs.md)

### `with`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](peer_thrift_server_impl_cpp_docs.md)

### `writing`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](peer_thrift_server_impl_cpp_docs.md)

### `www`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](peer_thrift_server_impl_cpp_docs.md)


## Y

### `You`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](peer_thrift_server_impl_cpp_docs.md)

### `you`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](peer_thrift_server_impl_cpp_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
