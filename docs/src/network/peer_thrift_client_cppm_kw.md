# Keywords Index: peer_thrift_client.cppm

**Source:** `src/network/peer_thrift_client.cppm`
**Total Keywords:** 151

---


## A

### `ANY`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](peer_thrift_client_cppm_docs.md)

### `All`

```
// Copyright(C) 2024 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](peer_thrift_client_cppm_docs.md)

### `Apache`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](peer_thrift_client_cppm_docs.md)

### `agreed`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](peer_thrift_client_cppm_docs.md)

### `and`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](peer_thrift_client_cppm_docs.md)

### `apache`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](peer_thrift_client_cppm_docs.md)

### `applicable`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](peer_thrift_client_cppm_docs.md)

### `atomic`

```
    std::unique_ptr<PeerServiceClient> client_{};
    std::atomic<bool> server_connected_{false};

```

[↑ Back to docs](peer_thrift_client_cppm_docs.md)


## B

### `BASIS`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](peer_thrift_client_cppm_docs.md)

### `BlockingQueue`

```

    BlockingQueue<std::shared_ptr<PeerTask>> peer_task_queue_{"PeerClient"};
    std::shared_ptr<std::thread> processor_thread_{};
```

[↑ Back to docs](peer_thrift_client_cppm_docs.md)

### `blocking_queue`

```
import :status;
import :blocking_queue;
import :peer_task;
```

[↑ Back to docs](peer_thrift_client_cppm_docs.md)

### `bool`

```
    Status Init();
    Status UnInit(bool sync);

```

[↑ Back to docs](peer_thrift_client_cppm_docs.md)


## C

### `CONDITIONS`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](peer_thrift_client_cppm_docs.md)

### `Call`

```
    void Process();
    void Call(std::function<void()> call_func);

```

[↑ Back to docs](peer_thrift_client_cppm_docs.md)

### `ChangeRole`

```
    void SyncLogs(SyncLogTask *peer_task);
    void ChangeRole(ChangeRoleTask *change_role_task);

```

[↑ Back to docs](peer_thrift_client_cppm_docs.md)

### `ChangeRoleTask`

```
    void SyncLogs(SyncLogTask *peer_task);
    void ChangeRole(ChangeRoleTask *change_role_task);

```

[↑ Back to docs](peer_thrift_client_cppm_docs.md)

### `Copyright`

```
// Copyright(C) 2024 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](peer_thrift_client_cppm_docs.md)

### `call_func`

```
    void Process();
    void Call(std::function<void()> call_func);

```

[↑ Back to docs](peer_thrift_client_cppm_docs.md)

### `change_role_task`

```
    void SyncLogs(SyncLogTask *peer_task);
    void ChangeRole(ChangeRoleTask *change_role_task);

```

[↑ Back to docs](peer_thrift_client_cppm_docs.md)

### `class`

```

export class PeerClient {
public:
```

[↑ Back to docs](peer_thrift_client_cppm_docs.md)

### `client_`

```
    std::shared_ptr<apache::thrift::protocol::TProtocol> protocol_{};
    std::unique_ptr<PeerServiceClient> client_{};
    std::atomic<bool> server_c...
```

[↑ Back to docs](peer_thrift_client_cppm_docs.md)

### `compliance`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](peer_thrift_client_cppm_docs.md)

### `const`

```
public:
    PeerClient(const std::string &from_node_name, const std::string &ip_addr, i64 port)
        : from_node_name_(from_node_name), ip_address_...
```

[↑ Back to docs](peer_thrift_client_cppm_docs.md)

### `copy`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](peer_thrift_client_cppm_docs.md)


## D

### `Disconnect`

```
    Status Reconnect();
    Status Disconnect();
    void Send(std::shared_ptr<PeerTask> task);
```

[↑ Back to docs](peer_thrift_client_cppm_docs.md)

### `distributed`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](peer_thrift_client_cppm_docs.md)


## E

### `either`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](peer_thrift_client_cppm_docs.md)

### `endif`

```
        GlobalResourceUsage::IncrObjectCount("PeerClient");
#endif
    }
```

[↑ Back to docs](peer_thrift_client_cppm_docs.md)

### `except`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](peer_thrift_client_cppm_docs.md)

