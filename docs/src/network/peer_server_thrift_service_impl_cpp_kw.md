# Keywords Index: peer_server_thrift_service_impl.cpp

**Source:** `src/network/peer_server_thrift_service_impl.cpp`
**Total Keywords:** 193

---


## A

### `ANY`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](peer_server_thrift_service_impl_cpp_docs.md)

### `AddNodeInfo`

```
                                       std::chrono::duration_cast<std::chrono::seconds>(time_since_epoch).count());
        Status status = InfinityCo...
```

[↑ Back to docs](peer_server_thrift_service_impl_cpp_docs.md)

### `All`

```
// Copyright(C) 2024 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](peer_server_thrift_service_impl_cpp_docs.md)

### `Apache`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](peer_server_thrift_service_impl_cpp_docs.md)

### `ApplySyncedLogNolock`

```
    } else {
        status = InfinityContext::instance().cluster_manager()->ApplySyncedLogNolock(request.log_entries);
    }
```

[↑ Back to docs](peer_server_thrift_service_impl_cpp_docs.md)

### `Attempt`

```
        response.error_code = static_cast<i64>(ErrorCode::kInvalidNodeRole);
        response.error_msg = "Attempt to register with a non-leader node"...
```

[↑ Back to docs](peer_server_thrift_service_impl_cpp_docs.md)

### `admin_statement`

```

import admin_statement;

```

[↑ Back to docs](peer_server_thrift_service_impl_cpp_docs.md)

### `agreed`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](peer_server_thrift_service_impl_cpp_docs.md)

### `and`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](peer_server_thrift_service_impl_cpp_docs.md)

### `apache`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](peer_server_thrift_service_impl_cpp_docs.md)

### `applicable`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](peer_server_thrift_service_impl_cpp_docs.md)

### `auto`

```
        }
        auto now = std::chrono::system_clock::now();
        auto time_since_epoch = now.time_since_epoch();
```

[↑ Back to docs](peer_server_thrift_service_impl_cpp_docs.md)


## B

### `BASIS`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](peer_server_thrift_service_impl_cpp_docs.md)

### `break`

```
                register_node_role = NodeRole::kFollower;
                break;
            }
```

[↑ Back to docs](peer_server_thrift_service_impl_cpp_docs.md)


## C

### `CONDITIONS`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](peer_server_thrift_service_impl_cpp_docs.md)

### `ChangeRole`

```

void PeerServerThriftService::ChangeRole(infinity_peer_server::ChangeRoleResponse &response, const infinity_peer_server::ChangeRoleRequest &request) ...
```

[↑ Back to docs](peer_server_thrift_service_impl_cpp_docs.md)

### `ChangeRoleRequest`

```

void PeerServerThriftService::ChangeRole(infinity_peer_server::ChangeRoleResponse &response, const infinity_peer_server::ChangeRoleRequest &request) ...
```

[↑ Back to docs](peer_server_thrift_service_impl_cpp_docs.md)

### `ChangeRoleResponse`

```

