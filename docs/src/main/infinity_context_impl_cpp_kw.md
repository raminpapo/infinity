# Keywords Index: infinity_context_impl.cpp

**Source:** `src/main/infinity_context_impl.cpp`
**Total Keywords:** 268

---


## A

### `ANY`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](infinity_context_impl_cpp_docs.md)

### `AddThriftServerFn`

```

void InfinityContext::AddThriftServerFn(std::function<void()> start_func, std::function<void()> stop_func) {
    start_servers_func_ = start_func;
```

[↑ Back to docs](infinity_context_impl_cpp_docs.md)

### `Admin`

```

    Status change_result = ChangeServerRole(NodeRole::kAdmin);
    if (!change_result.ok()) {
```

[↑ Back to docs](infinity_context_impl_cpp_docs.md)

### `All`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](infinity_context_impl_cpp_docs.md)

### `Apache`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](infinity_context_impl_cpp_docs.md)

### `admin`

```

import admin_statement;
import knn_expr;
```

[↑ Back to docs](infinity_context_impl_cpp_docs.md)

### `admin_flag`

```

void InfinityContext::InitPhase2(bool admin_flag) {

```

[↑ Back to docs](infinity_context_impl_cpp_docs.md)

### `admin_statement`

```

import admin_statement;
import knn_expr;
```

[↑ Back to docs](infinity_context_impl_cpp_docs.md)

### `agreed`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](infinity_context_impl_cpp_docs.md)

### `all`

```
    }
    InfinityContext::instance().config()->PrintAll(); // Print all configs
    status = Logger::Initialize(config_.get());
```

[↑ Back to docs](infinity_context_impl_cpp_docs.md)

### `already`

```
    if (GetServerRole() != NodeRole::kUnInitialized) {
        LOG_ERROR("Infinity is already initialized.");
        return;
```

[↑ Back to docs](infinity_context_impl_cpp_docs.md)

### `and`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](infinity_context_impl_cpp_docs.md)

### `apache`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](infinity_context_impl_cpp_docs.md)

### `applicable`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](infinity_context_impl_cpp_docs.md)

### `auto`

```
    config_ = std::make_unique<Config>();
    auto status = config_->Init(config_path, default_config);
    if (!status.ok()) {
```

[↑ Back to docs](infinity_context_impl_cpp_docs.md)


## B

### `BASIS`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](infinity_context_impl_cpp_docs.md)

### `before`

```
            if (cluster_manager_ != nullptr) {
                UnrecoverableError("Cluster manager was initialized before");
            }
```

[↑ Back to docs](infinity_context_impl_cpp_docs.md)

### `bool`

```

void InfinityContext::InitPhase2(bool admin_flag) {

```

[↑ Back to docs](infinity_context_impl_cpp_docs.md)

### `break`

```
            StartThriftServers();
            break;
        }
```

[↑ Back to docs](infinity_context_impl_cpp_docs.md)


## C

### `CONDITIONS`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](infinity_context_impl_cpp_docs.md)

### `CPULimit`

```

    resource_manager_ = std::make_unique<ResourceManager>(config_->CPULimit(), 0);

```

[↑ Back to docs](infinity_context_impl_cpp_docs.md)

### `Can`

```
                case NodeRole::kAdmin: {
                    return Status::InvalidNodeRole("Can't switch admin role to admin");
                }
```

[↑ Back to docs](infinity_context_impl_cpp_docs.md)

### `CantSwitchRole`

```
            if (target_role == NodeRole::kFollower) {
                return Status::CantSwitchRole(fmt::format("Can't switch node role: from {} to {}...
```

[↑ Back to docs](infinity_context_impl_cpp_docs.md)

### `ChangeServerRole`

```

    Status change_result = ChangeServerRole(NodeRole::kAdmin);
    if (!change_result.ok()) {
```

[↑ Back to docs](infinity_context_impl_cpp_docs.md)

### `CheckHeartBeat`

```
    } else if (target_role == NodeRole::kLeader) {
        cluster_manager_->CheckHeartBeat();
    }
```

[↑ Back to docs](infinity_context_impl_cpp_docs.md)

### `ClearSessionMap`

```
    // close all thrift sessions
    const auto removed_session_count = InfinityThriftService::ClearSessionMap();
    LOG_INFO(fmt::format("Removed {}...
```

[↑ Back to docs](infinity_context_impl_cpp_docs.md)

### `Cluster`

```
            if (cluster_manager_ != nullptr) {
                UnrecoverableError("Cluster manager was initialized before");
            }
```

[↑ Back to docs](infinity_context_impl_cpp_docs.md)

### `ClusterManager`

```
            }
            cluster_manager_ = std::make_unique<ClusterManager>();
            cluster_manager_->InitAsAdmin();
```

[↑ Back to docs](infinity_context_impl_cpp_docs.md)

### `Config`

```

void InfinityContext::InitPhase1(const std::shared_ptr<std::string> &config_path, DefaultConfig *default_config) {
    if (GetServerRole() != NodeRol...
```

[↑ Back to docs](infinity_context_impl_cpp_docs.md)

### `Copyright`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](infinity_context_impl_cpp_docs.md)

### `can`

```
            if (target_role != NodeRole::kAdmin) {
                auto status = Status::InvalidNodeRole("Un-init role can only be switch to Admin rol...
```

[↑ Back to docs](infinity_context_impl_cpp_docs.md)

### `case`

```
    switch (current_role) {
        case NodeRole::kUnInitialized: {
            if (target_role != NodeRole::kAdmin) {
```

[↑ Back to docs](infinity_context_impl_cpp_docs.md)

### `change_result`

```

    Status change_result = ChangeServerRole(NodeRole::kAdmin);
    if (!change_result.ok()) {
```

[↑ Back to docs](infinity_context_impl_cpp_docs.md)

### `change_to_standalone`

```
    if (config_->ServerMode() == "standalone") {
        auto change_to_standalone = ChangeServerRole(NodeRole::kStandalone);
        if (!change_to_s...
```

[↑ Back to docs](infinity_context_impl_cpp_docs.md)

### `close`

```
    }
    // close all thrift sessions
    const auto removed_session_count = InfinityThriftService::ClearSessionMap();
```

[↑ Back to docs](infinity_context_impl_cpp_docs.md)

