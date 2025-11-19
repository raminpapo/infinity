# Keywords Index: session_manager.cppm

**Source:** `src/main/session_manager.cppm`
**Total Keywords:** 146

---


## A

### `ANY`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](session_manager_cppm_docs.md)

### `AddQueryRecord`

```

    void AddQueryRecord(u64 session_id, u64 query_id, const std::string &query_kind, const std::string &query_text) {
        std::unique_lock<std::m...
```

[↑ Back to docs](session_manager_cppm_docs.md)

### `All`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](session_manager_cppm_docs.md)

### `Apache`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](session_manager_cppm_docs.md)

### `agreed`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](session_manager_cppm_docs.md)

### `and`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](session_manager_cppm_docs.md)

### `apache`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](session_manager_cppm_docs.md)

### `applicable`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](session_manager_cppm_docs.md)

### `atomic_uint64_t`

```
    // First session is ONE;
    std::atomic_uint64_t session_id_generator_{};

```

[↑ Back to docs](session_manager_cppm_docs.md)

### `auto`

```
        std::shared_lock<std::shared_mutex> r_locker(rw_locker_);
        auto iter = sessions_.find(session_id);
        if (iter == sessions_.end())...
```

[↑ Back to docs](session_manager_cppm_docs.md)


## B

### `BASIS`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](session_manager_cppm_docs.md)

### `BaseProfiler`

```
export struct QueryInfo {
    QueryInfo(u64 query_id, std::string query_kind, std::string query_text, BaseProfiler profiler)
        : query_id_(query...
```

[↑ Back to docs](session_manager_cppm_docs.md)

### `BaseSession`

```

    BaseSession *GetSessionByID(u64 session_id) {
        std::shared_lock<std::shared_mutex> r_locker(rw_locker_);
```

[↑ Back to docs](session_manager_cppm_docs.md)

### `Begin`

```
        std::shared_ptr<QueryInfo> query_info = std::make_shared<QueryInfo>(query_id, query_kind, query_text, BaseProfiler());
        query_info->pro...
```

[↑ Back to docs](session_manager_cppm_docs.md)


## C

### `CONDITIONS`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](session_manager_cppm_docs.md)

### `ClearQueryRecord`

```

    void ClearQueryRecord() {
        std::unique_lock<std::mutex> lock(query_record_locker_);
```

[↑ Back to docs](session_manager_cppm_docs.md)

### `Copyright`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](session_manager_cppm_docs.md)

### `CreateLocalSession`

```

    std::shared_ptr<LocalSession> CreateLocalSession() {
        u64 session_id = ++session_id_generator_;
```

[↑ Back to docs](session_manager_cppm_docs.md)

### `CreateRemoteSession`

```

    std::shared_ptr<RemoteSession> CreateRemoteSession() {
        u64 session_id = ++session_id_generator_;
```

[↑ Back to docs](session_manager_cppm_docs.md)

### `class`

```

export class SessionManager {

```

[↑ Back to docs](session_manager_cppm_docs.md)

### `clear`

```
        std::unique_lock<std::mutex> lock(query_record_locker_);
        query_record_container_.clear();
    }
```

[↑ Back to docs](session_manager_cppm_docs.md)

### `compliance`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](session_manager_cppm_docs.md)

### `const`

```

    u64 total_query_count() const { return total_query_count_; }

```

[↑ Back to docs](session_manager_cppm_docs.md)

### `copy`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](session_manager_cppm_docs.md)


## D

### `DecrObjectCount`

```
#ifdef INFINITY_DEBUG
        GlobalResourceUsage::DecrObjectCount("QueryInfo");
#endif
```

[↑ Back to docs](session_manager_cppm_docs.md)

### `distributed`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](session_manager_cppm_docs.md)


## E

### `either`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](session_manager_cppm_docs.md)

### `else`

```
            return nullptr;
        } else {
            return iter->second;
```

[↑ Back to docs](session_manager_cppm_docs.md)

### `emplace`

```
            std::unique_lock<std::shared_mutex> w_locker(rw_locker_);
            sessions_.emplace(session_id, remote_session.get());
        }
```

[↑ Back to docs](session_manager_cppm_docs.md)

### `end`

```
        GlobalResourceUsage::IncrObjectCount("QueryInfo");
#endif
    }
```

[↑ Back to docs](session_manager_cppm_docs.md)

### `endif`

```
        GlobalResourceUsage::IncrObjectCount("QueryInfo");
#endif
    }
```

[↑ Back to docs](session_manager_cppm_docs.md)

### `erase`

