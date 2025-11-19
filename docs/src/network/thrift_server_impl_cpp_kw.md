# Keywords Index: thrift_server_impl.cpp

**Source:** `src/network/thrift_server_impl.cpp`
**Total Keywords:** 166

---


## A

### `ANY`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](thrift_server_impl_cpp_docs.md)

### `API`

```

    fmt::print("API server listen on {}: {}\n", server_address, port_no);
    //    std::cout << "API server listen on: " << server_address << ": " <...
```

[↑ Back to docs](thrift_server_impl_cpp_docs.md)

### `All`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](thrift_server_impl_cpp_docs.md)

### `Apache`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](thrift_server_impl_cpp_docs.md)

### `agreed`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](thrift_server_impl_cpp_docs.md)

### `and`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](thrift_server_impl_cpp_docs.md)

### `apache`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](thrift_server_impl_cpp_docs.md)

### `applicable`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](thrift_server_impl_cpp_docs.md)

### `auto`

```

    auto server_socket = std::make_shared<apache::thrift::transport::TServerSocket>(server_address, port_no);

```

[↑ Back to docs](thrift_server_impl_cpp_docs.md)


## B

### `BASIS`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](thrift_server_impl_cpp_docs.md)

### `binary_protocol_factory`

```
    //    std::cout << "API server listen on: " << server_address << ": " << port_no << std::endl;
    std::shared_ptr<TBinaryProtocolFactory> binary_...
```

[↑ Back to docs](thrift_server_impl_cpp_docs.md)

### `block`

```

    fmt::print("Non-block API server listen on {}: {}, connection limit: {}\n", server_address, port_no, pool_size);
    //    std::cout << "Non-bloc...
```

[↑ Back to docs](thrift_server_impl_cpp_docs.md)


## C

### `CONDITIONS`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](thrift_server_impl_cpp_docs.md)

### `Copyright`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](thrift_server_impl_cpp_docs.md)

### `class`

```

class InfinityServiceCloneFactory final : public infinity_thrift_rpc::InfinityServiceIfFactory {
public:
```

[↑ Back to docs](thrift_server_impl_cpp_docs.md)

### `compare_exchange_strong`

```
    {
        if (auto expect = ThriftServerStatus::kStopped; !status_.compare_exchange_strong(expect, ThriftServerStatus::kRunning)) {
            Un...
```

[↑ Back to docs](thrift_server_impl_cpp_docs.md)

### `compliance`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](thrift_server_impl_cpp_docs.md)

### `concurrency`

```

    auto threadFactory = std::make_shared<apache::thrift::concurrency::ThreadFactory>();

```

[↑ Back to docs](thrift_server_impl_cpp_docs.md)

### `connection`

```

    fmt::print("API server(for Infinity-SDK) listen on {}: {}, connection limit: {}\n", server_address, port_no, pool_size);
    //    std::cout << "...
```

[↑ Back to docs](thrift_server_impl_cpp_docs.md)

### `const`

```

    infinity_thrift_rpc::InfinityServiceIf *getHandler(const apache::thrift::TConnectionInfo &connInfo) final { return new InfinityThriftService; }

```

[↑ Back to docs](thrift_server_impl_cpp_docs.md)

### `copy`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](thrift_server_impl_cpp_docs.md)

### `cout`

```
    fmt::print("API server listen on {}: {}\n", server_address, port_no);
    //    std::cout << "API server listen on: " << server_address << ": " <<...
```

[↑ Back to docs](thrift_server_impl_cpp_docs.md)


## D

### `default`

```
public:
    ~InfinityServiceCloneFactory() final = default;

```

[↑ Back to docs](thrift_server_impl_cpp_docs.md)

### `define`

```
// Thrift server
#define THRIFT_SERVER_TYPE 0

```

[↑ Back to docs](thrift_server_impl_cpp_docs.md)

### `delete`

```

    void releaseHandler(infinity_thrift_rpc::InfinityServiceIf *handler) final { delete handler; }
};
```

[↑ Back to docs](thrift_server_impl_cpp_docs.md)

