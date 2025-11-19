# Keywords Index: infinity_context.cppm

**Source:** `src/main/infinity_context.cppm`
**Total Keywords:** 162

---


## A

### `ANY`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](infinity_context_cppm_docs.md)

### `AddThriftServerFn`

```

    void AddThriftServerFn(std::function<void()> start_func, std::function<void()> stop_func);
    void StartThriftServers();
```

[↑ Back to docs](infinity_context_cppm_docs.md)

### `All`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](infinity_context_cppm_docs.md)

### `Apache`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](infinity_context_cppm_docs.md)

### `admin_flag`

```
    void InitPhase1(const std::shared_ptr<std::string> &config_path, DefaultConfig *default_config = nullptr);
    void InitPhase2(bool admin_flag = f...
```

[↑ Back to docs](infinity_context_cppm_docs.md)

### `admin_statement`

```

import admin_statement;

```

[↑ Back to docs](infinity_context_cppm_docs.md)

### `agreed`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](infinity_context_cppm_docs.md)

### `and`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](infinity_context_cppm_docs.md)

### `apache`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](infinity_context_cppm_docs.md)

### `applicable`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](infinity_context_cppm_docs.md)

### `atomic_bool`

```
    std::unique_ptr<ClusterManager> cluster_manager_{};
    std::atomic_bool infinity_context_started_{false};
    std::atomic_bool infinity_context_i...
```

[↑ Back to docs](infinity_context_cppm_docs.md)


## B

### `BASIS`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](infinity_context_cppm_docs.md)

### `bool`

```
    void InitPhase1(const std::shared_ptr<std::string> &config_path, DefaultConfig *default_config = nullptr);
    void InitPhase2(bool admin_flag = f...
```

[↑ Back to docs](infinity_context_cppm_docs.md)


## C

### `CONDITIONS`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](infinity_context_cppm_docs.md)

### `ChangeServerRole`

```
    //    void InitAdminMode(const std::shared_ptr<std::string> &config_path, bool m_flag = false, DefaultConfig *default_config = nullptr);
    Statu...
```

[↑ Back to docs](infinity_context_cppm_docs.md)

### `ClusterManager`

```

    [[nodiscard]] inline ClusterManager *cluster_manager() noexcept { return cluster_manager_.get(); }

```

[↑ Back to docs](infinity_context_cppm_docs.md)

### `Config`

```
namespace infinity {
struct DefaultConfig;
class SessionManager;
```

[↑ Back to docs](infinity_context_cppm_docs.md)

### `Copyright`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](infinity_context_cppm_docs.md)

### `class`

```
struct DefaultConfig;
class SessionManager;
class ResourceManager;
```

[↑ Back to docs](infinity_context_cppm_docs.md)

### `cluster_manager`

```
import :task_scheduler;
import :cluster_manager;

```

[↑ Back to docs](infinity_context_cppm_docs.md)

### `cluster_manager_`

```

    [[nodiscard]] inline ClusterManager *cluster_manager() noexcept { return cluster_manager_.get(); }

```

[↑ Back to docs](infinity_context_cppm_docs.md)

### `commiting_thread_pool_`

```
    [[nodiscard]] inline ctpl::thread_pool &GetFulltextInvertingThreadPool() { return inverting_thread_pool_; }
    [[nodiscard]] inline ctpl::thread_...
```

[↑ Back to docs](infinity_context_cppm_docs.md)

### `compliance`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](infinity_context_cppm_docs.md)

### `config`

```

    [[nodiscard]] inline Config *config() noexcept { return config_.get(); }

```

[↑ Back to docs](infinity_context_cppm_docs.md)

### `config_`

```

    [[nodiscard]] inline Config *config() noexcept { return config_.get(); }

```

[↑ Back to docs](infinity_context_cppm_docs.md)

### `config_path`

```

    void InitPhase1(const std::shared_ptr<std::string> &config_path, DefaultConfig *default_config = nullptr);
    void InitPhase2(bool admin_flag = ...
```

[↑ Back to docs](infinity_context_cppm_docs.md)

### `const`

```

    NodeRole GetServerRole() const;

```

[↑ Back to docs](infinity_context_cppm_docs.md)

### `copy`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](infinity_context_cppm_docs.md)

### `ctpl`