### `cluster`

```
NodeRole InfinityContext::GetServerRole() const {
    if (cluster_manager_ == nullptr) {
        return NodeRole::kUnInitialized;
```

[↑ Back to docs](infinity_context_impl_cpp_docs.md)

### `cluster_manager_`

```
NodeRole InfinityContext::GetServerRole() const {
    if (cluster_manager_ == nullptr) {
        return NodeRole::kUnInitialized;
```

[↑ Back to docs](infinity_context_impl_cpp_docs.md)

### `code`

```
        fmt::print("Error: {}\n", status.message());
        std::exit(static_cast<int>(status.code()));
    }
```

[↑ Back to docs](infinity_context_impl_cpp_docs.md)

### `commiting_thread_pool_`

```
    //    inverting_thread_pool_.stop(true);
    //    commiting_thread_pool_.stop(true);
    //    hnsw_build_thread_pool_.stop(true);
```

[↑ Back to docs](infinity_context_impl_cpp_docs.md)

### `compat`

```

import std.compat;

```

[↑ Back to docs](infinity_context_impl_cpp_docs.md)

### `compliance`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](infinity_context_impl_cpp_docs.md)

### `config`

```

void InfinityContext::InitPhase1(const std::shared_ptr<std::string> &config_path, DefaultConfig *default_config) {
    if (GetServerRole() != NodeRol...
```

[↑ Back to docs](infinity_context_impl_cpp_docs.md)

### `config_`

```

void InfinityContext::InitPhase1(const std::shared_ptr<std::string> &config_path, DefaultConfig *default_config) {
    if (GetServerRole() != NodeRol...
```

[↑ Back to docs](infinity_context_impl_cpp_docs.md)

### `config_path`

```

void InfinityContext::InitPhase1(const std::shared_ptr<std::string> &config_path, DefaultConfig *default_config) {
    if (GetServerRole() != NodeRol...
```

[↑ Back to docs](infinity_context_impl_cpp_docs.md)

### `configs`

```
    }
    InfinityContext::instance().config()->PrintAll(); // Print all configs
    status = Logger::Initialize(config_.get());
```

[↑ Back to docs](infinity_context_impl_cpp_docs.md)

### `const`

```

NodeRole InfinityContext::GetServerRole() const {
    if (cluster_manager_ == nullptr) {
```

[↑ Back to docs](infinity_context_impl_cpp_docs.md)

### `context`

```

module infinity_core:infinity_context.impl;

```

[↑ Back to docs](infinity_context_impl_cpp_docs.md)

### `copy`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](infinity_context_impl_cpp_docs.md)

### `costs`

```

    // Printing stack trace costs several seconds
    SetPrintStacktrace(true);
```

[↑ Back to docs](infinity_context_impl_cpp_docs.md)

### `current`

```
    // DeferFn defer([&]() { infinity_context_inited_ = true; });
    NodeRole current_role = GetServerRole();
    if (current_role == target_role) {
```

[↑ Back to docs](infinity_context_impl_cpp_docs.md)

### `current_role`

```
    // DeferFn defer([&]() { infinity_context_inited_ = true; });
    NodeRole current_role = GetServerRole();
    if (current_role == target_role) {
```

[↑ Back to docs](infinity_context_impl_cpp_docs.md)


## D

### `DefaultConfig`

```

void InfinityContext::InitPhase1(const std::shared_ptr<std::string> &config_path, DefaultConfig *default_config) {
    if (GetServerRole() != NodeRol...
```

[↑ Back to docs](infinity_context_impl_cpp_docs.md)

### `DeferFn`

```
    // infinity_context_inited_ = false;
    // DeferFn defer([&]() { infinity_context_inited_ = true; });
    NodeRole current_role = GetServerRole()...
```

[↑ Back to docs](infinity_context_impl_cpp_docs.md)

### `DenseIndexBuildingWorker`

```
    commiting_thread_pool_.resize(config_->FulltextIndexBuildingWorker());
    hnsw_build_thread_pool_.resize(config_->DenseIndexBuildingWorker());
}
```

[↑ Back to docs](infinity_context_impl_cpp_docs.md)

### `default`

```

InfinityContext::InfinityContext() = default;

```

[↑ Back to docs](infinity_context_impl_cpp_docs.md)

### `default_config`

```

void InfinityContext::InitPhase1(const std::shared_ptr<std::string> &config_path, DefaultConfig *default_config) {
    if (GetServerRole() != NodeRol...
```

[↑ Back to docs](infinity_context_impl_cpp_docs.md)

### `defer`

```
    // infinity_context_inited_ = false;
    // DeferFn defer([&]() { infinity_context_inited_ = true; });
    NodeRole current_role = GetServerRole()...
```

[↑ Back to docs](infinity_context_impl_cpp_docs.md)

### `disabled`

```

    // Printing stack trace costs several seconds, so it's disabled by default.
    SetPrintStacktrace(false);
```

[↑ Back to docs](infinity_context_impl_cpp_docs.md)

### `disconnect`

```
                    }
                    // TODO: disconnect with all follower/learner
                    cluster_manager_->UnInit(false);
```

[↑ Back to docs](infinity_context_impl_cpp_docs.md)

### `distributed`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](infinity_context_impl_cpp_docs.md)


## E

### `Error`

```
    if (!status.ok()) {
        fmt::print("Error: {}\n", status.message());
        std::exit(static_cast<int>(status.code()));
```

[↑ Back to docs](infinity_context_impl_cpp_docs.md)

### `either`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](infinity_context_impl_cpp_docs.md)

### `else`

```
        }
    } else {
        UnrecoverableError(fmt::format("Unexpected server mode: {}", config_->ServerMode()));
```

[↑ Back to docs](infinity_context_impl_cpp_docs.md)

### `enable`

```
        start_server_ = false;
        // Not set to nullptr, to enable restart the server.
        // start_servers_func_ = nullptr;
```

[↑ Back to docs](infinity_context_impl_cpp_docs.md)

### `except`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](infinity_context_impl_cpp_docs.md)

### `exit`

```
        fmt::print("Error: {}\n", status.message());
        std::exit(static_cast<int>(status.code()));
    }
```

[↑ Back to docs](infinity_context_impl_cpp_docs.md)