void PeerServerThriftService::ChangeRole(infinity_peer_server::ChangeRoleResponse &response, const infinity_peer_server::ChangeRoleRequest &request) ...
```

[↑ Back to docs](peer_server_thrift_service_impl_cpp_docs.md)

### `ChangeServerRole`

```
        case infinity_peer_server::NodeType::kAdmin: {
            status = InfinityContext::instance().ChangeServerRole(NodeRole::kAdmin, true);
    ...
```

[↑ Back to docs](peer_server_thrift_service_impl_cpp_docs.md)

### `ContinueStartup`

```
    if (request.on_startup) {
        status = InfinityContext::instance().cluster_manager()->ContinueStartup(request.log_entries);
    } else {
```

[↑ Back to docs](peer_server_thrift_service_impl_cpp_docs.md)

### `Copyright`

```
// Copyright(C) 2024 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](peer_server_thrift_service_impl_cpp_docs.md)

### `case`

```
        switch (request.node_type) {
            case infinity_peer_server::NodeType::kFollower: {
                register_node_role = NodeRole::kFol...
```

[↑ Back to docs](peer_server_thrift_service_impl_cpp_docs.md)

### `change`

```
        default: {
            UnrecoverableError("Not support to change to other type of node");
        }
```

[↑ Back to docs](peer_server_thrift_service_impl_cpp_docs.md)

### `chrono`

```
        }
        auto now = std::chrono::system_clock::now();
        auto time_since_epoch = now.time_since_epoch();
```

[↑ Back to docs](peer_server_thrift_service_impl_cpp_docs.md)

### `cluster_manager`

```
import :infinity_exception;
import :cluster_manager;
import :node_info;
```

[↑ Back to docs](peer_server_thrift_service_impl_cpp_docs.md)

### `code`

```
            LOG_ERROR(fmt::format("Node: {} fail to register with leader, error: {}", request.node_name, status.message()));
            response.erro...
```

[↑ Back to docs](peer_server_thrift_service_impl_cpp_docs.md)

### `code_`

```
        if (!status.ok()) {
            response.error_code = static_cast<i64>(status.code_);
            response.error_msg = status.message();
```

[↑ Back to docs](peer_server_thrift_service_impl_cpp_docs.md)

### `compliance`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](peer_server_thrift_service_impl_cpp_docs.md)

### `const`

```

void PeerServerThriftService::Register(infinity_peer_server::RegisterResponse &response, const infinity_peer_server::RegisterRequest &request) {

```

[↑ Back to docs](peer_server_thrift_service_impl_cpp_docs.md)

### `copy`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](peer_server_thrift_service_impl_cpp_docs.md)

### `count`

```
                                       request.txn_timestamp,
                                       std::chrono::duration_cast<std::chrono::seconds>(...
```

[↑ Back to docs](peer_server_thrift_service_impl_cpp_docs.md)


## D

### `default`

```
            }
            default: {
                UnrecoverableError(fmt::format("Invalid node type: {}", infinity_peer_server::to_string(request.n...
```

[↑ Back to docs](peer_server_thrift_service_impl_cpp_docs.md)

### `distributed`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](peer_server_thrift_service_impl_cpp_docs.md)

### `duration_cast`

```
                                       request.txn_timestamp,
                                       std::chrono::duration_cast<std::chrono::seconds>(...
```

[↑ Back to docs](peer_server_thrift_service_impl_cpp_docs.md)


## E

### `ErrorCode`

```
    } else {
        response.error_code = static_cast<i64>(ErrorCode::kInvalidNodeRole);
        response.error_msg = "Attempt to register with a non...
```

[↑ Back to docs](peer_server_thrift_service_impl_cpp_docs.md)

### `either`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](peer_server_thrift_service_impl_cpp_docs.md)

### `else`

```
            response.heart_beat_interval = leader_node->heartbeat_interval();
        } else {
            LOG_ERROR(fmt::format("Node: {} fail to reg...
```

[↑ Back to docs](peer_server_thrift_service_impl_cpp_docs.md)

### `error`

```
        } else {
            LOG_ERROR(fmt::format("Node: {} fail to register with leader, error: {}", request.node_name, status.message()));
        ...
```

[↑ Back to docs](peer_server_thrift_service_impl_cpp_docs.md)

### `error_code`

```
            LOG_ERROR(fmt::format("Node: {} fail to register with leader, error: {}", request.node_name, status.message()));
            response.erro...
```

[↑ Back to docs](peer_server_thrift_service_impl_cpp_docs.md)

### `error_msg`

```
            response.error_code = static_cast<i64>(status.code());
            response.error_msg = status.message();
        }
```

[↑ Back to docs](peer_server_thrift_service_impl_cpp_docs.md)

### `except`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](peer_server_thrift_service_impl_cpp_docs.md)

### `express`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](peer_server_thrift_service_impl_cpp_docs.md)


## F

### `FlushLogByReplication`

```

    InfinityContext::instance().storage()->wal_manager()->FlushLogByReplication(request.log_entries, request.on_startup);

```

[↑ Back to docs](peer_server_thrift_service_impl_cpp_docs.md)

### `fail`

```
        } else {
            LOG_ERROR(fmt::format("Node: {} fail to register with leader, error: {}", request.node_name, status.message()));
        ...
```

[↑ Back to docs](peer_server_thrift_service_impl_cpp_docs.md)

### `file`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](peer_server_thrift_service_impl_cpp_docs.md)

### `fmt`

```
            default: {
                UnrecoverableError(fmt::format("Invalid node type: {}", infinity_peer_server::to_string(request.node_type)));
 ...
```

[↑ Back to docs](peer_server_thrift_service_impl_cpp_docs.md)

### `for`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](peer_server_thrift_service_impl_cpp_docs.md)

### `format`

```
            default: {
                UnrecoverableError(fmt::format("Invalid node type: {}", infinity_peer_server::to_string(request.node_type)));
 ...
```

[↑ Back to docs](peer_server_thrift_service_impl_cpp_docs.md)

### `from`

```
        }
        LOG_INFO(fmt::format("Node: {} unregistered from leader.", request.node_name));
    } else {
```

[↑ Back to docs](peer_server_thrift_service_impl_cpp_docs.md)


## G

### `Get`

```

    LOG_TRACE("Get Register request");
    // This must be a leader node.
```

[↑ Back to docs](peer_server_thrift_service_impl_cpp_docs.md)

### `GetServerRole`

```
    // This must be a leader node.
    NodeRole this_server_role = InfinityContext::instance().GetServerRole();
    if (this_server_role == NodeRole::...
```

[↑ Back to docs](peer_server_thrift_service_impl_cpp_docs.md)

### `governing`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](peer_server_thrift_service_impl_cpp_docs.md)


## H

### `HeartBeat`

```

void PeerServerThriftService::HeartBeat(infinity_peer_server::HeartBeatResponse &response, const infinity_peer_server::HeartBeatRequest &request) {
 ...
```

[↑ Back to docs](peer_server_thrift_service_impl_cpp_docs.md)

### `HeartBeatRequest`

```

void PeerServerThriftService::HeartBeat(infinity_peer_server::HeartBeatResponse &response, const infinity_peer_server::HeartBeatRequest &request) {
 ...
```

[↑ Back to docs](peer_server_thrift_service_impl_cpp_docs.md)

### `HeartBeatResponse`

```

void PeerServerThriftService::HeartBeat(infinity_peer_server::HeartBeatResponse &response, const infinity_peer_server::HeartBeatRequest &request) {
 ...
```

[↑ Back to docs](peer_server_thrift_service_impl_cpp_docs.md)

### `heart_beat_interval`

```
            response.leader_term = leader_node->leader_term();
            response.heart_beat_interval = leader_node->heartbeat_interval();
        }...
```

[↑ Back to docs](peer_server_thrift_service_impl_cpp_docs.md)

### `heartbeat`

```
            response.leader_term = leader_node->leader_term();
            response.heart_beat_interval = leader_node->heartbeat_interval();
        }...
```

[↑ Back to docs](peer_server_thrift_service_impl_cpp_docs.md)

### `heartbeat_interval`

```
            response.leader_term = leader_node->leader_term();
            response.heart_beat_interval = leader_node->heartbeat_interval();
        }...
```

[↑ Back to docs](peer_server_thrift_service_impl_cpp_docs.md)

### `https`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](peer_server_thrift_service_impl_cpp_docs.md)


## I

### `Inc`

```
// Copyright(C) 2024 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](peer_server_thrift_service_impl_cpp_docs.md)

### `InfiniFlow`

```
// Copyright(C) 2024 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](peer_server_thrift_service_impl_cpp_docs.md)

### `InfinityContext`

```
    // This must be a leader node.
    NodeRole this_server_role = InfinityContext::instance().GetServerRole();
    if (this_server_role == NodeRole::...
```

[↑ Back to docs](peer_server_thrift_service_impl_cpp_docs.md)

### `Invalid`

```
            default: {
                UnrecoverableError(fmt::format("Invalid node type: {}", infinity_peer_server::to_string(request.node_type)));
 ...
```

[↑ Back to docs](peer_server_thrift_service_impl_cpp_docs.md)

### `i64`

```
            LOG_ERROR(fmt::format("Node: {} fail to register with leader, error: {}", request.node_name, status.message()));
            response.erro...
```

[↑ Back to docs](peer_server_thrift_service_impl_cpp_docs.md)

### `impl`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](peer_server_thrift_service_impl_cpp_docs.md)

### `implied`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](peer_server_thrift_service_impl_cpp_docs.md)

### `import`

```

import :peer_server_thrift_service;
import :logger;
```

[↑ Back to docs](peer_server_thrift_service_impl_cpp_docs.md)

### `infinity`

```

module infinity_core:peer_server_thrift_service.impl;

```

[↑ Back to docs](peer_server_thrift_service_impl_cpp_docs.md)

### `infinity_context`

```
import :peer_server_thrift_types;
import :infinity_context;
import :peer_task;
```

[↑ Back to docs](peer_server_thrift_service_impl_cpp_docs.md)

### `infinity_core`

```

module infinity_core:peer_server_thrift_service.impl;

```

[↑ Back to docs](peer_server_thrift_service_impl_cpp_docs.md)

### `infinity_exception`

```
import :status;
import :infinity_exception;
import :cluster_manager;
```

[↑ Back to docs](peer_server_thrift_service_impl_cpp_docs.md)

### `infinity_peer_server`

```

void PeerServerThriftService::Register(infinity_peer_server::RegisterResponse &response, const infinity_peer_server::RegisterRequest &request) {

```

[↑ Back to docs](peer_server_thrift_service_impl_cpp_docs.md)

### `instance`

```
    // This must be a leader node.
    NodeRole this_server_role = InfinityContext::instance().GetServerRole();
    if (this_server_role == NodeRole::...
```

[↑ Back to docs](peer_server_thrift_service_impl_cpp_docs.md)


## K

### `KIND`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](peer_server_thrift_service_impl_cpp_docs.md)


## L

### `LICENSE`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](peer_server_thrift_service_impl_cpp_docs.md)

### `LOG_DEBUG`

```
void PeerServerThriftService::HeartBeat(infinity_peer_server::HeartBeatResponse &response, const infinity_peer_server::HeartBeatRequest &request) {
  ...
```

[↑ Back to docs](peer_server_thrift_service_impl_cpp_docs.md)

### `LOG_ERROR`

```
        } else {
            LOG_ERROR(fmt::format("Node: {} fail to register with leader, error: {}", request.node_name, status.message()));
        ...
```

[↑ Back to docs](peer_server_thrift_service_impl_cpp_docs.md)

### `LOG_INFO`

```
        if (status.ok()) {
            LOG_INFO(fmt::format("Node: {} registered as {}.", request.node_name, infinity_peer_server::to_string(request.n...
```

[↑ Back to docs](peer_server_thrift_service_impl_cpp_docs.md)

### `LOG_TRACE`

```

    LOG_TRACE("Get Register request");
    // This must be a leader node.
```

[↑ Back to docs](peer_server_thrift_service_impl_cpp_docs.md)

### `License`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](peer_server_thrift_service_impl_cpp_docs.md)

### `Licensed`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](peer_server_thrift_service_impl_cpp_docs.md)

### `language`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](peer_server_thrift_service_impl_cpp_docs.md)

### `law`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](peer_server_thrift_service_impl_cpp_docs.md)

### `leader`

```
    LOG_TRACE("Get Register request");
    // This must be a leader node.
    NodeRole this_server_role = InfinityContext::instance().GetServerRole();
```

[↑ Back to docs](peer_server_thrift_service_impl_cpp_docs.md)

### `leader_name`

```
            std::shared_ptr<NodeInfo> leader_node = InfinityContext::instance().cluster_manager()->ThisNode();
            response.leader_name = lead...
```

[↑ Back to docs](peer_server_thrift_service_impl_cpp_docs.md)

### `leader_node`

```
            LOG_INFO(fmt::format("Node: {} registered as {}.", request.node_name, infinity_peer_server::to_string(request.node_type)));
            st...
```

[↑ Back to docs](peer_server_thrift_service_impl_cpp_docs.md)

### `leader_term`

```
            response.leader_name = leader_node->node_name();
            response.leader_term = leader_node->leader_term();
            response.heart...
```

[↑ Back to docs](peer_server_thrift_service_impl_cpp_docs.md)

### `licenses`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](peer_server_thrift_service_impl_cpp_docs.md)

### `limitations`

```
// See the License for the specific language governing permissions and
// limitations under the License.

```

[↑ Back to docs](peer_server_thrift_service_impl_cpp_docs.md)

### `log`

```
import :peer_server_thrift_service;
import :logger;
import :peer_server_thrift_types;
```

[↑ Back to docs](peer_server_thrift_service_impl_cpp_docs.md)

### `log_entries`

```
    LOG_INFO("Get SyncLog request");
    if (request.log_entries.size() == 0) {
        UnrecoverableError("No log is synced from leader node");
```

[↑ Back to docs](peer_server_thrift_service_impl_cpp_docs.md)

### `logger`

```
import :peer_server_thrift_service;
import :logger;
import :peer_server_thrift_types;
```

[↑ Back to docs](peer_server_thrift_service_impl_cpp_docs.md)


## M

### `make_shared`

```
        std::shared_ptr<NodeInfo> register_node_info =
            std::make_shared<NodeInfo>(register_node_role,
                                    ...
```

[↑ Back to docs](peer_server_thrift_service_impl_cpp_docs.md)

### `may`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](peer_server_thrift_service_impl_cpp_docs.md)

### `message`

```
        } else {
            LOG_ERROR(fmt::format("Node: {} fail to register with leader, error: {}", request.node_name, status.message()));
        ...
```

[↑ Back to docs](peer_server_thrift_service_impl_cpp_docs.md)

### `module`

```

module infinity_core:peer_server_thrift_service.impl;

```

[↑ Back to docs](peer_server_thrift_service_impl_cpp_docs.md)

### `must`

```
    LOG_TRACE("Get Register request");
    // This must be a leader node.
    NodeRole this_server_role = InfinityContext::instance().GetServerRole();
```

[↑ Back to docs](peer_server_thrift_service_impl_cpp_docs.md)


## N

### `NewLeader`

```

void PeerServerThriftService::NewLeader(infinity_peer_server::NewLeaderResponse &response, const infinity_peer_server::NewLeaderRequest &request) {
 ...
```

[↑ Back to docs](peer_server_thrift_service_impl_cpp_docs.md)

### `NewLeaderRequest`

```

void PeerServerThriftService::NewLeader(infinity_peer_server::NewLeaderResponse &response, const infinity_peer_server::NewLeaderRequest &request) {
 ...
```

[↑ Back to docs](peer_server_thrift_service_impl_cpp_docs.md)

### `NewLeaderResponse`

```

void PeerServerThriftService::NewLeader(infinity_peer_server::NewLeaderResponse &response, const infinity_peer_server::NewLeaderRequest &request) {
 ...
```

[↑ Back to docs](peer_server_thrift_service_impl_cpp_docs.md)

### `Node`

```
    // This must be a leader node.
    NodeRole this_server_role = InfinityContext::instance().GetServerRole();
    if (this_server_role == NodeRole::...
```

[↑ Back to docs](peer_server_thrift_service_impl_cpp_docs.md)

### `NodeInfo`

```

        std::shared_ptr<NodeInfo> register_node_info =
            std::make_shared<NodeInfo>(register_node_role,
```

[↑ Back to docs](peer_server_thrift_service_impl_cpp_docs.md)

### `NodeRole`

```
    // This must be a leader node.
    NodeRole this_server_role = InfinityContext::instance().GetServerRole();
    if (this_server_role == NodeRole::...
```

[↑ Back to docs](peer_server_thrift_service_impl_cpp_docs.md)

### `NodeStatus`

```
            std::make_shared<NodeInfo>(register_node_role,
                                       NodeStatus::kAlive,
                                ...
```

[↑ Back to docs](peer_server_thrift_service_impl_cpp_docs.md)

### `NodeType`

```
        switch (request.node_type) {
            case infinity_peer_server::NodeType::kFollower: {
                register_node_role = NodeRole::kFol...
```

[↑ Back to docs](peer_server_thrift_service_impl_cpp_docs.md)

### `Not`

```
        default: {
            UnrecoverableError("Not support to change to other type of node");
        }
```

[↑ Back to docs](peer_server_thrift_service_impl_cpp_docs.md)

### `namespace`

```

namespace infinity {

```

[↑ Back to docs](peer_server_thrift_service_impl_cpp_docs.md)

### `node`

```
import :cluster_manager;
import :node_info;

```

[↑ Back to docs](peer_server_thrift_service_impl_cpp_docs.md)

### `node_info`

```
import :cluster_manager;
import :node_info;

```

[↑ Back to docs](peer_server_thrift_service_impl_cpp_docs.md)

### `node_ip`

```
                                       request.node_name,
                                       request.node_ip,
                                    ...
```

[↑ Back to docs](peer_server_thrift_service_impl_cpp_docs.md)

### `node_name`

```
                                       NodeStatus::kAlive,
                                       request.node_name,
                                 ...
```

[↑ Back to docs](peer_server_thrift_service_impl_cpp_docs.md)

### `node_port`

```
                                       request.node_ip,
                                       request.node_port,
                                    ...
```

[↑ Back to docs](peer_server_thrift_service_impl_cpp_docs.md)

### `node_type`

```
        NodeRole register_node_role = NodeRole::kUnInitialized;
        switch (request.node_type) {
            case infinity_peer_server::NodeType::...
```

[↑ Back to docs](peer_server_thrift_service_impl_cpp_docs.md)

### `non`

```
        response.error_code = static_cast<i64>(ErrorCode::kInvalidNodeRole);
        response.error_msg = "Attempt to register with a non-leader node"...
```

[↑ Back to docs](peer_server_thrift_service_impl_cpp_docs.md)

### `non_leader_node_role`

```
    if (this_server_role == NodeRole::kLeader) {
        NodeRole non_leader_node_role = NodeRole::kUnInitialized;
        switch (request.node_type) ...
```

[↑ Back to docs](peer_server_thrift_service_impl_cpp_docs.md)

### `not`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](peer_server_thrift_service_impl_cpp_docs.md)

### `now`

```
        }
        auto now = std::chrono::system_clock::now();
        auto time_since_epoch = now.time_since_epoch();
```

[↑ Back to docs](peer_server_thrift_service_impl_cpp_docs.md)


## O

### `obtain`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](peer_server_thrift_service_impl_cpp_docs.md)

### `on_startup`

```

    InfinityContext::instance().storage()->wal_manager()->FlushLogByReplication(request.log_entries, request.on_startup);

```

[↑ Back to docs](peer_server_thrift_service_impl_cpp_docs.md)

### `org`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](peer_server_thrift_service_impl_cpp_docs.md)

### `other`

```
        Status status = InfinityContext::instance().cluster_manager()->UpdateNodeInfoByHeartBeat(register_node_info,
                                 ...
```

[↑ Back to docs](peer_server_thrift_service_impl_cpp_docs.md)

### `other_nodes`

```
        Status status = InfinityContext::instance().cluster_manager()->UpdateNodeInfoByHeartBeat(register_node_info,
                                 ...
```

[↑ Back to docs](peer_server_thrift_service_impl_cpp_docs.md)


## P

### `PeerServerThriftService`

```

void PeerServerThriftService::Register(infinity_peer_server::RegisterResponse &response, const infinity_peer_server::RegisterRequest &request) {

```

[↑ Back to docs](peer_server_thrift_service_impl_cpp_docs.md)

### `peer_server_thrift_service`

```

module infinity_core:peer_server_thrift_service.impl;

```

[↑ Back to docs](peer_server_thrift_service_impl_cpp_docs.md)

### `peer_server_thrift_types`

```
import :logger;
import :peer_server_thrift_types;
import :infinity_context;
```

[↑ Back to docs](peer_server_thrift_service_impl_cpp_docs.md)

### `peer_task`

```
import :infinity_context;
import :peer_task;
import :status;
```

[↑ Back to docs](peer_server_thrift_service_impl_cpp_docs.md)

### `permissions`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](peer_server_thrift_service_impl_cpp_docs.md)


## R

### `Register`

```

void PeerServerThriftService::Register(infinity_peer_server::RegisterResponse &response, const infinity_peer_server::RegisterRequest &request) {

```

[↑ Back to docs](peer_server_thrift_service_impl_cpp_docs.md)

### `RegisterRequest`

```

void PeerServerThriftService::Register(infinity_peer_server::RegisterResponse &response, const infinity_peer_server::RegisterRequest &request) {

```

[↑ Back to docs](peer_server_thrift_service_impl_cpp_docs.md)

### `RegisterResponse`

```

void PeerServerThriftService::Register(infinity_peer_server::RegisterResponse &response, const infinity_peer_server::RegisterRequest &request) {

```

[↑ Back to docs](peer_server_thrift_service_impl_cpp_docs.md)

### `register`

```
    if (this_server_role == NodeRole::kLeader) {
        NodeRole register_node_role = NodeRole::kUnInitialized;
        switch (request.node_type) {
```

[↑ Back to docs](peer_server_thrift_service_impl_cpp_docs.md)

### `register_node_info`

```

        std::shared_ptr<NodeInfo> register_node_info =
            std::make_shared<NodeInfo>(register_node_role,
```

[↑ Back to docs](peer_server_thrift_service_impl_cpp_docs.md)

### `register_node_role`

```
    if (this_server_role == NodeRole::kLeader) {
        NodeRole register_node_role = NodeRole::kUnInitialized;
        switch (request.node_type) {
```

[↑ Back to docs](peer_server_thrift_service_impl_cpp_docs.md)

### `registered`

```
        if (status.ok()) {
            LOG_INFO(fmt::format("Node: {} registered as {}.", request.node_name, infinity_peer_server::to_string(request.n...
```

[↑ Back to docs](peer_server_thrift_service_impl_cpp_docs.md)

### `request`

```

void PeerServerThriftService::Register(infinity_peer_server::RegisterResponse &response, const infinity_peer_server::RegisterRequest &request) {

```

[↑ Back to docs](peer_server_thrift_service_impl_cpp_docs.md)

### `required`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](peer_server_thrift_service_impl_cpp_docs.md)

### `reserved`

```
// Copyright(C) 2024 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](peer_server_thrift_service_impl_cpp_docs.md)

### `response`

```

void PeerServerThriftService::Register(infinity_peer_server::RegisterResponse &response, const infinity_peer_server::RegisterRequest &request) {

```

[↑ Back to docs](peer_server_thrift_service_impl_cpp_docs.md)

### `return`

```

    return;
}
```

[↑ Back to docs](peer_server_thrift_service_impl_cpp_docs.md)

### `rights`

```
// Copyright(C) 2024 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](peer_server_thrift_service_impl_cpp_docs.md)


## S

### `See`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](peer_server_thrift_service_impl_cpp_docs.md)

### `Status`

```
            std::make_shared<NodeInfo>(register_node_role,
                                       NodeStatus::kAlive,
                                ...
```

[↑ Back to docs](peer_server_thrift_service_impl_cpp_docs.md)

### `SyncLog`

```

void PeerServerThriftService::SyncLog(infinity_peer_server::SyncLogResponse &response, const infinity_peer_server::SyncLogRequest &request) {
    LOG...
```

[↑ Back to docs](peer_server_thrift_service_impl_cpp_docs.md)

### `SyncLogRequest`

```

void PeerServerThriftService::SyncLog(infinity_peer_server::SyncLogResponse &response, const infinity_peer_server::SyncLogRequest &request) {
    LOG...
```

[↑ Back to docs](peer_server_thrift_service_impl_cpp_docs.md)

### `SyncLogResponse`

```

void PeerServerThriftService::SyncLog(infinity_peer_server::SyncLogResponse &response, const infinity_peer_server::SyncLogRequest &request) {
    LOG...
```

[↑ Back to docs](peer_server_thrift_service_impl_cpp_docs.md)

### `seconds`

```
                                       request.txn_timestamp,
                                       std::chrono::duration_cast<std::chrono::seconds>(...
```

[↑ Back to docs](peer_server_thrift_service_impl_cpp_docs.md)

### `sender_status`

```
                                                                                                 response.leader_term,
                               ...
```

[↑ Back to docs](peer_server_thrift_service_impl_cpp_docs.md)

### `shared_ptr`

```

        std::shared_ptr<NodeInfo> register_node_info =
            std::make_shared<NodeInfo>(register_node_role,
```

[↑ Back to docs](peer_server_thrift_service_impl_cpp_docs.md)

### `size`

```
    LOG_INFO("Get SyncLog request");
    if (request.log_entries.size() == 0) {
        UnrecoverableError("No log is synced from leader node");
```

[↑ Back to docs](peer_server_thrift_service_impl_cpp_docs.md)

### `software`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](peer_server_thrift_service_impl_cpp_docs.md)

### `specific`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](peer_server_thrift_service_impl_cpp_docs.md)

### `static_cast`

```
            LOG_ERROR(fmt::format("Node: {} fail to register with leader, error: {}", request.node_name, status.message()));
            response.erro...
```

[↑ Back to docs](peer_server_thrift_service_impl_cpp_docs.md)

### `status`

```
import :peer_task;
import :status;
import :infinity_exception;
```

[↑ Back to docs](peer_server_thrift_service_impl_cpp_docs.md)

### `std`

```
        }
        auto now = std::chrono::system_clock::now();
        auto time_since_epoch = now.time_since_epoch();
```

[↑ Back to docs](peer_server_thrift_service_impl_cpp_docs.md)

### `storage`

```

    InfinityContext::instance().storage()->wal_manager()->FlushLogByReplication(request.log_entries, request.on_startup);

```

[↑ Back to docs](peer_server_thrift_service_impl_cpp_docs.md)

### `support`

```
        default: {
            UnrecoverableError("Not support to change to other type of node");
        }
```

[↑ Back to docs](peer_server_thrift_service_impl_cpp_docs.md)

### `switch`

```
        NodeRole register_node_role = NodeRole::kUnInitialized;
        switch (request.node_type) {
            case infinity_peer_server::NodeType::...
```

[↑ Back to docs](peer_server_thrift_service_impl_cpp_docs.md)

### `synced`

```
    if (request.log_entries.size() == 0) {
        UnrecoverableError("No log is synced from leader node");
    }
```

[↑ Back to docs](peer_server_thrift_service_impl_cpp_docs.md)

### `system_clock`

```
        }
        auto now = std::chrono::system_clock::now();
        auto time_since_epoch = now.time_since_epoch();
```

[↑ Back to docs](peer_server_thrift_service_impl_cpp_docs.md)


## T

### `This`

```
    LOG_TRACE("Get Register request");
    // This must be a leader node.
    NodeRole this_server_role = InfinityContext::instance().GetServerRole();
```

[↑ Back to docs](peer_server_thrift_service_impl_cpp_docs.md)

### `ThisNode`

```
            LOG_INFO(fmt::format("Node: {} registered as {}.", request.node_name, infinity_peer_server::to_string(request.node_type)));
            st...
```

[↑ Back to docs](peer_server_thrift_service_impl_cpp_docs.md)

### `ToString`

```
        response.sender_status = infinity_peer_server::NodeStatus::type::kRemoved;
        response.error_msg = fmt::format("Attempt to heartbeat from...
```

[↑ Back to docs](peer_server_thrift_service_impl_cpp_docs.md)

### `the`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](peer_server_thrift_service_impl_cpp_docs.md)

### `third_party`

```

import third_party;

```

[↑ Back to docs](peer_server_thrift_service_impl_cpp_docs.md)

### `this`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](peer_server_thrift_service_impl_cpp_docs.md)

### `this_server_role`

```
    // This must be a leader node.
    NodeRole this_server_role = InfinityContext::instance().GetServerRole();
    if (this_server_role == NodeRole::...
```

[↑ Back to docs](peer_server_thrift_service_impl_cpp_docs.md)

### `time_since_epoch`

```
        auto now = std::chrono::system_clock::now();
        auto time_since_epoch = now.time_since_epoch();

```

[↑ Back to docs](peer_server_thrift_service_impl_cpp_docs.md)

### `to_string`

```
            default: {
                UnrecoverableError(fmt::format("Invalid node type: {}", infinity_peer_server::to_string(request.node_type)));
 ...
```

[↑ Back to docs](peer_server_thrift_service_impl_cpp_docs.md)

### `true`

```
        case infinity_peer_server::NodeType::kAdmin: {
            status = InfinityContext::instance().ChangeServerRole(NodeRole::kAdmin, true);
    ...
```

[↑ Back to docs](peer_server_thrift_service_impl_cpp_docs.md)

### `txn_timestamp`

```
                                       request.node_port,
                                       request.txn_timestamp,
                              ...
```

[↑ Back to docs](peer_server_thrift_service_impl_cpp_docs.md)

### `type`

```
import :logger;
import :peer_server_thrift_types;
import :infinity_context;
```

[↑ Back to docs](peer_server_thrift_service_impl_cpp_docs.md)


## U

### `Unless`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](peer_server_thrift_service_impl_cpp_docs.md)

### `UnrecoverableError`

```
            default: {
                UnrecoverableError(fmt::format("Invalid node type: {}", infinity_peer_server::to_string(request.node_type)));
 ...
```

[↑ Back to docs](peer_server_thrift_service_impl_cpp_docs.md)

### `Unregister`

```

void PeerServerThriftService::Unregister(infinity_peer_server::UnregisterResponse &response, const infinity_peer_server::UnregisterRequest &request) ...
```

[↑ Back to docs](peer_server_thrift_service_impl_cpp_docs.md)

### `UnregisterRequest`

```

void PeerServerThriftService::Unregister(infinity_peer_server::UnregisterResponse &response, const infinity_peer_server::UnregisterRequest &request) ...
```

[↑ Back to docs](peer_server_thrift_service_impl_cpp_docs.md)

### `UnregisterResponse`

```

void PeerServerThriftService::Unregister(infinity_peer_server::UnregisterResponse &response, const infinity_peer_server::UnregisterRequest &request) ...
```

[↑ Back to docs](peer_server_thrift_service_impl_cpp_docs.md)

### `UpdateNodeByLeader`

```
    if (this_server_role == NodeRole::kLeader) {
        Status status = InfinityContext::instance().cluster_manager()->UpdateNodeByLeader(request.nod...
```

[↑ Back to docs](peer_server_thrift_service_impl_cpp_docs.md)

### `UpdateNodeInfoByHeartBeat`

```

        Status status = InfinityContext::instance().cluster_manager()->UpdateNodeInfoByHeartBeat(register_node_info,
                                ...
```

[↑ Back to docs](peer_server_thrift_service_impl_cpp_docs.md)

### `UpdateNodeOp`

```
    if (this_server_role == NodeRole::kLeader) {
        Status status = InfinityContext::instance().cluster_manager()->UpdateNodeByLeader(request.nod...
```

[↑ Back to docs](peer_server_thrift_service_impl_cpp_docs.md)

### `under`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](peer_server_thrift_service_impl_cpp_docs.md)

### `unregister`

```
        }
        LOG_INFO(fmt::format("Node: {} unregistered from leader.", request.node_name));
    } else {
```

[↑ Back to docs](peer_server_thrift_service_impl_cpp_docs.md)

### `unregistered`

```
        }
        LOG_INFO(fmt::format("Node: {} unregistered from leader.", request.node_name));
    } else {
```

[↑ Back to docs](peer_server_thrift_service_impl_cpp_docs.md)

### `use`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](peer_server_thrift_service_impl_cpp_docs.md)


## V

### `Version`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](peer_server_thrift_service_impl_cpp_docs.md)

### `void`

```

void PeerServerThriftService::Register(infinity_peer_server::RegisterResponse &response, const infinity_peer_server::RegisterRequest &request) {

```

[↑ Back to docs](peer_server_thrift_service_impl_cpp_docs.md)


## W

### `WARRANTIES`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](peer_server_thrift_service_impl_cpp_docs.md)

### `WITHOUT`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](peer_server_thrift_service_impl_cpp_docs.md)

### `wal_manager`

```

    InfinityContext::instance().storage()->wal_manager()->FlushLogByReplication(request.log_entries, request.on_startup);

```

[↑ Back to docs](peer_server_thrift_service_impl_cpp_docs.md)

### `with`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](peer_server_thrift_service_impl_cpp_docs.md)

### `writing`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](peer_server_thrift_service_impl_cpp_docs.md)

### `www`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](peer_server_thrift_service_impl_cpp_docs.md)


## Y

### `You`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](peer_server_thrift_service_impl_cpp_docs.md)

### `you`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](peer_server_thrift_service_impl_cpp_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