```
        std::unique_lock<std::shared_mutex> w_locker(rw_locker_);
        sessions_.erase(session_id);
    }
```

[↑ Back to docs](session_manager_cppm_docs.md)

### `except`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](session_manager_cppm_docs.md)

### `export`

```

export module infinity_core:session_manager;

```

[↑ Back to docs](session_manager_cppm_docs.md)

### `express`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](session_manager_cppm_docs.md)


## F

### `First`

```

    // First session is ONE;
    std::atomic_uint64_t session_id_generator_{};
```

[↑ Back to docs](session_manager_cppm_docs.md)

### `file`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](session_manager_cppm_docs.md)

### `find`

```
        std::shared_lock<std::shared_mutex> r_locker(rw_locker_);
        auto iter = sessions_.find(session_id);
        if (iter == sessions_.end())...
```

[↑ Back to docs](session_manager_cppm_docs.md)

### `for`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](session_manager_cppm_docs.md)


## G

### `GetQueryRecord`

```

    QueryInfo *GetQueryRecord(u64 session_id) {
        std::unique_lock<std::mutex> lock(query_record_locker_);
```

[↑ Back to docs](session_manager_cppm_docs.md)

### `GetSessionByID`

```

    BaseSession *GetSessionByID(u64 session_id) {
        std::shared_lock<std::shared_mutex> r_locker(rw_locker_);
```

[↑ Back to docs](session_manager_cppm_docs.md)

### `GetSessionCount`

```

    size_t GetSessionCount() {
        std::shared_lock<std::shared_mutex> r_locker(rw_locker_);
```

[↑ Back to docs](session_manager_cppm_docs.md)

### `GlobalResourceUsage`

```
#ifdef INFINITY_DEBUG
        GlobalResourceUsage::IncrObjectCount("QueryInfo");
#endif
```

[↑ Back to docs](session_manager_cppm_docs.md)

### `get`

```
            std::unique_lock<std::shared_mutex> w_locker(rw_locker_);
            sessions_.emplace(session_id, remote_session.get());
        }
```

[↑ Back to docs](session_manager_cppm_docs.md)

### `governing`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](session_manager_cppm_docs.md)


## H

### `https`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](session_manager_cppm_docs.md)


## I

### `INFINITY_DEBUG`

```
        : query_id_(query_id), query_kind_(std::move(query_kind)), query_text_(std::move(query_text)), profiler_(std::move(profiler)) {
#ifdef INFINIT...
```

[↑ Back to docs](session_manager_cppm_docs.md)

### `Inc`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](session_manager_cppm_docs.md)

### `IncrObjectCount`

```
#ifdef INFINITY_DEBUG
        GlobalResourceUsage::IncrObjectCount("QueryInfo");
#endif
```

[↑ Back to docs](session_manager_cppm_docs.md)

### `IncreaseQueryCount`

```

    void IncreaseQueryCount() { ++total_query_count_; }

```

[↑ Back to docs](session_manager_cppm_docs.md)

### `InfiniFlow`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](session_manager_cppm_docs.md)

### `ifdef`

```
        : query_id_(query_id), query_kind_(std::move(query_kind)), query_text_(std::move(query_text)), profiler_(std::move(profiler)) {
#ifdef INFINIT...
```

[↑ Back to docs](session_manager_cppm_docs.md)

### `implied`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](session_manager_cppm_docs.md)

### `import`

```

import :profiler;
import :session;
```

[↑ Back to docs](session_manager_cppm_docs.md)

### `infinity`

```

export module infinity_core:session_manager;

```

[↑ Back to docs](session_manager_cppm_docs.md)

### `infinity_core`

```

export module infinity_core:session_manager;

```

[↑ Back to docs](session_manager_cppm_docs.md)

### `info`

```
        std::unique_lock<std::mutex> lock(query_record_locker_);
        std::shared_ptr<QueryInfo> query_info = std::make_shared<QueryInfo>(query_id,...
```

[↑ Back to docs](session_manager_cppm_docs.md)

### `iter`

```
        std::shared_lock<std::shared_mutex> r_locker(rw_locker_);
        auto iter = sessions_.find(session_id);
        if (iter == sessions_.end())...
```

[↑ Back to docs](session_manager_cppm_docs.md)


## K

### `KIND`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](session_manager_cppm_docs.md)


## L

### `LICENSE`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](session_manager_cppm_docs.md)

### `License`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](session_manager_cppm_docs.md)

### `Licensed`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](session_manager_cppm_docs.md)

### `LocalSession`