### `express`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](infinity_context_impl_cpp_docs.md)


## F

### `Failed`

```
                    if (!set_storage_status.ok()) {
                        UnrecoverableError("Failed to un-init infinity context.");
               ...
```

[↑ Back to docs](infinity_context_impl_cpp_docs.md)

### `FulltextIndexBuildingWorker`

```
    LOG_TRACE("Set index thread pool.");
    inverting_thread_pool_.resize(config_->FulltextIndexBuildingWorker());
    commiting_thread_pool_.resize(...
```

[↑ Back to docs](infinity_context_impl_cpp_docs.md)

### `false`

```
Status InfinityContext::ChangeServerRole(NodeRole target_role, bool from_leader, const std::string &node_name, std::string node_ip, u16 node_port) {
 ...
```

[↑ Back to docs](infinity_context_impl_cpp_docs.md)

### `file`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](infinity_context_impl_cpp_docs.md)

### `fmt`

```
    if (!status.ok()) {
        fmt::print("Error: {}\n", status.message());
        std::exit(static_cast<int>(status.code()));
```

[↑ Back to docs](infinity_context_impl_cpp_docs.md)

### `follower`

```
                    infinity_context_started_ = true;
                    fmt::print("Infinity is started as a follower node.\n");
                   ...
```

[↑ Back to docs](infinity_context_impl_cpp_docs.md)

### `following`

```
    SetPrintStacktrace(true);
    // Uncomment the following line to see if work.
    // UnrecoverableError("InfinityContext::InitPhase1");
```

[↑ Back to docs](infinity_context_impl_cpp_docs.md)

### `for`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](infinity_context_impl_cpp_docs.md)

### `format`

```
    } else {
        UnrecoverableError(fmt::format("Unexpected server mode: {}", config_->ServerMode()));
    }
```

[↑ Back to docs](infinity_context_impl_cpp_docs.md)

### `from`

```

Status InfinityContext::ChangeServerRole(NodeRole target_role, bool from_leader, const std::string &node_name, std::string node_ip, u16 node_port) {
...
```

[↑ Back to docs](infinity_context_impl_cpp_docs.md)

### `from_leader`

```

Status InfinityContext::ChangeServerRole(NodeRole target_role, bool from_leader, const std::string &node_name, std::string node_ip, u16 node_port) {
...
```

[↑ Back to docs](infinity_context_impl_cpp_docs.md)

### `function`

```

void InfinityContext::AddThriftServerFn(std::function<void()> start_func, std::function<void()> stop_func) {
    start_servers_func_ = start_func;
```

[↑ Back to docs](infinity_context_impl_cpp_docs.md)


## G

### `GetNodeRole`

```
    }
    return cluster_manager_->GetNodeRole();
}
```

[↑ Back to docs](infinity_context_impl_cpp_docs.md)

### `GetServerRole`

```

NodeRole InfinityContext::GetServerRole() const {
    if (cluster_manager_ == nullptr) {
```

[↑ Back to docs](infinity_context_impl_cpp_docs.md)

### `get`

```
    InfinityContext::instance().config()->PrintAll(); // Print all configs
    status = Logger::Initialize(config_.get());
    if (!status.ok()) {
```

[↑ Back to docs](infinity_context_impl_cpp_docs.md)

### `governing`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](infinity_context_impl_cpp_docs.md)


## H

### `hnsw_build_thread_pool_`

```
    //    commiting_thread_pool_.stop(true);
    //    hnsw_build_thread_pool_.stop(true);

```

[↑ Back to docs](infinity_context_impl_cpp_docs.md)

### `https`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](infinity_context_impl_cpp_docs.md)


## I

### `Inc`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](infinity_context_impl_cpp_docs.md)

### `InfiniFlow`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](infinity_context_impl_cpp_docs.md)

### `Infinity`

```

InfinityContext::InfinityContext() = default;

```

[↑ Back to docs](infinity_context_impl_cpp_docs.md)

### `InfinityContext`

```

InfinityContext::InfinityContext() = default;

```

[↑ Back to docs](infinity_context_impl_cpp_docs.md)

### `InfinityThriftService`

```
    // close all thrift sessions
    const auto removed_session_count = InfinityThriftService::ClearSessionMap();
    LOG_INFO(fmt::format("Removed {}...
```

[↑ Back to docs](infinity_context_impl_cpp_docs.md)

### `Init`

```
    if (cluster_manager_ == nullptr) {
        return NodeRole::kUnInitialized;
    }
```

[↑ Back to docs](infinity_context_impl_cpp_docs.md)

### `InitAsAdmin`

```
            cluster_manager_ = std::make_unique<ClusterManager>();
            cluster_manager_->InitAsAdmin();
            storage_->SetStorageMode(S...
```

[↑ Back to docs](infinity_context_impl_cpp_docs.md)

### `InitAsFollower`

```
                    // No need to un-init cluster manager
                    auto init_status = cluster_manager_->InitAsFollower(node_name, node_ip, ...
```

[↑ Back to docs](infinity_context_impl_cpp_docs.md)

### `InitAsLeader`

```
                    // No need to un-init cluster manager, since current is admin
                    auto init_status = cluster_manager_->InitAsLeade...
```

[↑ Back to docs](infinity_context_impl_cpp_docs.md)

### `InitAsLearner`

```
                    // No need to un-init cluster manager, since current is admin
                    auto init_status = cluster_manager_->InitAsLearn...
```

[↑ Back to docs](infinity_context_impl_cpp_docs.md)

### `InitAsStandalone`

```
                case NodeRole::kStandalone: {
                    cluster_manager_->InitAsStandalone();
                    auto set_storage_status = ...
```

[↑ Back to docs](infinity_context_impl_cpp_docs.md)

### `InitPhase1`

```

void InfinityContext::InitPhase1(const std::shared_ptr<std::string> &config_path, DefaultConfig *default_config) {
    if (GetServerRole() != NodeRol...
```

[↑ Back to docs](infinity_context_impl_cpp_docs.md)

### `InitPhase2`

```

void InfinityContext::InitPhase2(bool admin_flag) {

```

[↑ Back to docs](infinity_context_impl_cpp_docs.md)

### `InitVariablesMap`

```
    // Variables
    VarUtil::InitVariablesMap();

```

