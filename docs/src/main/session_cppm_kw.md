# Keywords Index: session.cppm

**Source:** `src/main/session.cppm`
**Total Keywords:** 142

---


## A

### `ANY`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](session_cppm_docs.md)

### `All`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](session_cppm_docs.md)

### `Apache`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](session_cppm_docs.md)

### `agreed`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](session_cppm_docs.md)

### `and`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](session_cppm_docs.md)

### `apache`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](session_cppm_docs.md)

### `applicable`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](session_cppm_docs.md)

### `asctime`

```

    std::string ConnectedTimeToStr() const { return std::asctime(std::localtime(&connected_time_)); }

```

[↑ Back to docs](session_cppm_docs.md)


## B

### `BASIS`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](session_cppm_docs.md)

### `BaseSession`

```

export class BaseSession {

```

[↑ Back to docs](session_cppm_docs.md)


## C

### `CONDITIONS`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](session_cppm_docs.md)

### `ConnectedTimeToStr`

```

    std::string ConnectedTimeToStr() const { return std::asctime(std::localtime(&connected_time_)); }

```

[↑ Back to docs](session_cppm_docs.md)

### `Copyright`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](session_cppm_docs.md)

### `Current`

```

    // Current schema
    std::string current_database_{};
```

[↑ Back to docs](session_cppm_docs.md)

### `class`

```

class NewTxn;

```

[↑ Back to docs](session_cppm_docs.md)

### `client_address_`

```
    inline void SetClientInfo(const std::string &ip_address, u16 port) {
        client_address_ = ip_address;
        client_port_ = port;
```

[↑ Back to docs](session_cppm_docs.md)

### `client_port_`

```
        client_address_ = ip_address;
        client_port_ = port;
    }
```

[↑ Back to docs](session_cppm_docs.md)

### `committed_txn_count`

```

    void IncreaseCommittedTxnCount() { ++committed_txn_count_; }

```

[↑ Back to docs](session_cppm_docs.md)

### `committed_txn_count_`

```

    void IncreaseCommittedTxnCount() { ++committed_txn_count_; }

```

[↑ Back to docs](session_cppm_docs.md)

### `compliance`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](session_cppm_docs.md)

### `connected_time_`

```
    BaseSession(u64 session_id, SessionType session_type)
        : connected_time_(std::time(nullptr)), current_database_("default_db"), session_type...
```

[↑ Back to docs](session_cppm_docs.md)

### `const`

```

    inline void set_current_schema(const std::string &current_database) { current_database_ = current_database; }
    [[nodiscard]] inline std::strin...
```

[↑ Back to docs](session_cppm_docs.md)

### `copy`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](session_cppm_docs.md)

### `current_database`

```
    BaseSession(u64 session_id, SessionType session_type)
        : connected_time_(std::time(nullptr)), current_database_("default_db"), session_type...
```

[↑ Back to docs](session_cppm_docs.md)

### `current_database_`

```
    BaseSession(u64 session_id, SessionType session_type)
        : connected_time_(std::time(nullptr)), current_database_("default_db"), session_type...
```

[↑ Back to docs](session_cppm_docs.md)


## D

### `DecrObjectCount`

```
#ifdef INFINITY_DEBUG
        GlobalResourceUsage::DecrObjectCount("LocalSession");
#endif
```

[↑ Back to docs](session_cppm_docs.md)

### `default`

```
    BaseSession(u64 session_id, SessionType session_type)
        : connected_time_(std::time(nullptr)), current_database_("default_db"), session_type...
```

[↑ Back to docs](session_cppm_docs.md)

### `default_db`

```
    BaseSession(u64 session_id, SessionType session_type)
        : connected_time_(std::time(nullptr)), current_database_("default_db"), session_type...
```

[↑ Back to docs](session_cppm_docs.md)

### `distributed`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](session_cppm_docs.md)


## E

### `either`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](session_cppm_docs.md)

### `endif`

```
        GlobalResourceUsage::IncrObjectCount("LocalSession");
#endif
    }
```

[↑ Back to docs](session_cppm_docs.md)

### `enum`

```

export enum class SessionType {
    kLocal,
```

[↑ Back to docs](session_cppm_docs.md)

### `except`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](session_cppm_docs.md)

### `explicit`

```
public:
    explicit LocalSession(u64 session_id) : BaseSession(session_id, SessionType::kLocal) {
#ifdef INFINITY_DEBUG
```

[↑ Back to docs](session_cppm_docs.md)

### `export`

```

export module infinity_core:session;

```

[↑ Back to docs](session_cppm_docs.md)

### `express`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](session_cppm_docs.md)


## F

### `file`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](session_cppm_docs.md)

### `for`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](session_cppm_docs.md)