```

    [[nodiscard]] inline ctpl::thread_pool &GetFulltextInvertingThreadPool() { return inverting_thread_pool_; }
    [[nodiscard]] inline ctpl::thread...
```

[↑ Back to docs](infinity_context_cppm_docs.md)


## D

### `DefaultConfig`

```
namespace infinity {
struct DefaultConfig;
class SessionManager;
```

[↑ Back to docs](infinity_context_cppm_docs.md)

### `default_config`

```

    void InitPhase1(const std::shared_ptr<std::string> &config_path, DefaultConfig *default_config = nullptr);
    void InitPhase2(bool admin_flag = ...
```

[↑ Back to docs](infinity_context_cppm_docs.md)

### `distributed`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](infinity_context_cppm_docs.md)


## E

### `either`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](infinity_context_cppm_docs.md)

### `except`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](infinity_context_cppm_docs.md)

### `export`

```

export module infinity_core:infinity_context;

```

[↑ Back to docs](infinity_context_cppm_docs.md)

### `express`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](infinity_context_cppm_docs.md)


## F

### `For`

```

    // For fulltext index
    ctpl::thread_pool inverting_thread_pool_{2};
```

[↑ Back to docs](infinity_context_cppm_docs.md)

### `false`

```
    void InitPhase1(const std::shared_ptr<std::string> &config_path, DefaultConfig *default_config = nullptr);
    void InitPhase2(bool admin_flag = f...
```

[↑ Back to docs](infinity_context_cppm_docs.md)

### `file`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](infinity_context_cppm_docs.md)

### `for`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](infinity_context_cppm_docs.md)

### `friend`

```
private:
    friend class Singleton;

```

[↑ Back to docs](infinity_context_cppm_docs.md)

### `from_leader`

```
    Status ChangeServerRole(NodeRole target_role,
                            bool from_leader = false,
                            const std::string ...
```

[↑ Back to docs](infinity_context_cppm_docs.md)

### `fulltext`

```

    // For fulltext index
    ctpl::thread_pool inverting_thread_pool_{2};
```

[↑ Back to docs](infinity_context_cppm_docs.md)

### `function`

```

    void AddThriftServerFn(std::function<void()> start_func, std::function<void()> stop_func);
    void StartThriftServers();
```

[↑ Back to docs](infinity_context_cppm_docs.md)


## G

### `GetFulltextCommitingThreadPool`

```
    [[nodiscard]] inline ctpl::thread_pool &GetFulltextInvertingThreadPool() { return inverting_thread_pool_; }
    [[nodiscard]] inline ctpl::thread_...
```

[↑ Back to docs](infinity_context_cppm_docs.md)

### `GetFulltextInvertingThreadPool`

```

    [[nodiscard]] inline ctpl::thread_pool &GetFulltextInvertingThreadPool() { return inverting_thread_pool_; }
    [[nodiscard]] inline ctpl::thread...
```

[↑ Back to docs](infinity_context_cppm_docs.md)

### `GetHnswBuildThreadPool`

```
    [[nodiscard]] inline ctpl::thread_pool &GetLsgBuildThreadPool() { return lsg_build_thread_pool_; }
    [[nodiscard]] inline ctpl::thread_pool &Get...
```

[↑ Back to docs](infinity_context_cppm_docs.md)

### `GetLsgBuildThreadPool`

```
    [[nodiscard]] inline ctpl::thread_pool &GetFulltextCommitingThreadPool() { return commiting_thread_pool_; }
    [[nodiscard]] inline ctpl::thread_...
```

[↑ Back to docs](infinity_context_cppm_docs.md)

### `GetServerRole`

```

    NodeRole GetServerRole() const;

```

[↑ Back to docs](infinity_context_cppm_docs.md)

### `get`

```
public:
    [[nodiscard]] inline TaskScheduler *task_scheduler() noexcept { return task_scheduler_.get(); }

```

[↑ Back to docs](infinity_context_cppm_docs.md)

### `governing`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](infinity_context_cppm_docs.md)


## H

### `hnsw`

```
    [[nodiscard]] inline ctpl::thread_pool &GetLsgBuildThreadPool() { return lsg_build_thread_pool_; }
    [[nodiscard]] inline ctpl::thread_pool &Get...
```

[↑ Back to docs](infinity_context_cppm_docs.md)

### `hnsw_build_thread_pool_`