[↑ Back to docs](infinity_context_impl_cpp_docs.md)

### `Initialize`

```
    if (cluster_manager_ == nullptr) {
        return NodeRole::kUnInitialized;
    }
```

[↑ Back to docs](infinity_context_impl_cpp_docs.md)

### `Invalid`

```
            if (target_role != NodeRole::kAdmin) {
                auto status = Status::InvalidNodeRole("Un-init role can only be switch to Admin rol...
```

[↑ Back to docs](infinity_context_impl_cpp_docs.md)

### `InvalidNodeRole`

```
            if (target_role != NodeRole::kAdmin) {
                auto status = Status::InvalidNodeRole("Un-init role can only be switch to Admin rol...
```

[↑ Back to docs](infinity_context_impl_cpp_docs.md)

### `InvalidStorageType`

```
                    if (config_->StorageType() == StorageType::kLocal) {
                        return Status::InvalidStorageType("shared storage", "...
```

[↑ Back to docs](infinity_context_impl_cpp_docs.md)

### `IsClusterRole`

```

bool InfinityContext::IsClusterRole() const {
    NodeRole node_role = GetServerRole();
```

[↑ Back to docs](infinity_context_impl_cpp_docs.md)

### `impl`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](infinity_context_impl_cpp_docs.md)

### `implied`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](infinity_context_impl_cpp_docs.md)

### `import`

```

import :infinity_context;
import :wal_manager;
```

[↑ Back to docs](infinity_context_impl_cpp_docs.md)

### `index`

```
void InfinityContext::SetIndexThreadPool() {
    LOG_TRACE("Set index thread pool.");
    inverting_thread_pool_.resize(config_->FulltextIndexBuilding...
```

[↑ Back to docs](infinity_context_impl_cpp_docs.md)

### `infinity`

```

module infinity_core:infinity_context.impl;

```

[↑ Back to docs](infinity_context_impl_cpp_docs.md)

### `infinity_context`

```

module infinity_core:infinity_context.impl;

```

[↑ Back to docs](infinity_context_impl_cpp_docs.md)

### `infinity_context_inited_`

```
        // Admin mode or cluster start phase
        infinity_context_inited_ = true;
        //        fmt::print("Infinity is started as a cluster n...
```

[↑ Back to docs](infinity_context_impl_cpp_docs.md)

### `infinity_context_started_`

```

    infinity_context_started_ = true;
    infinity_context_inited_ = true;
```

[↑ Back to docs](infinity_context_impl_cpp_docs.md)

### `infinity_core`

```

module infinity_core:infinity_context.impl;

```

[↑ Back to docs](infinity_context_impl_cpp_docs.md)

### `infinity_thrift_service`

```
import :wal_manager;
import :infinity_thrift_service;
import :resource_manager;
```

[↑ Back to docs](infinity_context_impl_cpp_docs.md)

### `init`

```

module infinity_core:infinity_context.impl;

```

[↑ Back to docs](infinity_context_impl_cpp_docs.md)

### `init_status`

```
                    // No need to un-init cluster manager, since current is admin
                    auto init_status = cluster_manager_->InitAsLeade...
```

[↑ Back to docs](infinity_context_impl_cpp_docs.md)

### `initialized`

```
    if (GetServerRole() != NodeRole::kUnInitialized) {
        LOG_ERROR("Infinity is already initialized.");
        return;
```

[↑ Back to docs](infinity_context_impl_cpp_docs.md)

### `instance`

```
    }
    InfinityContext::instance().config()->PrintAll(); // Print all configs
    status = Logger::Initialize(config_.get());
```

[↑ Back to docs](infinity_context_impl_cpp_docs.md)

### `int`

```
    if (!status.ok()) {
        fmt::print("Error: {}\n", status.message());
        std::exit(static_cast<int>(status.code()));
```

[↑ Back to docs](infinity_context_impl_cpp_docs.md)

### `inverting_thread_pool_`

```

    //    inverting_thread_pool_.stop(true);
    //    commiting_thread_pool_.stop(true);
```

[↑ Back to docs](infinity_context_impl_cpp_docs.md)


## K

### `KIND`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](infinity_context_impl_cpp_docs.md)

### `knn_expr`

```
import admin_statement;
import knn_expr;

```

[↑ Back to docs](infinity_context_impl_cpp_docs.md)


## L

### `LICENSE`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](infinity_context_impl_cpp_docs.md)

### `LOG_ERROR`

```
    if (GetServerRole() != NodeRole::kUnInitialized) {
        LOG_ERROR("Infinity is already initialized.");
        return;
```

[↑ Back to docs](infinity_context_impl_cpp_docs.md)

### `LOG_INFO`

```
    }
    LOG_INFO(fmt::format("ChangeServerRole from {} to {}", ToString(current_role), ToString(target_role)));

```

[↑ Back to docs](infinity_context_impl_cpp_docs.md)

### `LOG_TRACE`

```
void InfinityContext::SetIndexThreadPool() {
    LOG_TRACE("Set index thread pool.");
    inverting_thread_pool_.resize(config_->FulltextIndexBuilding...
```

[↑ Back to docs](infinity_context_impl_cpp_docs.md)

### `License`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](infinity_context_impl_cpp_docs.md)

### `Licensed`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](infinity_context_impl_cpp_docs.md)

### `Logger`

```
    InfinityContext::instance().config()->PrintAll(); // Print all configs
    status = Logger::Initialize(config_.get());
    if (!status.ok()) {
```

[↑ Back to docs](infinity_context_impl_cpp_docs.md)

### `language`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](infinity_context_impl_cpp_docs.md)

### `law`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](infinity_context_impl_cpp_docs.md)

### `leader`

```

Status InfinityContext::ChangeServerRole(NodeRole target_role, bool from_leader, const std::string &node_name, std::string node_ip, u16 node_port) {
...
```

[↑ Back to docs](infinity_context_impl_cpp_docs.md)

### `learner`

```
                    infinity_context_started_ = true;
                    fmt::print("Infinity is started as a learner node.\n");
                    ...
```

[↑ Back to docs](infinity_context_impl_cpp_docs.md)

### `licenses`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](infinity_context_impl_cpp_docs.md)

### `limitations`

```
// See the License for the specific language governing permissions and
// limitations under the License.

```

