# Keywords Index: cluster_manager_impl.cpp

**Source:** `src/main/cluster_manager_impl.cpp`
**Total Keywords:** 156

---


## A

### `ADMIN`

```
std::vector<std::shared_ptr<NodeInfo>> ClusterManager::ListNodes() const {
    // ADMIN SHOW NODES;
    std::unique_lock<std::mutex> cluster_lock(clus...
```

[↑ Back to docs](cluster_manager_impl_cpp_docs.md)

### `ANY`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](cluster_manager_impl_cpp_docs.md)

### `All`

```
// Copyright(C) 2024 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](cluster_manager_impl_cpp_docs.md)

### `Apache`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](cluster_manager_impl_cpp_docs.md)

### `admin_statement`

```

import admin_statement;
import global_resource_usage;
```

[↑ Back to docs](cluster_manager_impl_cpp_docs.md)

### `agreed`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](cluster_manager_impl_cpp_docs.md)

### `and`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](cluster_manager_impl_cpp_docs.md)

### `apache`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](cluster_manager_impl_cpp_docs.md)

### `applicable`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](cluster_manager_impl_cpp_docs.md)

### `auto`

```

    for (const auto &reader_client_pair : reader_client_map_) {
        clients_for_cleanup_.emplace_back(reader_client_pair.second);
```

[↑ Back to docs](cluster_manager_impl_cpp_docs.md)


## B

### `BASIS`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](cluster_manager_impl_cpp_docs.md)

### `bool`

```

Status ClusterManager::UnInit(bool not_unregister) {
    if (hb_periodic_thread_.get() != nullptr) {
```

[↑ Back to docs](cluster_manager_impl_cpp_docs.md)

### `break`

```
                UnInitFromAdminNoLock();
                break;
            }
```

[↑ Back to docs](cluster_manager_impl_cpp_docs.md)


## C

### `CONDITIONS`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](cluster_manager_impl_cpp_docs.md)

### `ClusterManager`

```

ClusterManager::ClusterManager() {
#ifdef INFINITY_DEBUG
```

[↑ Back to docs](cluster_manager_impl_cpp_docs.md)

### `ConnectToServerNoLock`

```
std::tuple<std::shared_ptr<PeerClient>, Status>
ClusterManager::ConnectToServerNoLock(const std::string &from_node_name, const std::string &server_ip,...
```

[↑ Back to docs](cluster_manager_impl_cpp_docs.md)

### `Copyright`

```
// Copyright(C) 2024 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](cluster_manager_impl_cpp_docs.md)

### `case`

```
        switch (current_node_role_) {
            case NodeRole::kAdmin: {
                UnInitFromAdminNoLock();
```

[↑ Back to docs](cluster_manager_impl_cpp_docs.md)

### `clear`

```
ClusterManager::~ClusterManager() {
    other_node_map_.clear();
    this_node_.reset();
```

[↑ Back to docs](cluster_manager_impl_cpp_docs.md)

### `client`

```
import :cluster_manager;
import :peer_thrift_client;
import :infinity_exception;
```

[↑ Back to docs](cluster_manager_impl_cpp_docs.md)

### `client_status`

```
    std::shared_ptr<PeerClient> client = std::make_shared<PeerClient>(from_node_name, server_ip, server_port);
    Status client_status = client->Init...
```

[↑ Back to docs](cluster_manager_impl_cpp_docs.md)

### `client_to_leader_`

```
    this_node_.reset();
    if (client_to_leader_.get() != nullptr) {
        client_to_leader_->UnInit(true);
```

[↑ Back to docs](cluster_manager_impl_cpp_docs.md)

### `clients_for_cleanup_`

```
    for (const auto &reader_client_pair : reader_client_map_) {
        clients_for_cleanup_.emplace_back(reader_client_pair.second);
    }
```

[↑ Back to docs](cluster_manager_impl_cpp_docs.md)

### `cluster_lock`

```
    {
        std::unique_lock<std::mutex> cluster_lock(cluster_mutex_);
        switch (current_node_role_) {
```

[↑ Back to docs](cluster_manager_impl_cpp_docs.md)

### `cluster_manager`

```

module infinity_core:cluster_manager.impl;

```

[↑ Back to docs](cluster_manager_impl_cpp_docs.md)

### `cluster_mutex_`

```
    {
        std::unique_lock<std::mutex> cluster_lock(cluster_mutex_);
        switch (current_node_role_) {
```

[↑ Back to docs](cluster_manager_impl_cpp_docs.md)

### `compliance`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](cluster_manager_impl_cpp_docs.md)

### `const`

```

    for (const auto &reader_client_pair : reader_client_map_) {
        clients_for_cleanup_.emplace_back(reader_client_pair.second);
```

[↑ Back to docs](cluster_manager_impl_cpp_docs.md)

### `copy`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](cluster_manager_impl_cpp_docs.md)

### `current_node_role_`

```
        std::unique_lock<std::mutex> cluster_lock(cluster_mutex_);
        switch (current_node_role_) {
            case NodeRole::kAdmin: {
```

[↑ Back to docs](cluster_manager_impl_cpp_docs.md)


## D

### `DecrObjectCount`

```
#ifdef INFINITY_DEBUG
    GlobalResourceUsage::DecrObjectCount("ClusterManager");
#endif
```

[↑ Back to docs](cluster_manager_impl_cpp_docs.md)

### `distributed`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](cluster_manager_impl_cpp_docs.md)


## E

### `Error`

```
    if (current_node_role_ == NodeRole::kAdmin or current_node_role_ == NodeRole::kStandalone or current_node_role_ == NodeRole::kUnInitialized) {
   ...
```

[↑ Back to docs](cluster_manager_impl_cpp_docs.md)

### `either`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](cluster_manager_impl_cpp_docs.md)

### `emplace_back`

```
    for (const auto &reader_client_pair : reader_client_map_) {
        clients_for_cleanup_.emplace_back(reader_client_pair.second);
    }
```

[↑ Back to docs](cluster_manager_impl_cpp_docs.md)

### `end`

```
    GlobalResourceUsage::IncrObjectCount("ClusterManager");
#endif
}
```

[↑ Back to docs](cluster_manager_impl_cpp_docs.md)

### `endif`

```
    GlobalResourceUsage::IncrObjectCount("ClusterManager");
#endif
}
```

[↑ Back to docs](cluster_manager_impl_cpp_docs.md)

### `except`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](cluster_manager_impl_cpp_docs.md)

### `express`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](cluster_manager_impl_cpp_docs.md)


## F

### `false`

```
            std::lock_guard hb_lock(hb_mutex_);
            hb_running_ = false;
            hb_cv_.notify_all();
```

[↑ Back to docs](cluster_manager_impl_cpp_docs.md)

### `file`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](cluster_manager_impl_cpp_docs.md)

### `find`

```

    auto iter = other_node_map_.find(node_name);
    if (iter == other_node_map_.end()) {
```

[↑ Back to docs](cluster_manager_impl_cpp_docs.md)

### `for`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](cluster_manager_impl_cpp_docs.md)

### `from_node_name`

```
std::tuple<std::shared_ptr<PeerClient>, Status>
ClusterManager::ConnectToServerNoLock(const std::string &from_node_name, const std::string &server_ip,...
```

[↑ Back to docs](cluster_manager_impl_cpp_docs.md)


## G

### `GetNodeInfoByName`

```

std::tuple<Status, std::shared_ptr<NodeInfo>> ClusterManager::GetNodeInfoByName(const std::string &node_name) const {
    std::unique_lock<std::mutex...
```

[↑ Back to docs](cluster_manager_impl_cpp_docs.md)

### `GlobalResourceUsage`

```
#ifdef INFINITY_DEBUG
    GlobalResourceUsage::IncrObjectCount("ClusterManager");
#endif
```

[↑ Back to docs](cluster_manager_impl_cpp_docs.md)

### `get`

```
    this_node_.reset();
    if (client_to_leader_.get() != nullptr) {
        client_to_leader_->UnInit(true);
```

[↑ Back to docs](cluster_manager_impl_cpp_docs.md)

### `global_resource_usage`

```
import admin_statement;
import global_resource_usage;

```

[↑ Back to docs](cluster_manager_impl_cpp_docs.md)

### `governing`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](cluster_manager_impl_cpp_docs.md)


## H

### `hb_cv_`

```
            hb_running_ = false;
            hb_cv_.notify_all();
        }
```

[↑ Back to docs](cluster_manager_impl_cpp_docs.md)

### `hb_lock`

```
        {
            std::lock_guard hb_lock(hb_mutex_);
            hb_running_ = false;
```

[↑ Back to docs](cluster_manager_impl_cpp_docs.md)

### `hb_mutex_`

```
        {
            std::lock_guard hb_lock(hb_mutex_);
            hb_running_ = false;
```

[↑ Back to docs](cluster_manager_impl_cpp_docs.md)

### `hb_periodic_thread_`

```
Status ClusterManager::UnInit(bool not_unregister) {
    if (hb_periodic_thread_.get() != nullptr) {
        {
```

[↑ Back to docs](cluster_manager_impl_cpp_docs.md)

### `hb_running_`

```
            std::lock_guard hb_lock(hb_mutex_);
            hb_running_ = false;
            hb_cv_.notify_all();
```

[↑ Back to docs](cluster_manager_impl_cpp_docs.md)

### `https`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](cluster_manager_impl_cpp_docs.md)


## I

### `INFINITY_DEBUG`

```
ClusterManager::ClusterManager() {
#ifdef INFINITY_DEBUG
    GlobalResourceUsage::IncrObjectCount("ClusterManager");
```

[↑ Back to docs](cluster_manager_impl_cpp_docs.md)

### `Inc`

```
// Copyright(C) 2024 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](cluster_manager_impl_cpp_docs.md)

### `IncrObjectCount`

```
#ifdef INFINITY_DEBUG
    GlobalResourceUsage::IncrObjectCount("ClusterManager");
#endif
```

[↑ Back to docs](cluster_manager_impl_cpp_docs.md)

### `InfiniFlow`

```
// Copyright(C) 2024 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](cluster_manager_impl_cpp_docs.md)

### `Init`

```
    if (client_to_leader_.get() != nullptr) {
        client_to_leader_->UnInit(true);
    }
```

[↑ Back to docs](cluster_manager_impl_cpp_docs.md)

### `i64`

```
std::tuple<std::shared_ptr<PeerClient>, Status>
ClusterManager::ConnectToServerNoLock(const std::string &from_node_name, const std::string &server_ip,...
```

[↑ Back to docs](cluster_manager_impl_cpp_docs.md)

### `ifdef`

```
ClusterManager::ClusterManager() {
#ifdef INFINITY_DEBUG
    GlobalResourceUsage::IncrObjectCount("ClusterManager");
```

[↑ Back to docs](cluster_manager_impl_cpp_docs.md)

### `impl`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](cluster_manager_impl_cpp_docs.md)

### `implied`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](cluster_manager_impl_cpp_docs.md)

### `import`

```

import :cluster_manager;
import :peer_thrift_client;
```

[↑ Back to docs](cluster_manager_impl_cpp_docs.md)

### `infinity`

```

module infinity_core:cluster_manager.impl;

```

[↑ Back to docs](cluster_manager_impl_cpp_docs.md)

### `infinity_core`

```

module infinity_core:cluster_manager.impl;

```

[↑ Back to docs](cluster_manager_impl_cpp_docs.md)

### `infinity_exception`

```
import :peer_thrift_client;
import :infinity_exception;

```

[↑ Back to docs](cluster_manager_impl_cpp_docs.md)

### `iter`

```

    auto iter = other_node_map_.find(node_name);
    if (iter == other_node_map_.end()) {
```

[↑ Back to docs](cluster_manager_impl_cpp_docs.md)


## J

### `join`

```
        }
        hb_periodic_thread_->join();
        hb_periodic_thread_.reset();
```

[↑ Back to docs](cluster_manager_impl_cpp_docs.md)


## K

### `KIND`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](cluster_manager_impl_cpp_docs.md)


## L

### `LICENSE`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](cluster_manager_impl_cpp_docs.md)

### `License`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](cluster_manager_impl_cpp_docs.md)

### `Licensed`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](cluster_manager_impl_cpp_docs.md)

### `ListNodes`

```

std::vector<std::shared_ptr<NodeInfo>> ClusterManager::ListNodes() const {
    // ADMIN SHOW NODES;
```

[↑ Back to docs](cluster_manager_impl_cpp_docs.md)

### `language`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](cluster_manager_impl_cpp_docs.md)

### `law`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](cluster_manager_impl_cpp_docs.md)

### `leader`

```
    this_node_.reset();
    if (client_to_leader_.get() != nullptr) {
        client_to_leader_->UnInit(true);
```

[↑ Back to docs](cluster_manager_impl_cpp_docs.md)

### `leader_node_`

```
    other_node_map_.clear();
    leader_node_.reset();
    this_node_.reset();
```

[↑ Back to docs](cluster_manager_impl_cpp_docs.md)

### `licenses`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](cluster_manager_impl_cpp_docs.md)

### `limitations`

```
// See the License for the specific language governing permissions and
// limitations under the License.

```

[↑ Back to docs](cluster_manager_impl_cpp_docs.md)

### `lock_guard`

```
        {
            std::lock_guard hb_lock(hb_mutex_);
            hb_running_ = false;
```

[↑ Back to docs](cluster_manager_impl_cpp_docs.md)

### `logs_to_sync_`

```
    reader_client_map_.clear();
    logs_to_sync_.clear();

```

[↑ Back to docs](cluster_manager_impl_cpp_docs.md)


## M

### `make_shared`

```
ClusterManager::ConnectToServerNoLock(const std::string &from_node_name, const std::string &server_ip, i64 server_port) {
    std::shared_ptr<PeerClie...
```

[↑ Back to docs](cluster_manager_impl_cpp_docs.md)

### `may`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](cluster_manager_impl_cpp_docs.md)

### `module`

```

module infinity_core:cluster_manager.impl;

```

[↑ Back to docs](cluster_manager_impl_cpp_docs.md)

### `mutex`

```
        {
            std::lock_guard hb_lock(hb_mutex_);
            hb_running_ = false;
```

[↑ Back to docs](cluster_manager_impl_cpp_docs.md)


## N

### `NODE`

```
std::vector<std::shared_ptr<NodeInfo>> ClusterManager::ListNodes() const {
    // ADMIN SHOW NODES;
    std::unique_lock<std::mutex> cluster_lock(clus...
```

[↑ Back to docs](cluster_manager_impl_cpp_docs.md)

### `NODES`

```
std::vector<std::shared_ptr<NodeInfo>> ClusterManager::ListNodes() const {
    // ADMIN SHOW NODES;
    std::unique_lock<std::mutex> cluster_lock(clus...
```

[↑ Back to docs](cluster_manager_impl_cpp_docs.md)

### `NodeInfo`

```

std::vector<std::shared_ptr<NodeInfo>> ClusterManager::ListNodes() const {
    // ADMIN SHOW NODES;
```

[↑ Back to docs](cluster_manager_impl_cpp_docs.md)

### `NodeRole`

```
        switch (current_node_role_) {
            case NodeRole::kAdmin: {
                UnInitFromAdminNoLock();
```

[↑ Back to docs](cluster_manager_impl_cpp_docs.md)

### `NotExistNode`

```
    if (iter == other_node_map_.end()) {
        return {Status::NotExistNode(node_name), nullptr};
    }
```

[↑ Back to docs](cluster_manager_impl_cpp_docs.md)

### `namespace`

```

namespace infinity {

```

[↑ Back to docs](cluster_manager_impl_cpp_docs.md)

### `node`

```
ClusterManager::~ClusterManager() {
    other_node_map_.clear();
    this_node_.reset();
```

[↑ Back to docs](cluster_manager_impl_cpp_docs.md)

### `node_info_pair`

```
    }
    for (const auto &node_info_pair : other_node_map_) {
        result.emplace_back(node_info_pair.second);
```

[↑ Back to docs](cluster_manager_impl_cpp_docs.md)

### `node_name`

```
std::tuple<std::shared_ptr<PeerClient>, Status>
ClusterManager::ConnectToServerNoLock(const std::string &from_node_name, const std::string &server_ip,...
```

[↑ Back to docs](cluster_manager_impl_cpp_docs.md)

### `not`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](cluster_manager_impl_cpp_docs.md)

### `not_unregister`

```

Status ClusterManager::UnInit(bool not_unregister) {
    if (hb_periodic_thread_.get() != nullptr) {
```

[↑ Back to docs](cluster_manager_impl_cpp_docs.md)

### `notify_all`

```
            hb_running_ = false;
            hb_cv_.notify_all();
        }
```

[↑ Back to docs](cluster_manager_impl_cpp_docs.md)

### `nullptr`

```
    this_node_.reset();
    if (client_to_leader_.get() != nullptr) {
        client_to_leader_->UnInit(true);
```

[↑ Back to docs](cluster_manager_impl_cpp_docs.md)


## O

### `obtain`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](cluster_manager_impl_cpp_docs.md)

### `org`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](cluster_manager_impl_cpp_docs.md)

### `other_node_map_`

```
ClusterManager::~ClusterManager() {
    other_node_map_.clear();
    this_node_.reset();
```

[↑ Back to docs](cluster_manager_impl_cpp_docs.md)


## P

### `PeerClient`

```

std::tuple<std::shared_ptr<PeerClient>, Status>
ClusterManager::ConnectToServerNoLock(const std::string &from_node_name, const std::string &server_ip...
```

[↑ Back to docs](cluster_manager_impl_cpp_docs.md)

### `peer_thrift_client`

```
import :cluster_manager;
import :peer_thrift_client;
import :infinity_exception;
```

[↑ Back to docs](cluster_manager_impl_cpp_docs.md)

### `permissions`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](cluster_manager_impl_cpp_docs.md)


## R

### `reader_client_map_`

```

    for (const auto &reader_client_pair : reader_client_map_) {
        clients_for_cleanup_.emplace_back(reader_client_pair.second);
```

[↑ Back to docs](cluster_manager_impl_cpp_docs.md)

### `reader_client_pair`

```

    for (const auto &reader_client_pair : reader_client_map_) {
        clients_for_cleanup_.emplace_back(reader_client_pair.second);
```

[↑ Back to docs](cluster_manager_impl_cpp_docs.md)

### `required`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](cluster_manager_impl_cpp_docs.md)

### `reserve`

```
// Copyright(C) 2024 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](cluster_manager_impl_cpp_docs.md)

### `reserved`

```
// Copyright(C) 2024 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](cluster_manager_impl_cpp_docs.md)

### `reset`

```
    other_node_map_.clear();
    this_node_.reset();
    if (client_to_leader_.get() != nullptr) {
```

[↑ Back to docs](cluster_manager_impl_cpp_docs.md)

### `result`

```
    std::unique_lock<std::mutex> cluster_lock(cluster_mutex_);
    std::vector<std::shared_ptr<NodeInfo>> result;
    result.reserve(other_node_map_.s...
```

[↑ Back to docs](cluster_manager_impl_cpp_docs.md)

### `return`

```

    return Status::OK();
}
```

[↑ Back to docs](cluster_manager_impl_cpp_docs.md)

### `rights`

```
// Copyright(C) 2024 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](cluster_manager_impl_cpp_docs.md)

### `role`

```
        std::unique_lock<std::mutex> cluster_lock(cluster_mutex_);
        switch (current_node_role_) {
            case NodeRole::kAdmin: {
```

[↑ Back to docs](cluster_manager_impl_cpp_docs.md)


## S

### `SHOW`

```
std::vector<std::shared_ptr<NodeInfo>> ClusterManager::ListNodes() const {
    // ADMIN SHOW NODES;
    std::unique_lock<std::mutex> cluster_lock(clus...
```

[↑ Back to docs](cluster_manager_impl_cpp_docs.md)

### `See`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](cluster_manager_impl_cpp_docs.md)

### `Show`

```
        if (node_name == leader_node_->node_name()) {
            // Show leader
            return {Status::OK(), leader_node_};
```

[↑ Back to docs](cluster_manager_impl_cpp_docs.md)

### `Status`

```

Status ClusterManager::UnInit(bool not_unregister) {
    if (hb_periodic_thread_.get() != nullptr) {
```

[↑ Back to docs](cluster_manager_impl_cpp_docs.md)

### `second`

```
    for (const auto &reader_client_pair : reader_client_map_) {
        clients_for_cleanup_.emplace_back(reader_client_pair.second);
    }
```

[↑ Back to docs](cluster_manager_impl_cpp_docs.md)

### `server_ip`

```
std::tuple<std::shared_ptr<PeerClient>, Status>
ClusterManager::ConnectToServerNoLock(const std::string &from_node_name, const std::string &server_ip,...
```

[↑ Back to docs](cluster_manager_impl_cpp_docs.md)

### `server_port`

```
std::tuple<std::shared_ptr<PeerClient>, Status>
ClusterManager::ConnectToServerNoLock(const std::string &from_node_name, const std::string &server_ip,...
```

[↑ Back to docs](cluster_manager_impl_cpp_docs.md)

### `shared_ptr`

```

std::tuple<std::shared_ptr<PeerClient>, Status>
ClusterManager::ConnectToServerNoLock(const std::string &from_node_name, const std::string &server_ip...
```

[↑ Back to docs](cluster_manager_impl_cpp_docs.md)

### `size`

```
    std::vector<std::shared_ptr<NodeInfo>> result;
    result.reserve(other_node_map_.size() + 2);
    result.emplace_back(this_node_);
```

[↑ Back to docs](cluster_manager_impl_cpp_docs.md)

### `software`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](cluster_manager_impl_cpp_docs.md)

### `specific`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](cluster_manager_impl_cpp_docs.md)

### `status`

```
    if (!not_unregister) {
        Status status = UnregisterToLeaderNoLock();
    }
```

[↑ Back to docs](cluster_manager_impl_cpp_docs.md)

### `std`

```

import std;

```

[↑ Back to docs](cluster_manager_impl_cpp_docs.md)

### `string`

```
std::tuple<std::shared_ptr<PeerClient>, Status>
ClusterManager::ConnectToServerNoLock(const std::string &from_node_name, const std::string &server_ip,...
```

[↑ Back to docs](cluster_manager_impl_cpp_docs.md)

### `switch`

```
        std::unique_lock<std::mutex> cluster_lock(cluster_mutex_);
        switch (current_node_role_) {
            case NodeRole::kAdmin: {
```

[↑ Back to docs](cluster_manager_impl_cpp_docs.md)


## T

### `ThisNode`

```

std::shared_ptr<NodeInfo> ClusterManager::ThisNode() const {
    // ADMIN SHOW NODE;
```

[↑ Back to docs](cluster_manager_impl_cpp_docs.md)

### `the`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](cluster_manager_impl_cpp_docs.md)

### `this`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](cluster_manager_impl_cpp_docs.md)

### `this_node_`

```
    other_node_map_.clear();
    this_node_.reset();
    if (client_to_leader_.get() != nullptr) {
```

[↑ Back to docs](cluster_manager_impl_cpp_docs.md)

### `true`

```
    if (client_to_leader_.get() != nullptr) {
        client_to_leader_->UnInit(true);
    }
```

[↑ Back to docs](cluster_manager_impl_cpp_docs.md)

### `tuple`

```

std::tuple<std::shared_ptr<PeerClient>, Status>
ClusterManager::ConnectToServerNoLock(const std::string &from_node_name, const std::string &server_ip...
```

[↑ Back to docs](cluster_manager_impl_cpp_docs.md)

### `type`

```
    if (current_node_role_ == NodeRole::kAdmin or current_node_role_ == NodeRole::kStandalone or current_node_role_ == NodeRole::kUnInitialized) {
   ...
```

[↑ Back to docs](cluster_manager_impl_cpp_docs.md)


## U

### `UnInit`

```
    if (client_to_leader_.get() != nullptr) {
        client_to_leader_->UnInit(true);
    }
```

[↑ Back to docs](cluster_manager_impl_cpp_docs.md)

### `UnInitFromAdminNoLock`

```
            case NodeRole::kAdmin: {
                UnInitFromAdminNoLock();
                break;
```

[↑ Back to docs](cluster_manager_impl_cpp_docs.md)

### `UnInitFromStandaloneNoLock`

```
            case NodeRole::kStandalone: {
                UnInitFromStandaloneNoLock();
                break;
```

[↑ Back to docs](cluster_manager_impl_cpp_docs.md)

### `Unless`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](cluster_manager_impl_cpp_docs.md)

### `UnrecoverableError`

```
    if (current_node_role_ == NodeRole::kAdmin or current_node_role_ == NodeRole::kStandalone or current_node_role_ == NodeRole::kUnInitialized) {
   ...
```

[↑ Back to docs](cluster_manager_impl_cpp_docs.md)

### `UnregisterToLeaderNoLock`

```
    if (!not_unregister) {
        Status status = UnregisterToLeaderNoLock();
    }
```

[↑ Back to docs](cluster_manager_impl_cpp_docs.md)

### `under`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](cluster_manager_impl_cpp_docs.md)

### `unique_lock`

```
    {
        std::unique_lock<std::mutex> cluster_lock(cluster_mutex_);
        switch (current_node_role_) {
```

[↑ Back to docs](cluster_manager_impl_cpp_docs.md)

### `use`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](cluster_manager_impl_cpp_docs.md)


## V

### `Version`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](cluster_manager_impl_cpp_docs.md)

### `vector`

```

std::vector<std::shared_ptr<NodeInfo>> ClusterManager::ListNodes() const {
    // ADMIN SHOW NODES;
```

[↑ Back to docs](cluster_manager_impl_cpp_docs.md)


## W

### `WARRANTIES`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](cluster_manager_impl_cpp_docs.md)

### `WITHOUT`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](cluster_manager_impl_cpp_docs.md)

### `with`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](cluster_manager_impl_cpp_docs.md)

### `writing`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](cluster_manager_impl_cpp_docs.md)

### `www`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](cluster_manager_impl_cpp_docs.md)


## Y

### `You`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](cluster_manager_impl_cpp_docs.md)

### `you`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](cluster_manager_impl_cpp_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
