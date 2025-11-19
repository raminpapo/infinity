# Keywords Index: node_info.cppm

**Source:** `src/network/node_info.cppm`
**Total Keywords:** 148

---


## A

### `ANY`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](node_info_cppm_docs.md)

### `All`

```
// Copyright(C) 2024 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](node_info_cppm_docs.md)

### `Apache`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](node_info_cppm_docs.md)

### `admin_statement`

```

import admin_statement;

```

[↑ Back to docs](node_info_cppm_docs.md)

### `agreed`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](node_info_cppm_docs.md)

### `and`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](node_info_cppm_docs.md)

### `apache`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](node_info_cppm_docs.md)

### `applicable`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](node_info_cppm_docs.md)

### `atomic`

```
    mutable std::mutex node_mutex_{};
    std::atomic<NodeRole> node_role_{NodeRole::kUnInitialized};
    std::atomic<NodeStatus> node_status_{NodeSta...
```

[↑ Back to docs](node_info_cppm_docs.md)


## B

### `BASIS`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](node_info_cppm_docs.md)

### `bool`

```

    bool IsSameNode(const NodeInfo &other);

```

[↑ Back to docs](node_info_cppm_docs.md)


## C

### `CONDITIONS`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](node_info_cppm_docs.md)

### `Copyright`

```
// Copyright(C) 2024 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](node_info_cppm_docs.md)

### `calculate`

```
    std::atomic<i64> heartbeat_interval_{}; // provide by leader and used by follower and learner;
    std::atomic<u64> heartbeat_count_{};    // give...
```

[↑ Back to docs](node_info_cppm_docs.md)

### `class`

```

export enum class NodeStatus { kAlive, kTimeout, kLostConnection, kRemoved, kInvalid };

```

[↑ Back to docs](node_info_cppm_docs.md)

### `comes`

```
    // u64 update_interval_{}; // seconds
    // std::string from_{}; // Which node the information comes from.
};
```

[↑ Back to docs](node_info_cppm_docs.md)

### `compliance`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](node_info_cppm_docs.md)

### `const`

```
             NodeStatus status,
             const std::string &name,
             const std::string &ip_addr,
```

[↑ Back to docs](node_info_cppm_docs.md)

### `copy`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](node_info_cppm_docs.md)


## D

### `distributed`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](node_info_cppm_docs.md)


## E

### `either`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](node_info_cppm_docs.md)

### `enum`

```

export enum class NodeStatus { kAlive, kTimeout, kLostConnection, kRemoved, kInvalid };

```

[↑ Back to docs](node_info_cppm_docs.md)

### `except`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](node_info_cppm_docs.md)

### `export`

```

export module infinity_core:node_info;

```

[↑ Back to docs](node_info_cppm_docs.md)

### `express`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](node_info_cppm_docs.md)


## F

### `file`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](node_info_cppm_docs.md)

### `follower`

```
    std::atomic<i64> leader_term_{};
    std::atomic<i64> heartbeat_interval_{}; // provide by leader and used by follower and learner;
    std::atomi...
```

[↑ Back to docs](node_info_cppm_docs.md)

### `for`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](node_info_cppm_docs.md)

### `from`

```
    // u64 update_interval_{}; // seconds
    // std::string from_{}; // Which node the information comes from.
};
```

[↑ Back to docs](node_info_cppm_docs.md)

### `from_`

```
    // u64 update_interval_{}; // seconds
    // std::string from_{}; // Which node the information comes from.
};
```

[↑ Back to docs](node_info_cppm_docs.md)


## G

### `given`

```
    std::atomic<i64> heartbeat_interval_{}; // provide by leader and used by follower and learner;
    std::atomic<u64> heartbeat_count_{};    // give...
```

[↑ Back to docs](node_info_cppm_docs.md)

### `governing`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](node_info_cppm_docs.md)


## H

### `heartbeat`

```
             u64 update_ts,
             u64 heartbeat_count);
    NodeInfo(NodeRole role, NodeStatus status, const std::string &name, const std::stri...
```

[↑ Back to docs](node_info_cppm_docs.md)

### `heartbeat_count`

```
             u64 update_ts,
             u64 heartbeat_count);
    NodeInfo(NodeRole role, NodeStatus status, const std::string &name, const std::stri...
```

[↑ Back to docs](node_info_cppm_docs.md)

### `heartbeat_count_`

```

    void heartbeat_count_increase() { ++heartbeat_count_; }
    u64 heartbeat_count() const { return heartbeat_count_; }
```

[↑ Back to docs](node_info_cppm_docs.md)

### `heartbeat_count_increase`

```

    void heartbeat_count_increase() { ++heartbeat_count_; }
    u64 heartbeat_count() const { return heartbeat_count_; }
```

[↑ Back to docs](node_info_cppm_docs.md)

### `heartbeat_interval`

```

    void set_heartbeat_interval(i64 heartbeat_interval) { heartbeat_interval_ = heartbeat_interval; }
    i64 heartbeat_interval() const { return hea...
```

[↑ Back to docs](node_info_cppm_docs.md)

### `heartbeat_interval_`

```

    void set_heartbeat_interval(i64 heartbeat_interval) { heartbeat_interval_ = heartbeat_interval; }
    i64 heartbeat_interval() const { return hea...
```

[↑ Back to docs](node_info_cppm_docs.md)

### `how`

```
    std::atomic<i64> heartbeat_interval_{}; // provide by leader and used by follower and learner;
    std::atomic<u64> heartbeat_count_{};    // give...
```

[↑ Back to docs](node_info_cppm_docs.md)

### `https`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](node_info_cppm_docs.md)


## I

### `Inc`

```
// Copyright(C) 2024 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](node_info_cppm_docs.md)

### `InfiniFlow`

```
// Copyright(C) 2024 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](node_info_cppm_docs.md)

### `IsSameNode`

```

    bool IsSameNode(const NodeInfo &other);

```

[↑ Back to docs](node_info_cppm_docs.md)

### `i64`

```
             const std::string &ip_addr,
             i64 port,
             i64 txn_ts,
```

[↑ Back to docs](node_info_cppm_docs.md)

### `implied`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](node_info_cppm_docs.md)

### `import`

```

import :infinity_type;

```

[↑ Back to docs](node_info_cppm_docs.md)

### `infinity`

```

export module infinity_core:node_info;

```

[↑ Back to docs](node_info_cppm_docs.md)

### `infinity_core`

```

export module infinity_core:node_info;

```

[↑ Back to docs](node_info_cppm_docs.md)

### `infinity_type`

```

import :infinity_type;

```

[↑ Back to docs](node_info_cppm_docs.md)

### `information`

```
    // u64 update_interval_{}; // seconds
    // std::string from_{}; // Which node the information comes from.
};
```

[↑ Back to docs](node_info_cppm_docs.md)

### `ip_addr`

```
             const std::string &name,
             const std::string &ip_addr,
             i64 port,
```

[↑ Back to docs](node_info_cppm_docs.md)

### `ip_address_`

```
    std::string node_name_{};
    std::string ip_address_{};
    std::atomic<i64> port_{};
```

[↑ Back to docs](node_info_cppm_docs.md)


## K

### `KIND`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](node_info_cppm_docs.md)


## L

### `LICENSE`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](node_info_cppm_docs.md)

### `License`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](node_info_cppm_docs.md)

### `Licensed`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](node_info_cppm_docs.md)

### `language`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](node_info_cppm_docs.md)

### `law`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](node_info_cppm_docs.md)

### `leader`

```

    void set_leader_term(i64 new_leader_term) { leader_term_ = new_leader_term; }
    i64 leader_term() const { return leader_term_; }
```

[↑ Back to docs](node_info_cppm_docs.md)

### `leader_term`

```

    void set_leader_term(i64 new_leader_term) { leader_term_ = new_leader_term; }
    i64 leader_term() const { return leader_term_; }
```

[↑ Back to docs](node_info_cppm_docs.md)

### `leader_term_`

```

    void set_leader_term(i64 new_leader_term) { leader_term_ = new_leader_term; }
    i64 leader_term() const { return leader_term_; }
```

[↑ Back to docs](node_info_cppm_docs.md)

### `learner`

```
    std::atomic<i64> leader_term_{};
    std::atomic<i64> heartbeat_interval_{}; // provide by leader and used by follower and learner;
    std::atomi...
```

[↑ Back to docs](node_info_cppm_docs.md)

### `licenses`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](node_info_cppm_docs.md)

### `limitations`

```
// See the License for the specific language governing permissions and
// limitations under the License.

```

[↑ Back to docs](node_info_cppm_docs.md)


## M

### `many`

```
    std::atomic<i64> heartbeat_interval_{}; // provide by leader and used by follower and learner;
    std::atomic<u64> heartbeat_count_{};    // give...
```

[↑ Back to docs](node_info_cppm_docs.md)

### `may`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](node_info_cppm_docs.md)

### `module`

```

export module infinity_core:node_info;

```

[↑ Back to docs](node_info_cppm_docs.md)

### `mutable`

```
private:
    mutable std::mutex node_mutex_{};
    std::atomic<NodeRole> node_role_{NodeRole::kUnInitialized};
```

[↑ Back to docs](node_info_cppm_docs.md)

### `mutex`

```
private:
    mutable std::mutex node_mutex_{};
    std::atomic<NodeRole> node_role_{NodeRole::kUnInitialized};
```

[↑ Back to docs](node_info_cppm_docs.md)


## N

### `NodeInfo`

```

export class NodeInfo {
public:
```

[↑ Back to docs](node_info_cppm_docs.md)

### `NodeRole`

```
public:
    NodeInfo(NodeRole role,
             NodeStatus status,
```

[↑ Back to docs](node_info_cppm_docs.md)

### `NodeStatus`

```

export enum class NodeStatus { kAlive, kTimeout, kLostConnection, kRemoved, kInvalid };

```

[↑ Back to docs](node_info_cppm_docs.md)

### `name`

```

namespace infinity {

```

[↑ Back to docs](node_info_cppm_docs.md)

### `namespace`

```

namespace infinity {

```

[↑ Back to docs](node_info_cppm_docs.md)

### `new_leader_term`

```

    void set_leader_term(i64 new_leader_term) { leader_term_ = new_leader_term; }
    i64 leader_term() const { return leader_term_; }
```

[↑ Back to docs](node_info_cppm_docs.md)

### `new_node_ip`

```

    void set_node_ip(const std::string &new_node_ip);
    std::string node_ip() const;
```

[↑ Back to docs](node_info_cppm_docs.md)

### `new_node_name`

```

    void set_node_name(const std::string &new_node_name);
    std::string node_name() const;
```

[↑ Back to docs](node_info_cppm_docs.md)

### `new_node_role`

```

    void set_node_role(NodeRole new_node_role) { node_role_ = new_node_role; }
    NodeRole node_role() const { return node_role_; }
```

[↑ Back to docs](node_info_cppm_docs.md)

### `new_port`

```

    void set_node_port(i64 new_port) { port_ = new_port; }
    i64 node_port() const { return port_; }
```

[↑ Back to docs](node_info_cppm_docs.md)

### `new_status`

```

    void set_node_status(NodeStatus new_status) { node_status_ = new_status; }
    NodeStatus node_status() const { return node_status_; }
```

[↑ Back to docs](node_info_cppm_docs.md)

### `new_txn_ts`

```

    void set_txn_ts(i64 new_txn_ts) { txn_ts_ = new_txn_ts; }
    i64 txn_ts() const { return txn_ts_; }
```

[↑ Back to docs](node_info_cppm_docs.md)

### `new_update_ts`

```

    void set_update_ts(u64 new_update_ts) { update_ts_ = new_update_ts; }
    u64 update_ts() const { return update_ts_; }
```

[↑ Back to docs](node_info_cppm_docs.md)

### `node`

```

export module infinity_core:node_info;

```

[↑ Back to docs](node_info_cppm_docs.md)

### `node_info`

```

export module infinity_core:node_info;

```

[↑ Back to docs](node_info_cppm_docs.md)

### `node_ip`

```

    void set_node_ip(const std::string &new_node_ip);
    std::string node_ip() const;
```

[↑ Back to docs](node_info_cppm_docs.md)

### `node_mutex_`

```
private:
    mutable std::mutex node_mutex_{};
    std::atomic<NodeRole> node_role_{NodeRole::kUnInitialized};
```

[↑ Back to docs](node_info_cppm_docs.md)

### `node_name`

```

    void set_node_name(const std::string &new_node_name);
    std::string node_name() const;
```

[↑ Back to docs](node_info_cppm_docs.md)

### `node_name_`

```
    std::atomic<NodeStatus> node_status_{NodeStatus::kInvalid};
    std::string node_name_{};
    std::string ip_address_{};
```

[↑ Back to docs](node_info_cppm_docs.md)

### `node_port`

```

    void set_node_port(i64 new_port) { port_ = new_port; }
    i64 node_port() const { return port_; }
```

[↑ Back to docs](node_info_cppm_docs.md)

### `node_role`

```

    void set_node_role(NodeRole new_node_role) { node_role_ = new_node_role; }
    NodeRole node_role() const { return node_role_; }
```

[↑ Back to docs](node_info_cppm_docs.md)

### `node_role_`

```

    void set_node_role(NodeRole new_node_role) { node_role_ = new_node_role; }
    NodeRole node_role() const { return node_role_; }
```

[↑ Back to docs](node_info_cppm_docs.md)

### `node_status`

```

    void set_node_status(NodeStatus new_status) { node_status_ = new_status; }
    NodeStatus node_status() const { return node_status_; }
```

[↑ Back to docs](node_info_cppm_docs.md)

### `node_status_`

```

    void set_node_status(NodeStatus new_status) { node_status_ = new_status; }
    NodeStatus node_status() const { return node_status_; }
```

[↑ Back to docs](node_info_cppm_docs.md)

### `not`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](node_info_cppm_docs.md)


## O

### `obtain`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](node_info_cppm_docs.md)

### `org`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](node_info_cppm_docs.md)

### `other`

```

    bool IsSameNode(const NodeInfo &other);

```

[↑ Back to docs](node_info_cppm_docs.md)


## P

### `permissions`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](node_info_cppm_docs.md)

### `port`

```

export module infinity_core:node_info;

```

[↑ Back to docs](node_info_cppm_docs.md)

### `port_`

```

    void set_node_port(i64 new_port) { port_ = new_port; }
    i64 node_port() const { return port_; }
```

[↑ Back to docs](node_info_cppm_docs.md)

### `private`

```

private:
    mutable std::mutex node_mutex_{};
```

[↑ Back to docs](node_info_cppm_docs.md)

### `provide`

```
    std::atomic<i64> leader_term_{};
    std::atomic<i64> heartbeat_interval_{}; // provide by leader and used by follower and learner;
    std::atomi...
```

[↑ Back to docs](node_info_cppm_docs.md)

### `public`

```
export class NodeInfo {
public:
    NodeInfo(NodeRole role,
```

[↑ Back to docs](node_info_cppm_docs.md)


## R

### `received`

```
    std::atomic<i64> heartbeat_interval_{}; // provide by leader and used by follower and learner;
    std::atomic<u64> heartbeat_count_{};    // give...
```

[↑ Back to docs](node_info_cppm_docs.md)

### `required`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](node_info_cppm_docs.md)

### `reserved`

```
// Copyright(C) 2024 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](node_info_cppm_docs.md)

### `return`

```
    void set_heartbeat_interval(i64 heartbeat_interval) { heartbeat_interval_ = heartbeat_interval; }
    i64 heartbeat_interval() const { return hear...
```

[↑ Back to docs](node_info_cppm_docs.md)

### `rights`

```
// Copyright(C) 2024 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](node_info_cppm_docs.md)

### `role`

```
public:
    NodeInfo(NodeRole role,
             NodeStatus status,
```

[↑ Back to docs](node_info_cppm_docs.md)


## S

### `See`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](node_info_cppm_docs.md)

### `seconds`

```
    std::atomic<u64> heartbeat_count_{};    // given by leader to calculate how many heartbeat received on this node.
    // u64 update_interval_{}; /...
```

[↑ Back to docs](node_info_cppm_docs.md)

### `set_heartbeat_interval`

```

    void set_heartbeat_interval(i64 heartbeat_interval) { heartbeat_interval_ = heartbeat_interval; }
    i64 heartbeat_interval() const { return hea...
```

[↑ Back to docs](node_info_cppm_docs.md)

### `set_leader_term`

```

    void set_leader_term(i64 new_leader_term) { leader_term_ = new_leader_term; }
    i64 leader_term() const { return leader_term_; }
```

[↑ Back to docs](node_info_cppm_docs.md)

### `set_node_ip`

```

    void set_node_ip(const std::string &new_node_ip);
    std::string node_ip() const;
```

[↑ Back to docs](node_info_cppm_docs.md)

### `set_node_name`

```

    void set_node_name(const std::string &new_node_name);
    std::string node_name() const;
```

[↑ Back to docs](node_info_cppm_docs.md)

### `set_node_port`

```

    void set_node_port(i64 new_port) { port_ = new_port; }
    i64 node_port() const { return port_; }
```

[↑ Back to docs](node_info_cppm_docs.md)

### `set_node_role`

```

    void set_node_role(NodeRole new_node_role) { node_role_ = new_node_role; }
    NodeRole node_role() const { return node_role_; }
```

[↑ Back to docs](node_info_cppm_docs.md)

### `set_node_status`

```

    void set_node_status(NodeStatus new_status) { node_status_ = new_status; }
    NodeStatus node_status() const { return node_status_; }
```

[↑ Back to docs](node_info_cppm_docs.md)

### `set_txn_ts`

```

    void set_txn_ts(i64 new_txn_ts) { txn_ts_ = new_txn_ts; }
    i64 txn_ts() const { return txn_ts_; }
```

[↑ Back to docs](node_info_cppm_docs.md)

### `set_update_ts`

```

    void set_update_ts(u64 new_update_ts) { update_ts_ = new_update_ts; }
    u64 update_ts() const { return update_ts_; }
```

[↑ Back to docs](node_info_cppm_docs.md)

### `software`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](node_info_cppm_docs.md)

### `specific`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](node_info_cppm_docs.md)

### `status`

```
    NodeInfo(NodeRole role,
             NodeStatus status,
             const std::string &name,
```

[↑ Back to docs](node_info_cppm_docs.md)

### `std`

```

import std;

```

[↑ Back to docs](node_info_cppm_docs.md)

### `string`

```

export std::string ToString(NodeStatus);

```

[↑ Back to docs](node_info_cppm_docs.md)


## T

### `ToString`

```

export std::string ToString(NodeStatus);

```

[↑ Back to docs](node_info_cppm_docs.md)

### `the`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](node_info_cppm_docs.md)

### `this`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](node_info_cppm_docs.md)

### `txn_ts`

```
             i64 port,
             i64 txn_ts,
             u64 update_ts,
```

[↑ Back to docs](node_info_cppm_docs.md)

### `txn_ts_`

```

    void set_txn_ts(i64 new_txn_ts) { txn_ts_ = new_txn_ts; }
    i64 txn_ts() const { return txn_ts_; }
```

[↑ Back to docs](node_info_cppm_docs.md)


## U

### `Unless`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](node_info_cppm_docs.md)

### `u64`

```
             i64 txn_ts,
             u64 update_ts,
             u64 heartbeat_count);
```

[↑ Back to docs](node_info_cppm_docs.md)

### `under`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](node_info_cppm_docs.md)

### `update_interval_`

```
    std::atomic<u64> heartbeat_count_{};    // given by leader to calculate how many heartbeat received on this node.
    // u64 update_interval_{}; /...
```

[↑ Back to docs](node_info_cppm_docs.md)

### `update_ts`

```
             i64 txn_ts,
             u64 update_ts,
             u64 heartbeat_count);
```

[↑ Back to docs](node_info_cppm_docs.md)

### `update_ts_`

```

    void set_update_ts(u64 new_update_ts) { update_ts_ = new_update_ts; }
    u64 update_ts() const { return update_ts_; }
```

[↑ Back to docs](node_info_cppm_docs.md)

### `use`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](node_info_cppm_docs.md)

### `used`

```
    std::atomic<i64> leader_term_{};
    std::atomic<i64> heartbeat_interval_{}; // provide by leader and used by follower and learner;
    std::atomi...
```

[↑ Back to docs](node_info_cppm_docs.md)


## V

### `Version`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](node_info_cppm_docs.md)

### `void`

```

    void set_heartbeat_interval(i64 heartbeat_interval) { heartbeat_interval_ = heartbeat_interval; }
    i64 heartbeat_interval() const { return hea...
```

[↑ Back to docs](node_info_cppm_docs.md)


## W

### `WARRANTIES`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](node_info_cppm_docs.md)

### `WITHOUT`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](node_info_cppm_docs.md)

### `Which`

```
    // u64 update_interval_{}; // seconds
    // std::string from_{}; // Which node the information comes from.
};
```

[↑ Back to docs](node_info_cppm_docs.md)

### `with`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](node_info_cppm_docs.md)

### `writing`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](node_info_cppm_docs.md)

### `www`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](node_info_cppm_docs.md)


## Y

### `You`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](node_info_cppm_docs.md)

### `you`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](node_info_cppm_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