```
    [[nodiscard]] inline ctpl::thread_pool &GetLsgBuildThreadPool() { return lsg_build_thread_pool_; }
    [[nodiscard]] inline ctpl::thread_pool &Get...
```

[↑ Back to docs](infinity_context_cppm_docs.md)

### `https`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](infinity_context_cppm_docs.md)


## I

### `Inc`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](infinity_context_cppm_docs.md)

### `InfiniFlow`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](infinity_context_cppm_docs.md)

### `InfinityContext`

```

export class InfinityContext : public Singleton<InfinityContext> {
public:
```

[↑ Back to docs](infinity_context_cppm_docs.md)

### `InfinityContextInited`

```
    bool InfinityContextStarted() const { return infinity_context_started_; }
    bool InfinityContextInited() const { return infinity_context_inited_...
```

[↑ Back to docs](infinity_context_cppm_docs.md)

### `InfinityContextStarted`

```

    bool InfinityContextStarted() const { return infinity_context_started_; }
    bool InfinityContextInited() const { return infinity_context_inited...
```

[↑ Back to docs](infinity_context_cppm_docs.md)

### `InitAdminMode`

```
    void InitPhase2(bool admin_flag = false);
    //    void InitAdminMode(const std::shared_ptr<std::string> &config_path, bool m_flag = false, Defau...
```

[↑ Back to docs](infinity_context_cppm_docs.md)

### `InitPhase1`

```

    void InitPhase1(const std::shared_ptr<std::string> &config_path, DefaultConfig *default_config = nullptr);
    void InitPhase2(bool admin_flag = ...
```

[↑ Back to docs](infinity_context_cppm_docs.md)

### `InitPhase2`

```
    void InitPhase1(const std::shared_ptr<std::string> &config_path, DefaultConfig *default_config = nullptr);
    void InitPhase2(bool admin_flag = f...
```

[↑ Back to docs](infinity_context_cppm_docs.md)

### `IsAdminRole`

```
                            u16 leader_port = {});
    bool IsAdminRole() const { return GetServerRole() == NodeRole::kAdmin; }
    bool IsClusterRole...
```

[↑ Back to docs](infinity_context_cppm_docs.md)

### `IsClusterRole`

```
    bool IsAdminRole() const { return GetServerRole() == NodeRole::kAdmin; }
    bool IsClusterRole() const;

```

[↑ Back to docs](infinity_context_cppm_docs.md)

### `implied`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](infinity_context_cppm_docs.md)

### `import`

```

import :status;
import :singleton;
```

[↑ Back to docs](infinity_context_cppm_docs.md)

### `index`

```

    // For fulltext index
    ctpl::thread_pool inverting_thread_pool_{2};
```

[↑ Back to docs](infinity_context_cppm_docs.md)

### `infinity`

```

export module infinity_core:infinity_context;

```

[↑ Back to docs](infinity_context_cppm_docs.md)

### `infinity_context`

```

export module infinity_core:infinity_context;

```

[↑ Back to docs](infinity_context_cppm_docs.md)

### `infinity_context_inited_`

```
    bool InfinityContextStarted() const { return infinity_context_started_; }
    bool InfinityContextInited() const { return infinity_context_inited_...
```

[↑ Back to docs](infinity_context_cppm_docs.md)

### `infinity_context_started_`

```

    bool InfinityContextStarted() const { return infinity_context_started_; }
    bool InfinityContextInited() const { return infinity_context_inited...
```

[↑ Back to docs](infinity_context_cppm_docs.md)

### `infinity_core`

```

export module infinity_core:infinity_context;

```

[↑ Back to docs](infinity_context_cppm_docs.md)

### `inline`

```
public:
    [[nodiscard]] inline TaskScheduler *task_scheduler() noexcept { return task_scheduler_.get(); }

```

[↑ Back to docs](infinity_context_cppm_docs.md)

### `inverting_thread_pool_`

```

    [[nodiscard]] inline ctpl::thread_pool &GetFulltextInvertingThreadPool() { return inverting_thread_pool_; }
    [[nodiscard]] inline ctpl::thread...
```

[↑ Back to docs](infinity_context_cppm_docs.md)


## K

### `KIND`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](infinity_context_cppm_docs.md)


## L

### `LICENSE`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](infinity_context_cppm_docs.md)