```

    std::shared_ptr<LocalSession> CreateLocalSession() {
        u64 session_id = ++session_id_generator_;
```

[↑ Back to docs](session_manager_cppm_docs.md)

### `language`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](session_manager_cppm_docs.md)

### `law`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](session_manager_cppm_docs.md)

### `licenses`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](session_manager_cppm_docs.md)

### `limitations`

```
// See the License for the specific language governing permissions and
// limitations under the License.

```

[↑ Back to docs](session_manager_cppm_docs.md)

### `local_session`

```
        u64 session_id = ++session_id_generator_;
        std::shared_ptr<LocalSession> local_session = std::make_shared<LocalSession>(session_id);
  ...
```

[↑ Back to docs](session_manager_cppm_docs.md)

### `lock`

```
        {
            std::unique_lock<std::shared_mutex> w_locker(rw_locker_);
            sessions_.emplace(session_id, remote_session.get());
```

[↑ Back to docs](session_manager_cppm_docs.md)


## M

### `make_shared`

```
        u64 session_id = ++session_id_generator_;
        std::shared_ptr<RemoteSession> remote_session = std::make_shared<RemoteSession>(session_id);...
```

[↑ Back to docs](session_manager_cppm_docs.md)

### `map`

```

    std::map<u64, std::shared_ptr<QueryInfo>> QueryRecords() {
        std::unique_lock<std::mutex> lock(query_record_locker_);
```

[↑ Back to docs](session_manager_cppm_docs.md)

### `may`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](session_manager_cppm_docs.md)

### `module`

```

export module infinity_core:session_manager;

```

[↑ Back to docs](session_manager_cppm_docs.md)

### `move`

```
    QueryInfo(u64 query_id, std::string query_kind, std::string query_text, BaseProfiler profiler)
        : query_id_(query_id), query_kind_(std::mov...
```

[↑ Back to docs](session_manager_cppm_docs.md)

### `mutex`

```
        {
            std::unique_lock<std::shared_mutex> w_locker(rw_locker_);
            sessions_.emplace(session_id, remote_session.get());
```

[↑ Back to docs](session_manager_cppm_docs.md)


## N

### `namespace`

```

namespace infinity {

```

[↑ Back to docs](session_manager_cppm_docs.md)

### `not`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](session_manager_cppm_docs.md)

### `nullptr`

```
        if (iter == sessions_.end()) {
            return nullptr;
        } else {
```

[↑ Back to docs](session_manager_cppm_docs.md)


## O

### `ONE`

```

    // First session is ONE;
    std::atomic_uint64_t session_id_generator_{};
```

[↑ Back to docs](session_manager_cppm_docs.md)

### `obtain`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](session_manager_cppm_docs.md)

### `org`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](session_manager_cppm_docs.md)


## P

### `permissions`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](session_manager_cppm_docs.md)

### `private`

```

private:
    std::shared_mutex rw_locker_{};
```

[↑ Back to docs](session_manager_cppm_docs.md)

### `profiler`

```

import :profiler;
import :session;
```

[↑ Back to docs](session_manager_cppm_docs.md)

### `profiler_`

```
    QueryInfo(u64 query_id, std::string query_kind, std::string query_text, BaseProfiler profiler)
        : query_id_(query_id), query_kind_(std::mov...
```

[↑ Back to docs](session_manager_cppm_docs.md)

### `public`

```

public:
    SessionManager() {
```

[↑ Back to docs](session_manager_cppm_docs.md)


## Q

### `QueryInfo`

```

export struct QueryInfo {
    QueryInfo(u64 query_id, std::string query_kind, std::string query_text, BaseProfiler profiler)
```

[↑ Back to docs](session_manager_cppm_docs.md)

### `QueryRecords`

```

    std::map<u64, std::shared_ptr<QueryInfo>> QueryRecords() {
        std::unique_lock<std::mutex> lock(query_record_locker_);
```

[↑ Back to docs](session_manager_cppm_docs.md)

### `query`

```
export struct QueryInfo {
    QueryInfo(u64 query_id, std::string query_kind, std::string query_text, BaseProfiler profiler)
        : query_id_(query...
```

[↑ Back to docs](session_manager_cppm_docs.md)

### `query_id`

```
export struct QueryInfo {
    QueryInfo(u64 query_id, std::string query_kind, std::string query_text, BaseProfiler profiler)
        : query_id_(query...
```

[↑ Back to docs](session_manager_cppm_docs.md)

### `query_id_`

```
    QueryInfo(u64 query_id, std::string query_kind, std::string query_text, BaseProfiler profiler)
        : query_id_(query_id), query_kind_(std::mov...
```