### `export`

```

export module infinity_core:peer_thrift_client;

```

[↑ Back to docs](peer_thrift_client_cppm_docs.md)

### `express`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](peer_thrift_client_cppm_docs.md)


## F

### `For`

```

    // For message transportation
    std::shared_ptr<apache::thrift::protocol::TTransport> socket_{};
```

[↑ Back to docs](peer_thrift_client_cppm_docs.md)

### `false`

```
    std::unique_ptr<PeerServiceClient> client_{};
    std::atomic<bool> server_connected_{false};

```

[↑ Back to docs](peer_thrift_client_cppm_docs.md)

### `file`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](peer_thrift_client_cppm_docs.md)

### `for`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](peer_thrift_client_cppm_docs.md)

### `from_node_name`

```
public:
    PeerClient(const std::string &from_node_name, const std::string &ip_addr, i64 port)
        : from_node_name_(from_node_name), ip_address_...
```

[↑ Back to docs](peer_thrift_client_cppm_docs.md)

### `from_node_name_`

```
    PeerClient(const std::string &from_node_name, const std::string &ip_addr, i64 port)
        : from_node_name_(from_node_name), ip_address_(ip_addr...
```

[↑ Back to docs](peer_thrift_client_cppm_docs.md)

### `function`

```
    void Process();
    void Call(std::function<void()> call_func);

```

[↑ Back to docs](peer_thrift_client_cppm_docs.md)


## G

### `GlobalResourceUsage`

```
#ifdef INFINITY_DEBUG
        GlobalResourceUsage::IncrObjectCount("PeerClient");
#endif
```

[↑ Back to docs](peer_thrift_client_cppm_docs.md)

### `global_resource_usage`

```

import global_resource_usage;

```

[↑ Back to docs](peer_thrift_client_cppm_docs.md)

### `governing`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](peer_thrift_client_cppm_docs.md)


## H

### `HeartBeat`

```
    void Unregister(UnregisterPeerTask *peer_task);
    void HeartBeat(HeartBeatPeerTask *peer_task);
    void SyncLogs(SyncLogTask *peer_task);
```

[↑ Back to docs](peer_thrift_client_cppm_docs.md)

### `HeartBeatPeerTask`

```
    void Unregister(UnregisterPeerTask *peer_task);
    void HeartBeat(HeartBeatPeerTask *peer_task);
    void SyncLogs(SyncLogTask *peer_task);
```

[↑ Back to docs](peer_thrift_client_cppm_docs.md)

### `https`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](peer_thrift_client_cppm_docs.md)


## I

### `INFINITY_DEBUG`

```
        : from_node_name_(from_node_name), ip_address_(ip_addr), port_(port) {
#ifdef INFINITY_DEBUG
        GlobalResourceUsage::IncrObjectCount("Pee...
```

[↑ Back to docs](peer_thrift_client_cppm_docs.md)

### `Inc`

```
// Copyright(C) 2024 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](peer_thrift_client_cppm_docs.md)

### `IncrObjectCount`

```
#ifdef INFINITY_DEBUG
        GlobalResourceUsage::IncrObjectCount("PeerClient");
#endif
```

[↑ Back to docs](peer_thrift_client_cppm_docs.md)

### `InfiniFlow`

```
// Copyright(C) 2024 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](peer_thrift_client_cppm_docs.md)

### `Init`

```

    Status Init();
    Status UnInit(bool sync);
```

[↑ Back to docs](peer_thrift_client_cppm_docs.md)

### `i64`

```
public:
    PeerClient(const std::string &from_node_name, const std::string &ip_addr, i64 port)
        : from_node_name_(from_node_name), ip_address_...
```

[↑ Back to docs](peer_thrift_client_cppm_docs.md)

### `ifdef`

```
        : from_node_name_(from_node_name), ip_address_(ip_addr), port_(port) {
#ifdef INFINITY_DEBUG
        GlobalResourceUsage::IncrObjectCount("Pee...
```

[↑ Back to docs](peer_thrift_client_cppm_docs.md)

### `implied`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](peer_thrift_client_cppm_docs.md)

### `import`

```

import :peer_server_thrift_types;
import :status;
```

