# Keywords Index: peer_task.cppm

**Source:** `src/network/peer_task.cppm`
**Total Keywords:** 155

---


## A

### `ANY`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](peer_task_cppm_docs.md)

### `All`

```
// Copyright(C) 2024 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](peer_task_cppm_docs.md)

### `Apache`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](peer_task_cppm_docs.md)

### `admin_statement`

```

import admin_statement;
import global_resource_usage;
```

[↑ Back to docs](peer_task_cppm_docs.md)

### `agreed`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](peer_task_cppm_docs.md)

### `and`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](peer_task_cppm_docs.md)

### `apache`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](peer_task_cppm_docs.md)

### `applicable`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](peer_task_cppm_docs.md)

### `assigned`

```
    explicit PeerTask(PeerTaskType type, bool async = false)
        : type_(type), complete_(false), async_(async) // complete_ should not be assigne...
```

[↑ Back to docs](peer_task_cppm_docs.md)

### `async`

```
public:
    explicit PeerTask(PeerTaskType type, bool async = false)
        : type_(type), complete_(false), async_(async) // complete_ should not be...
```

[↑ Back to docs](peer_task_cppm_docs.md)

### `async_`

```
    explicit PeerTask(PeerTaskType type, bool async = false)
        : type_(type), complete_(false), async_(async) // complete_ should not be assigne...
```

[↑ Back to docs](peer_task_cppm_docs.md)


## B

### `BASIS`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](peer_task_cppm_docs.md)

### `before`

```
        : type_(type), complete_(false), async_(async) // complete_ should not be assigned false in wait(), otherwise it might be stuck in wait()
    ...
```

[↑ Back to docs](peer_task_cppm_docs.md)

### `bool`

```
public:
    explicit PeerTask(PeerTaskType type, bool async = false)
        : type_(type), complete_(false), async_(async) // complete_ should not be...
```

[↑ Back to docs](peer_task_cppm_docs.md)


## C

### `CONDITIONS`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](peer_task_cppm_docs.md)

### `ChangeRoleTask`

```

export class ChangeRoleTask final : public PeerTask {
public:
```

[↑ Back to docs](peer_task_cppm_docs.md)

### `Complete`

```