[↑ Back to docs](infinity_context_impl_cpp_docs.md)

### `line`

```
    SetPrintStacktrace(true);
    // Uncomment the following line to see if work.
    // UnrecoverableError("InfinityContext::InitPhase1");
```

[↑ Back to docs](infinity_context_impl_cpp_docs.md)

### `local`

```
                    if (config_->StorageType() == StorageType::kLocal) {
                        return Status::InvalidStorageType("shared storage", "...
```

[↑ Back to docs](infinity_context_impl_cpp_docs.md)


## M

### `MunmapAllFiles`

```

    VirtualStore::MunmapAllFiles();
    session_mgr_.reset();
```

[↑ Back to docs](infinity_context_impl_cpp_docs.md)

### `make_unique`

```
    // Config
    config_ = std::make_unique<Config>();
    auto status = config_->Init(config_path, default_config);
```

[↑ Back to docs](infinity_context_impl_cpp_docs.md)

### `manager`

```
import :infinity_context;
import :wal_manager;
import :infinity_thrift_service;
```

[↑ Back to docs](infinity_context_impl_cpp_docs.md)

### `may`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](infinity_context_impl_cpp_docs.md)

### `message`

```
    if (!status.ok()) {
        fmt::print("Error: {}\n", status.message());
        std::exit(static_cast<int>(status.code()));
```

[↑ Back to docs](infinity_context_impl_cpp_docs.md)

### `mode`

```
    if (config_->ServerMode() == "admin" or admin_flag) {
        // Admin mode or cluster start phase
        infinity_context_inited_ = true;
```

[↑ Back to docs](infinity_context_impl_cpp_docs.md)

### `module`

```

module infinity_core:infinity_context.impl;

```

[↑ Back to docs](infinity_context_impl_cpp_docs.md)

### `move`

```
    // close all thrift sessions
    const auto removed_session_count = InfinityThriftService::ClearSessionMap();
    LOG_INFO(fmt::format("Removed {}...
```

[↑ Back to docs](infinity_context_impl_cpp_docs.md)


## N

### `NodeRole`

```

NodeRole InfinityContext::GetServerRole() const {
    if (cluster_manager_ == nullptr) {
```

[↑ Back to docs](infinity_context_impl_cpp_docs.md)

### `Not`

```
        start_server_ = false;
        // Not set to nullptr, to enable restart the server.
        // start_servers_func_ = nullptr;
```

[↑ Back to docs](infinity_context_impl_cpp_docs.md)

### `namespace`

```

namespace infinity {

```

[↑ Back to docs](infinity_context_impl_cpp_docs.md)

### `need`

```
                    }
                    // No need to un-init cluster manager, since current is admin
                    auto init_status = cluster...
```

[↑ Back to docs](infinity_context_impl_cpp_docs.md)

### `node`

```
        infinity_context_inited_ = true;
        //        fmt::print("Infinity is started as a cluster node.\n");
        return;
```

[↑ Back to docs](infinity_context_impl_cpp_docs.md)

### `node_ip`

```

Status InfinityContext::ChangeServerRole(NodeRole target_role, bool from_leader, const std::string &node_name, std::string node_ip, u16 node_port) {
...
```

[↑ Back to docs](infinity_context_impl_cpp_docs.md)

### `node_name`

```

Status InfinityContext::ChangeServerRole(NodeRole target_role, bool from_leader, const std::string &node_name, std::string node_ip, u16 node_port) {
...
```

[↑ Back to docs](infinity_context_impl_cpp_docs.md)

### `node_port`

```

Status InfinityContext::ChangeServerRole(NodeRole target_role, bool from_leader, const std::string &node_name, std::string node_ip, u16 node_port) {
...
```

[↑ Back to docs](infinity_context_impl_cpp_docs.md)

### `node_role`

```
bool InfinityContext::IsClusterRole() const {
    NodeRole node_role = GetServerRole();
    if (node_role == NodeRole::kLeader or node_role == NodeRol...
```

[↑ Back to docs](infinity_context_impl_cpp_docs.md)

### `not`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](infinity_context_impl_cpp_docs.md)

### `nullptr`

```
NodeRole InfinityContext::GetServerRole() const {
    if (cluster_manager_ == nullptr) {
        return NodeRole::kUnInitialized;
```

[↑ Back to docs](infinity_context_impl_cpp_docs.md)


## O

### `obtain`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](infinity_context_impl_cpp_docs.md)

### `only`

```
            if (target_role != NodeRole::kAdmin) {
                auto status = Status::InvalidNodeRole("Un-init role can only be switch to Admin rol...
```

[↑ Back to docs](infinity_context_impl_cpp_docs.md)

### `org`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](infinity_context_impl_cpp_docs.md)


## P

### `Print`

```
    }
    InfinityContext::instance().config()->PrintAll(); // Print all configs
    status = Logger::Initialize(config_.get());
```

[↑ Back to docs](infinity_context_impl_cpp_docs.md)

### `PrintAll`

```
    }
    InfinityContext::instance().config()->PrintAll(); // Print all configs
    status = Logger::Initialize(config_.get());
```

[↑ Back to docs](infinity_context_impl_cpp_docs.md)

### `Printing`

```

    // Printing stack trace costs several seconds
    SetPrintStacktrace(true);
```

[↑ Back to docs](infinity_context_impl_cpp_docs.md)

### `permissions`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](infinity_context_impl_cpp_docs.md)

### `phase`

```
    if (config_->ServerMode() == "admin" or admin_flag) {
        // Admin mode or cluster start phase
        infinity_context_inited_ = true;
```

[↑ Back to docs](infinity_context_impl_cpp_docs.md)

### `pool`

```

    //    inverting_thread_pool_.stop(true);
    //    commiting_thread_pool_.stop(true);
```

[↑ Back to docs](infinity_context_impl_cpp_docs.md)

### `print`

```
    if (!status.ok()) {
        fmt::print("Error: {}\n", status.message());
        std::exit(static_cast<int>(status.code()));
```

[↑ Back to docs](infinity_context_impl_cpp_docs.md)


## R

### `RecoverableError`

```
                    Status status = Status::InvalidNodeRole("Can't switch follower role to standalone");
                    RecoverableError(status);...
```