### `distributed`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](thrift_server_impl_cpp_docs.md)


## E

### `either`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](thrift_server_impl_cpp_docs.md)

### `elif`

```

#elif THRIFT_SERVER_TYPE == 0

```

[↑ Back to docs](thrift_server_impl_cpp_docs.md)

### `else`

```
                return;
            } else {
                UnrecoverableError(fmt::format("Thrift server in unexpected state: {}", u8(expected)));
```

[↑ Back to docs](thrift_server_impl_cpp_docs.md)

### `endif`

```

#endif

```

[↑ Back to docs](thrift_server_impl_cpp_docs.md)

### `endl`

```
    fmt::print("API server listen on {}: {}\n", server_address, port_no);
    //    std::cout << "API server listen on: " << server_address << ": " <<...
```

[↑ Back to docs](thrift_server_impl_cpp_docs.md)

### `except`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](thrift_server_impl_cpp_docs.md)

### `expect`

```
    {
        if (auto expect = ThriftServerStatus::kStopped; !status_.compare_exchange_strong(expect, ThriftServerStatus::kRunning)) {
            Un...
```

[↑ Back to docs](thrift_server_impl_cpp_docs.md)

### `expected`

```
        if (auto expect = ThriftServerStatus::kStopped; !status_.compare_exchange_strong(expect, ThriftServerStatus::kRunning)) {
            Unrecove...
```

[↑ Back to docs](thrift_server_impl_cpp_docs.md)

### `express`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](thrift_server_impl_cpp_docs.md)


## F

### `false`

```
        server->stop();
        started_ = false;
    }
```

[↑ Back to docs](thrift_server_impl_cpp_docs.md)

### `file`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](thrift_server_impl_cpp_docs.md)

### `final`

```

class InfinityServiceCloneFactory final : public infinity_thrift_rpc::InfinityServiceIfFactory {
public:
```

[↑ Back to docs](thrift_server_impl_cpp_docs.md)

### `fmt`

```

    fmt::print("API server listen on {}: {}\n", server_address, port_no);
    //    std::cout << "API server listen on: " << server_address << ": " <...
```

[↑ Back to docs](thrift_server_impl_cpp_docs.md)

### `for`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](thrift_server_impl_cpp_docs.md)

### `format`

```
        if (auto expect = ThriftServerStatus::kStopped; !status_.compare_exchange_strong(expect, ThriftServerStatus::kRunning)) {
            Unrecove...
```

[↑ Back to docs](thrift_server_impl_cpp_docs.md)


## G

### `governing`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](thrift_server_impl_cpp_docs.md)


## H

### `handler`

```

    void releaseHandler(infinity_thrift_rpc::InfinityServiceIf *handler) final { delete handler; }
};
```

[↑ Back to docs](thrift_server_impl_cpp_docs.md)

### `https`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](thrift_server_impl_cpp_docs.md)


## I

### `Inc`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](thrift_server_impl_cpp_docs.md)

### `InfiniFlow`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](thrift_server_impl_cpp_docs.md)

### `Infinity`

```

class InfinityServiceCloneFactory final : public infinity_thrift_rpc::InfinityServiceIfFactory {
public:
```

[↑ Back to docs](thrift_server_impl_cpp_docs.md)

### `InfinityServiceCloneFactory`

```

class InfinityServiceCloneFactory final : public infinity_thrift_rpc::InfinityServiceIfFactory {
public:
```

[↑ Back to docs](thrift_server_impl_cpp_docs.md)

### `InfinityServiceIf`

```

class InfinityServiceCloneFactory final : public infinity_thrift_rpc::InfinityServiceIfFactory {
public:
```

[↑ Back to docs](thrift_server_impl_cpp_docs.md)

### `InfinityServiceIfFactory`

```

class InfinityServiceCloneFactory final : public infinity_thrift_rpc::InfinityServiceIfFactory {
public:
```

[↑ Back to docs](thrift_server_impl_cpp_docs.md)

### `InfinityServiceProcessor`