[↑ Back to docs](peer_thrift_client_cppm_docs.md)

### `infinity`

```

export module infinity_core:peer_thrift_client;

```

[↑ Back to docs](peer_thrift_client_cppm_docs.md)

### `infinity_core`

```

export module infinity_core:peer_thrift_client;

```

[↑ Back to docs](peer_thrift_client_cppm_docs.md)

### `infinity_peer_server`

```

using namespace infinity_peer_server;

```

[↑ Back to docs](peer_thrift_client_cppm_docs.md)

### `ip_addr`

```
public:
    PeerClient(const std::string &from_node_name, const std::string &ip_addr, i64 port)
        : from_node_name_(from_node_name), ip_address_...
```

[↑ Back to docs](peer_thrift_client_cppm_docs.md)

### `ip_address_`

```
    PeerClient(const std::string &from_node_name, const std::string &ip_addr, i64 port)
        : from_node_name_(from_node_name), ip_address_(ip_addr...
```

[↑ Back to docs](peer_thrift_client_cppm_docs.md)


## K

### `KIND`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](peer_thrift_client_cppm_docs.md)


## L

### `LICENSE`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](peer_thrift_client_cppm_docs.md)

### `License`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](peer_thrift_client_cppm_docs.md)

### `Licensed`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](peer_thrift_client_cppm_docs.md)

### `language`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](peer_thrift_client_cppm_docs.md)

### `last_update_ts_`

```
    //        node_info_.node_name_ = node_name;
    //        node_info_.last_update_ts_ = update_ts;
    //        node_info_.node_status_ = NodeSta...
```

[↑ Back to docs](peer_thrift_client_cppm_docs.md)

### `law`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](peer_thrift_client_cppm_docs.md)

### `licenses`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](peer_thrift_client_cppm_docs.md)

### `limitations`

```
// See the License for the specific language governing permissions and
// limitations under the License.

```

[↑ Back to docs](peer_thrift_client_cppm_docs.md)


## M

### `may`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](peer_thrift_client_cppm_docs.md)

### `message`

```

    // For message transportation
    std::shared_ptr<apache::thrift::protocol::TTransport> socket_{};
```

[↑ Back to docs](peer_thrift_client_cppm_docs.md)

### `module`

```

export module infinity_core:peer_thrift_client;

```

[↑ Back to docs](peer_thrift_client_cppm_docs.md)


## N

### `NodeRole`

```
    ~PeerClient();
    //    void SetPeerNode(NodeRole role, const std::string& node_name, i64 update_ts) {
    //        node_info_.node_name_ = node...
```

[↑ Back to docs](peer_thrift_client_cppm_docs.md)

### `NodeStatus`

```
    //        node_info_.last_update_ts_ = update_ts;
    //        node_info_.node_status_ = NodeStatus::kAlive;
    //        node_info_.node_role_ ...
```

[↑ Back to docs](peer_thrift_client_cppm_docs.md)

### `namespace`

```

namespace infinity {

```

[↑ Back to docs](peer_thrift_client_cppm_docs.md)

### `node_info_`

```
    //    void SetPeerNode(NodeRole role, const std::string& node_name, i64 update_ts) {
    //        node_info_.node_name_ = node_name;
    //      ...
```

[↑ Back to docs](peer_thrift_client_cppm_docs.md)

### `node_name`

```
public:
    PeerClient(const std::string &from_node_name, const std::string &ip_addr, i64 port)
        : from_node_name_(from_node_name), ip_address_...
```

[↑ Back to docs](peer_thrift_client_cppm_docs.md)

### `node_name_`

```
    PeerClient(const std::string &from_node_name, const std::string &ip_addr, i64 port)
        : from_node_name_(from_node_name), ip_address_(ip_addr...
```

[↑ Back to docs](peer_thrift_client_cppm_docs.md)

### `node_role_`

```
    //        node_info_.node_status_ = NodeStatus::kAlive;
    //        node_info_.node_role_ = role;
    //    }
```

[↑ Back to docs](peer_thrift_client_cppm_docs.md)

### `node_status_`

```
    //        node_info_.last_update_ts_ = update_ts;
    //        node_info_.node_status_ = NodeStatus::kAlive;
    //        node_info_.node_role_ ...
```