[↑ Back to docs](infinity_context_impl_cpp_docs.md)

### `RegisterToLeader`

```
    if (target_role == NodeRole::kFollower or target_role == NodeRole::kLearner) {
        status = cluster_manager_->RegisterToLeader();
    } else i...
```

[↑ Back to docs](infinity_context_impl_cpp_docs.md)

### `Removed`

```
    const auto removed_session_count = InfinityThriftService::ClearSessionMap();
    LOG_INFO(fmt::format("Removed {} thrift sessions", removed_sessio...
```

[↑ Back to docs](infinity_context_impl_cpp_docs.md)

### `ResourceManager`

```

    resource_manager_ = std::make_unique<ResourceManager>(config_->CPULimit(), 0);

```

[↑ Back to docs](infinity_context_impl_cpp_docs.md)

### `Restore`

```

                    RestoreIndexThreadPoolToDefault();

```

[↑ Back to docs](infinity_context_impl_cpp_docs.md)

### `RestoreIndexThreadPoolToDefault`

```

                    RestoreIndexThreadPoolToDefault();

```

[↑ Back to docs](infinity_context_impl_cpp_docs.md)

### `removed_session_count`

```
    // close all thrift sessions
    const auto removed_session_count = InfinityThriftService::ClearSessionMap();
    LOG_INFO(fmt::format("Removed {}...
```

[↑ Back to docs](infinity_context_impl_cpp_docs.md)

### `required`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](infinity_context_impl_cpp_docs.md)

### `reserved`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](infinity_context_impl_cpp_docs.md)

### `reset`

```
                        cluster_manager_->UnInit(false);
                        cluster_manager_.reset();
                        cluster_manager_ = ...
```

[↑ Back to docs](infinity_context_impl_cpp_docs.md)

### `resize`

```
    LOG_TRACE("Set index thread pool.");
    inverting_thread_pool_.resize(config_->FulltextIndexBuildingWorker());
    commiting_thread_pool_.resize(...
```

[↑ Back to docs](infinity_context_impl_cpp_docs.md)

### `resource_manager`

```
import :infinity_thrift_service;
import :resource_manager;
import :session_manager;
```

[↑ Back to docs](infinity_context_impl_cpp_docs.md)

### `resource_manager_`

```

    resource_manager_ = std::make_unique<ResourceManager>(config_->CPULimit(), 0);

```

[↑ Back to docs](infinity_context_impl_cpp_docs.md)

### `restart`

```
        start_server_ = false;
        // Not set to nullptr, to enable restart the server.
        // start_servers_func_ = nullptr;
```

[↑ Back to docs](infinity_context_impl_cpp_docs.md)

### `return`

```
    if (cluster_manager_ == nullptr) {
        return NodeRole::kUnInitialized;
    }
```

[↑ Back to docs](infinity_context_impl_cpp_docs.md)

### `rights`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](infinity_context_impl_cpp_docs.md)

### `role`

```

Status InfinityContext::ChangeServerRole(NodeRole target_role, bool from_leader, const std::string &node_name, std::string node_ip, u16 node_port) {
...
```

[↑ Back to docs](infinity_context_impl_cpp_docs.md)


## S

### `See`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](infinity_context_impl_cpp_docs.md)

### `ServerMode`

```

    if (config_->ServerMode() == "admin" or admin_flag) {
        // Admin mode or cluster start phase
```

[↑ Back to docs](infinity_context_impl_cpp_docs.md)

### `SessionManager`

```

    session_mgr_ = std::make_unique<SessionManager>();

```

[↑ Back to docs](infinity_context_impl_cpp_docs.md)

### `Set`

```
    // Printing stack trace costs several seconds
    SetPrintStacktrace(true);
    // Uncomment the following line to see if work.
```

[↑ Back to docs](infinity_context_impl_cpp_docs.md)

### `SetConfig`

```

void InfinityContext::SetConfig(std::unique_ptr<Config> &&config) { config_ = std::move(config); }

```

[↑ Back to docs](infinity_context_impl_cpp_docs.md)

### `SetIndexThreadPool`

```

            SetIndexThreadPool();
            break;
```

[↑ Back to docs](infinity_context_impl_cpp_docs.md)

### `SetPrintStacktrace`

```
    // Printing stack trace costs several seconds
    SetPrintStacktrace(true);
    // Uncomment the following line to see if work.
```

[↑ Back to docs](infinity_context_impl_cpp_docs.md)

### `SetStorageMode`

```
            cluster_manager_->InitAsAdmin();
            storage_->SetStorageMode(StorageMode::kAdmin);
            infinity_context_started_ = false;
```

[↑ Back to docs](infinity_context_impl_cpp_docs.md)

### `Shutdown`

```
    LOG_INFO("Infinity context is un-initialized.");
    Logger::Shutdown();
    config_.reset();
```

[↑ Back to docs](infinity_context_impl_cpp_docs.md)

### `StartThriftServers`

```
            infinity_context_started_ = false;
            StartThriftServers();
            break;
```

[↑ Back to docs](infinity_context_impl_cpp_docs.md)

### `Status`

```

    Status change_result = ChangeServerRole(NodeRole::kAdmin);
    if (!change_result.ok()) {
```

[↑ Back to docs](infinity_context_impl_cpp_docs.md)

### `StopThriftServers`

```
                case NodeRole::kUnInitialized: {
                    StopThriftServers();
                    auto set_storage_status = storage_->SetS...
```

[↑ Back to docs](infinity_context_impl_cpp_docs.md)

### `Storage`

```
            }
            storage_ = std::make_unique<Storage>(config_.get());
            if (cluster_manager_ != nullptr) {
```

[↑ Back to docs](infinity_context_impl_cpp_docs.md)

### `StorageMode`

```
            cluster_manager_->InitAsAdmin();
            storage_->SetStorageMode(StorageMode::kAdmin);
            infinity_context_started_ = false;
```

[↑ Back to docs](infinity_context_impl_cpp_docs.md)

### `StorageType`

```
                case NodeRole::kLeader: {
                    if (config_->StorageType() == StorageType::kLocal) {
                        return Stat...
```

[↑ Back to docs](infinity_context_impl_cpp_docs.md)

### `seconds`

```

    // Printing stack trace costs several seconds
    SetPrintStacktrace(true);
```