```
    server = std::make_unique<TThreadedServer>(
        std::make_shared<infinity_thrift_rpc::InfinityServiceProcessorFactory>(std::make_shared<Infini...
```

[↑ Back to docs](thrift_server_impl_cpp_docs.md)

### `InfinityServiceProcessorFactory`

```
    server = std::make_unique<TThreadedServer>(
        std::make_shared<infinity_thrift_rpc::InfinityServiceProcessorFactory>(std::make_shared<Infini...
```

[↑ Back to docs](thrift_server_impl_cpp_docs.md)

### `InfinityThriftService`

```

    infinity_thrift_rpc::InfinityServiceIf *getHandler(const apache::thrift::TConnectionInfo &connInfo) final { return new InfinityThriftService; }

```

[↑ Back to docs](thrift_server_impl_cpp_docs.md)

### `Init`

```

void ThreadedThriftServer::Init(const std::string &server_address, i32 port_no) {

```

[↑ Back to docs](thrift_server_impl_cpp_docs.md)

### `i32`

```

void ThreadedThriftServer::Init(const std::string &server_address, i32 port_no) {

```

[↑ Back to docs](thrift_server_impl_cpp_docs.md)

### `impl`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](thrift_server_impl_cpp_docs.md)

### `implied`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](thrift_server_impl_cpp_docs.md)

### `import`

```

import :thrift_server;
import :infinity_thrift_service;
```

[↑ Back to docs](thrift_server_impl_cpp_docs.md)

### `infinity`

```

module infinity_core:thrift_server.impl;

```

[↑ Back to docs](thrift_server_impl_cpp_docs.md)

### `infinity_core`

```

module infinity_core:thrift_server.impl;

```

[↑ Back to docs](thrift_server_impl_cpp_docs.md)

### `infinity_exception`

```
import :infinity_thrift_types;
import :infinity_exception;

```

[↑ Back to docs](thrift_server_impl_cpp_docs.md)

### `infinity_thrift_rpc`

```

class InfinityServiceCloneFactory final : public infinity_thrift_rpc::InfinityServiceIfFactory {
public:
```

[↑ Back to docs](thrift_server_impl_cpp_docs.md)

### `infinity_thrift_service`

```
import :thrift_server;
import :infinity_thrift_service;
import :infinity_thrift_types;
```

[↑ Back to docs](thrift_server_impl_cpp_docs.md)

### `infinity_thrift_types`

```
import :infinity_thrift_service;
import :infinity_thrift_types;
import :infinity_exception;
```

[↑ Back to docs](thrift_server_impl_cpp_docs.md)

### `initialized`

```

    initialized_ = true;
}
```

[↑ Back to docs](thrift_server_impl_cpp_docs.md)

### `initialized_`

```

    initialized_ = true;
}
```

[↑ Back to docs](thrift_server_impl_cpp_docs.md)


## J

### `join`

```
    if (started_) {
        server_thread_->join();
        started_ = false;
```

[↑ Back to docs](thrift_server_impl_cpp_docs.md)


## K

### `KIND`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](thrift_server_impl_cpp_docs.md)


## L

### `LICENSE`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](thrift_server_impl_cpp_docs.md)

### `License`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](thrift_server_impl_cpp_docs.md)

### `Licensed`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](thrift_server_impl_cpp_docs.md)

### `language`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](thrift_server_impl_cpp_docs.md)

### `law`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](thrift_server_impl_cpp_docs.md)

### `licenses`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](thrift_server_impl_cpp_docs.md)

### `limit`

```
// See the License for the specific language governing permissions and
// limitations under the License.

```

[↑ Back to docs](thrift_server_impl_cpp_docs.md)

### `limitations`

```
// See the License for the specific language governing permissions and
// limitations under the License.

```

[↑ Back to docs](thrift_server_impl_cpp_docs.md)

### `listen`

```

    fmt::print("API server listen on {}: {}\n", server_address, port_no);
    //    std::cout << "API server listen on: " << server_address << ": " <...
```

[↑ Back to docs](thrift_server_impl_cpp_docs.md)