[↑ Back to docs](peer_thrift_client_cppm_docs.md)

### `not`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](peer_thrift_client_cppm_docs.md)


## O

### `obtain`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](peer_thrift_client_cppm_docs.md)

### `org`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](peer_thrift_client_cppm_docs.md)


## P

### `PeerClient`

```

export class PeerClient {
public:
```

[↑ Back to docs](peer_thrift_client_cppm_docs.md)

### `PeerServiceClient`

```
    std::shared_ptr<apache::thrift::protocol::TProtocol> protocol_{};
    std::unique_ptr<PeerServiceClient> client_{};
    std::atomic<bool> server_c...
```

[↑ Back to docs](peer_thrift_client_cppm_docs.md)

### `PeerTask`

```
    Status Disconnect();
    void Send(std::shared_ptr<PeerTask> task);

```

[↑ Back to docs](peer_thrift_client_cppm_docs.md)

### `Process`

```
private:
    void Process();
    void Call(std::function<void()> call_func);
```

[↑ Back to docs](peer_thrift_client_cppm_docs.md)

### `peer_server_thrift_types`

```

import :peer_server_thrift_types;
import :status;
```

[↑ Back to docs](peer_thrift_client_cppm_docs.md)

### `peer_task`

```
import :blocking_queue;
import :peer_task;

```

[↑ Back to docs](peer_thrift_client_cppm_docs.md)

### `peer_task_count_`

```
    std::shared_ptr<std::thread> processor_thread_{};
    std::atomic<u64> peer_task_count_{};
};
```

[↑ Back to docs](peer_thrift_client_cppm_docs.md)

### `peer_task_queue_`

```

    BlockingQueue<std::shared_ptr<PeerTask>> peer_task_queue_{"PeerClient"};
    std::shared_ptr<std::thread> processor_thread_{};
```

[↑ Back to docs](peer_thrift_client_cppm_docs.md)

### `peer_thrift_client`

```

export module infinity_core:peer_thrift_client;

```

[↑ Back to docs](peer_thrift_client_cppm_docs.md)

### `permissions`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](peer_thrift_client_cppm_docs.md)

### `port`

```

export module infinity_core:peer_thrift_client;

```

[↑ Back to docs](peer_thrift_client_cppm_docs.md)

### `port_`

```
    PeerClient(const std::string &from_node_name, const std::string &ip_addr, i64 port)
        : from_node_name_(from_node_name), ip_address_(ip_addr...
```

[↑ Back to docs](peer_thrift_client_cppm_docs.md)

### `private`

```

private:
    void Process();
```

[↑ Back to docs](peer_thrift_client_cppm_docs.md)

### `processor_thread_`

```
    BlockingQueue<std::shared_ptr<PeerTask>> peer_task_queue_{"PeerClient"};
    std::shared_ptr<std::thread> processor_thread_{};
    std::atomic<u64...
```

[↑ Back to docs](peer_thrift_client_cppm_docs.md)

### `protocol`

```
    // For message transportation
    std::shared_ptr<apache::thrift::protocol::TTransport> socket_{};
    std::shared_ptr<apache::thrift::protocol::T...
```

[↑ Back to docs](peer_thrift_client_cppm_docs.md)

### `protocol_`

```
    std::shared_ptr<apache::thrift::protocol::TTransport> transport_{};
    std::shared_ptr<apache::thrift::protocol::TProtocol> protocol_{};
    std:...
```

[↑ Back to docs](peer_thrift_client_cppm_docs.md)

### `public`

```
export class PeerClient {
public:
    PeerClient(const std::string &from_node_name, const std::string &ip_addr, i64 port)
```

[↑ Back to docs](peer_thrift_client_cppm_docs.md)


## R

### `Reconnect`

```

    Status Reconnect();
    Status Disconnect();
```

[↑ Back to docs](peer_thrift_client_cppm_docs.md)

### `Register`

```

    void Register(RegisterPeerTask *peer_task);
    void Unregister(UnregisterPeerTask *peer_task);
```

[↑ Back to docs](peer_thrift_client_cppm_docs.md)

### `RegisterPeerTask`

```

    void Register(RegisterPeerTask *peer_task);
    void Unregister(UnregisterPeerTask *peer_task);
```

