# Keywords Index: node_info_impl.cpp

**Source:** `src/network/node_info_impl.cpp`
**Total Keywords:** 113

---


## A

### `ANY`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](node_info_impl_cpp_docs.md)

### `All`

```
// Copyright(C) 2024 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](node_info_impl_cpp_docs.md)

### `Apache`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](node_info_impl_cpp_docs.md)

### `admin_statement`

```

import admin_statement;

```

[↑ Back to docs](node_info_impl_cpp_docs.md)

### `agreed`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](node_info_impl_cpp_docs.md)

### `alive`

```
        case NodeStatus::kAlive:
            return "alive";
        case NodeStatus::kTimeout:
```

[↑ Back to docs](node_info_impl_cpp_docs.md)

### `and`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](node_info_impl_cpp_docs.md)

### `apache`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](node_info_impl_cpp_docs.md)

### `applicable`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](node_info_impl_cpp_docs.md)


## B

### `BASIS`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](node_info_impl_cpp_docs.md)

### `bool`

```

bool NodeInfo::IsSameNode(const NodeInfo &other) {
    std::unique_lock locker(node_mutex_);
```

[↑ Back to docs](node_info_impl_cpp_docs.md)


## C

### `CONDITIONS`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](node_info_impl_cpp_docs.md)

### `Copyright`

```
// Copyright(C) 2024 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](node_info_impl_cpp_docs.md)

### `case`

```
    switch (status) {
        case NodeStatus::kAlive:
            return "alive";
```

[↑ Back to docs](node_info_impl_cpp_docs.md)

### `compliance`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](node_info_impl_cpp_docs.md)

### `connection`

```
        case NodeStatus::kLostConnection:
            return "lost connection";
        case NodeStatus::kRemoved:
```

[↑ Back to docs](node_info_impl_cpp_docs.md)

### `const`

```
                   NodeStatus status,
                   const std::string &name,
                   const std::string &ip_addr,
```

[↑ Back to docs](node_info_impl_cpp_docs.md)

### `copy`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](node_info_impl_cpp_docs.md)


## D

### `distributed`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](node_info_impl_cpp_docs.md)


## E

### `either`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](node_info_impl_cpp_docs.md)

### `else`

```
        return true;
    } else {
        return false;
```

[↑ Back to docs](node_info_impl_cpp_docs.md)

### `except`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](node_info_impl_cpp_docs.md)

### `express`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](node_info_impl_cpp_docs.md)


## F

### `false`

```
    } else {
        return false;
    }
```

[↑ Back to docs](node_info_impl_cpp_docs.md)

### `file`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](node_info_impl_cpp_docs.md)

### `for`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](node_info_impl_cpp_docs.md)


## G

### `governing`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](node_info_impl_cpp_docs.md)


## H

### `heartbeat_count`

```
                   u64 update_ts,
                   u64 heartbeat_count)
    : node_role_(role), node_status_(status), node_name_(name), ip_address_(...
```

[↑ Back to docs](node_info_impl_cpp_docs.md)

### `heartbeat_count_`

```
    : node_role_(role), node_status_(status), node_name_(name), ip_address_(ip_addr), port_(port), txn_ts_(txn_ts), update_ts_(update_ts),
      heart...
```

[↑ Back to docs](node_info_impl_cpp_docs.md)

### `https`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](node_info_impl_cpp_docs.md)


## I

### `Inc`

```
// Copyright(C) 2024 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](node_info_impl_cpp_docs.md)

### `InfiniFlow`

```
// Copyright(C) 2024 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](node_info_impl_cpp_docs.md)

### `IsSameNode`

```

bool NodeInfo::IsSameNode(const NodeInfo &other) {
    std::unique_lock locker(node_mutex_);
```

[↑ Back to docs](node_info_impl_cpp_docs.md)

### `i64`

```
                   const std::string &ip_addr,
                   i64 port,
                   i64 txn_ts,
```

[↑ Back to docs](node_info_impl_cpp_docs.md)

### `impl`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](node_info_impl_cpp_docs.md)

### `implied`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](node_info_impl_cpp_docs.md)

### `import`

```

import :node_info;

```

[↑ Back to docs](node_info_impl_cpp_docs.md)

### `infinity`

```

module infinity_core:node_info.impl;

```

[↑ Back to docs](node_info_impl_cpp_docs.md)

### `infinity_core`

```

module infinity_core:node_info.impl;

```

[↑ Back to docs](node_info_impl_cpp_docs.md)

### `invalid`

```
        case NodeStatus::kInvalid:
            return "invalid";
        case NodeStatus::kLostConnection:
```

[↑ Back to docs](node_info_impl_cpp_docs.md)

### `ip_addr`

```
                   const std::string &name,
                   const std::string &ip_addr,
                   i64 port,
```

[↑ Back to docs](node_info_impl_cpp_docs.md)

### `ip_address_`

```
                   u64 heartbeat_count)
    : node_role_(role), node_status_(status), node_name_(name), ip_address_(ip_addr), port_(port), txn_ts_(txn...
```

[↑ Back to docs](node_info_impl_cpp_docs.md)


## K

### `KIND`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](node_info_impl_cpp_docs.md)


## L

### `LICENSE`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](node_info_impl_cpp_docs.md)

### `License`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](node_info_impl_cpp_docs.md)

### `Licensed`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](node_info_impl_cpp_docs.md)

### `language`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](node_info_impl_cpp_docs.md)

### `law`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](node_info_impl_cpp_docs.md)

### `licenses`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](node_info_impl_cpp_docs.md)

### `limitations`

```
// See the License for the specific language governing permissions and
// limitations under the License.

```

[↑ Back to docs](node_info_impl_cpp_docs.md)

### `locker`

```
void NodeInfo::set_node_name(const std::string &new_node_name) {
    std::unique_lock locker(node_mutex_);
    node_name_ = new_node_name;
```

[↑ Back to docs](node_info_impl_cpp_docs.md)

### `lost`

```
        case NodeStatus::kLostConnection:
            return "lost connection";
        case NodeStatus::kRemoved:
```

[↑ Back to docs](node_info_impl_cpp_docs.md)


## M

### `may`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](node_info_impl_cpp_docs.md)

### `module`

```

module infinity_core:node_info.impl;

```

[↑ Back to docs](node_info_impl_cpp_docs.md)


## N

### `NodeInfo`

```

NodeInfo::NodeInfo(NodeRole role,
                   NodeStatus status,
```

[↑ Back to docs](node_info_impl_cpp_docs.md)

### `NodeRole`

```

NodeInfo::NodeInfo(NodeRole role,
                   NodeStatus status,
```

[↑ Back to docs](node_info_impl_cpp_docs.md)

### `NodeStatus`

```
NodeInfo::NodeInfo(NodeRole role,
                   NodeStatus status,
                   const std::string &name,
```

[↑ Back to docs](node_info_impl_cpp_docs.md)

### `name`

```

namespace infinity {

```

[↑ Back to docs](node_info_impl_cpp_docs.md)

### `namespace`

```

namespace infinity {

```

[↑ Back to docs](node_info_impl_cpp_docs.md)

### `new_node_ip`

```

void NodeInfo::set_node_ip(const std::string &new_node_ip) {
    std::unique_lock locker(node_mutex_);
```

[↑ Back to docs](node_info_impl_cpp_docs.md)

### `new_node_name`

```

void NodeInfo::set_node_name(const std::string &new_node_name) {
    std::unique_lock locker(node_mutex_);
```

[↑ Back to docs](node_info_impl_cpp_docs.md)

### `node_info`

```

module infinity_core:node_info.impl;

```

[↑ Back to docs](node_info_impl_cpp_docs.md)

### `node_ip`

```

void NodeInfo::set_node_ip(const std::string &new_node_ip) {
    std::unique_lock locker(node_mutex_);
```

[↑ Back to docs](node_info_impl_cpp_docs.md)

### `node_mutex_`

```
void NodeInfo::set_node_name(const std::string &new_node_name) {
    std::unique_lock locker(node_mutex_);
    node_name_ = new_node_name;
```

[↑ Back to docs](node_info_impl_cpp_docs.md)

### `node_name`

```
                   u64 heartbeat_count)
    : node_role_(role), node_status_(status), node_name_(name), ip_address_(ip_addr), port_(port), txn_ts_(txn...
```

[↑ Back to docs](node_info_impl_cpp_docs.md)

### `node_name_`

```
                   u64 heartbeat_count)
    : node_role_(role), node_status_(status), node_name_(name), ip_address_(ip_addr), port_(port), txn_ts_(txn...
```

[↑ Back to docs](node_info_impl_cpp_docs.md)

### `node_role_`

```
                   u64 heartbeat_count)
    : node_role_(role), node_status_(status), node_name_(name), ip_address_(ip_addr), port_(port), txn_ts_(txn...
```

[↑ Back to docs](node_info_impl_cpp_docs.md)

### `node_status_`

```
                   u64 heartbeat_count)
    : node_role_(role), node_status_(status), node_name_(name), ip_address_(ip_addr), port_(port), txn_ts_(txn...
```

[↑ Back to docs](node_info_impl_cpp_docs.md)

### `not`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](node_info_impl_cpp_docs.md)


## O

### `obtain`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](node_info_impl_cpp_docs.md)

### `org`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](node_info_impl_cpp_docs.md)

### `other`

```

bool NodeInfo::IsSameNode(const NodeInfo &other) {
    std::unique_lock locker(node_mutex_);
```

[↑ Back to docs](node_info_impl_cpp_docs.md)


## P

### `permissions`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](node_info_impl_cpp_docs.md)

### `port`

```

import :node_info;

```

[↑ Back to docs](node_info_impl_cpp_docs.md)

### `port_`

```
                   u64 heartbeat_count)
    : node_role_(role), node_status_(status), node_name_(name), ip_address_(ip_addr), port_(port), txn_ts_(txn...
```

[↑ Back to docs](node_info_impl_cpp_docs.md)


## R

### `removed`

```
        case NodeStatus::kRemoved:
            return "removed";
    }
```

[↑ Back to docs](node_info_impl_cpp_docs.md)

### `required`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](node_info_impl_cpp_docs.md)

### `reserved`

```
// Copyright(C) 2024 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](node_info_impl_cpp_docs.md)

### `return`

```
    std::unique_lock locker(node_mutex_);
    return node_name_;
}
```

[↑ Back to docs](node_info_impl_cpp_docs.md)

### `rights`

```
// Copyright(C) 2024 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](node_info_impl_cpp_docs.md)