## M

### `make_shared`

```
    //    std::cout << "API server listen on: " << server_address << ": " << port_no << std::endl;
    std::shared_ptr<TBinaryProtocolFactory> binary_...
```

[↑ Back to docs](thrift_server_impl_cpp_docs.md)

### `make_unique`

```
    binary_protocol_factory->setStrict(true, true);
    server = std::make_unique<TThreadedServer>(
        std::make_shared<infinity_thrift_rpc::Infi...
```

[↑ Back to docs](thrift_server_impl_cpp_docs.md)

### `may`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](thrift_server_impl_cpp_docs.md)

### `module`

```

module infinity_core:thrift_server.impl;

```

[↑ Back to docs](thrift_server_impl_cpp_docs.md)


## N

### `Non`

```

void NonBlockPoolThriftServer::Init(const std::string &server_address, i32 port_no, i32 pool_size) {

```

[↑ Back to docs](thrift_server_impl_cpp_docs.md)

### `NonBlockPoolThriftServer`

```

void NonBlockPoolThriftServer::Init(const std::string &server_address, i32 port_no, i32 pool_size) {

```

[↑ Back to docs](thrift_server_impl_cpp_docs.md)

### `namespace`

```

namespace infinity {

```

[↑ Back to docs](thrift_server_impl_cpp_docs.md)

### `new`

```

    infinity_thrift_rpc::InfinityServiceIf *getHandler(const apache::thrift::TConnectionInfo &connInfo) final { return new InfinityThriftService; }

```

[↑ Back to docs](thrift_server_impl_cpp_docs.md)

### `non_block_socket`

```

    std::shared_ptr<TNonblockingServerSocket> non_block_socket = std::make_shared<TNonblockingServerSocket>(server_address, port_no);

```

[↑ Back to docs](thrift_server_impl_cpp_docs.md)

### `not`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](thrift_server_impl_cpp_docs.md)

### `notify_one`

```
        status_.store(ThriftServerStatus::kStopped);
        status_.notify_one();
    });
```

[↑ Back to docs](thrift_server_impl_cpp_docs.md)


## O

### `obtain`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](thrift_server_impl_cpp_docs.md)

### `org`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](thrift_server_impl_cpp_docs.md)


## P

### `PoolThriftServer`

```

void PoolThriftServer::Init(const std::string &server_address, i32 port_no, i32 pool_size) {

```

[↑ Back to docs](thrift_server_impl_cpp_docs.md)

### `permissions`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](thrift_server_impl_cpp_docs.md)

### `pool`

```

void PoolThriftServer::Init(const std::string &server_address, i32 port_no, i32 pool_size) {

```

[↑ Back to docs](thrift_server_impl_cpp_docs.md)

### `pool_size`

```

void PoolThriftServer::Init(const std::string &server_address, i32 port_no, i32 pool_size) {

```

[↑ Back to docs](thrift_server_impl_cpp_docs.md)

### `port_no`

```

void ThreadedThriftServer::Init(const std::string &server_address, i32 port_no) {

```

[↑ Back to docs](thrift_server_impl_cpp_docs.md)

### `print`

```

    fmt::print("API server listen on {}: {}\n", server_address, port_no);
    //    std::cout << "API server listen on: " << server_address << ": " <...
```

[↑ Back to docs](thrift_server_impl_cpp_docs.md)

### `protocol`

```
    //    std::cout << "API server listen on: " << server_address << ": " << port_no << std::endl;
    std::shared_ptr<TBinaryProtocolFactory> binary_...
```

[↑ Back to docs](thrift_server_impl_cpp_docs.md)

### `protocol_factory`

```
    //    std::cout << "API server listen on: " << server_address << ": " << port_no << std::endl;
    std::shared_ptr<TBinaryProtocolFactory> binary_...
```

[↑ Back to docs](thrift_server_impl_cpp_docs.md)

### `public`

```

class InfinityServiceCloneFactory final : public infinity_thrift_rpc::InfinityServiceIfFactory {
public:
```