## G

### `GetClientInfo`

```

    inline void GetClientInfo(std::string &ip_address, u16 &port) {
        ip_address = client_address_;
```

[↑ Back to docs](session_cppm_docs.md)

### `GetNewTxn`

```

    [[nodiscard]] inline NewTxn *GetNewTxn() const { return new_txn_.get(); }
    inline void SetNewTxn(const std::shared_ptr<NewTxn> &new_txn) { new...
```

[↑ Back to docs](session_cppm_docs.md)

### `GlobalResourceUsage`

```
#ifdef INFINITY_DEBUG
        GlobalResourceUsage::IncrObjectCount("LocalSession");
#endif
```

[↑ Back to docs](session_cppm_docs.md)

### `get`

```

    [[nodiscard]] inline NewTxn *GetNewTxn() const { return new_txn_.get(); }
    inline void SetNewTxn(const std::shared_ptr<NewTxn> &new_txn) { new...
```

[↑ Back to docs](session_cppm_docs.md)

### `global_resource_usage`

```

import global_resource_usage;

```

[↑ Back to docs](session_cppm_docs.md)

### `governing`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](session_cppm_docs.md)


## H

### `https`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](session_cppm_docs.md)


## I

### `INFINITY_DEBUG`

```
    explicit LocalSession(u64 session_id) : BaseSession(session_id, SessionType::kLocal) {
#ifdef INFINITY_DEBUG
        GlobalResourceUsage::IncrObje...
```

[↑ Back to docs](session_cppm_docs.md)

### `Inc`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](session_cppm_docs.md)

### `IncrObjectCount`

```
#ifdef INFINITY_DEBUG
        GlobalResourceUsage::IncrObjectCount("LocalSession");
#endif
```

[↑ Back to docs](session_cppm_docs.md)

### `IncreaseCommittedTxnCount`

```

    void IncreaseCommittedTxnCount() { ++committed_txn_count_; }

```

[↑ Back to docs](session_cppm_docs.md)

### `IncreaseQueryCount`

```

    void IncreaseQueryCount() { ++query_count_; }

```

[↑ Back to docs](session_cppm_docs.md)

### `IncreaseRollbackedTxnCount`

```

    void IncreaseRollbackedTxnCount() { ++committed_txn_count_; }

```

[↑ Back to docs](session_cppm_docs.md)

### `InfiniFlow`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](session_cppm_docs.md)

### `ifdef`

```
    explicit LocalSession(u64 session_id) : BaseSession(session_id, SessionType::kLocal) {
#ifdef INFINITY_DEBUG
        GlobalResourceUsage::IncrObje...
```

[↑ Back to docs](session_cppm_docs.md)

### `implied`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](session_cppm_docs.md)

### `import`

```

import :infinity_type;

```

[↑ Back to docs](session_cppm_docs.md)

### `infinity`

```

export module infinity_core:session;

```

[↑ Back to docs](session_cppm_docs.md)

### `infinity_core`

```

export module infinity_core:session;

```

[↑ Back to docs](session_cppm_docs.md)

### `infinity_type`

```

import :infinity_type;

```

[↑ Back to docs](session_cppm_docs.md)

### `information`

```
private:
    // User / Tenant information
    std::string tenant_name_{};
```

[↑ Back to docs](session_cppm_docs.md)

### `inline`

```

    inline void set_current_schema(const std::string &current_database) { current_database_ = current_database; }
    [[nodiscard]] inline std::strin...
```

[↑ Back to docs](session_cppm_docs.md)

### `ip_address`

```

    inline void SetClientInfo(const std::string &ip_address, u16 port) {
        client_address_ = ip_address;
```

[↑ Back to docs](session_cppm_docs.md)


## K

### `KIND`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](session_cppm_docs.md)


## L

### `LICENSE`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](session_cppm_docs.md)

### `License`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](session_cppm_docs.md)

### `Licensed`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](session_cppm_docs.md)

### `LocalSession`

```

export class LocalSession : public BaseSession {

```

[↑ Back to docs](session_cppm_docs.md)

### `language`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](session_cppm_docs.md)

### `law`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](session_cppm_docs.md)

### `level`

```

    // Txn is session level.
    std::shared_ptr<NewTxn> new_txn_{};
```

[↑ Back to docs](session_cppm_docs.md)

### `licenses`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](session_cppm_docs.md)

### `limitations`

```
// See the License for the specific language governing permissions and
// limitations under the License.

```

[↑ Back to docs](session_cppm_docs.md)

### `localtime`

```

    std::string ConnectedTimeToStr() const { return std::asctime(std::localtime(&connected_time_)); }

```

[↑ Back to docs](session_cppm_docs.md)


## M