### `License`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](infinity_context_cppm_docs.md)

### `Licensed`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](infinity_context_cppm_docs.md)

### `language`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](infinity_context_cppm_docs.md)

### `law`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](infinity_context_cppm_docs.md)

### `leader_ip`

```
                            const std::string &node_name = {},
                            std::string leader_ip = {},
                            u16...
```

[↑ Back to docs](infinity_context_cppm_docs.md)

### `leader_port`

```
                            std::string leader_ip = {},
                            u16 leader_port = {});
    bool IsAdminRole() const { return GetSe...
```

[↑ Back to docs](infinity_context_cppm_docs.md)

### `licenses`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](infinity_context_cppm_docs.md)

### `limitations`

```
// See the License for the specific language governing permissions and
// limitations under the License.

```

[↑ Back to docs](infinity_context_cppm_docs.md)

### `lsg_build_thread_pool_`

```
    [[nodiscard]] inline ctpl::thread_pool &GetFulltextCommitingThreadPool() { return commiting_thread_pool_; }
    [[nodiscard]] inline ctpl::thread_...
```

[↑ Back to docs](infinity_context_cppm_docs.md)


## M

### `m_flag`

```
    void InitPhase2(bool admin_flag = false);
    //    void InitAdminMode(const std::shared_ptr<std::string> &config_path, bool m_flag = false, Defau...
```

[↑ Back to docs](infinity_context_cppm_docs.md)

### `may`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](infinity_context_cppm_docs.md)

### `module`

```

export module infinity_core:infinity_context;

```

[↑ Back to docs](infinity_context_cppm_docs.md)


## N

### `NodeRole`

```

    NodeRole GetServerRole() const;

```

[↑ Back to docs](infinity_context_cppm_docs.md)

### `namespace`

```

namespace infinity {
struct DefaultConfig;
```

[↑ Back to docs](infinity_context_cppm_docs.md)

### `node_name`

```
                            bool from_leader = false,
                            const std::string &node_name = {},
                            std::...
```

[↑ Back to docs](infinity_context_cppm_docs.md)

### `nodiscard`

```
public:
    [[nodiscard]] inline TaskScheduler *task_scheduler() noexcept { return task_scheduler_.get(); }

```

[↑ Back to docs](infinity_context_cppm_docs.md)

### `noexcept`

```
public:
    [[nodiscard]] inline TaskScheduler *task_scheduler() noexcept { return task_scheduler_.get(); }

```

[↑ Back to docs](infinity_context_cppm_docs.md)

### `not`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](infinity_context_cppm_docs.md)

### `nullptr`

```
    [[nodiscard]] inline PersistenceManager *persistence_manager() noexcept {
        return (storage_ == nullptr) ? nullptr : storage_->persistence_m...
```

[↑ Back to docs](infinity_context_cppm_docs.md)


## O

### `Only`

```

    // Only used by UT
    void SetConfig(std::unique_ptr<Config> &&config);
```

[↑ Back to docs](infinity_context_cppm_docs.md)

### `obtain`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](infinity_context_cppm_docs.md)

### `org`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](infinity_context_cppm_docs.md)


## P

### `PersistenceManager`

```
class ResourceManager;
class PersistenceManager;
struct Config;
```

[↑ Back to docs](infinity_context_cppm_docs.md)

### `permissions`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](infinity_context_cppm_docs.md)

### `persistence_manager`

```

    [[nodiscard]] inline PersistenceManager *persistence_manager() noexcept {
        return (storage_ == nullptr) ? nullptr : storage_->persistence_...
```

[↑ Back to docs](infinity_context_cppm_docs.md)

### `private`

```

private:
    friend class Singleton;
```

[↑ Back to docs](infinity_context_cppm_docs.md)

### `public`

```

export class InfinityContext : public Singleton<InfinityContext> {
public:
```

[↑ Back to docs](infinity_context_cppm_docs.md)


## R

### `ResourceManager`

```
class SessionManager;
class ResourceManager;
class PersistenceManager;
```

[↑ Back to docs](infinity_context_cppm_docs.md)

### `RestoreIndexThreadPoolToDefault`

```
    void SetIndexThreadPool();
    void RestoreIndexThreadPoolToDefault();

```

[↑ Back to docs](infinity_context_cppm_docs.md)

### `required`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](infinity_context_cppm_docs.md)