### `role`

```

NodeInfo::NodeInfo(NodeRole role,
                   NodeStatus status,
```

[↑ Back to docs](node_info_impl_cpp_docs.md)


## S

### `See`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](node_info_impl_cpp_docs.md)

### `set_node_ip`

```

void NodeInfo::set_node_ip(const std::string &new_node_ip) {
    std::unique_lock locker(node_mutex_);
```

[↑ Back to docs](node_info_impl_cpp_docs.md)

### `set_node_name`

```

void NodeInfo::set_node_name(const std::string &new_node_name) {
    std::unique_lock locker(node_mutex_);
```

[↑ Back to docs](node_info_impl_cpp_docs.md)

### `software`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](node_info_impl_cpp_docs.md)

### `specific`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](node_info_impl_cpp_docs.md)

### `status`

```
NodeInfo::NodeInfo(NodeRole role,
                   NodeStatus status,
                   const std::string &name,
```

[↑ Back to docs](node_info_impl_cpp_docs.md)

### `std`

```

import std;

```

[↑ Back to docs](node_info_impl_cpp_docs.md)

### `string`

```
                   NodeStatus status,
                   const std::string &name,
                   const std::string &ip_addr,
```

[↑ Back to docs](node_info_impl_cpp_docs.md)

### `switch`