    void Complete() {
        if (async_) {
```

[↑ Back to docs](peer_task_cppm_docs.md)

### `Copyright`

```
// Copyright(C) 2024 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](peer_task_cppm_docs.md)

### `called`

```
        : type_(type), complete_(false), async_(async) // complete_ should not be assigned false in wait(), otherwise it might be stuck in wait()
    ...
```

[↑ Back to docs](peer_task_cppm_docs.md)

### `class`

```

export enum class PeerTaskType {
    kInvalid,
```

[↑ Back to docs](peer_task_cppm_docs.md)

### `complete`

```
    explicit PeerTask(PeerTaskType type, bool async = false)
        : type_(type), complete_(false), async_(async) // complete_ should not be assigne...
```

[↑ Back to docs](peer_task_cppm_docs.md)

### `complete_`

```
    explicit PeerTask(PeerTaskType type, bool async = false)
        : type_(type), complete_(false), async_(async) // complete_ should not be assigne...
```

[↑ Back to docs](peer_task_cppm_docs.md)

### `compliance`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](peer_task_cppm_docs.md)

### `condition_variable`

```
    mutable std::mutex mutex_{};
    std::condition_variable cv_{};
    bool complete_{false};
```

[↑ Back to docs](peer_task_cppm_docs.md)

### `const`

```

    [[nodiscard]] PeerTaskType Type() const { return type_; }

```

[↑ Back to docs](peer_task_cppm_docs.md)

### `copy`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](peer_task_cppm_docs.md)

### `cv_`

```
        std::unique_lock<std::mutex> locker(mutex_);
        cv_.wait(locker, [this] { return complete_; });
    }
```

[↑ Back to docs](peer_task_cppm_docs.md)


## D

### `DecrObjectCount`

```
#ifdef INFINITY_DEBUG
        GlobalResourceUsage::DecrObjectCount("PeerTask");
#endif
```

[↑ Back to docs](peer_task_cppm_docs.md)

### `distributed`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](peer_task_cppm_docs.md)


## E

### `either`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](peer_task_cppm_docs.md)

### `endif`

```
        GlobalResourceUsage::IncrObjectCount("PeerTask");
#endif
    }
```

[↑ Back to docs](peer_task_cppm_docs.md)

### `enum`

```

export enum class PeerTaskType {
    kInvalid,
```

[↑ Back to docs](peer_task_cppm_docs.md)

### `error_code_`

```
    // response
    i64 error_code_{};
    std::string error_message_{};
```

[↑ Back to docs](peer_task_cppm_docs.md)

### `error_message_`

```
    i64 error_code_{};
    std::string error_message_{};
    std::string leader_name_{};
```

[↑ Back to docs](peer_task_cppm_docs.md)

### `except`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](peer_task_cppm_docs.md)

### `explicit`

```
public:
    explicit PeerTask(PeerTaskType type, bool async = false)
        : type_(type), complete_(false), async_(async) // complete_ should not be...
```

[↑ Back to docs](peer_task_cppm_docs.md)

### `export`

```

export module infinity_core:peer_task;

```

[↑ Back to docs](peer_task_cppm_docs.md)

### `express`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](peer_task_cppm_docs.md)


## F

### `false`

```
public:
    explicit PeerTask(PeerTaskType type, bool async = false)
        : type_(type), complete_(false), async_(async) // complete_ should not be...
```

[↑ Back to docs](peer_task_cppm_docs.md)

### `file`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](peer_task_cppm_docs.md)

### `final`

```

export class TerminatePeerTask final : public PeerTask {
public:
```

[↑ Back to docs](peer_task_cppm_docs.md)

### `for`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](peer_task_cppm_docs.md)

### `force_async`

```
public:
    TerminatePeerTask(bool force_async) : PeerTask(PeerTaskType::kTerminate, force_async) {}

```

[↑ Back to docs](peer_task_cppm_docs.md)

### `forever`

```
        : type_(type), complete_(false), async_(async) // complete_ should not be assigned false in wait(), otherwise it might be stuck in wait()
    ...
```

[↑ Back to docs](peer_task_cppm_docs.md)


## G

### `GlobalResourceUsage`

```
#ifdef INFINITY_DEBUG
        GlobalResourceUsage::IncrObjectCount("PeerTask");
#endif
```

[↑ Back to docs](peer_task_cppm_docs.md)

### `global_resource_usage`

```
import admin_statement;
import global_resource_usage;

```

[↑ Back to docs](peer_task_cppm_docs.md)

### `governing`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](peer_task_cppm_docs.md)


## H

### `HeartBeatPeerTask`

```

export class HeartBeatPeerTask final : public PeerTask {
public:
```

[↑ Back to docs](peer_task_cppm_docs.md)

### `heartbeat_interval_`

```
    i64 leader_term_{};
    i64 heartbeat_interval_{}; // microseconds
};
```

[↑ Back to docs](peer_task_cppm_docs.md)

### `https`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](peer_task_cppm_docs.md)


## I

### `INFINITY_DEBUG`

```
    {
#ifdef INFINITY_DEBUG
        GlobalResourceUsage::IncrObjectCount("PeerTask");
```

[↑ Back to docs](peer_task_cppm_docs.md)

### `Inc`

```
// Copyright(C) 2024 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](peer_task_cppm_docs.md)

### `IncrObjectCount`

```
#ifdef INFINITY_DEBUG
        GlobalResourceUsage::IncrObjectCount("PeerTask");
#endif
```

[↑ Back to docs](peer_task_cppm_docs.md)

### `InfiniFlow`

```
// Copyright(C) 2024 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](peer_task_cppm_docs.md)

### `i64`

```
public:
    RegisterPeerTask(std::string node_name, NodeRole node_role, std::string node_ip, i64 node_port, i64 txn_ts)
        : PeerTask(PeerTaskTyp...
```

[↑ Back to docs](peer_task_cppm_docs.md)

### `ifdef`

```
    {
#ifdef INFINITY_DEBUG
        GlobalResourceUsage::IncrObjectCount("PeerTask");
```

[↑ Back to docs](peer_task_cppm_docs.md)

### `implied`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](peer_task_cppm_docs.md)

### `import`

```

import :node_info;

```

[↑ Back to docs](peer_task_cppm_docs.md)

### `infinity`

```

export module infinity_core:peer_task;

```

[↑ Back to docs](peer_task_cppm_docs.md)

### `infinity_core`

```

export module infinity_core:peer_task;

```

[↑ Back to docs](peer_task_cppm_docs.md)


## K

### `KIND`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](peer_task_cppm_docs.md)


## L

### `LICENSE`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](peer_task_cppm_docs.md)

### `License`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](peer_task_cppm_docs.md)

### `Licensed`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](peer_task_cppm_docs.md)

### `language`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](peer_task_cppm_docs.md)

### `law`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](peer_task_cppm_docs.md)

### `leader_name_`

```
    std::string error_message_{};
    std::string leader_name_{};
    i64 leader_term_{};
```

[↑ Back to docs](peer_task_cppm_docs.md)

### `leader_term_`

```
    std::string leader_name_{};
    i64 leader_term_{};
    i64 heartbeat_interval_{}; // microseconds
```

[↑ Back to docs](peer_task_cppm_docs.md)

### `licenses`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](peer_task_cppm_docs.md)

### `limitations`

```
// See the License for the specific language governing permissions and
// limitations under the License.

```

[↑ Back to docs](peer_task_cppm_docs.md)

### `locker`

```
        }
        std::unique_lock<std::mutex> locker(mutex_);
        cv_.wait(locker, [this] { return complete_; });
```

[↑ Back to docs](peer_task_cppm_docs.md)

### `log_strings`

```
public:
    SyncLogTask(const std::string &node_name, const std::vector<std::shared_ptr<std::string>> &log_strings, bool on_register)
        : PeerTa...
```

[↑ Back to docs](peer_task_cppm_docs.md)

### `log_strings_`

```
    SyncLogTask(const std::string &node_name, const std::vector<std::shared_ptr<std::string>> &log_strings, bool on_register)
        : PeerTask(PeerT...
```

[↑ Back to docs](peer_task_cppm_docs.md)


## M

### `may`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](peer_task_cppm_docs.md)

### `microseconds`

```
    i64 leader_term_{};
    i64 heartbeat_interval_{}; // microseconds
};
```

[↑ Back to docs](peer_task_cppm_docs.md)

### `might`

```
    explicit PeerTask(PeerTaskType type, bool async = false)
        : type_(type), complete_(false), async_(async) // complete_ should not be assigne...
```

[↑ Back to docs](peer_task_cppm_docs.md)

### `module`

```

export module infinity_core:peer_task;

```

[↑ Back to docs](peer_task_cppm_docs.md)

### `move`

```
    RegisterPeerTask(std::string node_name, NodeRole node_role, std::string node_ip, i64 node_port, i64 txn_ts)
        : PeerTask(PeerTaskType::kRegi...
```

[↑ Back to docs](peer_task_cppm_docs.md)

### `mutable`

```
    PeerTaskType type_{PeerTaskType::kInvalid};
    mutable std::mutex mutex_{};
    std::condition_variable cv_{};
```

[↑ Back to docs](peer_task_cppm_docs.md)

### `mutex`

```
        }
        std::unique_lock<std::mutex> locker(mutex_);
        cv_.wait(locker, [this] { return complete_; });
```

[↑ Back to docs](peer_task_cppm_docs.md)

### `mutex_`

```
        }
        std::unique_lock<std::mutex> locker(mutex_);
        cv_.wait(locker, [this] { return complete_; });
```

[↑ Back to docs](peer_task_cppm_docs.md)


## N

### `NodeInfo`

```
    i64 leader_term_{};
    std::vector<std::shared_ptr<NodeInfo>> other_nodes_{};
    NodeStatus sender_status_{NodeStatus::kInvalid};
```

[↑ Back to docs](peer_task_cppm_docs.md)

### `NodeRole`

```
public:
    RegisterPeerTask(std::string node_name, NodeRole node_role, std::string node_ip, i64 node_port, i64 txn_ts)
        : PeerTask(PeerTaskTyp...
```

[↑ Back to docs](peer_task_cppm_docs.md)

### `NodeStatus`

```
    std::vector<std::shared_ptr<NodeInfo>> other_nodes_{};
    NodeStatus sender_status_{NodeStatus::kInvalid};
};
```

[↑ Back to docs](peer_task_cppm_docs.md)

### `namespace`

```

namespace infinity {

```

[↑ Back to docs](peer_task_cppm_docs.md)

### `node_info`

```

import :node_info;

```

[↑ Back to docs](peer_task_cppm_docs.md)

### `node_ip`

```
public:
    RegisterPeerTask(std::string node_name, NodeRole node_role, std::string node_ip, i64 node_port, i64 txn_ts)
        : PeerTask(PeerTaskTyp...
```

[↑ Back to docs](peer_task_cppm_docs.md)

### `node_ip_`

```
    RegisterPeerTask(std::string node_name, NodeRole node_role, std::string node_ip, i64 node_port, i64 txn_ts)
        : PeerTask(PeerTaskType::kRegi...
```

[↑ Back to docs](peer_task_cppm_docs.md)

### `node_name`

```
public:
    RegisterPeerTask(std::string node_name, NodeRole node_role, std::string node_ip, i64 node_port, i64 txn_ts)
        : PeerTask(PeerTaskTyp...
```

[↑ Back to docs](peer_task_cppm_docs.md)

### `node_name_`

```
    RegisterPeerTask(std::string node_name, NodeRole node_role, std::string node_ip, i64 node_port, i64 txn_ts)
        : PeerTask(PeerTaskType::kRegi...
```

[↑ Back to docs](peer_task_cppm_docs.md)

### `node_port`

```
public:
    RegisterPeerTask(std::string node_name, NodeRole node_role, std::string node_ip, i64 node_port, i64 txn_ts)
        : PeerTask(PeerTaskTyp...
```

[↑ Back to docs](peer_task_cppm_docs.md)

### `node_port_`

```
        : PeerTask(PeerTaskType::kRegister), node_name_(std::move(node_name)), node_role_(node_role), node_ip_(std::move(node_ip)),
          node_por...
```

[↑ Back to docs](peer_task_cppm_docs.md)

### `node_role`

```
public:
    RegisterPeerTask(std::string node_name, NodeRole node_role, std::string node_ip, i64 node_port, i64 txn_ts)
        : PeerTask(PeerTaskTyp...
```

[↑ Back to docs](peer_task_cppm_docs.md)

### `node_role_`

```
    RegisterPeerTask(std::string node_name, NodeRole node_role, std::string node_ip, i64 node_port, i64 txn_ts)
        : PeerTask(PeerTaskType::kRegi...
```

[↑ Back to docs](peer_task_cppm_docs.md)

### `nodiscard`

```

    [[nodiscard]] PeerTaskType Type() const { return type_; }

```

[↑ Back to docs](peer_task_cppm_docs.md)

### `not`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](peer_task_cppm_docs.md)

### `notify_one`

```
        complete_ = true;
        cv_.notify_one();
    }
```

[↑ Back to docs](peer_task_cppm_docs.md)


## O

### `obtain`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](peer_task_cppm_docs.md)

### `on_register`

```
public:
    SyncLogTask(const std::string &node_name, const std::vector<std::shared_ptr<std::string>> &log_strings, bool on_register)
        : PeerTa...
```

[↑ Back to docs](peer_task_cppm_docs.md)

### `on_register_`

```
    SyncLogTask(const std::string &node_name, const std::vector<std::shared_ptr<std::string>> &log_strings, bool on_register)
        : PeerTask(PeerT...
```

[↑ Back to docs](peer_task_cppm_docs.md)

### `org`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](peer_task_cppm_docs.md)

### `other_nodes_`

```
    i64 leader_term_{};
    std::vector<std::shared_ptr<NodeInfo>> other_nodes_{};
    NodeStatus sender_status_{NodeStatus::kInvalid};
```

[↑ Back to docs](peer_task_cppm_docs.md)

### `otherwise`

```
    explicit PeerTask(PeerTaskType type, bool async = false)
        : type_(type), complete_(false), async_(async) // complete_ should not be assigne...
```

[↑ Back to docs](peer_task_cppm_docs.md)


## P

### `PeerTask`

```

export enum class PeerTaskType {
    kInvalid,
```

[↑ Back to docs](peer_task_cppm_docs.md)

### `PeerTaskType`

```

export enum class PeerTaskType {
    kInvalid,
```

[↑ Back to docs](peer_task_cppm_docs.md)

### `peer_task`

```

export module infinity_core:peer_task;

```

[↑ Back to docs](peer_task_cppm_docs.md)

### `permissions`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](peer_task_cppm_docs.md)

### `protected`

```

protected:
    PeerTaskType type_{PeerTaskType::kInvalid};
```

[↑ Back to docs](peer_task_cppm_docs.md)

### `public`

```
export class PeerTask {
public:
    explicit PeerTask(PeerTaskType type, bool async = false)
```

[↑ Back to docs](peer_task_cppm_docs.md)


## R

### `RegisterPeerTask`

```

export class RegisterPeerTask final : public PeerTask {
public:
```

[↑ Back to docs](peer_task_cppm_docs.md)

### `required`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](peer_task_cppm_docs.md)

### `reserved`

```
// Copyright(C) 2024 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](peer_task_cppm_docs.md)

### `response`

```

    // response
    i64 error_code_{};
```

[↑ Back to docs](peer_task_cppm_docs.md)

### `return`

```
        if (async_) {
            return;
        }
```

[↑ Back to docs](peer_task_cppm_docs.md)

### `rights`

```
// Copyright(C) 2024 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](peer_task_cppm_docs.md)

### `role_name`

```
public:
    ChangeRoleTask(std::string node_name, std::string role_name)
        : PeerTask(PeerTaskType::kChangeRole), node_name_(node_name), role_na...
```

[↑ Back to docs](peer_task_cppm_docs.md)

### `role_name_`

```
    ChangeRoleTask(std::string node_name, std::string role_name)
        : PeerTask(PeerTaskType::kChangeRole), node_name_(node_name), role_name_(std:...
```

[↑ Back to docs](peer_task_cppm_docs.md)


## S

### `See`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](peer_task_cppm_docs.md)

### `SyncLogTask`

```

export class SyncLogTask final : public PeerTask {
public:
```

[↑ Back to docs](peer_task_cppm_docs.md)

### `sender_status_`

```
    std::vector<std::shared_ptr<NodeInfo>> other_nodes_{};
    NodeStatus sender_status_{NodeStatus::kInvalid};
};
```

[↑ Back to docs](peer_task_cppm_docs.md)

### `shared_ptr`

```
    i64 leader_term_{};
    std::vector<std::shared_ptr<NodeInfo>> other_nodes_{};
    NodeStatus sender_status_{NodeStatus::kInvalid};
```

[↑ Back to docs](peer_task_cppm_docs.md)

### `should`

```
    explicit PeerTask(PeerTaskType type, bool async = false)
        : type_(type), complete_(false), async_(async) // complete_ should not be assigne...
```

[↑ Back to docs](peer_task_cppm_docs.md)

### `software`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](peer_task_cppm_docs.md)

### `specific`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](peer_task_cppm_docs.md)

### `std`

```

import std;

```

[↑ Back to docs](peer_task_cppm_docs.md)

### `string`

```

    virtual std::string ToString() const = 0;

```

[↑ Back to docs](peer_task_cppm_docs.md)

### `stuck`

```
    explicit PeerTask(PeerTaskType type, bool async = false)
        : type_(type), complete_(false), async_(async) // complete_ should not be assigne...
```

[↑ Back to docs](peer_task_cppm_docs.md)


## T

### `TerminatePeerTask`

```

export class TerminatePeerTask final : public PeerTask {
public:
```

[↑ Back to docs](peer_task_cppm_docs.md)

### `ToString`

```

    virtual std::string ToString() const = 0;

```

[↑ Back to docs](peer_task_cppm_docs.md)

### `Type`

```

export enum class PeerTaskType {
    kInvalid,
```

[↑ Back to docs](peer_task_cppm_docs.md)

### `the`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](peer_task_cppm_docs.md)

### `this`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](peer_task_cppm_docs.md)

### `true`

```
        std::unique_lock<std::mutex> locker(mutex_);
        complete_ = true;
        cv_.notify_one();
```

[↑ Back to docs](peer_task_cppm_docs.md)

### `txn_ts`

```
public:
    RegisterPeerTask(std::string node_name, NodeRole node_role, std::string node_ip, i64 node_port, i64 txn_ts)
        : PeerTask(PeerTaskTyp...
```

[↑ Back to docs](peer_task_cppm_docs.md)

### `txn_ts_`

```
        : PeerTask(PeerTaskType::kRegister), node_name_(std::move(node_name)), node_role_(node_role), node_ip_(std::move(node_ip)),
          node_por...
```

[↑ Back to docs](peer_task_cppm_docs.md)

### `type`

```
public:
    explicit PeerTask(PeerTaskType type, bool async = false)
        : type_(type), complete_(false), async_(async) // complete_ should not be...
```

[↑ Back to docs](peer_task_cppm_docs.md)

### `type_`

```
    explicit PeerTask(PeerTaskType type, bool async = false)
        : type_(type), complete_(false), async_(async) // complete_ should not be assigne...
```

[↑ Back to docs](peer_task_cppm_docs.md)


## U

### `Unless`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](peer_task_cppm_docs.md)

### `UnregisterPeerTask`

```

export class UnregisterPeerTask final : public PeerTask {
public:
```

[↑ Back to docs](peer_task_cppm_docs.md)

### `under`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](peer_task_cppm_docs.md)

### `unique_lock`

```
        }
        std::unique_lock<std::mutex> locker(mutex_);
        cv_.wait(locker, [this] { return complete_; });
```

[↑ Back to docs](peer_task_cppm_docs.md)

### `use`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](peer_task_cppm_docs.md)


## V

### `Version`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](peer_task_cppm_docs.md)

### `vector`

```
    i64 leader_term_{};
    std::vector<std::shared_ptr<NodeInfo>> other_nodes_{};
    NodeStatus sender_status_{NodeStatus::kInvalid};
```

[↑ Back to docs](peer_task_cppm_docs.md)

### `virtual`

```
    }
    virtual ~PeerTask() {
#ifdef INFINITY_DEBUG
```

[↑ Back to docs](peer_task_cppm_docs.md)

### `void`

```

    void Wait() {
        if (async_) {
```

[↑ Back to docs](peer_task_cppm_docs.md)


## W

### `WARRANTIES`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](peer_task_cppm_docs.md)

### `WITHOUT`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](peer_task_cppm_docs.md)

### `Wait`

```

    void Wait() {
        if (async_) {
```

[↑ Back to docs](peer_task_cppm_docs.md)

### `wait`

```
    explicit PeerTask(PeerTaskType type, bool async = false)
        : type_(type), complete_(false), async_(async) // complete_ should not be assigne...
```

[↑ Back to docs](peer_task_cppm_docs.md)

### `with`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](peer_task_cppm_docs.md)

### `writing`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](peer_task_cppm_docs.md)

### `www`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](peer_task_cppm_docs.md)


## Y

### `You`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](peer_task_cppm_docs.md)

### `you`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](peer_task_cppm_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