[↑ Back to docs](infinity_context_impl_cpp_docs.md)

### `see`

```
    SetPrintStacktrace(true);
    // Uncomment the following line to see if work.
    // UnrecoverableError("InfinityContext::InitPhase1");
```

[↑ Back to docs](infinity_context_impl_cpp_docs.md)

### `server`

```
    } else {
        UnrecoverableError(fmt::format("Unexpected server mode: {}", config_->ServerMode()));
    }
```

[↑ Back to docs](infinity_context_impl_cpp_docs.md)

### `session_manager`

```
import :resource_manager;
import :session_manager;
import :variables;
```

[↑ Back to docs](infinity_context_impl_cpp_docs.md)

### `session_mgr_`

```

    session_mgr_ = std::make_unique<SessionManager>();

```

[↑ Back to docs](infinity_context_impl_cpp_docs.md)

### `sessions`

```
    }
    // close all thrift sessions
    const auto removed_session_count = InfinityThriftService::ClearSessionMap();
```

[↑ Back to docs](infinity_context_impl_cpp_docs.md)

### `set`

```
                    cluster_manager_->InitAsStandalone();
                    auto set_storage_status = storage_->SetStorageMode(StorageMode::kWritabl...
```

[↑ Back to docs](infinity_context_impl_cpp_docs.md)

### `set_storage_status`

```
                    cluster_manager_->InitAsStandalone();
                    auto set_storage_status = storage_->SetStorageMode(StorageMode::kWritabl...
```

[↑ Back to docs](infinity_context_impl_cpp_docs.md)

### `several`

```

    // Printing stack trace costs several seconds
    SetPrintStacktrace(true);
```

[↑ Back to docs](infinity_context_impl_cpp_docs.md)

### `shared`

```

void InfinityContext::InitPhase1(const std::shared_ptr<std::string> &config_path, DefaultConfig *default_config) {
    if (GetServerRole() != NodeRol...
```

[↑ Back to docs](infinity_context_impl_cpp_docs.md)

### `shared_ptr`

```

void InfinityContext::InitPhase1(const std::shared_ptr<std::string> &config_path, DefaultConfig *default_config) {
    if (GetServerRole() != NodeRol...
```

[↑ Back to docs](infinity_context_impl_cpp_docs.md)

### `since`

```
                    }
                    // No need to un-init cluster manager, since current is admin
                    auto init_status = cluster...
```

[↑ Back to docs](infinity_context_impl_cpp_docs.md)

### `size`

```
    LOG_TRACE("Set index thread pool.");
    inverting_thread_pool_.resize(config_->FulltextIndexBuildingWorker());
    commiting_thread_pool_.resize(...
```

[↑ Back to docs](infinity_context_impl_cpp_docs.md)

### `software`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](infinity_context_impl_cpp_docs.md)

### `specific`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](infinity_context_impl_cpp_docs.md)

### `stack`

```

    // Printing stack trace costs several seconds
    SetPrintStacktrace(true);
```

[↑ Back to docs](infinity_context_impl_cpp_docs.md)

### `standalone`

```

    if (config_->ServerMode() == "standalone") {
        auto change_to_standalone = ChangeServerRole(NodeRole::kStandalone);
```

[↑ Back to docs](infinity_context_impl_cpp_docs.md)

### `start`

```
    if (config_->ServerMode() == "admin" or admin_flag) {
        // Admin mode or cluster start phase
        infinity_context_inited_ = true;
```

[↑ Back to docs](infinity_context_impl_cpp_docs.md)

### `start_func`

```

void InfinityContext::AddThriftServerFn(std::function<void()> start_func, std::function<void()> stop_func) {
    start_servers_func_ = start_func;
```

[↑ Back to docs](infinity_context_impl_cpp_docs.md)

### `start_server_`

```

    if (start_servers_func_ and !start_server_) {
        start_servers_func_();
```

[↑ Back to docs](infinity_context_impl_cpp_docs.md)

### `start_servers_func_`

```
void InfinityContext::AddThriftServerFn(std::function<void()> start_func, std::function<void()> stop_func) {
    start_servers_func_ = start_func;
   ...
```

[↑ Back to docs](infinity_context_impl_cpp_docs.md)

### `started`

```
        infinity_context_inited_ = true;
        //        fmt::print("Infinity is started as a cluster node.\n");
        return;
```

[↑ Back to docs](infinity_context_impl_cpp_docs.md)

### `static_cast`

```
        fmt::print("Error: {}\n", status.message());
        std::exit(static_cast<int>(status.code()));
    }
```

[↑ Back to docs](infinity_context_impl_cpp_docs.md)

### `status`

```
    config_ = std::make_unique<Config>();
    auto status = config_->Init(config_path, default_config);
    if (!status.ok()) {
```

[↑ Back to docs](infinity_context_impl_cpp_docs.md)

### `std`

```

import std.compat;

```

[↑ Back to docs](infinity_context_impl_cpp_docs.md)

### `stop`

```

    //    inverting_thread_pool_.stop(true);
    //    commiting_thread_pool_.stop(true);
```

[↑ Back to docs](infinity_context_impl_cpp_docs.md)

### `stop_func`

```

void InfinityContext::AddThriftServerFn(std::function<void()> start_func, std::function<void()> stop_func) {
    start_servers_func_ = start_func;
```

[↑ Back to docs](infinity_context_impl_cpp_docs.md)

### `stop_servers_func_`

```
    start_servers_func_ = start_func;
    stop_servers_func_ = stop_func;
}
```

[↑ Back to docs](infinity_context_impl_cpp_docs.md)

### `storage`

```
            }
            storage_ = std::make_unique<Storage>(config_.get());
            if (cluster_manager_ != nullptr) {
```

[↑ Back to docs](infinity_context_impl_cpp_docs.md)

### `storage_`

```
            }
            storage_ = std::make_unique<Storage>(config_.get());
            if (cluster_manager_ != nullptr) {
```

[↑ Back to docs](infinity_context_impl_cpp_docs.md)

### `string`

```

void InfinityContext::InitPhase1(const std::shared_ptr<std::string> &config_path, DefaultConfig *default_config) {
    if (GetServerRole() != NodeRol...
```

[↑ Back to docs](infinity_context_impl_cpp_docs.md)