[↑ Back to docs](thrift_server_impl_cpp_docs.md)


## R

### `required`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](thrift_server_impl_cpp_docs.md)

### `reserved`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](thrift_server_impl_cpp_docs.md)

### `return`

```

    infinity_thrift_rpc::InfinityServiceIf *getHandler(const apache::thrift::TConnectionInfo &connInfo) final { return new InfinityThriftService; }

```

[↑ Back to docs](thrift_server_impl_cpp_docs.md)

### `rights`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](thrift_server_impl_cpp_docs.md)


## S

### `SDK`

```

    fmt::print("API server(for Infinity-SDK) listen on {}: {}, connection limit: {}\n", server_address, port_no, pool_size);
    //    std::cout << "...
```

[↑ Back to docs](thrift_server_impl_cpp_docs.md)

### `See`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](thrift_server_impl_cpp_docs.md)

### `Shutdown`

```

void ThreadedThriftServer::Shutdown() {
    if (started_) {
```

[↑ Back to docs](thrift_server_impl_cpp_docs.md)

### `Start`

```

void ThreadedThriftServer::Start() {
    if (started_) {
```

[↑ Back to docs](thrift_server_impl_cpp_docs.md)

### `serve`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](thrift_server_impl_cpp_docs.md)

### `server`

```

module infinity_core:thrift_server.impl;

```

[↑ Back to docs](thrift_server_impl_cpp_docs.md)

### `server_address`

```

void ThreadedThriftServer::Init(const std::string &server_address, i32 port_no) {

```

[↑ Back to docs](thrift_server_impl_cpp_docs.md)

### `server_socket`

```

    auto server_socket = std::make_shared<apache::thrift::transport::TServerSocket>(server_address, port_no);

```

[↑ Back to docs](thrift_server_impl_cpp_docs.md)

### `server_thread_`

```

    //    server_thread_ = thread_factory->newThread(std::shared_ptr<TServer>(
    //        new TNonblockingServer(serviceProcessor, protocolFactory...
```

[↑ Back to docs](thrift_server_impl_cpp_docs.md)

### `service_handler_`

```
    std::shared_ptr<ThreadFactory> thread_factory = std::make_shared<ThreadFactory>();
    service_handler_ = std::make_shared<InfinityThriftService>(...
```

[↑ Back to docs](thrift_server_impl_cpp_docs.md)

### `service_processor`

```
    service_handler_ = std::make_shared<InfinityThriftService>();
    std::shared_ptr<infinity_thrift_rpc::InfinityServiceProcessor> service_processor...
```

[↑ Back to docs](thrift_server_impl_cpp_docs.md)

### `shared_ptr`

```
    //    std::cout << "API server listen on: " << server_address << ": " << port_no << std::endl;
    std::shared_ptr<TBinaryProtocolFactory> binary_...
```

[↑ Back to docs](thrift_server_impl_cpp_docs.md)

### `software`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](thrift_server_impl_cpp_docs.md)

### `specific`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](thrift_server_impl_cpp_docs.md)

### `start`

```
void ThreadedThriftServer::Start() {
    if (started_) {
        return;
```

[↑ Back to docs](thrift_server_impl_cpp_docs.md)

### `started_`

```
void ThreadedThriftServer::Start() {
    if (started_) {
        return;
```

[↑ Back to docs](thrift_server_impl_cpp_docs.md)

### `state`

```
        if (auto expect = ThriftServerStatus::kStopped; !status_.compare_exchange_strong(expect, ThriftServerStatus::kRunning)) {
            Unrecove...
```

[↑ Back to docs](thrift_server_impl_cpp_docs.md)

### `status_`

```
    {
        if (auto expect = ThriftServerStatus::kStopped; !status_.compare_exchange_strong(expect, ThriftServerStatus::kRunning)) {
            Un...
```

[↑ Back to docs](thrift_server_impl_cpp_docs.md)

### `std`

```

import std;
import third_party;
```

[↑ Back to docs](thrift_server_impl_cpp_docs.md)

### `stop`