[↑ Back to docs](peer_thrift_client_cppm_docs.md)

### `required`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](peer_thrift_client_cppm_docs.md)

### `reserved`

```
// Copyright(C) 2024 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](peer_thrift_client_cppm_docs.md)

### `return`

```

    bool ServerConnected() const { return server_connected_; }

```

[↑ Back to docs](peer_thrift_client_cppm_docs.md)

### `rights`

```
// Copyright(C) 2024 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](peer_thrift_client_cppm_docs.md)

### `role`

```
    ~PeerClient();
    //    void SetPeerNode(NodeRole role, const std::string& node_name, i64 update_ts) {
    //        node_info_.node_name_ = node...
```

[↑ Back to docs](peer_thrift_client_cppm_docs.md)


## S

### `See`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](peer_thrift_client_cppm_docs.md)

### `Send`

```
    Status Disconnect();
    void Send(std::shared_ptr<PeerTask> task);

```

[↑ Back to docs](peer_thrift_client_cppm_docs.md)

### `ServerConnected`

```

    bool ServerConnected() const { return server_connected_; }

```

[↑ Back to docs](peer_thrift_client_cppm_docs.md)

### `SetPeerNode`

```
    ~PeerClient();
    //    void SetPeerNode(NodeRole role, const std::string& node_name, i64 update_ts) {
    //        node_info_.node_name_ = node...
```

[↑ Back to docs](peer_thrift_client_cppm_docs.md)

### `Status`

```
    //        node_info_.last_update_ts_ = update_ts;
    //        node_info_.node_status_ = NodeStatus::kAlive;
    //        node_info_.node_role_ ...
```

[↑ Back to docs](peer_thrift_client_cppm_docs.md)

### `SyncLogTask`

```
    void HeartBeat(HeartBeatPeerTask *peer_task);
    void SyncLogs(SyncLogTask *peer_task);
    void ChangeRole(ChangeRoleTask *change_role_task);
```

[↑ Back to docs](peer_thrift_client_cppm_docs.md)

### `SyncLogs`

```
    void HeartBeat(HeartBeatPeerTask *peer_task);
    void SyncLogs(SyncLogTask *peer_task);
    void ChangeRole(ChangeRoleTask *change_role_task);
```

[↑ Back to docs](peer_thrift_client_cppm_docs.md)

### `server_connected_`

```

    bool ServerConnected() const { return server_connected_; }

```

[↑ Back to docs](peer_thrift_client_cppm_docs.md)

### `shared_ptr`

```
    Status Disconnect();
    void Send(std::shared_ptr<PeerTask> task);

```

[↑ Back to docs](peer_thrift_client_cppm_docs.md)

### `socket_`

```
    // For message transportation
    std::shared_ptr<apache::thrift::protocol::TTransport> socket_{};
    std::shared_ptr<apache::thrift::protocol::T...
```

[↑ Back to docs](peer_thrift_client_cppm_docs.md)

### `software`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](peer_thrift_client_cppm_docs.md)

### `specific`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](peer_thrift_client_cppm_docs.md)

### `status`

```
import :peer_server_thrift_types;
import :status;
import :blocking_queue;
```

[↑ Back to docs](peer_thrift_client_cppm_docs.md)

### `std`

```
public:
    PeerClient(const std::string &from_node_name, const std::string &ip_addr, i64 port)
        : from_node_name_(from_node_name), ip_address_...
```

[↑ Back to docs](peer_thrift_client_cppm_docs.md)

### `string`

```
public:
    PeerClient(const std::string &from_node_name, const std::string &ip_addr, i64 port)
        : from_node_name_(from_node_name), ip_address_...
```

[↑ Back to docs](peer_thrift_client_cppm_docs.md)

### `sync`

```
    Status Init();
    Status UnInit(bool sync);

```

[↑ Back to docs](peer_thrift_client_cppm_docs.md)


## T

### `TProtocol`

```
    std::shared_ptr<apache::thrift::protocol::TTransport> transport_{};
    std::shared_ptr<apache::thrift::protocol::TProtocol> protocol_{};
    std:...
```

[↑ Back to docs](peer_thrift_client_cppm_docs.md)

### `TTransport`