```
std::string ToString(NodeStatus status) {
    switch (status) {
        case NodeStatus::kAlive:
```

[↑ Back to docs](node_info_impl_cpp_docs.md)


## T

### `ToString`

```

std::string ToString(NodeStatus status) {
    switch (status) {
```

[↑ Back to docs](node_info_impl_cpp_docs.md)

### `the`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](node_info_impl_cpp_docs.md)

### `this`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](node_info_impl_cpp_docs.md)

### `timeout`

```
        case NodeStatus::kTimeout:
            return "timeout";
        case NodeStatus::kInvalid:
```

[↑ Back to docs](node_info_impl_cpp_docs.md)

### `true`

```
    if (node_name_ == other.node_name_ && ip_address_ == other.ip_address_ && port_ == other.port_) {
        return true;
    } else {
```

[↑ Back to docs](node_info_impl_cpp_docs.md)

### `txn_ts`

```
                   i64 port,
                   i64 txn_ts,
                   u64 update_ts,
```

[↑ Back to docs](node_info_impl_cpp_docs.md)

### `txn_ts_`

```
                   u64 heartbeat_count)
    : node_role_(role), node_status_(status), node_name_(name), ip_address_(ip_addr), port_(port), txn_ts_(txn...
```

[↑ Back to docs](node_info_impl_cpp_docs.md)


## U

### `Unless`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](node_info_impl_cpp_docs.md)

### `u64`

```
                   i64 txn_ts,
                   u64 update_ts,
                   u64 heartbeat_count)
```

[↑ Back to docs](node_info_impl_cpp_docs.md)

### `under`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](node_info_impl_cpp_docs.md)

### `unique_lock`

```
void NodeInfo::set_node_name(const std::string &new_node_name) {
    std::unique_lock locker(node_mutex_);
    node_name_ = new_node_name;
```

[↑ Back to docs](node_info_impl_cpp_docs.md)

### `update_ts`

```
                   i64 txn_ts,
                   u64 update_ts,
                   u64 heartbeat_count)
```

[↑ Back to docs](node_info_impl_cpp_docs.md)

### `update_ts_`

```
                   u64 heartbeat_count)
    : node_role_(role), node_status_(status), node_name_(name), ip_address_(ip_addr), port_(port), txn_ts_(txn...
```

[↑ Back to docs](node_info_impl_cpp_docs.md)

### `use`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](node_info_impl_cpp_docs.md)


## V

### `Version`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](node_info_impl_cpp_docs.md)

### `void`

```

void NodeInfo::set_node_name(const std::string &new_node_name) {
    std::unique_lock locker(node_mutex_);
```

[↑ Back to docs](node_info_impl_cpp_docs.md)


## W

### `WARRANTIES`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](node_info_impl_cpp_docs.md)

### `WITHOUT`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](node_info_impl_cpp_docs.md)

### `with`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](node_info_impl_cpp_docs.md)

### `writing`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](node_info_impl_cpp_docs.md)

### `www`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](node_info_impl_cpp_docs.md)


## Y

### `You`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](node_info_impl_cpp_docs.md)

### `you`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](node_info_impl_cpp_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
