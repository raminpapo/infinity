# Keywords Index: cluster_manager.cppm

**Source:** `src/main/cluster_manager.cppm`
**Total Keywords:** 214

---


## A

### `ADMIN`

```
    Status UnInit(bool not_unregister);
    // Used by all nodes ADMIN SHOW NODES
    std::vector<std::shared_ptr<NodeInfo>> ListNodes() const;
```

[↑ Back to docs](cluster_manager_cppm_docs.md)

### `ANY`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](cluster_manager_cppm_docs.md)

### `AddNodeInfo`

```
    // Used by leader to add non-leader node in register phase
    Status AddNodeInfo(const std::shared_ptr<NodeInfo> &new_node);
    Status RemoveNod...
```

[↑ Back to docs](cluster_manager_cppm_docs.md)

### `Admin`

```

    Status UnInitFromAdminNoLock();
    Status UnInitFromStandaloneNoLock();
```

[↑ Back to docs](cluster_manager_cppm_docs.md)

### `All`

```
// Copyright(C) 2024 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](cluster_manager_cppm_docs.md)

### `Apache`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](cluster_manager_cppm_docs.md)

### `ApplySyncedLogNolock`

```
    Status ContinueStartup(const std::vector<std::string> &synced_logs);
    Status ApplySyncedLogNolock(const std::vector<std::string> &synced_logs);...