### `may`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](session_cppm_docs.md)

### `module`

```

export module infinity_core:session;

```

[↑ Back to docs](session_cppm_docs.md)


## N

### `NewTxn`

```

class NewTxn;

```

[↑ Back to docs](session_cppm_docs.md)

### `namespace`

```

namespace infinity {

```

[↑ Back to docs](session_cppm_docs.md)

### `new_txn`

```

    [[nodiscard]] inline NewTxn *GetNewTxn() const { return new_txn_.get(); }
    inline void SetNewTxn(const std::shared_ptr<NewTxn> &new_txn) { new...
```

[↑ Back to docs](session_cppm_docs.md)

### `new_txn_`

```

    [[nodiscard]] inline NewTxn *GetNewTxn() const { return new_txn_.get(); }
    inline void SetNewTxn(const std::shared_ptr<NewTxn> &new_txn) { new...
```

[↑ Back to docs](session_cppm_docs.md)

### `nodiscard`

```
    inline void set_current_schema(const std::string &current_database) { current_database_ = current_database; }
    [[nodiscard]] inline std::string...
```

[↑ Back to docs](session_cppm_docs.md)

### `not`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](session_cppm_docs.md)

### `nullptr`

```
    BaseSession(u64 session_id, SessionType session_type)
        : connected_time_(std::time(nullptr)), current_database_("default_db"), session_type...
```

[↑ Back to docs](session_cppm_docs.md)


## O

### `obtain`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](session_cppm_docs.md)

### `org`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](session_cppm_docs.md)

### `override`

```

    ~LocalSession() override {
#ifdef INFINITY_DEBUG
```

[↑ Back to docs](session_cppm_docs.md)


## P

### `permissions`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](session_cppm_docs.md)

### `port`

```

export module infinity_core:session;

```

[↑ Back to docs](session_cppm_docs.md)

### `private`

```

private:
    // User / Tenant information
```

[↑ Back to docs](session_cppm_docs.md)

### `protected`

```

protected:
    std::time_t connected_time_;
```

[↑ Back to docs](session_cppm_docs.md)

### `public`

```

public:
    BaseSession(u64 session_id, SessionType session_type)
```

[↑ Back to docs](session_cppm_docs.md)


## Q

### `query_count`

```

    void IncreaseQueryCount() { ++query_count_; }

```

[↑ Back to docs](session_cppm_docs.md)

### `query_count_`

```

    void IncreaseQueryCount() { ++query_count_; }

```

[↑ Back to docs](session_cppm_docs.md)


## R

### `RemoteSession`

```

export class RemoteSession : public BaseSession {

```

[↑ Back to docs](session_cppm_docs.md)

### `ResetNewTxn`

```
    inline void SetNewTxn(const std::shared_ptr<NewTxn> &new_txn) { new_txn_ = new_txn; }
    inline void ResetNewTxn() { new_txn_ = nullptr; }

```

[↑ Back to docs](session_cppm_docs.md)

### `required`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](session_cppm_docs.md)

### `reserved`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](session_cppm_docs.md)

### `return`

```
    inline void set_current_schema(const std::string &current_database) { current_database_ = current_database; }
    [[nodiscard]] inline std::string...
```

[↑ Back to docs](session_cppm_docs.md)

### `rights`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](session_cppm_docs.md)

### `rollbacked_txn_count`

```

    u64 rollbacked_txn_count() const { return rollbacked_txn_count_; }

```

[↑ Back to docs](session_cppm_docs.md)

### `rollbacked_txn_count_`

```

    u64 rollbacked_txn_count() const { return rollbacked_txn_count_; }

```

[↑ Back to docs](session_cppm_docs.md)


## S

### `See`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](session_cppm_docs.md)

### `SessionType`

```

export enum class SessionType {
    kLocal,
```

[↑ Back to docs](session_cppm_docs.md)

### `SetClientInfo`

```

    inline void SetClientInfo(const std::string &ip_address, u16 port) {
        client_address_ = ip_address;
```

[↑ Back to docs](session_cppm_docs.md)

### `SetNewTxn`

```
    [[nodiscard]] inline NewTxn *GetNewTxn() const { return new_txn_.get(); }
    inline void SetNewTxn(const std::shared_ptr<NewTxn> &new_txn) { new_...
```

[↑ Back to docs](session_cppm_docs.md)

### `schema`

```

    inline void set_current_schema(const std::string &current_database) { current_database_ = current_database; }
    [[nodiscard]] inline std::strin...
```

[↑ Back to docs](session_cppm_docs.md)

### `session`

```

export module infinity_core:session;

```

[↑ Back to docs](session_cppm_docs.md)

### `session_id`