```
    if (started_) {
        server->stop();
        started_ = false;
```

[↑ Back to docs](thrift_server_impl_cpp_docs.md)

### `store`

```

        status_.store(ThriftServerStatus::kStopped);
        status_.notify_one();
```

[↑ Back to docs](thrift_server_impl_cpp_docs.md)

### `string`

```

void ThreadedThriftServer::Init(const std::string &server_address, i32 port_no) {

```

[↑ Back to docs](thrift_server_impl_cpp_docs.md)


## T

### `TBinaryProtocolFactory`

```
    //    std::cout << "API server listen on: " << server_address << ": " << port_no << std::endl;
    std::shared_ptr<TBinaryProtocolFactory> binary_...
```

[↑ Back to docs](thrift_server_impl_cpp_docs.md)

### `TBufferedTransportFactory`

```
        std::make_shared<TServerSocket>(server_address, port_no),
        std::make_shared<TBufferedTransportFactory>(),
        binary_protocol_facto...
```

[↑ Back to docs](thrift_server_impl_cpp_docs.md)

### `TCompactProtocolFactory`

```
    auto protocol_factory = std::make_shared<apache::thrift::protocol::TBinaryProtocolFactory>();
    //    std::shared_ptr<TCompactProtocolFactory> p...
```

[↑ Back to docs](thrift_server_impl_cpp_docs.md)

### `TConnectionInfo`

```

    infinity_thrift_rpc::InfinityServiceIf *getHandler(const apache::thrift::TConnectionInfo &connInfo) final { return new InfinityThriftService; }

```

[↑ Back to docs](thrift_server_impl_cpp_docs.md)

### `THRIFT_SERVER_TYPE`

```
// Thrift server
#define THRIFT_SERVER_TYPE 0

```

[↑ Back to docs](thrift_server_impl_cpp_docs.md)

### `TNonblockingServer`

```

    std::shared_ptr<TNonblockingServerSocket> non_block_socket = std::make_shared<TNonblockingServerSocket>(server_address, port_no);

```

[↑ Back to docs](thrift_server_impl_cpp_docs.md)

### `TNonblockingServerSocket`

```

    std::shared_ptr<TNonblockingServerSocket> non_block_socket = std::make_shared<TNonblockingServerSocket>(server_address, port_no);

```

[↑ Back to docs](thrift_server_impl_cpp_docs.md)

### `TProtocolFactory`

```
        std::make_shared<infinity_thrift_rpc::InfinityServiceProcessor>(service_handler_);
    std::shared_ptr<TProtocolFactory> protocol_factory = st...
```

[↑ Back to docs](thrift_server_impl_cpp_docs.md)

### `TServer`

```
        std::make_shared<infinity_thrift_rpc::InfinityServiceProcessorFactory>(std::make_shared<InfinityServiceCloneFactory>()),
        std::make_sha...
```

[↑ Back to docs](thrift_server_impl_cpp_docs.md)

### `TServerSocket`

```
        std::make_shared<infinity_thrift_rpc::InfinityServiceProcessorFactory>(std::make_shared<InfinityServiceCloneFactory>()),
        std::make_sha...
```

[↑ Back to docs](thrift_server_impl_cpp_docs.md)

### `TThreadPoolServer`

```

    server = std::make_unique<apache::thrift::server::TThreadPoolServer>(
        std::make_shared<infinity_thrift_rpc::InfinityServiceProcessorFacto...
```

[↑ Back to docs](thrift_server_impl_cpp_docs.md)

### `TThreadedServer`

```
    binary_protocol_factory->setStrict(true, true);
    server = std::make_unique<TThreadedServer>(
        std::make_shared<infinity_thrift_rpc::Infi...
```

[↑ Back to docs](thrift_server_impl_cpp_docs.md)

### `ThreadFactory`

```

    auto threadFactory = std::make_shared<apache::thrift::concurrency::ThreadFactory>();

```

[↑ Back to docs](thrift_server_impl_cpp_docs.md)

### `ThreadManager`