```

[↑ Back to docs](cluster_manager_cppm_docs.md)

### `add`

```
    void CheckHeartBeat();
    // Used by leader to add non-leader node in register phase
    Status AddNodeInfo(const std::shared_ptr<NodeInfo> &new_...
```

[↑ Back to docs](cluster_manager_cppm_docs.md)

### `admin_statement`

```

import admin_statement;

```

[↑ Back to docs](cluster_manager_cppm_docs.md)

### `agreed`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](cluster_manager_cppm_docs.md)

### `all`

```
    Status UnInit(bool not_unregister);
    // Used by all nodes ADMIN SHOW NODES
    std::vector<std::shared_ptr<NodeInfo>> ListNodes() const;
```

[↑ Back to docs](cluster_manager_cppm_docs.md)

### `and`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](cluster_manager_cppm_docs.md)

### `apache`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](cluster_manager_cppm_docs.md)

### `applicable`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](cluster_manager_cppm_docs.md)

### `atomic`

```
                         // std::vector<std::shared_ptr<NodeInfo>> other_nodes_; // Used by leader and follower/learner
    std::atomic<NodeRole> curr...
```

[↑ Back to docs](cluster_manager_cppm_docs.md)


## B

### `BASIS`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](cluster_manager_cppm_docs.md)

### `bool`

```
    Status UnInitAsLearner();
    Status UnInit(bool not_unregister);
    // Used by all nodes ADMIN SHOW NODES
```

[↑ Back to docs](cluster_manager_cppm_docs.md)


## C

### `CONDITIONS`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](cluster_manager_cppm_docs.md)

### `CheckHeartBeat`

```
    Status InitAsLeader(const std::string &node_name);
    void CheckHeartBeat();
    // Used by leader to add non-leader node in register phase
```

[↑ Back to docs](cluster_manager_cppm_docs.md)

### `CheckHeartBeatThread`

```
private:
    void CheckHeartBeatThread();
    Status SendLogs(const std::string &node_name,
```

[↑ Back to docs](cluster_manager_cppm_docs.md)

### `ClusterManager`

```

export class ClusterManager {
    // Common
```

[↑ Back to docs](cluster_manager_cppm_docs.md)

### `Common`

```
export class ClusterManager {
    // Common
public:
```

[↑ Back to docs](cluster_manager_cppm_docs.md)

### `ConnectToServerNoLock`

```
    std::tuple<std::shared_ptr<PeerClient>, Status>
    ConnectToServerNoLock(const std::string &from_node_name, const std::string &server_ip, i64 ser...
```

[↑ Back to docs](cluster_manager_cppm_docs.md)

### `ContinueStartup`

```
    Status UpdateNodeInfoNoLock(const std::vector<std::shared_ptr<NodeInfo>> &info_of_nodes);
    Status ContinueStartup(const std::vector<std::string...
```

[↑ Back to docs](cluster_manager_cppm_docs.md)

### `Copyright`

```
// Copyright(C) 2024 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](cluster_manager_cppm_docs.md)

### `class`

```
namespace infinity {
class PeerClient;

```

[↑ Back to docs](cluster_manager_cppm_docs.md)

### `client_to_leader_`

```
    std::shared_ptr<NodeInfo> leader_node_;          // Used by follower / learner
    std::shared_ptr<PeerClient> client_to_leader_{}; // Used by fol...
```

[↑ Back to docs](cluster_manager_cppm_docs.md)

### `clients`

```
    Status GetReadersInfo(std::vector<std::shared_ptr<NodeInfo>> &followers,
                          std::vector<std::shared_ptr<PeerClient>> &follo...
```

[↑ Back to docs](cluster_manager_cppm_docs.md)

### `clients_for_cleanup_`

```
    std::atomic<u8> follower_limit_{4};
    std::vector<std::shared_ptr<PeerClient>> clients_for_cleanup_;

```

[↑ Back to docs](cluster_manager_cppm_docs.md)

### `cluster_manager`

```

export module infinity_core:cluster_manager;

```

[↑ Back to docs](cluster_manager_cppm_docs.md)

### `cluster_mutex_`

```
    std::atomic<NodeRole> current_node_role_{NodeRole::kUnInitialized};
    mutable std::mutex cluster_mutex_;

```

[↑ Back to docs](cluster_manager_cppm_docs.md)

### `compliance`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](cluster_manager_cppm_docs.md)

### `condition_variable`

```
    std::mutex hb_mutex_;
    std::condition_variable hb_cv_;
    std::atomic<bool> hb_running_{false};
```

[↑ Back to docs](cluster_manager_cppm_docs.md)

### `connect`

```
    std::shared_ptr<NodeInfo> leader_node_;          // Used by follower / learner
    std::shared_ptr<PeerClient> client_to_leader_{}; // Used by fol...
```

[↑ Back to docs](cluster_manager_cppm_docs.md)

### `const`

```
    // Used by all nodes ADMIN SHOW NODES
    std::vector<std::shared_ptr<NodeInfo>> ListNodes() const;
    // Used by all nodes ADMIN SHOW NODE node_...
```

[↑ Back to docs](cluster_manager_cppm_docs.md)

### `control`

```
    Status SyncLogs();
    // Used by leader to control the number of follower
    Status SetFollowerNumber(size_t new_follower_number);
```

[↑ Back to docs](cluster_manager_cppm_docs.md)

### `copy`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](cluster_manager_cppm_docs.md)

### `current_node_role_`

```
    // Used by all nodes
    NodeRole GetNodeRole() const { return current_node_role_; }

```

[↑ Back to docs](cluster_manager_cppm_docs.md)


## D

### `distributed`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](cluster_manager_cppm_docs.md)

### `during`

```

    // Used by leader to notify leader to synchronize logs to the follower and learner, during registration
    Status SyncLogsOnRegistration(const s...
```

[↑ Back to docs](cluster_manager_cppm_docs.md)


## E

### `either`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](cluster_manager_cppm_docs.md)

### `enum`

```

export enum class UpdateNodeOp { kRemove, kLostConnection };

```

[↑ Back to docs](cluster_manager_cppm_docs.md)

### `except`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](cluster_manager_cppm_docs.md)

### `export`

```

export module infinity_core:cluster_manager;

```

[↑ Back to docs](cluster_manager_cppm_docs.md)

### `express`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](cluster_manager_cppm_docs.md)


## F

### `Follower`

```
    Status UnInitAsLeader();
    Status UnInitAsFollower();
    Status UnInitAsLearner();
```

[↑ Back to docs](cluster_manager_cppm_docs.md)

### `false`

```
    std::condition_variable hb_cv_;
    std::atomic<bool> hb_running_{false};
};
```

[↑ Back to docs](cluster_manager_cppm_docs.md)

### `file`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](cluster_manager_cppm_docs.md)

### `follower`

```
    ConnectToServerNoLock(const std::string &from_node_name, const std::string &server_ip, i64 server_port);
    std::shared_ptr<NodeInfo> this_node_;...
```

[↑ Back to docs](cluster_manager_cppm_docs.md)

### `follower_clients`

```
    Status GetReadersInfo(std::vector<std::shared_ptr<NodeInfo>> &followers,
                          std::vector<std::shared_ptr<PeerClient>> &follo...
```

[↑ Back to docs](cluster_manager_cppm_docs.md)

### `follower_limit_`

```
    std::vector<std::shared_ptr<std::string>> logs_to_sync_{};
    std::atomic<u8> follower_limit_{4};
    std::vector<std::shared_ptr<PeerClient>> cl...
```

[↑ Back to docs](cluster_manager_cppm_docs.md)

### `followers`

```
                    bool on_register);
    Status GetReadersInfo(std::vector<std::shared_ptr<NodeInfo>> &followers,
                          std::vec...
```

[↑ Back to docs](cluster_manager_cppm_docs.md)

### `for`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](cluster_manager_cppm_docs.md)

### `from`

```
    std::tuple<std::shared_ptr<PeerClient>, Status>
    ConnectToServerNoLock(const std::string &from_node_name, const std::string &server_ip, i64 ser...
```

[↑ Back to docs](cluster_manager_cppm_docs.md)

### `from_node_name`

```
    std::tuple<std::shared_ptr<PeerClient>, Status>
    ConnectToServerNoLock(const std::string &from_node_name, const std::string &server_ip, i64 ser...
```

[↑ Back to docs](cluster_manager_cppm_docs.md)


## G

### `GetFollowerLimit`

```
    Status SetFollowerNumber(size_t new_follower_number);
    size_t GetFollowerLimit() const;

```

[↑ Back to docs](cluster_manager_cppm_docs.md)

### `GetNodeInfoByName`

```
    // Used by all nodes ADMIN SHOW NODE node_name;
    std::tuple<Status, std::shared_ptr<NodeInfo>> GetNodeInfoByName(const std::string &node_name) ...
```

[↑ Back to docs](cluster_manager_cppm_docs.md)

### `GetNodeRole`

```
    // Used by all nodes
    NodeRole GetNodeRole() const { return current_node_role_; }

```

[↑ Back to docs](cluster_manager_cppm_docs.md)

### `GetReadersInfo`

```
                    bool on_register);
    Status GetReadersInfo(std::vector<std::shared_ptr<NodeInfo>> &followers,
                          std::vec...
```

[↑ Back to docs](cluster_manager_cppm_docs.md)

### `get`

```
    Status UpdateNodeByLeader(const std::string &node_name, UpdateNodeOp update_node_op);
    // Used by leader when get HB request
    Status UpdateN...
```

[↑ Back to docs](cluster_manager_cppm_docs.md)

### `governing`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](cluster_manager_cppm_docs.md)


## H

### `HeartBeatToLeaderThread`

```
private:
    void HeartBeatToLeaderThread();
    Status RegisterToLeaderNoLock();
```

[↑ Back to docs](cluster_manager_cppm_docs.md)

### `hb_cv_`

```
    std::mutex hb_mutex_;
    std::condition_variable hb_cv_;
    std::atomic<bool> hb_running_{false};
```

[↑ Back to docs](cluster_manager_cppm_docs.md)

### `hb_mutex_`

```
    std::shared_ptr<std::thread> hb_periodic_thread_{};
    std::mutex hb_mutex_;
    std::condition_variable hb_cv_;
```

[↑ Back to docs](cluster_manager_cppm_docs.md)

### `hb_periodic_thread_`

```

    std::shared_ptr<std::thread> hb_periodic_thread_{};
    std::mutex hb_mutex_;
```

[↑ Back to docs](cluster_manager_cppm_docs.md)

### `hb_running_`

```
    std::condition_variable hb_cv_;
    std::atomic<bool> hb_running_{false};
};
```

[↑ Back to docs](cluster_manager_cppm_docs.md)

### `https`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](cluster_manager_cppm_docs.md)


## I

### `Inc`

```
// Copyright(C) 2024 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](cluster_manager_cppm_docs.md)

### `InfiniFlow`

```
// Copyright(C) 2024 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](cluster_manager_cppm_docs.md)

### `InitAsAdmin`

```
public:
    void InitAsAdmin();

```

[↑ Back to docs](cluster_manager_cppm_docs.md)

### `InitAsFollower`

```
    Status UnInitAsLeader();
    Status UnInitAsFollower();
    Status UnInitAsLearner();
```

[↑ Back to docs](cluster_manager_cppm_docs.md)

### `InitAsLeader`

```
    Status UnInitFromStandaloneNoLock();
    Status UnInitAsLeader();
    Status UnInitAsFollower();
```

[↑ Back to docs](cluster_manager_cppm_docs.md)

### `InitAsLearner`

```
    Status UnInitAsFollower();
    Status UnInitAsLearner();
    Status UnInit(bool not_unregister);
```

[↑ Back to docs](cluster_manager_cppm_docs.md)

### `InitAsStandalone`

```
public:
    void InitAsStandalone();

```

[↑ Back to docs](cluster_manager_cppm_docs.md)

### `i64`

```
    std::tuple<std::shared_ptr<PeerClient>, Status>
    ConnectToServerNoLock(const std::string &from_node_name, const std::string &server_ip, i64 ser...
```

[↑ Back to docs](cluster_manager_cppm_docs.md)

### `implied`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](cluster_manager_cppm_docs.md)

### `import`

```

import :status;
import :node_info;
```

[↑ Back to docs](cluster_manager_cppm_docs.md)

### `infinity`

```

export module infinity_core:cluster_manager;

```

[↑ Back to docs](cluster_manager_cppm_docs.md)

### `infinity_core`

```

export module infinity_core:cluster_manager;

```

[↑ Back to docs](cluster_manager_cppm_docs.md)

### `infinity_peer_server`

```
    Status UpdateNodeInfoByHeartBeat(const std::shared_ptr<NodeInfo> &non_leader_node,
                                     std::vector<infinity_peer_...
```

[↑ Back to docs](cluster_manager_cppm_docs.md)

### `info`

```
import :status;
import :node_info;
import :peer_server_thrift_service;
```

[↑ Back to docs](cluster_manager_cppm_docs.md)

### `info_of_nodes`

```
    // Use by follower / learner to update all node info when get HB response from leader
    Status UpdateNodeInfoNoLock(const std::vector<std::share...
```

[↑ Back to docs](cluster_manager_cppm_docs.md)


## K

### `KIND`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](cluster_manager_cppm_docs.md)


## L

### `LICENSE`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](cluster_manager_cppm_docs.md)

### `Leader`

```
    Status UnInitFromStandaloneNoLock();
    Status UnInitAsLeader();
    Status UnInitAsFollower();
```

[↑ Back to docs](cluster_manager_cppm_docs.md)

### `Learner`

```
    Status UnInitAsFollower();
    Status UnInitAsLearner();
    Status UnInit(bool not_unregister);
```

[↑ Back to docs](cluster_manager_cppm_docs.md)

### `License`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](cluster_manager_cppm_docs.md)

### `Licensed`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](cluster_manager_cppm_docs.md)

### `ListNodes`

```
    // Used by all nodes ADMIN SHOW NODES
    std::vector<std::shared_ptr<NodeInfo>> ListNodes() const;
    // Used by all nodes ADMIN SHOW NODE node_...
```

[↑ Back to docs](cluster_manager_cppm_docs.md)

### `language`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](cluster_manager_cppm_docs.md)

### `law`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](cluster_manager_cppm_docs.md)

### `leader`

```
    ConnectToServerNoLock(const std::string &from_node_name, const std::string &server_ip, i64 server_port);
    std::shared_ptr<NodeInfo> this_node_;...
```

[↑ Back to docs](cluster_manager_cppm_docs.md)

### `leader_ip`

```
public:
    Status InitAsFollower(const std::string &node_name, const std::string &leader_ip, i64 leader_port);
    Status InitAsLearner(const std::st...
```

[↑ Back to docs](cluster_manager_cppm_docs.md)

### `leader_node_`

```

    std::shared_ptr<NodeInfo> leader_node_;          // Used by follower / learner
    std::shared_ptr<PeerClient> client_to_leader_{}; // Used by fo...
```

[↑ Back to docs](cluster_manager_cppm_docs.md)

### `leader_port`

```
public:
    Status InitAsFollower(const std::string &node_name, const std::string &leader_ip, i64 leader_port);
    Status InitAsLearner(const std::st...
```

[↑ Back to docs](cluster_manager_cppm_docs.md)

### `leader_term`

```
                                     std::vector<infinity_peer_server::NodeInfo> &other_nodes,
                                     i64 &leader_term,
...
```

[↑ Back to docs](cluster_manager_cppm_docs.md)

### `learner`

```
    ConnectToServerNoLock(const std::string &from_node_name, const std::string &server_ip, i64 server_port);
    std::shared_ptr<NodeInfo> this_node_;...
```

[↑ Back to docs](cluster_manager_cppm_docs.md)

### `learner_clients`

```
                          std::vector<std::shared_ptr<NodeInfo>> &learners,
                          std::vector<std::shared_ptr<PeerClient>> &learne...
```

[↑ Back to docs](cluster_manager_cppm_docs.md)

### `learners`

```
                          std::vector<std::shared_ptr<PeerClient>> &follower_clients,
                          std::vector<std::shared_ptr<NodeInfo>>...
```

[↑ Back to docs](cluster_manager_cppm_docs.md)

### `licenses`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](cluster_manager_cppm_docs.md)

### `limitations`

```
// See the License for the specific language governing permissions and
// limitations under the License.

```

[↑ Back to docs](cluster_manager_cppm_docs.md)

### `log_string`

```
    Status SyncLogsOnRegistration(const std::shared_ptr<NodeInfo> &non_leader_node, const std::shared_ptr<PeerClient> &peer_client);
    void PrepareL...
```

[↑ Back to docs](cluster_manager_cppm_docs.md)

### `logs`

```

    // Used by leader to notify leader to synchronize logs to the follower and learner, during registration
    Status SyncLogsOnRegistration(const s...
```

[↑ Back to docs](cluster_manager_cppm_docs.md)

### `logs_to_sync_`

```
    std::map<std::string, std::shared_ptr<PeerClient>> reader_client_map_{}; // Used by leader;
    std::vector<std::shared_ptr<std::string>> logs_to_...
```

[↑ Back to docs](cluster_manager_cppm_docs.md)


## M

### `map`

```
    std::shared_ptr<NodeInfo> this_node_; // Used by leader and follower/learner
    std::map<std::string, std::shared_ptr<NodeInfo>>
        other_no...
```

[↑ Back to docs](cluster_manager_cppm_docs.md)

### `may`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](cluster_manager_cppm_docs.md)

### `mode`

```
    std::tuple<Status, std::shared_ptr<NodeInfo>> GetNodeInfoByName(const std::string &node_name) const;
    // Used by all nodes / all mode ADMIN SHO...
```

[↑ Back to docs](cluster_manager_cppm_docs.md)

### `module`

```

export module infinity_core:cluster_manager;

```

[↑ Back to docs](cluster_manager_cppm_docs.md)

### `mutable`

```
    std::atomic<NodeRole> current_node_role_{NodeRole::kUnInitialized};
    mutable std::mutex cluster_mutex_;

```

[↑ Back to docs](cluster_manager_cppm_docs.md)

### `mutex`

```
    std::atomic<NodeRole> current_node_role_{NodeRole::kUnInitialized};
    mutable std::mutex cluster_mutex_;

```

[↑ Back to docs](cluster_manager_cppm_docs.md)


## N

### `NODE`

```
    Status UnInit(bool not_unregister);
    // Used by all nodes ADMIN SHOW NODES
    std::vector<std::shared_ptr<NodeInfo>> ListNodes() const;
```

[↑ Back to docs](cluster_manager_cppm_docs.md)

### `NODES`

```
    Status UnInit(bool not_unregister);
    // Used by all nodes ADMIN SHOW NODES
    std::vector<std::shared_ptr<NodeInfo>> ListNodes() const;
```

[↑ Back to docs](cluster_manager_cppm_docs.md)

### `NodeInfo`

```
    // Used by all nodes ADMIN SHOW NODES
    std::vector<std::shared_ptr<NodeInfo>> ListNodes() const;
    // Used by all nodes ADMIN SHOW NODE node_...
```

[↑ Back to docs](cluster_manager_cppm_docs.md)

### `NodeRole`

```
    // Used by all nodes
    NodeRole GetNodeRole() const { return current_node_role_; }

```

[↑ Back to docs](cluster_manager_cppm_docs.md)

### `NodeStatus`

```
                                     i64 &leader_term,
                                     infinity_peer_server::NodeStatus::type &sender_status);

```

[↑ Back to docs](cluster_manager_cppm_docs.md)

### `namespace`

```

namespace infinity {
class PeerClient;
```

[↑ Back to docs](cluster_manager_cppm_docs.md)

### `new_follower_number`

```
    // Used by leader to control the number of follower
    Status SetFollowerNumber(size_t new_follower_number);
    size_t GetFollowerLimit() const;
```

[↑ Back to docs](cluster_manager_cppm_docs.md)

### `new_node`

```
    // Used by leader to add non-leader node in register phase
    Status AddNodeInfo(const std::shared_ptr<NodeInfo> &new_node);
    Status RemoveNod...
```

[↑ Back to docs](cluster_manager_cppm_docs.md)

### `node`

```
import :status;
import :node_info;
import :peer_server_thrift_service;
```

[↑ Back to docs](cluster_manager_cppm_docs.md)

### `node_info`

```
import :status;
import :node_info;
import :peer_server_thrift_service;
```

[↑ Back to docs](cluster_manager_cppm_docs.md)

### `node_name`

```
    std::vector<std::shared_ptr<NodeInfo>> ListNodes() const;
    // Used by all nodes ADMIN SHOW NODE node_name;
    std::tuple<Status, std::shared_p...
```

[↑ Back to docs](cluster_manager_cppm_docs.md)

### `nodes`

```
    Status UnInit(bool not_unregister);
    // Used by all nodes ADMIN SHOW NODES
    std::vector<std::shared_ptr<NodeInfo>> ListNodes() const;
```

[↑ Back to docs](cluster_manager_cppm_docs.md)

### `non`

```
    void CheckHeartBeat();
    // Used by leader to add non-leader node in register phase
    Status AddNodeInfo(const std::shared_ptr<NodeInfo> &new_...
```

[↑ Back to docs](cluster_manager_cppm_docs.md)

### `non_leader_node`

```
    // Used by leader when get HB request
    Status UpdateNodeInfoByHeartBeat(const std::shared_ptr<NodeInfo> &non_leader_node,
                     ...
```

[↑ Back to docs](cluster_manager_cppm_docs.md)

### `not`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](cluster_manager_cppm_docs.md)

### `not_unregister`

```
    Status UnInitAsLearner();
    Status UnInit(bool not_unregister);
    // Used by all nodes ADMIN SHOW NODES
```

[↑ Back to docs](cluster_manager_cppm_docs.md)

### `notify`

```

    // Used by leader to notify leader to synchronize logs to the follower and learner, during registration
    Status SyncLogsOnRegistration(const s...
```

[↑ Back to docs](cluster_manager_cppm_docs.md)

### `number`

```
    Status SyncLogs();
    // Used by leader to control the number of follower
    Status SetFollowerNumber(size_t new_follower_number);
```

[↑ Back to docs](cluster_manager_cppm_docs.md)


## O

### `obtain`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](cluster_manager_cppm_docs.md)

### `on_register`

```
                    bool synchronize,
                    bool on_register);
    Status GetReadersInfo(std::vector<std::shared_ptr<NodeInfo>> &followe...
```

[↑ Back to docs](cluster_manager_cppm_docs.md)

### `org`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](cluster_manager_cppm_docs.md)

### `other_node_map_`

```
    std::map<std::string, std::shared_ptr<NodeInfo>>
        other_node_map_; // Used by leader and follower/learner
                         // std::...
```

[↑ Back to docs](cluster_manager_cppm_docs.md)

### `other_nodes`

```
        other_node_map_; // Used by leader and follower/learner
                         // std::vector<std::shared_ptr<NodeInfo>> other_nodes_; // Us...
```

[↑ Back to docs](cluster_manager_cppm_docs.md)

### `other_nodes_`

```
        other_node_map_; // Used by leader and follower/learner
                         // std::vector<std::shared_ptr<NodeInfo>> other_nodes_; // Us...
```

[↑ Back to docs](cluster_manager_cppm_docs.md)


## P

### `PeerClient`

```
namespace infinity {
class PeerClient;

```

[↑ Back to docs](cluster_manager_cppm_docs.md)

### `PrepareLogs`

```
    Status SyncLogsOnRegistration(const std::shared_ptr<NodeInfo> &non_leader_node, const std::shared_ptr<PeerClient> &peer_client);
    void PrepareL...
```

[↑ Back to docs](cluster_manager_cppm_docs.md)

### `peer_client`

```
    // Used by leader to notify leader to synchronize logs to the follower and learner, during registration
    Status SyncLogsOnRegistration(const st...
```

[↑ Back to docs](cluster_manager_cppm_docs.md)

### `peer_server_thrift_service`

```
import :node_info;
import :peer_server_thrift_service;
import :peer_server_thrift_types;
```

[↑ Back to docs](cluster_manager_cppm_docs.md)

### `peer_server_thrift_types`

```
import :peer_server_thrift_service;
import :peer_server_thrift_types;

```

[↑ Back to docs](cluster_manager_cppm_docs.md)

### `permissions`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](cluster_manager_cppm_docs.md)

### `phase`

```
    void CheckHeartBeat();
    // Used by leader to add non-leader node in register phase
    Status AddNodeInfo(const std::shared_ptr<NodeInfo> &new_...
```

[↑ Back to docs](cluster_manager_cppm_docs.md)

### `private`

```

private:
    std::tuple<std::shared_ptr<PeerClient>, Status>
```

[↑ Back to docs](cluster_manager_cppm_docs.md)

### `public`

```
    // Common
public:
    ClusterManager();
```

[↑ Back to docs](cluster_manager_cppm_docs.md)


## R

### `RegisterToLeader`

```
    Status InitAsLearner(const std::string &node_name, const std::string &leader_ip, i64 leader_port);
    Status RegisterToLeader();
    // Use by fo...
```

[↑ Back to docs](cluster_manager_cppm_docs.md)

### `RegisterToLeaderNoLock`

```
    void HeartBeatToLeaderThread();
    Status RegisterToLeaderNoLock();
    Status UnregisterToLeaderNoLock();
```

[↑ Back to docs](cluster_manager_cppm_docs.md)

### `RemoveNodeInfo`

```
    Status AddNodeInfo(const std::shared_ptr<NodeInfo> &new_node);
    Status RemoveNodeInfo(const std::string &node_name);
    // Used by leader to r...
```

[↑ Back to docs](cluster_manager_cppm_docs.md)

### `reader_client_map_`

```
    // Leader clients to followers and learners
    std::map<std::string, std::shared_ptr<PeerClient>> reader_client_map_{}; // Used by leader;
    st...
```

[↑ Back to docs](cluster_manager_cppm_docs.md)

### `register`

```
    Status UnInitAsLearner();
    Status UnInit(bool not_unregister);
    // Used by all nodes ADMIN SHOW NODES
```

[↑ Back to docs](cluster_manager_cppm_docs.md)

### `registration`

```

    // Used by leader to notify leader to synchronize logs to the follower and learner, during registration
    Status SyncLogsOnRegistration(const s...
```

[↑ Back to docs](cluster_manager_cppm_docs.md)

### `remove`

```
    Status RemoveNodeInfo(const std::string &node_name);
    // Used by leader to remove unregister node
    Status UpdateNodeByLeader(const std::stri...
```

[↑ Back to docs](cluster_manager_cppm_docs.md)

### `request`

```
    Status UpdateNodeByLeader(const std::string &node_name, UpdateNodeOp update_node_op);
    // Used by leader when get HB request
    Status UpdateN...
```

[↑ Back to docs](cluster_manager_cppm_docs.md)

### `required`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](cluster_manager_cppm_docs.md)

### `reserved`

```
// Copyright(C) 2024 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](cluster_manager_cppm_docs.md)

### `response`

```
    Status RegisterToLeader();
    // Use by follower / learner to update all node info when get HB response from leader
    Status UpdateNodeInfoNoLo...
```

[↑ Back to docs](cluster_manager_cppm_docs.md)

### `return`

```
    // Used by all nodes
    NodeRole GetNodeRole() const { return current_node_role_; }

```

[↑ Back to docs](cluster_manager_cppm_docs.md)

### `rights`

```
// Copyright(C) 2024 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](cluster_manager_cppm_docs.md)


## S

### `SHOW`

```
    Status UnInit(bool not_unregister);
    // Used by all nodes ADMIN SHOW NODES
    std::vector<std::shared_ptr<NodeInfo>> ListNodes() const;
```

[↑ Back to docs](cluster_manager_cppm_docs.md)

### `See`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](cluster_manager_cppm_docs.md)

### `SendLogs`

```
    void CheckHeartBeatThread();
    Status SendLogs(const std::string &node_name,
                    const std::shared_ptr<PeerClient> &peer_client,
```

[↑ Back to docs](cluster_manager_cppm_docs.md)

### `SetFollowerNumber`

```
    // Used by leader to control the number of follower
    Status SetFollowerNumber(size_t new_follower_number);
    size_t GetFollowerLimit() const;
```

[↑ Back to docs](cluster_manager_cppm_docs.md)

### `Standalone`

```
    Status UnInitFromAdminNoLock();
    Status UnInitFromStandaloneNoLock();
    Status UnInitAsLeader();
```

[↑ Back to docs](cluster_manager_cppm_docs.md)

### `Status`

```

    Status UnInitFromAdminNoLock();
    Status UnInitFromStandaloneNoLock();
```

[↑ Back to docs](cluster_manager_cppm_docs.md)

### `SyncLogs`

```
    // Used by leader to notify leader to synchronize logs to the follower and learner, during registration
    Status SyncLogsOnRegistration(const st...
```

[↑ Back to docs](cluster_manager_cppm_docs.md)

### `SyncLogsOnRegistration`

```
    // Used by leader to notify leader to synchronize logs to the follower and learner, during registration
    Status SyncLogsOnRegistration(const st...
```

[↑ Back to docs](cluster_manager_cppm_docs.md)

### `sender_status`

```
                                     i64 &leader_term,
                                     infinity_peer_server::NodeStatus::type &sender_status);

```

[↑ Back to docs](cluster_manager_cppm_docs.md)

### `server`

```
import :node_info;
import :peer_server_thrift_service;
import :peer_server_thrift_types;
```

[↑ Back to docs](cluster_manager_cppm_docs.md)

### `server_ip`

```
    std::tuple<std::shared_ptr<PeerClient>, Status>
    ConnectToServerNoLock(const std::string &from_node_name, const std::string &server_ip, i64 ser...
```

[↑ Back to docs](cluster_manager_cppm_docs.md)

### `server_port`

```
    std::tuple<std::shared_ptr<PeerClient>, Status>
    ConnectToServerNoLock(const std::string &from_node_name, const std::string &server_ip, i64 ser...
```

[↑ Back to docs](cluster_manager_cppm_docs.md)

### `shared_ptr`

```
    // Used by all nodes ADMIN SHOW NODES
    std::vector<std::shared_ptr<NodeInfo>> ListNodes() const;
    // Used by all nodes ADMIN SHOW NODE node_...
```

[↑ Back to docs](cluster_manager_cppm_docs.md)

### `size_t`

```
    // Used by leader to control the number of follower
    Status SetFollowerNumber(size_t new_follower_number);
    size_t GetFollowerLimit() const;
```

[↑ Back to docs](cluster_manager_cppm_docs.md)

### `software`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](cluster_manager_cppm_docs.md)

### `specific`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](cluster_manager_cppm_docs.md)

### `status`

```

import :status;
import :node_info;
```

[↑ Back to docs](cluster_manager_cppm_docs.md)

### `std`

```

import std;

```

[↑ Back to docs](cluster_manager_cppm_docs.md)

### `string`

```
    // Used by all nodes ADMIN SHOW NODE node_name;
    std::tuple<Status, std::shared_ptr<NodeInfo>> GetNodeInfoByName(const std::string &node_name) ...
```

[↑ Back to docs](cluster_manager_cppm_docs.md)

### `synced_logs`

```
    Status UpdateNodeInfoNoLock(const std::vector<std::shared_ptr<NodeInfo>> &info_of_nodes);
    Status ContinueStartup(const std::vector<std::string...
```

[↑ Back to docs](cluster_manager_cppm_docs.md)

### `synchronize`

```

    // Used by leader to notify leader to synchronize logs to the follower and learner, during registration
    Status SyncLogsOnRegistration(const s...
```

[↑ Back to docs](cluster_manager_cppm_docs.md)


## T

### `ThisNode`

```
    // Used by all nodes / all mode ADMIN SHOW NODE;
    std::shared_ptr<NodeInfo> ThisNode() const;
    // Used by all nodes
```

[↑ Back to docs](cluster_manager_cppm_docs.md)

### `the`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](cluster_manager_cppm_docs.md)

### `this`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](cluster_manager_cppm_docs.md)

### `this_node_`

```
    ConnectToServerNoLock(const std::string &from_node_name, const std::string &server_ip, i64 server_port);
    std::shared_ptr<NodeInfo> this_node_;...
```

[↑ Back to docs](cluster_manager_cppm_docs.md)

### `thread`

```

    std::shared_ptr<std::thread> hb_periodic_thread_{};
    std::mutex hb_mutex_;
```

[↑ Back to docs](cluster_manager_cppm_docs.md)

### `tuple`

```
    // Used by all nodes ADMIN SHOW NODE node_name;
    std::tuple<Status, std::shared_ptr<NodeInfo>> GetNodeInfoByName(const std::string &node_name) ...
```

[↑ Back to docs](cluster_manager_cppm_docs.md)

### `type`

```
import :peer_server_thrift_service;
import :peer_server_thrift_types;

```

[↑ Back to docs](cluster_manager_cppm_docs.md)


## U

### `UnInit`

```

    Status UnInitFromAdminNoLock();
    Status UnInitFromStandaloneNoLock();
```

[↑ Back to docs](cluster_manager_cppm_docs.md)

### `UnInitAsFollower`

```
    Status UnInitAsLeader();
    Status UnInitAsFollower();
    Status UnInitAsLearner();
```

[↑ Back to docs](cluster_manager_cppm_docs.md)

### `UnInitAsLeader`

```
    Status UnInitFromStandaloneNoLock();
    Status UnInitAsLeader();
    Status UnInitAsFollower();
```

[↑ Back to docs](cluster_manager_cppm_docs.md)

### `UnInitAsLearner`

```
    Status UnInitAsFollower();
    Status UnInitAsLearner();
    Status UnInit(bool not_unregister);
```

[↑ Back to docs](cluster_manager_cppm_docs.md)

### `UnInitFromAdminNoLock`

```

    Status UnInitFromAdminNoLock();
    Status UnInitFromStandaloneNoLock();
```

[↑ Back to docs](cluster_manager_cppm_docs.md)

### `UnInitFromStandaloneNoLock`

```
    Status UnInitFromAdminNoLock();
    Status UnInitFromStandaloneNoLock();
    Status UnInitAsLeader();
```

[↑ Back to docs](cluster_manager_cppm_docs.md)

### `Unless`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](cluster_manager_cppm_docs.md)

### `UnregisterToLeaderNoLock`

```
    Status RegisterToLeaderNoLock();
    Status UnregisterToLeaderNoLock();

```

[↑ Back to docs](cluster_manager_cppm_docs.md)

### `UpdateNodeByLeader`

```
    // Used by leader to remove unregister node
    Status UpdateNodeByLeader(const std::string &node_name, UpdateNodeOp update_node_op);
    // Used ...
```

[↑ Back to docs](cluster_manager_cppm_docs.md)

### `UpdateNodeInfoByHeartBeat`

```
    // Used by leader when get HB request
    Status UpdateNodeInfoByHeartBeat(const std::shared_ptr<NodeInfo> &non_leader_node,
                     ...
```

[↑ Back to docs](cluster_manager_cppm_docs.md)

### `UpdateNodeInfoNoLock`

```
    // Use by follower / learner to update all node info when get HB response from leader
    Status UpdateNodeInfoNoLock(const std::vector<std::share...
```

[↑ Back to docs](cluster_manager_cppm_docs.md)

### `UpdateNodeOp`

```

export enum class UpdateNodeOp { kRemove, kLostConnection };

```

[↑ Back to docs](cluster_manager_cppm_docs.md)

### `Use`

```
    Status UnInit(bool not_unregister);
    // Used by all nodes ADMIN SHOW NODES
    std::vector<std::shared_ptr<NodeInfo>> ListNodes() const;
```

[↑ Back to docs](cluster_manager_cppm_docs.md)

### `Used`

```
    Status UnInit(bool not_unregister);
    // Used by all nodes ADMIN SHOW NODES
    std::vector<std::shared_ptr<NodeInfo>> ListNodes() const;
```

[↑ Back to docs](cluster_manager_cppm_docs.md)

### `under`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](cluster_manager_cppm_docs.md)

### `unregister`

```
    Status UnInitAsLearner();
    Status UnInit(bool not_unregister);
    // Used by all nodes ADMIN SHOW NODES
```

[↑ Back to docs](cluster_manager_cppm_docs.md)

### `update`

```
    // Used by leader to remove unregister node
    Status UpdateNodeByLeader(const std::string &node_name, UpdateNodeOp update_node_op);
    // Used ...
```

[↑ Back to docs](cluster_manager_cppm_docs.md)

### `update_node_op`

```
    // Used by leader to remove unregister node
    Status UpdateNodeByLeader(const std::string &node_name, UpdateNodeOp update_node_op);
    // Used ...
```

[↑ Back to docs](cluster_manager_cppm_docs.md)

### `use`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](cluster_manager_cppm_docs.md)


## V

### `Version`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](cluster_manager_cppm_docs.md)

### `vector`

```
    // Used by all nodes ADMIN SHOW NODES
    std::vector<std::shared_ptr<NodeInfo>> ListNodes() const;
    // Used by all nodes ADMIN SHOW NODE node_...
```

[↑ Back to docs](cluster_manager_cppm_docs.md)

### `void`

```
public:
    void InitAsAdmin();

```

[↑ Back to docs](cluster_manager_cppm_docs.md)


## W

### `WARRANTIES`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](cluster_manager_cppm_docs.md)

### `WITHOUT`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](cluster_manager_cppm_docs.md)

### `when`

```
    Status UpdateNodeByLeader(const std::string &node_name, UpdateNodeOp update_node_op);
    // Used by leader when get HB request
    Status UpdateN...
```

[↑ Back to docs](cluster_manager_cppm_docs.md)

### `with`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](cluster_manager_cppm_docs.md)

### `writing`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](cluster_manager_cppm_docs.md)

### `www`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](cluster_manager_cppm_docs.md)


## Y

### `You`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](cluster_manager_cppm_docs.md)

### `you`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](cluster_manager_cppm_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
