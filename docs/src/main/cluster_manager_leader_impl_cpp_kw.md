# Keywords Index: cluster_manager_leader_impl.cpp

**Source:** `src/main/cluster_manager_leader_impl.cpp`
**Total Keywords:** 366

---


## A

### `ADMIN`

```
            Status status = Status::OK();
            LOG_ERROR(fmt::format("Fail to change {} to the role of ADMIN, error: ", node_name, change_role_...
```

[↑ Back to docs](cluster_manager_leader_impl_cpp_docs.md)

### `ANY`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](cluster_manager_leader_impl_cpp_docs.md)

### `Add`

```

Status ClusterManager::AddNodeInfo(const std::shared_ptr<NodeInfo> &other_node) {
    // Only used by Leader on follower/learner registration.
```

[↑ Back to docs](cluster_manager_leader_impl_cpp_docs.md)

### `AddNodeInfo`

```

Status ClusterManager::AddNodeInfo(const std::shared_ptr<NodeInfo> &other_node) {
    // Only used by Leader on follower/learner registration.
```

[↑ Back to docs](cluster_manager_leader_impl_cpp_docs.md)

### `All`

```
// Copyright(C) 2024 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](cluster_manager_leader_impl_cpp_docs.md)

### `Apache`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](cluster_manager_leader_impl_cpp_docs.md)

### `Attempt`

```
    if (iter == other_node_map_.end()) {
        return Status::NotExistNode(fmt::format("Attempt to remove non-exist node: {}", node_name));
    } el...
```

[↑ Back to docs](cluster_manager_leader_impl_cpp_docs.md)

### `add`

```
        if (current_node_role_ != NodeRole::kLeader) {
            UnrecoverableError("Non-leader role can't add other node.");
        }