```

    std::shared_ptr<apache::thrift::concurrency::ThreadManager> threadManager =
        apache::thrift::concurrency::ThreadManager::newSimpleThreadMa...
```

[↑ Back to docs](thrift_server_impl_cpp_docs.md)

### `ThreadedThriftServer`

```

void ThreadedThriftServer::Init(const std::string &server_address, i32 port_no) {

```

[↑ Back to docs](thrift_server_impl_cpp_docs.md)

### `Thrift`

```

    infinity_thrift_rpc::InfinityServiceIf *getHandler(const apache::thrift::TConnectionInfo &connInfo) final { return new InfinityThriftService; }

```

[↑ Back to docs](thrift_server_impl_cpp_docs.md)

### `ThriftServerStatus`

```
    {
        if (auto expect = ThriftServerStatus::kStopped; !status_.compare_exchange_strong(expect, ThriftServerStatus::kRunning)) {
            Un...
```

[↑ Back to docs](thrift_server_impl_cpp_docs.md)

### `the`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](thrift_server_impl_cpp_docs.md)

### `third_party`

```
import std;
import third_party;

```

[↑ Back to docs](thrift_server_impl_cpp_docs.md)

### `this`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](thrift_server_impl_cpp_docs.md)

### `thread`

```

    auto threadFactory = std::make_shared<apache::thrift::concurrency::ThreadFactory>();

```

[↑ Back to docs](thrift_server_impl_cpp_docs.md)

### `thread_factory`

```

    std::shared_ptr<ThreadFactory> thread_factory = std::make_shared<ThreadFactory>();
    service_handler_ = std::make_shared<InfinityThriftService>...
```

[↑ Back to docs](thrift_server_impl_cpp_docs.md)

### `thrift`

```

module infinity_core:thrift_server.impl;

```

[↑ Back to docs](thrift_server_impl_cpp_docs.md)

### `thrift_server`

```

module infinity_core:thrift_server.impl;

```

[↑ Back to docs](thrift_server_impl_cpp_docs.md)

### `transport`

```

    auto server_socket = std::make_shared<apache::thrift::transport::TServerSocket>(server_address, port_no);

```

[↑ Back to docs](thrift_server_impl_cpp_docs.md)

### `true`

```
    std::shared_ptr<TBinaryProtocolFactory> binary_protocol_factory = std::make_shared<TBinaryProtocolFactory>();
    binary_protocol_factory->setStri...
```

[↑ Back to docs](thrift_server_impl_cpp_docs.md)


## U

### `Unless`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](thrift_server_impl_cpp_docs.md)

### `UnrecoverableError`

```
    if (!initialized_) {
        UnrecoverableError("Thrift server is not initialized");
    }
```

[↑ Back to docs](thrift_server_impl_cpp_docs.md)

### `under`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](thrift_server_impl_cpp_docs.md)

### `unexpected`

```
        if (auto expect = ThriftServerStatus::kStopped; !status_.compare_exchange_strong(expect, ThriftServerStatus::kRunning)) {
            Unrecove...
```

[↑ Back to docs](thrift_server_impl_cpp_docs.md)

### `use`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](thrift_server_impl_cpp_docs.md)


## V

### `Version`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](thrift_server_impl_cpp_docs.md)

### `void`

```

    void releaseHandler(infinity_thrift_rpc::InfinityServiceIf *handler) final { delete handler; }
};
```

[↑ Back to docs](thrift_server_impl_cpp_docs.md)


## W

### `WARRANTIES`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](thrift_server_impl_cpp_docs.md)

### `WITHOUT`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](thrift_server_impl_cpp_docs.md)

### `wait`

```

    status_.wait(ThriftServerStatus::kStopping);
}
```

[↑ Back to docs](thrift_server_impl_cpp_docs.md)

### `with`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](thrift_server_impl_cpp_docs.md)

### `writing`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](thrift_server_impl_cpp_docs.md)

### `www`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](thrift_server_impl_cpp_docs.md)


## Y

### `You`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](thrift_server_impl_cpp_docs.md)

### `you`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](thrift_server_impl_cpp_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