[↑ Back to docs](session_manager_cppm_docs.md)

### `query_info`

```
        std::unique_lock<std::mutex> lock(query_record_locker_);
        std::shared_ptr<QueryInfo> query_info = std::make_shared<QueryInfo>(query_id,...
```

[↑ Back to docs](session_manager_cppm_docs.md)

### `query_kind`

```
export struct QueryInfo {
    QueryInfo(u64 query_id, std::string query_kind, std::string query_text, BaseProfiler profiler)
        : query_id_(query...
```

[↑ Back to docs](session_manager_cppm_docs.md)

### `query_kind_`

```
    QueryInfo(u64 query_id, std::string query_kind, std::string query_text, BaseProfiler profiler)
        : query_id_(query_id), query_kind_(std::mov...
```

[↑ Back to docs](session_manager_cppm_docs.md)

### `query_record_container_`

```
        query_info->profiler_.Begin();
        query_record_container_.emplace(session_id, std::move(query_info));
    }
```

[↑ Back to docs](session_manager_cppm_docs.md)

### `query_record_locker_`

```
    void AddQueryRecord(u64 session_id, u64 query_id, const std::string &query_kind, const std::string &query_text) {
        std::unique_lock<std::mu...
```

[↑ Back to docs](session_manager_cppm_docs.md)

### `query_text`

```
export struct QueryInfo {
    QueryInfo(u64 query_id, std::string query_kind, std::string query_text, BaseProfiler profiler)
        : query_id_(query...
```

[↑ Back to docs](session_manager_cppm_docs.md)

### `query_text_`

```
    QueryInfo(u64 query_id, std::string query_kind, std::string query_text, BaseProfiler profiler)
        : query_id_(query_id), query_kind_(std::mov...
```

[↑ Back to docs](session_manager_cppm_docs.md)


## R

### `RemoteSession`

```

    std::shared_ptr<RemoteSession> CreateRemoteSession() {
        u64 session_id = ++session_id_generator_;
```

[↑ Back to docs](session_manager_cppm_docs.md)

### `RemoveQueryRecord`

```

    void RemoveQueryRecord(u64 session_id) {
        std::unique_lock<std::mutex> lock(query_record_locker_);
```

[↑ Back to docs](session_manager_cppm_docs.md)

### `RemoveSessionByID`

```

    void RemoveSessionByID(u64 session_id) {
        std::unique_lock<std::shared_mutex> w_locker(rw_locker_);
```

[↑ Back to docs](session_manager_cppm_docs.md)

### `r_locker`

```
    BaseSession *GetSessionByID(u64 session_id) {
        std::shared_lock<std::shared_mutex> r_locker(rw_locker_);
        auto iter = sessions_.find...
```

[↑ Back to docs](session_manager_cppm_docs.md)

### `remote_session`

```
        u64 session_id = ++session_id_generator_;
        std::shared_ptr<RemoteSession> remote_session = std::make_shared<RemoteSession>(session_id);...
```

[↑ Back to docs](session_manager_cppm_docs.md)

### `required`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](session_manager_cppm_docs.md)

### `reserved`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](session_manager_cppm_docs.md)

### `return`

```
        }
        return remote_session;
    }
```

[↑ Back to docs](session_manager_cppm_docs.md)

### `rights`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](session_manager_cppm_docs.md)

### `rw_locker_`

```
        {
            std::unique_lock<std::shared_mutex> w_locker(rw_locker_);
            sessions_.emplace(session_id, remote_session.get());
```

[↑ Back to docs](session_manager_cppm_docs.md)


## S

### `See`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](session_manager_cppm_docs.md)

### `SessionManager`

```

export class SessionManager {

```

[↑ Back to docs](session_manager_cppm_docs.md)

### `second`

```
        } else {
            return iter->second;
        }
```

[↑ Back to docs](session_manager_cppm_docs.md)

### `session`

```

export module infinity_core:session_manager;

```

[↑ Back to docs](session_manager_cppm_docs.md)

### `session_id`

```
    std::shared_ptr<RemoteSession> CreateRemoteSession() {
        u64 session_id = ++session_id_generator_;
        std::shared_ptr<RemoteSession> re...
```

[↑ Back to docs](session_manager_cppm_docs.md)

### `session_id_generator_`

```
    std::shared_ptr<RemoteSession> CreateRemoteSession() {
        u64 session_id = ++session_id_generator_;
        std::shared_ptr<RemoteSession> re...
```

[↑ Back to docs](session_manager_cppm_docs.md)