```

[↑ Back to docs](cluster_manager_leader_impl_cpp_docs.md)

### `address`

```
            return Status::InvalidServerAddress(
                fmt::format("Follower or learner peer server address {}: {} are same as leader", this...
```

[↑ Back to docs](cluster_manager_leader_impl_cpp_docs.md)

### `admin`

```

import admin_statement;

```

[↑ Back to docs](cluster_manager_leader_impl_cpp_docs.md)

### `admin_statement`

```

import admin_statement;

```

[↑ Back to docs](cluster_manager_leader_impl_cpp_docs.md)

### `agreed`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](cluster_manager_leader_impl_cpp_docs.md)

### `already`

```
    if (this_node_.get() != nullptr) {
        return Status::ErrorInit("Init node as leader error: already initialized.");
    }
```

[↑ Back to docs](cluster_manager_leader_impl_cpp_docs.md)

### `and`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](cluster_manager_leader_impl_cpp_docs.md)

### `apache`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](cluster_manager_leader_impl_cpp_docs.md)

### `applicable`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](cluster_manager_leader_impl_cpp_docs.md)

### `are`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](cluster_manager_leader_impl_cpp_docs.md)

### `async`

```
Status ClusterManager::SyncLogs() {
    LOG_TRACE("Sync logs to follower and async logs to learner");
    std::set<std::string> sent_nodes;
```

[↑ Back to docs](cluster_manager_leader_impl_cpp_docs.md)

### `auto`

```
    Config *config_ptr = InfinityContext::instance().config();
    auto now = std::chrono::system_clock::now();
    auto time_since_epoch = now.time_s...
```

[↑ Back to docs](cluster_manager_leader_impl_cpp_docs.md)


## B

### `BASIS`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](cluster_manager_leader_impl_cpp_docs.md)

### `bool`

```
    leader_term = this_node_->leader_term();
    bool non_leader_node_found{false};
    for (const auto &node_info_pair : other_node_map_) {
```

[↑ Back to docs](cluster_manager_leader_impl_cpp_docs.md)

### `break`

```
            // UnInit cluster manager will set hb_running_ false;
            break;
        }
```

[↑ Back to docs](cluster_manager_leader_impl_cpp_docs.md)

### `but`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](cluster_manager_leader_impl_cpp_docs.md)


## C

### `CONDITIONS`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](cluster_manager_leader_impl_cpp_docs.md)

### `Can`

```
    if (node_name == this_node_->node_name()) {
        return Status::InvalidNodeRole(fmt::format("Can't remove current node: {}", node_name));
    }
```

[↑ Back to docs](cluster_manager_leader_impl_cpp_docs.md)

### `Cant`

```
        } else if (old_status == NodeStatus::kAlive) {
            UnrecoverableError(fmt::format("Cant' find node {} in client collection.", node_nam...
```

[↑ Back to docs](cluster_manager_leader_impl_cpp_docs.md)

### `ChangeRoleTask`

```
    if (old_status == NodeStatus::kAlive) {
        std::shared_ptr<ChangeRoleTask> change_role_task = std::make_shared<ChangeRoleTask>(node_name, "ad...
```

[↑ Back to docs](cluster_manager_leader_impl_cpp_docs.md)

### `Check`

```

void ClusterManager::CheckHeartBeat() {
    std::unique_lock<std::mutex> cluster_lock(cluster_mutex_);
```

[↑ Back to docs](cluster_manager_leader_impl_cpp_docs.md)

### `CheckHeartBeat`

```

void ClusterManager::CheckHeartBeat() {
    std::unique_lock<std::mutex> cluster_lock(cluster_mutex_);
```

[↑ Back to docs](cluster_manager_leader_impl_cpp_docs.md)

### `CheckHeartBeatThread`

```
    this_node_->set_heartbeat_interval(1000);
    hb_periodic_thread_ = std::make_shared<std::thread>([this] { this->CheckHeartBeatThread(); });
}
```

[↑ Back to docs](cluster_manager_leader_impl_cpp_docs.md)

### `ClusterManager`

```

Status ClusterManager::InitAsLeader(const std::string &node_name) {

```

[↑ Back to docs](cluster_manager_leader_impl_cpp_docs.md)

### `Config`

```

    Config *config_ptr = InfinityContext::instance().config();
    auto now = std::chrono::system_clock::now();
```

[↑ Back to docs](cluster_manager_leader_impl_cpp_docs.md)

### `Connect`

```

    // Connect to follower/learner server.
    auto [client_to_follower, client_status] =
```

[↑ Back to docs](cluster_manager_leader_impl_cpp_docs.md)

### `ConnectToServerNoLock`

```
    auto [client_to_follower, client_status] =
        ClusterManager::ConnectToServerNoLock(this_node_->node_name(), other_node->node_ip(), other_nod...
```

[↑ Back to docs](cluster_manager_leader_impl_cpp_docs.md)

### `Copyright`

```
// Copyright(C) 2024 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](cluster_manager_leader_impl_cpp_docs.md)

### `can`

```
        if (current_node_role_ != NodeRole::kLeader) {
            UnrecoverableError("Non-leader role can't add other node.");
        }
```

[↑ Back to docs](cluster_manager_leader_impl_cpp_docs.md)

### `case`

```
            switch (other_node_pair.second->node_role()) {
                case NodeRole::kFollower: {
                    follower_count += 1;
```

[↑ Back to docs](cluster_manager_leader_impl_cpp_docs.md)

### `change`

```
    if (old_status == NodeStatus::kAlive) {
        std::shared_ptr<ChangeRoleTask> change_role_task = std::make_shared<ChangeRoleTask>(node_name, "ad...
```

[↑ Back to docs](cluster_manager_leader_impl_cpp_docs.md)

### `change_role_task`

```
    if (old_status == NodeStatus::kAlive) {
        std::shared_ptr<ChangeRoleTask> change_role_task = std::make_shared<ChangeRoleTask>(node_name, "ad...
```

[↑ Back to docs](cluster_manager_leader_impl_cpp_docs.md)

### `changed`

```
                std::string error_msg =
                    fmt::format("Node {}, IP address: {} or port: {} is changed.", other_node_name, other_node...
```

[↑ Back to docs](cluster_manager_leader_impl_cpp_docs.md)

### `chrono`

```
    Config *config_ptr = InfinityContext::instance().config();
    auto now = std::chrono::system_clock::now();
    auto time_since_epoch = now.time_s...
```

[↑ Back to docs](cluster_manager_leader_impl_cpp_docs.md)

### `clear`

```
        if (sent_nodes.size() == follower_count + learner_count) {
            logs_to_sync_.clear();
            break;
```

[↑ Back to docs](cluster_manager_leader_impl_cpp_docs.md)

### `client`

```
import :infinity_context;
import :peer_thrift_client;

```

[↑ Back to docs](cluster_manager_leader_impl_cpp_docs.md)

### `client_`

```
    // Connect to follower/learner server.
    auto [client_to_follower, client_status] =
        ClusterManager::ConnectToServerNoLock(this_node_->no...
```

[↑ Back to docs](cluster_manager_leader_impl_cpp_docs.md)

### `client_iter`

```

        auto client_iter = reader_client_map_.find(node_name);
        if (client_iter != reader_client_map_.end()) {
```

[↑ Back to docs](cluster_manager_leader_impl_cpp_docs.md)

### `client_status`

```
    // Connect to follower/learner server.
    auto [client_to_follower, client_status] =
        ClusterManager::ConnectToServerNoLock(this_node_->no...
```

[↑ Back to docs](cluster_manager_leader_impl_cpp_docs.md)

### `client_to_follower`

```
    // Connect to follower/learner server.
    auto [client_to_follower, client_status] =
        ClusterManager::ConnectToServerNoLock(this_node_->no...
```

[↑ Back to docs](cluster_manager_leader_impl_cpp_docs.md)

### `clients_for_cleanup_`

```
        other_node_map_.erase(node_name);
        clients_for_cleanup_.emplace_back(reader_client_map_[node_name]);
        reader_client_map_.erase(n...
```

[↑ Back to docs](cluster_manager_leader_impl_cpp_docs.md)

### `cluster`

```

module infinity_core:cluster_manager_leader.impl;

```

[↑ Back to docs](cluster_manager_leader_impl_cpp_docs.md)

### `cluster_lock`

```

    std::unique_lock<std::mutex> cluster_lock(cluster_mutex_);
    if (this_node_.get() != nullptr) {
```

[↑ Back to docs](cluster_manager_leader_impl_cpp_docs.md)

### `cluster_manager`

```

module infinity_core:cluster_manager_leader.impl;

```

[↑ Back to docs](cluster_manager_leader_impl_cpp_docs.md)

### `cluster_manager_leader`

```

module infinity_core:cluster_manager_leader.impl;

```

[↑ Back to docs](cluster_manager_leader_impl_cpp_docs.md)

### `cluster_mutex_`

```

    std::unique_lock<std::mutex> cluster_lock(cluster_mutex_);
    if (this_node_.get() != nullptr) {
```

[↑ Back to docs](cluster_manager_leader_impl_cpp_docs.md)

### `code_`

```

        if (change_role_task->error_code_ != 0) {
            Status status = Status::OK();
```

[↑ Back to docs](cluster_manager_leader_impl_cpp_docs.md)

### `collection`

```
        } else if (old_status == NodeStatus::kAlive) {
            UnrecoverableError(fmt::format("Cant' find node {} in client collection.", node_nam...
```

[↑ Back to docs](cluster_manager_leader_impl_cpp_docs.md)

### `compliance`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](cluster_manager_leader_impl_cpp_docs.md)

### `config`

```
import :cluster_manager;
import :config;
import :infinity_context;
```

[↑ Back to docs](cluster_manager_leader_impl_cpp_docs.md)

### `config_ptr`

```

    Config *config_ptr = InfinityContext::instance().config();
    auto now = std::chrono::system_clock::now();
```

[↑ Back to docs](cluster_manager_leader_impl_cpp_docs.md)

### `connect`

```
            // Duplicated node
            // TODO: If the exist node lost connection, or other malfunction, use new other_node to replace it.
       ...
```

[↑ Back to docs](cluster_manager_leader_impl_cpp_docs.md)

### `connected`

```
                case NodeStatus::kLostConnection: {
                    LOG_ERROR(fmt::format("Node {} from {}:{} can't connected, but still can recei...
```

[↑ Back to docs](cluster_manager_leader_impl_cpp_docs.md)

### `connection`

```
            // Duplicated node
            // TODO: If the exist node lost connection, or other malfunction, use new other_node to replace it.
       ...
```

[↑ Back to docs](cluster_manager_leader_impl_cpp_docs.md)

### `const`

```

Status ClusterManager::InitAsLeader(const std::string &node_name) {

```

[↑ Back to docs](cluster_manager_leader_impl_cpp_docs.md)

### `contains`

```
            const std::string &follower_name = followers[idx]->node_name();
            if (!sent_nodes.contains(follower_name)) {
                sta...
```

[↑ Back to docs](cluster_manager_leader_impl_cpp_docs.md)

### `copy`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](cluster_manager_leader_impl_cpp_docs.md)

### `count`

```
                                            config_ptr->PeerServerPort(),
                                            std::chrono::duration_cast<std::...
```

[↑ Back to docs](cluster_manager_leader_impl_cpp_docs.md)

### `current`

```

    current_node_role_ = NodeRole::kLeader;
    return Status::OK();
```

[↑ Back to docs](cluster_manager_leader_impl_cpp_docs.md)

### `current_node_role_`

```

    current_node_role_ = NodeRole::kLeader;
    return Status::OK();
```

[↑ Back to docs](cluster_manager_leader_impl_cpp_docs.md)


## D

### `DuplicateNode`

```
        if (other_node_name == this_node_->node_name()) {
            return Status::DuplicateNode(other_node_name);
        }
```

[↑ Back to docs](cluster_manager_leader_impl_cpp_docs.md)

### `Duplicated`

```
        if (iter != other_node_map_.end()) {
            // Duplicated node
            // TODO: Update node info and not throw error.
```

[↑ Back to docs](cluster_manager_leader_impl_cpp_docs.md)

### `default`

```
                }
                default: {
                    UnrecoverableError("Non-follower / learner role should be here.");
```

[↑ Back to docs](cluster_manager_leader_impl_cpp_docs.md)

### `diff`

```

    // Check leader WAL and get the diff log
    LOG_TRACE("Leader will get the log diff");
```

[↑ Back to docs](cluster_manager_leader_impl_cpp_docs.md)

### `disconnect`

```
    if (client_iter == reader_client_map_.end()) {
        return Status::NotExistNode(fmt::format("Attempt to disconnect from non-exist node: {}", no...
```

[↑ Back to docs](cluster_manager_leader_impl_cpp_docs.md)

### `distributed`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](cluster_manager_leader_impl_cpp_docs.md)

### `downgrade`

```

    // Check current follower count, if new count is less, leader will downgrade some followers to learner
    follower_limit_ = new_follower_number;
```

[↑ Back to docs](cluster_manager_leader_impl_cpp_docs.md)

### `duration_cast`

```
                                            config_ptr->PeerServerPort(),
                                            std::chrono::duration_cast<std::...
```

[↑ Back to docs](cluster_manager_leader_impl_cpp_docs.md)


## E

### `ErrorCode`

```
            LOG_ERROR(fmt::format("Fail to change {} to the role of ADMIN, error: ", node_name, change_role_task->error_message_));
            status...
```

[↑ Back to docs](cluster_manager_leader_impl_cpp_docs.md)

### `ErrorInit`

```
    if (this_node_.get() != nullptr) {
        return Status::ErrorInit("Init node as leader error: already initialized.");
    }
```

[↑ Back to docs](cluster_manager_leader_impl_cpp_docs.md)

### `Expect`

```
    if (current_node_role_ != NodeRole::kLeader) {
        return Status::InvalidNodeRole("Expect leader node");
    }
```

[↑ Back to docs](cluster_manager_leader_impl_cpp_docs.md)

### `either`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](cluster_manager_leader_impl_cpp_docs.md)

### `else`

```
            other_node_map_.emplace(other_node_name, other_node);
        } else {
            // Duplicated node
```

[↑ Back to docs](cluster_manager_leader_impl_cpp_docs.md)

### `emplace`

```
            // Not find, so add the node
            other_node_map_.emplace(other_node_name, other_node);
        } else {
```

[↑ Back to docs](cluster_manager_leader_impl_cpp_docs.md)

### `emplace_back`

```
        other_node_map_.erase(node_name);
        clients_for_cleanup_.emplace_back(reader_client_map_[node_name]);
        reader_client_map_.erase(n...
```

[↑ Back to docs](cluster_manager_leader_impl_cpp_docs.md)

### `end`

```
        auto iter = other_node_map_.find(other_node_name);
        if (iter != other_node_map_.end()) {
            // Duplicated node
```

[↑ Back to docs](cluster_manager_leader_impl_cpp_docs.md)

### `erase`

```
        std::unique_lock<std::mutex> cluster_lock(cluster_mutex_);
        other_node_map_.erase(node_name);
        clients_for_cleanup_.emplace_back...
```

[↑ Back to docs](cluster_manager_leader_impl_cpp_docs.md)

### `error`

```
    if (this_node_.get() != nullptr) {
        return Status::ErrorInit("Init node as leader error: already initialized.");
    }
```

[↑ Back to docs](cluster_manager_leader_impl_cpp_docs.md)

### `error_code_`

```

        if (change_role_task->error_code_ != 0) {
            Status status = Status::OK();
```

[↑ Back to docs](cluster_manager_leader_impl_cpp_docs.md)

### `error_message_`

```
            Status status = Status::OK();
            LOG_ERROR(fmt::format("Fail to change {} to the role of ADMIN, error: ", node_name, change_role_...
```

[↑ Back to docs](cluster_manager_leader_impl_cpp_docs.md)

### `error_msg`

```
            if (other_node_ip != non_leader_node->node_ip() or other_node_port != non_leader_node->node_port()) {
                std::string error_ms...
```

[↑ Back to docs](cluster_manager_leader_impl_cpp_docs.md)

### `except`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](cluster_manager_leader_impl_cpp_docs.md)

### `exist`

```
            // Duplicated node
            // TODO: If the exist node lost connection, or other malfunction, use new other_node to replace it.
       ...
```

[↑ Back to docs](cluster_manager_leader_impl_cpp_docs.md)

### `express`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](cluster_manager_leader_impl_cpp_docs.md)


## F

### `Fail`

```
            Status status = Status::OK();
            LOG_ERROR(fmt::format("Fail to change {} to the role of ADMIN, error: ", node_name, change_role_...
```

[↑ Back to docs](cluster_manager_leader_impl_cpp_docs.md)

### `Follower`

```
            return Status::InvalidServerAddress(
                fmt::format("Follower or learner peer server address {}: {} are same as leader", this...
```

[↑ Back to docs](cluster_manager_leader_impl_cpp_docs.md)

### `Found`

```
            }
            // Found the node
            switch (other_node->node_status()) {
```

[↑ Back to docs](cluster_manager_leader_impl_cpp_docs.md)

### `false`

```
        if (!hb_running_) {
            // UnInit cluster manager will set hb_running_ false;
            break;
```

[↑ Back to docs](cluster_manager_leader_impl_cpp_docs.md)

### `file`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](cluster_manager_leader_impl_cpp_docs.md)

### `find`

```
        // Add by register
        auto iter = other_node_map_.find(other_node_name);
        if (iter != other_node_map_.end()) {
```

[↑ Back to docs](cluster_manager_leader_impl_cpp_docs.md)

### `first`

```
            followers.emplace_back(node_info_pair.second);
            follower_clients.emplace_back(reader_client_map_[node_info_pair.first]);
      ...
```

[↑ Back to docs](cluster_manager_leader_impl_cpp_docs.md)

### `fmt`

```
                    other_node->set_node_status(NodeStatus::kTimeout);
                    LOG_INFO(fmt::format("Node {} is timeout", node_name));
   ...
```

[↑ Back to docs](cluster_manager_leader_impl_cpp_docs.md)

### `follower`

```
Status ClusterManager::AddNodeInfo(const std::shared_ptr<NodeInfo> &other_node) {
    // Only used by Leader on follower/learner registration.

```

[↑ Back to docs](cluster_manager_leader_impl_cpp_docs.md)

### `follower_clients`

```
        std::vector<std::shared_ptr<NodeInfo>> followers;
        std::vector<std::shared_ptr<PeerClient>> follower_clients;
        std::vector<std::...
```

[↑ Back to docs](cluster_manager_leader_impl_cpp_docs.md)

### `follower_count`

```

        u32 follower_count = 0;
        u32 learner_count = 0;
```

[↑ Back to docs](cluster_manager_leader_impl_cpp_docs.md)

### `follower_limit_`

```
            case NodeRole::kFollower: {
                if (follower_count + 1 == follower_limit_) {
                    return Status::TooManyFollowe...
```

[↑ Back to docs](cluster_manager_leader_impl_cpp_docs.md)

### `follower_name`

```
        for (size_t idx = 0; idx < follower_count; ++idx) {
            const std::string &follower_name = followers[idx]->node_name();
            if...
```

[↑ Back to docs](cluster_manager_leader_impl_cpp_docs.md)

### `followers`

```
        // Get follower and learner node
        std::vector<std::shared_ptr<NodeInfo>> followers;
        std::vector<std::shared_ptr<PeerClient>> fo...
```

[↑ Back to docs](cluster_manager_leader_impl_cpp_docs.md)

### `for`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](cluster_manager_leader_impl_cpp_docs.md)

### `format`

```
                    other_node->set_node_status(NodeStatus::kTimeout);
                    LOG_INFO(fmt::format("Node {} is timeout", node_name));
   ...
```

[↑ Back to docs](cluster_manager_leader_impl_cpp_docs.md)

### `from`

```
    if (client_iter == reader_client_map_.end()) {
        return Status::NotExistNode(fmt::format("Attempt to disconnect from non-exist node: {}", no...
```

[↑ Back to docs](cluster_manager_leader_impl_cpp_docs.md)


## G

### `Get`

```

    NodeRole server_role = InfinityContext::instance().GetServerRole();
    if (server_role != NodeRole::kLeader) {
```

[↑ Back to docs](cluster_manager_leader_impl_cpp_docs.md)

### `GetDiffWalEntryString`

```
    WalManager *wal_manager = storage_ptr->wal_manager();
    std::vector<std::shared_ptr<std::string>> wal_strings = wal_manager->GetDiffWalEntryStri...
```

[↑ Back to docs](cluster_manager_leader_impl_cpp_docs.md)

### `GetFollowerLimit`

```

size_t ClusterManager::GetFollowerLimit() const { return follower_limit_; }

```

[↑ Back to docs](cluster_manager_leader_impl_cpp_docs.md)

### `GetReadersInfo`

```

        Status status = GetReadersInfo(followers, follower_clients, learners, learner_clients);
        if (!status.ok()) {
```

[↑ Back to docs](cluster_manager_leader_impl_cpp_docs.md)

### `GetServerRole`

```

    NodeRole server_role = InfinityContext::instance().GetServerRole();
    if (server_role != NodeRole::kLeader) {
```

[↑ Back to docs](cluster_manager_leader_impl_cpp_docs.md)

### `get`

```
    std::unique_lock<std::mutex> cluster_lock(cluster_mutex_);
    if (this_node_.get() != nullptr) {
        return Status::ErrorInit("Init node as l...
```

[↑ Back to docs](cluster_manager_leader_impl_cpp_docs.md)

### `governing`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](cluster_manager_leader_impl_cpp_docs.md)


## H

### `hb_count`

```
            thrift_node_info.txn_timestamp = other_node->txn_ts();
            thrift_node_info.hb_count = other_node->heartbeat_count();
            ...
```

[↑ Back to docs](cluster_manager_leader_impl_cpp_docs.md)

### `hb_cv_`

```
        std::unique_lock hb_lock(this->hb_mutex_);
        this->hb_cv_.wait_for(hb_lock, hb_interval, [&] { return !this->hb_running_; });
        if...
```

[↑ Back to docs](cluster_manager_leader_impl_cpp_docs.md)

### `hb_interval`

```
    // this_node_ is the leader;
    auto hb_interval = std::chrono::milliseconds(this_node_->heartbeat_interval());
    while (true) {
```

[↑ Back to docs](cluster_manager_leader_impl_cpp_docs.md)

### `hb_lock`

```
    while (true) {
        std::unique_lock hb_lock(this->hb_mutex_);
        this->hb_cv_.wait_for(hb_lock, hb_interval, [&] { return !this->hb_runni...
```

[↑ Back to docs](cluster_manager_leader_impl_cpp_docs.md)

### `hb_mutex_`

```
    while (true) {
        std::unique_lock hb_lock(this->hb_mutex_);
        this->hb_cv_.wait_for(hb_lock, hb_interval, [&] { return !this->hb_runni...
```

[↑ Back to docs](cluster_manager_leader_impl_cpp_docs.md)

### `hb_periodic_thread_`

```
    this_node_->set_heartbeat_interval(1000);
    hb_periodic_thread_ = std::make_shared<std::thread>([this] { this->CheckHeartBeatThread(); });
}
```

[↑ Back to docs](cluster_manager_leader_impl_cpp_docs.md)

### `hb_running_`

```
    }
    hb_running_ = true;
    this_node_->set_heartbeat_interval(1000);
```

[↑ Back to docs](cluster_manager_leader_impl_cpp_docs.md)

### `heartbeat`

```
    hb_running_ = true;
    this_node_->set_heartbeat_interval(1000);
    hb_periodic_thread_ = std::make_shared<std::thread>([this] { this->CheckHear...
```

[↑ Back to docs](cluster_manager_leader_impl_cpp_docs.md)

### `heartbeat_count`

```
                    other_node->set_update_ts(std::chrono::duration_cast<std::chrono::seconds>(time_since_epoch).count());
                    other_n...
```

[↑ Back to docs](cluster_manager_leader_impl_cpp_docs.md)

### `heartbeat_count_increase`

```
                    other_node->set_update_ts(std::chrono::duration_cast<std::chrono::seconds>(time_since_epoch).count());
                    other_n...
```

[↑ Back to docs](cluster_manager_leader_impl_cpp_docs.md)

### `heartbeat_interval`

```
    hb_running_ = true;
    this_node_->set_heartbeat_interval(1000);
    hb_periodic_thread_ = std::make_shared<std::thread>([this] { this->CheckHear...
```

[↑ Back to docs](cluster_manager_leader_impl_cpp_docs.md)

### `here`

```
                default: {
                    UnrecoverableError("Non-follower / learner role should be here.");
                }
```

[↑ Back to docs](cluster_manager_leader_impl_cpp_docs.md)

### `https`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](cluster_manager_leader_impl_cpp_docs.md)


## I

### `Inc`

```
// Copyright(C) 2024 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](cluster_manager_leader_impl_cpp_docs.md)

### `InfiniFlow`

```
// Copyright(C) 2024 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](cluster_manager_leader_impl_cpp_docs.md)

### `InfinityContext`

```

    Config *config_ptr = InfinityContext::instance().config();
    auto now = std::chrono::system_clock::now();
```

[↑ Back to docs](cluster_manager_leader_impl_cpp_docs.md)

### `Init`

```

Status ClusterManager::InitAsLeader(const std::string &node_name) {

```

[↑ Back to docs](cluster_manager_leader_impl_cpp_docs.md)

### `InitAsLeader`

```

Status ClusterManager::InitAsLeader(const std::string &node_name) {

```

[↑ Back to docs](cluster_manager_leader_impl_cpp_docs.md)

### `Invalid`

```
    if (current_node_role_ != NodeRole::kLeader) {
        UnrecoverableError("Invalid node role.");
    }
```

[↑ Back to docs](cluster_manager_leader_impl_cpp_docs.md)

### `InvalidNodeRole`

```
            default: {
                return Status::InvalidNodeRole(fmt::format("Invalid node role: {}", ToString(other_node->node_role())));
      ...
```

[↑ Back to docs](cluster_manager_leader_impl_cpp_docs.md)

### `InvalidNodeStatus`

```
                    std::string error_msg = fmt::format("Invalid node status : {} of node: {}", ToString(other_node_status), other_node_name);
       ...
```

[↑ Back to docs](cluster_manager_leader_impl_cpp_docs.md)

### `InvalidServerAddress`

```
        if (other_node->node_ip() == this_node_->node_ip() and other_node->node_port() == this_node_->node_port()) {
            return Status::Invali...
```

[↑ Back to docs](cluster_manager_leader_impl_cpp_docs.md)

### `i64`

```
                                                 std::vector<infinity_peer_server::NodeInfo> &other_nodes,
                                           ...
```

[↑ Back to docs](cluster_manager_leader_impl_cpp_docs.md)

### `idx`

```
        // Replicate logs to follower
        for (size_t idx = 0; idx < follower_count; ++idx) {
            const std::string &follower_name = follo...
```

[↑ Back to docs](cluster_manager_leader_impl_cpp_docs.md)

### `impl`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](cluster_manager_leader_impl_cpp_docs.md)

### `implied`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](cluster_manager_leader_impl_cpp_docs.md)

### `import`

```

import :cluster_manager;
import :config;
```

[↑ Back to docs](cluster_manager_leader_impl_cpp_docs.md)

### `infinity`

```

module infinity_core:cluster_manager_leader.impl;

```

[↑ Back to docs](cluster_manager_leader_impl_cpp_docs.md)

### `infinity_context`

```
import :config;
import :infinity_context;
import :peer_thrift_client;
```

[↑ Back to docs](cluster_manager_leader_impl_cpp_docs.md)

### `infinity_core`

```

module infinity_core:cluster_manager_leader.impl;

```

[↑ Back to docs](cluster_manager_leader_impl_cpp_docs.md)

### `infinity_peer_server`

```
Status ClusterManager::UpdateNodeInfoByHeartBeat(const std::shared_ptr<NodeInfo> &non_leader_node,
                                                 st...
```

[↑ Back to docs](cluster_manager_leader_impl_cpp_docs.md)

### `info`

```
            // Duplicated node
            // TODO: Update node info and not throw error.
            return Status::DuplicateNode(other_node_name);
```

[↑ Back to docs](cluster_manager_leader_impl_cpp_docs.md)

### `initialized`

```
    if (this_node_.get() != nullptr) {
        return Status::ErrorInit("Init node as leader error: already initialized.");
    }
```

[↑ Back to docs](cluster_manager_leader_impl_cpp_docs.md)

### `insert`

```
                if (status.ok()) {
                    sent_nodes.insert(follower_name);
                }
```

[↑ Back to docs](cluster_manager_leader_impl_cpp_docs.md)

### `instance`

```

    Config *config_ptr = InfinityContext::instance().config();
    auto now = std::chrono::system_clock::now();
```

[↑ Back to docs](cluster_manager_leader_impl_cpp_docs.md)

### `isn`

```
        if (follower_count != follower_clients.size() && learner_count != learner_clients.size()) {
            return Status::UnexpectedError("Node i...
```

[↑ Back to docs](cluster_manager_leader_impl_cpp_docs.md)

### `iter`

```
        // Add by register
        auto iter = other_node_map_.find(other_node_name);
        if (iter != other_node_map_.end()) {
```

[↑ Back to docs](cluster_manager_leader_impl_cpp_docs.md)


## J

### `just`

```
                case NodeStatus::kTimeout: {
                    // just update the timestamp
                    other_node->set_txn_ts(non_leader_no...
```

[↑ Back to docs](cluster_manager_leader_impl_cpp_docs.md)


## K

### `KIND`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](cluster_manager_leader_impl_cpp_docs.md)


## L

### `LICENSE`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](cluster_manager_leader_impl_cpp_docs.md)

### `LOG_ERROR`

```
            Status status = Status::OK();
            LOG_ERROR(fmt::format("Fail to change {} to the role of ADMIN, error: ", node_name, change_role_...
```

[↑ Back to docs](cluster_manager_leader_impl_cpp_docs.md)

### `LOG_INFO`

```
                    other_node->set_node_status(NodeStatus::kTimeout);
                    LOG_INFO(fmt::format("Node {} is timeout", node_name));
   ...
```

[↑ Back to docs](cluster_manager_leader_impl_cpp_docs.md)

### `LOG_TRACE`

```
    // Check leader WAL and get the diff log
    LOG_TRACE("Leader will get the log diff");
    Storage *storage_ptr = InfinityContext::instance().sto...
```

[↑ Back to docs](cluster_manager_leader_impl_cpp_docs.md)

### `Leader`

```

Status ClusterManager::InitAsLeader(const std::string &node_name) {

```

[↑ Back to docs](cluster_manager_leader_impl_cpp_docs.md)

### `License`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](cluster_manager_leader_impl_cpp_docs.md)

### `Licensed`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](cluster_manager_leader_impl_cpp_docs.md)

### `language`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](cluster_manager_leader_impl_cpp_docs.md)

### `larger`

```
    if (new_follower_number > 5) {
        return Status::NotSupport("Attempt to set follower count larger than 5.");
    }
```

[↑ Back to docs](cluster_manager_leader_impl_cpp_docs.md)

### `law`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](cluster_manager_leader_impl_cpp_docs.md)

### `leader`

```

module infinity_core:cluster_manager_leader.impl;

```

[↑ Back to docs](cluster_manager_leader_impl_cpp_docs.md)

### `leader_term`

```
                                                 std::vector<infinity_peer_server::NodeInfo> &other_nodes,
                                           ...
```

[↑ Back to docs](cluster_manager_leader_impl_cpp_docs.md)

### `learner`

```
Status ClusterManager::AddNodeInfo(const std::shared_ptr<NodeInfo> &other_node) {
    // Only used by Leader on follower/learner registration.

```

[↑ Back to docs](cluster_manager_leader_impl_cpp_docs.md)

### `learner_clients`

```
        std::vector<std::shared_ptr<NodeInfo>> learners;
        std::vector<std::shared_ptr<PeerClient>> learner_clients;

```

[↑ Back to docs](cluster_manager_leader_impl_cpp_docs.md)

### `learner_count`

```
        u32 follower_count = 0;
        u32 learner_count = 0;
        for (auto &other_node_pair : other_node_map_) {
```

[↑ Back to docs](cluster_manager_leader_impl_cpp_docs.md)

### `learner_name`

```
        for (size_t idx = 0; idx < learner_count; ++idx) {
            const std::string &learner_name = learners[idx]->node_name();
            if (!...
```

[↑ Back to docs](cluster_manager_leader_impl_cpp_docs.md)

### `learners`

```
        std::vector<std::shared_ptr<PeerClient>> follower_clients;
        std::vector<std::shared_ptr<NodeInfo>> learners;
        std::vector<std::s...
```

[↑ Back to docs](cluster_manager_leader_impl_cpp_docs.md)

### `less`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](cluster_manager_leader_impl_cpp_docs.md)

### `licenses`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](cluster_manager_leader_impl_cpp_docs.md)

### `limit`

```
// See the License for the specific language governing permissions and
// limitations under the License.

```

[↑ Back to docs](cluster_manager_leader_impl_cpp_docs.md)

### `limitations`

```
// See the License for the specific language governing permissions and
// limitations under the License.

```

[↑ Back to docs](cluster_manager_leader_impl_cpp_docs.md)

### `log`

```

    Status log_sending_status = SyncLogsOnRegistration(other_node, client_to_follower);
    if (log_sending_status.ok()) {
```

[↑ Back to docs](cluster_manager_leader_impl_cpp_docs.md)

### `log_sending_status`

```

    Status log_sending_status = SyncLogsOnRegistration(other_node, client_to_follower);
    if (log_sending_status.ok()) {
```

[↑ Back to docs](cluster_manager_leader_impl_cpp_docs.md)

### `log_string`

```

void ClusterManager::PrepareLogs(const std::shared_ptr<std::string> &log_string) { logs_to_sync_.emplace_back(log_string); }

```

[↑ Back to docs](cluster_manager_leader_impl_cpp_docs.md)

### `logs`

```
    std::string non_leader_node_name = non_leader_node->node_name();
    LOG_TRACE(fmt::format("Leader will send the diff logs count: {} to {} synchro...
```

[↑ Back to docs](cluster_manager_leader_impl_cpp_docs.md)

### `logs_to_sync_`

```

void ClusterManager::PrepareLogs(const std::shared_ptr<std::string> &log_string) { logs_to_sync_.emplace_back(log_string); }

```

[↑ Back to docs](cluster_manager_leader_impl_cpp_docs.md)

### `lost`

```
            // Duplicated node
            // TODO: If the exist node lost connection, or other malfunction, use new other_node to replace it.
       ...
```

[↑ Back to docs](cluster_manager_leader_impl_cpp_docs.md)


## M

### `make_shared`

```

    this_node_ = std::make_shared<NodeInfo>(NodeRole::kLeader,
                                            NodeStatus::kAlive,
```

[↑ Back to docs](cluster_manager_leader_impl_cpp_docs.md)

### `make_unique`

```
            status.code_ = static_cast<ErrorCode>(change_role_task->error_code_);
            status.msg_ = std::make_unique<std::string>(change_role_...
```

[↑ Back to docs](cluster_manager_leader_impl_cpp_docs.md)

### `malfunction`

```
            // Duplicated node
            // TODO: If the exist node lost connection, or other malfunction, use new other_node to replace it.
       ...
```

[↑ Back to docs](cluster_manager_leader_impl_cpp_docs.md)

### `manager`

```

module infinity_core:cluster_manager_leader.impl;

```

[↑ Back to docs](cluster_manager_leader_impl_cpp_docs.md)

### `match`

```
        if (follower_count != follower_clients.size() && learner_count != learner_clients.size()) {
            return Status::UnexpectedError("Node i...
```

[↑ Back to docs](cluster_manager_leader_impl_cpp_docs.md)

### `max`

```
            case NodeRole::kLearner: {
                if (learner_count + 1 == std::numeric_limits<u8>::max()) {
                    return Status::T...
```

[↑ Back to docs](cluster_manager_leader_impl_cpp_docs.md)

### `may`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](cluster_manager_leader_impl_cpp_docs.md)

### `message`

```
            Status status = Status::OK();
            LOG_ERROR(fmt::format("Fail to change {} to the role of ADMIN, error: ", node_name, change_role_...
```

[↑ Back to docs](cluster_manager_leader_impl_cpp_docs.md)

### `milliseconds`

```
    // this_node_ is the leader;
    auto hb_interval = std::chrono::milliseconds(this_node_->heartbeat_interval());
    while (true) {
```

[↑ Back to docs](cluster_manager_leader_impl_cpp_docs.md)

### `mode`

```
    if (server_role != NodeRole::kLeader) {
        return Status::InvalidNodeRole(fmt::format("Can't remove node in {} mode", ToString(server_role)))...
```

[↑ Back to docs](cluster_manager_leader_impl_cpp_docs.md)

### `module`

```

module infinity_core:cluster_manager_leader.impl;

```

[↑ Back to docs](cluster_manager_leader_impl_cpp_docs.md)

### `msg_`

```
            status.code_ = static_cast<ErrorCode>(change_role_task->error_code_);
            status.msg_ = std::make_unique<std::string>(change_role_...
```

[↑ Back to docs](cluster_manager_leader_impl_cpp_docs.md)

### `mutex`

```

    std::unique_lock<std::mutex> cluster_lock(cluster_mutex_);
    if (this_node_.get() != nullptr) {
```

[↑ Back to docs](cluster_manager_leader_impl_cpp_docs.md)


## N

### `Node`

```

    this_node_ = std::make_shared<NodeInfo>(NodeRole::kLeader,
                                            NodeStatus::kAlive,
```

[↑ Back to docs](cluster_manager_leader_impl_cpp_docs.md)

### `NodeInfo`

```

    this_node_ = std::make_shared<NodeInfo>(NodeRole::kLeader,
                                            NodeStatus::kAlive,
```

[↑ Back to docs](cluster_manager_leader_impl_cpp_docs.md)

### `NodeInfoUpdated`

```
                sender_status = infinity_peer_server::NodeStatus::type::kTimeout;
                return Status::NodeInfoUpdated(ToString(other_node->...
```

[↑ Back to docs](cluster_manager_leader_impl_cpp_docs.md)

### `NodeRole`

```

    this_node_ = std::make_shared<NodeInfo>(NodeRole::kLeader,
                                            NodeStatus::kAlive,
```

[↑ Back to docs](cluster_manager_leader_impl_cpp_docs.md)

### `NodeStatus`

```
    this_node_ = std::make_shared<NodeInfo>(NodeRole::kLeader,
                                            NodeStatus::kAlive,
                       ...
```

[↑ Back to docs](cluster_manager_leader_impl_cpp_docs.md)

### `NodeType`

```
                case NodeRole::kLeader: {
                    thrift_node_info.node_type = infinity_peer_server::NodeType::kLeader;
                  ...
```

[↑ Back to docs](cluster_manager_leader_impl_cpp_docs.md)

### `Non`

```
        if (current_node_role_ != NodeRole::kLeader) {
            UnrecoverableError("Non-leader role can't add other node.");
        }
```

[↑ Back to docs](cluster_manager_leader_impl_cpp_docs.md)

### `Not`

```
        if (iter == other_node_map_.end()) {
            // Not find, so add the node
            other_node_map_.emplace(other_node_name, other_node)...
```

[↑ Back to docs](cluster_manager_leader_impl_cpp_docs.md)

### `NotExistNode`

```
        } else {
            return Status::NotExistNode(node_name);
        }
```

[↑ Back to docs](cluster_manager_leader_impl_cpp_docs.md)

### `NotRegistered`

```
        sender_status = infinity_peer_server::NodeStatus::type::kLostConnection;
        return Status::NotRegistered(non_leader_node->node_name());
 ...
```

[↑ Back to docs](cluster_manager_leader_impl_cpp_docs.md)

### `NotSupport`

```
    if (new_follower_number > 5) {
        return Status::NotSupport("Attempt to set follower count larger than 5.");
    }
```

[↑ Back to docs](cluster_manager_leader_impl_cpp_docs.md)

### `namespace`

```

namespace infinity {

```

[↑ Back to docs](cluster_manager_leader_impl_cpp_docs.md)

### `new`

```
            // Duplicated node
            // TODO: If the exist node lost connection, or other malfunction, use new other_node to replace it.
       ...
```

[↑ Back to docs](cluster_manager_leader_impl_cpp_docs.md)

### `new_follower_number`

```

Status ClusterManager::SetFollowerNumber(size_t new_follower_number) {
    if (new_follower_number > 5) {
```

[↑ Back to docs](cluster_manager_leader_impl_cpp_docs.md)

### `node`

```

Status ClusterManager::InitAsLeader(const std::string &node_name) {

```

[↑ Back to docs](cluster_manager_leader_impl_cpp_docs.md)

### `node_info`

```
        if (node_iter != other_node_map_.end()) {
            NodeInfo &node_info = *node_iter->second;
            old_status = node_info.node_status...
```

[↑ Back to docs](cluster_manager_leader_impl_cpp_docs.md)

### `node_info_pair`

```
    bool non_leader_node_found{false};
    for (const auto &node_info_pair : other_node_map_) {
        NodeInfo *other_node = node_info_pair.second.g...
```

[↑ Back to docs](cluster_manager_leader_impl_cpp_docs.md)

### `node_ip`

```

        if (other_node->node_ip() == this_node_->node_ip() and other_node->node_port() == this_node_->node_port()) {
            return Status::Inval...
```

[↑ Back to docs](cluster_manager_leader_impl_cpp_docs.md)

### `node_iter`

```
        std::unique_lock<std::mutex> cluster_lock(cluster_mutex_);
        auto node_iter = other_node_map_.find(node_name);
        if (node_iter != ...
```

[↑ Back to docs](cluster_manager_leader_impl_cpp_docs.md)

### `node_name`

```

Status ClusterManager::InitAsLeader(const std::string &node_name) {

```

[↑ Back to docs](cluster_manager_leader_impl_cpp_docs.md)

### `node_port`

```

        if (other_node->node_ip() == this_node_->node_ip() and other_node->node_port() == this_node_->node_port()) {
            return Status::Inval...
```

[↑ Back to docs](cluster_manager_leader_impl_cpp_docs.md)

### `node_role`

```

    current_node_role_ = NodeRole::kLeader;
    return Status::OK();
```

[↑ Back to docs](cluster_manager_leader_impl_cpp_docs.md)

### `node_status`

```
        for (auto &[node_name, other_node] : other_node_map_) {
            NodeStatus other_node_status = other_node->node_status();
            if (...
```

[↑ Back to docs](cluster_manager_leader_impl_cpp_docs.md)

### `node_type`

```
                case NodeRole::kLeader: {
                    thrift_node_info.node_type = infinity_peer_server::NodeType::kLeader;
                  ...
```

[↑ Back to docs](cluster_manager_leader_impl_cpp_docs.md)

### `non`

```
    if (iter == other_node_map_.end()) {
        return Status::NotExistNode(fmt::format("Attempt to remove non-exist node: {}", node_name));
    } el...
```

[↑ Back to docs](cluster_manager_leader_impl_cpp_docs.md)

### `non_leader_node`

```

Status ClusterManager::UpdateNodeInfoByHeartBeat(const std::shared_ptr<NodeInfo> &non_leader_node,
                                                 s...
```

[↑ Back to docs](cluster_manager_leader_impl_cpp_docs.md)

### `non_leader_node_found`

```
    leader_term = this_node_->leader_term();
    bool non_leader_node_found{false};
    for (const auto &node_info_pair : other_node_map_) {
```

[↑ Back to docs](cluster_manager_leader_impl_cpp_docs.md)

### `non_leader_node_name`

```
    // Leader will send the WALs
    std::string non_leader_node_name = non_leader_node->node_name();
    LOG_TRACE(fmt::format("Leader will send the ...
```

[↑ Back to docs](cluster_manager_leader_impl_cpp_docs.md)

### `not`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](cluster_manager_leader_impl_cpp_docs.md)

### `now`

```
    Config *config_ptr = InfinityContext::instance().config();
    auto now = std::chrono::system_clock::now();
    auto time_since_epoch = now.time_s...
```

[↑ Back to docs](cluster_manager_leader_impl_cpp_docs.md)

### `nullptr`

```
    std::unique_lock<std::mutex> cluster_lock(cluster_mutex_);
    if (this_node_.get() != nullptr) {
        return Status::ErrorInit("Init node as l...
```

[↑ Back to docs](cluster_manager_leader_impl_cpp_docs.md)

### `numeric_limits`

```
            case NodeRole::kLearner: {
                if (learner_count + 1 == std::numeric_limits<u8>::max()) {
                    return Status::T...
```

[↑ Back to docs](cluster_manager_leader_impl_cpp_docs.md)


## O

### `Only`

```
Status ClusterManager::AddNodeInfo(const std::shared_ptr<NodeInfo> &other_node) {
    // Only used by Leader on follower/learner registration.

```

[↑ Back to docs](cluster_manager_leader_impl_cpp_docs.md)

### `obtain`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](cluster_manager_leader_impl_cpp_docs.md)

### `old_status`

```
    std::shared_ptr<PeerClient> client_{nullptr};
    NodeStatus old_status = NodeStatus::kInvalid;
    {
```

[↑ Back to docs](cluster_manager_leader_impl_cpp_docs.md)

### `on_register`

```
                                bool synchronize,
                                bool on_register) {
    std::shared_ptr<SyncLogTask> sync_log_task =...
```

[↑ Back to docs](cluster_manager_leader_impl_cpp_docs.md)

### `org`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](cluster_manager_leader_impl_cpp_docs.md)

### `other`

```
        std::unique_lock cluster_lock(cluster_mutex_);
        for (auto &[node_name, other_node] : other_node_map_) {
            NodeStatus other_no...
```

[↑ Back to docs](cluster_manager_leader_impl_cpp_docs.md)

### `other_node`

```
        std::unique_lock cluster_lock(cluster_mutex_);
        for (auto &[node_name, other_node] : other_node_map_) {
            NodeStatus other_no...
```

[↑ Back to docs](cluster_manager_leader_impl_cpp_docs.md)

### `other_node_ip`

```
        std::string other_node_name = other_node->node_name();
        std::string other_node_ip = other_node->node_ip();
        i64 other_node_port ...
```

[↑ Back to docs](cluster_manager_leader_impl_cpp_docs.md)

### `other_node_map_`

```
        std::unique_lock cluster_lock(cluster_mutex_);
        for (auto &[node_name, other_node] : other_node_map_) {
            NodeStatus other_no...
```

[↑ Back to docs](cluster_manager_leader_impl_cpp_docs.md)

### `other_node_name`

```

    std::string other_node_name = other_node->node_name();
    {
```

[↑ Back to docs](cluster_manager_leader_impl_cpp_docs.md)

### `other_node_pair`

```
        u32 learner_count = 0;
        for (auto &other_node_pair : other_node_map_) {
            switch (other_node_pair.second->node_role()) {
```

[↑ Back to docs](cluster_manager_leader_impl_cpp_docs.md)

### `other_node_port`

```
        std::string other_node_ip = other_node->node_ip();
        i64 other_node_port = other_node->node_port();
        if (other_node_name == non_l...
```

[↑ Back to docs](cluster_manager_leader_impl_cpp_docs.md)

### `other_node_role`

```
            thrift_node_info.hb_count = other_node->heartbeat_count();
            NodeRole other_node_role = other_node->node_role();
            swi...
```

[↑ Back to docs](cluster_manager_leader_impl_cpp_docs.md)

### `other_node_status`

```
        for (auto &[node_name, other_node] : other_node_map_) {
            NodeStatus other_node_status = other_node->node_status();
            if (...
```

[↑ Back to docs](cluster_manager_leader_impl_cpp_docs.md)

### `other_node_update_ts`

```
            if (other_node_status == NodeStatus::kAlive) {
                u64 other_node_update_ts = other_node->update_ts();
                u64 thi...
```

[↑ Back to docs](cluster_manager_leader_impl_cpp_docs.md)

### `other_nodes`

```
Status ClusterManager::UpdateNodeInfoByHeartBeat(const std::shared_ptr<NodeInfo> &non_leader_node,
                                                 st...
```

[↑ Back to docs](cluster_manager_leader_impl_cpp_docs.md)


## P

### `PeerClient`

```

    std::shared_ptr<PeerClient> client_{nullptr};
    NodeStatus old_status = NodeStatus::kInvalid;
```

[↑ Back to docs](cluster_manager_leader_impl_cpp_docs.md)

### `PeerServerIP`

```
                                            node_name,
                                            config_ptr->PeerServerIP(),
                       ...
```

[↑ Back to docs](cluster_manager_leader_impl_cpp_docs.md)

### `PeerServerPort`

```
                                            config_ptr->PeerServerIP(),
                                            config_ptr->PeerServerPort(),
    ...
```

[↑ Back to docs](cluster_manager_leader_impl_cpp_docs.md)

### `PrepareLogs`

```

void ClusterManager::PrepareLogs(const std::shared_ptr<std::string> &log_string) { logs_to_sync_.emplace_back(log_string); }

```

[↑ Back to docs](cluster_manager_leader_impl_cpp_docs.md)

### `peer`

```
import :infinity_context;
import :peer_thrift_client;

```

[↑ Back to docs](cluster_manager_leader_impl_cpp_docs.md)

### `peer_client`

```

Status ClusterManager::SyncLogsOnRegistration(const std::shared_ptr<NodeInfo> &non_leader_node, const std::shared_ptr<PeerClient> &peer_client) {
   ...
```

[↑ Back to docs](cluster_manager_leader_impl_cpp_docs.md)

### `peer_thrift_client`

```
import :infinity_context;
import :peer_thrift_client;

```

[↑ Back to docs](cluster_manager_leader_impl_cpp_docs.md)

### `permissions`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](cluster_manager_leader_impl_cpp_docs.md)

### `phase`

```
Status ClusterManager::SyncLogsOnRegistration(const std::shared_ptr<NodeInfo> &non_leader_node, const std::shared_ptr<PeerClient> &peer_client) {
    ...
```

[↑ Back to docs](cluster_manager_leader_impl_cpp_docs.md)

### `port`

```

import :cluster_manager;
import :config;
```

[↑ Back to docs](cluster_manager_leader_impl_cpp_docs.md)


## R

### `RemoveNodeInfo`

```

Status ClusterManager::RemoveNodeInfo(const std::string &node_name) {
    // Used by leader to remove node
```

[↑ Back to docs](cluster_manager_leader_impl_cpp_docs.md)

### `Replicate`

```

        // Replicate logs to follower
        for (size_t idx = 0; idx < follower_count; ++idx) {
```

[↑ Back to docs](cluster_manager_leader_impl_cpp_docs.md)

### `reader_client_map_`

```

        reader_client_map_.emplace(other_node_name, client_to_follower);
    }
```

[↑ Back to docs](cluster_manager_leader_impl_cpp_docs.md)

### `receive`

```
                case NodeStatus::kLostConnection: {
                    LOG_ERROR(fmt::format("Node {} from {}:{} can't connected, but still can recei...
```

[↑ Back to docs](cluster_manager_leader_impl_cpp_docs.md)

### `register`

```

        // Add by register
        auto iter = other_node_map_.find(other_node_name);
```

[↑ Back to docs](cluster_manager_leader_impl_cpp_docs.md)

### `registration`

```
Status ClusterManager::AddNodeInfo(const std::shared_ptr<NodeInfo> &other_node) {
    // Only used by Leader on follower/learner registration.

```

[↑ Back to docs](cluster_manager_leader_impl_cpp_docs.md)

### `remove`

```
Status ClusterManager::RemoveNodeInfo(const std::string &node_name) {
    // Used by leader to remove node
    if (node_name == this_node_->node_name(...
```

[↑ Back to docs](cluster_manager_leader_impl_cpp_docs.md)

### `replace`

```
            // Duplicated node
            // TODO: If the exist node lost connection, or other malfunction, use new other_node to replace it.
       ...
```

[↑ Back to docs](cluster_manager_leader_impl_cpp_docs.md)

### `required`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](cluster_manager_leader_impl_cpp_docs.md)

### `reserve`

```
// Copyright(C) 2024 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](cluster_manager_leader_impl_cpp_docs.md)

### `reserved`

```
// Copyright(C) 2024 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](cluster_manager_leader_impl_cpp_docs.md)

### `return`

```
    if (this_node_.get() != nullptr) {
        return Status::ErrorInit("Init node as leader error: already initialized.");
    }
```

[↑ Back to docs](cluster_manager_leader_impl_cpp_docs.md)

### `rights`

```
// Copyright(C) 2024 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](cluster_manager_leader_impl_cpp_docs.md)

### `role`

```

    current_node_role_ = NodeRole::kLeader;
    return Status::OK();
```

[↑ Back to docs](cluster_manager_leader_impl_cpp_docs.md)


## S

### `See`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](cluster_manager_leader_impl_cpp_docs.md)

### `Send`

```
        std::shared_ptr<ChangeRoleTask> change_role_task = std::make_shared<ChangeRoleTask>(node_name, "admin");
        client_->Send(change_role_tas...
```

[↑ Back to docs](cluster_manager_leader_impl_cpp_docs.md)

### `SendLogs`

```
    LOG_TRACE(fmt::format("Leader will send the diff logs count: {} to {} synchronously", wal_strings.size(), non_leader_node_name));
    return SendL...
```

[↑ Back to docs](cluster_manager_leader_impl_cpp_docs.md)

### `SetFollowerNumber`

```

Status ClusterManager::SetFollowerNumber(size_t new_follower_number) {
    if (new_follower_number > 5) {
```

[↑ Back to docs](cluster_manager_leader_impl_cpp_docs.md)

### `Status`

```

Status ClusterManager::InitAsLeader(const std::string &node_name) {

```

[↑ Back to docs](cluster_manager_leader_impl_cpp_docs.md)

### `Storage`

```
    LOG_TRACE("Leader will get the log diff");
    Storage *storage_ptr = InfinityContext::instance().storage();
    WalManager *wal_manager = storage...
```

[↑ Back to docs](cluster_manager_leader_impl_cpp_docs.md)

### `Sync`

```

    Status log_sending_status = SyncLogsOnRegistration(other_node, client_to_follower);
    if (log_sending_status.ok()) {
```

[↑ Back to docs](cluster_manager_leader_impl_cpp_docs.md)

### `SyncLogTask`

```
                                bool on_register) {
    std::shared_ptr<SyncLogTask> sync_log_task = std::make_shared<SyncLogTask>(node_name, logs, on...
```

[↑ Back to docs](cluster_manager_leader_impl_cpp_docs.md)

### `SyncLogs`

```

    Status log_sending_status = SyncLogsOnRegistration(other_node, client_to_follower);
    if (log_sending_status.ok()) {
```

[↑ Back to docs](cluster_manager_leader_impl_cpp_docs.md)

### `SyncLogsOnRegistration`

```

    Status log_sending_status = SyncLogsOnRegistration(other_node, client_to_follower);
    if (log_sending_status.ok()) {
```

[↑ Back to docs](cluster_manager_leader_impl_cpp_docs.md)

### `same`

```
            return Status::InvalidServerAddress(
                fmt::format("Follower or learner peer server address {}: {} are same as leader", this...
```

[↑ Back to docs](cluster_manager_leader_impl_cpp_docs.md)

### `second`

```
                                            config_ptr->PeerServerPort(),
                                            std::chrono::duration_cast<std::...
```

[↑ Back to docs](cluster_manager_leader_impl_cpp_docs.md)

### `seconds`

```
                                            config_ptr->PeerServerPort(),
                                            std::chrono::duration_cast<std::...
```

[↑ Back to docs](cluster_manager_leader_impl_cpp_docs.md)

### `send`

```

    Status log_sending_status = SyncLogsOnRegistration(other_node, client_to_follower);
    if (log_sending_status.ok()) {
```

[↑ Back to docs](cluster_manager_leader_impl_cpp_docs.md)

### `sender_status`

```
                                                 i64 &leader_term,
                                                 infinity_peer_server::NodeStatus::...
```

[↑ Back to docs](cluster_manager_leader_impl_cpp_docs.md)

### `sent_nodes`

```
    LOG_TRACE("Sync logs to follower and async logs to learner");
    std::set<std::string> sent_nodes;
    while (true) {
```

[↑ Back to docs](cluster_manager_leader_impl_cpp_docs.md)

### `server`

```
            return Status::InvalidServerAddress(
                fmt::format("Follower or learner peer server address {}: {} are same as leader", this...
```

[↑ Back to docs](cluster_manager_leader_impl_cpp_docs.md)

### `server_role`

```

    NodeRole server_role = InfinityContext::instance().GetServerRole();
    if (server_role != NodeRole::kLeader) {
```

[↑ Back to docs](cluster_manager_leader_impl_cpp_docs.md)

### `set`

```
    hb_running_ = true;
    this_node_->set_heartbeat_interval(1000);
    hb_periodic_thread_ = std::make_shared<std::thread>([this] { this->CheckHear...
```

[↑ Back to docs](cluster_manager_leader_impl_cpp_docs.md)

### `set_heartbeat_interval`

```
    hb_running_ = true;
    this_node_->set_heartbeat_interval(1000);
    hb_periodic_thread_ = std::make_shared<std::thread>([this] { this->CheckHear...
```

[↑ Back to docs](cluster_manager_leader_impl_cpp_docs.md)

### `set_node_status`

```
                if (other_node_update_ts + 4 < this_node_update_ts) {
                    other_node->set_node_status(NodeStatus::kTimeout);
         ...
```

[↑ Back to docs](cluster_manager_leader_impl_cpp_docs.md)

### `set_txn_ts`

```
                    // just update the timestamp
                    other_node->set_txn_ts(non_leader_node->txn_ts());
                    auto now =...
```

[↑ Back to docs](cluster_manager_leader_impl_cpp_docs.md)

### `set_update_ts`

```
        auto time_since_epoch = now.time_since_epoch();
        this_node_->set_update_ts(std::chrono::duration_cast<std::chrono::seconds>(time_since_...
```

[↑ Back to docs](cluster_manager_leader_impl_cpp_docs.md)

### `shared_ptr`

```

Status ClusterManager::AddNodeInfo(const std::shared_ptr<NodeInfo> &other_node) {
    // Only used by Leader on follower/learner registration.
```

[↑ Back to docs](cluster_manager_leader_impl_cpp_docs.md)

### `should`

```
                default: {
                    UnrecoverableError("Non-follower / learner role should be here.");
                }
```

[↑ Back to docs](cluster_manager_leader_impl_cpp_docs.md)

### `size`

```

    other_nodes.reserve(other_node_map_.size());
    leader_term = this_node_->leader_term();
```

[↑ Back to docs](cluster_manager_leader_impl_cpp_docs.md)

### `size_t`

```

        size_t follower_count = followers.size();
        size_t learner_count = learners.size();
```

[↑ Back to docs](cluster_manager_leader_impl_cpp_docs.md)

### `software`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](cluster_manager_leader_impl_cpp_docs.md)

### `some`

```

    // Check current follower count, if new count is less, leader will downgrade some followers to learner
    follower_limit_ = new_follower_number;
```

[↑ Back to docs](cluster_manager_leader_impl_cpp_docs.md)

### `specific`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](cluster_manager_leader_impl_cpp_docs.md)

### `static_cast`

```
            LOG_ERROR(fmt::format("Fail to change {} to the role of ADMIN, error: ", node_name, change_role_task->error_message_));
            status...
```

[↑ Back to docs](cluster_manager_leader_impl_cpp_docs.md)

### `status`

```
        for (auto &[node_name, other_node] : other_node_map_) {
            NodeStatus other_node_status = other_node->node_status();
            if (...
```

[↑ Back to docs](cluster_manager_leader_impl_cpp_docs.md)

### `std`

```

import std;
import third_party;
```

[↑ Back to docs](cluster_manager_leader_impl_cpp_docs.md)

### `still`

```
                case NodeStatus::kLostConnection: {
                    LOG_ERROR(fmt::format("Node {} from {}:{} can't connected, but still can recei...
```

[↑ Back to docs](cluster_manager_leader_impl_cpp_docs.md)

### `storage`

```
    LOG_TRACE("Leader will get the log diff");
    Storage *storage_ptr = InfinityContext::instance().storage();
    WalManager *wal_manager = storage...
```

[↑ Back to docs](cluster_manager_leader_impl_cpp_docs.md)

### `storage_ptr`

```
    LOG_TRACE("Leader will get the log diff");
    Storage *storage_ptr = InfinityContext::instance().storage();
    WalManager *wal_manager = storage...
```

[↑ Back to docs](cluster_manager_leader_impl_cpp_docs.md)

### `string`

```

Status ClusterManager::InitAsLeader(const std::string &node_name) {

```

[↑ Back to docs](cluster_manager_leader_impl_cpp_docs.md)

### `switch`

```
        for (auto &other_node_pair : other_node_map_) {
            switch (other_node_pair.second->node_role()) {
                case NodeRole::kFol...
```

[↑ Back to docs](cluster_manager_leader_impl_cpp_docs.md)

### `sync_log_task`

```
                                bool on_register) {
    std::shared_ptr<SyncLogTask> sync_log_task = std::make_shared<SyncLogTask>(node_name, logs, on...
```

[↑ Back to docs](cluster_manager_leader_impl_cpp_docs.md)

### `synchronize`

```
                                const std::vector<std::shared_ptr<std::string>> &logs,
                                bool synchronize,
             ...
```

[↑ Back to docs](cluster_manager_leader_impl_cpp_docs.md)

### `synchronously`

```
    std::string non_leader_node_name = non_leader_node->node_name();
    LOG_TRACE(fmt::format("Leader will send the diff logs count: {} to {} synchro...
```

[↑ Back to docs](cluster_manager_leader_impl_cpp_docs.md)

### `system_clock`

```
    Config *config_ptr = InfinityContext::instance().config();
    auto now = std::chrono::system_clock::now();
    auto time_since_epoch = now.time_s...
```

[↑ Back to docs](cluster_manager_leader_impl_cpp_docs.md)


## T

### `TODO`

```
            // Duplicated node
            // TODO: Update node info and not throw error.
            return Status::DuplicateNode(other_node_name);
```

[↑ Back to docs](cluster_manager_leader_impl_cpp_docs.md)

### `ToString`

```
            default: {
                return Status::InvalidNodeRole(fmt::format("Invalid node role: {}", ToString(other_node->node_role())));
      ...
```

[↑ Back to docs](cluster_manager_leader_impl_cpp_docs.md)

### `TooManyFollower`

```
                if (follower_count + 1 == follower_limit_) {
                    return Status::TooManyFollower(follower_limit_);
                }
```

[↑ Back to docs](cluster_manager_leader_impl_cpp_docs.md)

### `TooManyLearner`

```
                if (learner_count + 1 == std::numeric_limits<u8>::max()) {
                    return Status::TooManyLearner();
                }
```

[↑ Back to docs](cluster_manager_leader_impl_cpp_docs.md)

### `than`

```
    if (new_follower_number > 5) {
        return Status::NotSupport("Attempt to set follower count larger than 5.");
    }
```

[↑ Back to docs](cluster_manager_leader_impl_cpp_docs.md)

### `the`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](cluster_manager_leader_impl_cpp_docs.md)

### `third_party`

```
import std;
import third_party;

```

[↑ Back to docs](cluster_manager_leader_impl_cpp_docs.md)

### `this`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](cluster_manager_leader_impl_cpp_docs.md)

### `this_node_`

```
    std::unique_lock<std::mutex> cluster_lock(cluster_mutex_);
    if (this_node_.get() != nullptr) {
        return Status::ErrorInit("Init node as l...
```

[↑ Back to docs](cluster_manager_leader_impl_cpp_docs.md)

### `this_node_hb_interval`

```
                u64 this_node_update_ts = this_node_->update_ts();
                //                u64 this_node_hb_interval = this_node_->heartbeat...
```

[↑ Back to docs](cluster_manager_leader_impl_cpp_docs.md)

### `this_node_update_ts`

```
                u64 other_node_update_ts = other_node->update_ts();
                u64 this_node_update_ts = this_node_->update_ts();
               ...
```

[↑ Back to docs](cluster_manager_leader_impl_cpp_docs.md)

### `thread`

```
    this_node_->set_heartbeat_interval(1000);
    hb_periodic_thread_ = std::make_shared<std::thread>([this] { this->CheckHeartBeatThread(); });
}
```

[↑ Back to docs](cluster_manager_leader_impl_cpp_docs.md)

### `thrift_node_info`

```
        } else {
            infinity_peer_server::NodeInfo thrift_node_info;
            thrift_node_info.node_name = other_node_name;
```

[↑ Back to docs](cluster_manager_leader_impl_cpp_docs.md)

### `throw`

```
            // Duplicated node
            // TODO: Update node info and not throw error.
            return Status::DuplicateNode(other_node_name);
```

[↑ Back to docs](cluster_manager_leader_impl_cpp_docs.md)

### `time_since_epoch`

```
    auto now = std::chrono::system_clock::now();
    auto time_since_epoch = now.time_since_epoch();

```

[↑ Back to docs](cluster_manager_leader_impl_cpp_docs.md)

### `timeout`

```
                    other_node->set_node_status(NodeStatus::kTimeout);
                    LOG_INFO(fmt::format("Node {} is timeout", node_name));
   ...
```

[↑ Back to docs](cluster_manager_leader_impl_cpp_docs.md)

### `timestamp`

```
                case NodeStatus::kTimeout: {
                    // just update the timestamp
                    other_node->set_txn_ts(non_leader_no...
```

[↑ Back to docs](cluster_manager_leader_impl_cpp_docs.md)

### `true`

```
    }
    hb_running_ = true;
    this_node_->set_heartbeat_interval(1000);
```

[↑ Back to docs](cluster_manager_leader_impl_cpp_docs.md)

### `txn_timestamp`

```
            thrift_node_info.node_port = other_node_port;
            thrift_node_info.txn_timestamp = other_node->txn_ts();
            thrift_node_i...
```

[↑ Back to docs](cluster_manager_leader_impl_cpp_docs.md)

### `txn_ts`

```
                    // just update the timestamp
                    other_node->set_txn_ts(non_leader_node->txn_ts());
                    auto now =...
```

[↑ Back to docs](cluster_manager_leader_impl_cpp_docs.md)

### `type`

```
                                                 i64 &leader_term,
                                                 infinity_peer_server::NodeStatus::...
```

[↑ Back to docs](cluster_manager_leader_impl_cpp_docs.md)


## U

### `UnInit`

```
        if (!hb_running_) {
            // UnInit cluster manager will set hb_running_ false;
            break;
```

[↑ Back to docs](cluster_manager_leader_impl_cpp_docs.md)

### `UnexpectedError`

```
        if (follower_count != follower_clients.size() && learner_count != learner_clients.size()) {
            return Status::UnexpectedError("Node i...
```

[↑ Back to docs](cluster_manager_leader_impl_cpp_docs.md)

### `Unless`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](cluster_manager_leader_impl_cpp_docs.md)

### `UnrecoverableError`

```
    if (current_node_role_ != NodeRole::kLeader) {
        UnrecoverableError("Invalid node role.");
    }
```

[↑ Back to docs](cluster_manager_leader_impl_cpp_docs.md)

### `Update`

```
            // Duplicated node
            // TODO: Update node info and not throw error.
            return Status::DuplicateNode(other_node_name);
```

[↑ Back to docs](cluster_manager_leader_impl_cpp_docs.md)

### `UpdateNodeByLeader`

```

Status ClusterManager::UpdateNodeByLeader(const std::string &node_name, UpdateNodeOp update_node_op) {
    // Only used in leader mode.
```

[↑ Back to docs](cluster_manager_leader_impl_cpp_docs.md)

### `UpdateNodeInfoByHeartBeat`

```

Status ClusterManager::UpdateNodeInfoByHeartBeat(const std::shared_ptr<NodeInfo> &non_leader_node,
                                                 s...
```

[↑ Back to docs](cluster_manager_leader_impl_cpp_docs.md)

### `UpdateNodeOp`

```

Status ClusterManager::UpdateNodeByLeader(const std::string &node_name, UpdateNodeOp update_node_op) {
    // Only used in leader mode.
```

[↑ Back to docs](cluster_manager_leader_impl_cpp_docs.md)

### `Used`

```
Status ClusterManager::RemoveNodeInfo(const std::string &node_name) {
    // Used by leader to remove node
    if (node_name == this_node_->node_name(...
```

[↑ Back to docs](cluster_manager_leader_impl_cpp_docs.md)

### `u32`

```

        u32 follower_count = 0;
        u32 learner_count = 0;
```

[↑ Back to docs](cluster_manager_leader_impl_cpp_docs.md)

### `u64`

```
            if (other_node_status == NodeStatus::kAlive) {
                u64 other_node_update_ts = other_node->update_ts();
                u64 thi...
```

[↑ Back to docs](cluster_manager_leader_impl_cpp_docs.md)

### `under`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](cluster_manager_leader_impl_cpp_docs.md)

### `unique_lock`

```

    std::unique_lock<std::mutex> cluster_lock(cluster_mutex_);
    if (this_node_.get() != nullptr) {
```

[↑ Back to docs](cluster_manager_leader_impl_cpp_docs.md)

### `update`

```
        auto time_since_epoch = now.time_since_epoch();
        this_node_->set_update_ts(std::chrono::duration_cast<std::chrono::seconds>(time_since_...
```

[↑ Back to docs](cluster_manager_leader_impl_cpp_docs.md)

### `update_node_op`

```

Status ClusterManager::UpdateNodeByLeader(const std::string &node_name, UpdateNodeOp update_node_op) {
    // Only used in leader mode.
```

[↑ Back to docs](cluster_manager_leader_impl_cpp_docs.md)

### `update_ts`

```
        auto time_since_epoch = now.time_since_epoch();
        this_node_->set_update_ts(std::chrono::duration_cast<std::chrono::seconds>(time_since_...
```

[↑ Back to docs](cluster_manager_leader_impl_cpp_docs.md)

### `use`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](cluster_manager_leader_impl_cpp_docs.md)

### `used`

```
Status ClusterManager::AddNodeInfo(const std::shared_ptr<NodeInfo> &other_node) {
    // Only used by Leader on follower/learner registration.

```

[↑ Back to docs](cluster_manager_leader_impl_cpp_docs.md)


## V

### `Version`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](cluster_manager_leader_impl_cpp_docs.md)

### `vector`

```
Status ClusterManager::UpdateNodeInfoByHeartBeat(const std::shared_ptr<NodeInfo> &non_leader_node,
                                                 st...
```

[↑ Back to docs](cluster_manager_leader_impl_cpp_docs.md)

### `void`

```

void ClusterManager::CheckHeartBeat() {
    std::unique_lock<std::mutex> cluster_lock(cluster_mutex_);
```

[↑ Back to docs](cluster_manager_leader_impl_cpp_docs.md)


## W

### `WAL`

```

    // Check leader WAL and get the diff log
    LOG_TRACE("Leader will get the log diff");
```

[↑ Back to docs](cluster_manager_leader_impl_cpp_docs.md)

### `WALs`

```

    // Leader will send the WALs
    std::string non_leader_node_name = non_leader_node->node_name();
```

[↑ Back to docs](cluster_manager_leader_impl_cpp_docs.md)

### `WARRANTIES`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](cluster_manager_leader_impl_cpp_docs.md)

### `WITHOUT`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](cluster_manager_leader_impl_cpp_docs.md)

### `Wait`

```
        client_->Send(change_role_task);
        change_role_task->Wait();

```

[↑ Back to docs](cluster_manager_leader_impl_cpp_docs.md)

### `WalManager`

```
    Storage *storage_ptr = InfinityContext::instance().storage();
    WalManager *wal_manager = storage_ptr->wal_manager();
    std::vector<std::share...
```

[↑ Back to docs](cluster_manager_leader_impl_cpp_docs.md)

### `wait_for`

```
        std::unique_lock hb_lock(this->hb_mutex_);
        this->hb_cv_.wait_for(hb_lock, hb_interval, [&] { return !this->hb_running_; });
        if...
```

[↑ Back to docs](cluster_manager_leader_impl_cpp_docs.md)

### `wal_manager`

```
    Storage *storage_ptr = InfinityContext::instance().storage();
    WalManager *wal_manager = storage_ptr->wal_manager();
    std::vector<std::share...
```

[↑ Back to docs](cluster_manager_leader_impl_cpp_docs.md)

### `wal_strings`

```
    WalManager *wal_manager = storage_ptr->wal_manager();
    std::vector<std::shared_ptr<std::string>> wal_strings = wal_manager->GetDiffWalEntryStri...
```

[↑ Back to docs](cluster_manager_leader_impl_cpp_docs.md)

### `while`

```
    auto hb_interval = std::chrono::milliseconds(this_node_->heartbeat_interval());
    while (true) {
        std::unique_lock hb_lock(this->hb_mutex...
```

[↑ Back to docs](cluster_manager_leader_impl_cpp_docs.md)

### `will`

```
        if (!hb_running_) {
            // UnInit cluster manager will set hb_running_ false;
            break;
```

[↑ Back to docs](cluster_manager_leader_impl_cpp_docs.md)

### `with`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](cluster_manager_leader_impl_cpp_docs.md)

### `writing`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](cluster_manager_leader_impl_cpp_docs.md)

### `www`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](cluster_manager_leader_impl_cpp_docs.md)


## Y

### `You`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](cluster_manager_leader_impl_cpp_docs.md)

### `you`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](cluster_manager_leader_impl_cpp_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
