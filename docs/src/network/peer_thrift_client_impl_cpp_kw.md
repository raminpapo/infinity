# Keywords Index: peer_thrift_client_impl.cpp

**Source:** `src/network/peer_thrift_client_impl.cpp`
**Total Keywords:** 313

---


## A

### `ANY`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](peer_thrift_client_impl_cpp_docs.md)

### `All`

```
// Copyright(C) 2024 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](peer_thrift_client_impl_cpp_docs.md)

### `Apache`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](peer_thrift_client_impl_cpp_docs.md)

### `admin`

```
import global_resource_usage;
import admin_statement;

```

[↑ Back to docs](peer_thrift_client_impl_cpp_docs.md)

### `admin_statement`

```
import global_resource_usage;
import admin_statement;

```

[↑ Back to docs](peer_thrift_client_impl_cpp_docs.md)

### `after`

```
    if (exception.has_value()) {
        LOG_CRITICAL(fmt::format("Error in data transfer in peer: {} after retrying {} times.", from_node_name_, retr...
```

[↑ Back to docs](peer_thrift_client_impl_cpp_docs.md)

### `agreed`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](peer_thrift_client_impl_cpp_docs.md)

### `and`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](peer_thrift_client_impl_cpp_docs.md)

### `apache`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](peer_thrift_client_impl_cpp_docs.md)

### `applicable`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](peer_thrift_client_impl_cpp_docs.md)

### `application`

```
        }
    } catch (apache::thrift::TApplicationException &application_exception) {
        peer_task->error_message_ = fmt::format("Sync log to no...
```

[↑ Back to docs](peer_thrift_client_impl_cpp_docs.md)

### `application_exception`

```
        }
    } catch (apache::thrift::TApplicationException &application_exception) {
        peer_task->error_message_ = fmt::format("Sync log to no...
```

[↑ Back to docs](peer_thrift_client_impl_cpp_docs.md)

### `auto`

```

        auto *socket = static_cast<apache::thrift::transport::TSocket *>(socket_.get());
        if (i64 timeout = config_ptr->PeerConnectTimeout(); ...
```

[↑ Back to docs](peer_thrift_client_impl_cpp_docs.md)


## B

### `BASIS`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](peer_thrift_client_impl_cpp_docs.md)

### `background`

```
    if (peer_task->Type() == PeerTaskType::kTerminate) {
        UnrecoverableError("Terminate the background processor");
    }
```

[↑ Back to docs](peer_thrift_client_impl_cpp_docs.md)

### `bool`

```
/// TODO: comment
Status PeerClient::UnInit(bool sync) {
    LOG_INFO(fmt::format("Peer client: {} is stopping.", from_node_name_));
```

[↑ Back to docs](peer_thrift_client_impl_cpp_docs.md)

### `break`

```
                    running = false;
                    break;
                }
```

[↑ Back to docs](peer_thrift_client_impl_cpp_docs.md)


## C

### `CONDITIONS`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](peer_thrift_client_impl_cpp_docs.md)

### `Call`

```

void PeerClient::Call(std::function<void()> call_func) {
    Config *config_ptr = InfinityContext::instance().config();
```

[↑ Back to docs](peer_thrift_client_impl_cpp_docs.md)

### `CantConnectServer`

```
    } catch (const std::exception &e) {
        status = Status::CantConnectServer(ip_address_, port_, e.what());
    }
```

[↑ Back to docs](peer_thrift_client_impl_cpp_docs.md)

### `ChangeRole`

```
                }
                case PeerTaskType::kChangeRole: {
                    LOG_TRACE(peer_task->ToString());
```

[↑ Back to docs](peer_thrift_client_impl_cpp_docs.md)

### `ChangeRoleRequest`

```
void PeerClient::ChangeRole(ChangeRoleTask *change_role_task) {
    ChangeRoleRequest request;
    ChangeRoleResponse response;
```

[↑ Back to docs](peer_thrift_client_impl_cpp_docs.md)

### `ChangeRoleResponse`

```
    ChangeRoleRequest request;
    ChangeRoleResponse response;
    request.node_name = change_role_task->node_name_;
```

[↑ Back to docs](peer_thrift_client_impl_cpp_docs.md)

### `ChangeRoleTask`

```
                    LOG_TRACE(peer_task->ToString());
                    auto *change_role_task = static_cast<ChangeRoleTask *>(peer_task.get());
   ...
```

[↑ Back to docs](peer_thrift_client_impl_cpp_docs.md)

### `Complete`

```
            }
            peer_task->Complete();
        }
```

[↑ Back to docs](peer_thrift_client_impl_cpp_docs.md)

### `Config`

```
    try {
        Config *config_ptr = InfinityContext::instance().config();

```

[↑ Back to docs](peer_thrift_client_impl_cpp_docs.md)

### `Copyright`

```
// Copyright(C) 2024 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](peer_thrift_client_impl_cpp_docs.md)

### `call_func`

```

void PeerClient::Call(std::function<void()> call_func) {
    Config *config_ptr = InfinityContext::instance().config();
```

[↑ Back to docs](peer_thrift_client_impl_cpp_docs.md)

### `can`

```
        default: {
            UnrecoverableError(fmt::format("Only follower and learner can send register message to leader"));
        }
```

[↑ Back to docs](peer_thrift_client_impl_cpp_docs.md)

### `case`

```
            switch (peer_task->Type()) {
                case PeerTaskType::kTerminate: {
                    LOG_INFO("Stop the background processor"...
```

[↑ Back to docs](peer_thrift_client_impl_cpp_docs.md)

### `catch`

```
        server_connected_ = true;
    } catch (const std::exception &e) {
        status = Status::CantConnectServer(ip_address_, port_, e.what());
```

[↑ Back to docs](peer_thrift_client_impl_cpp_docs.md)

### `change_role_task`

```
                    LOG_TRACE(peer_task->ToString());
                    auto *change_role_task = static_cast<ChangeRoleTask *>(peer_task.get());
   ...
```

[↑ Back to docs](peer_thrift_client_impl_cpp_docs.md)

### `chrono`

```
        }
        std::this_thread::sleep_for(std::chrono::milliseconds(retry_delay));
        this->Reconnect();
```

[↑ Back to docs](peer_thrift_client_impl_cpp_docs.md)

### `clear`

```
        peer_task_count_ -= peer_tasks.size();
        peer_tasks.clear();
    }
```

[↑ Back to docs](peer_thrift_client_impl_cpp_docs.md)

### `client`

```

module infinity_core:peer_thrift_client.impl;

```

[↑ Back to docs](peer_thrift_client_impl_cpp_docs.md)

### `client_`

```
        protocol_ = std::make_shared<apache::thrift::protocol::TBinaryProtocol>(transport_);
        client_ = std::make_unique<PeerServiceClient>(pro...
```

[↑ Back to docs](peer_thrift_client_impl_cpp_docs.md)

### `close`

```
    try {
        socket_->close();
        transport_->close();
```

[↑ Back to docs](peer_thrift_client_impl_cpp_docs.md)

### `cluster_manager`

```
import :infinity_context;
import :cluster_manager;
import :node_info;
```

[↑ Back to docs](peer_thrift_client_impl_cpp_docs.md)

### `comment`

```

/// TODO: comment
Status PeerClient::UnInit(bool sync) {
```

[↑ Back to docs](peer_thrift_client_impl_cpp_docs.md)

### `compliance`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](peer_thrift_client_impl_cpp_docs.md)

### `config`

```
import :node_info;
import :config;
import :utility;
```

[↑ Back to docs](peer_thrift_client_impl_cpp_docs.md)

### `config_ptr`

```
    try {
        Config *config_ptr = InfinityContext::instance().config();

```

[↑ Back to docs](peer_thrift_client_impl_cpp_docs.md)

### `const`

```
        server_connected_ = true;
    } catch (const std::exception &e) {
        status = Status::CantConnectServer(ip_address_, port_, e.what());
```

[↑ Back to docs](peer_thrift_client_impl_cpp_docs.md)

### `continue`

```
            if (from_node_name_ == other_node.node_name) {
                continue;
            }
```

[↑ Back to docs](peer_thrift_client_impl_cpp_docs.md)

### `copy`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](peer_thrift_client_impl_cpp_docs.md)


## D

### `DecrObjectCount`

```
#ifdef INFINITY_DEBUG
    GlobalResourceUsage::DecrObjectCount("PeerClient");
#endif
```

[↑ Back to docs](peer_thrift_client_impl_cpp_docs.md)

### `DequeueBulk`

```
    while (running) {
        peer_task_queue_.DequeueBulk(peer_tasks);
        for (const auto &peer_task : peer_tasks) {
```

[↑ Back to docs](peer_thrift_client_impl_cpp_docs.md)

### `Disconnect`

```
    LOG_INFO(fmt::format("Peer client: {} is stopped.", from_node_name_));
    return Disconnect();
}
```

[↑ Back to docs](peer_thrift_client_impl_cpp_docs.md)

### `data`

```
        } catch (const apache::thrift::transport::TTransportException &e) {
            LOG_ERROR(fmt::format("Error in data transfer in peer: {}. Ret...
```

[↑ Back to docs](peer_thrift_client_impl_cpp_docs.md)

### `default`

```
                }
                default: {
                    UnrecoverableError(fmt::format("Invalid peer task type"));
```

[↑ Back to docs](peer_thrift_client_impl_cpp_docs.md)

### `define`

```

#define RETRY_IF_FAIL

```

[↑ Back to docs](peer_thrift_client_impl_cpp_docs.md)

### `deque`

```
void PeerClient::Process() {
    std::deque<std::shared_ptr<PeerTask>> peer_tasks;
    bool running = true;
```

[↑ Back to docs](peer_thrift_client_impl_cpp_docs.md)

### `detach`

```
        } else {
            processor_thread_->detach();
        }
```

[↑ Back to docs](peer_thrift_client_impl_cpp_docs.md)

### `distributed`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](peer_thrift_client_impl_cpp_docs.md)


## E

### `END_OF_FILE`

```
        switch (thrift_exception.getType()) {
            case apache::thrift::transport::TTransportException::TTransportExceptionType::END_OF_FILE: {...
```

[↑ Back to docs](peer_thrift_client_impl_cpp_docs.md)

### `Enqueue`

```
        std::shared_ptr<TerminatePeerTask> terminate_task = std::make_shared<TerminatePeerTask>(!sync);
        peer_task_queue_.Enqueue(terminate_tas...
```

[↑ Back to docs](peer_thrift_client_impl_cpp_docs.md)

### `Error`

```
    if (peer_task->Type() == PeerTaskType::kTerminate) {
        UnrecoverableError("Terminate the background processor");
    }
```

[↑ Back to docs](peer_thrift_client_impl_cpp_docs.md)

### `ErrorCode`

```
                peer_task->error_message_ = thrift_exception.what();
                peer_task->error_code_ = static_cast<i64>(ErrorCode::kCantConnect...
```

[↑ Back to docs](peer_thrift_client_impl_cpp_docs.md)

### `either`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](peer_thrift_client_impl_cpp_docs.md)

### `else`

```
            processor_thread_->join();
        } else {
            processor_thread_->detach();
```

[↑ Back to docs](peer_thrift_client_impl_cpp_docs.md)

### `emplace_back`

```
                                                                             other_node.hb_count);
            peer_task->other_nodes_.emplace_back(no...
```

[↑ Back to docs](peer_thrift_client_impl_cpp_docs.md)

### `endif`

```
    GlobalResourceUsage::DecrObjectCount("PeerClient");
#endif
}
```

[↑ Back to docs](peer_thrift_client_impl_cpp_docs.md)

### `error`

```
            case apache::thrift::transport::TTransportException::TTransportExceptionType::END_OF_FILE: {
                peer_task->error_message_ = t...
```

[↑ Back to docs](peer_thrift_client_impl_cpp_docs.md)

### `error_code`

```
                peer_task->error_message_ = thrift_exception.what();
                peer_task->error_code_ = static_cast<i64>(ErrorCode::kCantConnect...
```

[↑ Back to docs](peer_thrift_client_impl_cpp_docs.md)

### `error_code_`

```
                peer_task->error_message_ = thrift_exception.what();
                peer_task->error_code_ = static_cast<i64>(ErrorCode::kCantConnect...
```

[↑ Back to docs](peer_thrift_client_impl_cpp_docs.md)

### `error_message_`

```
            case apache::thrift::transport::TTransportException::TTransportExceptionType::END_OF_FILE: {
                peer_task->error_message_ = t...
```

[↑ Back to docs](peer_thrift_client_impl_cpp_docs.md)

### `error_msg`

```
        peer_task->error_code_ = response.error_code;
        peer_task->error_message_ = response.error_msg;
    } else {
```

[↑ Back to docs](peer_thrift_client_impl_cpp_docs.md)

### `except`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](peer_thrift_client_impl_cpp_docs.md)

### `exception`

```
import :status;
import :infinity_exception;
import :peer_task;
```

[↑ Back to docs](peer_thrift_client_impl_cpp_docs.md)

### `express`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](peer_thrift_client_impl_cpp_docs.md)


## F

### `false`

```
    UnInit(true);
    server_connected_ = false;
#ifdef INFINITY_DEBUG
```

[↑ Back to docs](peer_thrift_client_impl_cpp_docs.md)

### `file`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](peer_thrift_client_impl_cpp_docs.md)

### `fmt`

```
Status PeerClient::UnInit(bool sync) {
    LOG_INFO(fmt::format("Peer client: {} is stopping.", from_node_name_));

```

[↑ Back to docs](peer_thrift_client_impl_cpp_docs.md)

### `follower`

```
        default: {
            UnrecoverableError(fmt::format("Only follower and learner can send register message to leader"));
        }
```

[↑ Back to docs](peer_thrift_client_impl_cpp_docs.md)

### `for`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](peer_thrift_client_impl_cpp_docs.md)

### `format`

```
Status PeerClient::UnInit(bool sync) {
    LOG_INFO(fmt::format("Peer client: {} is stopping.", from_node_name_));

```

[↑ Back to docs](peer_thrift_client_impl_cpp_docs.md)

### `from`

```
Status PeerClient::UnInit(bool sync) {
    LOG_INFO(fmt::format("Peer client: {} is stopping.", from_node_name_));

```

[↑ Back to docs](peer_thrift_client_impl_cpp_docs.md)

### `from_node_name_`

```
Status PeerClient::UnInit(bool sync) {
    LOG_INFO(fmt::format("Peer client: {} is stopping.", from_node_name_));

```

[↑ Back to docs](peer_thrift_client_impl_cpp_docs.md)

### `function`

```

void PeerClient::Call(std::function<void()> call_func) {
    Config *config_ptr = InfinityContext::instance().config();
```

[↑ Back to docs](peer_thrift_client_impl_cpp_docs.md)


## G

### `GlobalResourceUsage`

```
#ifdef INFINITY_DEBUG
    GlobalResourceUsage::DecrObjectCount("PeerClient");
#endif
```

[↑ Back to docs](peer_thrift_client_impl_cpp_docs.md)

### `get`

```

    if (processor_thread_.get() != nullptr) {
        std::shared_ptr<TerminatePeerTask> terminate_task = std::make_shared<TerminatePeerTask>(!sync);
```

[↑ Back to docs](peer_thrift_client_impl_cpp_docs.md)

### `global_resource_usage`

```

import global_resource_usage;
import admin_statement;
```

[↑ Back to docs](peer_thrift_client_impl_cpp_docs.md)

### `governing`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](peer_thrift_client_impl_cpp_docs.md)


## H

### `HeartBeat`

```
                }
                case PeerTaskType::kHeartBeat: {
                    LOG_TRACE(peer_task->ToString());
```

[↑ Back to docs](peer_thrift_client_impl_cpp_docs.md)

### `HeartBeatPeerTask`

```
                    LOG_TRACE(peer_task->ToString());
                    auto *heartbeat_peer_task = static_cast<HeartBeatPeerTask *>(peer_task.get()...
```

[↑ Back to docs](peer_thrift_client_impl_cpp_docs.md)

### `HeartBeatRequest`

```
void PeerClient::HeartBeat(HeartBeatPeerTask *peer_task) {
    HeartBeatRequest request;
    HeartBeatResponse response;
```

[↑ Back to docs](peer_thrift_client_impl_cpp_docs.md)

### `HeartBeatResponse`

```
    HeartBeatRequest request;
    HeartBeatResponse response;
    request.node_name = peer_task->node_name_;
```

[↑ Back to docs](peer_thrift_client_impl_cpp_docs.md)

### `Heartbeat`

```
            default: {
                UnrecoverableError("Heartbeat: error happens when data transfer to leader");
            }
```

[↑ Back to docs](peer_thrift_client_impl_cpp_docs.md)

### `happens`

```
            default: {
                UnrecoverableError("Heartbeat: error happens when data transfer to leader");
            }
```

[↑ Back to docs](peer_thrift_client_impl_cpp_docs.md)

### `has_value`

```
    }
    if (exception.has_value()) {
        LOG_CRITICAL(fmt::format("Error in data transfer in peer: {} after retrying {} times.", from_node_name_...
```

[↑ Back to docs](peer_thrift_client_impl_cpp_docs.md)

### `hb_count`

```
                                                                             0,
                                                                      ...
```

[↑ Back to docs](peer_thrift_client_impl_cpp_docs.md)

### `heart_beat_interval`

```
        peer_task->leader_term_ = response.leader_term;
        peer_task->heartbeat_interval_ = response.heart_beat_interval;
    }
```

[↑ Back to docs](peer_thrift_client_impl_cpp_docs.md)

### `heartbeat_interval_`

```
        peer_task->leader_term_ = response.leader_term;
        peer_task->heartbeat_interval_ = response.heart_beat_interval;
    }
```

[↑ Back to docs](peer_thrift_client_impl_cpp_docs.md)

### `heartbeat_peer_task`

```
                    LOG_TRACE(peer_task->ToString());
                    auto *heartbeat_peer_task = static_cast<HeartBeatPeerTask *>(peer_task.get()...
```

[↑ Back to docs](peer_thrift_client_impl_cpp_docs.md)

### `https`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](peer_thrift_client_impl_cpp_docs.md)


## I

### `INFINITY_DEBUG`

```
    server_connected_ = false;
#ifdef INFINITY_DEBUG
    GlobalResourceUsage::DecrObjectCount("PeerClient");
```

[↑ Back to docs](peer_thrift_client_impl_cpp_docs.md)

### `Inc`

```
// Copyright(C) 2024 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](peer_thrift_client_impl_cpp_docs.md)

### `InfiniFlow`

```
// Copyright(C) 2024 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](peer_thrift_client_impl_cpp_docs.md)

### `InfinityContext`

```
    try {
        Config *config_ptr = InfinityContext::instance().config();

```

[↑ Back to docs](peer_thrift_client_impl_cpp_docs.md)

### `Init`

```
PeerClient::~PeerClient() {
    UnInit(true);
    server_connected_ = false;
```

[↑ Back to docs](peer_thrift_client_impl_cpp_docs.md)

### `Invalid`

```
                default: {
                    UnrecoverableError(fmt::format("Invalid peer task type"));
                    break;
```

[↑ Back to docs](peer_thrift_client_impl_cpp_docs.md)

### `i64`

```
        auto *socket = static_cast<apache::thrift::transport::TSocket *>(socket_.get());
        if (i64 timeout = config_ptr->PeerConnectTimeout(); t...
```

[↑ Back to docs](peer_thrift_client_impl_cpp_docs.md)

### `idx`

```
        peer_task->other_nodes_.reserve(node_count);
        for (size_t idx = 0; idx < node_count; ++idx) {

```

[↑ Back to docs](peer_thrift_client_impl_cpp_docs.md)

### `ifdef`

```
    server_connected_ = false;
#ifdef INFINITY_DEBUG
    GlobalResourceUsage::DecrObjectCount("PeerClient");
```

[↑ Back to docs](peer_thrift_client_impl_cpp_docs.md)

### `impl`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](peer_thrift_client_impl_cpp_docs.md)

### `implied`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](peer_thrift_client_impl_cpp_docs.md)

### `import`

```

import :peer_thrift_client;
import :peer_server_thrift_types;
```

[↑ Back to docs](peer_thrift_client_impl_cpp_docs.md)

### `infinity`

```

module infinity_core:peer_thrift_client.impl;

```

[↑ Back to docs](peer_thrift_client_impl_cpp_docs.md)

### `infinity_context`

```
import :peer_task;
import :infinity_context;
import :cluster_manager;
```

[↑ Back to docs](peer_thrift_client_impl_cpp_docs.md)

### `infinity_core`

```

module infinity_core:peer_thrift_client.impl;

```

[↑ Back to docs](peer_thrift_client_impl_cpp_docs.md)

### `infinity_exception`

```
import :status;
import :infinity_exception;
import :peer_task;
```

[↑ Back to docs](peer_thrift_client_impl_cpp_docs.md)

### `infinity_peer_server`

```
        peer_task->error_message_ = response.error_msg;
        if (response.sender_status == infinity_peer_server::NodeStatus::type::kLostConnection)...
```

[↑ Back to docs](peer_thrift_client_impl_cpp_docs.md)

### `instance`

```
    try {
        Config *config_ptr = InfinityContext::instance().config();

```

[↑ Back to docs](peer_thrift_client_impl_cpp_docs.md)

### `ip_address_`

```

        socket_ = std::make_shared<apache::thrift::transport::TSocket>(ip_address_, port_);

```

[↑ Back to docs](peer_thrift_client_impl_cpp_docs.md)


## J

### `join`

```
        if (sync) {
            processor_thread_->join();
        } else {
```

[↑ Back to docs](peer_thrift_client_impl_cpp_docs.md)


## K

### `KIND`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](peer_thrift_client_impl_cpp_docs.md)


## L

### `LICENSE`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](peer_thrift_client_impl_cpp_docs.md)

### `LOG_CRITICAL`

```
    if (exception.has_value()) {
        LOG_CRITICAL(fmt::format("Error in data transfer in peer: {} after retrying {} times.", from_node_name_, retr...
```

[↑ Back to docs](peer_thrift_client_impl_cpp_docs.md)

### `LOG_ERROR`

```
        } catch (const apache::thrift::transport::TTransportException &e) {
            LOG_ERROR(fmt::format("Error in data transfer in peer: {}. Ret...
```

[↑ Back to docs](peer_thrift_client_impl_cpp_docs.md)

### `LOG_INFO`

```
Status PeerClient::UnInit(bool sync) {
    LOG_INFO(fmt::format("Peer client: {} is stopping.", from_node_name_));

```

[↑ Back to docs](peer_thrift_client_impl_cpp_docs.md)

### `LOG_TRACE`

```
                case PeerTaskType::kRegister: {
                    LOG_TRACE(peer_task->ToString());
                    auto *register_peer_task = s...
```

[↑ Back to docs](peer_thrift_client_impl_cpp_docs.md)

### `License`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](peer_thrift_client_impl_cpp_docs.md)

### `Licensed`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](peer_thrift_client_impl_cpp_docs.md)

### `language`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](peer_thrift_client_impl_cpp_docs.md)

### `law`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](peer_thrift_client_impl_cpp_docs.md)

### `leader`

```
        default: {
            UnrecoverableError(fmt::format("Only follower and learner can send register message to leader"));
        }
```

[↑ Back to docs](peer_thrift_client_impl_cpp_docs.md)

### `leader_name`

```
    } else {
        peer_task->leader_name_ = response.leader_name;
        peer_task->leader_term_ = response.leader_term;
```

[↑ Back to docs](peer_thrift_client_impl_cpp_docs.md)

### `leader_name_`

```
    } else {
        peer_task->leader_name_ = response.leader_name;
        peer_task->leader_term_ = response.leader_term;
```

[↑ Back to docs](peer_thrift_client_impl_cpp_docs.md)

### `leader_term`

```
        peer_task->leader_name_ = response.leader_name;
        peer_task->leader_term_ = response.leader_term;
        peer_task->heartbeat_interval_...
```

[↑ Back to docs](peer_thrift_client_impl_cpp_docs.md)

### `leader_term_`

```
        peer_task->leader_name_ = response.leader_name;
        peer_task->leader_term_ = response.leader_term;
        peer_task->heartbeat_interval_...
```

[↑ Back to docs](peer_thrift_client_impl_cpp_docs.md)

### `learner`

```
        default: {
            UnrecoverableError(fmt::format("Only follower and learner can send register message to leader"));
        }
```

[↑ Back to docs](peer_thrift_client_impl_cpp_docs.md)

### `licenses`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](peer_thrift_client_impl_cpp_docs.md)

### `limitations`

```
// See the License for the specific language governing permissions and
// limitations under the License.

```

[↑ Back to docs](peer_thrift_client_impl_cpp_docs.md)

### `log`

```
                    LOG_TRACE(peer_task->ToString());
                    SyncLogTask *sync_log_task = static_cast<SyncLogTask *>(peer_task.get());
  ...
```

[↑ Back to docs](peer_thrift_client_impl_cpp_docs.md)

### `log_count`

```
    request.node_name = peer_task->node_name_;
    size_t log_count = peer_task->log_strings_.size();
    request.log_entries.reserve(log_count);
```

[↑ Back to docs](peer_thrift_client_impl_cpp_docs.md)

### `log_entries`

```
    size_t log_count = peer_task->log_strings_.size();
    request.log_entries.reserve(log_count);
    request.on_startup = peer_task->on_register_;
```

[↑ Back to docs](peer_thrift_client_impl_cpp_docs.md)

### `log_strings_`

```
    request.node_name = peer_task->node_name_;
    size_t log_count = peer_task->log_strings_.size();
    request.log_entries.reserve(log_count);
```

[↑ Back to docs](peer_thrift_client_impl_cpp_docs.md)


## M

### `make_shared`

```
    if (status.ok()) {
        processor_thread_ = std::make_shared<std::thread>([this] { this->Process(); });
    }
```

[↑ Back to docs](peer_thrift_client_impl_cpp_docs.md)

### `make_unique`

```
        protocol_ = std::make_shared<apache::thrift::protocol::TBinaryProtocol>(transport_);
        client_ = std::make_unique<PeerServiceClient>(pro...
```

[↑ Back to docs](peer_thrift_client_impl_cpp_docs.md)

### `may`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](peer_thrift_client_impl_cpp_docs.md)

### `message`

```
        default: {
            UnrecoverableError(fmt::format("Only follower and learner can send register message to leader"));
        }
```

[↑ Back to docs](peer_thrift_client_impl_cpp_docs.md)

### `milliseconds`

```
        }
        std::this_thread::sleep_for(std::chrono::milliseconds(retry_delay));
        this->Reconnect();
```

[↑ Back to docs](peer_thrift_client_impl_cpp_docs.md)

### `module`

```

module infinity_core:peer_thrift_client.impl;

```

[↑ Back to docs](peer_thrift_client_impl_cpp_docs.md)

### `move`

```
    ++peer_task_count_;
    peer_task_queue_.Enqueue(std::move(peer_task));
}
```

[↑ Back to docs](peer_thrift_client_impl_cpp_docs.md)


## N

### `NOT_OPEN`

```
            }
            case apache::thrift::transport::TTransportException::TTransportExceptionType::NOT_OPEN: {
                peer_task->error_m...
```

[↑ Back to docs](peer_thrift_client_impl_cpp_docs.md)

### `NodeInfo`

```

            std::shared_ptr<NodeInfo> node_info = std::make_shared<NodeInfo>(node_role,
                                                             ...
```

[↑ Back to docs](peer_thrift_client_impl_cpp_docs.md)

### `NodeRole`

```
    switch (peer_task->node_role_) {
        case NodeRole::kFollower: {
            request.node_type = NodeType::type::kFollower;
```

[↑ Back to docs](peer_thrift_client_impl_cpp_docs.md)

### `NodeStatus`

```
        peer_task->error_message_ = response.error_msg;
        if (response.sender_status == infinity_peer_server::NodeStatus::type::kLostConnection)...
```

[↑ Back to docs](peer_thrift_client_impl_cpp_docs.md)

### `NodeType`

```
        case NodeRole::kFollower: {
            request.node_type = NodeType::type::kFollower;
            break;
```

[↑ Back to docs](peer_thrift_client_impl_cpp_docs.md)

### `namespace`

```

namespace infinity {

```

[↑ Back to docs](peer_thrift_client_impl_cpp_docs.md)

### `node`

```
import :cluster_manager;
import :node_info;
import :config;
```

[↑ Back to docs](peer_thrift_client_impl_cpp_docs.md)

### `node_count`

```
        peer_task->leader_term_ = response.leader_term;
        size_t node_count = response.other_nodes.size();
        peer_task->other_nodes_.reser...
```

[↑ Back to docs](peer_thrift_client_impl_cpp_docs.md)

### `node_info`

```
import :cluster_manager;
import :node_info;
import :config;
```

[↑ Back to docs](peer_thrift_client_impl_cpp_docs.md)

### `node_ip`

```
    }
    request.node_ip = peer_task->node_ip_;
    request.node_port = peer_task->node_port_;
```

[↑ Back to docs](peer_thrift_client_impl_cpp_docs.md)

### `node_ip_`

```
    }
    request.node_ip = peer_task->node_ip_;
    request.node_port = peer_task->node_port_;
```

[↑ Back to docs](peer_thrift_client_impl_cpp_docs.md)

### `node_name`

```
Status PeerClient::UnInit(bool sync) {
    LOG_INFO(fmt::format("Peer client: {} is stopping.", from_node_name_));

```

[↑ Back to docs](peer_thrift_client_impl_cpp_docs.md)

### `node_name_`

```
Status PeerClient::UnInit(bool sync) {
    LOG_INFO(fmt::format("Peer client: {} is stopping.", from_node_name_));

```

[↑ Back to docs](peer_thrift_client_impl_cpp_docs.md)

### `node_port`

```
    request.node_ip = peer_task->node_ip_;
    request.node_port = peer_task->node_port_;
    request.txn_timestamp = peer_task->txn_ts_;
```

[↑ Back to docs](peer_thrift_client_impl_cpp_docs.md)

### `node_port_`

```
    request.node_ip = peer_task->node_ip_;
    request.node_port = peer_task->node_port_;
    request.txn_timestamp = peer_task->txn_ts_;
```

[↑ Back to docs](peer_thrift_client_impl_cpp_docs.md)

### `node_role`

```
    request.node_name = peer_task->node_name_;
    switch (peer_task->node_role_) {
        case NodeRole::kFollower: {
```

[↑ Back to docs](peer_thrift_client_impl_cpp_docs.md)

### `node_role_`

```
    request.node_name = peer_task->node_name_;
    switch (peer_task->node_role_) {
        case NodeRole::kFollower: {
```

[↑ Back to docs](peer_thrift_client_impl_cpp_docs.md)

### `node_status`

```

            NodeStatus node_status = NodeStatus::kInvalid;
            switch (other_node.node_status) {
```

[↑ Back to docs](peer_thrift_client_impl_cpp_docs.md)

### `node_type`

```
        case NodeRole::kFollower: {
            request.node_type = NodeType::type::kFollower;
            break;
```

[↑ Back to docs](peer_thrift_client_impl_cpp_docs.md)

### `not`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](peer_thrift_client_impl_cpp_docs.md)

### `nullptr`

```

    if (processor_thread_.get() != nullptr) {
        std::shared_ptr<TerminatePeerTask> terminate_task = std::make_shared<TerminatePeerTask>(!sync);
```

[↑ Back to docs](peer_thrift_client_impl_cpp_docs.md)


## O

### `Only`

```
        default: {
            UnrecoverableError(fmt::format("Only follower and learner can send register message to leader"));
        }
```

[↑ Back to docs](peer_thrift_client_impl_cpp_docs.md)

### `obtain`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](peer_thrift_client_impl_cpp_docs.md)

### `on_register_`

```
    request.log_entries.reserve(log_count);
    request.on_startup = peer_task->on_register_;
    for (size_t i = 0; i < log_count; ++i) {
```

[↑ Back to docs](peer_thrift_client_impl_cpp_docs.md)

### `on_startup`

```
    request.log_entries.reserve(log_count);
    request.on_startup = peer_task->on_register_;
    for (size_t i = 0; i < log_count; ++i) {
```

[↑ Back to docs](peer_thrift_client_impl_cpp_docs.md)

### `open`

```
        client_ = std::make_unique<PeerServiceClient>(protocol_);
        transport_->open();
        server_connected_ = true;
```

[↑ Back to docs](peer_thrift_client_impl_cpp_docs.md)

### `optional`

```
    i64 retry_delay = config_ptr->PeerRetryDelay();
    std::optional<apache::thrift::transport::TTransportException> exception;
    for (i64 retry_co...
```

[↑ Back to docs](peer_thrift_client_impl_cpp_docs.md)

### `org`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](peer_thrift_client_impl_cpp_docs.md)

### `other_node`

```
        peer_task->leader_term_ = response.leader_term;
        size_t node_count = response.other_nodes.size();
        peer_task->other_nodes_.reser...
```

[↑ Back to docs](peer_thrift_client_impl_cpp_docs.md)

### `other_nodes`

```
        peer_task->leader_term_ = response.leader_term;
        size_t node_count = response.other_nodes.size();
        peer_task->other_nodes_.reser...
```

[↑ Back to docs](peer_thrift_client_impl_cpp_docs.md)

### `other_nodes_`

```
        size_t node_count = response.other_nodes.size();
        peer_task->other_nodes_.reserve(node_count);
        for (size_t idx = 0; idx < node_...
```

[↑ Back to docs](peer_thrift_client_impl_cpp_docs.md)


## P

### `Peer`

```

PeerClient::~PeerClient() {
    UnInit(true);
```

[↑ Back to docs](peer_thrift_client_impl_cpp_docs.md)

### `PeerClient`

```

PeerClient::~PeerClient() {
    UnInit(true);
```

[↑ Back to docs](peer_thrift_client_impl_cpp_docs.md)

### `PeerConnectTimeout`

```
        auto *socket = static_cast<apache::thrift::transport::TSocket *>(socket_.get());
        if (i64 timeout = config_ptr->PeerConnectTimeout(); t...
```

[↑ Back to docs](peer_thrift_client_impl_cpp_docs.md)

### `PeerRecvTimeout`

```
        }
        if (i64 timeout = config_ptr->PeerRecvTimeout(); timeout > 0) {
            socket->setRecvTimeout(timeout);
```

[↑ Back to docs](peer_thrift_client_impl_cpp_docs.md)

### `PeerRetryCount`

```
    Config *config_ptr = InfinityContext::instance().config();
    i64 retry_num = config_ptr->PeerRetryCount();
    i64 retry_delay = config_ptr->Pee...
```

[↑ Back to docs](peer_thrift_client_impl_cpp_docs.md)

### `PeerRetryDelay`

```
    i64 retry_num = config_ptr->PeerRetryCount();
    i64 retry_delay = config_ptr->PeerRetryDelay();
    std::optional<apache::thrift::transport::TTr...
```

[↑ Back to docs](peer_thrift_client_impl_cpp_docs.md)

### `PeerSendTimeout`

```
        }
        if (i64 timeout = config_ptr->PeerSendTimeout(); timeout > 0) {
            socket->setSendTimeout(timeout);
```

[↑ Back to docs](peer_thrift_client_impl_cpp_docs.md)

### `PeerServiceClient`

```
        protocol_ = std::make_shared<apache::thrift::protocol::TBinaryProtocol>(transport_);
        client_ = std::make_unique<PeerServiceClient>(pro...
```

[↑ Back to docs](peer_thrift_client_impl_cpp_docs.md)

### `PeerTask`

```
    if (processor_thread_.get() != nullptr) {
        std::shared_ptr<TerminatePeerTask> terminate_task = std::make_shared<TerminatePeerTask>(!sync);
...
```

[↑ Back to docs](peer_thrift_client_impl_cpp_docs.md)

### `PeerTaskType`

```
void PeerClient::Send(std::shared_ptr<PeerTask> peer_task) {
    if (peer_task->Type() == PeerTaskType::kTerminate) {
        UnrecoverableError("Term...
```

[↑ Back to docs](peer_thrift_client_impl_cpp_docs.md)

### `Process`

```
    if (status.ok()) {
        processor_thread_ = std::make_shared<std::thread>([this] { this->Process(); });
    }
```

[↑ Back to docs](peer_thrift_client_impl_cpp_docs.md)

### `peer`

```

module infinity_core:peer_thrift_client.impl;

```

[↑ Back to docs](peer_thrift_client_impl_cpp_docs.md)

### `peer_server_thrift_types`

```
import :peer_thrift_client;
import :peer_server_thrift_types;
import :status;
```

[↑ Back to docs](peer_thrift_client_impl_cpp_docs.md)

### `peer_task`

```
import :infinity_exception;
import :peer_task;
import :infinity_context;
```

[↑ Back to docs](peer_thrift_client_impl_cpp_docs.md)

### `peer_task_count_`

```
    }
    ++peer_task_count_;
    peer_task_queue_.Enqueue(std::move(peer_task));
```

[↑ Back to docs](peer_thrift_client_impl_cpp_docs.md)

### `peer_task_queue_`

```
        std::shared_ptr<TerminatePeerTask> terminate_task = std::make_shared<TerminatePeerTask>(!sync);
        peer_task_queue_.Enqueue(terminate_tas...
```

[↑ Back to docs](peer_thrift_client_impl_cpp_docs.md)

### `peer_tasks`

```
void PeerClient::Process() {
    std::deque<std::shared_ptr<PeerTask>> peer_tasks;
    bool running = true;
```

[↑ Back to docs](peer_thrift_client_impl_cpp_docs.md)

### `peer_thrift_client`

```

module infinity_core:peer_thrift_client.impl;

```

[↑ Back to docs](peer_thrift_client_impl_cpp_docs.md)

### `permissions`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](peer_thrift_client_impl_cpp_docs.md)

### `port_`

```

        socket_ = std::make_shared<apache::thrift::transport::TSocket>(ip_address_, port_);

```

[↑ Back to docs](peer_thrift_client_impl_cpp_docs.md)

### `processor`

```
    if (status.ok()) {
        processor_thread_ = std::make_shared<std::thread>([this] { this->Process(); });
    }
```

[↑ Back to docs](peer_thrift_client_impl_cpp_docs.md)

### `processor_thread_`

```
    if (status.ok()) {
        processor_thread_ = std::make_shared<std::thread>([this] { this->Process(); });
    }
```

[↑ Back to docs](peer_thrift_client_impl_cpp_docs.md)

### `protocol`

```
        transport_ = std::make_shared<apache::thrift::transport::TBufferedTransport>(socket_);
        protocol_ = std::make_shared<apache::thrift::pr...
```

[↑ Back to docs](peer_thrift_client_impl_cpp_docs.md)

### `protocol_`

```
        transport_ = std::make_shared<apache::thrift::transport::TBufferedTransport>(socket_);
        protocol_ = std::make_shared<apache::thrift::pr...
```

[↑ Back to docs](peer_thrift_client_impl_cpp_docs.md)


## R

### `RETRY_IF_FAIL`

```

#define RETRY_IF_FAIL

```

[↑ Back to docs](peer_thrift_client_impl_cpp_docs.md)

### `Reconnect`

```

    Status status = Reconnect();
    if (status.ok()) {
```

[↑ Back to docs](peer_thrift_client_impl_cpp_docs.md)

### `Register`

```
                }
                case PeerTaskType::kRegister: {
                    LOG_TRACE(peer_task->ToString());
```

[↑ Back to docs](peer_thrift_client_impl_cpp_docs.md)

### `RegisterPeerTask`

```
                    LOG_TRACE(peer_task->ToString());
                    auto *register_peer_task = static_cast<RegisterPeerTask *>(peer_task.get());...
```

[↑ Back to docs](peer_thrift_client_impl_cpp_docs.md)

### `RegisterRequest`

```

    RegisterRequest request;
    request.node_name = peer_task->node_name_;
```

[↑ Back to docs](peer_thrift_client_impl_cpp_docs.md)

### `RegisterResponse`

```

    RegisterResponse response;

```

[↑ Back to docs](peer_thrift_client_impl_cpp_docs.md)

### `Retry`

```
    Config *config_ptr = InfinityContext::instance().config();
    i64 retry_num = config_ptr->PeerRetryCount();
    i64 retry_delay = config_ptr->Pee...
```

[↑ Back to docs](peer_thrift_client_impl_cpp_docs.md)

### `register`

```
                    LOG_TRACE(peer_task->ToString());
                    auto *register_peer_task = static_cast<RegisterPeerTask *>(peer_task.get());...
```

[↑ Back to docs](peer_thrift_client_impl_cpp_docs.md)

### `register_peer_task`

```
                    LOG_TRACE(peer_task->ToString());
                    auto *register_peer_task = static_cast<RegisterPeerTask *>(peer_task.get());...
```

[↑ Back to docs](peer_thrift_client_impl_cpp_docs.md)

### `request`

```

    RegisterRequest request;
    request.node_name = peer_task->node_name_;
```

[↑ Back to docs](peer_thrift_client_impl_cpp_docs.md)

### `required`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](peer_thrift_client_impl_cpp_docs.md)

### `reserve`

```
// Copyright(C) 2024 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](peer_thrift_client_impl_cpp_docs.md)

### `reserved`

```
// Copyright(C) 2024 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](peer_thrift_client_impl_cpp_docs.md)

### `reset`

```
        }
        processor_thread_.reset();
    }
```

[↑ Back to docs](peer_thrift_client_impl_cpp_docs.md)

### `response`

```

    RegisterResponse response;

```

[↑ Back to docs](peer_thrift_client_impl_cpp_docs.md)

### `retry_count`

```
    std::optional<apache::thrift::transport::TTransportException> exception;
    for (i64 retry_count = 0; retry_count <= retry_num; ++retry_count) {
...
```

[↑ Back to docs](peer_thrift_client_impl_cpp_docs.md)

### `retry_delay`

```
    i64 retry_num = config_ptr->PeerRetryCount();
    i64 retry_delay = config_ptr->PeerRetryDelay();
    std::optional<apache::thrift::transport::TTr...
```

[↑ Back to docs](peer_thrift_client_impl_cpp_docs.md)

### `retry_num`

```
    Config *config_ptr = InfinityContext::instance().config();
    i64 retry_num = config_ptr->PeerRetryCount();
    i64 retry_delay = config_ptr->Pee...
```

[↑ Back to docs](peer_thrift_client_impl_cpp_docs.md)

### `retrying`

```
    if (exception.has_value()) {
        LOG_CRITICAL(fmt::format("Error in data transfer in peer: {} after retrying {} times.", from_node_name_, retr...
```

[↑ Back to docs](peer_thrift_client_impl_cpp_docs.md)

### `return`

```

    return status;
}
```

[↑ Back to docs](peer_thrift_client_impl_cpp_docs.md)

### `rights`

```
// Copyright(C) 2024 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](peer_thrift_client_impl_cpp_docs.md)

### `role`

```
                    LOG_TRACE(peer_task->ToString());
                    auto *change_role_task = static_cast<ChangeRoleTask *>(peer_task.get());
   ...
```

[↑ Back to docs](peer_thrift_client_impl_cpp_docs.md)

### `role_name_`

```
    request.node_type = infinity_peer_server::NodeType::kInvalid;
    ToLower(change_role_task->role_name_);
    if (change_role_task->role_name_ == "...
```

[↑ Back to docs](peer_thrift_client_impl_cpp_docs.md)

### `running`

```
    std::deque<std::shared_ptr<PeerTask>> peer_tasks;
    bool running = true;
    while (running) {
```

[↑ Back to docs](peer_thrift_client_impl_cpp_docs.md)


## S

### `See`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](peer_thrift_client_impl_cpp_docs.md)

### `Send`

```
        }
        if (i64 timeout = config_ptr->PeerSendTimeout(); timeout > 0) {
            socket->setSendTimeout(timeout);
```

[↑ Back to docs](peer_thrift_client_impl_cpp_docs.md)

### `Status`

```

Status PeerClient::Init() {

```

[↑ Back to docs](peer_thrift_client_impl_cpp_docs.md)

### `Stop`

```
                case PeerTaskType::kTerminate: {
                    LOG_INFO("Stop the background processor");
                    running = false;
```

[↑ Back to docs](peer_thrift_client_impl_cpp_docs.md)

### `Sync`

```
                }
                case PeerTaskType::kLogSync: {
                    LOG_TRACE(peer_task->ToString());
```

[↑ Back to docs](peer_thrift_client_impl_cpp_docs.md)

### `SyncLog`

```
                    LOG_TRACE(peer_task->ToString());
                    SyncLogTask *sync_log_task = static_cast<SyncLogTask *>(peer_task.get());
  ...
```

[↑ Back to docs](peer_thrift_client_impl_cpp_docs.md)

### `SyncLogRequest`

```
void PeerClient::SyncLogs(SyncLogTask *peer_task) {
    SyncLogRequest request;
    SyncLogResponse response;
```

[↑ Back to docs](peer_thrift_client_impl_cpp_docs.md)

### `SyncLogResponse`

```
    SyncLogRequest request;
    SyncLogResponse response;
    request.node_name = peer_task->node_name_;
```

[↑ Back to docs](peer_thrift_client_impl_cpp_docs.md)

### `SyncLogTask`

```
                    LOG_TRACE(peer_task->ToString());
                    SyncLogTask *sync_log_task = static_cast<SyncLogTask *>(peer_task.get());
  ...
```

[↑ Back to docs](peer_thrift_client_impl_cpp_docs.md)

### `SyncLogs`

```
                    SyncLogTask *sync_log_task = static_cast<SyncLogTask *>(peer_task.get());
                    SyncLogs(sync_log_task);
           ...
```

[↑ Back to docs](peer_thrift_client_impl_cpp_docs.md)

### `send`

```
        default: {
            UnrecoverableError(fmt::format("Only follower and learner can send register message to leader"));
        }
```

[↑ Back to docs](peer_thrift_client_impl_cpp_docs.md)

### `sender`

```
        peer_task->error_message_ = response.error_msg;
        if (response.sender_status == infinity_peer_server::NodeStatus::type::kLostConnection)...
```

[↑ Back to docs](peer_thrift_client_impl_cpp_docs.md)

### `sender_status`

```
        peer_task->error_message_ = response.error_msg;
        if (response.sender_status == infinity_peer_server::NodeStatus::type::kLostConnection)...
```

[↑ Back to docs](peer_thrift_client_impl_cpp_docs.md)

### `sender_status_`

```
            peer_task->leader_term_ = response.leader_term;
            peer_task->sender_status_ = NodeStatus::kLostConnection;
        }
```

[↑ Back to docs](peer_thrift_client_impl_cpp_docs.md)

### `server_connected_`

```
    UnInit(true);
    server_connected_ = false;
#ifdef INFINITY_DEBUG
```

[↑ Back to docs](peer_thrift_client_impl_cpp_docs.md)

### `shared_ptr`

```
    if (processor_thread_.get() != nullptr) {
        std::shared_ptr<TerminatePeerTask> terminate_task = std::make_shared<TerminatePeerTask>(!sync);
...
```

[↑ Back to docs](peer_thrift_client_impl_cpp_docs.md)

### `size`

```
        }
        peer_task_count_ -= peer_tasks.size();
        peer_tasks.clear();
```

[↑ Back to docs](peer_thrift_client_impl_cpp_docs.md)

### `size_t`

```
        peer_task->leader_term_ = response.leader_term;
        size_t node_count = response.other_nodes.size();
        peer_task->other_nodes_.reser...
```

[↑ Back to docs](peer_thrift_client_impl_cpp_docs.md)

### `sleep_for`

```
        }
        std::this_thread::sleep_for(std::chrono::milliseconds(retry_delay));
        this->Reconnect();
```

[↑ Back to docs](peer_thrift_client_impl_cpp_docs.md)

### `socket`

```

        socket_ = std::make_shared<apache::thrift::transport::TSocket>(ip_address_, port_);

```

[↑ Back to docs](peer_thrift_client_impl_cpp_docs.md)

### `socket_`

```

        socket_ = std::make_shared<apache::thrift::transport::TSocket>(ip_address_, port_);

```

[↑ Back to docs](peer_thrift_client_impl_cpp_docs.md)

### `software`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](peer_thrift_client_impl_cpp_docs.md)

### `specific`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](peer_thrift_client_impl_cpp_docs.md)

### `static_cast`

```

        auto *socket = static_cast<apache::thrift::transport::TSocket *>(socket_.get());
        if (i64 timeout = config_ptr->PeerConnectTimeout(); ...
```

[↑ Back to docs](peer_thrift_client_impl_cpp_docs.md)

### `status`

```
import :peer_server_thrift_types;
import :status;
import :infinity_exception;
```

[↑ Back to docs](peer_thrift_client_impl_cpp_docs.md)

### `std`

```

import std;
import third_party;
```

[↑ Back to docs](peer_thrift_client_impl_cpp_docs.md)

### `stopped`

```

    LOG_INFO(fmt::format("Peer client: {} is stopped.", from_node_name_));
    return Disconnect();
```

[↑ Back to docs](peer_thrift_client_impl_cpp_docs.md)

### `stopping`

```
Status PeerClient::UnInit(bool sync) {
    LOG_INFO(fmt::format("Peer client: {} is stopping.", from_node_name_));

```

[↑ Back to docs](peer_thrift_client_impl_cpp_docs.md)

### `switch`

```
        for (const auto &peer_task : peer_tasks) {
            switch (peer_task->Type()) {
                case PeerTaskType::kTerminate: {
```

[↑ Back to docs](peer_thrift_client_impl_cpp_docs.md)

### `sync`

```
/// TODO: comment
Status PeerClient::UnInit(bool sync) {
    LOG_INFO(fmt::format("Peer client: {} is stopping.", from_node_name_));
```

[↑ Back to docs](peer_thrift_client_impl_cpp_docs.md)

### `sync_log_task`

```
                    LOG_TRACE(peer_task->ToString());
                    SyncLogTask *sync_log_task = static_cast<SyncLogTask *>(peer_task.get());
  ...
```

[↑ Back to docs](peer_thrift_client_impl_cpp_docs.md)


## T

### `TApplicationException`

```
        }
    } catch (apache::thrift::TApplicationException &application_exception) {
        peer_task->error_message_ = fmt::format("Sync log to no...
```

[↑ Back to docs](peer_thrift_client_impl_cpp_docs.md)

### `TBinaryProtocol`

```
        transport_ = std::make_shared<apache::thrift::transport::TBufferedTransport>(socket_);
        protocol_ = std::make_shared<apache::thrift::pr...
```

[↑ Back to docs](peer_thrift_client_impl_cpp_docs.md)

### `TBufferedTransport`

```
        }
        transport_ = std::make_shared<apache::thrift::transport::TBufferedTransport>(socket_);
        protocol_ = std::make_shared<apache::...
```

[↑ Back to docs](peer_thrift_client_impl_cpp_docs.md)

### `TODO`

```

/// TODO: comment
Status PeerClient::UnInit(bool sync) {
```

[↑ Back to docs](peer_thrift_client_impl_cpp_docs.md)

### `TSocket`

```

        socket_ = std::make_shared<apache::thrift::transport::TSocket>(ip_address_, port_);

```

[↑ Back to docs](peer_thrift_client_impl_cpp_docs.md)

### `TTransportException`

```
    i64 retry_delay = config_ptr->PeerRetryDelay();
    std::optional<apache::thrift::transport::TTransportException> exception;
    for (i64 retry_co...
```

[↑ Back to docs](peer_thrift_client_impl_cpp_docs.md)

### `TTransportExceptionType`

```
        switch (thrift_exception.getType()) {
            case apache::thrift::transport::TTransportException::TTransportExceptionType::END_OF_FILE: {...
```

[↑ Back to docs](peer_thrift_client_impl_cpp_docs.md)

### `Terminate`

```
    if (processor_thread_.get() != nullptr) {
        std::shared_ptr<TerminatePeerTask> terminate_task = std::make_shared<TerminatePeerTask>(!sync);
...
```

[↑ Back to docs](peer_thrift_client_impl_cpp_docs.md)

### `TerminatePeerTask`

```
    if (processor_thread_.get() != nullptr) {
        std::shared_ptr<TerminatePeerTask> terminate_task = std::make_shared<TerminatePeerTask>(!sync);
...
```

[↑ Back to docs](peer_thrift_client_impl_cpp_docs.md)

### `ToLower`

```
    request.node_type = infinity_peer_server::NodeType::kInvalid;
    ToLower(change_role_task->role_name_);
    if (change_role_task->role_name_ == "...
```

[↑ Back to docs](peer_thrift_client_impl_cpp_docs.md)

### `ToString`

```
                case PeerTaskType::kRegister: {
                    LOG_TRACE(peer_task->ToString());
                    auto *register_peer_task = s...
```

[↑ Back to docs](peer_thrift_client_impl_cpp_docs.md)

### `Type`

```
void PeerClient::Send(std::shared_ptr<PeerTask> peer_task) {
    if (peer_task->Type() == PeerTaskType::kTerminate) {
        UnrecoverableError("Term...
```

[↑ Back to docs](peer_thrift_client_impl_cpp_docs.md)

### `task`

```
import :infinity_exception;
import :peer_task;
import :infinity_context;
```

[↑ Back to docs](peer_thrift_client_impl_cpp_docs.md)

### `terminate_task`

```
    if (processor_thread_.get() != nullptr) {
        std::shared_ptr<TerminatePeerTask> terminate_task = std::make_shared<TerminatePeerTask>(!sync);
...
```

[↑ Back to docs](peer_thrift_client_impl_cpp_docs.md)

### `the`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](peer_thrift_client_impl_cpp_docs.md)

### `third_party`

```
import std;
import third_party;

```

[↑ Back to docs](peer_thrift_client_impl_cpp_docs.md)

### `this`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](peer_thrift_client_impl_cpp_docs.md)

### `this_thread`

```
        }
        std::this_thread::sleep_for(std::chrono::milliseconds(retry_delay));
        this->Reconnect();
```

[↑ Back to docs](peer_thrift_client_impl_cpp_docs.md)

### `thread`

```
    if (status.ok()) {
        processor_thread_ = std::make_shared<std::thread>([this] { this->Process(); });
    }
```

[↑ Back to docs](peer_thrift_client_impl_cpp_docs.md)

### `thrift`

```

module infinity_core:peer_thrift_client.impl;

```

[↑ Back to docs](peer_thrift_client_impl_cpp_docs.md)

### `thrift_exception`

```
#endif
    } catch (apache::thrift::transport::TTransportException &thrift_exception) {
        server_connected_ = false;
```

[↑ Back to docs](peer_thrift_client_impl_cpp_docs.md)

### `throw`

```
        LOG_CRITICAL(fmt::format("Error in data transfer in peer: {} after retrying {} times.", from_node_name_, retry_num));
        throw exception....
```

[↑ Back to docs](peer_thrift_client_impl_cpp_docs.md)

### `timeout`

```
        auto *socket = static_cast<apache::thrift::transport::TSocket *>(socket_.get());
        if (i64 timeout = config_ptr->PeerConnectTimeout(); t...
```

[↑ Back to docs](peer_thrift_client_impl_cpp_docs.md)

### `times`

```
    if (exception.has_value()) {
        LOG_CRITICAL(fmt::format("Error in data transfer in peer: {} after retrying {} times.", from_node_name_, retr...
```

[↑ Back to docs](peer_thrift_client_impl_cpp_docs.md)

### `transfer`

```
        } catch (const apache::thrift::transport::TTransportException &e) {
            LOG_ERROR(fmt::format("Error in data transfer in peer: {}. Ret...
```

[↑ Back to docs](peer_thrift_client_impl_cpp_docs.md)

### `transport`

```

        socket_ = std::make_shared<apache::thrift::transport::TSocket>(ip_address_, port_);

```

[↑ Back to docs](peer_thrift_client_impl_cpp_docs.md)

### `transport_`

```
        }
        transport_ = std::make_shared<apache::thrift::transport::TBufferedTransport>(socket_);
        protocol_ = std::make_shared<apache::...
```

[↑ Back to docs](peer_thrift_client_impl_cpp_docs.md)

### `true`

```
PeerClient::~PeerClient() {
    UnInit(true);
    server_connected_ = false;
```

[↑ Back to docs](peer_thrift_client_impl_cpp_docs.md)

### `try`

```

    try {
        Config *config_ptr = InfinityContext::instance().config();
```

[↑ Back to docs](peer_thrift_client_impl_cpp_docs.md)

### `txn_timestamp`

```
    request.node_port = peer_task->node_port_;
    request.txn_timestamp = peer_task->txn_ts_;

```

[↑ Back to docs](peer_thrift_client_impl_cpp_docs.md)

### `txn_ts_`

```
    request.node_port = peer_task->node_port_;
    request.txn_timestamp = peer_task->txn_ts_;

```

[↑ Back to docs](peer_thrift_client_impl_cpp_docs.md)

### `type`

```
import :peer_thrift_client;
import :peer_server_thrift_types;
import :status;
```

[↑ Back to docs](peer_thrift_client_impl_cpp_docs.md)


## U

### `UnInit`

```
PeerClient::~PeerClient() {
    UnInit(true);
    server_connected_ = false;
```

[↑ Back to docs](peer_thrift_client_impl_cpp_docs.md)

### `Unless`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](peer_thrift_client_impl_cpp_docs.md)

### `UnrecoverableError`

```
    if (peer_task->Type() == PeerTaskType::kTerminate) {
        UnrecoverableError("Terminate the background processor");
    }
```

[↑ Back to docs](peer_thrift_client_impl_cpp_docs.md)

### `Unregister`

```
                }
                case PeerTaskType::kUnregister: {
                    LOG_TRACE(peer_task->ToString());
```

[↑ Back to docs](peer_thrift_client_impl_cpp_docs.md)

### `UnregisterPeerTask`

```
                    LOG_TRACE(peer_task->ToString());
                    auto *unregister_peer_task = static_cast<UnregisterPeerTask *>(peer_task.get...
```

[↑ Back to docs](peer_thrift_client_impl_cpp_docs.md)

### `UnregisterRequest`

```
void PeerClient::Unregister(UnregisterPeerTask *peer_task) {
    UnregisterRequest request;
    UnregisterResponse response;
```

[↑ Back to docs](peer_thrift_client_impl_cpp_docs.md)

### `UnregisterResponse`

```
    UnregisterRequest request;
    UnregisterResponse response;
    request.node_name = peer_task->node_name_;
```

[↑ Back to docs](peer_thrift_client_impl_cpp_docs.md)

### `UpdateNodeByLeader`

```
        LOG_ERROR(peer_task->error_message_);
        if (auto status = InfinityContext::instance().cluster_manager()->UpdateNodeByLeader(peer_task->n...
```

[↑ Back to docs](peer_thrift_client_impl_cpp_docs.md)

### `UpdateNodeOp`

```
        LOG_ERROR(peer_task->error_message_);
        if (auto status = InfinityContext::instance().cluster_manager()->UpdateNodeByLeader(peer_task->n...
```

[↑ Back to docs](peer_thrift_client_impl_cpp_docs.md)

### `under`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](peer_thrift_client_impl_cpp_docs.md)

### `unregister_peer_task`

```
                    LOG_TRACE(peer_task->ToString());
                    auto *unregister_peer_task = static_cast<UnregisterPeerTask *>(peer_task.get...
```

[↑ Back to docs](peer_thrift_client_impl_cpp_docs.md)

### `use`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](peer_thrift_client_impl_cpp_docs.md)

### `utility`

```
import :config;
import :utility;

```

[↑ Back to docs](peer_thrift_client_impl_cpp_docs.md)


## V

### `Version`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](peer_thrift_client_impl_cpp_docs.md)

### `value`

```
    }
    if (exception.has_value()) {
        LOG_CRITICAL(fmt::format("Error in data transfer in peer: {} after retrying {} times.", from_node_name_...
```

[↑ Back to docs](peer_thrift_client_impl_cpp_docs.md)

### `void`

```

void PeerClient::Send(std::shared_ptr<PeerTask> peer_task) {
    if (peer_task->Type() == PeerTaskType::kTerminate) {
```

[↑ Back to docs](peer_thrift_client_impl_cpp_docs.md)


## W

### `WARRANTIES`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](peer_thrift_client_impl_cpp_docs.md)

### `WITHOUT`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](peer_thrift_client_impl_cpp_docs.md)

### `Wait`

```
        peer_task_queue_.Enqueue(terminate_task);
        terminate_task->Wait();
        if (sync) {
```

[↑ Back to docs](peer_thrift_client_impl_cpp_docs.md)

### `what`

```
    } catch (const std::exception &e) {
        status = Status::CantConnectServer(ip_address_, port_, e.what());
    }
```

[↑ Back to docs](peer_thrift_client_impl_cpp_docs.md)

### `when`

```
            default: {
                UnrecoverableError("Heartbeat: error happens when data transfer to leader");
            }
```

[↑ Back to docs](peer_thrift_client_impl_cpp_docs.md)

### `while`

```
    bool running = true;
    while (running) {
        peer_task_queue_.DequeueBulk(peer_tasks);
```

[↑ Back to docs](peer_thrift_client_impl_cpp_docs.md)

### `with`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](peer_thrift_client_impl_cpp_docs.md)

### `writing`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](peer_thrift_client_impl_cpp_docs.md)

### `www`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](peer_thrift_client_impl_cpp_docs.md)


## Y

### `You`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](peer_thrift_client_impl_cpp_docs.md)

### `you`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](peer_thrift_client_impl_cpp_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