```
    // For message transportation
    std::shared_ptr<apache::thrift::protocol::TTransport> socket_{};
    std::shared_ptr<apache::thrift::protocol::T...
```

[↑ Back to docs](peer_thrift_client_cppm_docs.md)

### `task`

```
import :blocking_queue;
import :peer_task;

```

[↑ Back to docs](peer_thrift_client_cppm_docs.md)

### `the`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](peer_thrift_client_cppm_docs.md)

### `third_party`

```

import third_party;

```

[↑ Back to docs](peer_thrift_client_cppm_docs.md)

### `this`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](peer_thrift_client_cppm_docs.md)

### `thread`

```
    BlockingQueue<std::shared_ptr<PeerTask>> peer_task_queue_{"PeerClient"};
    std::shared_ptr<std::thread> processor_thread_{};
    std::atomic<u64...
```

[↑ Back to docs](peer_thrift_client_cppm_docs.md)

### `thrift`

```

export module infinity_core:peer_thrift_client;

```

[↑ Back to docs](peer_thrift_client_cppm_docs.md)

### `transport_`

```
    std::shared_ptr<apache::thrift::protocol::TTransport> socket_{};
    std::shared_ptr<apache::thrift::protocol::TTransport> transport_{};
    std::...
```

[↑ Back to docs](peer_thrift_client_cppm_docs.md)

### `transportation`

```

    // For message transportation
    std::shared_ptr<apache::thrift::protocol::TTransport> socket_{};
```

[↑ Back to docs](peer_thrift_client_cppm_docs.md)


## U

### `UnInit`

```
    Status Init();
    Status UnInit(bool sync);

```

[↑ Back to docs](peer_thrift_client_cppm_docs.md)

### `Unless`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](peer_thrift_client_cppm_docs.md)

### `Unregister`

```
    void Register(RegisterPeerTask *peer_task);
    void Unregister(UnregisterPeerTask *peer_task);
    void HeartBeat(HeartBeatPeerTask *peer_task);
```

[↑ Back to docs](peer_thrift_client_cppm_docs.md)

### `UnregisterPeerTask`

```
    void Register(RegisterPeerTask *peer_task);
    void Unregister(UnregisterPeerTask *peer_task);
    void HeartBeat(HeartBeatPeerTask *peer_task);
```

[↑ Back to docs](peer_thrift_client_cppm_docs.md)

### `u64`

```
    std::shared_ptr<std::thread> processor_thread_{};
    std::atomic<u64> peer_task_count_{};
};
```

[↑ Back to docs](peer_thrift_client_cppm_docs.md)

### `under`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](peer_thrift_client_cppm_docs.md)

### `unique_ptr`

```
    std::shared_ptr<apache::thrift::protocol::TProtocol> protocol_{};
    std::unique_ptr<PeerServiceClient> client_{};
    std::atomic<bool> server_c...
```

[↑ Back to docs](peer_thrift_client_cppm_docs.md)

### `update_ts`

```
    ~PeerClient();
    //    void SetPeerNode(NodeRole role, const std::string& node_name, i64 update_ts) {
    //        node_info_.node_name_ = node...
```

[↑ Back to docs](peer_thrift_client_cppm_docs.md)

### `use`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](peer_thrift_client_cppm_docs.md)

### `using`

```

using namespace infinity_peer_server;

```

[↑ Back to docs](peer_thrift_client_cppm_docs.md)


## V

### `Version`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](peer_thrift_client_cppm_docs.md)

### `void`

```
    ~PeerClient();
    //    void SetPeerNode(NodeRole role, const std::string& node_name, i64 update_ts) {
    //        node_info_.node_name_ = node...
```

[↑ Back to docs](peer_thrift_client_cppm_docs.md)


## W

### `WARRANTIES`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](peer_thrift_client_cppm_docs.md)

### `WITHOUT`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](peer_thrift_client_cppm_docs.md)

### `with`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](peer_thrift_client_cppm_docs.md)

### `writing`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](peer_thrift_client_cppm_docs.md)

### `www`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](peer_thrift_client_cppm_docs.md)


## Y

### `You`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](peer_thrift_client_cppm_docs.md)

### `you`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](peer_thrift_client_cppm_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