### `reserved`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](infinity_context_cppm_docs.md)

### `resource_manager`

```

    [[nodiscard]] inline ResourceManager *resource_manager() noexcept { return resource_manager_.get(); }

```

[↑ Back to docs](infinity_context_cppm_docs.md)

### `resource_manager_`

```

    [[nodiscard]] inline ResourceManager *resource_manager() noexcept { return resource_manager_.get(); }

```

[↑ Back to docs](infinity_context_cppm_docs.md)

### `return`

```
public:
    [[nodiscard]] inline TaskScheduler *task_scheduler() noexcept { return task_scheduler_.get(); }

```

[↑ Back to docs](infinity_context_cppm_docs.md)

### `rights`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](infinity_context_cppm_docs.md)


## S

### `See`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](infinity_context_cppm_docs.md)

### `SessionManager`

```
struct DefaultConfig;
class SessionManager;
class ResourceManager;
```

[↑ Back to docs](infinity_context_cppm_docs.md)

### `SetConfig`

```
    // Only used by UT
    void SetConfig(std::unique_ptr<Config> &&config);

```

[↑ Back to docs](infinity_context_cppm_docs.md)

### `SetIndexThreadPool`

```

    void SetIndexThreadPool();
    void RestoreIndexThreadPoolToDefault();
```

[↑ Back to docs](infinity_context_cppm_docs.md)

### `Singleton`

```

export class InfinityContext : public Singleton<InfinityContext> {
public:
```

[↑ Back to docs](infinity_context_cppm_docs.md)

### `StartThriftServers`

```
    void AddThriftServerFn(std::function<void()> start_func, std::function<void()> stop_func);
    void StartThriftServers();
    void StopThriftServe...
```

[↑ Back to docs](infinity_context_cppm_docs.md)

### `Status`

```
    //    void InitAdminMode(const std::shared_ptr<std::string> &config_path, bool m_flag = false, DefaultConfig *default_config = nullptr);
    Statu...
```

[↑ Back to docs](infinity_context_cppm_docs.md)

### `StopThriftServers`

```
    void StartThriftServers();
    void StopThriftServers();

```

[↑ Back to docs](infinity_context_cppm_docs.md)

### `Storage`

```

    [[nodiscard]] inline Storage *storage() noexcept { return storage_.get(); }

```

[↑ Back to docs](infinity_context_cppm_docs.md)

### `session_manager`

```

    [[nodiscard]] inline SessionManager *session_manager() noexcept { return session_mgr_.get(); }

```

[↑ Back to docs](infinity_context_cppm_docs.md)

### `session_mgr_`

```

    [[nodiscard]] inline SessionManager *session_manager() noexcept { return session_mgr_.get(); }

```

[↑ Back to docs](infinity_context_cppm_docs.md)

### `shared_ptr`

```

    void InitPhase1(const std::shared_ptr<std::string> &config_path, DefaultConfig *default_config = nullptr);
    void InitPhase2(bool admin_flag = ...
```

[↑ Back to docs](infinity_context_cppm_docs.md)

### `singleton`

```
import :status;
import :singleton;
import :storage;
```

[↑ Back to docs](infinity_context_cppm_docs.md)

### `software`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](infinity_context_cppm_docs.md)

### `specific`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](infinity_context_cppm_docs.md)

### `start_func`

```

    void AddThriftServerFn(std::function<void()> start_func, std::function<void()> stop_func);
    void StartThriftServers();
```

[↑ Back to docs](infinity_context_cppm_docs.md)

### `start_server_`

```
    std::function<void()> stop_servers_func_{};
    std::atomic_bool start_server_{false};
};
```

[↑ Back to docs](infinity_context_cppm_docs.md)

### `start_servers_func_`

```

    std::function<void()> start_servers_func_{};
    std::function<void()> stop_servers_func_{};
```

[↑ Back to docs](infinity_context_cppm_docs.md)

### `status`

```

import :status;
import :singleton;
```

[↑ Back to docs](infinity_context_cppm_docs.md)

### `std`

```

    void InitPhase1(const std::shared_ptr<std::string> &config_path, DefaultConfig *default_config = nullptr);
    void InitPhase2(bool admin_flag = ...
```

[↑ Back to docs](infinity_context_cppm_docs.md)

### `stop_func`