### `switch`

```

    switch (current_role) {
        case NodeRole::kUnInitialized: {
```

[↑ Back to docs](infinity_context_impl_cpp_docs.md)


## T

### `TODO`

```
                    }
                    // TODO: disconnect with all follower/learner
                    cluster_manager_->UnInit(false);
```

[↑ Back to docs](infinity_context_impl_cpp_docs.md)

### `TaskScheduler`

```
            }
            task_scheduler_ = std::make_unique<TaskScheduler>(config_.get());

```

[↑ Back to docs](infinity_context_impl_cpp_docs.md)

### `ToString`

```
    }
    LOG_INFO(fmt::format("ChangeServerRole from {} to {}", ToString(current_role), ToString(target_role)));

```

[↑ Back to docs](infinity_context_impl_cpp_docs.md)

### `target_role`

```

Status InfinityContext::ChangeServerRole(NodeRole target_role, bool from_leader, const std::string &node_name, std::string node_ip, u16 node_port) {
...
```

[↑ Back to docs](infinity_context_impl_cpp_docs.md)

### `task_scheduler_`

```
            }
            task_scheduler_ = std::make_unique<TaskScheduler>(config_.get());

```

[↑ Back to docs](infinity_context_impl_cpp_docs.md)

### `the`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](infinity_context_impl_cpp_docs.md)

### `this`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](infinity_context_impl_cpp_docs.md)

### `thread`

```

    //    inverting_thread_pool_.stop(true);
    //    commiting_thread_pool_.stop(true);
```

[↑ Back to docs](infinity_context_impl_cpp_docs.md)

### `thrift`

```
import :wal_manager;
import :infinity_thrift_service;
import :resource_manager;
```

[↑ Back to docs](infinity_context_impl_cpp_docs.md)

### `trace`

```

    // Printing stack trace costs several seconds
    SetPrintStacktrace(true);
```

[↑ Back to docs](infinity_context_impl_cpp_docs.md)

### `true`

```
    // Printing stack trace costs several seconds
    SetPrintStacktrace(true);
    // Uncomment the following line to see if work.
```

[↑ Back to docs](infinity_context_impl_cpp_docs.md)


## U

### `UnInit`

```
    if (cluster_manager_ == nullptr) {
        return NodeRole::kUnInitialized;
    }
```

[↑ Back to docs](infinity_context_impl_cpp_docs.md)

### `Uncomment`

```
    SetPrintStacktrace(true);
    // Uncomment the following line to see if work.
    // UnrecoverableError("InfinityContext::InitPhase1");
```

[↑ Back to docs](infinity_context_impl_cpp_docs.md)

### `Unexpected`

```
    } else {
        UnrecoverableError(fmt::format("Unexpected server mode: {}", config_->ServerMode()));
    }
```

[↑ Back to docs](infinity_context_impl_cpp_docs.md)

### `Unless`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](infinity_context_impl_cpp_docs.md)

### `UnrecoverableError`

```
    // Uncomment the following line to see if work.
    // UnrecoverableError("InfinityContext::InitPhase1");

```

[↑ Back to docs](infinity_context_impl_cpp_docs.md)

### `u16`

```

Status InfinityContext::ChangeServerRole(NodeRole target_role, bool from_leader, const std::string &node_name, std::string node_ip, u16 node_port) {
...
```

[↑ Back to docs](infinity_context_impl_cpp_docs.md)

### `under`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](infinity_context_impl_cpp_docs.md)

### `unique_ptr`

```

void InfinityContext::SetConfig(std::unique_ptr<Config> &&config) { config_ = std::move(config); }

```

[↑ Back to docs](infinity_context_impl_cpp_docs.md)

### `use`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](infinity_context_impl_cpp_docs.md)


## V

### `VarUtil`

```
    // Variables
    VarUtil::InitVariablesMap();

```

[↑ Back to docs](infinity_context_impl_cpp_docs.md)

### `Variables`

```

    // Variables
    VarUtil::InitVariablesMap();
```

[↑ Back to docs](infinity_context_impl_cpp_docs.md)

### `Version`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](infinity_context_impl_cpp_docs.md)

### `VirtualStore`

```

    VirtualStore::MunmapAllFiles();
    session_mgr_.reset();
```

[↑ Back to docs](infinity_context_impl_cpp_docs.md)

### `valid`

```
            if (target_role != NodeRole::kAdmin) {
                auto status = Status::InvalidNodeRole("Un-init role can only be switch to Admin rol...
```

[↑ Back to docs](infinity_context_impl_cpp_docs.md)

### `variables`

```
import :session_manager;
import :variables;

```

[↑ Back to docs](infinity_context_impl_cpp_docs.md)

### `void`

```

void InfinityContext::InitPhase1(const std::shared_ptr<std::string> &config_path, DefaultConfig *default_config) {
    if (GetServerRole() != NodeRol...
```

[↑ Back to docs](infinity_context_impl_cpp_docs.md)


## W

### `WARRANTIES`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](infinity_context_impl_cpp_docs.md)

### `WITHOUT`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](infinity_context_impl_cpp_docs.md)

### `wal_manager`

```
import :infinity_context;
import :wal_manager;
import :infinity_thrift_service;
```

[↑ Back to docs](infinity_context_impl_cpp_docs.md)

### `was`

```
            if (cluster_manager_ != nullptr) {
                UnrecoverableError("Cluster manager was initialized before");
            }
```

[↑ Back to docs](infinity_context_impl_cpp_docs.md)

### `wasn`

```
                    if (cluster_manager_ == nullptr) {
                        UnrecoverableError("cluster manager wasn't valid.");
                  ...
```

[↑ Back to docs](infinity_context_impl_cpp_docs.md)

### `with`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](infinity_context_impl_cpp_docs.md)

### `work`

```
    SetPrintStacktrace(true);
    // Uncomment the following line to see if work.
    // UnrecoverableError("InfinityContext::InitPhase1");
```

[↑ Back to docs](infinity_context_impl_cpp_docs.md)

### `writing`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](infinity_context_impl_cpp_docs.md)

### `www`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](infinity_context_impl_cpp_docs.md)


## Y

### `You`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](infinity_context_impl_cpp_docs.md)

### `you`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](infinity_context_impl_cpp_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