### `session_manager`

```

export module infinity_core:session_manager;

```

[↑ Back to docs](session_manager_cppm_docs.md)

### `sessions_`

```
            std::unique_lock<std::shared_mutex> w_locker(rw_locker_);
            sessions_.emplace(session_id, remote_session.get());
        }
```

[↑ Back to docs](session_manager_cppm_docs.md)

### `shared_lock`

```
    BaseSession *GetSessionByID(u64 session_id) {
        std::shared_lock<std::shared_mutex> r_locker(rw_locker_);
        auto iter = sessions_.find...
```

[↑ Back to docs](session_manager_cppm_docs.md)

### `shared_mutex`

```
        {
            std::unique_lock<std::shared_mutex> w_locker(rw_locker_);
            sessions_.emplace(session_id, remote_session.get());
```

[↑ Back to docs](session_manager_cppm_docs.md)

### `shared_ptr`

```

    std::shared_ptr<RemoteSession> CreateRemoteSession() {
        u64 session_id = ++session_id_generator_;
```

[↑ Back to docs](session_manager_cppm_docs.md)

### `size`

```

    size_t GetSessionCount() {
        std::shared_lock<std::shared_mutex> r_locker(rw_locker_);
```

[↑ Back to docs](session_manager_cppm_docs.md)

### `size_t`

```

    size_t GetSessionCount() {
        std::shared_lock<std::shared_mutex> r_locker(rw_locker_);
```

[↑ Back to docs](session_manager_cppm_docs.md)

### `software`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](session_manager_cppm_docs.md)

### `specific`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](session_manager_cppm_docs.md)

### `std`

```
export struct QueryInfo {
    QueryInfo(u64 query_id, std::string query_kind, std::string query_text, BaseProfiler profiler)
        : query_id_(query...
```

[↑ Back to docs](session_manager_cppm_docs.md)

### `string`

```
export struct QueryInfo {
    QueryInfo(u64 query_id, std::string query_kind, std::string query_text, BaseProfiler profiler)
        : query_id_(query...
```

[↑ Back to docs](session_manager_cppm_docs.md)

### `struct`

```

export struct QueryInfo {
    QueryInfo(u64 query_id, std::string query_kind, std::string query_text, BaseProfiler profiler)
```

[↑ Back to docs](session_manager_cppm_docs.md)


## T

### `the`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](session_manager_cppm_docs.md)

### `this`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](session_manager_cppm_docs.md)

### `total_query_count`

```

    void IncreaseQueryCount() { ++total_query_count_; }

```

[↑ Back to docs](session_manager_cppm_docs.md)

### `total_query_count_`

```

    void IncreaseQueryCount() { ++total_query_count_; }

```

[↑ Back to docs](session_manager_cppm_docs.md)


## U

### `Unless`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](session_manager_cppm_docs.md)

### `u64`

```
export struct QueryInfo {
    QueryInfo(u64 query_id, std::string query_kind, std::string query_text, BaseProfiler profiler)
        : query_id_(query...
```

[↑ Back to docs](session_manager_cppm_docs.md)

### `under`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](session_manager_cppm_docs.md)

### `unique_lock`

```
        {
            std::unique_lock<std::shared_mutex> w_locker(rw_locker_);
            sessions_.emplace(session_id, remote_session.get());
```

[↑ Back to docs](session_manager_cppm_docs.md)

### `unordered_map`

```
    std::shared_mutex rw_locker_{};
    std::unordered_map<u64, BaseSession *> sessions_;

```

[↑ Back to docs](session_manager_cppm_docs.md)

### `use`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](session_manager_cppm_docs.md)


## V

### `Version`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](session_manager_cppm_docs.md)

### `void`

```

    void RemoveSessionByID(u64 session_id) {
        std::unique_lock<std::shared_mutex> w_locker(rw_locker_);
```

[↑ Back to docs](session_manager_cppm_docs.md)


## W

### `WARRANTIES`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](session_manager_cppm_docs.md)

### `WITHOUT`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](session_manager_cppm_docs.md)

### `w_locker`

```
        {
            std::unique_lock<std::shared_mutex> w_locker(rw_locker_);
            sessions_.emplace(session_id, remote_session.get());
```

[↑ Back to docs](session_manager_cppm_docs.md)

### `with`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](session_manager_cppm_docs.md)

### `writing`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](session_manager_cppm_docs.md)

### `www`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](session_manager_cppm_docs.md)


## Y

### `You`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](session_manager_cppm_docs.md)

### `you`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](session_manager_cppm_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