```

    void AddThriftServerFn(std::function<void()> start_func, std::function<void()> stop_func);
    void StartThriftServers();
```

[↑ Back to docs](infinity_context_cppm_docs.md)

### `stop_servers_func_`

```
    std::function<void()> start_servers_func_{};
    std::function<void()> stop_servers_func_{};
    std::atomic_bool start_server_{false};
```

[↑ Back to docs](infinity_context_cppm_docs.md)

### `storage`

```
import :singleton;
import :storage;
import :task_scheduler;
```

[↑ Back to docs](infinity_context_cppm_docs.md)

### `storage_`

```

    [[nodiscard]] inline Storage *storage() noexcept { return storage_.get(); }

```

[↑ Back to docs](infinity_context_cppm_docs.md)

### `string`

```

    void InitPhase1(const std::shared_ptr<std::string> &config_path, DefaultConfig *default_config = nullptr);
    void InitPhase2(bool admin_flag = ...
```

[↑ Back to docs](infinity_context_cppm_docs.md)

### `struct`

```
namespace infinity {
struct DefaultConfig;
class SessionManager;
```

[↑ Back to docs](infinity_context_cppm_docs.md)


## T

### `TaskScheduler`

```
public:
    [[nodiscard]] inline TaskScheduler *task_scheduler() noexcept { return task_scheduler_.get(); }

```

[↑ Back to docs](infinity_context_cppm_docs.md)

### `target_role`

```
    //    void InitAdminMode(const std::shared_ptr<std::string> &config_path, bool m_flag = false, DefaultConfig *default_config = nullptr);
    Statu...
```

[↑ Back to docs](infinity_context_cppm_docs.md)

### `task_scheduler`

```
import :storage;
import :task_scheduler;
import :cluster_manager;
```

[↑ Back to docs](infinity_context_cppm_docs.md)

### `task_scheduler_`

```
public:
    [[nodiscard]] inline TaskScheduler *task_scheduler() noexcept { return task_scheduler_.get(); }

```

[↑ Back to docs](infinity_context_cppm_docs.md)

### `the`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](infinity_context_cppm_docs.md)

### `third_party`

```

import third_party;

```

[↑ Back to docs](infinity_context_cppm_docs.md)

### `this`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](infinity_context_cppm_docs.md)

### `thread_pool`

```

    [[nodiscard]] inline ctpl::thread_pool &GetFulltextInvertingThreadPool() { return inverting_thread_pool_; }
    [[nodiscard]] inline ctpl::thread...
```

[↑ Back to docs](infinity_context_cppm_docs.md)


## U

### `UnInit`

```

    void UnInit();

```

[↑ Back to docs](infinity_context_cppm_docs.md)

### `Unless`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](infinity_context_cppm_docs.md)

### `u16`

```
                            std::string leader_ip = {},
                            u16 leader_port = {});
    bool IsAdminRole() const { return GetSe...
```

[↑ Back to docs](infinity_context_cppm_docs.md)

### `under`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](infinity_context_cppm_docs.md)

### `unique_ptr`

```
    // Only used by UT
    void SetConfig(std::unique_ptr<Config> &&config);

```

[↑ Back to docs](infinity_context_cppm_docs.md)

### `use`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](infinity_context_cppm_docs.md)

### `used`

```

    // Only used by UT
    void SetConfig(std::unique_ptr<Config> &&config);
```

[↑ Back to docs](infinity_context_cppm_docs.md)


## V

### `Version`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](infinity_context_cppm_docs.md)

### `virtual`

```
    InfinityContext();
    virtual ~InfinityContext();

```

[↑ Back to docs](infinity_context_cppm_docs.md)

### `void`

```

    void InitPhase1(const std::shared_ptr<std::string> &config_path, DefaultConfig *default_config = nullptr);
    void InitPhase2(bool admin_flag = ...
```

[↑ Back to docs](infinity_context_cppm_docs.md)


## W

### `WARRANTIES`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](infinity_context_cppm_docs.md)

### `WITHOUT`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](infinity_context_cppm_docs.md)

### `with`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](infinity_context_cppm_docs.md)

### `writing`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](infinity_context_cppm_docs.md)

### `www`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](infinity_context_cppm_docs.md)


## Y

### `You`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](infinity_context_cppm_docs.md)

### `you`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](infinity_context_cppm_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
