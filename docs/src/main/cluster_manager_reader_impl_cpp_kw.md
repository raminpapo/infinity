# Keywords Index: cluster_manager_reader_impl.cpp

**Source:** `src/main/cluster_manager_reader_impl.cpp`
**Total Keywords:** 310

---


## A

### `ANY`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](cluster_manager_reader_impl_cpp_docs.md)

### `AdminToReaderBottom`

```
    //
    //    storage_ptr->AdminToReaderBottom(last_commit_ts + 1);
    return Status::OK();
```

[↑ Back to docs](cluster_manager_reader_impl_cpp_docs.md)

### `All`

```
// Copyright(C) 2024 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](cluster_manager_reader_impl_cpp_docs.md)

### `Apache`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](cluster_manager_reader_impl_cpp_docs.md)

### `ApplySyncedLogNolock`

```

Status ClusterManager::ApplySyncedLogNolock(const std::vector<std::string> &synced_logs) {
    //    Storage *storage_ptr = InfinityContext::instance...
```

[↑ Back to docs](cluster_manager_reader_impl_cpp_docs.md)

### `admin_statement`

```

import admin_statement;

```

[↑ Back to docs](cluster_manager_reader_impl_cpp_docs.md)

### `agreed`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](cluster_manager_reader_impl_cpp_docs.md)

### `alive`

```
        if (leader_node_->node_status() == NodeStatus::kAlive) {
            // Leader is alive, need to unregister
            std::shared_ptr<Unregi...
```

[↑ Back to docs](cluster_manager_reader_impl_cpp_docs.md)

### `already`

```
    if (this_node_.get() != nullptr) {
        return Status::ErrorInit("Init node as follower error: already initialized.");
    }
```

[↑ Back to docs](cluster_manager_reader_impl_cpp_docs.md)

### `and`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](cluster_manager_reader_impl_cpp_docs.md)

### `apache`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](cluster_manager_reader_impl_cpp_docs.md)

### `applicable`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](cluster_manager_reader_impl_cpp_docs.md)

### `auto`

```
    Config *config_ptr = InfinityContext::instance().config();
    auto now = std::chrono::system_clock::now();
    auto time_since_epoch = now.time_s...
```

[↑ Back to docs](cluster_manager_reader_impl_cpp_docs.md)


## B

### `BASIS`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](cluster_manager_reader_impl_cpp_docs.md)

### `bool`

```
    // Only follower and learner will use this function.
    std::unordered_map<std::string, bool> exist_node_name_map;
    exist_node_name_map.reserv...
```

[↑ Back to docs](cluster_manager_reader_impl_cpp_docs.md)

### `break`

```
            // UnInit cluster manager will set hb_running_ false;
            break;
        }
```

[↑ Back to docs](cluster_manager_reader_impl_cpp_docs.md)


## C

### `CHECKPOINT`

```
    //            if (is_checkpoint) {
    //                if (cmd->GetType() != WalCommandType::CHECKPOINT) {
    //                    is_checkpoi...
```

[↑ Back to docs](cluster_manager_reader_impl_cpp_docs.md)

### `CONDITIONS`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](cluster_manager_reader_impl_cpp_docs.md)

### `Can`

```
            } else {
                LOG_ERROR(fmt::format("Can't connect to leader: {}, {}:{}, error: {}",
                                      lead...
```

[↑ Back to docs](cluster_manager_reader_impl_cpp_docs.md)

### `Check`

```

            // Check if leader can't send message to this reader node
            this_node_->set_node_status(hb_task->sender_status_);
```

[↑ Back to docs](cluster_manager_reader_impl_cpp_docs.md)

### `ClusterManager`

```

Status ClusterManager::InitAsFollower(const std::string &node_name, const std::string &leader_ip, i64 leader_port) {

```

[↑ Back to docs](cluster_manager_reader_impl_cpp_docs.md)

### `Config`

```

    Config *config_ptr = InfinityContext::instance().config();
    auto now = std::chrono::system_clock::now();
```

[↑ Back to docs](cluster_manager_reader_impl_cpp_docs.md)

### `ConnectToServerNoLock`

```
    Status client_status = Status::OK();
    std::tie(client_to_leader_, client_status) = ClusterManager::ConnectToServerNoLock(node_name, leader_ip, ...
```

[↑ Back to docs](cluster_manager_reader_impl_cpp_docs.md)

### `ContinueStartup`

```

Status ClusterManager::ContinueStartup(const std::vector<std::string> &synced_logs) {
    //    Storage *storage_ptr = InfinityContext::instance().st...
```

[↑ Back to docs](cluster_manager_reader_impl_cpp_docs.md)

### `Copyright`

```
// Copyright(C) 2024 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](cluster_manager_reader_impl_cpp_docs.md)

### `CurrentTS`

```
            std::make_shared<RegisterPeerTask>(this_node_->node_name(), this_node_->node_role(), this_node_->node_ip(), this_node_->node_port(), 0);
 ...
```

[↑ Back to docs](cluster_manager_reader_impl_cpp_docs.md)

### `can`

```

            // Check if leader can't send message to this reader node
            this_node_->set_node_status(hb_task->sender_status_);
```

[↑ Back to docs](cluster_manager_reader_impl_cpp_docs.md)

### `char`

```
    //        const i32 entry_size = log_str.size();
    //        const char *ptr = log_str.data();
    //        std::shared_ptr<WalEntry> entry = W...
```

[↑ Back to docs](cluster_manager_reader_impl_cpp_docs.md)

### `checkpoint`

```
    //    WalManager *wal_manager = storage_ptr->wal_manager();
    //    bool is_checkpoint = true;
    //    TxnTimeStamp last_commit_ts;
```

[↑ Back to docs](cluster_manager_reader_impl_cpp_docs.md)

### `chrono`

```
    Config *config_ptr = InfinityContext::instance().config();
    auto now = std::chrono::system_clock::now();
    auto time_since_epoch = now.time_s...
```

[↑ Back to docs](cluster_manager_reader_impl_cpp_docs.md)

### `client_status`

```
    leader_node_ = std::make_shared<NodeInfo>(NodeRole::kLeader, leader_ip, leader_port);
    Status client_status = Status::OK();
    std::tie(client...
```

[↑ Back to docs](cluster_manager_reader_impl_cpp_docs.md)

### `client_to_leader_`

```
    Status client_status = Status::OK();
    std::tie(client_to_leader_, client_status) = ClusterManager::ConnectToServerNoLock(node_name, leader_ip, ...
```

[↑ Back to docs](cluster_manager_reader_impl_cpp_docs.md)

### `cluster`

```

module infinity_core:cluster_manager_reader.impl;

```

[↑ Back to docs](cluster_manager_reader_impl_cpp_docs.md)

### `cluster_lock`

```

    std::unique_lock<std::mutex> cluster_lock(cluster_mutex_);
    if (this_node_.get() != nullptr) {
```

[↑ Back to docs](cluster_manager_reader_impl_cpp_docs.md)

### `cluster_manager`

```

module infinity_core:cluster_manager_reader.impl;

```

[↑ Back to docs](cluster_manager_reader_impl_cpp_docs.md)

### `cluster_manager_reader`

```

module infinity_core:cluster_manager_reader.impl;

```

[↑ Back to docs](cluster_manager_reader_impl_cpp_docs.md)

### `cluster_mutex_`

```

    std::unique_lock<std::mutex> cluster_lock(cluster_mutex_);
    if (this_node_.get() != nullptr) {
```

[↑ Back to docs](cluster_manager_reader_impl_cpp_docs.md)

### `cmd`

```
    //        std::shared_ptr<WalEntry> entry = WalEntry::ReadAdv(ptr, entry_size);
    //        for (const auto &cmd : entry->cmds_) {
    //       ...
```

[↑ Back to docs](cluster_manager_reader_impl_cpp_docs.md)

### `cmds_`

```
    //        std::shared_ptr<WalEntry> entry = WalEntry::ReadAdv(ptr, entry_size);
    //        for (const auto &cmd : entry->cmds_) {
    //       ...
```

[↑ Back to docs](cluster_manager_reader_impl_cpp_docs.md)

### `code_`

```
    Status status = Status::OK();
    if (register_peer_task->error_code_ != 0) {
        status.code_ = static_cast<ErrorCode>(register_peer_task->er...
```

[↑ Back to docs](cluster_manager_reader_impl_cpp_docs.md)

### `commit_ts`

```
    //    TransactionID last_txn_id = 0;
    //    TxnTimeStamp last_commit_ts = 0;
    //    for (auto &log_str : synced_logs) {
```

[↑ Back to docs](cluster_manager_reader_impl_cpp_docs.md)

### `commit_ts_`

```
    //        last_txn_id = entry->txn_id_;
    //        last_commit_ts = entry->commit_ts_;
    //        ReplayWalOptions options{.on_startup_ = fa...
```

[↑ Back to docs](cluster_manager_reader_impl_cpp_docs.md)

### `compliance`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](cluster_manager_reader_impl_cpp_docs.md)

### `config`

```
import :cluster_manager;
import :config;
import :infinity_context;
```

[↑ Back to docs](cluster_manager_reader_impl_cpp_docs.md)

### `config_ptr`

```

    Config *config_ptr = InfinityContext::instance().config();
    auto now = std::chrono::system_clock::now();
```

[↑ Back to docs](cluster_manager_reader_impl_cpp_docs.md)

### `connect`

```
        if (!client_to_leader_->ServerConnected()) {
            // If peer_client was disconnected, try to reconnect to server.
            Status co...
```

[↑ Back to docs](cluster_manager_reader_impl_cpp_docs.md)

### `connect_status`

```
            // If peer_client was disconnected, try to reconnect to server.
            Status connect_status = client_to_leader_->Reconnect();
      ...
```

[↑ Back to docs](cluster_manager_reader_impl_cpp_docs.md)

### `const`

```

Status ClusterManager::InitAsFollower(const std::string &node_name, const std::string &leader_ip, i64 leader_port) {

```

[↑ Back to docs](cluster_manager_reader_impl_cpp_docs.md)

### `continue`

```
                LOG_ERROR(connect_status.message());
                continue;
            }
```

[↑ Back to docs](cluster_manager_reader_impl_cpp_docs.md)

### `copy`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](cluster_manager_reader_impl_cpp_docs.md)

### `count`

```
                                            config_ptr->PeerServerPort(),
                                            std::chrono::duration_cast<std::...
```

[↑ Back to docs](cluster_manager_reader_impl_cpp_docs.md)

### `current_node_role_`

```

    current_node_role_ = NodeRole::kFollower;

```

[↑ Back to docs](cluster_manager_reader_impl_cpp_docs.md)


## D

### `data`

```
    //        const i32 entry_size = log_str.size();
    //        const char *ptr = log_str.data();
    //        std::shared_ptr<WalEntry> entry = W...
```

[↑ Back to docs](cluster_manager_reader_impl_cpp_docs.md)

### `default`

```
    if (register_peer_task->heartbeat_interval_ == 0) {
        leader_node_->set_heartbeat_interval(1000); // 1000 ms by default
    } else {
```

[↑ Back to docs](cluster_manager_reader_impl_cpp_docs.md)

### `disconnected`

```
        if (!client_to_leader_->ServerConnected()) {
            // If peer_client was disconnected, try to reconnect to server.
            Status co...
```

[↑ Back to docs](cluster_manager_reader_impl_cpp_docs.md)

### `distributed`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](cluster_manager_reader_impl_cpp_docs.md)

### `duration_cast`

```
                                            config_ptr->PeerServerPort(),
                                            std::chrono::duration_cast<std::...
```

[↑ Back to docs](cluster_manager_reader_impl_cpp_docs.md)


## E

### `Entry`

```
    //        const char *ptr = log_str.data();
    //        std::shared_ptr<WalEntry> entry = WalEntry::ReadAdv(ptr, entry_size);
    //        LOG_...
```

[↑ Back to docs](cluster_manager_reader_impl_cpp_docs.md)

### `Error`

```
    if (this_node_.get() != nullptr) {
        return Status::ErrorInit("Init node as follower error: already initialized.");
    }
```

[↑ Back to docs](cluster_manager_reader_impl_cpp_docs.md)

### `ErrorCode`

```
    if (register_peer_task->error_code_ != 0) {
        status.code_ = static_cast<ErrorCode>(register_peer_task->error_code_);
        status.msg_ = ...
```

[↑ Back to docs](cluster_manager_reader_impl_cpp_docs.md)

### `ErrorInit`

```
    if (this_node_.get() != nullptr) {
        return Status::ErrorInit("Init node as follower error: already initialized.");
    }
```

[↑ Back to docs](cluster_manager_reader_impl_cpp_docs.md)

### `Expect`

```
    //                if (cmd->GetType() == WalCommandType::CHECKPOINT) {
    //                    UnrecoverableError("Expect non-checkpoint log");
 ...
```

[↑ Back to docs](cluster_manager_reader_impl_cpp_docs.md)

### `either`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](cluster_manager_reader_impl_cpp_docs.md)

### `else`

```
        //                                                          storage_ptr->txn_manager()->CurrentTS());
    } else {
        register_peer_task ...
```

[↑ Back to docs](cluster_manager_reader_impl_cpp_docs.md)

### `emplace`

```
    for (const auto &node_pair : other_node_map_) {
        exist_node_name_map.emplace(node_pair.first, false);
    }
```

[↑ Back to docs](cluster_manager_reader_impl_cpp_docs.md)

### `end`

```

    client_to_leader_->Send(register_peer_task);
    register_peer_task->Wait();
```

[↑ Back to docs](cluster_manager_reader_impl_cpp_docs.md)

### `entry`

```
    //    for (auto &log_str : synced_logs) {
    //        const i32 entry_size = log_str.size();
    //        const char *ptr = log_str.data();
```

[↑ Back to docs](cluster_manager_reader_impl_cpp_docs.md)

### `entry_size`

```
    //    for (auto &log_str : synced_logs) {
    //        const i32 entry_size = log_str.size();
    //        const char *ptr = log_str.data();
```

[↑ Back to docs](cluster_manager_reader_impl_cpp_docs.md)

### `erase`

```
        if (!exist_node_pair.second) {
            other_node_map_.erase(exist_node_pair.first);
        }
```

[↑ Back to docs](cluster_manager_reader_impl_cpp_docs.md)

### `error`

```
    if (this_node_.get() != nullptr) {
        return Status::ErrorInit("Init node as follower error: already initialized.");
    }
```

[↑ Back to docs](cluster_manager_reader_impl_cpp_docs.md)

### `error_code_`

```
    Status status = Status::OK();
    if (register_peer_task->error_code_ != 0) {
        status.code_ = static_cast<ErrorCode>(register_peer_task->er...
```

[↑ Back to docs](cluster_manager_reader_impl_cpp_docs.md)

### `error_message_`

```
        status.code_ = static_cast<ErrorCode>(register_peer_task->error_code_);
        status.msg_ = std::make_unique<std::string>(fmt::format("From ...
```

[↑ Back to docs](cluster_manager_reader_impl_cpp_docs.md)

### `except`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](cluster_manager_reader_impl_cpp_docs.md)

### `exist_node_name_map`

```
    // Only follower and learner will use this function.
    std::unordered_map<std::string, bool> exist_node_name_map;
    exist_node_name_map.reserv...
```

[↑ Back to docs](cluster_manager_reader_impl_cpp_docs.md)

### `exist_node_pair`

```

    for (const auto &exist_node_pair : exist_node_name_map) {
        if (!exist_node_pair.second) {
```

[↑ Back to docs](cluster_manager_reader_impl_cpp_docs.md)

### `express`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](cluster_manager_reader_impl_cpp_docs.md)


## F

### `Fail`

```
            if (unregister_task->error_code_ != 0) {
                LOG_ERROR(fmt::format("Fail to unregister from leader: {}", unregister_task->erro...
```

[↑ Back to docs](cluster_manager_reader_impl_cpp_docs.md)

### `From`

```
        status.code_ = static_cast<ErrorCode>(register_peer_task->error_code_);
        status.msg_ = std::make_unique<std::string>(fmt::format("From ...
```

[↑ Back to docs](cluster_manager_reader_impl_cpp_docs.md)

### `false`

```
        if (!hb_running_) {
            // UnInit cluster manager will set hb_running_ false;
            break;
```

[↑ Back to docs](cluster_manager_reader_impl_cpp_docs.md)

### `file`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](cluster_manager_reader_impl_cpp_docs.md)

### `find`

```
    for (const std::shared_ptr<NodeInfo> &node_info : info_of_nodes) {
        auto iter = other_node_map_.find(node_info->node_name());
        if (i...
```

[↑ Back to docs](cluster_manager_reader_impl_cpp_docs.md)

### `first`

```
    for (const auto &node_pair : other_node_map_) {
        exist_node_name_map.emplace(node_pair.first, false);
    }
```

[↑ Back to docs](cluster_manager_reader_impl_cpp_docs.md)

### `fmt`

```
        status.code_ = static_cast<ErrorCode>(register_peer_task->error_code_);
        status.msg_ = std::make_unique<std::string>(fmt::format("From ...
```

[↑ Back to docs](cluster_manager_reader_impl_cpp_docs.md)

### `follower`

```
    if (this_node_.get() != nullptr) {
        return Status::ErrorInit("Init node as follower error: already initialized.");
    }
```

[↑ Back to docs](cluster_manager_reader_impl_cpp_docs.md)

### `for`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](cluster_manager_reader_impl_cpp_docs.md)

### `format`

```
        status.code_ = static_cast<ErrorCode>(register_peer_task->error_code_);
        status.msg_ = std::make_unique<std::string>(fmt::format("From ...
```

[↑ Back to docs](cluster_manager_reader_impl_cpp_docs.md)

### `from`

```
            if (unregister_task->error_code_ != 0) {
                LOG_ERROR(fmt::format("Fail to unregister from leader: {}", unregister_task->erro...
```

[↑ Back to docs](cluster_manager_reader_impl_cpp_docs.md)

### `function`

```
Status ClusterManager::UpdateNodeInfoNoLock(const std::vector<std::shared_ptr<NodeInfo>> &info_of_nodes) {
    // Only follower and learner will use t...
```

[↑ Back to docs](cluster_manager_reader_impl_cpp_docs.md)


## G

### `GetType`

```
    //            if (is_checkpoint) {
    //                if (cmd->GetType() != WalCommandType::CHECKPOINT) {
    //                    is_checkpoi...
```

[↑ Back to docs](cluster_manager_reader_impl_cpp_docs.md)

### `get`

```
    std::unique_lock<std::mutex> cluster_lock(cluster_mutex_);
    if (this_node_.get() != nullptr) {
        return Status::ErrorInit("Init node as f...
```

[↑ Back to docs](cluster_manager_reader_impl_cpp_docs.md)

### `governing`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](cluster_manager_reader_impl_cpp_docs.md)


## H

### `HeartBeatPeerTask`

```
        auto hb_time_since_epoch = hb_now.time_since_epoch();
        std::shared_ptr<HeartBeatPeerTask> hb_task = nullptr;
        {
```

[↑ Back to docs](cluster_manager_reader_impl_cpp_docs.md)

### `HeartBeatToLeaderThread`

```
    this->hb_running_ = true;
    hb_periodic_thread_ = std::make_shared<std::thread>([this] { this->HeartBeatToLeaderThread(); });
    return status;
```

[↑ Back to docs](cluster_manager_reader_impl_cpp_docs.md)

### `Heartbeat`

```
void ClusterManager::HeartBeatToLeaderThread() {
    // Heartbeat interval
    auto hb_interval = std::chrono::milliseconds(leader_node_->heartbeat_in...
```

[↑ Back to docs](cluster_manager_reader_impl_cpp_docs.md)

### `hb_cv_`

```
        std::unique_lock hb_lock(this->hb_mutex_);
        this->hb_cv_.wait_for(hb_lock, hb_interval, [&] { return !this->hb_running_; });
        if...
```

[↑ Back to docs](cluster_manager_reader_impl_cpp_docs.md)

### `hb_interval`

```
    // Heartbeat interval
    auto hb_interval = std::chrono::milliseconds(leader_node_->heartbeat_interval());
    //    Storage *storage_ptr = Infin...
```

[↑ Back to docs](cluster_manager_reader_impl_cpp_docs.md)

### `hb_lock`

```
    while (true) {
        std::unique_lock hb_lock(this->hb_mutex_);
        this->hb_cv_.wait_for(hb_lock, hb_interval, [&] { return !this->hb_runni...
```

[↑ Back to docs](cluster_manager_reader_impl_cpp_docs.md)

### `hb_mutex_`

```
    while (true) {
        std::unique_lock hb_lock(this->hb_mutex_);
        this->hb_cv_.wait_for(hb_lock, hb_interval, [&] { return !this->hb_runni...
```

[↑ Back to docs](cluster_manager_reader_impl_cpp_docs.md)

### `hb_now`

```
        // Update latest update time
        auto hb_now = std::chrono::system_clock::now();
        auto hb_time_since_epoch = hb_now.time_since_epoc...
```

[↑ Back to docs](cluster_manager_reader_impl_cpp_docs.md)

### `hb_periodic_thread_`

```
    this->hb_running_ = true;
    hb_periodic_thread_ = std::make_shared<std::thread>([this] { this->HeartBeatToLeaderThread(); });
    return status;
```

[↑ Back to docs](cluster_manager_reader_impl_cpp_docs.md)

### `hb_running_`

```

    this->hb_running_ = true;
    hb_periodic_thread_ = std::make_shared<std::thread>([this] { this->HeartBeatToLeaderThread(); });
```

[↑ Back to docs](cluster_manager_reader_impl_cpp_docs.md)

### `hb_task`

```
        auto hb_time_since_epoch = hb_now.time_since_epoch();
        std::shared_ptr<HeartBeatPeerTask> hb_task = nullptr;
        {
```

[↑ Back to docs](cluster_manager_reader_impl_cpp_docs.md)

### `hb_time_since_epoch`

```
        auto hb_now = std::chrono::system_clock::now();
        auto hb_time_since_epoch = hb_now.time_since_epoch();
        std::shared_ptr<HeartBea...
```

[↑ Back to docs](cluster_manager_reader_impl_cpp_docs.md)

### `heartbeat`

```
    // Start HB thread.
    if (register_peer_task->heartbeat_interval_ == 0) {
        leader_node_->set_heartbeat_interval(1000); // 1000 ms by defa...
```

[↑ Back to docs](cluster_manager_reader_impl_cpp_docs.md)

### `heartbeat_count_increase`

```
            // Update heartbeat sending count
            this_node_->heartbeat_count_increase();

```

[↑ Back to docs](cluster_manager_reader_impl_cpp_docs.md)

### `heartbeat_interval`

```
    // Start HB thread.
    if (register_peer_task->heartbeat_interval_ == 0) {
        leader_node_->set_heartbeat_interval(1000); // 1000 ms by defa...
```

[↑ Back to docs](cluster_manager_reader_impl_cpp_docs.md)

### `heartbeat_interval_`

```
    // Start HB thread.
    if (register_peer_task->heartbeat_interval_ == 0) {
        leader_node_->set_heartbeat_interval(1000); // 1000 ms by defa...
```

[↑ Back to docs](cluster_manager_reader_impl_cpp_docs.md)

### `https`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](cluster_manager_reader_impl_cpp_docs.md)


## I

### `Inc`

```
// Copyright(C) 2024 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](cluster_manager_reader_impl_cpp_docs.md)

### `InfiniFlow`

```
// Copyright(C) 2024 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](cluster_manager_reader_impl_cpp_docs.md)

### `InfinityContext`

```

    Config *config_ptr = InfinityContext::instance().config();
    auto now = std::chrono::system_clock::now();
```

[↑ Back to docs](cluster_manager_reader_impl_cpp_docs.md)

### `Init`

```

Status ClusterManager::InitAsFollower(const std::string &node_name, const std::string &leader_ip, i64 leader_port) {

```

[↑ Back to docs](cluster_manager_reader_impl_cpp_docs.md)

### `InitAsFollower`

```

Status ClusterManager::InitAsFollower(const std::string &node_name, const std::string &leader_ip, i64 leader_port) {

```

[↑ Back to docs](cluster_manager_reader_impl_cpp_docs.md)

### `InitAsLearner`

```

Status ClusterManager::InitAsLearner(const std::string &node_name, const std::string &leader_ip, i64 leader_port) {

```

[↑ Back to docs](cluster_manager_reader_impl_cpp_docs.md)

### `i32`

```
    //    for (auto &log_str : synced_logs) {
    //        const i32 entry_size = log_str.size();
    //        const char *ptr = log_str.data();
```

[↑ Back to docs](cluster_manager_reader_impl_cpp_docs.md)

### `i64`

```

Status ClusterManager::InitAsFollower(const std::string &node_name, const std::string &leader_ip, i64 leader_port) {

```

[↑ Back to docs](cluster_manager_reader_impl_cpp_docs.md)

### `impl`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](cluster_manager_reader_impl_cpp_docs.md)

### `implied`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](cluster_manager_reader_impl_cpp_docs.md)

### `import`

```

import :cluster_manager;
import :config;
```

[↑ Back to docs](cluster_manager_reader_impl_cpp_docs.md)

### `infinity`

```

module infinity_core:cluster_manager_reader.impl;

```

[↑ Back to docs](cluster_manager_reader_impl_cpp_docs.md)

### `infinity_context`

```
import :config;
import :infinity_context;
import :peer_task;
```

[↑ Back to docs](cluster_manager_reader_impl_cpp_docs.md)

### `infinity_core`

```

module infinity_core:cluster_manager_reader.impl;

```

[↑ Back to docs](cluster_manager_reader_impl_cpp_docs.md)

### `info`

```
            std::unique_lock<std::mutex> cluster_lock(cluster_mutex_);
            // Update leader info
            leader_node_->set_node_status(Nod...
```

[↑ Back to docs](cluster_manager_reader_impl_cpp_docs.md)

### `info_of_nodes`

```

Status ClusterManager::UpdateNodeInfoNoLock(const std::vector<std::shared_ptr<NodeInfo>> &info_of_nodes) {
    // Only follower and learner will use ...
```

[↑ Back to docs](cluster_manager_reader_impl_cpp_docs.md)

### `initialized`

```
    if (this_node_.get() != nullptr) {
        return Status::ErrorInit("Init node as follower error: already initialized.");
    }
```

[↑ Back to docs](cluster_manager_reader_impl_cpp_docs.md)

### `instance`

```

    Config *config_ptr = InfinityContext::instance().config();
    auto now = std::chrono::system_clock::now();
```

[↑ Back to docs](cluster_manager_reader_impl_cpp_docs.md)

### `interval`

```
    // Start HB thread.
    if (register_peer_task->heartbeat_interval_ == 0) {
        leader_node_->set_heartbeat_interval(1000); // 1000 ms by defa...
```

[↑ Back to docs](cluster_manager_reader_impl_cpp_docs.md)

### `is_checkpoint`

```
    //    WalManager *wal_manager = storage_ptr->wal_manager();
    //    bool is_checkpoint = true;
    //    TxnTimeStamp last_commit_ts;
```

[↑ Back to docs](cluster_manager_reader_impl_cpp_docs.md)

### `is_replay_`

```
    //        last_commit_ts = entry->commit_ts_;
    //        ReplayWalOptions options{.on_startup_ = false, .is_replay_ = false, .sync_from_leader_...
```

[↑ Back to docs](cluster_manager_reader_impl_cpp_docs.md)

### `iter`

```
    for (const std::shared_ptr<NodeInfo> &node_info : info_of_nodes) {
        auto iter = other_node_map_.find(node_info->node_name());
        if (i...
```

[↑ Back to docs](cluster_manager_reader_impl_cpp_docs.md)


## K

### `KIND`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](cluster_manager_reader_impl_cpp_docs.md)


## L

### `LICENSE`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](cluster_manager_reader_impl_cpp_docs.md)

### `LOG_DEBUG`

```
    //        std::shared_ptr<WalEntry> entry = WalEntry::ReadAdv(ptr, entry_size);
    //        LOG_DEBUG(fmt::format("WAL Entry: {}", entry->ToStri...
```

[↑ Back to docs](cluster_manager_reader_impl_cpp_docs.md)

### `LOG_ERROR`

```
            if (unregister_task->error_code_ != 0) {
                LOG_ERROR(fmt::format("Fail to unregister from leader: {}", unregister_task->erro...
```

[↑ Back to docs](cluster_manager_reader_impl_cpp_docs.md)

### `LOG_INFO`

```
    //
    //    LOG_INFO(fmt::format("Replicated from leader: latest txn commit_ts: {}, latest txn id: {}", last_commit_ts, last_txn_id));
    //    ...
```

[↑ Back to docs](cluster_manager_reader_impl_cpp_docs.md)

### `Leader`

```

    leader_node_ = std::make_shared<NodeInfo>(NodeRole::kLeader, leader_ip, leader_port);
    Status client_status = Status::OK();
```

[↑ Back to docs](cluster_manager_reader_impl_cpp_docs.md)

### `License`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](cluster_manager_reader_impl_cpp_docs.md)

### `Licensed`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](cluster_manager_reader_impl_cpp_docs.md)

### `language`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](cluster_manager_reader_impl_cpp_docs.md)

### `last_commit_ts`

```
    //    TransactionID last_txn_id = 0;
    //    TxnTimeStamp last_commit_ts = 0;
    //    for (auto &log_str : synced_logs) {
```

[↑ Back to docs](cluster_manager_reader_impl_cpp_docs.md)

### `last_txn_id`

```
    //    WalManager *wal_manager = storage_ptr->wal_manager();
    //    TransactionID last_txn_id = 0;
    //    TxnTimeStamp last_commit_ts = 0;
```

[↑ Back to docs](cluster_manager_reader_impl_cpp_docs.md)

### `latest`

```

        // Update latest update time
        auto hb_now = std::chrono::system_clock::now();
```

[↑ Back to docs](cluster_manager_reader_impl_cpp_docs.md)

### `law`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](cluster_manager_reader_impl_cpp_docs.md)

### `leader`

```

Status ClusterManager::InitAsFollower(const std::string &node_name, const std::string &leader_ip, i64 leader_port) {

```

[↑ Back to docs](cluster_manager_reader_impl_cpp_docs.md)

### `leader_ip`

```

Status ClusterManager::InitAsFollower(const std::string &node_name, const std::string &leader_ip, i64 leader_port) {

```

[↑ Back to docs](cluster_manager_reader_impl_cpp_docs.md)

### `leader_name_`

```
    leader_node_->set_update_ts(std::chrono::duration_cast<std::chrono::seconds>(time_since_epoch).count());
    leader_node_->set_node_name(register_...
```

[↑ Back to docs](cluster_manager_reader_impl_cpp_docs.md)

### `leader_node_`

```

    leader_node_ = std::make_shared<NodeInfo>(NodeRole::kLeader, leader_ip, leader_port);
    Status client_status = Status::OK();
```

[↑ Back to docs](cluster_manager_reader_impl_cpp_docs.md)

### `leader_port`

```

Status ClusterManager::InitAsFollower(const std::string &node_name, const std::string &leader_ip, i64 leader_port) {

```

[↑ Back to docs](cluster_manager_reader_impl_cpp_docs.md)

### `leader_term_`

```
            leader_node_->set_update_ts(std::chrono::duration_cast<std::chrono::seconds>(hb_time_since_epoch).count());
            leader_node_->set_...
```

[↑ Back to docs](cluster_manager_reader_impl_cpp_docs.md)

### `learner`

```
    if (this_node_.get() != nullptr) {
        return Status::ErrorInit("Init node as learner error: already initialized.");
    }
```

[↑ Back to docs](cluster_manager_reader_impl_cpp_docs.md)

### `licenses`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](cluster_manager_reader_impl_cpp_docs.md)

### `limitations`

```
// See the License for the specific language governing permissions and
// limitations under the License.

```

[↑ Back to docs](cluster_manager_reader_impl_cpp_docs.md)

### `log`

```

Status ClusterManager::ApplySyncedLogNolock(const std::vector<std::string> &synced_logs) {
    //    Storage *storage_ptr = InfinityContext::instance...
```

[↑ Back to docs](cluster_manager_reader_impl_cpp_docs.md)

### `log_str`

```
    //    TxnTimeStamp last_commit_ts = 0;
    //    for (auto &log_str : synced_logs) {
    //        const i32 entry_size = log_str.size();
```

[↑ Back to docs](cluster_manager_reader_impl_cpp_docs.md)


## M

### `make_shared`

```

    this_node_ = std::make_shared<NodeInfo>(NodeRole::kFollower,
                                            NodeStatus::kAlive,
```

[↑ Back to docs](cluster_manager_reader_impl_cpp_docs.md)

### `make_unique`

```
        status.code_ = static_cast<ErrorCode>(register_peer_task->error_code_);
        status.msg_ = std::make_unique<std::string>(fmt::format("From ...
```

[↑ Back to docs](cluster_manager_reader_impl_cpp_docs.md)

### `manager`

```

module infinity_core:cluster_manager_reader.impl;

```

[↑ Back to docs](cluster_manager_reader_impl_cpp_docs.md)

### `may`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](cluster_manager_reader_impl_cpp_docs.md)

### `message`

```
        status.code_ = static_cast<ErrorCode>(register_peer_task->error_code_);
        status.msg_ = std::make_unique<std::string>(fmt::format("From ...
```

[↑ Back to docs](cluster_manager_reader_impl_cpp_docs.md)

### `milliseconds`

```
    // Heartbeat interval
    auto hb_interval = std::chrono::milliseconds(leader_node_->heartbeat_interval());
    //    Storage *storage_ptr = Infin...
```

[↑ Back to docs](cluster_manager_reader_impl_cpp_docs.md)

### `module`

```

module;

```

[↑ Back to docs](cluster_manager_reader_impl_cpp_docs.md)

### `msg_`

```
        status.code_ = static_cast<ErrorCode>(register_peer_task->error_code_);
        status.msg_ = std::make_unique<std::string>(fmt::format("From ...
```

[↑ Back to docs](cluster_manager_reader_impl_cpp_docs.md)

### `mutex`

```

    std::unique_lock<std::mutex> cluster_lock(cluster_mutex_);
    if (this_node_.get() != nullptr) {
```

[↑ Back to docs](cluster_manager_reader_impl_cpp_docs.md)


## N

### `NodeInfo`

```

    this_node_ = std::make_shared<NodeInfo>(NodeRole::kFollower,
                                            NodeStatus::kAlive,
```

[↑ Back to docs](cluster_manager_reader_impl_cpp_docs.md)

### `NodeRole`

```

    this_node_ = std::make_shared<NodeInfo>(NodeRole::kFollower,
                                            NodeStatus::kAlive,
```

[↑ Back to docs](cluster_manager_reader_impl_cpp_docs.md)

### `NodeStatus`

```
    this_node_ = std::make_shared<NodeInfo>(NodeRole::kFollower,
                                            NodeStatus::kAlive,
                     ...
```

[↑ Back to docs](cluster_manager_reader_impl_cpp_docs.md)

### `namespace`

```

namespace infinity {

```

[↑ Back to docs](cluster_manager_reader_impl_cpp_docs.md)

### `need`

```
        if (leader_node_->node_status() == NodeStatus::kAlive) {
            // Leader is alive, need to unregister
            std::shared_ptr<Unregi...
```

[↑ Back to docs](cluster_manager_reader_impl_cpp_docs.md)

### `new_txn_manager`

```
    //    LOG_INFO(fmt::format("Replicated from leader: latest txn commit_ts: {}, latest txn id: {}", last_commit_ts, last_txn_id));
    //    storage...
```

[↑ Back to docs](cluster_manager_reader_impl_cpp_docs.md)

### `node`

```

Status ClusterManager::InitAsFollower(const std::string &node_name, const std::string &leader_ip, i64 leader_port) {

```

[↑ Back to docs](cluster_manager_reader_impl_cpp_docs.md)

### `node_info`

```

    for (const std::shared_ptr<NodeInfo> &node_info : info_of_nodes) {
        auto iter = other_node_map_.find(node_info->node_name());
```

[↑ Back to docs](cluster_manager_reader_impl_cpp_docs.md)

### `node_ip`

```
        register_peer_task =
            std::make_shared<RegisterPeerTask>(this_node_->node_name(), this_node_->node_role(), this_node_->node_ip(), t...
```

[↑ Back to docs](cluster_manager_reader_impl_cpp_docs.md)

### `node_name`

```

Status ClusterManager::InitAsFollower(const std::string &node_name, const std::string &leader_ip, i64 leader_port) {

```

[↑ Back to docs](cluster_manager_reader_impl_cpp_docs.md)

### `node_pair`

```
    exist_node_name_map.reserve(other_node_map_.size());
    for (const auto &node_pair : other_node_map_) {
        exist_node_name_map.emplace(node_...
```

[↑ Back to docs](cluster_manager_reader_impl_cpp_docs.md)

### `node_port`

```
        register_peer_task =
            std::make_shared<RegisterPeerTask>(this_node_->node_name(), this_node_->node_role(), this_node_->node_ip(), t...
```

[↑ Back to docs](cluster_manager_reader_impl_cpp_docs.md)

### `node_role`

```

    current_node_role_ = NodeRole::kFollower;

```

[↑ Back to docs](cluster_manager_reader_impl_cpp_docs.md)

### `node_status`

```
    leader_node_->set_node_name(register_peer_task->leader_name_);
    leader_node_->set_node_status(NodeStatus::kAlive);
    //    client_to_leader_-...
```

[↑ Back to docs](cluster_manager_reader_impl_cpp_docs.md)

### `non`

```

            // Update the non-leader node info from leader
            UpdateNodeInfoNoLock(hb_task->other_nodes_);
```

[↑ Back to docs](cluster_manager_reader_impl_cpp_docs.md)

### `not`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](cluster_manager_reader_impl_cpp_docs.md)

### `now`

```
    Config *config_ptr = InfinityContext::instance().config();
    auto now = std::chrono::system_clock::now();
    auto time_since_epoch = now.time_s...
```

[↑ Back to docs](cluster_manager_reader_impl_cpp_docs.md)

### `nullptr`

```
    std::unique_lock<std::mutex> cluster_lock(cluster_mutex_);
    if (this_node_.get() != nullptr) {
        return Status::ErrorInit("Init node as f...
```

[↑ Back to docs](cluster_manager_reader_impl_cpp_docs.md)


## O

### `Only`

```
Status ClusterManager::UpdateNodeInfoNoLock(const std::vector<std::shared_ptr<NodeInfo>> &info_of_nodes) {
    // Only follower and learner will use t...
```

[↑ Back to docs](cluster_manager_reader_impl_cpp_docs.md)

### `obtain`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](cluster_manager_reader_impl_cpp_docs.md)

### `on_startup_`

```
    //        last_commit_ts = entry->commit_ts_;
    //        ReplayWalOptions options{.on_startup_ = false, .is_replay_ = false, .sync_from_leader_...
```

[↑ Back to docs](cluster_manager_reader_impl_cpp_docs.md)

### `options`

```
    //        last_commit_ts = entry->commit_ts_;
    //        ReplayWalOptions options{.on_startup_ = false, .is_replay_ = false, .sync_from_leader_...
```

[↑ Back to docs](cluster_manager_reader_impl_cpp_docs.md)

### `org`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](cluster_manager_reader_impl_cpp_docs.md)

### `other_node_map_`

```
    std::unordered_map<std::string, bool> exist_node_name_map;
    exist_node_name_map.reserve(other_node_map_.size());
    for (const auto &node_pair...
```

[↑ Back to docs](cluster_manager_reader_impl_cpp_docs.md)

### `other_nodes_`

```
            // Update the non-leader node info from leader
            UpdateNodeInfoNoLock(hb_task->other_nodes_);

```

[↑ Back to docs](cluster_manager_reader_impl_cpp_docs.md)


## P

### `PeerServerIP`

```
                                            node_name,
                                            config_ptr->PeerServerIP(),
                       ...
```

[↑ Back to docs](cluster_manager_reader_impl_cpp_docs.md)

### `PeerServerPort`

```
                                            config_ptr->PeerServerIP(),
                                            config_ptr->PeerServerPort(),
    ...
```

[↑ Back to docs](cluster_manager_reader_impl_cpp_docs.md)

### `Prepare`

```

        // Prepare the update time of leader
        hb_now = std::chrono::system_clock::now();
```

[↑ Back to docs](cluster_manager_reader_impl_cpp_docs.md)

### `peer_client`

```
        if (!client_to_leader_->ServerConnected()) {
            // If peer_client was disconnected, try to reconnect to server.
            Status co...
```

[↑ Back to docs](cluster_manager_reader_impl_cpp_docs.md)

### `peer_task`

```
import :infinity_context;
import :peer_task;
import :peer_thrift_client;
```

[↑ Back to docs](cluster_manager_reader_impl_cpp_docs.md)

### `peer_thrift_client`

```
import :peer_task;
import :peer_thrift_client;

```

[↑ Back to docs](cluster_manager_reader_impl_cpp_docs.md)

### `permissions`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](cluster_manager_reader_impl_cpp_docs.md)

### `ptr`

```

    Config *config_ptr = InfinityContext::instance().config();
    auto now = std::chrono::system_clock::now();
```

[↑ Back to docs](cluster_manager_reader_impl_cpp_docs.md)


## R

### `ReadAdv`

```
    //        const char *ptr = log_str.data();
    //        std::shared_ptr<WalEntry> entry = WalEntry::ReadAdv(ptr, entry_size);
    //        LOG_...
```

[↑ Back to docs](cluster_manager_reader_impl_cpp_docs.md)

### `ReaderInitPhase`

```
    std::shared_ptr<RegisterPeerTask> register_peer_task = nullptr;
    if (storage_ptr->reader_init_phase() == ReaderInitPhase::kPhase2) {
        re...
```

[↑ Back to docs](cluster_manager_reader_impl_cpp_docs.md)

### `Reconnect`

```
            // If peer_client was disconnected, try to reconnect to server.
            Status connect_status = client_to_leader_->Reconnect();
      ...
```

[↑ Back to docs](cluster_manager_reader_impl_cpp_docs.md)

### `Register`

```

Status ClusterManager::RegisterToLeader() {
    // Register to leader;
```

[↑ Back to docs](cluster_manager_reader_impl_cpp_docs.md)

### `RegisterPeerTask`

```
    Storage *storage_ptr = InfinityContext::instance().storage();
    std::shared_ptr<RegisterPeerTask> register_peer_task = nullptr;
    if (storage_...
```

[↑ Back to docs](cluster_manager_reader_impl_cpp_docs.md)

### `RegisterToLeader`

```

Status ClusterManager::RegisterToLeader() {
    // Register to leader;
```

[↑ Back to docs](cluster_manager_reader_impl_cpp_docs.md)

### `RegisterToLeaderNoLock`

```
    std::unique_lock<std::mutex> cluster_lock(cluster_mutex_);
    Status status = RegisterToLeaderNoLock();
    if (!status.ok()) {
```

[↑ Back to docs](cluster_manager_reader_impl_cpp_docs.md)

### `ReplayWalEntry`

```
    //        ReplayWalOptions options{.on_startup_ = false, .is_replay_ = false, .sync_from_leader_ = true};
    //        wal_manager->ReplayWalEntr...
```

[↑ Back to docs](cluster_manager_reader_impl_cpp_docs.md)

### `ReplayWalOptions`

```
    //        last_commit_ts = entry->commit_ts_;
    //        ReplayWalOptions options{.on_startup_ = false, .is_replay_ = false, .sync_from_leader_...
```

[↑ Back to docs](cluster_manager_reader_impl_cpp_docs.md)

### `Replicated`

```
    //
    //    LOG_INFO(fmt::format("Replicated from leader: latest txn commit_ts: {}, latest txn id: {}", last_commit_ts, last_txn_id));
    //    ...
```

[↑ Back to docs](cluster_manager_reader_impl_cpp_docs.md)

### `reader`

```

module infinity_core:cluster_manager_reader.impl;

```

[↑ Back to docs](cluster_manager_reader_impl_cpp_docs.md)

### `reader_init_phase`

```
    std::shared_ptr<RegisterPeerTask> register_peer_task = nullptr;
    if (storage_ptr->reader_init_phase() == ReaderInitPhase::kPhase2) {
        re...
```

[↑ Back to docs](cluster_manager_reader_impl_cpp_docs.md)

### `reconnect`

```
        if (!client_to_leader_->ServerConnected()) {
            // If peer_client was disconnected, try to reconnect to server.
            Status co...
```

[↑ Back to docs](cluster_manager_reader_impl_cpp_docs.md)

### `register_peer_task`

```
    Storage *storage_ptr = InfinityContext::instance().storage();
    std::shared_ptr<RegisterPeerTask> register_peer_task = nullptr;
    if (storage_...
```

[↑ Back to docs](cluster_manager_reader_impl_cpp_docs.md)

### `required`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](cluster_manager_reader_impl_cpp_docs.md)

### `reserve`

```
// Copyright(C) 2024 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](cluster_manager_reader_impl_cpp_docs.md)

### `reserved`

```
// Copyright(C) 2024 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](cluster_manager_reader_impl_cpp_docs.md)

### `return`

```
    if (this_node_.get() != nullptr) {
        return Status::ErrorInit("Init node as follower error: already initialized.");
    }
```

[↑ Back to docs](cluster_manager_reader_impl_cpp_docs.md)

### `rights`

```
// Copyright(C) 2024 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](cluster_manager_reader_impl_cpp_docs.md)


## S

### `See`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](cluster_manager_reader_impl_cpp_docs.md)

### `Send`

```

    client_to_leader_->Send(register_peer_task);
    register_peer_task->Wait();
```

[↑ Back to docs](cluster_manager_reader_impl_cpp_docs.md)

### `ServerConnected`

```

        if (!client_to_leader_->ServerConnected()) {
            // If peer_client was disconnected, try to reconnect to server.
```

[↑ Back to docs](cluster_manager_reader_impl_cpp_docs.md)

### `SetCurrentTransactionID`

```
    //    LOG_INFO(fmt::format("Replicated from leader: latest txn commit_ts: {}, latest txn id: {}", last_commit_ts, last_txn_id));
    //    storage...
```

[↑ Back to docs](cluster_manager_reader_impl_cpp_docs.md)

### `SetPeerNode`

```
    leader_node_->set_node_status(NodeStatus::kAlive);
    //    client_to_leader_->SetPeerNode(NodeRole::kLeader, register_peer_task->leader_name_, r...
```

[↑ Back to docs](cluster_manager_reader_impl_cpp_docs.md)

### `SetStartTS`

```
    //    storage_ptr->wal_manager()->UpdateCommitState(last_commit_ts, 0);
    //    storage_ptr->new_txn_manager()->SetStartTS(last_commit_ts);
    ...
```

[↑ Back to docs](cluster_manager_reader_impl_cpp_docs.md)

### `Start`

```
    //    client_to_leader_->SetPeerNode(NodeRole::kLeader, register_peer_task->leader_name_, register_peer_task->update_time_);
    // Start HB threa...
```

[↑ Back to docs](cluster_manager_reader_impl_cpp_docs.md)

### `Status`

```

Status ClusterManager::InitAsFollower(const std::string &node_name, const std::string &leader_ip, i64 leader_port) {

```

[↑ Back to docs](cluster_manager_reader_impl_cpp_docs.md)

### `Storage`

```
    // Register to leader, used by follower and learner
    Storage *storage_ptr = InfinityContext::instance().storage();
    std::shared_ptr<Register...
```

[↑ Back to docs](cluster_manager_reader_impl_cpp_docs.md)

### `second`

```
                                            config_ptr->PeerServerPort(),
                                            std::chrono::duration_cast<std::...
```

[↑ Back to docs](cluster_manager_reader_impl_cpp_docs.md)

### `seconds`

```
                                            config_ptr->PeerServerPort(),
                                            std::chrono::duration_cast<std::...
```

[↑ Back to docs](cluster_manager_reader_impl_cpp_docs.md)

### `send`

```
                                      hb_task->error_message_));
                leader_node_->set_node_status(hb_task->sender_status_);
            }...
```

[↑ Back to docs](cluster_manager_reader_impl_cpp_docs.md)

### `sender_status_`

```
                                      hb_task->error_message_));
                leader_node_->set_node_status(hb_task->sender_status_);
            }...
```

[↑ Back to docs](cluster_manager_reader_impl_cpp_docs.md)

### `sending`

```

            // Update heartbeat sending count
            this_node_->heartbeat_count_increase();
```

[↑ Back to docs](cluster_manager_reader_impl_cpp_docs.md)

### `server`

```
        if (!client_to_leader_->ServerConnected()) {
            // If peer_client was disconnected, try to reconnect to server.
            Status co...
```

[↑ Back to docs](cluster_manager_reader_impl_cpp_docs.md)

### `set`

```
    auto time_since_epoch = now.time_since_epoch();
    leader_node_->set_update_ts(std::chrono::duration_cast<std::chrono::seconds>(time_since_epoch)...
```

[↑ Back to docs](cluster_manager_reader_impl_cpp_docs.md)

### `set_heartbeat_interval`

```
    if (register_peer_task->heartbeat_interval_ == 0) {
        leader_node_->set_heartbeat_interval(1000); // 1000 ms by default
    } else {
```

[↑ Back to docs](cluster_manager_reader_impl_cpp_docs.md)

### `set_leader_term`

```
            leader_node_->set_update_ts(std::chrono::duration_cast<std::chrono::seconds>(hb_time_since_epoch).count());
            leader_node_->set_...
```

[↑ Back to docs](cluster_manager_reader_impl_cpp_docs.md)

### `set_node_ip`

```
            iter->second->set_txn_ts(node_info->txn_ts());
            iter->second->set_node_ip(node_info->node_ip());
            iter->second->set_...
```

[↑ Back to docs](cluster_manager_reader_impl_cpp_docs.md)

### `set_node_name`

```
    leader_node_->set_update_ts(std::chrono::duration_cast<std::chrono::seconds>(time_since_epoch).count());
    leader_node_->set_node_name(register_...
```

[↑ Back to docs](cluster_manager_reader_impl_cpp_docs.md)

### `set_node_port`

```
            iter->second->set_node_ip(node_info->node_ip());
            iter->second->set_node_port(node_info->node_port());
            iter->second...
```

[↑ Back to docs](cluster_manager_reader_impl_cpp_docs.md)

### `set_node_role`

```
            iter->second->set_node_port(node_info->node_port());
            iter->second->set_node_role(node_info->node_role());
            iter->se...
```

[↑ Back to docs](cluster_manager_reader_impl_cpp_docs.md)

### `set_node_status`

```
    leader_node_->set_node_name(register_peer_task->leader_name_);
    leader_node_->set_node_status(NodeStatus::kAlive);
    //    client_to_leader_-...
```

[↑ Back to docs](cluster_manager_reader_impl_cpp_docs.md)

### `set_txn_ts`

```
        } else {
            iter->second->set_txn_ts(node_info->txn_ts());
            iter->second->set_node_ip(node_info->node_ip());
```

[↑ Back to docs](cluster_manager_reader_impl_cpp_docs.md)

### `set_update_ts`

```
    auto time_since_epoch = now.time_since_epoch();
    leader_node_->set_update_ts(std::chrono::duration_cast<std::chrono::seconds>(time_since_epoch)...
```

[↑ Back to docs](cluster_manager_reader_impl_cpp_docs.md)

### `shared_ptr`

```
    Storage *storage_ptr = InfinityContext::instance().storage();
    std::shared_ptr<RegisterPeerTask> register_peer_task = nullptr;
    if (storage_...
```

[↑ Back to docs](cluster_manager_reader_impl_cpp_docs.md)

### `size`

```
    std::unordered_map<std::string, bool> exist_node_name_map;
    exist_node_name_map.reserve(other_node_map_.size());
    for (const auto &node_pair...
```

[↑ Back to docs](cluster_manager_reader_impl_cpp_docs.md)

### `software`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](cluster_manager_reader_impl_cpp_docs.md)

### `specific`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](cluster_manager_reader_impl_cpp_docs.md)

### `static_cast`

```
    if (register_peer_task->error_code_ != 0) {
        status.code_ = static_cast<ErrorCode>(register_peer_task->error_code_);
        status.msg_ = ...
```

[↑ Back to docs](cluster_manager_reader_impl_cpp_docs.md)

### `status`

```
    leader_node_ = std::make_shared<NodeInfo>(NodeRole::kLeader, leader_ip, leader_port);
    Status client_status = Status::OK();
    std::tie(client...
```

[↑ Back to docs](cluster_manager_reader_impl_cpp_docs.md)

### `std`

```

import std;

```

[↑ Back to docs](cluster_manager_reader_impl_cpp_docs.md)

### `storage`

```
    // Register to leader, used by follower and learner
    Storage *storage_ptr = InfinityContext::instance().storage();
    std::shared_ptr<Register...
```

[↑ Back to docs](cluster_manager_reader_impl_cpp_docs.md)

### `storage_ptr`

```
    // Register to leader, used by follower and learner
    Storage *storage_ptr = InfinityContext::instance().storage();
    std::shared_ptr<Register...
```

[↑ Back to docs](cluster_manager_reader_impl_cpp_docs.md)

### `string`

```

Status ClusterManager::InitAsFollower(const std::string &node_name, const std::string &leader_ip, i64 leader_port) {

```

[↑ Back to docs](cluster_manager_reader_impl_cpp_docs.md)

### `sync_from_leader_`

```
    //        last_commit_ts = entry->commit_ts_;
    //        ReplayWalOptions options{.on_startup_ = false, .is_replay_ = false, .sync_from_leader_...
```

[↑ Back to docs](cluster_manager_reader_impl_cpp_docs.md)

### `synced_logs`

```

Status ClusterManager::ApplySyncedLogNolock(const std::vector<std::string> &synced_logs) {
    //    Storage *storage_ptr = InfinityContext::instance...
```

[↑ Back to docs](cluster_manager_reader_impl_cpp_docs.md)

### `system_clock`

```
    Config *config_ptr = InfinityContext::instance().config();
    auto now = std::chrono::system_clock::now();
    auto time_since_epoch = now.time_s...
```

[↑ Back to docs](cluster_manager_reader_impl_cpp_docs.md)


## T

### `ToString`

```
    //        std::shared_ptr<WalEntry> entry = WalEntry::ReadAdv(ptr, entry_size);
    //        LOG_DEBUG(fmt::format("WAL Entry: {}", entry->ToStri...
```

[↑ Back to docs](cluster_manager_reader_impl_cpp_docs.md)

### `TransactionID`

```
    //    WalManager *wal_manager = storage_ptr->wal_manager();
    //    TransactionID last_txn_id = 0;
    //    TxnTimeStamp last_commit_ts = 0;
```

[↑ Back to docs](cluster_manager_reader_impl_cpp_docs.md)

### `TxnTimeStamp`

```
    //    TransactionID last_txn_id = 0;
    //    TxnTimeStamp last_commit_ts = 0;
    //    for (auto &log_str : synced_logs) {
```

[↑ Back to docs](cluster_manager_reader_impl_cpp_docs.md)

### `the`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](cluster_manager_reader_impl_cpp_docs.md)

### `this`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](cluster_manager_reader_impl_cpp_docs.md)

### `this_node_`

```
    std::unique_lock<std::mutex> cluster_lock(cluster_mutex_);
    if (this_node_.get() != nullptr) {
        return Status::ErrorInit("Init node as f...
```

[↑ Back to docs](cluster_manager_reader_impl_cpp_docs.md)

### `this_node_ip`

```
            NodeRole this_node_role = this_node_->node_role();
            std::string this_node_ip = this_node_->node_ip();
            i64 this_node...
```

[↑ Back to docs](cluster_manager_reader_impl_cpp_docs.md)

### `this_node_name`

```

            std::string this_node_name = this_node_->node_name();
            NodeRole this_node_role = this_node_->node_role();
```

[↑ Back to docs](cluster_manager_reader_impl_cpp_docs.md)

### `this_node_port`

```
            std::string this_node_ip = this_node_->node_ip();
            i64 this_node_port = this_node_->node_port();

```

[↑ Back to docs](cluster_manager_reader_impl_cpp_docs.md)

### `this_node_role`

```
            std::string this_node_name = this_node_->node_name();
            NodeRole this_node_role = this_node_->node_role();
            std::stri...
```

[↑ Back to docs](cluster_manager_reader_impl_cpp_docs.md)

### `thread`

```
    this->hb_running_ = true;
    hb_periodic_thread_ = std::make_shared<std::thread>([this] { this->HeartBeatToLeaderThread(); });
    return status;
```

[↑ Back to docs](cluster_manager_reader_impl_cpp_docs.md)

### `tie`

```
    Status client_status = Status::OK();
    std::tie(client_to_leader_, client_status) = ClusterManager::ConnectToServerNoLock(node_name, leader_ip, ...
```

[↑ Back to docs](cluster_manager_reader_impl_cpp_docs.md)

### `time`

```
    auto now = std::chrono::system_clock::now();
    auto time_since_epoch = now.time_since_epoch();

```

[↑ Back to docs](cluster_manager_reader_impl_cpp_docs.md)

### `time_since_epoch`

```
    auto now = std::chrono::system_clock::now();
    auto time_since_epoch = now.time_since_epoch();

```

[↑ Back to docs](cluster_manager_reader_impl_cpp_docs.md)

### `true`

```

    this->hb_running_ = true;
    hb_periodic_thread_ = std::make_shared<std::thread>([this] { this->HeartBeatToLeaderThread(); });
```

[↑ Back to docs](cluster_manager_reader_impl_cpp_docs.md)

### `try`

```
        if (!client_to_leader_->ServerConnected()) {
            // If peer_client was disconnected, try to reconnect to server.
            Status co...
```

[↑ Back to docs](cluster_manager_reader_impl_cpp_docs.md)

### `txn`

```
            std::make_shared<RegisterPeerTask>(this_node_->node_name(), this_node_->node_role(), this_node_->node_ip(), this_node_->node_port(), 0);
 ...
```

[↑ Back to docs](cluster_manager_reader_impl_cpp_docs.md)

### `txn_id_`

```
    //        LOG_DEBUG(fmt::format("WAL Entry: {}", entry->ToString()));
    //        last_txn_id = entry->txn_id_;
    //        last_commit_ts = e...
```

[↑ Back to docs](cluster_manager_reader_impl_cpp_docs.md)

### `txn_manager`

```
            std::make_shared<RegisterPeerTask>(this_node_->node_name(), this_node_->node_role(), this_node_->node_ip(), this_node_->node_port(), 0);
 ...
```

[↑ Back to docs](cluster_manager_reader_impl_cpp_docs.md)

### `txn_ts`

```
        } else {
            iter->second->set_txn_ts(node_info->txn_ts());
            iter->second->set_node_ip(node_info->node_ip());
```

[↑ Back to docs](cluster_manager_reader_impl_cpp_docs.md)


## U

### `UnInit`

```
        if (!hb_running_) {
            // UnInit cluster manager will set hb_running_ false;
            break;
```

[↑ Back to docs](cluster_manager_reader_impl_cpp_docs.md)

### `Unless`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](cluster_manager_reader_impl_cpp_docs.md)

### `UnrecoverableError`

```
    //                if (cmd->GetType() == WalCommandType::CHECKPOINT) {
    //                    UnrecoverableError("Expect non-checkpoint log");
 ...
```

[↑ Back to docs](cluster_manager_reader_impl_cpp_docs.md)

### `UnregisterPeerTask`

```
            // Leader is alive, need to unregister
            std::shared_ptr<UnregisterPeerTask> unregister_task = std::make_shared<UnregisterPeerTa...
```

[↑ Back to docs](cluster_manager_reader_impl_cpp_docs.md)

### `UnregisterToLeaderNoLock`

```

Status ClusterManager::UnregisterToLeaderNoLock() {
    Status status = Status::OK();
```

[↑ Back to docs](cluster_manager_reader_impl_cpp_docs.md)

### `Update`

```

        // Update latest update time
        auto hb_now = std::chrono::system_clock::now();
```

[↑ Back to docs](cluster_manager_reader_impl_cpp_docs.md)

### `UpdateCommitState`

```
    //    storage_ptr->new_txn_manager()->SetCurrentTransactionID(last_txn_id);
    //    storage_ptr->wal_manager()->UpdateCommitState(last_commit_ts...
```

[↑ Back to docs](cluster_manager_reader_impl_cpp_docs.md)

### `UpdateNodeInfoNoLock`

```
            // Update the non-leader node info from leader
            UpdateNodeInfoNoLock(hb_task->other_nodes_);

```

[↑ Back to docs](cluster_manager_reader_impl_cpp_docs.md)

### `under`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](cluster_manager_reader_impl_cpp_docs.md)

### `unique_lock`

```

    std::unique_lock<std::mutex> cluster_lock(cluster_mutex_);
    if (this_node_.get() != nullptr) {
```

[↑ Back to docs](cluster_manager_reader_impl_cpp_docs.md)

### `unordered_map`

```
    // Only follower and learner will use this function.
    std::unordered_map<std::string, bool> exist_node_name_map;
    exist_node_name_map.reserv...
```

[↑ Back to docs](cluster_manager_reader_impl_cpp_docs.md)

### `unregister`

```
        if (leader_node_->node_status() == NodeStatus::kAlive) {
            // Leader is alive, need to unregister
            std::shared_ptr<Unregi...
```

[↑ Back to docs](cluster_manager_reader_impl_cpp_docs.md)

### `unregister_task`

```
            // Leader is alive, need to unregister
            std::shared_ptr<UnregisterPeerTask> unregister_task = std::make_shared<UnregisterPeerTa...
```

[↑ Back to docs](cluster_manager_reader_impl_cpp_docs.md)

### `update`

```
    auto time_since_epoch = now.time_since_epoch();
    leader_node_->set_update_ts(std::chrono::duration_cast<std::chrono::seconds>(time_since_epoch)...
```

[↑ Back to docs](cluster_manager_reader_impl_cpp_docs.md)

### `update_time_`

```
    leader_node_->set_node_status(NodeStatus::kAlive);
    //    client_to_leader_->SetPeerNode(NodeRole::kLeader, register_peer_task->leader_name_, r...
```

[↑ Back to docs](cluster_manager_reader_impl_cpp_docs.md)

### `use`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](cluster_manager_reader_impl_cpp_docs.md)

### `used`

```
Status ClusterManager::RegisterToLeaderNoLock() {
    // Register to leader, used by follower and learner
    Storage *storage_ptr = InfinityContext::...
```

[↑ Back to docs](cluster_manager_reader_impl_cpp_docs.md)


## V

### `Version`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](cluster_manager_reader_impl_cpp_docs.md)

### `vector`

```

Status ClusterManager::UpdateNodeInfoNoLock(const std::vector<std::shared_ptr<NodeInfo>> &info_of_nodes) {
    // Only follower and learner will use ...
```

[↑ Back to docs](cluster_manager_reader_impl_cpp_docs.md)

### `void`

```

void ClusterManager::HeartBeatToLeaderThread() {
    // Heartbeat interval
```

[↑ Back to docs](cluster_manager_reader_impl_cpp_docs.md)


## W

### `WAL`

```
    //        std::shared_ptr<WalEntry> entry = WalEntry::ReadAdv(ptr, entry_size);
    //        LOG_DEBUG(fmt::format("WAL Entry: {}", entry->ToStri...
```

[↑ Back to docs](cluster_manager_reader_impl_cpp_docs.md)

### `WARRANTIES`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](cluster_manager_reader_impl_cpp_docs.md)

### `WITHOUT`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](cluster_manager_reader_impl_cpp_docs.md)

### `Wait`

```
    client_to_leader_->Send(register_peer_task);
    register_peer_task->Wait();

```

[↑ Back to docs](cluster_manager_reader_impl_cpp_docs.md)

### `WalCommandType`

```
    //            if (is_checkpoint) {
    //                if (cmd->GetType() != WalCommandType::CHECKPOINT) {
    //                    is_checkpoi...
```

[↑ Back to docs](cluster_manager_reader_impl_cpp_docs.md)

### `WalEntry`

```
    //        const char *ptr = log_str.data();
    //        std::shared_ptr<WalEntry> entry = WalEntry::ReadAdv(ptr, entry_size);
    //        LOG_...
```

[↑ Back to docs](cluster_manager_reader_impl_cpp_docs.md)

### `WalManager`

```
    //    Storage *storage_ptr = InfinityContext::instance().storage();
    //    WalManager *wal_manager = storage_ptr->wal_manager();
    //    Tran...
```

[↑ Back to docs](cluster_manager_reader_impl_cpp_docs.md)

### `wait_for`

```
        std::unique_lock hb_lock(this->hb_mutex_);
        this->hb_cv_.wait_for(hb_lock, hb_interval, [&] { return !this->hb_running_; });
        if...
```

[↑ Back to docs](cluster_manager_reader_impl_cpp_docs.md)

### `wal_manager`

```
    //    Storage *storage_ptr = InfinityContext::instance().storage();
    //    WalManager *wal_manager = storage_ptr->wal_manager();
    //    Tran...
```

[↑ Back to docs](cluster_manager_reader_impl_cpp_docs.md)

### `was`

```
        if (!client_to_leader_->ServerConnected()) {
            // If peer_client was disconnected, try to reconnect to server.
            Status co...
```

[↑ Back to docs](cluster_manager_reader_impl_cpp_docs.md)

### `while`

```
    //    Storage *storage_ptr = InfinityContext::instance().storage();
    while (true) {
        std::unique_lock hb_lock(this->hb_mutex_);
```

[↑ Back to docs](cluster_manager_reader_impl_cpp_docs.md)

### `will`

```
        if (!hb_running_) {
            // UnInit cluster manager will set hb_running_ false;
            break;
```

[↑ Back to docs](cluster_manager_reader_impl_cpp_docs.md)

### `with`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](cluster_manager_reader_impl_cpp_docs.md)

### `writing`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](cluster_manager_reader_impl_cpp_docs.md)

### `www`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](cluster_manager_reader_impl_cpp_docs.md)


## Y

### `You`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](cluster_manager_reader_impl_cpp_docs.md)

### `you`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](cluster_manager_reader_impl_cpp_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