```
public:
    BaseSession(u64 session_id, SessionType session_type)
        : connected_time_(std::time(nullptr)), current_database_("default_db"), sess...
```

[↑ Back to docs](session_cppm_docs.md)

### `session_id_`

```
    BaseSession(u64 session_id, SessionType session_type)
        : connected_time_(std::time(nullptr)), current_database_("default_db"), session_type...
```

[↑ Back to docs](session_cppm_docs.md)

### `session_type`

```
public:
    BaseSession(u64 session_id, SessionType session_type)
        : connected_time_(std::time(nullptr)), current_database_("default_db"), sess...
```

[↑ Back to docs](session_cppm_docs.md)

### `session_type_`

```
    BaseSession(u64 session_id, SessionType session_type)
        : connected_time_(std::time(nullptr)), current_database_("default_db"), session_type...
```

[↑ Back to docs](session_cppm_docs.md)

### `set_current_schema`

```

    inline void set_current_schema(const std::string &current_database) { current_database_ = current_database; }
    [[nodiscard]] inline std::strin...
```

[↑ Back to docs](session_cppm_docs.md)

### `shared_ptr`

```
    [[nodiscard]] inline NewTxn *GetNewTxn() const { return new_txn_.get(); }
    inline void SetNewTxn(const std::shared_ptr<NewTxn> &new_txn) { new_...
```

[↑ Back to docs](session_cppm_docs.md)

### `software`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](session_cppm_docs.md)

### `specific`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](session_cppm_docs.md)

### `std`

```

import std;

```

[↑ Back to docs](session_cppm_docs.md)

### `string`

```

    inline void set_current_schema(const std::string &current_database) { current_database_ = current_database; }
    [[nodiscard]] inline std::strin...
```

[↑ Back to docs](session_cppm_docs.md)


## T

### `Tenant`

```
private:
    // User / Tenant information
    std::string tenant_name_{};
```

[↑ Back to docs](session_cppm_docs.md)

### `Txn`

```

class NewTxn;

```

[↑ Back to docs](session_cppm_docs.md)

### `tenant_name_`

```
    // User / Tenant information
    std::string tenant_name_{};
    std::string user_name_{};
```

[↑ Back to docs](session_cppm_docs.md)

### `the`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](session_cppm_docs.md)

### `this`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](session_cppm_docs.md)

### `time`

```
    BaseSession(u64 session_id, SessionType session_type)
        : connected_time_(std::time(nullptr)), current_database_("default_db"), session_type...
```

[↑ Back to docs](session_cppm_docs.md)

### `time_t`

```
protected:
    std::time_t connected_time_;

```

[↑ Back to docs](session_cppm_docs.md)


## U

### `Unless`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](session_cppm_docs.md)

### `User`

```
private:
    // User / Tenant information
    std::string tenant_name_{};
```

[↑ Back to docs](session_cppm_docs.md)

### `u16`

```

    inline void SetClientInfo(const std::string &ip_address, u16 port) {
        client_address_ = ip_address;
```

[↑ Back to docs](session_cppm_docs.md)

### `u64`

```
public:
    BaseSession(u64 session_id, SessionType session_type)
        : connected_time_(std::time(nullptr)), current_database_("default_db"), sess...
```

[↑ Back to docs](session_cppm_docs.md)

### `under`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](session_cppm_docs.md)

### `use`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](session_cppm_docs.md)

### `user_id`

```

    [[nodiscard]] inline u64 user_id() const { return user_id_; }

```

[↑ Back to docs](session_cppm_docs.md)

### `user_id_`

```

    [[nodiscard]] inline u64 user_id() const { return user_id_; }

```

[↑ Back to docs](session_cppm_docs.md)

### `user_name`

```

    [[nodiscard]] inline const std::string &user_name() const { return user_name_; }

```

[↑ Back to docs](session_cppm_docs.md)

### `user_name_`

```

    [[nodiscard]] inline const std::string &user_name() const { return user_name_; }

```

[↑ Back to docs](session_cppm_docs.md)


## V

### `Version`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](session_cppm_docs.md)

### `virtual`

```

    virtual ~BaseSession() = default;

```

[↑ Back to docs](session_cppm_docs.md)

### `void`

```

    inline void set_current_schema(const std::string &current_database) { current_database_ = current_database; }
    [[nodiscard]] inline std::strin...
```

[↑ Back to docs](session_cppm_docs.md)


## W

### `WARRANTIES`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](session_cppm_docs.md)

### `WITHOUT`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](session_cppm_docs.md)

### `with`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](session_cppm_docs.md)

### `writing`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](session_cppm_docs.md)

### `www`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](session_cppm_docs.md)


## Y

### `You`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](session_cppm_docs.md)

### `you`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](session_cppm_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
